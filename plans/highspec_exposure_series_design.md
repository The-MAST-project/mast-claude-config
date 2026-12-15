# Spec exposure series: science + calibration in one ordered list

## Context / goal

Today a plan's spectrograph work is a **single scalar exposure series** — `SpectrographModel`
(`common/models/spectrographs.py`) carries `requested_exposure_duration` +
`requested_number_of_exposures` + one `calibration: CalibrationSettings`, and the per-instrument
`settings: HighspecSettings | DeepspecSettings` is **UI-hidden and effectively unpopulated**
(nothing constructs `HighspecSettings(...)` anywhere; `HighspecSettings` is just `{disperser, camera}`).

We want a plan to express an **ordered list of exposure series**. A plan is **homogeneous** — either
**all science** or **all calibration** (calibrations are rare and planned as their own runs, not
interleaved). **Highspec** can hold **multiple series because it has a grating** — one series per
disperser (Ca, then Mg, then Hα…), order = execution order. **Deepspec** has no disperser (fixed
bands exposed together), so a plan is **exactly one series**. Calibration series add the lamp + a
config-validated filter (**ThAr** for highspec, **qTh** for deepspec — both already modeled on the
spec bench).

Decided design: a `series` list of a **`kind`-discriminated union** (`science`|`calibration`), all one
kind per plan; **series-first** (the list is authoritative, the old scalars become derived);
**config-validated filters**. Keeping `kind` per-series (rather than a plan-level flag) lets the spec
executor self-describe each series and leaves the door open to mixing later.

Related existing doc: `claude/plans/calibration_orchestration.md` — reconcile with it (this makes
calibration a first-class, *plannable* series rather than a separate orchestration step).

## Models (MAST_common)

### Series types — `common/models/highspec.py`
```python
class _HighspecSeries(BaseModel):            # shared; both highspec kinds have a grating
    disperser: Disperser = "Empty"           # Literal["Ca","Mg","Halpha","Empty"]; "Empty" = not chosen yet
    number_of_exposures: int = Field(1, ge=1)
    exposure_duration: float = Field(..., gt=0, le=3600)
```
`disperser` **permits `Empty`** in the model (so a migrated old plan still *loads*), but a real grating
(`Ca`/`Mg`/`Hα`) is **required for a valid, schedulable plan** — enforced at the **validity layer**
(the GUI `planValid` badge + the server-side readiness gate), **not** a construction-time raise. A
migrated old plan therefore shows **invalid-until-a-grating-is-picked** rather than failing to load.
In the GUI the disperser select defaults to `Empty` as a "— choose —" placeholder.

class HighspecScienceSeries(_HighspecSeries):
    kind: Literal["science"] = "science"

class HighspecCalibrationSeries(_HighspecSeries):
    kind: Literal["calibration"] = "calibration"
    lamp_on: bool = True                     # False ⇒ bias/dark in the same list
    filter: str = EmptyFilter                # ThAr; required when lamp_on (see validator)

    @model_validator(mode="after")
    def _filter_required_when_lamp_on(self):  # mirror CalibrationSettings' rule
        ...  # lamp_on ⇒ filter in Config().get_thar_filters(); else Empty

HighspecSeries = Annotated[
    HighspecScienceSeries | HighspecCalibrationSeries, Field(discriminator="kind")
]

class HighspecSettings(BaseModel):
    camera: NewtonSettingsConfig | None = None   # shared detector config (unchanged)
    series: list[HighspecSeries] = Field(default_factory=list, min_length=1)
    # REMOVED: top-level `disperser` (now per-series)

    @model_validator(mode="after")
    def _homogeneous(self):                      # a plan is all-science or all-calibration
        kinds = {s.kind for s in self.series}
        if len(kinds) > 1:
            raise ValueError(f"a plan's series must all be the same kind, got {kinds}")
        return self
```
Highspec allows **many** series (one per disperser). Repeating a disperser across series is allowed
(e.g. different exposure times per grating).

### Deepspec — `common/models/deepspec.py` (mirror, no disperser, qTh)
```python
class _DeepspecSeries(BaseModel):
    number_of_exposures: int = Field(1, ge=1)
    exposure_duration: float = Field(..., gt=0, le=3600)

class DeepspecScienceSeries(_DeepspecSeries):      kind: Literal["science"] = "science"
class DeepspecCalibrationSeries(_DeepspecSeries):
    kind: Literal["calibration"] = "calibration"
    lamp_on: bool = True
    filter: str = EmptyFilter                 # qTh; validated against Config().get_qth_filters()

DeepspecSeries = Annotated[DeepspecScienceSeries | DeepspecCalibrationSeries, Field(discriminator="kind")]

class DeepspecSettings(BaseModel):
    camera: dict[str, GreateyesSettingsModel] | None = None
    series: list[DeepspecSeries] = Field(default_factory=list, min_length=1, max_length=1)  # no grating ⇒ one
