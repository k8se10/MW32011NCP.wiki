# Changelogs

Condensed release history. Full, itemized detail lives in [`PATCHNOTES.md`](https://github.com/k8se10/MW32011NCP/blob/main/PATCHNOTES.md) in the main repo.

## v0.0.1-x64 — Unreleased

The first release on the `-x64` line, rebuilding this project from scratch against MW3's recompiled 64-bit binaries. Every core gameplay control is implemented and build-verified, most confirmed live: analog movement/look, Sprint, Fire, true hold-to-aim ADS, Reload, weapon switch, Melee, Lethal, Tactical, Jump, Interact, the full Crouch/Prone stance ladder, and pause menu open/close. The plugin API is ported, and the custom Options screen is wired in (temporary open method). Not yet on this line: controller-glyph icons, on-screen hint prompts, the custom cursor, and the visual-enhancement suite that shipped on the prior 32-bit line. **This release has not shipped** — see [[Home]] for the release gate.

## Prior line (`-x86`, discontinued)

MW3 (2011) received its first-ever binary update on 2026-09-03, recompiling the game from 32-bit to 64-bit — a hard architectural break for every hook the prior line had found. All support for the entire `-x86` release line (every version through `v0.3.5-x86`) was discontinued the same day, and every release was subsequently archived on both GitHub and Nexus. That line's full changelog history is preserved in this project's GitHub repository under `legacy-x86-docs/PATCHNOTES.md`.

## See Also

- [[Home]] — current status
- [[Known Issues]] — live, per-feature detail
