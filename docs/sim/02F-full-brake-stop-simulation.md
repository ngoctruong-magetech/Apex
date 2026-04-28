# 02F — Full-Brake Stop Simulation (300 km/h → 0)

## Purpose

Simulate the full-braking phase: the driver releases the throttle and presses the brake pedal to brake level 1.0 (maximum input) from 300 km/h to a standstill. This document answers:

- What forces act on the car during braking, and what are the formulas?
- What values do those forces take at each speed step?
- Does brake level 1.0 cause wheel lockup, and what effect does that have?
- How long does the car take to stop from 300 km/h — and is 3 seconds correct?

All values derived from the Formula Hitech Model 2 baseline (`02A`, `02B`, `02E`).

---

## 1. Forces Acting During Braking

Five distinct forces contribute to vehicle deceleration when the brakes are applied. They do not all behave the same way — some are constant, some scale with speed, and one depends on whether the wheels have locked.

---

### 1.1 Hydraulic Brake Force (F_brake)

The most important force. The hydraulic caliper clamps the disc and resists wheel rotation. This is what "brake level 1.0" commands.

The maximum brake force the tires can actually transmit is governed by:

```
F_brake_max = μ × N_total
// F_brake_max — Maximum Brake Force — N, limited by tire-road friction
// μ           — Tire Friction Coefficient — dimensionless; 1.7 peak (rolling), 1.2 sliding (locked)
// N_total     — Total Normal Load — N, sum of gravity and aerodynamic downforce on all four tires

where:
  μ       = tire friction coefficient (see below)
  N_total = total vertical load on all four tires (N)
           = m × g + F_aero_front + F_aero_rear
           // m           — Car Mass — kg
           // g           — Gravitational Acceleration — 9.81 m/s²
           // F_aero_front — Front Aerodynamic Downforce — N, speed-dependent
           // F_aero_rear  — Rear Aerodynamic Downforce — N, speed-dependent
           = 689 × 9.81 + F_aero_total
           = 6,759 + F_aero_total (N)
```

> **Why weight transfer does not change the total:** Under braking, load transfers from rear to front by ΔFz. This adds ΔFz to the front axle and subtracts ΔFz from the rear — they cancel in the sum. N_total depends only on gravity and aero, not on how load distributes between axles.

**Two friction regimes:**

| Condition | Coefficient | Name | Force |
|---|---|---|---|
| Wheels rolling (no lockup, ABS) | **μ_peak = 1.7** | Peak grip | F_brake = 1.7 × N_total |
| Wheels locked (no ABS) | **μ_slide = 1.2** | Sliding friction | F_brake = 1.2 × N_total |

The difference between 1.7 and 1.2 is **~30% less braking force** when locked. That is the penalty for lockup.

---

### 1.2 Aerodynamic Downforce (effect on grip)

Aero downforce presses the car harder into the tarmac — increasing N_total and therefore increasing maximum brake force. At high speed, this effect is enormous.

```
F_aero_front = k_front × v²  = 0.599 × v²  (N, v in m/s)
// F_aero_front — Front Axle Aerodynamic Downforce — N, increases tire normal load on front axle
// k_front      — Front Downforce Constant — N/(m/s)², = ½ × ρ × CL_front × A_ref

F_aero_rear  = k_rear  × v²  = 0.712 × v²  (N, v in m/s)
// F_aero_rear  — Rear Axle Aerodynamic Downforce — N
// k_rear       — Rear Downforce Constant — N/(m/s)², = ½ × ρ × CL_rear × A_ref

F_aero_total = (0.599 + 0.712) × v²  = 1.311 × v²
// F_aero_total — Total Aerodynamic Downforce — N, sum of front and rear
// v            — Vehicle Speed — m/s

Downforce at 300 km/h (v = 83.3 m/s):
  F_aero_total = 1.311 × 6,944 = 9,103 N ← more than the car's own weight (6,759 N)

Downforce at 50 km/h (v = 13.9 m/s):
  F_aero_total = 1.311 × 193 = 253 N      ← almost nothing
```

**Key consequence:** At 300 km/h, the tires are supporting nearly twice the car's weight. Brake force is proportionally massive. At 50 km/h, the tires support only the car's static weight — brake force is much lower. This is why braking deceleration is NOT constant — it falls off sharply as speed decreases.