```

### Filters — `common/config/__init__.py`
Add `get_qth_filters()` as a one-line mirror of `get_thar_filters()` (read
`doc["wheels"]["qTh"]["filters"]`; the qTh wheel is already in the specs config,
`common/config/specs.py:103`). `EmptyFilter = "Empty"` stays the shared default
(`common/models/calibration.py:5`).

## Series-first: `SpectrographModel` (`common/models/spectrographs.py`)

The `series` is authoritative; the scalars become **derived**:
- **Un-hide `settings`** (drop the `ui.hidden`) and surface its `series` as the plan's exposure
  editor; keep the instrument→settings-type validator.
- Make `requested_exposure_duration`, `requested_number_of_exposures`, `max_exposure_duration`,
  and the single `calibration` **derived/deprecated**. Simplest: a `model_validator` that, when
  `settings.series` is present, computes the scalars from the **science** series (total science time
  `Σ count×duration`, max/representative duration) so existing scalar consumers keep working, and a
  `@computed_field` `total_duration` for scheduling. Keep the scalars readable for one release, then
  remove.
- **Back-compat / migration validator** (`mode="before"`): a plan with the **old** shape (scalars +
  `calibration`, `settings=None` or `{disperser, camera}`) is lifted into
  `settings.series = [ScienceSeries(disperser, N, D)] (+ CalibrationSeries(filter) if calibration.lamp_on)`.
  Old scalar plans carry **no disperser** (it only ever lived in the unused `settings`), so the
  migration lifts them with `disperser="Empty"` (the placeholder). That loads fine but is **invalid at
  the validity layer** until an operator picks a real grating — deliberate (don't guess the grating).

No separate plan→assignment translation to touch: control sends `plan.spec` straight to the
spectrograph (`control/control/execution.py:614`), so `assignment.spec.settings.series` is what spec
reads.

## Consumers

- **Spec executor** (`spec/highspec.py` `do_execute_assignment` / the exposure loop ~608-690;
  `spec/deepspec.py` similarly): replace the single series with a loop over `settings.series`. Per
  item: move the disperser stage (highspec), set the lamp + wheel for a calibration item
  (`spec.thar_lamp`/`thar_wheel` for ThAr, the qTh lamp/wheel for deepspec — both already modeled,
  `spec/spec.py:104-111`), take `number_of_exposures × exposure_duration`, then next. Products land
  per series (sequence in the frame names).
- **Execution timing** (`control/control/execution.py:629`): the spec-exposure deadline becomes the
  derived `total_duration` (Σ over all series incl. calibration) + per-item lamp/grating-move margin,
  instead of `requested_exposure_duration × requested_number_of_exposures`.
- **Batch merge** (`common/models/batches.py:52-62`, forecast only — batch *execution* is still
  unimplemented): recompute `exposure_duration`/`number_of_exposures` from the series (science total).
  Low priority; note it so the scalar `max(...)` logic isn't silently wrong when batches land.

## GUI (MAST_gui)

The plan form is generated from the model's `json_schema_extra` (`extract_field_metadata_recursive`,
`core/views/plans.py`; `static/js/plan_new.js` / `plan_cards_mixin.js`). The "Exposure Series" section
becomes a small **wizard + homogeneous array editor**:

**Flow**
1. **Select instrument** (`highspec` / `deepspec`).
2. **Select kind** — `science` or `calibration`, **once per plan**; every series inherits it.
3. A **single blank series** is seeded:
   - **highspec**: shows **"Add series"** — each series carries its own **disperser** (+ count +
     duration; calibration also lamp_on + filter). Order = execution order; a disperser may repeat.
   - **deepspec**: **exactly one** series, **no "Add series"** (no grating; count + duration, and for
     calibration lamp_on + filter).

**Row fields by kind**
- `science`: disperser (highspec only) · number_of_exposures · exposure_duration.
- `calibration`: the above · lamp_on · filter (from the existing `filter_options` select —
  `get_thar_filters` for highspec, `get_qth_filters` for deepspec; required when `lamp_on`).

**Resets** — both **switching instrument** and **switching kind** (science↔calibration) mid-edit raise
a **confirmation popup**; on confirm the whole Exposure-Series subsection is **cleared and started
afresh**. (Simple and predictable; no partial field morphing to reason about.)

**Retire** the scalar "Duration per exposure / Number of exposures / Calibration" fields (or keep them
read-only as the derived summary).

This is the biggest single lift: the form generator must render a `kind`-homogeneous array whose row
shape depends on instrument + kind, with the seed/add/reset behaviour above — more than the current
flat-field generator does.

## Open items / risks
- **Reconcile with `calibration_orchestration.md` — TBD.** How planned calibration series relate to
  that orchestration (lamp warm-up / fiber-stage sequencing, and whether the standalone calibration
  endpoint stays). To be worked next.
- ~~Disperser on migrated old plans~~ — **resolved**: default `Empty`, required real grating at the
  validity layer (above).
- ~~Science↔calibration / instrument switch UX~~ — **resolved**: both popup-and-reset (above).
- **`settings` union discriminator:** `settings: HighspecSettings | DeepspecSettings` is validated by
  `check_settings_type`; consider an explicit discriminator on `instrument` for cleaner GUI parsing.
- **`NewtonSettingsConfig` still has `number_of_exposures`/`exposure_duration`** (and
  `HighspecAutofocusSettings` inherits it) — leave as-is (autofocus/config use them); the series is the
  authoritative count/duration for *assignments*, not those.
- Deepspec `science` has no disperser and a per-band camera dict — the shared base is just
  count+duration; fine.

## Verification
- Model unit tests: discriminated-union round-trips (science/calibration), `min_length=1`,
  **homogeneity validator rejects a mixed-kind list**, **deepspec `max_length=1`**,
  filter-required-when-`lamp_on`, old-shape migration → series, derived scalars/`total_duration`.
- `get_qth_filters` against a specs fixture.
- Spec executor (on a spec box): a **highspec science** plan with several dispersers
  `[Ca, Mg, Hα]` steps each grating in order and writes the frames; a **highspec calibration** plan
  with a ThAr arc per disperser drives the lamp/wheel; a **deepspec** one-series plan (science, and a
  qTh calibration variant).
- GUI: author each case, including an **instrument switch** (confirm popup → subsection reset) and a
  **kind** toggle; round-trip through `/plans/submit` → `/plans/get`; confirm the TOML `series` carries
  `kind` and all series share it.
- Control timing: `total_duration` covers the whole series (deadline not truncated).
