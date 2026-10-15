# Permissions and Access

Signing in is the first gate. **What you can do after that is the second**, and it is enforced on
the server for every endpoint. Hidden buttons in the UI are only presentation.

## Break-glass: `ALLOWED_EMAILS`

Addresses in `ALLOWED_EMAILS` get **every capability over every machine**, bypassing groups. That
list bootstraps the first admin and is the safety net if group configuration breaks. The hub
refuses to start with it empty.

> ⚠️ Adding an address to `ALLOWED_EMAILS` is equivalent to granting domain admin. Keep the list
> as short as possible, keep those accounts on MFA, and put everyone else in a permission group.

## Permission groups

Administered at `/permissions`. A **permission group** has a set of capabilities and a **machine
scope**. Operators get the union of every group they belong to.

Machine scope is one of:

- **`list`**: an explicit list of machines
- **`all`**: the whole fleet
- **`ad_ou`**: machines in one or more Active Directory OUs (nested OUs included)

### Capabilities

| Capability | Grants |
|---|---|
| `view` | See machines in scope, their history and command results |
| `view_audit_log` | Read the audit log (info + notice levels). **Not** machine-scoped |
| `view_security_audit` | Additionally see security-level audit entries. Does nothing alone |
| `issue_commands` | Run scripts, restart/shutdown/install, terminal, files. **Code execution as SYSTEM** |
| `remote_control` | Start a remote view/control session, and record one |
| `deploy_packages` | Schedule software deployments |
| `manage_backups` | Configure backups and trigger restores (deliberately fleet-wide) |
| `manage_firmware` | Change BIOS settings and flash firmware |
| `manage_patches` | Approve updates, schedule maintenance windows, emergency pushes |
| `read_recovery_keys` | Read escrowed BitLocker recovery passwords (every read audited) |
| `locate_device` | Ask an Android device where it is |
| `manage_device_policy` | Write app block/allow lists and screen-time schedules |
| `wipe_device` | Lock and factory-reset a managed device |
| `manage_rules` | Create and edit rules and watchdogs (a rule that sends commands also needs `issue_commands`; the Scripts library needs `issue_commands` alone) |
| `manage_device_groups` | Create/edit/delete saved device groups |
| `manage_onboarding` | Create and revoke one-time onboarding codes |
| `manage_settings` | Hub settings; delete/merge machines, pin sensors, dismiss alerts |
| `manage_users` | Edit the registered-users directory (profiles, not access) |
| `manage_permission_groups` | Create and edit groups, so effectively grant anything |

Deleting a device with **Also uninstall the agent** ticked needs `issue_commands` as well: it runs a
SYSTEM task on the PC.

**Machine routes need both gates**: the capability **and** the machine in the caller's scope.
Reads are scoped too, so an operator never sees machines outside their scope in lists.

## Invite links

**Permission Groups → Invite Links** (`manage_permission_groups`) creates a link that adds whoever
signs in through it to the chosen groups.

- Bounded by **number of uses** (distinct people), **expiry** (1, 7 or 30 days, or never; 7 by
  default) and optionally a list of allowed addresses.
- Shown **once**, because only its hash is stored.
- Can never grant more than the creator holds, and never grants break-glass.
- **Revoke** stops a link and keeps the record of who joined. Neither revoke nor delete removes
  anyone's access. To do that, remove them from the group.

## Directory groups (OIDC claims)

A permission group can name **directory groups** (Entra object IDs, AD DNs, plain names) instead
of listing emails. Anyone whose sign-in carries a matching `groups`, `roles` or `wids` claim gets
the group.

- Matching is exact and case-insensitive. `CN=Hospital` will not match `CN=Hospital IT`.
- The group editor lists the tokens your own sign-in carried. Click one to add it.
- **Membership is read at sign-in.** Removing someone from a directory group takes effect at their
  next sign-in, not immediately.
- For Entra, add a **groups claim** to the app registration. Past ~200 groups Entra sends a Graph
  pointer instead, which FleetHub does not follow. Grant those accounts by email.

## Active Directory sync

Optional and off by default. When enabled, the hub binds to a DC over **LDAPS** with a read-only
account and reads computer objects, so machines gain their DN, OU, GUID, owner and AD OS. This is
what powers OU-scoped groups.

| Setting | Example |
|---|---|
| `directory.enabled` | off by default |
| `directory.server` | `ldaps://dc1.corp.local` |
| `directory.base_dn` | `OU=Computers,DC=corp,DC=local` |
| `directory.bind_dn` | read-only service account |
| `directory.sync_interval_minutes` | 60 |
| `directory.computer_filter` | `(objectClass=computer)` |

The bind password goes in `.env` as `DIRECTORY_BIND_PASSWORD`. Requires `ldap3`. Press **Sync now**
after configuring to diagnose a bad bind in seconds.

- Nothing is written to AD, and AD never creates machine records.
- A managed machine with no computer object raises an `ad_unmatched` review alert.
- Plain `ldap://` is refused by default. Searches are always paged.

> ⚠️ OU-based access changes at the next sync (hourly by default), not instantly. For urgent
> revocation, edit the group.

## Audit log

Every command, deployment, merge/delete, permission or setting change, backup key action and
remote session is appended to `audit_log`. Entries are never rewritten or pruned. Commands record
the operator's email and the **full parameters, including script text**. With command signing
removed, this trail is the accountability control.

## Device tokens

The [[Desktop Client]] pairs via the system browser and receives a bearer **device token** scoped
to what the operator approved. It is never upgraded to a session cookie, and `manage_settings`,
`manage_users`, `manage_permission_groups` and `manage_firmware` cannot be granted to a device.
The token holds a subset of its owner's capabilities, intersected live on every request, and
expires after `hub.device_token_lifetime_days` (90) of not being used.