---

### 1.3 Aerodynamic Drag (F_drag)

Air resistance acts in the opposite direction to motion. At high speed, drag is a major contributor to braking deceleration — even without touching the brake pedal.

```
F_drag = k × v²  = 0.735 × v²  (N, v in m/s)
// F_drag — Aerodynamic Drag Force — N, opposes forward motion
// k      — Drag Constant — N/(m/s)², = ½ × ρ × CdA = 0.735
// v      — Vehicle Speed — m/s
```

| Speed (km/h) | v (m/s) | F_drag (N) | Contribution |
|---|---|---|---|
| 300 | 83.3 | 5,104 | Significant (~15% of total at 300 km/h with brakes) |
| 200 | 55.6 | 2,268 | Moderate (~10%) |
| 100 | 27.8 | 567 | Small (~4%) |
| 50 | 13.9 | 142 | Negligible (~1%) |

---

### 1.4 Engine Braking (F_EB)

With the throttle closed and a gear engaged, the engine resists wheel rotation through pumping and friction losses (see `02E`). During a full braking run the driver downshifts sequentially, keeping the engine in the power band for the best available engine braking per gear.

```
F_EB = T_eb(RPM, EB_level) × CR × 0.87 / 0.335
// F_EB      — Engine Braking Force — N, at-wheel resistive force from drivetrain overrun
// T_eb      — Engine Braking Torque at crank — Nm, depends on RPM zone and EB dial
// EB_level  — Engine Braking Dial Setting — integer 0–6
// CR        — Combined Gear Ratio — dimensionless
// 0.87      — Drivetrain Efficiency — fraction (1 − 0.13 drivetrain loss)
// 0.335     — Rear Wheel Radius — m

where:
  T_eb  = engine braking torque at crank (Nm) — depends on RPM zone and EB dial
  CR    = combined gear ratio for the engaged gear
  0.87  = 1 − drivetrain loss (13%)
  0.335 = rear wheel radius (m)
```

F_EB at EB dial = 2 (default), per gear:

| Gear | CR | RPM at example speed | T_eb (Nm) | F_EB (N) |
|---|---|---|---|---|
| 6th | 5.677 | 13,489 at 300 km/h — High zone | 104 | **1,533** |
| 5th | 6.290 | 12,461 at 250 km/h — High zone | 104 | **1,699** |
| 4th | 6.964 | 11,032 at 200 km/h — Mid zone | 80 | **1,447** |
| 3rd | 8.045 | 9,561 at 150 km/h — Mid zone | 80 | **1,671** |
| 2nd | 9.388 | 7,437 at 100 km/h — Low-mid zone | 64 | **1,560** |
| 1st | 10.979 | 4,348 at 50 km/h — Low zone | 40 | **1,140** |

Engine braking contributes a roughly constant ~1,300–1,700 N across the speed range — a minor but meaningful boost to total braking force throughout the run.

---

### 1.5 Rolling Resistance (F_rr)

Tire deformation friction against the track. Constant across speed.

```
F_rr  = μ_rr × m × g = 0.018 × 689 × 9.81 = 122 N
// F_rr  — Rolling Resistance Force — N, constant tire deformation friction
// μ_rr  — Rolling Resistance Coefficient — dimensionless, 0.018 for race slick on dry tarmac
// m     — Car Mass — kg
// g     — Gravitational Acceleration — 9.81 m/s²
```

> **Note on locked wheels:** Once the wheel stops rotating, rolling resistance is subsumed into sliding friction (μ_slide × N). The 122 N is still included here for the ABS scenario; for the locked scenario its contribution is absorbed and effectively part of F_brake.

---

### 1.6 Weight Transfer During Braking

Under braking, longitudinal weight transfer moves load forward. This affects **axle-level lockup analysis** (which axle hits its limit first), though not the total braking force.

