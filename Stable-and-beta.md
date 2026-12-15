Choose which NekoServer releases your server receives and see how upgrades work.

## The two channels

| Channel | What it offers | Current release |
| --- | --- | --- |
| **Stable** (default) | Published releases tagged `vX.Y.Z` | [v1.2.8](https://github.com/fp581/NekoServer-All/releases/tag/v1.2.8) |
| **Beta** | Stable releases plus betas and release candidates | [v2.0.0-rc.2](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.2) |

Betas and release candidates are prereleases. For a given version, numbered betas come first, followed by numbered release candidates and then the stable release. v2.0.0-rc.2 includes [Family Nest](Family-Nest) backups and restores, with additional features still in development.

## Join or leave the beta

1. Open **Updates** → **NekoServer** in the dashboard.
2. Select **Join the beta** or **Leave the beta**.
3. Enter your dashboard PIN. The server immediately checks the chosen channel.

Use **v1.2.5 or later** to move to the current 2.0 prerelease. The **Join the beta** button first appeared in v1.2.4. The server remembers your choice when you rerun setup. A checkout of `main` follows stable releases, while the prerelease work is on `beta`. [v1.2.4 release notes](https://github.com/fp581/NekoServer-All/releases/tag/v1.2.4) · [v1.2.5 release notes](https://github.com/fp581/NekoServer-All/releases/tag/v1.2.5)

> [!IMPORTANT]
> Leaving the beta keeps your installed version. The stable channel offers an upgrade when a newer stable release becomes available.

## Upgrade

NekoServer checks for releases daily. Select **Check for updates** to look now. To upgrade, review the release notes under **Updates** → **NekoServer**, then select **Upgrade NekoServer** and enter your dashboard PIN. The progress bar is available on the v1.2.8 and v2.0.0-rc.2 dashboards. It shows download, runtime preparation, setup, and verification. You can close the dashboard while the upgrade runs.

Automatic NekoServer upgrades are on by default. A release becomes eligible after the configured waiting period (seven days from first detection by default). The weekly update job applies it after the app update phase succeeds. Set `nekoserver_auto_upgrade` to `false` under `maintenance` in `my-config.json` to keep upgrades manual. [Maintenance guide](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/MONTHLY-MAINTENANCE.md#upgrading-nekoserver-itself)

## What an upgrade does

1. Downloads and verifies the selected release from GitHub.
2. Uses that release to complete unfinished monthly maintenance or app update work before running setup. If the work cannot finish, the upgrade stops.
3. Runs setup with your saved settings. It verifies and uses the prebuilt runtime when possible, or builds it locally. Dashboard upgrades leave Linux system packages alone.
4. Checks that previously successful setup steps still work and all NekoServer services run the new release.
5. Restores the previous release from its saved copy if setup or verification fails, or if setup is interrupted after the download. An interrupted download leaves the installed release in place. The dashboard reports the result.

## Read more

- [Maintenance guide · Upgrading NekoServer](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/MONTHLY-MAINTENANCE.md#upgrading-nekoserver-itself)
- [Changelog](https://github.com/fp581/NekoServer-All/blob/main/CHANGELOG.md)
