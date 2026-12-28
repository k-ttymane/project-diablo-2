# Nightmare — Black Marsh → Forgotten Tower → Cellars 1–5 (The Countess)

Source-code-verified full 5-floor descent guide from `d2decomped` (`components/drlg/maze.cpp`, `maze.type == 4`, `kSpecials[5]` & `kSpecials[9]`, `LvlMaze.txt` Levels `21–25`, **12 Rooms Per Floor (Levels 1–4)**).

> **2-Second Rule (All 4 Maze Floors):** On **Tower Cellar Levels 1, 2, 3, and 4**, step out of the entrance stairs and go **CHARACTER'S LEFT (+90° Clockwise / Shield Side)**!
> - **Left Open (~64%):** Check the **Tight L-Hook (`1 Fwd → 1 Left`: `20.1%`!)** first, then sweep **🟢 1ST Green** → **🔵 2ND Blue**!
> - **Left Solid Void (~36%):** Skip Green — run **🔵 2ND Blue** → **🟡 3RD Yellow Straight** → **🟠 4TH Orange Wrap**.
> - **Bonus Super Chest Tell:** Any T-shaped room with lit torches on the NW wall spawns a guaranteed Super Chest in Tower Cellars 1–4.

---

## Step 0 & Step 2: Black Marsh Entry & Tower Cellar Level 5 (Countess Chamber)

<table>
  <tr>
    <th width="50%">STEP 0: Black Marsh (WP → Forgotten Tower)</th>
    <th width="50%">STEP 2: Tower Cellar Level 5 (Both Static Layouts)</th>
  </tr>
  <tr>
    <td><a href="../../assets/countess-extra/black-marsh-tower.jpg"><img src="../../assets/countess-extra/black-marsh-tower.jpg" width="100%" alt="Black Marsh WP to Forgotten Tower"/></a></td>
    <td><a href="../../assets/countess-extra/tower-lvl5-countess.jpg"><img src="../../assets/countess-extra/tower-lvl5-countess.jpg" width="100%" alt="Tower Cellar Level 5 Countess"/></a></td>
  </tr>
  <tr>
    <td>WP & Forgotten Tower (<code>def 163</code>) both place via <code>anywhere()</code> → run an expanding clockwise spiral around the WP.</td>
    <td>Only <b>2 symmetrical static layouts</b> (NW Wing or NE Wing): push straight through the long hall into the opposite main room for The Countess. <i>(Hell: Fire + Cold Immune!)</i></td>
  </tr>
</table>

---

## Step 1: Tower Cellar Levels 1–4 (`12 Rooms Per Floor (Levels 1–4)`) — Empirical Breakdown

| Floor | Level ID | Rooms (Nightmare) | Left Open (64%) | Tight `1-1` L-Hook | Left Void (36%) |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **Tower Cellar 1–4** | `21–24` | **12 rooms** (`8×8`) | **96.2% Left** (`71%` Green + `25%` Blue) | **20.1%** | `34%` Blue · `31%` Yellow · `23%` Green · `12%` Orange |

### Quick-Jump Orientation Strip (Click Your Entrance Stairs Exit)

<table>
  <tr>
    <th align="center" width="25%"><a href="#stairs-sw">Stairs Exit SW ↙</a><br/><sub>Next Floor: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#stairs-nw">Stairs Exit NW ↖</a><br/><sub>Next Floor: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#stairs-ne">Stairs Exit NE ↗</a><br/><sub>Next Floor: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#stairs-se">Stairs Exit SE ↘</a><br/><sub>Next Floor: <code>\ NE Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#stairs-sw"><img src="../../assets/countess-nm/wp-sw-primary.jpg" width="100%" alt="Stairs Exit SW Primary"/></a></td>
    <td align="center"><a href="#stairs-nw"><img src="../../assets/countess-nm/wp-nw-primary.jpg" width="100%" alt="Stairs Exit NW Primary"/></a></td>
    <td align="center"><a href="#stairs-ne"><img src="../../assets/countess-nm/wp-ne-primary.jpg" width="100%" alt="Stairs Exit NE Primary"/></a></td>
    <td align="center"><a href="#stairs-se"><img src="../../assets/countess-nm/wp-se-primary.jpg" width="100%" alt="Stairs Exit SE Primary"/></a></td>
  </tr>
</table>

---

