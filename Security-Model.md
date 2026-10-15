# Security Model

FleetHub is an RMM, and **remote code execution as SYSTEM is the core feature**. This page explains
who can use that power and how its use is recorded. For vulnerability reporting, see
[SECURITY.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/SECURITY.MD).

## Perimeter

| Layer | Control |
|---|---|
| Agents → hub | Enrollment with `AGENT_ENROLLMENT_SECRET` **or** a single-use onboarding code, then a per-agent bearer token (only its hash is stored). Telemetry is signed with that token (Windows 3.44.0+); `/api/report` still accepts unsigned reports until enforcement is switched on, and carries telemetry only |
| Operators → hub | OIDC sign-in. The email must be in `ALLOWED_EMAILS`, a permission group, or a mapped directory group |
| What operators can do | Capabilities × machine scope, checked on the server for every endpoint |
| Native client | Device token from a consent flow. Never upgraded to a session, and cannot be given admin capabilities |
| Code the fleet runs | Ed25519-signed manifests verified fail-closed, using an offline key. The executables are not Authenticode-signed |

**`ALLOWED_EMAILS` plus permission groups is the entire perimeter for commands.** Command signing
was removed on purpose. It had never actually worked (no key was ever configured, so every
high-risk command was refused), and it couldn't serve a helpdesk team. Don't reintroduce it, and
don't weaken a route's gate.

## Defences worth knowing

- **CSRF:** a per-session synchronizer token (random, rotated at every sign-in, sent as
  `X-CSRF-Token` on every cookie-authenticated POST/PUT/PATCH/DELETE) is the control that stops a
  cross-site write. Behind it, POST bodies must be `application/json`, which a cross-site form cannot
  produce and a cross-origin `fetch` fails the CORS preflight for. Bearer callers (agents, devices)
  bypass both because a bearer header is not ambient. Don't add `force=True` to `get_json()`,
  form-encoded fallbacks, or permissive CORS. Four named multipart upload endpoints are exempt
  (package payloads, firmware images, file-explorer uploads, the provisioning APK).
- **Onboarding codes** are six characters, single-use, short-lived, stored as a hash, rate-limited by
  client address with a global ceiling, and answer every refusal with the same 404.
- **Uninstall-on-delete** needs `issue_commands`, and the agent acts only after three refusals in a
  row, from a script kept in a folder only SYSTEM and Administrators can write to.
- **The console assistant** runs as the signed-in operator through the app's own request handler, so
  every gate applies unchanged. Real machine names go to the AI provider, which is why it is off by
  default.
- **Sensitive reads are POSTs** (e.g. revealing the backup key), so a link or `<img>` cannot trigger
  them.
- **Secrets never go in the settings table**, which is rendered into forms, partly sent to agents,
  and included in DB backups. They live in `.env` or in master-key-encrypted sidecar files.
- **Sign-in configuration** can only be changed by `ALLOWED_EMAILS` accounts.
- **High-impact actions have their own capabilities**: firmware, patches, recovery keys, locate,
  device policy, wipe.
- **The hub cannot redirect where agents get code.** Channels are names, not URLs.
- **CSV exports** neutralise formula-looking cells, because those fields originate from the
  unauthenticated `/api/report`.

## Audit log

Append-only, never pruned. Records the operator, the machine, and the full parameters of every
command, **including script text**. Security-level entries (permissions, keys, remote sessions,
commands, settings) need an extra capability to read. This is the accountability control, so it must
never go quiet.

## Personal data

Most of what the hub stores is about a machine. What is about a **person** is listed in full in
[SECURITY.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/SECURITY.MD); in short:

| Data | Collected | Default retention |
|---|---|---|
| Device position (Android) | Only when an operator asks (`locate_device`); the device notifies the user every time | 30 days |
| Installed apps (Android) | Inventory loop | Replaced on each report |
| App usage (Android) | Only where usage access was granted on the device | 14 days |
| File and folder names with sizes (Windows 3.40.0+) | A daily read of each NTFS drive's file table; contents are never read | 90 days daily, then weekly to 365 |
| Screen recordings (Windows 3.43.0+) | Only while an operator records a session, with the on-screen badge up; video only | Until the owner deletes them |
| Windows event records | Only the channels and ids an operator subscribed to | 14 days |
| Assistant conversations | Operators who use the assistant; the text is also sent to the AI provider | 30 days |

Not collected: background location, browsing history, messages, contacts, photos, keystrokes,
microphone or camera. Deleting a machine erases its personal data immediately. Whether to locate
devices or record screens, and what to tell the people affected, is the deploying organisation's
decision.

## Hardening checklist

- [ ] Keep `ALLOWED_EMAILS` minimal and on MFA; use permission groups for everyone else
- [ ] Use long random values for `FLASK_SECRET_KEY` and `AGENT_ENROLLMENT_SECRET`
- [ ] Put the hub behind TLS
- [ ] Shorten `SESSION_LIFETIME_DAYS` if operators sign in from unmanaged machines
- [ ] Store `BACKUP_MASTER_KEY` offline
- [ ] Keep the Ed25519 release signing key offline and out of the repo
- [ ] Don't enable a second OIDC issuer that lets users self-assert email addresses
- [ ] Review `view_security_audit` entries regularly
