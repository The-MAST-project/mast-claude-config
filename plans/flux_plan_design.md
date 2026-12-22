# Flux metering as a plan

*Design for running the spectrograph's flux camera from a plan: a flux exposure series, with
an optional control-driven spiral around the target, to find where each unit's light enters
its fibre best. Written 2026-12-22 with the user.*

**Status: plan. No code changed.** Checked against MAST_common `master` @ `39c4c8a`,
MAST_control `master` @ `57dc58d`, MAST_spec `master` @ `3ee714b` and, for the unit's spiral
endpoints, the MAST_unit checkout on branch `mast-guider` @ `cbd4047`. The
orchestrator's source was read on 2026-12-22 at `586e51b` (2026-11-16), and the corrections that
came of it are in sections 3, 4 and 5 and listed in section 10.

This plan builds on `spec-flux-camera-plan.md` (the Zelux on the spec's API, 2026-11-16) and
**supersedes `flux_metering_design.md`** (the unit-driven `acquire_and_find_max_flux`). Section 2
says what stands from each.

---

## 1. What is decided

Decided with the user, 2026-12-22:

1. **The camera is the Thorlabs Zelux (CS165MU, sn 36555) to start with**, and it sees **one
   unit's trace at a time**. A camera that records many or all traces at once may replace it.
   **Whether the system is built for one trace or for several is left open** (section 9); the
   design below does not depend on the answer.
2. **The Thorlabs SDK may be redistributed.** It goes into MAST_spec (section 5.1).
3. **The spiral parameters live in the plan.**
4. **One flux value per spiral step.** The step's exposures are reduced to a single number.
5. **The unit-based flux metering is moot.** Nothing here calls, extends or keeps it.
6. **The fiber stage gets a third preset, `flux`**, beside `highspec` and `deepspec`.
7. **Control orchestrates the spiral, in lock-step:**
   the involved units take a step; **when all of them have settled**, control tells the flux
   meter to expose; **when the flux meter's exposure activity ends**, control tells the units to
   take the next step. A unit's completion is its own end-of-activity (its call answers, or its
   notification arrives); the flux meter's is the end of its exposing activity.
   **With several units (traces) the lock-step is mandatory**, so that no trace is smeared on
   the detector: **no unit moves while the flux meter exposes** (section 4.2, invariant).
8. **Control aborts the plan and propagates the abort** to the unit and spectrograph machines,
   whose local `abort` endpoints end their own part.
9. **Param's analysis keeps reading the old layout, and control links it** (6, 9). The plan's
   products stay in the plan's products folder; the old folder is a link to a view of them.

Proposed in the conversation and accepted as the basis of this plan (change in review if it does
not hold):

A. **A flux plan has two forms**: a plain exposure series that the spectrograph runs alone, and
   the same series run at every step of a spiral that control drives.

## 2. What stands, and what is replaced

**From `spec-flux-camera-plan.md`, standing:**

- The Zelux is a spec `Component` **held outside `components_dict`**, so `operational`,
  `why_not_operational` and `powerdown` never depend on it and a dead flux camera cannot block a
  highspec or deepspec acquisition.
- `status` reads only cached values and never takes the camera lock; the SDK open happens in the
  startup worker, never inline from `lifespan` (MAST_spec#87).
- Frames are products: written to the RAM area under `MoveGuardian().protect`, handed to the
  mover, never carried in an HTTP response. Headers come from `fits_headers.py`.
- The `flux` stage preset name (`StagePresetNames`, `config/stage.py`) and its position in the
  specs document's `stage.fiber.presets`, measured on site.
- While the stage is on `flux`, every other spectrograph path that moves it refuses with the reason.

**From `spec-flux-camera-plan.md`, changed:**

- **Who calls it.** There the orchestrator calls `/flux/expose`. Here a plan does, through
  `execute_assignment` (static form) or through control (spiral form). `/flux/expose`, `engage`
  and `release` stay as operator and diagnostic routes.
- **Plan ownership.** That plan left "no exemption" open (its decision 9). In a plan, the
  existing plan token covers the stage and the camera; outside a plan, `engage` / `release` do.
- **Pairing a flux frame with an imager frame no longer goes by time overlap.** Control knows
  which step it is at and labels the exposure, so the three imprecise clocks of its section 9
  stop mattering. Mount settling still matters (section 9 below).
- **The orchestrator's `save-spirals` and `max-flux` runs become control's job**; the
  orchestrator's own spiral code is retired when this lands. Its **fiber-focus** run (flux
  frames at a series of FCU focus positions) is not covered here; see section 9.

