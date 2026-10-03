# Troubleshooting

## A machine shows "Online, not enrolled"

It is posting telemetry but has no agent identity, so **every command silently does nothing**.
Usual cause: the agent was installed without `AGENT_ENROLLMENT_SECRET`, or with the wrong one.
Re-run the installer with the correct secret. A **revoked** agent also shows as not enrolled.

## A deleted machine never comes back

Agents re-enroll automatically when the hub answers `401 reason: unknown` (hub 1.112.0+). Older
agents keep a stale `agent.json` under `%ProgramData%\FleetHub\Agent`. Uninstall and reinstall the
agent (the uninstaller removes it).

## The hub doesn't pick up a new release

- Was `HUB_VERSION` bumped, and is it strictly higher than the running one?
- Is it exactly `X.Y.Z`? A suffix like `-rc1` parses as nothing, and updates stop silently.
- Is `HUB_AUTO_UPDATE=1` / `hub.auto_update` on? If not, use **Update now** in the sidebar.
- After a merge of parallel branches, check the bump wasn't lost.

## Agents don't update

- Was the manifest **signed**, and committed together with its `.sig`?
- Did anything rewrite line endings on the manifest or `.sig`? (`.gitattributes` must keep `-text`.)
- Is the new version strictly higher than every installed one?
- Is the machine pinned to the beta channel, or "ahead of stable"?
- Check `%ProgramData%\FleetHub\Agent\companion.log`.

## A new release won't start

- **Agent:** the previous binary is kept as `TempMonitorAgent.exe.old` until the new one has reported
  once. Rename it back.
- **Hub:** the previous tree is kept as `hub.prev` next to `hub/`. Stop the service, swap the
  directories back, and start it.

## Package upload fails with HTTP 413

Your reverse proxy rejected it before the hub saw it (nginx defaults to 1 MB). Raise
`client_max_body_size` above `deploy.max_upload_mb`. IIS: `maxAllowedContentLength` and
`maxRequestLength`. Cloudflare free plans cap at 100 MB.

## Remote session is black or won't connect

| Symptom | Likely cause |
|---|---|
| Black screen, "No display outputs" | Headless machine. Install the virtual display driver |
| Black screen on a machine administered over RDP | Wrong session. Use the **Session** picker or Auto |
| Agent logs `ice_servers=0` | `REMOTE_TURN_SECRET` not set on the hub |
| Every TURN allocation fails with 401 | Hub and relay secrets differ |
| Works on LAN, fails remotely | TURN not reachable. Test from a really different network |
| `peer connection state: failed` with a Docker relay on Windows | Use the WSL relay from `install.ps1` instead |

Logs: `C:\ProgramData\FleetHub\Agent\remote-helper.log` and coturn's log. See [[Remote Control]].

## Can't sign in (403 at callback)

The email must be in `ALLOWED_EMAILS`, in a permission group, or in a mapped directory group. Entra
may not send an `email` claim. `preferred_username` / `upn` are accepted only if they look like
addresses. Accounts in more than ~200 Entra groups must be granted by email.

## Backups can't be decrypted after moving the hub

The new hub generated a new master key. Use **Fleet tasks → Backup → Use an existing key** to import
the old one. See [[Backups]].

## Wake-on-LAN says `no_relay` or `no_answer`

`no_relay`: no awake managed machine on that subnet (expected at night). Enable `wake.hub_broadcast`
if the hub shares the subnet. `no_answer`: check the Network tab's diagnosis (Fast Startup, NIC
wake settings, BIOS WoL), then use **Fix wake settings**.

## Linux box: installs fine but takes no commands

It was installed without the enrollment secret. Re-run `install.sh` with `--secret`.

## Android device goes offline after a few hours

Battery optimisation froze the agent. Grant the exemption on the device or through your MDM.
