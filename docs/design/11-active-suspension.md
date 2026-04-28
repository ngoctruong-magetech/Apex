# 11 — Active Suspension System

## Overview

The active suspension system is the defining mechanical feature of the Formula Hitech Model 2 / Williams FW14-era car. Unlike passive spring-damper systems, active suspension uses hydraulic actuators at each wheel corner — controlled by a dedicated ECU reading body motion sensors — to maintain a commanded ride height regardless of cornering, braking, acceleration, or road surface inputs.

The result is a car that feels fundamentally different from modern F1: planted, stable, and predictable in every phase of a corner, with body movement that is controlled and intentional rather than reactive.

**Feel targets:**
- Nose stays flat under hard braking — no dive sensation until actuator saturation
- No visible body lean in corners at any speed
- Kerb strikes absorbed before they transfer to the chassis
- Downforce stays consistent lap-to-lap — aero does not oscillate with ride height variance

This document covers system design, architecture, control modes, and behavioral model. Implementation formulas and pseudocode are in [12-active-suspension-technical.md](../technical/12-active-suspension-technical.md).

---

## 1. Real-World Reference: Williams FW14B

The Williams FW14B (1992) ran a fully active suspension system, developed in-house from research shared with Lotus. Key technical characteristics:

| Aspect | Detail |
|---|---|
| Actuator type | Hydraulic — pressurized oil, double-acting |
| Corners | 4 independent actuators (FL, FR, RL, RR) |
| Control system | Dedicated ECU — separate from engine management |
| Sensor inputs | Ride height per corner, body accelerometers, speed, steering angle |
| Response frequency | ~100 Hz (10 ms per control loop) |
| Peak actuator force | ~12,000 N per corner |
| Banned | End of 1993 — deemed to eliminate driver skill in controlling car balance |

The system was so effective that the FW14B was considered near-undrivable by passive-suspension standards — the car simply refused to move. Ayrton Senna reported the car felt "unsettling" because it was too stable. That stability is the feel target.

---

## 2. System Architecture

The active suspension reads sensor inputs from the rest of the simulation, computes a corrected ride height target for each wheel corner, and drives hydraulic actuators to reach that target every physics tick.

```
Sensors (per corner + body)
    → ECU Control Loop (~100 Hz)
        → Actuator Command
            → Hydraulic Actuator Extension
                → ride_height[corner]
                    ├── AeroState.ground_effect_coeff
                    └── SuspensionState.ride_height
```

### Sensor Inputs

| Sensor | Used For |
|---|---|
| `ride_height[4]` | Per-corner height feedback — primary control input |
| `body_pitch_rate` | Anti-pitch correction (braking / acceleration) |
| `body_roll_rate` | Anti-roll correction (cornering) |
| `car_speed` | Speed-adaptive ride height targeting |
| `steering_angle` | Predictive anti-roll — pre-commands before load builds |
| `road_bump_input[4]` | Bump detection and pre-emptive actuator command |

### Actuator Properties

| Property | PERFORMANCE | SPORT | COMFORT |
|---|---|---|---|
| Max velocity | 0.15 m/s | 0.10 m/s | 0.07 m/s |
| Travel limit | ±0.08 m | ±0.08 m | ±0.08 m |
| Response latency | 1 physics tick (~10 ms) | 1 tick | 1 tick |
| Max stall force | 12,000 N | 12,000 N | 12,000 N |

---

## 3. Control Modes

Three operating modes set the ride height target and actuator response aggressiveness. Configured in the garage — not adjustable mid-race in arcade mode.

| Mode | Front Target | Rear Target | Kp | Kd | Character |
|---|---|---|---|---|---|
| PERFORMANCE | 0.040 m | 0.045 m | 8.0 | 0.40 | Maximum ground effect, firm, minimal compliance |
| SPORT | 0.050 m | 0.055 m | 5.0 | 0.30 | Balanced — default race setting |
| COMFORT | 0.065 m | 0.070 m | 3.0 | 0.20 | More compliance, reduced aero benefit, rough circuit use |

> Column definitions:
> - **Front/Rear Target** — Ride Height Target — m, nominal actuator target for that axle in this mode
> - **Kp** — Proportional Gain — dimensionless, PD controller term scaling current height error
> - **Kd** — Derivative Gain — dimensionless, PD controller term scaling rate of error change

> PERFORMANCE targets are already within the optimal ground effect window (0.04–0.06 m). COMFORT accepts a ground effect penalty in exchange for bump tolerance.

**Recommended circuit pairings:**

