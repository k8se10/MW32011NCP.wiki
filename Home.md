# MW3 2011 Native Controller Project

Welcome to the wiki for **MW32011NCP** — a from-scratch native controller project for **Call of Duty: Modern Warfare 3 (2011, IW5 engine)**, covering **Campaign and Survival**.

MW3 (2011) shipped on PC with **zero working controller input path** — no `xinput`/`dinput8` import anywhere in the binary, no hidden setting to unlock. This project doesn't fake keyboard/mouse input under a mapper tool; it hooks the game's own real engine functions directly, so analog movement, look, and most buttons are driven through the exact same internal calls a real keyboard/mouse player uses — just fed from a controller instead. See [[Technical Documentation|Technical-Documentation]] for how that actually works.

> **Status: ALPHA — v0.2.1 (2026-07-20).** Not feature-complete, not fully tested end-to-end. Multiplayer (`iw5mp.exe`) hasn't been started at all. Read **Feature Status** below before assuming anything works — this project is deliberately honest about what's confirmed vs. not.

## Feature Status

Everything below is organized by real confidence level: ✅ has been personally live-tested during actual play, 🟡 works with a known gap, ⬜ doesn't work yet. If something isn't listed, treat it as untested.

### ✅ Fully working (live-confirmed)
- Analog movement (left stick) and analog look (right stick), independent sensitivity, no mouse-pipeline interference
- Fire, ADS (true hold-to-aim), Melee, Tactical/Lethal, Jump
- Crouch/Prone 3-state stance ladder (tap vs. hold)
- Interact vs. Reload on the same button (hold vs. tap, like console)
- Weapon switch, D-pad actionslots (killstreaks/attachments)
- **Sprint** — real native kbutton, engine's own stamina/recovery timer and Extreme Conditioning perk both apply automatically
- **Hold Breath** (L3 while ADS'd on a sniper) — steadies aim while held, real native kbutton
- Pause menu open/close, B-to-back-out-of-menus
- Full D-pad + A menu navigation — main menu, title screen, pause menu, options (including slider value adjustment), buy-stations
- Survival ready-up, 3 of 4 Survival killstreaks (Predator Missile launch, Precision Airstrike, AI squadmate call-in)
- Button/stick layout presets, including `TacticalLefty`
- Console-accurate look acceleration ramp

### 🟡 Partial (works, with a known gap)
- Predator Missile's post-fire guidance (launch works, steering the missile doesn't yet)
- Back button (implemented, not yet separately confirmed live)
- DPV, Mortar, and mounted-turret sequences in specific missions — aim or fire input has a gap
- Real in-game controller options menu — proven for bare content, blocked on a real engine limit for actual sliders/backgrounds

### ⬜ Not working yet
- Aim assist (implemented but disabled — target classification is broken)
- Vibration/rumble (implemented, crashed the game at startup, disabled pending a safer approach)
- Button-glyph controller icons (menus still show keyboard key names)
- Multiplayer (`iw5mp.exe`) — not started at all

Full detail, always current: [README.md on GitHub](https://github.com/k8se10/MW32011NCP#readme).

## Wiki Navigation

- [[Installation Guide|Installation-Guide]] — how to install/uninstall, first launch, updating
- [[Controller Setup|Controller-Setup]] — the full control map and button/stick layout presets
- [[Configuration|Configuration]] — every `mw3ncp_config.ini` setting explained
- [[Compatibility|Compatibility]] — supported clients/platforms, missions tested so far, the Plutonium warning
- [[Troubleshooting|Troubleshooting]] — common problems and what to check
- [[Known Issues|Known-Issues]] — what's broken and why, in plain language
- [[FAQs|FAQs]] — quick answers to common questions
- [[Changelogs|Changelogs]] — release history
- [[Development Notes|Development-Notes]] — project stages, contributing, testing philosophy
- [[Technical Documentation|Technical-Documentation]] — architecture, how the hooking works, the RE approach

## ⚠️ Before You Install

**Do not use this project with Plutonium multiplayer.** Plutonium's anti-cheat bans DLL injection and memory access — a 7-day ban on first offense, permanent after. This project's proxy-DLL/hooking architecture is exactly what that system is built to catch, regardless of being input-only. See [[Compatibility]] for full detail.

This project supports **retail Steam Campaign and Survival only** right now.
