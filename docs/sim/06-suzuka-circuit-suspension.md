# 06 — Suzuka Circuit Suspension Simulation

> Active Suspension Design: [11-active-suspension.md](../design/11-active-suspension.md)
> Active Suspension Technical: [12-active-suspension-technical.md](../technical/docs/12-active-suspension-technical.md)
> Passive System Reference: [02G-active-suspension-simulation.md](02G-active-suspension-simulation.md)
> Aerodynamics Specs: [02-aerodynamics.md](../specs/02-aerodynamics.md)
> Parameter Registry: [00-parameter-registry.md](../specs/00-parameter-registry.md)

This document simulates passive and active suspension response at Suzuka International Racing Course. Each scenario is driven by Suzuka-specific track inputs (entry speed, deceleration, kerb height, lateral g, elevation grade) applied to the existing physics model. No new formulas are introduced — all calculations use the Formula Registry in [sim/CLAUDE.md](CLAUDE.md).

---

## Step 1 — Input Parameters

### 1A. Vehicle Constants

| Parameter | Symbol | Value | Unit | Source |
|---|---|---|---|---|
| Car mass (50 kg fuel load) | m | 689 | kg | [00-parameter-registry.md §8](../specs/00-parameter-registry.md) |
| Center of gravity height | h_CG | 0.280 | m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Wheelbase | L | 3.150 | m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Track width front | t_f | 1.650 | m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Rear weight fraction | W_r | 0.572 | dimensionless | [00-parameter-registry.md §Vehicle Baseline](../specs/00-parameter-registry.md) |
| Front weight fraction | W_f | 0.428 | dimensionless | [00-parameter-registry.md §Vehicle Baseline](../specs/00-parameter-registry.md) |
| Static weight | F_z_static | 6,759 | N | 689 × 9.81 |
| Rear wheel radius | r_w | 0.335 | m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Pitch gradient constant | C_pitch | 601.5 | N/g | m × 9.81 × h_CG / L = 689 × 9.81 × 0.28 / 3.15 |
| Passive dive gradient | D_passive | 15.0 | mm/g | F_pitch / k_front_eff = 601.5 / 40,000 — [02G §Core Formulas](02G-active-suspension-simulation.md) |
| Passive roll gradient | R_passive | 14.0 | mm/g | Empirical — [02G §Core Formulas](02G-active-suspension-simulation.md) |

### 1B. Passive Suspension Parameters

| Parameter | Symbol | Value | Unit | Source |
|---|---|---|---|---|
| Effective front axle spring rate | k_front_eff | 40,000 | N/m | [02G §Fixed Parameters](02G-active-suspension-simulation.md) |
| Damper bump front | d_bump_f | 3,500 | N·s/m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Damper rebound front | d_reb_f | 4,000 | N·s/m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Damper bump rear | d_bump_r | 3,800 | N·s/m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Damper rebound rear | d_reb_r | 4,200 | N·s/m | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Anti-roll bar front | ARB_f | dial 6 ≈ 45 | N/mm | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Anti-roll bar rear | ARB_r | dial 6 ≈ 40 | N/mm | [00-parameter-registry.md §4](../specs/00-parameter-registry.md) |
| Passive baseline ride height (Suzuka high-speed) | RH_pass | 0.070 | m | Mid-passive travel at speed; oscillates 0.030–0.070 m across a lap — [02G §Simulation D](02G-active-suspension-simulation.md) |
| Passive minimum safe ride height | RH_min | 0.020 | m | Hard floor — GE_coeff = 0.70 at limit — [02-aerodynamics.md §7](../specs/02-aerodynamics.md) |
| Bump stop engagement threshold | RH_bump_stop | 0.020 | m | Physical travel limit — passive nose dive clamped here |

### 1C. Active Suspension Mode Parameters

