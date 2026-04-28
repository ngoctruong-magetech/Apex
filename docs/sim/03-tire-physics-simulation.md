# 03 — Tire Physics Simulation

## Fixed Parameters

| Parameter | Value | Source |
|---|---|---|
| Car mass (50 kg fuel) | 689 kg | Parameter Registry |
| Weight distribution | 42.8% F / 57.2% R | Parameter Registry |
| Front axle static load | 2,893 N (1,447 N/tire) | Derived: 689 × 0.428 × 9.81 |
| Rear axle static load | 3,867 N (1,933 N/tire) | Derived: 689 × 0.572 × 9.81 |
| Wheel radius (front) | 0.330 m | Parameter Registry |
| Wheel radius (rear) | 0.335 m | Parameter Registry |
| Peak longitudinal slip ratio | 0.12 (12%) | Parameter Registry |
| Peak lateral slip angle | 8° | Parameter Registry |
| Wear cliff threshold | wear_level = 0.70 | Parameter Registry |
| Rear wear rate multiplier | 1.3× front | Parameter Registry |
| WEAR_GRIP_LOSS constant | 0.43 | This document |
| Load sensitivity exponent | 0.85 | This document |
**Compound base grip coefficients (defined here):**

| Compound | COMPOUND_BASE_GRIP | Relative to Soft |
|---|---|---|
| Soft | 1.00 | Reference |
| Medium | 0.92 | −8% |
| Hard | 0.82 | −18% |

**Wear accumulation rates at race pace (rear tire):**

| Compound | Rear wear/lap | Front wear/lap | Laps to cliff (rear) | Laps to cliff (front) |
|---|---|---|---|---|
| Soft | 0.070 | 0.054 | ~10 | ~13 |
| Medium | 0.039 | 0.030 | ~18 | ~23 |
| Hard | 0.023 | 0.018 | ~31 | ~39 |

Front rate = rear / 1.3. Cliff at wear_level ≥ 0.70.

---

## Core Formulas

### Longitudinal Slip Ratio

```
// ω  — Wheel Angular Velocity — rad/s, rotational speed of the wheel
// r  — Wheel Radius — m, outer radius of tire
// v  — Vehicle Speed — m/s, longitudinal speed at contact patch

SR = (ω × r − v) / max(ω × r, v)
// SR — Slip Ratio — dimensionless (0.0 = free rolling, +1.0 = full wheelspin, −1.0 = full lockup)
//      Normalized difference between tire surface speed (ω × r) and vehicle speed (v)

// SR > 0 : wheelspin (drive)
// SR < 0 : lockup (brake)
// SR = 0 : free rolling
```

### Lateral Slip Angle

```
// v_lat — Lateral Velocity at Contact Patch — m/s, sideways component of tire motion
// v_fwd — Longitudinal Velocity at Contact Patch — m/s, forward component
// δ     — Wheel Steer Angle — rad, angle the wheel is steered relative to vehicle heading

α = arctan(v_lat / v_fwd) − δ     [degrees in all tables below]
// α     — Slip Angle — degrees, angle between tire heading and actual direction of travel
//         Positive = tire points inward relative to travel direction → lateral force generated
```

### Grip Curves — Anchor Tables

Interpolate linearly between anchors. Both curves normalized: peak = 1.00.

**f_long(SR) — Longitudinal:**

| Slip Ratio | f_long | Region |
|---|---|---|
| 0.00 | 0.00 | Zero slip |
| 0.06 | 0.82 | Building — rapid rise |
| 0.12 | 1.00 | **Peak** |
| 0.20 | 0.94 | Overslip — gradual falloff |
| 0.35 | 0.78 | Lockup/wheelspin territory |
| 0.60 | 0.58 | Deep slip |
| 1.00 | 0.40 | Full lock / full spin |

**f_lat(α) — Lateral:**

| Slip Angle (°) | f_lat | Region |
|---|---|---|
| 0 | 0.00 | Straight |
| 4 | 0.78 | Linear build |
| 8 | 1.00 | **Peak** |
| 12 | 0.90 | Overslip — progressive falloff |
| 16 | 0.74 | Clear sliding |
| 20 | 0.58 | Deep slide |
| 30 | 0.38 | Extreme slip / near-spin |

### Combined Slip (Friction Circle)

