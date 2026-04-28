# CHAIN-05 — High-Speed Corner: Aero Stability

## Scenario

The car enters a fast sweeper at 250 km/h — a corner that would be physically impossible at this speed without aerodynamic downforce. This chain traces how speed-dependent downforce nearly doubles the effective grip of the tires, enabling stable high-speed cornering that is the defining characteristic of the Formula Hitech Model 2's active-suspension era.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 250 km/h |
| Gear | 5th or 6th (coasting into corner) |
| Corner radius | 160 m (Parabolica-style fast sweeper) |
| Throttle | ~30% (maintaining speed) |
| Front wing | Level 7 (default) |
| Rear wing | Level 8 (default) |
| Active suspension | Sport mode (on) |
| Fuel | 50 kg → 689 kg |

---

## Step-by-Step Chain

### Step 1 — Static Grip Only (No Downforce Baseline)

What would the car's cornering limit be at 250 km/h using mechanical grip alone?

```
Static normal forces:
  Front axle:  2,893 N   (689 × 0.428 × 9.81)
// 0.428       — Front Weight Fraction — dimensionless, proportion of car mass on front axle
  Rear axle:   3,864 N   (689 × 0.572 × 9.81)
// 0.572       — Rear Weight Fraction — dimensionless, proportion of car mass on rear axle
  Total:       6,757 N

Max lateral grip (μ = 1.7):  6,757 × 1.7 = 11,487 N
// μ = 1.7     — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound
Available lateral g:          11,487 / (689 × 9.81) = 1.70g
```

Minimum radius at 250 km/h for 1.70g:
```
R = v² / (a × 9.81) = (69.44)² / (1.70 × 9.81) = 4,822 / 16.68 = 289 m
// R           — Minimum Corner Radius — m, tightest curve the car can follow at given speed and lateral g
// v           — Speed — m/s (250 km/h ÷ 3.6 = 69.44 m/s)
// a           — Lateral Acceleration — g-units (1.0 g = 9.81 m/s²)
```

**Without aero, the car needs a 289 m corner radius** at 250 km/h.

### Step 2 — Aerodynamic Downforce at 250 km/h

Downforce scales as v² (same k constants as established in 02B):
```
Front downforce: 1,850 × (250/200)² = 1,850 × 1.5625 = 2,891 N
// 1,850       — Front Downforce Constant — N at 200 km/h reference, scales with v²
Rear downforce:  2,200 × (250/200)² = 2,200 × 1.5625 = 3,438 N
// 2,200       — Rear Downforce Constant — N at 200 km/h reference, scales with v²
Total downforce: 6,329 N
```

> At 250 km/h, aerodynamic downforce equals **93.6% of the car's static weight** (6,329 N vs. 6,757 N). The car is effectively nearly twice as heavy in terms of tire load.

### Step 3 — Total Normal Force with Downforce

```
Front normal: Static (2,893) + Aero (2,891) = 5,784 N
// N_front    — Front Axle Normal Force — N, total vertical load on front tires (static weight + aerodynamic downforce)
Rear normal:  Static (3,864) + Aero (3,438) = 7,302 N
// N_rear     — Rear Axle Normal Force — N, total vertical load on rear tires (static weight + aerodynamic downforce)
Total:        13,086 N  (vs. 6,757 N static only)
```

Increase in effective weight: **+93.7%** — nearly double.

### Step 4 — Maximum Cornering Grip at 250 km/h

```
Max lateral grip: 13,086 × 1.7 = 22,246 N
// μ = 1.7     — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound
Available lateral g: 22,246 / (689 × 9.81) = 3.29g
```

Minimum corner radius at 250 km/h for 3.29g:
```
R = (69.44)² / (3.29 × 9.81) = 4,822 / 32.27 = 149 m
// R           — Minimum Corner Radius with Aero — m, tightest curve the car can follow at 250 km/h with downforce
```

### Step 5 — Aero vs. No-Aero Comparison