| Parameter | Symbol | PERFORMANCE | SPORT | COMFORT | Unit | Source |
|---|---|---|---|---|---|---|
| Front ride height target (stationary) | RH_front | 0.040 | 0.050 | 0.065 | m | [11-active-suspension.md §3](../design/11-active-suspension.md) |
| Rear ride height target (stationary) | RH_rear | 0.045 | 0.055 | 0.070 | m | [11-active-suspension.md §3](../design/11-active-suspension.md) |
| Proportional gain | Kp | 8.0 | 5.0 | 3.0 | dimensionless | [11-active-suspension.md §3](../design/11-active-suspension.md) |
| Derivative gain | Kd | 0.40 | 0.30 | 0.20 | dimensionless | [11-active-suspension.md §3](../design/11-active-suspension.md) |
| Maximum actuator velocity | v_max | 0.150 | 0.100 | 0.070 | m/s | [11-active-suspension.md §3](../design/11-active-suspension.md) |
| Actuator travel limit | TRAVEL_LIMIT | ±0.080 | ±0.080 | ±0.080 | m | [12-active-suspension-technical.md §1.2](../technical/docs/12-active-suspension-technical.md) |
| Pitch disturbance rejection rate | R_pitch | 0.90 | 0.85 | 0.78 | dimensionless | [02G §Control Mode Parameters](02G-active-suspension-simulation.md) |
| Roll disturbance rejection rate | R_roll | 0.92 | 0.85 | 0.75 | dimensionless | [02G §Control Mode Parameters](02G-active-suspension-simulation.md) |
| Bump absorption gain | BUMP_GAIN | 0.90 | 0.75 | 0.60 | dimensionless | [11-active-suspension.md §5](../design/11-active-suspension.md) |
| Speed-adaptive RH drop (max at 300 km/h) | MAX_SPEED_DROP | 0.000 | 0.005 | 0.010 | m | [11-active-suspension.md §4.4](../design/11-active-suspension.md) |
| Anti-pitch gain | ANTI_PITCH_GAIN | 0.015 | 0.015 | 0.015 | m per rad/s | [12-active-suspension-technical.md §2.1](../technical/docs/12-active-suspension-technical.md) |
| Anti-roll gain | ANTI_ROLL_GAIN | 0.008 | 0.008 | 0.008 | m per m/s² | [12-active-suspension-technical.md §2.2](../technical/docs/12-active-suspension-technical.md) |
| Steering feed-forward gain | STEER_FF_GAIN | 0.5 | 0.5 | 0.5 | dimensionless | [12-active-suspension-technical.md §2.3](../technical/docs/12-active-suspension-technical.md) |
| Bump detection threshold | BUMP_THRESHOLD | 0.003 | 0.003 | 0.003 | m | [12-active-suspension-technical.md §3](../technical/docs/12-active-suspension-technical.md) |

### 1D. Aerodynamics Constants

| Parameter | Symbol | Value | Unit | Source |
|---|---|---|---|---|
| Total downforce constant (balanced wing) | k_total | 1.311 | N·s²/m² | [02-aerodynamics.md §3](../specs/02-aerodynamics.md) |
| Front downforce constant | k_front | 0.599 | N·s²/m² | [02-aerodynamics.md §3](../specs/02-aerodynamics.md) |
| Rear downforce constant | k_rear | 0.712 | N·s²/m² | [02-aerodynamics.md §3](../specs/02-aerodynamics.md) |
| Aerodynamic drag constant | k_drag | 0.735 | N·s²/m² | [02-aerodynamics.md §2](../specs/02-aerodynamics.md) |
| Optimal ground effect ride height window (low) | RH_GE_opt_lo | 0.040 | m | [02-aerodynamics.md §7](../specs/02-aerodynamics.md) |
| Optimal ground effect ride height window (high) | RH_GE_opt_hi | 0.060 | m | [02-aerodynamics.md §7](../specs/02-aerodynamics.md) |

### 1E. Ground Effect Lookup Table

Interpolate linearly between anchors. Primary key: `ride_height_front` = average of FL + FR. Source: [02-aerodynamics.md §6](../specs/02-aerodynamics.md).

| rh — Ride Height (m) | GE_coeff — Ground Effect Coefficient |
|---|---|
| 0.020 | 0.70 |
| 0.030 | 0.90 |
| 0.040 | 1.00 |
| 0.050 | 0.98 |
| 0.060 | 0.95 |
| 0.065 | 0.90 |
| 0.070 | 0.85 |
| 0.080 | 0.80 |
| 0.100 | 0.65 |
| 0.120 | 0.55 |

### 1F. Suzuka Circuit Zone Inputs

> Values sourced from F1 telemetry reference data for the Suzuka International Racing Course (5.807 km). Scenario speeds and deceleration levels are representative of a qualifying-pace lap.

