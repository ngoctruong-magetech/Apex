# 03 — Car Dynamics & Balance: Technical Specification

> Design intent: [03-car-dynamics-balance.md](../../design/03-car-dynamics-balance.md)
> Parameter values: [03-car-dynamics-balance.md](../../specs/03-car-dynamics-balance.md)

Implementation-ready formulas, pseudocode, tick structure, and integration notes. No parameter values (see Specs), no feel descriptions (see Design).

---

## Overview

The car dynamics system runs once per physics tick (minimum 60 Hz) for the vehicle as a whole. It has two responsibilities:

1. **Weight transfer and normal load assembly** — computes how longitudinal and lateral forces redistribute mass across the four corners, then writes per-corner normal loads to `WeightTransferState` for consumption by `TireState`.
2. **Balance state computation** — derives the oversteer/understeer angle, detects snap oversteer onset, and produces pitch/roll/yaw observables for `FeedbackState`.

This system acts as the integration hub: `AeroState` and `PlayerInput` feed it, and its output is the primary input to `TireState` each tick via `WeightTransferState.load[corner]`.

### Data Flow

```
// INPUTS — read each tick before dynamics phases run:

PlayerInput.throttle_input           // Throttle Position — dimensionless 0.0–1.0
PlayerInput.brake_input              // Brake Pressure — dimensionless 0.0–1.0
PlayerInput.steering_angle           // Steering Angle — dimensionless −1.0 to +1.0

CarDynamicsState.speed_ms            // Vehicle Speed — m/s, longitudinal
CarDynamicsState.a_long              // Longitudinal Acceleration — m/s², + = accel, − = decel
CarDynamicsState.a_lat               // Lateral Acceleration — m/s², + = rightward

AeroState.F_aero_front               // Front Axle Downforce — N, from AeroState this tick
AeroState.F_aero_rear                // Rear Axle Downforce — N, from AeroState this tick

TireState.long_force[corner]         // Applied Longitudinal Force — N, from TireState previous tick
TireState.lat_force[corner]          // Applied Lateral Force — N, from TireState previous tick
TireState.alpha[corner]              // Slip Angle — degrees, from TireState previous tick

SetupState.arb_front                 // Anti-Roll Bar Front Stiffness — N/mm (dial mapped to N/mm in Specs)
SetupState.arb_rear                  // Anti-Roll Bar Rear Stiffness — N/mm
SetupState.spring_rate_front         // Spring Rate Front — N/mm
SetupState.spring_rate_rear          // Spring Rate Rear — N/mm

SuspensionState.active_mode          // Active Suspension Mode — enum {PERFORMANCE, SPORT, COMFORT}
SuspensionState.active_enabled       // Active Suspension On/Off — Boolean

// OUTPUTS — written each tick:

WeightTransferState.ΔFz_long         // Longitudinal Weight Transfer — N, + = forward (braking)
WeightTransferState.ΔFz_lat_front    // Lateral Weight Transfer (front axle) — N, + = rightward
WeightTransferState.ΔFz_lat_rear     // Lateral Weight Transfer (rear axle) — N, + = rightward
WeightTransferState.load[corner]     // Per-Corner Normal Load — N, consumed by TireState

CarDynamicsState.oversteer_angle     // Oversteer Angle — degrees, + = oversteer, − = understeer
CarDynamicsState.oversteer_rate      // Oversteer Rate — degrees/s, rate of change of oversteer_angle
CarDynamicsState.snap_state          // Snap Oversteer State — enum {STABLE, SNAPPING, RECOVERING}
CarDynamicsState.pitch_angle         // Body Pitch Angle — degrees, + = nose up
CarDynamicsState.roll_angle          // Body Roll Angle — degrees, + = right-side down
CarDynamicsState.yaw_rate            // Yaw Rate — degrees/s, rate of heading change

FeedbackState.understeer_magnitude   // Understeer Magnitude — dimensionless 0.0–1.0
FeedbackState.oversteer_magnitude    // Oversteer Magnitude — dimensionless 0.0–1.0
FeedbackState.snap_onset             // Snap Onset Flag — Boolean, true on transition tick to SNAPPING
```

---

## Phase Execution Order (Per Tick)

