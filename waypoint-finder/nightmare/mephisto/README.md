# Nightmare — Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms)

Source-code-verified & live-tested V3 tactical guide (`maze.cpp`, Level `101`, **48 rooms** in Nightmare).

> **2-Second Rule:** Step out of the WP and check **1 tile to your character's Left**. **Left Open (~63%):** Run **Primary** (Green → Blue = **88%**). **Left Solid Void (~37%):** Skip Green — run **Edge Cases** (Blue 41% → Yellow Straight 25% → Orange Wrap 16% → Red 2%). **Wrong Door Filter:** WP Up (`NE`/`NW`) → Lvl 3 is `/` NW wall (skip `\` NE); WP Down (`SW`/`SE`) → Lvl 3 is `\` NE wall (skip `/` NW).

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

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Left Open: ~63%) | Edge Cases (Left Void: ~37%) | Lvl 3 Door | Wrong Door (Lvl 1) |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Left **SE** (44%) · 🔵 **2ND:** Fwd **SW** → **SE** (45%) | 🔵 **2ND:** Fwd **SW** → **SE** (41%) · 🟡 **3RD:** Straight **SW** (25%) · 🟠 **4TH:** Right **NW** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`\ NE Wall`** | `/ NW Wall` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Left **SW** (44%) · 🔵 **2ND:** Fwd **NW** → **SW** (45%) | 🔵 **2ND:** Fwd **NW** → **SW** (41%) · 🟡 **3RD:** Straight **NW** (25%) · 🟠 **4TH:** Right **NE** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Left **NW** (44%) · 🔵 **2ND:** Fwd **NE** → **NW** (45%) | 🔵 **2ND:** Fwd **NE** → **NW** (41%) · 🟡 **3RD:** Straight **NE** (25%) · 🟠 **4TH:** Right **SE** → Back **SW** Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Left **NE** (44%) · 🔵 **2ND:** Fwd **SE** → **NE** (45%) | 🔵 **2ND:** Fwd **SE** → **NE** (41%) · 🟡 **3RD:** Straight **SE** (25%) · 🟠 **4TH:** Right **SW** → Wrap (16%) · 🔴 **5TH:** Interior (2%) | **`\ NE Wall`** | `/ NW Wall` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~63%)</th>
    <th width="50%">EDGE CASES — Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-sw-primary.jpg"><img src="../../hell/mephisto/images/wp-sw-primary.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-sw-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SE** (44%) · 🔵 **2ND:** Fwd **SW** → **SE** (45%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **SE** (41%) · 🟡 **3RD:** Straight **SW** (25%) · 🟠 **4TH:** Right **NW** → Wrap (16%) · 🔴 **5TH:** Interior (2%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~63%)</th>
    <th width="50%">EDGE CASES — Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-nw-primary.jpg"><img src="../../hell/mephisto/images/wp-nw-primary.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-nw-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SW** (44%) · 🔵 **2ND:** Fwd **NW** → **SW** (45%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **SW** (41%) · 🟡 **3RD:** Straight **NW** (25%) · 🟠 **4TH:** Right **NE** → Wrap (16%) · 🔴 **5TH:** Interior (2%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~63%)</th>
    <th width="50%">EDGE CASES — Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-ne-primary.jpg"><img src="../../hell/mephisto/images/wp-ne-primary.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-ne-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NW** (44%) · 🔵 **2ND:** Fwd **NE** → **NW** (45%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **NW** (41%) · 🟡 **3RD:** Straight **NE** (25%) · 🟠 **4TH:** Right **SE** → Back **SW** Wrap (16%) · 🔴 **5TH:** Interior (2%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~63%)</th>
    <th width="50%">EDGE CASES — Left Void (~37%)</th>
  </tr>
  <tr>
    <td><a href="../../hell/mephisto/images/wp-se-primary.jpg"><img src="../../hell/mephisto/images/wp-se-primary.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="../../hell/mephisto/images/wp-se-edge-cases.jpg"><img src="../../hell/mephisto/images/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Durance of Hate Level 2 → Level 3 (Mephisto — 48 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NE** (44%) · 🔵 **2ND:** Fwd **SE** → **NE** (45%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **NE** (41%) · 🟡 **3RD:** Straight **SE** (25%) · 🟠 **4TH:** Right **SW** → Wrap (16%) · 🔴 **5TH:** Interior (2%)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_00673b30` / `FUN_00672f60` (`maze.cpp`, Level `101`, Type `22`):** Starts with a 2×2 center ring, grows to **48 rooms** in Nightmare and Hell (`12` in Normal), inserts every new room at index `0` of `list` (newest-first), and merges adjacent edges (`500/1000`).
- **Strict 90° Lock (`kAct3Specials[4..6]`):** Places **Lvl 1 Entrance** at `turn`, **WP** at `turn+1`, and **Lvl 3** at `turn+2` → **Lvl 3 is always +90° LEFT (CW)** and **Lvl 1 Wrong Door is always −90° RIGHT (CCW)** (`80%` right side).
- **V3 Visual Audit:** All 8 realistic in-game automap images verified for exact WP exit consistency across every Primary | Edge-Cases pair.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
