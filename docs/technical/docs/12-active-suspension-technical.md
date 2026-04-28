# 12 — Active Suspension: Technical Specification

## Overview

This document contains the implementation-level formulas, pseudocode, and integration details for the active suspension system. For system design, architecture, control modes, and behavioral model, see [11-active-suspension.md](../design/11-active-suspension.md).

---

## 1. Control Loop — Per Corner

The active system runs a PD (proportional-derivative) controller every physics tick. No integral term — avoids actuator windup, consistent with real active suspension ECU design.

Each tick has two sequential phases: **Phase 1** (target computation — what the actuator is aiming for this tick) followed by **Phase 2** (PD execution — driving the actuator toward that target).

### 1.1 Phase 1 — Per-Corner Target Computation

Before running the PD loop, the raw mode target is modified by four corrections in sequence.

```
// INPUTS (read from other structures before suspension runs):
v_kmh            = CarDynamicsState.speed_kmh
// v_kmh           — Vehicle Speed — km/h, used for speed-adaptive ride height targeting

body_pitch_rate  = CarDynamicsState.body_pitch_rate      // rad/s — positive = nose dipping
// body_pitch_rate — Body Pitch Rate — rad/s, positive = nose dipping (under braking)

lateral_accel    = CarDynamicsState.lateral_accel        // m/s² — signed by turn direction
// lateral_accel   — Lateral Acceleration — m/s², signed by turn direction

steering_angle   = Input.steering_angle                  // −1.0 to +1.0 (normalized)
// steering_angle  — Normalized Steering Input — dimensionless −1.0 to +1.0

bump             = TrackZoneState.kerb_height[corner]    // meters — surface irregularity
// bump            — Road Bump / Kerb Height — m, surface irregularity at wheel contact point

// 1. Speed-adaptive base target
//    PERFORMANCE: no drop  SPORT: −5mm at 300  COMFORT: −10mm at 300
speed_factor  = clamp(v_kmh / 300, 0.0, 1.0)
// speed_factor    — Speed Normalization Factor — dimensionless 0.0–1.0

base_target   = MODE_TARGET[corner] − (MAX_SPEED_DROP × speed_factor)
// base_target     — Speed-Adjusted Ride Height Target — m, before pitch/roll/bump corrections
// MODE_TARGET     — Mode Base Ride Height — m, defined in control mode table
// MAX_SPEED_DROP  — Maximum Speed-Adaptive Drop — m (PERF=0, SPORT=0.005, COMFORT=0.010)

// 2. Anti-pitch correction  (see Section 2.1)
pitch_correction = body_pitch_rate × 0.015
// pitch_correction — Pitch Compensation — m, actuator extension to counteract nose dive/rise
// 0.015            — Anti-Pitch Gain — m per rad/s of pitch rate

if corner is FL or FR:
    corrected_target = base_target + pitch_correction     // extend front under braking
else:
    corrected_target = base_target − (pitch_correction × 0.5)

// 3. Anti-roll correction — reactive + predictive  (see Sections 2.2 and 2.3)
roll_correction  = (lateral_accel × 0.008) + (steering_angle × 0.008 × 0.5)
// roll_correction  — Roll Compensation — m, actuator extension on outside of turn
// 0.008            — Anti-Roll Gain — m per m/s² of lateral acceleration
// 0.5              — Steering Feed-Forward Gain — fraction of anti-roll gain applied predictively

if corner is on outside of turn:
    corrected_target += roll_correction
else:
    corrected_target -= roll_correction

// 4. Bump pre-command  (see Section 3)
if bump > 0.003:
    corrected_target += bump × BUMP_ABSORPTION_GAIN      // PERF=0.90 SPORT=0.75 COMFORT=0.60
// BUMP_ABSORPTION_GAIN — Bump Absorption Gain — dimensionless fraction; PERF=0.90 SPORT=0.75 COMFORT=0.60

suspension[corner].target_ride_height = corrected_target
// target_ride_height — Final Per-Corner Ride Height Target — m, input to Phase 2 PD loop
```

### 1.2 Phase 2 — PD Control Execution

With the corrected target known, drive the actuator toward it.

