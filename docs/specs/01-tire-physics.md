# 01 — Tire Physics: Specifications

> Design intent: [01-tire-physics.md](../design/01-tire-physics.md)
> Implementation: [01-tire-physics-technical.md](../technical/docs/01-tire-physics-technical.md)
> Validation: [03-tire-physics-simulation.md](../sim/03-tire-physics-simulation.md)

Single source of truth for all tire physics parameter values. No formulas, no prose.

---

## 1. Tire Geometry

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| r_front — Wheel Radius Front | 0.330 | m | Vehicle baseline | Fixed | Outer tire radius including tread depth |
| r_rear — Wheel Radius Rear | 0.335 | m | Vehicle baseline | Fixed | Slightly larger rear for drive torque packaging |

---

## 2. Compound Base Grip Coefficients

`COMPOUND_BASE_GRIP` is the tire-road peak friction coefficient μ (mu) for each compound — the maximum ratio of lateral or longitudinal force to normal load achievable on clean dry asphalt. Soft = 1.00 is the reference value (slick tire, prime asphalt, optimal temperature). All other compounds are normalized to this.

| Compound | COMPOUND_BASE_GRIP — Base Grip Coefficient (μ) | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| Soft   | 1.00 | dimensionless | Sim calibration | 0.90–1.10 | Reference μ — peak friction on clean dry asphalt, slick tire at optimal temperature |
| Medium | 0.92 | dimensionless | Sim calibration | 0.80–1.00 | 8% below soft — slightly lower rubber density, less aggressive compound |
| Hard   | 0.82 | dimensionless | Sim calibration | 0.72–0.92 | 18% below soft — harder compound trades μ for thermal durability |
| Inter  | 0.78 | dimensionless | Sim calibration | 0.68–0.88 | 22% below soft on dry — circumferential grooves reduce contact patch area |
| Wet    | 0.60 | dimensionless | Sim calibration | 0.50–0.70 | 40% below soft on dry — heavy groove pattern designed for maximum water evacuation |

---

## 2A. Water Channeling Factor — CHANNEL_FACTOR

`CHANNEL_FACTOR[compound]` — Water Channeling Factor — dimensionless 0.0–1.0. Per-compound scalar that partially cancels the wet surface grip penalty. Applied in Phase 4 of the tire model as:

```
effective_surface_grip = surface_grip + CHANNEL_FACTOR[compound] × (1.0 − surface_grip)
```
// surface_grip          — raw surface friction from TrackZoneState (0.0–1.0)
// effective_surface_grip — adjusted surface grip after water channeling correction

| Compound | CHANNEL_FACTOR — Water Channeling Factor | Unit | Optimal surface_grip Range | Notes |
|---|---|---|---|---|
| Soft   | 0.00 | dimensionless | 0.80–1.00 | No grooves — full wet penalty applies |
| Medium | 0.00 | dimensionless | 0.80–1.00 | No grooves — full wet penalty applies |
| Hard   | 0.00 | dimensionless | 0.80–1.00 | No grooves — full wet penalty applies |
| Inter  | 0.70 | dimensionless | 0.45–0.80 | Recovers 70% of wet surface penalty — effective μ in heavy wet ≈ 0.63 |
| Wet    | 0.88 | dimensionless | 0.20–0.50 | Recovers 88% of wet surface penalty — effective μ in heavy wet ≈ 0.55 |

---

## 3. Longitudinal Grip Curve — f_long(SR)

Interpolate linearly between anchors.
SR — Slip Ratio — dimensionless (0.0 = free-rolling, +1.0 = full wheelspin, −1.0 = full lockup).
Use `abs(SR)` — curve is symmetric for braking and acceleration.

| SR — Slip Ratio | f_long — Longitudinal Grip Factor | Region |
|---|---|---|
| 0.00 | 0.00 | Zero slip |
| 0.06 | 0.82 | Building — rapid rise |
| 0.12 | 1.00 | **Peak** |
| 0.20 | 0.94 | Overslip — gradual falloff |
| 0.35 | 0.78 | Lockup / wheelspin zone |
| 0.60 | 0.58 | Deep slip |
| 1.00 | 0.40 | Full lock / full spin |

---

## 4. Lateral Grip Curve — f_lat(α)

Interpolate linearly between anchors.
α — Slip Angle — degrees (angle between tire heading and actual direction of travel).
Use `abs(α)` — curve is symmetric for left and right lateral force.

| α — Slip Angle (°) | f_lat — Lateral Grip Factor | Region |
|---|---|---|
|  0 | 0.00 | Straight — no cornering demand |
|  4 | 0.78 | Linear build — turn-in |
|  8 | 1.00 | **Peak** |
| 12 | 0.90 | Overslip — progressive falloff |
| 16 | 0.74 | Clear sliding |
| 20 | 0.58 | Deep slide |
| 30 | 0.38 | Extreme slip / near-spin |

---

## 5. Load Sensitivity

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| e_load — Load Sensitivity Exponent | 0.15 | dimensionless | Sim calibration | 0.10–0.25 | Higher = steeper diminishing returns with load increase |
| F_z_ref_rear — Reference Normal Load (rear) | 1,933 | N | Parameter Registry | Fixed | Rear static: 689 kg × 57.2% × 9.81 |
| F_z_ref_front — Reference Normal Load (front) | 1,447 | N | Parameter Registry | Fixed | Front static: 689 kg × 42.8% × 9.81 |

---

## 6. Wear Parameters

### 6.1 Wear Accumulation Constants

