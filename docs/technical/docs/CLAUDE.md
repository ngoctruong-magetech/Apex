# Apex R&D — Technical Docs

## Purpose
Answer: *How do I implement this?*
Audience: Programmer & Game Designer

Implementation-ready detail: formulas, pseudocode, initialization values,
integration notes. No narrative prose.

---

## Naming Convention
`NN-<system-name>.md` — same NN as the Design Doc counterpart.

---

## Content Rules
- All formulas and pseudocode with full variable annotations
- Per-phase code structure
- Initialization values
- Common integration problems and fixes
- Implementation checklist

Not allowed: behavior prose, feel descriptions, numeric parameter values
(those go in Specs)

---

## Cross-Referencing
- Link back to the Design Doc counterpart at the top
- Sim docs reference Technical Docs for formula source — use section anchors

---

## When to Create a Technical Doc
Only for formula-heavy systems: PD controllers, multi-phase algorithms,
state machines. Not every Design Doc needs a Technical counterpart.

---

## Abbreviation Rule
Every formula variable must have its full meaning inline:
```
Kp  // Proportional Gain — PD controller term scaling current error
Kd  // Derivative Gain — PD controller term scaling rate of error change
```

---

## Documents in This Folder

| System | File |
|---|---|
| Tire Physics — Implementation      | 01-tire-physics-technical.md               |
| Aerodynamics — Implementation      | 02-aerodynamics-technical.md               |
| Car Dynamics & Balance — Implementation | 03-car-dynamics-balance-technical.md  |
| Active Suspension — Implementation | 12-active-suspension-technical.md          |
| Data Architecture                  | data-structure/00-data-architecture.md     |
| Input Layer                        | data-structure/01-input-layer.md           |
| Environment Layer                  | data-structure/02-environment-layer.md     |
| Physics Core                       | data-structure/03-physics-core.md          |
| Dynamics Resolver                  | data-structure/04-dynamics-resolver.md     |
| Output Feedback                    | data-structure/05-output-feedback.md       |
| Persistent State                   | data-structure/06-persistent-state.md      |
