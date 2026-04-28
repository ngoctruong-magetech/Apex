# 01 — Tire Physics: Technical Specification

> Design intent: [01-tire-physics.md](../../design/01-tire-physics.md)
> Parameter values: [01-tire-physics.md](../../specs/01-tire-physics.md)
> Validation: [03-tire-physics-simulation.md](../../sim/03-tire-physics-simulation.md)

Implementation-ready formulas, pseudocode, tick structure, and integration notes. No parameter values (see Specs), no feel descriptions (see Design).

---

## Overview

The tire model runs once per physics tick (minimum 60 Hz) for each of the four wheel corners independently. Each corner reads from shared vehicle state structures and writes computed forces and accumulated state back to `TireState`.

### Data Flow

```
// INPUTS — read each tick before tire phases run:

PlayerInput.throttle_input       // Throttle position — dimensionless 0.0–1.0
PlayerInput.brake_input          // Brake pressure — dimensionless 0.0–1.0
PlayerInput.steering_angle       // Normalized steering — dimensionless −1.0 to +1.0

CarDynamicsState.speed_kmh       // Vehicle Speed — km/h, longitudinal
CarDynamicsState.wheel_speed[corner]  // Wheel Angular Velocity — rad/s, per corner

WeightTransferState.load[corner] // Current Normal Load — N, per corner (static + aero + transfer)

TrackZoneState.surface_grip      // Surface Grip Factor — dimensionless 0.0–1.0
WeatherState.aquaplane_factor    // Aquaplane Override — dimensionless 0.0–1.0

DriverAidConfig.compound         // Compound enum — Soft / Medium / Hard / Inter / Wet

// OUTPUTS — written to TireState per corner each tick:

TireState.long_force[corner]     // Applied Longitudinal Force — N, forwarded to DynamicsResolver
TireState.lat_force[corner]      // Applied Lateral Force — N, forwarded to DynamicsResolver
TireState.SR[corner]             // Slip Ratio — dimensionless
TireState.alpha[corner]          // Slip Angle — degrees
TireState.wear_level[corner]     // Cumulative Wear Level — dimensionless 0.0–1.0+
TireState.wear_state[corner]     // Wear State — enum {FRESH, USED, WORN, CLIFF}
TireState.grip_coefficient[corner]  // Assembled Grip Coefficient — dimensionless (observable)
```

---

## Friction Coefficient Pipeline

The tire model produces a single load-adjusted friction coefficient μ (mu) per corner each tick. This μ is applied to the slip-curve-derived raw forces to yield the final contact patch forces forwarded to `DynamicsResolver`.

```
// μ assembly path (one tick, one corner):

COMPOUND_BASE_GRIP[compound]           // §2 — base μ for the compound (0.60–1.00)
  × wear_factor                        // Phase 7 previous tick — reduces μ as rubber ablates
  × pressure_factor                    // Phase 8 previous tick — reduces μ at sub/super-optimal pressure
  × effective_surface_grip             // Phase 4 — surface_grip after CHANNEL_FACTOR[compound] correction (§2A)
  × (1.0 − aquaplane_factor)           // WeatherState — hydroplane override
= grip_coefficient                     // Phase 4 output — assembled μ before load correction

grip_coefficient × (F_z_ref / F_z)^e_load
= mu_adjusted                          // Phase 5 output — final friction coefficient μ
// mu_adjusted — Load-Adjusted Friction Coefficient — dimensionless
//               This is the μ value actually applied to tire forces in Phase 6.
//               All force outputs scale linearly with mu_adjusted.
```

`COMPOUND_BASE_GRIP` is the peak tire-road friction coefficient on clean dry asphalt (see Specs §2). The assembled `mu_adjusted` is the physically meaningful μ at the contact patch — the ratio of maximum tangential force to normal force — after all in-lap conditions are applied.

---

## Phase Execution Order (Per Tick, Per Corner)

