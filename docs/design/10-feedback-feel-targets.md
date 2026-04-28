# 10 — Feedback & Feel Targets

## Overview

This document defines the subjective tuning goals for the physics model. Every system described in the other documents feeds into these feel targets. When in doubt during development and tuning, return to these benchmarks — they are the final test of whether the physics model is working.

The primary reference is the **Formula Hitech Model 2 in Automobilista 2**, with secondary context from the **Williams FW14** and contrast provided by **EA F1 25** modern-era cars.

---

## 1. Primary Feel Targets

### "The Car Is Alive at Idle"

Before the driver touches the throttle, the car should feel like a living thing.

- The V10's idle vibration resonates through the chassis — screen shake, controller rumble
- The sound alone communicates power restrained — a deep, rhythmic mechanical heartbeat
- Sitting still in this car should feel like holding a coiled spring

**Test:** Load into the car at the pit lane with the engine running. Without touching any input, the car should feel and sound distinctly different from a modern F1 car. There is presence. There is weight. There is vibration.

---

### "Active Suspension Gives Confidence, Not Numbness"

The active suspension makes the car planted and predictable — but it should not feel disconnected or artificial.

- Over bumps: the car stays flat, but the driver feels the surface through subtle vibration
- Under braking: the nose dips minimally — a controlled, planted dive, not a float
- In corners: body roll is suppressed — the car feels like it is glued to the track, not floating over it
- The active suspension communicates: "I have this. You focus on the inputs."

**Test:** Drive the same medium-speed corner back-to-back — once with active suspension active, once disabled. With active: the car is flat, confident, and the line is easy to hold. Without active: the car pitches, the balance shifts, the driver must manage much more. The contrast should be immediately obvious.

---

### "More Stable and Subdued Than Modern F1"

The driver's primary description of the Formula Hitech Model 2 compared to EA F1 25 cars: *more stable, more subdued*. This is the north star for the physics tuning.

- Modern F1 (EA F1 25): nervous, reactive, every bump and kerb input is felt, the car demands constant attention
- Formula Hitech Model 2: settled, the car handles disturbances, the driver is in a more controlled environment

This does not mean the car is boring or easy. It means the car is **composed**. The challenge is in the power delivery, the exits, and the differential management — not in constantly catching the car from undershoot inputs.

**Test:** Drive a fast, bumpy corner in both the EA F1 25 reference and the Formula Hitech Model 2 model. The F1 25 car should feel like it's fighting through the corner. The Formula Hitech should feel like the corner is being handled — until the driver makes an error.

---

### "Corner Entry: Firm and Predictable"

Turn-in should feel decisive and committed.

- Steering input produces immediate, proportional rotation — no vagueness
- The car goes where it is pointed on entry — understeer develops late, not immediately
- Trail braking into a corner tightens the line naturally — the rear comes in, controlled

**Test:** Enter a medium-speed corner at the limit. The car should rotate cleanly to the apex. If the driver overcooks the entry, understeer should develop progressively — the front pushing wide — not a sudden refusal to turn.

---

### "Corner Exit: Rewarding, Not Forgiving"

Exit is where the car earns its reputation. The V10's power delivery is the challenge.

- Smooth, progressive throttle: the car accelerates out cleanly, rear planted
- Slightly too much throttle: rear squirms, driver corrects — recoverable, exciting
- Aggressive throttle from low speed: rear steps out — requires counter-steer and skill
- The exit should feel like the car is testing the driver, not trying to kill them

**Test:** Exit a 90° corner with progressive throttle application. It should feel satisfying — fast and clean. Now try the same corner with aggressive, early full throttle. The rear should step out and require management. Success should feel earned.

---

### "Power Delivery Is Dramatic Above 9,000 RPM"

The V10 should have a clear and dramatic power character.

- Below 9,000 RPM: strong but manageable — linear delivery
- Above 9,000 RPM: the engine surges — a sudden, clear step in acceleration
- Above 12,000 RPM: maximum output, rear grip is the limit

**Test:** Accelerate from 5,000 RPM to the rev limiter on a long straight. The acceleration should feel like it has two distinct phases — "strong" and then "brutal." The transition is not gradual; it is a step.

---

## 2. Contrast Reference — EA F1 25

To ensure the game's car feels distinct and true to its era, these contrasts should hold:

| Attribute | EA F1 25 Feel | Formula Hitech Target |
|---|---|---|
| Idle character | Smooth hybrid hum | Rhythmic V10 vibration |
| Bump response | Car reacts and bounces | Car absorbs and holds flat |
| Braking character | Knife-edge, very reactive | Firm, planted, controlled |
| Corner exit | Traction control masks wheelspin | Wheelspin is a real threat |
| High-speed stability | Nervous, aero-dependent | Settled, mechanically confident |
| Sound character | Turbocharged whine | Screaming naturally aspirated V10 |

---

## 3. Validation Checklist

Use this checklist during physics tuning to confirm the model is meeting its targets.

| Test | Pass Condition |
|---|---|
| Idle vibration present | Car shakes visually/haptically with no throttle input |
| Active suspension contrast | Bumpy corner feels dramatically different with/without active suspension |
| V10 power step | Acceleration character changes noticeably above 9,000 RPM <!-- RPM // Revolutions Per Minute — rotational speed of the engine crankshaft --> |
| Snap oversteer recoverable | A snap in a fast corner can be caught with quick counter-steer |
| Corner entry predictable | Understeer develops progressively — not suddenly |
| Wet grip contrast | Wet track with slicks feels genuinely dangerous |
| Fuel load felt | Lap 1 braking zones are meaningfully longer than end-of-stint zones |
| Marble zone grip loss | Running off-line in later race stages causes noticeable sliding |
| Differential feel | Open diff vs. locked diff produces different exit character |
| Tire wear progression | Last-lap worn tires feel clearly different from fresh tires |

---

## 4. Tuning Priority Order

When development resources are limited, implement and tune in this order — each step builds the foundation for the next:

1. **Tire grip model** — everything else depends on this being believable
2. **Engine power delivery + idle vibration** — the car's identity
3. **Active suspension** — the car's defining dynamic character
4. **Weight transfer and balance** — establishes understeer/oversteer feel
5. **Differential behavior** — refines corner exit feel
6. **Braking system** — lockup, bias, carbon disc character
7. **Aerodynamics** — high-speed stability layer
8. **Fuel load effect** — adds strategic and dynamic depth
9. **Track surface variation** — adds environmental depth
10. **Weather effects** — the final environmental layer
