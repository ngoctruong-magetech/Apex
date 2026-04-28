# 08 — Weather & Environmental Effects

## Overview

Weather fundamentally transforms the driving experience. A dry, rubbered-in track is entirely different from a wet one — grip levels fall dramatically, the car becomes harder to manage, and the skills required shift from precise mechanical management to sensitivity and smoothness. The Formula Hitech Model 2's mechanical grip dependency makes it particularly vulnerable to wet conditions.

---

## 1. Wet / Dry Grip Transitions

### Dry Track Grip Baseline

The dry grip baseline represents the car operating in optimal conditions — a fully rubbered racing line, slick tires, and no standing water.

- All other grip states are expressed as a fraction of this baseline

### Rain Onset & Drying Phases

| Phase | Track State | Grip Level | Notes |
|---|---|---|---|
| Fully dry | Clean, rubbered | 100% | Baseline |
| Damp (light spray) | Surface wet, no puddles | 75–85% | Slicks still viable, caution required |
| Wet (moderate rain) | Surface uniformly wet | 55–70% | Wet tires strongly advised |
| Heavy rain | Standing water forming | 35–55% | Slicks dangerous, wet tires mandatory |
| Drying (post-rain) | Surface patchy | 60–85% (variable) | Dry line forms — fastest path is the dry strip |
| Fully dry (post-rain) | Racing line dry | 90–95% | Slightly less than peak — track rebuilding rubber |

### Transitional Phase (Most Dangerous)

The transition between wet and drying is the most treacherous surface state:
- The dry racing line forms — very high grip
- The rest of the track remains wet — very low grip
- Straying even slightly off the dry line causes immediate grip loss
- Tire compound choice becomes critical — slicks on the dry line, intermediates/wets for the rest

**Implementation target:**
- Wet-dry transitions should be visually readable — the drying line should be visible on the track
- Grip loss when leaving the dry line in transitional conditions should be sudden and significant
- The narrow dry line should encourage cautious, disciplined driving — punishing mistakes harshly

---

## 2. Wet Tire Compounds

See [01-tire-physics.md §3](../design/01-tire-physics.md) for full compound behavior and mismatch penalties.

| Compound | Condition | Grip Level (Wet) | Notes |
|---|---|---|---|
| Inter (Intermediate) | Damp to light wet | 70–85% of dry baseline | Best in transitional phase — outperforms slicks in wet, faster than Wet on a drying line |
| Wet (Full Wet) | Moderate–heavy rain, standing water | 85–95% of dry baseline (in wet) | Channels water aggressively; terrible in dry — rubber ablates within 2 laps |

### Compound Mismatch Penalty

- Slicks in heavy rain: effective grip drops to ~35–45% of dry baseline, extremely dangerous
- Inter or Wet on dry: wear rate multiplied several times over — cliff reached in 2–6 laps, not 30+

**Implementation target:**
- Compound mismatch should feel immediately wrong — not just a numbers penalty
- Driving slicks in heavy rain should feel like ice — a test of survival, not performance
- Running Inter or Wet on a drying track should feel like the tires are disintegrating — the car gets progressively worse each lap

---

## 3. Aquaplaning

Aquaplaning (hydroplaning) occurs when a tire rides on a film of water rather than making contact with the road surface. At this point, grip effectively drops to near zero — the driver has almost no control.

### Trigger Conditions

| Condition | Risk Level |
|---|---|
| Slow speed, light rain | No risk |
| Medium speed, moderate rain | Low risk on intermediate tires |
| High speed, standing water | High risk even on wet tires |
| High speed, slick tires, any water | Extreme risk — aquaplane onset is very low speed |

### Aquaplaning Phases

**Phase 1 — Onset:**
- Steering becomes progressively lighter and less responsive
- The car begins to drift in its direction of travel, independent of steering input
- Slight vibration through the steering as the tire skips across the water surface

**Phase 2 — Full Aquaplane:**
- Steering is almost completely ineffective
- Braking extends stopping distance dramatically — no grip to convert
- Car follows its momentum — correction requires slowing down, not steering

**Phase 3 — Recovery:**
- As speed drops below the aquaplane threshold, grip returns gradually
- Recovery is slow — the driver must be patient
- Aggressive steering input during recovery can cause a spin as grip suddenly returns

### Aquaplane Prevention

- Using wet/intermediate tires channels water away from the contact patch — far more resistant
- Avoiding puddles and rivers of standing water
- Reducing speed through known wet zones

**Implementation target:**
- Aquaplaning should be a dramatic, recognizable event — not a generic "low grip" moment
- The steering lightening phase should give the driver a brief warning window
- Full aquaplane is beyond the driver's control — a consequence, not a challenge to overcome with skill
- In arcade mode, aquaplane sensitivity is reduced; wet tires fully prevent it except at extreme speeds
