# 04 — Sensitivity Tables

## Purpose

For each key tunable parameter, show how critical outputs change as the input sweeps across its full range. Each table holds all other parameters fixed so the effect of one variable is isolated.

These tables are the numerical complement to the Causal Chain Library — the chains trace *why* a scenario unfolds; these tables answer *how much* each dial actually moves the needle.

All values are derived from the Formula Hitech Model 2 / Williams FW14 baseline established in `02A`–`02E`.

---

## How to Read

- **Fixed conditions** are listed at the top of each table.
- The **input column** (leftmost) is the variable being swept.
- **Bold rows** mark the default in-game setting.
- A `—` entry means the metric is not meaningful at that point (e.g., lockup already occurred).
- All forces in Newtons, distances in metres, speeds in km/h.

---

## Table Index

| Table | Parameter | Key Question |
|---|---|---|
| ST-01 | TC Level (0 → 12) | How much wheelspin does TC actually prevent? |
| ST-02 | EB Dial (0 → 6) | How much does engine braking add to deceleration? |
| ST-03 | Tire Wear (100% → 68%) | When does grip begin to fall, and how fast? |
| ST-04 | Fuel Load (0 → 100 kg) | How does fuel mass shift performance across a stint? |
| ST-05 | Tire Compound (Soft / Medium / Hard) | What does compound choice trade? |
| ST-06 | Brake Bias (50% → 65% front) | Where is the lockup-free window under 2.5g braking? |
| ST-07 | Power-On Differential Lock (0% → 100%) | How does lock rate control rear stability on exit? |

---

## ST-01 — TC Level: Corner Exit Wheelspin Control

**Fixed conditions:** 80 km/h · 2nd gear · 100% throttle · 0.6g lateral load · Medium compound 88% wear · 50 kg fuel (689 kg)

> Available longitudinal traction: **6,788 N** (friction circle reduced by lateral demand)
> Wheel force commanded: **7,806 N**
> Excess force: **1,018 N** (15.0% over limit)

| TC Level | Slip Threshold | Intervention Freq | Net Traction (N) | Acceleration (m/s²) | Tire Wear Rate | Crackle Character |
|---|---|---|---|---|---|---|
| 0 (off) | None | None | ~4,800 | ~7.0 | 3.0× | None |
| 3 | ~12% | ~15 Hz | ~5,800 | ~8.4 | 1.5× | Slow rhythm |
| **6 (default)** | **~8%** | **~25 Hz** | **~6,109** | **~8.9** | **1.1×** | **Moderate crackle** |
| 9 | ~5% | ~35 Hz | ~6,400 | ~9.3 | 1.0× | Rapid crackle |
| 12 | ~2% | ~50 Hz | ~6,700 | ~9.7 | 1.0× | Aggressive stutter |

**Reading the numbers:**

- TC = 0: rear tires enter deep slip (>30%). Drive force collapses to ~4,800 N — the rear is scrubbing, not driving. Oversteer risk is high.
- TC = 6 (default): manages slip at the 8% threshold — 90% of peak grip captured. Net acceleration is 27% higher than TC off.
- TC = 12: nearly zero slip, maximum traction — but constant ignition interrupts create a "strangled" throttle feel. Only useful on very worn or wet tires.
- The crackle character is a direct audio readout of TC activity — useful as an in-game cue for slip severity.

**Interaction notes:**
- Lateral load amplifies TC demand. At 0g lateral the same TC level is less active (traction limit is higher).
- Tire wear past the cliff (< 70%) drops the traction limit to ~5,143 N — TC fires constantly even on straight-line exits at TC = 6.

---

## ST-02 — EB Dial: Lift-and-Coast Deceleration Force

**Fixed conditions:** 200 km/h · 5th gear (CR = 6.290) · Mid RPM zone (~9,971 RPM) · 50 kg fuel (689 kg) · Throttle off, no brake

> F_drag at 200 km/h: **2,268 N** (fixed — speed/wing dependent, not EB-dependent)
> F_rr: **122 N** (fixed — rolling resistance, mass and μ_rr dependent)

```
F_EB = T_eb × CR × (1 − 0.13) / r_wheel
// F_EB    — Engine Braking Force — N, at-wheel resistive force during lift-off
// T_eb    — Engine Braking Torque at crank — Nm, set by EB dial and RPM zone
// CR      — Combined Gear Ratio — dimensionless, 6.290 for 5th gear
// 0.13    — Drivetrain Loss — fraction (13%)
// r_wheel — Rear Wheel Radius — m, 0.335 m
     = T_eb × 6.290 × 2.597
```