| Zone | Event | Entry Speed (km/h) | Exit Speed (km/h) | Peak Decel (g) | Speed at Peak Decel (km/h) | Peak Lateral g | Max Kerb Height (mm) | Elevation Change (m) | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Turn 1 — Esses Entry | Hard braking | 290 | 185 | 4.5 | 260 | — | — | −2.5 (descent into T1) | Braking from main straight; slight downhill increases nose load |
| Esses S1 (Turn 3) | High-speed cornering | 205 | 195 | — | — | 2.8 | 35 | +4.0 (climbing) | Left–right–left complex; car climbing while changing direction |
| Esses S2 (Turn 5) | High-speed cornering | 215 | 200 | — | — | 3.2 | 35 | +6.0 (peak climb) | Steepest section of Esses; lateral load + uphill pitch combined |
| Degner 1 | Medium cornering + kerb | 185 | 165 | — | — | 2.5 | 45 | −3.0 (beginning descent) | Inside kerb clip common; car descending on corner exit |
| Hairpin | Maximum braking | 200 | 60 | 5.0 | 175 | — | — | Flat | Slowest corner; highest decel event of the lap |
| Spoon Curve (T13) | Long sweeping corner | 220 | 195 | — | — | 2.8 | 30 | Flat | Sustained lateral load; long arc exposes sustained actuator demand |
| 130R (T14) | Extreme high-speed corner | 270 | 260 | — | — | 4.2 | 20 | Flat | Highest lateral g on circuit; flat kerbs only |
| Chicane entry (T15) | Hard braking + kerb | 275 | 130 | 4.0 | 240 | — | 80–120 | Flat | Orange sausage kerbs; simultaneous braking + kerb absorption risk |
| Chicane apex kerbs | Kerb absorption | 150 | 130 | — | — | 1.5 | 80–120 | Flat | Aggressive chicane kerbs — sausage class (90–120 mm) |

> Speed at peak decel = approximate speed at the moment maximum brake force is applied (shortly after brake-point), used as the reference speed for downforce and speed-adaptive RH calculations.

---

## Step 2 — Scenario A: Hard Braking Zones

Three Suzuka braking events: T1 (Esses entry), Hairpin, and Chicane. Each table row shows one mode under peak braking deceleration.

### Formulas Applied

All formulas sourced from [sim/CLAUDE.md Formula Registry](CLAUDE.md) and [02G §Core Formulas](02G-active-suspension-simulation.md).

```
F_pitch     = C_pitch × a_g = 601.5 × a_g                [N]
// F_pitch  — Pitch Load on Front Suspension — N, longitudinal weight transfer force trying to dive the nose
// C_pitch  — Pitch Gradient Constant — N/g, = 601.5
// a_g      — Peak Deceleration — g-units

passive_dive = D_passive × a_g = 15.0 × a_g              [mm]
// passive_dive — Nose Dive without Active Control — mm
// D_passive    — Passive Dive Gradient — mm/g = 15.0

active_dive  = passive_dive × (1 − R_pitch)               [mm]
// active_dive  — Residual Nose Dive with Active System — mm, what the driver actually feels
// R_pitch      — Pitch Disturbance Rejection Rate — dimensionless 0–1

actuator_ext = passive_dive × R_pitch                     [mm]
// actuator_ext — Front Actuator Extension under Braking — mm, correction applied to counteract dive

actuator_travel_pct = actuator_ext / 80                   [%]
// actuator_travel_pct — Fraction of ±80 mm travel limit used

speed_adaptive_base = MODE_TARGET_FRONT − MAX_SPEED_DROP × (v_peak_kmh / 300)
// speed_adaptive_base — Speed-Adjusted Front RH Target — m, before pitch/roll/bump corrections
// MODE_TARGET_FRONT   — Mode Base Front Ride Height — m, at zero speed
// MAX_SPEED_DROP      — Mode Speed Drop at 300 km/h — m (PERF=0, SPORT=0.005, COMFORT=0.010)
// v_peak_kmh          — Speed at Peak Decel — km/h

front_RH_active = speed_adaptive_base − (active_dive / 1000)
// front_RH_active — Front Ride Height Under Braking (active) — m

GE_coeff = interpolate(GE_TABLE, front_RH_active)         [dimensionless]
// GE_coeff — Ground Effect Coefficient — dimensionless, from linear interpolation of GE_TABLE anchors

downforce = k_total × v_peak_ms² × GE_coeff              [N]
// downforce — Total Aerodynamic Downforce at Peak Decel Speed — N
// k_total   — Total Downforce Constant — N·s²/m² = 1.311
// v_peak_ms — Speed at Peak Decel — m/s
```

