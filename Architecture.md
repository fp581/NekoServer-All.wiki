NekoServer has two main components. The **Python installer** collects settings and configures the machine. The **Rust runtime** serves the dashboard and runs scheduled jobs under systemd. This page describes **v1.2.8** and labels the Family Nest work in **v2.0.0-rc.2**. Paths are relative to the repository’s `nekoserver/` directory unless otherwise noted.

<a name="in-one-paragraph"></a>

## How the components fit together

Run setup for an installation, configuration change, or recovery. It prepares Docker apps, storage, the private gateway, and systemd units. After setup, systemd runs `nekoserver-runtime` for the dashboard, backups, checks, and updates. Your devices reach the apps through the gateway.

**Setup builds the server.** It runs when you install, change a setting, or upgrade, and then it is done.

```mermaid
flowchart LR
    Terminal["A terminal<br/>on the server"] --> Install["install.sh<br/>checks, setup lock,<br/>runtime build"]
    Install --> Ask["Questions<br/>wizard.py, guided_setup.py,<br/>setup window"]
    Ask --> Config[("my-config.json<br/>your answers")]
    Config --> Steps["installer.py<br/>runs each step<br/>in modules/"]
    Button["Dashboard:<br/>Upgrade, Add apps (2.0)"] --> Upgrade["upgrade.py, add_apps.py (2.0)<br/>run setup again, rollback"]
    Upgrade --> Steps
    Steps --> Apps["Docker apps<br/>compose files, accounts,<br/>connections between apps"]
    Steps --> Units["systemd<br/>nekoserver-* services<br/>and timers"]
    Steps --> Gateway["Private gateway<br/>Tailscale serve, Caddy"]
    Steps --> Drives["Drives<br/>mounts, folders,<br/>backup places"]
    Steps --> Settings[("/etc/nekoserver-*<br/>runtime settings")]
```

**The running server.** After setup, systemd keeps the dashboard up and starts each job on its schedule. Everything in the two middle boxes is one program, `nekoserver-runtime`.

```mermaid
flowchart TB
    Devices["Your phones and computers"]

    subgraph gateway["Private HTTPS gateway"]
        Tailnet["Tailscale serve<br/>your devices, anywhere"]
        Lan["Caddy<br/>your home network"]
    end

    subgraph dashboard["Dashboard"]
        Serve["Web server<br/>serve.rs<br/>shows, changes nothing"]
        Control["Control service<br/>control.rs<br/>asks for the PIN, acts"]
    end

    subgraph jobs["Jobs systemd starts on a schedule (all in nekoserver-runtime)"]
        Collect["Every few minutes<br/>readings and alerts<br/>collect.rs, notify.rs"]
        Backups["Nightly and weekly<br/>backups<br/>app_snapshot.rs, host_snapshot.rs, backup.rs"]
        Updates["Daily, weekly, monthly<br/>app updates and the monthly check<br/>updates.rs, maintenance.rs"]
        System["Daily<br/>Linux package check<br/>system_check.rs"]
        Nest["Every 10 minutes (2.0)<br/>Family Nest backups<br/>nest/"]
    end

    subgraph apps["Docker apps, listening on the server only"]
        Media["Jellyfin, Navidrome"]
        Photos["Immich"]
        Files["Nextcloud"]
        Downloads["Seerr, Sonarr, Radarr, Lidarr,<br/>Prowlarr, qBittorrent"]
    end

    subgraph drives["Drives"]
        Ssd[("Apps drive<br/>app data, compose files,<br/>job reports, secrets")]
        Hdd[("Media drive<br/>libraries, files, backups")]
        Usb[("Offline USB drive<br/>weekly copy")]
    end

    Outside["Outside the server<br/>GitHub releases, phone alerts,<br/>outage check, another household's nest"]

    Devices --> gateway
    Devices --> Serve
    gateway --> apps
    Serve --> Control
    Control -->|"restart, update, upgrade"| apps
    Collect -->|"status for the pages"| Serve
    System --> Serve
    Collect -->|reads| apps
    Updates -->|"snapshot, update, verify"| apps
    Backups --> Hdd
    Backups --> Usb
    apps --> Ssd
    apps --> Hdd
    Collect -->|alerts| Outside
    Updates -->|"looks for releases"| Outside
    Nest -->|"encrypted backups"| Outside
```

Every job writes its result to `reports/jobs/<job>.json` on the apps drive, which is where the dashboard reads what happened. Parts marked (2.0) are in the 2.0 release candidates.

## Setup