| Circuit Type | Recommended Mode |
|---|---|
| Smooth tarmac, low-speed | PERFORMANCE |
| Mixed — standard race | SPORT |
| Bumpy / street circuit | COMFORT |
| Wet conditions | COMFORT |
| High-speed smooth circuit | PERFORMANCE |

---

## 4. Body Motion Behaviors

The system applies four corrections to the per-corner ride height target every physics tick. Each correction counteracts a specific type of body movement. All four run in sequence during Phase 1 (target computation) before the actuators move.

| Correction | Trigger | Effect |
|---|---|---|
| Anti-pitch | Braking or acceleration | Extends front actuators to resist nose dive; lightly compresses rear |
| Anti-roll (reactive) | Lateral acceleration | Extends outside actuators, compresses inside |
| Anti-roll (predictive) | Steering angle input | Pre-commands anti-roll before lateral load builds |
| Speed-adaptive ride height | Vehicle speed | Lowers target at high speed to improve ground effect |

Implementation formulas for all four corrections are in [12-active-suspension-technical.md](../technical/12-active-suspension-technical.md) — Section 2.

### 4.1 Anti-Pitch (Braking and Acceleration)

Under braking, `body_pitch_rate` rises as the nose dips toward the ground. The system responds by extending the front actuators and lightly compressing the rear — keeping the car level.

With passive suspension, hard braking from high speed causes 60–80 mm of nose dive. The active system reduces this to 5–12 mm in SPORT mode. At 5g the actuators approach saturation — a slight controlled dive is still present and provides the driver a physical braking cue.

| Braking Level | Passive Nose Dive | Active (SPORT) | Active (PERFORMANCE) |
|---|---|---|---|
| 0.5g | ~15 mm | ~2 mm | ~1 mm |
| 1.5g | ~35 mm | ~4 mm | ~2 mm |
| 3.0g | ~60 mm | ~7 mm | ~4 mm |
| 5.0g (300 km/h max) | ~80 mm | ~12 mm | ~8 mm |

### 4.2 Anti-Roll (Cornering)

In a corner, `lateral_accel` rises as the car loads the outside wheels. The system extends the outside actuators and compresses the inside — eliminating the body lean a passive car would exhibit.

Passive suspension produces ~25–40 mm of lateral body roll at 3g lateral loading. Active suspension holds this to ~3–8 mm in SPORT mode.

| Lateral Accel | Passive Roll | Active (SPORT) |
|---|---|---|
| 1.0g | ~12 mm | ~1 mm |
| 2.0g | ~26 mm | ~3 mm |
| 3.0g | ~40 mm | ~6 mm |
| 3.5g (near limit) | ~50 mm | ~10 mm |

### 4.3 Predictive Anti-Roll (Steering Pre-Command)

`steering_angle` is used as a feed-forward input — the system begins commanding anti-roll correction as the driver turns in, before lateral load has fully built. This produces the sharp, instant corner entry response the FW14 was famous for.

Without this feed-forward, the system reacts to roll already happening. With it, the system anticipates the roll and prevents it before it begins.

### 4.4 Speed-Adaptive Ride Height

In SPORT and COMFORT modes, the ride height target automatically lowers at higher speeds to bring the car into a better ground effect window. PERFORMANCE is already at the optimal floor (0.040 m) and does not adapt.

| Mode | 0 km/h Target | 300 km/h Target | Drop | MAX_SPEED_DROP |
|---|---|---|---|---|
| PERFORMANCE | 0.040 m | 0.040 m | None — already optimal | 0.000 m |
| SPORT | 0.050 m | 0.045 m | −5 mm | 0.005 m |
| COMFORT | 0.065 m | 0.055 m | −10 mm | 0.010 m |

> - **MAX_SPEED_DROP** — Maximum Speed-Adaptive Ride Height Reduction — m; amount the target lowers at full speed (300 km/h) to bring car into better ground effect window

---

## 5. Bump Absorption

Road bumps and kerb strikes arrive as `road_bump_input` — a height offset at the wheel contact point sourced from `TrackZoneState.kerb_height[corner]`. The system detects the incoming surface irregularity and pre-extends the actuator to absorb it before the impulse transfers to the chassis.

Bumps below 3 mm are filtered out — micro-irregularities below that threshold do not trigger an actuator response.

The bump pre-command formula is in [12-active-suspension-technical.md](../technical/12-active-suspension-technical.md) — Section 3.

### Absorption by Mode

