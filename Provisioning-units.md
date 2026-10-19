<!--
triggers:
  MAST_provisioning:
    - server/check_and_provision.py
    - server/prov/registry.py
    - server/unit-registry.json
    - server/deploy/**
    - server/setup-smb-share.ps1
    - server/prov/bootstrap_payload.py
    - client/bootstrap.ps1
    - client/bootstrap-elements.json
    - client/bootstrap-payload.json
    - tools/fleet-drift-report.py
    - README.md
    - docs/provisioning-server-setup.md
    - server/lib/mast-firmware.ps1
    - server/data/firmware-baseline.json
    - server/data/staging-hosts.json
    - server/prov/relay.py
    - tools/blobstore.py
    - vm/run-prov-test.py
    - vm/test-suite.py
-->

# Provisioning units

Runbooks for keeping the MAST unit PCs (`mast01`, `mast02`, …) provisioned. The tooling lives in [MAST_provisioning](https://github.com/The-MAST-project/MAST_provisioning). A Python driver on the **provisioning server** builds a per-unit payload, each unit pulls it over SMB, and the unit runs its installers and verify steps locally. Units are Windows throughout; the driver runs on Windows or Linux.

Building a provisioning server from a bare machine (prerequisites, asset cache, `vault/`, SMB share, NTP, firewall, DNS) is in [docs/provisioning-server-setup.md](https://github.com/The-MAST-project/MAST_provisioning/blob/main/docs/provisioning-server-setup.md), steps 1–8. This page covers what is done once the server exists.

> **Unverified:** the provisioning server is labcomp2. The repo itself only says "the prov server"; this comes from team notes.

## Bring up a new physical unit

This is the only path run by hand; everything after step 4 is done by the provisioning loop.

1. Install Windows IoT on the unit and complete OOBE.
2. On the provisioning server, stage the bootstrap payload onto a USB stick from the repo's `server/` directory:

   ```cmd
   cd server
   python -m prov.bootstrap_payload --repo .. --cache C:\MAST\provider-assets stage --out E:\
   ```

   It stages the files listed in `client/bootstrap-payload.json` flat onto the stick (`bootstrap.cmd`, `bootstrap.ps1`, `mast-client-util.ps1`, the BIOS power-policy reader and its baseline, and the Npcap and OpenSSH installers) and prints the payload hash. After changing any of those files, also keep the new version on the relay, so it can still be staged once its installers have left the repo:

   ```cmd
   python -m prov.bootstrap_payload --repo .. --cache C:\MAST\provider-assets snapshot
   ```

   The dev VM gets the same files on its autounattend ISO instead.
3. On the unit, open an **elevated** Command Prompt and run `bootstrap.cmd` from the stick (add `-MastHostName mastNN` if needed). The `.cmd` wrapper enables script execution for the session and invokes `bootstrap.ps1`; do not run the `.ps1` directly. Wait for `[OK]`.
   - It first checks for **64 GB of RAM** and a **free drive letter D:**, both needed by the `imdisk` provider's 32 GB RAM-backed `D:`. If either is missing it stops before changing anything; fit the memory (or pull the disk holding `D:`) and re-run. The USB stick itself occupying D: is recognized and is not a failure.
   - It also reads the BIOS power policy (see [Firmware baseline](#firmware-baseline-bios-power-policy)). A red banner here needs attention but does not block.
4. **Unplug the bootstrap drive** when the run says to, before any reboot. A drive left in takes `D:` back on the next boot. Nothing automates this; bootstrap no longer ejects the volume.
5. Once bootstrap completes, the unit is reachable over WinRM HTTP on port 5985. Add the unit to the registry (see [Add a unit to the registry](#add-a-unit-to-the-registry)). The next cycle provisions it.

## Add a unit to the registry

`server/unit-registry.json` (tracked in the repo) lists every unit the driver manages. Add an entry:

```json
{
  "hostname": "mast09",
  "site": "ns",
  "timezone": "Asia/Jerusalem",
  "maintenance_window": { "start_hour": 0, "end_hour": 24 }
}
```

- `hostname` must be the DNS-resolvable computer name, never an IP address.
- `site` is required: `ns` (Neot Smadar) or `wis` (Weizmann). It selects the site profile under `server/providers/config-bootstrap/sites/`.
- `timezone` is an IANA id.
- `maintenance_window` hours are unit-local. Outside the window the hash check still runs, but transfer, execute and reboot are skipped (`MAINT_SKIP`).
- `modules` (optional) restricts the unit to a subset of providers; omit it for the full set.

Land the change through a pull request; the next cycle after the provisioning server's checkout has it picks the unit up.

## Excluded units

An entry carrying `"excluded": "<reason>"` is left out of every run that does not name it, and the run logs `UNIT_EXCLUDED` with the reason. Naming the unit in `--only-hosts` still runs it, so treat that as a deliberate override. Today **mast00** (the development unit) and **mastw** (the Weizmann site unit) are excluded this way ([MAST_provisioning#240 Leave excluded registry entries out of runs that do not name them](https://github.com/The-MAST-project/MAST_provisioning/pull/240)).

## Run the driver by hand

From the repo root on the provisioning server, after `pip install -r server/requirements.txt`:

```sh
python server/check_and_provision.py --dry-run                     # what would run, changes nothing
python server/check_and_provision.py                               # one full cycle, then exit
python server/check_and_provision.py --only-hosts mast03 --force   # force-provision one unit now
python server/check_and_provision.py --maint-window-start 0 --maint-window-end 24   # ignore windows, fleet-wide
```

- `--force` skips the hash comparison and re-runs provisioning even if the unit looks current, which is useful after suspected install corruption.
- `--only-hosts` takes a comma-separated list.
- `--modules` limits the run to named providers.
- Exit codes: `0` all OK or skipped, `1` at least one unit failed, `2` fatal startup error.

Each run reads `server/unit-registry.json`, builds a per-unit staging payload, compares its hash to the unit's installed manifest, and provisions every unit whose hash changed.

Logs are under `C:\MAST\logs\prov\` on a Windows server: one `sessions\run-<ts>\run-<ts>.log` per run, and `activity.csv` with one row per unit per run. To follow a run live:

```powershell
Get-Content C:\MAST\logs\prov\sessions\run-*\*.log -Wait
```

## Run the loop as a service

The autonomous loop is `check_and_provision.py --loop`. It runs a cycle over all registered units, sleeps `--interval-seconds` (default 1800), and repeats. Per-unit maintenance windows gate the disruptive steps, so each unit provisions only inside its window. A cycle that throws is logged and does not stop the loop. SIGINT or SIGTERM stops it after the current cycle, or wakes it from the wait between cycles. `--max-cycles N` bounds a run, for a supervised one-shot or a test.

Install the dependencies first: `pip install -r server/requirements.txt` (pywinrm, paramiko, and `tzdata` on Windows).

> **Unverified:** whether the loop runs unattended in production today. As of the repo README, every fleet run so far has been a one-shot invocation, and `--loop` under a supervisor has only been exercised on the dev VM.

**Linux (systemd).** Edit [server/deploy/mast-provision.service](https://github.com/The-MAST-project/MAST_provisioning/blob/main/server/deploy/mast-provision.service) for the host (paths, `User`, `MAST_SERVER_ROOT`), then:

```sh
sudo cp mast-provision.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now mast-provision
journalctl -u mast-provision -f
```

**Windows (NSSM).** A Startup scheduled task also works; with NSSM:

```cmd
nssm install MAST-Provision "C:\Python312\python.exe" "server\check_and_provision.py --loop"
nssm set MAST-Provision AppDirectory "<path to the MAST_provisioning checkout>"
nssm set MAST-Provision AppStopMethodConsole 15000
nssm start MAST-Provision
```

`AppStopMethodConsole` makes NSSM's stop arrive as Ctrl-C, which the loop handles gracefully. On Windows the log root defaults to `<SystemDrive>\MAST`; set `MAST_SERVER_ROOT` to override.

**Check it is alive.** `nssm status MAST-Provision` (or `systemctl status mast-provision`). Each cycle prints `[loop] cycle N start` and `[loop] cycle N end exit_code=<n>`; `exit_code=1` means some unit failed or was unreachable, so check `activity.csv` for which.

**Pause and resume.** `nssm stop MAST-Provision` / `nssm start MAST-Provision`, or `sudo systemctl stop|start mast-provision`. A stop lets the current cycle finish first.

## Update a module

1. Put the new installer in `server/providers/<module>/assets/` (binaries go through git-LFS).
2. Update the version reference in `server/providers/<module>/module.json`.
3. Check the build: `powershell.exe -File build\build-mast.ps1 -HostName mast01`.
4. Merge, then trigger a run (or wait for the next cycle). Only units whose per-module content changed re-run that module.

Writing a new provider is covered in the README's [Adding or modifying a module](https://github.com/The-MAST-project/MAST_provisioning/blob/main/README.md#adding-or-modifying-a-module).

## Rotate the SMB transfer password

1. Update `smb.pass` in `vault\creds.json` on the provisioning server (the fleet account's password: ask the team).
2. Re-run `server\setup-smb-share.ps1` elevated. It updates the `mast-transfer` account and re-applies share permissions.
3. Nothing changes on the units; they receive the credential with each provisioning run.

## Check the fleet for drift

`tools/fleet-drift-report.py` is a **read-only** cross-unit report over SSH: each unit's installed modules and versions (from `C:\MAST\installed-manifest.json`, with a module-version matrix flagging divergences; a unit without one shows `NO-MANIFEST`), its bootstrap version (from `C:\MAST\bootstrap-manifest.json`), its BIOS power policy, and its OS patch level. It changes nothing on the units. Run it from the repo root on the provisioning server:

```sh
python tools/fleet-drift-report.py                       # every unit in unit-registry.json
python tools/fleet-drift-report.py --hosts mast02,mast03
python tools/fleet-drift-report.py --build-manifest staging/mast03/01-provisioning/build-manifest.json
python tools/fleet-drift-report.py --json report.json --csv report.csv
python tools/fleet-drift-report.py --from-json report.json   # re-render a saved run, no SSH
```

Exit code `0` = all units in sync and on the current bootstrap, `2` = drift, an outdated bootstrap, a missing manifest or an unreachable unit found, `1` = tool error. The OS patch section is informational and does not affect the exit code. Only the live SSH gather needs pywinrm/paramiko; `--from-json` and `--build-manifest` work without them.

### The report says a unit is behind

The bootstrap section groups what a unit is missing by **who fixes it**:

```
  mast02: v2 OUTDATED (current 13)
      self-heals next cycle : service-trim, timezone-israel-dst
      NEEDS A CONSOLE VISIT : npcap
      on-demand             : openssh-from-msi
      provider              : execution-policy
      re-asserted 2026-08-25T06:59:44Z (7 routine element(s) applied)
```

- **`self-heals next cycle`**: nothing to do. The `bootstrap-reassert` provider applies these on every provisioning cycle. Trigger a cycle to get them sooner.
- **`NEEDS A CONSOLE VISIT`**: first-touch work (account, autologon, rename) or work that needs an interactive session. Nothing remote applies it; someone must run bootstrap at the unit's console.
- **`on-demand`**: can be repaired remotely, but never on a routine run, because these elements reinstall the transport the run travels over. Repair one unit at a time over the *other* channel (see below).
- **`provider`**: owned by a provisioning provider and re-asserted on its own schedule. Nothing to do.
- **`re-asserted <when>`**: an annotation, not an all-clear. A re-assert does not advance `bootstrap_version`, so the unit stays flagged while a console item is outstanding.

`UNSTAMPED` means the unit predates bootstrap version stamping, so every element is listed as unverified. That is not the same as broken: it is the same work order with no evidence to narrow it. The `RESULT` block at the end names only the units that need a person, or says that every gap self-heals on the next cycle.

### Re-assert bootstrap on an already-provisioned unit

On the unit, from the staged copy of `bootstrap.ps1`:

```powershell
.\bootstrap.ps1 -ReassertOnly                                 # every 'routine' element
.\bootstrap.ps1 -ReassertOnly -Elements locale-en-us,service-trim
.\bootstrap.ps1 -ReassertOnly -Elements openssh-from-msi      # fix sshd, run over WinRM
.\bootstrap.ps1 -ReassertOnly -Elements winrm-http-basic      # fix WinRM, run over SSH
```

No prompts, no reboot, and no first-touch work (no hardware preflight, account, autologon, rename, Npcap or media handling). The run records a `reassert` block in `C:\MAST\bootstrap-manifest.json` but leaves `bootstrap_version` unchanged. An `on-demand` element runs only when named. Naming a `console` or `provider` element, or an unknown id, refuses the whole run (exit 1, nothing applied). The element list and each element's class are in [client/bootstrap-elements.json](https://github.com/The-MAST-project/MAST_provisioning/blob/main/client/bootstrap-elements.json).

## Firmware baseline (BIOS power policy)

A unit must power back on when mains returns: `Advanced -> APM Configuration -> Restore AC Power Loss = S0 State` in BIOS setup. Provisioning can read this setting but not write it, so a wrong value is always fixed by hand at the console. Bootstrap and the `power-management` verify step compare the setup varstore against `server/data/firmware-baseline.json`, keyed by baseboard product and BIOS version, and report one of:

| Status | Meaning |
|---|---|
| `match` | Fine |
| `field-drift` | A named power field is wrong; fix it in BIOS setup |
| `unknown-baseline` | No baseline for this board and BIOS version, or a varstore length the baseline does not describe; re-baseline (below) |
| `blob-drift` | The hash moved but every named field is right; reported only |
| `unavailable` | No such variable (dev VM, legacy BIOS) |

### Re-baseline after a BIOS update, or add a board

A BIOS update or a new board model invalidates both the hash and the field offsets, so the unit reports `unknown-baseline` until it is added.

1. At the console, confirm `Restore AC Power Loss` reads `S0 State` and the APM wake sources read `Disabled`. The baseline must be checked by eye.
2. On the unit, dump the varstore:
   `. mast-firmware.ps1; $s = Get-MastFirmwareSetup; $s.Sha256; $s.Length; [Convert]::ToBase64String($s.Bytes)`
3. To find a field's offset: dump, toggle **that one setting** in BIOS setup, save, reboot, dump again, and diff. Exactly one byte moves; that is the offset, and its value in the known-good dump is the field's `expect`. Change one setting per pass or the diff is ambiguous. Offsets are measured, never derived from the vendor's setup-item catalog, which keeps order but not spacing.
4. Add a `boards[]` entry to `firmware-baseline.json` (`baseboard_product`, `bios_version`, `setup_length`, `setup_sha256`, `setup_base64`, `captured_from`, `captured_at`, `verified_by`, `fields`). `server/tests/mast-firmware.Tests.ps1` checks the entry is consistent.
5. **Re-cut the bootstrap USB (or the dev VM's ISO).** The reader and baseline travel on the bootstrap medium, so an old stick reports `unknown-baseline` on good hardware.

Known offsets for `PE2100U-C7136ES` BIOS `1.03.00` (measured on mast08, 2026-08-24): `Restore AC Power Loss` = 3378 (expect 1), `Power On By PCIE/PCI` = 3380 (expect 0), `Power On By Ring` = 3381 (expect 0).

## Remote sites: the staging host

A unit pulls its payload over SMB, so it must reach TCP 445 on whatever serves it. At a site, that means a host on the units' own VLAN. A site declares one in [server/data/staging-hosts.json](https://github.com/The-MAST-project/MAST_provisioning/blob/main/server/data/staging-hosts.json); the driver builds locally, rsyncs the payload there, and points the unit at that host's read-only `mast-provisioning` share. A site with no entry pulls from the provisioning server directly (the bench and the dev VM).

At Neot Smadar (`ns`) the staging host is mast-ns-control. It keeps a **blobstore** (each distinct file once, named by SHA-256), and each unit's payload is a tree of hardlinks into it, so a sync sends only new blobs. The run log's `RELAY_SYNC_OK` line carries `blobs_sent=`.

- **Never edit a file in a host tree in place.** It is a hardlink; the write lands in the blob every other tree shares. Unlink and replace.
- `tools/blobstore.py gc` frees blobs that no host tree or snapshot references. It is manual; run it with `--dry-run` first. Nothing prunes snapshots yet, so in practice it frees nothing.
- Setting up a new staging host, and the rsync/ssh pitfalls on a Windows build host, are in [provisioning-server-setup.md, Step 4c](https://github.com/The-MAST-project/MAST_provisioning/blob/main/docs/provisioning-server-setup.md#step-4c---staging-host-for-a-remote-site-elevated-once).

## Troubleshooting

Run-log event names, and what to check:

**`UNIT_UNREACHABLE` / unit shows UNREACHABLE.** In order:
1. DNS from the provisioning server: `[System.Net.Dns]::GetHostAddresses('mastNN')`.
2. WinRM port: `Test-NetConnection mastNN -Port 5985` must show `TcpTestSucceeded : True`.
3. Is the unit powered on and past Windows login? WinRM starts after login.
Units may not answer ping; SSH or WinRM reachability is the real test.

**`PREFLIGHT_UNIT_SMB_FAIL`.** The unit cannot open TCP 445 to the staging address. This is checked before the build, so nothing was built. It tests reachability only; an authentication problem is reported later, by the pull. Read `address` in the event (a `PROV_ADDR_FALLBACK` just above means the driver fell back to the server's name, which the unit must resolve itself). From the unit, run `Test-NetConnection <address> -Port 445`, then check the server's inbound 445 rule and the path between the subnets.

**`TRANSFER_FAIL` (robocopy error).** The unit could not use `\\<address>\mast-staging`. The driver builds the UNC from the server's address on the route to that unit, not its hostname, so the unit resolves nothing (logged as `PROV_ADDR`; `src_unc` in `TRANSFER_START` is the address actually used).
1. Confirm the share exists on the server: `Get-SmbShare -Name mast-staging`.
2. From the unit, map the share manually, using the address from `PROV_ADDR`: `net use \\<address>\mast-staging /user:mast-transfer <password>`.
3. Check that inbound TCP 445 is allowed on the server (setup guide, Step 5).
4. If authentication fails, re-run `setup-smb-share.ps1` to resync the account with `vault\creds.json`.

**`EXECUTE_FAIL` or a smoke failure.** Read the unit's latest `C:\MAST\logs\sessions\<run>\provisioning-execute.log` and find the first `[FAIL]` line; it names the module and exit code. From the provisioning server:

```powershell
$cred = Get-Credential   # the unit's mast account
Invoke-Command -ComputerName mastNN -Credential $cred -ScriptBlock {
    Get-ChildItem C:\MAST\logs\sessions | Sort-Object LastWriteTime | Select -Last 1 |
        ForEach-Object { Get-Content (Join-Path $_.FullName 'provisioning-execute.log') }
}
```

Installer-level problems live in `server/providers/<module>/provide-<module>.ps1`.

**`BUILD_FAIL`.** `build-mast.ps1` failed before the payload was staged. Run the build by hand and read its output: `powershell.exe -ExecutionPolicy Bypass -File build\build-mast.ps1 -HostName mast01`. Common causes: a missing asset in `server\providers\<module>\assets\`, a git-LFS pointer instead of the real binary, or a missing `vault\creds.json`.

**Lock file left after a crash.** If `C:\MAST\execute.lock` remains on a unit after a crashed run, delete it and trigger a fresh run:

```powershell
Invoke-Command -ComputerName mastNN -Credential $cred -ScriptBlock {
    Remove-Item C:\MAST\execute.lock -Force -ErrorAction SilentlyContinue
}
```

## Dev/test loop (VirtualBox)

For debugging modules without a physical unit, a VirtualBox VM on the same Windows host stands in for a unit, driven by `vm/run-prov-test.py` instead of the production loop. One-time host and VM setup is in the README's [Dev/test loop](https://github.com/The-MAST-project/MAST_provisioning/blob/main/README.md#devtest-loop-windows-host--virtualbox-vm) and the setup guide's [Dev/test variant](https://github.com/The-MAST-project/MAST_provisioning/blob/main/docs/provisioning-server-setup.md#devtest-variant-virtualbox-on-the-same-host).

`--host-unit` is the WinRM target (a hostname preferred); `--hostname` is the Windows hostname the build is for.

```powershell
python .\vm\run-prov-test.py --host-unit mast01 --hostname mast01                          # one cycle, all modules
python .\vm\run-prov-test.py --host-unit mast01 --hostname mast01 --build-only             # build only, no transfer or execute
python .\vm\run-prov-test.py --host-unit mast01 --hostname mast01 --build-transfer-verify  # build, HTTP transfer to C:\mast-staging, verify steps only
python .\vm\run-prov-test.py --host-unit mast01 --hostname mast01 --repeat 3               # restore the post-prepare snapshot between cycles
python .\vm\run-prov-test.py --host-unit mast01 --hostname mast01 --modules python,mast    # a subset
```

Cycle logs land in `C:\MAST\logs\dev\<timestamp>-cycle<N>\results.json`.

`vm/test-suite.py` wraps `run-prov-test.py` in named, repeatable scenarios (full provision, mid-stream failure, recovery without snapshot reset, per-module idempotency after a manifest wipe, and stubs for future work):

```powershell
python .\vm\test-suite.py --list                                           # every scenario, ACTIVE or STUB
python .\vm\test-suite.py --scenario full-provision --host-unit mast-wis-01
python .\vm\test-suite.py --all --host-unit mast-wis-01                    # STUBs report SKIP
```

Suite results land in `C:\MAST\logs\dev\tests\<UTC-stamp>\suite-results.json`. For one-off WinRM debugging scripts, follow [vm/DEBUGGING.md](https://github.com/The-MAST-project/MAST_provisioning/blob/main/vm/DEBUGGING.md).
