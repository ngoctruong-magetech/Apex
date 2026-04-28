# 04 — Powertrain & Braking

## Overview

The Formula Hitech Model 2's powertrain is centered on a **3.5-litre naturally aspirated V10**, placing it squarely in the early 1990s F1 technical era. This engine is loud, physical, and visceral — it vibrates the car at idle, screams toward its rev ceiling, and demands respect in the upper RPM range. The braking system matches the era: powerful carbon-carbon discs with a high initial bite and significant sensitivity to brake bias and temperature.

---

## 1. V10 3.5L Engine Character

### Specifications (Reference)

| Parameter | Value |
|---|---|
| Configuration | 72° V10 |
| Displacement | 3,500 cc (3.5L) <!-- cc // Cubic Centimetres — unit of engine displacement volume --> |
| Power Output | ~700–750 hp <!-- hp // Horsepower — imperial unit of engine power output; 1 hp ≈ 745.7 W --> |
| Rev Ceiling | ~14,000–14,500 RPM <!-- RPM // Revolutions Per Minute — rotational speed of the engine crankshaft --> |
| Aspiration | Naturally aspirated |
| Fuel | Unleaded race fuel |

### Power Delivery Curve

The V10 3.5L has a characteristic power curve:

- **Idle to 5,000 RPM:** Low power, torque builds gradually
- **5,000–9,000 RPM:** Moderate power, linear torque delivery — usable, controllable
- **9,000–12,000 RPM:** Power rises steeply — the engine comes alive
- **12,000–14,500 RPM:** Peak power band — maximum output, aggressive delivery, rear traction is stressed
- **Above rev limiter:** Hard cut, immediate power loss, gear protection kicks in

**Implementation target:**
- The power curve should feel like a transition from manageable to overwhelming as RPM climbs
- Below 9,000 RPM the car is controllable; above 12,000 RPM the driver must be deliberate with inputs
- The rev ceiling should feel like a physical wall — the engine screaming at its limit

### Throttle Response

The V10 is naturally aspirated — there is no turbo lag. Throttle response is immediate and linear.

- Small throttle inputs produce proportional power increases
- There is no dead zone or lag between input and response
- This makes the car honest but demanding — every throttle mistake is immediate

**Implementation target:**
- Throttle response should feel instantaneous
- Progressive throttle application on corner exit should reward smooth inputs
- Aggressive full-throttle application from low speed should cause immediate wheelspin

---

## 2. Engine Idle Vibration / NVH

One of the defining sensory experiences of the Formula Hitech Model 2, as noted by the driver, is the **vibration present in the car body even before the throttle is engaged**. This is a characteristic of high-revving V10 engines at idle.

### Source of Vibration

- A V10 configuration has an inherent secondary imbalance due to its odd cylinder count per bank
- At idle (~2,500–3,500 RPM), this creates a rhythmic, low-frequency resonance through the chassis
- The vibration is felt through the steering wheel, seat, and floor — the entire car is alive

### Vibration Model

| State | Vibration Level | Character |
|---|---|---|
| Engine off | None | Silence |
| Idle (no throttle) | Low, persistent | Rhythmic resonance, whole-body tremor |
| Low RPM (<6,000) | Low-moderate | Vibration blends with mechanical noise |
| Mid RPM (6,000–10,000) | Moderate | Vibration masked by exhaust/intake roar |
| High RPM (10,000+) | High-frequency | Engine screams — vibration becomes blur |

**Implementation target:**
- Idle vibration should be implemented as a persistent, low-amplitude screen shake or controller rumble
- It should be immediately noticeable when the engine starts and the player has not touched the throttle
- The vibration character should contrast with EA F1 25 — that game's modern hybrid V6 turbo is smoother and quieter at idle
- Vibration diminishes perceptually at speed as aerodynamic and road noise overtake it

---

## 3. Brake System

### Carbon-Carbon Disc Brakes

The car uses carbon-carbon disc brakes, identical in concept to the FW14-era F1 brakes.

