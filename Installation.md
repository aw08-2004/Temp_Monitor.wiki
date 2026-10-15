# Installation

`install.ps1` at the repo root is a single menu-driven installer for the **Agent**, the **Hub**
and the **TURN relay**. With no arguments it shows an interactive menu and prompts for whatever
the chosen path needs. It elevates itself if it is not already running as admin.

## From the web

```powershell
powershell -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/aw08-2004/Temp_Monitor/main/install.ps1)))"
```

Non-interactive: pass `-Component` and the parameters it needs. Anything given on the command line
is never prompted for again.

```powershell
powershell -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/aw08-2004/Temp_Monitor/main/install.ps1))) `
    -Component Agent -HubUrl https://hub.example.com -EnrollmentSecret <secret> -AddDefenderExclusion"
```

## From a local clone

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1                          # menu
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Agent
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Hub
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Turn           # relay only
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Agent -Uninstall
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Companion -Uninstall  # legacy Python companion
```

## Parameters

| Component | Parameters |
|---|---|
| Any | `-InstallDir <path>` (pass the same value to `-Uninstall`) |
| Agent | `-HubUrl`, `-EnrollmentSecret`, `-AgentUrl`, `-AgentExe`, `-AddDefenderExclusion` / `-SkipDefenderExclusion` |
| Hub | `-HubPort` (default `3001`), `-HubInstallDir`, plus the TURN flags |
| Turn | `-TurnHost`, `-TurnSecret`, `-TurnDistro`, `-TurnPort`, `-SkipTurn` |

Default install locations:

| Component | Default |
|---|---|
| Agent | `C:\Program Files\FleetHub\Agent` |
| Hub | `C:\Program Files\FleetHub\Hub` |
| Legacy companion | `C:\Program Files\TempMonitor` |

## Installing the agent

- `-HubUrl` is the hub the agent reports to. **`-AgentUrl` is something else**: the download URL
  of a specific agent release, used only to pin a version.
- With neither `-AgentUrl` nor `-AgentExe`, the installer reads the **signed** stable manifest
  (`agent/agent.manifest.json`), verifies it against the fleet's Ed25519 key, and installs only a
  binary whose sha256 matches. This is the same check every self-update applies.
  `-AgentUrl` and `-AgentExe` are **not** checked against the key.
- The binary is downloaded **before** the running service is stopped, so a refused download
  leaves the old agent running.
- The agent installs as the Windows service **`FleetHubAgent`** (`FleetHubAgent.exe`), together
  with the PawnIO sensor driver and SCM failure-recovery (needed for self-update restarts). A PC
  installed before 2026-10-12 is registered as `TempMonitorAgent` (and its exe is
  `TempMonitorAgent.exe` until 2026-10-13) and **migrates only when the installer is run on it
  again**. Self-update never renames anything, so a mixed fleet is normal and harmless.
- Enrollment secret is stored in `HKLM\SOFTWARE\FleetHub\Agent`. A PC enrolled with an onboarding
  code (below) holds no secret at all.

The agent installer can also be run directly:

```powershell
agent/install/agent-install.ps1 -EnrollmentSecret <secret> -HubUrl https://your.hub.url
agent/install/agent-install.ps1 -Uninstall
```

### Onboarding a PC with a code

A Windows PC can enrol itself without the fleet-wide secret:

1. **Administration → Onboarding → New code.** Give it a label, pick 1 hour, 1 day or 7 days, and
   copy the six-character code or the link. Needs `manage_onboarding`.
2. On the PC, open `https://<your hub>/onboarding` (or the link) and enter the code.
3. Click **Download installer** and open it, accepting the administrator prompt. A technician can
   paste the PowerShell command from the same page instead.
4. The page shows the PC online once its agent checks in.

Each code works once. The PC gets its **own** credential, written to
`%ProgramData%\FleetHub\Agent\agent.json` (readable only by SYSTEM and Administrators), so the
shared secret never reaches it. **Revoke** on a used code also revokes that machine's agent. The
`HUB_URL` must be the hub's public `https://` address.

Agents sign their telemetry with that credential. **Settings → Endpoint Security → Only accept
telemetry from enrolled agents** refuses unsigned reports; it ships **off** and should be turned on
once Administration → Onboarding → *Machines reporting without enrollment* is empty.