| Phase | Name | Reads | Writes to TireState |
|---|---|---|---|
| 1 | Slip Computation | wheel_speed, v_fwd, v_lat, steer_angle | SR, alpha, alpha_rad |
| 2 | Grip Curve Evaluation | SR, alpha | f_long, f_lat |
| 3 | Combined Slip (Friction Circle) | f_long, f_lat, load, COMPOUND_BASE_GRIP | raw_long, raw_lat |
| 4 | Grip Coefficient Assembly | wear_level, tire_pressure, surface_grip, aquaplane | grip_coefficient |
| 5 | Load Sensitivity | load, F_z_ref, grip_coefficient | mu_adjusted |
| 6 | Force Output | raw_long, raw_lat, mu_adjusted | long_force, lat_force |
| 7 | Wear Accumulation | SR, alpha_rad, load, compound, delta_time | wear_level, wear_state |

Phase 4 reads from state written by the previous tick. This one-tick lag is intentional and acceptable at 60 Hz.

---

## Phase 1 — Slip Computation

```
// INPUTS:
omega      // ω — Wheel Angular Velocity — rad/s, from CarDynamicsState.wheel_speed[corner]
r          // Wheel Radius — m, from Specs §1 (0.330 m front, 0.335 m rear)
v_fwd      // Forward Velocity at Contact Patch — m/s, longitudinal component of wheel motion
v_lat      // Lateral Velocity at Contact Patch — m/s, sideways component of wheel motion
delta      // δ — Wheel Steer Angle — rad, relative to vehicle heading (non-steered = 0.0)

// Guard — skip computation at near-zero speed to avoid numerical instability:
if v_fwd < 0.1:
    SR = 0.0
    alpha = 0.0
    alpha_rad = 0.0
    return  // exit Phase 1 — all forces will be near-zero anyway

// Longitudinal Slip Ratio:
SR = (omega × r − v_fwd) / max(omega × r, v_fwd)
// SR         — Slip Ratio — dimensionless
//              0.0 = free rolling, +1.0 = full wheelspin, −1.0 = full lockup
//              Numerator: tire surface speed minus vehicle speed
//              Denominator: max() prevents division by zero and keeps sign consistent

// Lateral Slip Angle:
alpha = degrees(arctan(v_lat / v_fwd)) − degrees(delta)
// alpha      — Slip Angle — degrees, angle between tire heading and actual travel direction
//              Positive = inward relative to travel direction → lateral force generated

alpha_rad = alpha × PI / 180.0
// alpha_rad  — Slip Angle in Radians — rad, used in Phases 7–8 for wear and heat formulas
```

---

## Phase 2 — Grip Curve Evaluation

Linear interpolation over anchor tables. Anchor values are in Specs §3 (f_long) and §4 (f_lat).

```
// Use absolute value — curves are symmetric for both axes:
f_long = interpolate(F_LONG_TABLE, abs(SR))
// f_long     — Longitudinal Grip Factor — dimensionless 0.0–1.0
//              Peak at SR = 0.12; symmetry means lockup and wheelspin produce same grip magnitude

f_lat  = interpolate(F_LAT_TABLE,  abs(alpha))
// f_lat      — Lateral Grip Factor — dimensionless 0.0–1.0
//              Peak at alpha = 8°; symmetric for left and right cornering

// Linear interpolation function (used for both tables):
function interpolate(table, x):
    // table  — Anchor table [(x0,y0), (x1,y1), …] sorted ascending by x, from Specs
    // x      — Query value — same unit as table x-axis (SR dimensionless, alpha in degrees)

    x = clamp(x, table[0].x, table[last].x)
    // Clamp to table bounds — beyond peak is already captured in the table shape

    find i such that table[i].x <= x < table[i+1].x
    t = (x − table[i].x) / (table[i+1].x − table[i].x)
    // t      — Segment Interpolation Parameter — dimensionless 0.0–1.0

    return table[i].y + t × (table[i+1].y − table[i].y)
```

---

## Phase 3 — Combined Slip (Friction Circle)