```
ΔFz = F_brake_total × (h_CG / Wheelbase)
// ΔFz           — Longitudinal Weight Transfer — N, load shift from rear to front under braking
// F_brake_total — Total Brake Force — N
// h_CG          — Center of Gravity Height — m, 0.28 m above ground
// Wheelbase     — Distance between front and rear axle centerlines — m, 3.15 m
    = F_brake_total × (0.28 / 3.15)
    = F_brake_total × 0.0889

N_front_dynamic = N_front_static + F_aero_front + ΔFz   ← load increases during braking
N_rear_dynamic  = N_rear_static  + F_aero_rear  − ΔFz   ← load decreases during braking
// N_front_dynamic — Front Axle Dynamic Normal Load — N
// N_rear_dynamic  — Rear Axle Dynamic Normal Load — N
// N_front_static  — Front Axle Static Normal Load — N, from weight distribution at rest
// N_rear_static   — Rear Axle Static Normal Load — N
```

**Optimal front brake bias** = N_front_dynamic / N_total_dynamic.

With the Formula Hitech's 57.2% rear static weight bias and strong rear aero loading, the optimal front bias during braking is ~58–60% across all speeds. The default 56% front bias is slightly below optimal, meaning the rear axle hits its traction limit before the front. At maximum brake force the rear is the first axle to approach lockup.

---

## 2. Lockup Analysis — Does Brake Level 1.0 Lock the Wheels?

### Without ABS

The car's hydraulic brake system can produce more clamping force than the tires can transmit. At brake level 1.0, the commanded clamping force exceeds tire grip at all speeds in this car. Both axles lock.

**At 300 km/h** — rear axle lockup condition:

| Quantity | Formula | Value |
|---|---|---|
| N_rear_dynamic | 3,866 + 4,944 − ΔFz | 6,413 N (with ΔFz = 2,397 N) |
| Rear grip limit (μ_peak) | 1.7 × 6,413 | 10,902 N |
| Rear commanded (44%) | 0.44 × 26,965 | 11,865 N |
| Margin | 11,865 > 10,902 | **+963 N over limit → LOCKS** |

Once both axles lock, brake force drops from μ_peak = 1.7 to μ_slide = 1.2 — a 29% reduction. From 300 km/h, the car still decelerates at 3.8g initially because aero downforce keeps total normal load very high. As speed drops and aero fades, available brake force decreases significantly.

### With ABS

ABS modulates brake pressure to keep slip ratio below the lockup threshold (~15% front, ~18% rear). The tires remain at peak grip (μ_peak = 1.7) throughout the stop. ABS produces **~25% more braking force** than locked wheels and maintains steering authority.

---

## 3. Master Formulas

```
F_total = F_brake + F_drag + F_EB + F_rr
// F_total — Total Deceleration Force — N, sum of all braking contributions

F_brake (ABS)    = 1.7 × (6,759 + 1.311 × v_ms²)
// F_brake — Hydraulic Brake Force — N; μ_peak = 1.7 with ABS (wheels rolling at peak slip)
// v_ms    — Vehicle Speed — m/s

F_brake (locked) = 1.2 × (6,759 + 1.311 × v_ms²)
// μ_slide = 1.2 — Sliding Friction Coefficient — dimensionless, when wheels are fully locked

F_drag           = 0.735 × v_ms²
// F_drag  — Aerodynamic Drag Force — N; 0.735 = ½ × ρ × CdA

F_EB             = T_eb(RPM_zone) × CR × 0.87 / 0.335
// F_EB    — Engine Braking Force — N, from drivetrain overrun in engaged gear

F_rr             = 122 N
// F_rr    — Rolling Resistance Force — N, constant at default car mass

a (m/s²)         = F_total / 689
// a       — Deceleration — m/s²

a in g           = a / 9.81
// a in g  — Deceleration in g-units — 1.0 g = 9.81 m/s²
```

---

## 4. Main Simulation Table — 300 km/h → 0, Brake Level 1.0

> Car mass = 689 kg (50 kg fuel), EB dial = 2 (default), dry tarmac, default downforce.
> Gear column = appropriate gear for each speed during a sequential downshift braking run.

### 4.1 Force Breakdown at Each Checkpoint

