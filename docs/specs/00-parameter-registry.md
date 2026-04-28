# 00 — Parameter Registry

## Purpose

Master reference of every tunable and observable parameter in the simulation. Organized by system owner. Parameters are classified by access type:

| Type | Meaning |
|---|---|
| **Fixed** | Determined by the vehicle — cannot be changed |
| **Setup** | Adjustable in the garage before a session |
| **In-Race** | Adjustable from the cockpit during a race |
| **Observable** | Physics output — read-only, cannot be set by the driver |

---

## Vehicle Baseline

The values in this document are derived from the following vehicle configuration.

| Spec | Value |
|---|---|
| Engine | V10, 3.5L, Naturally Aspirated |
| Peak Power | 707 bhp |
| Peak Torque | 386 Nm |
| Engine Placement | Mid |
| Gearbox | 6-speed Sequential |
| Weight (dry) | 639 kg |
| Weight Distribution | 42.8% F / 57.2% R |
| Wheelbase | 3.15 m |
| Electronics | Traction Control (TC) |
| Onboard Brake Bias | Yes — in-race adjustable |
| Onboard Roll Bars | No |

**Derived values:**
- Front axle load (static, dry): **273.5 kg**
- Rear axle load (static, dry): **365.5 kg**
- CG (Center of Gravity) distance from front axle: **1.80 m**
- CG (Center of Gravity) distance from rear axle: **1.35 m**

---

## 1. Engine & Powertrain

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Engine Configuration | — | — | V10, 72° | Fixed | Odd-cylinder-per-bank — inherent secondary imbalance |
| Displacement | L | — | 3.50 | Fixed | — |
| Peak Power | bhp | — | 707 | Fixed | At approx. 14,000 RPM |
| Peak Torque | Nm | — | 386 | Fixed | At approx. 9,500 RPM |
| Power at Rev Limit | bhp | — | ~660 | Fixed | Slight drop from peak at rev ceiling |
| Rev Limit | RPM | — | 14,500 | Fixed | Hard ignition cut — gear protection |
| Idle RPM | RPM | — | 2,800 | Fixed | Characteristic V10 idle resonance point |
| Power Band Entry | RPM | — | 9,000 | Fixed | RPM where power rises steeply |
| Peak Power Band | RPM | — | 12,000–14,500 | Fixed | Maximum output zone — rear traction stressed |
| Throttle Response | — | — | Instant/Linear | Fixed | No turbo lag — naturally aspirated (NA) engine |
| Aspiration | — | — | Natural | Fixed | — |
| Fuel Type | — | — | Race Unleaded | Fixed | — |
| Engine Placement | — | — | Mid | Fixed | Contributes to 57.2% rear bias |
| Idle Vibration Frequency | Hz | — | ~47 | Fixed | V10 @ 2,800 RPM: 2800/60 × 10cyl/2 = ~233 Hz primary; secondary ~47 Hz |

---

## 2. Gearbox & Driveline

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Number of Forward Gears | — | — | 6 | Fixed | — |
| Shift Pattern | — | — | Sequential | Fixed | Paddle shift — electrohydraulic actuation |
| Shift Time | ms | 40–120 | 65 | Fixed | Brief ignition cut during upshift |
| Auto-Blip on Downshift | Boolean | — | Yes | Fixed | Rev-match on downshifts — no heel-toe required |
| Gear 1 Ratio | — | 1.80–3.20 | 2.133 | Setup | Circuit-specific; short for slow circuits |
| Gear 2 Ratio | — | 1.50–2.50 | 1.824 | Setup | — |
| Gear 3 Ratio | — | 1.25–2.00 | 1.563 | Setup | — |
| Gear 4 Ratio | — | 1.05–1.65 | 1.353 | Setup | — |
| Gear 5 Ratio | — | 0.90–1.35 | 1.222 | Setup | — |
| Gear 6 Ratio | — | 0.80–1.10 | 1.103 | Setup | Tall for high-speed circuits |
| Final Drive Ratio | — | 3.50–6.00 | 5.147 | Setup | Multiplies all gear ratios — primary speed range adjustment |
| Automatic Gears | Boolean | Off / On | On | Setup | AI-managed gear changes; Off = manual paddle shift only |
| Drivetrain Loss | % | 10–18 | 13 | Fixed | Power absorbed by transmission friction |
| Rev Limiter Behavior | — | — | Hard cut | Fixed | Ignition interrupt — bounces off limiter, not a soft cap |
| Downshift Protection | Boolean | — | Active | Fixed | Refuses downshift if engine would over-rev |
| Missed Shift Penalty | — | — | Loss of drive | Fixed | Brief drive interruption if shift fails under load |

---