```
// Raw forces from slip curves:
raw_long = load × COMPOUND_BASE_GRIP × f_long(SR)
// raw_long          — Raw Longitudinal Force — N, before friction circle clamping
// load              — Tire Normal Load — N, vertical force at contact patch
// COMPOUND_BASE_GRIP — Base Grip Coefficient — dimensionless, compound-specific peak μ
// f_long(SR)        — Longitudinal Grip Curve — dimensionless 0–1, function of Slip Ratio

raw_lat  = load × COMPOUND_BASE_GRIP × f_lat(α)
// raw_lat   — Raw Lateral Force — N, before friction circle clamping
// f_lat(α)  — Lateral Grip Curve — dimensionless 0–1, function of Slip Angle α

// Peak available in any single direction:
peak_force = load × COMPOUND_BASE_GRIP
// peak_force — Maximum Force in Any Single Direction — N, defines friction circle radius

// Friction circle clamping:
combined_mag = sqrt(raw_long² + raw_lat²)
// combined_mag — Combined Force Magnitude — N, vector sum of longitudinal and lateral demands

if combined_mag > peak_force:
    scale        = peak_force / combined_mag
    // scale    — Friction Circle Scale Factor — dimensionless, < 1 when demand exceeds circle
    long_force   = raw_long × scale
    lat_force    = raw_lat  × scale
else:
    long_force   = raw_long
    lat_force    = raw_lat
```

### Grip Coefficient Assembly

```
grip_coefficient =
    COMPOUND_BASE_GRIP[compound]     // Base Grip Coefficient — dimensionless, compound-specific peak μ
    × wear_factor                    // Wear Grip Factor — dimensionless: 1.0 − (wear_level × WEAR_GRIP_LOSS)
    × effective_grip                 // Surface Grip Factor — dimensionless, from TrackZoneState (surface, rubber, marbles, weather)
    × (1.0 − aquaplane_factor)       // Aquaplane Override Factor — dimensionless, reduces grip on standing water

// All factors ∈ [0.0, 1.0]
// Applied before multiplying by f_long / f_lat
// grip_coefficient — Assembled Tire Grip Coefficient — dimensionless, product of all above factors
```

### Wear Accumulation

```
// Per physics tick:
slip_magnitude = max(abs(SR), abs(α_rad))
// slip_magnitude  — Combined Slip Magnitude — dimensionless, larger of longitudinal SR or lateral α_rad
// SR              — Slip Ratio — dimensionless (see Longitudinal Slip Ratio formula above)
// α_rad           — Slip Angle in radians — rad (converted from degrees for this calculation)

wear_delta     = BASE_WEAR_RATE[compound]
// BASE_WEAR_RATE  — Base Wear Rate — wear units per second at reference conditions, compound-specific
               × (1.0 + slip_magnitude × SLIP_WEAR_MULT + load_norm × LOAD_WEAR_MULT)
// SLIP_WEAR_MULT  — Slip Wear Multiplier — dimensionless, amplifies wear with slip
// load_norm       — Normalized Load — dimensionless, current load / reference load
// LOAD_WEAR_MULT  — Load Wear Multiplier — dimensionless, amplifies wear with excess load

wear_level    += wear_delta × delta_time
// wear_level      — Cumulative Wear Level — dimensionless 0.0 (fresh) → 1.0+ (destroyed)
// delta_time      — Physics Timestep — s

wear_factor    = 1.0 − (wear_level × WEAR_GRIP_LOSS)   // WEAR_GRIP_LOSS = 0.43
// wear_factor     — Wear Grip Reduction Factor — dimensionless 0–1, multiplies base grip
// WEAR_GRIP_LOSS  — Wear-to-Grip Loss Constant — 0.43, maximum grip loss at full wear

// Cliff: wear_factor < 0.70 → unpredictable grip variance begins
```

### Load Sensitivity

```
// Diminishing returns model — grip coefficient falls with load above reference:
μ(F_z) = μ_ref × (F_z_ref / F_z)^0.15
// μ(F_z)  — Load-Adjusted Grip Coefficient — dimensionless, decreases as load rises above reference
// μ_ref   — Reference Grip Coefficient — dimensionless, = COMPOUND_BASE_GRIP at reference load
// F_z     — Current Normal Load — N, vertical force on tire
// F_z_ref — Reference Normal Load — N, 1,933 N (rear static at 689 kg, 57.2% rear bias)
// 0.15    — Load Sensitivity Exponent — dimensionless, governs steepness of diminishing returns

// Force output:
grip_force = F_z × μ(F_z)
           = F_z × μ_ref × (F_z_ref / F_z)^0.15
           = μ_ref × F_z_ref^0.15 × F_z^0.85
// grip_force — Achievable Grip Force — N, actual lateral or longitudinal force the tire can produce

// Reference: F_z_ref = 1,933 N (rear static), μ_ref = COMPOUND_BASE_GRIP
```

---

## Simulation A — Longitudinal Grip Curve

