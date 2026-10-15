# Monitoring and Alerts

## Console layout

The sidebar has three sections, each shown only when it has a link you can use:

- **Fleet**: Dashboard, Devices, Map, Reports, Alerts, Assistant
- **Operate**: Remote, Recordings, Packages, Patches, Events, Fleet tasks, Rules, Watchdogs, Device
  groups, Device policy
- **Administration** (folds away): Audit log, Sharing, Settings, Device provisioning, Onboarding,
  Permission groups, Invite links, Users, Download client

**Ctrl+K** (or the topbar search) finds a device by name, serial, asset tag or OS, or a page by
name.

## Dashboard and Devices

- **Dashboard** (`/`) is fleet-wide: counts, OS mix, live aggregates, activity and ranked
  attention lists.
- **Devices** (`/inventory`) has one row per machine with hardware and asset facts. Each row has a
  menu (Open, Terminal, Files, Network, Wake now, Delete). Tick rows to **wake**, **deploy a
  package**, **report** or **export CSV**.

## The machine page

`/machine/<name>` is a device workspace with tabs: **Overview, Terminal, Backup, Firmware,
Network, Files, Report**, plus a machine switcher that keeps the current tab.

Overview shows live temperature, uptime, agent version, asset tag, serial and model, then:

- **Storage**: a usage tile per volume
- **Cooling**: per-fan RPM and requested duty (flagged when a fan is driven but not turning)
- **History charts**: CPU, memory, disk usage, disk I/O, network, GPU, fan speed, package power,
  temperature, with a day picker
- **All sensors**: the whole LibreHardwareMonitor tree (VRM temps, rail voltages, battery wear…),
  collapsed and only polled while open
- **Processes** card. See [[Commands and Terminal]].

Cards for hardware a machine doesn't have are hidden instead of reading "--".

**While you have a machine page open and in front, that machine reports every second.** Nothing
to enable. The extra detail is kept in history.

### Tuning sampling and retention

- `metrics.report_interval_seconds` (5) and `metrics.sensor_interval_seconds` (10) control the
  normal cadence. They do not affect online/offline status.
- `computer.*_preference` lists choose which CPU temp, GPU sensor, disk and NIC get charted. They
  apply to new readings only.
- `data.retention_days` (30) bounds the readings table. Each metric can have a shorter window
  (`metrics.retention_days_<metric>`; 0 = follow the fleet-wide value).

## Temperature alerts

**A temperature alert is an ordinary rule.** Until hub 1.80.0 the hub judged heat itself with a
rolling average (`hub.high_temp_threshold`, `hub.high_temp_avg_window_seconds`); both settings are
gone, because that was a second alerting engine for something the rules engine already says. A hub
upgraded across that release got a **disabled** rule named *High temperature*, seeded from the old
values (85 °C and 300 s if unset). **Review it and enable it.** Writing your own is `metric.cpu_temp
>= 85` held for 300 seconds, aimed at whichever machines you choose. See
[[Rules and Automation]].

- Rules are evaluated on the hub, whether or not anyone is looking.
- Alerts show on the **Alerts** page, not the Dashboard.
- Alerts **stay until dismissed**. A new occurrence raises a new alert next to the old one.
- Alerts are machine-scoped.

Other alert kinds: duplicate machines sharing a serial while both online, `ad_unmatched` (see
[[Permissions and Access]]), and a watchdog that gave up.

## Grouped alerts and recommended fixes

Alerts on one machine whose time windows overlap are shown as **one bundle**. When a bundle matches
a known cause-and-effect pair **and** the cause came first, the heading names it ("The drive
filled first, and a process on the machine failed after that"). Otherwise the heading only says
the alerts overlap. The hub never guesses a cause.

- **Show what else happened** compares the machine's metrics with its own 14-day baseline
  (median/MAD) and lists Windows events collected in the same window.
- **Suggest a fix** (when AI is configured) writes a suggestion from hub-supplied figures. A script
  in a suggestion can be saved to the library **switched off**. Nothing is ever run from a
  suggestion.

## Audit log

`/audit` lists every operator action. Entries have a level: `info`, `notice` or `security`.
`view_audit_log` shows info + notice, and `view_security_audit` adds security entries (filtered
in SQL, so withheld rows never reach the browser). Search by actor, action or target, and filter
by level and date.
