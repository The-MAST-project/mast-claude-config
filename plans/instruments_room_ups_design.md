# Instruments-room central UPS — power budget & outage-shutdown orchestration

Status: planning (first-pass). Site: Neot Smadar (`ns`).
Goal: add a **central UPS** to the MAST instruments room that **rides through** brief power
dips and gives the software time to **gracefully shut down** on a real outage.

> **Evidence basis.** Device *types* and counts are from the config DB / the user's inventory
> (hard). Most wattages are **nameplate (PSU rating)** or **typical draw estimates** — labeled
> per row. The chiller figure is an **estimate only**: its manual (A4001 operating manual,
> from Reuven Bookstein / Meteo-Tech) has no spec table and defers the rating to the unit's
> physical name tag. Confirm the flagged items before purchase. Nameplate overstates real draw
> ~2–3×, so a one-hour clamp-meter reading at the room inlet (or a metered UPS once installed)
> would let us size more tightly.

## 1. Scope — what's in the instruments room

Confirmed in scope (per the user):

- **Spectrograph (DeepSpec):** 4 × Greateyes CCD cameras (channels G/I/U/R; TEC-cooled, target ≈ −5 °C).
- **Spectrograph (HighSpec):** 1 × Andor **Newton** CCD camera; **2 × filter-wheel power supplies**;
  1 × **Zaber** stage controller; 1 × **flux-meter camera**.
- **Detector chiller:** 1 × **A4001** recirculating (compressor) chiller.
- **Servers (workstation-class):** `mast-ns-control` — Gigabyte TRX50 AERO D, AMD Threadripper 7000
  (Linux; also runs the GUI; share owner); `mast-ns-spec` — ASUS Pro WS WRX90E-SAGE SE, AMD
  Threadripper PRO 7000WX (Windows).
- **Network:** 1 × Ethernet switch.
- **Power:** the **3 DLI PDUs** serving the room (the chiller is on a DLI switchable outlet).

