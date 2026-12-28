# Diablo II / Project Diablo 2 — `waypoint-finder`

Source-code-verified visual pathing repository built directly from decompiled Diablo II 1.14d engine code (`d2decomped` — `components/drlg/maze.cpp`, `drlg.cpp`, `outdoor.cpp`, `docs/research/re/drlg.md`) and live Hell field testing.

Every area guide is formatted for **horizontal 4K / widescreen scanning**:
- **Top Quick-Jump Strip:** Click your Waypoint exit orientation immediately.
- **Side-by-Side Pairings:** **Primary (Preferred Side Open)** and **Edge Cases (Preferred Side Void)** sit directly side-by-side on the same row—zero vertical bouncing.
- **Click-to-Zoom:** Click any map to open full resolution.
- **Consistent 5-Tier Color Priority:** 🟢 **1ST Green** → 🔵 **2ND Blue** → 🟡 **3RD Yellow** → 🟠 **4TH Orange** → 🔴 **5TH Red**.

---

## Difficulty Hubs

| [Normal](./normal/README.md) | [Nightmare](./nightmare/README.md) | [Hell](./hell/README.md) |
| :--- | :--- | :--- |
| Fastest learning layouts; **Durance 2 is 12 rooms** (`97%` Left when open). All other areas share identical DRLG geometry. | **Durance 2 jumps 4× to 48 rooms** (same layout scale as Hell). Watch immunities and tighter corridors. | **Primary Speedrun & Farming Target.** 48-room Durance 2 with **True 1:1 Scale + 5,000-Seed Heatmap + Tight L-Hook Inset** V5 visual guides. |

---

## Master 13-Objective Engine Cheat Sheet (`d2decomped` Verified)

| Act | Area | Zone(s) | Rooms (N/NM/H) | Source-Code Rule (`maze.cpp` / `outdoor.cpp`) | Quick Links |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **A1** | **Blood Raven** | Cold Plains → Burial Grounds | Outdoor | WP clamped on Blood Moor exit → Road Hub → Corner exit (never same side as Stony Field) | [N](./normal/blood-raven/README.md) · [NM](./nightmare/blood-raven/README.md) · [H](./hell/blood-raven/README.md) |
| **A1** | **The Smith** | Outer Cloister → Barracks | `10 / 10 / 10` | Only 3 courts (`NW`/`NE`/`SE`); `seed & 1` swaps Smith & Jail **50% Straight / 50% Left** | [N](./normal/the-smith/README.md) · [NM](./nightmare/the-smith/README.md) · [H](./hell/the-smith/README.md) |
| **A1** | **Andariel** | Catacombs 2 → 3 → 4 | `14` / `16` | **Catacombs 2 WP → Lvl 3 = −90° RIGHT (CCW)** (`94%` Right when open); Lvl 3 → 4 Random | [N](./normal/andariel/README.md) · [NM](./nightmare/andariel/README.md) · [H](./hell/andariel/README.md) |
| **A2** | **Summoner** | Arcane Sanctuary | `61 / 61 / 61` | Pure **25% × 4 RNG** across 4 fixed 15-room arms: **Flat → Escher → Stairs → Portals** | [N](./normal/summoner/README.md) · [NM](./nightmare/summoner/README.md) · [H](./hell/summoner/README.md) |
| **A2** | **Tal Rasha** | Canyon → Boss Tomb | `36` (`12×3`) | Static Canyon arc (`Circle..Cross`); inside True Tomb: **Entrance → Orifice = +90° LEFT (CW)** | [N](./normal/tal-rasha/README.md) · [NM](./nightmare/tal-rasha/README.md) · [H](./hell/tal-rasha/README.md) |
| **A3** | **Gidbinn** | Flayer Jungle | Outdoor (`2×6`) | River spine → enter **2-pole tree gaps** into the 3 branch clearings (`kFiles[6]`) | [N](./normal/gidbinn/README.md) · [NM](./nightmare/gidbinn/README.md) · [H](./hell/gidbinn/README.md) |
| **A3** | **Lam Esen's Tome** | Kurast Bazaar → Ruined Temple | Outdoor + Preset | **Ruined Temple (`0x276 file 0`) ALWAYS faces SW ↙** (skip SE ↘ Disused Fane); Temple 94 static | [N](./normal/lam-esens-tome/README.md) · [NM](./nightmare/lam-esens-tome/README.md) · [H](./hell/lam-esens-tome/README.md) |
| **A3** | **Mephisto** | Durance 2 → Lvl 3 | **`12 / 48 / 48`** | **WP → Lvl 3 = +90° LEFT (CW)** (`88%` Left Open); **Lvl 1 Wrong Door = −90° RIGHT** | [N](./normal/mephisto/README.md) · [NM](./nightmare/mephisto/README.md) · [H](./hell/mephisto/README.md) |
| **A4** | **Hellforge** | River of Flame | `6 / 6 / 6` | WP/Bridge always NE → go SW down 6-room spine: **47% SE Flank (`853`) / 46% NW Flank (`854`)** | [N](./normal/hellforge/README.md) · [NM](./nightmare/hellforge/README.md) · [H](./hell/hellforge/README.md) |
| **A5** | **Barb Soldiers** | Frigid Highlands | Outdoor Strip | 1-bit strip: **Tall NE (`64×160`)** or **Wide NW (`160×64`)**; 3 pens on transverse siege walls | [N](./normal/barb-soldiers/README.md) · [NM](./nightmare/barb-soldiers/README.md) · [H](./hell/barb-soldiers/README.md) |
| **A5** | **Anya** | Crystalline Passage → Frozen River | `10 / 10 / 10` | **WP → Frozen River = −90° RIGHT (CCW)** (`98%` Right when open); Glacial Trail Straight | [N](./normal/anya/README.md) · [NM](./nightmare/anya/README.md) · [H](./hell/anya/README.md) |
| **A5** | **Ancients** | Ancients' Way → Arreat Summit | `15 / 15 / 15` | **WP → Arreat Summit = +180° STRAIGHT** (`53%` Straight); Icy Cellar Wrong Door on Right | [N](./normal/ancients/README.md) · [NM](./nightmare/ancients/README.md) · [H](./hell/ancients/README.md) |
| **A5** | **Baal** | Worldstone Keep 2 → 3 → Throne | `9 / 9 / 9` | **WSK 2 WP → WSK 3 = −90° RIGHT (CCW)** (`98%` Right when open); WSK 3 → Throne Random | [N](./normal/baal/README.md) · [NM](./nightmare/baal/README.md) · [H](./hell/baal/README.md) |

---

## Companion Docs
- [`CONTEXT.md`](./CONTEXT.md) — Exhaustive engine audit, 3,000-seed simulation data, and logged field-test edge cases.
- [`PROMPT.md`](./PROMPT.md) — Model-agnostic continuation prompt for collaborating with any GPT / LLM supplied with `d2decomped`.
