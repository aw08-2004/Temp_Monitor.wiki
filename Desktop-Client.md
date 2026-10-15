# Desktop Client

`app/`: the native FleetHub client, built with **Flutter**. Version 1 targets **Windows desktop**;
Android and iOS are planned as additions.

**What v1 does:** fleet list, machine detail, open alerts with Windows toast notifications,
Wake-on-LAN, and saved commands as quick actions. Console administration (settings, users,
permission groups, firmware) stays in the browser and **cannot** be granted to a device.

> Status: **1.0.0** is the stable release and **1.1.0** (one instance per logon session) is on the
> beta channel. The client has not yet been tested against a live hub (roadmap #11).

## How it talks to the hub

Plain HTTPS JSON against existing hub endpoints, authenticated with a bearer **device token**. It does
not use Socket.IO or the session cookie. It polls `/api/machines` every 10 s.

## Pairing

There is no password field. The hub only signs people in through OIDC, so pairing uses the RFC 8252
native-app flow:

1. The app listens on `127.0.0.1` on a free port.
2. It opens the **system browser** at `<hub>/app/pair?...`.
3. You sign in normally and confirm the device and what it may do.
4. The browser redirects back to the app with a one-time code, which is exchanged for the token.

A copy-paste code path exists for when the app can't listen locally. The token is stored with DPAPI,
tied to the Windows user.

Users can download the client from **Administration → Download client** in the console.

## Behaviour

- Closing the window **hides it to the tray**. Launching it again brings up the running instance;
  only one instance runs.
- Update check once per launch against the hub's **signed** client manifest
  (`<hub>/download/manifest.json` + `.sig`). It **asks and never installs**, and "Skip this version"
  is per version.

## Build

```bash
cd app && flutter create --platforms=windows .
git checkout app/windows/runner      # restore the five tracked runner files
flutter pub get && flutter test
flutter build windows --release
```

> Don't skip the `git checkout`. `flutter create` overwrites the single-instance guard and version
> info with boilerplate, and the build still succeeds. `release_client.py` refuses to release in
> that state.

## Release

```bash
python release_client.py                       # interactive: pick the version
python release_client.py --set-version 1.2.0
```

This keeps `app/lib/version.dart` and `app/pubspec.yaml` in sync, builds, and signs the client
manifest.
