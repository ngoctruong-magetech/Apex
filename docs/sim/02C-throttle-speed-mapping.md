# 02C — Throttle-to-Speed Mapping

## Purpose

At throttle levels 25% / 50% / 75% / 100% in each gear: what steady-state speed does the car reach, and how long does it take to get there?

---

## Baseline Parameters

| Parameter | Value |
|---|---|
| Car mass (default setup) | 689 kg |
| Drag constant `k` = ½ × ρ × CdA | 0.735 N/(m/s)² |
| Peak wheel force per gear | From `02B-per-gear-performance.md` |
| Rev limit speed per gear | From `02B-per-gear-performance.md` |

**Model note:** Throttle position is modelled as a linear multiplier on peak wheel force. This is accurate in the 9,000–14,500 RPM power band. At lower RPM (below power band entry), actual torque is lower than this model predicts — the model slightly overestimates available force in those cases.

---

## Method

**Steady-state speed** occurs when driving force = aerodynamic drag:

```
(throttle%) × F_wheel_peak(gear) = k × v²
// throttle%     — Throttle Position — %, fraction of peak wheel force commanded
// F_wheel_peak  — Peak Wheel Force — N, maximum drive force in gear at peak engine torque
// k             — Drag Constant — N/(m/s)², = ½ × ρ × CdA = 0.735
// v             — Steady-State Speed — m/s

v_ss = √[ (throttle%) × F_wheel_peak / k ]
// v_ss          — Steady-State Speed — m/s, where drive force equals drag force
```

**Rev limit check:** If `v_ss > v_rev_limit(gear)`, the car hits the rev limiter before reaching steady state. In that case, the car is **rev-limited** — it shifts up rather than stabilising.

---

## Throttle × Gear → Steady-State Speed Matrix

| | Gear 1 | Gear 2 | Gear 3 | Gear 4 | Gear 5 | Gear 6 |
|---|---|---|---|---|---|---|
| **Rev limit speed** | 167 km/h | 195 km/h | 228 km/h | 263 km/h | 291 km/h | ~308 km/h † |
| **100% throttle** | Rev-ltd 167 | Rev-ltd 195 | Rev-ltd 228 | Rev-ltd 263 | Rev-ltd 291 | **~308 km/h** |
| **75% throttle** | Rev-ltd 167 | Rev-ltd 195 | Rev-ltd 228 | Rev-ltd 263 | **288 km/h** | **274 km/h** |
| **50% throttle** | Rev-ltd 167 | Rev-ltd 195 | Rev-ltd 228 | **248 km/h** | **235 km/h** | **224 km/h** |
| **25% throttle** | Rev-ltd 167 | Rev-ltd 195 | **188 km/h** | **175 km/h** | **167 km/h** | **158 km/h** |

> † 6th gear at 100% is **drag-limited** (not rev-limited). The rev ceiling in 6th is 323 km/h, but aerodynamic drag balances available power at ~308 km/h. The car approaches 308 km/h asymptotically.

---

## Detailed Calculations

### Formula used for each cell

`v_ss (m/s) = √[ (T/100) × F_peak(gear) / 0.735 ]`  
`v_ss (km/h) = v_ss(m/s) × 3.6`

Then check: if `v_ss > v_rev_limit(gear)` → **Rev limited**.

| Throttle | Gear | F_peak (N) | T × F_peak | v_ss (m/s) | v_ss (km/h) | Rev limit? | Reported value |
|---|---|---|---|---|---|---|---|
| 100% | 1st | 10,980 | 10,980 | 122.2 | 440 | Yes (167) | Rev-ltd 167 |
| 100% | 2nd | 9,391 | 9,391 | 113.0 | 407 | Yes (195) | Rev-ltd 195 |
| 100% | 3rd | 8,043 | 8,043 | 104.6 | 377 | Yes (228) | Rev-ltd 228 |
| 100% | 4th | 6,967 | 6,967 | 97.4 | 351 | Yes (263) | Rev-ltd 263 |
| 100% | 5th | 6,292 | 6,292 | 92.4 | 333 | Yes (291) | Rev-ltd 291 |
| 100% | 6th | 5,681 | 5,681 | 87.9 | **317** | No (rev at 323) | **~308** (drag-ltd) |
| 75% | 4th | 6,967 | 5,225 | 84.3 | 303 | Yes (263) | Rev-ltd 263 |
| 75% | 5th | 6,292 | 4,719 | 80.1 | **288** | No | **288 km/h** |
| 75% | 6th | 5,681 | 4,261 | 76.1 | **274** | No | **274 km/h** |
| 50% | 3rd | 8,043 | 4,022 | 73.9 | 266 | Yes (228) | Rev-ltd 228 |
| 50% | 4th | 6,967 | 3,484 | 68.8 | **248** | No | **248 km/h** |
| 50% | 5th | 6,292 | 3,146 | 65.4 | **235** | No | **235 km/h** |
| 50% | 6th | 5,681 | 2,841 | 62.1 | **224** | No | **224 km/h** |
| 25% | 2nd | 9,391 | 2,348 | 56.5 | 203 | Yes (195) | Rev-ltd 195 |
| 25% | 3rd | 8,043 | 2,011 | 52.3 | **188** | No | **188 km/h** |
| 25% | 4th | 6,967 | 1,742 | 48.7 | **175** | No | **175 km/h** |
| 25% | 5th | 6,292 | 1,573 | 46.2 | **167** | No | **167 km/h** |
| 25% | 6th | 5,681 | 1,420 | 43.9 | **158** | No | **158 km/h** |

