# Packages and Patching

## Package deployment (PDQ-style)

Define an installer once, then aim it at machines and watch it land. UI at `/packages`; logic in
`hub/packages.py`, agent side in `DeployPackageExecutor.cs`.

### A package is a recipe plus payloads

A **payload** is either a file uploaded to the hub (stored content-addressed by SHA-256 under
`logs/packages/`) or an external reference: a **winget id**, an `https://` URL, or a UNC path.

A **single-command** recipe is a command line (`{file}` = the payload), a timeout, accepted exit
codes and a detection rule.

A **multi-step** recipe (agent 3.22.0+) is an ordered list of steps:

| Step | Does |
|---|---|
| `run` | Run an executable with arguments (MSI, `setup.exe`) |
| `powershell` | Run an inline script as SYSTEM |
| `winget` | `winget install --id …` |
| `extract` | Unzip into a folder later steps can use |
| `pnputil` | Stage and install a folder of `.inf` drivers |

Payloads are named slots: `{drivers}` is the payload named `drivers`, `{work}` is the attempt
directory. A variable nothing provides is refused **when the package is saved**. MSI product codes
like `{90160000-…}` pass through untouched.

### Success = exit code **and** detection

Silent installers often exit 0 having done nothing. Every package therefore also has a
post-install check: a file exists, a registry value exists (optionally exact), or a product
appears in installed programs at or above a version. Anything the agent cannot evaluate counts as
**not detected**.

### Trust

The hub computes the SHA-256 of uploads itself, and the agent re-verifies before executing.
Installs run in a SYSTEM-owned per-attempt directory under `%ProgramData%`, deleted afterwards.
`extract` refuses entries that would escape that directory.

### Scheduling

A deployment has one row per target. The scheduler turns a due target into an ordinary
`deploy_package` command. Offline machines cost one expired command and a backoff. Retries are
per machine (3 attempts by default, backoff doubling from 15 min), and deployments can have a
window (not before X, give up after Y).

**Authorization:** `deploy_packages` + every target in scope. If **any** target is out of scope,
the whole request is refused.

> **HTTP 413 on upload is your reverse proxy, not the hub.** nginx defaults to 1 MB. See
> [[Installation]].

## Patch management (OS + third party)

The Patches page answers "is this fleet patched?". Patching reuses the package engine with a
vendor catalog.

- **Inventory**: Windows agents report OS and driver updates via the Windows Update COM API, and
  third-party updates via `winget upgrade`, change-only on the heartbeat. Linux agents report
  `apt`/`dnf` updates but do not install them.
- **Approvals are fleet-wide per update.** Auto-approval of security/critical updates is a
  setting, not the default.
- **Maintenance windows** carry a scope (every PC, or a named list), days, a start time and a
  duration, and a reboot policy: `never`, `if_required` (default) or `always`.
- **Success is confirmed by re-reading inventory** after the reboot, never by an exit code. A run
  can stay in `rebooting` for up to a day.
- **Emergency push** ignores every window.
- Reading patch status is `view`. Approving, scheduling and pushing need **`manage_patches`**.
- Inventory retention: `patches.inventory_retention_days` (30).

## BIOS settings and firmware

The machine page's **Firmware** tab, plus fleet-wide actions under **Fleet tasks**.

- There is no cross-vendor BIOS API. The agent uses the **Dell, HP and Lenovo** WMI interfaces
  that ship on a stock vendor image, with **no vendor CLI** to install first (a Dell tries the
  stock-image provider, then Dell Command | Monitor).
- Hardware without a manageable BIOS (whitebox, VM) reports **unsupported**, which is shown
  separately from **failed**.
- **Reading** settings is `view`; forcing a re-read is `issue_commands`. **Changing settings and
  flashing firmware** need `manage_firmware`. A failed flash can brick a machine, so it is its own
  capability.
- A change is confirmed by **re-reading the attribute** (*applied*, or *pending a restart*). A flash
  is confirmed by the BIOS version the machine reports after its restart, and the agent suspends
  BitLocker for it and records that.
- Wake-on-LAN usually needs a BIOS setting first. See [[Wake-on-LAN]].
