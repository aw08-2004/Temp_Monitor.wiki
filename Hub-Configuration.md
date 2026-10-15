# Hub Configuration

The hub reads its bootstrap configuration from `.env` in the install root. Most of the rest is
editable at runtime on the **Settings** page and stored in the database.

## Required `.env` keys

```ini
FLASK_SECRET_KEY=a-long-random-string        # signs the session cookie
ALLOWED_EMAILS=you@example.com               # break-glass superusers (must not be empty)
HUB_URL=https://your.domain.com              # public URL of this hub
AGENT_ENROLLMENT_SECRET=a-long-random-secret # agents present this to enroll
SESSION_LIFETIME_DAYS=7                      # optional
```

Other secrets that belong in `.env` and **never** in hub settings:

| Key | Purpose |
|---|---|
| `BACKUP_MASTER_KEY` | Decrypts every backup. Generated once and shown once. Store it somewhere else. See [[Backups]]. |
| `REMOTE_TURN_SECRET` | Shared secret with the TURN relay. |
| `DIRECTORY_BIND_PASSWORD` | Read-only LDAP service account for AD sync. |
| `HUB_AUTO_UPDATE` | `1` to let the hub install its own updates. |
| `AI_API_KEY` | The AI provider's key. Write-only in the console. |
| `HUB_RECORDINGS_DIR` | Where session recordings are kept (default `<install>\data`). |

## Sign-in (OIDC)

Sign-in is **OpenID Connect**. Configure Google, any other OIDC issuer, or both. The hub refuses to
start with none.

**Google:** create an OAuth 2.0 Client ID (Web application) with the redirect URI
`https://your.domain.com/auth/callback`, then:

```ini
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
```

**Any other OIDC provider** (Entra ID, Okta, Authentik, Keycloak, Auth0…): register a confidential
app with the redirect URI `https://your.domain.com/auth/oidc/callback`, then:

```ini
OIDC_DISPLAY_NAME=Microsoft
OIDC_ISSUER=https://login.microsoftonline.com/<tenant-id>/v2.0
OIDC_CLIENT_ID=...
OIDC_CLIENT_SECRET=...
OIDC_SCOPES=openid email profile      # optional
# OIDC_METADATA_URL=...               # only if discovery is not at the standard path
```

After bootstrapping, providers can be edited at **Settings → Sign-in**. Changes are written back to
`.env` and applied without a restart.

- **Only `ALLOWED_EMAILS` accounts can change sign-in settings.** No permission group can,
  however privileged, because whoever controls the identity provider can sign in as anyone.
- A change that would leave no working provider, a half-filled provider, or a non-https issuer
  is refused. A failed re-registration rolls everything back.
- **Identity is the email address.** `preferred_username` / `upn` are accepted when they look like
  addresses. `email_verified: false` is refused.

> ⚠️ **Two providers are two doors to the same rooms.** Don't enable an issuer that lets users
> self-assert an email address you have granted access to.

### Sessions

Sessions are persistent and rolling: each request pushes the expiry back, and a browser left idle
for `SESSION_LIFETIME_DAYS` (default 7) must sign in again. A console session can run code as
SYSTEM on enrolled machines, so shorten this if operators sign in from machines they don't
control. `/logout` ends a session immediately.

## Settings page highlights

| Section | Examples |
|---|---|
| History Metrics | `metrics.report_interval_seconds` (5), `metrics.sensor_interval_seconds` (10), per-metric retention |
| Computer | primary CPU sensor, GPU temp/load, disk and network preference lists |
| Data & Retention | `data.retention_days` (30), event, location and usage retention |
| Rules | whether rules may run their actions, and whether they may send commands (**off by default**), per-rule ceilings, history retention |
| Package Deployment | retry defaults, `deploy.max_upload_mb` (512), scheduler interval |
| Backups | on/off, destination, interval, generations to keep |
| Remote Control | STUN/TURN URLs, consent mode, TURN secret status/rotation |
| Active Directory | `directory.*` (see [[Permissions and Access]]) |
| Wake-on-LAN | `wake.hub_broadcast`, `wake.auto_wake_targets` |
| Endpoint Security | **only accept telemetry from enrolled agents** (off by default), BitLocker escrow, signature age, idle lock, allowed local admins, Generative AI watch list |
| AI | provider, model, API key, the assistant and its internet access (all off by default) |
| Fleet / Hub | default agent release channel; this hub's and the client's channel; device-token lifetime |
| Cross-hub Sharing | on/off (off by default), what to call this hub, peer link lifetime |

Every settings change is written to the audit log.

> There is no temperature setting any more. Heat alerts are ordinary rules (see
> [[Monitoring and Alerts]]).

## Hub self-update

The hub checks `HUB_VERSION` on `main` every 15 minutes. **Installing** the update is opt-in:

- Set `HUB_AUTO_UPDATE=1` in `.env`, or flip `hub.auto_update` on the Settings page.
- When enabled and `main` is ahead, the hub downloads the new `hub/`, builds it **beside** the
  installed one, re-installs `requirements.txt`, swaps the directories with two renames, and exits
  so the service restarts on the new code (~5 s downtime).
- The previous tree is kept as **`hub.prev`**. If a release won't start, renaming it back is the
  recovery.
- Before restarting, the hub checks that the version it just wrote really is newer. A failed
  `pip install` blocks the restart only if `requirements.txt` changed.

**When auto-update is off**, the sidebar shows *"Hub vX.Y.Z is available"* with an **Update now**
button (needs `manage_settings`, audited at security level).

Git-clone hubs update with `git fetch` + `git reset --hard origin/main`, so **local changes on the
hub box are discarded**.

**None of this applies to a hub in Docker**: the image sets `HUB_UPDATE_MODE=image`, the hub never
updates itself, and the sidebar says to pull the new image instead of offering a button.

## Running it by hand

```powershell
pip install -r hub/requirements.txt
python hub/app.py
```

Production uses `wsgi:application` under waitress.