```
// Persistent state required per corner (survives across ticks):
//   prev_error[corner]   : float  — initialized to 0.0 at spawn

error         = target_ride_height − ride_height
// error         — Ride Height Error — m, difference between target and current ride height

error_rate    = (error − prev_error[corner]) / delta_time
// error_rate    — Error Rate of Change — m/s, derivative of error over the physics timestep
// prev_error    — Previous Tick Error — m, stored per corner for derivative computation
// delta_time    — Physics Timestep — s, fixed (60–100 Hz recommended)

actuator_cmd  = (Kp × error) + (Kd × error_rate)
// actuator_cmd  — PD Controller Output — m/s, commanded actuator velocity this tick
// Kp            — Proportional Gain — dimensionless, scales current height error
// Kd            — Derivative Gain — dimensionless, scales rate of error change (damping)

// Clamp to actuator velocity limit
//   PERFORMANCE: 0.150 m/s   SPORT: 0.100 m/s   COMFORT: 0.070 m/s
actuator_velocity = clamp(actuator_cmd, −MAX_VEL, +MAX_VEL)
// actuator_velocity — Clamped Actuator Velocity — m/s, limited by MAX_VEL for this mode
// MAX_VEL           — Maximum Actuator Velocity — m/s, slew rate limit of hydraulic actuator

// Integrate position
actuator_position += actuator_velocity × delta_time
// actuator_position — Hydraulic Actuator Extension — m, displacement from mid-stroke

// Clamp to travel limits
actuator_position = clamp(actuator_position, −TRAVEL_LIMIT, +TRAVEL_LIMIT)
// TRAVEL_LIMIT      — Actuator Travel Limit — m, ±0.08 m hard mechanical boundary

// Update saturation flag
is_saturated = (abs(actuator_position) >= TRAVEL_LIMIT)
// is_saturated      — Actuator Saturation Flag — boolean, TRUE when at travel limit

// Anti-windup: if saturated, reset prev_error to prevent derivative spike on recovery
if is_saturated:
    prev_error[corner] = error
else:
    prev_error[corner] = error

// Final ride height
ride_height = BASE_RIDE_HEIGHT + actuator_position
// ride_height       — Current Corner Ride Height — m, nominal geometry + actuator displacement
// BASE_RIDE_HEIGHT  — Nominal Ride Height at Mid-Stroke — m, geometry baseline
```

`BASE_RIDE_HEIGHT` is the nominal geometry at mid-actuator stroke. `TRAVEL_LIMIT = 0.08 m`.

---

## 2. Body Motion Correction Formulas

Each formula executes inside Phase 1 (Section 1.1). These sections provide the derivation and gain context for each correction. For behavioral output tables, see [11-active-suspension.md](../design/11-active-suspension.md) — Section 4.

### 2.1 Anti-Pitch

Source: `CarDynamicsState.body_pitch_rate` (rad/s — positive = nose dipping under braking).

```
pitch_correction = body_pitch_rate × ANTI_PITCH_GAIN   // GAIN ≈ 0.015
// pitch_correction  — Pitch Compensation Amount — m, correction applied to front/rear targets
// body_pitch_rate   — Body Pitch Rate — rad/s, positive = nose dipping under braking
// ANTI_PITCH_GAIN   — Anti-Pitch Gain — m per rad/s, ≈ 0.015

// Per corner:
if corner is FL or FR:
    corrected_target += pitch_correction        // extend front — resists nose dive
else:
    corrected_target -= pitch_correction × 0.5  // compress rear — balances pitch
```

### 2.2 Anti-Roll (Reactive)

Source: `CarDynamicsState.lateral_accel` (m/s² — signed by turn direction).

```
roll_correction = lateral_accel × ANTI_ROLL_GAIN       // GAIN ≈ 0.008
// roll_correction  — Roll Compensation Amount — m, extension on outside corner
// lateral_accel    — Lateral Acceleration — m/s², signed by turn direction
// ANTI_ROLL_GAIN   — Anti-Roll Gain — m per m/s², ≈ 0.008

// Per corner:
if corner is on outside of turn:
    corrected_target += roll_correction   // extend — resist body lean
else:
    corrected_target -= roll_correction   // compress — inside unloads
```

### 2.3 Predictive Anti-Roll (Feed-Forward)

Source: `Input.steering_angle` (normalized −1.0 to +1.0).

