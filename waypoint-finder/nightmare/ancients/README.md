# Nightmare — Ancients' Way → Arreat Summit (The Ancients — 15 Rooms)

Source-code-verified guide (`maze.cpp`, Level `118`, **15 rooms** across all difficulties).

> **2-Second Rule:** From the Ancients' Way WP, **Arreat Summit is +180° STRAIGHT**! Push **🟢 1ST Straight (53%)** → **🔵 2ND Fwd-Right (25%)** → **🟡 3RD Fwd-Left (20%)**. *(Icy Cellar is the decoy on your Right!)*

---

## Quick-Jump Orientation Strip (Click Any Direction)

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">WP Exits SW ↙</a><br/><sub>Arreat Summit: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">WP Exits NW ↖</a><br/><sub>Arreat Summit: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">WP Exits NE ↗</a><br/><sub>Arreat Summit: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">WP Exits SE ↘</a><br/><sub>Arreat Summit: <code>\ NE Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../assets/ancients/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../assets/ancients/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../assets/ancients/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../assets/ancients/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Straight Open: Primary) | Edge Cases (Straight Void: Fallback) | Arreat Summit Door | Icy Cellar |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Straight **SW** (53%) · 🔵 **2ND:** Fwd-Right **NW** (25%) | 🟡 **3RD:** Fwd-Left **SE** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `Icy Cellar (Right NW)` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Straight **NW** (53%) · 🔵 **2ND:** Fwd-Right **NE** (25%) | 🟡 **3RD:** Fwd-Left **SW** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `Icy Cellar (Right NE)` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Straight **NE** (53%) · 🔵 **2ND:** Fwd-Right **SE** (25%) | 🟡 **3RD:** Fwd-Left **NW** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `Icy Cellar (Right SE)` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Straight **SE** (53%) · 🔵 **2ND:** Fwd-Right **SW** (25%) | 🟡 **3RD:** Fwd-Left **NE** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `Icy Cellar (Right SW)` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Arreat Summit: `/ NW Wall` | Icy Cellar: `Icy Cellar (Right NW)`
<table>
  <tr>
    <th width="50%">PRIMARY — Straight Open (Primary)</th>
    <th width="50%">EDGE CASES — Straight Void (Fallback)</th>
  </tr>
  <tr>
    <td><a href="../../assets/ancients/wp-sw-primary.jpg"><img src="../../assets/ancients/wp-sw-primary.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="../../assets/ancients/wp-sw-edge-cases.jpg"><img src="../../assets/ancients/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight **SW** (53%) · 🔵 **2ND:** Fwd-Right **NW** (25%)</td>
    <td>🟡 **3RD:** Fwd-Left **SE** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Arreat Summit: `/ NW Wall` | Icy Cellar: `Icy Cellar (Right NE)`
<table>
  <tr>
    <th width="50%">PRIMARY — Straight Open (Primary)</th>
    <th width="50%">EDGE CASES — Straight Void (Fallback)</th>
  </tr>
  <tr>
    <td><a href="../../assets/ancients/wp-nw-primary.jpg"><img src="../../assets/ancients/wp-nw-primary.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="../../assets/ancients/wp-nw-edge-cases.jpg"><img src="../../assets/ancients/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight **NW** (53%) · 🔵 **2ND:** Fwd-Right **NE** (25%)</td>
    <td>🟡 **3RD:** Fwd-Left **SW** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Arreat Summit: `\ NE Wall` | Icy Cellar: `Icy Cellar (Right SE)`
<table>
  <tr>
    <th width="50%">PRIMARY — Straight Open (Primary)</th>
    <th width="50%">EDGE CASES — Straight Void (Fallback)</th>
  </tr>
  <tr>
    <td><a href="../../assets/ancients/wp-ne-primary.jpg"><img src="../../assets/ancients/wp-ne-primary.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="../../assets/ancients/wp-ne-edge-cases.jpg"><img src="../../assets/ancients/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight **NE** (53%) · 🔵 **2ND:** Fwd-Right **SE** (25%)</td>
    <td>🟡 **3RD:** Fwd-Left **NW** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Arreat Summit: `\ NE Wall` | Icy Cellar: `Icy Cellar (Right SW)`
<table>
  <tr>
    <th width="50%">PRIMARY — Straight Open (Primary)</th>
    <th width="50%">EDGE CASES — Straight Void (Fallback)</th>
  </tr>
  <tr>
    <td><a href="../../assets/ancients/wp-se-primary.jpg"><img src="../../assets/ancients/wp-se-primary.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="../../assets/ancients/wp-se-edge-cases.jpg"><img src="../../assets/ancients/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Ancients' Way → Arreat Summit (The Ancients — 15 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight **SE** (53%) · 🔵 **2ND:** Fwd-Right **SW** (25%)</td>
    <td>🟡 **3RD:** Fwd-Left **NE** (20%) · 🟠 **4TH:** Wrap Back (1%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_00673530` (`maze.cpp`, Level `118`, Type `33`, 15 rooms):** Exact same special order as Crystalline Passage: Frozen Tundra Entrance (`turn`), **Arreat Summit (`turn+1`)**, Icy Cellar (`turn+2`), **WP (`turn+3`)**.
- **Relative to WP (`turn+3`):** **Arreat Summit is +180° STRAIGHT** (from Frozen Tundra entrance it is +90° Left). **Icy Cellar** sits at −90° Right (the Wrong Door!).
- **3,000-Seed Result:** `53.4%` Straight, `25.4%` Fwd-Right, `19.9%` Fwd-Left, `1.1%` Wrap Back, `0.3%` Interior.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
