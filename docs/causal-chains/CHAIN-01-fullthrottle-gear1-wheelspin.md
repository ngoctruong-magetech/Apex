# CHAIN-01 — Full Throttle Gear 1: Wheelspin

## Scenario

Driver exits a slow corner in 1st gear at 80 km/h and applies 100% throttle. Traction Control is OFF. The V10's torque in 1st gear far exceeds rear tire grip — the rear wheels spin up.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 80 km/h |
| Gear | 1st (CR = 10.979) |
| RPM | 6,957 |
| Throttle | 100% |
| TC Level | 0 (off) |
| Fuel load | 50 kg → Car mass = 689 kg |
| Tire compound | Medium, fresh (100% wear) |

---

## Step-by-Step Chain

### Step 1 — Engine Output
- RPM: 6,957 (approaching power band entry at 9,000)
- Engine torque at ~7,000 RPM: **330 Nm** (est. 85% of peak 386 Nm)
- No turbo lag — torque is instantaneous at throttle input

### Step 2 — Drivetrain Multiplication
```
Wheel Torque = T_engine × CR × η
// T_engine — Engine Torque — Nm, torque produced by the V10 at current RPM
// CR       — Combined Ratio — dimensionless, gear ratio × final drive ratio
// η        — Drivetrain Efficiency — dimensionless fraction (0.87 = 87% efficiency)
             = 330 × 10.979 × 0.87
             = 3,151 Nm
```
```
Wheel Force = Wheel Torque / r_wheel
// r_wheel  — Wheel Radius — m, distance from hub center to contact patch
            = 3,151 / 0.335
            = 9,406 N
```

### Step 3 — Rear Traction Available
- Rear axle static load: 689 × 0.572 × 9.81 = **3,864 N**
- Rear aero downforce at 80 km/h: 2,200 × (80/200)² = **352 N**
- Total rear normal force: 3,864 + 352 = **4,216 N**
- μ (dry, medium compound, fresh): **1.7**
- Maximum rear traction: 4,216 × 1.7 = **7,167 N**

### Step 4 — Traction Threshold Exceeded
```
Wheel Force (9,406 N) > Max Traction (7,167 N)
// μ (dry, medium compound, fresh) = 1.7 — Peak Friction Coefficient — dimensionless, ratio of max lateral/longitudinal force to normal force
Excess:  9,406 − 7,167 = 2,239 N  (+31.2% over limit)
```

### Step 5 — Wheelspin Develops
- Excess force accelerates rear wheels beyond car speed
- Longitudinal slip ratio rises above peak (12%) and continues climbing
- Grip curve passes its peak and begins to fall
- Net rear drive force drops below its theoretical max — the torque is now spinning wheels, not propelling the car

| Slip Ratio | Grip State | Effective Traction |
|---|---|---|
| 0–12% | Rising to peak | 0 → 7,167 N |
| 12% (peak) | Maximum grip | **7,167 N** |
| 15–30% | Past peak, falling | 6,500 → 5,800 N |
| >30% | Deep wheelspin | ~4,500 N (friction only) |

### Step 6 — Rear Instability
- High slip also generates lateral force perturbation on the rear tires
- Rear loses directional stability → car wants to step out under power
- With a differential at 55% power lock: both rear wheels spin together → controlled
- With an open diff: inside wheel spins freely → yaw moment → snap oversteer risk

---

## Outcome

| Effect | Value |
|---|---|
| Actual rear drive force | ~5,800–6,200 N (vs theoretical 9,406 N) |
| Acceleration loss | ~30–35% vs grip-limited launch |
| Wheelspin distance (before car speed catches up) | ~15–25 m |
| Rear tire wear during wheelspin | **~3× normal rate** (abrasive scrubbing) |
| Smoke / visual cue | Yes — rears break loose visually at ~15% slip |

---

## With TC = 6 (Default)

TC detects 8% slip threshold being crossed and begins ignition cuts:

| TC Action | Timing |
|---|---|
| Throttle applied | t = 0 |
| Slip reaches 8% threshold | t ≈ 80–100 ms |
| First ignition cut | t ≈ 100 ms |
| Wheel returns to <8% slip | t ≈ 130 ms |
| Ignition restores | t ≈ 130 ms |
| Cycle repeats | ~20–30 Hz |

- Each cut drops wheel torque to ~0 momentarily → V10 exhaust crackle
- Net rear force is capped to near traction limit — car accelerates cleanly
- Driver feel: brief rear squirm followed by stable, controlled acceleration

---

## Recovery (TC = Off)

1. Partially release throttle → reduce wheel force below traction limit
2. Smooth reapplication: ramp throttle from 30% → 60% → 100% over ~1.5 s
3. As car speed rises, RPM drops back below power band entry (at 120+ km/h in 1st, upshift imminent) → torque demand reduces naturally

---

## Parameter Sensitivity

| Parameter | Change | Effect on Chain |
|---|---|---|
| TC Level | 0 → 6 | Limits wheelspin to <8% slip — reduces acceleration loss from 30% to <5% |
| TC Level | 6 → 12 | Near-zero slip tolerance — fully eliminates wheelspin, slight power loss from frequent cuts |
| Throttle | 100% → 70% | Wheel force drops to 6,584 N < 7,167 N traction — no wheelspin |
| Rear compound | Medium → Soft | μ rises to ~1.85 → traction limit = 7,800 N → wheelspin onset moves to ~90 km/h in 1st |
| Gear | 1st → 2nd | Wheel force at 80 km/h drops to 7,802 N (2nd) → still over limit but excess is 635 N (8.9%) vs 2,239 N (31.2%) |
| Power-On Diff lock | 55% → 25% (open) | Inside rear spins independently → yaw moment → snap oversteer on exit |
| Power-On Diff lock | 55% → 90% (locked) | Both rears tied → stable wheelspin, no yaw moment — car goes straight |
