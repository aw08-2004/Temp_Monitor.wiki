# Inventory and Security

## Device reports

Everything the hub knows about one PC on one printable sheet:

- The machine page's **Report** tab → **Open printable sheet** (`/reports/machines/<machine>`)
- **Reports** (`/reports`): a summary table for a device group, a search, or rows ticked on Devices
- **Software catalog**: every program and version across visible machines, with counts

Reports render **stored** data and never query the machine, so a sheet for a PC that has been
offline for a week still works. Empty sections say why ("Waiting for a newer agent on this
machine", or not yet collected).

**Exports:** full JSON, or CSV per section (`summary`, `software`, `patches`, `network`,
`volumes`). An unreported count is **blank**, not 0. Cells that look like formulas are prefixed with
`'`.

**Installed software** comes from the registry's Uninstall keys (64- and 32-bit, plus each
signed-in user's hive), re-read hourly and after deployments. `Win32_Product` is deliberately not
used, because querying it triggers MSI repairs.

**Generative AI apps** lists installed software matching the **Generative AI watch list**
(Settings → Endpoint Security). It only flags; nothing is blocked.

## Security posture

A card on the machine Overview, a table on the sheet, and a fleet table on Reports. Each check is
**Passed**, **Failed** or **Unknown** (with a reason) and is labelled with its CIS Controls v8.1
IG1 safeguard.

| Check | CIS |
|---|---|
| Antivirus running | 10.1 |
| Antivirus signatures current | 10.2 |
| AutoRun and AutoPlay off | 10.3 |
| Firewall on for every profile | 4.4, 4.5 |
| Screen locks when idle | 4.3 |
| Default accounts disabled | 4.7 |
| Only sanctioned administrators | 5.4 |
| Drives encrypted | 3.6 |
| Secure Boot on / TPM ready | — |

Thresholds are under **Settings → Endpoint Security** (signature age 7 days, idle lock 900 s,
allowed local admins). Needs **agent 3.39.0+**. Nothing here changes a machine.

## BitLocker key escrow

Agents escrow BitLocker recovery passwords to the hub (agent 3.37.0+; needs `BACKUP_MASTER_KEY`).
Encryption **status** is visible with `view`. **Reading a recovery password** needs
`read_recovery_keys`, and every read is audited at security level. Passwords are kept in a sidecar
file encrypted under the backup master key, never in the database, so they are never included in hub
database backups. A key is never deleted because a machine stopped reporting it.

## Event logs

The **Events** page shows Windows event records across the fleet, e.g. *is someone brute-forcing
an account?* (4625 on the Security channel, everywhere, with a count).

- **Only subscribed events are collected.** A subscription names a channel and optionally event
  ids, levels and a provider. With no subscriptions, nothing runs.
- **Repeats are counted.** Identical records within five minutes share one row with a `count`.
- **Nothing is back-filled.** Collection starts when the subscription is created.
- Retention: 14 days by default, plus a per-machine row cap.
- Reading is `view` + scope. Managing subscriptions is `manage_settings`.
- Rule variables: `event.count`, `event.critical_count`, `event.error_count`,
  `event.warning_count`, `event.id_<N>.count`. See [[Rules and Automation]].

## Network discovery

The **Subnet discovery** card on a machine's Network tab: what else is on that machine's network.

- The **sweep runs on the managed machine** using **ARP** (Windows PCs ignore ping by default).
- You can only pick a subnet the machine already reported being on, so it cannot be aimed at other
  networks. On demand only.
- Results are classified as **This PC**, **Managed** (MAC known to the hub) or **Not managed**.
  Classification happens at read time, so it stays current as machines enroll. Under each MAC the
  card names the **maker of the network card** from an IEEE registry snapshot committed with the
  hub (`python tools/refresh_oui.py` rebuilds it); a device-chosen address is labelled **Private
  address** instead.
- Discovered devices are never enrolled, alerted on, or sent commands.
- Reading needs `view`. Running a sweep needs `issue_commands`. Every sweep is audited.

## Machine capabilities

Agents can report what they support (`platform`, `features`, `supported_commands`). The hub refuses
commands a machine says it cannot run, schedulers skip those machines, and machine pages hide tools
the device has said it can't answer. A machine that reports nothing is **unknown**, never
incapable.
