# CHAIN-08 — Wet Track: Aquaplane

## Scenario

Heavy rain has been falling for 10 minutes. Standing water 2–3 mm deep covers the run-off zones and some sections of the racing line. The driver is on slick tires (no pit for wets). At 80 km/h through a damp section, the front right tire hits a puddle — aquaplaning begins.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 80 km/h |
| Tires | Slick (medium compound) |
| Water depth on surface | 2–3 mm standing water |
| Rain intensity | Heavy |
| Track state | Wet (55–70% grip on dry line — from weather doc) |

---

## Step-by-Step Chain

### Step 1 — Aquaplane Onset Speed: Slick vs. Wet Tires

The aquaplane threshold is governed by the tire's ability to displace water from the contact patch. Slick tires have no channels — they rely entirely on tire deformation to clear water.

```
V_aqua = 43 km/h   [slick tires, empirical fixed threshold]
// V_aqua — Aquaplane Onset Speed — km/h, speed above which slick tire rides on water film
//           Fixed constant derived from the empirical formula V = 6.0 × √(P_psi) at nominal slick tire pressure.
```

**Slick tires aquaplane at only 43 km/h on standing water.** The car in this scenario (80 km/h) is nearly double the aquaplane threshold speed.

For reference with grooved wet tires (water channels displace ~2.5× more water):
```
V_aqua_wet_tires ≈ 44 × 2.5 = ~110 km/h
```

### Step 2 — Contact Patch Failure

At 80 km/h, the tire must displace ~5 litres of water per second from its contact patch area (approx. 180 × 120 mm = 0.0216 m² × 0.003 m deep × 41.7 m/s... approximated). Slick tires cannot displace this volume quickly enough at speeds above 43 km/h.

A water film forms between the tire and road:
- Tire rides on a thin water wedge (~0.5–1 mm thick)
- Contact area with road: **drops from ~0.0216 m² to near zero**
- Normal force is transmitted through water film instead of rubber-to-road contact

### Step 3 — Grip During Aquaplane

Once aquaplaning:
```
μ_aquaplane ≈ 0.05  (near-frictionless water film)
// μ_aquaplane — Aquaplane Friction Coefficient — dimensionless, near-zero grip when tire rides on water film
μ_wet_road  ≈ 0.90  (wet tarmac, slick tire)
// μ_wet_road  — Wet Road Friction Coefficient — dimensionless, grip on wet tarmac with rubber-to-road contact
μ_dry_road  ≈ 1.70  (dry tarmac, slick tire)
// μ_dry_road  — Dry Road Peak Friction Coefficient — dimensionless, maximum grip under dry conditions
```

Grip reduction: from wet road (0.90) to aquaplane (0.05) = **94.4% grip loss** at the affected tire.

### Step 4 — Effect on Braking

Normal dry braking from 80 km/h to 0:
```
F_brake_max_dry = 689 × 1.7 × 9.81 = 11,487 N  (full μ)
// F_brake_max_dry — Maximum Dry Brake Force — N, peak braking force available with full friction on dry road
a_brake_dry = 1.7g = 16.68 m/s²
// a_brake_dry     — Dry Braking Deceleration — m/s², peak deceleration at μ = 1.7 (1.7 × 9.81)
d_stop = v² / (2 × a) = (22.22)² / (2 × 16.68) = 494 / 33.36 = 14.8 m
// d_stop          — Stopping Distance — m, distance required to decelerate from entry speed to zero
// v               — Entry Speed — m/s (80 km/h ÷ 3.6 = 22.22 m/s)
// a               — Deceleration — m/s²
```

Wet road (slick on wet, no aquaplane) from 80 km/h:
```
μ = 0.90 → a = 8.83 m/s²
// μ = 0.90       — Wet Road Friction Coefficient — dimensionless, grip on wet tarmac without aquaplane
d_stop = 494 / (2 × 8.83) = 494 / 17.66 = 27.9 m  (+88% longer)
```

**During aquaplane from 80 km/h:**
```
μ ≈ 0.05 → F_brake = 689 × 0.05 × 9.81 = 338 N
// μ ≈ 0.05       — Aquaplane Friction Coefficient — dimensionless, near-frictionless water film grip
a = 338 / 689 = 0.49 m/s² = 0.05g
d_stop = 494 / (2 × 0.49) = 494 / 0.98 = 504 m  (!!!)
```

| Condition | Stopping Distance from 80 km/h |
|---|---|
| Dry, slick | **14.8 m** |
| Wet road, slick | 27.9 m (+88%) |
| **Aquaplane, slick** | **~504 m (+3,300%)** |

