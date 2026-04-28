# CHAIN-02 — Late Braking: Front Lockup

## Scenario

Driver approaches a medium-speed corner at 250 km/h. The optimal brake point is 240 m from the apex. The driver lifts late — arriving at 190 km/h before braking. Panic-applying maximum brake pressure at 190 km/h (vs the intended 250 km/h) means aerodynamic downforce is lower, reducing front grip — the front wheels lock up.

---

## Entry State

| Parameter | Value |
|---|---|
| Approach speed | 250 km/h |
| Actual brake point speed | 190 km/h (50 km/h too late) |
| Gear | 5th |
| Brake pressure applied | 100% (panic) |
| Brake Bias | 56% front (default) |
| ABS | Off (not fitted to this vehicle) |
| Fuel load | 50 kg → Car mass = 689 kg |
| Tire compound | Medium, used (90% wear) |

---

## Step-by-Step Chain

### Step 1 — Aerodynamic State at Brake Point

At the ideal brake point (250 km/h):
- Front downforce: 1,850 × (250/200)² = **2,891 N** → front normal = 5,784 N → max brake force = **9,833 N**

At the actual (late) brake point (190 km/h):
- Front downforce: 1,850 × (190/200)² = **1,670 N** → front normal without weight transfer = 4,563 N
- **Front has 2,170 N less downforce** than at the optimal point — grip is substantially lower

### Step 2 — Brake Force Commanded

Driver applies 100% brake pressure — commanding approximately 3.5g deceleration:
```
F_brake_commanded = m × 3.5g = 689 × 3.5 × 9.81 = 23,660 N total
// F_brake_commanded — Commanded Brake Force — N, total longitudinal deceleration force requested by driver input
// m                — Car Mass — kg, total vehicle mass including fuel load
```

With 56% front bias:
```
F_front_commanded = 0.56 × 23,660 = 13,250 N
// F_front_commanded — Front Axle Commanded Brake Force — N, portion of total brake force directed to front axle via brake bias
F_rear_commanded  = 0.44 × 23,660 = 10,410 N
// F_rear_commanded  — Rear Axle Commanded Brake Force — N, portion of total brake force directed to rear axle
```

### Step 3 — Longitudinal Weight Transfer Under Braking

```
ΔFz = F_brake × h_CG / Wheelbase
// ΔFz      — Longitudinal Weight Transfer — N, normal force shifted forward under braking
// h_CG     — Center of Gravity Height — m, vertical distance from ground to car mass center
    = 23,660 × 0.28 / 3.15
    = 2,104 N  (transferred to front axle)
```

Front normal force at brake point:
```
N_front = Static (2,893) + Aero (1,670) + Weight Transfer (2,104)
// N_front  — Front Axle Normal Force — N, total vertical load pressing front tires onto road
        = 6,667 N
```

Rear normal force at brake point:
```
N_rear = Static (3,864) + Aero (1,237 at 190 km/h) − Weight Transfer (2,104)
// N_rear   — Rear Axle Normal Force — N, total vertical load pressing rear tires onto road
       = 2,997 N
```

### Step 4 — Traction Available vs. Commanded

| Axle | Normal Force (N) | μ (Peak Friction Coefficient — dimensionless) | Max Brake Force (N) | Commanded (N) | Margin |
|---|---|---|---|---|---|
| Front | 6,667 | 1.7 | **11,334** | **13,250** | **−1,916 N → LOCKUP** |
| Rear | 2,997 | 1.7 | 5,095 | 10,410 | −5,315 N → LOCKUP |

Both axles exceed their traction limits at 3.5g panic braking at 190 km/h. The front locks first because the front bias (56%) is tuned for higher-speed braking where aero load is greater.

### Step 5 — Lockup Trigger

```
Front slip ratio = (v_car − v_wheel) / v_car
// SR (slip ratio) — Slip Ratio — dimensionless (0.0 = rolling freely, 1.0 = fully locked)
// v_car          — Car Speed — m/s, velocity of the vehicle body
// v_wheel        — Wheel Surface Speed — m/s, peripheral speed of the rotating tire contact patch
```

Once front wheel brake force exceeds 11,334 N, the wheels begin to decelerate faster than the car:
- Slip ratio rises past **15% threshold** (from parameter registry) → front lockup behavior activates
- Wheels stop rotating (or near-stop): slip ratio → 100%

### Step 6 — Consequences of Front Lockup

- **Steering authority = 0**: A locked tire generates no lateral force. Steering wheel becomes dead.
- **Car tracks straight**: The car cannot turn while front wheels are locked — it pushes straight toward the outside wall.
- **Brake force degraded**: Sliding friction (μ_slide ≈ 1.2) replaces peak friction (μ_peak = 1.7) → braking distance **increases by ~30%** at lockup
- **Flat-spot forms**: ~1 second of lockup at 190 km/h generates a flat-spot on the front tires
- **Smoke and vibration**: Visual cue (white smoke from front), haptic cue (steering wheel vibration)

### Step 7 — Why This Didn't Happen at the Ideal Brake Point

At 250 km/h, front downforce = 2,891 N (vs 1,670 N at 190 km/h):
```
N_front_ideal = 2,893 + 2,891 + 2,104 = 7,888 N
// N_front_ideal — Front Axle Normal Force at Ideal Brake Point — N, sum of static load + aero downforce + longitudinal weight transfer
Max front brake force = 7,888 × 1.7 = 13,410 N
// μ_peak = 1.7 — Peak Friction Coefficient — dimensionless, maximum grip ratio under dry conditions with fresh medium compound
Commanded = 13,250 N → within limit by 160 N
```
The 56% front bias is calibrated for high-speed braking where aero grip is available. At lower speeds, the same bias over-loads the front.

---

## Outcome

| Effect | Measurement |
|---|---|
| Front lockup onset | Within ~50 ms of 100% brake application |
| Steering authority | ~0% (locked front = no lateral force) |
| Braking distance from 190 km/h to 0 | +30% vs optimal (lockup degrades deceleration) |
| Flat-spot diameter after 1s lockup at 190 km/h | ~35–50 mm |
| Recovery possible? | Yes — must release and re-apply brake |

---

## Recovery

1. **Release brake pressure** partially (drop from 100% to ~60%) — allows wheels to spin back up
2. Once wheels rotating: slip ratio drops below 15% → grip returns → steering authority returns
3. **Modulate brake**: apply threshold braking just below lockup — firmest possible without locking
4. **Correct for lost corner entry**: car is now wide — may need to cut across the apex or accept a late turn-in

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Brake Bias | 56% → 50% front | Front commanded = 11,830 N < 11,334 N limit — narrower margin, still lockup at 3.5g |
| Brake Bias | 56% → 45% front | Front commanded = 10,647 N < 11,334 N — front safe at 3.5g; rear (55%) now over limit |
| ABS | Off → Low | ABS pulses brakes at ~10 Hz to prevent lockup — braking distance improves, steering maintained |
| Entry speed | 190 km/h → 220 km/h | N_front increases by 512 N (aero), max front force = 12,204 N — still lockup at 3.5g panic but narrower |
| Entry speed | 190 km/h → 250 km/h | At optimal brake point: max front = 13,410 N, commanded 13,250 N → just within limit |
| Brake application | 100% → 75% | F_commanded = 17,745 N; front = 9,937 N < limit (11,334 N) → no lockup, controlled stop |
| Tire wear | 90% → 65% (cliffed) | μ drops to ~1.25 → max front = 8,334 N — lockup occurs at even lighter brake application |