Each mode uses a `BUMP_ABSORPTION_GAIN` — the fraction of the bump height the actuator absorbs. Lower gain means more bump force passes through to the chassis, but also means the actuator reaches its travel limit less easily.

| Mode | BUMP_ABSORPTION_GAIN | Saturates at bump > | Character |
|---|---|---|---|
| PERFORMANCE | 0.90 | 89 mm | 90% absorbed — very firm |
| SPORT | 0.75 | 107 mm | 75% absorbed — balanced |
| COMFORT | 0.60 | 134 mm | 60% absorbed — more impact through, higher saturation threshold |

COMFORT's lower gain keeps more actuator range in reserve — it absorbs less per bump, but saturates latest.

### Kerb Strike Behavior

| Bump Size | PERF Absorbed | SPORT Absorbed | COMFORT Absorbed | Behavior |
|---|---|---|---|---|
| 40 mm kerb | 36 mm | 30 mm | 24 mm | All modes: brief jolt, car stable |
| 90 mm sausage | 80 mm ★ | 67.5 mm | 54 mm | ★PERF saturates — 10 mm unexpected through |
| 120 mm sausage | 80 mm ★ | 80 mm ★ | 72 mm | PERF + SPORT saturate — 40 mm unabsorbed |

★ = actuator hit travel limit. Remaining bump force transfers directly to the chassis.

---

## 6. Ground Effect Integration

The active suspension's primary aerodynamic function is holding the car in the optimal ground effect window (0.04–0.06 m ride height) at all times. `AeroState` runs immediately after `SuspensionState` every tick and reads `ride_height` per corner to compute the `ground_effect_coeff` — the downforce multiplier from underbody proximity to the ground.

The AeroState update sequence (pseudocode) is in [12-active-suspension-technical.md](../technical/12-active-suspension-technical.md) — Section 4.

### Ground Effect Coefficient Lookup Table

Interpolate linearly between anchors. `ride_height_front` (average of FL + FR ride heights) is the primary lookup key.

| Ride Height (m) | GE Coeff | Notes |
|---|---|---|
| 0.02 | 0.70 | Too low — floor scraping risk |
| 0.04 | 1.00 | Optimal — PERFORMANCE target |
| 0.05 | 0.98 | SPORT target |
| 0.06 | 0.95 | Upper SPORT range |
| 0.07 | 0.85 | COMFORT upper range |
| 0.10 | 0.65 | Significant reduction |
| 0.15+ | 0.40 | Minimal ground effect |

### Passive vs Active Variance

**Without active suspension**: ride height varies 20–40 mm across a lap. `ground_effect_coeff` oscillates 0.70–0.98 — up to ±15% downforce variance corner to corner.

**With active suspension** (SPORT): ride height held within ±4 mm of target → `ground_effect_coeff` stays within 0.95–0.98 → downforce variance < 2% per lap.

**Practical effect**: At 200 km/h, downforce = 4,047 N at coeff 1.00. At coeff 0.70 (ride height drifted to 0.02 m), downforce = 2,833 N — a 30% grip reduction. Active suspension prevents this variance entirely.

### Downstream Propagation

`SuspensionState` does not write to `WeightTransferState` directly. All influence flows through the aero path:

```
SuspensionState.ride_height
    → AeroState.ground_effect_coeff
        → AeroState.downforce_per_wheel
            → WeightTransferState.aero_load_per_wheel
                → WeightTransferState.load_per_wheel
                    → TireState.load
                        → TireState.lateral_force / longitudinal_force
```

---

## 7. Saturation and Failure

### Saturation (Travel Limit Reached)

When the actuator reaches `±TRAVEL_LIMIT` (`is_saturated = true`):
- The actuator becomes a rigid mechanical stop
- The corner behaves like a very stiff passive spring at that instant
- Any additional bump force transfers directly to the chassis

**Common causes:**
- Sausage kerb impact > 80 mm
- Extreme combined loading: hard braking + corner + large bump simultaneously
- Repeated rapid bumps that outpace maximum actuator velocity

**Recovery**: Once `road_bump_input` drops below the travel limit, the control loop resumes and the actuator returns to its target position. Saturation is typically a transient event measured in milliseconds.

### Failure Mode (Active System Disabled)

When active suspension is disabled (simulation mode option):
- All four corners revert to passive spring-damper behavior
- `target_ride_height` is ignored — ride height floats freely
- `actuator_position` is locked at 0.0 (mid-stroke)
- Body pitch and roll return to passive levels

**Driver feel change on disabling:**

