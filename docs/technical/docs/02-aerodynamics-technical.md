# 02 — Aerodynamics: Technical Specification

> Design intent: [02-aerodynamics.md](../../design/02-aerodynamics.md)
> Parameter values: [02-aerodynamics.md](../../specs/02-aerodynamics.md)
> Validation: [02H-aerodynamics-simulation.md](../../sim/02H-aerodynamics-simulation.md)

Implementation-ready formulas, pseudocode, tick structure, and integration notes. No parameter values (see Specs), no feel descriptions (see Design).

---

## Overview

The aerodynamics model runs once per physics tick (minimum 60 Hz) for the vehicle as a whole — not per corner. It produces three outputs: front axle downforce, rear axle downforce, and drag force. Downforce outputs add to tire normal loads via `WeightTransferState`; drag is forwarded to `DynamicsResolver` as a resistance force.

### Data Flow

```
// INPUTS — read each tick before aero phases run:

CarDynamicsState.speed_ms              // Vehicle Speed — m/s, longitudinal (unsigned)
SuspensionState.ride_height_front      // Front Ride Height — m, clearance at front floor
SuspensionState.ride_height_rear       // Rear Ride Height — m, clearance at rear floor
SetupState.wing_config                 // Wing Configuration — enum {LOW, MEDIUM, HIGH}
                                       //   set in garage; fixed for race duration in arcade mode

// OUTPUTS — written to AeroState each tick:

AeroState.F_aero_front                 // Front Axle Downforce — N, added to front tire normal load
AeroState.F_aero_rear                  // Rear Axle Downforce — N, added to rear tire normal load
AeroState.F_drag                       // Aerodynamic Drag Force — N, forwarded to DynamicsResolver
AeroState.GE_coeff                     // Ground Effect Coefficient — dimensionless, observable
AeroState.k_front_eff                  // Effective Front Downforce Constant — N·s²/m², active wing setting
AeroState.k_rear_eff                   // Effective Rear Downforce Constant — N·s²/m², active wing setting
AeroState.k_drag_eff                   // Effective Drag Force Constant — N·s²/m², active wing setting
```

---

## Computation Pipeline

```
// Aerodynamic force assembly path (one tick):

v_ms²                                  // Speed squared — m²/s²
  × k_front_eff                        // Phase 1 — selected from wing config preset
  × GE_coeff                           // Phase 2 — lookup from ride height
= F_aero_front                         // Phase 3 — front axle downforce

v_ms²
  × k_rear_eff                         // Phase 1
  × GE_coeff                           // Phase 2
= F_aero_rear                          // Phase 3 — rear axle downforce

v_ms²
  × k_drag_eff                         // Phase 1
= F_drag                               // Phase 4 — drag force (no GE_coeff — drag is not ground-effect-dependent)
```

`GE_coeff` modifies downforce only. Drag does not change with ride height — the underbody contributes negligibly to drag relative to wings and bodywork at any legal ride height.

---

## Phase Execution Order (Per Tick)

| Phase | Name | Reads | Writes to AeroState |
|---|---|---|---|
| 1 | Wing Configuration | SetupState.wing_config | k_front_eff, k_rear_eff, k_drag_eff |
| 2 | Ground Effect | SuspensionState.ride_height_front, ride_height_rear | GE_coeff |
| 3 | Downforce Forces | v_ms, k_front_eff, k_rear_eff, GE_coeff | F_aero_front, F_aero_rear |
| 4 | Drag Force | v_ms, k_drag_eff | F_drag |
| 5 | Normal Load Output | F_aero_front, F_aero_rear | → WeightTransferState.aero_load_front, aero_load_rear |

AeroState must complete before `WeightTransferState` is assembled each tick, which must complete before `TireState` phases run.

---

## Phase 1 — Wing Configuration

Loads the active k constants from the wing preset table in Specs §5. No computation — table lookup only.

