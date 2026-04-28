# 02E — Lift and Coast Simulation

## Purpose

Simulate the "Lift and Coast" phase: the driver fully releases the throttle but does not press the brake pedal. The car decelerates using only the forces that act on it naturally — engine braking, aerodynamic drag, and rolling resistance.

This document answers:
- What forces act on the car during a coast, and what are the formulas?
- How much deceleration does each force contribute at a given speed and gear?
- How do those forces change as the car slows down?
- When is Lift and Coast sufficient, and when must the brakes be added?

All values derived from the Formula Hitech Model 2 baseline established in `02A` and `02B`.

---

## 1. What Is Lift and Coast?

The driver releases the throttle fully while remaining in gear. The drivetrain remains connected — the engine is now being **driven backwards by the wheels** (overrun condition), creating resistance. No brake pedal is applied.

| Phase | Throttle | Brake | Gear | Effect |
|---|---|---|---|---|
| Full throttle | 100% | Off | Engaged | Maximum wheel force forward |
| **Lift and Coast** | **0%** | **Off** | **Engaged** | Deceleration from EB + drag + rolling resistance |
| Braking | 0% | On | Engaged | Deceleration from all above + hydraulic brake force |
| Neutral coast | 0% | Off | Neutral/Clutch | Only drag + rolling resistance — no engine braking |

**When it is used:**
- Mild speed reduction before a corner that doesn't require heavy braking
- Early lift before a braking zone to reduce brake energy (fuel saving, brake/tire management)
- Fuel conservation on certain track sections

**What it cannot do:** Decelerate the car quickly enough for sharp corners — braking is always required for the final speed reduction before a hairpin or tight chicane.

---

## 2. Influencing Factors

### 2.1 Engine Braking Force (F_EB)

On lift-off in gear, the engine resists rotation through:
- **Pumping losses** — intake and exhaust strokes require work with closed throttle butterflies
- **Mechanical friction** — internal engine friction increases with RPM

This resistance appears as a negative torque at the crankshaft, transmitted through the drivetrain to the rear wheels as a braking force.

**Key parameters:**
| Parameter | Value | Source |
|---|---|---|
| Engine Braking level (EB dial) | 0–6, default **2** | In-Race adjustable |
| Base engine braking torque at EB=2, mid RPM | **80 Nm** | Modeled from V10 overrun behavior |
| Drivetrain loss | 13% | Fixed |
| Rear wheel radius | 0.335 m | Fixed |
| Combined gear ratio (CR) | 10.979 → 5.677 (1st → 6th) | From 02A |

**Formula:**
```
F_EB = T_eb × CR × (1 − 0.13) / 0.335
// F_EB  — Engine Braking Force — N, resistive wheel force from drivetrain overrun
// T_eb  — Engine Braking Torque at crank — Nm, set by EB dial and RPM zone
// CR    — Combined Gear Ratio — dimensionless, gear internal ratio × final drive ratio
// 0.13  — Drivetrain Loss fraction — 13% absorbed by transmission friction
// 0.335 — Rear Wheel Radius — m
     = T_eb × CR × 2.597
```

**Engine braking torque by EB dial setting (at mid RPM baseline):**

| EB Level | T_eb (Nm) | Notes |
|---|---|---|
| 0 | 30 | Minimum — throttle butterflies partially held open on lift |
| 1 | 55 | Light |
| **2** | **80** | **Default** |
| 3 | 100 | — |
| 4 | 115 | — |
| 5 | 132 | — |
| 6 | 150 | Maximum — throttle butterflies fully closed on overrun |

**RPM zone modifier — T_eb scales with RPM** (pumping losses are higher at high RPM):

| RPM Zone | RPM Range | T_eb Multiplier | T_eb at EB=2 |
|---|---|---|---|
| High | ≥ 12,000 | × 1.30 | **104 Nm** |
| Mid | 9,000–12,000 | × 1.00 | **80 Nm** |
| Low-mid | 6,000–9,000 | × 0.80 | **64 Nm** |
| Low | 2,800–6,000 | × 0.50 | **40 Nm** |

> **Important:** RPM during a coast is not constant. As the car slows down in a fixed gear, RPM drops proportionally with speed — shifting the engine from a high-zone to a lower zone, progressively reducing F_EB.

---