| Condition | Effective Weight | Max Lateral g | Min Radius at 250 km/h |
|---|---|---|---|
| No downforce (static only) | 6,757 N | **1.70g** | **289 m** |
| With downforce (default setup) | 13,086 N | **3.29g** | **149 m** |
| Difference | +6,329 N (+93.7%) | **+1.59g** | **140 m tighter** |

The 160 m Parabolica-style corner:
- **Without aero**: requires 250 km/h → R_min = 289 m → 160 m corner is impossible at this speed
- **With aero**: R_min = 149 m → 160 m corner has **6.7% headroom** → taken comfortably at full speed

### Step 6 — Active Suspension Role

The active suspension keeps the car in the optimal ground effect window (ride height front 22 mm, rear 25 mm) regardless of:
- Track undulations
- Braking and cornering load shifts
- Aero downforce pressing the car lower at high speed

Without active suspension, the car would compress under downforce and potentially bottom out at 250 km/h → sudden downforce loss → catastrophic grip loss.

```
At 250 km/h, downforce = 6,329 N pressing car toward track.
Active suspension actuator load: 6,329 N / 4 corners ≈ 1,582 N per corner
// GE_coeff — Ground Effect Coefficient — multiplier on downforce from underbody airflow proximity to ground; stable only within ride height target range
Active system holds ride height within ±5 mm → ground effect remains stable
```

### Step 7 — Aero Balance and Handling at Speed

Aero balance at 250 km/h:
```
Front aero fraction: 2,891 / 6,329 = 45.7%
// Front aero fraction — Aerodynamic Balance — %, proportion of total downforce acting on front axle
Overall front grip: 5,784 / 13,086 = 44.2%
// Overall front grip fraction — Total Grip Balance — %, proportion of total normal force on front axle (mechanical + aero)
```

Aero balance is slightly more rear-biased than the static distribution (42.8% front → 44.2% front with aero) — the wings provide slightly more proportional front grip at speed. This reduces the car's tendency to understeer at high speed and helps maintain a neutral balance in fast corners.

---

## Outcome

| Condition | Cornering Force | Lateral g | 160 m radius at 250 km/h |
|---|---|---|---|
| No aero | 11,487 N | 1.70g | **Not possible** (needs 289 m) |
| Default aero setup | 22,246 N | 3.29g | **Comfortable** (6.7% margin) |
| Max downforce (15/15) | ~27,800 N | ~4.1g | **Easily possible** |

---

## Active Suspension Failure State

If active suspension fails at 250 km/h (simulation mode option):
- Ride height drops under 6,329 N downforce by ~10–15 mm
- Ground effect is now at a lower ride height — MORE downforce momentarily
- Then the car hits a bump → ride height spikes → downforce drops suddenly → grip loss
- The car becomes "nervous" — grip level oscillates with track surface instead of being stable

```
Ride height variation without active: ±12–18 mm over bumpy sections
// Ride height variation — Passive Suspension Ride Height Oscillation — mm, peak-to-peak variation without hydraulic correction
Downforce variation: ±20–30% → grip varies ±340–510 N per lap cycle
// Downforce variation — Aero Load Fluctuation — %, change in downforce caused by ride height oscillation (ground effect sensitivity)
```

This replicates the known contrast with EA F1 25's modern (non-active) cars, which feel noticeably more nervous and bouncy through high-speed sections.

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Rear wing | 8 → 15 (max) | Rear downforce +690 N at 250 km/h → rear grip +1,173 N → oversteer balance tendency |
| Front wing | 7 → 15 (max) | Front downforce +765 N → front grip +1,301 N → neutral→understeer balance |
| Ride height front | 22 mm → 30 mm | Ground effect reduces ~15% → total downforce drops to ~5,400 N → lateral g drops to 2.95g |
| Active suspension | On → Off | Ride height variability ±15 mm → downforce variability ±25% → inconsistent cornering feel |
| Speed | 250 km/h → 200 km/h | Downforce drops to 4,050 N (64% of 250 km/h value) → lateral g 2.35g → car feels less planted |
| Speed | 250 km/h → 150 km/h | Downforce = 2,277 N → lateral g = 1.67g → at slow corners, mechanical grip dominates |
