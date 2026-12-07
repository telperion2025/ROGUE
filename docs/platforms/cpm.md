# Platform dossier — CP/M 2.2 (first implementation port)

Status: ACTIVE (2026-12-07). Home repo: telperion2025/cpm_workstation (`ROG80.COM`,
`tools/rogcp.asm`), per its ADVENT80/TET80 resident-program pattern.
Confidence marks: [C] confirmed (from our cpm_workstation project), [S] supposition, [TBD] open.

## 1. Constraints [C]

- 8080 (our emulator core; asm80 syntax subset, origin 0100h, warm boot to A>).
- CP/M 2.2 BDOS: console I/O via fn 2/9, input via fn 6 (E=0FFh polls); command
  tail readable at 005Ch (FCB1), seed = decimal tail number, default 1.
- Console 80x25 with Tier-2 ANSI escapes (ESC[2J, ESC[r;cH, ESC[K — proven by
  NANO80/VI80/TET80). No colour this round.
- TPA on our machine ~50 KB — the roomiest target so far; disk A: via cpmfs.py.

## 2. Display strategy [C]

- 80x25 screen: row 0 = message line; rows 1-22 = 78x22 playfield drawn at
  column 1; rows 23 blank; row 24 = status line.
- Playfield glyphs are printable ASCII, Rogue-native where possible:
  `@` hero, `#` wall, `.` floor, `+` door, `>` stairs, `!` potion, `?` scroll,
  `)` weapon, `[` armour, `,` gold (Rogue uses `:` floor/`;`; we keep `.`),
  `%` food, `/` wand, `=` ring, `,` amulet, `^` trap, letters a-z for monsters.
- Full redraw per turn through a line buffer (TET80-proven), ESC-positioning
  per row; message/status rows redrawn on change.

## 3. RAM budget (Option A) [S]

| Item | Estimate |
|---|---|
| Map 78x22 bytes | 1,716 B |
| Rooms table (9 x 4 B) | 36 B |
| Monsters (26 x 8 B) | 208 B |
| Floor items (40 x 5 B) | 200 B |
| Player, inventory (9 x 4 B), identify flags | ~150 B |
| Tables (monster ladder, item names, effects) | in code image |

Code image estimate 12-20 KB — fits the TPA with room to spare; the map and
entity arrays are direct-page-free RAM cells after the `jmp START` at 0100h
as per ADVENT80/TET80 convention (image grows down from the cells).

## 4. Packaging [C]

- `asm80 -o ROG80.COM --origin 0100h tools/rogcp.asm`; `cpmfs.py put` onto A:.
- No mid-game save (permadeath; core-spec 5). Death/win prints a score line,
  then warm-boots.

## 5. Test plan (shakedown ladder)

Bare-8080 battery `tests/rogue_bare.py` in cpm_workstation (FlatBus/BDOS harness,
starve-on-empty-fn6, TET80-proven) with a **byte-exact Python twin**: the twin
implements the same PRNG (core-spec 6), map generation, spawn tables and combat
laws, and is compared frame-by-frame against the real image.

- Phase 0: boot, seed from command tail, deterministic map generation, draw;
  twin map equality from the same seed.
- Phase 1: 8-way movement + collision, message/status lines, pick up gold/food.
- Phase 2: monster ladder spawns by depth, awake/chase AI, melee combat,
  exp/levels, specials, death screen.
- Phase 3: items — weapons/armour/potions/scrolls/wands/rings/amulet/food;
  identify and call; quaff/read/wield/wear/eat/drop/inventory.
- Phase 4: stairs, depth 26 amulet, ascending with it, win on escape from
  depth 1; lose on death or starvation.
- Phase 5: fidelity polish (traps, hunger messages, aggravation/hallucination
  as scope allows).
- Each phase: twin comparisons + scripted-key runs; push to GitHub per phase.

## 6. Open items

[TBD] Monster special coverage cut-line for Phase 2 (start: steal-gold,
drain-strength, random-walk). [TBD] Whether `t`hrow/`z`ap land in Phase 3
or 5. [TBD] Score line format.