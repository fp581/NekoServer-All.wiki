# Architecture

How NekoServer is put together: what runs when, what talks to what, and where to start reading the code. Each name in `code style` is a real file or folder in the repository's `nekoserver/` folder.

## In one paragraph

NekoServer has two halves. **Setup** is Python: you run it once (and again to change something). It asks its questions, installs what is needed, and writes everything the server will run. **The runtime** is one Rust program, `nekoserver-runtime`. After setup, every job the server does by itself (the backups, the monthly check, app updates, the dashboard, Family Nest) is this program, started by systemd. Setup never runs in the background; the runtime never asks a question.

```mermaid
flowchart LR
    you(["You: sudo bash install.sh"]) --> setup["Setup (Python)<br/>asks, installs, writes settings<br/>and systemd units"]
    setup --> apps["The apps in Docker<br/>Jellyfin, Immich, Nextcloud, ..."]
    setup --> units["systemd timers and services"]
    units --> runtime["nekoserver-runtime (Rust)<br/>backups, checks, updates,<br/>dashboard, Family Nest"]
    runtime --> apps
    runtime --> drives["Your drives<br/>apps drive, media drive, USB"]
    phone(["Your devices,<br/>over Tailscale"]) --> gateway["Gateway<br/>one private address per app"]
    gateway --> apps
    phone --> dashboard["The dashboard"]
    dashboard --> runtime
```

## Setup

You run `sudo bash install.sh` from the downloaded folder.

1. **`install.sh`** checks it runs as root, takes the setup lock (one setup at a time), refreshes the package lists, and gets the runtime ready: it takes the release's ready-built program when that was built from exactly these files, or compiles it (`runtime/build.py`).
2. **`installer.py`** runs the steps. Each step is one file in `modules/`, with what it needs before it (`DEPENDENCIES`) and a `run()`. The steps run in order, and each one's result is recorded, so a setup that stops part-way carries on where it stopped.
3. **The questions** come first. `wizard.py` and `guided_setup.py` ask them, in the terminal or in the setup window (`setup_gui.py` and `setup-gui/`). Every question's words live in `questions.py`. Your answers go into `my-config.json` beside the installer.
4. **Each step** installs and configures one thing: the drives (`storage`), Docker, each app (`media`, `photos`, `nextcloud`, ...), the backups, the gateway, the dashboard, Family Nest. A step writes the settings its jobs will read (under `/etc/nekoserver-*`), its systemd units, and puts the runtime program in place.
5. **A copy of this release** is kept on the apps drive (`installer/releases/v<version>/`), so an upgrade can always go back to it.

Setup never formats a drive and never deletes your files. Running it again changes only what you changed.

## The runtime

`nekoserver-runtime` is one program with a command per job (`runtime/src/main.rs` lists them). systemd starts it:

| When | Job | Code |
| --- | --- | --- |
| Every night | Backups of the apps' settings and of this PC's own settings | `app_snapshot.rs`, `host_snapshot.rs`, `backup.rs` |
| Every week | Photos and files copied to the backup drive or the USB drive | `backup.rs` |
| Every day | Looks for new app versions and new NekoServer releases | `updates.rs`, `maintenance.rs` |
| The update night (weekly) | Installs app versions that have settled, one app at a time, each after a snapshot; then the system's security updates | `maintenance.rs`, `system_update.rs` |
| The 1st of the month | Checks every backup copy, takes a snapshot of every app and tries restoring it; then the rest of the system's updates | `maintenance.rs`, `system_update.rs` |
| Every few minutes | Collects the readings the dashboard shows, and decides what needs attention | `collect.rs`, `notify.rs` |
| Always | The dashboard's web server and its control service | `serve.rs`, `control.rs` |
| Every 10 minutes | Family Nest: this home's backups to a nest, and the nest's own side | `nest/` |

Every job writes a short report (`reports/jobs/<job>.json` on the apps drive): running, passed or failed, and why. The dashboard reads these reports.

**When something is cut off** (a power cut in the middle of an update), the job keeps a small record of how far it got (`/etc/nekoserver-backups/*-resume.json`). At the next start, a resume service finishes it or puts things back as they were.

## The dashboard