| EB Dial | T_eb (Nm) | F_EB (N) | F_drag (N) | F_rr (N) | F_total (N) | Decel (m/s²) | Decel (g) |
|---|---|---|---|---|---|---|---|
| 0 | 30 | 490 | 2,268 | 122 | 2,880 | 4.18 | 0.43 |
| 1 | 55 | 898 | 2,268 | 122 | 3,288 | 4.77 | 0.49 |
| **2 (default)** | **80** | **1,307** | **2,268** | **122** | **3,697** | **5.36** | **0.55** |
| 3 | 100 | 1,633 | 2,268 | 122 | 4,023 | 5.84 | 0.60 |
| 4 | 115 | 1,878 | 2,268 | 122 | 4,268 | 6.19 | 0.63 |
| 5 | 132 | 2,154 | 2,268 | 122 | 4,544 | 6.59 | 0.67 |
| 6 | 150 | 2,450 | 2,268 | 122 | 4,840 | 7.02 | 0.72 |

**Reading the numbers:**

- F_drag (2,268 N) is already the largest single deceleration force at 200 km/h — it cannot be removed by the driver.
- EB = 0 to EB = 6 adds 1,960 N of engine braking — nearly doubling total decel force (2,880 N → 4,840 N).
- EB = 6 vs EB = 2 (default): 31% more total deceleration force — extends the lift-and-coast zone by roughly 30–40 m at 200 km/h entry.
- F_EB scales with gear ratio. In 1st gear the same EB = 2 produces 2,281 N vs 1,307 N in 5th — 75% more force at the wheel.

**Interaction notes:**
- At lower speeds, F_drag drops (quadratic) while F_EB drops proportionally with RPM zone. Below ~100 km/h in 5th gear, RPM enters the Low-mid zone and T_eb at EB = 2 drops from 80 Nm to 64 Nm.
- High EB in lower gears creates significant rear-axle braking torque — relevant for CHAIN-04 (liftoff snap oversteer): high EB on coast ramp with power-off diff preload amplifies rotation and snap risk.

---

## ST-03 — Tire Wear: Grip Degradation

**Fixed conditions:** Medium compound · 200 km/h entry · R = 250 m (fast sweeper) · 30 kg fuel (659 kg) · Dry

> Rear normal force at 200 km/h: **5,900 N** (static 3,700 N + aero 2,200 N)
> Required centripetal force at 200 km/h, R = 250 m: **8,143 N**

```
v_max = √(μ × N_rear × R / m_rear)
// v_max   — Maximum Corner Speed — m/s (convert × 3.6 for km/h)
// μ       — Tire Friction Coefficient — dimensionless, varies with wear level
// N_rear  — Rear Axle Normal Load — N, static + aerodynamic downforce
// R       — Corner Radius — m, 250 m for a fast sweeper
// m_rear  — Rear Axle Equivalent Mass — kg, 659 × 0.572 = 377 kg
```

| Wear Level | μ | Rear Max Lateral (N) | Required (N) | Headroom | Max Corner Speed (km/h) | Feel |
|---|---|---|---|---|---|---|
| 100% (fresh) | 1.70 | 10,030 | 8,143 | +19.0% | ~222 | Sharp, planted |
| 90% | 1.65 | 9,735 | 8,143 | +16.4% | ~219 | Minor understeer tendency |
| 80% | 1.57 | 9,263 | 8,143 | +12.1% | ~213 | Noticeably more slides at limit |
| **70% (cliff threshold)** | **1.40** | **8,260** | **8,143** | **+1.4%** | **~200** | **On the edge — any disturbance causes oversteer** |
| 68% (1 lap past cliff) | 1.22–1.40* | 7,198–8,260* | 8,143 | −11.6% deficit | ~188 (best case) | Snap oversteer — unpredictable |
| 65% | 1.15–1.30* | 6,784–7,667* | 8,143 | −16.6% deficit | ~181 (best case) | Undriveable at race pace |

*μ below the cliff is **not constant** — it varies unpredictably between corners. This inconsistency is more dangerous than a constant low value.

**Reading the numbers:**

