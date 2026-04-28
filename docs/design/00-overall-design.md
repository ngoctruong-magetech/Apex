# 00 — Overall Vehicle Design

## Design Philosophy

> Simulation-inspired. Arcade-delivered.

Apex R&D is an F1-style arcade racing game built around the feel of a specific car and era: the **Formula Hitech Model 2** as experienced in Automobilista 2, drawing directly from the **Williams FW14 (1992)** — the car that pioneered active suspension, semi-automatic gearboxes, and sophisticated driver aids in Formula 1.

The goal is not a full simulation. It is to extract the *feel* of this machine and deliver it in a form that is engaging, readable, and rewarding across a broad range of players. See [10-feedback-feel-targets.md](10-feedback-feel-targets.md) for the full validation checklist.

---

## Reference Vehicles

| Vehicle | Role |
|---|---|
| Formula Hitech Model 2 (Automobilista 2) | Primary driving feel target — the reference experience |
| Williams FW14B (1992) | Technical reference — active suspension, V10, semi-auto gearbox |
| EA F1 25 | Contrast reference — what this car should *not* feel like |

The Formula Hitech / FW14 era belongs to the **3.5L naturally aspirated period of Formula 1 (pre-1995)**:
- No hybrid systems — pure mechanical and aerodynamic performance
- Active suspension legal and in active use
- Traction control and ABS legal and sophisticated
- High mechanical grip emphasis — less aero-dependent than modern F1

---

## Vehicle Summary

### Powertrain — V10, 3.5L, Naturally Aspirated
See [04-powertrain-braking.md](04-powertrain-braking.md)

A 72° V10, approximately 700–750 hp, with a rev ceiling around 14,500 RPM. There is no turbo lag — throttle response is immediate. The power curve has a dramatic character:

- Below ~9,000 RPM: strong but manageable
- Above ~9,000 RPM: the engine surges — a clear, physical step in acceleration
- Above ~12,000 RPM: maximum output, the rear grip is the limiting factor

Even at idle, the V10's inherent imbalance creates a rhythmic resonance through the chassis — a whole-body tremor the driver feels before touching the throttle. This idle character is a deliberate identity marker separating this car from modern hybrid F1.

**Gearbox:** 6-speed sequential semi-automatic, paddle-shifted, fast (~50–80 ms per shift) but mechanically tactile. Shifts feel like events, not transitions.

---

### Active Suspension — The Defining Feature
See [11-active-suspension.md](11-active-suspension.md) and [03-car-dynamics-balance.md](03-car-dynamics-balance.md)

The active suspension is what makes this car feel fundamentally different from any modern F1 game. Four hydraulic actuators — one per wheel corner — are controlled by a dedicated ECU reading body motion sensors. The system maintains a commanded ride height regardless of braking, cornering, acceleration, or road surface.

**What it does:**
- Nose stays flat under hard braking — no dive until the system reaches its travel limit
- Body roll is suppressed in corners — the car feels glued to the track
- Kerb strikes are absorbed before disturbing the chassis
- Ride height (and therefore aerodynamic downforce) stays consistent lap to lap

Three modes available — **PERFORMANCE**, **SPORT**, **COMFORT** — trading aero efficiency for bump compliance. Without active suspension (simulation mode option), the car becomes immediately, dramatically more nervous.

The active suspension communicates: *"I have this. You focus on the inputs."*

---

### Aerodynamics — Significant but Secondary
See [02-aerodynamics.md](02-aerodynamics.md)

Aerodynamic downforce scales with vehicle speed squared. At low speeds, mechanical grip dominates. At racing speeds, aero significantly loads all four tires, adding stability and corner speed. The car's underfloor generates additional downforce through ground effect — low ride height creates a low-pressure zone that pulls the car toward the track.

The active suspension is the key enabler of consistent ground effect: without it, ride height varies and downforce oscillates. With it, the car is always in the optimal aero window.

Aerodynamic setup (wing angles) is a garage parameter — higher downforce gives more corner grip at the cost of top speed. Unlike modern F1, the car is not heavily aero-dependent: mechanical grip, tire management, and differential behavior matter more.

---

### Tires — The Foundation of Everything
See [01-tire-physics.md](01-tire-physics.md)

Every other system expresses itself through the four contact patches. The tire model targets Pirelli-spec slick behavior as experienced in the Formula Hitech: responsive, with a clear degradation curve and a readable overload threshold.

**Dry compounds:**
| Compound | Character |
|---|---|
| Soft | Highest initial grip, fastest wear — cliff arrives early |
| Medium | Balanced — most consistent across a stint |
| Hard | Slightly wooden until warm, sustains performance longest |

