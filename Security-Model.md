# Security Model

FleetHub is an RMM, and **remote code execution as SYSTEM is the core feature**. This page explains
who can use that power and how its use is recorded. For vulnerability reporting, see
[SECURITY.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/SECURITY.MD).

## Perimeter

| Layer | Control |
|---|---|
| Agents → hub | Enrollment with `AGENT_ENROLLMENT_SECRET`, then a per-agent bearer token (only its hash is stored). `/api/report` is open by design and carries telemetry only |
| Operators → hub | OIDC sign-in. The email must be in `ALLOWED_EMAILS`, a permission group, or a mapped directory group |
| What operators can do | Capabilities × machine scope, checked on the server for every endpoint |
| Native client | Device token from a consent flow. Never upgraded to a session, and cannot be given admin capabilities |
| Code the fleet runs | Ed25519-signed manifests verified fail-closed, using an offline key |

**`ALLOWED_EMAILS` plus permission groups is the entire perimeter for commands.** Command signing
was removed on purpose. It had never actually worked (no key was ever configured, so every
high-risk command was refused), and it couldn't serve a helpdesk team. Don't reintroduce it, and
don't weaken a route's gate.

## Defences worth knowing

- **CSRF:** console endpoints accept only `application/json`. A cross-site form cannot produce that
  content type, and a cross-origin `fetch` fails the CORS preflight. Don't add `force=True` to
  `get_json()`, form-encoded fallbacks, or permissive CORS. The one multipart endpoint (package upload)
  only stores bytes and returns a hash.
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

The hub stores data about **people** only for managed Android devices:

| Data | Collected | Default retention |
|---|---|---|
| Device position | Only when an operator asks (`locate_device`); the device notifies the user every time | 30 days |
| Installed apps | Inventory loop | Replaced on each report |
| App usage | Only where usage access was granted on the device | 14 days |

Not collected: background location, browsing history, messages, contacts, photos, keystrokes,
microphone or camera. Deleting a machine erases its personal data immediately. Whether to locate
devices, and what to tell the people carrying them, is the deploying organisation's decision.

## Hardening checklist

- [ ] Keep `ALLOWED_EMAILS` minimal and on MFA; use permission groups for everyone else
- [ ] Use long random values for `FLASK_SECRET_KEY` and `AGENT_ENROLLMENT_SECRET`
- [ ] Put the hub behind TLS
- [ ] Shorten `SESSION_LIFETIME_DAYS` if operators sign in from unmanaged machines
- [ ] Store `BACKUP_MASTER_KEY` offline
- [ ] Keep the Ed25519 release signing key offline and out of the repo
- [ ] Don't enable a second OIDC issuer that lets users self-assert email addresses
- [ ] Review `view_security_audit` entries regularly