**From `flux_metering_design.md`:**

- **Replaced:** the unit endpoint `acquire_and_find_max_flux`, `UnitActivities.FluxMetering`, the
  unit's flux-metering models and folder path (being removed by MAST_common#233 and
  MAST_unit#407), and the ThorCam on the unit.
- **Kept as method:** the argmax and the cross-correlation of the reference frame against the
  frame at the argmax (its sections 3 and 6); aperture photometry in place of a plain sum
  (section 18); the median of a step's exposures (5.6); saturation handling (5.4); the sign
  convention and the check that verifies it (9.1); and "no configuration is changed by the
  code" (13).

## 3. The plan model (MAST_common)

A flux plan is a plan with a target (units acquire) and a `spec` section naming `flux`.

```toml
[spec]
instrument = "flux"

[spec.settings]
[[spec.settings.series]]          # what is taken at one place (one step, or the only place)
number_of_exposures = 5           # reduced to one value by the median
exposure_duration   = 5.0         # seconds
gain                = 0
black_level         = 3

[spec.settings.spiral]            # optional: present = the spiral form
x_step_arcsec  = 2.0
y_step_arcsec  = 2.0
max_rings         = 4
patience_rings    = 1             # stop after this many complete rings with no improvement
max_radius_arcsec = 40.0          # and never beyond this angle from the origin
```

- `SpecInstruments` gains `"flux"` (`common/spec.py:135`); `SpectrographModel.settings` gains
  `FluxSettings` (`models/flux.py`, beside `highspec.py` and `deepspec.py`), and
  `_normalize_settings` coerces to it by instrument, as it does for the other two.
- **`FluxSeries`**: `number_of_exposures`, `exposure_duration`, `gain`, `black_level`. Integers
  for gain and black level (the SDK takes `c_int`; a float raised `TypeError` in the old code).
  The camera's ranges (gain 0-480, black level 0-511, exposure 64 us - 26.8 s) are checked at
  the validity layer, not in the model, as the highspec grating is.
- **`FluxSpiral`**: the fields above, which are the orchestrator's own (`RingRule` and its
  `max_radius`, `spiral.py` and `run.py`); only the plan's spelling is new. There is **no settle time in it**: the unit's step does not
  answer until the mount has settled (section 4.2), so a plan field would only guess at what the
  unit already knows.
- **Without `spiral`**: the series runs once, at the fiber stage's `flux` preset. With it: at
  every step. A plan with a `spiral` needs a `target` and `target.with_guiding = false`, which
  the model rejects otherwise, because a guider fights the mount's offsets.
- `requested_units` is **not** restricted by the model (section 9).
- `SpectrographModel.total_duration`, which control's deadline uses, must cover `flux`; for a
  spiral it is an upper bound from `max_rings`, the series and a per-step allowance for the units'
  step (settle, and the imager frame when it is saved).
- **GUI**: the plan form takes its fields from `json_schema_extra`; the flux section is one more
  select option and two sections. Not designed here.

## 4. The sequence

### 4.1 Static form (spectrograph alone)

Same path as highspec and deepspec: control sends `execute_assignment`; `Spec._run_assignment`
picks the executor by instrument (`spec.py`, `executor = self.highspec if ... else self.deepspec`;
a third branch for `flux`). The flux executor:

1. engage: record the preset the stage is on, move it to `flux`, wait for it;
2. run the series, filing frames and writing `latest.flux`;
3. release: the stage returns to the preset it left;
4. `do_execute_assignment` ends the spectrograph's part and notifies control, as today.

A plan with no `target` is the spectrograph-only path control already has
(`_run_spectrograph_only`).

### 4.2 Spiral form (control orchestrates, in lock-step)

