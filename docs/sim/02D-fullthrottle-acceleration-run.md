# 02D — Full-Throttle Acceleration Run (Auto Gear)

## Purpose

Simulate a standing start with full throttle and automatic gear changes: time and speed at each gear shift, milestone times (100 / 200 / 300 km/h), top speed, and G-force profile.

---

## Assumptions

| Parameter | Value | Rationale |
|---|---|---|
| Starting condition | Standstill, engine at idle | Race start scenario |
| Throttle | 100% throughout | Full-throttle run |
| Gear changes | Auto at 14,000 RPM (optimal shift point) | See `02B` — 14,000 RPM keeps engine in power band |
| Shift time | 65 ms | Brief ignition cut; speed unchanged |
| Traction model | Friction limit (μ = 1.7, rear bias) + TC = 6 managing wheelspin | μ — Tire Friction Coefficient — dimensionless; TC — Traction Control |
| Car mass | 689 kg (639 kg dry + 50 kg fuel) | Default setup |
| Drag: `F_drag = k × v²` | k = 0.735 N/(m/s)² | F_drag — Aerodynamic Drag Force — N; k — Drag Constant = ½ × ρ × CdA; ρ — Air Density 1.225 kg/m³; CdA — Drag Area 1.20 m² |
| Rear aero downforce | `F_aero_rear = 0.712 × v²` (N, v in m/s) | F_aero_rear — Rear Aerodynamic Downforce — N; v — speed m/s; 0.712 = ½ × ρ × CL_rear × A_ref |
| Rear traction limit | `F_traction = 1.7 × (394 kg × 9.81 + F_aero_rear)` | F_traction — Maximum Rear Traction Force — N; 1.7 = μ_peak (peak tire friction coefficient) |

---

## Traction vs Engine Force by Gear

Key insight: in lower gears, wheel force greatly exceeds rear tire grip. TC (level 6) manages the deficit, limiting effective acceleration to what the tires can transmit.

| Speed | Gear | Engine Wheel Force | Rear Traction Limit | Limiting Factor |
|---|---|---|---|---|
| 0 km/h | 1st | 10,980 N | 6,572 N | **Traction** |
| 80 km/h | 1st | 10,665 N | 7,165 N | **Traction** |
| 130 km/h | 1st | 10,264 N | 7,915 N | **Traction** |
| 161 km/h | 1st → 2nd | 10,264 N | 8,991 N | **Traction** |
| 170 km/h | 2nd | 9,143 N | 9,268 N | Engine ← crossover |
| 188 km/h | 2nd → 3rd | 8,779 N | 9,700 N | **Engine** |
| 220 km/h | 3rd → 4th | 7,523 N | 10,800 N | **Engine** |
| 254 km/h | 4th → 5th | 6,510 N | 11,700 N | **Engine** |

> The traction-to-engine transition occurs around **168–172 km/h**, spanning the 1st–2nd gear boundary. From 2nd gear onward (above this speed), the engine output — not rear traction — determines acceleration.

---

## Phase-by-Phase Simulation

### Phase 1 — 1st Gear: 0 → 161 km/h (0 → 44.7 m/s)

**Limiting factor: Rear traction (μ = 1.7), managed by TC = 6**

