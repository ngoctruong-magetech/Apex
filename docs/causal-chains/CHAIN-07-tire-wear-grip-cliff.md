# CHAIN-07 — Tire Wear: Grip Cliff

## Scenario

The rear tires wear 1.3× faster than fronts. Over a long stint on medium compound, the rear tires approach the 70% wear cliff threshold while the driver is still pushing at race pace. The car's handling progressively worsens — then past 70%, grip becomes unpredictable and the rear breaks away on a corner that felt safe one lap earlier.

---

## Entry State

| Parameter | Value |
|---|---|
| Compound | Medium |
| Rear wear rate multiplier | 1.3× front |
| Grip cliff threshold | 70% |
| Corner | 200 km/h, 250 m radius (fast sweeper) |
| Fuel | 30 kg remaining (659 kg) |

---

## Step-by-Step Chain

### Step 1 — Fresh Tire Grip at the Reference Corner

At 200 km/h, 250 m radius, with fresh medium compound (100% wear):

```
Required centripetal force:
F_req = m × v² / R = 659 × (55.56)² / 250
// F_req — Required Centripetal Force — N, lateral force needed to hold the car on the 250 m radius corner at 200 km/h
// m     — Car Mass — kg, total vehicle mass with 30 kg fuel remaining (659 kg)
// v     — Speed — m/s (200 km/h ÷ 3.6 = 55.56 m/s)
// R     — Corner Radius — m, radius of the reference fast sweeper (250 m)
      = 659 × 3,087 / 250
      = 8,143 N

Rear normal at 200 km/h:
  Static: 659 × 0.572 × 9.81 = 3,700 N
// 0.572 — Rear Weight Fraction — dimensionless, proportion of car mass carried by rear axle
  Aero:   2,200 N (unchanged — speed-dependent, not mass-dependent)
// 2,200 — Rear Downforce at 200 km/h — N, aerodynamic load on rear axle at reference speed
  Total:  5,900 N

Max rear lateral (μ = 1.7):  5,900 × 1.7 = 10,030 N
// μ     — Peak Friction Coefficient — dimensionless, maximum grip ratio; degrades with tire wear
Utilization:  8,143 / 10,030 = 81%  → comfortable 19% headroom
```

Driver feels: planted, stable, well within limits.

### Step 2 — Grip Degradation Table

Grip coefficient decreases as tires wear. The wear cliff at 70% is the critical non-linear threshold:

| Wear Level | μ | Rear Max Lateral (N) | Required (N) | Headroom | Feel |
|---|---|---|---|---|---|
| 100% (fresh) | 1.70 | **10,030** | 8,143 | 19.0% | Sharp, planted |
| 90% | 1.65 | 9,735 | 8,143 | 16.4% | Minor understeer tendency on exits |
| 80% | 1.57 | 9,263 | 8,143 | 12.1% | Noticeably more slides at limit |
| **70% (cliff threshold)** | **1.40** | **8,260** | 8,143 | **1.4%** | **On the edge — any disturbance causes oversteer** |
| **68% (past cliff)** | **1.15–1.40*** | **6,785–8,260*** | 8,143 | **−1,358 N deficit** | **Snap oversteer — unpredictable** |

*μ below the cliff is **not constant** — it varies unpredictably between 1.15 and 1.40 on successive corners. This inconsistency is more dangerous than a constant low value.

### Step 3 — The Cliff Event

Driver enters the 200 km/h corner on lap 28 — tire wear is at 68% (2% past cliff threshold).

On this particular corner entry, grip spikes down to μ = 1.22:
```
Rear max lateral (μ = 1.22): 5,900 × 1.22 = 7,198 N
// μ = 1.22 — Post-Cliff Friction Coefficient — dimensionless, unstable grip value below the 70% wear cliff threshold
Required: 8,143 N
Deficit:  8,143 − 7,198 = 945 N  (rear 13.1% over capacity)
```

The rear tires cannot produce the required lateral force. The rear breaks away.

**Why this is worse than predictable low grip:**
- On the previous lap (69% wear, μ = 1.38): rear max = 8,142 N → just barely 1 N under required → car felt normal
- On this lap (68%, μ = 1.22): rear max = 7,198 N → 945 N deficit → sudden snap

The driver has NO warning between laps. The car felt fine on lap 27, then snaps on lap 28 with the same inputs.

### Step 4 — Rear Wear vs. Front Wear Comparison

Rear tires wear 1.3× faster than fronts. Over 28 laps:

| Lap | Front wear | Rear wear |
|---|---|---|
| 0 | 100% | 100% |
| 10 | 96% | 94% |
| 20 | 93% | 87% |
| **24** | **90%** | **82%** |
| **28** | **88%** | **69%** — approaching cliff |
| **30** | **87%** | **65%** — well past cliff |

At lap 28, fronts are at 88% (still performing well) while rears are at 69% — one lap from the cliff. The car "feels fine" from the front but the rear is gone.

This asymmetric wear is the signature danger of this car: **the driver's front-end feel can mask rear deterioration.**

### Step 5 — Cascade Effects Past the Cliff

Once rears are past cliff (< 70%):

1. **Traction on exit**: Wheel force in 2nd gear at 80 km/h = 7,802 N (from CHAIN-01). With μ=1.22: max traction = 4,216 × 1.22 = 5,143 N → excess = 2,659 N (52% over limit) → massive wheelspin, TC fires constantly
2. **Braking**: Rear lockup threshold drops from 18% to lower — rear locks during moderate braking, creating instability
3. **High-speed stability**: At 250 km/h, rear maximum lateral drops from 12,413 N to 9,928 N → margin disappears in fast sweepers
4. **Temperature sensitivity**: Worn rubber overheats faster → μ may temporarily recover if cooled (backing off) but cannot sustain operating pace

---

## Outcome

| Lap | Rear Wear | Handling Symptom | Action |
|---|---|---|---|
| 1–20 | 100–87% | Fresh → minor degradation | Normal race pace |
| 21–27 | 87–70% | Increasing oversteer at limit | Reduce cornering speed by 5–8 km/h |
| **28–30** | **70–65%** | **Unpredictable snaps, TC firing heavily** | **Pit lap mandatory** |
| 31+ | <65% | Car undriveable at race pace | Should have pitted already |

---

## Recovery / Mitigation

**In-race:**
1. Reduce entry speed to 185–190 km/h on the reference corner (from 200 km/h) — drops required force below μ=1.15 minimum
2. Increase TC level from 6 → 9 to catch the unpredictable rear slides on exits
3. Extend engine braking EB from 2 → 1 to reduce EB torque at rear during corner entries

**Strategy:**
- Medium tires: cliff at lap 28–32 under racing loads — plan pit stops before lap 27
- Soft tires: cliff arrives earlier (~lap 18–22) — shorter stint requirement

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Rear wear rate | 1.3× → 1.0× (equal to front) | Rears now survive as long as fronts — cliff at lap 37 instead of 28 |
| Compound | Medium → Hard | Wear rate ~40% slower → rear cliff at lap ~45 → longer stint possible |
| Compound | Medium → Soft | Wear rate ~60% faster → rear cliff at lap ~18 — must pit before half-distance |
| Cliff threshold | 70% → 60% | Later cliff activation — more warning time but driver has fewer laps to respond |
| μ at cliff | 1.15 → 0.90 | More catastrophic grip loss — snap oversteer on corners that were safe at 1.15 |
| TC Level | 6 → 9 (increase when worn) | Catches rear slides more aggressively — extends driveable range by 1–2 laps past cliff |
