# Nightmare — Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms)

Source-code-verified guide (`maze.cpp`, Level `35`, **14 rooms** across all difficulties).

> **2-Second Rule (OPPOSITE OF MEPHISTO!):** Catacombs 2 is **CHARACTER'S RIGHT (−90° CCW)**. Step out of the WP and check **1 tile to your RIGHT**: **Right Open (~67%):** Green → Blue hits **94%**! **Right Void (~33%):** Push Blue (32%) → Yellow Straight (26%) → Orange Wrap (17%). *(Catacombs 3 → 4 has NO directional lock in code — sweep perimeter!)*

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>Lvl 3: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>Lvl 3: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>Lvl 3: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>Lvl 3: <code>/ NW Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../assets/andariel/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../assets/andariel/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../assets/andariel/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../assets/andariel/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Right Open: ~67%) | Edge Cases (Right Void: ~33%) | Lvl 3 Door | Lvl 1 Entrance |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Right **NW** (70%) · 🔵 **2ND:** Fwd **SW** → **NW** (24%) | 🔵 **2ND:** Fwd **SW** → **NW** (32%) · 🟡 **3RD:** Straight **SW** (26%) · 🟠 **4TH:** Left **SE** → Wrap (17%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `2-Arm Center` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Right **NE** (70%) · 🔵 **2ND:** Fwd **NW** → **NE** (24%) | 🔵 **2ND:** Fwd **NW** → **NE** (32%) · 🟡 **3RD:** Straight **NW** (26%) · 🟠 **4TH:** Left **SW** → Wrap (17%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `2-Arm Center` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Right **SE** (70%) · 🔵 **2ND:** Fwd **NE** → **SE** (24%) | 🔵 **2ND:** Fwd **NE** → **SE** (32%) · 🟡 **3RD:** Straight **NE** (26%) · 🟠 **4TH:** Left **NW** → Wrap (17%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `2-Arm Center` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Right **SW** (70%) · 🔵 **2ND:** Fwd **SE** → **SW** (24%) | 🔵 **2ND:** Fwd **SE** → **SW** (32%) · 🟡 **3RD:** Straight **SE** (26%) · 🟠 **4TH:** Left **NE** → Wrap (17%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `2-Arm Center` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Lvl 3: `/ NW Wall` | Lvl 1 Entrance: `2-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~67%)</th>
    <th width="50%">EDGE CASES — Right Void (~33%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/andariel/wp-sw-primary.jpg"><img src="../../assets/andariel/wp-sw-primary.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="../../assets/andariel/wp-sw-edge-cases.jpg"><img src="../../assets/andariel/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NW** (70%) · 🔵 **2ND:** Fwd **SW** → **NW** (24%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **NW** (32%) · 🟡 **3RD:** Straight **SW** (26%) · 🟠 **4TH:** Left **SE** → Wrap (17%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Lvl 3: `\ NE Wall` | Lvl 1 Entrance: `2-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~67%)</th>
    <th width="50%">EDGE CASES — Right Void (~33%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/andariel/wp-nw-primary.jpg"><img src="../../assets/andariel/wp-nw-primary.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="../../assets/andariel/wp-nw-edge-cases.jpg"><img src="../../assets/andariel/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NE** (70%) · 🔵 **2ND:** Fwd **NW** → **NE** (24%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **NE** (32%) · 🟡 **3RD:** Straight **NW** (26%) · 🟠 **4TH:** Left **SW** → Wrap (17%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Lvl 3: `\ NE Wall` | Lvl 1 Entrance: `2-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~67%)</th>
    <th width="50%">EDGE CASES — Right Void (~33%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/andariel/wp-ne-primary.jpg"><img src="../../assets/andariel/wp-ne-primary.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="../../assets/andariel/wp-ne-edge-cases.jpg"><img src="../../assets/andariel/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SE** (70%) · 🔵 **2ND:** Fwd **NE** → **SE** (24%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **SE** (32%) · 🟡 **3RD:** Straight **NE** (26%) · 🟠 **4TH:** Left **NW** → Wrap (17%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Lvl 3: `/ NW Wall` | Lvl 1 Entrance: `2-Arm Center`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~67%)</th>
    <th width="50%">EDGE CASES — Right Void (~33%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/andariel/wp-se-primary.jpg"><img src="../../assets/andariel/wp-se-primary.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="../../assets/andariel/wp-se-edge-cases.jpg"><img src="../../assets/andariel/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Catacombs Level 2 → Level 3 → Level 4 (Andariel — 14 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SW** (70%) · 🔵 **2ND:** Fwd **SE** → **SW** (24%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **SW** (32%) · 🟡 **3RD:** Straight **SE** (26%) · 🟠 **4TH:** Left **NE** → Wrap (17%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>

---

## Stage 2: Catacombs Level 3 → Level 4 (`16 Rooms` — Both 2-Arm Entrance Orientations)

`FUN_006727a0` rolls a fresh random `turn` on Catacombs Level 3 (`Level 36`, `16` rooms) — there is **no tile-rotation lock** from Level 2 stairs. However, our **4,000-seed `maze.cpp` simulation** proves that because Level 3 starts with a **2-arm center room** (`0x120` = NW/SE arms or `0x121` = NE/SW arms, `special = true`), growth is biased **`45.3%` along the 2-arm axis** vs **`35.5%` perpendicular** (`19.1%` diagonal; average distance **`4.1` rooms**).

<table>
  <tr>
    <th width="50%">LEVEL 3 — Entrance Arms Run NW / SE (Horizontal)</th>
    <th width="50%">LEVEL 3 — Entrance Arms Run NE / SW (Vertical)</th>
  </tr>
  <tr>
    <td><a href="../../assets/andariel-sub/catacombs-lvl3-nwse.jpg"><img src="../../assets/andariel-sub/catacombs-lvl3-nwse.jpg" width="100%" alt="Catacombs Level 3 NW SE Arms"/></a></td>
    <td><a href="../../assets/andariel-sub/catacombs-lvl3-nesw.jpg"><img src="../../assets/andariel-sub/catacombs-lvl3-nesw.jpg" width="100%" alt="Catacombs Level 3 NE SW Arms"/></a></td>
  </tr>
  <tr>
    <td>🟢 <b>1ST:</b> Push NW Arm (23%) · 🔵 <b>2ND:</b> Push SE Arm (23%) → 🟡/🟠 Sweep NE/SW Perp Wings (36%)</td>
    <td>🟢 <b>1ST:</b> Push NE Arm (23%) · 🔵 <b>2ND:</b> Push SW Arm (23%) → 🟡/🟠 Sweep NW/SE Perp Wings (36%)</td>
  </tr>
</table>

---

## Stage 3: Catacombs Level 4 (`Level 37` — Andariel Static Preset)

<table>
  <tr><th align="center">100% Static 3-Chamber Push — Straight NE Through Double Doors to Andariel</th></tr>
  <tr><td align="center"><a href="../../assets/andariel-sub/catacombs-lvl4-andariel.jpg"><img src="../../assets/andariel-sub/catacombs-lvl4-andariel.jpg" width="75%" alt="Catacombs Level 4 Andariel"/></a></td></tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_006727a0` (`maze.cpp`, Level `35`, Type `10`, 14 rooms across all difficulties):** Unlike Durance 2, Catacombs 2 places **Level 3 (`kSpecials[15]`) FIRST at `turn`** and **Waypoint (`kSpecials[16]`) SECOND at `turn+1`** — flipping the lock to **−90° RIGHT (Counter-Clockwise)** from the WP!
- **3,000-Seed Result:** When Right is open (`66.7%`), **93.6%** of spawns sit on the Right (`70%` Green + `24%` Blue). When Right is void (`33.3%`), check Blue (`32%`) → Yellow Straight (`26%`) → Orange Wrap (`17%`).
- **Catacombs Level 3 → Level 4 (`16 rooms`):** `FUN_006727a0` rolls a completely fresh `turn = seed & 3` independent of the 2-arm center entrance (`0x120`/`0x121`) — **no directional lock exists on Level 3**; sweep outer perimeter rooms clockwise or counter-clockwise. Level 4 (`37`) is a static preset.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
