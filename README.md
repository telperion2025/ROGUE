# ROGUE

A from-scratch clone of the classic dungeon-crawling game **Rogue** (Michael Toy, Glenn Wichman, Ken Arnold, ~1980), recreated across multiple vintage computing platforms.

## Doctrine

- **One portable game core, many platform ports.** The game logic (map generation, monsters, items, turn loop, save files) is defined once as platform-neutral pseudocode in `docs/rogue/core-spec.md`, then implemented natively per platform. No port dictates the core; no core constrains a port beyond what the platform can genuinely do.
- **First target platform: the Jupiter Ace** (Jupiter Cantab, 1982) — Z80A @ 3.25 MHz, Ace Forth in 8 KB ROM, 32x24 text display with 128 RAM-redefinable glyphs, 64x48 chunky PLOT graphics, cassette at 1500 baud. Dev harness: our own Jupiter Ace emulator (telperion2025/jupiter_ace), which is complete and battle-tested on the Gorillas project.
- **Pseudocode at this stage.** No game code yet: the repo first holds the design specs, fidelity options, and per-platform dossiers. Implementation begins when the fidelity decision in the design spec is made.
- **House conventions** (as per the Pre1990 / TRS-80 / Olivetti projects): spec before code, [C]/[S]/[TBD] confidence marks, from-scratch implementations, macOS/Linux dev environments, lawful sourcing of any reference material.

## Layout

- `docs/rogue/design-spec.md` — master design spec: fidelity options (OPEN DECISION), core architecture, platform doctrine.
- `docs/rogue/core-spec.md` — the portable game core in pseudocode: level generation, actor model, combat, items, save format.
- `docs/platforms/` — one dossier per platform:
  - `jupiter-ace.md` (first target)
  - `trs80-model-1-3.md`
  - `sinclair-ql.md`
  - `commodore-pet.md`
  - `dragon-32.md`
  - `mattel-aquarius.md`

## History reference

The original Rogue was developed 1980-1983 at UC Berkeley (Toy/Wichman/Arnold), distributed with BSD, and later commercialised by Epyx (A.I. Design). Its source lineage (through Rogue 5.x) has been reconstructed and published by the Roguelike Restoration Project and others; it inspired the entire roguelike genre. Reference details are curated in the docs with lawful-source notes.

## Status

- 2026-11-28: repo created; design-spec, core-spec (pseudocode), and Jupiter Ace dossier committed. Fidelity decision pending.
- 2026-11-28 (2): dossiers added for TRS-80 Model I/III, Sinclair QL, Commodore PET, Dragon 32, Mattel Aquarius. Platform dossiers now cover six machines; port order still TBD #1.
- 2026-12-06: fidelity decided — Option A (close Rogue 5.x clone). Implementation order: CP/M first, Jupiter Ace second.
- 2026-12-07: **CP/M platform live** — ROG80.COM in the cpm_workstation repo, feature-complete for the core-spec (phases 0-7 + 3b), battery 51/51.
- 2026-12-07: **Jupiter Ace platform live** — ROGACE in the jupiter_ace repo (rog/rogace.asm), clean-room Z80 (not Forth), ROM-free bare image at $4000, phases 0-5 complete, battery 51/51 with a byte-exact Python twin on the emulator harness. Feature-complete for the core-spec; see docs/platforms/jupiter-ace.md §7.

## Licence

Copyright (c) 2026 Andrew Christison, under the MIT licence: see [LICENSE](LICENSE).
