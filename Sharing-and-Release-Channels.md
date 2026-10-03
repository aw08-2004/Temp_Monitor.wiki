# Sharing and Release Channels

## Cross-hub machine sharing

Share **one machine** with another FleetHub hub, granting only what you choose (for example, remote
view only). It appears in the borrowing hub's machine list and can do exactly that and nothing
more.

**The borrowing hub never talks to the agent.** Hub B calls an API on hub A; hub A checks the grant
and queues the command on **its own** queue to **its own** agent. The agent never learns hub B
exists. A fully compromised borrowing hub can only ask for actions inside the grant, and it can
never repoint the agent: the hub URL and enrollment secret are install-time configuration, not
commands.

Managed under **Administration → Sharing**.

## Release channels: stable / beta

By default, a signed agent manifest landing on `main` updates the whole fleet within about 15
minutes. A **beta** channel lets a few machines get the build first.

- Set a **fleet default** plus **per-machine pins**. The pilot ring is just a few rows.
- **The hub sends a channel name, never a URL.** The agent has both manifest URLs compiled in, and
  both manifests are signed by the same offline key. A compromised hub can at most move a machine
  between two trusted trains.
- **One version sequence for both channels.** Beta is just where a number appears first.
  **Promotion is a file copy** of `agent.manifest.beta.json` over `agent.manifest.json`.
- **Leaving beta doesn't roll back.** Updaters only install strictly newer versions, so a machine
  stays on its beta until stable catches up. The console shows such machines as "ahead of stable".
- Releasing to beta: `agent/release.ps1 -Version x.y.z -Channel beta` (tags
  `agent-v<version>-beta` as a prerelease).
- Beta **hubs** track a `beta` git branch instead of `main`.