Out of scope (per the user's selection): the unit computers and telescope hardware — those live
out at the domes, not in this room.

## 2. Power budget

Two columns: **Nameplate** (PSU/rated max — use for capacity headroom) and **Typical**
(expected steady draw — use for battery-runtime math).

| Device | Qty | Nameplate W (total) | Typical W (total) | Basis |
|---|---:|---:|---:|---|
| Greateyes CCD (DeepSpec G/I/U/R) | 4 | ~240 | ~120 | est. from Andor iVac (12.5 W @ −40 °C) / Zyla (30 W typ); 12 V TEC, light cooling to −5 °C |
| Andor Newton CCD (HighSpec) | 1 | ~75 | ~35 | Andor Zyla analog (30 W typ / 56 W max); real figure in Newton manual §2.3 |
| Filter-wheel power supplies | 2 | ~60 | ~20 | typical small PSU; mostly idle, brief peak on move |
| Zaber stage controller | 1 | ~60 | ~15 | Zaber single-axis kit PSU 48 V×1.25 A=60 W cap; draw motor-dependent, idle low |
| Flux-meter camera | 1 | ~15 | ~8 | typical small machine-vision camera (assumption) |
| Ethernet switch | 1 | ~30 | ~20 | managed, **non-PoE** (confirmed) |
| DLI PDUs | 3 | ~30 | ~15 | PDU's own draw ~5 W each (3 units) |
| `mast-ns-control` — Gigabyte **TRX50 AERO D** (AMD Threadripper 7000) | 1 | ~1200 | ~300 | **workstation-class**, not an office PC; ~350 W-TDP CPU; **no GPU**; typical at mid-load; PSU nameplate estimated |
| `mast-ns-spec` — ASUS **Pro WS WRX90E-SAGE SE** (AMD Threadripper PRO 7000WX) | 1 | ~1500 | ~350 | **workstation-class**; ~350 W-TDP CPU, 8-ch RAM, many PCIe; **no GPU**; typical at mid-load; PSU nameplate estimated |
| **Subtotal — compute + detectors + network** | | **~3.2 kW** | **~0.88 kW** | servers now dominate (Threadripper workstations) |
| A4001 recirculating chiller | 1 | **~1300** | **~800** | **ESTIMATE** — small compressor chiller; manual has no rating; confirm from name tag. Has start-up inrush (compressor LRA ~3–6× running). |
| **Room total** | | **~4.5 kW** | **~1.68 kW** | mains / circuit planning |

## 3. Outage-shutdown orchestration

The UPS does only half the job; the coordinated shutdown is the other half. The chiller stays on
the UPS but is **shed first** — deliberate load-shedding that more than doubles the runtime
available for a clean shutdown.

### 3.1 Signal path — SNMP via the UPS network management card (NMC)

- The UPS carries an **NMC** exposing **SNMP (v2c/v3)** and the standard **RFC 1628 UPS-MIB**
  (`upsOutputSource=battery`, `upsEstimatedMinutesRemaining`, `upsAlarmOnBattery`,
  `upsAlarmLowBattery`, …), plus (usually) a vendor shutdown agent.
- **Recommended implementation: NUT** (Network UPS Tools), vendor-neutral and scriptable:
  - `mast-ns-control` (Linux) runs the NUT **primary** (`upsmon` + `snmp-ups` pointed at the NMC);
    it is last to shut down and issues the final UPS-off.
  - `mast-ns-spec` runs a NUT **secondary** (`upsmon` client); it shuts down first, after doing
    its load-shedding.
  - Both nodes run their own `ONBATT` / `LOWBATT` scripts. Primary/secondary governs **OS-shutdown
    ordering**; the load-shedding actions below fire on the `ONBATT` event regardless of role.
  - Vendor agents (APC PowerChute Network Shutdown, Eaton IPP) also work but are clunkier for a
    mixed Linux/Windows + custom-action setup.

### 3.2 Sequence (after a short ride-through debounce)

1. **`mast-ns-spec` sheds the chiller immediately** — cuts the chiller's DLI outlet. ~800 W gone:
   backed load drops ~1.3 kW → ~0.53 kW (>2× the shutdown runtime). Shed by **opening the outlet**,
   not via the chiller's own controls, and do not re-energize it on battery.
2. **`mast-ns-spec` powers down the spectrograph equipment** — stop exposures → **turn camera TEC
   coolers OFF** → disconnect SDK → cut the Greateyes/Newton/filter-wheel/Zaber/flux-meter outlets.
3. **`mast-ns-control`** performs its own graceful shutdown (and any control-side tasks).
4. **Both machines do a clean OS shutdown last** (`spec` first as NUT secondary, `control` last),
   so control, spec, the switch and the NMC stay powered until the end.

### 3.3 Hard dependency — MAST_spec #114

Step 2's "coolers OFF" is exactly what **MAST_spec #114** reports is broken today ("stopping the
spec service leaves both cameras' coolers regulating — the cooler-off step is never reached"). If
cameras are UPS-backed while the chiller is shed, a camera left regulating is heating into a dead
chiller. **The outage path must not rely on the #114 code path.** Fix #114, or give the outage
shutdown a guaranteed cooler-off-then-power-off. This is the single most important correctness
item in the scheme.

## 4. UPS sizing & selection

- **Topology: online double-conversion** — clean, regulated power for the cooled cameras and
  servers, and no transfer-time gap.
- **Capacity (VA/W):** must carry the **full running load at the instant of transfer** — chiller
  still running (~800 W) + everything else (~880 W) ≈ **1.7 kW typical** for the few seconds until
  `spec` sheds the chiller, and more if both Threadripper workstations are under load (2 × ~600 W
  CPU-loaded + chiller ≈ **~2.0–2.2 kW peak**). → **~3 kVA** online unit minimum (≈2.7 kW real),
  and **verify against the measured peak** — a 3.5 kVA unit may be warranted if the workstations
  run hot. The two 350 W-TDP CPUs are what pushed this up from the earlier 2.2 kVA estimate.
  - The chiller is *already running* at transfer, so there is **no compressor inrush** then.
    Inrush would appear only if the compressor tried to **start** while on battery — so the shed
    must be **fast** (act on the first on-battery event) and must prevent restart. Fast shed + the
    3 kVA margin covers the edge case.
- **Runtime (Wh):** sized on the **post-shed ~0.88 kW** (falling as cameras power down and the CPUs
  idle through shutdown) for a ~5–15 min graceful shutdown. A 3 kVA online UPS gives roughly
  ~8–12 min at ~0.9 kW on internal batteries — adequate, but **tighter than before**; confirm the
  runtime curve, and add an extended battery module if you want comfortable margin.
- **Mains/circuit:** provision the room feed for the **~4.5 kW nameplate** room total (chiller +
  two workstations included), independent of what the UPS backs.

## 5. UPS / NMC requirements (for the quote)

- NMC with **SNMP v2c/v3 + RFC 1628 UPS-MIB**; **NUT-compatible** (or vendor agents for **both**
  Linux and Windows); enough shutdown-client licenses for **2 hosts**.
- Configurable triggers: **ride-through debounce** (don't shut down on a blip); an **on-battery**
  trigger for the chiller shed; a later **runtime-remaining / low-battery** trigger for the
  compute + camera shutdown.
- Online double-conversion, **~3 kVA / ~2.7 kW** real-power rating (min), with runtime verified at
  ~0.9 kW; consider 3.5 kVA and/or an extended battery if the workstations run hot.

## 6. Open items to confirm (these move the numbers)

1. **A4001 chiller name-tag rating** (on-site read, or the Meteo-Tech invoice) — firms up capacity
   and whether 2.2 vs 3 kVA.
2. ✓ **Chiller is on a DLI switchable outlet** — confirmed; `mast-ns-spec` can shed it by opening
   that outlet.
3. ✓ **Server hardware** — models known (TRX50 AERO D / Threadripper 7000; Pro WS WRX90E-SAGE SE /
   Threadripper PRO 7000WX), **no GPUs** (confirmed). Going with the estimates: ~300 W / ~1200 W PSU
   (control), ~350 W / ~1500 W PSU (spec). Exact CPU model and PSU wattage are optional to confirm —
   with 350 W-TDP CPUs and no GPU they won't move the sizing materially.
4. ✓ **No PoE on the switch** — confirmed; the ~30 W figure stands.
5. ✓ **PDU count = 3** — confirmed (reflected in §2).
6. **MAST_spec #114** — must be fixed (or bypassed for the outage path) before relying on
   UPS-backed cameras with a shed chiller.
7. Optional but recommended: a **1-hour clamp-meter reading** at the room inlet to replace the
   nameplate estimates before final purchase.

## 7. Follow-on work (code)

- Fix / harden **MAST_spec #114** (guaranteed cooler-off).
- `mast-ns-spec`: `ONBATT` script — shed chiller outlet, cooler-off, power down spec equipment.
- `mast-ns-control`: NUT primary config + its own graceful-shutdown script.
- NUT install/config on both hosts (primary on `control`, secondary on `spec`), pointed at the NMC.