1. **Bootstrap.** `install.sh` checks root access, takes the setup lock, refreshes package lists, and prepares the runtime. It calls `native_runtime.py take-release-build` to try the verified release binary and uses `runtime/build.py` for a local build when needed. [Runtime build details](https://github.com/fp581/NekoServer-All/blob/v1.2.8/nekoserver/RUST-RUNTIME.md#the-releases-ready-built-runtime)
2. **Collect answers.** `wizard.py` and `guided_setup.py` handle questions defined in `questions.py`. `setup_gui.py` and `setup-gui/` provide the browser interface. Answers are saved to `my-config.json` beside the installer.
3. **Apply configuration.** `installer.py` calls each module’s `run()` in dependency order using `DEPENDENCIES`. Modules configure storage, Docker, apps, backups, the gateway, and dashboard. They write runtime settings under `/etc/nekoserver-*` and install systemd units.
4. **Record progress.** Setup records completed steps for resuming and keeps a release copy under `installer/releases/v<version>/` on the apps drive for rollback.

## The runtime

`runtime/src/main.rs` lists the runtime commands. systemd starts each job on its schedule.

| Cadence | Job | Runtime code |
| --- | --- | --- |
| Daily | Find new app versions and NekoServer releases | `updates.rs`, `maintenance.rs` |
| Nightly | Back up app and host settings | `app_snapshot.rs`, `host_snapshot.rs`, `backup.rs` |
| Weekly | Archive Immich originals and its database on the media drive. Copy configured files to the offline drive when it is available. | `backup.rs` |
| Weekly update night | Snapshot and update eligible apps one at a time | `maintenance.rs` |
| First day of the month | Verify backups and test app snapshot restores | `maintenance.rs` |
| Every few minutes | Collect dashboard readings and determine what needs attention | `collect.rs`, `notify.rs` |
| Continuous | Serve the dashboard and handle authorized actions | `serve.rs`, `control.rs` |
| Every 10 minutes in v2.0.0-rc.2 | Check for scheduled Family Nest backups | `nest/` |

Job results go to `reports/jobs/<job>.json` on the apps drive. The dashboard uses these reports for status and error details. Resume records under `/etc/nekoserver-backups/*-resume.json` help the corresponding service finish or roll back interrupted operations.

## The dashboard

| Service | Responsibility |
| --- | --- |
| **Web server** · `serve.rs` | Serves the UI from `dashboard/` and displays readings. It runs without administrative privileges. |
| **Control service** · `control.rs` | Performs actions such as restarts and upgrades. It requires the dashboard PIN even on the server itself, except for local fan and light controls. Repeated incorrect PINs trigger a device lockout. |

## Reaching the apps

App backends listen on `127.0.0.1`. The gateway publishes selected apps through `tailscale serve` (`modules/gateway_tailnet.py`) and can give those apps LAN addresses via Caddy (`modules/gateway_lan.py`). Administrative download apps stay on loopback. The dashboard is available locally and, when enabled, over Tailscale. [Remote access guide](https://github.com/fp581/NekoServer-All/blob/v1.2.8/nekoserver/GATEWAY.md)

## Updates and upgrades

| Operation | Safeguards |
| --- | --- |
| **App update** | Waits for the configured settling period, snapshots the app, applies the update, and restores the snapshot if verification fails. Major app upgrades need approval. |
| **Linux package check** | The **System** tab displays information gathered daily by `nekoserver-system-check.timer`, which runs the runtime's `system-check` command (`system_check.rs`). Administrators apply OS updates using the distribution’s tools. Setup also manages its own dependencies and performs a full system update when run from a terminal on Arch. |
| **NekoServer upgrade** | `upgrade.py` downloads and applies the new release using saved settings. It checks previously working steps and rolls back to the retained release on failure. `/etc/nekoserver-backups/upgrade.json` records progress for recovery after interruption. Dashboard upgrades leave Linux packages to the administrator. |

[v1.2.8 maintenance guide](https://github.com/fp581/NekoServer-All/blob/v1.2.8/nekoserver/MONTHLY-MAINTENANCE.md#system-updates)

## Family Nest

[Family Nest](Family-Nest) is available in the v2.0.0-rc.2 prerelease. The server side uses restic to hold each household’s backups in a fixed-size, append-only slot. The sender encrypts its files before transfer, and the host applies retention locally. Implementation begins in `runtime/src/nest/` and `modules/family_nest.py` in the prerelease tag.

For the features still in development, see the [Family Nest release status](Family-Nest#planned-features).

## Where things live

| Path | Contents |
| --- | --- |
| Installer checkout | Setup scripts and `my-config.json` |
| `/etc/nekoserver-*` | Runtime settings and resume records |
| `/etc/systemd/system/nekoserver-*` | Services and timers |
| Apps drive, typically `/srv/nekoserver` | `appdata/`, `compose/`, reports, retained installers, and secrets |
| Media drive, typically `/mnt/nekoserver-media` | Libraries, files, and `backups/` |
| `/run/nekoserver-dashboard/` | Current dashboard data |

## Where to start reading

| Task | Entry point |
| --- | --- |
| Change setup wording | `questions.py` |
| Change a setup step | `modules/<name>.py` |
| Change setup order | `config.json` profiles and module `DEPENDENCIES` |
| Change a scheduled job | `runtime/src/main.rs`, then the job’s module |
| Change what the dashboard shows | `runtime/src/collect.rs` and `dashboard/app.js` |
| Change a dashboard action | `runtime/src/control.rs` and `runtime/src/serve.rs` |
| Change Family Nest | `runtime/src/nest/` and `modules/family_nest.py` |
| Change upgrades or recovery | `upgrade.py`, `recover.py`, or `recovery_wizard.py` |

Shared paths, ports, and app definitions live in `runtime/src/shared.json`, which setup and the runtime both read.

[Browse stable source](https://github.com/fp581/NekoServer-All/tree/v1.2.8/nekoserver) · [Browse prerelease source](https://github.com/fp581/NekoServer-All/tree/v2.0.0-rc.2/nekoserver) · [Contributing guide](https://github.com/fp581/NekoServer-All/blob/main/CONTRIBUTING.md)
