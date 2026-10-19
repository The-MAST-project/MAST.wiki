<!--
triggers:
  MAST_unit.2024-12-12:
    - README.md
    - src/app.py
    - src/imagers/usb_link.py
    - .vscode/launch.json
  MAST_common:
    - opmode.py
    - const.py
    - dlipowerswitch.py
    - mast_logging.py
  MAST_supervision:
    - README.md
    - __main__.py
    - api.py
-->

# Running a unit

Starting and stopping a MAST unit's software, power-cycling its hardware, and reading its health. Commands run on the unit computer (`mastNN`, Windows) unless noted. On-unit HTTP calls must bypass the proxy: always use `curl --noproxy '*' http://127.0.0.1:<port>/...` and check that the body is JSON, since a proxy error page also exits 0.

## Ports

| Service | Port | Base path |
|---|---|---|
| Unit service | 8000 | `/mast/api/v1/unit` |
| Supervisor status | 8004 | `/mast/api/v1/supervisor` |

## Starting the unit service

The service is `src/app.py` in MAST_unit, run from the role's shared venv (MAST_common sits beside it as `<top>/common`, reached through the venv's `mast.pth`):

```
cd <top>\unit\src
python app.py [--log-level DEBUG]
```

On a unit computer it is normally started from VS Code with the **MAST unit** launch configuration in [`.vscode/launch.json`](https://github.com/The-MAST-project/MAST_unit.2024-12-12/blob/main/.vscode/launch.json). `uvicorn app:app` does not work.

`app.py` starts the supporting programs (PWI4, PWShutter and ps3cli, waiting up to 30 s for PWI4), builds the unit, and serves the API.

### What happens next depends on the opmode

The **opmode** is read once at startup, from the `MAST_OPMODE` environment variable, else the unit's configuration, else `development`:

| Opmode | Behavior |
|---|---|
| `development` | The unit **starts up immediately**, with no command: the **covers open**, the mount powers its fans and homes, and the other components start. |
| `production` | The unit waits for `PUT /mast/api/v1/unit/startup`. |

So a `development` start in daylight opens the covers. Plan the shutdown as part of any daytime test run, and check the roof before anything that depends on exposure.

### Stopping

```
curl --noproxy '*' -X PUT http://127.0.0.1:8000/mast/api/v1/unit/shutdown
```

Shutdown aborts in-flight work, closes the covers and shuts the components down; it is accepted in any state and is idempotent. It leaves the **Mount outlet off**, so note the PDU outlet states before a test run and restore them afterward. Poll `GET /mast/api/v1/unit/status` to see it finish.

Developer detail (the `start_supporting_processes()` / `create_app()` / `main()` split) is in the [MAST_unit README](https://github.com/The-MAST-project/MAST_unit.2024-12-12/blob/main/README.md#running-the-service).

## The supervisor

`mast-supervisor` (repo [MAST_supervision](https://github.com/The-MAST-project/MAST_supervision)) waits for the network, RAM disk and share, reads the configuration, owns PWI4 / PHD2 / ps3cli, and launches VS Code (`development`) or the unit app (`production`). It is under construction: for now it runs from a console.

```
cd <top>
.venv\Scripts\python -m supervision --dry-run      # print role, opmode, programs and launch; exit
.venv\Scripts\python -m supervision --no-service   # run in this console with its window, until Ctrl-C
```

| Flag | Effect |
|---|---|
| `--dry-run` | Resolve and print what would be started, then exit (non-zero if the launch cannot be built) |
| `--no-service` | Run in this console (required until the Windows service lands) |
| `--no-gui` | No window; run headless |
| `--no-app` | Launch neither VS Code nor the app; only watch the app |

Its status is served on port 8004 for as long as it runs:

```
curl --noproxy '*' http://127.0.0.1:8004/mast/api/v1/supervisor/status
```

Port 8004 is also the one-supervisor-per-machine lock: a second copy that cannot take it exits with status 1. Stopping the supervisor leaves the programs it manages running. It logs to `mast-unit-supervisor-log.txt` beside the unit log (below).

## Power: the DLI PDU

Each unit has a Digital Loggers DLI V222 switched PDU, `mastpsNN` for unit `mastNN` (for example `mastps03` for `mast03`). It is on the site's power network, reachable from the unit computers. Outlets are numbered **right to left** on the PDU face, and the assignment is fleet-wide:

| Outlet | Load |
|---|---|
| 1 | Mount |
| 2 | Stage |
| 3 | Camera |
| 4 | Focuser |
| 5 | Covers |
| 6 | Computer |
| 7 | CameraUSB |
| 8 | Outlet8 (unassigned) |

To power-cycle a hung device, cycle its outlet from the PDU's web UI (`http://mastpsNN` from a unit computer). Outlet 6 is the unit computer: cycling it from a session on that computer cuts the session.

After any power cycle of the mount, it must re-home (next section).

The unit software sets each PDU's **power-loss recovery mode** to *return to pre-powerloss state* when it detects the switch, so outlets come back as they were after a site power cut. A new or replaced PDU not yet seen by the unit service still has the factory default (all outlets off).

> **Unverified:** whether outlet 7 (`CameraUSB`) actually feeds the camera's USB hub; it is named in configuration but its load was not checked on site.

## Home the mount before slewing

After **any** mount reconnect, PWI4 restart, unit-service restart or mount power cycle, home the mount before commanding a slew. A reconnected mount can report a position that is simply wrong, and slewing from a bad reference drives it somewhere it should not go.

Order: **find home, then start tracking, then the goto.**

```
PUT /mast/api/v1/unit/mount/find_home
PUT /mast/api/v1/unit/mount/start_tracking
```

Homing leaves tracking off, so re-assert it afterward. The unit's own startup sequence homes the mount for the same reason.

> **Unverified:** whether component-level endpoints such as `mount/find_home` are accepted while the unit runs in `production` opmode, which is governed through unit-level endpoints only. In `production`, a `PUT /mast/api/v1/unit/startup` (which homes the mount) may be the route.

## Health and degradation in the log

The unit logs to its folder on the operational share:

```
Z:\MAST\<hostname>\<observing-night>\mast-unit-log.txt
```

(on `mast-ns-control`: `/Storage/mast-share/MAST/<hostname>/<observing-night>/`). The night label turns at 12:00 UTC, so one night stays in one file. When the share is unreachable, the log falls back to `C:\MAST\` on the unit. A file named `mast-STARTUP-log.txt` holds records written before the configuration could be read; that is expected, not an error.

**`DEGRADED` lines** mark a condition that is not a fault but costs something. Each is one line, `DEGRADED <kind>=<value> ...`, at WARNING. Healthy verdicts are logged at INFO in the same `<kind>=<value>` form. To find them:

```
findstr /C:"DEGRADED" mast-unit-log.txt
```

Current kind:

| Line | Meaning |
|---|---|
| `usb-link=SuperSpeed chain="..."` (INFO) | The guide camera is on a USB 3 link. |
| `DEGRADED usb-link=HighSpeed chain="..."` (WARNING) | A USB 2.0 hub in the chain caps the camera's link. Logged once per session at imager startup; it never fails startup. The `chain` shows the hops to fix. |

For a full component-by-component picture, `GET /mast/api/v1/unit/status` reports each component, including one that failed to build (such a component has no routes of its own).