```
// Read active wing preset:
config = SetupState.wing_config      // enum: LOW | MEDIUM | HIGH

// Select effective force constants from Specs §5 preset table:
switch config:
    case LOW:
        k_front_eff = 0.460          // N·s²/m²
        k_rear_eff  = 0.550          // N·s²/m²
        k_drag_eff  = 0.580          // N·s²/m²
    case MEDIUM:
        k_front_eff = 0.599          // N·s²/m²
        k_rear_eff  = 0.712          // N·s²/m²
        k_drag_eff  = 0.735          // N·s²/m²
    case HIGH:
        k_front_eff = 0.755          // N·s²/m²
        k_rear_eff  = 0.905          // N·s²/m²
        k_drag_eff  = 0.940          // N·s²/m²

// k_front_eff — Effective Front Downforce Constant — N·s²/m²
// k_rear_eff  — Effective Rear Downforce Constant — N·s²/m²
// k_drag_eff  — Effective Drag Force Constant — N·s²/m²
```

In arcade mode, `SetupState.wing_config` is always MEDIUM. The switch still executes every tick; no special-casing needed.

---

## Phase 2 — Ground Effect

Computes `GE_coeff` from the average front/rear ride height. Uses the lookup table from Specs §6. Linear interpolation between anchors.

```
// Average ride height — underbody GE is governed by the floor as a whole:
rh = (SuspensionState.ride_height_front + SuspensionState.ride_height_rear) / 2.0
// rh — Average Ride Height — m

// Clamp to table bounds before interpolation:
rh = clamp(rh, RH_MIN, RH_MAX)
// RH_MIN — Minimum Safe Ride Height — 0.020 m, from Specs §7
// RH_MAX — Maximum Functional Ride Height — 0.140 m, from Specs §7

// Ground effect coefficient lookup (GE_TABLE anchors from Specs §6):
GE_coeff = interpolate(GE_TABLE, rh)
// GE_coeff — Ground Effect Coefficient — dimensionless
//             1.00 at rh = 0.040 m (optimal), drops toward 0.55 at rh = 0.120 m

// Linear interpolation (same function as Tire Physics Phase 2):
function interpolate(table, x):
    x = clamp(x, table[0].x, table[last].x)
    find i such that table[i].x <= x < table[i+1].x
    t = (x − table[i].x) / (table[i+1].x − table[i].x)
    // t — Segment Interpolation Parameter — dimensionless 0.0–1.0
    return table[i].y + t × (table[i+1].y − table[i].y)
```

---

## Phase 3 — Downforce Forces

```
// Speed squared — computed once, shared between front and rear:
v_ms  = CarDynamicsState.speed_ms
// v_ms — Vehicle Speed — m/s (unsigned; downforce is always positive regardless of direction)

v_sq  = v_ms × v_ms
// v_sq — Speed Squared — m²/s²

// Front axle downforce:
F_aero_front = k_front_eff × v_sq × GE_coeff
// F_aero_front — Front Axle Downforce — N
//                Positive = downward force loading front tires; increases front normal load

// Rear axle downforce:
F_aero_rear  = k_rear_eff  × v_sq × GE_coeff
// F_aero_rear  — Rear Axle Downforce — N
//                Positive = downward force loading rear tires; increases rear normal load

// GE_coeff — Ground Effect Coefficient — dimensionless, from Phase 2 this tick
```

---

## Phase 4 — Drag Force

```
F_drag = k_drag_eff × v_sq
// F_drag    — Aerodynamic Drag Force — N, opposes forward motion
//             Forwarded to DynamicsResolver each tick as a resistance force
//             Sign: always positive; DynamicsResolver subtracts it from driving force
// k_drag_eff — Effective Drag Force Constant — N·s²/m², from Phase 1 this tick
// v_sq      — Speed Squared — m²/s², from Phase 3 this tick
```

---

## Phase 5 — Normal Load Output

Writes downforce into `WeightTransferState` for consumption by `TireState` Phase 5 (load sensitivity) and Phase 3 (friction circle radius).

```
WeightTransferState.aero_load_front = F_aero_front
// aero_load_front — Aerodynamic Normal Load Contribution (front axle) — N
//                   Read by DynamicsResolver when assembling per-corner normal loads

WeightTransferState.aero_load_rear  = F_aero_rear
// aero_load_rear  — Aerodynamic Normal Load Contribution (rear axle) — N

// Per-corner load assembly (in DynamicsResolver — not in AeroState):
// N_front_left  = N_static_front  / 2 + F_aero_front / 2 + ΔFz_long + ΔFz_lat_front
// N_front_right = N_static_front  / 2 + F_aero_front / 2 + ΔFz_long − ΔFz_lat_front
// N_rear_left   = N_rear_static   / 2 + F_aero_rear  / 2 − ΔFz_long + ΔFz_lat_rear
// N_rear_right  = N_rear_static   / 2 + F_aero_rear  / 2 − ΔFz_long − ΔFz_lat_rear
//
// ΔFz_long      — Longitudinal Weight Transfer — N (braking/acceleration pitch load)
// ΔFz_lat_*     — Lateral Weight Transfer — N (cornering roll load, axle-specific)
// Aero is split equally left/right per axle — no lateral aero imbalance modelled.
```

