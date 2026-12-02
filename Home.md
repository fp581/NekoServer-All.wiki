# NekoServer

NekoServer turns a Linux PC into a private home server for your photos, films, music and files. One guided setup installs the apps you choose (Immich, Jellyfin, Navidrome and Nextcloud), makes their accounts, connects them, sets up the backups and gives you one dashboard for all of it. Nothing is opened to the internet: you reach your server from your own devices through Tailscale.

The current stable release is **1.2.8**. The next release, **2.0.0**, is in release candidates and adds [Family Nest](Family-Nest).

## Start here

1. [Install and setup](Install-and-setup): what you need, how to install, what setup asks, and how to run it again or remove it.
2. [Themes](Themes): the dashboard's themes, and dark and light mode.
3. [Backup cards](Backup-cards): an extra copy of your photos and documents on SD cards or USB sticks kept away from home.
4. [Family Nest](Family-Nest) (2.0.0): back up to the NekoServer of someone you trust, in another house.
5. [Stable and beta](Stable-and-beta): the release channels, and how to join or leave the beta.

![The setup window](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-window.webp)

## Guides

The full guides are in the repository, next to the code:

| Guide | What it covers |
| --- | --- |
| [Install manual](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md) | Requirements, install, using your server, backups, uninstalling |
| [Setup guide](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GUIDED-SETUP.md) | Every page of setup, and what each answer does |
| [Dashboard](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/DASHBOARD.md) | The dashboard's pages, the PIN and the themes |
| [Backup cards](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/BACKUP-CARDS.md) | Backup cards in full |
| [Monthly check and updates](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/MONTHLY-MAINTENANCE.md) | The monthly check, app updates and NekoServer upgrades |
| [Recovery](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/RECOVERY.md) | Getting files back, and rebuilding after a lost drive |
| [Remote access](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GATEWAY.md) | The private app addresses, at home and away |
| [Support](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/SUPPORT.md) | What is tested, experimental or not supported |

![Setup in the terminal](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-terminal.webp)

## For developers

- [Architecture](Architecture): how the parts fit together, and where to start reading the code.
- [CONTRIBUTING.md](https://github.com/fp581/NekoServer-All/blob/main/CONTRIBUTING.md): how to build, test and send a change.
- [Changelog](https://github.com/fp581/NekoServer-All/blob/main/CHANGELOG.md): what changed in each release.

## Licence

NekoServer is free software under the [GNU General Public License, version 3](https://github.com/fp581/NekoServer-All/blob/main/LICENSE) (GPL-3.0).
