# 02 — Aerodynamics: Specifications

> Design intent: [02-aerodynamics.md](../design/02-aerodynamics.md)
> Implementation: [02-aerodynamics-technical.md](../technical/docs/02-aerodynamics-technical.md)
> Validation: [02H-aerodynamics-simulation.md](../sim/02H-aerodynamics-simulation.md)

Single source of truth for all aerodynamics parameter values. No formulas, no prose.

---

## 1. Physical Air Constants

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| ρ — Air Density (ISA sea level, 15°C) | 1.225 | kg/m³ | Standard atmosphere | Fixed | Standard ISA sea level. Altitude or temperature correction not modelled. |

---

## 2. Drag Parameters — Balanced Configuration (Default)

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| CdA — Drag Area (drag coefficient × frontal area) | 1.200 | m² | Sim calibration | 0.95–1.45 | Balanced wing setup. Includes wings, bodywork, and open-wheel drag. |
| k_drag — Aerodynamic Drag Force Constant (½ × ρ × CdA) | 0.735 | N·s²/m² | Derived from CdA | 0.580–0.888 | Drag force = k_drag × v_ms² — vehicle speed in m/s squared. |

---

## 3. Downforce Parameters — Balanced Configuration (Default)

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| ClA_total — Total Downforce Area (lift coefficient × plan area) | 2.141 | m² | Sim calibration | 1.65–2.71 | Total underbody + wing downforce-generating area at optimal ground effect. |
| ClA_front — Front Downforce Area | 0.978 | m² | Derived (0.457 × ClA_total) | 0.75–1.23 | Front wing and front underbody contribution. |
| ClA_rear — Rear Downforce Area | 1.163 | m² | Derived (0.543 × ClA_total) | 0.90–1.48 | Rear wing and rear underbody contribution. |
| k_front — Front Axle Downforce Force Constant (½ × ρ × ClA_front) | 0.599 | N·s²/m² | Sim calibration | 0.460–0.755 | Front downforce = k_front × v_ms². Loaded into front tire normal load each tick. |
| k_rear — Rear Axle Downforce Force Constant (½ × ρ × ClA_rear) | 0.712 | N·s²/m² | Sim calibration | 0.550–0.905 | Rear downforce = k_rear × v_ms². Loaded into rear tire normal load each tick. |
| k_total — Total Downforce Force Constant (k_front + k_rear) | 1.311 | N·s²/m² | Derived | 1.010–1.660 | Total downforce before GE_coeff modifier = k_total × v_ms². |

---

## 4. Front / Rear Downforce Split — Balanced Configuration (Default)

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| DF_SPLIT_FRONT — Front Downforce Fraction (k_front / k_total) | 0.457 | dimensionless | Derived | 0.42–0.52 | Increases with front wing angle. Higher value reduces understeer at speed. |
| DF_SPLIT_REAR — Rear Downforce Fraction (k_rear / k_total) | 0.543 | dimensionless | Derived | 0.48–0.58 | Increases with rear wing angle. Higher value adds high-speed stability at the cost of understeer. |

---

## 5. Wing Configuration Presets

Three presets covering the circuit-type spectrum. MEDIUM is the default and the only preset available in arcade mode. LOW and HIGH are unlocked in simulation mode.

`GE_coeff` (§6) is applied on top of k_total regardless of wing preset.

| Config | Circuit Type | Wing Front (°) | Wing Rear (°) | k_drag (N·s²/m²) | k_front (N·s²/m²) | k_rear (N·s²/m²) | k_total (N·s²/m²) | vs MEDIUM |
|---|---|---|---|---|---|---|---|---|
| LOW    | High-speed — Monza, Spa         |  3 |  6 | 0.580 | 0.460 | 0.550 | 1.010 | −21% drag, −23% downforce |
| MEDIUM | All-around — default            |  8 | 13 | 0.735 | 0.599 | 0.712 | 1.311 | Balanced baseline |
| HIGH   | High-downforce — Monaco, Hungaroring | 14 | 21 | 0.940 | 0.755 | 0.905 | 1.660 | +28% drag, +27% downforce |

---

## 6. Ground Effect — Ride Height Lookup Table

`GE_coeff` — Ground Effect Coefficient — dimensionless multiplier applied to k_total downforce each tick.
`rh` — Ride Height — metres, clearance between underbody floor and track surface.
Interpolate linearly between anchors.

| rh — Ride Height (m) | GE_coeff — Ground Effect Coefficient | Condition |
|---|---|---|
| 0.020 | 0.70 | Floor scraping threshold — contact risk, severe downforce loss |
| 0.030 | 0.90 | Passive suspension low-point at speed — 10% below optimal |
| 0.040 | 1.00 | **Optimal — PERFORMANCE mode target.** Maximum ground effect. |
| 0.050 | 0.98 | SPORT mode target — negligible grip penalty (−2%) |
| 0.060 | 0.95 | Upper optimal boundary — minor grip loss (−5%) |
| 0.065 | 0.90 | COMFORT mode stationary target — 10% below PERFORMANCE |
| 0.070 | 0.85 | Passive suspension mid-travel — clear deficit above 200 km/h (−15%) |
| 0.080 | 0.80 | Passive suspension high-travel — understeer builds at speed (−20%) |
| 0.100 | 0.65 | Failure-mode or extreme passive height (−35%) |
| 0.120 | 0.55 | Near-passive car feel at high speed (−45%) |

---

## 7. Ride Height Thresholds

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| RH_OPT_LO — Optimal Ride Height Window Low | 0.040 | m | Design spec (02G) | — | Lower boundary of peak GE_coeff window. PERFORMANCE mode target. |
| RH_OPT_HI — Optimal Ride Height Window High | 0.060 | m | Design spec (02G) | — | Upper boundary of peak GE_coeff window. COMFORT mode lower bound. |
| RH_MIN — Minimum Safe Ride Height | 0.020 | m | Safety bound | Fixed | Hard floor — clamp in active suspension model; GE_coeff = 0.70 at this limit. |
| RH_MAX — Maximum Functional Ride Height | 0.140 | m | Safety bound | Fixed | Above this, ground effect is negligible — clamp GE_coeff = 0.50. |