- The 100% → 80% range is a gentle, predictable slide: max corner speed drops only 9 km/h over 20% wear.
- The 80% → 70% zone is the warning region: headroom compresses from 12% to 1.4% in just 10% of wear.
- Past 70%: the 34 km/h corner speed drop from fresh to worn is almost invisible — until the snap. The car gives no warning because the front tires (at 88% wear in the same stint) still feel fine.
- **Designer note:** the cliff is where driver skill diverges from car management. A driver who pits at lap 26 (rears ~73%) gets a 19% headroom restore; one who stays out to lap 30 (rears ~65%) faces an undriveable car.

---

## ST-04 — Fuel Load: Mass Effect on Performance

**Fixed conditions:** Medium compound (fresh) · Default wing · Dry · Optimal driver inputs

> Base car mass (0 kg fuel): **639 kg**
> Rear weight distribution: **57.2%** (assumed constant — fuel tank near CG)
> Aero downforce at 200 km/h: **4,050 N total** (fixed — speed and wing dependent, not mass dependent)

```
Rear static load  = m × 0.572 × 9.81
// Rear static load — N, rear axle weight from mass × rear weight fraction × gravity
// m                — Car Mass — kg (639 + fuel kg)
// 0.572            — Rear Weight Distribution — fraction, fixed for this car
// 9.81             — Gravitational Acceleration — m/s²

Max lateral at 200 km/h = μ × (m×g + D_200)    [total car — both axles]
// D_200   — Total Aerodynamic Downforce at 200 km/h — N, approximately 4,050 N

a_lat_max = μ × (g + D_200 / m)
// a_lat_max — Maximum Lateral Acceleration — m/s² (divide by 9.81 for g)
// μ         — Tire Friction Coefficient — dimensionless
// g         — Gravitational Acceleration — 9.81 m/s²
```

| Fuel Load | Car Mass (kg) | Rear Static (N) | 0→100 km/h (s)* | a_lat_max at 200 km/h (g) | a_lat_max at 80 km/h (g) | Tire Wear Rate |
|---|---|---|---|---|---|---|
| 0 kg (empty) | 639 | 3,585 | ~3.52 | **2.80** | 1.70 | ×0.93 |
| 25 kg | 664 | 3,727 | ~3.66 | **2.76** | 1.70 | ×0.97 |
| **50 kg (default)** | **689** | **3,865** | **~3.80** | **2.72** | **1.70** | **×1.00** |
| 75 kg | 714 | 4,003 | ~3.93 | **2.68** | 1.70 | ×1.04 |
| 100 kg (full tank) | 739 | 4,143 | ~4.07 | **2.65** | 1.70 | ×1.08 |

*0→100 km/h scales proportionally with mass (traction-limited launch phase). Values relative to 689 kg baseline of ~3.80 s.

**Reading the numbers:**

- **Acceleration:** Every 25 kg of fuel costs ~0.14 s to 100 km/h — a 100 kg penalty adds ~0.55 s (14% slower).
- **High-speed corners (200 km/h, aero-loaded):** a_lat_max drops from 2.80g (empty) to 2.65g (full tank) — a 5.4% reduction. Heavier mass means the fixed downforce provides less percentage uplift.
- **Low-speed corners (80 km/h, mechanical grip):** a_lat_max = μ × g = 1.70g for **all** fuel loads. Mass cancels in the friction equation — fuel load has zero effect on mechanical grip limits.
- **Tire wear:** Heavier car loads tires more under acceleration and braking — 100 kg fuel increases wear rate ~8%. Wear cliff arrives ~2 laps earlier on a full tank than empty.
- **Practical consequence:** Q1 setup (light fuel, peak pace) vs race start setup (full fuel, compromised acceleration and aero corners) is a genuine trade-off, not just a narrative one.

---

## ST-05 — Tire Compound: Grip Baseline

**Fixed conditions:** Fresh tire (100% wear) · 200 km/h · 50 kg fuel (689 kg) · Dry track

> Rear normal at 200 km/h: **6,065 N** (static 3,865 N + aero 2,200 N)

