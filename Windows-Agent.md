# Windows Agent

`agent/`: a C#/.NET 10 Windows Service running as **LocalSystem** on every managed PC. It is the
fleet's main client, providing telemetry, the command channel, the terminal, package deployment,
file backup/restore, remote control, patching, firmware, watchdogs and self-update.

- Published **self-contained single-file win-x64**, so no .NET runtime is needed on the fleet.
- Sensors via **LibreHardwareMonitorLib in-process**. Needs the **PawnIO** driver, which the
  installer sets up. The whole sensor tree is reported, and the hub decides what to chart.
- Several independent concurrent loops (telemetry, heartbeat, commands, update, inventory,
  processes, watchdog), so a slow step never delays the others.

## Install / uninstall

See [[Installation]]. Directly:

```powershell
agent/install/agent-install.ps1 -EnrollmentSecret <secret> -HubUrl https://your.hub.url
agent/install/agent-install.ps1 -AgentExe .\dist\TempMonitorAgent.exe -EnrollmentSecret <secret>
agent/install/agent-install.ps1 -Uninstall
```

The service is registered as **`TempMonitorAgent`**, deliberately unchanged since the rename.

## Configuration

Read as `FLEETHUB_*`, falling back to the pre-rename `TEMP_MONITOR_*` names:

| Setting | Purpose |
|---|---|
| `FLEETHUB_HUB` | Hub base URL |
| `FLEETHUB_MACHINE` | Machine name (default: computer name) |
| `AGENT_ENROLLMENT_SECRET` | Enrollment secret (installer writes it to `HKLM\SOFTWARE\FleetHub\Agent`) |
| `FLEETHUB_NO_UPDATE=1` | Disable self-update (testing) |

## Files

| Path | Contents |
|---|---|
| `C:\Program Files\FleetHub\Agent\` | `TempMonitorAgent.exe` (and `.old` after an update) |
| `%ProgramData%\FleetHub\Agent\agent.json` | Enrollment identity |
| `%ProgramData%\FleetHub\Agent\companion.log` | Main log (legacy name, kept on purpose) |
| `%ProgramData%\FleetHub\Agent\remote-helper.log` | Remote view/control helper log |

### Re-enrollment

`agent.json` survives reinstalls. If the hub answers a heartbeat with `401 {"reason": "unknown"}`
(e.g. the machine was deleted in the console), the agent discards its identity and enrolls again.
`{"reason": "revoked"}` keeps it down on purpose. The uninstaller also removes `agent.json`.

## Self-update

- The agent checks the **signed manifest** (`agent/agent.manifest.json` on `main`) weekly, and right
  away whenever the hub reports a newer version.
- It verifies the **Ed25519 signature** and the binary's sha256, renames the running exe to
  `TempMonitorAgent.exe.old`, drops in the new one, and exits with code 17 so the SCM restarts it.
- The `.old` binary is kept until the new build **has reached the hub at least once**, so you can
  rename it back if a release cannot report.
- Fleet-wide propagation takes about 15 minutes. Beta builds go only to machines on the beta
  channel. See [[Sharing and Release Channels]].

## Build, test, publish

```powershell
dotnet test agent/TempMonitorAgent.slnx
dotnet publish agent/src/TempMonitorAgent/TempMonitorAgent.csproj -c Release -o agent/dist
```

From Linux, compile-check with
`dotnet build agent/TempMonitorAgent.slnx -p:EnableWindowsTargeting=true`.

> An agent `dotnet test` run rewrites `tests/fixtures/*.fhb` in place. Check `git status` before
> staging.

## Releasing

```powershell
agent/release.ps1 -Version 3.40.0 -DryRun     # print the plan
agent/release.ps1 -Version 3.40.0             # bump, publish, GitHub release, sign, upload, commit
```

Requires `gh` (authenticated), a working `git push`, and the offline signing key. See
[[Versioning and Releases]] for which digit to bump. **Deploy the hub first.**

## Code layout

```
src/TempMonitorAgent/
  Program.cs / Worker.cs   host + loops, executor registration
  AgentConfig.cs           constants, endpoints, trust roots, version
  Telemetry/               SensorReader (LHM), SystemInfo (WMI), reporters
  Fleet/                   FleetClient, CommandDispatcher, Shell/ (ConPTY), Executors/
  Backup/                  backup + restore (VSS, chains)
  Remote/                  remote view/control helper, virtual display
  Update/                  SelfUpdater, VersionUtil
```

Class suffixes matter: `*Executor` handles one command type (its `Type` must match the hub),
`*Reporter` pushes change-only data on the heartbeat, `*Reader` is a local read-only probe.

## Diagnostics

```powershell
TempMonitorAgent.exe --desktop-probe 30
TempMonitorAgent.exe --remote-capture-test out.h264 10
```