| Phase | Name | Reads | Writes |
|---|---|---|---|
| 1 | Longitudinal Weight Transfer | `a_long`, car mass, `h_CG`, `L` | `WeightTransferState.ΔFz_long` |
| 2 | Lateral Weight Transfer | `a_lat`, `arb_front`, `arb_rear`, mass, `h_CG`, track widths | `WeightTransferState.ΔFz_lat_front`, `ΔFz_lat_rear` |
| 3 | Per-Corner Normal Load Assembly | `ΔFz_long`, `ΔFz_lat_*`, `F_aero_*`, static loads | `WeightTransferState.load[corner]` |
| 4 | Balance State Computation | `TireState.alpha[corner]` | `CarDynamicsState.oversteer_angle`, `oversteer_rate` |
| 5 | Snap Oversteer Detection | `oversteer_angle`, `oversteer_rate`, `a_lat`, `PlayerInput` | `CarDynamicsState.snap_state`, `FeedbackState.snap_onset` |
| 6 | Pitch / Roll / Yaw Observables | `ΔFz_long`, `ΔFz_lat_*`, `SuspensionState`, `active_enabled` | `CarDynamicsState.pitch_angle`, `roll_angle`, `yaw_rate` |
| 7 | Feedback Magnitude | `oversteer_angle`, `snap_state`, mode | `FeedbackState.understeer_magnitude`, `oversteer_magnitude` |

`AeroState` must complete before Phase 1. `WeightTransferState` must be fully written before `TireState` phases run each tick.

---

## Phase 1 — Longitudinal Weight Transfer

Longitudinal acceleration (braking or driving) shifts mass between the front and rear axles. The magnitude is governed by the center-of-gravity height and wheelbase.

```
// INPUTS:
a_long    // Longitudinal Acceleration — m/s², from CarDynamicsState (+ = driving, − = braking)
m         // Car Mass — kg, from Specs (full load: m_static + m_fuel)
h_CG      // Center of Gravity Height — m, from Specs
L         // Wheelbase — m, from Specs

// Net longitudinal force acting at the contact patch:
F_long_net = m × a_long
// F_long_net — Net Longitudinal Force — N
//              Positive under acceleration, negative under braking

// Longitudinal weight transfer (signed):
ΔFz_long = −F_long_net × (h_CG / L)
// ΔFz_long — Longitudinal Weight Transfer — N
//             Positive = forward shift (under braking: mass moves to front axle)
//             Negative = rearward shift (under acceleration: mass moves to rear axle)
//             h_CG / L = 0.280 / 3.150 = 0.0889 (dimensionless transfer coefficient)

// Clamp at physical limits — cannot exceed available static load:
ΔFz_long = clamp(ΔFz_long, −N_rear_static, N_front_static)
// Prevents rear-lift or front-lift scenarios from producing negative loads before Phase 3 clamps

WeightTransferState.ΔFz_long = ΔFz_long
```

`ΔFz_long` in Phase 3: added to front normal load, subtracted from rear normal load (conservation of total load).

---

## Phase 2 — Lateral Weight Transfer

Cornering forces shift mass from the inside tires to the outside tires. The total lateral transfer is split between front and rear axles by the relative roll stiffness contributed by springs and anti-roll bars.