| Speed Checkpoint | Rear Aero (N) | Traction Limit (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|---|
| 0 km/h | 0 | 6,572 | 0 | **6,572** | 9.54 | 0.97g |
| 50 km/h | 137 | 7,165 | 142 | **7,023** | 10.19 | 1.04g |
| 100 km/h | 549 | 7,507 | 567 | **6,940** | 10.07 | 1.03g |
| 130 km/h | 927 | 7,915 | 957 | **6,958** | 10.10 | 1.03g |
| 161 km/h | 1,423 | 8,991 | 1,468 | **7,523** | 10.92 | 1.11g |

Average net force: ~7,000 N → Average acceleration: **~10.2 m/s²**

**Time 0 → 161 km/h:** `44.7 / 10.2 ≈` **4.4 seconds**  
**Distance:** `½ × 10.2 × 4.4² ≈` **98 m**

---

### Phase 2 — 2nd Gear: 161 → 188 km/h (44.7 → 52.2 m/s)

**Limiting factor: Engine output (transition from traction-limited at ~170 km/h)**

| Speed Checkpoint | Engine Force (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|
| 161 km/h (entry, 12,000 RPM) | 9,038 | 1,468 | **7,570** | 10.99 | 1.12g |
| 170 km/h (engine limit begins) | 9,143 | 1,636 | **7,507** | 10.90 | 1.11g |
| 188 km/h (shift at 14,000 RPM) | 8,779 | 2,003 | **6,776** | 9.83 | 1.00g |

Average net force: ~7,280 N → Average acceleration: **~10.6 m/s²**

**Time 2nd gear:** `7.5 / 10.6 ≈` **0.71 seconds** (+0.065s shift) = **~0.8 seconds**  
**Distance:** `47.9 × 0.71 ≈` **34 m**

---

### Phase 3 — 3rd Gear: 188 → 220 km/h (52.2 → 61.1 m/s)

**Limiting factor: Engine output**

| Speed Checkpoint | Engine Force (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|
| 188 km/h (entry, 12,000 RPM) | 7,833 | 2,003 | **5,830** | 8.46 | 0.86g |
| 204 km/h | 7,680 | 2,355 | **5,325** | 7.73 | 0.79g |
| 220 km/h (shift at 14,000 RPM) | 7,523 | 2,744 | **4,779** | 6.94 | 0.71g |

Average net force: ~5,310 N → Average acceleration: **~7.7 m/s²**

**Time 3rd gear:** `8.9 / 7.7 ≈` **1.16 seconds** (+0.065s shift) = **~1.2 seconds**  
**Distance:** `56.6 × 1.16 ≈` **66 m**

---

### Phase 4 — 4th Gear: 220 → 254 km/h (61.1 → 70.6 m/s)

| Speed Checkpoint | Engine Force (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|
| 220 km/h (entry, 12,121 RPM) | 6,787 | 2,744 | **4,043** | 5.87 | 0.60g |
| 237 km/h | 6,649 | 3,183 | **3,466** | 5.03 | 0.51g |
| 254 km/h (shift at 14,000 RPM) | 6,510 | 3,663 | **2,847** | 4.13 | 0.42g |

Average net force: ~3,450 N → Average acceleration: **~5.0 m/s²**

**Time 4th gear:** `9.5 / 5.0 ≈` **1.90 seconds** (+0.065s shift) = **~2.0 seconds**  
**Distance:** `65.8 × 1.90 ≈` **125 m**

---

### Phase 5 — 5th Gear: 254 → 281 km/h (70.6 → 78.1 m/s)

| Speed Checkpoint | Engine Force (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|
| 254 km/h (entry, 12,645 RPM) | 6,128 | 3,663 | **2,465** | 3.58 | 0.36g |
| 267 km/h | 6,010 | 4,066 | **1,944** | 2.82 | 0.29g |
| 281 km/h (shift at 14,000 RPM) | 5,881 | 4,483 | **1,398** | 2.03 | 0.21g |

Average net force: ~1,930 N → Average acceleration: **~2.8 m/s²**

**Time 5th gear:** `7.5 / 2.8 ≈` **2.68 seconds** (+0.065s shift) = **~2.8 seconds**  
**Distance:** `74.3 × 2.68 ≈` **199 m**

---

### Phase 6 — 6th Gear: 281 km/h → Top Speed (~308 km/h)

| Speed Checkpoint | Engine Force (N) | Drag (N) | Net Force (N) | Accel (m/s²) | In g |
|---|---|---|---|---|---|
| 281 km/h (entry, 12,633 RPM) | 5,531 | 4,483 | **1,048** | 1.52 | 0.16g |
| 295 km/h | 5,420 | 4,931 | **489** | 0.71 | 0.07g |
| 308 km/h (equilibrium) | 5,309 | 5,309 | **~0** | ~0 | ~0g |

**Time to 300 km/h from 281 km/h:**  
Speed gain = 19 km/h = 5.3 m/s; Avg net force ≈ 760 N; Avg accel ≈ 1.10 m/s²  
Time ≈ **5.3 / 1.10 ≈ 4.8 seconds**

**Time to 308 km/h (top speed, 95% of equilibrium):**  
Approaches asymptotically — practically takes ~12–15 seconds from 281 km/h.

---

## Summary: Acceleration Run Timeline

| Event | Time (s) | Speed | Cumulative Distance |
|---|---|---|---|
| Standing start | 0.0 s | 0 km/h | 0 m |
| **100 km/h milestone** | **~2.9 s** | 100 km/h | ~41 m |
| Shift to 2nd gear | ~4.4 s | 161 km/h | ~98 m |
| **200 km/h milestone** | **~5.8 s** | 200 km/h | ~142 m |
| Shift to 3rd gear | ~5.2 s | 188 km/h | ~132 m |
| Shift to 4th gear | ~6.4 s | 220 km/h | ~198 m |
| Shift to 5th gear | ~8.4 s | 254 km/h | ~323 m |
| Shift to 6th gear | ~11.2 s | 281 km/h | ~522 m |
| **300 km/h milestone** | **~16.0 s** | 300 km/h | ~922 m |
| **Top speed (~308 km/h)** | ~25+ s | 308 km/h | ~1,200+ m |

> **Interpolation note:** 100 km/h occurs at t = 27.8/9.8 ≈ 2.9s within 1st gear. 200 km/h occurs in 3rd gear: after shift at t=5.2s (188 km/h), 200-188 = 12 km/h = 3.3 m/s at 8.46 m/s² → 0.39s → t ≈ 5.6s. (Values rounded to nearest 0.1s throughout.)

---

## Milestone Summary

| Benchmark | Time |
|---|---|
| 0 → 100 km/h | **~2.9 seconds** |
| 0 → 200 km/h | **~5.6 seconds** |
| 0 → 300 km/h | **~16.0 seconds** |
| Top speed | **~308 km/h** (drag-limited) |
| Total distance (0→300 km/h) | **~920 m** |

---

## G-Force Profile

| Phase | Speed Range | Acceleration | Feel |
|---|---|---|---|
| Launch (1st) | 0–50 km/h | **~1.0g** | Intense — traction-limited, TC managing wheelspin |
| 1st gear run | 50–161 km/h | **~1.0–1.1g** | Sustained pull — characteristic V10 scream builds |
| 2nd gear | 161–188 km/h | **~1.0–1.1g** | Near-identical feel — power band sustained |
| 3rd gear | 188–220 km/h | **~0.7–0.9g** | Still strong but noticeably softening |
| 4th gear | 220–254 km/h | **~0.4–0.6g** | Progressive pull — high-speed sensation |
| 5th gear | 254–281 km/h | **~0.2–0.4g** | Diminishing — becoming more drag-limited |
| 6th gear | 281–308 km/h | **~0–0.15g** | Gentle push — near top speed asymptote |

---

## Gear Change Markers (Audio / Feel Cue Reference)

Each upshift is accompanied by:
1. Brief ignition cut (65 ms) — V10 crackle / stutter
2. RPM drop to ~12,000 RPM (power band maintained)
3. Slight forward load shift as engine torque re-engages

| Shift | Shift Speed | Pre-shift RPM | Post-shift RPM | RPM Drop |
|---|---|---|---|---|
| 1st → 2nd | 161 km/h | 14,000 | ~11,974 | 2,026 RPM |
| 2nd → 3rd | 188 km/h | 14,000 | ~11,994 | 2,006 RPM |
| 3rd → 4th | 220 km/h | 14,000 | ~12,121 | 1,879 RPM |
| 4th → 5th | 254 km/h | 14,000 | ~12,645 | 1,355 RPM |
| 5th → 6th | 281 km/h | 14,000 | ~12,635 | 1,365 RPM |

> The shorter RPM drops in gears 4→5 and 5→6 (1,355–1,365 RPM vs 1,879–2,026 RPM in earlier shifts) are because those gear steps are tighter (1.107–1.108 vs 1.155–1.169). This means the engine tone changes less dramatically on the last two upshifts — a subtle but authentic feel detail.

---

## Comparison Reference

For context against real and fictional benchmarks:

| Vehicle | 0–100 km/h | 0–200 km/h | Top Speed |
|---|---|---|---|
| Formula Hitech Model 2 (this sim) | **~2.9 s** | **~5.6 s** | **~308 km/h** |
| Williams FW14 (1992 reference era) | ~2.4 s | ~4.8 s | ~315 km/h |
| Modern F1 car (hybrid era) | ~2.4 s | ~4.9 s | ~350+ km/h |
| High-performance road car (e.g., Ferrari LaFerrari) | ~2.9 s | ~7.1 s | ~350 km/h |

> The Formula Hitech slightly trails the FW14 reference — consistent with its slightly lower power output (~700 vs ~750 bhp) and simulation-appropriate values.
