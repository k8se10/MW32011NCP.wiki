# Known Issues

This is a plain-language, player-facing summary. For the full internal reverse-engineering trail behind each item (function addresses, disassembly notes, etc.), see [`re_notes/known_issues.md`](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues.md) in the main repo.

## Partial — Works, With a Known Gap

| Feature | The gap |
|---|---|
| Predator Missile guidance | Launch works fine; steering the missile after firing doesn't yet — the real mechanism is found, the actual fix isn't implemented |
| Back button | Implemented and builds clean, but hasn't been separately confirmed working in an actual play session yet |
| DPV (Hunter Killer) | Movement works, aiming doesn't |
| Mortar / mounted turret sequences | Aim generally works; fire input or overall difficulty has an open gap in specific missions — under active investigation, including re-checking which mission this actually applies to |
| SMAW lock-on vs. aircraft | Unconfirmed whether this is even a real bug (the target may simply not be a lockable entity, independent of input device) |
| Real in-game controller options menu | A test version proven safe to inject; real content (sliders, backgrounds) hits a genuine engine limit that isn't solved yet |

## Not Working / Not Implemented Yet

| Feature | Why |
|---|---|
| **Aim assist** | Implemented but disabled by default — target identification is broken (locks onto the wrong things). Don't enable it outside active testing. |
| **Vibration/rumble** | Built, then found to crash the game at startup during testing. Fully disabled rather than shipped broken. |
| Button-glyph controller icons | The asset pipeline is fully built and tested, but nothing renders in-game yet — menus still show keyboard key names even when playing with a controller. |
| Vehicle-exit prompts (e.g. tank exit in "Mind the Gap") | Not wired up yet. |
| Survival debug menu / dev console | The game's real developer console is confirmed permanently disabled in this build — a custom replacement hasn't been built. |
| Multiplayer (`iw5mp.exe`) | **Not started at all.** Separate binary, needs its own full reverse-engineering pass, and there's an open question about anti-cheat exposure that needs resolving first. |

## A Note on Keyboard/Mouse

Keyboard/mouse is meant to remain fully functional and unaffected by this project. It's treated as a secondary-priority input path during testing (controller gets the most thorough verification), but it should never *break* — if you notice a real regression, please report it, this is taken seriously.

## Why Some Things Take a While

This project reverse-engineers the game from scratch — there's no documentation, no SDK, and no dormant "enable controller" switch to flip. Every working feature was found by decompiling the actual game binary, and every fix is verified against a real, live playtest before being called done. See [[Development Notes]] and [[Technical Documentation]] for more on the approach.

## See Also

- [[Compatibility]] — mission-by-mission and client-by-client compatibility
- [[Troubleshooting]] — if you're hitting something not listed here
- [Full internal RE trail on GitHub](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues.md)
