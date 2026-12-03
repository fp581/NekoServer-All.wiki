Install NekoServer on a Linux PC, finish guided setup, and connect your devices. This guide covers **v1.2.8**.

- [Check requirements](#before-you-start)
- [Install](#install)
- [Walk through setup](#what-setup-asks)
- [Open your dashboard and apps](#after-setup)
- [Rerun setup](#run-setup-again), [update](#update-nekoserver), or [uninstall](#uninstall)

## Before you start

| Requirement | Details |
| --- | --- |
| **PC** | 64-bit Intel or AMD (x86_64) that can stay on. ARM devices such as the Raspberry Pi are outside the supported hardware. |
| **Linux** | Debian 12+, Ubuntu 24.04+ and compatible derivatives, Arch Linux or Nyarch, Fedora 42+, RHEL 10+, Rocky Linux 10+, AlmaLinux 10+, CentOS Stream 10+, openSUSE Leap 16+, Tumbleweed, or Slowroll. Check the [support matrix](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/SUPPORT.md) for each distribution’s test status. |
| **Memory** | At least 8 GB. Apps use about 2 GB at idle. Photo indexing and video transcoding use more. |
| **Storage** | At least one formatted drive. ext4 is recommended. For a single-drive installation on the system disk, allow about 70 GB for apps and media. |
| **Internet and system disk space** | Internet access and 5 GB free for packages. |
| **Phone and time** | Have your phone ready if you plan to use it for remote access. Set aside about an hour, mostly for installation. |

| Storage role | What it holds | Free space |
| --- | --- | --- |
| **Apps drive** | NekoServer, app settings and databases, and by default photos and music | 20 GB minimum, 100 GB or more recommended. Use your fastest drive. |
| **Media drive** | Films, shows, Nextcloud files, and backups | 50 GB minimum, 500 GB or more recommended. Can share the apps drive. |
| **Offline backup drive** (optional) | Weekly copies of photos and Nextcloud files | At least 16 GB and enough space for the data. Use an ext4 or exFAT USB drive. |

The repository guides sometimes call the apps drive the “SSD” and the media drive the “HDD” regardless of hardware.

> [!WARNING]
> NekoServer uses drives you have already formatted. Formatting erases everything on the selected drive. Verify the drive before formatting it.

You can try the setup first on a spare PC or virtual machine.

## Install

Open a terminal as your normal user, then run:

```bash
git clone https://github.com/fp581/NekoServer-All.git
cd NekoServer-All/nekoserver
sudo bash install.sh
```

Enter your Linux login password if `sudo` prompts for it. Characters are hidden as you type. Allow about 5–15 minutes for preparation and the first setup screen.

### If git is not installed

Install Git for your distribution, then repeat the installation commands.

| Linux | Command |
| --- | --- |
| Debian, Ubuntu, Linux Mint | `sudo apt update && sudo apt install git` |
| Fedora, RHEL, Rocky Linux, AlmaLinux, CentOS Stream | `sudo dnf install git` |
| openSUSE | `sudo zypper install git` |
| Arch Linux, Nyarch | `sudo pacman -S git` |

### If sudo does not work

Use your distribution’s administrator account to install and configure `sudo`. On Debian, run `su -`, then `apt install sudo` and `usermod -aG sudo yourname`, replacing `yourname` with your login. On Arch Linux, install `sudo` as root, add the user to `wheel` with `usermod -aG wheel yourname`, and use `visudo` to enable the distribution’s wheel rule. Log out and back in after changing group membership.

You can also run setup directly as root from the `NekoServer-All/nekoserver` directory with `SUDO_USER=yourname bash install.sh` to set up the server for that account.

## What happens first

1. Setup refreshes package lists and installs system dependencies such as Docker, Tailscale, Caddy, and Samba. On Arch it performs a full update. If prompted after a kernel update, reboot and run `sudo bash install.sh` again.
2. It verifies and uses the release’s prebuilt runtime when possible. If needed, it builds the runtime locally, which takes longer.
3. It checks requirements such as **systemd 247 or later**, then opens the setup window on desktop systems.

If setup stops during preparation, read the error. A proxy, VPN, or network filter can block a required download. Resolve the reported issue and rerun setup.

## The terminal and the setup window

Both show the same setup. Use either interface and keep the terminal open until the finishing screen. The first answer you submit counts. If you close the browser window, copy its `http://127.0.0.1:…` address from the terminal into a browser on the server. On a headless server, complete setup in the terminal.

![NekoServer setup window](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-window.webp)

## What setup asks

<a name="your-choices-nothing-is-installed-yet"></a>

### Review and approve your choices

Setup prepares system packages first. It installs the selected NekoServer apps and applies your choices after you approve the review.

1. **Choose apps and extras.** Choose any combination of Immich, Jellyfin, Navidrome, and Nextcloud. The optional **Also find and download new ones** switches under Movies and shows and Music are on by default and add Seerr, Sonarr, Radarr, Lidarr, Prowlarr, and qBittorrent. The other switches cover a connected TV, phone alerts, missed check-in alerts, Ask Neko, NAS storage, and [backup cards](Backup-cards). The dashboard, backup services, and Tailscale are always set up.
2. **Choose storage.** Select the apps and media drives, the location of each library, and an optional offline backup drive. Setup shows drive size, type, usage, and its recommended choices.
3. **Add existing libraries.** Supply up to eight folders each for films, shows, and music. Use them in place or copy them into your new library.
4. **Schedule backups.** Accept the defaults or choose your own times.
5. **Set logins.** Let setup generate app passwords, an eight-digit dashboard PIN, and a shared-folder password, or enter your own logins and a six- to eight-digit PIN. On the first install, both options require a separate backup password of at least eight characters.
6. **Review and approve.** Check the apps, storage, and remaining prompts, then select **Install selected apps** or type `yes` in the terminal. Type `back` to review your choices again.

> [!IMPORTANT]
> Keep the backup password somewhere safe. It protects the backed-up app credentials and is required to restore them on a new server. NekoServer cannot retrieve it for you.

### The installation

1. **Connect Tailscale.** Sign in on the page setup opens, choose **Connect**, then answer `yes`. Use the same Tailscale account on your phone.
2. **Wait for drives and apps.** Setup mounts drives, verifies space, installs apps, and starts them. Apps can take 15–60 minutes. If you enabled download apps, review the suggested sources. Setup may also request a music-check login or shared-folder password if missing.
3. **Complete optional TV setup and tests** if enabled.
4. **Connect your phone.** Enable **MagicDNS** and **HTTPS Certificates** on the Tailscale page setup opens. Install and enable Tailscale on your phone, then use the QR codes, app names, and logins shown in setup. Test one app with Wi-Fi off before confirming.
5. **Review the home network and any alerts.** Setup identifies the connection to your router. A DHCP reservation can keep the server’s home address stable. If you enabled alerts, follow the setup prompts and check the test notification.
6. **Wait for the initial checks and backup.** Setup checks the apps and server, and runs each backup once. This can take a few minutes to an hour. The finishing screen shows your private addresses and any outstanding steps.

![NekoServer setup in a terminal](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-terminal.webp)

## When something goes wrong

| Situation | What to do |
| --- | --- |
| A step fails | Follow the explanation, then select **Retry this step** or answer `yes` at **Retry this step now?**. Each step can be retried up to three times in one run. The finishing screen also lists unfinished steps with retry options. |
| You need to finish a phone or TV check later | Use **Skip for now** in the window or **Ctrl+D** in the terminal. The step stays pending for your next run. |
| You need to stop setup | Press **Ctrl+C**. Completed work is recorded so setup can continue later. |

## After setup

Open the dashboard on the server at `http://127.0.0.1:8787` or from the **NekoServer Dashboard** app shortcut. On your phone or laptop, use the private Tailscale address shown in setup, such as `https://yourserver.tailXXXX.ts.net:8448`.

| App | Client | Tailscale HTTPS port |
| --- | --- | --- |
| Jellyfin | Streamyfin or Jellyfin | `8443` |
| Seerr | Browser | `8444` |
| Immich | Immich | `8445` |
| Navidrome | Amperfy (iPhone), Substreamer or Ultrasonic (Android) | `8446` |
| Nextcloud | Nextcloud | `8447` |
| Dashboard | Browser | `8448` |

On the home network, the optional LAN app menu can also be reached at the server’s LAN address, for example `https://192.168.1.20:8442`. Use the exact address setup displays. [Remote access guide](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GATEWAY.md)

To look up an app login, run the command shown on the finishing screen. For example, with `<version>` replaced by your release (such as `v1.2.8`):

```bash
sudo python3 /srv/nekoserver/installer/releases/v<version>/account-setup.py show jellyfin
```

Scheduled backups start automatically. For shared folders, family logins, and everyday use, see the [install manual](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md#using-your-server).

## Run setup again

From `NekoServer-All/nekoserver`, run `sudo bash install.sh`. Setup uses your saved answers and offers the choices that apply to your server.

| Choice | What it does |
| --- | --- |
| **Continue unfinished setup** | Resumes pending steps and keeps finished ones. |
| **Review this NekoServer update** | Shows the changes in a newer release before installing it. |
| **Change apps or settings** | Opens your saved answers. Switching an app off stops it and retains its files. |
| **Restore from a backup** | Reviews the recovery options and asks for approval before restoring. |

Setup stores your answers in `my-config.json` beside `install.sh`.

## Update NekoServer

- **Dashboard:** Open **Updates** → **NekoServer** → **Upgrade NekoServer**. [Stable and beta](Stable-and-beta)
- **Terminal:** Run `sudo bash install.sh` from the installer directory. If setup offers to fetch a newer release, accept or run `git pull`, then choose **Review this NekoServer update**.

After an upgrade from the dashboard, run `git pull` in your local `NekoServer-All` checkout before using its installer again.

## Uninstall

Run these commands from the folder you installed from:

```bash
cd NekoServer-All/nekoserver
bash uninstall.sh --dry-run
sudo bash uninstall.sh
```

The dry run previews choices and sizes. In the interactive checklist, check the selected items. NekoServer and its app containers are initially selected. Review every directory in the planned removal, then type `yes` and the exact confirmation phrase if the plan is correct.

Uninstallation keeps your drives, installer checkout, and system packages. Your media and personal files stay on disk unless you explicitly choose to remove them.

## Read more

- [Guided setup](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GUIDED-SETUP.md)
- [Install manual](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md)
