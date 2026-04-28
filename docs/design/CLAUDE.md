# Apex R&D — Design Docs

## Purpose
Answer: *What does this system do, and why?*
Audience: Designer, producer

Behavior and intent only — no formulas, no parameter values.

---

## Naming Convention
`NN-<system-name>.md` — e.g., `11-active-suspension.md`
NN matches the Technical Doc counterpart for the same system.

---

## Content Rules
- System purpose and feel targets
- Real-world reference where applicable
- Conceptual architecture — block diagram, sensor inputs, component list
- Per-component behavior with outcome tables
- Failure modes and edge cases
- Data structure cross-reference — field names and roles only, no pseudocode
- Tick execution order

Not allowed: implementation formulas, pseudocode, numeric parameter values

---

## Cross-Referencing
- Link to the Technical Doc counterpart at the top (if one exists)
- Causal chains reference Design Docs — use section anchors where possible

---

## Causal Chains (`causal-chains/`)
Named `CHAIN-NN-<description>.md`. Each chain traces a complete parameter
path through multiple systems with numeric values at every step. Reference
the Design Docs of every system involved.

---

## Abbreviation Rule
Every abbreviation or short variable must have its full meaning inline:
```
SR  // Slip Ratio — normalized difference between tire surface speed and wheel speed
α   // Slip Angle — angle between tire heading and actual direction of travel (degrees)
```

---

## Documents in This Folder

| # | System | File |
|---|---|---|
| 1  | Tire Physics               | 01-tire-physics.md              |
| 2  | Aerodynamics               | 02-aerodynamics.md              |
| 3  | Car Dynamics & Balance     | 03-car-dynamics-balance.md      |
| 4  | Powertrain & Braking       | 04-powertrain-braking.md        |
| 5  | Differential Behavior      | 05-differential-behavior.md     |
| 6  | Fuel Load Effect           | 06-fuel-load-effect.md          |
| 7  | Track Surface Interaction  | 07-track-surface-interaction.md |
| 8  | Weather & Environmental    | 08-weather-environmental.md     |
| 9  | Driver Aids                | 09-driver-aids.md               |
| 10 | Feedback & Feel Targets    | 10-feedback-feel-targets.md     |
| 11 | Active Suspension System   | 11-active-suspension.md         |

## Open Design Issues

| Issue | Context | Status |
|---|---|---|
| Cold-start warm-up feel | Tire Pressure Sensitivity (Section 4 of 01-tire-physics.md) was removed. The warm-up behavior it delivered — 6% cold grip deficit on lap 1, compound-specific heat-up timing (Soft 1–2 laps, Hard 4–5 laps) — no longer exists. All tires now start at 100% compound grip from lap 1. A replacement warm-up mechanism is needed. | To be addressed |

---

## Causal Chains

| Chain | Description | File |
|---|---|---|
| CHAIN-01 | Full throttle gear 1 wheelspin      | causal-chains/CHAIN-01-fullthrottle-gear1-wheelspin.md      |
| CHAIN-02 | Late braking front lockup           | causal-chains/CHAIN-02-late-braking-front-lockup.md         |
| CHAIN-03 | Corner entry overspeed understeer   | causal-chains/CHAIN-03-corner-entry-overspeed-understeer.md |
| CHAIN-04 | Liftoff midcorner snap oversteer    | causal-chains/CHAIN-04-liftoff-midcorner-snap-oversteer.md  |
| CHAIN-05 | High-speed corner aero stability    | causal-chains/CHAIN-05-highspeed-corner-aero-stability.md   |
| CHAIN-06 | Fuel burn handling shift            | causal-chains/CHAIN-06-fuel-burn-handling-shift.md          |
| CHAIN-07 | Tire wear grip cliff                | causal-chains/CHAIN-07-tire-wear-grip-cliff.md              |
| CHAIN-08 | Wet track aquaplane                 | causal-chains/CHAIN-08-wet-track-aquaplane.md               |
| CHAIN-09 | Sausage kerb suspension response    | causal-chains/CHAIN-09-sausage-kerb-suspension-response.md  |
| CHAIN-10 | TC intervention corner exit         | causal-chains/CHAIN-10-tc-intervention-corner-exit.md       |
