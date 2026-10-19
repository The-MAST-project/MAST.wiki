<!--
triggers: {}
-->
# MAST wiki

Operational how-tos for the MAST team: how to reach the systems, run a unit, observe, calibrate, provision, and recover when something breaks.

Code and its developer documentation live in the [repos](https://github.com/The-MAST-project). Papers, posters and media live in the WAO/MAST Google Drive (ask the team for access).

> **This wiki is public.** Never put passwords, keys, share links or personal contact details here.

## Pages

- [Access and remote work](Access-and-remote-work): the dashboard, reaching services from outside the site, the Weizmann proxy, NoMachine
- [Running a unit](Running-a-unit): starting and stopping the unit service, the supervisor, power, health lines
- [Observing night](Observing-night): from before dusk to shutdown
- [Calibration and alignment](Calibration-and-alignment): polar alignment, homing, motor tuning, PHD2 calibration, commissioning checklist
- [Provisioning units](Provisioning-units): the provisioning runbooks
- [Control machine services](Control-machine-services): what runs on mast-ns-control and how to deploy, back up and restore it
- [Troubleshooting](Troubleshooting): symptom → action

## Pages wanted

- Roof and enclosure operation
- PHD2 calibration, step by step
- FCU installation
- VPN setup

## How pages stay true

Each page starts with a `triggers` block, inside an HTML comment so it doesn't render, naming the code the page describes as git path globs per repo. Open the page in the editor to see it:

```
<!--
triggers:
  MAST_unit.2024-12-12:
    - src/app.py
-->
```

Code points back at the page with its URL in a comment (`# How-to: https://github.com/The-MAST-project/MAST/wiki/<Page>`). Whoever changes a file a page's triggers cover, or a file carrying a pointer, re-checks that page and updates it in the same piece of work. When code moves, update the trigger with it.

A page with `triggers: {}` describes procedure with no code behind it; keep it current by hand.