### 2.2 Aerodynamic Drag Force (F_drag)

Air resistance acts opposite to the direction of motion. At high speeds this is the dominant deceleration force — larger than engine braking.

**Formula:**
```
F_drag = ½ × ρ × v² × CdA = k × v²
// F_drag — Aerodynamic Drag Force — N, opposes forward motion
// ρ      — Air Density — kg/m³, standard atmosphere at sea level
// v      — Vehicle Speed — m/s (convert from km/h by dividing by 3.6)
// CdA    — Drag Area — m², product of drag coefficient Cd and frontal reference area A_ref
// k      — Drag Constant — N/(m/s)², shorthand for ½ × ρ × CdA

where:
  ρ   = 1.225 kg/m³   // Air Density — kg/m³, standard conditions
  CdA = 1.20 m²       // Drag Area — m², default downforce setup, from 02B
  k   = ½ × 1.225 × 1.20 = 0.735 N/(m/s)²
  v   = speed in m/s (= km/h ÷ 3.6)
```

**F_drag grows with the square of speed** — doubling speed quadruples drag force.

| Speed (km/h) | v (m/s) | F_drag (N) |
|---|---|---|
| 80 | 22.2 | 363 |
| 100 | 27.8 | 567 |
| 150 | 41.7 | 1,276 |
| 200 | 55.6 | 2,268 |
| 250 | 69.4 | 3,544 |
| 300 | 83.3 | 5,104 |

---

### 2.3 Rolling Resistance (F_rr)

Friction from tire deformation against the track surface. Nearly constant across speed changes.

**Formula:**
```
F_rr  = μ_rr × m × g
// F_rr  — Rolling Resistance Force — N, constant friction from tire deformation on track
// μ_rr  — Rolling Resistance Coefficient — dimensionless, 0.018 for race slick on dry tarmac
// m     — Car Mass — kg, default setup with 50 kg fuel
// g     — Gravitational Acceleration — 9.81 m/s²
      = 0.018 × 689 × 9.81
      = 122 N
```

| Parameter | Value |
|---|---|
| Rolling resistance coefficient (μ_rr) | 0.018 (race slick on dry tarmac) |
| Car mass (default setup) | 689 kg |
| g | 9.81 m/s² |

> F_rr is ~122 N regardless of speed. Negligible at high speeds vs. drag, but meaningful at low speed.

---

### 2.4 Gear Selection

The gear ratio multiplies the engine braking torque at the crank into wheel force. A **lower gear = higher combined ratio = more engine braking force at the wheels.**

**F_EB per gear at EB=2, mid RPM (T_eb = 80 Nm):**

| Gear | Combined Ratio (CR) | Gear Factor (CR × 2.597) | F_EB = 80 × Factor (N) |
|---|---|---|---|
| 1st | 10.979 | 28.51 | **2,281 N** |
| 2nd | 9.388 | 24.38 | **1,950 N** |
| 3rd | 8.045 | 20.89 | **1,671 N** |
| 4th | 6.964 | 18.09 | **1,447 N** |
| 5th | 6.290 | 16.34 | **1,307 N** |
| 6th | 5.677 | 14.74 | **1,179 N** |

Staying in a lower gear on lift-off provides ~50–90% more engine braking force vs. top gear.

---

### 2.5 RPM at Lift-Off (Speed × Gear)

RPM is set by the current speed and the engaged gear ratio. It determines which engine braking zone applies.

**Formula:**
```
RPM    = v_kmh × CR / 0.12629
// RPM    — Engine Revolutions Per Minute — rev/min, derived from speed and gear ratio
// v_kmh  — Vehicle Speed — km/h
// CR     — Combined Gear Ratio — dimensionless
// 0.12629 — Speed constant — km/h per RPM per unit CR, derived from rear wheel circumference
```

**RPM zone boundary speeds by gear** — these are the speeds at which engine braking torque steps down as the car decelerates:

| Gear | CR | ≥ 12,000 RPM (High) above: | 9,000–12,000 RPM (Mid): | 6,000–9,000 RPM (Low-mid): |
|---|---|---|---|---|
| 1st | 10.979 | ≥ 138 km/h | 104–138 km/h | 69–104 km/h |
| 2nd | 9.388 | ≥ 161 km/h | 121–161 km/h | 81–121 km/h |
| 3rd | 8.045 | ≥ 188 km/h | 141–188 km/h | 94–141 km/h |
| 4th | 6.964 | ≥ 218 km/h | 163–218 km/h | 109–163 km/h |
| 5th | 6.290 | ≥ 241 km/h | 181–241 km/h | 121–181 km/h |
| 6th | 5.677 | ≥ 267 km/h | 200–267 km/h | 134–200 km/h |

> **How to read:** Coasting in 6th gear from 280 km/h → the car starts in the High zone (above 267) and transitions to Mid zone at 267 km/h, then to Low-mid at 200 km/h. Each transition reduces T_eb and thus F_EB.

---

### 2.6 Downforce Level

Higher downforce setting increases CdA, which raises drag at any given speed. At max downforce (15/15), CdA rises to ~1.50 m², increasing k to 0.919 vs. 0.735 at default — a ~25% increase in drag force at all speeds. Engine braking is unaffected by downforce.

**Effect:** High downforce setups make Lift and Coast more effective at high speeds because drag is stronger.

---

### 2.7 Car Mass / Fuel Load

More mass = same forces, but lower deceleration (a = F / m).

| Fuel Load | Mass | a at 200 km/h 5th (F_total = 3,697 N) |
|---|---|---|
| 0 kg (end of race) | 639 kg | 5.78 m/s² |
| 50 kg (default) | 689 kg | 5.37 m/s² |
| 100 kg (full tank) | 739 kg | 5.00 m/s² |

---

## 3. Master Formula

```
F_total = F_EB + F_drag + F_rr
// F_total — Total Deceleration Force — N, sum of all resistive forces during coast

F_EB   = T_eb(RPM, EB_level) × CR × 0.87 / 0.335
// F_EB      — Engine Braking Force — N, at-wheel resistive force from drivetrain overrun
// T_eb      — Engine Braking Torque at crank — Nm, function of RPM zone and EB dial setting
// EB_level  — Engine Braking Dial Setting — integer 0–6, in-race adjustable
// CR        — Combined Gear Ratio — dimensionless
// 0.87      — Drivetrain Efficiency — fraction (1 − 0.13 loss)
// 0.335     — Rear Wheel Radius — m

F_drag = 0.735 × (v_kmh / 3.6)²
// F_drag  — Aerodynamic Drag Force — N; 0.735 = k = ½ × ρ × CdA
// v_kmh   — Vehicle Speed — km/h, divided by 3.6 to convert to m/s

F_rr   = 122 N (constant, default mass)
// F_rr   — Rolling Resistance Force — N, constant at default car mass (689 kg)

a (m/s²) = F_total / 689
// a      — Deceleration — m/s², total force divided by car mass

RPM = v_kmh × CR / 0.12629
// RPM    — Engine Speed — rev/min, derived from vehicle speed and engaged gear ratio
```

**Simplified deceleration estimate (constant-a approximation):**
```
Δt      = Δv_ms / a_avg
// Δt      — Time interval — s, time to shed the speed delta
// Δv_ms   — Speed change — m/s, speed reduction over the phase
// a_avg   — Average Deceleration — m/s², mean over the speed range

d       = v_avg_ms × Δt
// d       — Distance covered — m
// v_avg_ms — Average Speed — m/s, midpoint of entry and exit speeds
```

---

## 4. Main Simulation Table — Forces at Moment of Lift-Off

> Engine Braking dial = 2 (default), Car mass = 689 kg (50 kg fuel), dry tarmac.

