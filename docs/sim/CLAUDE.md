# Apex R&D — Sim Docs

## Purpose
Answer: *Do these values produce good gameplay?*
Audience: Game Designer

Sim docs derive predictions from Specs values. No new formulas — only
formulas already defined below or in Technical / Design docs, applied to
real numbers.

---

## Naming Convention
`NNA-<description>.md` — e.g., `02G-active-suspension-simulation.md`

**NN** — two-digit system number matching the Design Doc. **A** — letter
suffix for multiple sim tables covering the same system.

---

## Content Rules
- Fixed parameters used (sourced from Specs, linked)
- Formula source linked to the relevant Technical or Design doc section
- Simulation table: conditions → computed results
- One-line behavior interpretation per row

Not allowed: new formulas, prose design intent, parameter definitions

---

## Abbreviation Rule
Every formula variable must have its full meaning inline:
```
F_EB  // Engine Braking Force — resistive torque from drivetrain acting as deceleration
a_g   // Deceleration in g-units — 1.0 g = 9.81 m/s²
CR    // Combined Ratio — internal gear ratio × final drive ratio
```

---

## Formula Registry

All formulas used across sim documents. Use these when computing values for
new sim tables — do not derive new formulas independently.

### Baseline Constants

| Constant | Value | Meaning |
|---|---|---|
| Car mass | 689 kg | Full fuel load baseline |
| Rear wheel radius | 0.335 m | Rear tire rolling radius |
| Wheel circumference | 2.105 m | 2π × 0.335 |
| Speed constant | 0.12629 | 2.105 × 60 / 1000 — converts RPM/CR to km/h |
| Drivetrain loss | 0.13 | 13% loss engine-to-wheel |
| Drivetrain efficiency | 0.87 | 1 − 0.13 |
| Drag constant (k) | 0.735 N·s²/m² | ½ × 1.225 × 1.20 — from CdA = 1.20 m² |
| Rolling resistance coeff | 0.018 | μ_rr — dimensionless |
| Rolling resistance force | 121.6 N | 0.018 × 689 × 9.81 — constant |
| Static weight | 6,759 N | 689 × 9.81 |
| Front downforce constant | 0.599 N·s²/m² | k_front — scales with v² |
| Rear downforce constant | 0.712 N·s²/m² | k_rear — scales with v² |
| Total downforce constant | 1.311 N·s²/m² | k_front + k_rear |
| CG height | 0.280 m | h_CG — center of gravity above ground |
| Wheelbase | 3.150 m | L — front-to-rear axle distance |
| Weight transfer coeff | 0.0889 | h_CG / L = 0.28 / 3.15 |
| Rear mass fraction | 0.572 | 57.2% rear weight distribution |
| Peak friction (ABS) | 1.7 | μ_peak — tire peak grip coefficient |
| Slide friction (locked) | 1.2 | μ_slide — locked-wheel grip coefficient |
| Front spring rate | 40,000 N/m | k_front — passive suspension stiffness |
| Pitch gradient | 601.5 N/g | m × 9.81 × h_CG / L — pitch force per g |
| Passive dive gradient | 15.0 mm/g | F_pitch / k_front in mm |
| Passive roll gradient | 14.0 mm/g | Empirical — lateral g to body roll |
| Actuator travel limit | 80 mm | Max active suspension stroke |
| Tire ref load | 1,933 N | F_z_ref — load sensitivity reference point |
| Load sensitivity exponent | 0.15 | Diminishing-returns grip vs load |
| Wear grip loss constant | 0.43 | WEAR_GRIP_LOSS — grip lost at full wear |

---

### Drivetrain & Speed (02A, 02B)

| Formula | Expression | Source |
|---|---|---|
| Speed from RPM | `v (km/h) = RPM × 0.12629 / CR` | 02A, 02B |
| Wheel torque | `T_wheel = T_eng × CR × 0.87` | 02A |
| Wheel force | `F_wheel = T_wheel / 0.335` | 02B |
| Peak acceleration | `a (m/s²) = F_wheel / 689` | 02A |
| Rear traction limit (static) | `F_max = 1.7 × (394 × 9.81) = 6,562 N` | 02B |
| Rear traction limit (speed-dependent) | `F_max = 1.7 × (394 × 9.81 + F_aero_rear)` | 02D |

