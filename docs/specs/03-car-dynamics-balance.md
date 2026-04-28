# 03 — Car Dynamics & Balance: Specifications

> Design intent: [03-car-dynamics-balance.md](../design/03-car-dynamics-balance.md)
> Implementation: [03-car-dynamics-balance-technical.md](../technical/docs/03-car-dynamics-balance-technical.md)

Single source of truth for all car dynamics and balance parameter values. No formulas, no prose.

---

## 1. Chassis Geometry Constants

Derived from vehicle baseline (see `00-parameter-registry.md` §4 for source values).

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| h_CG — Center of Gravity Height | 0.280 | m | Parameter Registry §4 | Fixed | Vertical distance from ground plane to car mass center |
| L — Wheelbase | 3.150 | m | Parameter Registry §4 | Fixed | Distance between front and rear axle centerlines |
| tw_front — Track Width Front | 1.650 | m | Parameter Registry §4 | Fixed | Distance between front tire centerlines |
| tw_rear — Track Width Rear | 1.550 | m | Parameter Registry §4 | Fixed | Distance between rear tire centerlines |
| WD_front — Weight Distribution Front | 0.428 | dimensionless | Parameter Registry §4 | Fixed | Fraction of total car mass over front axle |
| WD_rear — Weight Distribution Rear | 0.572 | dimensionless | Parameter Registry §4 | Fixed | Fraction of total car mass over rear axle |

---

## 2. Weight Transfer Constants

Derived values for direct use in weight transfer formulas. Computed at full fuel load baseline (689 kg). All values scale linearly with current car mass as fuel burns.

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| WT_COEFF_LONG — Longitudinal Weight Transfer Coefficient (h_CG / L) | 0.0889 | dimensionless | Derived: 0.280 / 3.150 | Fixed | Multiplied by total longitudinal force to yield ΔFz_long |
| WT_GRAD_LONG — Longitudinal Weight Transfer Gradient (m × g × h_CG / L) | 601.5 | N/g | Derived: 689 × 9.81 × 0.0889 | At full fuel load | N of weight transfer per 1 g longitudinal acceleration |
| WT_GRAD_LAT_FRONT — Lateral Weight Transfer Gradient, Front Axle (m × g × h_CG / tw_front) | 1,147 | N/g | Derived: 689 × 9.81 × 0.280 / 1.650 | At full fuel load | N of lateral weight transfer per 1 g lateral acceleration, front axle |
| WT_GRAD_LAT_REAR — Lateral Weight Transfer Gradient, Rear Axle (m × g × h_CG / tw_rear) | 1,221 | N/g | Derived: 689 × 9.81 × 0.280 / 1.550 | At full fuel load | N of lateral weight transfer per 1 g lateral acceleration, rear axle |
| N_front_static — Front Corner Static Load (per corner) | 1,447 | N | Derived: 689 × 9.81 × 0.428 / 2 | At full fuel load | Matches F_z_ref_front in Tire Physics Specs §5 |
| N_rear_static — Rear Corner Static Load (per corner) | 1,934 | N | Derived: 689 × 9.81 × 0.572 / 2 | At full fuel load | Matches F_z_ref_rear in Tire Physics Specs §5 |

> **Fuel burn correction:** all gradient values scale proportionally with current car mass. At dry weight (639 kg), WT_GRAD_LONG = 558 N/g. Recompute static corner loads on each fuel delta event using the formula in Technical Doc Phase 3.

---

## 3. Anti-Roll Bar Dial Mapping

Dial positions map to internal spring stiffness values. Dial 6 is the baseline default (see Parameter Registry §4). Linear interpolation between anchors is used to produce intermediate values if a continuous dial is implemented.

### 3.1 Front Anti-Roll Bar

| Dial | ARB_FRONT — Front Anti-Roll Bar Stiffness | Unit | Character |
|---|---|---|---|
| 1  | 8   | N/mm | Very soft — maximum body roll, maximum inside-tire contact |
| 2  | 13  | N/mm | Soft |
| 3  | 20  | N/mm | Soft–moderate |
| 4  | 28  | N/mm | Moderate |
| 5  | 37  | N/mm | Moderate–firm |
| 6  | 45  | N/mm | **Default** — balanced lateral transfer, neutral handling |
| 7  | 54  | N/mm | Firm |
| 8  | 63  | N/mm | Firm — increased understeer tendency |
| 9  | 72  | N/mm | Stiff |
| 10 | 82  | N/mm | Stiff — significant front load spike in fast corners |
| 11 | 92  | N/mm | Very stiff |
| 12 | 103 | N/mm | Maximum — pronounced understeer in medium/high-speed corners |

### 3.2 Rear Anti-Roll Bar

| Dial | ARB_REAR — Rear Anti-Roll Bar Stiffness | Unit | Character |
|---|---|---|---|
| 1  | 7   | N/mm | Very soft — rear body roll permitted, snap oversteer risk reduced |
| 2  | 11  | N/mm | Soft |
| 3  | 17  | N/mm | Soft–moderate |
| 4  | 24  | N/mm | Moderate |
| 5  | 32  | N/mm | Moderate–firm |
| 6  | 40  | N/mm | **Default** — balanced |
| 7  | 48  | N/mm | Firm |
| 8  | 57  | N/mm | Firm — increased rear lateral transfer, oversteer tendency |
| 9  | 65  | N/mm | Stiff |
| 10 | 74  | N/mm | Stiff — rear snaps more readily on corner exit |
| 11 | 83  | N/mm | Very stiff |
| 12 | 92  | N/mm | Maximum — aggressive rotation, narrow snap recovery window |

