# 05 — Event State Machines

## Purpose

For each physics event with distinct phases, define:
- Every discrete **state** and what physics are active within it
- **Entry conditions** — the numeric threshold that triggers a transition in
- **Exit conditions** — what drives the transition out (recovery or escalation)
- **Recovery actions** available to the driver at each phase

These are the implementation blueprints for event logic. Where a Causal Chain describes *why* an event happens, a State Machine describes *how it progresses and terminates*.

All thresholds are derived from the baseline established in `02A`–`04`.

---

## State Machine Index

| ID | Event | Trigger | States |
|---|---|---|---|
| SM-01 | Rear Wheelspin | Wheel force > rear traction limit | GRIPPED → THRESHOLD → SLIPPING → DEEP_SPIN |
| SM-02 | Wheel Lockup (Braking) | Brake force > axle traction limit | ROLLING → CRITICAL → LOCKED → FADE / SPIN_ENTRY |
| SM-03 | Snap Oversteer | Inside rear exits friction circle mid-corner | BALANCED → ROTATION → SNAP → SPIN |
| SM-04 | Aquaplane | Speed above aquaplane threshold on standing water | DAMP → ONSET → FULL_AQUAPLANE → RECOVERY |
| SM-05 | Tire Wear Cliff | Cumulative wear passes 70% threshold | FRESH → WORKING → DEGRADED → CLIFF_APPROACH → PAST_CLIFF → UNDRIVEABLE |

---

## SM-01 — Rear Wheelspin

**Trigger scenario:** Driver applies throttle. Wheel force at rear axle exceeds available rear traction. Rear wheels spin up faster than car speed.

**Primary reference:** CHAIN-01, CHAIN-10

---

### States

| State | Slip Ratio | Grip State | Drive Force Delivered | TC Activity |
|---|---|---|---|---|
| **GRIPPED** | 0 – 8% | Rising — approaching peak | Full wheel force → full drive | Inactive |
| **THRESHOLD** | 8 – 12% | Near peak — maximum grip zone | ~90–100% of traction limit | TC fires (if TC > 0): ignition cut begins |
| **SLIPPING** | 12 – 30% | Past peak — grip falling | 60–90% of traction limit | TC cuts repeatedly; may not fully recover |
| **DEEP_SPIN** | > 30% | Friction-limited — scrubbing | ~45–65% of traction limit | TC overwhelmed — cannot recover to grip |

---

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> GRIPPED

    GRIPPED --> THRESHOLD : slip > 8%

    THRESHOLD --> GRIPPED : TC ignition cut / throttle lift (slip drops < 8%)
    THRESHOLD --> SLIPPING : slip > 12% (TC off or torque overwhelming)

    SLIPPING --> THRESHOLD : throttle modulation / car speed rises to catch wheel
    SLIPPING --> DEEP_SPIN : slip > 30%

    DEEP_SPIN --> SLIPPING : partial throttle release

    GRIPPED --> [*] : corner exit complete / upshift reduces wheel force
