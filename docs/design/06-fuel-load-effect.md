# 06 — Fuel Load Effect

## Overview

At the start of a race, the Formula Hitech Model 2 carries a full fuel load. This additional mass — sitting in the fuel cell behind the driver — affects the car's weight, balance, braking distance, and handling character throughout the race. As fuel burns off, the car progressively becomes lighter, faster, and more responsive. Managing this transition is part of the strategic and physical challenge of a race stint.

---

## 1. Fuel Mass & Weight Distribution

### Fuel Load Parameters

| Parameter | Value (Approximate) |
|---|---|
| Full fuel load | ~80–100 kg <!-- kg // Kilograms — SI unit of mass; fuel load measured by weight --> |
| Fuel consumption rate | ~2.5–3.5 kg per lap (circuit dependent) |
| End-of-race fuel reserve | ~5–10 kg |

### Weight Distribution Effect

- The fuel cell is located centrally, behind the driver — a deliberately neutral position
- However, the added mass increases total car weight, shifting the car's dynamic responses
- At full fuel, the car is approximately 30–35% heavier than at minimum fuel weight
- The car's center of gravity shifts marginally rearward with a full tank due to cell positioning

**Implementation target:**
- Full fuel load should be immediately noticeable on the first lap — the car feels sluggish and resistant to direction changes
- As fuel burns off, each stint should feel progressively more alive — a reward for reaching the end of a stint cleanly

---

## 2. Effect on Braking

### Longer Braking Distances

The primary felt effect of high fuel load is extended braking distances:
- More mass requires more force to decelerate
- The same braking point used on an empty tank will result in arriving at the apex too fast on a full tank
- Drivers must brake earlier and more gradually at the start of a race

### Brake Bias Adjustment

With more weight over the rear (full fuel), the rear tires handle more load:
- This can allow slightly more rear brake bias without risking lockup
- As fuel burns and the rear lightens, brake bias may need adjusting toward more front
- In simulation mode, this is a manual mid-race adjustment
- In arcade mode, bias adapts automatically based on estimated fuel level

**Implementation target:**
- Braking zones should feel meaningfully longer at full fuel — a perceptible difference from the end of a stint
- The car should feel more planted and less twitchy under braking at full fuel (the mass adds stability)
- Over-braking at full fuel should feel like carrying the car into the corner, not a sudden snap

---

## 3. Effect on Cornering

### Understeer Tendency at High Fuel

Additional mass increases inertia — the car resists direction changes more:
- Slow-speed corners require more steering input to achieve the same rotation
- The car tends toward understeer, particularly in tight, low-speed sections
- High-speed corners are less affected — aerodynamic downforce dominates at speed

### Weight Transfer Amplification

More mass means more weight transfer under the same lateral forces:
- Body roll is more pronounced at full fuel
- The active suspension works harder to maintain ride height and body attitude
- Despite the suspension's efforts, the car feels heavier and less sharp in direction changes

**Implementation target:**
- Full-fuel understeer should feel like the car is reluctant to turn — not unmanageable, but clearly different from empty tank
- The active suspension should partially mitigate the feel — the car never wallows, but the resistance is there

---

## 4. Handling Shift Across a Stint

The transformation from full fuel to low fuel is one of the most satisfying progressions in the game.

### Stint Progression

| Stint Phase | Fuel Level | Car Feel |
|---|---|---|
| Lap 1–3 | Full (100%) | Heavy, resistant, slightly understeering, longer braking |
| Lap 4–10 | Medium-high (75–90%) | Settling — car starts to feel more natural |
| Lap 11–20 | Medium (50–75%) | Handling approaches baseline — more responsive |
| Lap 21–30 | Low-medium (25–50%) | Car feeling sharp, more rotation available |
| Final laps | Near-empty (<25%) | Maximum responsiveness — the car at its lightest and most alive |

**Implementation target:**
- The handling shift should be gradual and continuous — not a step change at specific fuel percentages
- Players should feel rewarded for staying on track — the car gets better as the stint progresses
- The contrast between lap 1 and the final lap should be dramatic — like driving a different setup
- Lap time improvement from fuel burn should be perceptible: approximately 0.05–0.1 seconds per 10 kg of fuel burned

---

## 5. Strategic Implications

In race mode, fuel load interacts with tire strategy:
- Starting on softs at high fuel load stresses the tires heavily — wear is accelerated by the additional mass
- Starting on mediums or hards with high fuel is safer for tire longevity
- As fuel burns, softer compounds become viable even in the latter stages

**Implementation target:**
- Fuel-tire interaction should be part of the strategic layer — not just a handling consideration
- The game should surface fuel level information clearly so players can anticipate the handling shift
