# 03A — Car Dynamics & Balance Simulation

> Design intent: [03-car-dynamics-balance.md](../design/03-car-dynamics-balance.md)
> Parameter values: [03-car-dynamics-balance.md](../specs/03-car-dynamics-balance.md)
> Implementation: [03-car-dynamics-balance-technical.md](../technical/docs/03-car-dynamics-balance-technical.md)

Numeric validation of weight transfer, lateral load distribution, ARB balance sensitivity, active suspension rejection, and snap oversteer detection thresholds. All values derived from Specs using formulas defined in the Technical Doc. No new formulas introduced here.

---

## Fixed Parameters

| Parameter | Value | Source |
|---|---|---|
| Car mass (full fuel) | 689 kg | Specs §2 |
| h_CG — Center of Gravity Height | 0.280 m | Specs §1 |
| L — Wheelbase | 3.150 m | Specs §1 |
| tw_front — Track Width Front | 1.650 m | Specs §1 |
| tw_rear — Track Width Rear | 1.550 m | Specs §1 |
| tw_avg — Average Track Width | 1.600 m | Derived: (1.650 + 1.550) / 2 |
| WT_COEFF_LONG — Longitudinal Weight Transfer Coefficient | 0.0889 | Specs §2: h_CG / L |
| WT_GRAD_LONG — Longitudinal Weight Transfer Gradient | 601.5 N/g | Specs §2: m × g × h_CG / L |
| N_front_static — Front Corner Static Load | 1,447 N | Specs §2: 689 × 9.81 × 0.428 / 2 |
| N_rear_static — Rear Corner Static Load | 1,934 N | Specs §2: 689 × 9.81 × 0.572 / 2 |
| k_front — Front Spring Rate | 110 N/mm | Specs §3 (roll stiffness note) |
| k_rear — Rear Spring Rate | 120 N/mm | Specs §3 (roll stiffness note) |
| ARB_FRONT default (dial 6) | 45 N/mm | Specs §3.1 |
| ARB_REAR default (dial 6) | 40 N/mm | Specs §3.2 |
| φ_front — Default Front Roll Stiffness Fraction | 0.492 | Specs §3: 155 / 315 |
| φ_rear — Default Rear Roll Stiffness Fraction | 0.508 | Specs §3: 160 / 315 |
| PITCH_GRADIENT — Passive Pitch Gradient | 15.0 mm/g | Specs §5 |
| ROLL_GRADIENT — Passive Roll Gradient | 14.0 mm/g | Specs §5 |
| ACTUATOR_TRAVEL_LIMIT — Max Active Suspension Stroke | 80 mm | Specs §5 |
| SNAP_OS_THRESHOLD — Snap Oversteer Angle Trigger | 10.0° | Specs §6.1 |
| SNAP_RATE_THRESHOLD — Snap Oversteer Rate Trigger | 35.0°/s | Specs §6.1 |
| SNAP_RECOVERY_WINDOW — Arcade / Intermediate / Simulation | 0.60 / 0.45 / 0.35 s | Specs §6.2 |
| COUNTERSTEER_MIN — Minimum Counter-Steer Input | 0.15 | Specs §6.3 |
| SNAP_RECOVERY_ANGLE_THRESHOLD — SNAPPING→RECOVERING angle | 18.0° | Specs §6.3 |
| SNAP_STABLE_ANGLE_THRESHOLD — RECOVERING→STABLE angle | 4.0° | Specs §6.3 |
| UNDERSTEER_FULL_SCALE_DEG — Understeer Magnitude 1.0 Angle | 12.0° | Specs §7 |
| OVERSTEER_FULL_SCALE_DEG — Oversteer Magnitude 1.0 Angle | 15.0° | Specs §7 |

**Active suspension rejection ratios (Specs §4):**

| Mode | R_pitch — Pitch Rejection | R_roll — Roll Rejection |
|---|---|---|
| PERFORMANCE | 0.90 | 0.95 |
| SPORT | 0.75 | 0.82 |
| COMFORT | 0.60 | 0.68 |
| OFF (passive) | 0.00 | 0.00 |

**Aerodynamic downforce at speed (from Sim CLAUDE.md formula registry):**

