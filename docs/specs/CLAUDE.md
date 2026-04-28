# Apex R&D — Specs

## Purpose
Answer: *What are the authoritative values?*
Audience: Designer + programmer

Single source of truth for all numeric parameter values.
No formulas, no prose — values only.

---

## Naming Convention
- `00-parameter-registry.md` — master registry (always the primary file)
- `NN-<system-name>.md` — per-system file only when the parameter set is extensive

---

## Content Rules
Each parameter entry must include:
- Parameter name
- Value and unit
- Source system
- Valid range
- Tuning notes

Not allowed: formulas, pseudocode, behavior descriptions, prose explanation

---

## Abbreviation Rule
Every parameter name abbreviation must be followed by its full name inline:
```
h_CG = 0.280 m  // Center of Gravity Height — vertical distance from ground to car mass center
L    = 3.150 m  // Wheelbase — distance between front and rear axle centerlines
```

---

## Documents in This Folder

| File | Contents |
|---|---|
| 00-parameter-registry.md | Master parameter registry — all systems |
| 01-tire-physics.md | Tire physics parameters — grip curves, wear rates, pressure tables |
| 02-aerodynamics.md | Aerodynamics parameters — drag, downforce constants, wing presets, ground effect table |
| 03-car-dynamics-balance.md | Car dynamics parameters — weight transfer coefficients, ARB dial maps, active suspension rejection ratios, snap oversteer thresholds, feedback scale values |