**Characteristics:**
- Extremely high stopping power — one of the most powerful braking systems in motorsport
- **High initial bite** — the first touch of the brake pedal delivers significant deceleration
- Performance is highly temperature-dependent:
  - Cold carbon brakes (below ~400°C): reduced bite, inconsistent
  - Optimal temperature (~400–750°C): maximum bite and modulation
  - Overheated (>800°C): brake fade, reduced performance, potential fire risk

### Brake Bias

Brake bias controls the distribution of braking force between front and rear axles.

| Bias Setting | Front/Rear | Effect |
|---|---|---|
| More Front Bias | 60/40 | More front braking — risk of front lockup, more stability |
| Balanced | 52/48 | Neutral baseline — default setup |
| More Rear Bias | 45/55 | More rear braking — risk of rear lockup, potential spin |

**In-game:**
- Brake bias is adjustable during a race via the cockpit controls (simulation mode)
- In arcade mode, an optimal bias is applied automatically based on speed and load
- The driver can feel brake balance through front vs. rear lockup tendency

### Lockup Behavior

- Front lockup: front wheels stop rotating, car goes straight, steering becomes ineffective
- Rear lockup: rear wheels stop rotating, rear steps out, risk of spin
- Lockup is triggered when brake pressure exceeds the tire's current grip capacity
- ABS prevents lockup when enabled (see Driver Aids)

**Implementation target:**
- Lockup should feel dramatic and visible — locked wheels produce smoke and a distinctive vibration
- Front lockup should be more common at high brake bias — a natural consequence to manage
- Recovery from lockup should require releasing brake pressure momentarily

---

## 4. Sequential Semi-Automatic Gearbox

### Specifications (Reference — Williams FW14 era)

| Parameter | Value |
|---|---|
| Type | Sequential semi-automatic |
| Speeds | 6 forward gears |
| Shift Method | Paddle shift (steering wheel-mounted) |
| Shift Time | ~50–80 ms <!-- ms // Milliseconds — 1/1000th of a second; measure of gearshift engagement duration --> |
| Control | Electrohydraulic actuation |

### Shift Feel

- Shifts are fast but mechanical — there is a brief but perceptible engagement feel
- Upshifts are clean and immediate — the engine briefly cuts ignition during the shift
- Downshifts require rev-matching — the gearbox blips the throttle automatically (auto-blip) or the driver heel-toes

### Missed Shift Penalty

If a shift is attempted at the wrong RPM or under extreme load:
- The shift may be rejected (gear protection prevents damage)
- A failed shift causes a momentary loss of drive — brief but punishing at corner exit

### Rev Limiter & Gear Protection

- **Rev limiter:** Hard cut at ~14,500 RPM — ignition is interrupted to protect the engine
- **Downshift protection:** The gearbox refuses a downshift if it would cause the engine to over-rev
- Both systems should feel mechanical — a hard bounce off the limiter, not a smooth cap

**Implementation target:**
- Shifts should feel tactile and fast — rewarding the player for timing them correctly
- The engine tone should change distinctly with each gear change
- Missed shifts should be rare but meaningful — a consequence of rushing through a gear sequence

---

## 5. Rear Traction on Corner Exit

Corner exit traction is the primary throttle challenge of the Formula Hitech Model 2. The V10's aggressive upper-range power delivery, combined with rear-weight transfer under acceleration, creates a demanding rear traction situation.

### Exit Traction Phases

**Phase 1 — Apex to mid-corner:**
- Car is still rotating, throttle begins to apply
- Rear tires are under lateral load — longitudinal traction is reduced (combined slip)
- Throttle must be applied gradually to avoid spinning the rear

**Phase 2 — Mid-corner to exit:**
- Car begins to straighten, lateral load decreases
- Throttle can be applied more aggressively
- Rear traction improves as the car aligns with the direction of travel

**Phase 3 — Full exit:**
- Car is straight, full power available
- Below 9,000 RPM: manageable; above 12,000 RPM: rear grip is the limiting factor

**Implementation target:**
- Corner exit should feel like a skill challenge — too much throttle too early = spin
- Smooth, progressive throttle application should be rewarded with clean, fast exits
- Traction control (when enabled) should soften the challenge without eliminating the feel
