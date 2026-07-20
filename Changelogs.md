# Changelogs

Condensed release history. For the complete, detailed changelog (every fix, every dead end, every commit-level change), see [`PATCHNOTES.md`](https://github.com/k8se10/MW32011NCP/blob/main/PATCHNOTES.md) in the main repo — this page is a summary only.

## v0.2.1 — Alpha (2026-07-20)

Two headline items, both confirmed live:
- **Look acceleration ramp** — controller look now ramps up over 33ms (one 30fps engine frame) after the stick leaves neutral, matching real console MW2/Black Ops behavior, instead of responding instantly.
- **Hold Breath** (L3 while ADS'd on a sniper) is now fully working as genuinely native input, after an extensive debugging pass that traced the bug down to a single stuck byte in the game's own internal state.

## v0.2.0 — Alpha (2026-07-19)

The project's first release tagged as a real milestone rather than incremental groundwork.
- **Sprint** migrated onto its real native kbutton — this made an entire custom stamina/cooldown timer layer unnecessary (removed) and resolved the Extreme Conditioning perk override for free.
- **3 of Survival's 4 real killstreaks** confirmed working (Predator Missile launch, Precision Airstrike, AI squadmate call-in).
- Real D-pad/A menu navigation extended to the main menu and title screen, not just in-game menus.
- A first vibration/rumble implementation was built, found to crash the game at startup, and disabled rather than shipped broken.
- A fully proven, implementation-ready button-glyph icon pipeline (not yet wired into rendering).

## v0.1.3 (2026-07-17)

The biggest research release so far, alongside one real shipped feature:
- **Real native D-pad/A menu navigation** confirmed working live across the main menu, pause menu, and options screens.
- Deep groundwork on a real controller-options-menu injection mechanism, an aim-assist classification fix (not yet live-verified), real vibration trigger points, and an MW3-client-compatibility survey that surfaced the Plutonium anti-cheat risk.

## v0.1.2 (2026-07-16)

Mostly a documentation-accuracy release — several already-shipped features had never been written up. One small non-functional INI comment fix.

## v0.1.1 (2026-07-16)

- Fixed a real regression where controller Sprint hooks were silently breaking vanilla keyboard Shift-to-sprint.
- Fixed ADS look-slowdown inverting look direction at high strength on deep zooms (switched from a linear blend to a power curve).

## v0.1.0-prealpha (2026-07-15)

Initial pre-alpha release. Analog movement, look, and most core buttons (Fire, ADS, Melee, Tactical/Lethal, Jump, Crouch/Prone, Interact/Reload, Sprint, weapon switch, D-pad actionslots, pause menu, Survival ready-up) confirmed working live against `iw5sp.exe`.

## See Also

- [Full PATCHNOTES.md on GitHub](https://github.com/k8se10/MW32011NCP/blob/main/PATCHNOTES.md)
- [GitHub Releases](https://github.com/k8se10/MW32011NCP/releases)
- [[Known Issues]]
