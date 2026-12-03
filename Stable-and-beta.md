Choose which NekoServer releases your server receives and see how upgrades work.

## The two channels

| Channel | What it offers | Current release |
| --- | --- | --- |
| **Stable** (default) | Releases tested on real servers, tagged `vX.Y.Z` | [v1.2.8](https://github.com/fp581/NekoServer-All/releases/tag/v1.2.8) |
| **Beta** | Stable releases plus betas and release candidates | [v2.0.0-rc.2](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.2) |

Betas can still have bugs. Release candidates are builds intended for release unless testing turns up a serious issue. For a given version, numbered betas come first, followed by numbered release candidates and then the stable release. The 2.0.0 release candidates introduce [Family Nest](Family-Nest) backups.

## Join or leave the beta

1. Open **Updates** → **NekoServer** in the dashboard.
2. Select **Join the beta** or **Leave the beta**.
3. Enter your dashboard PIN. The server immediately checks the chosen channel.

Joining requires **v1.2.5 or later**. The server remembers your choice when you rerun setup.

> [!IMPORTANT]
> Leaving the beta keeps your installed version. The stable channel offers an upgrade when a newer stable release becomes available.

## Upgrade

NekoServer checks for releases daily. To upgrade immediately, open **Updates** → **NekoServer**, review the release notes, and select **Upgrade NekoServer**. Enter your dashboard PIN. The tab shows progress through download, runtime preparation, setup, and verification. You can close the dashboard while the upgrade runs.

On the weekly update night, NekoServer can upgrade automatically after the configured waiting period (seven days by default) and a successful app update run.

## What an upgrade does

1. Completes unfinished maintenance or app update work.
2. Downloads and verifies the selected release from GitHub.
3. Runs setup with your saved settings. It verifies and uses the prebuilt runtime when possible, or builds it locally. System packages are handled by the system update schedule.
4. Checks that previously successful setup steps still work and all NekoServer services run the new release.
5. Restores the previous release from its saved copy if verification fails or the process is interrupted. The dashboard reports the result.

## Read more

- [Maintenance guide · Upgrading NekoServer](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/MONTHLY-MAINTENANCE.md#upgrading-nekoserver-itself)
- [Changelog](https://github.com/fp581/NekoServer-All/blob/main/CHANGELOG.md)
