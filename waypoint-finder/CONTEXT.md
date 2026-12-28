# Waypoint-Finder — Master Project Context & DRLG Ground Truth

## 1. Mission & Quality Bar
Build the most accurate, source-code-verified visual pathing repository ever published for Diablo II / Project Diablo 2 speedrunners and farmers. Every rule, probability, doorway orientation, and edge case is derived directly from decompiled Diablo II 1.14d engine code (`d2decomped-0.19.1`) and validated against live in-game screenshots—never unverified wiki lore.

---

## 2. Repository Structure
```text
./waypoint-finder
├── README.md                  # Master overview & 13-objective table
├── CONTEXT.md                 # Complete DRLG engine reference & edge-case log
├── PROMPT.md                  # Model-agnostic prompt for any LLM + d2decomped
├── normal/                    # Difficulty hub + 13 objective folders
├── nightmare/                 # Difficulty hub + 13 objective folders
└── hell/                      # Difficulty hub + 13 objective folders
```

---

## 3. Source Code Ground Truth (`d2decomped-0.19.1`)
- **Core DRLG Files:**
  - `components/drlg/maze.cpp` & `maze.hpp` — `generate_maze` (`FUN_00673b30`), room growth (`FUN_00671210`), edge merge (`FUN_00670c70`, `500/1000`), newest-first list insertion (`FUN_0066b970`), special-room placement (`FUN_006724e0` / `FUN_00670eb0`), and all special tables (`kSpecials`, `kAct2Specials`, `kAct3Specials`, `kAct5Specials`, `kArcaneSpecials`, `kTombEntrance`, `kWorldstoneEntrance`).
  - `components/drlg/drlg.cpp` & `drlg.hpp` — `act1_layout` (`FUN_00677750`), `roll_act2_tombs`, `act3_layout` (`FUN_006789b0`), `act5_layout` (`FUN_00678a70`), `courtyard_file`.
  - `components/drlg/outdoor.cpp` & `outdoor.hpp` — `waypoint()` (Cold Plains WP clamped to Blood Moor exit), `kCanyonRows` (static 7-tomb arc), `lay_jungle()` (`kFiles[6]`), Kurast Bazaar (`FUN_0067ec30`), `lay_barricade()` & `highlands_doors()` (`FUN_0067e240`).
  - `docs/research/re/drlg.md` & `drlg-barracks.md` — Full function-to-address documentation for `game.exe 1.14d`.
- **RNG Formula (`rules::Rng`):** 64-bit LCG `{low, high}` starting with `high = 666`; each step computes `v = low * 0x6AC690C5 + high`, splitting back into `low = v & 0xFFFFFFFF`, `high = v >> 32`. Level seed = `{(act_seed + level_id) & 0xFFFFFFFF, 666}`.

---

## 4. Universal Isometric & Tile-Rotation Mechanics
- **Isometric Screen Projection (`FUN_00643260`):** `screen_x = (x - y) * 16`, `screen_y = (x + y) * 8`.
- **Room-Link Sides & Masks (`FUN_006709b0`):**
  - `side 0` (`mask 1`, `dx=-1, dy=0`) = **NW** (Top-Left)
  - `side 1` (`mask 8`, `dx=0, dy=-1`) = **NE** (Top-Right)
  - `side 2` (`mask 2`, `dx=+1, dy=0`) = **SE** (Bottom-Right)
  - `side 3` (`mask 4`, `dx=0, dy=+1`) = **SW** (Bottom-Left)
- **Special-Room `turn` Cycle (`turn = (turn + 1) & 3`):**
  - `turn 0` (`mask 8`, `dir 3`): Room exits **NE**
  - `turn 1` (`mask 2`, `dir 0`): Room exits **SE**
  - `turn 2` (`mask 4`, `dir 1`): Room exits **SW**
  - `turn 3` (`mask 1`, `dir 2`): Room exits **NW**
  - **Rotation Rule:** `+1` = **+90° Clockwise (Character's Left / Shield Side)** when stepping out of the room. `-1` (`+3 mod 4`) = **−90° Counter-Clockwise (Character's Right / Weapon Side)**. `+2` = **+180° Straight**.