---

## Key Findings

### Finding 1 — Gears 1 and 2 are always rev-limited at any throttle

Even at 25% throttle, gears 1 and 2 drive enough wheel force to hit the rev limiter before drag can balance it. There is **no steady-state speed in 1st or 2nd gear** — the car always accelerates to the rev ceiling.

### Finding 2 — 3rd gear is rev-limited at ≥50% throttle

3rd gear has a steady-state equilibrium only at 25% throttle (188 km/h). At any higher throttle level, the car accelerates through 3rd to the rev limit (228 km/h) and shifts.

### Finding 3 — 4th gear is the first gear with genuine partial-throttle equilibrium

At 50% throttle (248 km/h) and 25% throttle (175 km/h), the car can hold a stable speed in 4th. This is the first gear where throttle becomes a meaningful speed-hold tool.

### Finding 4 — 6th gear is the constant-speed gear

6th gear provides steady-state speeds across all throttle levels:
- 25%: 158 km/h (motorway cruising feel)
- 50%: 224 km/h (high-speed corner maintenance)
- 75%: 274 km/h (long straight partial pull)
- 100%: ~308 km/h (maximum speed asymptote)

---

## Time to Reach Steady State

### Method

From a given starting speed `v_0` at throttle T in gear G, the time to reach 95% of steady-state speed is estimated from average net force.

`a_avg ≈ [ (T × F_peak − k × v_mid²) ] / m`
`// a_avg  — Average Acceleration — m/s², estimated net force divided by mass`
`// T      — Throttle Fraction — dimensionless 0–1 (throttle% ÷ 100)`
`// F_peak — Peak Wheel Force — N, at peak engine torque for the gear`
`// k      — Drag Constant — N/(m/s)², = 0.735`
`// v_mid  — Midpoint Speed — m/s, midpoint between start and 95% of steady-state`
`// m      — Car Mass — kg`
where `v_mid = (v_0 + 0.95 × v_ss) / 2`
`// v_0    — Initial Speed — m/s`
`// v_ss   — Steady-State Speed — m/s`

### 6th Gear — Time from 250 km/h to Steady State at Each Throttle Level

| Throttle | Target v_ss | Speed gain | Avg net force | Avg accel | Time |
|---|---|---|---|---|---|
| 100% | 308 km/h | 58 km/h = 16.1 m/s | ~760 N | 1.10 m/s² | **~15 s** |
| 75% | 274 km/h | 24 km/h = 6.7 m/s | ~900 N | 1.31 m/s² | **~5 s** |
| 50% | 224 km/h | — (above 250) | — | — | Already past |
| 25% | 158 km/h | — (above 250) | — | — | Already past |

> For 50% and 25% throttle, starting from 250 km/h means the car is *above* steady state. It decelerates (coasts) toward the equilibrium. These are deceleration-to-equilibrium scenarios, not acceleration.

### 6th Gear — Coasting from 250 km/h to Steady State at Partial Throttle

When the driver reduces throttle mid-straight from a high speed, drag exceeds drive force and the car decelerates toward the new equilibrium:

| Throttle | Target v_ss | Speed shed | Avg drag excess | Avg decel | Coast time |
|---|---|---|---|---|---|
| 50% | 224 km/h | 26 km/h = 7.2 m/s | ~850 N | 1.23 m/s² | **~6 s** |
| 25% | 158 km/h | 92 km/h = 25.6 m/s | ~2,100 N avg | 3.05 m/s² | **~8 s** |

---

## Throttle Feel Implications (Game Design)

| Observation | Game Design Target |
|---|---|
| Gears 1–2 always rev-limited → no partial-throttle hold | Any throttle reduction in gears 1–2 causes engine braking only, not a lower stable speed |
| 4th gear is first with stable partial-throttle speed | 4th is the "constant-speed corner" gear for mid-speed corners |
| 6th gear takes ~15 s to reach top speed from 250 km/h | Long straights (>1 km) are required to reach maximum speed — short straights never see 308 km/h |
| 75% throttle in 5th = 288 km/h | Drivers can "manage" straights by not fully committing to 100% — fuel economy trade |
| Dropping to 25% in 6th from high speed takes ~8 s to settle | Throttle lift mid-straight causes slow, progressive deceleration — not a sharp response |
