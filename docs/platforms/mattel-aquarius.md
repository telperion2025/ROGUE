# Platform dossier — Mattel Aquarius

Status: DRAFT. No Aquarius emulator in the fleet; public references (Wikipedia; the archived Aquarius FAQ/Theory of Operation at aqemu.classicgaming.gamespy.com via kontek.net) are the oracle for now.
Confidence marks: [C] confirmed public fact, [S] supposition, [TBD] open.

## 1. Constraints [C]

- Radofin-designed, released by Mattel Electronics June 1983, discontinued October 1983 — "a system for the seventies". Z80A @ 3.5 MHz (some units NEC D780C/HD64180-compatible), **4 KB RAM stock**, subset of Microsoft BASIC in ROM, rubber chiclet keyboard, cassette for storage.
- Video: **40x24 colour text** — 16 foreground + 16 background colours, per-cell colour RAM. **No all-points-addressable bitmap mode**; the character set compensates with many tiles/sub-tiles and block semigraphics characters [C].
- Memory map (stock BASIC): screen RAM at $3000 (40x24=960 bytes), colour RAM at $3400 (960 bytes) [C per archived FAQ POKE tables]; with RAM carts, character-definition RAM appears in the $C000 cartridge window ($C000-$C3C0 chars + $C400-$C7C0 colours) [C per Theory of Operation].
- Peripherals: 4/16/32 KB RAM cartridges; Mini-Expander adds GI AY-3-8910 sound chip + game pads (both prized by homebrew, which is active on this platform [C]).

## 2. Display strategy [S]

- 40x24 colour grid: rows 0/23 message+status, 40x22 playfield — the *richest colour-text* target on the list: red monsters, gold treasure, etc., at zero rendering cost.
- Stock machine: no glyph redefinition (cart window only) [C] — but the built-in tile/semigraphics charset gives decent wall/door/terrain options [C]. With the 16 KB cart: full custom glyph set in $C000 window, enabling a proper dungeon font.
- BASIC in 4 KB: viable for Option C as a curiosity; the homebrew-proven route is Z80 asm with a RAM cart [S].

## 3. RAM / fit verdict [S]

- Stock 4 KB (~1.7 KB free under BASIC [S]): Option C only, and even that is heroic — the purest constraint puzzle on the list, appealing for the same reasons as the stock 1 KB Ace. With the 16 KB RAM cart: Option B comfortable, A tight-but-possible [S].

## 4. Packaging

- Cassette (the machine's native medium; Aquarius tape format documented in the homebrew community [S]); cartridges for asm builds.

## 5. Test plan

Standard ladder; harness TBD (existing community emulators for logic; candidate own-emulator target later — small Z80 machine, and we already own a proven reusable Z80 core + house tape-codec patterns).

## 6. Open items

[TBD] Stock vs RAM-cart as first-class target (recommend: cart-equipped machine for A/B, stock as the C-only stretch, mirroring the Ace doctrine). [TBD] Dev harness choice. [TBD] AY-3-8910 cues via Mini-Expander — the only platform here with a real sound chip (make it the audio showcase port [S]).
