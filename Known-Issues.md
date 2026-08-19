# Known Issues

This is a plain-language, player-facing summary, current as of **v0.3.3 (2026-08-18)**. For the full internal reverse-engineering trail behind each item (function addresses, disassembly notes, live-test evidence), see [`re_notes/known_issues.md`](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues.md) in the main repo — issue numbers below reference entries there.

## Partial — Works, With a Known Gap

| Feature | The gap | Cite |
|---|---|---|
| Predator Missile guidance | Launch works fine; steering the missile after firing doesn't yet — the real mechanism is found, the actual fix isn't implemented | #29/#30 |
| Back button | Implemented and builds clean, but hasn't been separately confirmed working in an actual play session yet | #28 |
| DPV (Hunter Killer) | Movement works, aiming doesn't | #30 |
| Mortar (Goalpost) | Aim works, fire input not wired up | #30 |
| Mounted M2 turret (Goalpost) | Works, but feels too hard — cause not yet diagnosed, likely the same missing-aim-channel cause as DPV | #30 |
| SMAW lock-on vs. aircraft | Unconfirmed whether this is even a real bug | — |
| Real in-game controller options menu | A full replacement screen exists (every real vanilla tab, real rebind capture) but ships as a **PREVIEW/WIP** feature — off by default, not yet played, missing a window-mode setting, resolution scaling unverified | #66 |
| Highlighted-item A-glyph (menu navigation) | Shown only on a live-verified allowlist (main menu, Campaign hub, two popups) — every other menu screen shows no glyph at all rather than a possibly-wrong one, pending individual re-verification | #51 |
| Vibration/rumble | Fire and damage rumble both physically confirmed working. Doesn't register hits absorbed by Survival's purchasable Body Armor (a separate value not yet located in memory); in 2-player Survival co-op, damage-rumble disables itself entirely rather than risk triggering off a teammate's hits | #24/#63/#79 |
| Auto-mantle while sprinting | **Confirmed working (v0.3.3)** after a real coupling bug was found and fixed — still ships **off by default** (`AutoMantleEnabled=0`), opt-in by design, not because it's broken | #62 |
| DualSense (USB) | Implemented, but **has never been independently confirmed working against real hardware** — don't assume it works just because it's shipped | #76 |

## Not Working / Not Implemented Yet

| Feature | Why | Cite |
|---|---|---|
| **DualSense over Bluetooth** | Stick input is confirmed **garbled/unusable** on real hardware. Three real, evidence-backed fixes shipped (axis inversion, poll-priority contention, CRC validation) — symptom unchanged, root cause still not found. USB is untouched by this and covered by the row above instead | #77 |
| **Aim assist** | **Permanently removed** (v0.2.2), not just disabled — a from-scratch implementation was built and its math confirmed correct, but reading gameplay-entity memory to adjust aim was judged too close to a soft-aimbot from an anti-cheat perspective and cut entirely rather than shipped. Not coming back in its old form | #15/#16/#33 |
| Dog/hyena melee-struggle prompts (Survival) | Real icon assets confirmed (plain silhouettes, not the interactive prompt itself) — no safe way to verify the actual escape-prompt text without reaching a live encounter, so nothing implemented blind | #78 |
| Per-animation-step reload vibration | Deliberately deferred, committed final-scope item — real per-weapon timing data already found, still needs a genuine "reload is happening" trigger | #63 |
| Vehicle-exit prompts (e.g. tank exit in "Mind the Gap") | Not wired up yet | — |
| Survival debug menu / dev console | The game's real developer console is confirmed permanently disabled in this build — a custom replacement hasn't been built | — |
| Multiplayer (`iw5mp.exe`) | **Not started at all.** Separate binary, needs its own full reverse-engineering pass, and there's an open question about anti-cheat exposure that needs resolving first | — |

## An Open Investigation

**A residual performance dip when looking toward enemies** remains after v0.3.3's main stutter fixes (which resolved the far larger, extended-session hitching). Real captured data shows none of this project's own instrumented code correlated with it — leading theory is genuine GPU-side rendering cost this project's CPU-side timing can't cleanly catch, not yet confirmed. See #79.

## A Note on Keyboard/Mouse

Keyboard/mouse is meant to remain fully functional and unaffected by this project. It's treated as a secondary-priority input path during testing (controller gets the most thorough verification), but it should never *break* — a real regression has happened before and was fixed (#10); if you notice one, please report it, this is taken seriously.

## Why Some Things Take a While

This project reverse-engineers the game from scratch — there's no documentation, no SDK, and no dormant "enable controller" switch to flip. Every working feature was found by decompiling the actual game binary, and every fix is verified against a real, live playtest before being called done. See [[Development Notes]] and [[Technical Documentation]] for more on the approach.

## See Also

- [[Compatibility]] — mission-by-mission and client-by-client compatibility
- [[Troubleshooting]] — if you're hitting something not listed here
- [Full internal RE trail on GitHub](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues.md)
