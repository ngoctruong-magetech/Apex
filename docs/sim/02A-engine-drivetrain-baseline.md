# 02A — Engine & Drivetrain Baseline

## Purpose

Raw mechanical specs as the numerical foundation for all subsequent simulation steps. All downstream calculations (per-gear performance, acceleration runs, causal chains) derive from these values.

---

## 1. Engine Specifications

| Parameter | Value | Source |
|---|---|---|
| Configuration | V10, 72° | Fixed — Formula Hitech Model 2 |
| Displacement | 3,500 cc (3.5 L) | Fixed |
| Peak Power | 707 bhp (~527 kW) | Fixed — at ~14,000 RPM |
| Peak Torque | 386 Nm | Fixed — at ~9,500 RPM |
| Idle RPM | 2,800 RPM | Fixed |
| Power Band Entry | ~9,000 RPM | Fixed — steep rise from here |
| Peak Power Band | 12,000–14,500 RPM | Fixed |
| Rev Limit (hard cut) | 14,500 RPM | Fixed |
| Aspiration | Naturally aspirated | Fixed — no turbo lag |
| Drivetrain Loss | 13% | Fixed — transmission friction |

**Effective (at-wheel) peak power:**
- 707 bhp × (1 − 0.13) = **615 bhp** (~459 kW)

**Effective (at-wheel) peak torque:**
- 386 Nm × (1 − 0.13) = **336 Nm**

---

## 2. Gearbox & Final Drive

| Parameter | Value |
|---|---|
| Type | Sequential semi-automatic |
| Number of gears | 6 forward |
| Shift time | ~65 ms |
| Final Drive Ratio | **5.147** |
| Automatic Gears | On (default) |

### Gear Ratios

| Gear | Internal Ratio | Combined Ratio (× Final Drive) |
|---|---|---|
| 1st | 2.133 | 2.133 × 5.147 = **10.979** |
| 2nd | 1.824 | 1.824 × 5.147 = **9.388** |
| 3rd | 1.563 | 1.563 × 5.147 = **8.045** |
| 4th | 1.353 | 1.353 × 5.147 = **6.964** |
| 5th | 1.222 | 1.222 × 5.147 = **6.290** |
| 6th | 1.103 | 1.103 × 5.147 = **5.677** |

> **Combined ratio** = how many times the rear wheels rotate for every single engine revolution. A higher combined ratio = more torque multiplication, lower wheel speed per RPM.

---

## 3. Vehicle Mass & Dimensions

| Parameter | Value |
|---|---|
| Car mass (dry, no fuel) | 639 kg |
| Fuel load (default) | 50 kg |
| Car mass (default setup) | **689 kg** |
| Wheel radius — front | 0.330 m |
| Wheel radius — rear | 0.335 m |
| Wheelbase | 3.15 m |
| Weight distribution | 42.8% F / 57.2% R |

---

## 4. Per-Gear Speed Range (Idle → Rev Limit)

Speed formula: `v (km/h) = RPM × wheel_circumference / combined_ratio / 1000 × 60`

Using rear wheel: circumference = 2π × 0.335 = **2.105 m**

**Simplified formula:** `v = (RPM × 2.105 × 60) / (combined_ratio × 1000)`

| Gear | At Idle (2,800 RPM) | At Rev Limit (14,500 RPM) | Peak Power (14,000 RPM) |
|---|---|---|---|
| 1st | ~36 km/h | ~166 km/h | ~161 km/h |
| 2nd | ~42 km/h | ~194 km/h | ~188 km/h |
| 3rd | ~49 km/h | ~226 km/h | ~219 km/h |
| 4th | ~57 km/h | ~261 km/h | ~252 km/h |
| 5th | ~62 km/h | ~289 km/h | ~279 km/h |
| 6th | ~69 km/h | ~320 km/h | ~309 km/h |

> **Top speed estimate (6th, rev limit):** ~320 km/h — before aerodynamic drag becomes limiting. Actual top speed is drag-limited to ~295–310 km/h depending on downforce setup.

---

## 5. Wheel Torque Per Gear (At Peak Engine Torque)

Formula: `Wheel Torque = Engine Torque × Combined Ratio × (1 − drivetrain_loss)`

