# Nightmare — Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms)

Source-code-verified guide (`maze.cpp`, Level `129`, **9 rooms** across all difficulties).

> **2-Second Rule:** WSK 2 is **CHARACTER'S RIGHT (−90° CCW)**. Check **1 tile to your RIGHT**: **Right Open (~71%):** Green → Blue hits **98%**! **Right Void (~29%):** Push Blue (27%) → Yellow Straight (26%) → Orange Wrap (13%). *(WSK 3 → Throne has NO lock in code — hug perimeter!)*

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>WSK 3: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>WSK 3: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>WSK 3: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>WSK 3: <code>/ NW Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../assets/baal/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../assets/baal/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../assets/baal/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../assets/baal/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Right Open: ~71%) | Edge Cases (Right Void: ~29%) | WSK 3 Door | WSK 1 Entrance |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Right **NW** (79%) · 🔵 **2ND:** Fwd **SW** → **NW** (19%) | 🔵 **2ND:** Fwd **SW** → **NW** (27%) · 🟡 **3RD:** Straight **SW** (26%) · 🟠 **4TH:** Left **SE** → Wrap (13%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `3-Arm Center` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Right **NE** (79%) · 🔵 **2ND:** Fwd **NW** → **NE** (19%) | 🔵 **2ND:** Fwd **NW** → **NE** (27%) · 🟡 **3RD:** Straight **NW** (26%) · 🟠 **4TH:** Left **SW** → Wrap (13%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `3-Arm Center` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Right **SE** (79%) · 🔵 **2ND:** Fwd **NE** → **SE** (19%) | 🔵 **2ND:** Fwd **NE** → **SE** (27%) · 🟡 **3RD:** Straight **NE** (26%) · 🟠 **4TH:** Left **NW** → Wrap (13%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `3-Arm Center` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Right **SW** (79%) · 🔵 **2ND:** Fwd **SE** → **SW** (19%) | 🔵 **2ND:** Fwd **SE** → **SW** (27%) · 🟡 **3RD:** Straight **SE** (26%) · 🟠 **4TH:** Left **NE** → Wrap (13%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `3-Arm Center` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — WSK 3: `/ NW Wall` | WSK 1 Entrance: `3-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~71%)</th>
    <th width="50%">EDGE CASES — Right Void (~29%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/baal/wp-sw-primary.jpg"><img src="../../assets/baal/wp-sw-primary.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="../../assets/baal/wp-sw-edge-cases.jpg"><img src="../../assets/baal/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NW** (79%) · 🔵 **2ND:** Fwd **SW** → **NW** (19%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **NW** (27%) · 🟡 **3RD:** Straight **SW** (26%) · 🟠 **4TH:** Left **SE** → Wrap (13%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — WSK 3: `\ NE Wall` | WSK 1 Entrance: `3-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~71%)</th>
    <th width="50%">EDGE CASES — Right Void (~29%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/baal/wp-nw-primary.jpg"><img src="../../assets/baal/wp-nw-primary.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="../../assets/baal/wp-nw-edge-cases.jpg"><img src="../../assets/baal/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NE** (79%) · 🔵 **2ND:** Fwd **NW** → **NE** (19%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **NE** (27%) · 🟡 **3RD:** Straight **NW** (26%) · 🟠 **4TH:** Left **SW** → Wrap (13%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — WSK 3: `\ NE Wall` | WSK 1 Entrance: `3-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~71%)</th>
    <th width="50%">EDGE CASES — Right Void (~29%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/baal/wp-ne-primary.jpg"><img src="../../assets/baal/wp-ne-primary.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="../../assets/baal/wp-ne-edge-cases.jpg"><img src="../../assets/baal/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SE** (79%) · 🔵 **2ND:** Fwd **NE** → **SE** (19%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **SE** (27%) · 🟡 **3RD:** Straight **NE** (26%) · 🟠 **4TH:** Left **NW** → Wrap (13%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — WSK 3: `/ NW Wall` | WSK 1 Entrance: `3-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~71%)</th>
    <th width="50%">EDGE CASES — Right Void (~29%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/baal/wp-se-primary.jpg"><img src="../../assets/baal/wp-se-primary.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="../../assets/baal/wp-se-edge-cases.jpg"><img src="../../assets/baal/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Worldstone Keep Level 2 → Level 3 → Throne (Baal — 9 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SW** (79%) · 🔵 **2ND:** Fwd **SE** → **SW** (19%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **SW** (27%) · 🟡 **3RD:** Straight **SE** (26%) · 🟠 **4TH:** Left **NE** → Wrap (13%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_006730b0` (`maze.cpp`, Level `129`, Type `34`, 9 rooms across all difficulties):** Builds a 3-arm center entrance (`kWorldstoneEntrance`), grows to 9 rooms, rolls a fresh `turn`, then places **WSK 3 (`kAct5Specials[0]`) FIRST at `turn`** and **WP (`kAct5Specials[1]`) SECOND at `turn+1`** → **WP → WSK 3 is strictly −90° RIGHT (CCW)**!
- **3,000-Seed Result:** Because WSK 2 is compact (9 rooms), when Right is open (`71.3%`), **98.1%** of seeds place WSK 3 on the Right (`79%` Green + `19%` Blue) with **0.0%** interior center spawns.
- **WSK Level 3 → Throne of Destruction (`Level 130`, 9 rooms):** Fresh random `turn`, no WP and no entrance lock — sweep the outer perimeter clockwise or counter-clockwise. Throne (`131`) is a static preset.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
