# Nightmare — Crystalline Passage → Frozen River (Anya — 10 Rooms)

Source-code-verified guide (`maze.cpp`, Level `113`, **10 rooms** + 1-room static Frozen River).

> **2-Second Rule:** From the Crystalline Passage WP, **Frozen River is CHARACTER'S RIGHT (−90° CCW)**! **Right Open (~72%):** Green → Blue hits **98%**! **Right Void (~28%):** Push Blue (31%) → Yellow Straight (20%) → Orange Wrap (15%). *(Avoid Straight — that's Glacial Trail!)*

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>Frozen River: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>Frozen River: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>Frozen River: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>Frozen River: <code>/ NW Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../assets/anya/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../assets/anya/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../assets/anya/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../assets/anya/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Right Open: ~72%) | Edge Cases (Right Void: ~28%) | Frozen River Door | Glacial Trail |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Right **NW** (85%) · 🔵 **2ND:** Fwd **SW** → **NW** (14%) | 🔵 **2ND:** Fwd **SW** → **NW** (31%) · 🟡 **3RD:** Straight **SW** (20%) · 🟠 **4TH:** Left **SE** → Wrap (15%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `Glacial Trail (Straight SW)` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Right **NE** (85%) · 🔵 **2ND:** Fwd **NW** → **NE** (14%) | 🔵 **2ND:** Fwd **NW** → **NE** (31%) · 🟡 **3RD:** Straight **NW** (20%) · 🟠 **4TH:** Left **SW** → Wrap (15%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `Glacial Trail (Straight NW)` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Right **SE** (85%) · 🔵 **2ND:** Fwd **NE** → **SE** (14%) | 🔵 **2ND:** Fwd **NE** → **SE** (31%) · 🟡 **3RD:** Straight **NE** (20%) · 🟠 **4TH:** Left **NW** → Wrap (15%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `Glacial Trail (Straight NE)` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Right **SW** (85%) · 🔵 **2ND:** Fwd **SE** → **SW** (14%) | 🔵 **2ND:** Fwd **SE** → **SW** (31%) · 🟡 **3RD:** Straight **SE** (20%) · 🟠 **4TH:** Left **NE** → Wrap (15%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `Glacial Trail (Straight SE)` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Frozen River: `/ NW Wall` | Glacial Trail: `Glacial Trail (Straight SW)`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~72%)</th>
    <th width="50%">EDGE CASES — Right Void (~28%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/anya/wp-sw-primary.jpg"><img src="../../assets/anya/wp-sw-primary.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="../../assets/anya/wp-sw-edge-cases.jpg"><img src="../../assets/anya/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NW** (85%) · 🔵 **2ND:** Fwd **SW** → **NW** (14%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **NW** (31%) · 🟡 **3RD:** Straight **SW** (20%) · 🟠 **4TH:** Left **SE** → Wrap (15%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Frozen River: `\ NE Wall` | Glacial Trail: `Glacial Trail (Straight NW)`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~72%)</th>
    <th width="50%">EDGE CASES — Right Void (~28%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/anya/wp-nw-primary.jpg"><img src="../../assets/anya/wp-nw-primary.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="../../assets/anya/wp-nw-edge-cases.jpg"><img src="../../assets/anya/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **NE** (85%) · 🔵 **2ND:** Fwd **NW** → **NE** (14%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **NE** (31%) · 🟡 **3RD:** Straight **NW** (20%) · 🟠 **4TH:** Left **SW** → Wrap (15%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Frozen River: `\ NE Wall` | Glacial Trail: `Glacial Trail (Straight NE)`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~72%)</th>
    <th width="50%">EDGE CASES — Right Void (~28%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/anya/wp-ne-primary.jpg"><img src="../../assets/anya/wp-ne-primary.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="../../assets/anya/wp-ne-edge-cases.jpg"><img src="../../assets/anya/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SE** (85%) · 🔵 **2ND:** Fwd **NE** → **SE** (14%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **SE** (31%) · 🟡 **3RD:** Straight **NE** (20%) · 🟠 **4TH:** Left **NW** → Wrap (15%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Frozen River: `/ NW Wall` | Glacial Trail: `Glacial Trail (Straight SE)`
<table>
  <tr>
    <th width="50%">PRIMARY — Right Open (~72%)</th>
    <th width="50%">EDGE CASES — Right Void (~28%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/anya/wp-se-primary.jpg"><img src="../../assets/anya/wp-se-primary.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="../../assets/anya/wp-se-edge-cases.jpg"><img src="../../assets/anya/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Crystalline Passage → Frozen River (Anya — 10 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Right **SW** (85%) · 🔵 **2ND:** Fwd **SE** → **SW** (14%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **SW** (31%) · 🟡 **3RD:** Straight **SE** (20%) · 🟠 **4TH:** Left **NE** → Wrap (15%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>

---

## Stage 2: Frozen River (`Level 114` — Both 1-Room Static Presets `0x40e` / `0x40f`)

<table>
  <tr><th align="center">Frozen River (64×64 Single Room) — Follow Outer River Bank to Frozen Anya & Frozenstein</th></tr>
  <tr><td align="center"><a href="../../assets/anya-extra/frozen-river-anya.jpg"><img src="../../assets/anya-extra/frozen-river-anya.jpg" width="75%" alt="Frozen River Anya Static Presets"/></a></td></tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_00673530` (`maze.cpp`, Level `113`, Type `33`, 10 rooms):** Places Entrance (`turn`), Glacial Trail (`turn+1`), **Frozen River (`turn+2`)**, and **WP (`turn+3`)**.
- **Relative to WP (`turn+3`):** **Frozen River is −90° RIGHT (CCW)** (`98.3%` Right when Right is open!), Glacial Trail is +180° Straight, and Arreat Plateau Entrance is +90° Left.
- **Inside Frozen River (`Level 114`):** `maze.cpp:173` sets `one_room = true` (`0x40e` or `0x40f` by `seed(2)`): there are only **2 static presets** — hug the outer river bank all the way around to Frozen Anya.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
