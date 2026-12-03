NekoServer has two main components. The **Python installer** collects settings and configures the machine. The **Rust runtime** serves the dashboard and runs scheduled jobs under systemd. Paths in this guide are relative to the repository’s `nekoserver/` directory unless otherwise noted.

<a name="in-one-paragraph"></a>

## How the components fit together

Run setup for an installation, configuration change, or recovery. It prepares Docker apps, storage, the private gateway, and systemd units. After setup, systemd runs `nekoserver-runtime` for the dashboard, backups, checks, and updates. Your devices reach the apps through the gateway.

```mermaid
flowchart LR
    Setup["Python installer"] --> Apps["Docker apps"]
    Setup --> Units["systemd services and timers"]
    Units --> Runtime["Rust runtime"]
    Runtime --> Apps
    Runtime --> Storage["Apps, media, and backup drives"]
    Devices["Your devices"] --> Gateway["Private HTTPS gateway"]
    Gateway --> Apps
    Devices --> Dashboard["Dashboard"]
    Dashboard --> Runtime
```

## Setup

1. **Bootstrap.** `install.sh` checks root access, takes the setup lock, refreshes package lists, and prepares the runtime. `runtime/build.py` verifies the prebuilt binary against the build record or compiles it locally.
2. **Collect answers.** `wizard.py` and `guided_setup.py` handle questions defined in `questions.py`. `setup_gui.py` and `setup-gui/` provide the browser interface. Answers are saved to `my-config.json` beside the installer.
3. **Apply configuration.** `installer.py` calls each module’s `run()` in dependency order using `DEPENDENCIES`. Modules configure storage, Docker, apps, backups, the gateway, and dashboard. They write runtime settings under `/etc/nekoserver-*` and install systemd units.
4. **Record progress.** Setup records completed steps for resuming and keeps a release copy under `installer/releases/v<version>/` on the apps drive for rollback.

## The runtime

`runtime/src/main.rs` lists the runtime commands. systemd starts each job on its schedule.

| Cadence | Job | Runtime code |
| --- | --- | --- |
| Daily | Find new app versions and NekoServer releases | `updates.rs`, `maintenance.rs` |
| Nightly | Back up app and host settings | `app_snapshot.rs`, `host_snapshot.rs`, `backup.rs` |
| Weekly | Copy photos and files to backup storage or USB | `backup.rs` |
| Weekly update night | Snapshot and update apps one at a time, then (2.0) apply system security updates | `maintenance.rs`, `system_update.rs` |
| First day of the month | Verify backups, test app snapshot restores, then (2.0) apply remaining system updates | `maintenance.rs`, `system_update.rs` |
| Every few minutes | Collect dashboard readings and determine what needs attention | `collect.rs`, `notify.rs` |
| Continuous | Serve the dashboard and handle authorized actions | `serve.rs`, `control.rs` |
| Every 10 minutes on 2.0 builds | Check the Family Nest schedule and service work | `nest/` |

Job results go to `reports/jobs/<job>.json` on the apps drive. The dashboard uses these reports for status and error details. Resume records under `/etc/nekoserver-backups/*-resume.json` help the corresponding service finish or roll back interrupted operations.

## The dashboard

| Service | Responsibility |
| --- | --- |
| **Web server** · `serve.rs` | Serves the UI from `dashboard/` and displays readings. It runs without administrative privileges. |
| **Control service** · `control.rs` | Performs actions such as restarts and upgrades. It requires the dashboard PIN even on the server itself, except for local fan and light controls. Repeated incorrect PINs trigger a device lockout. |

## Reaching the apps

Apps listen on `127.0.0.1`. The gateway provides private HTTPS access through `tailscale serve` (`modules/gateway_tailnet.py`) and optional LAN access via Caddy (`modules/gateway_lan.py`). The dashboard is available locally and over the private connection. [Remote access guide](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/GATEWAY.md)

## Updates and upgrades

| Operation | Safeguards |
| --- | --- |
| **App update** | Waits for the configured settling period, takes a snapshot, applies the update, and restores the snapshot if verification fails. |
| **System update** (2.0) | Applies security fixes on update night and remaining updates on monthly maintenance night. Full-system updates on rolling distributions require a bootable system snapshot. Distribution version upgrades are handled by the administrator. |
| **NekoServer upgrade** | `upgrade.py` downloads and applies the new release using saved settings. It checks previously working steps and rolls back to the retained release on failure. `/etc/nekoserver-backups/upgrade.json` records progress for recovery after interruption. |

## Family Nest

[Family Nest](Family-Nest) is a 2.0.0 feature. The server side uses restic to hold each household’s backups in a fixed-size, append-only slot. The sender encrypts its files before transfer, and the host applies retention locally. Implementation begins in `runtime/src/nest/` and `modules/family_nest.py`.

Development features include a dedicated Tailscale backup container (`<server>-nest`), backups to multiple nests, and a separate Tailscale library container (`<server>-library`) for Jellyfin, Navidrome, and Seerr. The library components are `runtime/src/nest/library.rs` and `modules/family_library.py`. Check the [Family Nest release status](Family-Nest) for availability.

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

[Browse the source](https://github.com/fp581/NekoServer-All/tree/main/nekoserver) · [Contributing guide](https://github.com/fp581/NekoServer-All/blob/main/CONTRIBUTING.md)
