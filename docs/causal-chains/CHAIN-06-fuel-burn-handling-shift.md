# CHAIN-06 — Fuel Burn: Handling Shift

## Scenario

Over a 24-lap stint, the car burns through 50 kg of fuel (from 50 kg at race start to 0 kg at lap 24). The car gets progressively lighter, shorter braking distances, and slightly shifts its balance. This chain traces how the handling character evolves across the full stint.

---

## Entry State

| Parameter | Lap 1 | Lap 12 | Lap 24 |
|---|---|---|---|
| Fuel remaining | 50 kg | 25 kg | 0 kg |
| Car mass | **689 kg** | **664 kg** | **639 kg** |
| Mass vs. dry baseline | +7.8% | +3.9% | **Baseline** |
| Fuel burn rate | ~2.1 kg/lap | ~2.1 kg/lap | ~2.1 kg/lap |

---

## Step-by-Step Chain

### Step 1 — Kinetic Energy vs. Mass

At 200 km/h (55.56 m/s), kinetic energy scales directly with mass:

```
KE = ½ × m × v²
// KE — Kinetic Energy — kJ (kilojoules), energy the brakes must dissipate to stop the car from current speed
// m  — Car Mass — kg, total vehicle mass including remaining fuel
// v  — Speed — m/s (200 km/h ÷ 3.6 = 55.56 m/s)

Lap 1  (689 kg): ½ × 689 × (55.56)² = 1,064 kJ
Lap 12 (664 kg): ½ × 664 × (55.56)² = 1,025 kJ  (−3.7%)
Lap 24 (639 kg): ½ × 639 × (55.56)² =   987 kJ  (−7.3%)
```

The car must dissipate 7.3% less kinetic energy at end-of-race than at the start — at the same entry speed.

### Step 2 — Braking Distance Change

At the same deceleration g-force, a lighter car stops in the same distance (F=ma, both F and m are proportional). However, the driver is braking by **pedal pressure**, not by g-force:

At constant brake pedal force:
```
a = F_brake_force / m
// a             — Deceleration — m/s², rate at which the car slows under constant pedal force
// F_brake_force — Brake Force — N, fixed force applied by constant pedal pressure regardless of car mass
// m             — Car Mass — kg, total vehicle mass (decreases as fuel burns)
```

As m decreases, the same pedal force decelerates the car harder. The driver must brake **later** to not over-slow.

Braking distance (constant pedal pressure, from 200 km/h):
```
Relative distance ∝ mass
// Relative distance — Proportional Braking Distance — %, braking distance scales linearly with mass at constant pedal force

Lap 1:  baseline (100%)
Lap 12: 664/689 = 96.4% of lap 1 braking distance → can brake 3.6% later
Lap 24: 639/689 = 92.7% of lap 1 braking distance → can brake 7.3% later
```

**At a 100 m brake zone (lap 1), the driver can brake from 92.7 m at race end** — 7.3 m later.

### Step 3 — Tire Normal Load Change

Reduced mass = reduced tire normal force (static):

| Lap | Mass (kg) | Rear Axle Load (static) | Front Axle Load (static) |
|---|---|---|---|
| 1 | 689 | 689 × 0.572 × 9.81 = **3,864 N** | 689 × 0.428 × 9.81 = **2,893 N** |
| 12 | 664 | 664 × 0.572 × 9.81 = **3,725 N** | 664 × 0.428 × 9.81 = **2,788 N** |
| 24 | 639 | 639 × 0.572 × 9.81 = **3,584 N** | 639 × 0.428 × 9.81 = **2,683 N** |

Change lap 1 → 24:
- Rear: −280 N (−7.2%)
- Front: −210 N (−7.3%)

### Step 4 — Maximum Traction / Grip Change

As normal force decreases, maximum traction decreases proportionally (μ is unchanged):

