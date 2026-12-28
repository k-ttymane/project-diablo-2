# Normal — Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms)

Source-code-verified Normal difficulty guide (`maze.cpp`, Level `101`, **12 rooms**).

> **2-Second Rule (Normal 12-Room Map):** Step out of the WP and check **1 tile Left**. **Left Open (~56%):** Green → Blue hits **97%** of spawns within 2–3 rooms! **Left Void (~44%):** Push Blue (34%) → Yellow Straight (32%) → Orange Wrap (12%).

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
    <td align="center"><a href="#wp-exits-sw"><img src="images/wp-sw-primary.jpg" width="100%" alt="WP Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="images/wp-nw-primary.jpg" width="100%" alt="WP Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="images/wp-ne-primary.jpg" width="100%" alt="WP Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="images/wp-se-primary.jpg" width="100%" alt="WP Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Left Open: ~56%) | Edge Cases (Left Void: ~44%) | Lvl 3 Door | Wrong Door (Lvl 1) |
| :--- | :--- | :--- | :--- | :--- |
| **WP Exits SW** ↙ | 🟢 **1ST:** Left **SE** (73%) · 🔵 **2ND:** Fwd **SW** → **SE** (24%) | 🔵 **2ND:** Fwd **SW** → **SE** (34%) · 🟡 **3RD:** Straight **SW** (32%) · 🟠 **4TH:** Right **NW** → Wrap (12%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `/ NW Wall` |
| **WP Exits NW** ↖ | 🟢 **1ST:** Left **SW** (73%) · 🔵 **2ND:** Fwd **NW** → **SW** (24%) | 🔵 **2ND:** Fwd **NW** → **SW** (34%) · 🟡 **3RD:** Straight **NW** (32%) · 🟠 **4TH:** Right **NE** → Wrap (12%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits NE** ↗ | 🟢 **1ST:** Left **NW** (73%) · 🔵 **2ND:** Fwd **NE** → **NW** (24%) | 🔵 **2ND:** Fwd **NE** → **NW** (34%) · 🟡 **3RD:** Straight **NE** (32%) · 🟠 **4TH:** Right **SE** → Wrap (12%) · 🔴 **5TH:** Interior (<1%) | **`/ NW Wall`** | `\ NE Wall` |
| **WP Exits SE** ↘ | 🟢 **1ST:** Left **NE** (73%) · 🔵 **2ND:** Fwd **SE** → **NE** (24%) | 🔵 **2ND:** Fwd **SE** → **NE** (34%) · 🟡 **3RD:** Straight **SE** (32%) · 🟠 **4TH:** Right **SW** → Wrap (12%) · 🔴 **5TH:** Interior (<1%) | **`\ NE Wall`** | `/ NW Wall` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. WP Exits SW ↙ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~56%)</th>
    <th width="50%">EDGE CASES — Left Void (~44%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-sw-primary.jpg"><img src="images/wp-sw-primary.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits SW Primary"/></a></td>
    <td><a href="images/wp-sw-edge-cases.jpg"><img src="images/wp-sw-edge-cases.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SE** (73%) · 🔵 **2ND:** Fwd **SW** → **SE** (24%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **SE** (34%) · 🟡 **3RD:** Straight **SW** (32%) · 🟠 **4TH:** Right **NW** → Wrap (12%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. WP Exits NW ↖ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~56%)</th>
    <th width="50%">EDGE CASES — Left Void (~44%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-nw-primary.jpg"><img src="images/wp-nw-primary.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits NW Primary"/></a></td>
    <td><a href="images/wp-nw-edge-cases.jpg"><img src="images/wp-nw-edge-cases.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SW** (73%) · 🔵 **2ND:** Fwd **NW** → **SW** (24%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **SW** (34%) · 🟡 **3RD:** Straight **NW** (32%) · 🟠 **4TH:** Right **NE** → Wrap (12%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. WP Exits NE ↗ — Lvl 3: `/ NW Wall` | Wrong Door (Lvl 1): `\ NE Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~56%)</th>
    <th width="50%">EDGE CASES — Left Void (~44%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-ne-primary.jpg"><img src="images/wp-ne-primary.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits NE Primary"/></a></td>
    <td><a href="images/wp-ne-edge-cases.jpg"><img src="images/wp-ne-edge-cases.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NW** (73%) · 🔵 **2ND:** Fwd **NE** → **NW** (24%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **NW** (34%) · 🟡 **3RD:** Straight **NE** (32%) · 🟠 **4TH:** Right **SE** → Wrap (12%) · 🔴 **5TH:** Interior (<1%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. WP Exits SE ↘ — Lvl 3: `\ NE Wall` | Wrong Door (Lvl 1): `/ NW Wall`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~56%)</th>
    <th width="50%">EDGE CASES — Left Void (~44%)</th>
  </tr>
  <tr>
    <td><a href="images/wp-se-primary.jpg"><img src="images/wp-se-primary.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits SE Primary"/></a></td>
    <td><a href="images/wp-se-edge-cases.jpg"><img src="images/wp-se-edge-cases.jpg" width="100%" alt="Normal Durance of Hate Level 2 → Level 3 (Mephisto — 12 Rooms) WP Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NE** (73%) · 🔵 **2ND:** Fwd **SE** → **NE** (24%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **NE** (34%) · 🟡 **3RD:** Straight **SE** (32%) · 🟠 **4TH:** Right **SW** → Wrap (12%) · 🔴 **5TH:** Interior (<1%)</td>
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

- **`FUN_00673b30` / `FUN_00672f60` (`maze.cpp`, Level `101`, Normal):** Normal Durance 2 is only **12 rooms** (1/4 the size of Nightmare/Hell). When Left is open, **97.1%** of seeds put Level 3 immediately on the Left (**73% Green + 24% Blue**).
- **Strict 90° Lock (`kAct3Specials[4..6]`):** Identical rotation lock to Nightmare/Hell — Lvl 3 is **+90° LEFT (CW)**, Lvl 1 Wrong Door is **−90° RIGHT (CCW)**.

---
[← Back to Normal Hub](../README.md) · [Master Index](../../README.md)
