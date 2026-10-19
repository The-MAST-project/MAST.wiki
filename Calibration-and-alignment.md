<!--
triggers:
  MAST_unit.2024-12-12:
    - src/mount.py
    - src/calibration/calibrator.py
    - src/focus_on_star/session.py
    - src/autofocusing.py
    - src/phd2/phd2.py
  MAST_common:
    - config/calibration.py
    - config/focuser.py
    - config/phd2.py
  MAST_provisioning:
    - server/providers/instrument-profiles/calibrate-instruments.ps1
    - server/providers/instrument-profiles/apply-instrument-profiles.ps1
-->

# Calibration and alignment

What a MAST unit needs before it can observe, and what to redo after hardware work. Each unit is a PlaneWave L-550 mount on an equatorial wedge, with an FCU (fiber coupling unit) on the focuser and a ZWO guide camera behind the FCU.

For the nightly routine see [Observing night](Observing-night).

## Commissioning order

The steps form a pipeline, not a checklist: each depends on the one before it. A unit that can't home can't be tuned, aligned or modeled. Treat a gap on the left as blocking everything to its right, not as pending.

1. Telescope wired; unit computer provisioned.
2. Instruments bound (see [Instrument binding](#instrument-binding)).
3. Mount balanced.
4. Mount homes on both axes ([Homing](#homing)).
5. Motor tuning ([Motor tuning](#motor-tuning)).
6. Polar alignment ([Polar alignment](#polar-alignment)).
7. Pointing model ([Pointing model](#pointing-model)).
8. PHD2 calibration ([PHD2 calibration](#phd2-calibration)), and again after any FCU work.
9. Open-loop tracking test: measure the on-sky drift with sidereal tracking and the pointing model only.

## Commissioning checklist

Carried over from the old *Commissioning* page and updated where current sources confirm it.

**OTA (optical tube)**
- [ ] Balance the tube on the ground, with the focuser, FCU and camera fitted.
- [ ] Shroud and stray-light protection fitted. *(Unverified: no current procedure.)*

**Mount**
- [ ] Balance the mount with the tube on it.
- [ ] Cabling. *(Unverified as a general rule: the mast00 install routed all cables through only one side of the DEC pass-through hole.)*
- [ ] **Check every screw on the mount base, inside and outside.** On mast00 the four screws on each side that hold the dovetail to the base were loose, which caused vibration during motor tuning and probably during slews. Tighten everything before balancing, tuning and the pointing model. Loose hardware later shows up as backlash and polar-alignment residuals that won't converge.
- [ ] Homing succeeds on both axes.
- [ ] Motor tuning beyond the AutoTuner defaults.
- [ ] Polar alignment (with PWI4; the old page's "with PHD2" is superseded).
- [ ] Pointing model.

**FCU**
- [ ] Stage and camera-to-fiber calibration done on the optical bench before installation.
- [ ] Camera placement: **don't seat the camera against the lip inside the tube.** Seated fully, it sits in the path of the stage carriage. The stage then enumerates normally but won't move, and moving the camera to free it breaks the bench camera-to-fiber calibration.
- [ ] PHD2 calibrations cleared and redone ([PHD2 calibration](#phd2-calibration)).

## Instrument binding

After provisioning, or after replugging USB-serial devices, bind the per-unit COM ports into PWI4. Run **MAST Instrument Calibration** from the unit desktop's **Setup and Calibration** folder ([`calibrate-instruments.ps1`](https://github.com/The-MAST-project/MAST_provisioning/blob/main/server/providers/instrument-profiles/calibrate-instruments.ps1)):

- **View** and **dry run** are safe while PWI4 is running.
- **Apply** requires PWI4 to be **closed**, because PWI4 rewrites its settings when it exits.

It binds the EFA focuser and the covers (PWBus) serial ports, and reports whether each ZWO camera is on a SuperSpeed USB link. The mount and the FCU stage are auto-detected and left alone. So are the focuser calibration, the pointing model and the mount tuning.

PWI4 doesn't auto-detect the focuser, so a blank or wrong COM port fails at startup with "PortName cannot be empty".

## Homing

Each L-550 axis homes in two stages:

1. **Coarse:** a sweep to find the region sensor, a metal band on the moving axis passing a fixed sensor head.
2. **Fine:** a short search for the index mark, which writes a fixed constant into the position register.

Until an axis has homed, its position means nothing: slews, the pointing model, soft limits and tracking measurements are all meaningless. PWI4 **disables** an axis whose home fails, so one unreferenced axis takes the whole telescope out of service.

- The unit homes the mount at every startup.
- Run `PUT http://mastNN:8000/mast/api/v1/unit/mount/find_home` by hand after any reconnect (PWI4 restart, service restart, dropped connection), **before** any slew.
- On a mount that is already homed, homing takes under a second. It leaves tracking off.

What a healthy home looks like in the PWI4 log:

| Axis | Region-sensor search | Index-mark constant |
|---|---|---|
| Axis 0 (RA) | 32,000,000 counts at 1,777,777 counts/s (about 18 s) | 16,000,000 in equatorial geometry (about 12,000,000 alt-az) |
| Axis 1 (DEC) | 4,720,000 counts at 1,048,888 counts/s (about 4.5 s) | 3,136,178 |

- On a healthy DEC axis the region sensor is found 1–3 s into the search (2.18–2.34 million counts), and the whole home takes about 2 s.
- The fine stage keeps going forward on DEC and reverses on RA. Both are normal.

**If a home fails** (`Failed to find region sensor`), don't keep retrying. An unreferenced axis has no soft limits, and on the L-550 a failed coarse search can drive the axis into its end of travel, so every retry is a mechanical event. Pull the PWI4 log and inspect the sensor first.

## Motor tuning

PWI4's AutoTuner defaults are deliberately conservative. For the L-550 with MAST's tube, which has a larger moment of inertia than most PlaneWave payloads, they are too soft: tracking is poor and the mount resists wind badly. Tune past them.

1. **Frequency sweep (AutoTuner, in PWI4).** Sweep both axes. On mast02 a normal-density sweep with adaptive sampling took about 45 minutes; the old commissioning page quoted about 1.5 hours for a "thorough" tuning. The sweep files (`*.fswp`) are saved under `Documents\PlaneWave Instruments\Mount Tuning\Projects\` on the unit. Keep them: the sweep measures the mount itself and stays valid, and only the optimization is redone.
2. **Manual optimization (PWTools).** Load the sweep. Raise the velocity- and position-loop gains as far as possible without oscillation, which is the same as pushing the low-frequency sensitivity down. Add filters to make room. Loop curves running through the center of the red zone on the Nichols chart predict oscillation.
3. **Acceptance: PWI4 Slew Demo** (`View → Slew Demo`). It slews to random targets and reports the settled per-axis RMS once a second. The target is **RMS below 0.1–0.2″, settled within a few seconds**. On sky, PWI4's servo following error should sit in the 0.07–0.25″ band.

Background: PlaneWave's *Optimizing L-mount tuning for wind* tutorial.

## Polar alignment

The L-550 is natively alt-az but runs on an equatorial wedge, so the wedge has to be aligned to the pole. MAST uses PWI4's PointXP:

1. Before starting: mount homed, balanced and tuned, with all wedge and base bolts tight.
2. Build a pointing model ([Pointing model](#pointing-model)).
3. In PWI4, open `Commands → Polar Align`. It reports the azimuth error (clockwise or counter-clockwise) and the altitude error (up or down) in degrees, and asks **"Do you want to offset the model?"**
4. Answer **Yes**. PWI4 then aims where the star *would* be if the wedge were aligned, so after the next slew the star is **outside the field**. This is expected.
5. **Turn the wedge bolts until the real star is centered again.** Re-centering the star *is* the alignment. Answering Yes and not touching the bolts leaves the telescope aimed at empty sky.
6. Rebuild the model and repeat until both axes are within **1 arcminute**.
7. Finish with a denser model of about 30 points.

**Converting the reading to bolt turns.** The L-series wedge ratios are printed on the hardware: **azimuth 0.33° per turn, altitude 0.47° per turn**.

- Error in arcminutes = degrees × 60.
- Azimuth turns = degrees ÷ 0.33.
- Altitude turns = degrees ÷ 0.47.

| PWI4 reading | Arcminutes | Turns |
|---|---|---|
| 1.957° clockwise (azimuth) | 117.4′ | about 5.9 turns clockwise |
| 0.512° up (altitude) | 30.7′ | about 1.1 turns up |
| 0.016° counter-clockwise (azimuth) | 0.96′ | already within 1′; leave it |
| 0.098° up (altitude) | 5.9′ | about 0.2 turn up |

**Working the bolts:**
- **Follow the direction in the PWI4 dialog**, not the manual's prose. The two have disagreed: the manual's example says "up" where the dialog says "down". The dialog comes from your actual model fit.
- **Do altitude first**, then azimuth (loosen, adjust, re-tighten).
- **Azimuth is prone to backlash.** Several small nudges get absorbed by the slack, and the error can even look worse after a move in the right direction. Make one deliberate turn in the required direction instead.
- **Altitude tends to bounce a few arcminutes around zero** with a thin model. That 4–5′ scatter is the model's noise floor, not a real residual.
- **Stop at the floor.** When the remaining moves on both axes are smaller than the backlash and inside 1′, you're done. If the error won't drop below about 5′ after a clean move, rebuild a denser model before adjusting further.

## Pointing model

PWI4's PointXP builds the model. It is applied to every slew, and it only has to put the target inside the acquisition field; plate solving does the rest ([Observing night](Observing-night#4-acquire-and-start-guiding)).

- Use `Add Spaced Points` with **20–30 points**. Spreading the points lets the fit separate the mechanical terms.
- Set a minimum altitude to avoid obstructions.
- Add points **near the pole**. MAST is equatorial, so the pole is where its tracking singularity lies.
- Rebuild the model after polar alignment, and after anything that moves the tube on the mount.

## PHD2 calibration

PHD2 calibrates by pulsing the mount north, south, east and west and measuring how the guide star moves. That fixes the camera-to-mount angle and rate, which is what turns a measured drift into a correction in the right direction.

- A faint or bloated star makes calibration unreliable.
- Repeated `Star lost during calibration` messages mean the guiding that follows will be marginal.

### Any FCU work invalidates every calibration on the unit

The guide camera sits behind the FCU, so **any mechanical work on the FCU** invalidates the calibration. That includes:

- rotating it even slightly in the focuser
- re-seating it, or moving the camera ring
- swapping the stage or mirror
- re-cabling that shifts the camera

**Every one of the four PHD2 profiles is then wrong.** PHD2 auto-loads the stored calibration and has no way to know it's stale.

How the failure shows depends on the size of the error:

- A camera rotated **180°** (seen on mast01) drives every correction the wrong way, and guiding never settles.
- A **few degrees** of error just looks like sluggish settling. That invites debugging the guide algorithm or the seeing instead.

Recalibrate after any FCU contact. Don't try to judge from guiding behavior whether it was needed.

The provisioned PHD2 profiles also ship with calibrations measured on another telescope, and nothing clears them when the FCU changes ([MAST_provisioning#245 The PHD2 profile asset ships foreign calibrations, and nothing clears them when the FCU changes](https://github.com/The-MAST-project/MAST_provisioning/issues/245)). So clear the stored calibrations on a freshly provisioned unit as well.

### Clearing the stored calibrations

There is no provisioned step for this yet; [#245](https://github.com/The-MAST-project/MAST_provisioning/issues/245) asks for one. Until it lands, on the unit as the `mast` user:

1. Stop the unit service. It launches PHD2, and PHD2 must be **closed**, because it re-saves its profiles when it exits.
2. In PowerShell, delete the calibration from all four profiles:

   ```powershell
   1..4 | ForEach-Object {
     Remove-Item -Path "HKCU:\Software\StarkLabs\PHDGuidingV2\profile\$_\scope\calibration" -Recurse -ErrorAction SilentlyContinue
   }
   ```

3. Start the unit service again. The next guide session on each profile calibrates from scratch. Do it on a reasonably bright, isolated star.

> **Unverified:** the PowerShell above is derived from the registry path named in [#245](https://github.com/The-MAST-project/MAST_provisioning/issues/245). It hasn't been run as a documented procedure. Check the result with `Get-ChildItem "HKCU:\Software\StarkLabs\PHDGuidingV2\profile\<N>\scope"` afterwards.

### Other things to redo after FCU work

- **Fiber position and stage presets.** The fiber-conjugate pixel (`guiding.rois.fcu_v2.fiber_x`, `fiber_y`) and the stage's `spec` preset come from the bench calibration of that FCU module. A swapped module brings its own values. The camera's rotation isn't fixed between installs either, so anything that assumes a direction for the fold-mirror shadow has to be re-derived.
- **Focus.** Different FCU modules have different best-focus positions.

> **Unverified:** the Acquisition Bible's stage-setup steps from the XILab era: loading a per-FCU stage settings file in XILab, enabling "Move With Max Speed" and "Backlash Compensation", setting the friendly name, saving to flash, and converting XILab positions (0–400,000) to API positions (0–19,000) with `SKY = 19,000 × S / 400,000` and `SPEC = SKY − 4500`. These came from FCU v1 work. The per-FCU settings files aren't in any repository, and the conversion hasn't been checked against current stage code.

## Focus calibration

The unit has a self-calibration service under `http://mastNN:8000/mast/api/v1/unit/calibrate`:

| Call | What it does |
|---|---|
| `POST /calibrate` | runs all three phases in order, skipping any whose product already exists (`force=true` redoes them) |
| `POST /calibrate/focuser` | HFD autofocus; writes `calibration.products.focuser` |
| `POST /calibrate/optical_center` | finds the optical center from where coma vanishes; writes `calibration.products.optical_center` |
| `POST /calibrate/stage` | finds the pick-off stage's `spec` position; writes `calibration.products.stage` |
| `GET /calibrate/status`, `GET /calibrate/config`, `POST /calibrate/abort` | progress, settings and products, and stop |

The phases accept `ra` and `dec` to choose the field. `/calibrate/focuser` also accepts `seed`, the focuser position to start from.

**These products don't feed observing.** Acquisition reads `stage.presets` and `guiding.rois`, and the focuser starts at `focuser.known_as_good_position`. Only `PUT /unit/start_autofocus` writes that last field ([Observing night](Observing-night#3-focus)).

> **Unverified:** no operator procedure for the calibration service has been written yet. On-sky validation of the whole flow is still at the planning stage. Design: [unit self-calibration design](https://github.com/The-MAST-project/MAST_unit.2024-12-12/blob/main/docs/calibration/unit-self-calibration-design.md); autofocus: [self-contained HFD autofocus](https://github.com/The-MAST-project/MAST_unit.2024-12-12/blob/main/docs/calibration/self-contained-hfd-autofocus.md).
