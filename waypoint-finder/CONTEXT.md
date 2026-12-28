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

## 5. Complete 3,000–5,000-Seed Empirical Matrix (All 13 Objectives — Act 1 → Act 5 Order)
- **Difficulty Scaling:** Among all 13 target objectives, **only Durance of Hate Level 2 (`mephisto`) scales room count by difficulty**: **Normal = 12 rooms**, **Nightmare = 48 rooms**, **Hell = 48 rooms**. All other 12 objectives share identical room counts/generators across Normal, Nightmare, and Hell.
- **Act 1 — Blood Raven (`Cold Plains 3` → `Burial Grounds 17`):** WP clamped on Blood Moor exit; road hub forks to Stony Field (edge center) and Burial Grounds (corner-side, never same edge as Stony Field).
- **Act 1 — The Smith (`Barracks 28`, Type `7`, `FUN_00673120`):** `10` rooms, 3 Outer Cloister files (`0=NW`, `1=NE`, `2=SE`). `seed & 1` swaps Smith & Jail 50/50 between `turn` (Straight) & `turn+1` (Left): `51%` Fwd/Fwd-Left, `24%` Left Wing, `25%` Fwd-Right detour.
- **Act 1 — Andariel (`Catacombs 2`, Lvl `35`, Type `10`, `FUN_006727a0`):** `14` rooms (`Catacombs 3` = `16`). Places `Lvl 3` (`turn`) FIRST, `WP` (`turn+1`) SECOND → **−90° RIGHT (CCW)**. Right Open (`67%`) → `70%` Green, `24%` Blue (`94%` Right). Right Void (`33%`) → `32%` Blue, `26%` Yellow, `25%` Green, `17%` Orange, `0.5%` Red. `Catacombs 3 → 4` rolls fresh random `turn` (no lock).
- **Act 2 — Summoner (`Arcane Sanctuary 74`, Type `19`, `FUN_006719f0` / `FUN_00672e50`):** `61` rooms, pure 25% × 4 RNG. Speedrun arm order: `Flat → Escher → Stairs → Portals`.
- **Act 2 — Tal Rasha (`Canyon 46` + `Boss Tomb 66–72`, Type `17`, `FUN_00672be0`):** Static Canyon arc (`kCanyonRows`: Circle → Crescent → Square → Star → Chevron → Triangle → Cross). Boss Tomb (`×3` = 36 rooms) derives `turn` directly from 3-arm entrance (`0x1bc..0x1bf`) → **+90° LEFT (CW)**: `65%` Green, `16%` Blue (`81%` Left), `9%` Orange Wrap, `7%` Yellow Straight/Right, `2.9%` Red Interior.
- **Act 3 — Gidbinn (`Flayer Jungle 78`, `64×192`, `lay_jungle()`):** 2×6 river spine; 3 off-river branch clearings behind 2-pole tree-line gaps (`kFiles[6]`); top row (`0x23e`) always Lower Kurast.
- **Act 3 — Lam Esen's Tome (`Kurast Bazaar 80` → `Ruined Temple 94`):** Sewers fixed at top corners; **Ruined Temple (`0x276 file 0`) ALWAYS faces SW ↙**, Disused Fane (`file 1`) ALWAYS faces SE ↘. Temple `94` is a static 3-wing preset.
- **Act 3 — Mephisto (`Durance 2`, Lvl `101`, Type `22`, `FUN_00672f60`):** `12/48/48` rooms (`12×12` tiles each, `~9.5×9.5` room footprint in NM/Hell). Places `Lvl 1` (`turn`), `WP` (`turn+1`), `Lvl 3` (`turn+2`) → **+90° LEFT (CW)**.
  - Normal (12 rooms): Left Open (`56%`) → `73%` Green, `24%` Blue (`97%` Left). Left Void (`44%`) → `34%` Blue, `32%` Yellow, `23%` Green, `12%` Orange, `0.3%` Red.
  - NM/Hell (48 rooms, 5,000-seed exact): **#1 hottest single tile = exact `(F=+1, L=+1)` Tight L-Hook (`5.8%` when open, `11.3%` in `2×2` hook cluster)**. Left Open (`63.2%`) → `42.4%` Green, `45.5%` Blue (`88%` Left). Left Void (`36.8%`) → `40.1%` Blue, `25.5%` Yellow Straight, `17.1%` Orange Wrap, `14.3%` Green, `2.9%` Red Interior. Lvl 1 Wrong Door sits on Right `80%` of the time.
- **Act 4 — Hellforge (`River of Flame 107`, Type `28`, `FUN_00673320`):** `6` rooms, no ring. Stairs (`852`) at lowest SW, Bridge/WP (`855/856`) at topmost NE, Forge rolls 1 bit between `853` (`ForgeW`, SE flank `47%`) and `854` (`ForgeE`, NW flank `46%`), plus `7%` center spine.
- **Act 5 — Barb Soldiers (`Frigid Highlands 111`, `lay_barricade()`):** 1-bit strip (`64×160` Tall NE or `160×64` Wide NW); `highlands_doors()` turns 3 siege-wall cells into prisoner pens across 3–4 transverse walls.
- **Act 5 — Anya (`Crystalline Passage`, Lvl `113`, Type `33`, `FUN_00673530`):** `10` rooms. Entrance (`turn`), Glacial Trail (`turn+1`), **Frozen River (`turn+2`)**, WP (`turn+3`) → **−90° RIGHT (CCW)**. Right Open (`72%`) → `85%` Green, `14%` Blue (`98%` Right). Right Void (`28%`) → `34%` Green, `31%` Blue, `20%` Yellow, `15%` Orange. Frozen River (`114`) = 2 static presets (`0x40e`/`0x40f`).
- **Act 5 — Ancients (`Ancients' Way`, Lvl `118`, Type `33`, `FUN_00673530`):** `15` rooms. **WP (`turn+3`) → Arreat Summit (`turn+1`) = +180° STRAIGHT**. Overall: `53%` Green Straight, `25%` Blue Fwd-Right, `20%` Yellow Fwd-Left, `1.1%` Orange Wrap, `0.3%` Red Interior. Icy Cellar (`turn+2`) is Wrong Door on Right.
- **Act 5 — Baal (`WSK 2`, Lvl `129`, Type `34`, `FUN_006730b0`):** `9` rooms (`WSK 3` = `9`). Places `WSK 3` (`turn`) FIRST, `WP` (`turn+1`) SECOND → **−90° RIGHT (CCW)**. Right Open (`71%`) → `79%` Green, `19%` Blue (`98%` Right). Right Void (`29%`) → `34%` Green, `27%` Blue, `26%` Yellow, `13%` Orange, `0%` Red. `WSK 3 → Throne` has no lock.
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

8. **NW WP → Tight L-Hook (`1 NW → 1 SW`, Flush Against WP Wall):** Confirmed by 5,000-seed `maze.cpp` sweep as the **#1 hottest single tile** on the entire 48-room Hell grid (`5.8%` when Left is open; `11.3%` in the `2×2` corner cluster).
9. **V5 True 1:1 Scale Upgrade:** Replaced all 8 stylized AI-art Hell/Nightmare Mephisto maps with deterministic **True 1:1 Scale (`48` `12×12` rooms) + 5,000-Seed Spatial Heatmap + Auto-Centered 1:1 Closeup Inset** maps (`100%` mathematically locked to `maze.cpp`).
