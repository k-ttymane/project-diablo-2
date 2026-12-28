# Nightmare — Durance of Hate Level 2 → Level 3 (Mephisto — True 1:1 Scale · 48 Rooms)

Source-code-verified & live-tested **True 1:1 Scale** tactical guide built directly from real 48-room `d2decomped` (`maze.cpp`, Level `101`, `12×12` rooms, `~9.5×9.5` room footprint) with a **5,000-seed spatial probability heatmap** shaded into every room and a **1:1 in-game closeup inset**.

> **2-Second Frame-1 Rule:** Step 1 room out of the WP and check **1 tile to your character's Left**:
> - **LEFT IS OPEN (~63%):** Check the **Tight L-Hook (`1 Fwd → 1 Left`)** immediately — it is the **#1 hottest single tile on the entire 48-room map (`5.8%` when open; `11.3%` in the `2×2` hook cluster)**! Continue **🟢 1ST Green** (Left perimeter: `42%`) → **🔵 2ND Blue** (Fwd → Left cut: `46%`) = **`88%` total**.
> - **LEFT IS SOLID VOID (~37%):** Skip Green completely — run **🔵 2ND Blue** (`40%`) → **🟡 3RD Yellow Straight** (`26%`) → **🟠 4TH Orange Right-Wrap** (`17%`) → **🔴 5TH Red Interior** (`3%`).
> - **Instant Wrong-Door Filter (Level 1):** WP exits **Up (`NE`/`NW`)** → Lvl 3 is **`/` NW wall** (skip `\` NE doors). WP exits **Down (`SW`/`SE`)** → Lvl 3 is **`\` NE wall** (skip `/` NW doors).

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>Lvl 3: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>Lvl 3: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>Lvl 3: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>Lvl 3: <code>\ NE Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../hell/mephisto/images/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../hell/mephisto/images/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../hell/mephisto/images/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../hell/mephisto/images/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (5,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Left Open: ~63%) | Edge Cases (Left Void: ~37%) | Lvl 3 Door | Wrong Door (Lvl 1: 80% Right) |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Tight Hook **1 SW → 1 SE** (`5.8%`) + Left **SE** perimeter (`42%`) · 🔵 **2ND:** Fwd **SW** → **SE** (`46%`) | 🔵 **2ND:** Fwd **SW** → **SE** (`40%`) · 🟡 **3RD:** Straight **SW** (`26%`) · 🟠 **4TH:** Right **NW** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`) | **`\ NE Wall`** | `/ NW Wall` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Tight Hook **1 NW → 1 SW** (`5.8%`) + Left **SW** perimeter (`42%`) · 🔵 **2ND:** Fwd **NW** → **SW** (`46%`) | 🔵 **2ND:** Fwd **NW** → **SW** (`40%`) · 🟡 **3RD:** Straight **NW** (`26%`) · 🟠 **4TH:** Right **NE** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Tight Hook **1 NE → 1 NW** (`5.8%`) + Left **NW** perimeter (`42%`) · 🔵 **2ND:** Fwd **NE** → **NW** (`46%`) | 🔵 **2ND:** Fwd **NE** → **NW** (`40%`) · 🟡 **3RD:** Straight **NE** (`26%`) · 🟠 **4TH:** Right **SE** → Back **SW** Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Tight Hook **1 SE → 1 NE** (`5.8%`) + Left **NE** perimeter (`42%`) · 🔵 **2ND:** Fwd **SE** → **NE** (`46%`) | 🔵 **2ND:** Fwd **SE** → **NE** (`40%`) · 🟡 **3RD:** Straight **SE** (`26%`) · 🟠 **4TH:** Right **SW** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`) | **`\ NE Wall`** | `/ NW Wall` |

---

## Side-by-Side True 1:1 Scale Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~63%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-sw-primary.jpg"><img src="../../hell/mephisto/images/wp-sw-primary.jpg" width="100%" alt="Nightmare Durance 2 WP Exits SW Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-sw-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Durance 2 WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook **1 SW → 1 SE** (`5.8%`) + Left **SE** perimeter (`42%`) · 🔵 **2ND:** Fwd **SW** → **SE** (`46%`)</td>
    <td>🔵 **2ND:** Fwd **SW** → **SE** (`40%`) · 🟡 **3RD:** Straight **SW** (`26%`) · 🟠 **4TH:** Right **NW** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~63%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-nw-primary.jpg"><img src="../../hell/mephisto/images/wp-nw-primary.jpg" width="100%" alt="Nightmare Durance 2 WP Exits NW Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-nw-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Durance 2 WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook **1 NW → 1 SW** (`5.8%`) + Left **SW** perimeter (`42%`) · 🔵 **2ND:** Fwd **NW** → **SW** (`46%`)</td>
    <td>🔵 **2ND:** Fwd **NW** → **SW** (`40%`) · 🟡 **3RD:** Straight **NW** (`26%`) · 🟠 **4TH:** Right **NE** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~63%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-ne-primary.jpg"><img src="../../hell/mephisto/images/wp-ne-primary.jpg" width="100%" alt="Nightmare Durance 2 WP Exits NE Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-ne-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Durance 2 WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook **1 NE → 1 NW** (`5.8%`) + Left **NW** perimeter (`42%`) · 🔵 **2ND:** Fwd **NE** → **NW** (`46%`)</td>
    <td>🔵 **2ND:** Fwd **NE** → **NW** (`40%`) · 🟡 **3RD:** Straight **NE** (`26%`) · 🟠 **4TH:** Right **SE** → Back **SW** Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~63%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-se-primary.jpg"><img src="../../hell/mephisto/images/wp-se-primary.jpg" width="100%" alt="Nightmare Durance 2 WP Exits SE Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-se-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Durance 2 WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook **1 SE → 1 NE** (`5.8%`) + Left **NE** perimeter (`42%`) · 🔵 **2ND:** Fwd **SE** → **NE** (`46%`)</td>
    <td>🔵 **2ND:** Fwd **SE** → **NE** (`40%`) · 🟡 **3RD:** Straight **SE** (`26%`) · 🟠 **4TH:** Right **SW** → Wrap (`17%`) · 🔴 **5TH:** Interior (`3%`)</td>
  </tr>
</table>

---

## Stage 2: Durance of Hate Level 3 (`Level 102` — Mephisto Static Preset & PD2 Notes)

<table>
  <tr><th align="center">Static Boss Chamber — Blood Moat, Council Members (Bremm/Maffer/Wyand) & Mephisto</th></tr>
  <tr><td align="center"><a href="../../assets/mephisto-extra/durance-lvl3-mephisto.jpg"><img src="../../assets/mephisto-extra/durance-lvl3-mephisto.jpg" width="75%" alt="Durance of Hate Level 3 Mephisto"/></a></td></tr>
  <tr><td align="center"><b>Project Diablo 2 Note:</b> Mephisto can float across the blood moat (classic moat trick disabled) and Council Members spawn closer to Mephisto with 2 extra members.</td></tr>
</table>

---

## DRLG Source Verification (`d2decomped`)
- **`FUN_00673b30` / `FUN_00672f60` (`maze.cpp`, Level `101`, Type `22`):** Starts with a 2×2 center ring, grows to **48 rooms** (`~9.5×9.5` rooms, `12×12` tiles each), inserts every new room at index `0` of `list` (newest-first), and merges adjacent edges (`500/1000`).
- **Strict 90° Lock (`kAct3Specials[4..6]`):** Places **Lvl 1 Entrance** at `turn`, **WP** at `turn+1`, and **Lvl 3** at `turn+2` → **Lvl 3 is always +90° LEFT (CW)** and **Lvl 1 Wrong Door is always −90° RIGHT (CCW)** (`80%` right side).

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
