# 02G — Active Suspension Simulation

## Fixed Parameters

| Parameter | Value | Source |
|---|---|---|
| Car mass (50 kg fuel) | 689 kg | Parameter Registry |
| CG height | 0.280 m | Parameter Registry |
| Wheelbase | 3.150 m | Parameter Registry |
| Passive front spring (total front axle) | 40,000 N/m | This document |
| Actuator travel limit | ±0.080 m | SuspensionState |
| Optimal ground effect window | 0.040–0.060 m | AeroState |
| Aero downforce coefficient | 1.311 N·s²/m² | 02E baseline |

---

## Control Mode Parameters

| Mode | RH Front | RH Rear | Kp | Kd | v_max | Pitch R | Roll R | Bump Gain |
|---|---|---|---|---|---|---|---|---|
| PERFORMANCE | 0.040 m | 0.045 m | 8.0 | 0.40 | 0.150 m/s | 0.90 | 0.92 | 0.90 |
| SPORT | 0.050 m | 0.055 m | 5.0 | 0.30 | 0.100 m/s | 0.85 | 0.85 | 0.75 |
| COMFORT | 0.065 m | 0.070 m | 3.0 | 0.20 | 0.070 m/s | 0.78 | 0.75 | 0.60 |

> Column definitions:
> - **RH Front / RH Rear** — Ride Height target — m, nominal front/rear actuator target
> - **Kp** — Proportional Gain — PD controller term scaling current height error
> - **Kd** — Derivative Gain — PD controller term scaling rate of error change
> - **v_max** — Maximum Actuator Velocity — m/s, slew rate limit of the hydraulic actuator
> - **Pitch R / Roll R** — Disturbance Rejection Rate — dimensionless fraction (0–1); fraction of passive pitch or roll disturbance eliminated by the active system
> - **Bump Gain** — Bump Absorption Gain — dimensionless fraction, how much of a bump input the actuator pre-empts

**R** = disturbance rejection rate — fraction of passive disturbance eliminated by the active system.

---

## Core Formulas

```
// Pitch disturbance under braking
F_pitch     = m × a_g × 9.81 × (h_CG / L)
// F_pitch  — Pitch Load on Front Suspension — N, longitudinal force trying to dive the nose
// m        — Car Mass — kg
// a_g      — Deceleration in g-units — dimensionless (1.0 g = 9.81 m/s²)
// h_CG     — Center of Gravity Height — m, 0.28 m above ground plane
// L        — Wheelbase — m, 3.15 m front-to-rear axle distance
            = 689 × a_g × 9.81 × (0.28 / 3.15)
            = 601.5 × a_g                                [N]

passive_dive = F_pitch / k_front
// passive_dive — Nose Dive without Active Control — mm, how far the front would drop passively
// k_front      — Passive Front Spring Rate (total front axle) — N/m, 40,000 N/m
             = 601.5 × a_g / 40,000
             = 15.0 × a_g                                [mm]

active_dive  = passive_dive × (1 − R_pitch)              [mm]
// active_dive — Residual Nose Dive with Active System — mm, what the driver actually feels
// R_pitch     — Pitch Disturbance Rejection Rate — dimensionless fraction 0–1

// Roll disturbance in cornering — empirical from suspension measurement
passive_roll = 14.0 × a_lat_g                            [mm]
// passive_roll — Body Roll without Active Control — mm, empirical gradient 14.0 mm per g lateral
// a_lat_g      — Lateral Acceleration in g-units — dimensionless (positive = right turn)

active_roll  = passive_roll × (1 − R_roll)               [mm]
// active_roll — Residual Body Roll with Active System — mm
// R_roll      — Roll Disturbance Rejection Rate — dimensionless fraction 0–1

// Bump and kerb absorption
absorbed     = min(bump × gain, TRAVEL_LIMIT)            [mm]
// absorbed      — Bump Energy Absorbed by Actuator — mm
// bump          — Road Bump / Kerb Height — mm, surface irregularity input at wheel
// gain          — Bump Absorption Gain — dimensionless fraction (PERF=0.90, SPORT=0.75, COMFORT=0.60)
// TRAVEL_LIMIT  — Actuator Travel Limit — mm, ±80 mm hard saturation boundary

body_impact  = bump − absorbed                           [mm]
// body_impact — Unabsorbed Bump Force Through to Chassis — mm

is_saturated = (bump × gain) > TRAVEL_LIMIT              → TRUE when actuator hits ±80 mm
// is_saturated — Actuator Saturation Flag — boolean, TRUE when actuator at travel limit

// Downforce with ground effect
downforce    = 1.311 × v_ms² × GE_coeff                 [N]
// downforce — Total Aerodynamic Downforce — N
// v_ms      — Vehicle Speed — m/s
// GE_coeff  — Ground Effect Coefficient — dimensionless multiplier on downforce from underbody proximity to ground

// Speed-adaptive ride height
effective_rh = base_rh − MAX_DROP × (v_kmh / 300)       [m]
// effective_rh — Speed-Adjusted Ride Height Target — m
// base_rh      — Mode Base Ride Height Target — m, at zero speed
// MAX_DROP     — Maximum Speed-Adaptive Ride Height Drop — m (PERF=0, SPORT=0.005, COMFORT=0.010)
// v_kmh        — Vehicle Speed — km/h
```

