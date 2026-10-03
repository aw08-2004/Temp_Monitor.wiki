# Commands and Terminal

The hub queues **commands** for a machine; its agent pulls, executes and reports results. Core
logic is in `hub/fleet.py` / `hub/fleet_web.py`.

## Issuing commands

Requires a signed-in operator holding **`issue_commands`** with the machine **in scope**. There is
no second signature. `run_script` runs arbitrary PowerShell **as SYSTEM**.

> ⚠️ `issue_commands` is the whole perimeter for remote code execution as SYSTEM on the machines
> in scope.

Windows command types include: `restart`, `shutdown`, `rename`, `gpupdate`, `install_app`,
`run_script`, `deploy_package`, the `shell_*` terminal types, `backup_files`, `restore_files`,
remote-session types, `kill_process` and `restart_process`, `wake_machine`, `network_sweep` and
others. **Favorites** are saved scripts reusable across machines.

**CSRF protection is load-bearing:** console endpoints only accept `application/json` bodies,
which a cross-site form cannot produce. The session cookie is `SameSite=Lax` + `Secure`.

## Terminal tab (interactive console)

A real Windows console: a **ConPTY** pseudoconsole running `powershell.exe` or `cmd.exe`, rendered
with xterm.js. Tab completion, Ctrl-C, colour, progress bars and interactive prompts work. Echo
latency is ~250–400 ms.

| | `run_script` | Terminal |
|---|---|---|
| Unit | one script, one result | continuous stream |
| Retention | output kept (capped at 256 KB) | rolling buffer, dropped on close |
| Audit | full script + output + exit code | only *that* a terminal was opened |

- **Sessions outlive the page.** Navigate away and come back, and the shell and its scrollback are
  still there, even from another computer.
- **Up to four consoles** per operator per machine, each in its own tab.
- **Isolation:** a session belongs to one operator. Others with `issue_commands` can open their own
  but cannot watch or type into yours.
- **Cleanup:** closed after 15 min of agent silence or 60 min without the console polling. The
  agent also has a 2 h backstop.
- Needs **agent 3.15.0+**. Older agents fall back to a line-oriented terminal.

What is *typed* is deliberately not stored. A transcript of a SYSTEM console would be a store of
half-typed credentials.

## Processes card

On the machine's Overview tab: every process grouped by name with CPU, memory, owner and PID.
Right-click for **End task** or **Restart**.

- Reading needs `view`; ending or restarting needs `issue_commands`.
- Collapsed by default. No machine samples processes until someone opens the card.
- Each action carries the process **name** as well as the PID, and the agent refuses a mismatch,
  because Windows reuses PIDs.
- Critical processes (`csrss`, `wininit`, `winlogon`, `services`, `lsass`, `smss`, the agent
  itself) and `svchost` are refused.
- **Restart** restarts a single-service host *as that service*. Other processes are relaunched as
  the user who ran them, in their session.

## Files tab (remote file explorer)

Browse volumes and folders, and **Open**, **Download**, **Upload**, **Copy**, **Cut/Paste**,
**Rename**, **New folder**, **Delete**. Gated on `issue_commands`, not `view`, because folder
listings reveal the names of people's documents.

## Command endpoints

Console: `GET /api/fleet/status`, `GET/POST /api/fleet/commands`,
`GET /api/fleet/commands/<id>[/output]`, `/api/fleet/favorites`, `POST /api/fleet/pty` and its
`input` / `output` / `clear` / `close` sub-routes.

Agent: `POST /api/agent/enroll`, `POST /api/agent/heartbeat`, `GET /api/agent/commands`,
`POST /api/agent/commands/<id>/result` and `/output`.
