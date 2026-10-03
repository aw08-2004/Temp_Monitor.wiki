# Rules and Automation

## Rules engine

**Rules** (Operate → Rules) are conditions over machine data plus what to do when they match.
Logic is in `hub/rules.py` / `hub/rules_web.py`.

### Variables

Everything the hub knows about a machine is a flat namespace of **named, typed, age-stamped**
variables, for example `sys.uptime_days`, `disk.c.free_gb`, `metric.cpu_load_pct`, BIOS values, AD
facts, operator-defined **custom fields**, and event counters like `event.id_4625.count`. The
catalog is served at `GET /api/rules/variables`, and the editor builds its fields from it.

### UNKNOWN is a third truth value

A variable that was never reported, or is older than its source's `max_age`, is **UNKNOWN**, not
false or zero. Any comparison with UNKNOWN is UNKNOWN, and **a rule fires only on TRUE**. This stops
`disk.c.free_gb < 10` firing on every machine that never reported a disk.

Event counters are UNKNOWN when no subscription covers the event id, when the machine has never
reported events, when its last report had an error or was truncated, or when it hasn't reported
since the subscription was added.

### Targets and actions

Rules target `all`, named `machines`, an `ad_ou`, a custom `field` value, or a device `group`.
Actions include raising alerts and sending commands with real, validated parameters. Some commands
can never come from a rule, including `update_bios`, `wipe_device`, `kill_process` /
`restart_process`, and the terminal, remote-session, wake and discovery commands
(`RULE_FORBIDDEN_COMMANDS` in `hub/rules.py`).

**Permissions:** `manage_rules` to write rules. A rule that sends commands also needs
`issue_commands`. The author's scope is pinned when the rule is saved.

## Scripts library

A **Scripts** tab beside Rules stores reusable PowerShell scripts that rule actions (and AI
suggestions) can reference. A script saved from an AI suggestion is **switched off** until someone
reads it and enables it.

## Device groups

A **device group** (`/device-groups`) is a saved, named target filter: named PCs, an AD OU, a custom
field value, or every PC.

- Rules can target a group (resolved at evaluation time).
- The Packages deploy dialog can **Add a group** (a snapshot of its current in-scope members).
- Devices can be filtered by group.
- Writing needs `manage_device_groups`, and the writer's scope must cover every PC the group
  resolves to. Using a group needs only `view`.
- A group that a rule targets cannot be deleted.

## Self-healing watchdogs

The `/watchdogs` page. A watchdog watches a **Windows service** on a set of machines and the agent
restarts it if it stops, checking every 30 s.

- The agent receives **desired state** (`service`, `grace_seconds`, `max_restarts`,
  `window_seconds`), never a condition. Rules are only evaluated on the hub.
- **Flap protection:** after `max_restarts` attempts inside `window_seconds`, the watchdog gives up
  and escalates to a human (`given_up`). It resumes on its own once the attempts age out.
- Writing a watchdog needs **`manage_rules` and `issue_commands`**.

## AI assistance

Off by default (**Settings → AI**). Uses any **OpenAI-compatible chat completions** endpoint,
including hosted providers, Ollama, vLLM and LM Studio. One provider, one audit trail.

- **Rule drafting:** describe a rule in plain language. The model returns an expression that the
  normal parser validates, and the hub shows a canonical summary. **Nothing reaches the fleet
  without an operator committing it.**
- **Machine panel, fleet query and daily summary:** answers come with the hub's own figures shown
  underneath, so a wrong claim is easy to spot.
- Only an **allow-list** of non-identifying text variables is sent. Machine names are withheld unless
  `ai.send_machine_names` is enabled.
- **Suggest a fix** on alert bundles. See [[Monitoring and Alerts]].