```
// INPUTS:
a_lat       // Lateral Acceleration — m/s², from CarDynamicsState (+ = rightward)
m           // Car Mass — kg
h_CG        // Center of Gravity Height — m
tw_front    // Track Width Front — m, from Specs (1.65 m)
tw_rear     // Track Width Rear — m, from Specs (1.55 m)
arb_front   // Anti-Roll Bar Stiffness Front — N/mm, mapped from dial via Specs table
arb_rear    // Anti-Roll Bar Stiffness Rear — N/mm, mapped from dial via Specs table
k_front     // Spring Rate Front — N/mm, from SetupState
k_rear      // Spring Rate Rear — N/mm, from SetupState

// Total roll stiffness per axle (springs + ARB in parallel):
roll_stiff_front = k_front + arb_front
roll_stiff_rear  = k_rear  + arb_rear
// roll_stiff_* — Total Roll Stiffness — N/mm, combined spring and ARB contribution

// Total roll stiffness of vehicle:
roll_stiff_total = roll_stiff_front + roll_stiff_rear
// roll_stiff_total — Total Vehicle Roll Stiffness — N/mm

// Axle roll stiffness fractions:
φ_front = roll_stiff_front / roll_stiff_total
φ_rear  = roll_stiff_rear  / roll_stiff_total
// φ_front — Front Roll Stiffness Fraction — dimensionless, 0.0–1.0
// φ_rear  — Rear Roll Stiffness Fraction — dimensionless, 0.0–1.0
// φ_front + φ_rear = 1.0 by definition

// Total lateral weight transfer (full vehicle):
ΔFz_lat_total = m × a_lat × h_CG / ((tw_front + tw_rear) / 2.0)
// ΔFz_lat_total — Total Lateral Weight Transfer — N
//                 Positive = load shifts to right tires (rightward acceleration)
//                 Averaged track width used — split by roll fraction below

// Split between axles by roll stiffness fraction:
ΔFz_lat_front = ΔFz_lat_total × φ_front
ΔFz_lat_rear  = ΔFz_lat_total × φ_rear
// ΔFz_lat_front — Front Axle Lateral Weight Transfer — N
// ΔFz_lat_rear  — Rear Axle Lateral Weight Transfer — N
// Stiffer axle carries more of the total lateral transfer

WeightTransferState.ΔFz_lat_front = ΔFz_lat_front
WeightTransferState.ΔFz_lat_rear  = ΔFz_lat_rear
```

A higher `arb_front` relative to `arb_rear` shifts more transfer to the front axle → increased understeer tendency. A higher `arb_rear` shifts more to the rear → increased oversteer tendency.

---

## Phase 3 — Per-Corner Normal Load Assembly

Combines static, aerodynamic, and weight transfer contributions into a single normal load per corner. This is the primary input to `TireState`.

```
// Static loads (precomputed from Specs — constant unless fuel burns):
N_front_static   // Front Axle Static Load — N = m_car × g × 0.428 / 2 per corner
N_rear_static    // Rear Axle Static Load — N = m_car × g × 0.572 / 2 per corner
// Divide by 2 — static load is evenly split left/right per axle

// Sign convention for lateral transfer:
// Rightward cornering (a_lat > 0): right tires load, left tires unload
// ΔFz_lat_* is positive for rightward transfer → add to right, subtract from left

load_FL = N_front_static + (AeroState.F_aero_front / 2.0) + ΔFz_long − ΔFz_lat_front
// load_FL — Front Left Normal Load — N

load_FR = N_front_static + (AeroState.F_aero_front / 2.0) + ΔFz_long + ΔFz_lat_front
// load_FR — Front Right Normal Load — N

load_RL = N_rear_static  + (AeroState.F_aero_rear  / 2.0) − ΔFz_long − ΔFz_lat_rear
// load_RL — Rear Left Normal Load — N

load_RR = N_rear_static  + (AeroState.F_aero_rear  / 2.0) − ΔFz_long + ΔFz_lat_rear
// load_RR — Rear Right Normal Load — N

// Clamp to minimum — tires cannot push the car off the ground:
MIN_LOAD = 0.0   // N — unloaded wheel still rests at 0 N (no negative normal force)
WeightTransferState.load[FL] = max(load_FL, MIN_LOAD)
WeightTransferState.load[FR] = max(load_FR, MIN_LOAD)
WeightTransferState.load[RL] = max(load_RL, MIN_LOAD)
WeightTransferState.load[RR] = max(load_RR, MIN_LOAD)

// Aero load is split equally left/right per axle — no lateral aero imbalance modelled.
// ΔFz_long sign: braking (a_long < 0) → ΔFz_long > 0 → added to front, subtracted from rear.
```

---

## Phase 4 — Balance State Computation

Derives the oversteer angle — the signed difference between rear and front axle slip angles. This is the primary observable used for snap oversteer detection, feedback output, and driver aid intervention.

