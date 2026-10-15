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

## When WebRTC cannot connect: the hub relay

If the connection fails, or has not formed twenty seconds after the agent's offer, the viewer asks
the hub to carry the session (hub 1.141.0, agent 3.42.0). The agent POSTs its already-encoded
frames to the hub over HTTPS and the browser long-polls and decodes them. The pill reads **Live
(via hub)** and every switch writes a `remote_session_relay` audit row. It is slower and costs hub
bandwidth, and the hub sees the picture rather than encrypted media. Turn it off under **Settings →
Remote Control → Fall back to relaying through the hub**. It is not offered for a borrowed machine
or an agent older than 3.42.0. A dead relay is still worth fixing.

## On a phone

The Remote page works from a phone (hub 1.150.0). **Fullscreen** works on iPhone Safari too (the
viewer is pinned over the page). Touch drives a **virtual cursor**: one finger moves it, a tap clicks
where the cursor is, two fingers right-click, hold then drag moves a window; pinch zooms the picture
and two fingers pan it. Scrolling the remote PC and a phone keyboard are not built, and it has not
yet been tried on a real iPhone.

## Session recording

The **Record** button in the viewer records the screen (video only, never keystrokes) with
`remote_control` and only for the operator who opened the session. Needs agent 3.43.0 or later.

- **Never silent.** The PC shows a red **Recording Screen** badge for the whole recording, including
  on the lock and logon screens, and the hub stores no video until the agent confirms the badge is up.
- A **reason is required** and is audited. Recordings last **ten minutes**, with a countdown and
  **Extend 10 minutes** in the last minute.
- A user switch, sign-in or sign-out starts the **next part** by itself (hub 1.149.0).
- Recordings live under `<hub install>\data\<your email>\recordings\` (override with
  `HUB_RECORDINGS_DIR`), are kept until the owner deletes them, and can be shared with permission
  groups and named people from the **Recordings** page. Watching is audited too.

## Debugging a session that won't connect

- Read `C:\ProgramData\FleetHub\Agent\remote-helper.log` together with coturn's log.
- `ice_servers=0`: TURN isn't configured.
- Allocations incrementing **twice** in coturn means both peers reached the relay and
  authenticated.
- Test from a genuinely different network. A LAN test succeeds without TURN and proves nothing.
- Self-tests on the machine itself, no browser needed:
  - `FleetHubAgent.exe --desktop-probe [seconds]` shows which input desktop is active and
    whether the agent can attach to it
  - `FleetHubAgent.exe --remote-capture-test out.h264 10 [monitor] [fps] [kbps] [encoder]`
    writes a playable clip straight from capture + encode
  - `FleetHubAgent.exe --recording-badge-test 30` shows the recording badge for 30 seconds
  - (`TempMonitorAgent.exe` on a PC that has not been re-installed since 2026-10-13)
