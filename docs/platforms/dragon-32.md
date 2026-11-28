# Platform dossier — Dragon 32

Status: DRAFT. No Dragon/CoCo emulator in the fleet yet (6809 core would be new; Dragon Data's machine is CoCo-1-adjacent, so an eventual own emulator shares most of a 6847/SAM/PIA core with a Tandy CoCo one).
Confidence marks: [C] confirmed public fact, [S] supposition, [TBD] open.

## 1. Constraints [C]

- Motorola MC6809 @ 0.895 MHz (European PAL machine), 32 KB RAM (Dragon 64 = 64 KB), Microsoft BASIC in ROM (CoCo-derived), MC6847 VDG + SN74LS783/MC6883 SAM, 2x MC6821 PIA for keyboard/IO.
- Video: text mode is only **32x16** (the VDG's narrow text); PMODE graphics 0-4 up to 256x192 monochrome PMODE 4, interleaved 4-colour modes below that; colour palettes are garish. No redefinable glyphs (6847 internal font, uppercase only).
- Storage: cassette (1200 baud) [S]; DragonDOS cartridge adds disk. 1-bit sound via PIA [S].

## 2. Display strategy [S]

- The 32x16 text grid is too tight for Rogue feel; the right route is **PMODE 4 (256x192 mono) with software-defined 8x8 "glyphs"** — the port draws its own character set, which actually *frees* monster design beyond letters. 256/8 = 32 columns, 192/8 = 24 rows: a 32x22 playfield + message + status, exactly the Ace layout but at crisp mono pixels.
- The 6809 is the best 8-bit CPU for a port of this class [S]: rich addressing modes, great code density for table-driven monster/item data — arguably the most pleasant assembly target of the list.

## 3. Language [S]

- 6809 assembly (asix/cross-c6809 toolchains exist; lwtools/lwasm on macOS/Linux [C]) — interpreted BASIC at 32 columns is not credible for Rogue; asm in PMODE 4 is natural.

## 4. Packaging

- Cassette .cas / DragonDOS .dsk (both formats documented in the CoCo/Dragon community, tooling: lwtools, DragonDOS utilities [S]).

## 5. Test plan

Standard ladder; harness TBD (MAME/XRoar cover the machine well for logic; own emulator if promoted).

## 6. Open items

[TBD] Dev harness (XRoar now vs own 6847/SAM/PIA emulator later — note synergy: a Dragon emulator is ~80% of a CoCo emulator, a campaign target anyway). [TBD] PMODE 4 vs interleaved-colour PMODE (mono recommended: faster, cleaner). [TBD] Sound cue law via PIA bit.
