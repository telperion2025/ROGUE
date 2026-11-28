# Platform dossier — Sinclair QL

Status: DRAFT. Dev harness: telperion2025/Sinclair_QL_emulation emulator — **in progress** (68008 core mature, 15 core bugs fixed, IPC + zx8302 functional; boot currently blocked at the Minerva frame-28 race [see that project's session log]). Serious QL porting waits for the emulator to reach a stable SuperBASIC prompt.
Confidence marks: [C] confirmed (from our QL emulator project), [S] supposition, [TBD] open.

## 1. Constraints [C]

- Motorola 68008 @ 7.5 MHz, 128 KB RAM, QDOS/Minerva ROM, SuperBASIC.
- ZX8301 video: MODE 4 = 512x256, 4 colours (black/white/red/green) 16 KB screen; MODE 8 = 256x256, 8 colours 32 KB. Screen at 0x20000.
- ZX8302: IPC keyboard (8049), 2 microdrive slots (MDV1/2, .mdv images), 2 RS-232 ports, RTC.
- No sound chip [C] (speaker via IPC only exists on later/clone hardware [S]) — skip audio cues or repurpose.

## 2. Display strategy [S]

- The QL is the *luxury* port: by far the most CPU/RAM of the platform list. Natural rendering = a MODE 4 window, Toolkit-2 console at 512x256 with 8x8 cells = 64x32 grid — room for a 64x24 playfield + message + status, faithful to original Rogue proportions.
- Alternatively define custom QL font glyphs (QDOS $FONT? [TBD] custom font support in a raw window) for @ and monsters; simplest is stock font + 4-colour attribute play per cell (e.g. red monsters, green stairs).
- QL特有的 advantage: 32-bit 68008 code density and 128 KB mean Option A (close 5.x clone) is *comfortable* — this is the platform where fidelity A is easiest [S].

## 3. Language decision [TBD]

- SuperBASIC (interpreted, slow-ish but the machine is fast — plausible for Option C/B prototypes) vs BCPL/C68/assembly (authentic toolchains exist; gcc6809? — actually QL toolchain = C68 or qc/qq [S]) — TBD when the port starts.

## 4. Packaging

- Microdrive .mdv cartridge file or basic executable; emulator accepts .mdv eventually (MDV bitstream still TBD in the emulator project).

## 5. Test plan

Standard ladder Phase 0-5 on the emulator once boot is stable; acceptance = boot Minerva -> load from MDV -> play; raster captures.

## 6. Open items

[TBD] Blocked-by: emulator frame-28 race fix. [TBD] Language/toolchain. [TBD] Custom font support law. [TBD] Microdrive bitstream law (needed for packaging).
