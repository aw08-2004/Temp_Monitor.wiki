# Versioning and Releases

Five version lines ship from this repo independently. Each drives a real updater that compares
numbers, so **a version mistake either reaches real machines or silently reaches none of them.**

| Line | Declared in | Compared by |
|---|---|---|
| Hub | `HUB_VERSION` in `hub/app.py` | hub self-updater, against `main` |
| Windows agent | `AgentConfig.Version` **and** csproj `<Version>` | `SelfUpdater`, against the signed manifest |
| Linux agent | its `AgentConfig.Version` **and** csproj | its own signed manifest |
| Android agent | `AgentConfig.Version` **and** both csproj files | its own signed manifest |
| Client | `app/lib/version.dart` **and** `app/pubspec.yaml` | `updater.dart`, against the signed client manifest |

The three agent lines are **not comparable** with each other. The hub tells them apart by the
`platform` each machine reports. The Linux and Android lines are free to number themselves, but
**must stay below 3.0.0**: the console's `MIN_*_AGENT` gates compare versions numerically, and both
`release.ps1` scripts refuse 3.x.

## Format rules

- **Exactly `MAJOR.MINOR.PATCH`**: three numeric parts with no suffix. No `-rc1`, no `+build`,
  never two or four parts. `parse_hub_version()` only matches digits and dots, so a suffix parses
  as `None` and **the hub silently stops discovering updates fleet-wide**.
- **Strictly increasing. Never reuse or lower a number.** Every updater asks "is the other side
  *strictly* newer?". A repeated or lower number doesn't roll anything back. Nothing happens
  anywhere, even though the release looks shipped. This has happened twice.
- **The two-file pairs must match.** Change them only with the release scripts.

## What each digit means

- **MAJOR**: an upgrade that breaks a running deployment (a wire change old agents can't survive,
  a required manual `.env` edit, an irreversible migration, removing an external API). For the
  Windows agent, MAJOR also names the train: `2.x` was the Python companion, `3.x` is the C# agent.
- **MINOR**: a new capability or user-visible behaviour change, including removing UI. **For the
  agent this has teeth:** the hub hardcodes the minor a feature arrived in
  (`MIN_PTY_AGENT = '3.15.0'`, `MIN_PROCESS_AGENT = '3.24.0'`, `MIN_FILES_AGENT`,
  `MIN_DISKUSAGE_AGENT`, …). Those constants are a compatibility API, so anything the hub might gate
  on needs a minor bump. Features whose hub half can tell by itself that an agent has not answered
  (a state row that does not exist yet) need no constant.
- **PATCH**: everything else, including fixes, polish and (hub only) a bump just to trigger a deploy.

## When to bump

- **Hub: on every push to `main` that touches `hub/`.** Without a bump, deployed hubs never update.
  Docs-only and tests-only pushes need no bump.
  > Parallel branches can lose a bump on merge, because both sides edited the same line and git keeps
  > the higher value. Check `HUB_VERSION` after merging.
- **Agents and client: only when cutting a release**, using the scripts:

  ```
  agent/release.ps1 -Version <next>       # agent-linux/ and agent-android/ have their own
  python release_client.py --set-version 1.2.0
  ```

  Unreleased source on `main` keeps the old number. The repository's `ROADMAP.MD` lists, under
  *Owed locally*, what is merged and not yet in a release.
- **Release notes:** one file per release, in the release-please layout, beside each agent
  (`agent/release-notes/`, `agent-linux/release-notes/`, `agent-android/release-notes/`) and for every
  published hub image in `deploy/docker/release-notes/`.
- **A container hub's version is its image tag** (`ghcr.io/aw08-2004/temp_monitor-hub:X.Y.Z`); the
  workflow refuses a tag that already exists.

## Deploy order

**Always hub first, then agent.** The agent release reaches the fleet in about 15 minutes, so the
hub has to already speak whatever the new agent sends and expects.

## Release signing

Agent and client updates are protected by an **offline Ed25519 key**:

- `python sign_release.py --genkey` once. Keep the private key **off** the repo, and put the public
  key in `AgentConfig.UpdatePublicKeyHex`.
- `release.ps1` publishes the exe as GitHub release `agent-v<version>`, signs a manifest naming the
  exact asset URL and sha256, and commits the manifest + `.sig`.
- **Never let anything rewrite line endings on the manifests or `.sig` files.** `.gitattributes`
  pins them `-text`. A signature covers exact bytes, so a rewritten file looks tampered and the
  fleet rejects every update with no obvious cause.
- If you skip signing, fleet updates stall (fail-closed).

This trust root controls what **code** the fleet runs. It is separate from fleet commands, which
are not signed.

The full policy is in
[VERSIONING.md](https://github.com/aw08-2004/Temp_Monitor/blob/main/VERSIONING.md), and
`tests/test_versions.py` enforces the format.