```
predictive_correction = steering_angle × STEERING_GAIN × ANTI_ROLL_GAIN
// predictive_correction — Feed-Forward Roll Correction — m, pre-commands actuator before load builds
// steering_angle        — Normalized Steering Input — dimensionless −1.0 to +1.0
// STEERING_GAIN         — Steering Feed-Forward Gain — dimensionless ≈ 0.5
// ANTI_ROLL_GAIN        — Anti-Roll Gain — m per m/s², ≈ 0.008

// Applied in the same direction as the reactive roll_correction above:
if corner is on outside of turn:
    corrected_target += predictive_correction
else:
    corrected_target -= predictive_correction
```

### 2.4 Speed-Adaptive Ride Height

Source: `CarDynamicsState.speed_kmh`.

```
speed_factor  = clamp(speed_kmh / 300, 0.0, 1.0)
// speed_factor    — Speed Normalization Factor — dimensionless 0.0–1.0
// speed_kmh       — Vehicle Speed — km/h

base_target   = MODE_TARGET[corner] − (MAX_SPEED_DROP × speed_factor)
// base_target     — Speed-Adjusted Base Target — m, lowered at high speed for ground effect
// MODE_TARGET     — Mode Base Ride Height — m, at zero speed
// MAX_SPEED_DROP  — Maximum speed-adaptive drop — m (PERF=0, SPORT=0.005, COMFORT=0.010)
// This is applied first in Phase 1, before pitch/roll/bump corrections
```

---

## 3. Bump Pre-Command Formula

Source: `TrackZoneState.kerb_height[corner]` → `SuspensionState.road_bump_input`.

```
bump = road_bump_input
// bump                  — Road Bump / Kerb Height — m, surface irregularity at wheel contact

if bump > 0.003:   // BUMP_THRESHOLD — ignore micro-irregularities below 3 mm
    corrected_target += bump × BUMP_ABSORPTION_GAIN   // pre-extend to absorb
// BUMP_ABSORPTION_GAIN  — Bump Absorption Gain — dimensionless fraction (PERF=0.90, SPORT=0.75, COMFORT=0.60)
// corrected_target      — Per-Corner Ride Height Target — m, modified by bump pre-command
```

The bump correction raises the per-corner target so the actuator extends into the bump before it arrives. The PD loop in Phase 2 then drives the actuator to that raised target — absorbing the disturbance rather than reacting to it.

Saturation (`is_saturated`) is set in Phase 2 when the PD loop clamps `actuator_position` to `±TRAVEL_LIMIT`. The bump correction does not set it directly — it can only produce saturation indirectly by pushing the target beyond what the actuator can reach.

---

## 4. AeroState Update Sequence

`AeroState` runs immediately after `SuspensionState` every tick (step 7 in the tick order — see [11-active-suspension.md](../design/11-active-suspension.md) §9). It reads `ride_height` per corner and computes downforce.

```
// 1. Average ride heights across each axle
ride_height_front = (suspension[FL].ride_height + suspension[FR].ride_height) / 2
ride_height_rear  = (suspension[RL].ride_height + suspension[RR].ride_height) / 2
// ride_height_front — Average Front Axle Ride Height — m, primary GE lookup key
// ride_height_rear  — Average Rear Axle Ride Height — m

// 2. Lookup ground effect coefficient (interpolate between table anchors in 11-active-suspension.md §6)
ground_effect_coeff = interpolate(GE_TABLE, ride_height_front)
// ground_effect_coeff — Ground Effect Coefficient — dimensionless multiplier on downforce
//                       from underbody venturi proximity to ground (1.00 = optimal)
// GE_TABLE            — Ground Effect Lookup Table — 7-anchor interpolation table

// 3. Compute axle downforce
downforce_front = 0.5 × AIR_DENSITY × car_speed² × FRONT_WING_AREA × CL_front × ground_effect_coeff
// downforce_front   — Front Axle Aerodynamic Downforce — N
// AIR_DENSITY       — Air Density — kg/m³, 1.225 at standard conditions
// car_speed         — Vehicle Speed — m/s
// FRONT_WING_AREA   — Front Wing Reference Area — m², effective area for lift computation
// CL_front          — Front Lift Coefficient — dimensionless, set by front wing dial

downforce_rear  = 0.5 × AIR_DENSITY × car_speed² × REAR_WING_AREA × CL_rear × ground_effect_coeff
// downforce_rear    — Rear Axle Aerodynamic Downforce — N
// REAR_WING_AREA    — Rear Wing Reference Area — m²
// CL_rear           — Rear Lift Coefficient — dimensionless, set by rear wing dial

downforce_total = downforce_front + downforce_rear
// downforce_total   — Total Aerodynamic Downforce — N

// 4. Split evenly per wheel (passed to WeightTransferState)
downforce_per_wheel[FL] = downforce_front / 2
downforce_per_wheel[FR] = downforce_front / 2
downforce_per_wheel[RL] = downforce_rear  / 2
downforce_per_wheel[RR] = downforce_rear  / 2
// downforce_per_wheel — Per-Corner Aerodynamic Load — N, passed to WeightTransferState
```