## 3. Aerodynamics

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Front Downforce Level | dial (1–15) | 1–15 | 7.00 | Setup | Higher = more front downforce + more drag |
| Rear Downforce Level | dial (1–15) | 1–15 | 8.00 | Setup | Higher = more rear downforce + more drag |
| Ride Height Front | mm | 10–50 | 22 | Setup | Lower = more ground effect = more downforce |
| Ride Height Rear | mm | 10–50 | 25 | Setup | Rear slightly higher is baseline |
| Ground Effect System | Boolean | — | Active | Fixed | Venturi underfloor — speed-dependent suck-down |
| Active Suspension Mode | enum | Perf / Sport / Comfort | Sport | Setup | Affects ride height consistency and ground effect stability |
| Front Downforce (at 200 km/h) | N | Observable | ~1,850 | Observable | Speed-dependent — see docs/design/02-aerodynamics.md |
| Rear Downforce (at 200 km/h) | N | Observable | ~2,200 | Observable | Speed-dependent — see docs/design/02-aerodynamics.md |
| Total Drag Force (at 200 km/h) | N | Observable | ~1,100 | Observable | Opposes forward motion |
| Aero Balance | % front | Observable | ~46 | Observable | Ratio of front to total aero downforce |

> **Downforce scale reference:**
> - 0–80 km/h: minimal — mechanical grip dominates
> - 80–150 km/h: moderate — aero begins to contribute
> - 150–250 km/h: high — tires significantly loaded by aero
> - 250+ km/h: maximum — downforce exceeds car weight

---

## 4. Suspension & Chassis

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Wheelbase | m | — | 3.15 | Fixed | Front-to-rear axle center distance |
| Track Width Front | m | — | 1.65 | Fixed | — |
| Track Width Rear | m | — | 1.55 | Fixed | — |
| Wheel Radius Front | m | — | 0.330 | Fixed | Tire outer radius (rim + rubber) |
| Wheel Radius Rear | m | — | 0.335 | Fixed | — |
| CG Height | m | — | 0.28 | Fixed | Measured from ground plane |
| Car Mass (dry) | kg | — | 639 | Fixed | Without fuel |
| Weight Distribution (dry) | % F / % R | — | 42.8 / 57.2 | Fixed | — |
| Spring Rate Front | N/mm | 50–200 | 110 | Setup | Controls longitudinal pitch & lateral roll response |
| Spring Rate Rear | N/mm | 50–200 | 120 | Setup | Rear stiffer — V10 torque loads rear heavily |
| Anti-Roll Bar Front | dial (1–12) | 1–12 | 6 | Setup | Lateral weight transfer rate to front; dial 6 ≈ 45 N/mm internal |
| Anti-Roll Bar Rear | dial (1–12) | 1–12 | 6 | Setup | Dial 6 ≈ 40 N/mm internal |
| Onboard Roll Bar Adjust | Boolean | — | No | Fixed | Not available on this vehicle |
| Steering Lock | degrees | 10.0–25.0 | 16.0 | Setup | Max front wheel steer angle; F1 cars use tight locks for direct feel |
| Radiator Opening | % | 0–100 | 80 | Setup | Cooling airflow to radiator; lower = less drag, higher heat risk |
| Damper Bump Front | N·s/m | 1,000–8,000 | 3,500 | Setup | Compression damping |
| Damper Rebound Front | N·s/m | 1,000–8,000 | 4,000 | Setup | Rebound damping |
| Damper Bump Rear | N·s/m | 1,000–8,000 | 3,800 | Setup | — |
| Damper Rebound Rear | N·s/m | 1,000–8,000 | 4,200 | Setup | — |
| Active Suspension | Boolean | — | Yes | Fixed | Hydraulic actuators — maintains ride height dynamically |
| Active Susp. Failure Mode | — | — | Passive fallback | Fixed | Sim mode option — reverts to spring/damper only |

---

## 5. Braking

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Disc Material | — | — | Carbon-Carbon | Fixed | High bite, highly temperature-sensitive |
| Brake Temp Optimal Low | °C | — | 400 | Fixed | Below this: bite is reduced and inconsistent |
| Brake Temp Optimal High | °C | — | 750 | Fixed | Above this: fade begins |
| Brake Temp Critical | °C | — | 900 | Fixed | Severe fade — risk of damage |
| Brake Bias | % front | 45–65 | 56.0 | In-Race | Onboard adjustable; 56/44.1 F/R default — forward-biased for trail braking |
| Engine Braking | dial (0–6) | 0–6 | 2 | Setup | Deceleration torque on lift-off; higher = stronger rear drag on corner entry |
| Brake Pressure Input | % | 0–100 | — | Observable | Driver pedal position |
| Front Lockup Threshold | slip % | — | 15 | Fixed | Wheel slip ratio at which lockup behavior triggers |
| Rear Lockup Threshold | slip % | — | 18 | Fixed | Rear tolerates slightly more slip before lockup |
| ABS Level | enum | Off / Low / Med / High | Off | In-Race | ABS: Anti-lock Braking System — not standard on this vehicle (TC only) |

