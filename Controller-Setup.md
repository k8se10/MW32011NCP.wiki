# Controller Setup

## Supported Controllers

This project uses **XInput**, so any XInput-compatible controller works — most commonly Xbox controllers (360/One/Series). DualShock/DualSense controllers work too as long as they're running through an XInput-compatible driver/wrapper (e.g. Steam Input configured to emulate an Xbox controller, or DS4Windows). No controller-specific code exists in this project — anything the OS presents as an XInput device should behave identically.

No plug-and-play detection UI exists yet — just plug in your controller before or during play; the project polls XInput every frame and picks up input automatically.

## Current Control Map (Xbox layout)

| Input | Action | Status |
|---|---|---|
| Left stick | Move (analog forward/back/strafe) | ✅ |
| Right stick | Look — independent sensitivity, own acceleration ramp | ✅ |
| Right trigger (RT) | Fire | ✅ |
| Left trigger (LT) | Aim Down Sights (true hold-to-aim) | ✅ |
| Left stick click (L3) | Sprint. While ADS'd on a sniper, drives **Hold Breath** instead — steadies aim while held, accuracy drops once breath runs out | ✅ |
| A | Jump | ✅ |
| B | Crouch/Prone (tap = crouch, hold = prone, full 3-state ladder below); also backs out of any open menu | ✅ |
| X | Interact **and** Reload — a quick tap reloads, a hold (300ms default) interacts, same as console | ✅ |
| Right stick click (R3) | Melee | ✅ |
| Left bumper (LB) | Tactical (smoke) | ✅ |
| Right bumper (RB) | Lethal (frag) | ✅ |
| Y | Weapon switch; hold ~740ms in Survival to ready up between waves | ✅ |
| Start | Opens **and** closes the pause menu | ✅ |
| Back | Scoreboard/objectives | 🟡 Implemented, not yet separately confirmed live |
| D-pad | Killstreaks/attachments/loadout-dependent actionslots; also full menu item navigation with A to select | ✅ |

**Stance ladder (B):**

| Current stance | Tap | Hold |
|---|---|---|
| Standing | → Crouched | → Prone |
| Crouched | → Standing | → Prone |
| Prone | → Crouched | → Standing |

"Hold" fires the instant the press crosses the threshold; "tap" only fires on release, and only if the hold threshold was never reached.

## Button Layout Presets

Reconstructed from the unchanged CoD4→MW2→MW3 console control scheme, and confirmed correct against real hardware (including `TacticalLefty`). Set via `ButtonLayout` in `mw3ncp_config.ini` — see [[Configuration]].

| Action | Default | Tactical | Lefty | TacticalLefty |
|---|---|---|---|---|
| Fire | RT | RT | LT | LT |
| ADS | LT | LT | RT | RT |
| Lethal | RB | RB | LB | LB |
| Tactical | LB | LB | RB | RB |
| Crouch/Prone | B | RS | B | LS |
| Sprint | LS | LS | RS | RS |
| Melee | RS | B | LS | B |

A separate `FlipTriggers` option independently swaps RT↔RB and LT↔LB, on top of whichever layout is active.

## Stick Layout Presets

Set via `StickLayout` in `mw3ncp_config.ini`.

| Layout | Left stick | Right stick |
|---|---|---|
| Default | Move | Look |
| Southpaw | Look | Move |
| Legacy | Forward/back + turn (horizontal) | Look up/down + strafe (horizontal) |
| LegacySouthpaw | Look up/down + strafe (horizontal) | Forward/back + turn (horizontal) |

## Recommended Settings

The shipped defaults (`Sensitivity=250`, `AdsSlowdownStrength=1.75`, `AccelerationRampMs=33`) have all been individually live-tested and tuned against real hardware to feel close to real console CoD — a good starting point rather than something to necessarily change. See [[Configuration]] for what each value does if you want to adjust to taste.

## Input Behaviour

- **Movement/Look**: driven directly through the game's real per-frame input path, not mouse/keyboard emulation — see [[Technical Documentation]] for why that matters for feel/latency.
- **Buttons**: mapped to the game's real internal button-state calls (`kbutton_t` down/up), same mechanism a real keyboard press uses.
- **Triggers**: read as analog (0–255) for deadzone purposes, but Fire/ADS themselves are simple held/not-held digital binds, matching how the base game itself treats them.