---

## Simulation A — Anti-Pitch Under Braking

Conditions: full braking, car on straight, no cornering input. Pitch disturbance resolved per formula.

| Decel (g) | F_pitch (N) | Passive Dive (mm) | PERF Dive (mm) | SPORT Dive (mm) | COMFORT Dive (mm) | Vehicle Behavior |
|---|---|---|---|---|---|---|
| 0.5 | 301 | 7.5 | 0.8 | 1.1 | 1.7 | Imperceptible nose movement. Car fully flat. Aero window unaffected. |
| 1.0 | 602 | 15.0 | 1.5 | 2.3 | 3.3 | Light braking. No pitch visible. Driver feels front loading but car stays level. |
| 1.5 | 902 | 22.6 | 2.3 | 3.4 | 5.0 | Trail-braking zone. All modes maintain composure. No visible nose tilt. |
| 2.0 | 1,203 | 30.1 | 3.0 | 4.5 | 6.6 | Moderate braking. Front loads up. Slight pitch sensation in COMFORT. |
| 3.0 | 1,805 | 45.1 | 4.5 | 6.8 | 9.9 | Hard braking. Passive car would dive 45 mm. SPORT holds to 7 mm. Planted feel. |
| 4.0 | 2,406 | 60.2 | 6.0 | 9.0 | 13.2 | Heavy braking. PERF actuator at 54 mm (68% travel). Slight nose tilt visible. |
| 5.0 | 3,008 | 75.2 | 7.5 | 11.3 | 16.5 | Max brake from 300 km/h. PERF actuator at 68 mm (84% travel). Clear nose dip — driver feedback cue near saturation. |

**Ride height at 5g / SPORT:** residual dive = 11.3 mm → front RH = 50 − 11.3 = 38.7 mm → GE coeff = 0.99. Downforce loss < 1%.

---

## Simulation B — Anti-Roll in Cornering

Conditions: mid-corner, steady-state lateral load. Passive roll from empirical gradient 14.0 mm/g.

| Lateral g | Passive Roll (mm) | PERF Roll (mm) | SPORT Roll (mm) | COMFORT Roll (mm) | Vehicle Behavior |
|---|---|---|---|---|---|
| 0.5 | 7.0 | 0.6 | 1.1 | 1.8 | Near-zero body movement. All modes feel bolted down. |
| 1.0 | 14.0 | 1.1 | 2.1 | 3.5 | Slow corners. Invisible body lean. High driver confidence. |
| 1.5 | 21.0 | 1.7 | 3.2 | 5.3 | Medium-speed corner. Car feels locked. COMFORT barely perceptible lean. |
| 2.0 | 28.0 | 2.2 | 4.2 | 7.0 | Fast corner. PERF/SPORT completely flat. COMFORT shows slight lean. |
| 2.5 | 35.0 | 2.8 | 5.3 | 8.8 | High-g. COMFORT lean of 9 mm — mild understeer hint on worn tires. |
| 3.0 | 42.0 | 3.4 | 6.3 | 10.5 | Extreme load. PERF outer actuator at 38.6 mm (48% travel). COMFORT lean noticeable. |
| 3.5 | 49.0 | 3.9 | 7.4 | 12.3 | Near grip limit. PERF outer at 45.1 mm (56% travel). SPORT at 41.7 mm. All within travel limit. |

