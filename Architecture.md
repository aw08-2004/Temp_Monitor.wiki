# Architecture

```
                 operators (browser / desktop client)
                               │  HTTPS, OIDC sign-in or device token
                               ▼
┌──────────────────────────────────────────────────────────┐
│ Hub  (Flask + Socket.IO under waitress, SQLite)          │
│  /api/report  ← telemetry (open, no auth)                │
│  /api/agent/* ← enrolled agents (bearer token)           │
│  console + /api/* ← signed-in operators (2 gates)        │
└──────────────────────────────────────────────────────────┘
          ▲  agents always dial out — no inbound port
          │
  ┌───────┴────────┬──────────────────┬──────────────────┐
  Windows agent     Linux agent        Android agent
  (LocalSystem)     (root/systemd)     (device owner)
```

## The hub

- **Flask + Socket.IO**, served by waitress through `hub/wsgi.py`. On Windows it runs as the
  **`FleetHub - Hub`** service (Python wrapped with WinSW, LocalSystem).
- **SQLite** at `logs/temp_v2.db` (WAL mode). A single `db_writer` thread handles the write path.
- Code lives in `hub/`; `.env` and `logs/` sit one level up in the install root (`STATE_ROOT`),
  so a self-update that replaces the code directory never touches operator state.
- **Module layout:** each feature area is a pair: `x.py` (the model, Flask-free, pure functions
  over SQLite) and `x_web.py` (the HTTP surface, a `create_<x>_blueprint(...)` factory).
  `app.py` is the composition root only: config, DB init, Socket.IO, OAuth, `/api/report` ingest,
  self-update and blueprint registration.
- **Frontend:** vanilla JS (IIFE + `'use strict'`), Jinja templates, CSS custom properties in
  `tokens.css`, with Tailwind built by the standalone CLI. The compiled CSS is committed, because
  deployed hubs never run a build.

## The agents

All agents **dial out**. Nothing on the hub can push to a machine, so every "live" feature works
by the agent polling a cheap endpoint and speeding up while an operator is watching.

### Wire protocol (shared by all agents)

| Purpose | Endpoint | Auth |
|---|---|---|
| Telemetry | `POST /api/report` | none (by design) |
| Enroll | `POST /api/agent/enroll` with `AGENT_ENROLLMENT_SECRET` → `{agent_id, token}` | shared secret |
| Heartbeat | `POST /api/agent/heartbeat` (change-only payloads: NICs, events, software, capabilities…) | `Bearer <agent_id>:<token>` |
| Commands | `GET /api/agent/commands` (pull + claim), `POST …/<id>/result`, `POST …/<id>/output` | bearer |
| Terminal | `GET/POST /api/agent/pty/<session>/input`, `/output`, `/closed` | bearer |
| Watches | `GET /api/agent/watch` (live charts and process list wanted?) | bearer |

The hub stores only a hash of each agent token. With `AGENT_ENROLLMENT_SECRET` unset, no agent can
enroll (fail closed).

> **A machine that never enrolled still posts telemetry**, because `/api/report` is open. It
> shows up with a live temperature but every command silently does nothing. The console marks
> such machines **Online, not enrolled** / **Offline, not enrolled**.

The wire field is still named `companion_version` (and the Windows log is still `companion.log`)
from the removed Python companion. Every agent in the field sends that key, so it stays.

### Liveness and cadence

- Telemetry every 5 s by default; a full sensor block every 10 s (`metrics.*` settings).
- Heartbeat is a separate 10 s loop; a machine reads offline after ~90 s of silence.
- **While an operator has a machine page open**, that machine reports at **1 Hz** with a full
  sensor block. The watch lapses ~20 s after the page stops pinging, so extra load is bounded by
  attention, not fleet size.

### Capabilities

Each agent can report its `platform`, `features` and `supported_commands` on the heartbeat.
`fleet.create_command`, the single function every command passes through, refuses a command
type the target says it cannot run. Schedulers also filter targets first. A machine that has
reported nothing counts as **unknown, never incapable**, so older Windows agents keep working.

## Trust roots

There are two, and they are separate:

1. **Operator access** — OIDC sign-in plus permission groups (or a device token minted by a
   signed-in user). Commands are **not** signed. See [[Permissions and Access]].
2. **Release signing** — agent (and client) self-update manifests are Ed25519-signed with an
   offline key and verified fail-closed. A compromised hub still cannot push a malicious binary.
   See [[Versioning and Releases]].

The hub's own self-update trusts GitHub over HTTPS plus push access to `main`.