| Parameter | Value | Unit | Source | Range | Tuning Notes |
|---|---|---|---|---|---|
| WEAR_GRIP_LOSS — Wear-to-Grip Loss Constant | 0.43 | dimensionless | Sim calibration | 0.35–0.55 | Maximum grip loss at wear_level = 1.0 |
| WEAR_CLIFF — Cliff Threshold (wear_level) | 0.70 | dimensionless | Design spec | 0.65–0.75 | Above this wear_level: grip behavior becomes unpredictable |
| REAR_WEAR_MULT — Rear Wear Rate Multiplier | 1.30 | dimensionless | Design spec | Fixed | Rear tires wear 30% faster than front due to drive torque |
| SLIP_WEAR_MULT — Slip Wear Multiplier | 1.50 | dimensionless | Sim calibration | 1.00–2.50 | Amplifies wear rate with slip activity (abrasive scrubbing) |
| LOAD_WEAR_MULT — Load Wear Multiplier | 0.10 | dimensionless | Sim calibration | 0.05–0.20 | Amplifies wear rate with excess normal load above reference |

### 6.2 Base Wear Rate — Per Tick (60 Hz physics rate, rear tire)

Front rate = rear ÷ 1.30. Cliff timing assumes race pace (~0.08 slip_magnitude, 1.0 load_norm, 100 s lap).

| Compound | BASE_WEAR_RATE_rear — Base Wear Rate (rear) | Unit | Laps to Cliff (rear) | Laps to Cliff (front) |
|---|---|---|---|---|
| Soft   | 9.5 × 10⁻⁶ | wear / tick | ~10 | ~13 |
| Medium | 5.3 × 10⁻⁶ | wear / tick | ~18 | ~23 |
| Hard   | 3.1 × 10⁻⁶ | wear / tick | ~31 | ~39 |
| Inter  | 4.5 × 10⁻⁶ | wear / tick | ~40 (correct wet conditions) | ~52 |
| Wet    | 3.5 × 10⁻⁶ | wear / tick | ~51 (correct wet conditions) | ~66 |

Cliff timing assumes correct-condition use (Inter on damp–light wet, Wet on moderate–heavy rain). See §6.3 for dry-mismatch wear rates.

### 6.3 Wet Compound Mismatch

`MISMATCH_WEAR_MULT[compound]` — Mismatch Wear Multiplier — dimensionless. Applied to `BASE_WEAR_RATE_rear` when a wet compound is used outside its optimal surface_grip range. Represents rubber ablation from overheating grooves on dry asphalt.

| Compound | MISMATCH_WEAR_MULT — Dry Mismatch Multiplier | Trigger Condition | Laps to Cliff on Dry (rear) |
|---|---|---|---|
| Inter | 6.0 | surface_grip > 0.80 — effectively dry | ~6 |
| Wet   | 18.0 | surface_grip > 0.60 — damp or drier | ~2 |

### 6.4 Wear State Thresholds

Classification is based on `wear_factor = 1.0 − (wear_level × WEAR_GRIP_LOSS)`.

| State | wear_factor — Wear Grip Factor | Handling Impact |
|---|---|---|
| FRESH | ≥ 0.95 | Grip within 5% of new — no perceptible change |
| USED  | 0.85 – 0.94 | Slight exit understeer building |
| WORN  | 0.70 – 0.84 | Noticeable grip loss — car slides earlier |
| CLIFF | < 0.70 | Unpredictable grip variance — pit required |

---

## 7. Friction Coefficients

### 8.1 Friction Circle Model

| Parameter | Value | Unit | Notes |
|---|---|---|---|
| Friction model | Circular | — | Single radius — friction ellipse not used |
| peak_force radius | load × COMPOUND_BASE_GRIP | N | Radius scales with compound and current normal load |
| 45° combined penalty | 0.707× peak in each axis | — | Equal long + lat demand → 1/√2 scale factor applied |

### 8.2 Surface Friction — TrackZoneState.surface_grip Range

`surface_grip` — Surface Grip Factor — dimensionless 0.0–1.0. Multiplied into `grip_coefficient` each tick. Represents real-world tire-road friction conditions beyond compound compound choice (rubber laid down, contamination, moisture, surface type).

| surface_grip — Surface Grip Factor | Real-World Condition | Effective μ (Soft compound) |
|---|---|---|
| 1.00 | Clean dry prime asphalt — fully rubbered racing line | 1.00 |
| 0.90 | Dry asphalt — marbles or light dust off-line | 0.90 |
| 0.80 | Concrete or older abrasive surface | 0.80 |
| 0.70 | Damp surface — moisture without standing water | 0.70 |
| 0.55 | Light wet — film of water, reduced contact patch friction | 0.55 |
| 0.35 | Heavy wet — standing water, pre-aquaplane threshold | 0.35 |
| 0.00–0.20 | Aquaplane / hydroplane — aquaplane_factor overrides grip; see §8.3 | < 0.20 |

> Effective μ = `COMPOUND_BASE_GRIP[compound] × surface_grip × wear_factor`. Load sensitivity (`e_load`) further adjusts final output force but does not change μ directly.

### 8.3 Aquaplane Override

`aquaplane_factor` — Aquaplane Grip Override — dimensionless 0.0–1.0, from `WeatherState`. Applied as `(1.0 − aquaplane_factor)` multiplier on top of `surface_grip`. Distinct from surface grip because aquaplane onset is speed-dependent, not just surface-dependent.

| aquaplane_factor | Condition |
|---|---|
| 0.00 | No aquaplane — surface_grip applies unmodified |
| 0.30–0.50 | Partial aquaplane — high-speed puddles, intermediate tires marginal |
| 1.00 | Full hydroplane — tire fully lifted off surface, effective μ ≈ 0 |