| Speed | F_aero_front per corner (N) | F_aero_rear per corner (N) |
|---|---|---|
| 0 km/h | 0 | 0 |
| 100 km/h (27.8 m/s) | 231 | 275 |
| 200 km/h (55.6 m/s) | 924 | 1,099 |
| 300 km/h (83.3 m/s) | 2,080 | 2,473 |

> Derived: `F_aero_front per corner = 0.599 × v_ms² / 2`, `F_aero_rear per corner = 0.712 × v_ms² / 2`

---

## Core Formulas

All formulas defined in [03-car-dynamics-balance-technical.md](../technical/docs/03-car-dynamics-balance-technical.md). Listed here for reference only.

### Phase 1 — Longitudinal Weight Transfer

```
ΔFz_long = 601.5 × a_g   (N)
// ΔFz_long — Longitudinal Weight Transfer — N
// a_g      — Braking/acceleration in g-units — positive under braking, negative under acceleration
// 601.5    — WT_GRAD_LONG — N/g, m × 9.81 × h_CG / L
```

### Phase 2 — Lateral Weight Transfer (default ARB/spring)

```
ΔFz_lat_total = 1,183 × a_lat_g   (N/g, at default setup)
// ΔFz_lat_total — Total Lateral Weight Transfer — N, using tw_avg = 1.600 m
// 1,183         — m × 9.81 × h_CG / tw_avg = 689 × 9.81 × 0.280 / 1.600

ΔFz_lat_front = ΔFz_lat_total × φ_front = ΔFz_lat_total × 0.492
ΔFz_lat_rear  = ΔFz_lat_total × φ_rear  = ΔFz_lat_total × 0.508
// φ_front — Front Roll Stiffness Fraction — 0.492 at default (dial 6/6, springs 110/120 N/mm)
// φ_rear  — Rear Roll Stiffness Fraction — 0.508 at default
```

### Phase 3 — Per-Corner Load Assembly

```
// Right cornering (a_lat > 0): right = outside, left = inside
load_FL = N_front_static + F_aero_front_corner + ΔFz_long − ΔFz_lat_front   // front left (inside)
load_FR = N_front_static + F_aero_front_corner + ΔFz_long + ΔFz_lat_front   // front right (outside)
load_RL = N_rear_static  + F_aero_rear_corner  − ΔFz_long − ΔFz_lat_rear    // rear left (inside)
load_RR = N_rear_static  + F_aero_rear_corner  − ΔFz_long + ΔFz_lat_rear    // rear right (outside)
// All loads clamped to ≥ 0 N
```

### Phase 6 — Pitch / Roll Rejection

```
active_pitch = PITCH_GRADIENT × a_g × (1 − R_pitch)   (mm)
// active_pitch — Suspension-modulated nose dive — mm, after active rejection
// 15.0 mm/g × (1 − R_pitch) per mode

active_roll  = ROLL_GRADIENT × a_lat_g × (1 − R_roll)   (mm)
// active_roll  — Suspension-modulated body roll — mm, after active rejection
// 14.0 mm/g × (1 − R_roll) per mode
```

### Phase 7 — Feedback Magnitude

```
understeer_magnitude = clamp(abs(oversteer_angle) / 12.0, 0.0, 1.0)   // when oversteer_angle < 0
oversteer_magnitude  = clamp(abs(oversteer_angle) / 15.0, 0.0, 1.0)   // when oversteer_angle > 0
// snap override: oversteer_magnitude = 1.0 when snap_state == SNAPPING
```

---

## Simulation A — Longitudinal Weight Transfer under Braking

**Conditions:** Full fuel load (689 kg), no lateral acceleration, no aerodynamic load (low-speed baseline).
**Formula:** `ΔFz_long = 601.5 × a_g` (Technical §Phase 1)

