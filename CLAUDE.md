# Apex R&D — F1 Arcade Racing Game: Physics Design Overview

## Project Concept

Apex R&D is an F1-style arcade racing game designed to capture the feel of high-performance single-seater racing with simulation-depth physics, tuned for accessibility and driving satisfaction.

The primary reference vehicle is the **Formula Hitech Model 2** as driven in *Automobilista 2*, itself drawing heavily from the early 1990s F1 era — particularly the **Williams FW14**, which pioneered active suspension, semi-automatic gearboxes, and sophisticated driver aid systems powered by a naturally aspirated **3.5L V10**.

---

## Design Philosophy

> Simulation-inspired. Arcade-delivered.

The goal is not a full simulation. It is to extract the *feel* of a real Formula car — the idle vibration of a V10, the planted confidence of active suspension, the snap of a rear stepping out on exit — and deliver it in a form that is engaging, readable, and rewarding for a broad audience.

Key feel targets:
- The car feels **alive at idle** — engine resonance before throttle
- **Active suspension** gives a planted, confidence-inspiring stability absent in modern F1 games
- **Corner entry** is firm and predictable
- **Corner exit** is rewarding — rear manageable but honest
- **Power delivery** is dramatic — the V10 3.5L demands respect above 8,000 RPM

---

## Reference Vehicles

| Reference | Role |
|---|---|
| Formula Hitech Model 2 (AMS2) | Primary driving feel target |
| Williams FW14 (1992) | Active suspension, V10 3.5L, semi-auto gearbox reference |
| EA F1 25 | Contrast reference — more nervous, modern F1 feel |

---

## Era & Technical Context

The Formula Hitech Model 2 and Williams FW14 belong to the **3.5L naturally aspirated era (pre-1995)** of Formula 1. Key technical traits of this era that define the game's physics identity:

- **No hybrid systems** — pure mechanical and aerodynamic performance
- **Active suspension** — hydraulic actuators at each corner, maintaining optimal ride height dynamically
- **Sequential semi-automatic gearbox** — paddle-shifted, ~6 speeds, fast but mechanical
- **V10 engine character** — high-revving, sonorous, physically present even at idle
- **Advanced driver aids** — traction control and ABS were legal and widely used in this era
- **High downforce, mechanical grip balance** — less aero-dependent than modern F1; suspension and tire management matter more

---

## Workflow Rules

**Rule 1 — Propose before executing structural changes.**
If a request would change existing spec values, add/remove document types, restructure the formula model, or otherwise affect systems already calibrated, stop and provide a written proposal first. Describe what would change, what downstream documents are affected, and what risks exist. Do not execute until the user confirms.

**Rule 2 — Multi-step requests: read first, then list steps, then confirm each.**
When a request involves more than one document or more than one phase of work: (1) read all relevant documents first, (2) list every planned step with a short description and state the total count, (3) ask the user to confirm each step individually or all steps at once. Do not begin execution until the step list is confirmed. Do not proceed to the next step without confirmation.

---

## Project Structure

```
ApexR&D/
├── game/          ← Godot 4.6 project (Forward Plus, Jolt Physics, D3D12)
│   ├── project.godot
│   ├── Map/       ← Bugatti Circuit Le Mans (4,185 m, Le Mans, France)
│   │   └── Circuit Le Mans Bugatti v1.0 update 2019/
│   │       └── Circuit Le Mans Bugatti/content/tracks/bugatti/
│   │           ├── bugatti.fbx          — full track geometry
│   │           ├── bugatti_road.fbx     — road surface mesh
│   │           ├── texture/             — all DDS textures
│   │           ├── data/surfaces.ini    — surface friction and damping values
│   │           ├── data/cameras.ini     — reference camera positions
│   │           ├── data/sections.ini    — named corners and sectors
│   │           └── data/oldside_l/r.csv — track boundary path data (X, Y, Z)
│   ├── ApexMap2.fbx
│   └── ApexMap3.fbx
└── docs/          ← Physics design and simulation documentation
    ├── design/
    ├── technical/
    ├── specs/
    ├── sim/
    └── causal-chains/
```

The design documents in `docs/` are implemented and tested in the Godot project under `game/`, running on the Bugatti Le Mans circuit.

---

## Document Structure

Four document types, each with its own section CLAUDE.md containing content rules, naming conventions, and document index.

