# Install and setup

This page is for release 0.52.3. It tells you how to install NekoServer, what setup asks you, and in what order.

## Before you start

You need a PC that stays on, a 64-bit Intel or AMD one (x86_64; a Raspberry Pi or another ARM board will not do), with Linux already installed and connected to the internet, 8 GB of memory or more, and at least one formatted drive. Keep your phone close: setup helps you set it up. The full list is in the README, under [What you need](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md#what-you-need).

NekoServer never formats a drive. If a drive must be formatted, do it yourself first, and check twice that it is the right one.

## Install

Open a terminal (Ctrl+Alt+T on most desktops), as your normal user.

Does `sudo` say `command not found`, or that you are `not in the sudoers file`? Debian does this when a root password was set during its installation. Become root with `su -` (it asks for that root password), then run `apt install sudo` and `usermod -aG sudo yourname` (your own login name), type `exit`, log out, log in again, and go on below. On Arch, also as root: `pacman -S sudo`, `usermod -aG wheel yourname` and `echo '%wheel ALL=(ALL:ALL) ALL' > /etc/sudoers.d/wheel`, then `exit`, log out and log in again. On another Linux, install sudo with its package manager and let your account use it.

Then run:

```bash
git clone https://github.com/fp581/NekoServer-All.git
cd NekoServer-All/nekoserver
sudo bash install.sh
```

Type your login password when `sudo` asks. Nothing shows while you type; that is normal.

`git: command not found`? Install git first. On Debian and Ubuntu: `sudo apt update && sudo apt install git`. On Fedora and RHEL: `sudo dnf install git`. On openSUSE: `sudo zypper install git`. On Arch: `sudo pacman -S git`. Then run the three lines again.

For a while, setup works on its own. This usually takes 5 to 15 minutes:

1. It installs the packages the apps need.
2. It builds NekoServer's own background program on your PC.
3. It checks that this PC has what setup needs.
4. It opens the setup window (on a PC with a desktop) and starts asking.

## What setup asks, in order

Nothing is installed until you say yes on the review page. Before that, you only make choices.

1. **What would you like this server to do?** The first page. Each app and extra is a card with a switch: Photos (Immich), Movies and shows (Jellyfin), Music (Navidrome), Personal files (Nextcloud), then the optional extras (a TV, phone alerts, an outage warning, an AI assistant) and Storage (drives in a NAS, backup cards). Movies and shows, and Music, each have one more switch: **Also find and download new ones**. In the terminal, type a line's number to switch it on or off, and press Enter to go on.
2. **Where to store your apps and files.** The storage page lists every drive on the PC. Choose the drive for the apps, the drive for the backups, where photos, films, music and files are kept, and an optional removable drive for an offline copy. Each line has a recommended drive: press Enter to take it. Choosing a drive changes nothing on it.
3. **Your own media.** Do you already have films, shows or music? Give their folders (up to 8 of each kind). They can be used where they are, or copied into the library.
4. **Backups.** When the backups run, and how many nightly backups are kept (1 to 7; 3 if you do not choose).
5. **Accounts.** Strong passwords made for you (recommended), or your own logins. This page also sets the dashboard PIN (6 to 8 digits) and the password for the shared folders (when there is something to share: photos, films and shows, or music).
6. **Review.** "Ready to install NekoServer" shows what will be installed and where. Type `back` to go back to the first page.
7. **One approval.** Type `yes` in the terminal, or press **Install selected apps** in the window. Enter alone approves nothing. No step asks "install this?" again after this.
8. **The steps.** Now setup installs everything. It only stops for what needs the running server: signing in to Tailscale, the download sources, your phone, the alerts you switched on, Ask Neko's model if you switched it on, and a **backup password**. Choose the backup password once and write it down: you need it to restore the list of your app passwords. At the end, setup runs a first checkup and backup, then shows a finishing page.

## The terminal and the setup window

It is one setup, which you can follow in two places at the same time.

- **The terminal** is always there. Answer by typing, then press Enter: `yes` or `no`, a number from a list, or a password. Keep it open until the finishing page.
- **The setup window** opens in your web browser by itself, on a PC with a desktop. It shows the same pages as cards, the step that is running, and every question, with buttons. Answer in the window or in the terminal: the first answer counts.
- Closed the window? Copy the address the terminal showed into a browser on this PC. It works only on this PC, and only while setup runs.
- No desktop on the server? The terminal is enough. Nothing is missing.

![The setup window](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-window.webp)

![Setup in the terminal](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/setup-terminal.webp)

## When something goes wrong

- **Retry this step.** When a step does not finish, setup says why. If it knows a fix, it shows it as a few steps. Do them, then press **Retry this step** in the window, or answer `yes` to `Retry this step now? [yes/no]` in the terminal. A step can be retried 3 times in one run. At the end, setup lists every step that did not finish, each with its own retry.
- **Ctrl+C** in the terminal stops setup. Nothing already done is lost.
- **A step you confirm yourself** (the phone, a TV test) has **Skip for now** in the window. In the terminal, Ctrl+D does the same. The step waits for a later run.

## Run it again

Run the same command again, in the `NekoServer-All/nekoserver` folder:

```bash
sudo bash install.sh
```

It keeps everything already done and goes on with the rest. Steps you already confirmed are not asked again. On a PC that has NekoServer, setup first says what it found and offers the choices that apply, for example:

- **Continue unfinished setup**: goes on with what was left. What is done stays done.
- **Review this NekoServer update**: after a `git pull`, shows what changes before anything is installed.
- **Change apps or settings**: shows your saved answers. Change only what you want.
- **Restore from a backup**: brings files or settings back. Nothing is restored before you approve it.

Your answers are saved in `my-config.json`, next to the installer. You do not need to edit it.

To update to a newer release:

```bash
git pull
sudo bash install.sh
```

More detail: [README](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/README.md) and [GUIDED-SETUP](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GUIDED-SETUP.md).
