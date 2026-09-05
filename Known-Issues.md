# Known Issues

This is a plain-language, player-facing summary of the current `v0.0.1-x64` line's status. For the full internal reverse-engineering trail behind each item, see [`re_notes/known_issues_x64.md`](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues_x64.md) in the main repo, issue #1.

## Confirmed working, live

Analog movement/look, Sprint, Fire, true hold-to-aim ADS, Reload, weapon switch, Melee, Lethal, Tactical, Jump, Interact, the full Crouch/Prone stance ladder, and pause menu open/close.

## Build-verified, awaiting independent live confirmation

| Feature | Status |
|---|---|
| Jump auto-stand | Standing up automatically from crouch/prone on Jump — deployed, not yet independently confirmed |
| D-pad actionslot | All four directions deployed, not yet independently exercised in a live test |
| Sniper-class Fire/ADS | A real client-side notification the game's own scripting layer can react to, which controller Fire/ADS never sent, is now sent alongside the existing input logic — a fix attempt, not yet confirmed to resolve the reported symptom |
| D-pad Left ("different keys used" report) | Now synthesizes a real keypress instead of calling the native action-slot function directly, matching a real keyboard press — a leading fix, not an independently confirmed root-cause resolution |
| Plugin API | Loader ported, needs no host-code changes; the bundled RGB Text example plugin has its own x64 build config — not yet deployed against a live session |
| Custom Options screen | Wired into the input pipeline; opens via a temporary LB+RB chord while a native menu is active, pending a real fix for the menu-focus detection that would trigger it the normal way |

## Not yet implemented on this line

| Feature | Why |
|---|---|
| Controller-glyph icons, on-screen hint prompts, custom cursor | Confirmed via audit: an honest gap, not a hidden bug. The menu-focus/item-position tracking they depend on hardcodes 32-bit-only pointer/struct assumptions that read misaligned garbage on the current 64-bit binaries (safely caught, never crashes, just always declines to draw) |
| Visual-enhancement suite (render-scale, FSR sharpening, motion blur) | Not yet ported — two engine addresses it depends on have resisted signature-scan-based discovery across multiple exhaustive attempts; next step is live tracing |
| Native DualSense (raw-HID) support, gyro-aim | Existed on the prior 32-bit line, not yet ported |
| Survival's hold-to-ready-up (Y) | Existed on the prior line as a synthesized keypress, not yet ported |
| FXAA, forced MSAA | Checked directly — neither was ever actually built even on the prior line, only ever planned |
| Multiplayer (`iw5mp.exe`) | Not started at all — separate binary, needs its own full reverse-engineering pass |

## A Note on Keyboard/Mouse

Keyboard/mouse is meant to remain fully functional and unaffected by this project. It's treated as a secondary-priority input path during testing (controller gets the most thorough verification), but it should never *break* — if you notice a regression, please report it, this is taken seriously.

## Why Some Things Take a While

This project reverse-engineers the game from scratch — there's no documentation, no SDK, and no dormant "enable controller" switch to flip. The game's own 2026-09-03 recompile from 32-bit to 64-bit invalidated every hook this project had found, so the current line is being rebuilt from that foundation. Every working feature is found by decompiling the actual game binary, and every fix is verified against a real, live playtest before being called done. See [[Development Notes]] and [[Technical Documentation]] for more on the approach.

## See Also

- [[Compatibility]] — mission-by-mission and client-by-client compatibility
- [[Troubleshooting]] — if you're hitting something not listed here
- [Full internal RE trail on GitHub](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/known_issues_x64.md)
