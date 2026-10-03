# Android Agent

`agent-android/`: a C#/.NET (`net10.0-android`) agent for managed phones and tablets, on its own
version line (0.2.x stable). For the hub-side features, see [[Android Devices]].

It is split into two projects:

| Project | Role |
|---|---|
| `FleetHubAgent.Core` | Plain `net10.0`: protocol, loops, dispatcher. Tests run on any workstation |
| `FleetHubAgent.Android` | Foreground service, sensors, identity, managed config, setup screen |

## What it does

| | |
|---|---|
| Telemetry | Temperature (usually the **battery** temperature), memory, storage, battery, CPU load where allowed |
| Identity | Model, manufacturer, Android version. `serial_number` is the SSAID, not a hardware serial |
| Commands | `rename`, `locate_device`, `lock_device`, `wipe_device`, `show_message` |
| App inventory | Installed packages with their state, change-only |
| App policy | Suspends and un-suspends packages, and reports any it couldn't. Lifts everything if the hub goes silent |
| Schedules | Blocked hours and daily budgets, enforced on the device |
| Usage | Foreground seconds per app per day (only if usage access was granted) |
| Self-update | Ed25519-signed manifest, installed using device-owner privileges |
| Capabilities | Reports supported commands so the hub never queues a script or backup to a phone |

Offline buffer: up to 1000 reports, flushed oldest-first on reconnect.

## Install

There is no `curl | bash` for Android.

- **By MDM (scales):** push the APK and a managed configuration with `hub_url` and
  `enrollment_secret`. `machine_name` and `asset_tag` are optional.
- **By hand (pilot):** sideload the APK, open it once, and enter the hub URL and enrollment secret.
- **Fully managed (device owner):** QR provisioning from a factory reset. See [[Android Devices]].

Common reasons a device stops reporting:

- **Battery optimisation** freezes the app. Grant the exemption (the setup screen has a button, or
  use your MDM).
- A missing notification permission (Android 13+) hides the status notification but doesn't stop
  the agent.

## Signing

The release keystore is **fleet state**. Every update must be signed with the same key, so losing it
means re-provisioning every device. See `signing.props.example` and
[agent-android/README.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/agent-android/README.md).