---

## 5. Initialization

```
// On car spawn or session start:
for each corner in [FL, FR, RL, RR]:
    actuator_position              = 0.0
    actuator_velocity              = 0.0
    prev_error[corner]             = 0.0
    is_saturated                   = false
    road_bump_input                = 0.0
    ride_height                    = BASE_RIDE_HEIGHT     // actuator at mid-stroke
    target_ride_height             = MODE_TARGET[corner]  // from active_mode config
```

On mode change mid-session, update `MODE_TARGET` only — do **not** reset `actuator_position`. The PD loop will drive smoothly to the new target without a sudden jump.

---

## 6. Common Integration Problems

| Symptom | Cause | Fix |
|---|---|---|
| Car bounces / oscillates at rest | Kp too high or Kd too low | Lower Kp; raise Kd |
| Car drifts slowly to wrong ride height | Fixed timestep not used — delta_time varies | Use fixed physics timestep only |
| Sudden jolt when mode changes | Resetting actuator_position on mode change | Never reset; let PD drive it |
| Downforce spikes or drops one tick late | AeroState running before SuspensionState | Fix tick order — step 6 before step 7 |
| Derivative spike after kerb saturation | `prev_error` not reset on saturation recovery | The anti-windup block above handles this |
| `prev_error` not stored per corner | Single shared variable for all corners | Must maintain 4 independent `prev_error` values |

---

## 7. Implementation Notes

### Tick Rate

Run the suspension control loop at the physics tick rate — minimum 60 Hz, ideally 100 Hz. At 60 Hz each tick is 16.7 ms, within the historical actuator response window of the FW14B system. Use a **fixed timestep** for `delta_time` — a variable timestep causes the derivative term to produce inconsistent error rates and the actuator will drift.

### No Integral Term

PD only — no I term. Avoids actuator windup in sustained cornering or braking loads. The derivative term handles oscillation damping. This matches real active suspension ECU practice.

### Anti-Windup Clamping

After `actuator_position` is clamped to `TRAVEL_LIMIT`, reset `prev_error[corner]` to the current error. Without this, the derivative term spikes when saturation ends because the accumulated error drop looks like a sudden change. Four independent `prev_error` values — one per corner.

### Separation of Concerns

- `SuspensionState` owns Phase 1 (target computation) and Phase 2 (PD loop) — outputs `ride_height`
- `AeroState` reads `ride_height`, computes `ground_effect_coeff` and `downforce_per_wheel`
- `WeightTransferState` reads `aero_load_per_wheel` from `AeroState` — aggregates all loads
- `TireState` reads `load_per_wheel` from `WeightTransferState` — computes grip forces
- Active suspension never writes into `WeightTransferState` or `TireState` directly

### What to Code — Checklist

| Component | What to implement |
|---|---|
| 4× `SuspensionState` instances | Struct per corner, initialized at spawn (Section 5) |
| Mode config table | Kp, Kd, v_max, ANTI_PITCH_GAIN, ANTI_ROLL_GAIN, BUMP_ABSORPTION_GAIN, MAX_SPEED_DROP per mode |
| Phase 1 — target builder | Speed-adaptive base → pitch correction → roll correction → bump correction |
| Phase 2 — PD loop | error, error_rate, clamp, integrate, clamp, saturation, anti-windup, ride_height output |
| GE coefficient interpolator | Linear interpolation over the 7-anchor table in [11-active-suspension.md](../design/11-active-suspension.md) §6 |
| AeroState update | Average axle heights → lookup coeff → compute downforce → split per wheel |
| Tick order | SuspensionState before AeroState, every frame ([11-active-suspension.md](../design/11-active-suspension.md) §9) |

### Simulation Mode Toggle

A boolean `active_suspension_enabled` in `DriverAidConfig` disables the control loop and freezes `actuator_position = 0.0`. All other fields remain live — ride height is still reported but uncontrolled. This produces the passive behavior described in [11-active-suspension.md](../design/11-active-suspension.md) — Section 7.