### Throttle & Steady State (02C)

| Formula | Expression | Source |
|---|---|---|
| Steady-state speed | `v_ss (m/s) = √[(T/100) × F_peak / 0.735]` | 02C |
| Average acceleration | `a_avg = [(T × F_peak − 0.735 × v_mid²)] / 689` | 02C |

### Aerodynamics

| Formula | Expression | Source |
|---|---|---|
| Aerodynamic drag | `F_drag = 0.735 × (v_kmh / 3.6)²` | 02E |
| Front downforce | `F_aero_front = 0.599 × v_ms²` | 02F |
| Rear downforce | `F_aero_rear = 0.712 × v_ms²` | 02F |
| Total downforce | `F_aero_total = 1.311 × v_ms²` | 02F |
| Downforce with ground effect | `downforce = 1.311 × v_ms² × GE_coeff` | 02G |

### Coast & Engine Braking (02E)

| Formula | Expression | Source |
|---|---|---|
| Engine braking force | `F_EB = T_eb × CR × 0.87 / 0.335` | 02E |
| Simplified EB | `F_EB = T_eb × CR × 2.597` | 02E |
| RPM from speed | `RPM = v_kmh × CR / 0.12629` | 02E |
| Total deceleration force | `F_total = F_EB + F_drag + F_rr` | 02E |
| Deceleration | `a (m/s²) = F_total / 689` | 02E |
| Deceleration in g | `a_g = a / 9.81` | 02F |
| Time to decelerate | `Δt = Δv_ms / a_avg` | 02E |
| Distance covered | `d = v_avg_ms × Δt` | 02E |

### Braking (02F)

| Formula | Expression | Source |
|---|---|---|
| Max brake force | `F_brake = μ × N_total` | 02F |
| Total normal load | `N_total = 6,759 + 1.311 × v_ms²` | 02F |
| Brake force (ABS) | `F_brake = 1.7 × (6,759 + 1.311 × v_ms²)` | 02F |
| Brake force (locked) | `F_brake = 1.2 × (6,759 + 1.311 × v_ms²)` | 02F |
| Longitudinal weight transfer | `ΔFz = F_brake_total × 0.0889` | 02F |
| Front dynamic load | `N_front = N_front_static + F_aero_front + ΔFz` | 02F |
| Rear dynamic load | `N_rear = N_rear_static + F_aero_rear − ΔFz` | 02F |
| Total braking force | `F_total = F_brake + F_drag + F_EB + F_rr` | 02F |

### Active Suspension (02G)

| Formula | Expression | Source |
|---|---|---|
| Pitch force | `F_pitch = 601.5 × a_g` (N) | 02G |
| Passive nose dive | `passive_dive = 15.0 × a_g` (mm) | 02G |
| Active nose dive | `active_dive = passive_dive × (1 − R_pitch)` | 02G |
| Passive body roll | `passive_roll = 14.0 × a_lat_g` (mm) | 02G |
| Active body roll | `active_roll = passive_roll × (1 − R_roll)` | 02G |
| Bump absorption | `absorbed = min(bump × gain, 80)` (mm) | 02G |
| Body impact | `body_impact = bump − absorbed` (mm) | 02G |
| Actuator saturation flag | `is_saturated = (bump × gain) > 80` | 02G |
| Speed-adaptive ride height | `rh = base_rh − MAX_DROP × (v_kmh / 300)` | 02G |

### Tire Physics (03)