```

---

### Entry and Exit Conditions

| Transition | Entry Condition | Exit Condition | Time Scale |
|---|---|---|---|
| GRIPPED → THRESHOLD | Wheel force > 7,167 N rear traction (straight), or < 6,788 N in 0.6g corner | Throttle lift / TC cut reduces wheel force | ~70–100 ms from full throttle |
| THRESHOLD → GRIPPED | Ignition cut drops torque to ~0 Nm; wheel decelerates to < 8% slip | — | ~40 ms per TC cycle |
| THRESHOLD → SLIPPING | TC off, or torque so high that cuts cannot fully recover slip | Partial throttle | ~120–200 ms from THRESHOLD entry (TC off) |
| SLIPPING → DEEP_SPIN | Sustained excess — tire past peak slip (12%), continued acceleration | Throttle reduction | ~200–400 ms from SLIPPING onset |
| DEEP_SPIN → SLIPPING | Partial throttle release — wheel force drops below deep-slip friction level | — | ~100–200 ms |

---

### TC Intervention Cycle (TC Level 6, THRESHOLD State)

```
t=0 ms:     Throttle 100% — slip crosses 8%
// SR (Slip Ratio) crosses 8% — Slip Ratio threshold for TC level 6 intervention
t≈70 ms:    TC triggers — ignition cut, engine torque → ~0 Nm
// TC  — Traction Control — electronic aid; ignition cut drops torque immediately
t≈75 ms:    Wheel force drops to ~0 — rear wheels decelerate
t≈110 ms:   Slip drops below 8% — TC releases — torque restores to 320 Nm
// SR drops below 8% → TC releases ignition cut, engine torque resumes
t≈150 ms:   Slip crosses 8% again — TC fires
// SR — Slip Ratio — re-enters threshold zone, TC cycle repeats
Cycle:      ~25 Hz — 25 interventions per second
```

Net effect: slip oscillates around 8%, maintaining ~90% of peak grip. Exhaust crackle at ~125 micro-detonations/second.

---

### Recovery Actions by State

| From State | Driver Action | Effect |
|---|---|---|
| THRESHOLD | Nothing (TC handles) | TC holds slip at 8% — optimal |
| THRESHOLD (TC off) | Smooth throttle ramp: 30% → 60% → 100% over ~1.5 s | Reduces wheel force below traction limit |
| SLIPPING | Partial throttle release to ~65% | Reduces wheel force to ≈ traction limit |
| SLIPPING | Upshift (if possible) | Lower gear ratio → lower wheel force → slip reduces naturally |
| DEEP_SPIN | Full throttle lift | Fastest recovery — wheel force drops to 0, rear grip restores in ~200–300 ms |

**Do not:** Apply steering input during DEEP_SPIN — lateral disturbance on a spinning rear causes snap oversteer entry (SM-03).

---

## SM-02 — Wheel Lockup (Braking)

**Trigger scenario:** Driver applies brake pedal. Commanded brake force exceeds traction available at one or both axles. Wheels decelerate faster than the car — slip ratio rises past lockup threshold.

**Primary reference:** CHAIN-02. ABS not fitted to this vehicle.

---

### States

| State | Slip Ratio | Grip State | Consequence | Axle |
|---|---|---|---|---|
| **ROLLING** | 0 – 10% | Building brake force — grip rising | Full directional control | Both |
| **FRONT_CRITICAL** | 10 – 15% | Front at ~85–100% traction utilization | Steering lightens — oversteer tendency on trail braking | Front |
| **REAR_CRITICAL** | 10 – 18% | Rear at ~85–100% traction utilization | Car stable but rear squirm, slight oversteer | Rear |
| **FRONT_LOCKED** | > 15% | Front traction exhausted — flat-spotting | Understeer — car tracks straight, ignores steering | Front |
| **REAR_LOCKED** | > 18% | Rear traction exhausted | Oversteer — yaw moment building, spin risk | Rear |
| **THERMAL_FADE** | > 15% + sustained | Carbon disc overheating — bite reducing | Brake force drops even with full pedal — distance grows | Front (primary) |
| **SPIN_ENTRY** | — | Rear locked > 0.3 s, yaw uncorrected | Transitions into SM-03 SNAP state | Rear → whole car |

---

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> ROLLING

    ROLLING --> FRONT_CRITICAL : front brake util > 85%
    ROLLING --> REAR_CRITICAL : rear brake util > 90%

    FRONT_CRITICAL --> ROLLING : brake modulation (reduce pedal pressure)
    FRONT_CRITICAL --> FRONT_LOCKED : front util > 100% (brake force exceeds N_front × μ)

    REAR_CRITICAL --> ROLLING : brake modulation
    REAR_CRITICAL --> REAR_LOCKED : rear util > 100% (brake force exceeds N_rear × μ)

    FRONT_LOCKED --> FRONT_CRITICAL : brake release > 3%
    FRONT_LOCKED --> THERMAL_FADE : locked duration > 0.5 s

    REAR_LOCKED --> REAR_CRITICAL : brake release > 3%
    REAR_LOCKED --> SPIN_ENTRY : yaw moment sustained > 0.3 s

    THERMAL_FADE --> ROLLING : brake release + cool-down (> 3 s off-brake)
    SPIN_ENTRY --> [*] : enters SM-03 SNAP state
```

---

### Entry Conditions — Numeric Reference

At 200 km/h, 2.5g target braking (50 kg fuel, medium compound 90% wear):

