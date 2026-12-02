# Stable and beta

This page was written for release 1.2.8 and 2.0.0-rc.1.

NekoServer has two channels. A server follows one of them and is offered the newest release on it, on the dashboard's **Updates** page, **NekoServer** tab.

- **Stable** (the default): releases numbered `vX.Y.Z`, such as `v1.2.7`. Each has been tested on real servers.
- **Beta**: the next release before it is ready, numbered `vX.Y.Z-beta.N` (such as `v2.0.0-beta.4`), then release candidates `vX.Y.Z-rc.N` (such as `v2.0.0-rc.1`), then the release itself. A beta may still have bugs; a release candidate is what will be released unless something serious turns up.

## Joining or leaving the beta

On the **Updates** page, **NekoServer** tab, press **Join the beta** or **Leave the beta**. It asks for your dashboard PIN and then looks for the newest release on that channel at once. A server needs NekoServer **1.2.5** or newer to read the beta's numbers.

Leaving the beta doesn't take your server back to the stable release: it stays where it is, and the next stable release that is newer is offered as usual.

## How an upgrade works

The upgrade downloads the new release, sets it up, and checks that every step that worked before still works. Since 1.2.8 the **NekoServer** tab shows how far it is (the step, and a bar while the background program is prepared), and each release carries its background program ready-built: setup uses it when it was built from exactly the files downloaded, which takes seconds instead of about ten minutes of compiling. A monthly update that was left unfinished is finished first, by the new release. If something doesn't pass, or the power goes in the middle, it puts the release you had back, and tells you on the dashboard. More: [MONTHLY-MAINTENANCE.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/MONTHLY-MAINTENANCE.md), "Upgrading NekoServer itself".