Two services, on purpose:

- **The web server** (`serve.rs`) shows the page (`dashboard/`) and the readings. It runs as an unprivileged user and cannot change anything on the server.
- **The control service** (`control.rs`) does everything that changes something: restarting an app, an update, an upgrade, Family Nest. It asks for the dashboard PIN on every device, the server too; only fans and lights can be changed without it, and only on the server itself. It locks out a device after too many wrong PINs.

The page is reached on the server itself, or from your devices over Tailscale. Nothing is open to the internet.

## Reaching the apps

Every app listens on the server only (`127.0.0.1`). **The gateway** gives each app one private address with HTTPS: over Tailscale for your phone anywhere (`modules/gateway_tailnet.py`, using `tailscale serve`), and optionally on your home network (`modules/gateway_lan.py`, using Caddy). Nobody outside your Tailscale network or your home can reach an app.

## Updates and upgrades

- **App updates** (weekly): an app's new version waits a week (most bad releases are fixed by then), then a snapshot of that app is taken, the new version is installed and checked. If the check fails, the app is put back.
- **System updates**: the security fixes on the update night, everything else on the monthly night, never a new Linux version by itself. On Arch and other systems that update as a whole, only after a snapshot of the system disk that can be started from the boot menu.
- **NekoServer upgrades** (`upgrade.py`): the new release is downloaded and set up exactly like a normal setup, then checked: every step that worked before must work again. If it does not, the previous release is set up again from its kept copy. A record (`/etc/nekoserver-backups/upgrade.json`) keeps track, so a power cut in the middle is put right at the next start.

## Family Nest

Backups to a family member's NekoServer in another house, over Tailscale (`runtime/src/nest/` and `modules/family_nest.py`):

- **The nest** (the server that keeps the backups) runs restic's backup service, with one slot of fixed size per family member. It is append-only: a family member can add backups but never delete them. The nest removes old ones itself.
- **The nest machine**: the backup service runs inside a Tailscale container of its own, `<server>-nest`. The owner shares only that machine with a family member, so they reach the backup service and nothing else.
- **The library machine** (`runtime/src/nest/library.rs`, `modules/family_library.py`): a second Tailscale container that passes family members through to Jellyfin, Navidrome and Seerr only, with their own logins and only the titles the owner chooses.
- **This home's side** backs chosen folders up to one or more nests, encrypted before they leave, and restores them. The Recovery Kit (on a USB key) brings everything back onto a new server.

## Where things live

| Place | What |
| --- | --- |
| The downloaded folder | Setup itself, and `my-config.json` (your answers) |
| `/etc/nekoserver-*` | The settings each job reads, and the resume records |
| `/etc/systemd/system/nekoserver-*` | NekoServer's services and timers |
| Apps drive (`/srv/nekoserver` by default) | The apps' data (`appdata/`, `compose/`), reports, the kept releases (`installer/`), secrets (`secrets/`) |
| Media drive (`/mnt/nekoserver-media` by default) | Films, shows, music, photos, files, and the backups (`backups/`) |
| `/run/nekoserver-dashboard/` | What the dashboard shows right now |

## Where to start reading

| You want to change... | Start here |
| --- | --- |
| A setup question's words | `questions.py` |
| What setup does for one app or feature | `modules/<name>.py` |
| The order of setup's steps | `config.json` (`profiles`), and each module's `DEPENDENCIES` |
| A job the server runs by itself | `runtime/src/main.rs`, then the job's own file |
| What the dashboard shows | `runtime/src/collect.rs` (the readings) and `dashboard/app.js` (the page) |
| What the dashboard can do | `runtime/src/control.rs` and `runtime/src/serve.rs` |
| Family Nest | `runtime/src/nest/` and `modules/family_nest.py` |
| How an upgrade works | `upgrade.py` |
| Recovery after a lost drive | `recover.py` and `recovery_wizard.py` |

Facts shared by setup and the runtime (paths, ports, the list of apps) are kept once, in `runtime/src/shared.json`, and read by both.

## Keeping this page current

This page describes how the parts fit together, not each function. When a change moves a part, adds a job or changes how two parts talk, update the section it touches. History belongs in the changelog, not here.
