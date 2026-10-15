# Android Devices

Hub features for managed Android phones and tablets. The agent itself is described on
[[Android Agent]].

> **Status:** the hub side is built. The Android features below **have not yet been exercised on
> hardware** beyond enrollment, telemetry and basic commands. See the hardware-validation table in
> [ROADMAP.MD](https://github.com/aw08-2004/Temp_Monitor/blob/main/ROADMAP.MD).

## Provisioning (device owner)

The **Device provisioning** page (`manage_settings`). Upload the signed APK and scan the QR code on a
**factory-reset** device's setup wizard.

- Device-owner status can only be granted at setup, never added later. A mistake in the payload
  means re-wiping the device. That is why the hub **refuses to build a partial payload**.
- The hub **hosts the APK** at a random-token URL (the one unauthenticated route) and **derives the
  signing-certificate checksum** from the APK itself.
- Re-uploading or removing the APK creates a new token, so old printed codes stop working.
- The QR contains the hub URL and the **enrollment secret**. Treat a photo of it like the secret
  itself. Every fetch is audited. Wi-Fi credentials are deliberately not included.

## App inventory

The **Installed apps** section on the machine page lists every package with its label, version
and state (as reported by the device). System apps are hidden by default. Read-only (`view`).

## App policy (Device policy page)

- **Blocklist**: suspend these apps. **Allowlist**: suspend everything else.
- Multiple blocklists combine; multiple allowlists **intersect**.
- Apps are **suspended**, not hidden. The device shows "paused by your organisation".
- The launcher, settings, dialer, emergency app and the agent itself can never be suspended. The
  agent enforces this itself.
- **Saving requires a preview** showing which packages are affected on which devices.
- **Dead-man switch:** a device that hasn't heard from the hub for `policy.max_age_seconds`
  (7 days) lifts every restriction on its own.
- Writing needs `manage_device_policy`.

## Blocked hours and screen-time budgets

Also on the Device policy page, under **Schedules**:

- **Blocked hours**: days + time span, for named apps or the whole device. An end time earlier than
  the start runs past midnight.
- **Daily budget**: minutes per day for an app or the whole device.
- The **device evaluates rules itself** every minute, even without a hub connection.
- Budgets need **usage access**, which someone must grant on the device. Without it the console says
  so instead of showing zeroes.
- There is deliberately **no fleet-wide usage view**. Usage retention: `data.usage_retention_days`
  (14).

## Locate

> Locating only works with Android agent 0.3.0 or later (not yet released). Earlier agents never ask
> for the location permission, so a locate on them always answers that it has not been granted.

On demand only, with no background tracking. Needs its own capability, **`locate_device`**, separate
from `issue_commands` so that being able to reboot a PC doesn't mean being able to find an employee.

- The device **shows a notification naming the operator** every time, even when it has no fix.
- Three outcomes: a position, an answer without a fix (with the reason), or no answer. Stale fixes are
  labelled.
- Uses the framework `LocationManager`, not Google Play Services.
- The **Map** page plots devices with their accuracy radius. Tiles come from `map.tile_url`, which
  you can point at your own tile server.
- Retention: `data.location_retention_days` (30).

## Lock and wipe

**Lock and wipe** card on the machine page; needs `wipe_device`.

- **Lock** is one click and can be undone by the user's PIN.
- **Wipe** is a factory reset with no undo. It requires a second button, the **machine name typed
  exactly** (checked on the server, case-sensitive) and a confirmation.
- Factory-reset protection is cleared by default (right for company devices). You can choose to keep
  it.
- The request is audited **before** the command is sent, because a wiped device never reports back.
- Wipe cannot be sent through the generic command endpoint, saved as a favorite, or issued by a rule.

## Messages

`show_message` puts a notice in front of whoever has the device and reports which button they
pressed, so a rule can act on the answer. On a phone it is a heads-up notification with up to three
buttons (swiping it away reports *dismissed*; a message with no timeout waits an hour), and it needs
agent 0.3.0 or later. Earlier agents answer "not implemented".
