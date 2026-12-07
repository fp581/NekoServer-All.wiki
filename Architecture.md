NekoServer has two main components. The **Python installer** collects settings and configures the machine. The **Rust runtime** serves the dashboard and runs scheduled jobs under systemd. This page describes **v1.2.8** and labels the Family Nest work in **v2.0.0-rc.2**. Paths are relative to the repository’s `nekoserver/` directory unless otherwise noted.

<a name="in-one-paragraph"></a>

## How the components fit together

Run setup for an installation, configuration change, or recovery. It prepares Docker apps, storage, the private gateway, and systemd units. After setup, systemd runs `nekoserver-runtime` for the dashboard, backups, checks, and updates. Your devices reach the apps through the gateway.

**Setup builds the server.** It runs when you install, change a setting, or upgrade, and then it is done.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "-apple-system, Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#ffffff", "primaryTextColor": "#1b2330", "primaryBorderColor": "#8a94a6", "lineColor": "#6b7785", "clusterBkg": "#f4f6f9", "clusterBorder": "#c9d0da", "titleColor": "#1b2330", "edgeLabelBackground": "#ffffff"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 56, "padding": 12}}}%%
flowchart LR
    Terminal(["A terminal<br/>on the server"]):::person
    Button(["The dashboard:<br/>Upgrade, Add apps (2.0)"]):::person

    subgraph setup["Setup (Python)"]
        direction LR
        Install["<b>install.sh</b><br/>checks, setup lock,<br/>runtime build"]:::setup
        Ask["<b>Questions</b><br/>wizard.py, guided_setup.py,<br/>setup window"]:::setup
        Config[("<b>my-config.json</b><br/>your answers")]:::store
        Again["<b>upgrade.py, add_apps.py</b><br/>run setup again,<br/>roll back if it fails"]:::setup
        Steps["<b>installer.py</b><br/>runs each step<br/>in modules/"]:::setup
    end

    subgraph built["What setup builds"]
        direction TB
        Apps["<b>Docker apps</b><br/>compose files, accounts,<br/>connections between apps"]:::app
        Units["<b>systemd</b><br/>nekoserver-* services and timers"]:::run
        Gateway["<b>Private gateway</b><br/>Tailscale serve, Caddy"]:::run
        Drives[("<b>Drives</b><br/>mounts, folders, backup places")]:::store
        Settings[("<b>/etc/nekoserver-*</b><br/>runtime settings")]:::store
    end

    Terminal --> Install --> Ask --> Config --> Steps
    Button --> Again --> Steps
    Steps --> Apps & Units & Gateway & Drives & Settings
    classDef person fill:#1b2330,stroke:#1b2330,color:#ffffff
    classDef setup fill:#e8f0fe,stroke:#3b6fd8,color:#16284f
    classDef run fill:#ece9fb,stroke:#6a55c7,color:#231a52
    classDef app fill:#e1f4ee,stroke:#1f8a6a,color:#0c3a2c
    classDef store fill:#fdf1d6,stroke:#b9800f,color:#4a3300
    classDef out fill:#eceff3,stroke:#6b7785,color:#1b2330,stroke-dasharray: 4 3
```

**The running server.** After setup, systemd keeps the dashboard up and starts each job on its schedule. Everything in the two middle boxes is one program, `nekoserver-runtime`.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "-apple-system, Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#ffffff", "primaryTextColor": "#1b2330", "primaryBorderColor": "#8a94a6", "lineColor": "#6b7785", "clusterBkg": "#f4f6f9", "clusterBorder": "#c9d0da", "titleColor": "#1b2330", "edgeLabelBackground": "#ffffff"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 56, "padding": 12}}}%%
flowchart TB
    Devices(["Your phones<br/>and computers"]):::person

    subgraph front["How you reach it"]
        direction LR
        Gateway["<b>Private HTTPS gateway</b><br/>Tailscale serve: your devices, anywhere<br/>Caddy: your home network"]:::run
        Serve["<b>Dashboard web server</b><br/>serve.rs<br/>shows, changes nothing"]:::run
        Control["<b>Control service</b><br/>control.rs<br/>asks for the PIN, then acts"]:::run
    end

    subgraph jobs["Jobs systemd starts on a schedule"]
        direction LR
        Collect["<b>Readings and alerts</b><br/>every few minutes<br/>collect.rs, notify.rs"]:::run
        Updates["<b>App updates, monthly check</b><br/>daily, weekly, monthly<br/>updates.rs, maintenance.rs"]:::run
        Backups["<b>Backups</b><br/>nightly and weekly<br/>app_snapshot.rs, host_snapshot.rs, backup.rs"]:::run
        System["<b>Linux package check</b><br/>daily<br/>system_check.rs"]:::run
        Nest["<b>Family Nest</b> (2.0)<br/>every 10 minutes<br/>nest/"]:::run
    end

    subgraph apps["Docker apps (reachable only through the gateway)"]
        direction LR
        Media["Jellyfin, Navidrome"]:::app
        Photos["Immich"]:::app
        Files["Nextcloud"]:::app
        Downloads["Seerr, Sonarr, Radarr, Lidarr,<br/>Prowlarr, qBittorrent"]:::app
    end

    subgraph drives["Drives"]
        direction LR
        Ssd[("<b>Apps drive</b><br/>app data, compose files,<br/>job reports, secrets")]:::store
        Hdd[("<b>Media drive</b><br/>libraries, files, backups")]:::store
        Usb[("<b>Offline USB drive</b><br/>weekly copy")]:::store
    end

    Outside["<b>Outside the server</b><br/>GitHub releases, phone alerts,<br/>outage check, another household's nest"]:::out

    Devices --> Gateway --> apps
    Devices --> Serve --> Control
    Control -->|"restart, update, upgrade"| apps
    Serve -->|"shows the status they write"| jobs
    Collect -->|"reads"| apps
    Updates -->|"snapshot, update, verify"| apps
    apps --> Ssd & Hdd
    Backups --> Hdd & Usb
    Collect -.->|"alerts"| Outside
    Updates -.->|"new releases"| Outside
    Nest -.->|"encrypted backups"| Outside
    classDef person fill:#1b2330,stroke:#1b2330,color:#ffffff
    classDef setup fill:#e8f0fe,stroke:#3b6fd8,color:#16284f
    classDef run fill:#ece9fb,stroke:#6a55c7,color:#231a52
    classDef app fill:#e1f4ee,stroke:#1f8a6a,color:#0c3a2c
    classDef store fill:#fdf1d6,stroke:#b9800f,color:#4a3300
    classDef out fill:#eceff3,stroke:#6b7785,color:#1b2330,stroke-dasharray: 4 3
```

In both diagrams: blue is setup, purple is NekoServer's own services and jobs, green is the apps, yellow is storage, and the dashed box is outside the server.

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
