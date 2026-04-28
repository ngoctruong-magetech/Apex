# 05 — Differential Behavior

## Overview

The differential controls how torque is distributed between the two rear wheels. For the Formula Hitech Model 2, the differential behavior is a critical tuning lever that affects rotation on corner entry, rear stability on corner exit, and the car's overall balance character. Understanding and tuning the differential is one of the more advanced aspects of setting up this car correctly.

---

## 1. Differential Fundamentals

A standard open differential allows each rear wheel to rotate independently. In a performance application, this leads to power being delivered to the wheel with the least resistance — typically the inside wheel in a corner — which reduces traction and stability.

A **Limited-Slip Differential (LSD)** constrains how much the two rear wheels can rotate relative to each other, transferring torque toward the wheel with more grip.

The Formula Hitech Model 2 uses a **mechanical LSD** — no electronics — with configurable ramp angles for acceleration and deceleration phases.

---

## 2. Power-On Differential (Acceleration Phase)

The power-on diff setting controls how locked the differential is when the driver applies throttle.

### Lock Rate Under Acceleration

| Setting | Behavior | Effect |
|---|---|---|
| High lock (aggressive) | Both rear wheels forced to rotate together | High rear stability, strong straight-line traction, reduced rotation |
| Medium lock (balanced) | Moderate torque transfer between wheels | Balanced traction and rotation — default setup |
| Low lock (open) | Wheels rotate more independently | More rotation available, risk of inside wheel spinning on exit |

### Effect on Corner Exit

- **High lock:** The car pushes straight on exit — understeer tendency, but very planted
- **Low lock:** The car rotates more — oversteer risk, but faster if controlled correctly
- **Optimal:** A lock rate that provides enough stability for the V10's power delivery while allowing the car to rotate

### Interaction with Snap Oversteer

- A very open diff under power amplifies snap oversteer — the inside wheel spins, the outside wheel grips, and the car rotates violently
- A locked diff suppresses snap oversteer on throttle — the rear is tied together and less likely to rotate under power

**Implementation target:**
- Power-on diff should feel like a stability control — higher lock equals more planted exits
- The player should be able to feel when the diff is working: a slight straightening of the car's trajectory as the diff bites
- In arcade mode, a medium lock is applied; simulation mode allows adjustment

---

## 3. Power-Off Differential (Deceleration / Engine Braking Phase)

The power-off diff setting controls the differential under engine braking — when the driver lifts off the throttle or trail-brakes into a corner.

### Trailing Throttle Oversteer

When the driver lifts off mid-corner, engine braking loads the rear wheels unevenly:
- The differential behavior determines how this load is transferred
- A **locked** power-off diff transmits engine braking evenly to both rear wheels → stable, mild rotation increase
- An **open** power-off diff allows one wheel to decelerate faster than the other → pronounced trailing throttle oversteer (snap)

### Rotation Tool

Skilled drivers use trailing throttle oversteer deliberately:
- Lifting gently mid-corner rotates the rear slightly, tightening the line
- This "rotation on lift" technique is a key handling tool for the Formula Hitech Model 2

**Implementation target:**
- Power-off diff behavior should feel distinct from power-on — the car's rear response on lift is a different sensation
- Trailing throttle oversteer should feel natural and controllable, not a trap
- A tight power-off setting (more open) allows drivers to use lift for rotation; a loose setting (more locked) is more stable

---

## 4. Ramp Angles

The LSD uses mechanical ramp angles to control lock-up rate. The ramp angle determines how aggressively the diff locks in response to torque difference between the two rear wheels.

| Ramp Angle | Effect |
|---|---|
| Steep (low degree) | Quick, aggressive lock-up — snappy response |
| Shallow (high degree) | Gradual, progressive lock-up — smooth response |

**Power ramp and coast ramp can be set independently:**
- **Power ramp:** Controls acceleration lock-up aggressiveness
- **Coast ramp:** Controls deceleration/lift-off lock-up aggressiveness

**Implementation target:**
- Ramp angles are a simulation-mode setup parameter
- In arcade mode, a pre-tuned set of ramps is used that matches the default Formula Hitech Model 2 feel
- Aggressive power ramp = decisive, planted exits; aggressive coast ramp = strong rotation on lift

---

## 5. Preload

Differential preload is a constant torque applied to the LSD regardless of power input. It keeps the diff slightly loaded at all times.

### Effect of Preload

| Preload Level | Effect |
|---|---|
| High preload | Diff always slightly locked — stable, more resistant to rotation |
| Low preload | Diff responds more purely to power input — more rotation possible |

- High preload helps stability in long, fast corners where maintaining a constant attitude is critical
- Low preload is preferred for technical, slow circuits where rotation on entry and exit is more valuable

**Implementation target:**
- Preload is a subtle tuning parameter — its effect should be perceptible but not dramatic
- It represents the "baseline character" of the differential before driver input changes the loading
