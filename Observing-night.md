<!--
triggers:
  MAST_unit.2024-12-12:
    - src/acquirer.py
    - src/acquisition.py
    - src/guiding.py
    - src/unit.py
    - src/mount.py
    - src/covers.py
    - src/stage.py
    - src/focuser.py
    - src/autofocusing.py
    - src/spiral_search.py
    - src/phd2/phd2.py
    - .vscode/launch.json
  MAST_common:
    - const.py
    - config/unit.py
    - config/stage.py
    - config/rois.py
    - config/focuser.py
    - config/phd2.py
  MAST_provisioning:
    - server/providers/desktop-shortcuts/provide-desktop-shortcuts.ps1
-->

# Observing night

One MAST unit's night, from the checks before dusk to the shutdown at dawn: start the unit, focus, acquire a target onto the science fiber, guide with PHD2, take data, shut down.

> **Provenance.** Ported from the January 2026 *Acquisition Bible* (old `MAST_unit` wiki). Re-checked against current code on the integration branches (October 2026): unit startup and shutdown, the acquisition sequence and its parameters, the configuration fields it reads, PHD2 launch, focus endpoints, and the spiral search. **Not** re-checked: the XILab stage setup, the manual-focus recipe, and the data-taking workflow. Each of those is marked **Unverified** below. Everything from the XIMEA-camera era (XIMEA CamTool, the notebook-driven data taking) is retired and has been dropped.

For calibration work (polar alignment, homing, motor tuning, PHD2 calibration, autofocus calibration) see [Calibration and alignment](Calibration-and-alignment).

## Where you drive it from

The unit service is plain HTTP on each unit computer:

- Base URL `http://mastNN:8000/mast/api/v1/unit`. Interactive Swagger page at `http://mastNN:8000/docs`, also reachable from the **MAST Unit Operation** folder on the unit's desktop.
- Arguments go in the query string. `PUT` acts, `GET` reads. A failed call usually comes back as HTTP 200 with a non-empty `errors` field, so read `errors` and don't rely on the status code.
- `PUT .../unit/abort` is the stop button. Know where it is before you slew.