---

### Zone 1 — T1 (Esses Entry): 4.5g at 260 km/h

`v_peak_ms = 260 / 3.6 = 72.22 m/s` — `downforce_base (GE=1.00) = 1.311 × 72.22² = 6,838 N` — `F_pitch = 601.5 × 4.5 = 2,707 N` — `passive_dive = 15.0 × 4.5 = 67.5 mm`

| Mode | Speed-Adaptive Base RH (m) | Actuator Extension (mm) | Actuator Travel (%) | Residual Dive (mm) | Front RH Active (m) | GE_coeff | Downforce (N) | vs Optimal | Behavior |
|---|---|---|---|---|---|---|---|---|---|
| **Passive** | 0.070 (no control) | — | — | 67.5 | 0.0025 ⚠ | 0.70 ★ | 4,787 | −30% | Nose hits bump stop. Massive front grip loss. Aero platform collapses. |
| **PERFORMANCE** | 0.040 | 60.8 | **75.9%** | 6.8 | 0.033 | 0.93 | 6,359 | −7% | Nose stays nearly flat. RH dips below optimal window — brief GE deficit. Actuator at 76% travel, reserve limited. |
| **SPORT** | 0.046 | 57.4 | 71.8% | 10.1 | 0.036 | 0.96 | 6,564 | −4% | Good composure. Higher base RH buffers the dive. 4% downforce deficit during braking phase only. |
| **COMFORT** | 0.056 | 52.7 | 65.8% | 14.9 | 0.041 | 1.00 | 6,838 | ±0% | Most residual dive felt physically, but RH lands in optimal window — GE maintained perfectly. Best aero during braking. |

★ Passive floor contact: bump stop engagement modelled at 0.020 m. GE_coeff clamped to 0.70.

> **Finding:** PERFORMANCE and SPORT both dip below the optimal GE window (0.040–0.060 m) at T1. COMFORT's 16 mm higher base RH absorbs the 14.9 mm dive and lands precisely in the optimal window, retaining full downforce through the braking phase. This reversal — COMFORT outperforming PERFORMANCE in aero during heavy braking — is structurally expected: PERFORMANCE starts at the floor and has no upward buffer.

---

### Zone 2 — Hairpin: 5.0g at 175 km/h

`v_peak_ms = 175 / 3.6 = 48.61 m/s` — `downforce_base (GE=1.00) = 1.311 × 48.61² = 3,098 N` — `F_pitch = 601.5 × 5.0 = 3,008 N` — `passive_dive = 15.0 × 5.0 = 75.0 mm`

| Mode | Speed-Adaptive Base RH (m) | Actuator Extension (mm) | Actuator Travel (%) | Residual Dive (mm) | Front RH Active (m) | GE_coeff | Downforce (N) | vs Optimal | Behavior |
|---|---|---|---|---|---|---|---|---|---|
| **Passive** | 0.075 (no control) | — | — | 75.0 | 0.000 ⚠ | 0.70 ★ | 2,169 | −30% | Complete floor contact. At this speed the aero penalty matters less, but chassis impulse is severe. |
| **PERFORMANCE** | 0.040 | 67.5 | **84.4% ⚠** | 7.5 | 0.033 | 0.93 | 2,866 | −7% | Actuator approaching saturation (89 mm threshold). At pure braking the system holds, but any simultaneous bump would saturate. Slight nose dip visible — deliberate driver cue. |
| **SPORT** | 0.047 | 63.8 | 79.7% | 11.3 | 0.036 | 0.96 | 2,974 | −4% | 80% travel used — adequate reserve. Nose composed. Downforce deficit minimal at this speed. |
| **COMFORT** | 0.059 | 58.5 | 73.1% | 16.5 | 0.043 | 0.99 | 3,079 | −0.6% | Largest residual dive but RH lands in optimal window. GE nearly perfect. Clear brake cue for driver without aero disruption. |