| Braking (g) | ΔFz_long (N) | Front corner (N) | Rear corner (N) | Rear % of static | Driver behavior |
|---|---|---|---|---|---|
| 0.5 | 301 | 1,748 | 1,633 | 84% | Trail braking entry — rear still well loaded; balanced brake bias acceptable |
| 1.0 | 602 | 2,049 | 1,332 | 69% | Moderate — rear loses 31%; brake bias above 55% rear risks rear lockup |
| 2.0 | 1,203 | 2,650 | 731 | 38% | Hard — rear loses 62% of static; high front bias required for stable stop |
| 3.0 | 1,805 | 3,252 | 129 | 7% | Maximum (no aero) — rear near liftoff; any rear bias causes immediate lockup |
| 3.2 | 1,927 | 3,374 | 7 | ~0% | Rear lift threshold without aerodynamic load |

> **Phase 1 clamp:** `ΔFz_long = clamp(ΔFz_long, −N_rear_static, N_front_static)` limits to [−1,934, 1,447] N before Phase 3. Phase 3 `max(load, 0)` catches any remaining negatives.

### A.1 — Aero Effect on Rear Lift Threshold

At speed, downforce raises corner loads and raises the g-level required to unload the rear.

| Speed | Rear corner (static + aero) | ΔFz_long required to lift rear | g to lift rear |
|---|---|---|---|
| 0 km/h (no aero) | 1,934 N | 1,934 N | 3.2g |
| 100 km/h | 2,209 N | 2,209 N | 3.7g |
| 200 km/h | 3,033 N | 3,033 N | 5.0g |
| 300 km/h | 4,407 N | 4,407 N | 7.3g |

> At 300 km/h the rear cannot lift in any realistically achievable braking scenario — aerodynamic load makes the rear highly stable. Rear liftoff is only a risk at low-speed, high-force corner entry (e.g., tight chicane with aggressive late braking).

---

## Simulation B — Lateral Weight Transfer + Per-Corner Load Assembly

**Conditions:** Full fuel load, pure cornering (no braking), no aerodynamic load, right turn (outside = right).
**Formula:** `ΔFz_lat_total = 1,183 × a_lat_g`; split by φ_front = 0.492 / φ_rear = 0.508 (Technical §Phase 2–3)

| Lateral (g) | ΔFz_lat_front (N) | ΔFz_lat_rear (N) | Inside front (N) | Outside front (N) | Inside rear (N) | Outside rear (N) | Handling note |
|---|---|---|---|---|---|---|---|
| 0.5 | 291 | 300 | 1,156 | 1,738 | 1,634 | 2,234 | Gentle cornering — all four tires loaded |
| 1.0 | 582 | 601 | 865 | 2,029 | 1,333 | 2,535 | Moderate — inside front clearly lighter |
| 1.5 | 873 | 901 | 574 | 2,320 | 1,033 | 2,835 | Spirited — inside front at 40% of static |
| 2.0 | 1,164 | 1,202 | 283 | 2,611 | 732 | 3,136 | Hard — inside front near minimum, outside rear fully loaded |
| 2.5 | 1,455 | 1,502 | 0 (clamped) | 2,902 | 432 | 3,436 | Inside front lifts at 2.49g |
| 3.0 | 1,746 | 1,803 | 0 | 3,193 | 131 | 3,737 | Inside rear approaching liftoff |
| 3.2 | 1,865 | 1,926 | 0 | 3,312 | 8 | 3,856 | Inside rear lift threshold (~3.22g) |

**Inside front lift:** at `1,447 / 582 = 2.49g` — car driving on three tires in extreme cornering.
**Inside rear lift:** at `1,934 / 601 = 3.22g` — physically unreachable in normal racing; occurs only over massive kerbs or combined lateral + bump.

---

## Simulation C — ARB Balance Sensitivity

**Conditions:** Full fuel load, 2g lateral cornering, no aerodynamic load, springs fixed at k_front = 110 / k_rear = 120 N/mm.
**Formula:** `roll_stiff_* = k_* + arb_*`; `φ = roll_stiff_front / (roll_stiff_front + roll_stiff_rear)` (Technical §Phase 2)

`ΔFz_lat_total = 1,183 × 2.0 = 2,366 N` at 2g.

