# 02H — Aerodynamics Simulation

> Design intent: [02-aerodynamics.md](../design/02-aerodynamics.md)
> Parameter values: [02-aerodynamics.md](../specs/02-aerodynamics.md)
> Implementation: [02-aerodynamics-technical.md](../technical/docs/02-aerodynamics-technical.md)

---

## Fixed Parameters

| Parameter | Value | Source |
|---|---|---|
| Car mass (50 kg fuel) | 689 kg | Parameter Registry |
| Static weight | 6,759 N | Derived: 689 × 9.81 |
| Front static load (axle) | 2,893 N | Derived: 6,759 × 0.428 |
| Rear static load (axle) | 3,866 N | Derived: 6,759 × 0.572 |
| Rear static load (per tire) | 1,933 N | 3,866 / 2 |
| Air density (ρ) | 1.225 kg/m³ | Specs §1 |
| k_drag — Drag constant (MEDIUM) | 0.735 N·s²/m² | Specs §2 |
| k_front — Front downforce constant (MEDIUM) | 0.599 N·s²/m² | Specs §3 |
| k_rear — Rear downforce constant (MEDIUM) | 0.712 N·s²/m² | Specs §3 |
| k_total — Total downforce constant (MEDIUM) | 1.311 N·s²/m² | Specs §3 |
| Optimal ride height window | 0.040–0.060 m | Specs §7 |
| Medium compound base grip (μ_ref) | 0.92 | Tire specs §2 |
| Rear reference load (F_z_ref) | 1,933 N | Tire specs §5 |
| Load sensitivity exponent | 0.15 | Tire specs §5 |

All simulations use the MEDIUM wing configuration and GE_coeff = 1.00 (optimal ride height) unless otherwise stated.

---

## Core Formulas

All formulas from the sim CLAUDE.md formula registry. No new formulas introduced here.

```
// Aerodynamic drag:
F_drag = k_drag × v_ms²
// F_drag  — Aerodynamic Drag Force — N, opposes forward motion
// k_drag  — Drag Force Constant — N·s²/m², from Specs §5 (MEDIUM = 0.735)
// v_ms    — Vehicle Speed — m/s (convert from km/h: v_ms = v_kmh / 3.6)
// v_ms²   — Speed Squared — m²/s²

// Front and rear downforce:
F_aero_front = k_front × v_ms² × GE_coeff
F_aero_rear  = k_rear  × v_ms² × GE_coeff
// GE_coeff — Ground Effect Coefficient — dimensionless, from Specs §6 ride height lookup

// Total downforce:
F_aero_total = k_total × v_ms² × GE_coeff  // k_total = k_front + k_rear

// Total normal load (for grip calculation):
N_total = 6,759 + F_aero_total             // N_total — Total Tire Normal Load — N

// Rear axle total load:
N_rear = 3,866 + F_aero_rear               // N_rear — Rear Axle Total Normal Load — N

// Rear tire load (per tire):
N_rear_tire = N_rear / 2

// Rear tire grip force (load sensitivity, medium compound):
grip_force = 0.92 × 1,933^0.15 × N_rear_tire^0.85
           = 2.862 × N_rear_tire^0.85
// grip_force — Achievable Lateral or Longitudinal Force per Rear Tire — N
```

---

## Simulation A — Downforce and Drag vs Speed

**Conditions:** MEDIUM wing configuration, GE_coeff = 1.00, optimal ride height, straight line.
**Formula:** `F_drag = 0.735 × v_ms²`, `F_aero_front = 0.599 × v_ms²`, `F_aero_rear = 0.712 × v_ms²`

| Speed (km/h) | v_ms (m/s) | v_ms² | F_drag (N) | F_front (N) | F_rear (N) | F_total (N) | Drag / Weight | Downforce / Weight |
|---|---|---|---|---|---|---|---|---|
|   0 |  0.00 |     0.0 |     0 |     0 |     0 |     0 |   0.0% |    0.0% |
|  50 | 13.89 |   192.9 |   142 |   115 |   137 |   252 |   2.1% |    3.7% |
| 100 | 27.78 |   771.7 |   567 |   462 |   549 | 1,011 |   8.4% |   15.0% |
| 150 | 41.67 | 1,736.4 | 1,276 | 1,040 | 1,236 | 2,276 |  18.9% |   33.7% |
| 200 | 55.56 | 3,086.9 | 2,269 | 1,849 | 2,198 | 4,047 |  33.6% |   59.9% |
| 250 | 69.44 | 4,821.9 | 3,544 | 2,888 | 3,433 | 6,321 |  52.4% |   93.5% |
| 300 | 83.33 | 6,943.9 | 5,104 | 4,159 | 4,944 | 9,103 |  75.5% |  134.7% |