```text
execute(plan)
  every unit: focus (optional) -> acquire, with_guiding=false -> UnitRunState.ACQUIRED   (exists)
  every unit, in parallel: fold mirror to the `spec` preset (stage/move_to_preset), awaited  (new)
  spectrograph: check operational and idle; engage the flux stop under the plan token     (new)
  every unit, in parallel: spiral_new_path(x_step, y_step, frames=true,
                           save_intermediate_exposures=true) -> reference frame, tracking on
  step 0 (the origin):
      spectrograph: flux/expose (label: plan, step 0) ; wait until it is no longer exposing
      value[unit][0]  <- latest.flux
  repeat, with the units still in play:
      ROUND:  every such unit, in parallel: spiral_next_step()                   [the call
              answers when the mount has settled, and the imager frame, if saved, is taken]
      BARRIER: all of those calls have answered
      spectrograph: flux/expose (label: plan, step#, cell, ring) ; wait until it is no
              longer exposing                                                   [BARRIER 2]
      value[unit][step#] <- latest.flux
      the stepping policy, per unit, over its own values: step again, or stop
  a unit that stopped stays where it is and takes no further step; the loop ends when none is left
  every unit: spiral_end_path() (or the offline correlation, 4.4) -> its (dx, dy)
  spectrograph: release                                                                   (new)
  result: one record per unit, in the plan's products; end the plan, as control already does
```

- **Invariant: nothing moves while the flux meter exposes.** The exposure starts only when
  **every unit in play has settled**, and **no unit steps again until the exposure has ended**.
  With several traces on the detector a unit that moves during an exposure smears its own trace
  across the sensor, and its neighbours with it, so this is a correctness rule, not an
  optimisation: the two barriers are what enforce it. It also fixes what may *not* be done to
  save time: no unit is released to its next step early, and no flux exposure is started on the
  units that have answered while the others are still moving. (With one unit the rule holds
  trivially.)
- **The units step together and are not waited for one at a time.** Control issues the step to
  every unit in play from a thread pool and the barrier is "every call answered", as
  `_abort_units` and the per-unit workers already do. For **one unit** (the Zelux, section 9) the
  same loop degenerates to a single call; nothing is special-cased.
- **Why a unit's step is its own completion signal.** `spiral_next_step` is synchronous: it moves
  the mount through PWI4's spiral offset, waits `wait_until_settled(SettleMode.OFFSET_STEP)`,
  takes the intermediate imager frame if `save_intermediate_exposures` is on, and only then
  answers with the step's `step#`, `cell`, `ring`, `offset` and `image`
  (`spiral_search.py`, `SpiralSearch.step`). A spiral session has **no activity flag**
  (`unit.abort` says so), so there is no unit end-of-activity *notification* to wait for. The
  answer is the completion. A step is long (a settle and an exposure), so the call takes a
  long timeout, as `_put` already allows (`timeout=`); a call that does not answer in it fails
  that unit's turn, not the plan, unless the quorum is lost.
- **Why the flux meter's completion is a flag.** The spectrograph's `flux/expose` is declared with
  `completion=FluxCameraActivities.Exposing` (the endpoint contract, as the unit's `expose`): it
  answers at once, raises the flag, and the flag clears when the series is done. Control waits
  for it to clear. Two ways, **both**, as for the spectrograph's own end today
  (`spectrograph_finished`):
  - the **notification**: the camera's activity change reaches control's `notifications_endpoint`
    (today it only relays `ui_notification`s to the GUI), and a small hook wakes the execution;
  - the **status poll** (`poll_seconds`) as the backstop, because a restart loses the sender's
    notification queue.
  The step's value is then read from `latest.flux`, never carried in the answer.
- **A unit that fails a step** (call error, timeout, `failed` session) is marked `FAILED` and
  drops out of the loop. **It must not be left moving or lit**, or the invariant breaks for
  everyone else: a step call that timed out may still be moving the mount, and an aborted unit
  stops tracking, so its star drifts and its trace smears from then on. So, **before the next
  exposure**, control:
  1. aborts it (`unit/abort`, awaited; this stops the mount's tracking and closes the spiral
     session, 4.3) **and waits for the unit's `Aborting` activity to clear**, because a stage
     move sent while the stage is still aborting is stopped too (the orchestrator's
     `abort_and_park` learned this), and
  2. **moves its fold mirror out of frame**, which shuts off that unit's light input to the
     fibre: the unit's stage to its **`Min`** preset, the out-of-frame position (the stage's park
     position, `Stage.presets` in `stage.py`), awaited and checked at the preset. Not `Sky`: that
     preset is the working position for sky imaging, with the mirror retracted but still near the
     field, and it is not what blocks the fibre.

  The plan then continues on the remaining units while the quorum holds (`_quorum_holds`), and
  fails when it does not; the dropout's trace is excluded from the result. The units' step
  numbers stay equal: one round is one step for every unit in play. **Daytime check, once**: one
  flux frame with a unit's mirror at `Min` against the same unit at `Spec`; the first should
  show no trace. `Min` is "the park position (mirror fully out of the frame)" in `Stage.presets`
  (`stage.py`), but it exists only **once the stage controller has reported its travel limits**;
  until it answers, `Sky` and `Spec` are the only presets. So a unit whose stage does not answer
  cannot be parked this way: control checks `Min` is present before relying on it, and fails the
  unit's turn (and the plan, if the quorum goes) when it is not.