**Outer actuator extension at 3.5g:** PERF = 49 × 0.92 = 45.1 mm, SPORT = 41.7 mm, COMFORT = 36.8 mm — all within the 80 mm limit. No saturation risk in cornering alone.

---

## Simulation C — Bump and Kerb Absorption

Conditions: car at racing speed, wheel hits vertical obstacle. `[sat]` = actuator hit travel limit.

| Bump (mm) | PERF Absorbed | PERF Impact | SPORT Absorbed | SPORT Impact | COMFORT Absorbed | COMFORT Impact | Behavior |
|---|---|---|---|---|---|---|---|
| 5 | 4.5 | 0.5 | 3.8 | 1.3 | 3.0 | 2.0 | Track ripple. All modes fully absorb. Driver feels nothing. |
| 10 | 9.0 | 1.0 | 7.5 | 2.5 | 6.0 | 4.0 | Small road bump. Micro-impact felt only in COMFORT. |
| 20 | 18.0 | 2.0 | 15.0 | 5.0 | 12.0 | 8.0 | Kerb clip. PERF/SPORT: imperceptible. COMFORT: small jolt, no direction change. |
| 40 | 36.0 | 4.0 | 30.0 | 10.0 | 24.0 | 16.0 | Aggressive kerb use. PERF/SPORT: brief jolt, car stable. COMFORT: noticeable impulse. |
| 60 | 54.0 | 6.0 | 45.0 | 15.0 | 36.0 | 24.0 | Large curb. PERF/SPORT absorb ≥75%. COMFORT: 24 mm through — direction disturbance. |
| 80 | 72.0 | 8.0 | 60.0 | 20.0 | 48.0 | 32.0 | Aggressive kerb. PERF near limit (90% travel). All modes: jolt felt, car recovers. |
| 90 | [80.0]★ | 10.0 | 67.5 | 22.5 | 54.0 | 36.0 | ★PERF saturates. Unexpected 10 mm impact through. SPORT/COMFORT handle without saturation. |
| 100 | [80.0]★ | 20.0 | 75.0 | 25.0 | 60.0 | 40.0 | ★PERF saturated. 20 mm chassis impulse. Risk of outer tire leaving ground briefly. |
| 120 | [80.0]★ | 40.0 | [80.0]★ | 40.0 | 72.0 | 48.0 | ★PERF + SPORT saturated. Sausage kerb class. 40 mm unabsorbed — is_on_ground risk at corner. |

**Saturation thresholds:** PERF saturates at bump > 80 / 0.90 = **89 mm**. SPORT at > 80 / 0.75 = **107 mm**. COMFORT at > 80 / 0.60 = **134 mm**. COMFORT's lower gain keeps more actuator range in reserve — at the cost of more impact passing through.

---

## Simulation D — Ground Effect vs Ride Height

Formula: `downforce = 1.311 × v_ms² × GE_coeff`

At 200 km/h (v_ms = 55.56 m/s): base = **4,047 N**. At 300 km/h (v_ms = 83.33 m/s): base = **9,103 N**.

| Ride Height (m) | GE Coeff | Downforce @200 (N) | Downforce @300 (N) | vs Optimal | Behavior |
|---|---|---|---|---|---|
| 0.020 | 0.70 | 2,833 | 6,372 | −30% | Floor scraping risk. Severe grip loss. Car dangerously unstable at high speed. |
| 0.040 | 1.00 | 4,047 | 9,103 | ±0% | **PERFORMANCE target.** Maximum grip. |
| 0.050 | 0.98 | 3,966 | 8,921 | −2% | **SPORT target.** Negligible grip penalty. Car feels planted. |
| 0.060 | 0.95 | 3,845 | 8,648 | −5% | Upper optimal window. Minor grip loss. Barely perceptible at limit. |
| 0.070 | 0.85 | 3,440 | 7,738 | −15% | COMFORT upper range. Less planted at high speed. Understeer builds in fast corners. |
| 0.080 | 0.80 | 3,238 | 7,282 | −20% | Passive suspension mid-travel. Clear grip deficit above 200 km/h. |
| 0.100 | 0.65 | 2,631 | 5,917 | −35% | High passive or failure-mode ride height. Car requires significant driver adaptation. |
| 0.120 | 0.55 | 2,226 | 5,007 | −45% | Extreme passive. Feels like a different car. High-speed corners become high-risk events. |