```
// Peak available force defines the friction circle radius per tire:
peak_force = load × COMPOUND_BASE_GRIP[compound]
// peak_force          — Peak Friction Force — N, maximum force in any single axis
// load                — Current Normal Load — N, from WeightTransferState.load[corner]
// COMPOUND_BASE_GRIP  — Base Grip Coefficient — dimensionless, from Specs §2

// Raw forces from grip curves (before friction limit is applied):
raw_long = load × COMPOUND_BASE_GRIP[compound] × f_long
// raw_long — Raw Longitudinal Force Demand — N

raw_lat  = load × COMPOUND_BASE_GRIP[compound] × f_lat
// raw_lat  — Raw Lateral Force Demand — N

// Vector magnitude of combined force demand:
combined_mag = sqrt(raw_long² + raw_lat²)
// combined_mag — Combined Force Magnitude — N, Euclidean length of [raw_long, raw_lat] vector

// Friction circle clamping — proportional scaling if demand exceeds radius:
if combined_mag > peak_force:
    scale    = peak_force / combined_mag
    // scale — Friction Circle Scale Factor — dimensionless < 1.0 when limit is exceeded
    raw_long = raw_long × scale
    raw_lat  = raw_lat  × scale
// If combined_mag <= peak_force: no clamping applied (scale = 1.0 implicitly)

// Intuition: at 45° (equal long/lat demand), scale = 1/sqrt(2) = 0.707 — 30% reduction in each axis
```

---

## Phase 4 — Grip Coefficient Assembly

Combines all non-slip modifiers into a single scalar applied to both force axes.

```
// Wear factor (from TireState — computed in Phase 7 of the previous tick):
wear_factor = 1.0 − (wear_level × WEAR_GRIP_LOSS)
// wear_factor     — Wear Grip Factor — dimensionless 0.0–1.0
// wear_level      — Cumulative Wear Level — dimensionless, from TireState.wear_level[corner]
// WEAR_GRIP_LOSS  — Wear-to-Grip Loss Constant — from Specs §6.1

// Surface grip (read from environment each tick):
raw_surface_grip = TrackZoneState.surface_grip
// raw_surface_grip — Raw Surface Grip Factor — dimensionless 0.0–1.0
//                    Accounts for rubber laid down, marbles, wet conditions — before channeling

// Water channeling correction (Inter and Wet compounds only):
effective_grip = raw_surface_grip + CHANNEL_FACTOR[compound] × (1.0 − raw_surface_grip)
// CHANNEL_FACTOR   — Water Channeling Factor — dimensionless 0.0–1.0, from Specs §2A
//                    Slick compounds: 0.00 (no change); Inter: 0.70; Wet: 0.88
// effective_grip   — Channeling-Adjusted Surface Grip — dimensionless 0.0–1.0
//                    For slick compounds: equal to raw_surface_grip
//                    For wet compounds: partially cancels the wet surface penalty

// Aquaplane (read from weather state):
aquaplane_loss = WeatherState.aquaplane_factor
// aquaplane_loss  — Aquaplane Grip Override — dimensionless 0.0–1.0
//                   0.0 = no aquaplane, 1.0 = full hydroplane (total grip loss)

// Assembled grip coefficient:
grip_coefficient =
    COMPOUND_BASE_GRIP[compound]
    × wear_factor
    × effective_grip
    × (1.0 − aquaplane_loss)
// grip_coefficient — Assembled Grip Coefficient — dimensionless
//                    Product of all modifier factors; written to TireState for observable display
```

---

## Phase 5 — Load Sensitivity

Adjusts grip for the diminishing-returns relationship between normal load and available grip. Runs after Phase 4 — modifies the assembled grip_coefficient.

```
mu_ref   = grip_coefficient
// mu_ref   — Reference Grip Coefficient — dimensionless, from Phase 4

F_z      = max(load, 10.0)
// F_z      — Current Normal Load — N, clamped to minimum 10 N (prevents division by zero on unloaded inner wheel)
// load     — Normal Load — N, from WeightTransferState.load[corner]

F_z_ref  = 1933.0   // rear corners; 1447.0 for front corners
// F_z_ref  — Reference Normal Load — N, from Specs §5
// Use F_z_ref appropriate to the corner's axle position (front vs rear)

e_load   = 0.15
// e_load   — Load Sensitivity Exponent — dimensionless, from Specs §5

mu_adjusted = mu_ref × (F_z_ref / F_z) ^ e_load
// mu_adjusted — Load-Adjusted Grip Coefficient — dimensionless
//               < mu_ref when load > F_z_ref (diminishing returns at high aero load)
//               > mu_ref when load < F_z_ref (lightly loaded inner wheel has higher μ but low absolute force)
```

