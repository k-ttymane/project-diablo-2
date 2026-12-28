# Waypoint-Finder Project Context & Engine Reference

## 1. Source Code Ground Truth
- **Google Drive Location:** Root → `d2decomped-0.19.1.zip` and extracted folder `d2decomped-0.19.1/`.
- **Key DRLG Files:**
  - `components/drlg/maze.cpp` & `maze.hpp` (`generate_maze`, `FUN_00673b30`, `kAct3Specials`, `kSpecials`, `kAct5Specials`)
  - `components/drlg/outdoor.cpp` & `outdoor.hpp` (`act1_layout`, `act3_layout`, `lay_barricade`, `kCanyonRows`)
  - `components/drlg/drlg.cpp` (`place_chain`, `roll_act2_tombs`)
  - `docs/research/re/drlg.md` & `drlg-barracks.md`

## 2. Repository Structure & Rollout Plan
```text
./waypoint-finder
├── CONTEXT.md
├── normal/     {the-smith, barb-soldiers, blood-raven, mephisto, anya, hellforge, baal, tal-rasha, ancients, lam-esens-tome, summoner, gidbinn, andariel}
├── nightmare/  {same 13 areas}
└── hell/       {same 13 areas}
```
- **Phase 1 (Active):** Perfect **Hell Mephisto** (`hell/mephisto`) via live gameplay validation.
- **Phase 2:** Perfect **Hell Andariel** (`Catacombs 2 → 3`) & **Hell Baal** (`WSK 2 → 3`).
- **Phase 3:** Normal & Nightmare for the Big 3 (Normal Durance 2 = 12 rooms; Nightmare & Hell = 48 rooms).
- **Phase 4:** Remaining 10 objectives across all difficulties.

## 3. Core Engine Findings (`d2decomped`)
- **Isometric Clockwise `turn` Order:** `0 = NE`, `1 = SE`, `2 = SW`, `3 = NW` (`+1` = Character's Left / CW, `-1` = Right / CCW, `+2` = Straight).
- **Mephisto (`Durance 2`, Level `101`, Type `22`, `FUN_00672f60`):** `12 / 48 / 48` rooms. Places `Lvl 1` (`turn`), `WP` (`turn+1`), `Lvl 3` (`turn+2`) → **Lvl 3 is +90° Left**, **Lvl 1 is −90° Right**.
- **Andariel (`Catacombs 2`, Level `35`, Type `10`, `FUN_006727a0`):** `14` rooms (all diffs). Places `Lvl 3` (`turn`), `WP` (`turn+1`) → **Lvl 3 is −90° Right (CCW)** from WP. Catacombs 3 → 4 has no lock.
- **Baal (`WSK 2`, Level `129`, Type `34`, `FUN_006730b0`):** `9` rooms (all diffs). Places `Lvl 3` (`turn`), `WP` (`turn+1`) → **Lvl 3 is −90° Right (CCW)** from WP. WSK 3 → Throne has no lock.

## 4. Visual & Layout Standards
- **Automap Style:** Authentic Diablo II Durance overlay — dimmed stone floor, crisp grey isometric walls, yellow dotted room outlines, grey pillar blocks, golden `⊕` shrines, magenta doorway bars, bright blue `X` (Player) + faded light-blue `x` (Merc) at WP, Wrong Door (Level 1) warning.
- **Priority Colors:** `1ST Green` → `2ND Blue` → `3RD Yellow` → `4TH Orange` → `5TH Red`.
- **Markdown Layout:** Horizontal multi-column side-by-side pairings (`Primary | Edge Cases` on the same row) + 4-column top orientation index + clickable full-resolution image links for wide/4K monitors.

## 5. Field-Reported Hell Durance 2 Cases Logged (6/6 Covered)
1. **SW WP → SW-side Lvl 3 (`\` NE door):** Immediate SE jog → SW corridor (`2ND Blue` / `3RD Yellow`).
2. **NW WP → NW-edge Lvl 3 (`/` NW door):** Right-side black void along NE → 1-room SW jog → straight NW (`2ND Blue` / `3RD Yellow`).
3. **SW WP → SE-side Lvl 3 (`\` NE door, NW entry):** Straight SW 1–2 rooms → cut SE (`2ND Blue`).
4. **Nearby "Right There" Spawn:** Shared newest-first growth cluster puts WP and Lvl 3 1–2 rooms apart (`1ST Green` / `2ND Blue`).
5. **Map 1 (`SW` WP far right, Left/SE Void → Lvl 3 bottom-left, Lvl 1 wrong door right/NW):** Left-Void → **`3RD Yellow` Straight SW**; Lvl 1 confirmed on Right (`/` NW wall).
6. **Map 2 (`NE` WP upper-left, Left/NW Void → Lvl 3 bottom-left):** Left-Void → **`4TH Orange` Right SE → Back SW Wrap**; Lvl 3 confirmed on `/` NW wall.