```
// Per-corner slip angles from TireState (previous tick — one-tick lag acceptable at 60 Hz):
alpha_FL = TireState.alpha[FL]    // Slip Angle FL — degrees
alpha_FR = TireState.alpha[FR]    // Slip Angle FR — degrees
alpha_RL = TireState.alpha[RL]    // Slip Angle RL — degrees
alpha_RR = TireState.alpha[RR]    // Slip Angle RR — degrees

// Axle-average slip angles:
alpha_front = (alpha_FL + alpha_FR) / 2.0
// alpha_front — Front Axle Average Slip Angle — degrees

alpha_rear  = (alpha_RL + alpha_RR) / 2.0
// alpha_rear  — Rear Axle Average Slip Angle — degrees

// Signed oversteer angle:
oversteer_angle = alpha_rear − alpha_front
// oversteer_angle — Oversteer Angle — degrees
//                   Positive = rear slides more than front = oversteer
//                   Negative = front slides more than rear = understeer
//                   ~0° = neutral balance

// Rate of change (degrees/s) — key for snap detection in Phase 5:
oversteer_rate = (oversteer_angle − prev_oversteer_angle) / delta_time
// oversteer_rate — Oversteer Rate — degrees/s
//                  Large positive value = rapid rear slip onset = snap incoming
// prev_oversteer_angle — Oversteer Angle Previous Tick — degrees, retained in state

CarDynamicsState.oversteer_angle = oversteer_angle
CarDynamicsState.oversteer_rate  = oversteer_rate
```

---

## Phase 5 — Snap Oversteer Detection

A three-state machine that detects snap oversteer onset, tracks the recovery window, and resets to stable. Parameter values (`SNAP_OS_THRESHOLD`, `SNAP_RATE_THRESHOLD`, `SNAP_RECOVERY_WINDOW_*`) are in Specs.

```
// State machine:
// STABLE    — normal operation, oversteer within expected range
// SNAPPING  — rapid rear slip onset detected; recovery window open
// RECOVERING — driver applying counter-steer; yaw rate reducing

// INPUTS:
oversteer_angle     // from Phase 4 this tick (degrees)
oversteer_rate      // from Phase 4 this tick (degrees/s)
a_lat               // Lateral Acceleration — m/s²
steering_angle      // from PlayerInput — negative = counter-steer relative to corner
snap_state_prev     // Snap State Previous Tick — enum

// Trigger condition — STABLE → SNAPPING:
if snap_state_prev == STABLE:
    if oversteer_angle > SNAP_OS_THRESHOLD       // enough rear slip present
    and oversteer_rate > SNAP_RATE_THRESHOLD:    // rear is breaking away rapidly
        snap_state = SNAPPING
        snap_timer = 0.0
        FeedbackState.snap_onset = true          // one-tick flag for haptic/audio hit
    else:
        snap_state = STABLE
        FeedbackState.snap_onset = false

// Recovery window — SNAPPING:
if snap_state_prev == SNAPPING:
    snap_timer += delta_time
    // SNAP_RECOVERY_WINDOW — seconds; Arcade > Sim (wider recovery window in accessible mode)
    recovery_window = SNAP_RECOVERY_WINDOW[game_mode]

    // Counter-steer check: steering is directed against the oversteer (opposite sign to a_lat):
    counter_steering = (sign(steering_angle) != sign(a_lat)) and (abs(steering_angle) > COUNTERSTEER_MIN)
    // COUNTERSTEER_MIN — Minimum Counter-Steer Input — dimensionless, from Specs

    if counter_steering and oversteer_angle < SNAP_RECOVERY_ANGLE_THRESHOLD:
        snap_state = RECOVERING
    elif snap_timer > recovery_window:
        snap_state = SNAPPING   // remain SNAPPING — no recovery input in time → spin escalates via yaw rate
    else:
        snap_state = SNAPPING

// Recovery resolution — RECOVERING:
if snap_state_prev == RECOVERING:
    if oversteer_angle < SNAP_STABLE_ANGLE_THRESHOLD:   // rear returned to near neutral
        snap_state = STABLE
        snap_timer = 0.0
    else:
        snap_state = RECOVERING   // still recovering — continue monitoring

CarDynamicsState.snap_state = snap_state
```

Stability Assist (when enabled) injects a counter-steering impulse at the `SNAPPING` → unrecovered transition boundary. It does not prevent snap onset — it only widens the recovery window by acting as a co-driver input during the SNAPPING state.

---

## Phase 6 — Pitch / Roll / Yaw Observables

Computes visible and haptic body motion. Active suspension mode determines the rejection ratio applied to passive motion.