| Compound | μ (peak) | Rear Max Lateral (N) | Max Corner Speed R=250m (km/h) | Warm-Up Laps | Cliff Threshold (wear %) | Cliff Lap (medium race pace) | Notes |
|---|---|---|---|---|---|---|---|
| Soft | 1.85 | 11,220 | ~229 | 1–2 | ~75% | ~19 | High peak grip, fast degradation |
| **Medium (default)** | **1.70** | **10,311** | **~220** | **2–3** | **~70%** | **~29** | **Balanced grip and durability** |
| Hard | 1.55 | 9,401 | ~210 | 3–5 | ~65% | ~44 | Lower peak, long durability window |

```
v_max = √(μ × N_rear × R / m_rear)
// v_max   — Maximum Corner Speed — m/s
// μ       — Tire Friction Coefficient — dimensionless
// N_rear  — Rear Axle Normal Load — N, 6,065 N at 200 km/h (static + aero)
// R       — Corner Radius — m, 250 m
// m_rear  — Rear Axle Equivalent Mass — kg, 689 × 0.572 = 394 kg
```

**Reading the numbers:**

- Soft vs Hard: 19 km/h corner speed advantage on a fresh soft tire, but the cliff arrives ~25 laps earlier — a 58-lap stint on hards vs a single-stop 29-lap medium.
- Soft compound corner speed advantage (229 vs 210 km/h) = 2.4 seconds per lap on a circuit with three high-speed sweepers.
- Hard compound warm-up (3–5 laps) risks being driven below optimal temperature window, especially in cold conditions — μ can drop to ~1.35 until temps stabilize.
- Compound × wear interaction: a fresh hard (μ=1.55) has lower peak grip than a medium at 80% wear (μ=1.57). The crossover happens around 10–15% wear.

**Interaction notes:**
- Compound selection shifts the TC ignition-cut frequency: on Soft, TC fires less often (higher traction limit); on Hard, TC is more active at the same TC level setting.
- In wet conditions, compound selection is replaced by wet/intermediate fitment — slick compounds lose ~35–45% of their μ on standing water regardless of compound type.

---

## ST-06 — Brake Bias: Lockup Balance Under 2.5g Braking

**Fixed conditions:** 200 km/h brake entry · 2.5g target deceleration · Medium compound 90% wear · 50 kg fuel (689 kg) · ABS off

> Weight transfer under 2.5g: **ΔFz = F_brake × h_CG / L = 16,889 × 0.28 / 3.15 = 1,502 N (to front)**
> - **ΔFz** — Longitudinal Weight Transfer — N, load shifted to front axle under braking
> - **h_CG** — Center of Gravity Height — m, 0.28 m above ground
> - **L** — Wheelbase — m, 3.15 m

```
N_front = static (2,893) + aero (1,850) + weight transfer (1,502) = 6,245 N
// N_front — Front Axle Dynamic Normal Load — N, sum of static weight + aero downforce + weight transfer
N_rear  = static (3,865) + aero (2,200) − weight transfer (1,502) = 4,563 N
// N_rear  — Rear Axle Dynamic Normal Load — N, rear loses load to front under braking

Max front brake force: 6,245 × 1.7 = 10,617 N
Max rear brake force:  4,563 × 1.7 =  7,757 N
Total brake force required at 2.5g: 689 × 2.5 × 9.81 = 16,889 N
```

| Bias (% Front) | F_front (N) | F_rear (N) | Front Util % | Rear Util % | Outcome |
|---|---|---|---|---|---|
| 50% | 8,445 | 8,445 | 79.5% | **108.9%** | **Rear locks — instability, spin risk** |
| 52% | 8,782 | 8,107 | 82.7% | **104.5%** | **Rear at lockup — slight rear slide** |
| 54% | 9,120 | 7,769 | 85.9% | **100.2%** | **Rear at limit — just critical** |
| 55% | 9,289 | 7,600 | 87.5% | 97.9% | Safe — rear has 2.1% headroom |
| **56% (default)** | **9,458** | **7,431** | **89.1%** | **95.8%** | **Balanced — 10.9% / 4.2% headroom** |
| 58% | 9,796 | 7,093 | 92.3% | 91.4% | Slightly more front bias — trail braking viable |
| 60% | 10,133 | 6,756 | 95.4% | 87.1% | Front near limit — front lockup possible under late panic braking |
| 62% | 10,471 | 6,418 | 98.6% | 82.7% | Front at limit — any extra input locks front |
| 65% | 10,978 | 5,911 | **103.4%** | 76.2% | **Front locks — straight-line instability** |

**Reading the numbers:**

