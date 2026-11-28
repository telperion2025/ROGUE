# ROGUE — Master Design Specification

Date: 2026-11-28
Status: DRAFT — fidelity decision open, no code yet.
Confidence marks: [C] confirmed fact, [S] strong supposition, [TBD] open decision.

## 1. Purpose

Recreate the classic game Rogue on multiple vintage platforms, one native implementation per platform, from a single portable game-core specification. This repo is the documentation home: specs, dossiers, and decisions live here first; per-platform code may live here later or in sibling repos (TBD #5).

## 2. OPEN DECISION — fidelity level (blocking, decide before any code)

Three documented options; all three are viable on the Jupiter Ace. **This is the one decision the core-spec pseudocode depth depends on.**

### Option A — Close clone (Rogue 5.x lineage)
- Same feel and content as the BSD/Epyx Rogue: 26-level dungeon (levels 1-20 + 6 "mystery" levels), the monster ladder (k/bat/rattle/acid/cobra/centaur/dragon/troll/griffin/jabberwock/unicorn/wraith/Venus fly-trap/zombie/yeek...), item table (weapons/armour/scrolls/potions/wands/rings/amulets/food), identify-and-usage mechanics, hallucination, aggravation, invisibility, the Amulet of YENDOR as the win object, persistent-but-forgetful monster AI, food clock.
- Cost: the monster/item tables and their interactions are the real bulk of Rogue. Estimated 8-16 KB of code+tables on an 8-bit target [S]. On the stock Jupiter Ace (1 KB user RAM, code in Forth dictionary) this needs a RAM pack as a first-class target; 16 KB pack recommended.
- Payoff: it *is* Rogue; cross-platform comparisons are meaningful and testable against documented game behaviour.

### Option B — Rogue-inspired original
- Rooms-and-corridors map gen, @ hero, descending dungeon, turn-based combat with a compact monster ladder (8-10 monsters), potions/scrolls/gold, permadeath, an Amulet-style win object, but our own names/tables/mechanics.
- Cost: roughly a third of Option A. Fits the stock 3 KB Ace as an aggressive target [S].
- Payoff: full creative control, no fidelity bar to fail.

### Option C — Minimal dungeon crawl
- Map gen + 4-6 monster types + gold + stairs, no items, permadeath. A shakedown-ladder rung rather than the destination.
- Cost: fits stock Ace comfortably; could be a Phase-0 deliverable of either A or B rather than a separate option [S].

**Recommendation on file (not decided):** B, with C as its Phase 0 and A as a stretch once the core proves out across two platforms. [S]

## 3. Architecture doctrine

1. `docs/rogue/core-spec.md` defines the game once, in platform-neutral pseudocode: data model, map generation algorithm, turn loop, combat resolution, item effects, save format. Every port implements this and cites the section it realises.
2. Each platform gets a **dossier** in `docs/platforms/`: constraints (CPU/RAM/display/input/storage), a display strategy mapped to the core's output model, a RAM budget table, a packaging route (tape/disk/executable), and a test plan.
3. Ports are graded against a **shakedown ladder** (as per the coding-fleet doctrine): Phase 0 boot/map draw -> Phase 1 movement+collision -> Phase 2 monsters+combat -> Phase 3 items -> Phase 4 win/lose+save/load -> Phase 5 fidelity polish. A platform port is "complete" at the highest phase its dossier declares.
4. The core's output model is deliberately abstract: a **grid of cells**, each a glyph index + colour attribute (colour optional per platform), plus a **message line** and a **status line**. Platforms map this to whatever they have (text cells, chunky pixels, redefined glyphs).

## 4. Platform roadmap

| Order | Platform | Status | Notes |
|---|---|---|---|
| 1 | Jupiter Ace | dossier written | first target; dev on our own emulator, acceptance on real-ROM emulator runs + .tap packaging |
| 2 | TBD | — | candidates: TRS-80 Model I/III (own emulator exists), BBC Micro Model B (in collection), ZX Spectrum (in collection), C64 (in collection), CP/M via the TRS-80/Z80 assets |
| — | others | — | chosen after port 1 completes Phase 2 [TBD] |

[TBD #1] Which platform is second. [TBD #2] Whether platform code lives in this repo (monorepo) or per-platform repos under a common docs pointer. [TBD #3] Save-game policy per platform (Rogue's save-quit-delete is part of the original's design; vintage tape ports may replace it with a "graveyard" high-score tape block). [TBD #4] RNG doctrine: the core spec fixes a seeded deterministic PRNG definition so every platform generates identical dungeons from the same seed, making cross-platform verification possible. [TBD #5] Repository layout (see #2). [TBD #6] Colour: core emits attributes; only platforms with colour (BBC/Spectrum/C64) honour them.

## 5. Historical reference & lawful sourcing

- [C] Rogue originated ~1980 (Toy/Wichman), with Ken Arnold joining for the curses-based BSD versions; commercialised by A.I. Design / Epyx (~1983-1985).
- [C] The classic free lineage is Rogue 5.3/5.4 (BSD-derived); source reconstructions are published (Roguelike Restoration Project; the 5.4.4 "as-freed" line). We treat published Rogue sources as *reference reading*, same doctrine as ROM listings in the emulation projects: learn laws from them, write our own code, commit no third-party source text to this repo.
- [TBD #7] Curate a resources/rogue.md with specific lawful URLs (source reconstructions, manual scans, "Rogue: The Adventure Game" docs) before implementation begins.