---

## 6. Differential

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Differential Type | — | — | Clutch Pack LSD | Fixed | LSD: Limited-Slip Differential — mechanical clutch-pack; ramp-angle and preload based |
| LSD Clutch Plates | count | 4–8 | 6 | Fixed | More plates = more lock torque capacity |
| Power-On Lock Rate | % | 0–100 | 55 | Setup | Locking strength when throttle is applied |
| Power-Off Lock Rate | % | 0–100 | 25 | Setup | Locking strength under engine braking / lift-off |
| Power Ramp Angle | degrees | 20–80 | 65 | Setup | Lower angle = more progressive; 65° = assertive lock-up on throttle |
| Coast Ramp Angle | degrees | 20–80 | 50 | Setup | 50° = balanced rotation tool on lift — tighter than power ramp |
| Preload | Nm | 0–100 | 50 | Setup | Constant baseline lock — higher preload = more stable baseline |

> **Character summary at these defaults:**
> Power-on: assertive lock (ramp 65°, 6 plates, preload 50 Nm) — planted exits, moderate push-straight tendency.
> Power-off: balanced rotation (coast ramp 50°) — rotation on lift available; high preload keeps the diff from going fully open.

---

## 7. Tires

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Compound | enum | Soft / Medium / Hard | Medium | Setup | Affects grip peak, wear rate, optimal temp window |
| Peak Longitudinal Slip Ratio | % | — | 12 | Fixed | Slip ratio at maximum longitudinal grip |
| Peak Lateral Slip Angle | degrees | — | 8 | Fixed | Slip angle at maximum lateral grip |
| Grip Dropoff Curve | — | — | Progressive | Fixed | Not a cliff — falloff is gradual and readable |
| Wear Cliff Threshold | % wear | — | 70 | Fixed | Below 70% = unpredictable grip loss — pit required |
| Rear Wear Rate Multiplier | — | — | 1.3× front | Fixed | Rear tires wear faster due to drive torque stress |

> **Compound performance reference:**
> | Compound | Peak Grip | Wear Rate | Optimal Stint |
> |---|---|---|---|
> | Soft | High | Fast | Qualifying / short stints |
> | Medium | Moderate | Moderate | Standard race compound |
> | Hard | Lower | Slow | Long stints / high-temp tracks |

---

## 8. Fuel System

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Max Fuel Capacity | kg | — | 100 | Fixed | Tank limit |
| Race Start Fuel Load | kg | 0–100 | 50 | Setup | Set in garage before race; 50 kg = mid-race or qualifying load |
| Fuel Cell Position | — | — | Central / rear of driver | Fixed | Deliberately neutral CG position |
| Fuel Density | kg/L | — | 0.72 | Fixed | Race unleaded |
| Fuel Consumption Rate | scalar | — | 1.5526 | Fixed | Base consumption rate scalar; maps to ~1.5–3.5 kg/lap depending on circuit length and throttle use |
| Fuel Mass Effect on CG | — | — | Marginal rear shift | Fixed | Full tank shifts CG rearward ~5–8 mm |
| Fuel Remaining | kg | 0–100 | — | Observable | Real-time — updates 1 Hz |
| Full-Tank Weight Penalty | kg | — | +80 | Fixed | Car is ~12.5% heavier at race start |
| Lap Time Gain per 10 kg Burned | s | — | ~0.05–0.10 | Observable | Approximate — circuit dependent |

---

## 9. Driver Aids

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Traction Control Level | dial (0–12) | 0–12 | 6 | In-Race | 0 = off; 12 = maximum; vehicle has TC electronics fitted |
| TC Threshold @ Level 0 | % rear wheel excess | — | Off | Fixed | No intervention |
| TC Threshold @ Level 6 | % rear wheel excess | — | ~8 | Fixed | Mid-range cut — moderate wheelspin allowed |
| TC Threshold @ Level 12 | % rear wheel excess | — | ~2 | Fixed | Near-zero wheelspin tolerance |
| TC Cut Character | — | — | Ignition cut | Fixed | Brief stutter — V10 crackle cue |
| ABS Level | enum | Off / Low / Med / High | Off | In-Race | Not standard on this vehicle (TC-only electronics) |
| Stability Assist | enum | Off / Low / High | Off | In-Race | Yaw correction — catches snap oversteer |
| Brake Bias Assist | Boolean | On / Off | Off | In-Race | Off — driver has manual onboard brake bias control |
| Aid Profile Preset | enum | Arcade / Interm / Sim | Intermediate | Setup | Bundled preset; individual aids overrideable |

---

## 10. Controls & Force Feedback

