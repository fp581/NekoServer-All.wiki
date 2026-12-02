# Install and setup

How to install NekoServer on a Linux PC, what setup asks you, and what to do afterwards. This page is for the stable release, **1.2.8**.

## Before you start

You need:

| What | Details |
| --- | --- |
| **A 64-bit Intel or AMD PC** (x86_64) | One that can stay on. ARM boards such as the Raspberry Pi are not supported. |
| **Linux, already installed and up to date** | Debian 12 or newer; Ubuntu 24.04 or newer (and Linux Mint and others built on it); Arch Linux or Nyarch; Fedora 42 or newer; RHEL 10, Rocky Linux 10, AlmaLinux 10 or CentOS Stream 10, or newer; openSUSE Leap 16 or newer, Tumbleweed or Slowroll. [SUPPORT.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/SUPPORT.md) says what is tested on each. |
| **8 GB of memory or more** | The apps use about 2 GB when idle, and more while Immich reads new photos or Jellyfin converts a video. |
| **At least one formatted drive** | ext4 is the safe choice. One drive can hold everything, as can the disk Linux runs from (about 70 GB free). |
| **An internet connection** | And 5 GB free on the system disk for the packages. |
| **Your phone** | Setup helps you set up the apps on it. |
| **About an hour** | Most of it is waiting. |

With more than one drive, setup gives each one a role:

| Role | Holds | Free space |
| --- | --- | --- |
| **The apps drive** | NekoServer, the apps' settings and databases, and by default the photos and music | 20 GB at least, 100 GB or more recommended. Use your fastest drive. |
| **The media drive** | Films, shows, Nextcloud files and the backups | 50 GB at least, 500 GB or more recommended. Use your biggest drive. It can be the same drive as the apps drive. |
| **The offline backup drive** (optional) | A weekly copy of your photos and Nextcloud files | 16 GB at least, and room for those files. A USB drive formatted ext4 or exFAT. |

The repository's guides call the apps drive "the SSD" and the media drive "the HDD", whatever kind of drive they are.

> **NekoServer never formats a drive.** If a drive needs formatting, do it yourself first (for example with GNOME Disks), and check twice that it is the right drive. Formatting erases everything on it.

Try NekoServer on a spare PC or a virtual machine first if you can.

## Install

1. **Open a terminal** as your normal user: press **Ctrl+Alt+T**, or search the apps menu for **Terminal**.
2. **Download NekoServer and start setup.** Type these three lines, pressing Enter after each:

   ```bash
   git clone https://github.com/fp581/NekoServer-All.git
   cd NekoServer-All/nekoserver
   sudo bash install.sh
   ```

3. **Type your login password** when `sudo` asks, then press Enter. Nothing appears while you type; that is normal.

Setup now works on its own for 5 to 15 minutes. You see a lot of text in the terminal; you do not need to read it. Then setup's first page appears (see [What setup asks](#what-setup-asks)).

### If `git` is not installed

The terminal says `git: command not found`. Install git, then type the three lines again:

| Linux | Command |
| --- | --- |
| Debian, Ubuntu, Linux Mint | `sudo apt update && sudo apt install git` |
| Fedora, RHEL, Rocky Linux, AlmaLinux | `sudo dnf install git` |
| openSUSE | `sudo zypper install git` |
| Arch Linux, Nyarch | `sudo pacman -S git` |

### If `sudo` does not work

The terminal says `sudo: command not found`, or that you are `not in the sudoers file`. This happens on Debian when a root password was set during its installation.

**On Debian:**

1. Become root: type `su -` and enter the root password.
2. Install sudo and give your account access (replace `yourname` with your login name):

   ```bash
   apt install sudo
   usermod -aG sudo yourname
   ```