**Conditions:** Rear tire, static load = 1,933 N, fresh compound, dry surface.
**Formula:** `long_force = 1,933 × COMPOUND_BASE_GRIP × f_long(SR)`

| Slip Ratio | f_long | Soft Force (N) | Medium Force (N) | Hard Force (N) | Driver Feel |
|---|---|---|---|---|---|
| 0.00 | 0.00 | 0 | 0 | 0 | Coasting — no longitudinal load |
| 0.06 | 0.82 | 1,585 | 1,459 | 1,299 | Below peak — controlled brake / early throttle |
| 0.12 | 1.00 | 1,933 | 1,778 | 1,585 | **Peak** — ideal slip window |
| 0.20 | 0.94 | 1,817 | 1,672 | 1,490 | Overslip — ABS/TC activates near here |
| 0.35 | 0.78 | 1,508 | 1,387 | 1,237 | Clear lockup/wheelspin — force noticeably reduced |
| 0.60 | 0.58 | 1,121 | 1,032 | 920 | Deep slip — significant deceleration/traction loss |
| 1.00 | 0.40 | 773 | 712 | 634 | Full lock/spin — floor of the curve |

**Peak force differential:** Soft generates 1,933 N vs Hard 1,585 N — a 348 N (22%) advantage at the same load. At 300 km/h this gap represents ~2 m of braking distance per wheel.

**Curve shape note:** The 0.12→0.20 falloff is shallow (6%) — overslip is recoverable. Beyond 0.35 the drop steepens. This produces the "progressive then punishing" character described in the design doc.

---

## Simulation B — Lateral Grip Curve

**Conditions:** Rear tire, static load = 1,933 N, fresh compound, dry surface.
**Formula:** `lat_force = 1,933 × COMPOUND_BASE_GRIP × f_lat(α)`

| Slip Angle (°) | f_lat | Soft Force (N) | Medium Force (N) | Hard Force (N) | Driver Feel |
|---|---|---|---|---|---|
| 0 | 0.00 | 0 | 0 | 0 | Straight — no cornering demand |
| 4 | 0.78 | 1,508 | 1,387 | 1,237 | Turn-in — force building, linear feel |
| 8 | 1.00 | 1,933 | 1,778 | 1,585 | **Peak** — maximum cornering grip |
| 12 | 0.90 | 1,740 | 1,600 | 1,427 | Overslip — slight understeer or oversteer onset |
| 16 | 0.74 | 1,430 | 1,316 | 1,172 | Sliding — requires correction, still recoverable |
| 20 | 0.58 | 1,121 | 1,032 | 920 | Deep slide — significant driver input required |
| 30 | 0.38 | 735 | 676 | 602 | Extreme slip — near-spin or full understeer |

**Peak vs 12° (overslip) penalty:** 10% force reduction — the transition is gradual enough to be readable. Front vs rear behavior: front tires reaching 12°+ produces understeer; rear tires at 12°+ produce oversteer. Front/rear peak slip angle difference (±1–2°) governs the car's natural balance tendency.

**Compound falloff comparison at 16°:** Soft still delivers 1,430 N vs Hard 1,172 N. Soft forgives overslip more — Hard demands tighter slip angle discipline.

---

## Simulation C — Combined Slip (Friction Circle)

**Conditions:** Rear tire, static load = 1,933 N, medium compound (fresh). Peak force = 1,778 N.
**Formula:** See Core Formulas. `combined_mag = sqrt(raw_long² + raw_lat²)`. Scale when combined_mag > 1,778 N.

| Scenario | SR | α (°) | Raw Long (N) | Raw Lat (N) | Combined Mag (N) | Scale | Applied Long (N) | Applied Lat (N) | Long Loss | Lat Loss |
|---|---|---|---|---|---|---|---|---|---|---|
| Pure braking | 0.12 | 0 | 1,778 | 0 | 1,778 | 1.000 | 1,778 | 0 | 0% | — |
| Pure cornering | 0.00 | 8 | 0 | 1,778 | 1,778 | 1.000 | 0 | 1,778 | — | 0% |
| Gentle combined | 0.06 | 4 | 1,459 | 1,387 | 2,012 | 0.884 | 1,289 | 1,226 | −12% | −12% |
| Trail braking | 0.08 | 4 | 1,565 | 1,387 | 2,091 | 0.850 | 1,330 | 1,179 | −15% | −15% |
| Mid-corner power | 0.06 | 7 | 1,459 | 1,680 | 2,224 | 0.799 | 1,165 | 1,342 | −20% | −20% |
| Hard brake + corner | 0.20 | 4 | 1,671 | 1,387 | 2,172 | 0.819 | 1,369 | 1,136 | −18% | −18% |
| Peak combined | 0.12 | 8 | 1,778 | 1,778 | 2,514 | 0.707 | 1,257 | 1,257 | −29% | −29% |