| Axle | Normal Force (N) | μ | Max Brake Force (N) | CRITICAL threshold | LOCKED threshold |
|---|---|---|---|---|---|
| Front | 6,245 | 1.70 | 10,617 | > 9,025 N (85%) | > 10,617 N (100%) |
| Rear | 4,563 | 1.70 | 7,757 | > 6,981 N (90%) | > 7,757 N (100%) |

> **Speed dependence:** these normal forces are aero-dependent. At lower brake entry speeds, downforce is lower → normal forces are lower → lockup thresholds are lower. The default 56% brake bias is tuned for 200 km/h entry; it may over-bias toward the front at slower speeds. See ST-06.

---

### Active State Physics

| State | Steering Authority | Lateral Grip | Braking Force | Deceleration Rate |
|---|---|---|---|---|
| ROLLING | Full | Full | Rising | Up to max |
| FRONT_CRITICAL | Partial (lightening) | Front: 85–100% used | Near peak | Near max |
| REAR_CRITICAL | Full | Rear: 85–100% used | Near peak | Near max |
| FRONT_LOCKED | **~0%** — car goes straight | Front: **0%** (locked) | Limited by friction | Reduced vs peak |
| REAR_LOCKED | Full but destabilized | Rear: **0%** (locked) → yaw builds | Reduced | Further reduced |
| THERMAL_FADE | ~0% | 0% (locked) | **Falling** — bite lost | Decreasing even under full pedal |
| SPIN_ENTRY | Irrelevant — yaw dominant | N/A | N/A | N/A — car rotating |

---

### Front vs Rear Lockup: Key Difference

| | Front Lockup | Rear Lockup |
|---|---|---|
| Primary effect | Understeer — car washes wide | Oversteer — rear steps out |
| Steering response | None — front tires have no lateral force | Full steering authority on front — but rear moving |
| Recovery | Brake release → front grips again → directional control returns | Brake release + counter-steer required — timing critical |
| Spin risk | Low (car goes straight) | High (if yaw builds > 0.3 s uncorrected) |
| Flat-spot risk | High — front tires scrub on asphalt | Lower — rear tires often recover before full flat-spot |
| Thermal risk | High — front discs absorb full braking energy | Moderate — rear brakes carry less energy at 56% bias |

---

### Recovery Actions by State

| From State | Driver Action | Effect | Time Window |
|---|---|---|---|
| FRONT_CRITICAL | Trail brake: reduce pedal 10–15% | Returns to ROLLING with slight understeer — good for corner entry | Immediate |
| FRONT_LOCKED | Brake release (3–5%) | Front grips → steering authority returns in ~150 ms | Any time |
| FRONT_LOCKED + THERMAL_FADE | Full release — let discs cool | Braking performance recovers in ~3 s | Must release fully |
| REAR_CRITICAL | Reduce pedal, no steering input | Returns to ROLLING | Immediate |
| REAR_LOCKED | Brake release + counter-steer | Rear grips → yaw controlled if caught within 0.3 s | < 0.3 s window |
| SPIN_ENTRY | See SM-03 recovery | SM-03 takes over | Narrow |

---

## SM-03 — Snap Oversteer

**Trigger scenario:** Mid-corner at high lateral utilization (> 90%), the inside rear tire exits its friction circle — from lift-off engine braking, power-on wheelspin, worn tires, or kerb strike. Rear end breaks away rapidly.

**Primary reference:** CHAIN-04, CHAIN-01, CHAIN-07

---

### States

| State | Yaw Rate | Rear Lateral Grip | Steering Authority | Recovery Difficulty |
|---|---|---|---|---|
| **BALANCED** | 0 – 5 °/s | > 5% headroom | Full | N/A — normal driving |
| **ROTATION** | 5 – 25 °/s | 0 – 5% headroom or mild overshoot | Full — correction viable | Moderate — skill required |
| **SNAP** | 25 – 80 °/s | Rear in deficit — negative headroom | Partial — steering lag behind yaw rate | High — very narrow window |
| **SPIN** | > 80 °/s | Rear fully lost — car rotating | Ineffective — yaw rate exceeds correction ability | Cannot recover — wait for stop |

---

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> BALANCED

    BALANCED --> ROTATION : inside rear exits friction circle\n(lift-off at > 90% lateral, EB load, or worn rear)

    ROTATION --> BALANCED : counter-steer + partial throttle within 0.3–0.5 s
    ROTATION --> SNAP : no correction / overshoot / cliff condition

    SNAP --> ROTATION : very aggressive counter-steer (rare — < 100 ms window)
    SNAP --> SPIN : yaw rate > 80 °/s uncorrected

    SPIN --> [*] : car stops or track limits reached