| Speed | v (m/s) | Gear | F_aero (N) | F_drag (N) | N_total (N) | F_EB (N) | F_rr (N) |
|---|---|---|---|---|---|---|---|
| **300 km/h** | 83.3 | 6th | 9,103 | 5,104 | 15,862 | 1,533 | 122 |
| **250 km/h** | 69.4 | 5th | 6,322 | 3,544 | 13,081 | 1,699 | 122 |
| **200 km/h** | 55.6 | 4th | 4,047 | 2,268 | 10,806 | 1,447 | 122 |
| **150 km/h** | 41.7 | 3rd | 2,277 | 1,276 | 9,036 | 1,671 | 122 |
| **100 km/h** | 27.8 | 2nd | 1,012 | 567 | 7,771 | 1,560 | 122 |
| **50 km/h** | 13.9 | 1st | 253 | 142 | 7,012 | 1,140 | 122 |
| **0 km/h** | 0 | — | 0 | 0 | 6,759 | 0 | 122 |

### 4.2 Total Force and Deceleration

| Speed | F_brake ABS (N) | F_total ABS (N) | **a ABS (g)** | F_brake Locked (N) | F_total Locked (N) | **a Locked (g)** |
|---|---|---|---|---|---|---|
| **300 km/h** | 26,965 | 33,724 | **4.99g** | 19,034 | 25,793 | **3.82g** |
| **250 km/h** | 22,238 | 27,603 | **4.09g** | 15,697 | 21,062 | **3.12g** |
| **200 km/h** | 18,370 | 22,207 | **3.28g** | 12,967 | 16,804 | **2.49g** |
| **150 km/h** | 15,361 | 18,430 | **2.73g** | 10,843 | 13,912 | **2.06g** |
| **100 km/h** | 13,211 | 15,460 | **2.29g** | 9,325 | 11,574 | **1.71g** |
| **50 km/h** | 11,920 | 13,324 | **1.97g** | 8,414 | 9,818 | **1.45g** |
| **0 km/h** | 11,490 | 11,612 | **1.72g** | 8,111 | 8,233 | **1.22g** |

> **The deceleration profile is not constant.** It peaks near 5g at 300 km/h (aero-boosted) and falls to ~1.7g near standstill (mechanical grip only). This shape is physically mandatory — it cannot be flat.

---

### 4.3 Stop Time per Segment

Using average deceleration across each 50 km/h step (Δv = 13.89 m/s):

| Segment | a_avg ABS (m/s²) | **Time ABS (s)** | a_avg Locked (m/s²) | **Time Locked (s)** |
|---|---|---|---|---|
| 300 → 250 km/h | 44.5 | **0.31** | 34.0 | **0.41** |
| 250 → 200 km/h | 36.2 | **0.38** | 27.5 | **0.51** |
| 200 → 150 km/h | 29.5 | **0.47** | 22.3 | **0.62** |
| 150 → 100 km/h | 24.6 | **0.57** | 18.5 | **0.75** |
| 100 → 50 km/h | 20.9 | **0.67** | 15.6 | **0.89** |
| 50 → 0 km/h | 18.1 | **0.77** | 13.1 | **1.06** |
| **Total** | — | **~3.2 s** | — | **~4.2 s** |

---

### 4.4 Force Contribution Breakdown

**What fraction of total deceleration comes from each source:**

| Speed | F_brake | % | F_drag | % | F_EB | % | F_rr | % |
|---|---|---|---|---|---|---|---|---|
| **300 km/h (ABS)** | 26,965 | **80%** | 5,104 | **15%** | 1,533 | 5% | 122 | <1% |
| **300 km/h (locked)** | 19,034 | **74%** | 5,104 | **20%** | 1,533 | 6% | 122 | <1% |
| **200 km/h (ABS)** | 18,370 | **83%** | 2,268 | **10%** | 1,447 | 7% | 122 | 1% |
| **100 km/h (ABS)** | 13,211 | **85%** | 567 | **4%** | 1,560 | **10%** | 122 | 1% |
| **50 km/h (ABS)** | 11,920 | **89%** | 142 | **1%** | 1,140 | **9%** | 122 | 1% |

> Hydraulic braking dominates throughout. Drag contributes meaningfully only above 200 km/h. Engine braking is a steady ~5–10% contributor that grows in relative importance at low speed.

---

## 5. Why 3 Seconds Feels Wrong (and What the Physics Actually Says)

### What the simulation shows