**Trail braking (SR=0.08, α=4°):** 15% reduction in both. Long force 1,330 N vs 1,778 N pure braking — braking distance extends ~5 m per wheel. Lateral 1,179 N vs 1,778 N pure cornering — 34% less corner grip while trail braking. The driver must release brake as apex approaches to recover full lateral.

**Mid-corner power (SR=0.06, α=7°):** 20% reduction in both. Throttle at 7° slip angle costs 335 N of cornering force — equivalent to 11 mm of roll-induced load shift. Exceeding this causes rear step-out.

**Peak combined (SR=0.12, α=8°):** 29% reduction — physically unreachable in control. Simultaneous peak demand in both axes means both collapse to 70.7% of peak. This is the snap oversteer / instant lockup scenario. Recovery requires immediately releasing one axis.

**Scale formula intuition:** The 45° point on the friction circle (equal long/lat) produces `1/sqrt(2) = 0.707` — exactly 30% reduction in each direction.

---

## Simulation D — Compound Wear Progression

**Conditions:** Race pace, rear tire (1.3× wear multiplier applied to front rates). WEAR_GRIP_LOSS = 0.43.
**Formula:** `wear_factor = 1.0 − (wear_level × 0.43)` → `grip_coeff = COMPOUND_BASE_GRIP × wear_factor`

Cliff: `wear_factor < 0.70` (wear_level ≥ 0.698). Below this, grip variance becomes unpredictable — values shown are center estimates only.

| Lap | Soft wear_lvl | Soft grip | Soft state | Med wear_lvl | Med grip | Med state | Hard wear_lvl | Hard grip | Hard state |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.000 | 1.000 | Fresh | 0.000 | 0.920 | Fresh | 0.000 | 0.820 | Fresh |
| 1 | 0.070 | 0.970 | Fresh | 0.039 | 0.905 | Fresh | 0.023 | 0.812 | Fresh |
| 3 | 0.210 | 0.910 | Used | 0.117 | 0.874 | Fresh | 0.069 | 0.796 | Fresh |
| 5 | 0.350 | 0.850 | Worn | 0.195 | 0.843 | Used | 0.115 | 0.780 | Fresh |
| 7 | 0.490 | 0.789 | Worn | 0.273 | 0.812 | Used | 0.161 | 0.763 | Used |
| 10 | 0.700 | **0.699 ★** | **CLIFF** | 0.390 | 0.766 | Worn | 0.230 | 0.739 | Used |
| 12 | 0.840 | 0.639 | Deep cliff | 0.468 | 0.735 | Worn | 0.276 | 0.725 | Used |
| 15 | — | — | Destroyed | 0.585 | 0.689 | Worn | 0.345 | 0.699 | Used/Worn |
| 18 | — | — | — | 0.702 | **0.642 ★** | **CLIFF** | 0.414 | 0.678 | Worn |
| 20 | — | — | — | 0.780 | 0.611 | Deep cliff | 0.460 | 0.658 | Worn |
| 25 | — | — | — | — | — | — | 0.575 | 0.617 | Worn |
| 30 | — | — | — | — | — | — | 0.690 | 0.577 | Worn |
| 31 | — | — | — | — | — | — | 0.713 | **0.569 ★** | **CLIFF** |
| 35 | — | — | — | — | — | — | 0.805 | 0.536 | Deep cliff |

**★ Cliff events:**
- Soft cliff (lap 10): grip drops to 0.699 → 30% below fresh soft. Rear steps out unpredictably. Pit warning should appear lap 8–9.
- Medium cliff (lap 18): grip 0.642 → 30% below fresh medium. Both axes affected equally.
- Hard cliff (lap 31): grip 0.569 → 31% below fresh hard. Driver has maximum warning window of the three compounds.

**Rear vs front cliff timing:** Front wears 1/1.3 = 0.77× rear rate. Front cliff arrives ~3–8 laps later than rear for all compounds. Rear cliff is always the limiting factor — rear tires dictate pit stop timing.

**Crossover — Medium vs Soft:** At lap 7, medium (0.812) surpasses worn soft (0.789). If the soft was started on, the medium set mounted mid-stint will feel noticeably better immediately — a lap-by-lap strategy advantage.

**State label definitions used above:**
- Fresh: wear_factor ≥ 0.95 (grip within 5% of peak)
- Used: wear_factor 0.85–0.95
- Worn: wear_factor 0.70–0.85
- CLIFF: wear_factor < 0.70 — behavior erratic

