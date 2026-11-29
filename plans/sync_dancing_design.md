# Synchronized dancing — control-coordinated, unit-performed

> MAST_control drives a set of units through the same alt/az figure **in step**: a
> `sync_dancing_start` (each unit homes while opening its covers), a series of
> `sync_dancing_step(alt, az)` (each an alt/az goto), and a `sync_dancing_end` (home while
> closing covers). Control is the **sequencer** — it fans each stage out to all participating
> units at once and barriers on their statuses until every one has finished the current stage
> before issuing the next. The result is a **finish-barrier** formation: units start each step
> near-simultaneously and no unit begins the next step until all have arrived.
>
> This is almost entirely a **decomposition** of the existing single-unit dance
> (MAST_unit `dance.py`, `Mount.dance_alt_az`, `Unit.endpoint_start_dancing`), not new mount
> mechanics. The figures, the covers-alongside-homing, the slew-wait and the completion-
> declaration barrier all already exist; sync dancing exposes them one stage at a time and lets
> control, not a local loop, sequence them.
>
> **Status: design.** No code yet. Spans MAST_common (shared figures + unit specifiers),
> MAST_unit (three staged endpoints), MAST_control (the orchestrator). The single-unit dance
> (MAST_unit #422, #425, #429) stays as it is and shares the refactored primitives.

---

## 1. Purpose & scope

A **dance** is a fixed alt/az figure the mount walks — a hardware smoke-test and demonstration.
The single-unit dance already exists and runs the whole figure on one fire-and-forget call. This
design adds **synchronized** dancing: control takes a *set* of units through the *same* figure so
the array moves together.

**In scope:** the staged unit API (start / step / end), the control-side barrier protocol over
unit statuses, the synchronization guarantee it actually provides, the failure/teardown policy,
and the refactor that lets the single-unit and synchronized dances share one implementation.

**Out of scope:** non-identical *formations* (each unit a different point of a pattern) — the API
is shaped so it is a later addition, not a rewrite (§8); any science use; choreography authoring
beyond the three named figures.

**Non-goal — lockstep motion.** This provides a *finish-barrier*, not mounts moving in physical
lockstep (§5). Promising the latter would misrepresent the hardware.

---

## 2. Principles

1. **Control sequences; units execute.** A unit performs one stage and reports completion. It
   does not know the figure, the other units, or what comes next. All coordination lives in
   control. This keeps the unit dumb and makes true formations (§8) a control-only change.
2. **The barrier is the existing completion contract.** A stage endpoint **raises its activity
   before it answers** and clears it when the stage completes; control polls status until clear.
   No new synchronization mechanism — the same raise-before-answer the acquirer adopted
   (MAST_unit #414) and the dance already uses.
3. **One implementation, two drivers.** The per-stage mount work is factored out of the
   single-unit `dance_alt_az` loop; the local loop and the control-sequenced endpoints call the
   same primitives. There is not a second dance.
4. **All-or-abort.** A formation half-posed — some units at the step, some parked elsewhere with
   tracking off — is the failure to avoid. A stage that any unit fails tears the whole formation
   down cleanly (§6).
5. **Alt/az, tracking off** (inherited). Every step is a fixed alt/az inside the mount's limits,
   identical at any sidereal time, and an alt/az target stops tracking so nothing drags a unit off
   its step.

---

## 3. The stage contract (unit side)

Three endpoints, all `Tier.OPERATION`, `autostartup=False` (they do not start the unit up, as the
single-unit dance was corrected to in MAST_unit #425). Each raises a single `SyncDancing` activity
**before answering** and clears it when its stage is done — the completion control barriers on.

| Endpoint | Body | Raises→clears `SyncDancing` across | Completes when |
|---|---|---|---|
| `sync_dancing_start(covers: bool = true)` | home the mount, open the covers alongside the homing | the homing (+ covers open) | mount homed **and**, with covers, covers Open |
| `sync_dancing_step(alt, az)` | one `goto_alt_az(alt, az)`, wait for the slew to end | the slew | the slew ended (`is_slewing` False after the start grace) |
| `sync_dancing_end(covers: bool = true)` | home the mount, close the covers alongside the homing | the homing (+ covers close) | mount homed **and**, with covers, covers Closed |

Notes:

- **`covers` carried, not remembered.** Whether a unit uses its covers is a per-dance choice
  control passes to `start` and `end`. The unit does not infer it; `start(covers=true)` /
  `end(covers=true)` mirror the single-unit `#429` behaviour.
- **Step completion is slew completion.** `is_slewing` going False after the start-grace window is
  the step-done signal, exactly as the single-unit dance uses it — sound for a balanced mount.
  (The mast07 2026-11-23 short-stall was a mount **balance** fault, not a detection gap; it is not
  a reason to gate step completion on an arrival-tolerance test. The step **may** log the
  arrival residual for diagnostics, but it does not withhold completion on it.)
- **Defensive ordering.** `sync_dancing_step` before a `sync_dancing_start`, or after an `end`,
  is refused — the unit holds a small in-dance flag (§7). Control is the sequencer and will not do
  this; the check is cheap insurance, not the protocol.
- **Idempotent stop.** `stop_dancing` / `abort` clears `SyncDancing`; the staged body hears the
  clear within a poll and stops the mount where it is. Covers opened but not yet closed are closed
  on teardown (§6, §7), as the single-unit `do_dance` already does.

---

## 4. The barrier protocol (control side)

For each stage, in order (`start`, then each `step`, then `end`):

```
dispatch the stage to every participating unit CONCURRENTLY   # each returns with SyncDancing UP
poll each unit's /status until its SyncDancing clears         # a per-unit barrier timeout applies
when all have cleared → proceed to the next stage
on any unit failing (error on dispatch, timeout, or a stage error in status) → TEARDOWN (§6)
```

- **Concurrent dispatch** (not serial): the N stage calls go out together, so units start the
  stage within one dispatch latency of each other. Serial dispatch would stagger the starts by
  N round-trips and defeat the point. Reuse the per-unit `UnitApi` instances (one per unit name,
  MAST_common #170) and fan out off the control worker.
- **The barrier is raise-before-answer + poll.** Because each endpoint has `SyncDancing` up by the
  time its HTTP call returns, control never mistakes "not started yet" for "already done" — the
  start-of-move race the mount guidance warns about is closed at the contract, not by control
  guessing. Control waits for the flag to go **down**.
- **Polling, not notifications, for v1.** It matches the completion contract and the single-unit
  dance's own model; the notification channel is a latency optimization deferred to §11.
- **Per-stage barrier timeout.** One hung or unreachable unit must not stall the formation
  forever; exceeding the timeout is a stage failure → teardown.

---

## 5. What "synchronized" guarantees

A **finish-barrier**, not lockstep:

- **Near-simultaneous starts** — concurrent dispatch (§4) starts every unit's step within ~one
  dispatch latency.
- **A hard barrier between steps** — no unit begins step *k+1* until **every** unit has finished
  step *k*. Units finish a step at *different* times (a unit farther from the target slews longer),
  so the formation re-converges at each barrier rather than moving in physical unison.

For a demonstration array this is the right and achievable guarantee. If visually tighter motion is
ever wanted, the lever is **shorter steps** (smaller slews finish closer together), not a promise of
lockstep the mounts cannot keep.

---

## 6. Failure & teardown policy

**All-or-abort.** When a stage barrier fails for any unit — a dispatch error, a barrier timeout, or
a unit reporting a stage error — control:

1. stops issuing new stages,
2. broadcasts `sync_dancing_end` (home + close covers) to **every** unit that is still dancing,
   so none is left parked at a step with tracking off and covers open,
3. barriers on that teardown with its own timeout, and
4. reports which unit failed which stage, and the teardown outcome per unit.

A unit that is itself the failure (unreachable, aborted) may not honour the teardown call; control
reports it and moves on — it has done what it can for the rest of the array. The single-unit side
already closes covers opened-but-not-closed on an early end (`do_dance`'s `finally`), so a unit that
simply lost control dispatch still self-cleans its covers when its `SyncDancing` is cleared by a
local `abort`.

**Quorum is deliberately omitted.** A dance is a test/demo; partial formations are not worth the
plan model's quorum machinery. Strict all-or-abort first; revisit only if a real use wants it.

---

## 7. Unit-side session state

Sync dancing is **stateful across calls** (a unit is "in a dance" between `start` and `end`), unlike
the single-unit dance which is one call. The unit holds a tiny session:

- a guarded in-dance flag (set by `start`, cleared by `end`/`stop`/`abort`), so `step` without
  `start` is refused and a second `start` is rejected while one is live;
- whether covers are in play, so teardown knows to close them;
- the `SyncDancing` activity, raised per stage as §3 describes.

No step list, no figure, no step index — control owns the sequence. The session is only enough to
keep a stray or mis-ordered call from doing something unsafe and to self-clean on `abort`.

---

## 8. Figures, and the door to formations

- **Move the figures to `common`.** `dance.py` (MAST_unit) is pure data — `circle_point`,
  `_foxtrot`/`_waltz`/`_alto`, `dance_path(style)`. Relocating it to `MAST_common` lets **control**
  compute the path and stream the `(alt, az)` steps, while the single-unit dance keeps importing the
  same functions from `common`. Low-risk (no hardware, no state).
- **Control streams explicit alt/az.** The unit never names a style in sync mode — it executes the
  alt/az it is handed. This is what makes **formations** a later, control-only addition: to have
  each unit trace a *different* point of a pattern (a ring of units, a wave), control simply sends
  each unit a different `(alt, az)` per step. The unit contract does not change.
- **Unit specifiers reused.** The participating set is given the way plans give units
  (`mast01`, `ns:1,3,5`, `ns:10-17`), expanded with the existing `requested_unit_names()` helper.

---

## 9. Refactor: one dance, two drivers

Factor the body of `Mount.dance_alt_az` into reusable primitives:

- `_dance_home(when, covers_action, keep_going, …)` — today's `_home_for_dance` + `AlongsideHoming`
  for the covers, unchanged in substance.
- `_dance_step(alt, az, keep_going, …)` — today's per-step goto + start-grace + slew-wait, lifted
  out of the loop.

Then:

- **Single-unit dance** (`do_dance` → `dance_alt_az`) becomes: `_dance_home("before", open)` → loop
  `_dance_step` over `dance_path(style)` → `_dance_home("after", close)`. Same behaviour, same
  endpoint, now built from the primitives.
- **Synchronized dance** endpoints call the *same* primitives, one stage per call: `start` →
  `_dance_home("before", open)`; `step` → `_dance_step`; `end` → `_dance_home("after", close)`.

There is exactly one implementation of a dance step and of a dance homing; the only difference is
who sequences them — a local loop or control.

---

## 10. Control orchestration

A `SyncDanceExecution`, shaped like `PlanExecution`:

- **Input**: a unit set (expanded specifiers, §8) and a figure (style → `dance_path`, or an
  explicit step list for a future formation).
- **Drive**: `start` barrier → per-`step` barrier → `end` barrier, each a concurrent `UnitApi`
  fan-out (§4) plus a polling barrier, with the all-or-abort teardown (§6) on any failure.
- **Surface**: three control endpoints mirroring acquisition's shape —
  `start_sync_dancing(units, style, covers)`, `sync_dancing_status`, `abort_sync_dancing` — the last
  triggering the teardown broadcast.

It reuses the per-unit `UnitApi` instances, the status-polling the acquisition engine already does,
and `CanonicalResponse` throughout.

---

## 11. Open decisions

1. **Barrier transport** — status polling (v1, matches the contract) vs. the notification channel
   (lower latency, more plumbing). Recommend polling first.
2. **Abort granularity** — a `stop_dancing` on one unit should (recommended) surface to control as a
   stage failure and trigger whole-formation teardown, not silently drop that unit from an
   otherwise-continuing figure.
3. **Per-stage barrier timeout values** — the step slew timeout already exists on the unit; control
   needs its own barrier ceilings (likely: a generous one for `start`/`end` homings, a step one a
   little above the single-unit slew timeout).
4. **Does `sync_dancing_status` report step index?** Control knows the sequence, so it need not — but
   a step counter in status is cheap and useful for a GUI. Decide whether it is worth a status field.

---

## 12. Phasing

- **Phase 0 — refactor.** Factor `dance_alt_az` into `_dance_home` / `_dance_step` (§9); single-unit
  dance unchanged in behaviour. Move `dance.py` to `common` (§8). No new endpoints. Ships nothing
  user-visible, de-risks everything after.
- **Phase 1 — staged unit API.** `sync_dancing_start` / `_step` / `_end` with the raise-before-answer
  `SyncDancing` completion (§3) and the in-dance session (§7). Testable unit-locally (drive the three
  endpoints by hand against one unit).
- **Phase 2 — control orchestrator.** `SyncDanceExecution` + the three control endpoints (§10), the
  concurrent-dispatch polling barrier (§4) and the all-or-abort teardown (§6). The synchronized dance
  across a real unit set.
- **Phase 3 (deferred) — formations.** Control sends per-unit distinct steps (§8); no unit change.
