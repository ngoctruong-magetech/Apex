# 02B — Per-Gear Performance Table

## Purpose

For each gear (1–6), document speed range, wheel torque, wheel force, peak acceleration, and optimal shift point. All values derived from the confirmed baseline in `02A-engine-drivetrain-baseline.md`.

---

## Baseline Parameters

| Parameter | Value |
|---|---|
| Final Drive Ratio | 5.147 |
| Rear wheel radius | 0.335 m |
| Rear wheel circumference | 2.105 m |
| Drivetrain loss | 13% |
| Car mass (default setup) | 689 kg |
| Speed formula | `v (km/h) = RPM × 0.12629 / Combined Ratio` |
| Engine torque at peak (9,500 RPM) | 386 Nm |
| Engine torque at shift point (14,000 RPM) | ~360 Nm |
| CdA (aerodynamic drag area, default downforce) | 1.20 m² |
| Drag constant `k` = ½ × ρ × CdA | 0.735 N/(m/s)² |

---

## 1. Speed Range Per Gear

`v (km/h) = RPM × 0.12629 / CR`
`// v   — Vehicle Speed — km/h`
`// RPM — Engine Speed — rev/min`
`// CR  — Combined Gear Ratio — dimensionless (gear internal ratio × final drive ratio)`
`// 0.12629 — Speed constant — km/h per RPM per unit CR, from rear wheel circumference (2.105 m)`

| RPM | Gear 1 (CR 10.979) | Gear 2 (CR 9.388) | Gear 3 (CR 8.045) | Gear 4 (CR 6.964) | Gear 5 (CR 6.290) | Gear 6 (CR 5.677) |
|---|---|---|---|---|---|---|
| **2,800 (idle)** | 32 km/h | 38 km/h | 44 km/h | 51 km/h | 56 km/h | 62 km/h |
| **9,500 (peak torque)** | 109 km/h | 128 km/h | 149 km/h | 172 km/h | 191 km/h | 211 km/h |
| **12,000 (power band high)** | 138 km/h | 161 km/h | 188 km/h | 218 km/h | 241 km/h | 267 km/h |
| **14,000 (shift point)** | **161 km/h** | **188 km/h** | **220 km/h** | **254 km/h** | **281 km/h** | **312 km/h** |
| **14,500 (rev limit)** | 167 km/h | 195 km/h | 228 km/h | 263 km/h | 291 km/h | 323 km/h |

> **Rev limit in 6th (323 km/h)** is theoretical. Aerodynamic drag limits actual top speed to ~308 km/h — see `02D-fullthrottle-acceleration-run.md`.

---

## 2. Wheel Torque Per Gear

`Wheel Torque (Nm) = Engine Torque × Combined Ratio × (1 − 0.13)`

### At Peak Engine Torque (386 Nm, 9,500 RPM)

| Gear | Combined Ratio | Wheel Torque (Nm) |
|---|---|---|
| 1st | 10.979 | 386 × 10.979 × 0.87 = **3,678 Nm** |
| 2nd | 9.388 | 386 × 9.388 × 0.87 = **3,146 Nm** |
| 3rd | 8.045 | 386 × 8.045 × 0.87 = **2,694 Nm** |
| 4th | 6.964 | 386 × 6.964 × 0.87 = **2,334 Nm** |
| 5th | 6.290 | 386 × 6.290 × 0.87 = **2,108 Nm** |
| 6th | 5.677 | 386 × 5.677 × 0.87 = **1,903 Nm** |

### At Shift Point (360 Nm, 14,000 RPM)

| Gear | Wheel Torque (Nm) |
|---|---|
| 1st | 360 × 10.979 × 0.87 = **3,438 Nm** |
| 2nd | 360 × 9.388 × 0.87 = **2,940 Nm** |
| 3rd | 360 × 8.045 × 0.87 = **2,519 Nm** |
| 4th | 360 × 6.964 × 0.87 = **2,181 Nm** |
| 5th | 360 × 6.290 × 0.87 = **1,970 Nm** |
| 6th | 360 × 5.677 × 0.87 = **1,778 Nm** |

---

## 3. Wheel Force Per Gear

`Wheel Force (N) = Wheel Torque / Wheel Radius (0.335 m)`

### At Peak Engine Torque (9,500 RPM)

| Gear | Wheel Torque (Nm) | Wheel Force (N) |
|---|---|---|
| 1st | 3,678 | **10,980 N** |
| 2nd | 3,146 | **9,391 N** |
| 3rd | 2,694 | **8,043 N** |
| 4th | 2,334 | **6,967 N** |
| 5th | 2,108 | **6,292 N** |
| 6th | 1,903 | **5,681 N** |

### At Shift Point (14,000 RPM, 360 Nm)