- The lockup-free window at 2.5g from 200 km/h: **55% to 63% front** (approximately).
- Default 56% sits 1 step above the rear lockup threshold — safe margin, rear has more grip than front at this bias.
- Too rear-biased (< 55%): rear locks first → unpredictable spin on corner entry. Significantly harder to catch than front lockup.
- Too front-biased (> 63%): front locks → straight-line wash, understeer. More recoverable but braking distance increases.
- **Important caveat:** this table assumes 200 km/h entry speed. At a later brake point (e.g., 170 km/h — less aero), N_front is lower and N_rear is higher. The lockup window shifts forward — a 58–65% front bias becomes the safe zone. This is why drivers add forward bias during low-speed zone braking.

**Interaction notes:**
- Tire wear past the cliff (μ drops to ~1.22) lowers both axle limits proportionally. The *safe window* width doesn't change, but peak decelerations are lower.
- On rain tires (μ ≈ 1.0–1.2): lower grip but same axle load distribution — safe window shifts slightly because aero loading changes at lower wet-weather speeds.

---

## ST-07 — Power-On Differential Lock: Corner Exit Stability

**Fixed conditions:** Slow corner exit · 80 km/h · 1st gear · 100% throttle · 0g lateral (car has straightened) · Medium compound fresh · 50 kg fuel (689 kg)

> Wheel force (1st gear at 80 km/h): **9,406 N total**
> Rear traction limit (both wheels): **7,167 N** (straight line)
> Excess wheel force: **2,239 N** → wheelspin occurs at all lock rates

The diff does not prevent wheelspin here — it controls *how* the wheelspin distributes between the two rear wheels.

| Lock Rate | Torque Split | Yaw Moment | Drive Force Delivered | Oversteer Risk | Exit Feel |
|---|---|---|---|---|---|
| 0% (open) | Spins to weaker wheel | **High — snap risk** | ~30% of wheel force | **Very high** | Inside rear free-spins, outside stalls — no drive, snap left/right |
| 25% (light lock) | Mostly to weaker, some coupling | Medium | ~50% | High | Rear squirm under power, one-wheel-spin tendency |
| **55% (default)** | **Balanced coupling** | **Low–medium** | **~65%** | **Low** | **Both rears spin together — controlled squirm, planted feel** |
| 75% (aggressive lock) | Strong coupling, near-equal split | Low | ~65% | Very low | Both rears tied — stable, but push-straight tendency begins |
| 100% (locked) | Equal split — no slip allowed | Negligible | ~65% | None | Maximum straight-line stability, mechanical understeer on cornering |

**Reading the numbers:**

- **Open diff (0%):** on any asymmetric grip surface (one wheel on kerb, one on tarmac), the unloaded wheel absorbs all drive torque and spins freely. The loaded outer wheel gets nothing — the car has no drive and the rear steps out. This is the snap oversteer failure mode of CHAIN-01.
- **Default 55%:** enough coupling that both wheels share torque even when one slips. Drive force delivered is ~65% of wheel force — similar to locked, but without mechanical understeer.
- **Locked (100%):** removes yaw moment entirely on a straight exit. However, in a corner with residual lateral load, forcing equal wheel speeds fights car rotation — the diff acts as a mechanical brace against the desired cornering arc, generating understeer. Most useful on very fast, near-straight exits.
- **Practical range:** 45–65% covers most circuit types. Tight street circuits with slow hairpins trend toward 60–65%. High-speed circuits with power-sensitive exits trend toward 50–55%.

**Why drive force saturates at ~65%:**

Even with a locked diff, total wheel force (9,406 N) still exceeds the rear traction limit (7,167 N). Traction — not differential behavior — caps delivered force at ~7,167 N × 0.90 ≈ 6,450 N / 9,406 N = 68%. Differential control determines *where* the excess goes; it cannot eliminate wheelspin while torque demand exceeds grip.

**Interaction notes:**
- Tire wear past the cliff drops the rear traction limit to ~5,143 N → differential behavior becomes dramatically more important. An open diff at this condition delivers near-zero drive force; even 55% lock is insufficient — best response is TC level increase (ST-01) combined with partial throttle.
- Power-Off lock rate (setup separately, default 25%) governs diff behavior during lift-and-coast. Higher coast lock amplifies rotation on corner entry — the complement to CHAIN-04 (liftoff snap oversteer).
