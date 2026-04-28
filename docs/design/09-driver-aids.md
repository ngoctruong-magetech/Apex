# 09 — Driver Aids

## Overview

Driver aids are electronic systems that assist the driver in managing the car's limits. In the Formula Hitech Model 2's era — the early 1990s — many of these aids were not only legal but highly sophisticated. The Williams FW14 ran traction control, ABS, and active suspension simultaneously, making it one of the most technologically assisted racing cars of its time.

In this game, driver aids serve a dual purpose: they are **historically accurate** for this car class, and they are the **primary accessibility layer** that allows the game to scale from beginner to expert.

---

## 1. ABS (Anti-Lock Braking System)

### Real-World Context
ABS was legal in Formula 1 until 1994. The Williams FW14 used it. The system prevents wheel lockup under braking by rapidly pulsing brake pressure when it detects wheel deceleration exceeding tire grip.

### System Behavior

| ABS State | Effect |
|---|---|
| Off | Lockup possible — driver must modulate brake pressure manually |
| Low | Mild intervention — allows slight wheel lock before correcting |
| Medium | Standard intervention — prevents lockup above a threshold |
| High | Aggressive intervention — near-zero risk of lockup |

### Feel with ABS Active

- Braking becomes more consistent — the driver can brake later with confidence
- Pedal feedback under ABS activation: rapid pulsing sensation
- ABS reduces braking performance slightly compared to perfect manual threshold braking — the system is conservative
- Trail braking into corners becomes more accessible with ABS — the system prevents the front from locking mid-corner

### Feel without ABS (Off)

- Front lockup: steering goes light, car runs wide — distinctive smoke and vibration
- Rear lockup: rear steps out — risk of spin
- Perfect threshold braking is faster than ABS, but requires precise pedal control

**Implementation target:**
- ABS intervention should feel mechanical — a pulsing or buzzing sensation in the pedal
- Disabling ABS should create a perceptibly higher skill floor for braking
- At lower ABS settings, the driver can still cause brief lockups on extreme inputs — the system is not a magic wall

---

## 2. Traction Control (TC)

### Real-World Context
Traction control was legal in Formula 1 until 2008. The Williams FW14's TC was remarkably sophisticated — it could manage individual wheel spin with very fine resolution. For the game's purposes, a simplified but physically grounded TC model is used.

### System Behavior

| TC Level | Intervention Style | Effect |
|---|---|---|
| Off | None | Full wheelspin possible — driver manages throttle entirely |
| Low | Mild cut | Allows slight wheelspin, then intervenes — sporty feel |
| Medium | Moderate cut | Prevents significant wheelspin — balanced |
| High | Aggressive cut | Near-zero wheelspin — maximum stability |

### TC Intervention Method

Traction control works by briefly cutting engine ignition (or reducing throttle) when rear wheel speed exceeds front wheel speed by a set threshold.

- **Low TC:** The cut threshold is high — the car can spin up a little before TC acts
- **High TC:** The cut threshold is very low — TC acts at the first sign of wheelspin

### Feel with TC Active

- Corner exits feel planted and consistent
- TC activation produces a characteristic stutter or hesitation as ignition cuts briefly
- High TC slightly reduces acceleration performance — you lose some power to gain stability
- The characteristic V10 "crackle" on TC cuts is an important audio/feel cue

### Feel without TC (Off)

- Corner exit is the primary challenge — throttle management is the key skill
- Snap oversteer becomes possible on fast exits — reward for smoothness
- The car feels more alive and reactive — every throttle input is directly felt

**Implementation target:**
- TC activation should be audible and felt — the engine stutters briefly, the acceleration hesitates
- With TC fully off, corner exits should feel genuinely demanding — the V10 is always looking for an excuse to spin the rears
- The difference between TC high and TC off should be dramatic in corner exit confidence and speed

---

## 3. Stability Assist

Stability assist is a game-specific aid not tied to a specific real-world system. It provides a broad safety net against snap oversteer and spin.

### Behavior

- Monitors the difference between the car's heading and direction of travel (slip angle)
- When a spin is detected as imminent, the system applies light individual braking or reduces throttle to restore alignment
- Unlike TC (which manages longitudinal wheelspin) or ABS (which manages braking lockup), stability assist catches lateral instability

| Level | Intervention |
|---|---|
| Off | No lateral intervention — natural physics |
| Low | Catches extreme spin events only — does not prevent natural oversteer |
| High | Aggressive — significantly reduces snap oversteer chance |

**Implementation target:**
- Stability assist is the primary "beginner safety net" aid
- With stability assist high, the car should feel almost spin-proof — confidence for new players
- With stability assist off, the car behaves as the physics model dictates — full simulation feel

---

## 4. Brake Bias Assist

An arcade-specific aid that automatically adjusts brake bias based on speed, fuel load, and tire condition.

- Eliminates the need for the player to manually manage front/rear brake balance
- Actively prevents both front lockup (too much front) and rear lockup (too much rear) by adjusting distribution
- Provides a near-optimal bias for all conditions without driver input

**Implementation target:**
- This aid should be invisible when active — the player simply does not experience lockup from bias errors
- When disabled, brake bias becomes a manual setup and in-race adjustment (simulation mode)

---

## 5. Aid Preset Profiles

To make the aid system accessible without being overwhelming, three preset profiles are available:

| Profile | ABS <!-- ABS // Anti-Lock Braking System — prevents wheel lockup under braking --> | TC <!-- TC // Traction Control — prevents rear wheelspin under acceleration --> | Stability | Brake Bias |
|---|---|---|---|---|
| Full Aids (Arcade) | High | High | High | Auto |
| Intermediate | Medium | Medium | Low | Auto |
| Simulation | Off | Off | Off | Manual |

Players can also customize individual aid levels independently for a tailored experience.

**Implementation target:**
- Profile selection should be presented at game start and easily accessible in-race
- The default profile should be "Intermediate" — accessible but with some skill expression
- Switching profiles mid-race should be allowed but not retroactively change past lap times