- **Recessed Stairway Wall Constraint:**
  - Isometric doorway sprites only render cleanly on back-facing walls: **`/` NW wall** (`target_t` in `{0, 1}`) or **`\` NE wall** (`target_t` in `{2, 3}`).
- **Why "Right There" vs. "Edge Case" Spawns Happen:**
  - `generate_maze` inserts every new room at index `0` of `list` (newest-first) while `merge` (`FUN_00670c70`) fuses older rooms into multi-way junctions.
  - Because `FUN_006724e0` scans `list` from index `0` for the first 1-link dead-end matching each special's `turn` mask, the newest growth branch frequently captures BOTH the Waypoint and Target 1–2 rooms apart (**Primary**).
  - When the WP's preferred side (Left for CW maps, Right for CCW maps) is immediately blocked by **solid black void**, `1ST Green` is physically cut off and probability shifts into **Blue (Fwd → Cut)**, **Yellow (Straight)**, and **Orange (Opposite Wrap)** (**Edge Cases**).

---

## 5. Complete 3,000–5,000-Seed Empirical Matrix (All 14 Objectives — Act 1 → Act 5 Order)
- **Difficulty Scaling Truth (`LvlMaze.txt`):** Among all 14 objectives, **TWO** scale room count by difficulty:
  1. **The Countess (`Tower Cellars 1–4`, Levels `21–24`):** Normal = `6 / 6 / 6 / 6` rooms; Nightmare = `12 / 12 / 12 / 12` rooms; **Hell tapers down `24 → 20 → 16 → 12` rooms** (`8×8` each, NO center ring).
  2. **Mephisto (`Durance 2`, Level `101`):** Normal = `12` rooms; Nightmare = `48` rooms; Hell = `48` rooms (`12×12` each).
  All other 12 objectives share identical room counts/generators across Normal, Nightmare, and Hell.
- **Act 1 — Blood Raven (`Cold Plains 3` → `Burial Grounds 17`):** WP clamped on Blood Moor exit; road hub forks to Stony Field (edge center) and Burial Grounds (corner-side, never same edge as Stony Field).
- **Act 1 — The Countess (`Black Marsh 6` → `Tower Cellars 1–4` `21–24` → `Level 5` `25`, Type `4`, `NO ring`):**
  - Black Marsh WP & Forgotten Tower (`def 163`) place via `anywhere()` → expanding clockwise spiral from WP.
  - **All 4 Maze Floors (Levels 1–4):** `kSpecials[5]` (Entrance at `turn`) → `kSpecials[9]` (Next Floor Down at `turn+1`) → **ALWAYS +90° LEFT (CW)**.
    - Normal (`6` rooms): Left Open (`69%`) → **`99.3%` Left** (`87%` Green, `12%` Blue; **`35.6%` exact `1-1` Tight L-Hook**!).
    - NM / Hell Lvl 4 (`12` rooms): Left Open (`64%`) → **`96.2%` Left** (`71%` Green, `25%` Blue; **`20.1%` exact `1-1` Tight L-Hook**).
    - Hell Lvl 1 (`24` rooms) / Lvl 2 (`20`) / Lvl 3 (`16`): Left Open (`63–65%`) → **`92–94%` Left** (`9.9% → 14.5%` Tight L-Hook). Left Void (`35–37%`) → `36–40%` Blue, `27–32%` Yellow Straight, `12–14%` Orange Wrap.
  - **Tower Cellar Level 5 (`25`):** Static `DrlgType 2` preset with 2 symmetrical layouts (NW or NE main chamber).
- **Act 1 — The Smith (`Barracks 28`, Type `7`, `FUN_00673120`):** `10` rooms, 3 Outer Cloister files (`0=NW`, `1=NE`, `2=SE`). `seed & 1` swaps Smith & Jail 50/50 between `turn` (Straight) & `turn+1` (Left).
- **Act 1 — Andariel (`Catacombs 2 → 3 → 4`, Levels `35–37`, Type `10`, `FUN_006727a0`):**
  - **Stage 1 (Lvl 2, `14` rooms):** Places `Lvl 3` (`turn`) FIRST, `WP` (`turn+1`) SECOND → **−90° RIGHT (CCW)** (`94%` Right when open).
  - **Stage 2 (Lvl 3, `16` rooms):** 2-arm center room (`0x120` NW/SE or `0x121` NE/SW, `special = true`) + fresh random `turn`. 4,000-seed sweep proves **`45.3%` along the 2-arm axis** vs `35.5%` perpendicular (avg `4.10` rooms).
  - **Stage 3 (Lvl 4, `37`):** Static 3-chamber preset straight NE to Andariel.
- **Act 2 — Summoner (`Arcane Sanctuary 74`, Type `19`):** `61` rooms, pure 25% × 4 RNG (`Flat → Escher → Stairs → Portals`).
- **Act 2 — Tal Rasha (`Canyon 46` + `Boss Tomb 66–72`, Type `17`):** Static Canyon arc (`Circle..Cross`); Boss Tomb (`36` rooms) deterministic **+90° LEFT (CW)** (`81%` Left).
- **Act 3 — Gidbinn (`Flayer Jungle 78`, `64×192`):** 2×6 river spine; 3 off-river branch clearings behind 2-pole tree-line gaps.
- **Act 3 — Lam Esen's Tome (`Kurast Bazaar 80` → `Ruined Temple 94`):** **Ruined Temple (`0x276 file 0`) ALWAYS faces SW ↙**; Temple `94` static 3-wing preset.
- **Act 3 — Mephisto (`Durance 2 → 3`, Levels `101–102`, Type `22`, `FUN_00672f60`):**
  - **Stage 1 (Lvl 2, `12/48/48` rooms):** **+90° LEFT (CW)**; Lvl 1 Wrong Door **−90° RIGHT** (`80%` Right). Hell/NM: **#1 single tile = exact `(F=+1, L=+1)` Tight L-Hook (`5.8%` open, `11.3%` `2×2` cluster)**. Left Open (`63%`) → `88%` Left; Left Void (`37%`) → `40%` Blue, `26%` Yellow, `17%` Orange, `3%` Red.
  - **Stage 2 (Lvl 3, `102`):** Static preset; PD2 Mephisto floats over blood moat and Council spawns closer.
- **Act 4 — Hellforge (`River of Flame 107`, Type `28`):** `6` rooms; NE Bridge → SW Spine: `47%` SE Flank (`853`), `46%` NW Flank (`854`), `7%` Center Spine.
- **Act 5 — Barb Soldiers (`Frigid Highlands 111`):** 1-bit strip (`64×160` Tall NE or `160×64` Wide NW); 3 pens across 3–4 siege walls.
- **Act 5 — Anya (`Crystalline Passage 113` → `Frozen River 114`, Type `33`):** `10` rooms, **−90° RIGHT (CCW)** (`98%` Right when open); Frozen River = 2 static `64×64` presets (`0x40e` / `0x40f`).
- **Act 5 — Ancients (`Ancients' Way 118` → `Arreat Summit 120`, Type `33`):** `15` rooms, **+180° STRAIGHT** (`53%` Straight; Icy Cellar Wrong Door Right).
- **Act 5 — Baal (`WSK 2 → 3 → Throne`, Levels `129–131`, Type `34`, `FUN_006730b0`):**
  - **Stage 1 (WSK 2, `9` rooms):** Places `WSK 3` (`turn`) FIRST, `WP` (`turn+1`) SECOND → **−90° RIGHT (CCW)** (`98%` Right when open).
  - **Stage 2 (WSK 3, `9` rooms):** 3-arm center entrance (`kWorldstoneEntrance`, `special = true`) with solid back wall + fresh random `turn`. 4,000-seed sweep proves **`33.0%` Forward Cone (away from back wall)** vs `23.6%` Right, `21.6%` Left, `21.9%` Behind (avg `3.01` rooms)!
  - **Stage 3 (Throne of Destruction, `131`):** Static straight NE corridor to Baal's 5 minion waves.
