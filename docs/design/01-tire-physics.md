# 01 — Tire Physics

## Overview

Tires are the single most important physics system in the game. Every other system — aerodynamics, suspension, powertrain — ultimately expresses itself through the four contact patches. Getting the tire model right determines whether the car feels honest and rewarding or frustrating and arbitrary.

The tire model targets the feel of Pirelli-spec slick tires as experienced in the Formula Hitech Model 2: responsive, with a clear degradation curve and a punishing but readable overload threshold.

---

## 1. Grip Model

### Longitudinal Slip (Acceleration & Braking)

Longitudinal slip describes the difference between wheel rotational speed and actual vehicle speed along the car's forward axis.

- **Under braking:** if wheel rotation slows faster than the car decelerates, slip increases → grip peaks then drops sharply (lockup)
- **Under acceleration:** if wheel spins faster than vehicle speed, slip increases → traction loss, wheelspin

**Implementation target:**
- Grip rises steeply from 0% slip to a peak slip ratio (~10–15%)
- Beyond peak, grip falls off — lockup or wheelspin feels progressive, not instant
- The falloff curve should be gradual enough for the player to feel and recover from

### Lateral Slip (Cornering)

Lateral slip angle is the difference between the direction the wheel is pointing and the direction it is actually traveling.

- At low slip angles: grip increases with slip angle (building cornering force)
- At the peak slip angle (~6–10°): maximum lateral grip
- Beyond peak: tire overloads, grip drops — oversteer or understeer develops

**Implementation target:**
- Slip angle peak should feel reachable through driver input
- Over the limit should be recoverable, not a cliff edge — especially important for the snap oversteer characteristic of this car class
- Front and rear tires have different peak slip angles, creating the car's natural balance tendency

### Combined Slip

When the tire is simultaneously generating longitudinal and lateral forces, both are reduced. This is the "friction circle" or "friction ellipse" model.

- Hard braking while turning = reduced cornering grip
- Aggressive throttle in a corner = reduced traction
- The player must balance inputs — this is the core skill expression of the physics model

**Implementation target:**
- Combined slip should feel intuitive: trail braking into a corner reduces front grip, rewarding smooth release
- Throttle on exit should be progressive — laying power too early steps the rear out naturally

---

## 2. Tire Wear & Degradation

Tires degrade over time based on accumulated stress. Degradation affects peak grip and the consistency of the grip curve.

### Wear Factors

| Factor | Effect |
|---|---|
| Slip rate (spin/lock) | Highest wear contribution — abrasive scrubbing |
| Lateral load (cornering G) | Shoulder wear, affects lateral grip |
| Vertical load (speed, downforce) | Accelerates overall wear |
| Time on track | Baseline thermal/mechanical wear |

### Degradation States

| State | Grip Level | Feel |
|---|---|---|
| Fresh | 100% | Sharp, responsive, predictable |
| Used | 85–95% | Slight increase in understeer on exit |
| Worn | 70–85% | Noticeable grip loss, car slides earlier |
| Cliffed | <70% | Sudden, unpredictable grip loss — tires must be pitted |

**Implementation target:**
- Wear should be visible in handling before it becomes critical
- The "cliff" state should be dramatic but telegraphed — the player gets 1–2 laps of warning
- Rear tires wear faster than fronts on this car due to power-on stress at exit

---

## 3. Compound Types

Five compounds available across two categories: dry slicks and wet-weather tires.

### Dry Slicks

| Compound | Grip Level | Wear Rate | Optimal Window |
|---|---|---|---|
| Soft   | High     | Fast     | Qualifying, short stints |
| Medium | Moderate | Moderate | Standard race compound |
| Hard   | Lower    | Slow     | Long stints, high-temperature tracks |

### Wet-Weather Tires

Wet-weather tires use circumferential and lateral grooves to channel standing water away from the contact patch, reducing aquaplaning risk and maintaining grip on wet surfaces. The tradeoff is reduced dry grip — grooves reduce the contact patch area available on clean asphalt.

| Compound | Grip Level (wet) | Optimal Window | Dry Mismatch Penalty |
|---|---|---|---|
| Inter (Intermediate) | High in damp–light wet | Damp track, transitional conditions | Heavy wear — unsuitable beyond ~6 laps on dry |
| Wet (Full Wet) | Very high in moderate–heavy rain | Moderate to heavy rain, standing water | Catastrophic wear — cliff reached within ~2 laps on dry |

### Compound Behavior

