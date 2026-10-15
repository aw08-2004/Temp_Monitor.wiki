# Backups

FleetHub backs up two things: the **hub database** and **files on managed PCs**. Both are
encrypted on the hub or agent before upload, so the storage provider only ever sees ciphertext.
Requires the `manage_backups` capability.

> ## ⚠️ The master key is not recoverable
>
> `BACKUP_MASTER_KEY` in `.env` is the only thing that can decrypt your backups, and it is
> deliberately **not** stored in the database. The hub generates it once, shows it once, and keeps
> reminding you on **Fleet tasks → Backup** until someone confirms it is stored elsewhere. If the server
> is lost and the key wasn't saved, **every backup is unreadable**.
>
> **Moved or reinstalled the hub?** A hub without its old `.env` generates a new key. Use
> **Fleet tasks → Backup → Use an existing key** to import the old one. Destination credentials are
> re-encrypted in the same step.

## Destinations

Each destination is **S3-compatible** (AWS, MinIO, Backblaze B2, Wasabi) or **WebDAV** (Nextcloud,
ownCloud, IIS). Plain `http://` is refused except for loopback. Credentials are encrypted with the
master key in `logs/backup_secrets.json`, never in hub settings, and never shown again after
saving.

## Hub database backups

- Uses SQLite **`VACUUM INTO`** for a consistent snapshot (copying a live WAL database gives a torn
  file).
- Snapshot → gzip → AES-256-GCM in 4 MiB chunks → HTTPS PUT. Each archive has its own data key.
  Truncated or tampered uploads fail to decrypt rather than restoring silently corrupted data.
- Rotation keeps `backup.hub_keep_generations`, ordered by the timestamped object key.

### Restoring the hub

You need **only the key and the file**. No hub, no database, no network:

```
python hub/restore_backup.py --in 20260721T030000Z-temp_v2.db.gz.fhb --out temp_v2.db --verify
python hub/restore_backup.py --in <file>.fhb --info
```

Stop the hub service, move the old `logs/temp_v2.db` (and `-wal`/`-shm`) aside, put the restored
file in place, and start the service.

## Per-PC file backups

Configured per machine on its **Backup** tab, or fleet-wide on **Backup Settings**.

### Path tokens

Patterns are expanded on each PC at backup time:

| Token | Expands to |
|---|---|
| `%Users%` / `%User%` | every real profile |
| `%Desktop%`, `%Documents%`, `%Downloads%`, `%Pictures%`, `%Favorites%`, `%AppData%`, `%LocalAppData%` | each user's **actual** folder, including OneDrive Known Folder Move |
| `%ProgramData%`, `%SystemDrive%`, `%windir%`, `%ProgramFiles%` | machine-wide |

> Use `%Desktop%`, not `C:\Users\%Users%\Desktop`. With OneDrive folder redirection the literal path
> is an empty stub, so you would back up nothing while every run reports success.

Unknown tokens are refused. Excludes support globs (`*.tmp`, `**\node_modules\**`). **Preview**
resolves your patterns against a real machine before anything runs.

### How it runs

- **Incremental chains**, with a full backup every `backup.files_full_every` runs. Rotation deletes
  whole chains.
- **Open files via VSS.** Outlook PSTs and open documents are captured from a shadow copy.
- **Offline PCs catch up**, backing up within about a minute of coming back online.
- **Back up now** and **Cancel** work per machine or fleet-wide. `backup.files_max_concurrent`
  (default 3) limits simultaneous runs.
- **Agents never hold destination credentials.** S3 uploads use pre-signed URLs, and WebDAV goes
  through the hub. Each machine encrypts with a **derived** key (`HKDF(master, machine)`), so a
  stolen laptop's key only opens that laptop's backups.

## Restoring files

The **Backup** tab browses what is actually recoverable, with search. Tick files or folders, then:

- **Restore onto** this machine or **another one** (hardware replacement). You need access to both.
- **Write to** a folder such as `C:\Restored`, or leave it blank for the original locations.
- **Overwrite** is off by default.

A restore that writes fewer files than requested is reported as **failed**, with counts and
reasons.

Without the hub:

```bash
python hub/restore_backup.py --in <file>.fhb --list
python hub/restore_backup.py --in <file>.fhb --extract C:\Recovered --match "*/Desktop/*"
```