> Drag / Weight = F_drag / 6,759. Downforce / Weight = F_total / 6,759. Car weight = 6,759 N.

**Crossover — downforce equals car weight:** F_total = 6,759 N when v_ms² = 6,759 / 1.311 = 5,155 → v_ms = 71.8 m/s = **~258 km/h**. Above this speed, the car is pressed to the track by more than its own weight in aerodynamic load. Tires are operating well above their static design load.

**Drag vs rolling resistance:** F_drag exceeds rolling resistance (121.6 N) above v_ms² = 121.6 / 0.735 = 165.4 → v_ms = 12.9 m/s = **~46 km/h**. Below 46 km/h, rolling resistance is the dominant resistance force. Above it, drag grows quadratically and quickly dominates.

**Top-speed resistance at 300 km/h:** F_drag (5,104 N) + F_rr (121.6 N) = 5,226 N total resistance. This equals the wheel drive force available in 6th gear at rev limit — the equilibrium condition for top speed.

**Speed-squared growth:** Each doubling of speed quadruples both drag and downforce. From 150 → 300 km/h (2× speed), downforce rises from 2,276 → 9,103 N (4.0× increase). This is why high-speed circuits require fundamentally different setups, not just minor wing trim.

---

## Simulation B — Net Normal Load Per Axle at Speed

**Conditions:** MEDIUM wing, GE_coeff = 1.00. Medium compound, fresh.
**Formulas:** `N_rear = 3,866 + F_aero_rear`, `grip_force = 2.862 × N_rear_tire^0.85`

| Speed (km/h) | F_front aero (N) | F_rear aero (N) | N_front axle (N) | N_rear axle (N) | N_rear tire (N) | Rear grip force (N) | μ_adj | Rear load vs static |
|---|---|---|---|---|---|---|---|---|
|   0 |     0 |     0 | 2,893 | 3,866 | 1,933 | 1,778 | 0.920 | 1.00× |
| 100 |   462 |   549 | 3,355 | 4,415 | 2,208 | 1,996 | 0.904 | 1.14× |
| 150 | 1,040 | 1,236 | 3,933 | 5,102 | 2,551 | 2,251 | 0.883 | 1.32× |
| 200 | 1,849 | 2,198 | 4,742 | 6,064 | 3,032 | 2,596 | 0.857 | 1.57× |
| 250 | 2,888 | 3,433 | 5,781 | 7,299 | 3,650 | 3,053 | 0.836 | 1.89× |
| 300 | 4,159 | 4,944 | 7,052 | 8,810 | 4,405 | 3,583 | 0.814 | 2.28× |

> μ_adj — Load-Adjusted Grip Coefficient — dimensionless: grip_force / N_rear_tire

**Diminishing-returns effect:** From 0 → 300 km/h, rear tire load rises 2.28× (1,933 → 4,405 N) but grip force rises only 2.02× (1,778 → 3,583 N). The gap is the load sensitivity penalty — each extra 100 N of aero load buys progressively less grip. μ_adj falls from 0.920 at static to 0.814 at 300 km/h.

**Practical consequence:** The car is not 2.28× harder to spin at top speed — load sensitivity limits the force gain. But it is dramatically more planted: 3,583 N vs 1,778 N per rear tire means the traction limit is 2.02× higher entering a high-speed corner vs a slow one.

**Front / rear load balance at speed:** Both axles gain downforce in the same fixed split (45.7% / 54.3%) at all speeds in the MEDIUM config. The front-to-rear load ratio is preserved by the wing balance design. Changing wing config (Simulation D) is the only way to shift this split in the model.

---

## Simulation C — Ground Effect Sensitivity

**Conditions:** MEDIUM wing, 200 km/h (v_ms² = 3,086.9), medium compound, fresh.
**Baseline (GE_coeff = 1.00):** F_aero_rear = 2,198 N → rear tire aero load = 1,099 N per tire → rear tire total load = 3,032 N → grip force = 2,596 N.
**Formula:** `F_aero_rear = 0.712 × 3,086.9 × GE_coeff` → `N_rear_tire = 1,933 + (0.712 × 3,086.9 × GE_coeff) / 2`

