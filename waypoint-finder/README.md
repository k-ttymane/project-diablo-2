# Diablo II / Project Diablo 2 — `waypoint-finder` (Ultimate V6)

Source-code-verified, **multi-level** visual pathing repository built directly from decompiled Diablo II 1.14d engine code (`d2decomped` — `components/drlg/maze.cpp`, `drlg.cpp`, `outdoor.cpp`, `LvlMaze.txt`) and live Hell field testing.

Every area guide is formatted for **horizontal 4K / widescreen scanning**:
- **Full Multi-Level Descents:** Covers EVERY floor from Waypoint to Boss — including **The Countess (Black Marsh → Tower Cellars 1–4 → Level 5)**, **Andariel (Catacombs 2 → 3 → 4)**, **Mephisto (Durance 2 → 3)**, **Anya (Crystalline Passage → Frozen River)**, and **Baal (WSK 2 → 3 → Throne of Destruction)**.
- **True 1:1 Scale + 5,000-Seed Heatmaps:** Real `maze.cpp` room proportions with empirical spawn heatmaps and 1:1 Tight L-Hook / Void-Block closeup insets.
- **Side-by-Side Pairings & Click-to-Zoom:** Primary and Edge Cases sit directly side-by-side on the same row; click any image to open full resolution.
- **Strict 5-Tier Color Priority:** 🟢 **1ST Green** → 🔵 **2ND Blue** → 🟡 **3RD Yellow** → 🟠 **4TH Orange** → 🔴 **5TH Red**.

---

## Difficulty Hubs

| [Normal](./normal/README.md) | [Nightmare](./nightmare/README.md) | [Hell](./hell/README.md) |
| :--- | :--- | :--- |
| Fastest layouts: **Tower Cellars 1–4 are 6 rooms** (`99%` Left Open) and **Durance 2 is 12 rooms** (`97%` Left Open). | **Tower Cellars 1–4 double to 12 rooms** (`96%` Left Open) and **Durance 2 jumps 4× to 48 rooms** (same scale as Hell). | **Primary Speedrun & Farming Target.** Hell Tower tapers **24 → 20 → 16 → 12 rooms**; Durance 2 is **48 rooms** (True 1:1 Scale V5/V6 maps). |

---

## Master 14-Objective Engine Cheat Sheet (Act 1 → Act 5 Order)