| Front dial | Rear dial | ARB_F (N/mm) | ARB_R (N/mm) | Roll_F total | Roll_R total | φ_front | φ_rear | Inside front (N) | Inside rear (N) | Balance tendency |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 8 | 7 | 118 | 127 | 0.482 | 0.518 | 307 | 706 | Slight understeer — rear carries more lateral load |
| 6 | 6 | 45 | 40 | 155 | 160 | 0.492 | 0.508 | 283 | 732 | **Default** — nearly balanced front/rear transfer |
| 12 | 12 | 103 | 92 | 213 | 212 | 0.501 | 0.499 | 261 | 754 | Hard/hard — near-equal split, slightly more front load |
| 12 | 6 | 103 | 40 | 213 | 160 | 0.571 | 0.429 | 96 | 919 | Front-heavy — front inside near lift, rear stable: understeer |
| 6 | 12 | 45 | 92 | 155 | 212 | 0.422 | 0.578 | 449 | 566 | Rear-heavy — rear inside unloads more: oversteer tendency |
| 12 | 1 | 103 | 7 | 213 | 127 | 0.626 | 0.374 | 0 (lift) | 1,049 | Max front — inside front lifts below 2g; pronounced understeer |
| 1 | 12 | 8 | 92 | 118 | 212 | 0.358 | 0.642 | 600 | 415 | Max rear — rear inside heavily unloaded; snap oversteer risk |

**Inside front lift at dial 12/1:** `1,447 / (2,366 × 0.626) = 0.977g` — inside front lifts under just 1g lateral. Extreme understeer.
**Rear minimum at dial 1/12:** `1,934 − (2,366 × 0.642) = 415 N` at 2g — 21% of static. Combined with trail braking, rear lock becomes likely.

> ARB dial changes have a larger effect on balance than spring rates because the spring values (110/120 N/mm) are close at baseline — the ARB range (8–103 N/mm front, 7–92 N/mm rear) provides the primary balance adjustment.

---

## Simulation D — Active Suspension Pitch and Roll Rejection

**Conditions:** Full fuel load, MEDIUM wing configuration (aero neutral). Pitch at various braking g-loads; roll at various cornering g-loads.
**Formula:** `active_pitch = 15.0 × a_g × (1 − R_pitch)` mm; `active_roll = 14.0 × a_lat_g × (1 − R_roll)` mm (Technical §Phase 6)

### D.1 — Nose Dive under Braking (Pitch)

Passive pitch gradient: 15.0 mm/g. Saturation: 80 mm = 5.33g passive.

| Braking (g) | Passive dive (mm) | PERFORMANCE (mm) | SPORT (mm) | COMFORT (mm) | OFF passive (mm) | Driver cue |
|---|---|---|---|---|---|---|
| 0.5 | 7.5 | 0.75 | 1.88 | 3.00 | 7.5 | Light braking — OFF shows notable dive |
| 1.0 | 15.0 | 1.50 | 3.75 | 6.00 | 15.0 | Moderate — PERFORMANCE nearly flat; SPORT subtle |
| 2.0 | 30.0 | 3.00 | 7.50 | 12.0 | 30.0 | Hard — OFF shows large dive; COMFORT still modest |
| 3.0 | 45.0 | 4.50 | 11.25 | 18.0 | 45.0 | Maximum — PERFORMANCE imperceptible; OFF dramatic |
| 4.0 | 60.0 | 6.00 | 15.0 | 24.0 | 60.0 | Extreme — approaching actuator limit in OFF |
| 5.3 | 80.0 | 8.00 | 20.0 | 32.0 | 80.0 ★ | OFF saturates — passive behavior resumes |

> ★ Actuator saturation (OFF = passive): at 5.33g, the passive spring/damper system fully compresses. In PERFORMANCE/SPORT/COMFORT modes, the actuator only needs to counteract a fraction of the passive force — saturation does not occur in normal driving.

**Saturation g-threshold by mode:** PERFORMANCE 53.3g, SPORT 21.3g, COMFORT 13.3g — all unreachable in gameplay. Only OFF mode (= passive) saturates at racing speeds.

### D.2 — Body Roll in Cornering

Passive roll gradient: 14.0 mm/g. Saturation: 80 mm = 5.71g passive (unreachable).