```

---

### Entry Conditions — Numeric Reference

**Liftoff Snap (CHAIN-04 scenario — 130 km/h, 3rd gear, 95% lateral):**

| Event | Threshold | Value |
|---|---|---|
| BALANCED → ROTATION | Inside rear friction circle breached | EB demand (802 N) > remaining longitudinal grip (846 N) — margin < 6% |
| Onset time | Throttle release to yaw rate increase | 80 – 150 ms |
| ROTATION → SNAP | No counter-steer within window | 200 – 400 ms from ROTATION entry |
| SNAP → SPIN | Yaw rate > 80 °/s | ~500 ms from ROTATION onset (uncorrected) |
| Full spin (uncorrected) | Rear swing angle | 15 – 25° over 500 ms |

**Lateral utilization thresholds for ROTATION entry:**

| Lateral Utilization | EB Level | Result |
|---|---|---|
| < 80% | Any | ROTATION does not occur — EB demand < available longitudinal grip |
| 80 – 90% | EB ≤ 2 | ROTATION marginally possible — only on kerb or tire anomaly |
| 90 – 95% | EB ≥ 2 | ROTATION likely on lift-off — inside rear at friction circle edge |
| > 95% | Any | ROTATION certain on lift-off — friction circle already consumed |
| Any | EB = 6 | ROTATION occurs at 85% lateral — EB demand overwhelms remaining circle |

---

### Active State Physics

| State | Inside Rear Behavior | Yaw Moment (Nm) | Car Arc |
|---|---|---|---|
| BALANCED | Gripping — inside rear has positive margin | < 30 | Tracking intended line |
| ROTATION | Inside rear at or just past friction circle | 30 – 180 | Rear beginning to swing out — slight wide arc |
| SNAP | Inside rear fully lost — no lateral force | 180 – 600 | Rear swinging wide rapidly — arc diverging |
| SPIN | Both rears past friction circle | Unstable — gyroscopic | Car rotating around CG |

From CHAIN-04 at snap onset: yaw moment = **~260 Nm** (differential EB force × track_rear/2).

---

### Warning Signals (Pre-SNAP)

The car provides a brief, readable warning before SNAP:

1. **Steering lightening** — rear loses resistance, wheel feels unloaded (50–80 ms before snap)
2. **Rear twitching** — subtle rear squirm as inside rear oscillates at friction circle edge
3. **Sound cue** — rear tire pitch changes from clean to slight scrabble

Recovery window from squirm detection: **~200–400 ms** — fast but trainable with practice.

---

### Recovery Actions by State

| From State | Driver Action | Effect |
|---|---|---|
| ROTATION | Immediate counter-steer to slide direction | Arrests yaw — returns to BALANCED within 200–300 ms |
| ROTATION | Re-apply partial throttle (~30%) | Loads rear tires again — increases rear lateral grip — stabilizes |
| ROTATION | **Do NOT brake** | Braking adds longitudinal load to overloaded rear → deepens snap → instant SNAP entry |
| SNAP | Aggressive counter-steer + throttle simultaneously | Possible within ~80–100 ms — requires practiced reflex |
| SNAP | TC level increase (if in-race available) | TC cannot react fast enough — SNAP is already happening |
| SPIN | No recovery | Wait for car to stop — look for TC/stability assist to catch yaw if enabled |

**Parameter adjustments to reduce ROTATION entry frequency:**

| Adjustment | Effect |
|---|---|
| Coast ramp lock 25% → 55% | EB distributes evenly — no differential yaw moment — ROTATION suppressed |
| EB dial 2 → 0 | F_EB drops 84% — inside rear demand drops below available longitudinal grip |
| Reduce cornering speed by 5–8% | Lateral utilization drops from 95% → 85–88% — substantial margin restored |

---

## SM-04 — Aquaplane

**Trigger scenario:** Car traveling above the aquaplane speed threshold on a surface with standing water. Slick tires cannot displace water fast enough — tire rides on a water film. All grip is lost.

**Primary reference:** CHAIN-08

---

### States

| State | Water Condition | Effective μ | Braking g | Steering Authority |
|---|---|---|---|---|
| **DRY** | No rain / dry surface | 1.70 | 1.70g | Full |
| **DAMP** | Light rain — wet surface, no standing water | 0.90 | 0.90g | Full |
| **ONSET** | Standing water > 8 mm depth, speed > 43 km/h (slick) | 0.05 – 0.50 | < 0.50g | Partial — degrading |
| **FULL_AQUAPLANE** | Speed well above threshold — complete water film | ~0.05 | **0.05g** | **~0% — car cannot turn** |
| **RECOVERY** | Speed dropping toward threshold — tire intermittently contacting road | 0.05 – 0.70 | Increasing | Returning — unstable |

---

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRY

    DRY --> DAMP : rain begins — surface moisture detected

    DAMP --> DRY : track dries
    DAMP --> ONSET : standing water depth > 8 mm AND speed > 43 km/h (slick)

    ONSET --> DAMP : speed drops below 43 km/h (slick) / water clears
    ONSET --> FULL_AQUAPLANE : speed > 2× threshold / water depth > 15 mm

    FULL_AQUAPLANE --> ONSET : speed drops to 50–60 km/h
    FULL_AQUAPLANE --> DAMP : track section clears (no standing water)

    ONSET --> RECOVERY : throttle off — aerodynamic drag reducing speed
    FULL_AQUAPLANE --> RECOVERY : aerodynamic drag reducing speed
    RECOVERY --> DAMP : speed < 43 km/h — tire contacts road
    RECOVERY --> ONSET : speed rises again (e.g. downhill) above threshold
```