| Act | Area / Objective | Rooms (N/NM/H) | Source-Code Rule (`d2decomped`) | Quick Links |
| :---: | :--- | :---: | :--- | :--- |
| **Act 1** | **Cold Plains → Burial Grounds (Blood Raven)** | `Outdoor` | WP clamped on Blood Moor exit → Road Hub → Corner Exit | [N](./normal/blood-raven/README.md) · [NM](./nightmare/blood-raven/README.md) · [H](./hell/blood-raven/README.md) |
| **Act 1** | **Black Marsh → Forgotten Tower → Cellars 1–5 (The Countess)** | `6 / 12 / 24→12` | ALL 4 Maze Floors (1–4): **+90° LEFT (CW)** · Lvl 5 = 2 Static Layouts | [N](./normal/countess/README.md) · [NM](./nightmare/countess/README.md) · [H](./hell/countess/README.md) |
| **Act 1** | **Outer Cloister → Barracks (The Smith)** | `10 / 10 / 10` | 50% Straight / 50% Left across 3 Courts (`NW`/`NE`/`SE`) | [N](./normal/the-smith/README.md) · [NM](./nightmare/the-smith/README.md) · [H](./hell/the-smith/README.md) |
| **Act 1** | **Catacombs Lvl 2 → Lvl 3 → Lvl 4 (Andariel)** | `14 → 16 → Preset` | Lvl 2 WP → 3: **−90° RIGHT (CCW)** · Lvl 3 → 4: **45% Along 2-Arm Axis** | [N](./normal/andariel/README.md) · [NM](./nightmare/andariel/README.md) · [H](./hell/andariel/README.md) |
| **Act 2** | **Arcane Sanctuary (The Summoner)** | `61 / 61 / 61` | Strict 25% × 4 RNG (Speedrun Order: Flat → Escher → Stairs → Portals) | [N](./normal/summoner/README.md) · [NM](./nightmare/summoner/README.md) · [H](./hell/summoner/README.md) |
| **Act 2** | **Canyon of the Magi → Boss Tomb (Tal Rasha)** | `Static → 36` | Static 7-Tomb Arc (`Circle..Cross`) → Boss Tomb **+90° LEFT (CW)** | [N](./normal/tal-rasha/README.md) · [NM](./nightmare/tal-rasha/README.md) · [H](./hell/tal-rasha/README.md) |
| **Act 3** | **Flayer Jungle (The Gidbinn)** | `Outdoor (2×6)` | River Spine → Enter **2-Pole Tree Gaps** into 3 Branch Clearings | [N](./normal/gidbinn/README.md) · [NM](./nightmare/gidbinn/README.md) · [H](./hell/gidbinn/README.md) |
| **Act 3** | **Kurast Bazaar → Ruined Temple (Lam Esen's Tome)** | `Outdoor → Preset` | **Ruined Temple ALWAYS Faces SW ↙** (Skip SE ↘ Disused Fane) | [N](./normal/lam-esens-tome/README.md) · [NM](./nightmare/lam-esens-tome/README.md) · [H](./hell/lam-esens-tome/README.md) |
| **Act 3** | **Durance of Hate Lvl 2 → Lvl 3 (Mephisto)** | `12 / 48 / 48 → Preset` | Lvl 2 WP → 3: **+90° LEFT (CW)** · Tight L-Hook #1 Tile · Lvl 3 PD2 Notes | [N](./normal/mephisto/README.md) · [NM](./nightmare/mephisto/README.md) · [H](./hell/mephisto/README.md) |
| **Act 4** | **River of Flame (Hellforge)** | `6 / 6 / 6` | NE Bridge → SW Spine: **47% SE Flank (`853`) / 46% NW Flank (`854`)** | [N](./normal/hellforge/README.md) · [NM](./nightmare/hellforge/README.md) · [H](./hell/hellforge/README.md) |
| **Act 5** | **Frigid Highlands (Barbarian Soldiers)** | `Outdoor Strip` | Tall NE (`64×160`) or Wide NW (`160×64`) · 3 Siege-Wall Pens | [N](./normal/barb-soldiers/README.md) · [NM](./nightmare/barb-soldiers/README.md) · [H](./hell/barb-soldiers/README.md) |
| **Act 5** | **Crystalline Passage → Frozen River (Anya)** | `10 → 1-Room` | WP → Frozen River: **−90° RIGHT (CCW)** · River = 2 Static Presets | [N](./normal/anya/README.md) · [NM](./nightmare/anya/README.md) · [H](./hell/anya/README.md) |
| **Act 5** | **Ancients' Way → Arreat Summit (The Ancients)** | `15 / 15 / 15` | WP → Arreat Summit: **+180° STRAIGHT** · Icy Cellar Wrong Door Right | [N](./normal/ancients/README.md) · [NM](./nightmare/ancients/README.md) · [H](./hell/ancients/README.md) |
| **Act 5** | **Worldstone Keep Lvl 2 → Lvl 3 → Throne (Baal)** | `9 → 9 → Preset` | WSK 2 WP → 3: **−90° RIGHT (CCW)** · WSK 3 → Throne: **33% Fwd Cone** | [N](./normal/baal/README.md) · [NM](./nightmare/baal/README.md) · [H](./hell/baal/README.md) |

---

## Companion Docs
- [`CONTEXT.md`](./CONTEXT.md) — Complete DRLG engine audit, 3,000–5,000-seed simulation tables across all 14 objectives & multi-level floors, and field-test log.
- [`PROMPT.md`](./PROMPT.md) — Model-agnostic continuation prompt for collaborating with any GPT / LLM supplied with `d2decomped`.
