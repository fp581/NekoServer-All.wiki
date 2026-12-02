# Stable and beta

How NekoServer releases are numbered, how your server gets them, and how to join or leave the beta.

## The two channels

Each server follows one channel. The dashboard offers the newest release on that channel, under **Updates**, on the **NekoServer** tab.

| Channel | Releases | Example |
| --- | --- | --- |
| **Stable** (the default) | Releases tested on real servers, numbered `vX.Y.Z` | `v1.2.8` |
| **Beta** | Everything on stable, plus the next release before it is ready: first betas (`vX.Y.Z-beta.N`), then release candidates (`vX.Y.Z-rc.N`) | `v2.0.0-rc.2` |

A beta can still have bugs. A release candidate is what will be released, unless something serious turns up. Releases rank in this order: `2.0.0-beta.1`, `2.0.0-beta.2`, `2.0.0-rc.1`, `2.0.0-rc.2`, then `2.0.0`.

The current stable release is **1.2.8**. The beta channel is on the **2.0.0** release candidates, which add [Family Nest](Family-Nest).

## Join or leave the beta

1. On the dashboard, open **Updates**, then the **NekoServer** tab.
2. Press **Join the beta** (or **Leave the beta**).
3. Enter your dashboard PIN. The server looks for the newest release on its new channel at once.

Your choice is kept on the server, and running setup again does not undo it. Join the beta from NekoServer 1.2.5 or newer.

**Leaving the beta does not take your server back.** It stays on the release it runs, and the next stable release that is newer is offered as usual.

## Upgrade

New releases are found once a day. To upgrade:

1. Open **Updates**, then the **NekoServer** tab. It shows the new release with its release notes.
2. Press **Upgrade NekoServer** and enter your PIN.
3. The tab shows a progress bar with the stage: downloading, the background program, setting up, checking.

You can close the page; the upgrade carries on. If you do not press the button, the weekly update night installs the new release by itself once it has waited the settle days (7 by default), after the apps' own updates went well.

## What an upgrade does

1. **It finishes any unfinished work first.** An app update or monthly check that was left unfinished is completed by the new release.
2. **It downloads the new release** from GitHub and checks that it is that release.
3. **It sets the release up** with your saved settings, without questions. The release's background program comes ready-built and is checked against its build record, so it takes seconds. Only if that check fails is the program compiled on the server, which takes longer. An upgrade never installs system updates.
4. **It checks the result.** Every setup step that worked before must work again, and every NekoServer service must run the new release.
5. **If anything fails**, or the power goes in the middle, it puts the previous release back from its kept copy and says so on the dashboard.

## Read more

- [MONTHLY-MAINTENANCE.md, Upgrading NekoServer itself](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/MONTHLY-MAINTENANCE.md#upgrading-nekoserver-itself)
- [Changelog](https://github.com/fp581/NekoServer-All/blob/main/CHANGELOG.md)
