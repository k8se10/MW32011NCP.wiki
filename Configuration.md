# Configuration

## Overview

All tunable values — sensitivity, ADS slowdown, hold thresholds, button/stick layout, and more — live in **`mw3ncp_config.ini`**, written next to `d3d9.dll` the first time the project runs. Every option is pre-filled with its default value and a comment explaining it, so the file is self-documenting from the moment it appears — nothing needs to be configured by hand to get started.

Changes take effect on the **next launch** — there's no live-reload yet, and no in-game options screen (a real native one is in progress, see [[Known Issues]]). This file is the interim way to tune the project.

## Configuration File

- **Location**: same folder as `d3d9.dll` (your MW3 install folder).
- **Format**: plain INI, sections in `[Brackets]`, `Key=Value` pairs, `;` for comments.

## Full Key Reference

| Section | Key | Default | What it does |
|---|---|---|---|
| `[Look]` | `Sensitivity` | `250` | Look-stick turn rate, degrees/second at full deflection |
| `[Look]` | `AdsSlowdownStrength` | `1.75` | ADS zoom-aware look slowdown strength (`0` = off, `1` = fully proportional to zoom, higher = more aggressive) |
| `[Look]` | `AdsSlowdownBaseline` | `0.65` | Multiplies on top of the strength curve — lower = more slowdown even at minimal zoom |
| `[Look]` | `InvertLook` | `0` | OG console "Invert Look" — flips vertical look |
| `[Look]` | `AccelerationRampMs` | `33` | Milliseconds for look turn-rate to ramp from 0 to full speed after the stick leaves neutral, matching real console MW2/Black Ops behavior. `0` = instant response |
| `[Stance]` | `ProneHoldThresholdMs` | `400` | B: hold-vs-tap threshold for the stance ladder |
| `[Interact]` | `HoldThresholdMs` | `300` | X: how long Interact must be held before it fires (a quick tap reloads instead) |
| `[Survival]` | `ReadyUpHoldThresholdMs` | `740` | Y: hold-to-ready-up threshold between Survival waves |
| `[Bindings]` | `ButtonLayout` | `Default` | `Default` / `Tactical` / `Lefty` / `TacticalLefty` — see [[Controller Setup]] |
| `[Bindings]` | `StickLayout` | `Default` | `Default` / `Southpaw` / `Legacy` / `LegacySouthpaw` — see [[Controller Setup]] |
| `[Bindings]` | `FlipTriggers` | `0` | Independently swaps RT↔RB and LT↔LB, combining with whichever `ButtonLayout` is active |
| `[AimAssist]` | `Enabled` | `0` | Own from-scratch aim assist — **experimental, not functional**, must stay `0` |
| `[AimAssist]` | `Range` | `1200` | Max world-unit distance to a target for it to be considered at all |
| `[AimAssist]` | `ConeDegrees` | `6` | Half-angle of the "near crosshair" cone a target must be within |
| `[AimAssist]` | `FrictionStrength` | `0.6` | How much to slow look-turn near a valid target (`0`–`1`) |
| `[AimAssist]` | `MagnetismDegreesPerSecond` | `40` | Max degrees/second the crosshair gets pulled toward a valid target |
| `[Vibration]` | `Enabled` | `1` | Currently has **no effect** — rumble is disabled at its install point after crashing the game at startup (see [[Known Issues]]) |
| `[Vibration]` | `FireIntensity` / `FireDurationMs` / `DamagePerPoint` / `DamageMaxIntensity` / `DamageDurationMs` | various | Rumble tuning — inert while `Enabled` has no effect |
| `[Experimental]` | `FireNotifyQueueKick` | `1` | Internal fix that makes Predator Missile's launch reach its native listener — leave on unless told otherwise |

## Recommended Settings

The defaults above have all been individually live-tested and tuned against real hardware to feel close to real console CoD — treat them as a solid starting point, not something you necessarily need to change. If you do tune sensitivity, start with `Sensitivity` alone before touching the ADS-slowdown curve.

## See Also

- [[Controller Setup]] — button/stick layout tables
- [[Troubleshooting]] — if a setting doesn't seem to apply