| Event | With Active | Without Active |
|---|---|---|
| Hard braking | Flat, composed | Nose dives 60–80 mm |
| High-speed corner | No body roll | 25–40 mm lateral lean |
| Track bump at 200 km/h | Absorbed, no disturbance | Bump deflects car |
| Sausage kerb | Brief jolt, immediate recovery | Significant balance upset |
| High-speed straight | Consistent downforce | Aero varies with ride height oscillations |

The contrast should be immediately dramatic and uncomfortable — the driver should feel the car come alive in an unsettling way.

---

## 8. Data Structure Cross-Reference

### Inputs to SuspensionState (Phase 1 — Target Computation)

| Field | Source | Used For |
|---|---|---|
| `speed_kmh` | `CarDynamicsState` | Speed-adaptive ride height target (Section 4.4) |
| `body_pitch_rate` | `CarDynamicsState` | Anti-pitch correction (Section 4.1) |
| `lateral_accel` | `CarDynamicsState` | Anti-roll correction (Section 4.2) |
| `steering_angle` | Input layer | Predictive anti-roll feed-forward (Section 4.3) |
| `kerb_height[corner]` | `TrackZoneState` | Bump pre-command correction (Section 5) |

### SuspensionState Fields (Per Corner)

| Field | Role |
|---|---|
| `active_mode` | PERFORMANCE / SPORT / COMFORT — sets Kp, Kd, v_max, gains |
| `target_ride_height` | Corrected target after Phase 1 — input to Phase 2 PD loop |
| `actuator_position` | Current hydraulic extension (m) — persistent across ticks |
| `actuator_velocity` | Rate of actuator change this tick (m/s) |
| `travel_limit` | 0.08 m — hard saturation boundary |
| `is_saturated` | True when `abs(actuator_position) >= travel_limit` |
| `road_bump_input` | Current bump height from TrackZoneState (m) |
| `ride_height` | Output — `BASE_RIDE_HEIGHT + actuator_position` (m) |
| `prev_error` | Persistent per-corner — required for derivative term and anti-windup |

### Outputs from SuspensionState

| Field | Destination | Role |
|---|---|---|
| `ride_height` | `AeroState.ride_height_front/rear` | Drives ground effect coefficient |
| `is_saturated` | `CarDynamicsState` | Triggers chassis impulse on large kerb |
| `is_saturated` → `TireState.is_on_ground` | `TireState` | Wheel airborne flag on extreme kerb |

### Data Flow (Full Pipeline)

```
Input layer (steering_angle)  ──────────────────────────────────────────┐
CarDynamicsState (speed_kmh, body_pitch_rate, lateral_accel) ───────────┤
TrackZoneState (kerb_height[4]) ────────────────────────────────────────┤
                                                                         ↓
                                              SuspensionState ×4 (Phase 1 + Phase 2)
                                                         │
                                             ride_height per corner
                                                         ↓
                                                     AeroState
                                              (ground_effect_coeff
                                               → downforce_per_wheel)
                                                         │
                                              aero_load_per_wheel
                                                         ↓
                                             WeightTransferState
                                              (all loads aggregated
                                               → load_per_wheel)
                                                         │
                                                load per wheel
                                                         ↓
                                                  TireState ×4
                                              (lateral + longitudinal
                                                      forces)
                                                         │
                                                         ↓
                                              CarDynamicsState
                                         (new speed, pitch_rate, lat_accel
                                          → fed back to SuspensionState
                                                  next tick)
```

The active suspension does not write directly to `WeightTransferState`. All influence flows through ride height → aero → downforce.

---

## 9. Tick Execution Order

The suspension must run **before** AeroState every tick. AeroState reads `ride_height` to compute `ground_effect_coeff` — a stale value here means one tick of incorrect downforce.

```
1.  Input layer          → filter driver inputs through TC / ABS / aids
2.  PowertrainState      → torque from throttle + RPM
3.  BrakeState           → brake torque per wheel
4.  DifferentialState    → split torque left/right rear
5.  FuelState            → burn fuel, update CoG
6.  SuspensionState ×4   → Phase 1 target + Phase 2 PD loop    ← must be here
7.  AeroState            → read ride_height → downforce        ← must follow step 6
8.  WeightTransferState  → aggregate all loads per wheel
9.  TireState ×4         → slip + force computation
10. CarDynamicsState     → integrate forces → velocity / pitch_rate / lateral_accel
11. Output layer         → camera, audio, FFB, HUD
```

`CarDynamicsState` outputs (`body_pitch_rate`, `lateral_accel`, `speed_kmh`) become the inputs for step 6 on the **next** tick — closing the feedback loop.