---

## Phase 6 — Force Output

Applies the load-adjusted grip coefficient to the clamped raw forces from Phase 3.

```
long_force = raw_long × mu_adjusted
// long_force — Applied Longitudinal Force — N, written to TireState, forwarded to DynamicsResolver
//              > 0 = driving force (forward direction)
//              < 0 = braking force (rearward direction)

lat_force  = raw_lat  × mu_adjusted
// lat_force  — Applied Lateral Force — N, written to TireState, forwarded to DynamicsResolver
//              Sign convention matches CarDynamicsState lateral axis (+ rightward on all corners)
```

---

## Phase 7 — Wear Accumulation

```
// INPUTS (from Phase 1 this tick):
SR           // Slip Ratio — dimensionless
alpha_rad    // Slip Angle in Radians — rad

// Slip magnitude — largest slip axis drives abrasive wear:
slip_magnitude = max(abs(SR), abs(alpha_rad))
// slip_magnitude — Combined Slip Magnitude — dimensionless
//                  Larger of longitudinal or lateral slip; α in radians is comparable in scale to SR

// Normalized load:
load_norm = F_z / F_z_ref
// load_norm  — Normalized Load Factor — dimensionless
//              1.0 at reference load, > 1.0 under aero load or weight transfer

// Wet compound mismatch multiplier (Inter/Wet only; 1.0 for all slick compounds):
mismatch_mult = 1.0
if compound == Inter and raw_surface_grip > 0.80:
    mismatch_mult = MISMATCH_WEAR_MULT[Inter]   // from Specs §6.3 — 6.0×
if compound == Wet   and raw_surface_grip > 0.60:
    mismatch_mult = MISMATCH_WEAR_MULT[Wet]     // from Specs §6.3 — 18.0×
// raw_surface_grip is read from TrackZoneState (same value as Phase 4 input, before channeling)
// MISMATCH_WEAR_MULT — Mismatch Wear Multiplier — dimensionless, from Specs §6.3

// Wear increment per tick:
wear_delta =
    BASE_WEAR_RATE[compound]                  // from Specs §6.2 (rear value; ÷ 1.3 for front)
    × mismatch_mult                           // 1.0 for slicks; elevated for wet compounds on dry
    × (1.0 + slip_magnitude × SLIP_WEAR_MULT  // SLIP_WEAR_MULT — from Specs §6.1
           + load_norm      × LOAD_WEAR_MULT) // LOAD_WEAR_MULT — from Specs §6.1
    × delta_time
// wear_delta  — Wear Increment This Tick — dimensionless wear units
// delta_time  — Physics Timestep — s (e.g., 1/60 = 0.01667 s at 60 Hz)

// Accumulate wear level:
wear_level += wear_delta
// wear_level — Cumulative Wear Level — dimensionless, 0.0 (fresh) → 1.0+ (destroyed)

// Wear grip factor (used in Phase 4 next tick):
wear_factor = clamp(1.0 − (wear_level × WEAR_GRIP_LOSS), 0.0, 1.0)
// wear_factor — Wear Grip Factor — dimensionless floored at 0 (fully destroyed tire still has 0 grip, not negative)

// Wear state classification (written to TireState, read by FeedbackState for pit warning):
if   wear_factor >= 0.95: wear_state = FRESH
elif wear_factor >= 0.85: wear_state = USED
elif wear_factor >= 0.70: wear_state = WORN
else:                     wear_state = CLIFF
// wear_state — Tire Wear State — enum {FRESH, USED, WORN, CLIFF}, from Specs §6.3
```

---

## Initialization

```
// On car spawn or session start — execute per corner [FL, FR, RL, RR]:

TireState.wear_level[corner]       = 0.0
TireState.wear_factor[corner]      = 1.0
TireState.wear_state[corner]       = FRESH

TireState.compound[corner]         = DriverAidConfig.compound
// Use Setup value — all four corners start on the same compound

TireState.long_force[corner]       = 0.0
TireState.lat_force[corner]        = 0.0
TireState.SR[corner]               = 0.0
TireState.alpha[corner]            = 0.0
TireState.slip_magnitude[corner]   = 0.0
TireState.grip_coefficient[corner] = COMPOUND_BASE_GRIP[DriverAidConfig.compound]
```

