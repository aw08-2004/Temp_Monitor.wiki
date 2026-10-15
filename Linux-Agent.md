# Linux Agent

`agent-linux/`: a C#/.NET agent for Linux boxes. Same hub and wire protocol as the Windows agent,
with a much smaller feature set. It is a separate project on its **own version line** (0.x) and has
signed self-update from release 0.3.0 onwards.

## What it does

| | |
|---|---|
| Telemetry | CPU temperature, load and clock, memory, per-volume disk, from `/sys` and `/proc` |
| Identity | DMI serial/model/manufacturer/asset tag, `/etc/os-release` |
| Commands | `restart`, `shutdown`, `rename`, `run_script` (output streamed live) |
| Patch inventory | Available `apt` / `dnf` updates. **Reports only**, does not install |
| Processes | The Processes card list (systemd unit included). Listing only |
| Capabilities | Reports its platform and supported commands, so the hub won't queue anything else |
| Self-update | Ed25519-signed `agent-linux.manifest.json`, verified fail-closed; systemd restarts the unit |

Not yet: installing patches, ending/restarting processes, an interactive PTY terminal, GPU/fan
sensors, remote control.

**`main` is ahead of 0.3.0 and none of it is released.** The agent signs its telemetry and
removes itself when its device is deleted from the hub; both ship as 0.4.0. Until then a Linux box
still enrols with `--secret`, deleting its device leaves the agent running, and *Only accept
telemetry from enrolled agents* must stay off while any Linux box reports unsigned.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/aw08-2004/Temp_Monitor/main/agent-linux/install/install.sh | sudo bash -s -- --secret 'THE-SECRET'
```

Or with `wget`:

```bash
wget -qO- https://raw.githubusercontent.com/aw08-2004/Temp_Monitor/main/agent-linux/install/install.sh | sudo bash -s -- --secret 'THE-SECRET'
```

To keep the secret out of `ps`, use `sudo AGENT_ENROLLMENT_SECRET='…' bash` or `--secret-file`.

Other options: `--hub URL`, `--manifest-url URL`, `--agent-url URL` (unverified), `--binary PATH`
(local build), `--uninstall`.

- The installer verifies the signed manifest and the binary's sha256. This needs **OpenSSL 3**
  (Ubuntu 22.04+, Debian 12+, RHEL 9).
- **Without the enrollment secret** the box installs, shows as online and reports telemetry, but
  never accepts a command.
- Boxes on 0.2.x have no self-updater and must be re-installed once by hand to reach 0.3.0.
  Re-running `install.sh` keeps the secret, identity and hub override.

## Build and release

```bash
dotnet test agent-linux/FleetHubAgent.slnx
pwsh agent-linux/release.ps1 -Version 0.x.y        # -Channel beta for the pilot ring
```

See [agent-linux/README.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/agent-linux/README.md).
