# Platform dossier — Jupiter Ace (first target)

Status: DRAFT. Dev harness: telperion2025/jupiter_ace emulator (complete, tested via Gorillas).
Confidence marks: [C] confirmed (from our emulator project), [S] supposition, [TBD] open.

## 1. Constraints [C]

- Z80A @ 3.25 MHz; Ace Forth in 8 KB ROM; kernel calls callable from user code.
- Display 32x24 text; 128 glyphs RAM-redefinable (glyph RAM is writable; readable font copy in ROM at $1D7A); bit-7 screen byte = inverse video.
- 64x48 chunky PLOT graphics exist but are coarser management per byte; text mode with redefined glyphs is the right rendering route for Rogue [S].
- Stock machine: 1 KB user RAM at $3C00 (+ RAM packs 16/32/48 KB from $4000). Kernel + dictionary live below.
- Cassette: 1500-baud dictionary saves (SAVE/LOAD), .tap container; two-block program structure proven (our tape laws are fully documented in the emulator project).
- Sound: CPU-driven buzzer (BEEP), one-bit.

## 2. Display strategy [S]

- 32x24 screen. Row 0 = message line, row 23 = status line; rows 1-22 = a 32x22 playfield grid (cf. core-spec 0).
- Glyph budget: use printable ASCII where possible (@ player, : floor, # wall, > stairs, ! potion, ? scroll, ) weapon, [ armour, . gold, % food, , amulet-ish); reserve ~10 redefined glyphs for monsters not coverable by letters, drawn via direct char-RAM writes (law known [C]: char store at $2800 bank, write-only, readable copy pre-copied to glyph RAM by ROM — write glyph RAM itself).
- Inverse video (bit 7) for highlighted states (e.g. hero on stairs), free per-cell.

## 3. RAM budget (fidelity B, stock-machine aspiration) [S]

| Item | Estimate |
|---|---|
| Map 32x22 bytes (terse packed: 2 cells/byte) | 352 B |
| Monsters (~12 x 8 B) | 96 B |
| Items on floor (~15 x 6 B) | 90 B |
| Player + inventory + tables headroom | ~300 B |
| Forth dictionary overhead + code | the real constraint |

Conclusion [S]: Option C fits stock; Option B is tight-but-plausible on stock and comfortable on a 16 KB pack; Option A needs 16-48 KB pack. Same doctrine as Gorillas: stock 3 KB machine as first-class acceptance target, ROM assembler fallback only if interpreted Forth measures too slow (probe needed: monster-loop iteration rate).

## 4. Packaging [C pipeline exists]

- Save the game as a Forth dictionary to .tap via the emulator's blank-tape recorder (Gorillas-proven); two standalone dictionary blocks is the proven pattern.
- Distribute as .tap + .wav through the emulator pipeline; screenshots/acceptance via the established SVG-capture workflow.

## 5. Test plan (shakedown ladder)

- Phase 0: boot, draw a fixed test map on the grid, message/status lines live.
- Phase 1: move @ with collision; corridor/door transitions.
- Phase 2: place monsters from a table; chase-and-fight; hp/status updates; BEEP hit/kill cues.
- Phase 3: items: pickup, inventory screen, quaff/read effects, gold.
- Phase 4: stairs, depth increments, amulet, win/lose screens; score-block save to tape.
- Phase 5 (only after fidelity decision): polish per chosen option.
- Each phase: headless emulator run with scripted keys + SVG capture, as per the Gorillas and all-games sessions.

## 6. Open items

[TBD] RNG seed entry (input at title vs tape-block header). [TBD] Inventory UI within 32 cols (scrolling list). [TBD] Monster AI budget vs Forth speed — schedule a probe before Phase 2 (cf. Gorillas probe doctrine). [TBD] Whether redefined glyphs can be pre-seeded at tape-build time to avoid runtime glyph churn.