- **A unit's own stopping rule**: each unit's values decide for that unit alone (a ring that adds
  nothing, or `max_rings`). With a camera that separates traces each unit has its own values;
  with the Zelux there is one unit and one set.
- **The mirror goes in after the acquisition, and is awaited on its position.** An acquisition
  with no handover leaves it where it is; the orchestrator moves it to `spec` explicitly
  (`UnitClient.put_mirror_in`) and waits on `stage.at_preset`, **not on a "moving" flag, which
  reads false for up to a poll period after the move is commanded**. Control does the same,
  in parallel for every unit, before the first exposure.
- **`with_guiding = false`**: control already has it. `UnitRunState.ACQUIRED` is the state of a
  unit acquired and left there, `count_ready` counts it as ready, and `_acquire` passes
  `handover_automatically_to_guider="false"` (`execution.py`). No change to the unit engine.
- **The unit's spiral session** is the existing one: `spiral_new_path`, `spiral_next_step`,
  `spiral_end_path` take PWI4 spiral offsets and the imager reference frame. Steps are cells of
  PWI4's grid, `cell` identifies a position and `revisit` names an earlier step at the same cell.

### 4.3 Abort

Control's `PlanExecution.abort()` already does the first two of these (`execution.py`):

1. **Every unit**, in parallel and awaited: `PUT unit/abort`, `every=True`. The unit's `abort`
   closes an open spiral session as abandoned, with no final frame, stops tracking and ends the
   imager's exposure series; a step in flight closes the session when it lets go, and the abort
   itself never waits (`spiral_search.py`, `SpiralSearch.abort`). **Check, not assumed**: the
   mount is left at its stepped offset, tracking off. That is acceptable for an abort only if
   nothing downstream relies on the mount being at the origin.
   **A unit aborted while its mirror was moving leaves it between presets**, where the unit counts
   as not operational and refuses every run (found by Param on mast03, 2026-11-15, and fixed in
   the orchestrator by parking at `Sky`). So control, after the abort has finished
   (`Aborting` clear), parks any unit whose mirror is at neither preset at `Sky`, as
   `abort_and_park` does; a dropout goes to `Min` (4.2) instead.
2. **The spectrograph**: `PUT spec/abort`, but only `if self.spec_started and not
   self.spec_finished`. The spiral form must set `spec_started` when it engages the stage, or an
   abort in the spiral will not reach the spectrograph.
3. **What the spectrograph's abort must then do for a flux session** (new): stop the series
   between frames (a triggered exposure cannot be interrupted), clear `Exposing`, release the
   stage to the preset it left, and drop the engage. **`Spec.abort` does not reach the flux
   camera today** (it traverses `components_dict`, and the camera is outside it by design). The
   earlier plan's decision 7 kept `/spec/abort` from ending a unit's flux run; that stays true
   for an operator's own engage, and **reverses for a session the plan owns**: when the
   plan token owns the flux session, `Spec.abort` ends it.