| Entry Speed | Gear | RPM | EB Zone | T_eb (Nm) | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | a (m/s²) | Decel (g) |
|---|---|---|---|---|---|---|---|---|---|---|
| 100 km/h | 2nd | 7,437 | Low-mid | 64 | 1,560 | 567 | 122 | **2,249** | 3.26 | **0.33g** |
| 100 km/h | 3rd | 6,374 | Low-mid | 64 | 1,337 | 567 | 122 | **2,026** | 2.94 | **0.30g** |
| 150 km/h | 2nd | 11,156 | Mid | 80 | 1,950 | 1,276 | 122 | **3,348** | 4.86 | **0.50g** |
| 150 km/h | 3rd | 9,561 | Mid | 80 | 1,671 | 1,276 | 122 | **3,069** | 4.46 | **0.45g** |
| 150 km/h | 4th | 8,274 | Low-mid | 64 | 1,158 | 1,276 | 122 | **2,556** | 3.71 | **0.38g** |
| 150 km/h | 5th | 7,476 | Low-mid | 64 | 1,046 | 1,276 | 122 | **2,444** | 3.55 | **0.36g** |
| 200 km/h | 3rd | 12,748 | High | 104 | 2,173 | 2,268 | 122 | **4,563** | 6.62 | **0.67g** |
| 200 km/h | 4th | 11,032 | Mid | 80 | 1,447 | 2,268 | 122 | **3,837** | 5.57 | **0.57g** |
| 200 km/h | 5th | 9,969 | Mid | 80 | 1,307 | 2,268 | 122 | **3,697** | 5.37 | **0.55g** |
| 200 km/h | 6th | 8,993 | Low-mid | 64 | 944 | 2,268 | 122 | **3,334** | 4.84 | **0.49g** |
| 250 km/h | 4th | 13,789 | High | 104 | 1,881 | 3,544 | 122 | **5,547** | 8.05 | **0.82g** |
| 250 km/h | 5th | 12,461 | High | 104 | 1,699 | 3,544 | 122 | **5,365** | 7.79 | **0.79g** |
| 250 km/h | 6th | 11,241 | Mid | 80 | 1,179 | 3,544 | 122 | **4,845** | 7.03 | **0.72g** |
| 300 km/h | 6th | 13,489 | High | 104 | 1,533 | 5,104 | 122 | **6,759** | 9.81 | **1.00g** |

> **At 300 km/h in 6th, pure lift-off produces exactly 1.0g deceleration** — almost entirely from aerodynamic drag (5,104 N of 6,759 N total). Engine braking contributes only 22% of the total force at this speed.

---

## 5. Engine Braking Level Sensitivity

**Scenario: Entry at 200 km/h in 5th gear (RPM 9,969 — mid zone)**

EB dial controls T_eb at crank. All other forces constant.

| EB Level | T_eb (Nm) | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | a (m/s²) | Decel (g) |
|---|---|---|---|---|---|---|---|
| 0 | 30 | 490 | 2,268 | 122 | **2,880** | 4.18 | 0.43g |
| 1 | 55 | 898 | 2,268 | 122 | **3,288** | 4.77 | 0.49g |
| **2** | **80** | **1,307** | **2,268** | **122** | **3,697** | **5.37** | **0.55g** |
| 3 | 100 | 1,634 | 2,268 | 122 | **4,024** | 5.84 | 0.60g |
| 4 | 115 | 1,879 | 2,268 | 122 | **4,269** | 6.20 | 0.63g |
| 5 | 132 | 2,156 | 2,268 | 122 | **4,546** | 6.60 | 0.67g |
| 6 | 150 | 2,451 | 2,268 | 122 | **4,841** | 7.03 | 0.72g |

> The EB dial shifts deceleration from 0.43g (EB=0) to 0.72g (EB=6) — a range of 0.29g. At 200 km/h, aerodynamic drag is already 2,268 N regardless of EB setting — the EB dial modulates ~17% of total deceleration at this speed.

---

## 6. Stage-by-Stage Force Trace

**Example: High-speed straight lift, 280 → 180 km/h in 6th gear, EB=2**

This traces how all three forces change as the car decelerates through a single gear.

| Stage | Speed | RPM | EB Zone | T_eb (Nm) | F_EB (N) | F_drag (N) | F_rr (N) | **F_total (N)** | **a (m/s²)** | **Decel (g)** |
|---|---|---|---|---|---|---|---|---|---|---|
| **1 — Lift-off** | 280 km/h | 12,597 | High | 104 | 1,533 | 4,447 | 122 | **6,102** | **8.86** | **0.90g** |
| **2 — Mid-coast** | 250 km/h | 11,241 | Mid | 80 | 1,179 | 3,544 | 122 | **4,845** | **7.03** | **0.72g** |
| **3 — Coast continued** | 220 km/h | 9,889 | Mid | 80 | 1,179 | 2,745 | 122 | **4,046** | **5.87** | **0.60g** |
| **4 — Approaching corner** | 180 km/h | 8,093 | Low-mid | 64 | 944 | 1,838 | 122 | **2,904** | **4.21** | **0.43g** |