| Parameter | Unit | Range | Default | Type | Notes |
|---|---|---|---|---|---|
| Vehicle FFB Gain | % | 0–100 | 100 | Setup | FFB: Force Feedback — master multiplier for output to wheel hardware |

> **FFB note:** 100% is the reference gain for the Formula Hitech Model 2. Reducing below 100% softens all force feedback uniformly — useful for weaker wheel bases. Increasing above 100% risks clipping on peak forces.

---

## 11. Observable State Variables

Physics outputs computed by the engine — read-only from the driver's perspective. Exposed for display, audio, AI, and feedback systems.

| Parameter | Unit | Hz | System | Notes |
|---|---|---|---|---|
| Vehicle Speed | km/h | 60 | Core | — |
| Engine RPM | RPM | 60 | Engine | — |
| Current Gear | 1–6 | 60 | Gearbox | 0 = neutral |
| Throttle Position | % | 60 | Input | 0–100 |
| Brake Pressure | % | 60 | Input | 0–100 |
| Steering Angle | degrees | 60 | Input | ±45° |
| Longitudinal G | G | 60 | Dynamics | + = acceleration; − = braking |
| Lateral G | G | 60 | Dynamics | + = right turn |
| Yaw Rate | °/s | 60 | Dynamics | Rate of heading change — spin detector |
| Body Roll | degrees | 60 | Suspension | — |
| Pitch Angle | degrees | 60 | Suspension | + = nose up |
| Wheel Normal Load FL | N | 60 | Dynamics | Static + dynamic (aero + weight transfer) |
| Wheel Normal Load FR | N | 60 | Dynamics | — |
| Wheel Normal Load RL | N | 60 | Dynamics | — |
| Wheel Normal Load RR | N | 60 | Dynamics | — |
| Wheel Slip Ratio FL | % | 60 | Tire | Longitudinal — 0% = no slip |
| Wheel Slip Ratio FR | % | 60 | Tire | — |
| Wheel Slip Ratio RL | % | 60 | Tire | — |
| Wheel Slip Ratio RR | % | 60 | Tire | — |
| Lateral Slip Angle FL | degrees | 60 | Tire | — |
| Lateral Slip Angle FR | degrees | 60 | Tire | — |
| Lateral Slip Angle RL | degrees | 60 | Tire | — |
| Lateral Slip Angle RR | degrees | 60 | Tire | — |
| Tire Surface Temp FL | °C | 10 | Tire | 3-zone (inner / mid / outer) averaged |
| Tire Surface Temp FR | °C | 10 | Tire | — |
| Tire Surface Temp RL | °C | 10 | Tire | — |
| Tire Surface Temp RR | °C | 10 | Tire | — |
| Tire Wear FL | % | 10 | Tire | 100 = new; 70 = cliff threshold |
| Tire Wear FR | % | 10 | Tire | — |
| Tire Wear RL | % | 10 | Tire | — |
| Tire Wear RR | % | 10 | Tire | — |
| Brake Temp FL | °C | 30 | Braking | — |
| Brake Temp FR | °C | 30 | Braking | — |
| Brake Temp RL | °C | 30 | Braking | — |
| Brake Temp RR | °C | 30 | Braking | — |
| Downforce Front | N | 30 | Aero | Speed-dependent |
| Downforce Rear | N | 30 | Aero | — |
| Total Drag Force | N | 30 | Aero | — |
| Active Susp. Position FL | mm | 60 | Suspension | Actuator extension from nominal |
| Active Susp. Position FR | mm | 60 | Suspension | — |
| Active Susp. Position RL | mm | 60 | Suspension | — |
| Active Susp. Position RR | mm | 60 | Suspension | — |
| TC Intervention | Boolean | 60 | Aids | True = power currently being cut |
| ABS Intervention | Boolean | 60 | Aids | True = brakes currently being pulsed |
| Oversteer Angle | degrees | 60 | Dynamics | Rear slip angle − front slip angle; + = oversteer |
| Fuel Remaining | kg | 1 | Fuel | — |
| Fuel Remaining | % | 1 | Fuel | Relative to race start load |

---

## Parameter Count Summary

| System | Setup/In-Race | Fixed | Observable |
|---|---|---|---|
| Engine & Powertrain | 0 | 13 | — |
| Gearbox & Driveline | 9 | 6 | — |
| Aerodynamics | 4 | 3 | 4 |
| Suspension & Chassis | 10 | 10 | — |
| Braking | 3 | 7 | 1 |
| Differential | 6 | 2 | — |
| Tires | 1 | 5 | — |
| Fuel System | 1 | 4 | 3 |
| Driver Aids | 4 | 5 | — |
| Controls & FFB | 1 | 0 | — |
| State Variables | — | — | 42 |
| **Total** | **39** | **55** | **50** |
