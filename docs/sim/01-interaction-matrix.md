# 01 — System Interaction Matrix

## Purpose

Grid showing which systems affect which other systems. Answers the question: **"If I change X, what else changes?"**

All values reference the Formula Hitech Model 2 defaults from `00-parameter-registry.md`.

---

## Notation

| Symbol | Meaning |
|---|---|
| **●** | Direct, strong effect |
| **◐** | Indirect or conditional effect |
| — | No meaningful interaction |

---

## Matrix

**Source system (row) → affected system (column)**

| When THIS changes → | Engine | Gearbox | Aero | Suspension | Braking | Differential | Tires | Fuel | Driver Aids |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Fuel load** | — | — | — | **●** | **●** | **◐** | **●** | — | — |
| **Downforce level** | **◐** | — | — | **●** | **●** | — | **●** | — | — |
| **Tire temp / wear** | — | — | — | **◐** | **●** | **◐** | — | — | **●** |
| **Engine Braking** | **●** | **◐** | — | — | **◐** | **●** | **●** | **●** | — |
| **Gear selection** | **●** | — | — | — | — | **●** | **●** | **◐** | — |
| **Brake Bias** | — | — | — | — | **●** | — | **●** | — | — |
| **Differential setup** | — | — | — | — | — | — | **●** | — | **◐** |
| **Traction Control level** | **●** | — | — | — | — | **◐** | **●** | **◐** | — |
| **Ride height (active susp.)** | — | — | **●** | — | — | — | **◐** | — | — |
| **Steering Lock** | — | — | — | — | — | — | **●** | — | — |
| **Radiator Opening** | **●** | — | — | — | — | — | — | — | — |

---

## Detailed Interaction Notes

### 1. Fuel Load → Suspension

With more fuel (default 50 kg, max 100 kg), total car mass rises from 639 kg (dry) toward 739 kg (+15.6%).

- The active suspension must counteract greater inertial loads over kerbs and undulations
- Ride height consistency is maintained but the hydraulic actuators work harder
- At full fuel, pitch under braking and acceleration is more pronounced before the suspension corrects it

**Parameter sensitivity:** +10 kg fuel → suspension working load increases by ~3–4% at all four corners.

---

### 2. Fuel Load → Braking

More mass = more kinetic energy at any given speed = longer braking distances.

| Fuel Level | Mass | Kinetic energy at 200 km/h | Stopping distance change |
|---|---|---|---|
| 0 kg (end of race) | 639 kg | 986 kJ | Baseline |
| 50 kg (default) | 689 kg | 1,063 kJ | +7.8% |
| 100 kg (full) | 739 kg | 1,140 kJ | +15.6% |

**Key implication:** Brake points at race start (full tank) must be ~15% earlier than at end of race. Brake bias may need adjusting toward more front as fuel burns and rear lightens.

---

### 3. Fuel Load → Tires

Additional mass increases vertical tire load at all corners, which:
- Raises peak grip capacity (more normal force = more traction)
- **Also raises heat generation rate** (more load = more deformation = more heat)
- At full fuel, tires reach operating temperature faster but also wear faster

**Parameter sensitivity:** Rear tire wear rate ≈ 1.3× front (existing Fixed parameter). High fuel amplifies this multiplier in practice.

---

### 4. Fuel Load → Differential

Higher rear axle load at full fuel shifts the LSD traction threshold:
- The diff requires more torque differential before it locks up
- At 50 kg default fuel: rear axle load ≈ 689 × 0.572 × 9.81 = **3,864 N static**
- At full fuel (100 kg): rear axle load ≈ 739 × 0.572 × 9.81 = **4,145 N** (+7.3%)
- Higher preload (set at 50 Nm) maintains constant baseline lock regardless of fuel, buffering this effect somewhat

---

### 5. Downforce Level → Engine (via Drag)

Higher downforce level increases induced drag. At default (Front 7 / Rear 8):
- Estimated CdA ≈ 1.20 m²
- At max downforce (15/15): CdA rises to ~1.50 m² (+25%)
- Top speed in 6th drops from ~308 km/h to ~284 km/h at max downforce

**Direct result:** Engine reaches rev limit earlier in 6th gear at high downforce — the car spends more laps in the 11,000–14,000 RPM zone rather than punching through to 14,500.

---

### 6. Downforce Level → Suspension

