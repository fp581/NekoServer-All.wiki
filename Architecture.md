NekoServer has two main components. The **Python installer** collects settings and configures the machine. The **Rust runtime** serves the dashboard and runs scheduled jobs under systemd. This page describes **v1.2.8** and labels the Family Nest work in **v2.0.0-rc.13**. Paths are relative to the repository’s `nekoserver/` directory unless otherwise noted.

<a name="in-one-paragraph"></a>

## How the components fit together

Run setup for an installation, configuration change, or recovery. It prepares Docker apps, storage, the private gateway, and systemd units. After setup, systemd runs `nekoserver-runtime` for the dashboard, backups, checks, and updates. Your devices reach the apps through the gateway.

**Setup builds the server.** It runs when you install, change a setting, or upgrade, and then it is done.

![What setup builds: you run setup in a terminal, or press Upgrade or Add apps on the dashboard; installer.py runs each step and sets up the Docker apps, the systemd units, the private gateway, the drives and the runtime settings.](images/architecture-setup.svg)

**The running server.** After setup, systemd keeps the dashboard up and starts each job on its schedule. Everything in the two middle boxes is one program, `nekoserver-runtime`.

![The running server: you reach the apps through the private gateway and the dashboard through its web server; the control service acts on the apps; jobs started by systemd timers write status, update and back up the apps, and talk to alert services, GitHub and another household's server.](images/architecture-running-server.svg)

Both diagrams use the C4 model's notation: each box names a part, its technology in brackets and what it does; a cylinder is storage; grey is outside the server; a solid arrow asks or acts, a dashed arrow reads or writes data.

Every job writes its result to `reports/jobs/<job>.json` on the apps drive, which is where the dashboard reads what happened. Parts marked (2.0) are in the 2.0 release candidates.

## Setup

1. **Bootstrap.** `install.sh` checks root access, takes the setup lock, refreshes package lists, and prepares the runtime. It calls `native_runtime.py take-release-build` to try the verified release binary and uses `runtime/build.py` for a local build when needed. [Runtime build details](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/RUST-RUNTIME.md#the-releases-ready-built-runtime)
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
| Every 10 minutes in v2.0.0-rc.13 | Check for scheduled Family Nest backups | `nest/` |

Job results go to `reports/jobs/<job>.json` on the apps drive. The dashboard uses these reports for status and error details. Resume records under `/etc/nekoserver-backups/*-resume.json` help the corresponding service finish or roll back interrupted operations.

## The dashboard

| Service | Responsibility |
| --- | --- |
| **Web server** · `serve.rs` | Serves the UI from `dashboard/` and displays readings. It runs without administrative privileges. |
| **Control service** · `control.rs` | Performs actions such as restarts and upgrades. It requires the dashboard PIN even on the server itself, except for local fan and light controls. Repeated incorrect PINs trigger a device lockout. |

## Reaching the apps

App backends listen on `127.0.0.1`. The gateway publishes selected apps through `tailscale serve` (`modules/gateway_tailnet.py`) and can give those apps LAN addresses via Caddy (`modules/gateway_lan.py`). Administrative download apps stay on loopback. The dashboard is available locally and, when enabled, over Tailscale. [Remote access guide](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/GATEWAY.md)

## Updates and upgrades

| Operation | Safeguards |
| --- | --- |
| **App update** | Waits for the configured settling period, snapshots the app, applies the update, and restores the snapshot if verification fails. Major app upgrades need approval. |
| **Linux package check** | The **System** tab displays information gathered daily by `nekoserver-system-check.timer`, which runs the runtime's `system-check` command (`system_check.rs`). Administrators apply OS updates using the distribution’s tools. Setup also manages its own dependencies and performs a full system update when run from a terminal on Arch. |
| **NekoServer upgrade** | `upgrade.py` downloads and applies the new release using saved settings. It checks previously working steps and rolls back to the retained release on failure. `/etc/nekoserver-backups/upgrade.json` records progress for recovery after interruption. Dashboard upgrades leave Linux packages to the administrator. |

[v1.2.8 maintenance guide](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/MONTHLY-MAINTENANCE.md#system-updates)

## Family Nest

[Family Nest](Family-Nest) is available in the v2.0.0-rc.13 prerelease. The server side uses restic to hold each household’s backups in a fixed-size, add-only space. The sender encrypts its files before transfer, and the nest deletes old backups by its own rules. Implementation begins in `runtime/src/nest/` and `modules/family_nest.py` in the prerelease tag.

For more than one nest and the shared family library, see [Family Nest](Family-Nest#planned-features).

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

[Browse stable source](https://github.com/fp581/NekoServer-All/tree/v1.2.10/nekoserver) · [Browse prerelease source](https://github.com/fp581/NekoServer-All/tree/v2.0.0-rc.13/nekoserver) · [Contributing guide](https://github.com/fp581/NekoServer-All/blob/main/CONTRIBUTING.md)
