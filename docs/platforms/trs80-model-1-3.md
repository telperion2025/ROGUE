# Platform dossier — Tandy TRS-80 Model I and III

Status: DRAFT. Dev harness: telperion2025/Tandy_TRS80_Model_3 emulator — **near feature-complete for BOTH machines** (Z80 core, ROM boot, cassette both baud rates, WD1793/WD1771 FDC with JV1/JV3/DMK, tkinter front-end, golden timing traces vs trs80gp).
Confidence marks: [C] confirmed (mostly from our own emulator project), [S] supposition, [TBD] open.

## 1. Constraints [C]

- Model I (1977): Z80 @ 1.774 MHz, 4-16 KB RAM, Level II BASIC (12 KB ROM), 64x16 uppercase-only text at 0x3C00 (Model I in our emulator), 128x48 block graphics (2x3 cells), 1-bit buzzer via port 0xFF, cassette 500/1500 baud, Expansion Interface adds WD1771 disks + 32-64 KB.
- Model III (1980): Z80 @ 2.03 MHz, 16-48 KB, same 64x16 screen + 128x48 block graphics, cassette 500/1500, WD1793 FDC built in.
- Video: **no redefinable glyphs**; character generator is fixed (Model III CG known; MCM6674 in our emulator). Block graphics chars give the cell-style "bitmap" (0x80-0xBF = 2x3 sub-blocks, aliased at 0xC0-0xFF on the Model I [C]).
- Keyboard: full-travel, uppercase only output; arrows on Model III, LEFT/RIGHT on Model I.

## 2. Display strategy [S]

- 64x16 grid — the *most Rogue-native* of all candidate platforms: the original Rogue is 80x24, and the TRS-80's wide 64-column text is the closest vintage approximation. Row 0 = message line, row 15 = status line, rows 1-14 = 64x14 playfield; or a 64x15 playfield with message overlaid last line (TBD).
- All core glyphs available as plain ASCII (@ : # ! ? ) [ . % > letters) — no glyph redefinition needed or possible; monsters are letters (classic), terrain is punctuation.
- Block-graphics chars usable for wall texture if wanted [TBD]; inverse video exists (64-char graphics blocks aside, the Model III supports inverse via bit 7 in some video modes [TBD] — verify; simplest is 64x16 plain text like every real TRS-80 game).
- No colour.

## 3. RAM / speed budget [S]

- Model III 48 KB machine: Option A comfortably fits (original Rogue's 16-bit minis had far less usable); even 16 KB fits Option B/C. Z80 at 2 MHz is plenty for a turn-based game.
- BASIC vs Z80 asm decision [TBD]: interpreted Level II BASIC at 64x16 with full-screen POKE scrolling is workable for Option C; Option A/B want Z80 assembly (our emulator's core exists but this is machine-code on real hardware, not emulation of it — assembler toolchain TBD, e.g. z80asm on macOS/Linux).

## 4. Packaging [C pipeline exists]

- Tape: our Model I/III cassette layers are complete both bauds with CAS/WAV containers (Stage 5). Game ships as a .cas/.wav + (later) bootable disk via minidos-style synthetic boot sector or real DOS file (JV1/DMK writers exist in the emulator).
- Acceptance on the emulator: boot ROM -> game runs, scripted keys, PPM raster captures (the established Stage-6 pipeline).

## 5. Test plan

Standard shakedown ladder Phase 0-5 on the emulator (headless, scripted keys, golden raster diffs); real-hardware smoke possible via Andrew's actual Model III + cassette later [TBD].

## 6. Open items

[TBD] Model I vs III as the primary (recommend Model III: faster, more RAM, single box). [TBD] Assembler + disk vs cassette-only distribution. [TBD] Inverse video law on Model III for hero highlight. [TBD] Buzzer cue mapping (hit/kill/level-up) via port 0xFF 1-bit DAC.
