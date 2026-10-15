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
Actions: raise an alert, send a command (real, validated parameters), run a saved script, show a
message on the PC (the answer can lead to further actions), snooze, call a webhook, or send an
email. A rule can also read a registry value, file version or WMI property through a **probe**
(script probes are off until allowed). Some commands
can never come from a rule, including `update_bios`, `wipe_device`, `kill_process` /
`restart_process`, and the terminal, remote-session, wake and discovery commands
(`RULE_FORBIDDEN_COMMANDS` in `hub/rules.py`).

**Permissions:** `manage_rules` to write rules. A rule that sends commands also needs
`issue_commands`. The author's scope is pinned when the rule is saved.

> **Two switches in Settings → Rules decide whether rules act at all.** *Let rules run their
> actions* is on; *Let rules send commands to PCs* is **off by default**. With the first off, a rule
> still evaluates and records what it would have done. A rule that does nothing on a fresh hub is
> usually the second switch. Rules are also clamped to a ceiling of PCs per pass and a minimum gap
> between commands from one rule.

## Scripts library

A **Scripts** tab beside Rules stores reusable scripts (PowerShell, `cmd`, `bash` or `sh`) that
rule actions can reference by name. The body is read **when the rule fires**, so editing a script
changes every rule that uses it, and deleting one a rule references is refused. Writing or reading
a body needs `issue_commands`. A script saved from an AI suggestion is **switched off** until
someone reads it and enables it.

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

- **Suggest a fix** on alert bundles: the figures come from the hub and only the wording from the
  model. See [[Monitoring and Alerts]]. Only an allow-list of non-identifying text is sent, and
  machine names are withheld unless `ai.send_machine_names` is enabled.
- **The assistant** (sidebar → Assistant, switched on separately with *Show the assistant*, off by
  default) is one conversation, pinnable beside every page. It can read anything you can and act
  **as you, with exactly your permissions**. Rule drafts and small writes happen at once; anything
  that changes a machine or access becomes a **card** you must Confirm (cards expire after 10
  minutes; a wipe also asks for the machine's name). Each conversation has a mode: **Ask** (default),
  **Auto** (the AI judges each action as routine or critical) or **Bypass**.
- **The assistant sends real machine names and what it reads to the provider.** Recovery keys, API
  keys, device tokens, the terminal and recordings are never reachable. Conversations are private to
  you and deleted after 30 days.
- With *Let the assistant use the internet* on (off by default) it can look up software and build a
  package for you (`deploy_packages` needed). It never deploys what it builds.
