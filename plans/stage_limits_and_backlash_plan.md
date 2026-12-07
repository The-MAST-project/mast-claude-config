# Implementation plan — stage soft limits, driver backlash & switch-safe moves

Design: `MAST_unit/docs/stage_limits_and_backlash_design.md` (read it first; this plan assumes
its decisions). Issue: `#442` (overshoot into the lower limit switch), with `#412` (move waits
for *stop*, not *arrival*) as a prerequisite.

Repo touched: **MAST_unit only** — `src/stage.py` (the driver) plus, for the `#412` arrival check,
the four stage-preset consumers `src/acquirer.py`, `src/autofocusing.py`, `src/focus_on_star/session.py`
and `src/flux_metering/session.py`; `tests/` — fakes/tests.
The defaults (travel limits, backlash params, reconcile targets) are **pure driver constants,
keyed by FCU version** (v1/v2), exactly as today's per-FCU-version constants are. The **stage model
comes from the config DB** (`Config().get_unit().stage.model`) and **defines the FCU version** via
the existing `match` (`src/stage.py:375`); so the lookup is **model → FCU version → values**.
There is **no config-schema change and no config override** — `model` is the only new config input
the driver reads (it resolves the FCU version); the two stage-config fields that already exist,
`presets` (sky/spec) and `close_enough` (arrival tolerance), are used as-is. So **no MAST_common
change and no CI-pairing** is needed for this plan.

> **Status (2026-12-07): implemented in `MAST_unit#448` (open), validated on mast00.** All three
> phases shipped; the full unit suite is green on real Windows + ximc, and a live run showed a
> from-above move going two-leg and landing exactly, an out-of-range `move_relative` refused by the
> driver, and the encoder-border enabled after home / cleared on shutdown. The `#412` arrival check
> landed in the stage (`move_error` + `why_not_operational`) **and in all four preset-moving
> consumers** (acquirer, autofocus, focus_on_star, flux_metering). The per-phase notes below record
> what shipped.

## Decisions carried from the design (all resolved)

1. Antiplay-off is **tier A** — reconciled into the controller EEPROM, **written only if the
   stored value differs**.