```
// INPUTS (from Specs / SuspensionState — see 12-active-suspension-technical.md):
R_pitch    // Pitch Rejection Ratio — dimensionless 0.0–1.0, from active mode (Specs §3)
R_roll     // Roll Rejection Ratio — dimensionless 0.0–1.0, from active mode (Specs §3)
           // R_* = 0.0 if active_enabled = false (passive fallback)

// Longitudinal g-load:
a_long_g = a_long / 9.81
// a_long_g — Longitudinal Acceleration in g — g-units, negative under braking

// Passive nose dive (braking) or squat (acceleration):
passive_pitch = PITCH_GRADIENT × abs(a_long_g)
// passive_pitch — Passive Pitch Displacement — mm, magnitude only (direction set below)
// PITCH_GRADIENT — Passive Pitch Gradient — mm/g, from Specs (15.0 mm/g)

active_pitch  = passive_pitch × (1.0 − R_pitch)
// active_pitch  — Active-Modulated Pitch Displacement — mm, after suspension rejection

// Convert to degrees for observable output:
// Small-angle approximation: θ ≈ arctan(displacement / L) ≈ displacement / (L × 1000) in radians → degrees
pitch_angle_raw = degrees(arctan(active_pitch / 1000.0 / (L / 2.0)))
// pitch_angle_raw — Pitch Angle — degrees
// Sign: negative a_long (braking) → nose dips → negative pitch_angle (nose down)
pitch_angle = pitch_angle_raw × sign(−a_long_g)   // negative under braking = nose down
CarDynamicsState.pitch_angle = pitch_angle

// Lateral g-load:
a_lat_g = a_lat / 9.81
// a_lat_g — Lateral Acceleration in g — g-units

// Passive body roll:
passive_roll = ROLL_GRADIENT × abs(a_lat_g)
// passive_roll — Passive Roll Displacement — mm
// ROLL_GRADIENT — Passive Roll Gradient — mm/g, from Specs (14.0 mm/g)

active_roll  = passive_roll × (1.0 − R_roll)
// active_roll  — Active-Modulated Roll Displacement — mm

roll_angle_raw = degrees(arctan(active_roll / 1000.0 / ((tw_front + tw_rear) / 4.0)))
// roll_angle_raw — Roll Angle — degrees
roll_angle = roll_angle_raw × sign(a_lat_g)        // positive a_lat (rightward) = right side down
CarDynamicsState.roll_angle = roll_angle

// Yaw rate — derived from heading delta (or read from physics engine if available):
CarDynamicsState.yaw_rate = (vehicle_heading − prev_vehicle_heading) / delta_time
// yaw_rate — Yaw Rate — degrees/s
//             High absolute value signals spin progression; used by stability aid and audio system
```

---

## Phase 7 — Feedback Magnitude

Maps balance state to normalized [0.0–1.0] scalars consumed by `FeedbackState` for steering weight, audio, and haptic systems.

```
// Understeer: front slip exceeds rear — oversteer_angle < 0
if oversteer_angle < 0.0:
    understeer_magnitude = clamp(abs(oversteer_angle) / UNDERSTEER_FULL_SCALE_DEG, 0.0, 1.0)
    oversteer_magnitude  = 0.0
    // UNDERSTEER_FULL_SCALE_DEG — Angle mapped to magnitude 1.0 — degrees, from Specs
else:
    understeer_magnitude = 0.0
    oversteer_magnitude  = clamp(abs(oversteer_angle) / OVERSTEER_FULL_SCALE_DEG, 0.0, 1.0)
    // OVERSTEER_FULL_SCALE_DEG — Angle mapped to magnitude 1.0 — degrees, from Specs

// Snap state override — clamp at 1.0 if SNAPPING:
if snap_state == SNAPPING:
    oversteer_magnitude = 1.0

FeedbackState.understeer_magnitude = understeer_magnitude
FeedbackState.oversteer_magnitude  = oversteer_magnitude
```

`FeedbackState.understeer_magnitude` drives: steering feel (lightening), audio (front tire scrub), haptic buzz on wheel.
`FeedbackState.oversteer_magnitude` drives: steering feel (heavy/loaded), audio (rear tire squeal), rotation haptic.

---

## Initialization

