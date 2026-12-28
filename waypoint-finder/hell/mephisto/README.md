# Hell Durance of Hate Level 2 → Level 3 (Mephisto)

Source-code-verified tactical pathing guide built from `d2decomped` (`components/drlg/maze.cpp` / `game.exe 1.14d`, Level `101`, LevelType `22`, `48` rooms in Hell) and field-tested against live Hell runs.

> **2-Second Frame-1 Rule:** Step out of the Waypoint and check **1 tile to your character's Left**:
> - **LEFT IS OPEN (~63% of Hell seeds):** Run **Primary** — **🟢 1ST Green** (Immediate Left perimeter) → **🔵 2ND Blue** (1–2 rooms Straight, then cut Left). Catches **~88%** of Left-Open spawns.
> - **LEFT IS SOLID VOID (~37% of Hell seeds):** Skip Green completely — run **Edge Cases** — **🔵 2ND Blue** (push past void, cut Left) → **🟡 3RD Yellow** (push Straight all the way across) → **🟠 4TH Orange** (swing Right → Back Wrap) → **🔴 5TH Red** (interior center pocket).
> - **Instant Wrong-Door Filter (Level 1 Stairs):**
>   - WP exits **Up (`NE` / `NW`)** → Level 3 door is **always `/` NW Wall** (skip `\` NE doors — that's Level 1).
>   - WP exits **Down (`SW` / `SE`)** → Level 3 door is **always `\` NE Wall** (skip `/` NW doors — that's Level 1).

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>Lvl 3 Door: <code>\</code> NE Wall</sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>Lvl 3 Door: <code>/</code> NW Wall</sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>Lvl 3 Door: <code>/</code> NW Wall</sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>Lvl 3 Door: <code>\</code> NE Wall</sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="images/wp-sw-primary.jpg" width="100%" alt="SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="images/wp-nw-primary.jpg" width="100%" alt="NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="images/wp-ne-primary.jpg" width="100%" alt="NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="images/wp-se-primary.jpg" width="100%" alt="SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (5,000-Seed `maze.cpp` Empirical Breakdown)

| WP Exits | Left Open (~63%): Primary (Green → Blue) | Left Void (~37%): Edge Cases (Blue → Yellow → Orange → Red) | Lvl 3 Door Wall | Wrong Door (Lvl 1: 80% Right) |
| :--- | :--- | :--- | :--- | :--- |
| **SW** ↙ | 🟢 **1ST:** Left **SE** (44%) → 🔵 **2ND:** Fwd **SW** → **SE** (45%) | 🔵 **2ND:** Fwd **SW** → **SE** (41%) · 🟡 **3RD:** Straight **SW** (25%) · 🟠 **4TH:** Right **NW** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`\` NE Wall** | `/` NW Wall |
| **NW** ↖ | 🟢 **1ST:** Left **SW** (44%) → 🔵 **2ND:** Fwd **NW** → **SW** (45%) | 🔵 **2ND:** Fwd **NW** → **SW** (41%) · 🟡 **3RD:** Straight **NW** (25%) · 🟠 **4TH:** Right **NE** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`/` NW Wall** | `\` NE Wall |
| **NE** ↗ | 🟢 **1ST:** Left **NW** (44%) → 🔵 **2ND:** Fwd **NE** → **NW** (45%) | 🔵 **2ND:** Fwd **NE** → **NW** (41%) · 🟡 **3RD:** Straight **NE** (25%) · 🟠 **4TH:** Right **SE** → Back **SW** Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`/` NW Wall** | `\` NE Wall |
| **SE** ↘ | 🟢 **1ST:** Left **NE** (44%) → 🔵 **2ND:** Fwd **SE** → **NE** (45%) | 🔵 **2ND:** Fwd **SE** → **NE** (41%) · 🟡 **3RD:** Straight **SE** (25%) · 🟠 **4TH:** Right **SW** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`\` NE Wall** | `/` NW Wall |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW (Bottom-Left) — Lvl 3 Door: `\` NE Wall | Skip `/` NW Wall (Lvl 1)
<table>
  <tr>
    <th width="50%">PRIMARY — Left (SE) Open (~63%)</th>
    <th width="50%">EDGE CASES — Left (SE) Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-sw-primary.jpg"><img src="images/wp-sw-primary.jpg" width="100%" alt="Hell Durance 2 WP Exits SW Primary"/></a></td>
    <td><a href="images/wp-sw-edge-cases.jpg"><img src="images/wp-sw-edge-cases.jpg" width="100%" alt="Hell Durance 2 WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 <b>1ST:</b> Immediate Left (SE) perimeter (44%) · 🔵 <b>2ND:</b> Fwd SW → Left SE (45%)</td>
    <td>🔵 <b>2ND:</b> Fwd SW → Left SE (41%) · 🟡 <b>3RD:</b> Straight SW to SW corner (25%) · 🟠 <b>4TH:</b> Right NW → Wrap (16%) · 🔴 <b>5TH:</b> Interior (2%)</td>
  </tr>
</table>

### <a id="wp-exits-nw"></a>2. WP Exits NW (Top-Left) — Lvl 3 Door: `/` NW Wall | Skip `\` NE Wall (Lvl 1)
<table>
  <tr>
    <th width="50%">PRIMARY — Left (SW) Open (~63%)</th>
    <th width="50%">EDGE CASES — Left (SW) Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-nw-primary.jpg"><img src="images/wp-nw-primary.jpg" width="100%" alt="Hell Durance 2 WP Exits NW Primary"/></a></td>
    <td><a href="images/wp-nw-edge-cases.jpg"><img src="images/wp-nw-edge-cases.jpg" width="100%" alt="Hell Durance 2 WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 <b>1ST:</b> Immediate Left (SW) perimeter (44%) · 🔵 <b>2ND:</b> Fwd NW → Left SW (45%)</td>
    <td>🔵 <b>2ND:</b> Fwd NW → Left SW (41%) · 🟡 <b>3RD:</b> Straight NW to NW corner (25%) · 🟠 <b>4TH:</b> Right NE → Wrap (16%) · 🔴 <b>5TH:</b> Interior (2%)</td>
  </tr>
</table>

### <a id="wp-exits-ne"></a>3. WP Exits NE (Top-Right) — Lvl 3 Door: `/` NW Wall | Skip `\` NE Wall (Lvl 1)
<table>
  <tr>
    <th width="50%">PRIMARY — Left (NW) Open (~63%)</th>
    <th width="50%">EDGE CASES — Left (NW) Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-ne-primary.jpg"><img src="images/wp-ne-primary.jpg" width="100%" alt="Hell Durance 2 WP Exits NE Primary"/></a></td>
    <td><a href="images/wp-ne-edge-cases.jpg"><img src="images/wp-ne-edge-cases.jpg" width="100%" alt="Hell Durance 2 WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 <b>1ST:</b> Immediate Left (NW) perimeter (44%) · 🔵 <b>2ND:</b> Fwd NE → Left NW (45%)</td>
    <td>🔵 <b>2ND:</b> Fwd NE → Left NW (41%) · 🟡 <b>3RD:</b> Straight NE to NE corner (25%) · 🟠 <b>4TH:</b> Right SE → Back SW Wrap (16%) · 🔴 <b>5TH:</b> Interior (2%)</td>
  </tr>
</table>

### <a id="wp-exits-se"></a>4. WP Exits SE (Bottom-Right) — Lvl 3 Door: `\` NE Wall | Skip `/` NW Wall (Lvl 1)
<table>
  <tr>
    <th width="50%">PRIMARY — Left (NE) Open (~63%)</th>
    <th width="50%">EDGE CASES — Left (NE) Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-se-primary.jpg"><img src="images/wp-se-primary.jpg" width="100%" alt="Hell Durance 2 WP Exits SE Primary"/></a></td>
    <td><a href="images/wp-se-edge-cases.jpg"><img src="images/wp-se-edge-cases.jpg" width="100%" alt="Hell Durance 2 WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 <b>1ST:</b> Immediate Left (NE) perimeter (44%) · 🔵 <b>2ND:</b> Fwd SE → Left NE (45%)</td>
    <td>🔵 <b>2ND:</b> Fwd SE → Left NE (41%) · 🟡 <b>3RD:</b> Straight SE to SE corner (25%) · 🟠 <b>4TH:</b> Right SW → Wrap (16%) · 🔴 <b>5TH:</b> Interior (2%)</td>
  </tr>
</table>

---

## DRLG Engine Proof (`d2decomped` — `components/drlg/maze.cpp`)

1. **2×2 Core + Newest-First Growth (`FUN_00670f60(2)` → `FUN_00671210`):** Durance 2 (`Level 101`, `LevelType 22`) starts with a centered 2×2 ring, grows to `12` rooms (Normal) or `48` rooms (Nightmare/Hell), inserts every new room at index `0` of `list` (`FUN_0066b970`), and merges adjacent rooms (`FUN_00670c70`).
2. **Strict 90° Rotation Lock (`FUN_00672f60`, `kAct3Specials[4..6]`):** Rolls one starting `turn = seed.next() & 3`, then places:
   - **Level 1 Entrance (`[4]`):** `turn` → **−90° (Right)** from the Waypoint (`80%` right-side spawn).
   - **Waypoint (`[5]`):** `(turn + 1) & 3`
   - **Level 3 Exit (`[6]`):** `(turn + 2) & 3` → **+90° (Left)** from the Waypoint (`77%` left-side spawn overall; `88%` when Left is open).
3. **Why Left-Void Edge Cases Happen (`FUN_006724e0` / `FUN_00670eb0`):** Both WP and Level 3 scan `list` from index `0` for the first 1-link room matching their `turn` mask. When the WP lands on an indented outer corner whose immediate Left is solid void (`36.8%` of Hell seeds), the scan must walk past the void or back into an earlier branch — shifting probability into **Blue (`41.2%`)**, **Yellow Straight (`24.5%`)**, and **Orange Right-Wrap (`16.4%`)**, while **Interior Center Pockets (`Red`)** account for only **`2.0%`** of all Hell seeds.
