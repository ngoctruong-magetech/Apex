# CHAIN-10 — TC Intervention: Corner Exit

## Scenario

The driver is mid-exit from a medium-speed corner in 2nd gear at 80 km/h with partial lateral load still on the car (0.6g). They apply 100% throttle. The V10's wheel force massively exceeds the rear traction available under combined slip — TC Level 6 detects the excess slip and begins ignition cuts, creating the characteristic rapid V10 crackle and managing wheelspin.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 80 km/h |
| Gear | 2nd (CR = 9.388) |
| RPM | 5,950 |
| Throttle | 100% (full application) |
| Lateral g | 0.6g (car still turning) |
| TC Level | 6 (default) |
| Fuel | 50 kg → 689 kg |
| Tire | Medium, used (88% wear) |

---

## Step-by-Step Chain

### Step 1 — Engine Output at 80 km/h, 2nd Gear

```
RPM = 80 × 9.388 / 0.12629 = 5,950
// 9.388  — Combined Ratio (CR) for 2nd Gear — dimensionless, gear ratio × final drive ratio
// 0.12629 — Wheel Circumference Conversion Factor — derived from wheel radius (r = 0.335 m → 2πr/1000 in km/rev units)

Engine torque at ~6,000 RPM: ~320 Nm (est. 83% of peak — approaching power band)

Wheel Torque = 320 × 9.388 × 0.87 = 2,615 Nm
// CR     — Combined Ratio — dimensionless (2nd gear = 9.388)
// 0.87   — Drivetrain Efficiency — dimensionless fraction (87%)
Wheel Force  = 2,615 / 0.335        = 7,806 N
// r_wheel — Wheel Radius — m, distance from hub center to contact patch (0.335 m)
```

### Step 2 — Rear Traction Available (Straight Line)

```
Rear normal at 80 km/h:
  Static: 3,864 N
  Aero:   2,200 × (80/200)² = 352 N
// 2,200   — Rear Downforce Constant — N at 200 km/h reference speed, scales with v²
  Total:  4,216 N

Max traction (straight): 4,216 × 1.7 = 7,167 N
// μ = 1.7  — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound at 88% wear
```

Even in straight line (no cornering load): 7,806 N > 7,167 N → wheelspin risk exists.

### Step 3 — Combined Slip at 0.6g Lateral

The car is still cornering, consuming lateral grip. Combined slip reduces the available longitudinal traction:

```
Lateral demand on rear:
  F_lat_rear = m_rear × a_lat = (689 × 0.572) × (0.6 × 9.81) = 394 × 5.89 = 2,321 N
// F_lat_rear  — Rear Lateral Force Demand — N, cornering force required from rear axle at 0.6g
// m_rear      — Rear Axle Mass Share — kg (689 × 0.572, proportional to weight distribution)
// a_lat       — Lateral Acceleration — m/s² (0.6g = 0.6 × 9.81)
  μ_lat_used = F_lat_rear / N_rear = 2,321 / 4,216 = 0.55
// μ_lat_used  — Lateral Friction Coefficient Used — dimensionless, fraction of μ consumed by cornering load

Available μ_longitudinal (friction circle):
  μ_long = √(μ² − μ_lat²) = √(1.7² − 0.55²) = √(2.89 − 0.30) = √2.59 = 1.61
// μ_long      — Available Longitudinal Friction Coefficient — dimensionless, remaining grip for acceleration after lateral demand
// μ           — Peak Friction Coefficient — dimensionless (1.7 for dry medium compound)
// μ_lat       — Lateral Friction Coefficient in Use — dimensionless (0.55, from cornering demand)

Available longitudinal traction:
  F_long_available = 4,216 × 1.61 = 6,788 N
// F_long_available — Available Longitudinal Traction — N, maximum drive force permitted by combined slip friction circle
```

### Step 4 — Excess Force and Slip Onset

```
Wheel Force:         7,806 N
Longitudinal limit:  6,788 N
Excess:              1,018 N  (+15.0% over traction limit)
```

The rear tires immediately begin to slip. Slip ratio climbs above the traction peak (12%) toward TC intervention threshold.

```
TC Level 6 threshold: 8% rear wheel excess slip
// TC     — Traction Control — driver aid that cuts ignition when rear wheel slip ratio exceeds the configured threshold
// SR     — Slip Ratio — dimensionless (0.0 = rolling freely, 1.0 = fully locked/spinning); TC threshold at TC Level 6 = 8%
At 8% slip, rear wheel peripheral speed = 80 × 1.08 = 86.4 km/h
```

Time from throttle application to TC trigger: **~60–80 ms** (one to two physics update cycles for slip to accumulate to 8%).

### Step 5 — TC Ignition Cut Cycle

Once 8% slip is detected:

| Event | Time | Action |
|---|---|---|
| Full throttle applied | t = 0 ms | Engine torque = 320 Nm → wheel force = 7,806 N |
| Slip reaches 8% threshold | t ≈ 70 ms | TC triggers |
| **Ignition cut begins** | **t = 70 ms** | **Engine torque → ~0 Nm** |
| Wheel force drops to 0 | t = 75 ms | Rear wheels decelerate back toward car speed |
| Slip drops below 8% | t ≈ 110 ms | TC releases |
| **Ignition restores** | **t = 110 ms** | **Torque returns to 320 Nm** |
| Slip climbs past 8% again | t ≈ 150 ms | TC triggers again |
| Cycle repeats | ~20–30 Hz | Continuous rapid on/off pattern |

Cut frequency: **~25 Hz** — 25 brief power interruptions per second.

### Step 6 — V10 Exhaust Crackle Signature

Each ignition cut interrupts combustion in the 10 cylinders. Unburned fuel-air mix passes through exhaust:
- **Combustion resumes at ignition restore** → small detonation in exhaust pipe
- At 25 Hz × 5 cylinder events per cycle: **~125 micro-detonations per second**
- Sound signature: characteristic rapid "brap-brap-brap" crackle
- Higher TC level = more frequent cuts = more aggressive crackle
- Lower TC level = less frequent cuts = smoother, slower crackle rhythm

### Step 7 — Net Effective Traction Under TC

TC allows slip to oscillate around the 8% threshold. Net wheel force delivered:

```
TC manages slip to ~8% at the threshold point
// SR = 8%   — TC-Managed Slip Ratio — dimensionless, slip ratio at which ignition cuts maintain traction near peak
At 8% slip: grip ≈ 90% of peak (still on the rising side of the curve)
Effective traction: 0.90 × 6,788 = 6,109 N
vs. uncontrolled wheelspin: ~4,500–5,000 N (deep slip)
vs. no wheelspin at all: 6,788 N (theoretical best)
```

**TC Level 6 captures ~90% of optimal traction** — the driver gets near-maximum acceleration while TC manages the excess.

### Step 8 — TC Effect by Level

At same conditions (80 km/h, 0.6g, 2nd gear, full throttle):

| TC Level | Slip Threshold | Intervention Frequency | Net Traction | Acceleration | Crackle Character |
|---|---|---|---|---|---|
| 0 (off) | None | None | ~4,800 N (uncontrolled) | ~7.0 m/s² | No crackle |
| 3 | ~12% | Low (~15 Hz) | ~5,800 N | ~8.4 m/s² | Slow crackle |
| **6 (default)** | **~8%** | **Medium (~25 Hz)** | **~6,109 N** | **~8.9 m/s²** | **Moderate crackle** |
| 9 | ~5% | High (~35 Hz) | ~6,400 N | ~9.3 m/s² | Rapid crackle |
| 12 | ~2% | Near-continuous | ~6,700 N | ~9.7 m/s² | Aggressive stutter |

> TC Level 12 captures ~99% of optimal traction — almost no wheelspin — but the constant ignition cuts make the car feel "strangled" and the exhaust crackle is aggressive.

---

## Outcome

| Effect | TC = 0 | TC = 6 | TC = 12 |
|---|---|---|---|
| Wheelspin | Deep (>30% slip) | Controlled (<8%) | Near-zero |
| Net traction | ~4,800 N | ~6,109 N | ~6,700 N |
| Acceleration | ~7.0 m/s² | ~8.9 m/s² | ~9.7 m/s² |
| Oversteer risk | High | Low | Very low |
| Exhaust character | Silent | Crackle | Stutter |
| Tire wear rate | 3× normal (spin) | ~1.1× (minor) | ~1.0× (normal) |

---

## Recovery (TC = Off)

If TC is disabled and the driver over-applies throttle:
1. Partial throttle release: reduce to ~65% → wheel force = 5,074 N < 6,788 N limit → grip restored
2. Smooth re-ramp: 65% → 80% → 100% over 1.0–1.5 s as car straightens (lateral load reduces → more longitudinal grip available)
3. Upshift to 3rd when possible: lower wheel force (6,430 N in 3rd at 80 km/h) reduces stress

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| TC Level | 6 → 0 | No cuts — full wheelspin — tire wear 3× — oversteer risk high |
| TC Level | 6 → 12 | Near-zero slip — ~9.7 m/s² vs 8.9 m/s² (best acceleration) — driver aid dependency |
| Lateral g | 0.6g → 0.3g | F_long_available = 6,960 N (more) — excess reduced to 846 N — fewer TC cuts needed |
| Lateral g | 0.6g → 0.9g | F_long_available = 5,600 N — excess = 2,206 N — TC fires more aggressively, even louder |
| Gear | 2nd → 3rd (same speed) | Wheel force = 6,430 N < 6,788 N limit — no wheelspin at 0.6g in 3rd! TC may not fire at all |
| Tire compound | Medium → Soft | μ = 1.85 → F_long_available = 7,800 N > 7,806 N → no TC intervention at 0.6g in 2nd! |
| Tire wear | 88% → 65% (cliffed) | μ drops to ~1.22 → F_long_available = 5,143 N — TC fires even in straight-line exits |