| Formula | Expression | Source |
|---|---|---|
| Longitudinal slip ratio | `SR = (ω × r − v) / max(ω × r, v)` | 03 |
| Lateral slip angle | `α = arctan(v_lat / v_fwd) − δ` | 03 |
| Raw longitudinal force | `raw_long = load × BASE_GRIP × f_long(SR)` | 03 |
| Raw lateral force | `raw_lat = load × BASE_GRIP × f_lat(α)` | 03 |
| Peak friction force | `peak_force = load × BASE_GRIP` | 03 |
| Combined force magnitude | `combined_mag = sqrt(raw_long² + raw_lat²)` | 03 |
| Friction circle scale | `scale = peak_force / combined_mag` | 03 |
| Clamped long force | `long_force = raw_long × scale` | 03 |
| Clamped lat force | `lat_force = raw_lat × scale` | 03 |
| Grip coefficient assembly | `grip = BASE_GRIP × wear_factor × pressure_factor × surface_grip × (1 − aquaplane)` | 03 |
| Slip magnitude | `slip_mag = max(abs(SR), abs(α_rad))` | 03 |
| Wear delta per tick | `wear_delta = BASE_WEAR_RATE × (1 + slip_mag × SLIP_WEAR_MULT + load_norm × LOAD_WEAR_MULT)` | 03 |
| Cumulative wear | `wear_level += wear_delta × Δt` | 03 |
| Wear grip factor | `wear_factor = 1 − (wear_level × 0.43)` | 03 |
| Load-adjusted grip | `μ(Fz) = μ_ref × (1,933 / Fz)^0.15` | 03 |
| Grip force with load sensitivity | `grip_force = μ_ref × 1,933^0.15 × Fz^0.85` | 03 |

### Car Dynamics & Balance (03A)

| Formula | Expression | Source |
|---|---|---|
| Longitudinal weight transfer | `ΔFz_long = 601.5 × a_g` (N) | 03A Sim A |
| Front corner under braking | `load_F = 1,447 + ΔFz_long` (N) | 03A Sim A |
| Rear corner under braking | `load_R = max(1,934 − ΔFz_long, 0)` (N) | 03A Sim A |
| Lateral transfer total | `ΔFz_lat_total = 1,183 × a_lat_g` (N, default setup) | 03A Sim B |
| Front lateral split | `ΔFz_lat_front = ΔFz_lat_total × φ_front` | 03A Sim B |
| Rear lateral split | `ΔFz_lat_rear = ΔFz_lat_total × φ_rear` | 03A Sim B |
| Roll stiffness fraction | `φ_front = (k_front + arb_front) / (k_front + arb_front + k_rear + arb_rear)` | 03A Sim C |
| Active pitch rejection | `active_pitch = 15.0 × a_g × (1 − R_pitch)` (mm) | 03A Sim D |
| Active roll rejection | `active_roll = 14.0 × a_lat_g × (1 − R_roll)` (mm) | 03A Sim D |
| Oversteer feedback magnitude | `oversteer_mag = clamp(oversteer_angle / 15.0, 0, 1)` | 03A Sim F |
| Understeer feedback magnitude | `understeer_mag = clamp(abs(oversteer_angle) / 12.0, 0, 1)` | 03A Sim F |

### Sensitivity Tables (04)

| Formula | Expression | Source |
|---|---|---|
| Max corner speed | `v_max = √(μ × N_rear × R / m_rear)` | 04 |
| Rear static load | `N_rear_static = m × 0.572 × 9.81` | 04 |
| Max lateral acceleration | `a_lat_max = μ × (9.81 + D_200 / m)` | 04 |
| Longitudinal weight transfer | `ΔFz = F_brake × 0.28 / 3.15` | 04 |

---

## Steps & Deliverables

### Step 1 — Parameter Registry
> Master table of every tunable/observable parameter: name, system owner, unit, range, default value.

- [x] `00-parameter-registry.md`

---

### Step 2 — System Interaction Matrix
> Grid showing which systems write to which other systems. Answers "if I change X, what else changes?"

- [x] `01-interaction-matrix.md`

---

### Step 2A — Engine & Drivetrain Baseline
> Raw mechanical specs as the numerical foundation for all subsequent simulation steps.
> - Engine: V10, 3.5L, naturally aspirated
> - Peak power, peak torque, full RPM range
> - Gear ratios (1st–6th), final drive ratio, drivetrain loss %
> - Wheel radius, car mass (with/without fuel)