| Gear | Wheel Force (N) | Drag at Shift Speed (N) | Net Force (N) | Acceleration (m/s²) | In g |
|---|---|---|---|---|---|
| 1st @ 161 km/h | 10,264 | 1,468 | **8,796** | **12.8** | **1.30g** |
| 2nd @ 188 km/h | 8,779 | 2,003 | **6,776** | **9.8** | **1.00g** |
| 3rd @ 220 km/h | 7,523 | 2,744 | **4,779** | **6.9** | **0.70g** |
| 4th @ 254 km/h | 6,510 | 3,663 | **2,847** | **4.1** | **0.42g** |
| 5th @ 281 km/h | 5,881 | 4,483 | **1,398** | **2.0** | **0.21g** |
| 6th @ 308 km/h | 5,309 | 5,384 | **~0** | **~0** | **~0g** |

> 6th gear at ~308 km/h is the drag-equilibrium point — where drive force equals drag force. See `02D`.

---

## 4. Peak Acceleration Per Gear

`a (m/s²) = Wheel Force / Car Mass (689 kg)`  
Values below are **theoretical** (no traction limit, at peak engine torque):

| Gear | Wheel Force (N) | Peak Accel (m/s²) | In g | Traction Limited? |
|---|---|---|---|---|
| 1st | 10,980 | 15.9 | **1.63g** | **Yes** — far exceeds rear grip (~6,500 N) |
| 2nd | 9,391 | 13.6 | **1.39g** | **Yes** — exceeds rear grip at speeds below ~170 km/h |
| 3rd | 8,043 | 11.7 | **1.19g** | **Partially** — transitions from traction- to engine-limited |
| 4th | 6,967 | 10.1 | **1.03g** | **No** — engine-limited at most speeds |
| 5th | 6,292 | 9.1 | **0.93g** | No |
| 6th | 5,681 | 8.2 | **0.84g** | No |

> **Rear traction limit (static, μ = 1.7):**  
> `F_max = 1.7 × (394 kg × 9.81 m/s²) = 6,572 N`  
> In 1st–2nd gear, wheel force greatly exceeds this — TC (level 6) manages the shortfall.

---

## 5. Optimal Shift Point Analysis

### Why Shift at 14,000 RPM?

At 14,000 RPM in gear N, the following happens when shifting to gear N+1:

| Shift | Step Ratio | Pre-Shift RPM | Post-Shift RPM in N+1 | Post-Shift Zone |
|---|---|---|---|---|
| 1st → 2nd | 1.169 | 14,000 | **11,974 RPM** | Power band ✓ |
| 2nd → 3rd | 1.167 | 14,000 | **11,994 RPM** | Power band ✓ |
| 3rd → 4th | 1.155 | 14,000 | **12,121 RPM** | Power band ✓ |
| 4th → 5th | 1.107 | 14,000 | **12,645 RPM** | Peak zone ✓ |
| 5th → 6th | 1.108 | 14,000 | **12,635 RPM** | Peak zone ✓ |

Every upshift lands the engine between 11,974–12,645 RPM — firmly inside the 12,000–14,500 RPM peak power band. The gearbox ratios are optimised to keep the engine in its power zone throughout the acceleration run.

### Shift Speed Reference

| Shift From | Shift Speed | Post-Shift Speed |
|---|---|---|
| 1st → 2nd | **161 km/h** | 161 km/h (same — instant shift) |
| 2nd → 3rd | **188 km/h** | 188 km/h |
| 3rd → 4th | **220 km/h** | 220 km/h |
| 4th → 5th | **254 km/h** | 254 km/h |
| 5th → 6th | **281 km/h** | 281 km/h |

> Speed does not change during a shift (65 ms) — only RPM drops due to the new gear ratio.

### Why Not Shift Later (at 14,500 RPM)?

The rev limiter (14,500 RPM) applies a hard ignition cut — effective wheel force drops to zero. Shifting at 14,000 RPM avoids hitting the limiter while keeping wheel force within 3% of its at-limit value. The practical optimum shift window is **13,800–14,200 RPM**.

---

## 6. Gear Usability Summary

| Gear | Circuit Role | Speed Window | Traction Risk |
|---|---|---|---|
| 1st | Standing start, hairpins (Monaco-style) | 0–161 km/h | **High** — TC essential |
| 2nd | Slow corners, chicane exits | 38–188 km/h | **High** — traction-limited to ~170 km/h |
| 3rd | Medium corners, mid-speed sections | 44–220 km/h | **Moderate** — transitions at ~200 km/h |
| 4th | Fast corners, long mid-speed straights | 51–254 km/h | Low |
| 5th | High-speed sections | 56–281 km/h | Low |
| 6th | Straights only — top speed gear | 62–308 km/h | Negligible |

> **Note on 1st gear range (0–161 km/h):** This wide range reflects the large final drive ratio (5.147) combined with a relatively tall 1st gear internal ratio (2.133). Unlike some F1 setups where 1st gear is used only for the slowest hairpins, this gearing keeps 1st usable from standing start through medium-slow corners.
