# 03 — Car Dynamics & Balance

## Overview

Car dynamics describes how the vehicle responds to driver inputs and external forces — how weight shifts, how it rotates, how it recovers. For the Formula Hitech Model 2, the defining dynamic trait is a car that is stable and confidence-inspiring in normal operation, but which can snap into oversteer suddenly if pushed past its limits. The active suspension plays a critical role in making the car feel planted and consistent.

---

## 1. Weight Transfer

Weight transfer is the redistribution of the car's mass in response to acceleration, braking, and cornering forces. It directly affects which tires are loaded and how much grip they generate.

### Longitudinal Weight Transfer (Pitch Axis)

**Under braking:**
- Weight transfers forward → front tires gain load → rear tires lose load
- Increases front grip, reduces rear grip
- Aggressive braking risks rear stepping out (oversteer) if brake bias is too rear-heavy

**Under acceleration:**
- Weight transfers rearward → rear tires gain load → front tires lose load
- Increases rear traction, reduces front grip
- Understeer tendency on throttle in tight corners

### Lateral Weight Transfer (Roll Axis)

**In cornering:**
- Weight transfers to the outside tires
- Outside tires gain load, inside tires lose load
- Transfer rate is governed by suspension stiffness and anti-roll bar settings

### Transfer Rate Tuning

| Setup Parameter | Effect |
|---|---|
| Stiffer suspension | Faster weight transfer, more responsive but less forgiving |
| Softer suspension | Slower weight transfer, more gradual, more grip from tire compliance |
| Higher anti-roll bar | Reduced body roll, faster lateral transfer, more oversteer tendency |
| Lower anti-roll bar | More body roll, slower transfer, more understeer tendency |

**Implementation target:**
- Weight transfer should be physically readable — the car visually pitches and rolls with inputs
- Transfer should feel connected to driver input: aggressive inputs cause large transfers, smooth inputs are more stable
- Active suspension modifies transfer behavior (see section 4)

---

## 2. Understeer

Understeer occurs when the front tires reach their grip limit before the rears. The car "pushes" wide, refusing to turn as sharply as steered.

### Causes
- Too much speed on corner entry
- Too much front brake bias (overwhelming front tires)
- Insufficient front downforce or too much rear downforce
- Cold or worn front tires
- Excessive weight on the front (e.g. heavy fuel at race start)

### Feel Characteristics
- Steering feels light and disconnected
- Car drifts toward the outside of the corner
- Recoverable by reducing speed, releasing brakes, or waiting for the apex

**Implementation target:**
- Understeer should feel like the car is being carried wide — a clear physical sensation
- It should be readable and recoverable — not sudden
- The Formula Hitech Model 2 tends toward mild understeer in slow-speed corners under heavy fuel

---

## 3. Oversteer

Oversteer occurs when the rear tires reach their grip limit before the fronts. The rear of the car steps out, rotating the car beyond the intended line.

### Causes
- Too much throttle application on corner exit
- Trail braking too deep into the corner (rear unloads)
- Too much rear brake bias
- Differential too open under power
- Rear wing angle too low (insufficient rear downforce)

### Feel Characteristics
- Rear feels light and wants to swing out
- Steering feels heavy and loaded
- Recoverable with counter-steer and throttle management

**Implementation target:**
- Oversteer should feel like the rear is rotating around the driver — a physical rotation sensation
- Mild oversteer should be manageable and rewarding (skilled drivers use it for rotation)
- Severe oversteer becomes a spin — should feel like a consequence, not a cheap kill

---

## 4. Snap Oversteer

Snap oversteer is the sudden, high-speed rear breakaway characteristic of this car class. Unlike gradual oversteer, snap oversteer transitions from grip to loss very quickly.

### Trigger Conditions
- Sudden throttle application mid-corner
- Abrupt mid-corner lift-off (trailing throttle)
- Kerb impact that unloads the rear suddenly
- Combined cornering and braking (rear unload)

### Recovery Window
- Snap oversteer is recoverable with fast counter-steer and controlled throttle
- The recovery window is narrow — this is the primary skill challenge of the car
- Traction control (when enabled) significantly reduces snap oversteer on throttle

**Implementation target:**
- Snap oversteer should feel sudden and physically alarming — a sharp rotation
- There should be a brief moment of mechanical telegraphing before full snap: a slight "squirm" of the rear
- Counter-steer recovery should feel satisfying when executed correctly
- In arcade mode, the recovery window is slightly wider; in simulation mode it is tighter

---

## 5. Active Suspension (Williams FW14-Style)

The active suspension system is the defining feature of this car's dynamics. It uses hydraulic actuators at each corner of the car, controlled by a computer, to maintain an optimal ride height and minimize body movement regardless of track conditions.

### System Behavior

| Without Active Suspension | With Active Suspension |
|---|---|
| Car pitches under braking | Nose stays flat under braking |
| Car rolls in cornering | Body roll is suppressed |
| Bumps disturb the balance | Bumps are absorbed without upsetting balance |
| Ride height varies with speed | Ride height held constant |

### Active Suspension Modes

| Mode | Description | Use Case |
|---|---|---|
| Performance | Minimal movement, maximum aero stability | Qualifying, dry race |
| Sport | Balanced compliance and stability | General race use |
| Comfort | More compliance, softer response | Bumpy circuits, wet conditions |

### Ground Effect Interaction
- Active suspension keeps the car in its optimal ground effect window at all times
- This is what creates the "settled" and "planted" feel the user experienced vs. EA F1 25
- Modern F1 cars (EA F1 25) lack active suspension — they bounce, pitch, and react to bumps, making them feel more nervous

### Failure State
- If active suspension fails (simulation mode option), the car reverts to passive suspension behavior
- Feel becomes noticeably more nervous, especially over kerbs and high-speed bumps

**Implementation target:**
- Active suspension should be felt as an absence of disturbance — the car simply doesn't move when it shouldn't
- The contrast with passive suspension should be dramatic and immediately noticeable
- Active suspension is always-on in arcade mode; optional to disable in simulation mode

---

## 6. Pitch & Dive Under Braking

Even with active suspension, the car exhibits subtle pitch movement under extreme braking and acceleration. The active system reduces but does not entirely eliminate this.

### Braking Dive
- Hard braking compresses the front suspension → front end dips
- Active suspension resists this but permits a slight, controlled nose dip for driver feedback
- Excessively late braking causes the active system to reach its travel limit briefly

### Acceleration Squat
- Hard acceleration under power extends the rear suspension → rear squats
- More pronounced on corner exit at low speed (less aero load, high torque)
- The V10's torque delivery makes this squat momentarily dramatic on exits

**Implementation target:**
- Pitch movement should be visible but subtle — the active system keeps it controlled
- The slight dive under braking is an important haptic cue — it tells the driver they are at the braking limit
- Exaggerated pitch should be absent in normal driving but present at the performance limit