- [x] `02A-engine-drivetrain-baseline.md`

---

### Step 2B — Per-Gear Performance Table
> For each gear (1–6):
> - Speed range (idle RPM → rev limit)
> - Wheel torque = engine torque × gear ratio × final drive
> - Wheel force = wheel torque ÷ wheel radius
> - Peak acceleration available (wheel force ÷ car mass)
> - Optimal shift point (RPM and speed)

- [x] `02B-per-gear-performance.md`

---

### Step 2C — Throttle-to-Speed Mapping
> At throttle levels 25% / 50% / 75% / 100% in each gear:
> - Steady-state speed reached
> - Time to reach that steady state
> - Throttle × gear → speed matrix table

- [x] `02C-throttle-speed-mapping.md`

---

### Step 2D — Full-Throttle Acceleration Run (Auto Gear)
> Simulate a standing start, full throttle, auto gearing:
> - Time and speed at each gear change (G1→G2 … G5→G6)
> - Time to reach speed milestones: 100 km/h, 200 km/h, 300 km/h
> - Top speed at rev limit in 6th gear
> - Total time from standstill to top speed

- [x] `02D-fullthrottle-acceleration-run.md`

---

### Step 2E — Lift and Coast Simulation
> Simulate the throttle-off, no-brake deceleration phase:
> - All influencing forces: engine braking (F_EB), aerodynamic drag (F_drag), rolling resistance (F_rr)
> - Full formula reference for each force
> - Main simulation table: entry speed × gear → RPM zone, F_EB, F_drag, F_total, a, g
> - EB dial sensitivity table (EB 0–6 at 200 km/h 5th gear)
> - Stage-by-stage force trace (280 → 180 km/h in 6th)
> - Deceleration scenarios: distance and time for three corner types
> - Force contribution % breakdown by speed
> - Comparison: coast vs. neutral vs. braking

- [x] `02E-lift-and-coast-simulation.md`

---

### Step 3T — Tire Physics Simulation
> Six simulation scenarios grounded in numeric values from the tire model:
> - Longitudinal grip curve: f_long(SR) for all 3 compounds × 7 slip ratio anchors
> - Lateral grip curve: f_lat(α) for all 3 compounds × 7 slip angle anchors
> - Combined slip (friction circle): 7 scenarios from gentle combined to peak simultaneous demand
> - Compound wear progression: full stint table (laps 0–35) for Soft / Medium / Hard, rear tire
> - Load sensitivity: 8 load points (500–4,500 N) with diminishing-returns grip force and marginal gain per 100 N
> - Pressure sensitivity: 9 pressure states (120–210 kPa), warm-up laps per compound, cold-start deficit

- [x] `03-tire-physics-simulation.md`

---

### Step 3A — Car Dynamics & Balance Simulation
> Six simulation tables validating the car dynamics parameter set:
> - Longitudinal weight transfer under braking (0.5g → 3.2g) — corner loads, rear lift threshold, aero speed effect
> - Lateral weight transfer + per-corner load assembly (0.5g → 3.2g) — inside/outside wheel loads, lift thresholds
> - ARB balance sensitivity sweep (dial 1/1 → 12/12, front-heavy, rear-heavy extremes) — φ shift and handling tendency
> - Active suspension pitch rejection (PERFORMANCE / SPORT / COMFORT / OFF) — nose dive vs. braking g
> - Active suspension roll rejection — body roll vs. cornering g across all four modes
> - Snap oversteer state machine trace — STABLE → SNAPPING → RECOVERING → STABLE with recovery window by game mode; feedback magnitude mapping table

- [x] `03A-car-dynamics-balance-simulation.md`

---

### Step 3 — Causal Chain Library
> Named scenarios tracing a complete parameter path through the pipeline with numeric values at each step.

