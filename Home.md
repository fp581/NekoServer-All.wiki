# NekoServer

Turn a Linux PC into a private home server for photos, films, music, and files. Guided setup installs the apps you choose, creates their accounts, configures backups, and gives you one dashboard. Reach your server from your devices through Tailscale, without opening ports on your router.

**Stable** · [v1.2.10](https://github.com/fp581/NekoServer-All/releases/tag/v1.2.10)  
**Prerelease** · [v2.0.0-rc.12](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.12) includes [Family Nest](Family-Nest) backups and restores.

## Start here

| If you want to… | Go to |
| --- | --- |
| Set up your first server or change an existing one | [Install and setup](Install-and-setup) |
| Change the dashboard theme or text size | [Themes](Themes) |
| Keep a copy of photos and documents on removable storage | [Backup cards](Backup-cards) |
| Back up to a trusted household over Tailscale | [Family Nest](Family-Nest) |
| Upgrade, join the beta, or return to the stable channel | [Stable and beta](Stable-and-beta) |
| See what is planned for the next releases | [Roadmap](Roadmap) |

![NekoServer guided setup in the browser](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-window.webp)

*Guided setup in an earlier release. The current setup follows the steps in the installation guide.*

## Choose your apps

| App | What it does |
| --- | --- |
| **Immich** | Photo and video library with phone backup |
| **Jellyfin** | Streaming for films and TV shows |
| **Navidrome** | Streaming for your music library |
| **Nextcloud** | Personal file storage and sync |

## Guides

| Guide | What you’ll find |
| --- | --- |
| [Install manual](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/README.md) | Requirements, installation, everyday use, and removal |
| [Guided setup](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/GUIDED-SETUP.md) | Every setup screen and what each choice does |
| [Dashboard](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/DASHBOARD.md) | Dashboard pages, PIN, and appearance |
| [Backup cards manual](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/BACKUP-CARDS.md) | Card setup, rotation, and verification |
| [Maintenance](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/MONTHLY-MAINTENANCE.md) | Monthly checks, app updates, and NekoServer upgrades |
| [Recovery](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/RECOVERY.md) | Restore files or rebuild after losing a drive |
| [Remote access](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/GATEWAY.md) | Private app addresses at home and away |
| [Support matrix](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/SUPPORT.md) | Tested, experimental, and unsupported configurations |

## For developers

- [Architecture](Architecture) explains setup, the runtime, storage, and where to start in the code.
- [Contributing](https://github.com/fp581/NekoServer-All/blob/main/CONTRIBUTING.md) covers building, testing, and submitting changes.
- [Changelog](https://github.com/fp581/NekoServer-All/blob/main/CHANGELOG.md) records what changed in each release.

## Licence

The current repository publishes NekoServer under the [GNU General Public License, version 3](https://github.com/fp581/NekoServer-All/blob/main/LICENSE). GitHub records the addition of that license after the v1.2.8 tag. [Compare v1.2.8 with main](https://github.com/fp581/NekoServer-All/compare/v1.2.8...main)
