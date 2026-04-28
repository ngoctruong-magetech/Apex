# CHAIN-04 — Lift-Off Mid-Corner: Snap Oversteer

## Scenario

The driver is mid-corner in 3rd gear at 130 km/h, using 95% of available rear lateral grip (at the edge of the car's balance). They suddenly release the throttle completely. Engine braking loads the rear wheels while weight shifts forward — pushing the inside rear tire past its combined slip limit and triggering snap oversteer.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 130 km/h |
| Gear | 3rd (CR = 8.045) |
| RPM | 8,284 |
| Throttle | Suddenly 100% → 0% |
| Corner radius | 116 m |
| Lateral g | 1.15g (95% of max 1.21g) |
| Coast ramp lock rate | 25% (default — relatively open) |
| EB Level | 2 (default) |
| Fuel | 50 kg → 689 kg |

---

## Step-by-Step Chain

### Step 1 — Rear Lateral Grip Limit at 130 km/h

```
Rear normal force:
  Static: 3,864 N
  Aero:   2,200 × (130/200)² = 929 N
// 2,200   — Rear Wing Downforce Coefficient × Reference Area — N at 200 km/h reference speed
  Total:  4,793 N

Max rear lateral:   4,793 × 1.7 = 8,148 N
// μ = 1.7 — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound
Max lateral g:      8,148 / (689 × 9.81) = 1.21g
```

At 95% utilization (entry condition): **F_lat_rear = 6,926 N (1.15g)**

### Step 2 — Engine Braking Force on Lift-Off

RPM at 130 km/h in 3rd: 8,284 → **Low-mid zone (T_eb = 64 Nm)**

```
F_EB = T_eb × CR × 0.87 / r_wheel
// F_EB   — Engine Braking Force — N, resistive torque from drivetrain transmitted to rear wheels on throttle lift
// T_eb   — Engine Braking Torque — Nm, resistive torque produced by the V10 on overrun at current RPM
// CR     — Combined Ratio — dimensionless, gear ratio × final drive ratio (3rd gear = 8.045)
// 0.87   — Drivetrain Efficiency — dimensionless fraction (87%)
// r_wheel — Wheel Radius — m, distance from hub center to contact patch
     = 64 × 8.045 × 0.87 / 0.335
     = 1,337 N  (total rear axle)

F_drag = 0.735 × (130/3.6)² = 957 N
// F_drag — Aerodynamic Drag Force — N, air resistance opposing forward motion
// 0.735  — Drag Coefficient × Frontal Area × ½ρ — N·s²/m², combined drag constant at reference conditions
F_rr   = 122 N
// F_rr   — Rolling Resistance Force — N, tire deformation and road surface friction opposing motion
F_total_decel = 2,416 N → a = 3.51 m/s² (0.36g)
// a      — Deceleration — m/s², rate of speed reduction on lift-off
```

### Step 3 — Longitudinal Weight Transfer on Lift

```
ΔFz_long = m × a_decel × h_CG / Wheelbase
// ΔFz_long — Longitudinal Weight Transfer — N, normal force shifted to front axle during deceleration
// a_decel  — Deceleration — m/s², total deceleration rate from engine braking + drag + rolling resistance
// h_CG     — Center of Gravity Height — m, vertical distance from ground to car mass center (0.28 m)
          = 689 × 3.51 × 0.28 / 3.15
          = 215 N  (transferred to front axle)
```

Rear axle loses **215 N** of normal force on lift-off.

### Step 4 — Lateral Weight Transfer in Corner

At 1.15g cornering, lateral weight transfer across the rear axle:
```
ΔFz_lat_rear = m × a_lat × h_CG / track_rear
// ΔFz_lat_rear — Lateral Weight Transfer at Rear Axle — N, normal force shifted across rear tires during cornering
// a_lat        — Lateral Acceleration — m/s², centripetal acceleration in the corner (1.15 × 9.81)
// track_rear   — Rear Track Width — m, distance between rear tire contact patch centers (1.55 m)
             = 689 × (1.15 × 9.81) × 0.28 / 1.55
             = 689 × 11.28 × 0.28 / 1.55
             = 2,176 / 1.55
             = 1,404 N across the rear axle
```

Per rear tire (±702 N):
- **Outside rear**: 1,932 + 465 (aero/2) + 702 = **3,099 N**
- **Inside rear**: 1,932 + 465 (aero/2) − 702 = **1,695 N**

After lift-off (−107 N each from longitudinal transfer):
- **Outside rear**: 3,099 − 107 = **2,992 N**
- **Inside rear**: 1,695 − 107 = **1,588 N**

### Step 5 — Friction Circle Check at Inside Rear

The inside rear tire is carrying both lateral load AND engine braking. Check if combined demands exceed its friction circle:

```
Inside rear normal force:  1,588 N
Friction circle limit:     1,588 × 1.7 = 2,700 N
// μ = 1.7           — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound

Lateral demand (95% of μ, proportional to normal):
  F_lat_inside = 0.95 × 1,588 × 1.7 = 2,564 N
// F_lat_inside      — Lateral Force Demand at Inside Rear Tire — N, cornering force required at 95% lateral utilization

Remaining longitudinal grip:
  F_long_available = √(2,700² − 2,564²)
// F_long_available  — Remaining Longitudinal Grip (friction circle) — N, available traction/braking force after lateral demand is subtracted
                   = √(7,290,000 − 6,574,096)
                   = √715,904
                   = 846 N
```

Engine braking force at inside rear with open coast diff (25% lock):
- With 25% lock, the lighter inside rear absorbs more of the EB torque when wheel speed diverges
- Estimated inside share: **~60% of total F_EB** = 0.60 × 1,337 = **802 N**

```
EB demand at inside rear:   802 N
Available longitudinal:     846 N
Margin:                     44 N  (<6% remaining — critically close)
```

This is the edge. A **slight perturbation** (road bump, curb, additional yaw) pushes the inside rear over the circle.

> **At 98% lateral utilization (1.18g):** remaining longitudinal = 420 N → EB demand 802 N far exceeds it → immediate friction circle breach.

### Step 6 — Inside Rear Breaks Away

When the inside rear exceeds its friction circle:
1. Tire loses both lateral AND longitudinal grip simultaneously
2. The wheel's deceleration is unrestrained — it decelerates faster than the car
3. The outside rear continues gripping → **differential longitudinal force between the two rear wheels**
4. This differential force generates a **yaw moment** around the car's vertical axis:

```
Yaw moment = (F_EB_outside − F_EB_inside_post-slip) × (track_rear / 2)
// Yaw moment        — Yaw Moment — Nm, rotational force about the car's vertical axis causing the rear to swing
// F_EB_outside      — Engine Braking Force at Outside Rear Tire — N, retained EB force on the gripping outside wheel
// F_EB_inside_post-slip — Engine Braking Force at Inside Rear After Slip — N, reduced EB force once inside wheel loses traction
// track_rear / 2   — Rear Half-Track Width — m, moment arm for yaw force calculation (0.775 m)
           ≈ (535 − ~200) × 0.775
           ≈ 335 × 0.775
           ≈ 260 Nm  (rotating car outward)
```

5. Yaw rate increases rapidly → rear swings outward → **snap oversteer**

### Step 7 — The "Snap" Character

The snap is rapid because:
- At 95% lateral, there is almost no margin before the combined slip circle is breached
- The transition from grip to slip on the inside rear is not gradual — the tire curve falls sharply past peak slip angle
- The diff's 25% coast lock cannot rebalance the torque fast enough
- The active suspension cannot correct the yaw motion — it controls ride height, not yaw

Time from throttle release to yaw rate increase: **~80–150 ms** (one to two tire response cycles)

---

## Outcome

| Effect | Value |
|---|---|
| Yaw moment at snap | ~260 Nm |
| Rear swing angle (if uncorrected over 500ms) | ~15–25° |
| Available correction window | ~200–400 ms (very narrow) |
| Consequence if uncorrected | Full spin — car rotates past recovery point |

---

## Recovery

1. **Anticipate** — feel the brief "squirm" warning (rear twitches 50–80 ms before snap)
2. **Counter-steer**: immediate opposite lock — steer into the slide direction
3. **Throttle**: re-apply partial throttle (~30%) to load the rear tires again and stabilize
4. **Do NOT brake**: braking adds longitudinal load to already-overloaded rear — deepens the snap

Recovery window at 130 km/h: ~300 ms — fast but not impossible with practiced inputs.

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Coast ramp lock | 25% → 55% | Diff distributes EB more evenly — both rear wheels decelerate together → no differential yaw moment → snap oversteer suppressed |
| Coast ramp lock | 25% → 10% (open) | Even more uneven EB distribution → snap occurs at lower lateral utilization (~85%) |
| EB Level | 2 → 0 | F_EB drops to 490 N → demand at inside rear (~294 N) < available longitudinal (846 N) → no snap |
| EB Level | 2 → 6 | F_EB rises to 2,451 N → inside rear demand ~1,471 N >> available 846 N → snap occurs even at 85% lateral |
| Lateral utilization | 95% → 80% | Remaining longitudinal grip = 1,577 N → inside EB demand 802 N < 1,577 N → no snap oversteer |
| Stability Assist | Off → Low | Yaw correction activates at detected snap — catches the rear within 150 ms — narrows but survives |
| Speed | 130 km/h → 100 km/h | Less aero, lower lateral limit, lower EB — overall forces smaller — snap threshold at different utilization |