★ Passive floor contact clamped at 0.020 m.
⚠ PERFORMANCE at 84.4% travel — 15.6 mm remaining before saturation. Any concurrent road bump > 15 mm at the Hairpin would saturate the front actuator.

> **Finding:** The Hairpin is PERFORMANCE mode's most stressed braking event. At 5.0g, the front actuator reaches 84.4% travel — the closest it gets to saturation on pure braking across the circuit. Combined with the Hairpin's road-surface roughness (older tarmac, transition bumps at the apex), this mode carries real saturation risk here. SPORT is the safer choice for the Hairpin without meaningful lap time penalty.

---

### Zone 3 — Chicane Entry: 4.0g at 240 km/h

`v_peak_ms = 240 / 3.6 = 66.67 m/s` — `downforce_base (GE=1.00) = 1.311 × 66.67² = 5,828 N` — `F_pitch = 601.5 × 4.0 = 2,406 N` — `passive_dive = 15.0 × 4.0 = 60.0 mm`

| Mode | Speed-Adaptive Base RH (m) | Actuator Extension (mm) | Actuator Travel (%) | Residual Dive (mm) | Front RH Active (m) | GE_coeff | Downforce (N) | vs Optimal | Behavior |
|---|---|---|---|---|---|---|---|---|---|
| **Passive** | 0.072 (no control) | — | — | 60.0 | 0.012 ⚠ | 0.70 ★ | 4,080 | −30% | Nose at critical low. Bump stop contact likely. Major front grip deficit entering the chicane kerbs. |
| **PERFORMANCE** | 0.040 | 54.0 | 67.5% | 6.0 | 0.034 | 0.94 | 5,478 | −6% | Well within travel limit. Nose flat. 33% actuator reserve available to absorb simultaneous chicane kerb. This matters — chicane kerbs arrive seconds after brake release. |
| **SPORT** | 0.046 | 51.0 | 63.8% | 9.0 | 0.037 | 0.97 | 5,653 | −3% | 36% reserve remaining as car enters the chicane kerbs. Comfortable combined loading margin. |
| **COMFORT** | 0.057 | 46.8 | 58.5% | 13.2 | 0.044 | 0.99 | 5,781 | −0.8% | Largest reserve of all modes (41.5%). Best positioned for the high chicane kerbs immediately following. |

★ Passive floor contact clamped at 0.020 m.

> **Finding:** The Chicane is uniquely demanding because braking is immediately followed by sausage kerb absorption (80–120 mm class). Actuator travel consumed during braking directly limits the reserve available for kerb absorption. COMFORT retains 41.5% of travel after braking — the most margin going into the chicane. PERFORMANCE's 32.5% reserve is the tightest; if a sausage kerb arrives while the actuator is still extended from braking, saturation risk is high. This interaction is modelled in Scenario C (Kerb Events).

---

### Braking Zone Summary

| Zone | Peak Decel | Passive Result | PERF Actuator | SPORT Actuator | COMFORT Actuator | Key Risk |
|---|---|---|---|---|---|---|
| T1 — Esses Entry | 4.5g | Floor contact ⚠ | 75.9% travel | 71.8% travel | 65.8% travel | PERF/SPORT: brief GE deficit (front RH exits optimal window) |
| Hairpin | 5.0g | Floor contact ⚠ | **84.4% travel ⚠** | 79.7% travel | 73.1% travel | PERF: near saturation — concurrent bump would overflow |
| Chicane Entry | 4.0g | Floor contact ⚠ | 67.5% travel | 63.8% travel | 58.5% travel | All active modes: reserve must cover chicane kerbs immediately after brake release |
| **Passive at any zone** | Any | **Bump stop ⚠** | — | — | — | GE coeff collapses to 0.70; 30% downforce deficit; chassis impulse on every braking event |

**Mode recommendation for braking:**
- **SPORT** — best braking balance. Actuator well within limits at all three zones. Maintains GE coeff ≥ 0.96 at T1 and Chicane. Leaves adequate reserve for post-braking kerb absorption.
- **COMFORT** — optimal GE during braking (RH lands in window), but more residual nose movement (9–17 mm). Front traction feel is clearer, which aids trail-braking feedback.
- **PERFORMANCE** — highest steady-state grip but most exposed during braking: RH exits optimal window at T1 and Chicane, and actuator nears saturation at the Hairpin.