| Scenario | Time (300 → 0) | Notes |
|---|---|---|
| ABS on, μ_peak = 1.7 | **~3.2 s** | Optimal threshold braking, no lockup |
| No ABS, wheels locked, μ_slide = 1.2 | **~4.2 s** | Both axles lock immediately at brake 1.0 |
| Constant 2.83g (naïve implementation) | **3.0 s flat** | Uniform deceleration from 83.33/3.0 m/s² |

**A 3-second stop is physically plausible only with ABS and μ = 1.7 peak grip throughout.** Without ABS, locked wheels produce ~4.2 seconds — notably longer. If the game reaches 3 seconds with locked wheels, the friction coefficient is too high or an additional force is being applied incorrectly.

### The shape problem

Even if total time happens to match, a constant-deceleration model is physically wrong:

| Speed | Constant 2.83g (3s model) | Correct ABS profile | Correct Locked profile |
|---|---|---|---|
| 300 km/h | 2.83g | **4.99g** | 3.82g |
| 200 km/h | 2.83g | 3.28g | 2.49g |
| 100 km/h | 2.83g | 2.29g | 1.71g |
| 50 km/h | 2.83g | **1.97g** | **1.45g** |

A constant-deceleration model:
- **Undershoots** at high speed: lacks the violent initial bite that comes from aero-boosted grip (should be ~5g, not ~3g)
- **Overshoots** at low speed: applies 2.83g when mechanics allow only ~1.7–2g (impossible without aero assist)

Below ~80 km/h, the maximum physically achievable deceleration with pure mechanical grip (μ × g = 1.7 × 9.81 = 16.7 m/s² = 1.70g) is **below** the constant-model value. A constant 2.83g implementation stops the car too quickly at low speed — the car appears to "snap" to a stop just before standstill rather than trailing off progressively.

### What correct braking should feel like

1. **Brake input:** Immediate violent forward pitch — 4–5g at 300 km/h is extreme deceleration
2. **Mid-range (200–150 km/h):** Force settling — still 2.5–3g but clearly less aggressive than peak
3. **Low speed (below 100 km/h):** Progressive trailing off — 1.5–2g, the car slows more gradually
4. **Near standstill:** Gentle, controlled — ~1.2–1.7g; feels like it "bleeds off" the last speed

The player should feel the braking as a dynamic curve, not a wall.

---

## 6. Wheel Skid / Slide States

| State | Condition | μ | Effect | Visual Cue |
|---|---|---|---|---|
| **Rolling (ABS or threshold)** | Slip ratio < 15% | 1.7 | Maximum braking, steering maintained | — |
| **Front lockup** | Front slip > 15% | 1.2 front | Steering authority = 0, braking degrades | White smoke front, straight-tracking |
| **Rear lockup** | Rear slip > 18% | 1.2 rear | Rear steps out, spin risk on corner entry | White smoke rear, yaw instability |
| **Full lockup (both)** | Both axles locked | 1.2 both | ~29% braking penalty, no steering | Full white smoke, flat-spots forming |
| **Flat-spot** | After ~0.5–1 s lockup | < 1.2 damaged | Persistent vibration through wheel, uneven wear | Vibration cue |

**Which axle locks first at brake 1.0:**
With 56% front bias and this car's 57.2% rear static mass + rear aero, the optimal front brake share during braking is ~58–60%. The 56% default slightly under-loads the front — meaning **the rear axle reaches its grip limit first** under maximum straight-line braking. Once the rear locks on a straight, the car remains stable (steering still works, rear slides symmetrically). On a corner entry, rear lockup at brake 1.0 is the primary spin trigger.

---

## 7. Summary

| Parameter | Value |
|---|---|
| μ_peak (no lockup / ABS) | **1.7** |
| μ_slide (locked wheels) | **1.2** |
| Peak deceleration at 300 km/h (ABS) | **~5.0g** |
| Peak deceleration at 300 km/h (locked) | **~3.8g** |
| Deceleration at near-zero (ABS) | **~1.7g** |
| Deceleration at near-zero (locked) | **~1.2g** |
| Time to stop from 300 km/h (ABS) | **~3.2 seconds** |
| Time to stop from 300 km/h (locked) | **~4.2 seconds** |
| Axle that locks first (56% front bias) | **Rear** (on straights) |
| Correct implementation | Variable decel curve — high at entry, falling to low near stop |
