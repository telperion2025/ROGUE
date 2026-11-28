# Platform dossier — Commodore PET

Status: DRAFT. No PET emulator in the fleet yet — dev harness TBD (VICE covers PET for logic work; house doctrine prefers own emulator eventually [TBD]).
Confidence marks: [C] confirmed public fact, [S] supposition, [TBD] open.

## 1. Constraints [C]

- MOS 6502 @ 1 MHz; models: PET 2001 (1977, 4/8/16/32 KB, 40x25 text, built-in datasette, chiclet keyboard), 40xx series (40-column, 8/16/32 KB, BASIC 2.0), 80xx series (80-column, e.g. 8032 32 KB, BASIC 4.0).
- Video: text only — 40x25 or 80x25 screen RAM + PETSCII graphics charset (line-draw and block semigraphics). **No bitmap mode, no redefinable glyphs, no colour** (monochrome green [2001] or blue-white phosphor [business models]).
- Sound: none on classic PETs (no SID, no buzzer) [C] — silent port.
- Storage: Datasette cassette (C2N), IEEE-488 floppies (2040/4040 on 40xx).

## 2. Display strategy [S]

- 8032's 80x25 is *wider than original Rogue* — a faithful port can run 80x24 with the authentic layout (message top, status bottom). The PET is arguably the most historically apt target of all: original Rogue ran on 80x24 CRT terminals (CRT and ADM-3A class), and the PET's 8032 is that same experience.
- PETSCII provides everything Rogue needs: @ hero, letters, punctuation items, line-draw single/double walls and box-drawing for the map frame [C].
- No attributes per cell — highlight the hero by inverse video (character codes 0x80+ = inverse in PETSCII) [C].

## 3. RAM / language [S]

- 32 KB covers Option A easily; even 16 KB models fit Option B. 6502 asm or BASIC 4.0 (interpreted 40xx BASIC is too slow for full-map redraw at 80 cols? [S] TBD — asm recommended for A/B).

## 4. Packaging

- C2N cassette image (.tap/.t64 via VICE conventions) or PRG; TBD toolchain (cc65 or dasm on macOS/Linux, both house-compatible).

## 5. Test plan

Standard ladder; harness TBD (VICE for logic, own emulator later if the platform is promoted per the pre-1990 campaign — PET is in campaign scope implicitly).

## 6. Open items

[TBD] Target model (recommend 8032 for the 80x24 authentic layout; 4032 fallback for wider reach). [TBD] Dev harness (VICE now vs own emulator first). [TBD] Keymap (PET graphics keyboard quirks vs business keyboard).
