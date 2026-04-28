# 07 — Track Surface Interaction

## Overview

The track surface is not a uniform, static variable. It evolves over a race weekend — rubber builds up on the racing line, marbles accumulate off it, and the grip level shifts dramatically between where cars drive and where they don't. The Formula Hitech Model 2's mechanical grip dependency makes it particularly sensitive to these surface variations. Understanding and managing where the car is on the track is a core skill.

---

## 1. Grip Variation Across Track Width

### The Racing Line vs. Off-Line

The "racing line" is the path that cars repeatedly follow through a corner. Constant tire rubber deposits on this path accumulate and bond with the asphalt, creating a grippy, black, rubbered-in surface.

| Surface Zone | Grip Level | Description |
|---|---|---|
| Racing line | High (100%) | Rubbered-in, bonded rubber deposits, maximum grip |
| Edge of line | Medium-high (85–95%) | Partial rubber coverage, transition zone |
| Off-line | Low-medium (60–75%) | Dusty, cold, minimal rubber — little grip especially at the start of a weekend |
| Curbing/kerbs | Variable | Depends on kerb type and track-specific surface |

### Track Evolution Over Weekend

Grip builds progressively over a race weekend:

| Session | Track State |
|---|---|
| Free Practice 1 | Green track — minimal rubber, low overall grip |
| Free Practice 2–3 | Building rubber — grip improves noticeably |
| Qualifying | Near-peak grip on the line, stark contrast with off-line |
| Race | Peak grip on line at start; marbles accumulate on off-line areas |

**Implementation target:**
- The contrast between racing line and off-line grip should be felt and readable
- Going off-line during a race to defend or overtake should feel different — less grip, more caution required
- Track evolution should be simulated across a race weekend in career/championship modes

---

## 2. Kerb Behavior

Kerbs are physical raised or textured elements at the edge of the track. How the car responds to kerbs depends heavily on kerb type and the car's active suspension.

### Kerb Types

| Kerb Type | Description | Car Response |
|---|---|---|
| Flat painted kerb | No height, painted surface | Minimal disturbance, slight grip reduction |
| Low raised kerb | 5–10 cm height, smooth | Small bump input — active suspension absorbs easily |
| Traditional kerb (striped) | 10–20 cm height, serrated | Moderate impact — active suspension works hard to absorb |
| Sausage kerb | Large raised rubber element | Severe impact — can unsettle the car, potentially cause a spin |
| Exit kerb (wide, flat) | Low, wide painted area | Encourages car to stay on track; mostly visual |

### Active Suspension and Kerb Absorption

The active suspension significantly changes kerb behavior compared to a passive car:
- Low and medium kerbs that would unsettle a passive car are absorbed relatively smoothly
- The car can run wider lines and use more kerb without losing balance
- High or aggressive kerbs still cause disturbance — the active system has travel limits

### Penalty for Excessive Kerb Use

- Running over sausage kerbs or aggressive curbing can cause momentary active suspension overload
- This results in a brief loss of ride height control — the car bounces or steps out
- Repeated kerb abuse causes cumulative suspension wear (simulation mode only)

**Implementation target:**
- Kerbs should feel textured — the driver should sense when wheels are over a kerb
- The active suspension should make light kerb use feel almost seamless
- Sausage kerbs should feel violent and punishing — a clear deterrent
- Going over kerbs at high speed on a fast corner should carry genuine risk

---

## 3. Surface Conditions — Rubber Buildup & Marbles

### Rubber Buildup (Racing Line)

As a race progresses:
- Tires deposit small amounts of rubber onto the track with every lap
- The racing line accumulates this rubber, increasing its grip
- The increase is gradual and continuous — most pronounced in the first 10–15 laps

### Tire Marbles (Off-Line)

Tire marbles are small balls of cold, shed rubber that accumulate off the racing line during a race.

- Marbles are produced as tires wear and shed their surface layer
- They roll to the outer edges of the track, away from the racing line
- Driving over marbles significantly reduces grip — like driving on ball bearings

| Marble Zone Grip | Level |
|---|---|
| Heavy marble accumulation | 50–65% grip |
| Light marble scattered | 70–80% grip |
| Clean off-line (early race) | 65–75% grip |

### Driver Impact

- A car defending on the outside of a corner runs into heavy marble zones
- A car overtaking on the inside may find cleaner, rubbered-in tarmac
- Resuming racing speed after running through a marble zone requires caution — grip returns as tires clean themselves after 1–2 corners

**Implementation target:**
- Marbles should be visually present on the track surface, especially in later race stages
- Driving through a heavy marble zone should cause an immediate, noticeable grip reduction
- The grip reduction should not be instant-snap — it should feel like a slippery surface, not a trap
- Tires should self-clean within 1–2 corners after returning to the racing line