4. **Mid-round abort**: control sets `cancelled` and stops issuing steps; a step already issued
   is allowed to answer (the unit's own abort closes the session once it does), and a
   `flux/expose` already running is stopped by the spectrograph's abort.

### 4.4 Getting `(dx, dy)`

Three ways; the first is recommended.

- **Correlate in control, from the share, as the orchestrator does.** `correlate.py` and
  `frame_shift.py` read the reference frame and the argmax step's frame from the share
  (`read_arriving`, which waits for the mover: `FRAME_ARRIVAL_TIMEOUT_S = 180`) and correlate them
  around the fibre position the unit resolved, read from the session's own `result.json`
  (`phase_cross_correlation`, crop to the usable field, background subtraction, spikes
  flattened). It needs only the frames, so **it does not depend on any unit endpoint** and no
  mount move back. Control owns the share. It adds `scikit-image` and `astropy` to control.
- *The unit's `spiral_correlate_steps`*: correlates two steps of a finished run on the unit. It is
  documented against the flux-metering run folders and `flux_metering_runs`, which
  MAST_unit#407 removes, so what survives would have to be verified first. Not needed if the first
  way is taken.
- *Walk back*: `spiral_previous_step` until the argmax cell, then `spiral_end_path`, which
  correlates the final frame against the reference on the unit. Works with what is there, costs
  steps and mount moves.

## 5. MAST_spec

### 5.1 The camera and its SDK

- `cameras/thorlabs/sdk/`: `thorlabs_tsi_sdk` and the 64-bit DLLs, with `VENDOR.md` listing each
  file's sha256 and the **licence outcome** (the user confirmed redistribution is allowed;
  record the licence text's date and the terms it was read under, as
  `cameras/greateyes/sdk/VENDOR.md` does), `.gitattributes` binary and `-text` rules, and a
  `ruff.toml` `extend-exclude`. `cameras/thorlabs/__init__.py` puts the package on `sys.path`
  and the DLLs on `os.add_dll_directory`, as `cameras/andor/__init__.py` does.
- **A `FluxCamera` contract** (`open`, `close`, `configure(exposure, gain, black_level)`,
  `expose() -> frame`, saturation level, pixel size, serial) in `cameras/flux.py`;
  `cameras/thorlabs/zelux.py` implements it. Everything above the contract (the executor, the
  status, the photometry) knows no SDK. This is the seam for a many-trace camera.
- The Zelux driver is the old `thorcam.py` ported to `common.mast_logging`, opened by
  `conf.serial_number`, behind a lock. Recorded in `flux_metering_design.md` (2026-09-02): a full
  open, configure, two exposures, close cycle ran on the real hardware, and arm and disarm cycling
  worked, which matters because a spiral does it hundreds of times (not yet tried at that count);
  the camera is 10-bit (full scale 1023, about 3 MB a frame).

### 5.2 The component and its status

- `FluxCamera` component with `FluxCameraActivities` (`StartingUp`, `ShuttingDown`, `Exposing`,
  and `Engaged` only if something sets it: an unset flag reads as a completion signal a waiter
  never gets). Appended at the end of the enum, like every shared one.
