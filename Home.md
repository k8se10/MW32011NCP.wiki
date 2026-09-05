# MW3 (2011) Native Controller & Enhancement Project

Welcome to the wiki for **MW32011NCP** — a from-scratch native controller and enhancement project for **Call of Duty: Modern Warfare 3 (2011, IW5 engine)**, covering **Campaign and Survival**.

MW3 (2011) shipped on PC with **zero working controller input path** — no `xinput`/`dinput8` import anywhere in the binary, no hidden setting to unlock. This project doesn't fake keyboard/mouse input under a mapper tool; it hooks the game's own real engine functions directly, so analog movement, look, and most buttons are driven through the exact same internal calls a real keyboard/mouse player uses — just fed from a controller instead. See [[Technical Documentation]] for how that actually works.

> **Status: ALPHA, `v0.0.1-x64` line.** On 2026-09-03 MW3 received its first real binary update in the game's history, recompiling the game from 32-bit to 64-bit — a hard architectural break that invalidated every hook the prior line had. The old 32-bit line is fully discontinued; this wiki, like the rest of the project, now describes the 64-bit rebuild. **No release is currently available.**

## Current progress

Since the recompile, the project has rebuilt its core:

- **Every core gameplay control implemented and build-verified**, most confirmed live: analog movement/look, Sprint, Fire, true hold-to-aim ADS, Reload, weapon switch, Melee, Lethal, Tactical, Jump, Interact, the full Crouch/Prone stance ladder, and pause menu open/close.
- **The plugin API is ported** — needed no host-code changes, since the loading infrastructure was already architecture-neutral.
- **The custom Options screen is wired into the input pipeline**, opening via a temporary chord pending a deeper fix.
- **Two real bug fixes shipped, awaiting live confirmation**: a fix attempt for sniper-class weapons' Fire/ADS, and a fix for D-pad Left's squadmate-call-in behavior.

**Not yet on this line**: controller-glyph icons, on-screen hint prompts, the custom cursor, native DualSense support, and the full visual-enhancement suite (internal render scale, FSR sharpening, motion blur) that shipped on the prior 32-bit line. See [[Known Issues]] for the complete, live-updated status.

**Release gate**: no `-x64` release ships until this reaches the same feature completeness the prior line reached before being discontinued.

## Feature Status

Everything below is organized by real confidence level. If something isn't listed, treat it as untested.

### ✅ Confirmed live
- Analog movement (left stick) and analog look (right stick), independent sensitivity
- Fire, ADS (true hold-to-aim), Reload, Melee, Tactical/Lethal, Jump, Interact
- Sprint
- Crouch/Prone 3-state stance ladder (tap vs. hold)
- Pause menu open and close

### 🟡 Build-verified, awaiting independent live confirmation
- Jump auto-stand, D-pad actionslot navigation
- A fix attempt for sniper-class Fire/ADS
- D-pad Left's squadmate-call-in fix
- The plugin API and its bundled example plugin
- The custom Options screen (temporary open method)

### ⬜ Not yet implemented on this line
- Controller-glyph icons, on-screen hint prompts, the custom cursor
- The visual-enhancement suite (render scale, FSR sharpening, motion blur)
- Native DualSense support, gyro-aim
- Survival's hold-to-ready-up
- Multiplayer (`iw5mp.exe`) — not started at all

## Wiki Pages

- [[Installation Guide]] — how to install (once a release exists)
- [[Controller Setup]] — the full control map
- [[Configuration]] — every tunable setting
- [[Compatibility]] — client and mission-by-mission compatibility
- [[Known Issues]] — the honest, current breakdown of what works
- [[Troubleshooting]] — common problems and fixes
- [[FAQs]] — frequently asked questions
- [[Technical Documentation]] — how the project actually works under the hood
- [[Development Notes]] — project stages, testing philosophy, contributing

## Links

- [GitHub Repository](https://github.com/k8se10/MW32011NCP)
- [Report an Issue](https://github.com/k8se10/MW32011NCP/issues)