2. `travel_min`/`travel_max` are **per FCU version** (v1/v2) — a driver table keyed by
   `FcuVersion`, which the config `stage.model` resolves (existing `match`, `src/stage.py:375`).
   FCU-v2 (`8MT173-20DCE2`): `travel_min = 1000`, `travel_max = 334,000` (inner soft limits),
   sitting **inside** the controller encoder-borders 0 / 334,911 (Standa factory `RightBorder`;
   the physical upper switch is > 345,000, so `travel_max` is not switch-limited, just above the
   fleet's max preset 326,427).
3. **No park special-casing.** `park_position = 1100` — the 'min' preset that retracts the fold
   **mirror fully out of the frame**. The backlash formula + `travel_min` clamp keep any park
   switch- and border-safe. `home_standoff` (HomeDelta) is reconciled (tier A), **pinned to 2000**
   (fixed write-if-differs, not re-measured; must clear the switch, so not shrunk).
4. Protection ratings are **tier B** (assert-only, never written).
5. Backlash overshoot `d(T) = 3300 if T > 3300 else round(0.30·T)` — self-switch-safe.
6. **Option B — adopt encoder-border enforcement** (tier A): set `BORDER_IS_ENCODER` with
   `LeftBorder=0` / `RightBorder=334,911` (outer backstop; the driver's 1000/334,000 soft limits sit
   inside). **Toggled off around every home** (an active encoder border blocks homing — HW §) and
   **cleared best-effort on `Component.shutdown()`**. Backstop for non-driver clients (XILab) and
   driver bugs, above the physical switch. `MicrostepMode`/`StepsPerRev` **dropped** from the
   reconcile (vestigial on a DC+encoder stage).
7. **No auto-release.** A stop short of target is reported as a **failure** (§7 arrival check) and
   handled by the existing move-error path; the driver does not auto-home off a tripped switch.

## Config units & coordinate frame (recap)

Positions are the controller's **command units** (`command_move` steps, ~0…335000 full travel).
Homing zeroes at the standoff point, so the lower switch sits at `−home_standoff` (pinned to 2000;
live 2004/2004/2000). `command_home` → `command_zero` is our existing home/zero dance (`stage.py:548`, `:578`).
All limits/park/backlash values are in these units, in the driver's per-FCU-version defaults table.

## Fleet model census (hard evidence, config DB, 2026-12-02)

- mast00–mast08: **`8MT173-20DCE2`** (DC + encoder, 20 mm) — uniform.
- mast09–mast20: no unit config.
- `mastw`: **`8MT167-25LS-MEn1`** (25 mm stepper), small presets (sky=12500, spec=8000).

Each model resolves to an FCU version (`8MT173-20DCE2`→v2, `8MT167-25LS-MEn1`→v1;
`src/stage.py:375`), so the defaults table has (at least) a **v2** row for the production fleet and
a distinct **v1** row for `mastw` — `mastw` is never handed the v2 (20 mm) travel ceiling.

---

## Phase 1 — per-FCU-version defaults + controller reconciliation

**Goal:** one authoritative set of per-FCU-version defaults in the driver; at init, read the controller
and **write EEPROM only for tier-A values that differ** (once), assert tier-B (warn only). No
change to move behavior yet.

**MAST_unit — `src/stage.py`**
- A module-level per-FCU-version defaults table (keyed by `FcuVersion`), replacing today's inline
  per-FCU-version `max_travel` constants. The existing `match self.conf.model` (`src/stage.py:375`)
  already resolves the model to an `FcuVersion`:
  ```python
  @dataclass(frozen=True)
  class FcuDefaults:
      # inner driver soft limits:
      travel_min: int
      travel_max: int
      park_position: int          # 'min' preset: mirror fully OUT of the frame
      backlash_full: int
      backlash_low_frac: float
      # tier-A reconcile targets:
      home_standoff: int          # HomeDelta
      antiplay_enabled: bool      # ENGINE_ANTIPLAY must be OFF
      feedback_type: str          # "ENCODER"
      left_border: int            # encoder LeftBorder  (OUTER backstop; IS_ENCODER set in operation)
      right_border: int           # encoder RightBorder (OUTER backstop)
      # tier-B assert-only:
      engine_type: str            # "DC"
      driver_type: str            # "INTEGRATE"

  _FCU_DEFAULTS: dict[FcuVersion, FcuDefaults] = {
      FcuVersion.v2: FcuDefaults(          # 8MT173-20DCE2 (production fleet, mast00-08)
          travel_min=1000, travel_max=334_000, park_position=1100,
          backlash_full=3300, backlash_low_frac=0.30,
          home_standoff=2000, antiplay_enabled=False, feedback_type="ENCODER",
          left_border=0, right_border=334_911,
          engine_type="DC", driver_type="INTEGRATE",
      ),
      # FcuVersion.v1: FcuDefaults(...)    # 8MT167-25LS-MEn1 (mastw) — its own numbers
  }
  ```
- Selection: the existing `match self.conf.model` (`src/stage.py:375`) resolves `self.fcu_version`
  (read live from config); `_FCU_DEFAULTS[self.fcu_version]` is the row. An **unknown model ⇒ the
  stage refuses to come up operational** — already the existing behavior (the match raises); never
  guess travel limits.
- New `pyximc` calls used here: `get_feedback_settings`/`set_feedback_settings`,
  `get_home_settings`/`set_home_settings`, `get_edges_settings`/`set_edges_settings`,
  `set_engine_settings`, `command_save_settings` (all callable on `ximclib` like the existing
  `get_*` — no argtypes needed).
- Add `_reconcile_controller(self)` called from the startup/open path (right after the existing
  `get_edges_settings`/`get_secure_settings` block, ~`src/stage.py:407–430`), **before** the
  stage is declared operational:
  - Resolve `defaults = _FCU_DEFAULTS[self.fcu_version]` (unknown model ⇒ non-operational via the `src/stage.py:375` match).
  - **Tier-A scalars** (antiplay off, feedback ENCODER, home_standoff): read the owning struct,
    compare to the default, collect diffs; write-if-different.
  - **Encoder-border (Option B)** is tied to the home cycle, not a plain scalar diff: `IS_ENCODER`
    is **cleared before `command_home`** (an active border blocks homing), and `LeftBorder`/
    `RightBorder` + `IS_ENCODER` are **(re)written after `command_zero`** — once the stage is moved
    into `[travel_min, travel_max]` — because the border values are only meaningful in the fresh
    post-home frame. `BorderFlags` read-modify-write: set `BORDER_IS_ENCODER`, leave
    `BORDER_STOP_LEFT`/`RIGHT` as found.
  - If any diff: read-modify-write each affected struct (`set_*_settings`), then **one**
    `command_save_settings`; log each `field: old -> new` at INFO.
  - If none: DEBUG "stage config already matches"; **no EEPROM write**.
  - Tier-B mismatch (`EngineType`/`DriverType`/encoder/ratings): `logger.warning`, no write.
  - A failed reconcile write ⇒ stage comes up non-operational with the reason.
- Guard against EEPROM wear: `command_save_settings` only when ≥1 tier-A value actually changed.
- Live-config rule: reconcile reads `self.conf.model` **at init** (a one-time action, fine); the
  numeric defaults are driver constants (as today's FCU constants), not cached per-use config.

**Tests (`tests/`, fake controller):**
- all-match ⇒ no `set_*`, no `command_save_settings`.
- antiplay-on ⇒ exactly the engine struct written, `command_save_settings` called **once**.
- **Border toggle**: the home path clears `IS_ENCODER` before `command_home`, and sets it (with
  `LeftBorder`/`RightBorder`) only **after** `command_zero` + a move into range; `shutdown()` clears
  it. `BorderFlags` read-modify-write preserves `STOP_LEFT`/`STOP_RIGHT`.
- tier-B mismatch ⇒ WARNING, **no** write.
- unknown `stage.model` ⇒ non-operational + reason.
- reconcile write failure ⇒ non-operational + reason.

**Acceptance:** boot flips `ENGINE_ANTIPLAY` off once; `home_standoff` normalized to 2000; after
homing the encoder-borders read `LeftBorder=0`/`RightBorder=334911` with `IS_ENCODER` **set**; a
clean `shutdown()` leaves `IS_ENCODER` **clear**. A reboot with everything already correct writes
no EEPROM.

---

## Phase 2 — soft limits + arrival check (closes #412)

**Goal:** every move validates against the configured range; completion is gated on *arrival*,
not *stop*, so a switch-hit is a loud failure. Safe on its own; no antiplay yet.

**MAST_unit — `src/stage.py`**
- `_limits(self) -> tuple[int, int]`: `(travel_min, travel_max)` from
  `_FCU_DEFAULTS[self.fcu_version]`, selected live; unknown model already refused in Phase 1.
- `_validate_target(self, t) -> str | None`: None if `travel_min ≤ t ≤ travel_max`, else a
  message. Wire into:
  - `move_absolute` (replace the `min_travel <= position < max_travel` check at ~`:1176`),
  - `move_relative` (**new** — compute `target = current + amount`, validate; today it has
    *no* range check at ~`:1213–1246`),
  - `move_to_preset` resolves a preset then goes through `move_absolute`, so it's covered.
- `presets` (`:261`): `Min` becomes `park_position` from the model defaults (retire
  `MIN_PRESET_CLEARANCE` at `:172`; keep `Middle` from real travel).
- **Arrival gate:** end `StageActivities.Moving` only when `close_enough(self.target)`; a stop short
  (`MVCMD_ERROR`, or stationary off-target past `MAX_MOVE_NUDGES` re-nudges) records `self._move_error`
  (exposed as the `move_error` property and in `why_not_operational`) and ends the activity.
  `move_error` is cleared when the next move is commanded and on any arrival — **including the
  already-there `close_enough` branch** of `move_absolute`/`move_to_preset`, so a no-op move cannot
  leave a consumer reading a stale failure.
- **Consumers (what actually closes #412).** Detection alone is not enough: every path that moves the
  stage to a preset and then assumes it arrived must refuse to proceed on a refused **or**
  stopped-short move. Shipped in all four: the acquirer (`_move_stage`, the FCU-v2 mirror-out/SPEC
  phases), `autofocusing._run_autofocus` (→ Sky), `focus_on_star._position_stage` (→ Sky/Spec) and
  `flux_metering._position_folding_mirror` (→ SPEC; it already waited on `at_preset`, now fails fast
  on `move_error`/refusal instead of waiting out the timeout).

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
  round(backlash_low_frac * target)` (params from `_FCU_DEFAULTS[self.fcu_version]`).
- Restructure `move_absolute` into a validated **move sequence**:
  - read fresh current `C`; if `C ≤ target` (or current unknown) → single leg to `target`.
  - if `C > target` → two legs: `P = max(target − d, travel_min)`, then `target`.
- Sequencing the two legs — **shipped: (a), the ontimer-advanced plan.** `move_absolute` issues the
  first leg and stores the rest in `self._move_plan`; `ontimer` issues the next once `close_enough`
  of the current leg (`self._leg_target`), while `self.target` stays the overall destination (so
  status/consumers read the final target, not the pre-position). No new thread, no dispatch-naming
  concern. (Rejected alternative (b): a `do_`-named worker thread.)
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

## Cross-cutting

- **Contracts:** no new endpoints (internal changes to existing move methods + startup), no new
  `common/activities.py` members (antiplay runs under existing `Moving`/`Homing`), so no
  cross-repo activity renumbering and no `docs/adding-an-endpoint.md` change. If Phase 3 uses a
  worker thread, its target **must** be `do_`-named (`tests/contract/test_dispatch_naming`).
- **Live config:** `stage.model`, `presets` and `close_enough` are read live through `self.conf`;
  the per-FCU-version numeric defaults are **pure driver constants** (as today's FCU constants — not in
  config, not operator-tuned live, no override). Reconcile reads the model once at init (an action,
  not a per-use attribute) — acceptable (`tests/test_config_is_live.py`, the #214 rule).
- **Config dependency:** `stage.model` must be correct per unit in Mongo — verified fleet-wide
  (mast00–08 = `8MT173-20DCE2`; `mastw` = `8MT167-25LS-MEn1`). No new schema; the selector already
  exists. An unknown/absent model makes the stage non-operational by design.
- **CI pairing:** needed **only if** a MAST_common change is actually made (e.g. the optional
  override block). The core plan is MAST_unit-only, so a solo unit branch is fine; keep the
  paired-branch rule for any common change.

## Testing & hardware validation

- All three phases are unit-testable with the existing fake-stage/`FakeMount` pattern — no
  hardware. Local Python is 3.9 and has no pytest/ximc, so rely on CI (and mast08's venv for any
  pyximc smoke, read-only, app not running there).
- Hardware already characterized on **mast00** (production FCU-v2) — see Hardware validation below.
  (mast08's stage is **dead** — motor unpowered/unhomed — so it can't be exercised; that's why the
  live tests ran on mast00.) At rollout, confirm each unit homes, parks clear, and that the
  reconcile leaves the expected borders/antiplay — then fleet.

## Hardware validation (mast00, 2026-12-07)

Characterized on a live production FCU-v2 controller (`8MT173-20DCE2`, COM11); read-only + bounded
moves in [+10000, +50000], all settings restored, no EEPROM save:

- **Homing + frame:** homes cleanly (~5.5 s); after `command_home` → `command_zero`, home = 0 and
  the lower switch ≈ **−2000** (standoff ≈ 2004) — confirms the coordinate frame.
- **Standoff sizing:** the lower switch's active band is wide (≈ −2016 up to below −872), so the
  standoff must be ≳ ~1150 to clear it — **2000 clears it, 100 would not** (validates the pin).
- **Antiplay-off precondition (Phase 3):** with antiplay cleared, from-above moves land **exactly**
  (zero overshoot) — the controller adds no dip of its own.
- **Encoder-borders:** enforced (a toward-move truncates at the border with `MVCMD_ERROR` + a
  virtual edge, L & R) **but an active encoder border BLOCKS homing** (halts at the border, false
  `IS_HOMED`). ⇒ **adopt Option B** — set the borders as the backstop, **toggle `IS_ENCODER` off
  around every home**, clear best-effort on `shutdown()`.
- **Upper end:** the stage ran **freely to 345,000** (no `RIGHT_EDGE`) with `IS_ENCODER` clear — the
  stale 334889 / retired 343544 are dormant. Standa's factory `RightBorder = 334,911` is the
  intended usable top; the **physical** upper switch is beyond 345,000. ⇒ `travel_max = 334,000`
  (inside 334,911), `RightBorder = 334,911`.
- **XILab with borders set (human-driven):** *Go home* errored obviously (Home red, stopped at the
  border, left-limit marker, **no** "homed" indicator) and self-cleared on move-away; XILab
  preserved our RAM borders. ⇒ the Option-B footgun is benign.
- **Phases 2–3 end-to-end (full unit app):** a from-above move to `min` went two-leg
  (`190000 → 1100 via 1000` → "reached pre-position 1000, final approach to 1100"), landing exactly
  at 1100; a from-above `move_relative` likewise (`101100 → 51100 via 47800`); from-below moves were
  single-leg. An out-of-range `move_relative` (`−5000` at 1100) was refused by the driver
  (`out of range: 1000 <= position <= 334000`), not left to the border. The border was enabled after
  home and cleared on `shutdown()` (logged). The full unit suite — including the stop-short checks
  for all four consumers and the `_move_legs`/`_backlash_distance` unit tests — passes on mast00.

## Risks / watch-items

- **Position staleness (#150):** the from-above/below decision needs a fresh, settled `C`;
  default to from-above when uncertain (the clamp keeps it safe regardless).
- **Stale stored borders (6639/334889):** these are Standa's factory values; under Option B we
  **rewrite** `LeftBorder`/`RightBorder` to our own (0 / 334,911) after each home, so no reliance on
  whatever drifted in — and we **deviate from Standa's `LeftBorder = 6639`** down to 0 to allow a low
  park (mirror fully out). Per-home rewrite is required because `command_zero` re-frames the counters.
- **EEPROM endurance:** never `command_save_settings` on a clean boot; only when a tier-A value
  changed.
- **Unknown model:** refuse to come up operational rather than guess limits — a wrong model string
  in Mongo is a provisioning error to surface, not to paper over.
- **Phase ordering:** don't ship Phase 3 (driver antiplay) until Phase 1 (antiplay-off) is
  reconciled on every participating unit, or moves double-overshoot.

## Phasing summary

| Phase | Lands | Safe alone? | Depends on | Status |
|---|---|---|---|---|
| 1 | per-FCU-version defaults + reconcile (antiplay-off, encoder-borders set + home-toggle, standoff) | yes | — | shipped (#448) |
| 2 | soft limits + arrival gate (#412), incl. all four consumers | yes | — | shipped (#448) |
| 3 | driver backlash (from-above), ontimer-advanced two-leg | yes | Phase 1 fleet-wide, Phase 2 | shipped (#448) |

All three shipped together in `MAST_unit#448` and validated on mast00; Phase 3's "Phase 1 fleet-wide"
dependency still holds for **rollout** (don't run the driver backlash on a unit whose controller
antiplay has not yet been reconciled off).
