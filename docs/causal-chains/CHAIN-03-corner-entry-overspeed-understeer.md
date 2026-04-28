# CHAIN-03 — Corner Entry Overspeed: Understeer

## Scenario

A 90° medium-speed corner has an optimal entry speed of 120 km/h. The driver carries 30% extra speed — entering at 155 km/h — without adjusting their line. The front tires are overwhelmed by the required lateral force and the car pushes wide (understeer).

---

## Entry State

| Parameter | Value |
|---|---|
| Optimal corner speed | 120 km/h |
| Actual entry speed | 155 km/h |
| Corner radius | 127 m (derived from grip limit at 120 km/h) |
| Gear | 3rd |
| Throttle | 0% (lift, not braking) |
| Fuel load | 50 kg → Car mass = 689 kg |
| Tire compound | Medium, fresh (100%) |

---

## Step-by-Step Chain

### Step 1 — Derive the Corner Radius from Optimal Speed

At 120 km/h, what radius can the car take with front tires at their limit?

```
Front normal force at 120 km/h:
  Static:    2,893 N
  Aero:      1,850 × (120/200)² = 666 N
  Total:     3,559 N

Max front lateral force: 3,559 × 1.7 = 6,050 N
// μ = 1.7 — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound
```

Corner radius at the front grip limit:
```
F_centripetal = m × v² / R
// F_centripetal — Centripetal Force — N, inward force required to keep the car on a curved path
// m             — Car Mass — kg, total vehicle mass including fuel
// v             — Entry Speed — m/s (divide km/h by 3.6 to convert)
// R             — Corner Radius — m, radius of the circular path the car must follow
R = m × v² / F_max = 689 × (120/3.6)² / 6,050
  = 689 × 1,111 / 6,050
  = 765,619 / 6,050
  = 127 m
```

At 120 km/h through a 127 m radius, the front tires are exactly at their lateral limit. This is the "optimal" entry speed.

### Step 2 — Force Required at 155 km/h Through the Same Radius

```
F_required = m × v² / R
// F_required — Required Centripetal Force — N, lateral force needed to hold the car on the intended radius at overspeed
           = 689 × (155/3.6)² / 127
           = 689 × (43.06)² / 127
           = 689 × 1,854 / 127
           = 1,277,406 / 127
           = 10,059 N
```

### Step 3 — Front Grip Available at 155 km/h

```
Front normal force at 155 km/h:
  Static:    2,893 N
  Aero:      1,850 × (155/200)² = 1,111 N
// 1,850     — Front Wing Downforce Coefficient × Reference Area — N at 200 km/h reference speed
  Total:     4,004 N

Max front lateral force: 4,004 × 1.7 = 6,807 N
// μ = 1.7   — Peak Friction Coefficient — dimensionless, maximum grip ratio for dry medium compound
```

### Step 4 — Grip Deficit (Understeer Force)

```
Required:  10,059 N
Available:   6,807 N
Deficit:     3,252 N  (48% over front grip capacity)
```

The front tires cannot generate enough force to hold the car on a 127 m radius at 155 km/h. They are saturated at 6,807 N — the remaining 3,252 N of required force simply does not exist.

### Step 5 — Front Slip Angle Saturates

The tire builds lateral force as slip angle increases, up to the peak at **8°** (from parameter registry). Beyond 8°, lateral force plateaus then drops slightly.

| Slip Angle | Lateral Force | Status |
|---|---|---|
| 0° | 0 N | No cornering force |
| 4° | ~3,800 N | Building |
| 8° | **6,807 N** | **PEAK — maximum front grip** |
| 10–12° | ~6,500 N | Slightly past peak |
| >14° | ~5,800 N | Tire overloaded |

At 155 km/h, even at peak slip angle (8°), the front generates 6,807 N — not 10,059 N. The car cannot follow the corner radius regardless of steering input.

### Step 6 — The Car Goes Wide

The car follows a larger radius than intended. The actual radius the car CAN follow at 155 km/h:
```
R_actual = m × v² / F_available
// R_actual    — Actual Corner Radius — m, the larger radius the car physically tracks when front grip is saturated
// F_available — Front Grip Available — N, maximum lateral force the front axle can generate at current speed and load
         = 689 × 1,854 / 6,807
         = 1,277,406 / 6,807
         = 188 m  (vs. intended 127 m)
```

The car tracks a 188 m radius when a 127 m radius is required — a deviation of **61 m wider than intended**. It drifts toward the outside of the corner.

### Step 7 — Additional Inputs Make It Worse

| Driver Input | Effect |
|---|---|
| More steering lock | Front already past peak slip angle — adding lock REDUCES lateral force, makes understeer worse |
| Trail braking (brake in corner) | Adds longitudinal load to fronts via combined slip — reduces lateral capacity further |
| Throttle application | Weight transfers rearward → more load on rear, even less on already-loaded front → deepens understeer |

---

## Outcome

| Effect | Value |
|---|---|
| Radius car tracks | 188 m (vs. intended 127 m) |
| Path deviation from ideal | ~61 m wider |
| Front slip angle | Saturated at 8° — maximum |
| Steering feel | Light and disconnected — "pushing" sensation |
| Consequence | Car runs off the outside of the track if driver does not slow down |

---

## Recovery

**Option A — Reduce speed (most effective):**
- Apply brakes lightly while still in the corner
- Reduces speed → reduces required centripetal force
- At ~130 km/h: required force = 689 × (36.11)²/127 = 7,085 N → front can provide 6,807 N → almost enough
- At ~120 km/h: exactly at grip limit → car holds line

**Option B — Wait it out:**
- If there is track width available: hold full steering lock, let the car carry wide, find a wider exit line
- Not ideal for lap time but avoids spinning off

**Option C — What NOT to do:**
- Adding more steering lock while already understeering makes it worse
- Aggressive braking mid-corner causes weight transfer forward — initially helps (more front load) but combined slip reduces lateral capacity — net effect is unpredictable

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Front wing level | 7 → 12 | Aero at 155 km/h rises from 1,111 → ~1,600 N → max front = 7,657 N → deficit shrinks to 2,402 N (still understeer but less) |
| Entry speed | 155 km/h → 140 km/h | Required = 8,247 N, available = 6,807 N → deficit still 1,440 N — understeer persists |
| Entry speed | 155 km/h → 125 km/h | Required = 6,718 N < available 6,807 N → just within limits — car holds line |
| Tire compound | Medium → Soft | μ = 1.85 → max front = 7,407 N → understeer threshold moves from 120 → ~127 km/h |
| Tire wear | Fresh → 70% cliff | μ drops to ~1.40 → max front = 4,606 N → understeer occurs at even lower speeds |
| Rear wing level | 8 → 15 | Rear aero increases → neutral yaw tendency shifts rearward → more oversteer balance — can hide understeer but adds rear instability |