| rh (m) | GE_coeff | Rear aero / tire (N) | N_rear_tire (N) | Grip force (N) | Grip vs Optimal | Suspension mode |
|---|---|---|---|---|---|---|
| 0.020 | 0.70 |   769 | 2,702 | 2,363 | −9.0% | Floor scraping threshold |
| 0.030 | 0.90 |   989 | 2,922 | 2,526 | −2.7% | Passive suspension low-point at speed |
| 0.040 | 1.00 | 1,099 | 3,032 | 2,596 | ±0%   | **PERFORMANCE target — optimal** |
| 0.050 | 0.98 | 1,077 | 3,010 | 2,580 | −0.6% | SPORT target — negligible penalty |
| 0.060 | 0.95 | 1,044 | 2,977 | 2,568 | −1.1% | Upper optimal boundary |
| 0.065 | 0.90 |   989 | 2,922 | 2,526 | −2.7% | COMFORT stationary target |
| 0.070 | 0.85 |   934 | 2,867 | 2,487 | −4.2% | Passive mid-travel |
| 0.080 | 0.80 |   879 | 2,812 | 2,445 | −5.8% | Passive high-travel |
| 0.100 | 0.65 |   714 | 2,647 | 2,323 | −10.5% | Failure-mode height |
| 0.120 | 0.55 |   604 | 2,537 | 2,241 | −13.7% | Near-passive car feel |

**Optimal window width:** Between 0.040 m (optimal) and 0.060 m (upper boundary), grip loss is only 1.1%. The GE curve is flat near the top — small deviations from ideal do not catastrophically reduce downforce. This is intentional: the active suspension holds within ±4 mm of target (from 02G), so worst-case PERFORMANCE mode variance is < 0.5% grip loss.

**Passive suspension penalty:** Without active suspension, passive ride height oscillates ±20 mm around mid-travel (~0.070 m). This gives GE_coeff = 0.85 as the working average — a persistent 4.2% grip deficit vs optimal at 200 km/h. Per-corner variance adds to this: the car is unpredictably less planted lap to lap.

**Floor scraping at 0.020 m:** Grip drops to 2,363 N — a 233 N loss vs optimal. More critically, below 0.020 m the model enters undefined behavior (floor contact). GE_coeff clamps to 0.70 at this floor. The active suspension's minimum safe ride height clamp (RH_MIN = 0.020 m) prevents entering this zone under normal operation.

---

## Simulation D — Wing Configuration Comparison

**Formula:** `F_drag = k_drag × v_ms²`, `F_aero_rear = k_rear × v_ms²`. See Specs §5 for k values per config.
GE_coeff = 1.00 throughout. Medium compound, fresh.

### At 200 km/h (v_ms² = 3,086.9) — Primary Benchmark

| Config | k_drag | F_drag (N) | k_rear | F_rear aero (N) | N_rear_tire (N) | Rear grip (N) | Drag vs MEDIUM | Grip vs MEDIUM |
|---|---|---|---|---|---|---|---|---|
| LOW    | 0.580 | 1,790 | 0.550 | 1,698 | 2,782 | 2,424 | −479 N (−21%) | −172 N (−6.6%) |
| MEDIUM | 0.735 | 2,269 | 0.712 | 2,198 | 3,032 | 2,596 | — | — |
| HIGH   | 0.940 | 2,902 | 0.905 | 2,794 | 3,330 | 2,824 | +633 N (+28%) | +228 N (+8.8%) |

### At 150 km/h (v_ms² = 1,736.4) — Slow Corner

| Config | F_drag (N) | F_rear aero (N) | N_rear_tire (N) | Rear grip (N) | Drag vs MEDIUM | Grip vs MEDIUM |
|---|---|---|---|---|---|---|
| LOW    | 1,007 |   955 | 2,410 | 2,145 | −269 N (−21%) | −106 N (−4.7%) |
| MEDIUM | 1,276 | 1,236 | 2,551 | 2,251 | — | — |
| HIGH   | 1,632 | 1,571 | 2,719 | 2,377 | +356 N (+28%) | +126 N (+5.6%) |

### At 250 km/h (v_ms² = 4,821.9) — High-Speed Corner

| Config | F_drag (N) | F_rear aero (N) | N_rear_tire (N) | Rear grip (N) | Drag vs MEDIUM | Grip vs MEDIUM |
|---|---|---|---|---|---|---|
| LOW    | 2,797 | 2,652 | 3,259 | 2,773 | −747 N (−21%) | −280 N (−9.2%) |
| MEDIUM | 3,544 | 3,433 | 3,650 | 3,053 | — | — |
| HIGH   | 4,533 | 4,364 | 4,115 | 3,380 | +989 N (+28%) | +327 N (+10.7%) |

