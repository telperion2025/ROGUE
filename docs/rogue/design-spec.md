# ROGUE — Master Design Specification

Date: 2026-11-28; updated 2026-12-07.
Status: FIDELITY DECIDED (A); first implementation port: CP/M (ROG80).
Confidence marks: [C] confirmed fact, [S] strong supposition, [TBD] open decision.

## 1. Purpose

Recreate the classic game Rogue on multiple vintage platforms, one native implementation per platform, from a single portable game-core specification. This repo is the documentation home: specs, dossiers, and decisions live here first; per-platform code may live here later or in sibling repos (TBD #5).

## 2. Fidelity decision — RESOLVED 2026-12-07: Option A

**Option A (close clone, Rogue 5.x lineage) is chosen.** The core-spec now expands to
Option A depth: 26-level dungeon (levels 1-26; the Amulet of YENDOR on level 26),
the a-z monster ladder, the item table (weapons/armour/scrolls/potions/wands/rings/
amulet/food), identify-and-usage mechanics, and the food clock. Published Rogue 5.x
sources remain *reference reading only* (section 5): tables and mechanics follow
documented game behaviour, no third-party source is committed.

The first implementation is **CP/M 2.2** (`ROG80.COM` in telperion2025/cpm_workstation,
per its ADVENT80/TET80 resident-program pattern), chosen 2026-12-07 ahead of the
Jupiter Ace for harness convenience (bare-8080 battery + byte-exact Python twin).
The Ace dossier stands; its port remains on the roadmap.

## 3. Architecture doctrine

1. `docs/rogue/core-spec.md` defines the game once, in platform-neutral pseudocode: data model, map generation algorithm, turn loop, combat resolution, item effects, save format. Every port implements this and cites the section it realises.
2. Each platform gets a **dossier** in `docs/platforms/`: constraints (CPU/RAM/display/input/storage), a display strategy mapped to the core's output model, a RAM budget table, a packaging route (tape/disk/executable), and a test plan.
3. Ports are graded against a **shakedown ladder** (as per the coding-fleet doctrine): Phase 0 boot/map draw -> Phase 1 movement+collision -> Phase 2 monsters+combat -> Phase 3 items -> Phase 4 win/lose+save/load -> Phase 5 fidelity polish. A platform port is "complete" at the highest phase its dossier declares.
4. The core's output model is deliberately abstract: a **grid of cells**, each a glyph index + colour attribute (colour optional per platform), plus a **message line** and a **status line**. Platforms map this to whatever they have (text cells, chunky pixels, redefined glyphs).

## 4. Platform roadmap

| Order | Platform | Status | Notes |
|---|---|---|---|
| 1 | **CP/M 2.2** | dossier written; ROG80.COM under way | first implementation (2026-12-07); bare-8080 battery + twin harness already proven in cpm_workstation |
| 2 | Jupiter Ace | dossier written | first target by original plan; follows the CP/M port |
| - | TRS-80 Model I/III | dossier written | most Rogue-native: 64x16 text, own emulator near-complete; Model III recommended |
| - | Sinclair QL | dossier written | luxury port: 64x32 grid, 128 KB; blocked on our QL emulator boot fix |
| - | Commodore PET | dossier written | most historically apt: 8032's 80x25 mirrors Rogue's real 80x24 terminals |
| - | Dragon 32 | dossier written | PMODE 4 256x192 with software glyphs; 6809 best-in-class asm target |
| - | Mattel Aquarius | dossier written | 40x24 per-cell colour text; 4 KB constraint puzzle |
| — | others | — | port order across the dossiered machines remains TBD #1 |

## 5. Historical reference & lawful sourcing

- [C] Rogue originated ~1980 (Toy/Wichman), with Ken Arnold joining for the curses-based BSD versions; commercialised by A.I. Design / Epyx (~1983-1985).
- [C] The classic free lineage is Rogue 5.3/5.4 (BSD-derived); source reconstructions are published (Roguelike Restoration Project; the 5.4.4 "as-freed" line). We treat published Rogue sources as *reference reading*, same doctrine as ROM listings in the emulation projects: learn laws from them, write our own code, commit no third-party source text to this repo.
- [TBD #7] Curate a resources/rogue.md with specific lawful URLs before implementation begins.