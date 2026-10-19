<!--
triggers:
  MAST_common:
    - dlipowerswitch.py
  MAST_provisioning:
    - client/bootstrap.ps1
    - server/providers/nomachine/provide-nomachine.ps1
-->

# Troubleshooting

Symptom first, then what to do. For normal operation see [Running a unit](Running-a-unit) and [Access and remote work](Access-and-remote-work).

## NoMachine: black window on mast-ns-control that drops after 30 seconds

Usually not NoMachine. The host's GPU lost the monitors' EDID, so the desktop has no outputs and nothing to share. Over SSH, check the connectors:

```sh
for c in /sys/class/drm/card*-*; do printf '%-24s %-13s modes=%s\n' "$(basename "$c")" "$(cat "$c"/status)" "$(wc -l < "$c"/modes)"; done
```

If every connector shows `disconnected` with 0 modes, force a re-probe: `sudo sh -c 'echo detect > /sys/class/drm/<connector>/status'` for each connector (for example `card1-HDMI-A-1`), then reconnect. Only if the connectors are healthy, read the per-session log `~/.nx/node/*/session`; the server log's "crashed" wording is misleading.

## NoMachine: cannot connect to a unit, but SSH works

A known NoMachine 9.0.188 server crash (`0xC0000005` at `libnxdb.dll+0x6cb52`) trips its watchdog, after which `nxd` stops listening on port 4000. A milder form leaves the server up but reports *"No available desktops on this server"*. Provisioning prevents it by pinning `SessionHistory 0` and `UpdateFrequency 0` in `server.cfg`; a host missing those keys never got the fix. Recovery needs no reboot: in an elevated shell, restart the `nxservice` service, **then** run `nxserver --startup` (on its own, `--startup` answers *"server is disabled"*). Also check `nxserver --subscription`; an expired subscription stops the server too.

## All units dead after a site power cut

The DLI PDUs may have restored with all outlets off (the factory power-loss default). Set **Power Loss Recovery Mode** to *Return to pre-powerloss state* in the PDU's web settings, and switch the outlets back on. The unit software asserts this mode whenever it detects its switch, so this mainly affects a new or replaced PDU. Separately, each unit computer's BIOS must be set to power on when mains returns.

## Pointing suddenly wrong after a PWI4 crash or re-home

The pointing model is tied to the RA home reference, and PWI4's home reference differs between Alt/Az and Equatorial geometry. A model built after a geometry switch but **before re-homing** works until the next re-home, then fails silently. Fix: home the mount, then rebuild the pointing model. Prevent it by always re-homing immediately after any geometry change, before building a model. Tracked in [MAST_unit#14 Unit startup: validate the loaded pointing model against the current home reference](https://github.com/The-MAST-project/MAST_unit.2024-12-12/issues/14).

## mast-ns-control answers ping and accepts connections, but services hang

Seen when the system disk hung: SSH accepted the connection but sent no banner, Samba reported existing shares as missing, Grafana's health check said `database: failing`, and the dashboard returned 502 while nginx still served redirects. Nothing restarts remotely: `mast-ns-control` and `mast-ns-spec` are wired directly to mains, with **no PDU outlet**. Someone on site must power-cycle it, ideally watching the console. After boot, read `dmesg` for I/O errors on the root device, and do not fsck or reimage `/Storage` until it is known to be involved. Provisioning is blocked fleet-wide while the host is down.

> **Unverified:** the root cause of the 2026-09-28 outage. The drives read healthy after power-on; an NVMe controller hang on the system disk is the leading hypothesis.

## PHD2 windows render right to left

The Windows regional format was a right-to-left (Hebrew) locale. Set the regional format to **English (United States)**. Provisioning now sets `en-US` on every unit ([`client/bootstrap.ps1`](https://github.com/The-MAST-project/MAST_provisioning/blob/main/client/bootstrap.ps1)), so this should appear only on a machine that was not provisioned. Originally [MAST_provisioning#4 PHD2 windows render right-to-left (likely Windows Hebrew/RTL locale)](https://github.com/The-MAST-project/MAST_provisioning/issues/4).

## PHD2 will not start: "toupcam.dll was not found"

The DLL really is missing. The PHD2 x64 installer template inherited from upstream leaves `toupcam.dll` out, but the x64 `phd2.exe` loads it at startup. This is not a VC++ runtime or antivirus problem. Check the PHD2 install directory for `toupcam.dll`, and reinstall from a MAST PHD2 installer cut after the fix (2026-07-08).

> **Unverified:** which MAST PHD2 installer build first carries the fix, and whether the fix has been reported upstream to OpenPHDGuiding.