- **Soft:** Very high initial grip, but degrades quickly — the cliff arrives early
- **Medium:** Balanced — most consistent across a stint
- **Hard:** Requires more laps to reach optimal performance but sustains it longer
- **Inter:** Best in transitional phase — outperforms slicks in wet, faster than Full Wet on a drying track; severely penalized on dry asphalt through rapid wear
- **Wet:** Maximum grip in standing water; completely unsuitable on dry — rubber ablates within 2 laps, the car becomes progressively undriveable

**Implementation target:**
- Compound choice should meaningfully affect race strategy
- The difference between fresh softs and worn softs should be dramatic and felt
- Hard tires should feel slightly wooden on cold laps, coming alive after 2–3 warm-up laps
- Driving Inter or Wet on a dry track should feel immediately wrong — rising tire noise, increasing instability, the car getting worse each lap
- Compound mismatch direction matters: slicks in heavy rain = survival mode; wets in dry = disintegrating tires

---

## 4. Load Sensitivity

Load Sensitivity describes how a tire's grip efficiency decreases as the weight pressing down on it increases. Adding more vertical load does produce more grip in absolute terms — but not proportionally. Each additional unit of load returns less grip than the one before it.

This matters constantly during a lap: every time the car brakes, accelerates, or corners, weight shifts between tires, and the total grip available to the car changes as a result.

### The Core Relationship

```
F_grip = μ(Fz) × Fz

F_grip   // Grip Force — the maximum force the tire can generate before slipping (Newtons)
μ(Fz)    // Grip Coefficient — the efficiency of the tire; decreases as Fz rises (dimensionless ratio)
Fz       // Vertical Load — the downward force pressing the tire into the road surface (Newtons)
```

As `Fz` (vertical load) rises, `μ(Fz)` (grip coefficient) falls. The tire generates more grip in total — but less grip per unit of load applied.

### Why the Relationship Is Sub-Linear

The contact patch has physical limits. Under higher loads the rubber deforms more, heat builds faster, and the molecular bond between rubber and asphalt saturates. The tire cannot convert extra load into proportional grip — the returns diminish.

### Illustrative Example

| Fz — Vertical Load | μ — Grip Coefficient | F_grip — Maximum Grip Force | Grip gained vs. previous row |
|---|---|---|---|
| 1,000 N | 2.0 | 2,000 N | baseline |
| 2,000 N | 1.8 | 3,600 N | +80% grip for +100% load |
| 4,000 N | 1.5 | 6,000 N | +67% grip for +100% load |
| 8,000 N | 1.2 | 9,600 N | +60% grip for +100% load |

Each doubling of load produces less than a doubling of grip. The gap between load increase and grip return widens at higher loads.

### What Changes the Grip Coefficient

The grip coefficient is not fixed — it shifts based on how far the current load is from the **nominal load** (the load the compound was designed and calibrated for):

```
dfz = (Fz − Fz0) / Fz0

dfz    // Normalized Load Deviation — how far the current load is from the tire's design load (dimensionless)
Fz     // Current Vertical Load — the actual force pressing the tire into the road at this moment (Newtons)
Fz0    // Nominal Load — the vertical load the tire compound was designed and rated for (Newtons)
```

- When `Fz > Fz0`: the tire is **overloaded** — grip coefficient drops, the tire is less efficient than designed
- When `Fz < Fz0`: the tire is **underloaded** — grip coefficient also drops slightly, since the contact patch is not fully engaged
- When `Fz = Fz0`: the tire operates at its **design point** — grip coefficient is at its rated maximum

### Gameplay Consequences

**Weight Transfer Always Costs Total Grip**
In every corner, braking, or acceleration event, load shifts from one axle or side to the other. The tire gaining load improves — but by less than the tire losing load degrades. The net result is that the total grip available to the car always drops when weight transfers. Smooth, progressive inputs minimize weight transfer and preserve total grip; aggressive, lurching inputs throw grip away.

**Downforce Has Diminishing Returns**
Higher speed generates more aerodynamic downforce, pushing Fz upward on all four tires. Because of load sensitivity, the resulting grip increase is sub-linear with speed. The car gets faster in corners — but each additional unit of speed returns less additional grip than the last.

**Heavy Fuel Load at Race Start**
A full fuel load adds significant mass to the car, pushing all four tires above their Fz0 (nominal load). The grip coefficient drops across the board: the car understeers more, requires earlier braking, and feels heavier and slower to respond. This effect eases naturally lap by lap as fuel burns off.

**Implementation target:**
- Weight transfer should feel costly — smooth inputs should reward the player with noticeably more total grip than aggressive, lurching inputs
- Downforce benefit should feel like confidence and stability, not unlimited grip — the car gets faster at speed, but there is still a limit
- Fuel-heavy laps should feel meaningfully different from fuel-light laps in balance, braking distance, and corner entry responsiveness