| Lateral (g) | Passive roll (mm) | PERFORMANCE (mm) | SPORT (mm) | COMFORT (mm) | OFF passive (mm) | Driver cue |
|---|---|---|---|---|---|---|
| 0.5 | 7.0 | 0.35 | 1.26 | 2.24 | 7.0 | Corner entry — PERFORMANCE nearly imperceptible |
| 1.0 | 14.0 | 0.70 | 2.52 | 4.48 | 14.0 | Moderate — SPORT gives readable roll feedback |
| 1.5 | 21.0 | 1.05 | 3.78 | 6.72 | 21.0 | Fast corner — COMFORT gives noticeable lean |
| 2.0 | 28.0 | 1.40 | 5.04 | 8.96 | 28.0 | Hard cornering — OFF clearly visible roll |
| 2.5 | 35.0 | 1.75 | 6.30 | 11.2 | 35.0 | High-speed — passive car rolls visibly into corners |
| 3.0 | 42.0 | 2.10 | 7.56 | 13.4 | 42.0 | Extreme — PERFORMANCE still nearly flat |
| 3.5 | 49.0 | 2.45 | 8.82 | 15.7 | 49.0 | Peak racing load — contrast between modes is dramatic |

**Mode contrast at 3g lateral:** PERFORMANCE shows 2.1 mm; OFF shows 42.0 mm — a 20× difference. The "planted" feel of the active car (as described in the design doc §5) is numerically confirmed: the driver in PERFORMANCE mode perceives almost no body motion even under extreme cornering.

---

## Simulation E — Snap Oversteer State Machine Trace

**Conditions:** Mid-corner liftoff scenario (see CHAIN-04). Intermediate game mode (`SNAP_RECOVERY_WINDOW = 0.45 s`). Physics tick: 60 Hz (Δt = 0.0167 s).
**Formula:** Three-state machine — STABLE / SNAPPING / RECOVERING (Technical §Phase 5)

### E.1 — Snap Trigger Scenario

| Time (s) | Event | oversteer_angle (°) | oversteer_rate (°/s) | snap_timer (s) | State | Notes |
|---|---|---|---|---|---|---|
| 0.000 | Balanced cornering | 4.0 | 8 | — | STABLE | Below both thresholds — normal oversteer |
| 0.100 | Rear begins sliding | 7.0 | 20 | — | STABLE | Rate below 35°/s — gradual, not snap |
| 0.150 | Liftoff — both triggers met | 10.5 | 40 | 0.000 | **SNAPPING** | AND gate: angle > 10° AND rate > 35°/s |
| 0.200 | Window open — no input | 13.0 | — | 0.050 | SNAPPING | snap_timer running; no counter-steer yet |
| 0.300 | Driver counter-steers | 14.0 | — | 0.150 | **RECOVERING** | steering_input = 0.25 > COUNTERSTEER_MIN 0.15; angle < 18° ✓ |
| 0.400 | Recovery in progress | 8.0 | — | — | RECOVERING | Yaw rate reducing |
| 0.500 | Rear returned to neutral | 3.5 | — | — | **STABLE** | angle < 4° (SNAP_STABLE_ANGLE_THRESHOLD) — snap_timer reset |

> **AND gate requirement:** both `oversteer_angle > 10°` AND `oversteer_rate > 35°/s` must be true simultaneously. At t=0.100, angle is 7° (below threshold) — state stays STABLE. At t=0.150, both conditions fire together — snap triggers immediately that tick.

### E.2 — Recovery Window by Game Mode

The SNAPPING state begins at t = 0.150 s. Driver must apply counter-steer before the window closes.

| Mode | SNAP_RECOVERY_WINDOW (s) | Window closes at (s) | Driver counter-steer at (s) | Margin (s) | Outcome |
|---|---|---|---|---|---|
| Arcade | 0.60 | 0.750 | 0.300 | +0.450 | RECOVERING — generous window |
| Intermediate | 0.45 | 0.600 | 0.300 | +0.300 | RECOVERING — moderate challenge |
| Simulation | 0.35 | 0.500 | 0.300 | +0.200 | RECOVERING — tight; late reactions fail |

> If counter-steer is not applied before the window closes, `snap_state` remains SNAPPING. The car yaw rate continues accelerating — spin is inevitable. Stability Assist (if enabled) injects a counter-steer impulse at the boundary, effectively extending the window by its intervention latency.