Every unit of downforce is a load the suspension must accommodate:
- Active suspension must hold ride height against greater downforce-generated suction at speed
- At max downforce (both wings at 15), the active system is managing ~30% more aerodynamic load versus default
- Ground effect (venturi underfloor) is the primary source; active suspension keeps it in its optimal window

**Key interaction:** If active suspension were disabled (simulation mode option), higher downforce setups would cause greater ride height variation over bumps — inconsistent ground effect and unpredictable handling.

---

### 7. Downforce Level → Braking

More downforce at speed = more tire normal force = more braking capacity:
- At 200 km/h, default downforce provides ~4,050 N total (front 1,850 + rear 2,200)
- This adds significantly to the 689 kg × 9.81 = 6,759 N static weight
- Braking zones shorten proportionally to tire grip gain from aero load

**Practical implication:** Braking is notably later possible at high-speed corners versus low-speed hairpins. The same brake point reference cannot be used at different speeds.

---

### 8. Tire Temp / Wear → Braking

Tire condition directly sets the lockup threshold:
- Cold tires (below optimal temp): lower peak grip → lockup occurs at lower brake pressures
- Worn tires (below 70% wear): unpredictable grip → lockup threshold becomes inconsistent
- This changes the effective operating range of the brake bias control

**Implication for Brake Bias parameter:** A bias of 56.0 is tuned for tires at operating temperature. Cold or worn tires may push the actual optimal bias to a different point.

---

### 9. Tire Temp / Wear → Traction Control

TC threshold calibration is based on an expected rear wheel grip level. When tires are worn:
- Available rear grip drops
- The same TC level (e.g., 6) will allow more actual wheel acceleration before it detects "excess" slip — because the slip threshold is calibrated relative to expected grip
- Effect: TC level 6 behaves like level 5 on worn tires in terms of actual wheelspin suppression

---

### 10. Engine Braking → Differential (Coast Phase)

Engine braking level (default: 2 on a 0–6 dial) sets the deceleration torque applied through the drivetrain on lift-off.

This torque must pass through the differential:
- **High engine braking + low coast ramp (open):** Differential is semi-open on lift → torque imbalance → snap oversteer risk
- **High engine braking + high coast ramp (locked):** Differential locks on lift → even deceleration to both rear wheels → stable, mild rotation only
- **Default: Engine Braking = 2, Coast Ramp = 50°** — moderate braking, moderately locked coast diff → controlled rotation available

---

### 11. Engine Braking → Rear Tires

Engine braking creates longitudinal load on the rear tires:
- At EB = 2 (default): mild additional rear slip ratio on corner entry
- At EB = 6 (maximum): significant rear drag → rear slip ratio increases toward lockup threshold (18%)
- This is equivalent to partially trail-braking even when the driver has released the brake pedal
- Combined with combined slip (lateral + longitudinal), high EB can push the rear past its lateral grip limit

---

### 12. Gear Selection → Engine

Each gear changes the engine RPM at any given speed, placing the engine at a different point on the power curve:

| Gear | RPM at 150 km/h | Engine Zone |
|---|---|---|
| 3rd | 9,551 RPM | Peak torque zone — maximum wheel force |
| 4th | 8,275 RPM | Below peak — moderate torque |
| 5th | 7,477 RPM | Power band entry — lower output |
| 6th | 6,748 RPM | Below power band — low output |

**Implication:** An incorrect gear on corner exit places the engine in an unfavorable RPM range, limiting acceleration before the power band is reached on upshift.

---

### 13. Gear Selection → Differential

Torque delivered to the diff varies by gear (see `02B-per-gear-performance.md`):
- In 1st gear: theoretical wheel torque ≈ 3,678 Nm — far exceeds rear traction capacity
- In 6th gear: wheel torque ≈ 1,903 Nm — manageable, diff stays partially open under mild throttle

**Effect:** In lower gears, the diff is under extreme torque stress. Power ramp (65°) and preload (50 Nm) become critical for preventing snap oversteer on throttle. In upper gears, diff load is lower; the preload character dominates over the ramp.

---

### 14. Differential Setup → Tires

The LSD directly determines how torque is distributed between the two rear tires:
- **High power-on lock:** Both rear tires share torque equally → both wear at roughly the same rate
- **Low power-on lock / open:** Inside tire spins under power → inside rear wears faster
- **High coast ramp:** On lift, both rear tires decelerate equally → minimal lateral scrub
- **Low coast ramp (open):** Inside rear decelerates faster → lateral scrub on entry → inside rear wears faster