```
Max rear traction at 200 km/h (aero constant):
  Lap 1:  (3,864 + 2,200) × 1.7 = 10,309 N
// μ = 1.7 — Peak Friction Coefficient — dimensionless, maximum grip ratio (unchanged by fuel burn)
// 2,200   — Rear Downforce Constant — N at 200 km/h reference speed (speed-dependent, not mass-dependent)
  Lap 24: (3,584 + 2,200) × 1.7 =  9,832 N  (−477 N, −4.6%)
```

Effect: The car is fractionally less traction-limited at race end — engine power more likely to be the limit, not rear grip.

### Step 5 — Lap Time Improvement from Mass Loss

From parameter registry: **~0.05–0.10 s per 10 kg burned**

Over the full stint (50 kg):
```
Lap time gain: 5 × 0.05 to 5 × 0.10
// 5 × 0.05–0.10 — Lap Time Improvement — s/lap per 10 kg of fuel burned (from parameter registry sensitivity)
             = 0.25 – 0.50 s/lap improvement from lap 1 to lap 24
```

This is the lap time "gift" of burning fuel — the car genuinely gets faster as the race progresses, separate from tire evolution.

### Step 6 — CG Balance Shift

From the parameter registry: fuel cell is "central / rear of driver." At 50 kg fuel the CG is at the 57.2% rear baseline. As fuel burns, the fuel mass (slightly rearward of the dry CG) is removed:

- Full fuel (100 kg): CG shifts +5–8 mm rearward vs dry
- Default (50 kg): CG at listed 57.2% rear baseline
- Empty (0 kg): CG shifts slightly forward (removing mass from behind the CG)

Estimated rear bias change from 50 kg → 0 kg: **approximately −0.3 to −0.5% front** (tiny — front becomes marginally more loaded)

Effect: at race end, the car has a very slightly more rearward mechanical bias → marginally better traction, marginally more oversteer tendency on power.

### Step 7 — Handling Character Evolution Summary

| Characteristic | Lap 1 (full fuel) | Lap 24 (empty) | Change |
|---|---|---|---|
| Car mass | 689 kg | 639 kg | −50 kg |
| Brake point | baseline | 7.3 m later | Driver adjusts |
| Rear static grip | 3,864 N | 3,584 N | −7.2% (aero unchanged) |
| Lap time | +0.25–0.50 s slower | baseline | Fuel burns = time gain |
| Rear bias | 57.2% | ~56.8–57.0% | Marginal forward shift |
| Oversteer tendency | Slightly more stable | Very slightly more rotational | Subtle |

---

## Braking Reference: Kinetic Energy at Key Speeds

| Speed | Lap 1 KE (689 kg) | Lap 24 KE (639 kg) | Difference |
|---|---|---|---|
| 200 km/h | 1,064 kJ | 987 kJ | −77 kJ (−7.3%) |
| 250 km/h | 1,662 kJ | 1,541 kJ | −121 kJ (−7.3%) |
| 300 km/h | 2,393 kJ | 2,219 kJ | −174 kJ (−7.3%) |

All at the same 7.3% ratio — the proportional change is constant across speeds.

---

## Outcome

The fuel burn is a smooth, continuous evolution — not a sudden event. The driver must:
1. Move brake reference points progressively later over the stint
2. Expect the car to feel slightly more "lively" at rear end as fuel load decreases
3. Adjust TC setting if needed (lighter car with same TC setting = slightly less intervention needed)

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Start fuel load | 50 kg → 100 kg | Mass 739 kg → 639 kg over stint → 13.6% mass change → larger braking zone evolution (+13.5 m at 100 m brake zone) |
| Start fuel load | 50 kg → 20 kg (qualifying) | Only 20 kg burned → 3% mass change → negligible handling evolution |
| Fuel burn rate | 1.5526 → 2.0 scalar | Faster fuel burn → same total effect but compressed into fewer laps |
| Weight distribution | 57.2%R → 60%R (more rear) | Full fuel even more rear-heavy → more oversteer at race start; more dramatic balance shift as fuel burns |