- `SpecStatus.flux_camera` (cached values only) and `SpecStatus.latest.flux` (`LatestFluxExposure`,
  built on `LatestExposureFrame`): the folder, and per exposure its name, `DATE-OBS`, exposure,
  error. **`SpecStatus(**ret)` drops keys it does not know**, so the new fields must be declared
  on the model, as `activities` was (MAST_common#259).
- `FluxCameraConfig` (`enabled`, `serial_number`, defaults) under `SpecsConfig.flux_camera`, read
  live; `serial_number` is restart-only and listed with its reason in `test_config_is_live.py`.
- **Operational and validity**: a flux plan is refused at start unless the flux camera is
  operational. It never feeds the spectrograph's own `operational`.

### 5.3 The executor and the step call

- **`spec/flux.py`**: the flux executor, the third branch of `_run_assignment`. Its series runner
  is the one thing the static form and the step call share.
- **Step call** (spiral form): `PUT /spec/flux/expose`, under the plan token, declared
  `completion=FluxCameraActivities.Exposing`. Its label (`plan_id`, `step`, `cell`, `ring`, and
  the units in play) goes into the FITS cards and the record. It answers at once; the series runs
  on a thread; when it is done the flag clears and `latest.flux` holds the step: its `value`
  (the median over the step's frames), a saturation flag and the frame names. Control waits for
  the flag (4.2) and reads the record. `test_completion_flags` and the flag-balance check apply
  to it as to the unit's verbs: the handler must raise the flag it advertises and always clear it.
  `PUT /spec/flux/engage` and `/release` bracket the session; `release` is also what the
  spectrograph's "my part is done" notification follows.
- **Photometry**: the orchestrator's `measure_frame` (`photometry.py`, with the core of
  `aperture_photometry_single.py`), as pure functions in `flux/photometry.py` (numpy, no SDK, no
  filing), testable without hardware. **It finds the fibre output in each frame**: the brightest
  connected group above the detection threshold, discarding groups whose counts sit in one pixel
  (a hot pixel, a cosmic ray), then integrates a **fixed-radius** aperture over a background
  estimate. A frame that finds nothing (the common case, far from the peak, where the fibre is
  dark) is **re-measured at the last position found**, through the same aperture, so the flux
  curve stays continuous; with no position yet it is unmeasurable, **`None`, not zero**, so a
  dark cell is never the worst cell. Its guards are kept: a detection narrower than 3 px FWHM is
  not the fibre (run 0006 locked onto a hot pixel and reported 1338 counts where the fibre
  measured 92666), and a step is saturated when more than 2 pixels in the aperture are. Per step:
  the median over the frames. Of the 1,793-line module, only the detection, background and
  aperture core is wanted; the CLI, plots and CSV stay behind. Dependencies: `photutils`,
  `astropy`, `scipy`. Provenance (copied from MAST_unit at `9fc7be6`, from `MAST_fiberhead_testing`
  before that) goes in the module docstring and a `VENDOR.md`-style note.
  **There is no configured aperture for the Zelux.** A per-unit aperture, a place and a radius on
  the sensor, is what a many-trace camera would need, and belongs behind the camera contract
  then, not now.
- **Exclusivity**: while engaged, `Spec.acquire`, the assignment path and the highspec paths refuse
  with the reason (they all move the same stage today).
- **Products**: `PathMaker.make_flux_camera_folder` (in MAST_common) for the RAM area; the plan's
  copy is linked under `plans/products/PLAN_<ulid>/<UTC start>/` by `PlanProducts`.

## 6. MAST_control

- **A flux phase in `PlanExecution`**, beside `_spectrograph_phase`: entered when
  `plan.spec.instrument == "flux"` and `plan.spec.settings.spiral` is set. The static form needs
  nothing new.
- **A stepping policy**, a pure function from the values so far to "next, or stop": ported from
  the orchestrator's `RingRule` (`spiral.py`: a complete ring with no improvement, `patience_rings`,
  `max_rings`, a step with unmeasurable flux skipped and a step with no reported ring completing
  none), plus `max_radius_arcsec`, unit-tested without a plan. It is already pure and tested.
- **State and events**: `UnitRunState` gains a `SPIRALING` state (a unit between `ACQUIRED` and
  its result), and `STATE_EVENT` the matching event; one event per step would be noise, so steps
  go to the products, not the events.
- **The old layout, by link.** Param's analysis reads
  `<share>/MAST/<unit>/<night>/FluxMetering/NNNN/`: the imager frames as
  `step-<ring>-<step>-<frame>.fits`, the flux frames as `flux-<ring>-<step>-<frame>.fits` beside
  them, and `result.json` (the orchestrator's `DECISIONS.md`, 2026-11-15, which treats the path as
  an interface). A plan keeps its products in its own folder, so control builds a **view** of each
  unit's run there, in that shape, and links the old place to it:
  1. **The view**: a folder under the plan's products (`<root>/<stage>/<unit>/FluxMetering/`)
     of **relative file links**, named in Param's convention, pointing at the unit's frames
     (its session folder on the share) and at the spectrograph's flux frames, where they were
     produced, plus a `result.json` in the old record's shape (the old keys kept, the plan's own
     added). Nothing is copied or moved: the frames stay with the producers that filed them.
  2. **The link**: a **relative directory link**
     `<unit's folder>/<night>/FluxMetering/NNNN` to the view, `NNNN` the next free number in that
     folder, so it cannot collide with a run the unit or the orchestrator filed there.
  Both are made where `PlanProducts.link` makes its links: control runs where the share is a local
  disk, and a relative link resolves on control and through the share alike. As there, the targets
  may not exist yet (products reach the share after the RAM-to-share move), links are made
  idempotently as frames are reported, and a missing target is not an error. The old
  `Z:\MAST\<unit>\...` path therefore keeps working for Param, while the plan's own folder stays
  the home of the run. Fiber-focus runs are not covered (section 9).
- **The result** per unit, written into the plan's products: every step (step#, cell, ring,
  offset, value, saturated), the argmax, `(dx, dy)` in detector pixels, the fibre position the
  run assumed (`guiding.rois[<fcu>].fiber_x/y`), and the settings. Never written to the
  configuration by the code.