**At default settings (Power Ramp 65°, Coast Ramp 50°, Preload 50 Nm):** Rear tire wear is roughly symmetric but the inside rear will show marginally more wear in tight cornering.

---

### 15. Traction Control → Engine

TC operates by cutting ignition:
- Each TC intervention = brief ignition cut = instantaneous torque drop to near zero
- Frequency of cuts depends on TC level and rear slip amount
- At TC = 6 (default), moderate intervention → characteristic V10 crackle on corner exits
- At TC = 12, intervention is near-continuous in lower gears → significant power reduction vs. TC-off

**Implication for fuel consumption:** TC cuts interrupt combustion events → marginally less fuel is burned during TC-active phases. Small effect, but measurable on longer runs.

---

### 16. Traction Control → Differential

TC limits the torque spike that triggers aggressive LSD lock-up:
- Without TC: engine torque in 1st gear is 10,980 N at the wheels — far exceeds rear grip → violent snap, LSD must absorb huge torque differential
- With TC = 6: torque is regulated to traction limit ≈ 6,500–7,500 N → LSD operates in a more controlled range
- Effectively, TC "pre-filters" the torque before the diff sees it, reducing the severity of diff lock/unlock events

---

### 17. Ride Height → Aerodynamics

The active suspension maintains ride height within ±5 mm of target. Ground effect (venturi underfloor) is sensitive to ride height:
- Lower front ride height: more front downforce, more understeer tendency at speed
- Higher rear ride height: less rear downforce, less oversteer at speed — more rotation
- Active suspension locks in the target ride height dynamically, stabilizing the aero balance

**Without active suspension (simulation mode option):** Ground effect becomes speed-dependent and track-bump-dependent → significant lap-to-lap and corner-to-corner aero balance variation.

---

### 18. Steering Lock → Tires

Steering lock = 16.0° (default). This is the maximum front wheel steer angle.

- At full lock, the front tire is generating maximum lateral slip angle
- The tire is working at or near peak slip angle (8° from registry) even before reaching full lock
- More steering angle at low speed → more front tire heat generation
- Hairpin maneuvers at full lock are the highest-heat moment for front tires each lap

**Effect on wear:** Front inner shoulder wears fastest at tight corners with high steering input.

---

### 19. Radiator Opening → Engine

Radiator opening (default: 80%) controls cooling airflow:
- Below 50%: engine temperature rises toward thermal limit → power derating possible on long straights
- Above 90%: maximum cooling, slight additional drag (cooling drag is small but present)
- 80% default: adequate cooling at most circuits, minimal cooling drag

**Circuit dependency:** At hot tracks (Bahrain, Abu Dhabi), 90–100% is recommended. At cold tracks (Imola, Silverstone), 60–70% can reduce drag slightly.

---

## Key Cascade Chains (Multi-System Effects)

### Chain A: High Fuel → Longer Braking → Tire Heat → TC Sensitivity Change
1. Full tank (+50 kg) → kinetic energy +7.8%
2. Longer braking zones → more braking events → more brake heat
3. Prolonged braking → front tires run hotter → front grip near upper temp limit earlier
4. Overheated fronts → lockup threshold drops → TC cannot prevent front lockup (ABS domain)
5. Effective braking distance longer than expected for first 5–10 laps

### Chain B: High Downforce → More Tire Load → More Wear → Grip Cliff Earlier
1. Rear downforce level 8 (default) → at 200 km/h: ~2,200 N rear downforce
2. Higher tire normal force → increased deformation → higher wear rate
3. Rear tire wear rate × 1.3 vs front → rears reach 70% wear cliff first
4. Past 70% wear: grip becomes unpredictable → diff lock events less predictable

### Chain C: Low TC + Open Diff + Low Coast Ramp = Snap Oversteer Risk
1. TC = 0 → full engine torque to wheels
2. Low power-on lock rate → inside wheel spins, outside digs in → rotation moment
3. Low coast ramp → on lift, diff opens → one rear decelerates faster → yaw moment
4. Combined: snap oversteer on throttle reduction mid-corner is likely

### Chain D: TC Intervention → Fuel Saving → Extended Stint Length
1. High TC cuts power during corner exits
2. Less effective throttle position → less fuel consumed per lap
3. Fuel burn rate (1.5526 scalar base) drops slightly per lap when TC frequently active
4. Marginal but real over a long race: TC = 12 may save 0.5–1.0 kg over a 30-lap stint vs TC = 0
