# CHAIN-09 — Sausage Kerb: Suspension Response

## Scenario

The driver takes a wide line through a chicane and the rear-left tire strikes a sausage kerb (a raised, triangular rubber strip) at 150 km/h. The active suspension must respond to the rapid vertical impulse while the car is mid-corner. This chain traces the vertical force spike, the suspension's response window, and the brief traction disruption that results.

---

## Entry State

| Parameter | Value |
|---|---|
| Speed | 150 km/h |
| Gear | 3rd |
| Kerb type | Sausage kerb — raised triangular rubber strip |
| Kerb height | 50 mm |
| Kerb width (traverse distance) | 80 mm |
| Lateral g at contact | 0.8g (mid-corner) |
| Active suspension mode | Sport (default) |
| Tire contact | Rear-left only |

---

## Step-by-Step Chain

### Step 1 — Kerb Contact Geometry

At 150 km/h (41.67 m/s), the rear-left tire traverses the 80 mm kerb width:

```
Time to traverse kerb: t = width / speed = 0.080 / 41.67 = 1.92 ms
// t     — Kerb Traverse Time — ms, time for wheel to cross the kerb width at current speed
// width — Kerb Width — m (0.080 m = 80 mm)
// speed — Car Speed — m/s (150 km/h ÷ 3.6 = 41.67 m/s)
```

The tire must rise 50 mm during these 1.92 ms. Vertical rise rate:
```
dz/dt = 50 mm / 1.92 ms = 26.0 m/s  (vertical velocity component of wheel center)
// dz/dt — Vertical Rise Rate — m/s, upward velocity of the wheel center as it climbs the kerb profile
```

This is an **impulsive input** — 26 m/s vertical at a corner of the car.

### Step 2 — Active Suspension Response Window

The active suspension hydraulic system has a response latency of **~15 ms** from sensor input to actuator correction (measured from FW14-era documented system specs).

```
Response latency:  15 ms
Kerb traverse time: 1.92 ms
```

The kerb is fully traversed in 1.92 ms — the suspension physically **cannot respond in time**. The actuator begins moving at t = 15 ms, but the initial shock has already been transmitted to the car body.

What the active system absorbs in time:
- Secondary oscillation after the kerb (from t = 15 ms onward)
- Returns car to target ride height within 50–80 ms

### Step 3 — Vertical Force Spike at Kerb Contact

The tire strikes the kerb and must compress upward. The vertical force depends on the tire and suspension spring rate reacting to the 26.0 m/s vertical velocity:

Approximate spring-damper response at the rear corner:
```
Unsprung mass (wheel + hub + part of suspension): ~20 kg
Vertical velocity of impact: 26.0 m/s upward
Contact duration (rise phase): 1.92 ms

Impulsive force = m_unsprung × Δv / Δt = 20 × 26.0 / 0.00192 = 270,833 N
// m_unsprung — Unsprung Mass — kg, mass of wheel, hub, and lower suspension components not supported by the spring
// Δv         — Velocity Change — m/s, vertical velocity imparted by kerb strike (26.0 m/s upward)
// Δt         — Contact Duration — s, time over which impulse acts (1.92 ms = 0.00192 s)
```

This instantaneous force is unrealistically high — in practice, the tire acts as a first-stage spring (stiffness ~200 N/mm), absorbing and spreading the impulse:

```
Tire vertical stiffness: ~200 N/mm
// Tire vertical stiffness — Tire Spring Rate — N/mm, resistance of the tire carcass to vertical compression
Kerb height: 50 mm
Peak tire compression force: 200 × 50 = 10,000 N  (replaces instantaneous model)
```

Normal rear-left load before kerb: ~1,932 N (static share)
Load spike during kerb contact: **+10,000 N → peak 11,932 N**

This spike is absorbed by:
1. Tire deflection (~20 mm absorbed)
2. Suspension spring compression (remaining ~30 mm)
3. Body acceleration

### Step 4 — Post-Kerb Unloading

After the tire crests the kerb and begins to descend on the far side, the spring energy stored during compression is released:

```
Spring energy stored: ½ × k_tire × x² = ½ × 200,000 × (0.030)² = 90 J
// k_tire — Tire Spring Stiffness — N/m (200,000 N/m = 200 N/mm), elastic constant of the tire carcass
// x      — Suspension Compression — m (0.030 m = 30 mm, the portion absorbed by the suspension spring)
```

This energy launches the wheel **downward**, causing the wheel to momentarily extend past its natural ride height — creating a brief period of **near-zero contact force**:

```
Duration of unloading (wheel oscillation half-cycle at ~12 Hz):
  T/2 = 1 / (2 × 12) = 41.7 ms ≈ ~40 ms of reduced contact
// T/2   — Oscillation Half-Period — ms, time for the unsprung mass to complete half a bounce cycle (wheel down then back)
```

During these 40 ms:
- Rear-left normal force drops from 1,932 N to near **0–500 N**
- Active suspension begins correcting (from t = 15 ms): reduces unloading duration to ~25 ms in Sport mode

### Step 5 — Traction Disruption During Unloading

At 0.8g lateral with 150 km/h speed, the car was in balance. The rear-left briefly loses load:

Before kerb: Rear-left load ≈ 1,932 + (aero/2) − (lateral transfer/2)
```
Aero rear at 150 km/h: 1,237 N → per tire 619 N
// 1,237 N — Rear Downforce at 150 km/h — N, aerodynamic load on rear axle (2,200 × (150/200)²)
Lateral transfer at 0.8g: 689 × 0.8 × 9.81 × 0.28 / 1.55 = 964 N total rear → per tire 482 N
// Lateral transfer — Lateral Weight Transfer — N, normal force shifted across rear axle during cornering
// 0.28            — h_CG (Center of Gravity Height) — m, vertical distance from ground to mass center
// 1.55            — track_rear (Rear Track Width) — m, distance between rear tire contact patch centers

Rear-left (inside of corner) normal: 1,932 + 619 − 482 = 2,069 N
```

During unloading (force drops to ~200 N):
```
Available grip at rear-left: 200 × 1.7 = 340 N
// μ = 1.7 — Peak Friction Coefficient — dimensionless, grip ratio (same value even on briefly unloaded tire)
Required lateral force at rear-left: ~0.8g × (m/2) × 9.81 = ~2,704 N (rough, shared)
```

Rear-left is effectively **gripping-out** for ~25 ms — contributing near-zero lateral force to the balance. The outside rear (2,069 + 482 load from lateral transfer + spring reaction) carries all the load.

### Step 6 — Yaw Disturbance

The asymmetric rear loading (one corner unloaded, one overloaded) creates a yaw perturbation:

```
Load difference: ~2,069 N (outside rear) vs ~200 N (inside rear)
Lateral force difference: (2,069 − 200) × 1.7 = 3,177 N difference across rear axle
// μ = 1.7        — Peak Friction Coefficient — dimensionless, grip ratio applied to compute lateral force from normal force
Yaw moment: 3,177 × (track_rear / 2) = 3,177 × 0.775 = 2,462 Nm
// Yaw moment     — Yaw Moment from Asymmetric Rear Load — Nm, rotational force about vertical axis from unequal rear tire forces
// track_rear / 2 — Rear Half-Track Width — m, moment arm from car centerline to rear tire (0.775 m)
```

This yaw moment acts for ~25 ms:
```
Yaw impulse: 2,462 × 0.025 = 61.6 Nm·s
// Yaw impulse    — Angular Impulse — Nm·s, time-integrated yaw moment (force × duration)
Yaw inertia of car (~1,200 kg·m²): Δω = 61.6 / 1,200 = 0.051 rad/s = 2.9°/s
// Yaw inertia    — Moment of Inertia (Yaw) — kg·m², rotational inertia of car about its vertical axis
// Δω             — Yaw Rate Change — rad/s, resulting spin rate imparted by the impulse
```

A 2.9°/s yaw rate increase — small but perceptible. The car "twitches" toward the outside of the corner. The driver feels a brief steering wheel kick and the car deviates ~0.1–0.2° heading change before the active suspension restores balance.

### Step 7 — Active Suspension Correction

From t = 15 ms onward, the active suspension begins:
1. Detecting the ride height error at rear-left (actual vs. target)
2. Commanding the actuator to extend — re-loading the corner
3. Correction complete: t ≈ 50–80 ms post-kerb (in Sport mode)

```
Car travels during correction: 41.67 m/s × 0.080 s = 3.3 m
// 41.67 m/s — Car Speed — m/s (150 km/h ÷ 3.6), distance covered per second during active suspension correction
// 0.080 s   — Correction Duration — s (80 ms), time from kerb contact until active suspension restores target ride height
```

The car is 3.3 m past the kerb before the suspension has fully corrected. The disturbance is brief but measurable.

---

## Outcome

| Effect | Value |
|---|---|
| Peak load spike at kerb | ~11,932 N (6× static per-tire load) |
| Unloading duration | ~25 ms (Sport mode active susp.) |
| Rear-left traction during unload | ~10–25% of normal |
| Yaw perturbation | ~2.9°/s (brief twich) |
| Suspension correction time | 50–80 ms |
| Distance car travels during disturbance | ~3.3 m |
| Consequence at 0.8g lateral | Minor twitch, recoverable — driver feels a bump and brief instability |
| Consequence if driver is at 95% lateral limit | The yaw perturbation is enough to trigger snap oversteer (see CHAIN-04) |

---

## Passive Suspension Failure (Simulation Mode)

If active suspension is disabled:
- No hydraulic correction after kerb
- Car continues to oscillate at suspension natural frequency (~5 Hz passive) for 200+ ms
- Rear-left bounces 2–3 cycles before settling
- Each bounce = partial unloading → repeated yaw pulses
- Far more dangerous — especially at high speed and high lateral load

---

## Parameter Sensitivity

| Parameter | Change | Effect |
|---|---|---|
| Active suspension mode | Sport → Performance | Response latency drops to ~10 ms — correction begins sooner, disturbance reduced ~30% |
| Active suspension mode | Sport → Comfort | Softer response — correction gentler but slower (100+ ms) — longer disturbance duration |
| Active suspension | On → Off (passive) | 200+ ms oscillation, 3–4 yaw pulses — car significantly unsettled |
| Speed | 150 km/h → 100 km/h | Vertical velocity = 17.3 m/s (vs 26.0) — force spike ~50% smaller — easier to manage |
| Speed | 150 km/h → 200 km/h | Vertical velocity = 34.7 m/s — spike proportionally larger — more dangerous |
| Lateral g | 0.8g → 0.5g | More headroom in the friction circle — yaw twitch absorbed without consequence |
| Lateral g | 0.8g → 1.15g (near limit) | Yaw twitch triggers snap oversteer (combines with CHAIN-04) |
| Kerb height | 50 mm → 30 mm (low kerb) | Force spike and unloading reduced ~40% — minor disturbance |
| Kerb height | 50 mm → 70 mm (severe) | Force spike increases ~40% — greater risk; active suspension may bottom out |