## Side-by-Side True 1:1 Scale Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="stairs-sw"></a>1. Stairs Exit SW ↙ — Next Floor Door: `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~64%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~36%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/countess-nm/wp-sw-primary.jpg"><img src="../../assets/countess-nm/wp-sw-primary.jpg" width="100%" alt="Nightmare Tower Stairs Exit SW Primary"/></a></td>
    <td><a href="../../assets/countess-nm/wp-sw-edge-cases.jpg"><img src="../../assets/countess-nm/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Tower Stairs Exit SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook (`20.1%`) + Left **SE** (`71%`) · 🔵 **2ND:** Fwd **SW** → **SE** (`25%`)</td>
    <td>🔵 **2ND:** Fwd **SW** → **SE** (`34%`) · 🟡 **3RD:** Straight **SW** (`31%`) · 🟠 **4TH:** Right **NW** → Wrap (`12%`)</td>
  </tr>
</table>
### <a id="stairs-nw"></a>2. Stairs Exit NW ↖ — Next Floor Door: `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~64%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~36%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/countess-nm/wp-nw-primary.jpg"><img src="../../assets/countess-nm/wp-nw-primary.jpg" width="100%" alt="Nightmare Tower Stairs Exit NW Primary"/></a></td>
    <td><a href="../../assets/countess-nm/wp-nw-edge-cases.jpg"><img src="../../assets/countess-nm/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Tower Stairs Exit NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook (`20.1%`) + Left **SW** (`71%`) · 🔵 **2ND:** Fwd **NW** → **SW** (`25%`)</td>
    <td>🔵 **2ND:** Fwd **NW** → **SW** (`34%`) · 🟡 **3RD:** Straight **NW** (`31%`) · 🟠 **4TH:** Right **NE** → Wrap (`12%`)</td>
  </tr>
</table>
### <a id="stairs-ne"></a>3. Stairs Exit NE ↗ — Next Floor Door: `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~64%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~36%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/countess-nm/wp-ne-primary.jpg"><img src="../../assets/countess-nm/wp-ne-primary.jpg" width="100%" alt="Nightmare Tower Stairs Exit NE Primary"/></a></td>
    <td><a href="../../assets/countess-nm/wp-ne-edge-cases.jpg"><img src="../../assets/countess-nm/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Tower Stairs Exit NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook (`20.1%`) + Left **NW** (`71%`) · 🔵 **2ND:** Fwd **NE** → **NW** (`25%`)</td>
    <td>🔵 **2ND:** Fwd **NE** → **NW** (`34%`) · 🟡 **3RD:** Straight **NE** (`31%`) · 🟠 **4TH:** Right **SE** → Wrap (`12%`)</td>
  </tr>
</table>
### <a id="stairs-se"></a>4. Stairs Exit SE ↘ — Next Floor Door: `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — True 1:1 Scale · Left Open (~64%)</th>
    <th width="50%">EDGE CASES — True 1:1 Scale · Left Void (~36%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/countess-nm/wp-se-primary.jpg"><img src="../../assets/countess-nm/wp-se-primary.jpg" width="100%" alt="Nightmare Tower Stairs Exit SE Primary"/></a></td>
    <td><a href="../../assets/countess-nm/wp-se-edge-cases.jpg"><img src="../../assets/countess-nm/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Tower Stairs Exit SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Tight Hook (`20.1%`) + Left **NE** (`71%`) · 🔵 **2ND:** Fwd **SE** → **NE** (`25%`)</td>
    <td>🔵 **2ND:** Fwd **SE** → **NE** (`34%`) · 🟡 **3RD:** Straight **SE** (`31%`) · 🟠 **4TH:** Right **SW** → Wrap (`12%`)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)
- **`maze.cpp` (`maze.type == 4`, `LvlMaze` Levels `21–24`, `8×8` rooms, `Merge = 500`):** Builds **NO center ring** (`first` room alone → random growth → `500/1000` edge merge).
- **Difficulty Scaling (`LvlMaze.txt`):** Normal = `6 / 6 / 6 / 6` rooms; Nightmare = `12 / 12 / 12 / 12` rooms; **Hell tapers down `24 → 20 → 16 → 12` rooms** as you descend from Level 1 to Level 4!
- **Strict +90° Left Lock (`kSpecials[5]` & `kSpecials[9]`):** Entrance (`kSpecials[5]`) sits at `turn`, and Next Floor Down (`kSpecials[9]`) sits at `(turn + 1) & 3` — guaranteeing **+90° LEFT (Clockwise)** on all 4 floors across all difficulties. Level 5 (`Level 25`) is a `DrlgType 2` static preset with 2 symmetrical files.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