> **Roll stiffness fractions at defaults (Dial 6 / 6, Spring 110/120 N/mm):**
> - Total front roll stiffness = 110 + 45 = 155 N/mm
> - Total rear roll stiffness = 120 + 40 = 160 N/mm
> - φ_front — Front Roll Stiffness Fraction = 155 / 315 = **0.492**
> - φ_rear — Rear Roll Stiffness Fraction = 160 / 315 = **0.508**
> Nearly equal at defaults — lateral weight transfer is almost evenly split front/rear.

---

## 4. Active Suspension Rejection Ratios

R_pitch — Pitch Rejection Ratio and R_roll — Roll Rejection Ratio: dimensionless 0.0–1.0. Fraction of passive pitch or roll that the active suspension eliminates. Applied in Technical Doc Phase 6.

| Mode | R_pitch — Pitch Rejection Ratio | R_roll — Roll Rejection Ratio | Unit | Notes |
|---|---|---|---|---|
| PERFORMANCE | 0.90 | 0.95 | dimensionless | Maximum suppression — flat under braking, near-zero body roll in corners |
| SPORT | 0.75 | 0.82 | dimensionless | Default race mode — controlled motion retained for driver feedback |
| COMFORT | 0.60 | 0.68 | dimensionless | Highest compliance — more pitch and roll, better kerb absorption |
| OFF (passive) | 0.00 | 0.00 | dimensionless | Active system disabled — full passive spring/damper motion |

---

## 5. Body Motion Reference Values

Passive motion gradients — the body displacement per g-load before active suspension rejection is applied.

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| PITCH_GRADIENT — Passive Pitch Displacement Gradient | 15.0 | mm/g | Sim CLAUDE.md §Baseline Constants | 10.0–22.0 | Front suspension compression under 1 g braking, passive spring/damper only |
| ROLL_GRADIENT — Passive Roll Displacement Gradient | 14.0 | mm/g | Sim CLAUDE.md §Baseline Constants | 9.0–20.0 | One-side suspension compression under 1 g lateral, passive spring/damper only |
| ACTUATOR_TRAVEL_LIMIT — Maximum Active Suspension Stroke | 80 | mm | Sim CLAUDE.md §Baseline Constants | Fixed | Stroke beyond this: active system saturates, passive behavior resumes |

---

## 6. Snap Oversteer Detection

Thresholds for the STABLE / SNAPPING / RECOVERING state machine defined in Technical Doc Phase 5.

### 6.1 Trigger Thresholds

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| SNAP_OS_THRESHOLD — Oversteer Angle Trigger | 10.0 | degrees | Sim calibration | 7.0–15.0 | `oversteer_angle` must exceed this to begin snap evaluation |
| SNAP_RATE_THRESHOLD — Oversteer Rate Trigger | 35.0 | degrees/s | Sim calibration | 20.0–60.0 | Rate of `oversteer_angle` growth — filters gradual oversteer from sudden snap |

> **Trigger logic:** both conditions must be true simultaneously (AND gate). `SNAP_OS_THRESHOLD` ensures the car is actually oversteering; `SNAP_RATE_THRESHOLD` ensures the breakaway is sudden, not gradual.

### 6.2 Recovery Windows

`SNAP_RECOVERY_WINDOW` — seconds available for the driver to initiate counter-steer before the snap escalates into a spin.

| Mode | SNAP_RECOVERY_WINDOW — Recovery Window | Unit | Notes |
|---|---|---|---|
| Arcade | 0.60 | s | Wider window — accessible for broad audience |
| Intermediate | 0.45 | s | Moderate challenge |
| Simulation | 0.35 | s | Tight, realistic window — primary skill challenge of the car |

### 6.3 State Transition Thresholds

| Parameter | Value | Unit | Source | Notes |
|---|---|---|---|---|
| COUNTERSTEER_MIN — Minimum Counter-Steer Input | 0.15 | dimensionless | Design spec | Steering input in opposite direction to oversteer; below this threshold = no recovery credit |
| SNAP_RECOVERY_ANGLE_THRESHOLD — SNAPPING→RECOVERING Angle | 18.0 | degrees | Sim calibration | `oversteer_angle` must be below this when counter-steer is applied — prevents recovery credit at extreme angles |
| SNAP_STABLE_ANGLE_THRESHOLD — RECOVERING→STABLE Angle | 4.0 | degrees | Sim calibration | `oversteer_angle` below which the car is considered returned to neutral balance |

---

## 7. Balance State Feedback Scale

Maps oversteer/understeer angle to the [0.0–1.0] feedback magnitude consumed by `FeedbackState`.

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| UNDERSTEER_FULL_SCALE_DEG — Understeer Magnitude 1.0 Angle | 12.0 | degrees | Sim calibration | 8.0–18.0 | `understeer_magnitude = 1.0` at this front slip excess — maps to maximum steering lightness and scrub audio |
| OVERSTEER_FULL_SCALE_DEG — Oversteer Magnitude 1.0 Angle | 15.0 | degrees | Sim calibration | 10.0–20.0 | `oversteer_magnitude = 1.0` at this rear slip excess — maps to maximum steering load and rotation haptic |

> **Snap override:** when `snap_state == SNAPPING`, `oversteer_magnitude` is clamped to 1.0 regardless of angle — the physical alarm peak is held until recovery begins.