| Type | Folder | Answers | Section CLAUDE.md |
|---|---|---|---|
| Design Doc | `docs/design/` | What does this system do, and why? | [docs/design/CLAUDE.md](docs/design/CLAUDE.md) |
| Technical Doc | `docs/technical/` | How do I implement this? | [docs/technical/CLAUDE.md](docs/technical/CLAUDE.md) |
| Specs | `docs/specs/` | What are the authoritative values? | [docs/specs/CLAUDE.md](docs/specs/CLAUDE.md) |
| Sim | `docs/sim/` | Do these values produce good gameplay? | [docs/sim/CLAUDE.md](docs/sim/CLAUDE.md) |

---

## Future Vehicle Concept — To Be Developed

A second vehicle concept set 50 years in the future, designed for future F1 tracks with steep inclines and banked corners. Development is in early discussion phase — no documents written yet.

### Track Context

| Track Feature | Value | Implication |
|---|---|---|
| Straight inclines | ~30° slope | Gravity pulls the car backward with 0.5g — traction and braking fundamentally change |
| Banked corners | 11°+ (NASCAR-style) | Fixed camber settings optimized for flat track become wrong on banking |
| Combined (slope + corner) | Both simultaneously | The most extreme case — drives how aggressive the tire camber system must be |

### Design Constraints — What Does Not Change

- **Car body and aerodynamic configuration** — model already built; no shape changes permitted
- **Active suspension** — retained as-is; hardware unchanged
- **Driving feel** — 1993 Formula Hitech character is the soul; the car must feel like an evolution, not a replacement
- **No hybrid charging system** — no MGU-H, no MGU-K, no battery energy harvesting/deployment cycle

### New Systems to Design

#### 1. Engine — Hydrogen Internal Combustion

Replace petrol with hydrogen fuel in the existing combustion engine architecture. No electrical harvesting. Retains the naturally aspirated character.

- Same V10 configuration; throttle response stays immediate and mechanical
- Hydrogen burns faster and at higher energy density — power output rises to ~1,200–1,500 hp
- Power delivery character preserved: RPM bands, a rev ceiling, a clear power step above ~9,000 RPM
- Engine braking works identically to the current V10 — mechanical, no regen
- Exhaust sound changes: hydrogen combustion produces a higher-frequency, "cleaner" acoustic signature than petrol
- Fuel storage: high-pressure hydrogen tank, same central location behind driver

**Feel target:** The 1993 Hitech with a higher ceiling. Same soul, more power at the top end.

#### 2. Active Tire Camber — Slope-Adaptive Contact

Camber is the tilt angle of the tire relative to vertical. On a flat track, a fixed slight negative camber is optimal. On a 30° slope or 11°+ banking, the same fixed angle means the contact patch is no longer flush against the road — grip is lost.

Each wheel independently adjusts its camber angle in real time, keeping the tire perpendicular to the track surface regardless of slope angle.

| Situation | System response |
|---|---|
| Flat track | Standard slight negative camber — identical to current Hitech |
| 30° uphill straight | All four tires tilt to lean into the slope — full contact patch maintained |
| 11°+ banked corner | Outside tires increase negative camber; inside tires reduce — both stay planted |
| 30° downhill into banking | Both adjustments combined simultaneously |

**Relationship to active suspension:** Active suspension manages car body attitude (pitch, roll, ride height). Active camber manages tire contact angle independently per corner. They work in parallel, not in series.

### Active Suspension Update Required

The existing active suspension uses Earth-horizontal as its "level" reference. On a 30° slope this is wrong — the system would fight the slope rather than cooperate with it.

**Required change (sensor/control only — no hardware change):** Add slope angle input from the car's inertial sensor. Redefine the suspension's reference frame as *level relative to the track surface*, not level relative to Earth. On a 30° uphill, "flat" means parallel to the slope.

### Planned Next Steps (in order)

1. **Track Geometry Doc** — define what 30° inclines and 11°+ banking mean for forces, weight transfer, and driver experience; this becomes the reference all other future-vehicle docs cite
2. **Engine Doc — Hydrogen ICE** — power curve, throttle character, sound, fuel strategy, engine braking; replace the current powertrain design doc for this vehicle
3. **Active Camber Doc** — how the system works, driver feel with it active vs. disabled, interaction with active suspension
4. **Active Suspension Update** — amend the existing suspension doc to add slope-awareness; small addition, not a rewrite
