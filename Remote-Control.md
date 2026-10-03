# Remote Control

Live remote view **and control** of a managed Windows PC over **WebRTC** (H.264 or VP8), from the
**Remote** page. Requires `remote_control` + the machine in scope. Every session start and stop is
audited.

## How it works

The agent runs as SYSTEM in session 0, which has no desktop. When a session starts, it launches a
helper (the same signed binary, `--remote-helper`) as SYSTEM **in the interactive session**. The
helper captures the screen with DXGI Desktop Duplication, encodes it, and streams it to the
browser. Mouse and keyboard come back over a data channel (`SendInput`). **Ctrl+Alt+Del** is
supported.

## Choosing the session

The **Session** picker lists the machine's logon sessions. On **Auto**, the agent picks the active
session (the console wins ties), or falls back to the console **logon screen**, which lets you sign
in remotely to a machine nobody is using. Auto follows sign-outs and user switches. A session you
pick by hand stays pinned.

The helper follows the **input desktop** (`Default` ↔ `Winlogon`), so the lock screen, the logon
screen and UAC prompts are visible and usable. After you sign in, the service re-injects the helper
into the new session and the view comes back on its own.

## Stream controls

- **Before connecting:** session, codec (H.264/VP8) and encoder (auto/hardware/software).
- **Live:** monitor, quality preset (or raw fps/bitrate/scale), fullscreen and **view only**.
  View-only only stops *your* browser sending input.

## Consent

**Settings → Remote Control → consent mode**: `unattended` (default, connects immediately) or
`attended` (the signed-in user must approve).

## Headless machines

With no monitor there is no display output to capture, and the stream is black. The viewer shows
**No display outputs** and offers to install a bundled IddCx **virtual display driver** on that
machine (user-mode, so no test-signing or Secure Boot changes). Upload the driver zip on
**Packages** and pin it under **Settings → Remote Control**. Installs are audited at security
level.

## TURN

Agents are usually behind NAT, so media goes through a **TURN relay** (coturn). The hub mints
short-lived per-session credentials from `REMOTE_TURN_SECRET`. See [[Installation]] for setting up
the relay.

**Settings → Remote Control** has a **TURN status card** showing whether the secret is set and how
many ICE servers a session currently gets. `0` means TURN is not configured. You can rotate the
secret there, but **you must also update the relay's copy** (`/etc/turnserver.conf` in the WSL
distro, then `systemctl restart coturn`).

## Debugging a session that won't connect

- Read `C:\ProgramData\FleetHub\Agent\remote-helper.log` together with coturn's log.
- `ice_servers=0`: TURN isn't configured.
- Allocations incrementing **twice** in coturn means both peers reached the relay and
  authenticated.
- Test from a genuinely different network. A LAN test succeeds without TURN and proves nothing.
- Self-tests on the machine itself, no browser needed:
  - `TempMonitorAgent.exe --desktop-probe [seconds]` shows which input desktop is active and
    whether the agent can attach to it
  - `TempMonitorAgent.exe --remote-capture-test out.h264 10 [monitor] [fps] [kbps] [encoder]`
    writes a playable clip straight from capture + encode