- **Deadlines**: the spectrograph phase's silence deadline is `total_duration + margin`; for a
  spiral each wait has its own: a unit's step call, and the flux meter's exposing flag. A stuck
  step then fails that unit (or the plan, if the quorum goes) without waiting for the whole bound.
- **`spec_started`** is set when the stage is engaged, so `abort()` reaches the spectrograph
  (4.3).
- **The notification hook**: `notifications_endpoint` passes a `ui_notification` that is an
  activity change of the plan's spectrograph to the execution, which wakes the wait. The relay
  to the GUI is unchanged.

## 7. Applying the result

`fiber_true = fiber_assumed + (dx, dy)`. The hope, as before, is that it is a fixed property of
each unit's instrument. It is decided by looking at the results over several nights and fields,
not by the run. When it is accepted, an operator applies it: the new `Config.patch_unit` can write
`guiding.rois.<fcu>.fiber_x` and `fiber_y` in one validated patch. **Not checked** that those
paths are patchable as they stand.

## 8. Phasing

| Phase | What | Done when |
|---|---|---|
| 0 | MAST_common: `flux` preset name, `"flux"` instrument, `FluxSettings`, `FluxCameraConfig`, `FluxCameraActivities`, status and `latest` models, `PathMaker` folder. MAST_spec: the SDK vendored, `FluxCamera` contract, Zelux driver against a fake SDK. The `flux` stop measured and put in the specs document. | Unit tests pass; `status` shows the camera on mast-ns-spec; daytime, camera capped: `engage` moves the stage, `release` returns it. |
| 1 | The static form: executor, `execute_assignment` branch, validity layer, plan form. | A target-less flux plan runs end to end; frames on the share with headers; refused while a spectrograph acquisition holds the stage. |
| 2 | The spiral form: step call, photometry, control's flux phase, stepping policy, state and events, abort. | On sky, one unit, daytime-safe settings first: a spiral completes, the values peak somewhere sensible, abort releases the stage and ends each unit's session (the mount stays at its offset, 4.3). |
| 3 | Results: `(dx, dy)`, the sign check, the result file; the repeatability runs before any sky coverage. | The sign-convention check passes; repeated runs on one field agree. |

Each phase is its own PR per repo, MAST_common first. The orchestrator's spiral code is deleted
after phase 3, not before.

## 9. Open questions

1. **One trace or several (open by decision).** What the design fixes either way: the per-unit
   aperture for a many-trace camera (not needed for the Zelux, 5.3), the unit in every frame's headers, the result keyed by unit, and the camera
   behind a contract. The orchestration of 4.2 handles one unit or many without a branch. **To be
   decided**: whether the camera contract declares how many traces it separates (`traces`), so a
   plan naming more units than the camera can tell apart is refused at validation. Proposed: yes
   (the Zelux says 1), because with a camera that cannot separate them, several units stepping
   together would blend into one value. The lock-step itself is not open: with several traces it
   is mandatory (section 4.2, invariant).
2. **Other units' light on the Zelux.** When one unit is measured, do the others' fibres reach
   its trace? If so, the others' fold mirrors go to `Min` first (the same move as for a dropout,
   4.2), by the plan, for every unit that is not taking part. Needs the same daytime check.
3. **Mount settling and the imager frame.** Settled: `spiral_next_step` answers after
   `wait_until_settled(OFFSET_STEP)`, so the flux exposure starts on a settled mount. Not checked:
   whether that settle mode is tight enough for a flux exposure of seconds. And because the
   imager frame is taken *inside* the step, the imager and the flux frame are **sequential**, not
   simultaneous as in the old design; the star is tracked between them, but each step is longer
   by an imager exposure. If that costs too much, a step without the intermediate frame
   (`save_intermediate_exposures=false`) shortens it and leaves only the reference and the final.
4. **`(dx, dy)` route** (4.4): proposed, correlate in control from the share. To confirm that
   control's environment can take the imaging dependencies, and that the unit's session
   `result.json` and the step frames are on the share in the layout the orchestrator reads.