Off-site access (SSH tunnel through `mast-ns-control`), the response envelope and polling for completion are covered in [Scripting the API](https://github.com/The-MAST-project/MAST_common/blob/master/docs/scripting-the-api.md).

## 1. Before dusk

1. **Roof.** The units sit under a rolling roof that can't be operated remotely. Someone on site has to open it, and close it at the end of the night.
2. **Weather and sun.** Nothing interlocks the unit today. `is_safe` has no reachable server ([MAST_common#68 is_safe has no reachable server: safety_get_sensor hardcodes an IP with nothing listening, and mast-ns-safety does not resolve](https://github.com/The-MAST-project/MAST_common/issues/68)), so no call is refused for weather or sun. The operator decides whether it is dark and safe enough.
3. **Tell whoever is on site** before you command hardware. A unit that answers HTTP isn't necessarily free.
4. **Check the unit's configuration document** in the configuration database (`mast.units` on `mast-ns-control`, keyed by unit `name`). The fields this night depends on:

| Field | Used for |
|---|---|
| `focuser.known_as_good_position` | where the focuser goes at startup, and the start of `start_autofocus` |
| `stage.presets.sky`, `stage.presets.spec` | stage positions: fold mirror clear of the beam (Sky), or feeding the fiber (Spec) |
| `acquisition.exposure`, `binning`, `gain`, `tries`, `tolerance` | the plate-solve loop |
| `guiding.rois.fcu_v2.fiber_x`, `fiber_y` | the fiber-conjugate pixel the target is placed on |
| `guiding.binning`, `guiding.tolerance` | spec-phase solving and guiding |
| `guiding.exposure` | the guide exposure in seconds (default 3). The unit sets it on PHD2 at every guiding start, so a change in PHD2's own window does not stick. It must be one of the durations PHD2 offers, or guiding refuses to start. |
| `phd2.profile`, `phd2.limit_frame` | which PHD2 profile to use, and where PHD2 may pick guide stars |

The unit reads its configuration live, so an edit takes effect on the next operation without a restart.

## 2. Start the unit

1. On the unit computer, open the **mast-clone VS Code workspace** (desktop **Development** folder) and launch the `MAST unit` debug configuration. The service is run by hand. No Windows service is registered for it.
2. The service starts PWI4, ps3cli and PHD2 itself. **Don't start PHD2 by hand.** PHD2 must be the build MAST provisions, because older builds lack the `set_limit_frame` RPC.
3. **Starting the service starts the whole unit.** As soon as it is up, the unit runs its startup with nobody calling it:
   - the covers power on and **open**
   - the mount fans turn on and the mount **homes** (`find_home`)
   - the focuser goes to `focuser.known_as_good_position`
   - the stage moves to the **Sky** preset

   So don't launch the service in daylight unless you mean to, and plan a `shutdown` as part of any daytime test.
4. Watch `GET .../unit/status` until startup finishes. A component that failed to build gets **no routes**, and `/unit/status` says which one failed and why.
5. If the mount reconnects mid-night (PWI4 restart, service restart, a dropped connection), run `PUT .../mount/find_home` **before any slew**. A reconnected mount can report a position that is plainly wrong.

## 3. Focus

The focuser starts at `focuser.known_as_good_position`. Refine it with one of these:

- **`PUT .../unit/start_autofocus`**: a V-curve sweep (default 5 images, 50 ticks apart, 5 s exposures) around the known-good position. On success it writes the new `focuser.known_as_good_position` back to the configuration database.
- **`PUT .../unit/focus_on_star`**: a refinement for when you're already near focus. It picks an isolated star, places it on the fiber pixel, and sweeps a narrow-field V-curve. It writes nothing to the database. Progress is at `GET .../unit/focus_on_star_status`.
- **Calibration autofocus** (`POST .../unit/calibrate/focuser`): see [Calibration and alignment](Calibration-and-alignment#focus-calibration).

> **Unverified:** the manual recipe from the Acquisition Bible: ASICap plus PWI4, 2 s looping exposures, coarse focuser steps of about 1000 and then about 100, with roughly 100-unit precision reached in 1–2 minutes. PHD2 holds the guide camera while the unit runs, so it's unconfirmed whether ASICap can open the camera at that point. Different FCU modules have different best focus, so re-focus after an FCU swap.

## 4. Acquire and start guiding

**`PUT .../unit/start_acquisition_and_guiding`** runs the whole acquisition and, by default, hands over to PHD2 when it's done.

The target is chosen in strict order:

1. `ra_j2000_hours` **and** `dec_j2000_degs`, if both are given and valid (decimal or sexagesimal).
2. Otherwise `object_name`, resolved against TNS and Sesame. Moving targets are refused, and a name that doesn't resolve is an error.
3. Otherwise wherever the telescope is pointing.

Other parameters:

| Parameter | Default | Meaning |
|---|---|---|
| `seconds` | 5.0 | exposure per solve frame; overrides `acquisition.exposure` |
| `gain_absolute` / `gain_percent` | ASI294MM default | give one of the two, not both |
| `approach_mode` | `GRADUAL_BY_RATE` | how corrections are applied to the mount |
| `make_corrections` | true | false: solve and report only, don't move the mount |
| `skip_sky` | false | skip the Sky phase (FCU v1 only) |
| `use_set_limit_frame` | true | crop PHD2 to the configured limit frame |
| `handover_automatically_to_guider` | true | start PHD2 guiding once the stage is at Spec |

What the acquisition does on an FCU v2 unit (the deployed configuration):

1. **Track and slew.** Starts tracking and slews to the target. The pointing is open loop, from the PWI4 pointing model.
2. **Stage to Sky.** The fold mirror is moved clear of the beam, followed by a 5 s settle.
3. **Solve and correct.** Takes a frame, plate-solves it, and offsets the mount to put the target on the fiber-conjugate pixel. This repeats until the result is inside `guiding.tolerance`, for at most `acquisition.tries` attempts. If it never gets inside tolerance, the acquisition fails and tracking stops.
4. **Stage to Spec.** The fold mirror moves in and feeds the target's light into the science fiber, followed by a 5 s settle.
5. **Guide.** PHD2 starts MultiStar guiding: it averages the motion of several field stars and corrects the mount. Guiding continues until it is stopped.

FCU v1 adds a separate Sky-phase solve before step 4, which moves the whole FCU rather than just the mirror module.

**Manual handover.** With `handover_automatically_to_guider=false`, the acquisition ends at the Spec position with the mount still tracking. Fine-tune the pointing with external tools, then call `PUT .../unit/start_guiding`.

**Stopping.** `PUT .../unit/stop_acquisition_and_guiding` stops any exposure and guiding in progress. Cancelling an acquisition is honored at any stage, not only during a solve.

The acquisition's frames and corrections go to the MAST share. The endpoint returns the folder path.

### Binning

The guide camera can run binned 1 or 2. Provisioning lays down four PHD2 profiles: binning 1 or 2, each at 8 or 16 bits per pixel. A profile's name carries its settings after the first comma (for example `…,binning=2,bpp=16`), and the unit reads the binning and bit depth from there.

To change binning:

1. Set `phd2.profile` to the matching PHD2 profile.
2. Set `acquisition.binning` and `guiding.binning` to the same value.

When the unit connects PHD2's equipment, it selects the profile named in `phd2.profile`. Each profile carries its own PHD2 calibration (see [Calibration and alignment](Calibration-and-alignment#phd2-calibration)).

> **Unverified:** whether a `phd2.profile` change made mid-night takes effect without reconnecting PHD2 or restarting the service. The profile is selected at connect time. The Acquisition Bible switched profiles by hand: disconnect the equipment in PHD2, load the profile, reconnect.

### When guiding struggles

The PHD2 guide log reports star loss as `Star lost - low SNR`, `low mass` or `low HFD`. Repeated star loss usually means too few stars inside the limit frame, or a frame that is too faint. Raise `guiding.exposure` in the unit's configuration document (changing it in PHD2's window is overwritten at the next guiding start), or widen `phd2.limit_frame` (set `mode` to `full_frame`). The guide log header's `Exposure =` line shows the exposure actually in use.

Guiding that is sluggish or never settles after anyone has touched the FCU means a stale PHD2 calibration. Recalibrate. Don't tune the guiding algorithm.

## 5. Peak the fiber flux (optional)

The spiral search moves the star around the fiber in a spiral while the operator watches the flux on an independent camera:

1. `PUT .../unit/spiral_new_path` opens the session (`x_step_arcsec`, `y_step_arcsec`, `exposure_seconds`) and takes a reference frame.
2. Step through the spiral with `spiral_next_step` and `spiral_previous_step`.
3. Stop at the brightest position and call `spiral_end_path`. It cross-correlates the final frame against the reference and returns the shift in pixels. It also stops tracking.

An abandoned session closes itself after an hour.

## 6. Take data

With the unit guiding, the spectrograph exposure runs on the spectrograph service (`http://mast-ns-spec:8001/mast/api/v1/spec`; see [Scripting the API](https://github.com/The-MAST-project/MAST_common/blob/master/docs/scripting-the-api.md)). In scheduled operation, MAST-control sends the unit a `UnitAssignment` through `PUT .../unit/execute_assignment` instead, and that runs acquisition and guiding for the assignment.

> **Unverified:** the step-by-step operator workflow for a hand-run spectrograph exposure on a guided target. The Acquisition Bible's version used XIMEA CamTool and a personal notebook and no longer applies. The suggested acquisition stars (about 10th magnitude at WIS, about 12th at Neot Smadar, 3 s exposures) are carried over from it unchecked.

## 7. End of night

1. `PUT .../unit/shutdown`. This:
   - stops in-flight work (the same as `abort`) and waits for it to settle
   - closes the covers (about 30 s)
   - turns the mount fans off, stops tracking and disconnects

   **There is no park.** The axes are disabled and the tube settles on its own balance. The next startup homes again.
2. Watch `GET .../unit/status` until the shutdown finishes, and confirm the covers report closed.
3. Shutdown leaves the outlets on. `PUT .../unit/powerdown` powers the components off; with `power_down_on_shutdown` set in the configuration, shutdown also powers down.
4. Close the rolling roof (on site).
