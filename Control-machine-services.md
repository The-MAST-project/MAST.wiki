<!--
triggers:
  MAST_control:
    - root/README.md
    - root/home/mast/Makefile
    - root/etc/prometheus/prometheus.yml
  MAST_config_db:
    - README.md
    - Makefile
    - mast_restore_db.py
    - mast-restore-db
    - config.local.toml.example
    - files/etc/systemd/system/mast-monitor-db.service
  MAST_provisioning:
    - server/providers/windows-exporter-monitoring/**
-->

# Control machine services

Runbooks for the system services on **mast-ns-control**, the Linux control machine at Neot Smadar: the nginx front end, Prometheus and Grafana, and the MongoDB configuration database with its git backup. MAST-control, the observatory control application itself, is not covered here.

All commands run **on mast-ns-control** as the `mast` account unless a step says `sudo`.

## Host configuration: the `root/` tree

[MAST_control](https://github.com/The-MAST-project/MAST_control)'s `root/` directory mirrors part of the host's system configuration: `root/etc/nginx/conf.d/mast-ns-control.conf` is `/etc/nginx/conf.d/mast-ns-control.conf` on the host, and so on. **For the files it contains, the repo is authoritative.** Changes go repo → pull request → `make deploy-*` on the host; `/etc` is not edited by hand. Nothing deploys automatically on merge.

Files the tree does *not* contain (for example `grafana.ini`, private keys) stay authoritative on the host. The full list and rationale are in [root/README.md](https://github.com/The-MAST-project/MAST_control/blob/master/root/README.md).

### Check the host against the repo

```sh
cd <MAST_control checkout>/root/home/mast
make check-deployed
```

Read-only, no root needed, so it works as a cron line or a CI step as readily as by hand. One line per tracked file: `ok`, `DRIFTED` (with a unified diff, `-` host / `+` repo) or `MISSING`. It exits non-zero on any difference. A `tolerated` line is a known, accepted divergence (currently `mast-control.service`) and does not fail the check.

A `DRIFTED` line has two legitimate fixes: deploy the repo, or bring the host's change back into the repo through a pull request. The check never reconciles anything itself. It knows only the files listed in the Makefile's `DEPLOYED` variable, so a new file under `root/` needs an entry there too.

### Deploy nginx or Prometheus config

Run on the host, as root, from an up-to-date checkout there (`/home/mast/PycharmProjects/MAST_control`). The Makefile never reaches out over the network: no `ssh`, no `scp`.

```sh
cd <MAST_control checkout>/root/home/mast
sudo make deploy-nginx        # vhost -> /etc/nginx/conf.d, nginx -t, reload
sudo make deploy-prometheus   # promtool check, prometheus.yml -> /etc, SIGHUP, confirm
make check-deployed           # should now be clean
```

- `deploy-nginx` refuses while `/etc/nginx/sites-enabled/default` exists (both claim `default_server` on port 80, and nginx would fail to start, taking the host's whole web surface with it). Remove that symlink and re-run:

  ```sh
  sudo rm /etc/nginx/sites-enabled/default
  ```

  The live vhost is kept as `.bak` across the test and restored if `nginx -t` fails, so nginx keeps running on the previous config. The `.bak` is not matched by the `conf.d/*.conf` include, so it is inert.
- `deploy-prometheus` checks the file with `promtool` before copying, reloads with SIGHUP (the only reload this Prometheus accepts: the unit declares no `ExecReload`, and without `--web.enable-lifecycle` a `POST /-/reload` answers 403; SIGHUP costs no scrape gap), and waits up to 20 s for Prometheus to confirm the reload. If it does not confirm, the target fails and Prometheus is still on the previous config: check `journalctl -u prometheus -n 20`.
- `nginx -t` and `nginx -T` need root on this host, because the vhost reads `/etc/ssl/private/mast-ns-control.key`, which the `mast` account cannot open. Run without root, they report a spurious `[emerg] cannot load certificate key`.
- Certificates are a separate pair of targets, `make-certs` then `sudo make deploy-certs`; see the Makefile. `deploy-certs` installs certificates only, never the vhost: it reads the key `make-certs` leaves in `/tmp`, so it cannot ship a config-only change. Use `deploy-nginx` for the vhost.

## Monitoring: Prometheus and Grafana

Prometheus on mast-ns-control scrapes the fleet; Grafana (port 3000, served under `/grafana/` through nginx) shows the dashboards. The scrape config is tracked as [root/etc/prometheus/prometheus.yml](https://github.com/The-MAST-project/MAST_control/blob/master/root/etc/prometheus/prometheus.yml):

| Job | Targets |
|---|---|
| `prometheus` | `localhost:9090` |
| `linux-servers` | `mast-ns-control:9100` (node exporter) |
| `windows-servers` | every unit `mastNN:9182`, plus `mastw:9182` and `mast-ns-spec:9182` (windows_exporter) |

A powered-off unit reads down; no alerting is configured on it.

### Onboard a Windows machine

1. **Install the exporter.** On a unit, provisioning does this: the `windows-exporter-monitoring` provider in [MAST_provisioning](https://github.com/The-MAST-project/MAST_provisioning/tree/main/server/providers/windows-exporter-monitoring) installs windows_exporter as a service on TCP 9182. On a non-unit Windows host, install the same windows_exporter version with the same collectors and port.
2. **Check it answers:** on the machine, `http://127.0.0.1:9182/metrics` returns a page starting with `# HELP`.
3. **Add the target.** In MAST_control, add `'<hostname>:9182'` under the `windows-servers` job in `root/etc/prometheus/prometheus.yml`, by hostname (the instance label is what dashboards display). Open a pull request.
4. **Deploy** once merged: `sudo make deploy-prometheus`. Its output lists the active targets; confirm the new one is there.

> **Unverified:** which Grafana dashboard is the intended live one for Windows hosts, and whether the dashboards render the fleet's data correctly once scraped. Neither has been checked past the scrape config (see "What is established, and what is not" in [root/README.md](https://github.com/The-MAST-project/MAST_control/blob/master/root/README.md)).

## Configuration database (MongoDB)

mast-ns-control runs the MongoDB replica set (`rs0`, one member `mast-ns-control:27017`) that holds the `mast` configuration database every unit reads at startup. [MAST_config_db](https://github.com/The-MAST-project/MAST_config_db) holds its operational tooling:

- **`mast-monitor-db`**, a systemd service that watches the database through change streams and commits a full per-collection snapshot to the repo's `backup/` directory on every change, then pushes. **The repo is the backup**: every git commit is a restore point.
- **`mast-restore-db`**, which loads the backup at any git revision back into a database.

> **Note:** MAST_config_db is a **private** repository. Links into it on this page work only for team members.

### Deploy the replicator on a control host

As `mast`:

```sh
git clone git@github.com:The-MAST-project/MAST_config_db.git ~/PycharmProjects/MAST_config_db
cd ~/PycharmProjects/MAST_config_db
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp config.local.toml.example config.local.toml   # set [mongo] host, e.g. "mast-ns-control"
make install       # scripts to /usr/local/bin, unit to /etc/systemd/system (uses sudo)
make enable start
make status
```

- The checkout must live at `/home/mast/PycharmProjects/MAST_config_db` (the service's paths assume it) and must be able to push to GitHub as the bot identity in `config.toml`'s `[git]` table.
- `config.local.toml` is untracked and per site. It is the only place the Mongo host is set; the tracked `config.toml` names no host.
- `mongod` must run as a replica set (`replSetName: rs0`, as in `files/etc/mongod.conf`) for change streams; otherwise the replicator falls back to polling, which misses edits to existing documents.

### Operate it

```sh
make status        # systemctl status mast-monitor-db
make logs          # follow the journal; all output goes there
.venv/bin/python mast_mongo_monitor.py -c config.toml    # what the service runs, for a foreground run
```

**Service is `failed` with `status=78/CONFIG`.** The site file is missing, unreadable, malformed, or does not set `[mongo] host` (a malformed `config.toml`, a wrongly typed value, or a `[service] repo_path` that is not a git checkout fail the same way). `journalctl -u mast-monitor-db -n 3` shows one `CRITICAL` line naming the file. The service deliberately does not restart on this, and no timer restarts it either. Fix the file and restart:

```sh
cd ~/PycharmProjects/MAST_config_db
cp config.local.toml.example config.local.toml   # then set [mongo] host
sudo systemctl restart mast-monitor-db
```

An unreachable database is not a config error: the service exits 1 and systemd keeps restarting it.

**A dropped collection** keeps its directory under `backup/`, and a restore would recreate it. If the drop was intentional, remove it with `git rm -r backup/<collection>`. Startup logs a warning naming such directories.

### Restore the database

A restore point is a git revision of MAST_config_db. `mast-restore-db` reads the whole backup at that revision first (nothing changes if any file is bad), then drops and replaces each collection (documents inserted in file order) and compares it with its file.

By default the target server comes from the config (`config.toml` + `config.local.toml`) and the database is `[mongo] database`; `--uri` and `--db` override them.

```sh
mast-restore-db --list                                    # recent backup commits
mast-restore-db                                           # HEAD into the configured database
mast-restore-db --rev <commit> --db scratch               # an older state, into another database
mast-restore-db --uri 'mongodb://localhost:27017/?directConnection=true'   # a fresh server
```

| Exit code | Meaning |
|---|---|
| `0` | Restored and checked |
| `65` | Restored, but a collection differs from its file; investigate before going further |
| `66` | Backup unreadable; nothing changed |
| `78` | Config error |

- Collections in the target that are not in the backup are listed and left alone.
- **Not restored:** indexes (today every collection has only the default `_id` index), collection options and the replica-set config ([MAST_config_db#11 The backup does not cover indexes, collection options or the replica-set config](https://github.com/The-MAST-project/MAST_config_db/issues/11)).
- The tool runs anywhere with a checkout and its `.venv` (`CONFIG_REPO=/path/to/checkout mast-restore-db …`, or `.venv/bin/python mast_restore_db.py --repo … --config …`) and needs no `mongoimport` or `mongosh`. The config is loaded first, even for `--list` or with `--uri`, so the checkout still needs a `config.local.toml` setting `[mongo] host`; with `--uri` any placeholder value will do.

### Rebuild the database server from the backup

Used to replace or upgrade MongoDB (MongoDB 6.0 → 8.0 on mast-ns-control was done this way in 2026-10, with about 2.5 minutes of database downtime). The database is small, so a fresh install plus a restore is faster and safer than an in-place upgrade, and it exercises the backup end to end.

1. **Quiesce.** Stop MAST-control and the GUI, and hold config edits. Stop the replicator: `sudo systemctl stop mast-monitor-db`. Units keep running on their cached configuration and reconnect when the database returns.
2. **Record the restore point:** confirm the latest backup matches the live database, then `git -C ~/PycharmProjects/MAST_config_db log -1 --format=%h`.
3. **Take rollback copies:** a `mongodump --oplog`, then stop `mongod` and copy the data directory (`/var/lib/mongodb`) and `/etc/mongod.conf` aside. Keep the old packages available if a rollback would need them.
4. **Install the new server** with an empty data directory and the same `/etc/mongod.conf`. Hold the MongoDB packages (`apt-mark hold`) so no major upgrade happens silently.
5. **Initialize and restore:**

   ```sh
   mongosh --quiet --eval 'rs.initiate({_id: "rs0", members: [{_id: 0, host: "mast-ns-control:27017"}]})'
   mast-restore-db --rev <restore point> --uri 'mongodb://localhost:27017/?directConnection=true'
   ```

   Keep the member name `mast-ns-control:27017`; clients discover the member by that name. Expect exit 0 with every collection verified.
6. **Verify and resume:** `sudo systemctl start mast-monitor-db` (the journal should report no collection changed since the last backup), restart MAST-control and confirm it loads its config, and confirm units are reading again.
7. **If anything in step 5 or 6 fails**, stop `mongod` and the replicator, reinstall the old packages, and move the copied data directory and `mongod.conf` back.

> **Unverified:** MongoDB 8.0 is reported not to start on Linux kernels 6.19 and newer. mast-ns-control stays on the Ubuntu 24.04 GA kernel track, so the HWE kernel should not be installed while it runs 8.0. Re-check against MongoDB's release notes before any kernel change.