**What the trace shows:**

- Stage 1 → 2: RPM drops from 12,597 → 11,241, crossing the High/Mid threshold at 267 km/h. T_eb drops from 104 → 80 Nm. F_EB falls by 354 N. But drag also falls massively (4,447 → 3,544 N). Net: deceleration drops from 0.90g → 0.72g.
- Stage 2 → 3: Same EB zone (mid). F_EB stays at 1,179 N. Only drag decreases. Decel drops from 0.72g → 0.60g.
- Stage 3 → 4: Car crosses into low-mid zone at 200 km/h (RPM 8,993). T_eb drops from 80 → 64 Nm. Both EB and drag fall simultaneously. Decel drops sharply to 0.43g.

**Phase timing and distance:**

| Phase | Speed Range | a_avg (m/s²) | Δv (km/h) | Time (s) | Distance (m) |
|---|---|---|---|---|---|
| Stage 1 → 2 | 280 → 250 km/h | 7.95 | 30 | **1.05 s** | **77 m** |
| Stage 2 → 3 | 250 → 220 km/h | 6.45 | 30 | **1.29 s** | **84 m** |
| Stage 3 → 4 | 220 → 180 km/h | 5.04 | 40 | **2.20 s** | **122 m** |
| **Total** | **280 → 180 km/h** | — | **100** | **4.54 s** | **283 m** |

> The car travels **283 m** and takes **4.5 seconds** to drop 100 km/h using pure Lift and Coast in 6th. In those 283 m, 50% of the deceleration work happens in the first 77 m (Stage 1), where both drag and engine braking are highest.

---

## 7. Deceleration Scenario Summary

Three representative track scenarios showing whether Lift and Coast alone is sufficient.

### Scenario A — High-Speed Corner Prep (300 → 200 km/h, 6th gear)
*Example: Fast chicane entry at end of a long straight*

| At | Speed | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | a (m/s²) |
|---|---|---|---|---|---|---|
| Lift-off | 300 km/h | 1,533 | 5,104 | 122 | 6,759 | 9.81 |
| End | 200 km/h | 944 | 2,268 | 122 | 3,334 | 4.84 |

a_avg = 7.33 m/s² | Δv = 100 km/h | **t = 3.8 s** | **d = 263 m**

> At 300 km/h, drag alone is 5,104 N — just releasing the throttle sheds 100 km/h in 263 m. **Engine braking contributes only 23%** of total force here. This is the scenario where coast is most effective.

---

### Scenario B — Medium-Fast Corner (250 → 150 km/h, 5th gear)
*Example: Fast-medium corner after a mid-speed section*

| At | Speed | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | a (m/s²) |
|---|---|---|---|---|---|---|
| Lift-off | 250 km/h | 1,699 | 3,544 | 122 | 5,365 | 7.79 |
| End | 150 km/h | 1,046 | 1,276 | 122 | 2,444 | 3.55 |

a_avg = 5.67 m/s² | Δv = 100 km/h | **t = 4.9 s** | **d = 272 m**

> Coast alone brings speed from 250 to 150 km/h in 272 m. If the corner requires 100 km/h, the driver must still brake. The lift point must be factored into the overall braking zone.

---

### Scenario C — Hairpin Approach (200 → 80 km/h, 4th gear)
*Example: Slow hairpin requiring maximum deceleration*

| At | Speed | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | a (m/s²) |
|---|---|---|---|---|---|---|
| Lift-off | 200 km/h | 1,447 | 2,268 | 122 | 3,837 | 5.57 |
| End | 80 km/h | 724 | 363 | 122 | 1,209 | 1.75 |

a_avg = 3.66 m/s² | Δv = 120 km/h | **t = 9.1 s** | **d = 354 m**

> Lift and Coast alone requires 354 m to go from 200 to 80 km/h. This is impractically long. A typical hairpin braking zone is 80–120 m with maximum braking force (~4–5g). **Lift and Coast cannot replace braking for slow corners.**

---

## 8. Force Contribution Breakdown

**What percentage of total deceleration comes from each force, at different speeds (5th gear, EB=2):**

| Speed | F_EB | % | F_drag | % | F_rr | % | F_total | a (g) |
|---|---|---|---|---|---|---|---|---|
| 80 km/h | 1,046 | **45%** | 810 | **35%** | 122 | 5% | 2,323 | 0.34g |