**Wet-weather tires:**
| Compound | Character |
|---|---|
| Intermediate | Best in transitional conditions — outperforms slicks in wet, faster than Full Wet on a drying line |
| Full Wet | Maximum wet grip; ablates within ~2 laps on dry — the car becomes progressively undriveable |

Tires degrade through slip, lateral load, and time on track. The rear tires wear faster than fronts due to power-on stress on corner exit. A worn tire should be visible in handling before it becomes critical.

**Load sensitivity** means every weight transfer event costs total grip — smooth inputs preserve more grip than aggressive, lurching ones.

---

### Braking — Carbon Discs, High Bite
See [04-powertrain-braking.md](04-powertrain-braking.md)

Carbon-carbon disc brakes with high initial bite and strong temperature dependence. Cold brakes are inconsistent; optimal temperature delivers maximum stopping power. Front lockup produces smoke and a steering-goes-light sensation; rear lockup risks a spin. Brake bias is configurable — a meaningful setup and in-race parameter in simulation mode.

---

### Differential — Mechanical LSD
See [05-differential-behavior.md](05-differential-behavior.md)

A mechanical limited-slip differential — LSD — with separate ramp angle settings for acceleration and deceleration phases, and a configurable preload. Key handling levers:

- **High power-on lock:** planted, stable exits — suppresses snap oversteer under throttle
- **Low power-on lock:** more rotation available, higher snap oversteer risk on exit
- **Power-off setting:** controls trailing throttle oversteer — skilled drivers use lift mid-corner as a rotation tool

---

### Car Balance — Stable with a Snap Oversteer Sting
See [03-car-dynamics-balance.md](03-car-dynamics-balance.md)

The defining dynamic characteristic: **stable and confidence-inspiring in normal operation, but capable of sudden snap oversteer if pushed past its limits.**

- **Understeer tendency:** mild, especially at high fuel load or in tight slow corners — the car pushes wide progressively, recoverable
- **Oversteer tendency:** rear steps out on corner exit under aggressive throttle — manageable
- **Snap oversteer:** sudden high-speed rear breakaway triggered by abrupt mid-corner lift, kerb impact, or aggressive throttle — requires fast counter-steer, narrow recovery window

The active suspension significantly reduces the frequency of snap events by keeping the car balanced, but the physics underneath remains honest.

---

### Driver Aids — Historically Accurate Accessibility Layer
See [09-driver-aids.md](09-driver-aids.md)

Driver aids are both period-correct and the game's primary difficulty scaling mechanism.

| Aid | Purpose |
|---|---|
| ABS — Anti-Lock Braking System | Prevents wheel lockup under braking |
| TC — Traction Control | Manages rear wheelspin on corner exit |
| Stability Assist | Catches lateral spin events — the beginner safety net |
| Brake Bias Assist | Auto-adjusts front/rear brake distribution |

Three preset profiles: **Full Aids (Arcade)**, **Intermediate**, **Simulation**. Each aid is also individually adjustable.

---

### Fuel Load — A Race Within a Race
See [06-fuel-load-effect.md](06-fuel-load-effect.md)

A full tank adds approximately 80–100 kg to the car — roughly 30–35% heavier than minimum fuel weight. The car understeers more, braking distances are longer, direction changes are sluggish. As fuel burns lap by lap, the car progressively lightens and sharpens. The contrast between lap 1 and the final laps should feel like driving a different setup.

---

### Track Surface & Weather
See [07-track-surface-interaction.md](07-track-surface-interaction.md) and [08-weather-environmental.md](08-weather-environmental.md)

The track is not uniform or static. The racing line is rubbered in — grippy and reliable. Off-line is dusty, cold, and significantly lower grip. Tire marbles accumulate off-line in later race stages. Going off-line to defend or overtake carries a real cost.

In wet conditions, grip drops dramatically. The transitional phase — a drying racing line surrounded by wet track — is the most demanding surface state. Aquaplaning at high speed is a recoverable but uncontrollable event.

---

## Primary Feel Targets

| Target | Description |
|---|---|
| Alive at idle | V10 vibration through the chassis before any throttle input |
| Active suspension: confidence, not numbness | Planted and flat over bumps — but the driver still feels the surface |
| More stable than modern F1 | Composed, settled — the challenge is exits and power, not constant catching |
| Corner entry: firm and predictable | Decisive turn-in, progressive understeer if the limit is exceeded |
| Corner exit: rewarding, not forgiving | Smooth throttle is rewarded; aggressive early throttle steps the rear out |
| V10 power step above 9,000 RPM | Two distinct phases — strong, then brutal |