5. **The mount is left at the last cell, tracking off, after every spiral** (the orchestrator's
   README, "Known gap"): at a normal end as well as an abort. The unit's in-built flux metering
   reset PWI4's spiral offset; the operator spiral does not, and the unit API has no call that
   does. If the plan is to leave the mount at the acquired pointing, that is **a unit change**
   (a reset-offset call, or `spiral_end_path` doing it), asked for before phase 2. If a flux plan
   may leave the mount as it is, nothing is needed.
6. **The old layout is linked (decided); its content is not settled.** The link gives Param the
   *folders* he reads. What he reads **in** them is a survey run (the orchestrator's `save-spirals`,
   which he runs and analyses): a fixed number of rings, no stop rule, **M imager frames at each cell**
   from the unit's `expose` on a **frameless** spiral session, and **one flux frame paired with each
   imager frame** (`flux-<ring>-<step>-<frame>` beside `step-<ring>-<step>-<frame>`), all analysed
   offline. The spiral of 4.2 as designed is the other kind: one step frame (`frames=true`), a flux
   series per step, an online stop rule and a reference-against-argmax correlation. To fill his
   folders the plan's spiral needs a **survey form** as well:
   - `patience_rings` absent walks all `max_rings`, as `save-spirals` does;
   - an optional imager series per cell (`number_of_frames`, `exposure_seconds`), taken with the
     unit's `expose` after the barrier, **at the same time as** the flux series (the invariant
     bars motion, not simultaneous exposure), with the spiral session frameless, so the unit
     correlates nothing and the view's `result.json` carries the analysis he does himself;
   - the pairing of the M frames. The orchestrator pairs by time overlap, which needs the clock
     offset between hosts (`ClockOffset`, `Window`); pairing by index within the cell is simpler
     and loses the guarantee that a flux frame and an imager frame overlap in time.

   **To ask Param**: does his analysis need each flux frame to overlap its imager frame in time,
   or only to belong to the same cell and index? Which keys of `result.json` does he read? The
   answer decides whether the survey form needs the time pairing back.
7. **The fiber-focus run** (flux frames at a series of FCU focus positions) is a different kind
   of plan: a series over a focus parameter, with no spiral. Out of scope here; if wanted, it is
   a field on `FluxSeries`, not a second instrument.
8. **Transparency drift** over a 20 to 40 minute spiral (`flux_metering_design.md` 5.2, 18): a
   revisit of the origin every ring would measure it. Not designed; the stepping policy is where
   it would go.
9. **The `flux` stop's position** on the fiber stage: measured on site, then written into the
   specs document by the same route as the other presets.
10. **Retiring `flux_meter_service`** (port 8003, started by hand): stop it before the spec
   service holds the SDK, since one process can.

## 10. What the orchestrator gives, and what it teaches

Read on 2026-12-22 at `586e51b`: about 11,000 lines, 161 tests, 2026-10-13 to 2026-11-16, a
stopgap by its own README (the camera service to MAST_spec#129, the runs to MAST_control#52).

**Taken over:**

| From | To |
|---|---|
| `spiral.py` `RingRule`, `representative_of` (median) | control's stepping policy (section 6) |
| `photometry.py` `measure_frame` and the core of `aperture_photometry_single.py` | `flux/photometry.py` in MAST_spec (5.3) |
| `correlate.py`, `frame_shift.py` | control's `(dx, dy)` (4.4) |
| `flux_meter_service/thorcam.py` (226 lines) | `cameras/thorlabs/zelux.py` (5.1) |
| `unit_client.py`: `put_mirror_in`, `abort_and_park`, `spiral_*` with `exposure + 120 s` timeouts | the mirror and abort rules (4.2, 4.3) and the step timeouts |

**Not taken, and why:** the pairing of flux and imager frames by time overlap (`ClockOffset`,
`Window`, `best_overlap`; replaced by step labels), the `/expose` byte transport and
`/expose_and_save` (frames are products, 2), the Textual app (`app.py`), and the fiber-focus run
(section 9). The orchestrator is deleted after phase 3, as the phasing says.

**Lessons, kept as rules:** wait on a stage's position, not its moving flag; wait for `Aborting`
to clear before moving the stage; an abort mid-motion leaves the mirror between presets; a hot
pixel can pass for the fibre; a dark cell is unmeasurable, not zero; and one flux frame per
imager frame was what the analysis wanted (the 2026-11-15 entry), which a step's median replaces
here only if the analysis agrees (section 9, item 6, and 6 for the link).