---

### Aquaplane Speed Thresholds

```
V_aquaplane = 43 km/h   [slick tires, empirical fixed threshold]
// V_aquaplane — Aquaplane Onset Speed — km/h, speed above which slick tire rides on water film
//               Derived from the empirical formula V = 6.0 × √(P_psi) at nominal slick tire pressure.
//               Fixed constant — no live pressure dependency.
```

| Tire Type | Aquaplane Onset | ONSET→FULL Threshold |
|---|---|---|
| Slick (medium compound) | **43 km/h** | ~65 km/h |
| Intermediate | ~75 km/h | ~100 km/h |
| Full Wet | ~110 km/h | ~140 km/h |

At race pace (150–300 km/h), slick tires are 3–7× above their aquaplane threshold the entire lap on standing water. This is not a limit event — it is a tire selection failure.

---

### Active State Physics

| State | Braking Distance (from 80 km/h) | Minimum Corner Radius at 80 km/h | Tire Behavior |
|---|---|---|---|
| DAMP | 27.9 m (+88% vs dry) | ~75 m | Gripping — reduced μ only |
| ONSET | 50 – 200 m (variable) | 170 – 400 m | Partial water film — intermittent contact |
| FULL_AQUAPLANE | **~504 m (+3,300% vs dry)** | **Straight only — infinite radius** | No road contact — riding water film |
| RECOVERY | 50 – 200 m (decreasing) | Improving | Grip returning — but asymmetric — catch input |

During FULL_AQUAPLANE, the only deceleration available is aerodynamic drag:
```
a_drag at 80 km/h = F_drag / m = 363 / 689 = 0.53 m/s²  (0.05g)
// a_drag  — Drag-Only Deceleration — m/s²; only deceleration available during full aquaplane
// F_drag  — Aerodynamic Drag Force — N, 363 N at 80 km/h
// m       — Car Mass — kg

Time to decelerate from 80 → 43 km/h: Δv/a = (80−43)/3.6 / 0.53 = 10.3 / 0.53 = ~19 s
// Δv      — Speed Change — km/h to m/s via /3.6
Distance covered during this 19 s: ~280 m
```

> The car is effectively unguided for ~280 m at 80 km/h. At 150 km/h, the deceleration is greater but the vehicle is traveling further and faster — the outcome is worse.

---

### Warning Signals

1. **Steering suddenly floats** — resistance drops to near zero (ONSET entry)
2. **Brake pedal response disappears** — deceleration becomes negligible
3. **Speed does not change** despite throttle lift — no friction to transfer energy
4. **Vibration pattern changes** — tire skipping over water surface produces a different frequency from normal road contact

In ONSET the driver still has partial input authority. **This is the only window for meaningful action.**

---

### Recovery Actions by State