**Passive vs active variance at 200 km/h:** Passive suspension oscillates ±20 mm (0.030–0.070 m) across a lap.
- Low point (0.030 m): downforce ≈ 3,644 N
- High point (0.070 m): downforce ≈ 3,440 N
- Per-corner variance: **up to 607 N** — 15% swing in downforce. Grip changes lap to lap.

Active suspension holds within ±4 mm of target → GE coeff variance < 0.02 → downforce variance < **81 N** (2%).

---

## Simulation E — Speed-Adaptive Ride Height

Formula: `effective_rh = base_rh − MAX_DROP × (v_kmh / 300)`
- PERFORMANCE: `MAX_DROP = 0` (already at optimal floor)
- SPORT: `MAX_DROP = 0.005 m` (−5 mm over full speed range)
- COMFORT: `MAX_DROP = 0.010 m` (−10 mm over full speed range)

GE coeff interpolated from AeroState lookup table anchors (02-aerodynamics / 03-physics-core).

| Speed (km/h) | PERF RH (m) | PERF GE | SPORT RH (m) | SPORT GE | COMFORT RH (m) | COMFORT GE | Behavior |
|---|---|---|---|---|---|---|---|
| 0 | 0.040 | 1.00 | 0.050 | 0.98 | 0.065 | 0.91 | Stationary. COMFORT already 9% below PERF in aero. |
| 100 | 0.040 | 1.00 | 0.048 | 0.98 | 0.062 | 0.94 | SPORT/COMFORT begin adapting. Gap narrowing. |
| 150 | 0.040 | 1.00 | 0.048 | 0.98 | 0.060 | 0.95 | Mid-circuit. COMFORT recovers into optimal window lower bound. |
| 200 | 0.040 | 1.00 | 0.047 | 0.99 | 0.058 | 0.96 | Racing speed. SPORT within 1% of PERF. COMFORT at 4% deficit. |
| 250 | 0.040 | 1.00 | 0.046 | 0.99 | 0.057 | 0.96 | High speed. Adaptation near complete for SPORT. |
| 300 | 0.040 | 1.00 | 0.045 | 0.99 | 0.055 | 0.96 | Top speed. SPORT: −1% vs PERF. COMFORT: −4% vs PERF. Gap closes vs 0 km/h (−9%). |

**Downforce at 300 km/h:**

| Mode | GE Coeff | Downforce (N) | vs PERF |
|---|---|---|---|
| PERFORMANCE | 1.00 | 9,103 | — |
| SPORT | 0.99 | 9,012 | −91 N (−1%) |
| COMFORT | 0.96 | 8,739 | −364 N (−4%) |

Speed-adaptive effect for COMFORT: gap to PERF closes from −828 N (−9%) at standstill to −364 N (−4%) at 300 km/h. The system actively trades compliance for aero as speed rises.

---

## Vehicle Behavior Summary

| Event | Passive | PERFORMANCE | SPORT | COMFORT |
|---|---|---|---|---|
| Braking at 3g | 45 mm nose dive | 4.5 mm | 6.8 mm | 9.9 mm |
| Corner at 3g lateral | 42 mm lean | 3.4 mm | 6.3 mm | 10.5 mm |
| 20 mm kerb | 20 mm body jolt | 2 mm jolt | 5 mm jolt | 8 mm jolt |
| 90 mm sausage kerb | 90 mm full body | 10 mm (saturated) | 22.5 mm | 36 mm |
| GE coeff at target RH | 0.80–0.98 (varies) | 1.00 | 0.98–0.99 | 0.91–0.96 |
| Downforce @300 km/h | 7,282–8,921 N (varies) | 9,103 N | 9,012 N | 8,739 N |
| GE variance per lap | ±15% | < 1% | < 2% | < 2% |
| Nose feel under braking | Strong dive cue | Flat — feedback reduced | Slight dip — good cue | More dip — clear cue |
| Corner body sensation | Lean into outside | Bolted down | Nearly flat | Slight lean |
| Rough circuit feel | Every bump felt | Every bump damped | Good balance | Compliant but impactful |
| Saturation risk | Always | 89 mm bump | 107 mm bump | 134 mm bump |