- [x] `03-causal-chains/CHAIN-01-fullthrottle-gear1-wheelspin.md`
- [x] `03-causal-chains/CHAIN-02-late-braking-front-lockup.md`
- [x] `03-causal-chains/CHAIN-03-corner-entry-overspeed-understeer.md`
- [x] `03-causal-chains/CHAIN-04-liftoff-midcorner-snap-oversteer.md`
- [x] `03-causal-chains/CHAIN-05-highspeed-corner-aero-stability.md`
- [x] `03-causal-chains/CHAIN-06-fuel-burn-handling-shift.md`
- [x] `03-causal-chains/CHAIN-07-tire-wear-grip-cliff.md`
- [x] `03-causal-chains/CHAIN-08-wet-track-aquaplane.md`
- [x] `03-causal-chains/CHAIN-09-sausage-kerb-suspension-response.md`
- [x] `03-causal-chains/CHAIN-10-tc-intervention-corner-exit.md`

---

### Step 4 — Sensitivity Tables
> For key parameters, show how output changes as input varies.
> Example: "How does wheelspin distance change as TC level goes 0 → 3?"

- [x] `04-sensitivity-tables.md`

---

### Step 2F — Full-Brake Stop Simulation
> Simulate brake level 1.0 from 300 km/h to standstill:
> - All contributing forces (brake, aero, drag, engine braking, rolling resistance)
> - Full formulas and numeric values at each speed checkpoint
> - Two scenarios: ABS (μ_peak = 1.7) and locked wheels (μ_slide = 1.2)
> - Lockup analysis: which axle locks first and why
> - Stop time table (300 → 0 in 50 km/h segments)
> - Why constant-deceleration models produce physically wrong results

- [x] `02F-full-brake-stop-simulation.md`

---

### Step 2G — Active Suspension Simulation
> Five simulation scenarios for the active suspension system:
> - Anti-pitch under braking (0.5g → 5.0g) across all three modes
> - Anti-roll in cornering (0.5g → 3.5g lateral)
> - Bump and kerb absorption (5 mm → 120 mm), including saturation thresholds
> - Ground effect vs ride height (downforce delta table)
> - Speed-adaptive ride height targets and aero recovery per mode

- [x] `02G-active-suspension-simulation.md`

---

### Step 2H — Aerodynamics Simulation
> Four simulation tables validating the aerodynamics parameter set:
> - Downforce and drag vs speed (0–300 km/h) — force values, drag/weight and downforce/weight ratios, crossover speeds
> - Net normal load per axle at speed — rear tire load, load-adjusted grip force, μ_adj across speed range
> - Ground effect sensitivity — ride height → GE_coeff → rear tire grip at 200 km/h for all suspension modes
> - Wing configuration comparison (LOW / MEDIUM / HIGH) at 150, 200, 250 km/h — drag penalty vs grip gain tradeoff

- [x] `02H-aerodynamics-simulation.md`

---

### Step 5 — Event State Machines
> For events with distinct phases (lockup, spin, aquaplane, snap oversteer):
> state diagram with entry conditions, active state behavior, and recovery conditions.

- [x] `05-state-machines.md`

---

## Progress Summary

| Step | Deliverable | Status |
|---|---|---|
| 1 | Parameter Registry | **Done** |
| 2 | Interaction Matrix | **Done** |
| 2A | Engine & Drivetrain Baseline | **Done** |
| 2B | Per-Gear Performance Table | **Done** |
| 2C | Throttle-to-Speed Mapping | **Done** |
| 2D | Full-Throttle Acceleration Run | **Done** |
| 2E | Lift and Coast Simulation | **Done** |
| 2F | Full-Brake Stop Simulation | **Done** |
| 2G | Active Suspension Simulation | **Done** |
| 2H | Aerodynamics Simulation | **Done** |
| 3 | Causal Chains (×10) | **Done** |
| 3T | Tire Physics Simulation | **Done** |
| 3A | Car Dynamics & Balance Simulation | **Done** |
| 4 | Sensitivity Tables | **Done** |
| 5 | Event State Machines | **Done** |
| 6 | Suzuka Circuit Suspension — Steps 1–2 (input params + braking) | **In Progress** |