| From State | Driver Action | Effect |
|---|---|---|
| ONSET | Lift throttle immediately | Drag reduces speed — RECOVERY initiated |
| ONSET | Apply gentle brakes | Minimal effect (μ 0.05–0.50) — but any deceleration helps |
| FULL_AQUAPLANE | Lift throttle, gentle inputs only | Nothing changes outcome — drag does the work (~19 s to exit at 80 km/h) |
| FULL_AQUAPLANE | **Do not apply full brake or sharp steering** | Grip returns asymmetrically in RECOVERY — sudden inputs cause snap as one tire contacts before the other |
| RECOVERY | Smooth, progressive inputs | Allow grip to rebuild — any sharp input can trigger rear snap (SM-03 entry) |

**Only true prevention:** pit for wet/intermediate tires before standing water develops. The aquaplane state machine has no skill-based exit — it can only be avoided by preparation.

---

## SM-05 — Tire Wear Cliff

**Trigger scenario:** Medium compound tires degrade over a race stint. Grip falls gradually until wear reaches ~70% — then falls sharply and unpredictably. The transition from manageable degradation to undriveable behavior is sudden and gives little warning.

**Primary reference:** CHAIN-07, CHAIN-01

---

### States

| State | Wear Level | μ | Rear Max Lateral (N) | Headroom at 200 km/h | Handling Symptom |
|---|---|---|---|---|---|
| **FRESH** | 100 – 85% | 1.70 – 1.65 | 10,030 – 9,735 | 19.0 – 16.4% | Sharp, planted — nominal |
| **WORKING** | 85 – 75% | 1.65 – 1.57 | 9,735 – 9,263 | 16.4 – 12.1% | Minor understeer tendency on exits |
| **DEGRADED** | 75 – 70% | 1.57 – 1.40 | 9,263 – 8,260 | 12.1 – 1.4% | Increasing oversteer at limit — driver reducing cornering speed 5–8 km/h |
| **CLIFF_APPROACH** | 70 – 68% | ~1.40 | ~8,260 | ~1.4% | On the edge — any disturbance causes oversteer |
| **PAST_CLIFF** | 68 – 60% | 1.15 – 1.40 *(variable)* | 6,785 – 8,260 *(variable)* | −11.6% average deficit | Snap oversteer — unpredictable lap-to-lap |
| **UNDRIVEABLE** | < 60% | 1.00 – 1.30 *(variable)* | 5,900 – 7,667 *(variable)* | −20% average deficit | Cannot maintain race pace — mandatory pit |

*μ in PAST_CLIFF and UNDRIVEABLE is not constant — it varies unpredictably between corners. This inconsistency is the primary danger.

---

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> FRESH : new tires fitted

    FRESH --> WORKING : rear wear drops below 85%
    WORKING --> DEGRADED : rear wear drops below 75%
    DEGRADED --> CLIFF_APPROACH : rear wear drops below 70%
    CLIFF_APPROACH --> PAST_CLIFF : rear wear drops below 68%
    PAST_CLIFF --> UNDRIVEABLE : rear wear drops below 60%

    PAST_CLIFF --> CLIFF_APPROACH : cool-down lap (temp reduction briefly raises μ toward upper range)

    FRESH --> [*] : pit stop — tire replaced
    WORKING --> [*] : pit stop — tire replaced
    DEGRADED --> [*] : pit stop — tire replaced
    CLIFF_APPROACH --> [*] : pit stop — tire replaced (optimal window)
    PAST_CLIFF --> [*] : pit stop — urgent
    UNDRIVEABLE --> [*] : pit stop — mandatory