---

## Initialization

```
// On car spawn or session start:

AeroState.GE_coeff     = interpolate(GE_TABLE, SuspensionState.ride_height_front)
// Initialize GE_coeff from static ride height before first tick

AeroState.F_aero_front = 0.0
AeroState.F_aero_rear  = 0.0
AeroState.F_drag       = 0.0

// Load wing config from setup — fixed until next garage visit:
AeroState.k_front_eff  = WING_TABLE[SetupState.wing_config].k_front
AeroState.k_rear_eff   = WING_TABLE[SetupState.wing_config].k_rear
AeroState.k_drag_eff   = WING_TABLE[SetupState.wing_config].k_drag

// In arcade mode: SetupState.wing_config = MEDIUM — always
```

---

## Common Integration Problems

| Symptom | Cause | Fix |
|---|---|---|
| Downforce grows without bound at high speed | Forgot to use `v_ms` (m/s); used `v_kmh` (km/h) instead | `v_sq = (speed_kmh / 3.6)²` — or read `speed_ms` directly. At 300 km/h: 83.33 m/s, not 300 |
| Drag feels too weak above 200 km/h | `F_drag` computed from `v_ms` not `v_ms²` | Drag is quadratic — must be `k_drag × v_ms × v_ms`, not `k_drag × v_ms` |
| Car doesn't feel more planted at high speed | Downforce added to `F_drag` total instead of tire normal load | `F_aero_front/rear` must feed `WeightTransferState` — not the drag resistance path |
| Wing config change in garage has no effect | `k_front_eff` initialized once and never updated on session reload | Re-run Phase 1 after any `SetupState.wing_config` change event |
| GE_coeff spikes to 1.0 on bump impact | Ride height briefly reads 0.0 when tire leaves ground | Clamp `rh = clamp(rh, RH_MIN, RH_MAX)` before the GE lookup; `rh = 0` → GE_coeff = 0.70 floor |
| Active suspension and aero disagree on ride height | Aero reads `SuspensionState.ride_height_front` before active suspension writes it this tick | AeroState must run after `SuspensionState` updates — enforce tick order |
| Downforce jumps discontinuously at ride height steps | GE_TABLE lookup without interpolation — step function instead of linear | Always interpolate between anchors; never snap directly to table row |

---

## Implementation Checklist

| Component | What to implement |
|---|---|
| AeroState struct | `F_aero_front`, `F_aero_rear`, `F_drag`, `GE_coeff`, `k_front_eff`, `k_rear_eff`, `k_drag_eff` |
| WING_TABLE | 3-entry lookup (LOW / MEDIUM / HIGH) mapping config enum → k_front, k_rear, k_drag |
| GE_TABLE | 10-anchor array from Specs §6 — rh → GE_coeff, sorted ascending by rh |
| Linear interpolator | Shared function (same as Tire Physics) — clamp input to bounds, interpolate between anchors |
| Phase 1 — Wing Config | Switch on `SetupState.wing_config`; write k_front_eff, k_rear_eff, k_drag_eff |
| Phase 2 — Ground Effect | Average front/rear ride height; clamp; interpolate GE_TABLE; write GE_coeff |
| Phase 3 — Downforce | `F_aero_front = k_front_eff × v_sq × GE_coeff`; same for rear |
| Phase 4 — Drag | `F_drag = k_drag_eff × v_sq`; write to AeroState |
| Phase 5 — Load Output | Write F_aero_front/rear to WeightTransferState; DynamicsResolver splits per corner |
| Tick order enforcement | SuspensionState → AeroState → WeightTransferState → TireState — strictly in this order |
| Initialization | Zero forces; set k values from wing config; compute GE_coeff from initial ride height |