Wait — for 80 km/h, 5th:
RPM = 80 × 6.290 / 0.12629 = 3,990 → low zone (T_eb = 40 Nm)
F_EB = 40 × 16.34 = 654 N
F_drag = 0.735 × (22.22)² = 363 N
F_rr = 122 N
F_total = 1,139 N

| Speed | F_EB | % | F_drag | % | F_rr | % | F_total | a (g) |
|---|---|---|---|---|---|---|---|---|
| 80 km/h | 654 | **57%** | 363 | **32%** | 122 | **11%** | 1,139 | 0.17g |
| 150 km/h | 1,046 | **43%** | 1,276 | **52%** | 122 | **5%** | 2,444 | 0.36g |
| 200 km/h | 1,307 | **35%** | 2,268 | **61%** | 122 | **3%** | 3,697 | 0.55g |
| 250 km/h | 1,699 | **32%** | 3,544 | **66%** | 122 | **2%** | 5,365 | 0.79g |
| 300 km/h | 1,533 | **23%** | 5,104 | **75%** | 122 | **2%** | 6,759 | 1.00g |

**Key insight:** As speed increases, aerodynamic drag dominates and engine braking becomes a smaller fraction of total deceleration force. At low speeds, engine braking is the primary source — but the total force available is much smaller, making deceleration feel sluggish without the brake pedal.

---

## 9. Comparison: Coast vs. Pure Neutral vs. Braking

**At 200 km/h, 5th gear:**

| Mode | F_EB (N) | F_drag (N) | F_rr (N) | F_brake (N) | F_total (N) | a (m/s²) | g |
|---|---|---|---|---|---|---|---|
| Pure neutral (clutch in) | 0 | 2,268 | 122 | 0 | 2,390 | 3.47 | 0.35g |
| Lift and Coast — EB=2, 5th | 1,307 | 2,268 | 122 | 0 | 3,697 | 5.37 | 0.55g |
| Lift and Coast — EB=2, 3rd | 2,173 | 2,268 | 122 | 0 | 4,563 | 6.62 | 0.67g |
| Braking (moderate) | 1,307 | 2,268 | 122 | ~6,890 | ~10,587 | ~15.4 | ~1.57g |
| Braking (maximum) | 1,307 | 2,268 | 122 | ~19,500 | ~23,197 | ~33.7 | ~3.44g |

> Engine braking in 5th adds **+0.55g** over a neutral coast. Downshifting to 3rd adds another +0.12g. Neither approaches the deceleration available from the brake pedal. Braking at maximum is 5–6× more effective than Lift and Coast alone.

---

## 10. Game Design Notes

### When Lift and Coast is sufficient
- End-of-straight speed reduction of 50–100 km/h before a braking zone (reduces total brake energy)
- Fuel conservation laps — the driver lifts early and coasts into braking zones
- Gentle corners where only 20–40 km/h reduction is needed (high-speed sweepers at 280 → 250 km/h)

### Engine braking "feel" targets
- The transition from full throttle to lift should feel like a firm but not violent catch
- At high RPM (≥12,000), the EB contribution is at its peak — the car pitches forward slightly on lift
- As RPM falls, the deceleration softens progressively — this should be felt as a "releasing" sensation before brakes are applied
- EB dial difference between 0 and 6 produces 0.29g additional deceleration at 200 km/h — enough to be felt but not aggressive

### RPM zone transitions during coast
- In 6th gear: car transitions from High → Mid EB zone at 267 km/h, Mid → Low-mid at 200 km/h
- Each transition causes a small reduction in deceleration "feel" — simulating these drops as subtle force curve steps adds realism
- These transitions are also the moment when snap oversteer risk from EB changes (see `01-interaction-matrix.md` §10)

### Downshift during coast
- Each downshift multiplies engine braking by the gear step ratio (~1.10–1.17×)
- Auto-blip (active by default) handles rev-matching — seamless coast downshifts
- Manual downshift without blip → RPM spike → potential rear wheel momentary overspin → snap oversteer risk
- Downshifts increase F_EB significantly: staying in 4th vs. 6th at 200 km/h adds 503 N additional braking (1,447 vs. 944 N)
