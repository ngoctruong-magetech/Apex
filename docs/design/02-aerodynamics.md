# 02 — Aerodynamics

## Overview

The Formula Hitech Model 2 operates in the high-downforce, pre-modern-F1 aerodynamic era. Unlike contemporary F1 cars, the aero package is significant but secondary to mechanical grip — suspension, tires, and differential behavior matter more. This makes the car feel more planted and less punishing when running off the ideal racing line.

The aerodynamic model should capture: downforce building with speed, sensitivity to ride height through ground effect, and a meaningful drag penalty for high-downforce configurations.

---

## 1. Downforce Model

### Speed-Dependent Downforce

Aerodynamic downforce scales with the square of vehicle speed (v²). At low speeds, aero contributes little; at racing speeds, it significantly increases tire grip.

**Approximate downforce targets (relative to car weight):**

| Speed <!-- km/h // Kilometres per Hour — unit of vehicle speed used throughout this document --> | Downforce Level |
|---|---|
| 0–80 km/h | Minimal — mechanical grip dominates |
| 80–150 km/h | Moderate — aero starts contributing |
| 150–250 km/h | High — aero significantly loads tires |
| 250+ km/h | Maximum — tires operating well above static load |

**Implementation target:**
- The car should feel noticeably more planted and stable at high speed
- Slow-speed corners feel more reliant on mechanical grip and tire quality
- There is a perceptible transition zone where the car "settles" into the aero window

### Front / Rear Downforce Balance

Downforce is distributed between front and rear wings. The balance has a direct effect on car handling character.

| Configuration | Effect |
|---|---|
| More front wing | Reduces understeer, sharpens turn-in, risks oversteer |
| More rear wing | Adds stability, reduces oversteer, increases understeer |
| Balanced | Neutral handling baseline — default setup for the Formula Hitech |

**Implementation target:**
- Wing balance is a setup parameter, not dynamically changed mid-race
- In arcade mode, a default balanced setup is used
- In simulation mode, wing angles can be adjusted in the garage

---

## 2. Ground Effect / Ride Height Sensitivity

The underfloor of the Formula Hitech Model 2 generates significant downforce through ground effect — the venturi tunnels under the car accelerate airflow, creating a low-pressure zone that sucks the car toward the track.

### Ride Height and Downforce Relationship

- Lower ride height = more ground effect = more downforce
- Too low: risk of bottoming out, floor damage, sudden downforce loss
- Too high: reduced ground effect, less downforce, more understeer at speed

### Active Suspension Integration

The Williams FW14-style active suspension directly interacts with ground effect:
- The active system maintains a consistent, low ride height regardless of track undulations
- This is why the FW14-era cars felt so planted — the ground effect was always in its optimal window
- Without active suspension, ride height varies with speed and track bumps → inconsistent downforce

**Implementation target:**
- Ground effect should be felt as a speed-dependent increase in stability and grip
- Active suspension keeps the car in the optimal ground effect window, contributing to the "settled" feel the user described
- If active suspension is disabled (simulation mode option), the car becomes more sensitive to track bumps and ride height inconsistency

---

## 3. Drag

Drag is the aerodynamic resistance force opposing forward motion. For a high-downforce single-seater, drag is significant and directly affects top speed.

### Drag Sources

| Source | Description |
|---|---|
| Wing drag | Induced drag from downforce generation — higher wing = more drag |
| Bodywork drag | Form drag from the car's shape |
| Wheel drag | Open-wheel cars have high wheel drag due to exposed tires |

### Downforce vs. Drag Tradeoff

The core aerodynamic setup decision:

- **High downforce / high drag:** Better cornering, lower top speed — circuit-dependent (Monaco, Hungaroring)
- **Low downforce / low drag:** Higher top speed, less cornering grip — better on fast circuits (Monza, Spa)

**Implementation target:**
- Drag should be perceptible as a governor on top speed in high-downforce configurations
- The tradeoff should be meaningful but not overwhelming — arcade players should feel it without needing to manage it explicitly
- A setup screen allows drag/downforce balance to be adjusted in simulation mode