**On pitstop / compound change:**
```
// Reset wear — new tires are fresh:
TireState.wear_level[corner]    = 0.0
TireState.wear_factor[corner]   = 1.0
TireState.wear_state[corner]    = FRESH
TireState.compound[corner]      = DriverAidConfig.compound   // may be different compound

// Do NOT reset force, SR, alpha — they recalculate naturally in Phase 1 next tick
```

---

## Common Integration Problems

| Symptom | Cause | Fix |
|---|---|---|
| NaN forces at launch from rest | `v_fwd ≈ 0` causes division by zero in SR or `arctan(v_lat/v_fwd)` | Phase 1 guard: skip if `v_fwd < 0.1` — set SR=0, alpha=0 |
| Grip collapses immediately on corner entry | `max()` guard missing in SR denominator | `SR = (ω×r − v) / max(ω×r, v)` — never allow denominator ≤ 0 |
| Tire never accumulates wear | `delta_time` passed in milliseconds instead of seconds | Verify `delta_time = 1.0 / tick_rate` in seconds; at 60 Hz = 0.01667 |
| Compound change on pitstop has no effect | Wear and pressure not reset on compound change event | Reset `wear_level`, `wear_factor`, `tire_pressure` in the pitstop handler |
| Pressure jumps to 220 kPa after one tick | `delta_time` is 1.0 (frame count) not 1/60 (seconds) | Same as wear — verify `delta_time` unit is seconds |
| Inner wheel gives enormous μ values | `F_z ≈ 0` in load sensitivity exponent: `(F_z_ref / 0)^0.15` → infinity | Clamp `F_z = max(load, 10.0)` before Phase 5 |
| Friction circle never clamps | Raw forces computed without compound base: `load × f_long` misses `COMPOUND_BASE_GRIP` | Ensure `raw_long = load × COMPOUND_BASE_GRIP × f_long` — all three factors required |
| Cliff state never triggers in handling | `wear_level` accumulating correctly but `WEAR_GRIP_LOSS = 0.43` not applied to grip | Check that Phase 4 reads `wear_factor` not `wear_level` directly |
| Wear state emits FRESH during late stint | `wear_state` enum not updated after `wear_level` changes | Phase 7 must run classification block every tick — not just on state transition |

---

## Implementation Checklist

| Component | What to implement |
|---|---|
| 4× TireState instances | One struct per corner — initialized at spawn and reset on pitstop |
| Compound config table | `COMPOUND_BASE_GRIP`, `BASE_WEAR_RATE_rear` per compound; front rate = rear ÷ 1.3 |
| F_LONG_TABLE, F_LAT_TABLE | 7-anchor arrays loaded from Specs §3 and §4 |
| Linear interpolator | Shared function — takes sorted anchor table and query value; clamp input to bounds |
| Phase 1 — Slip Computation | SR and alpha formulas; near-zero speed guard; alpha_rad conversion |
| Phase 2 — Grip Curve Evaluation | Call interpolator on both tables using `abs(SR)` and `abs(alpha)` |
| Phase 3 — Friction Circle | raw_long, raw_lat, combined_mag, scale, clamped output |
| Phase 4 — Grip Assembly | Three multipliers in sequence; read `wear_factor` from previous tick |
| Phase 5 — Load Sensitivity | `mu_adjusted = grip_coefficient × (F_z_ref / max(F_z, 10))^0.15` |
| Phase 6 — Force Output | Multiply raw forces by mu_adjusted; write to TireState; forward to DynamicsResolver |
| Phase 7 — Wear Accumulation | `slip_magnitude`, `load_norm`, `wear_delta`, `wear_level` increment, `wear_factor`, state enum |
| Pitstop handler | Trigger on compound-change event: reset wear fields |
| Tick order enforcement | WeightTransferState must update before TireState each physics frame |
