# Implementation plan — stage soft limits, driver backlash & switch recovery

Design: `MAST_unit/docs/stage_limits_and_backlash_design.md` (read it first; this plan assumes
its decisions). Issue: `#442` (overshoot into the lower limit switch), with `#412` (move waits
for *stop*, not *arrival*) as a prerequisite.

Repos touched: **MAST_common** (`common/config/stage.py` — the config schema) and **MAST_unit**
(`src/stage.py` — the driver, `tests/` — fakes/tests). Because both change, use **identically
named branches** in common and unit so their CI builds against each other and pass together
before merge (the project's CI-pairing convention).

## Decisions carried from the design (all resolved)

1. Antiplay-off is **tier A** — reconciled into the controller EEPROM, **written only if the
   stored value differs**.
2. `travel_min`/`travel_max` are **per FCU version** (v1/v2).
3. **No park special-casing**; `travel_min` is an independent soft floor (default 0). The
   backlash formula + `travel_min` clamp handle any `park_position` (50/100/1000) uniformly.
   `home_standoff` is reconciled (tier A) so the coordinate frame is consistent fleet-wide.
4. Protection ratings are **tier B** (assert-only, never written).
5. Backlash overshoot `d(T) = 3300 if T > 3300 else round(0.30·T)` — self-switch-safe.

## Config units & coordinate frame (recap)

Positions are the controller's **command units** (`command_move` steps, ~0…335000 full travel).
Homing zeroes at the standoff point, so the lower switch sits at `−home_standoff` (live ~2000).
All limits/park/backlash values are in these units, per FCU version.

---

## Phase 1 — config schema + controller reconciliation

**Goal:** one authoritative config for the critical values; at init, read the controller and
**write EEPROM only for tier-A values that differ** (once), assert tier-B (warn only). No change
to move behavior yet.

**MAST_common — `common/config/stage.py`**
- Add models (all fields with defaults so existing Mongo docs still load):
  ```python
  class StageMotion(BaseModel):          # per FCU version, in command units
      travel_min: int = 0
      travel_max: int                    # e.g. 334000 (v2); required-ish, give a safe default
      park_position: int = 100
      backlash_full: int = 3300
      backlash_low_frac: float = 0.30

  class StageReconcile(BaseModel):       # tier A (written if different) + tier B (asserted)
      antiplay_enabled: bool = False     # ENGINE_ANTIPLAY must be OFF
      feedback_type: str = "ENCODER"
      microstep_mode: int = 9
      steps_per_rev: int = 200
      home_standoff: int = 2000          # HomeDelta
      # tier B (assert-only):
      engine_type: str = "DC"
      driver_type: str = "INTEGRATE"
  ```
- Extend `StageConfig`:
  ```python
  motion: dict[str, StageMotion] = {}    # keyed "v1"/"v2"
  reconcile: StageReconcile = StageReconcile()
  ```
  (dict-by-version keeps it explicit and matches `self.fcu_version`; empty default = "fall back
  to today's constants," so the schema change is backward-compatible.)

**MAST_unit — `src/stage.py`**
- New `pyximc` calls used here: `get_feedback_settings`/`set_feedback_settings`,
  `get_home_settings`/`set_home_settings`, `set_engine_settings`, `command_save_settings`
  (all callable on `ximclib` like the existing `get_*` — no argtypes needed).
- Add `_reconcile_controller(self)` called from the startup/open path (right after the existing
  `get_edges_settings`/`get_secure_settings` block, ~`src/stage.py:407–430`), **before** the
  stage is declared operational:
  - For each tier-A field: read the owning struct, compare the field to `self.conf.reconcile.*`;
    collect diffs.
  - If any diff: read-modify-write each affected struct (`set_*_settings`), then **one**
    `command_save_settings`; log each `field: old -> new` at INFO.
  - If none: DEBUG "stage config already matches"; **no EEPROM write**.
  - Tier-B mismatch (`EngineType`/`DriverType`/encoder/ratings): `logger.warning`, no write.
  - A failed reconcile write ⇒ stage comes up non-operational with the reason.
- Guard against EEPROM wear: `command_save_settings` only when ≥1 tier-A value actually changed.
- Live-config rule: reconcile reads `self.conf.reconcile` **at init** (a one-time action, fine);
  nothing from it is cached into an instance attribute for per-use reads.

**Tests (`tests/`, fake controller):**
- all-match ⇒ no `set_*`, no `command_save_settings`.
- antiplay-on ⇒ exactly the engine struct written, `command_save_settings` called **once**.
- tier-B mismatch ⇒ WARNING, **no** write.
- reconcile write failure ⇒ non-operational + reason.

**Acceptance:** boot on mast05 flips `ENGINE_ANTIPLAY` off once and never writes again on
reboot; mast08 (already off) writes nothing. `home_standoff` normalized to 2000 on both.

---

## Phase 2 — soft limits + arrival check (closes #412)

**Goal:** every move validates against the configured range; completion is gated on *arrival*,
not *stop*, so a switch-hit is a loud failure. Safe on its own; no antiplay yet.

**MAST_unit — `src/stage.py`**
- `_limits(self) -> tuple[int, int]`: `(travel_min, travel_max)` from
  `self.conf.motion[self.fcu_version]`, read live; fall back to today's `min_travel/max_travel`
  if `motion` is empty (backward-compat).
- `_validate_target(self, t) -> str | None`: None if `travel_min ≤ t ≤ travel_max`, else a
  message. Wire into:
  - `move_absolute` (replace the `min_travel <= position < max_travel` check at ~`:1176`),
  - `move_relative` (**new** — compute `target = current + amount`, validate; today it has
    *no* range check at ~`:1213–1246`),
  - `move_to_preset` resolves a preset then goes through `move_absolute`, so it's covered.
- `presets` (`:261`): `Min` becomes `park_position` from config (retire `MIN_PRESET_CLEARANCE`
  at `:172`; keep `Middle` from real travel).
- **Arrival gate:** end `StageActivities.Moving` only when `close_enough(self.target)` (mirror
  the existing `StartingUp`+`close_enough` pattern at ~`:1008`); if the stage **stops** with
  `|position − target| > close_enough`, record an error and surface the move as failed. The
  acquirer's `_move_stage`/`_await_stage` consumes this instead of concluding on `is_moving`.

**Tests:**
- `move_absolute`/`move_relative`/`move_to_preset` reject out-of-range (incl. `move_relative`
  with a large negative `amount`, previously unguarded).
- stop-short (position ≠ target) ⇒ move reported failed, not success.

**Acceptance:** `move_relative(-10**6)` is refused; a simulated stop away from target fails loudly.

---

## Phase 3 — driver-side backlash (from-above only)

**Goal:** the driver performs the antiplay the controller no longer does (Phase 1 turned it
off), from-above only, structurally switch-safe. **Depends on Phase 1 reconciled fleet-wide**
(so no double overshoot during rollout) and on Phase 2's arrival gate.

**MAST_unit — `src/stage.py`**
- `_backlash_distance(self, target) -> int`: `backlash_full if target > backlash_full else
  round(backlash_low_frac * target)` (params from `self.conf.motion[version]`).
- Restructure `move_absolute` into a validated **move sequence**:
  - read fresh current `C`; if `C ≤ target` (or current unknown) → single leg to `target`.
  - if `C > target` → two legs: `P = max(target − d, travel_min)`, then `target`.
- Sequencing the two legs (pick at implementation):
  - **(a) ontimer-advanced plan** — hold `self._move_plan = [P, target]`; `ontimer` issues the
    next leg once `close_enough` of the current one. No thread; reuses the existing poll.
    *Preferred* — no new thread, no dispatch-naming concern.
  - **(b) `do_`-named worker thread** — `Thread(target=self.do_staged_move, …)` doing leg/await/
    leg. If chosen, the method **must** be `do_`-prefixed (dispatch-naming contract test).
- Abort between legs leaves the stage at `P` (≥ `travel_min`, safe); the move reports incomplete.

**Tests:**
- from-below ⇒ single `command_move`, no overshoot.
- from-above ⇒ two legs ending upward; assert **no emitted command `< travel_min`**.
- low park (50/100/1000) ⇒ small clamped leg, still switch-safe; no special-casing.
- unknown/stale current ⇒ treated as from-above.
- abort after leg 1 ⇒ incomplete, resting at `P`.

**Acceptance (hardware, one unit):** a from-above move to `park` no longer approaches the switch;
spec moves still land repeatably.

---

## Phase 4 — auto-release on switch-hit (defense-in-depth)

**Goal:** if a switch is ever tripped anyway, recover automatically instead of sitting jammed —
the automated form of `stage_config_to_release_limit_switch.cfg`.

**MAST_unit — `src/stage.py`**
- Detect in `ontimer`: `MVCMD_ERROR` and/or position at/beyond an ender with target elsewhere
  (extend the error path at ~`:999–1008` / `_clear_mvcmd_error` at `:1081`).
- `do_release_switch(self)` worker (`do_`-named): `command_stop` → `_clear_mvcmd_error` →
  **standoff** (small move *away* from the tripped ender, clamped to the soft range) → if the
  encoder loop refuses, **temporarily** `set_engine_settings(Feedback=EMF)`, standoff, then
  **restore ENCODER** (runtime only, **no** `save_settings`) → **re-home** → report the original
  move failed.
- Attempt-capped; after N failures → non-operational with a loud error. Never drive *toward* the
  tripped switch.

**Tests:** simulated `MVCMD_ERROR` ⇒ stop/clear/standoff/(EMF toggle+restore)/re-home sequence;
attempt cap; non-operational after N.

**Acceptance (hardware):** deliberately trip the lower switch ⇒ auto-release recovers and the
move fails loudly (no silent bad acquisition).

---

## Cross-cutting

- **Contracts:** no new endpoints (internal changes to existing move methods + startup), no new
  `common/activities.py` members (antiplay/recovery run under existing `Moving`/`Homing`), so no
  cross-repo activity renumbering and no `docs/adding-an-endpoint.md` change. If Phase 3/4 use a
  worker thread, its target **must** be `do_`-named (`tests/contract/test_dispatch_naming`).
- **Live config:** limits/park/backlash are read through `self.conf` at point of use, never
  snapshotted (`tests/test_config_is_live.py`, the #214 rule). Reconcile values are read once at
  init (an action, not a per-use attribute) — acceptable.
- **Config rollout:** new `StageConfig` fields have defaults, so existing Mongo docs load
  unchanged; set the real per-unit/per-version numbers in the config DB as a provisioning step
  (document the intended v1/v2 `travel_max`, `park_position`, `home_standoff`).
- **CI pairing:** common + unit changes go on **identically named branches**; verify both CIs
  green together before merging common first, then unit.

## Testing & hardware validation

- All four phases are unit-testable with the existing fake-stage/`FakeMount` pattern — no
  hardware. Local Python is 3.9 and has no pytest/ximc, so rely on CI (and mast08's venv for any
  pyximc smoke, read-only, app not running there).
- Hardware validation order: **mast08** first (antiplay already off — safe to exercise moves and
  the two-leg logic), then **one production unit** to confirm `travel_min/max`/`home_standoff`
  against where the enders actually trip and that from-above parks clear the switch, then fleet.

## Risks / watch-items

- **Position staleness (#150):** the from-above/below decision needs a fresh, settled `C`;
  default to from-above when uncertain (the clamp keeps it safe regardless).
- **`LeftBorder ≈ 6617` vs observed −2000 switch:** unresolved controller-border semantics;
  confirm on hardware. Design doesn't depend on it (we use our own floor + standoff buffer).
- **EEPROM endurance:** never `command_save_settings` on a clean boot; only when a tier-A value
  changed.
- **Phase ordering:** don't ship Phase 3 (driver antiplay) until Phase 1 (antiplay-off) is
  reconciled on every participating unit, or moves double-overshoot.

## Phasing summary

| Phase | Lands | Safe alone? | Depends on |
|---|---|---|---|
| 1 | config + reconcile (antiplay-off, standoff, consistency) | yes | — |
| 2 | soft limits + arrival gate (#412) | yes | — |
| 3 | driver backlash (from-above) | yes | Phase 1 fleet-wide, Phase 2 |
| 4 | auto-release recovery | yes | Phase 2 |
