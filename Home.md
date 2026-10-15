# FleetHub

FleetHub is a self-hosted fleet management / RMM platform for a Windows-centric IT helpdesk.
Every managed machine runs a small agent that reports telemetry to a central **hub**; operators
use the hub's web console to watch the fleet, run commands, deploy software, patch, back up,
and take remote control.

> The repository and several service names still say **Temp_Monitor** / **TempMonitorAgent** /
> **TempMonitorHub**. That is intentional — the product was renamed FleetHub, but renaming
> those identifiers would break machines already in the field.

## Components

| Component | Where | What it is |
|---|---|---|
| **Hub** | `hub/` | Flask + Socket.IO web console and API, backed by SQLite. The only thing an operator sees. |
| **Windows agent** | `agent/` | C#/.NET 10 Windows Service running as LocalSystem on every managed PC. |
| **Linux agent** | `agent-linux/` | Smaller C#/.NET agent for Linux boxes, on its own release train. |
| **Android agent** | `agent-android/` | Device-owner agent for managed phones and tablets. |
| **Desktop client** | `app/` | Flutter client (Windows first) paired to a hub with a device token. |
| **TURN relay** | `turn/` | coturn relay used by remote view/control across NATs. |
| **Installer** | `install.ps1` | One menu-driven installer for Agent, Hub and TURN. The hub also ships as a container image (see [[Installation]]). |

## Start here

- **[[Architecture]]** — how the pieces talk to each other
- **[[Installation]]** — installing the hub (Windows service or Docker), agents (including onboarding with a code) and the TURN relay
- **[[Hub Configuration]]** — `.env`, sign-in (OIDC), self-update
- **[[Permissions and Access]]** — capabilities, permission groups, invites, AD
- **[[Versioning and Releases]]** — the rules that keep updates flowing
- **[[Troubleshooting]]**

## Features

| Area | Page |
|---|---|
| Live telemetry, history charts, temperature alerts, audit log | [[Monitoring and Alerts]] |
| Command queue, interactive terminal, process manager, file explorer, disk usage | [[Commands and Terminal]] |
| PDQ-style package deployment, OS + third-party patching, firmware | [[Packages and Patching]] |
| Encrypted hub and per-PC file backups | [[Backups]] |
| WebRTC remote view and control, hub-relay fallback, phone touch controls, session recording | [[Remote Control]] |
| Wake-on-LAN via peer relay | [[Wake-on-LAN]] |
| Rules engine, scripts library, device groups, watchdogs, the AI assistant | [[Rules and Automation]] |
| Event logs, network discovery, device reports, security posture, BitLocker | [[Inventory and Security]] |
| Android provisioning, app policy, screen time, locate, lock/wipe | [[Android Devices]] |
| Cross-hub sharing, stable/beta channels | [[Sharing and Release Channels]] |

## Reference

- [[Windows Agent]] · [[Linux Agent]] · [[Android Agent]] · [[Desktop Client]]
- [[Security Model]]
- [[Development]] — tests, code conventions, i18n

## Canonical docs in the repo

This wiki is an overview. The source of truth lives in the repository:

| Question | File |
|---|---|
| What a feature does, how to operate it | [README.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/README.md) |
| Planned vs. shipped, and what was rejected | [ROADMAP.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/ROADMAP.MD) |
| Anything about a version number | [VERSIONING.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/VERSIONING.md) |
| Auth, capabilities, threat model | [SECURITY.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/SECURITY.MD) |

FleetHub is open source under GPL-3.0.