### E.3 — Failed Recovery (Simulation mode, late input)

| Time (s) | Event | State | Notes |
|---|---|---|---|
| 0.150 | Snap trigger | SNAPPING | Window: 0.35 s |
| 0.400 | No counter-steer yet (distracted) | SNAPPING | snap_timer = 0.250 s |
| 0.500 | Window closes (0.350 s elapsed) — no recovery input | SNAPPING | State remains SNAPPING — spin escalating |
| 0.500+ | Yaw rate accelerating | SNAPPING | Car spinning — irrecoverable without stability assist |

> **Simulation mode design intent:** 0.35 s is approximately the human reaction time floor for an unexpected event. A driver who saw the snap coming (reading rear squirm) can react within the window; a driver caught off-guard cannot. This is the primary skill differentiator of Simulation mode.

---

## Simulation F — Feedback Magnitude Mapping

**Conditions:** Oversteer angle computed from Phase 4 (rear slip − front slip). Output consumed by `FeedbackState`.
**Formula:** `magnitude = clamp(abs(angle) / FULL_SCALE_DEG, 0.0, 1.0)` (Technical §Phase 7)

### F.1 — Oversteer Magnitude (OVERSTEER_FULL_SCALE_DEG = 15°)

| Oversteer angle (°) | oversteer_magnitude | Steering feel | Audio | Haptic |
|---|---|---|---|---|
| 0 | 0.00 | Neutral weight | No rear squeal | No rotation pulse |
| 3 | 0.20 | Slight loading | Faint squeal onset | Subtle rotation signal |
| 6 | 0.40 | Clearly loaded | Audible rear squeal | Moderate rotation haptic |
| 9 | 0.60 | Heavy — rotation felt | Strong squeal | Strong rotation haptic |
| 12 | 0.80 | Very heavy — car rotating | Loud squeal | Maximum organic haptic |
| 15 | 1.00 | Peak — maximum load | Tire scream | Maximum rotation pulse |
| SNAPPING | **1.00 (clamped)** | Alarm — held at max | Alarm audio hit | Maximum regardless of angle |

### F.2 — Understeer Magnitude (UNDERSTEER_FULL_SCALE_DEG = 12°)

| Understeer angle (°) | understeer_magnitude | Steering feel | Audio | Haptic |
|---|---|---|---|---|
| 0 | 0.00 | Normal turn weight | No front scrub | No understeer signal |
| 3 | 0.25 | Slight lightening | Faint scrub | Subtle buzz |
| 6 | 0.50 | Noticeably light | Clear scrub sound | Moderate buzz |
| 9 | 0.75 | Disconnected — car pushing | Loud scrub | Strong buzz on wheel |
| 12 | 1.00 | Maximum — steering feels empty | Loud sustained scrub | Maximum buzz |

> **Design intent (from Design Doc §2):** Understeer should feel like the car is being *carried wide* — a readable, recoverable sensation, not sudden. The 0→1.0 scale over 12° provides a gradual ramp that allows the driver to feel understeer building before it reaches maximum.

---

## Vehicle Balance Summary

| Scenario | Oversteer angle (°) | Understeer_mag | Oversteer_mag | Snap state | Primary driver challenge |
|---|---|---|---|---|---|
| Balanced mid-corner | 0–3 | 0.00 | 0.00–0.20 | STABLE | None — neutral feel |
| Mild oversteer exit | 4–6 | 0.00 | 0.27–0.40 | STABLE | Manage throttle — rewarding |
| Corner entry understeer | −6 to −9 | 0.50–0.75 | 0.00 | STABLE | Reduce speed or wait for apex |
| Heavy throttle rotation | 8–10 | 0.00 | 0.53–0.67 | STABLE | Counter-steer — skill window open |
| Snap oversteer onset | >10 + rate >35°/s | 0.00 | 1.00 (clamped) | SNAPPING | React within RECOVERY_WINDOW |
| Recovery in progress | 14–18 | 0.00 | 1.00 (clamped) | RECOVERING | Maintain counter-steer — do not over-correct |
| Returned to stable | <4 | 0.00 | 0.00–0.27 | STABLE | Resume cornering |