See [[Windows Agent]], [[Linux Agent]] and [[Android Agent]] for the other platforms.

## Installing the hub

- Installs as the **`FleetHub - Hub`** Windows service (Python + WinSW, LocalSystem), listening on
  port `3001` by default. Put a TLS terminator (nginx, IIS, Cloudflare…) in front of it.
- Downloads just the `hub/` subtree (~2 MB) instead of cloning the repo. `git` is not required.
- Prompts for the enrollment secret, hub URL and OAuth/OIDC credentials, and writes `.env`.
- Offers to set `HUB_AUTO_UPDATE=1` (see [[Hub Configuration]]).
- **Needs 64-bit Python.** The installer skips 32-bit interpreters (installing the 64-bit build
  beside it if that is all there is) and warns on a reinstall that finds one: a 32-bit hub has a
  2 GB address space and throws `MemoryError` under load.
- Installs from before the FleetHub rename are detected and migrated automatically (`.env`, `logs/`
  and the telemetry DB move to the new root).

### Running the hub in Docker

The hub is also a public container image, `ghcr.io/aw08-2004/temp_monitor-hub`, built on every push
to `main` that touches `hub/`. Agents need no change as long as the public `HUB_URL` stays the
same.

```bash
docker compose -f deploy/docker/compose.yaml up -d
docker compose -f deploy/docker/compose.yaml pull      # to update, then `up -d` again
```

| Tag | Follows |
|---|---|
| `X.Y.Z` | exactly that `HUB_VERSION`, never rebuilt |
| `latest` | `main` |
| `beta-X.Y.Z`, `beta` | the `beta` branch |

- **The image is the release.** `HUB_UPDATE_MODE=image` switches off the update watcher, **Update
  now** and `hub.auto_update`, because an in-place update would vanish on the next recreate. Pin
  `HUB_TAG` to choose when a version goes in.
- **All state is one volume**, `/state`: `.env`, `logs/` (database, spool, disk history, packages,
  secrets) and `data/` (recordings). Don't set `HUB_STATE_DIR`, `HUB_LOG_DIR` or `HUB_RECORDINGS_DIR`.
- **Exactly one container**, behind the same TLS proxy as before (it must not buffer responses:
  agents long-poll). The port is published on loopback only.
- Hub-side Wake-on-LAN needs `network_mode: host` on a Linux host; agent-relayed wake is unaffected.
- Moving an existing Windows hub into Docker is a manual cutover; the steps are in the repository
  README under *Running the hub in Docker*.

> **Raise your reverse proxy's upload limit.** nginx defaults `client_max_body_size` to 1 MB, so
> the first real package upload fails with a raw HTTP 413. Set it above `deploy.max_upload_mb`
> (512 MB by default):
>
> ```nginx
> client_max_body_size 600m;
> proxy_read_timeout 300s;
> proxy_request_buffering off;
> ```

## Installing the TURN relay

Remote control needs a TURN relay when agents sit behind NAT. Two options:

- **On the hub machine:** choose *Install Hub* and say yes to *Configure this hub as the TURN/STUN
  server*. The installer generates `REMOTE_TURN_SECRET`, seeds **Settings → Remote Control**, and
  builds the relay.
- **Separately:** `-Component Turn` provisions only the relay, on a machine with a better public
  address. It prints the `turn:` / `stun:` URLs and the shared secret to paste into the hub's
  **Settings → Remote Control**.

On Windows, the relay is a dedicated **`FleetHubTurn` WSL2 distro running coturn under systemd**,
with Windows and Hyper-V firewall rules and a boot task. Before finishing, the installer checks it
with a real TURN Allocate. It needs Windows 11 22H2+, the Store WSL package and ~3 GB free.

> The shared secret must match `REMOTE_TURN_SECRET` on the hub **exactly**. A mismatch fails
> every allocation with 401, and remote sessions never connect.

Why WSL and not a Docker container: a coturn container on Windows relays from the Docker bridge
and rewrites the source port, so ICE checks fail even though the logs look healthy. See
[turn/README.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/turn/README.md).

## Removing a legacy Python companion

`companion.py` was removed from the repo and replaced by the C# agent. To clean up a machine that
never migrated:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 -Component Companion -Uninstall
```

Then install the agent. **Uninstall the companion first**, because both report the same machine
name and running them together doubles every reading.