```

---

### Wear Rate and Cliff Timing

Medium compound, race pace on rear tires (1.3× wear rate vs front):

| Lap | Front Wear | Rear Wear | State |
|---|---|---|---|
| 0 | 100% | 100% | FRESH |
| 10 | 96% | 94% | WORKING |
| 20 | 93% | 87% | WORKING |
| 24 | 90% | 82% | WORKING |
| 26 | 89% | 78% | DEGRADED |
| 28 | 88% | **69%** | **CLIFF_APPROACH** |
| 30 | 87% | **65%** | **PAST_CLIFF** |
| 33 | 86% | **58%** | **UNDRIVEABLE** |

> At lap 28, fronts are still at 88% (WORKING). The driver's front-end feel masks the rear deterioration. This asymmetric wear is the primary reason tire cliff events are not felt until they arrive.

**Compound cliff timing comparison:**

| Compound | Rear Wear Rate | Cliff Lap (race pace) | Optimal Pit Window |
|---|---|---|---|
| Soft | 1.6× (vs medium) | **~18–22** | Before lap 17 |
| Medium | 1.3× (vs front) | **~28–32** | Before lap 27 |
| Hard | 0.9× (vs medium) | **~44–50** | Before lap 43 |

---

### Active State Physics — Key Failure Cascade (PAST_CLIFF)

When rears enter PAST_CLIFF at < 68% wear:

```
1. Corner exit (2nd gear, 80 km/h):
   Max traction: 4,216 × 1.22 = 5,143 N  (vs 7,167 N fresh)
   // μ = 1.22 — Sliding Friction Coefficient — dimensionless, worn tire below cliff threshold
   Wheel force: 7,806 N (same — gear ratio unchanged)
   Excess: 2,663 N (52% over limit) → massive wheelspin
   TC fires constantly — crackle continuous
   // TC — Traction Control — electronic aid managing wheelspin via ignition cuts

2. Corner entry braking:
   Rear lockup threshold drops
   Risk of REAR_LOCKED (SM-02) at moderate brake pressure

3. High-speed sweeper (250 km/h, R=250m):
   Required lateral: 8,143 N
   Rear max lateral (μ=1.22): 5,900 × 1.22 = 7,198 N
   // μ = 1.22  — Worn Rear Tire Friction Coefficient — dimensionless, at cliff condition
   // R = 250 m — Corner Radius — m
   Deficit: 945 N → snap oversteer (SM-03 ROTATION entry every corner)
```

---

### Warning Signals by State

| State | Driver Warning |
|---|---|
| WORKING | Slight understeer — car goes wider on exits than expected |
| DEGRADED | Increased front lock tendency (rear cannot support as much bias) — corner entry oversteer |
| CLIFF_APPROACH | Rear feels nervous — car on edge every corner — TC firing earlier and louder |
| PAST_CLIFF | Snap oversteer without warning on corner that felt safe last lap — TC continuous crackle |
| UNDRIVEABLE | Spin or near-spin multiple times per lap — car undriveable at race pace |

---

### Recovery / Mitigation Actions

| State | In-Race Action | Strategy Action |
|---|---|---|
| DEGRADED | Reduce entry speed by 5–8 km/h on fast corners | Pit planning — assess laps remaining vs cliff timing |
| CLIFF_APPROACH | Reduce entry speed further — increase TC to level 9 | **Pit this lap or next** — optimal window |
| PAST_CLIFF | Reduce cornering speed by 10–15 km/h — TC to level 9–12 — extend EB to 1 | Pit immediately |
| UNDRIVEABLE | Reduce to 70–75% pace — focus on survival laps | Pit was overdue |

**The cliff is not recoverable by driver technique alone.** Tire temperature reduction (cool-down lap at 70% pace) can temporarily raise μ from the lower end (~1.15) toward the upper range (~1.35) within PAST_CLIFF — buying 1–2 additional manageable laps. This is the only in-race reprieve before pitting.

---

## Cross-Machine Interactions

Several state machines feed into others. Key interaction paths:

| Source Machine | Trigger | Target Machine | Entry Point |
|---|---|---|---|
| SM-01 DEEP_SPIN | Steering input during wheelspin | SM-03 | ROTATION |
| SM-02 REAR_LOCKED | Rear locked > 0.3 s, yaw builds | SM-03 | SNAP |
| SM-05 PAST_CLIFF | μ drops → traction deficit | SM-01 | DEEP_SPIN (TC can't manage) |
| SM-05 PAST_CLIFF | μ drops → braking deficit | SM-02 | REAR_CRITICAL → REAR_LOCKED |
| SM-05 PAST_CLIFF | μ drops → corner deficit | SM-03 | ROTATION (every corner) |
| SM-04 RECOVERY | Asymmetric grip return | SM-03 | ROTATION (input catch) |

> The most dangerous compound event: **PAST_CLIFF + SM-03** — worn tires causing snap oversteer at every corner exit, while TC fires constantly. The car is effectively in two simultaneous state machines with no recovery path except a pit stop.