> At 80 km/h on standing water with slick tires, the car effectively has no brakes.

### Step 5 — Effect on Steering

The contact patch is lifted off the road — lateral force generation drops to near zero:

```
F_lateral_aquaplane = N × μ = 5,784 N (front normal at 80 km/h) × 0.05 = 289 N
// F_lateral_aquaplane — Lateral Force During Aquaplane — N, near-zero steering force when tire rides on water film
// N                   — Front Axle Normal Force — N, total vertical load on front tires at 80 km/h
// μ                   — Aquaplane Friction Coefficient — dimensionless (0.05)
```

For comparison, a gentle 300 m radius curve at 80 km/h requires:
```
F_centripetal = 689 × (22.22)² / 300 = 689 × 494 / 300 = 1,135 N
// F_centripetal — Required Centripetal Force — N, lateral force needed to follow the curve (far exceeds 289 N available)
```

**289 N available << 1,135 N required.** The car cannot follow even the gentlest curve. It tracks straight regardless of steering input.

### Step 6 — The Three Aquaplane Phases

**Phase 1 — Onset (first 0.3–0.5 s):**
- Steering feels progressively lighter
- Car begins to push wide, ignoring steering input
- Slight vibration as tire skips over water surface
- Driver still has partial control

**Phase 2 — Full Aquaplane (0.5 s → until speed drops):**
- Steering input: effectively zero response
- Braking: virtually no effect (see step 4 — 504 m stopping distance)
- Car follows its momentum vector — goes wherever it was pointed
- Speed only reduces from drag: a_drag = F_drag / m = 0.735 × (22.22)² / 689 = 362 / 689 = 0.53 m/s² → ~40 m/s per second reduction (very slow)
// a_drag  — Drag Deceleration — m/s², rate of speed reduction from aerodynamic drag alone during aquaplane (no braking)
// F_drag  — Aerodynamic Drag Force — N, air resistance (0.735 × v² using the drag constant)
// 0.735   — Drag Coefficient × Frontal Area × ½ρ — N·s²/m², combined drag constant at reference conditions

**Phase 3 — Recovery (as speed drops below 43 km/h):**
- Tire begins to contact road again
- Grip returns, but gradually — not instantly
- Aggressive steering or braking during early recovery can cause sudden spin as grip "catches"

### Step 7 — Slick vs. Wet Tire Comparison at 80 km/h

| Tire | Aquaplane threshold | μ at 80 km/h | Braking g | Steering authority |
|---|---|---|---|---|
| **Slick** | **43 km/h** | **0.05 (aquaplaning)** | **0.05g** | **~0%** |
| Intermediate | ~75 km/h | 0.75 (still gripping) | 0.75g | Full |
| Full Wet | ~110 km/h | 0.90 (full wet grip) | 0.90g | Full |

The slick tire is catastrophically wrong for wet conditions — a penalty that should be **immediately and dramatically perceptible** in the game feel.

---

## Outcome

| Effect | Slick on Standing Water at 80 km/h |
|---|---|
| Grip | ~5% of dry |
| Steering authority | ~0% |
| Braking distance | +3,300% vs dry |
| Car behavior | Tracks straight, ignores all inputs |
| Recovery | Only when speed drops below ~43 km/h (natural deceleration from drag) |

---

## Recovery

- **Nothing the driver does changes the outcome** during full aquaplane — this is a consequence, not a challenge
- Only option: wait for speed to drop below 43 km/h through aerodynamic drag (~15–20 seconds at 80 km/h)
- Once gripping again: apply inputs gently — sudden steering causes snap as grip returns asymmetrically

**Prevention:**
- Pit for wet/intermediate tires before aquaplane conditions develop
- Reduce speed voluntarily when rain begins — stay below 43 km/h through wet zones (not realistic at race pace)
- Avoid standing water puddles when possible (short-term workaround)

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Speed | 80 km/h → 50 km/h | Speed barely above slick threshold (43 km/h) — partial aquaplane, ~50% grip loss |
| Speed | 80 km/h → 40 km/h | Below threshold — no aquaplane on slicks — car has full wet grip (~0.90) |
| Tires | Slick → Intermediate | Aquaplane threshold rises to ~75 km/h — viable for light/moderate rain at race pace |
| Tires | Slick → Full Wet | Aquaplane threshold rises to ~110 km/h — safe at any racing speed in wet conditions |
| Rain intensity | Heavy → Damp | Standing water reduced or absent — aquaplane risk disappears even on slicks below 60 km/h |
| ABS | Off → High | No benefit during aquaplane — ABS cannot create grip that doesn't exist |