---

## 6. Visual & Markdown Standards
- **Realistic D2 Automap Aesthetic:** Dimmed stone floor, crisp grey isometric walls, yellow dotted room outlines, grey pillars, scattered golden `⊕` shrines, magenta doorway bars on exact locked walls, bright blue `X` (Player) + faded light-blue `x` (Merc) at WP, crimson `WRONG DOOR` callout, compass rose, tactical legend, and rule footer.
- **5-Tier Color Priority:** 🟢 `1ST Green` → 🔵 `2ND Blue` → 🟡 `3RD Yellow` → 🟠 `4TH Orange` → 🔴 `5TH Red`.
- **4K Horizontal Layout:** 4-column top Quick-Jump Orientation Strip + 2-column horizontal `Primary | Edge Cases` pairings on the same row, with clickable `<a href>` zoom on every image.

---

## 7. Logged Live Field-Testing Feedback (Hell Durance 2 — 6/6 Cases Verified + V3 Visual Audit)
1. **SW WP → SW-side Lvl 3 (`\` NE door):** Immediate SE jog → SW corridor (`2ND Blue` / `3RD Yellow`).
2. **NW WP → NW-edge Lvl 3 (`/` NW door):** Right-side black void along NE → 1-room SW jog → straight NW (`2ND Blue` / `3RD Yellow`).
3. **SW WP → SE-side Lvl 3 (`\` NE door, NW entry):** Straight SW 1–2 rooms → cut SE (`2ND Blue`).
4. **Adjacent "Right There" Spawn:** Shared newest-first growth branch puts WP and Lvl 3 1–2 rooms apart (`1ST Green` / `2ND Blue`).
5. **Map 1 (`SW` WP far right, Left/SE Void → Lvl 3 bottom-left, Lvl 1 wrong door right/NW):** Left-Void → **`3RD Yellow` Straight SW**; Lvl 1 confirmed on Right (`/` NW wall).
6. **Map 2 (`NE` WP upper-left, Left/NW Void → Lvl 3 bottom-left):** Left-Void → **`4TH Orange` Right SE → Back SW Wrap**; Lvl 3 confirmed on `/` NW wall.
7. **V3 Visual Audit Fix:** Caught and fixed mismatched WP exit orientations on `wp-ne-edge-cases.jpg` (was exiting SE, fixed to NE) and `wp-se-edge-cases.jpg` (was exiting SW, fixed to SE), plus cleaned stray green loop and interior pink ticks on `wp-nw-primary.jpg`.

8. **NW WP → Tight L-Hook (`1 NW → 1 SW`):** Confirmed as #1 hottest tile on 48-room Hell Durance 2 (`5.8%` open; `11.3%` `2×2`).
9. **V6 Multi-Level & Countess Expansion:** Added full 5-floor **The Countess** (`Black Marsh → Tower Cellars 1–4 [6 / 12 / 24→20→16→12 rooms] → Level 5`), **Catacombs Lvl 3 → 4** (`45.3%` along 2-arm axis) + **Lvl 4**, **WSK Lvl 3 → Throne** (`33.0%` Forward Cone away from 3-arm back wall) + **Throne**, **Durance Lvl 3 (PD2 notes)**, and **Frozen River (`0x40e`/`0x40f`)**.
