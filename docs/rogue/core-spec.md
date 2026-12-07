# ROGUE — Portable Core Specification (pseudocode)

Status: Option A depth (decided 2026-12-07). First port: CP/M (docs/platforms/cpm.md).
Confidence marks: [C] confirmed against documented Rogue behaviour, [S] supposition, [TBD] open.

## 0. Output model (normative for every port)

```
Screen = Grid(W x H cells) + MessageLine(1 row) + StatusLine(1 row)
Cell   = { glyph: int, attr: colour|none }
```

- Grid dimensions are platform-chosen (CP/M: 78x22 playfield, Ace 32x22, TRS-80 64x15). The core must not assume a fixed W/H; map generation parameterises to the platform's grid. Minimum viable grid 32x16 [S].
- MessageLine: last game message, e.g. "the hobgoblin hits you". StatusLine: floor, HP, strength, gold, level, exp, food (and platform-optional armour/weapon).
- Cell glyphs are drawn from the core's glyph table; platforms remap indices to their own characters or redefined fonts.

## 1. Data model (Option A)

```
GameState:
  seed : uint16        # normative PRNG state (section 6)
  depth : int           # dungeon level, 1..26
  map   : Grid<Cell>    # terrain layer: WALL FLOOR DOOR CORRIDOR STAIRS
  items : list<Item>    # on-floor items
  monsters : list<Monster>
  player : Actor
  inventory : list<Item>
  messages : ring buffer
  flags  : {over: win|lose|none, amulet: bool, ...}

Item  = {class: weapon|armour|scroll|potion|wand|ring|food|gold|amulet,
         subtype, enchant, cursed?, position, identified?}
Monster = {type: index into the a-z monster table, hp, position, state}
Actor = {hp, maxhp, strength, level, exp, armour, weapon, food, gold, position}
```

## 2. Level generation (Rogue's documented algorithm) [C in outline]

```
generate(depth, rng):
  rooms = []                       # up to 9 rooms on a 3x3 room grid
  for each slot in 3x3 grid, with rng skip:
    room = {x,y,w,h random within slot}
    carve room as FLOOR, surround with WALL, doors on edges
    remember room in rooms
  connect: for each pair of adjacent rooms (in rng order):
    if not already connected: corridor(x0,y0 -> x1,y1)   # L-shaped, rng picks leg order
  place STAIRS in a random room != player start room
  if depth == 26: place AMULET else: scatter items/monsters per depth-scaled tables
  place player at centre of rooms[0]
```

Rooms are whole-room connected (no door-sharing); the exact skip and sizing rolls
are fixed by each port's realised constants and cited (CP/M: docs/11-rog80-cpm-spec.md
in cpm_workstation). [S] verify against the 5.x reference reading.

## 3. Turn loop

```
loop:
  msg <- read_input() -> player action (move/attack diagonals included, use item,
        descend, rest, search, quaff/read/wield/wear/eat/drop, inventory, call, quit)
  resolve player action (costs one turn unless blocked)
  for each monster: monster_turn(monster)     # awake monsters chase; specials fire
  regenerate player (hp regen on rest ticks, hunger ticks down, effect durations)
  render; update message/status lines
  lose when player.hp <= 0; win when player ascends from depth 1 carrying the amulet
```

## 4. Combat (documented Rogue idiom, simplified forms marked [S])

```
attack(attacker, defender):
  hit = d20 roll vs (attacker level + weapon bonus + str bonus)  [S simplified]
  if hit: damage = roll(weapon dice) + str bonus + enchant
          defender.hp -= max(0, damage - defender.armour)
monster specials (per table): steal gold + teleport, drain strength, paralyse,
       confuse, disguise as item, random-walk, etc.
player exp/level: killing a monster grants exp; thresholds raise level and maxhp.
```

## 5. Save format

[TBD #3] Per-platform. CP/M: no mid-game save (permadeath, ADVENT80-style); a
score line at death. Cassette platforms: "graveyard/score tape".

## 6. Determinism (NORMATIVE, fixed 2026-12-07)

- The core PRNG is a 16-bit LCG: **`seed = (seed * 25173 + 13849) mod 65536`**.
- Every random draw is `seed` (after update) used as follows: `RAND(n) = seed mod n`
  for ranges; `COIN() = seed AND 1`. All ports implement this bit-identically
  (16-bit multiply and add, wrap at 2^16), so seed S + depth D generates the
  same dungeon and the same game on every platform. This is the cross-platform
  acceptance lever.
- CP/M port takes the seed from the command tail (`ROG80 1234`), default 1.

## 7. Pseudocode completeness plan

Sections 1-6 now at Option A depth as realised by the CP/M port (cite as it lands);
remaining Option A detail (full scroll/wand/ring effect tables, hallucination,
invisibility, aggravation, traps) is locked as ROG80 reaches the corresponding
shakedown phases, and each locked section is normative for later ports.