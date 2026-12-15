# Feasibility: a live Gantt for an in-progress plan

## Question

Can the GUI draw a **Gantt placeholder** for a plan the moment it starts executing, and
**update it as the plan progresses** — predicted bars that fill in with actuals?

Short answer: **yes, and ~80% of the plumbing already exists.** The remaining work is almost
all GUI; one small backend addition (`*-ended` events) turns it from *approximate* into *crisp*.

This note records the investigation so it is there when the feature is picked up. It is scoping,
not a committed design.

## What already exists

1. **Events are written live.** `PlanExecution.event()` (`MAST_control` `control/execution.py`)
   appends each event to the **in-progress** plan TOML under a file lock as the run advances:
   `executing`, per-unit `unit-focusing` / `unit-acquiring` / `unit-guiding`, `quorum-reached`,
   `exposing`, `spec-completed`, and the terminal event. **Each carries the unit in its
   `details`**, so per-unit lanes are already distinguishable.
   - The TOML that grows live is `self.toml_path` — the file in the `in-progress/` state folder.
     The products-folder copy (`plans/products/PLAN_<ulid>/<stamp>/`) is written once, near the
     end (`shutil.copy2`), so it is **not** the live source.

2. **The GUI already sees the events live.** `/plans/get` returns the in-progress plan with its
   growing `events` array, and the plans index already **polls** `/plans/get`
   (`MAST_gui` `static/js/plans.js`). No new transport is needed for a first cut.

3. **The renderer already exists.** `MAST_gui` `static/js/plan_products.js` `buildLanes()` maps
   exactly this event vocabulary → one lane per unit (from `unit-focusing/acquiring/guiding`,
   grouped by the unit in `details`) + a spec lane (`exposing → spec-completed`). It was written
   for finished plans but consumes the same events an in-progress plan emits.

So a live Gantt is largely: **point the existing renderer at the in-progress plan from
`/plans/get` and re-render on each poll.**

## Proposed shape

Two layers over the existing renderer:

### 1. Placeholder (predicted) layer — drawn upfront
A lane per **requested unit** and a **spec lane**, drawn as ghost/dashed bars from the plan's
**budget** (see *Duration budget* below):
- **Spec** bar = `SpectrographModel.total_duration` (+ overhead margin). This is the only
  content-accurate term — it is the real Σ `count × duration` over all series.
- **Autofocus** bar (only if `plan.autofocus`) and **acquisition** bar = the executor's
  **timeout ceilings**, not expectations. Rough, but honest for a placeholder.

The layout must encode the real structure: units run focus→acquire **in parallel**, and the
spec lane starts only after **quorum** reaches guiding — so the envelope is
`max_unit(focus + acquire) + spec`, not a flat sum.

### 2. Live overlay — updated each poll
As events arrive, lay **solid actual bars** over the ghosts. The latest phase per lane is an
**open bar growing to a "now" marker**, closed when the next phase's event (or a terminal event)
lands. A vertical "now" line separates actual-so-far from predicted-remaining.

## Duration budget (the predicted bars' source)

Everything needed for the ceiling is already a read of plan fields + `Timing`
(`control/execution.py` `class Timing`) + the new `total_duration`:

| Stage | Predicted from | Quality |
|---|---|---|
| Autofocus (if `plan.autofocus`) | `Timing.focus_seconds` (600 s) | ceiling (timeout) |
| Acquisition → guiding | `plan.timeout_to_guiding` (default 600 s), + up to `autostartup_call_seconds` (150 s) on cold start | ceiling (timeout) |
| Spec | `SpectrographModel.total_duration` + `Timing.spec_margin_seconds` (600 s) | **content-accurate** exposure time + flat overhead |

The executor already enforces these same deadlines, so exposing them as an upfront **budget**
is cheap and non-duplicative. See `plans/highspec_exposure_series_design.md` for `total_duration`
(Σ over all series).

## Honest gaps — what keeps it a placeholder, not an exact chart

- **Events mark starts, not ends.** Today a segment's end is inferred from the next phase's
  start; the in-flight segment has no true end until the next event. This is the one backend
  change worth making: **emit `*-ended` (or per-phase `complete`) events** so actual bars have
  real ends. (Already flagged in the plan-products Gantt notes.)
- **Focus/acquire ghosts overshoot.** They are timeouts, not expectations, so the predicted bar
  is usually longer than reality. They tighten once we track **historical averages** — the
  completed executions now accumulating under `plans/products/` are the data source for that.
- **Parallelism/quorum** must be modelled explicitly (above), or the total misleads.
- **Transport is poll today** (fine, the index already polls). The existing `Notifier` WebSocket
  to the GUI could later **push** plan events for smoother, lower-latency updates.

## Minimal first increment (if pursued)

1. Give the bare plan-products page (`MAST_gui` `templates/plans/products.html` +
   `plan_products.js`) an **"in-progress mode"**: source the plan + `events` from `/plans/get`
   instead of the products endpoint (which is for finished products; its folder is empty until
   products land).
2. Reuse `buildLanes()` for the **actual** bars.
3. Add a **predicted-lanes builder** from the budget table above, a **now-marker**, and ghost
   styling; re-render on the page's existing poll.
4. Backend, optional but recommended: add the `*-ended` events for crisp actual bars.

Everything except step 4 is GUI-only and needs no model or control change.

## Related

- `plans/highspec_exposure_series_design.md` — `total_duration` (the one content-accurate term).
- `plans/control_acquisition_design.md` — the execution flow, events, and `PlanProducts`.
- The plan-products Gantt (`MAST_gui` `static/js/plan_products.js`) — the renderer to reuse.