---

## Simulation E — Load Sensitivity

**Conditions:** Medium compound, fresh. Reference load = 1,933 N (rear static).
**Formula:** `μ(F_z) = 0.92 × (1,933 / F_z)^0.15` → `grip_force = F_z × μ(F_z)`

Load varies due to: weight transfer under braking/cornering, downforce at speed, fuel mass.

| Load (N) | Load/Ref | μ factor | μ actual | Grip Force (N) | Marginal gain / 100 N load | Context |
|---|---|---|---|---|---|---|
| 500 | 0.259 | 1.225 | 1.127 | 564 | — | Inner wheel unloaded in fast corner |
| 1,000 | 0.517 | 1.104 | 1.016 | 1,016 | +90 N | Lightly loaded front under acceleration |
| 1,500 | 0.776 | 1.039 | 0.956 | 1,434 | +84 N | Front tire mid-corner, low speed |
| 1,933 | 1.000 | 1.000 | 0.920 | 1,778 | +80 N | **Rear static reference** |
| 2,500 | 1.293 | 0.962 | 0.885 | 2,213 | +77 N | Rear tire with moderate downforce |
| 3,000 | 1.552 | 0.936 | 0.861 | 2,583 | +74 N | Rear tire at 200 km/h with aero |
| 3,500 | 1.811 | 0.915 | 0.842 | 2,947 | +73 N | Rear tire at 250 km/h + weight transfer |
| 4,500 | 2.329 | 0.881 | 0.810 | 3,646 | +70 N | Rear tire at 300 km/h maximum aero load |

**Diminishing returns per 100 N:** Drops from 90 N/100 N at low load to 70 N/100 N at maximum aero load. Each additional 100 N of downforce buys progressively less grip — justifying why ride height optimization matters more than raw wing angle above a certain point.

**Aero load benefit at 300 km/h:** Rear tire load rises from 1,933 N (static) to ~4,500 N. Grip force increases from 1,778 N to 3,646 N — a 2.05× force increase for a 2.33× load increase. The nonlinearity means the car is not 2.33× harder to spin at full speed — driver inputs remain manageable.

**Load transfer penalty:** Under hard braking, front load increases to ~3,000–3,500 N (more grip) but rear unloads to ~800–1,200 N. Rear μ at 1,000 N = 1.016 but load is low — absolute rear grip force drops to ~800–1,000 N. Rear lockup risk is highest here, driving the need for brake bias ≤ 56% front.

---

## Vehicle Behavior Summary

| Event | Compound | Wear State | Load (N) | Grip Coeff | Peak Force (N) | Behavior |
|---|---|---|---|---|---|---|
| Flying lap Q1 | Soft | Fresh | 1,933 | 1.000 | 1,933 | Maximum attack window — all systems optimal |
| Race start out-lap | Soft | Fresh | 1,933 | 1.000 | 1,933 | Full grip from lap 1 — no warm-up deficit |
| Race lap 5 (soft) | Soft | Worn | 1,933 | 0.850 | 1,643 | 15% below Q — understeer on exit building |
| Race lap 9 (soft, late) | Soft | Worn | 1,933 | 0.729 | 1,409 | Cliff warning — pit now or accept variance |
| Race lap 10+ (soft cliff) | Soft | Cliff | 1,933 | < 0.699 | < 1,351 | Unpredictable — balance shifts corner to corner |
| Medium stint lap 10 | Medium | Worn | 1,933 | 0.766 | 1,481 | Consistent mid-stint — predictable if managed |
| Medium cliff (lap 18) | Medium | Cliff | 1,933 | 0.642 | 1,241 | Deep cliff — 30% below fresh soft |
| Hard fresh | Hard | Fresh | 1,933 | 0.820 | 1,585 | No warm-up deficit — compound grip available from lap 1 |
| Hard race pace (lap 15) | Hard | Used | 1,933 | 0.699 | 1,351 | Long-run balance — 28% below fresh soft but predictable |
| High-speed corner @300 km/h | Medium | Fresh | 4,500 | 0.920 | 3,646 | Massive grip vs straight — aero doubles available force |
| Trail braking (combined) | Medium | Fresh | 1,933 | 0.920 | 1,330 long / 1,179 lat | 15% friction circle penalty — release brake at apex |
| Extreme lockup (SR=1.0) | Medium | Fresh | 1,933 | 0.920 | 712 | 60% below peak — force collapses under full lock |
| Mid-corner wheelspin | Medium | Worn (lap 10) | 1,933 | 0.766 | 1,165 long / 1,342 lat | Combined slip + wear double the penalty |