At peak engine torque = 386 Nm, drivetrain loss = 13%:

| Gear | Combined Ratio | Wheel Torque (Nm) | Wheel Force (N) — rear radius 0.335 m |
|---|---|---|---|
| 1st | 10.979 | 386 × 10.979 × 0.87 = **3,678 Nm** | 3,678 / 0.335 = **10,980 N** |
| 2nd | 9.388 | 386 × 9.388 × 0.87 = **3,146 Nm** | 3,146 / 0.335 = **9,391 N** |
| 3rd | 8.045 | 386 × 8.045 × 0.87 = **2,696 Nm** | 2,696 / 0.335 = **8,048 N** |
| 4th | 6.964 | 386 × 6.964 × 0.87 = **2,334 Nm** | 2,334 / 0.335 = **6,967 N** |
| 5th | 6.290 | 386 × 6.290 × 0.87 = **2,108 Nm** | 2,108 / 0.335 = **6,292 N** |
| 6th | 5.677 | 386 × 5.677 × 0.87 = **1,903 Nm** | 1,903 / 0.335 = **5,681 N** |

---

## 6. Peak Acceleration Per Gear (At Peak Engine Torque)

Formula: `a (m/s²) = Wheel Force / Car Mass`

Using default setup mass = 689 kg:

| Gear | Wheel Force (N) | Peak Acceleration (m/s²) | In g |
|---|---|---|---|
| 1st | 10,980 | 10,980 / 689 = **15.9 m/s²** | **1.63 g** |
| 2nd | 9,391 | 9,391 / 689 = **13.6 m/s²** | **1.39 g** |
| 3rd | 8,048 | 8,048 / 689 = **11.7 m/s²** | **1.19 g** |
| 4th | 6,967 | 6,967 / 689 = **10.1 m/s²** | **1.03 g** |
| 5th | 6,292 | 6,292 / 689 = **9.1 m/s²** | **0.93 g** |
| 6th | 5,681 | 5,681 / 689 = **8.2 m/s²** | **0.84 g** |

> **Note:** These are theoretical maximums at peak engine torque. Actual acceleration is limited by:
> - Tire grip (rear traction limit, especially in 1st–3rd gear)
> - Combined ratio vs. RPM — torque varies with RPM, not constant at peak
> - Traction control intervention (at default TC = 6)
> - Aerodynamic drag (increasingly significant above 150 km/h)

---

## 7. Gear Step Ratios (Spread)

The ratio between adjacent gears determines the RPM drop on each upshift.

| Upshift | Step Ratio | RPM drop at 14,500 RPM |
|---|---|---|
| 1st → 2nd | 2.133 / 1.824 = **1.169** | 14,500 / 1.169 = **12,404 RPM** → drop of ~2,096 RPM |
| 2nd → 3rd | 1.824 / 1.563 = **1.167** | ~2,083 RPM drop |
| 3rd → 4th | 1.563 / 1.353 = **1.155** | ~1,997 RPM drop |
| 4th → 5th | 1.353 / 1.222 = **1.107** | ~1,403 RPM drop |
| 5th → 6th | 1.222 / 1.103 = **1.108** | ~1,410 RPM drop |

> Gears 1–4 have closely matched step ratios (~1.155–1.169), keeping RPM in the power band after each shift. Gears 4→5 and 5→6 have a tighter step (~1.107–1.108), placing the engine near the power peak (14,000+ RPM) immediately after each upper-gear shift.

---

## 8. Key Derived Constants (Feed-Forward to Other Documents)

| Constant | Value | Used By |
|---|---|---|
| Rear wheel circumference | 2.105 m | 02B, 02C, 02D |
| Effective drivetrain loss | 13% | 02B, 02C |
| Default setup mass | 689 kg | 02B, 02C, 02D, 03-chains |
| Combined ratio — 1st | 10.979 | 02B, CHAIN-01 |
| Combined ratio — 6th | 5.677 | 02D, CHAIN-05 |
| Max wheel force — 1st (traction-limited) | ~10,980 N theoretical | CHAIN-01 |
| Top speed estimate | ~320 km/h (aero-limited ~300 km/h) | 02D |
