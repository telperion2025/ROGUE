# ROGUE — Portable Core Specification (pseudocode)

Status: DRAFT skeleton — depth depends on the fidelity decision (design-spec section 2).
Confidence marks: [C] confirmed against documented Rogue behaviour, [S] supposition, [TBD] open.

## 0. Output model (normative for every port)

```
Screen = Grid(W x H cells) + MessageLine(1 row) + StatusLine(1 row)
Cell   = { glyph: int, attr: colour|none }
```

- Grid dimensions are platform-chosen (e.g. Ace 32x22 playfield, TRS-80 64x15, BBC 40x25). The core must not assume a fixed W/H; map generation parameterises to the platform's grid. [TBD] minimum viable grid size (S: 24x16).
- MessageLine: last game message, e.g. "the hobgoblin hits you". StatusLine: floor, HP, strength, gold, level, food, and (platform-optional) armour/weapon.
- Cell glyphs are drawn from the core's glyph table; platforms remap indices to their own characters or redefined fonts.

## 1. Data model (fidelity B draft)

```
GameState:
  seed        : uint          # fixed deterministic PRNG (see 6.0)
  depth       : int           # dungeon level
  map         : Grid<Cell>    # terrain layer
  items       : list<Item>    # on-floor items
  monsters    : list<Monster>
  player      : Actor
  inventory   : list<Item>
  messages    : ring buffer
  flags       : {over: win|lose|none, hallucinating, blind, ...}

Cell(terrain) in {WALL, FLOOR, DOOR, CORRIDOR, STAIRS_DOWN, STAIRS_UP?}
Item  = {class: weapon|armour|potion|scroll|food|gold|amulet, subtype, enchant, cursed?, position, identified?}
Monster = {type: index into monster table, hp, position, state}
Actor = {hp, maxhp, strength, level, exp, armour_class, weapon, food, gold, position}
```

## 2. Level generation (Rogue's documented algorithm, simplified) [C in outline]

```
generate(depth, rng):
  rooms = []                       # up to 9 rooms on a 3x3 room grid
  for each slot in 3x3 grid, with rng skip:
    room = {x,y,w,h random within slot}
    carve room into map as FLOOR, surround with WALL, doors on edges
    remember room in rooms
  connect: for each pair of adjacent rooms (in random order):
    if not already connected: corridor(x0,y0 -> x1,y1)   # L-shaped, rng picks leg order
  place STAIRS_DOWN in a random room != player start room
  if depth == max: place AMULET
  scatter items per depth-scaled tables; scatter monsters per depth-scaled tables
  place player at centre of rooms[0]
```

[S] The original uses exactly this nine-room-on-3x3-grid law with whole-room connections; verify details against the Rogue 5.x reference when the fidelity decision is made.

## 3. Turn loop

```
loop:
  msg <- read_input() -> player action (move/attack, use item, descend, rest, quaff/read/wield/wear, drop, throw)
  resolve player action (may take multiple time units)
  for each monster with time budget: monster_turn(monster)
  regenerate player (hp regen ticks, hunger ticks, effect durations)
  render delta to screen; update message/status lines
  if player.hp <= 0: lose; if player has amulet and ascends from depth 1: win
```

## 4. Combat (fidelity B draft)

```
attack(attacker, defender):
  hits = rng() - (attacker.level + dex bonus) < 0
  if hits: damage = roll(base + str bonus + enchant) ; defender.hp -= max(0, damage - defender.armour)
```

[C] Original Rogue's to-hit and damage formulas are documented in the freed sources; the fidelity decision picks exact-vs-simplified.

## 5. Save format [TBD #3]

Per-platform; on cassette platforms likely "graveyard/score tape" instead of mid-game saves. Core defines the *concept*: serialise state, or serialise a score record.

## 6. Determinism (normative)

- [TBD #4] The core fixes one PRNG definition (S: a 16-bit or 32-bit LCG with documented constants, seeded from a 16-bit seed). All ports implement it bit-identically so seed S + depth D generates the same dungeon everywhere. This is the cross-platform acceptance lever.

## 7. Pseudocode completeness plan

Sections 1-6 expand per-fidelity after the decision: Option A adds the full monster table (26 types), item tables with all scroll/potion/wand effects, rings, hallucination/invisibility/aggravation, the 26th-level loop (Amulet only, guaranteed magic), and food-clock tuning; Option B locks a ~10-monster table and a compact item set.