3. Type `exit`, log out of your desktop, and log in again.
4. Start again at [Install](#install).

**On Arch Linux**, as root:

```bash
pacman -S sudo
usermod -aG wheel yourname
echo '%wheel ALL=(ALL:ALL) ALL' > /etc/sudoers.d/wheel
```

Then type `exit`, log out and log in again.

**On another Linux**, install sudo with its package manager and let your account use it.

**Without sudo at all**, you can run setup as root and name your account, from the `NekoServer-All/nekoserver` folder: `SUDO_USER=yourname bash install.sh`. Setup then sets the server up for that account.

## What happens first

Before any question, setup prepares the PC:

1. **It installs the packages the apps need** (Docker, Tailscale, Caddy, Samba and a few tools). On most Linux systems it only refreshes the package lists; on Arch it updates the whole system, because Arch supports only full updates. If that installs a new kernel, setup asks you to restart and run `sudo bash install.sh` again.
2. **It gets NekoServer's background program ready.** It downloads the ready-built program that comes with the release and checks it against its build record. If that is not possible, it compiles the program on your PC, which takes longer.
3. **It checks the PC** has what setup needs (for example systemd 247 or newer). If something is missing, it stops and says what.
4. **It opens the setup window** on a PC with a desktop.

If it stops here, it says why. The most common cause is a website your network blocks (a proxy, a parental filter, an ad-blocker such as Pi-hole, a VPN). Fix that, then run `sudo bash install.sh` again.

## The terminal and the setup window

Setup is one process that you can follow in two places at once:

- **The terminal** is always there. Answer by typing and pressing Enter: `yes` or `no`, a number from a list, or a password. Keep it open until the finishing screen.
- **The setup window** opens in your web browser by itself, on a PC with a desktop. It shows the same pages with buttons. Answer in the window or in the terminal: the first answer counts.

Closed the window? Copy the address the terminal shows (it starts with `http://127.0.0.1:`) into a browser on the same PC. The window works only on that PC, and only while setup runs. On a server without a desktop, the terminal is enough; nothing is missing.

![The setup window](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-window.webp)

## What setup asks

Setup asks all its choices first, shows a review, and installs nothing until you approve it.

### Your choices (nothing is installed yet)

1. **What would you like this server to do?** Each app and extra is a switch:
   - **Apps:** Photos and phone backup (Immich), Movies and shows (Jellyfin), Music (Navidrome), Personal files (Nextcloud).
   - **Also find and download new ones:** one more switch inside Movies and shows and inside Music. It adds Seerr, Sonarr, Radarr, Lidarr, Prowlarr and qBittorrent. It is on unless you switch it off.
   - **Optional extras:** a TV connected to this PC, alerts on your phone, a warning when the server stops checking in, and a local AI assistant (Ask Neko).
   - **Storage:** drives in a NAS, and [backup cards](Backup-cards).

   In the window, press a switch. In the terminal, type a line's number to switch it, then press Enter to go on. Any combination works, including none of the apps. The dashboard, the backups and Tailscale are always set up.

2. **Where to store your apps and files.** Setup lists every drive in the PC with its size, kind and how full it is. Choose the apps drive, the media drive, where the photos, films, music and Nextcloud files go, and the optional offline backup drive. Each line has a recommended drive: press Enter (or keep the window's choice) to take it. You never type a drive's name, and choosing a drive changes nothing on it.

3. **Films, shows or music you already have.** Name their folders (up to 8 of each kind). Each folder can be used where it is or copied into the library.

4. **When the backups run.** Press Enter to keep the times shown.

5. **App passwords.** Choose one:
   - **Create strong passwords for me** (recommended). Setup makes every app login, an 8-digit dashboard PIN and the shared-folder password. You can look any of them up later.
   - **Choose my own logins.** You type each app's login, a dashboard PIN (6 to 8 digits) and the shared-folder password, each twice.

   On a first install you also choose the **backup password**, with either choice: 8 characters or more, typed twice. It locks the copy of your app logins kept in the backups. **Write it down.** It cannot be shown or recovered, and you need it to restore those logins on a new server.

6. **Ready to install NekoServer.** The review shows what will be installed, where your apps and files will be kept, and what setup will still stop to ask.

7. **Approve.** Press **Install selected apps** in the window, or type `yes` in the terminal. Type `back` to return to the first page. Enter alone approves nothing. No step asks "install this?" again after this.

### The installation

After your approval, setup works through its steps. It stops only for what needs you:

1. **Tailscale.** Setup opens Tailscale's sign-in page. Create a free account or sign in (with Google, Microsoft, Apple or GitHub; use the account you will also use on your phone), press **Connect**, then answer `yes`.
2. **The drives** are mounted, and their free space is checked again.
3. **The apps** are installed and started. This is the longest wait: 15 to 60 minutes.
4. **Connecting the apps.** With the download apps, setup offers a list of download sources, with the recommended ones ticked: press Enter to take them. It may also ask for the music check's login or the shared-folder password, if they were not set earlier.
5. **The TV**, only if you switched it on.
6. **Your phone.** First switch on **MagicDNS** and **HTTPS Certificates** in Tailscale (setup opens the page). Then install Tailscale on your phone, sign in with the same account and switch it on. Setup shows a QR code for each app, which phone app to install, and its login. Test one app with Wi-Fi off. Answer `yes` to **Is your phone set up?** when it all works.
7. **Your home network.** Setup finds the connection to your router and says which it uses. Tip: reserve that address for the server in your router ("DHCP reservation"), so it stays the same.
8. **Alerts**, only the ones you switched on: setup explains what to set up and sends a test.
9. **The first checkup and backup.** Setup checks every app, runs each backup once, and checks the whole server. This takes a few minutes to an hour.
10. **The finishing screen** shows what is done, anything that still needs you, and your app addresses.

![Setup in the terminal](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-terminal.webp)

### When something goes wrong

- **A step does not finish.** Setup says why and, when it knows a fix, shows it as a few steps. Do them, then press **Retry this step** in the window, or answer `yes` to `Retry this step now?` in the terminal. A step can be retried three times in one run. At the end, setup lists every step that did not finish, each with its own retry.
- **A step you confirm yourself** (the phone, a TV test) has **Skip for now** in the window; Ctrl+D does the same in the terminal. The step waits for the next run.
- **Ctrl+C** stops setup. Nothing already done is lost.

## After setup

**The dashboard** shows your apps, backups, drives and hardware:

| Where | Address |
| --- | --- |
| On the server | `http://127.0.0.1:8787`, or **NekoServer Dashboard** in the apps menu |
| On your phone or laptop, with Tailscale on | `https://yourserver.tailXXXX.ts.net:8448` (setup shows your exact address) |

**Your apps** have private addresses that work on every device signed in to your Tailscale account, at home or away:

| App | Phone app | Address ends in |
| --- | --- | --- |
| Jellyfin (films and shows) | Streamyfin, or Jellyfin's own app | `:8443` |
| Seerr (requests) | The phone's browser | `:8444` |
| Immich (photos) | Immich | `:8445` |
| Navidrome (music) | Amperfy (iPhone), Substreamer or Ultrasonic (Android) | `:8446` |
| Nextcloud (files) | Nextcloud | `:8447` |
| The dashboard | The phone's browser | `:8448` |

At home, other devices can also use the server's home address, for example `https://192.168.1.20:8442` for the app menu.

**To see an app's login**, run this on the server (the finishing screen shows the exact command for your server):

```bash
sudo python3 /srv/nekoserver/installer/releases/v1.2.8/account-setup.py show jellyfin
```

The backups run by themselves from now on. The [install manual](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md#using-your-server) covers everyday use: shared folders, family logins, and more.

## Run setup again

Run the same command in the same folder:

```bash
cd NekoServer-All/nekoserver
sudo bash install.sh
```

Setup keeps everything already done. Steps you already confirmed (Tailscale, the phone, the TV tests) are not asked again. On a PC that already has NekoServer, setup first says what it found and offers the choices that apply:

| Choice | What it does |
| --- | --- |
| **Continue unfinished setup** | Goes on with what was left. What is done stays done. |
| **Review this NekoServer update** | Shows what a newer release changes, before anything is installed. |
| **Change apps or settings** | Shows your saved answers. Change only what you want. Switching an app off stops it and deletes nothing. |
| **Restore from a backup** | Brings files or settings back. Nothing is restored before you approve it. |

Your answers are saved in `my-config.json`, next to `install.sh`. You do not need to edit it.

## Update NekoServer

- **From the dashboard:** open **Updates**, then the **NekoServer** tab, and press **Upgrade NekoServer**. The upgrade checks the server afterwards and puts the previous release back if anything does not work. See [Stable and beta](Stable-and-beta).
- **From the terminal:** run `sudo bash install.sh` in the folder. When a newer release is out, setup offers to get it first (`git pull`), then shows **Review this NekoServer update**.

After an upgrade from the dashboard, the server runs a newer release than your downloaded folder. Run `git pull` in `NekoServer-All` before you next run `sudo bash install.sh` there; setup tells you if you forget.

## Uninstall

Uninstalling never formats a drive, and keeps your photos, films, music and files unless you choose otherwise.

1. Open a terminal in the folder you installed from: `cd NekoServer-All/nekoserver`
2. Optionally, see what each choice would remove, with sizes. This changes nothing: `bash uninstall.sh --dry-run`
3. Start it: `sudo bash uninstall.sh`. A numbered checklist appears.
4. **Choose what goes.** Type a line's number and press Enter to switch it on or off; press Enter alone when the list is right. Only NekoServer itself and the app containers are switched on at first.
5. **Check the plan.** It lists every folder that would go, with its size. Type `yes` to go on.
6. **Type the phrase** it shows, exactly. It then removes what you chose and says what it did.

What stays: your drives and whatever you kept on them, this folder, and the packages NekoServer installed (Docker, Samba, Caddy, Tailscale and others). Remove those with your package manager if you do not want them.

## Read more

- [Setup guide](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GUIDED-SETUP.md): every page of setup in detail.
- [Install manual](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md): the full reference, including optional settings and the other ways to run setup.