```
// On car spawn or session start:

WeightTransferState.ΔFz_long      = 0.0
WeightTransferState.ΔFz_lat_front = 0.0
WeightTransferState.ΔFz_lat_rear  = 0.0

// Initialize per-corner loads from static distribution only:
WeightTransferState.load[FL] = N_front_static   // m × g × 0.428 / 2
WeightTransferState.load[FR] = N_front_static
WeightTransferState.load[RL] = N_rear_static    // m × g × 0.572 / 2
WeightTransferState.load[RR] = N_rear_static

CarDynamicsState.oversteer_angle = 0.0
CarDynamicsState.oversteer_rate  = 0.0
CarDynamicsState.snap_state      = STABLE
CarDynamicsState.pitch_angle     = 0.0
CarDynamicsState.roll_angle      = 0.0
CarDynamicsState.yaw_rate        = 0.0

FeedbackState.understeer_magnitude = 0.0
FeedbackState.oversteer_magnitude  = 0.0
FeedbackState.snap_onset           = false

// N_front_static and N_rear_static must be recomputed after fuel load is set:
// N_front_static = (m_dry + m_fuel) × 9.81 × weight_dist_front / 2
// N_rear_static  = (m_dry + m_fuel) × 9.81 × weight_dist_rear  / 2
// These must remain current as m_fuel burns down each lap.
```

---

## Common Integration Problems

| Symptom | Cause | Fix |
|---|---|---|
| Rear load goes negative at high-G braking | Phase 3 missing `max(load, 0)` clamp | Clamp all four `WeightTransferState.load[corner]` values to ≥ 0 |
| Car rolls wrong direction | Sign convention inverted on `ΔFz_lat_*` — left/right swapped | Right cornering (+a_lat) must increase load on right tires; check Phase 3 add/subtract signs |
| Oversteer angle always zero | `TireState.alpha[corner]` read before TireState runs this tick | Car dynamics Phase 4 must read `alpha` from the **previous** tick — one-tick lag is correct |
| Snap never triggers | `SNAP_RATE_THRESHOLD` too high; oversteer rate never exceeds threshold | Reduce `SNAP_RATE_THRESHOLD` or verify `delta_time` is seconds (not frames) in rate formula |
| Weight transfer ignores fuel burn | `N_front_static` initialized once at spawn and never updated | Recompute static loads each tick (or on fuel delta event): `N_*_static = (m_dry + fuel_remaining) × g × dist / 2` |
| ARB change has no effect on handling | `arb_*` read from `SetupState` only at spawn, not each tick | ARB values must be re-read from `SetupState` each tick — setup changes should take effect immediately |
| Pitch angle enormous under hard braking | `PITCH_GRADIENT` applied in meters not millimeters | Verify `passive_pitch` is in mm, divide by 1000.0 before arctan conversion |
| Snap state stuck in SNAPPING after spin | `snap_timer` not reset when entering RECOVERING or STABLE | Always reset `snap_timer = 0.0` on state transition to STABLE |

---

## Implementation Checklist

| Component | What to implement |
|---|---|
| `WeightTransferState` struct | `ΔFz_long`, `ΔFz_lat_front`, `ΔFz_lat_rear`, `load[4]` — four corners |
| `CarDynamicsState` additions | `oversteer_angle`, `oversteer_rate`, `snap_state`, `pitch_angle`, `roll_angle`, `yaw_rate` |
| `FeedbackState` additions | `understeer_magnitude`, `oversteer_magnitude`, `snap_onset` |
| Phase 1 — Longitudinal Transfer | `ΔFz_long = −m × a_long × h_CG / L`; clamp to static load bounds |
| Phase 2 — Lateral Transfer | Roll stiffness fractions from `k_spring + arb` per axle; split `ΔFz_lat_total` by fraction |
| Phase 3 — Load Assembly | Four-corner composition with aero, long, lat, and static terms; clamp to ≥ 0 |
| Phase 4 — Balance State | Axle-average alpha; `oversteer_angle = alpha_rear − alpha_front`; rate with previous-tick delta |
| Phase 5 — Snap Detection | Three-state machine: STABLE / SNAPPING / RECOVERING; `snap_timer`; mode-indexed recovery window |
| Phase 6 — Pitch/Roll/Yaw | `passive × (1 − R_*)` for active rejection; degrees conversion via `arctan` |
| Phase 7 — Feedback Magnitude | Clamp `oversteer_angle / FULL_SCALE_DEG` to [0,1]; snap override to 1.0 |
| Static load updater | Recompute `N_front_static` / `N_rear_static` on fuel delta events — not just at spawn |
| Tick order enforcement | AeroState → CarDynamicsState (Phases 1–7) → WeightTransferState → TireState — strictly in this order |