**Drag penalty scales with speed; grip gain does not keep pace.** At 150 km/h, HIGH gains 5.6% grip vs 28% drag penalty. At 250 km/h, HIGH gains 10.7% grip vs 28% drag penalty. The grip gain grows with speed (load sensitivity means more downforce matters more), but drag penalty is a fixed 28% and its absolute force cost grows quadratically. HIGH wing is a net grip trade only at circuits with many medium-to-high speed corners that justify the straight-line penalty.

**LOW wing top-speed benefit:** At 300 km/h (v_ms² = 6,943.9), F_drag (LOW) = 0.580 × 6,943.9 = 4,028 N vs MEDIUM 5,104 N. The drag saving of 1,076 N at top speed significantly raises the equilibrium top speed for the car. For slow-speed tracks where corners are below 150 km/h, the LOW config offers minimal corner grip penalty (−4.7%) while recovering substantial straight-line speed.

**Grip delta grows with speed:** LOW vs HIGH grip gap:
- 150 km/h: 2,377 − 2,145 = **232 N** per rear tire
- 200 km/h: 2,824 − 2,424 = **400 N** per rear tire
- 250 km/h: 3,380 − 2,773 = **607 N** per rear tire

At 250 km/h, choosing HIGH over LOW gives 607 N more grip per rear tire — nearly equal to an entire fresh rear tire's static grip load (1,933 N). This is the difference between a confident corner and a desperate recovery moment.

---

## Vehicle Behavior Summary

| Scenario | Speed (km/h) | Config | GE_coeff | F_drag (N) | Rear tire load (N) | Rear grip (N) | Behavior |
|---|---|---|---|---|---|---|---|
| Slow corner — mechanical grip | 80 | MEDIUM | 1.00 | 370 | 2,098 | 1,908 | Aero contributes 8% of rear load. Car feels like a mechanical grip vehicle. Wing irrelevant. |
| Transition zone | 150 | MEDIUM | 1.00 | 1,276 | 2,551 | 2,251 | Aero adds 33% to rear load. Settle point begins — car noticeably more planted mid-corner than at apex. |
| Racing speed corner | 200 | MEDIUM | 1.00 | 2,269 | 3,032 | 2,596 | Aero adds 57% to rear load. High-speed balance fully established. Wing configuration determines feel. |
| High-speed corner | 250 | MEDIUM | 1.00 | 3,544 | 3,650 | 3,053 | Aero adds 89% to rear load. Car feels planted — downforce approaching car weight. |
| Top speed — drag dominant | 300 | MEDIUM | 1.00 | 5,104 | 4,405 | 3,583 | Drag = 75% of car weight. Engine fighting aero ceiling. 1 N more drag = lost top speed. |
| Optimal GE window | 200 | MEDIUM | 1.00 | 2,269 | 3,032 | 2,596 | PERFORMANCE mode: held at rh = 0.040 m. Maximum grip. Reference scenario. |
| SPORT mode ride height | 200 | MEDIUM | 0.98 | 2,269 | 3,010 | 2,580 | −0.6% grip vs PERFORMANCE. Imperceptible. SPORT comfort-compliance tradeoff has negligible aero cost. |
| COMFORT mode ride height | 200 | MEDIUM | 0.90 | 2,269 | 2,922 | 2,526 | −2.7% grip vs PERFORMANCE. Subtle — equivalent to ~2 laps of tire wear in handling degradation. |
| Passive suspension average | 200 | MEDIUM | 0.85 | 2,269 | 2,867 | 2,487 | −4.2% grip, with ±15% per-lap variance. Driver must adapt corner to corner. |
| Floor scraping event | 200 | MEDIUM | 0.70 | 2,269 | 2,702 | 2,363 | −9.0% grip. Sudden — not gradual. Model clamps at RH_MIN = 0.020 m. Triggers active suspension alarm. |
| LOW wing — fast circuit | 200 | LOW | 1.00 | 1,790 | 2,782 | 2,424 | −6.6% grip vs MEDIUM. Drag saving 479 N. Right call on Monza-type circuits with few slow corners. |
| HIGH wing — street circuit | 200 | HIGH | 1.00 | 2,902 | 3,330 | 2,824 | +8.8% grip vs MEDIUM. Drag penalty 633 N. Right call on Monaco-type circuits where corners are everywhere. |
| HIGH wing — fast straight | 300 | HIGH | 1.00 | 6,527 | 4,627 | 3,716 | +28% drag vs MEDIUM. 1,423 N extra drag at top speed. Car hits aero ceiling ~15 km/h below MEDIUM top speed. |
