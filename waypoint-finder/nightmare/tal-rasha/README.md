# Nightmare — Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms)

Source-code-verified 2-step guide: static Canyon tomb order (`kCanyonRows`) + Boss Tomb Orifice lock (`FUN_00672be0`, **36 rooms**).

> **2-Step Rule:** (1) In Canyon of the Magi, read your Quest Log symbol and run straight to its **100% static slot** (`Circle, Crescent, Square, Star, Chevron, Triangle, Cross` from left to right). (2) Inside the True Tomb, hug **CHARACTER'S LEFT (+90° CW)** — **81%** of Orifice rooms sit on the Left!

---


## Step 1: Canyon of the Magi — Static 7-Tomb Order (`kCanyonRows`)

<table>
  <tr><th align="center">100% Static Tomb Arc — Circle → Crescent → Square → Star → Chevron → Triangle → Cross</th></tr>
  <tr><td align="center"><a href="../../assets/tal-rasha/canyon-static-order.jpg"><img src="../../assets/tal-rasha/canyon-static-order.jpg" width="85%" alt="Canyon of the Magi Static 7-Tomb Order"/></a></td></tr>
</table>

---

## Step 2: Inside the True Boss Tomb (36 Rooms) — Quick-Jump Orientation Strip

<table>
  <tr>
    <th align="center" width="25%"><a href="#wp-exits-sw">Tomb Entry Exits SW ↙</a><br/><sub>Orifice: <code>\ NE Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-nw">Tomb Entry Exits NW ↖</a><br/><sub>Orifice: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-ne">Tomb Entry Exits NE ↗</a><br/><sub>Orifice: <code>/ NW Wall</code></sub></th>
    <th align="center" width="25%"><a href="#wp-exits-se">Tomb Entry Exits SE ↘</a><br/><sub>Orifice: <code>\ NE Wall</code></sub></th>
  </tr>
  <tr>
    <td align="center"><a href="#wp-exits-sw"><img src="../../assets/tal-rasha/wp-sw-primary.jpg" width="100%" alt="Tomb Entry Exits SW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-nw"><img src="../../assets/tal-rasha/wp-nw-primary.jpg" width="100%" alt="Tomb Entry Exits NW Primary"/></a></td>
    <td align="center"><a href="#wp-exits-ne"><img src="../../assets/tal-rasha/wp-ne-primary.jpg" width="100%" alt="Tomb Entry Exits NE Primary"/></a></td>
    <td align="center"><a href="#wp-exits-se"><img src="../../assets/tal-rasha/wp-se-primary.jpg" width="100%" alt="Tomb Entry Exits SE Primary"/></a></td>
  </tr>
</table>

---

## Master Triage Table (3,000-Seed `maze.cpp` Empirical Breakdown)

| Start Exit | Primary (Left Open: ~97%) | Edge Cases (Left Void: ~3%) | Orifice Door | Dead Ends |
| :--- | :--- | :--- | :--- | :--- |
| **Tomb Entry Exits SW** ↙ | 🟢 **1ST:** Left **SE** (65%) · 🔵 **2ND:** Fwd **SW** → **SE** (16%) | 🔵 **2ND:** Fwd **SW** → **SE** (11%) · 🟡 **3RD:** Straight **SW** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%) | **`\ NE Wall`** | `None` |
| **Tomb Entry Exits NW** ↖ | 🟢 **1ST:** Left **SW** (65%) · 🔵 **2ND:** Fwd **NW** → **SW** (16%) | 🔵 **2ND:** Fwd **NW** → **SW** (11%) · 🟡 **3RD:** Straight **NW** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%) | **`/ NW Wall`** | `None` |
| **Tomb Entry Exits NE** ↗ | 🟢 **1ST:** Left **NW** (65%) · 🔵 **2ND:** Fwd **NE** → **NW** (16%) | 🔵 **2ND:** Fwd **NE** → **NW** (11%) · 🟡 **3RD:** Straight **NE** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%) | **`/ NW Wall`** | `None` |
| **Tomb Entry Exits SE** ↘ | 🟢 **1ST:** Left **NE** (65%) · 🔵 **2ND:** Fwd **SE** → **NE** (16%) | 🔵 **2ND:** Fwd **SE** → **NE** (11%) · 🟡 **3RD:** Straight **SE** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%) | **`\ NE Wall`** | `None` |

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

*Click any map to open full resolution in a new tab.*

### <a id="wp-exits-sw"></a>1. Tomb Entry Exits SW ↙ — Orifice: `\ NE Wall` | Dead Ends: `None`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~97%)</th>
    <th width="50%">EDGE CASES — Left Void (~3%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/tal-rasha/wp-sw-primary.jpg"><img src="../../assets/tal-rasha/wp-sw-primary.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits SW Primary"/></a></td>
    <td><a href="../../assets/tal-rasha/wp-sw-edge-cases.jpg"><img src="../../assets/tal-rasha/wp-sw-edge-cases.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits SW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SE** (65%) · 🔵 **2ND:** Fwd **SW** → **SE** (16%)</td>
    <td>🔵 **2ND:** Fwd **SW** → **SE** (11%) · 🟡 **3RD:** Straight **SW** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%)</td>
  </tr>
</table>
### <a id="wp-exits-nw"></a>2. Tomb Entry Exits NW ↖ — Orifice: `/ NW Wall` | Dead Ends: `None`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~97%)</th>
    <th width="50%">EDGE CASES — Left Void (~3%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/tal-rasha/wp-nw-primary.jpg"><img src="../../assets/tal-rasha/wp-nw-primary.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits NW Primary"/></a></td>
    <td><a href="../../assets/tal-rasha/wp-nw-edge-cases.jpg"><img src="../../assets/tal-rasha/wp-nw-edge-cases.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits NW Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **SW** (65%) · 🔵 **2ND:** Fwd **NW** → **SW** (16%)</td>
    <td>🔵 **2ND:** Fwd **NW** → **SW** (11%) · 🟡 **3RD:** Straight **NW** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%)</td>
  </tr>
</table>
### <a id="wp-exits-ne"></a>3. Tomb Entry Exits NE ↗ — Orifice: `/ NW Wall` | Dead Ends: `None`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~97%)</th>
    <th width="50%">EDGE CASES — Left Void (~3%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/tal-rasha/wp-ne-primary.jpg"><img src="../../assets/tal-rasha/wp-ne-primary.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits NE Primary"/></a></td>
    <td><a href="../../assets/tal-rasha/wp-ne-edge-cases.jpg"><img src="../../assets/tal-rasha/wp-ne-edge-cases.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits NE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NW** (65%) · 🔵 **2ND:** Fwd **NE** → **NW** (16%)</td>
    <td>🔵 **2ND:** Fwd **NE** → **NW** (11%) · 🟡 **3RD:** Straight **NE** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%)</td>
  </tr>
</table>
### <a id="wp-exits-se"></a>4. Tomb Entry Exits SE ↘ — Orifice: `\ NE Wall` | Dead Ends: `None`
<table>
  <tr>
    <th width="50%">PRIMARY — Left Open (~97%)</th>
    <th width="50%">EDGE CASES — Left Void (~3%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/tal-rasha/wp-se-primary.jpg"><img src="../../assets/tal-rasha/wp-se-primary.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits SE Primary"/></a></td>
    <td><a href="../../assets/tal-rasha/wp-se-edge-cases.jpg"><img src="../../assets/tal-rasha/wp-se-edge-cases.jpg" width="100%" alt="Nightmare Canyon of the Magi → Tal Rasha's Boss Tomb (Orifice — 36 Rooms) Tomb Entry Exits SE Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Left **NE** (65%) · 🔵 **2ND:** Fwd **SE** → **NE** (16%)</td>
    <td>🔵 **2ND:** Fwd **SE** → **NE** (11%) · 🟡 **3RD:** Straight **SE** (7%) · 🟠 **4TH:** Wrap (9%) · 🔴 **5TH:** Interior (3%)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)

- **Step 1 — Static Canyon Arc (`outdoor.hpp:kCanyonRows`):** From the Canyon WP at `(4, 4)`, the 7 tombs NEVER move. Going Left-to-Right (`SW → NW → NE → E`), the order is ALWAYS: **Circle → Crescent → Square → Star → Chevron → Triangle → Cross**.
- **Step 2 — True Boss Tomb (`maze.cpp`, LevelType `17`, `FUN_006718c0` + `FUN_00672be0`):** Boss Tomb scales `×3` rooms (`36 rooms`). `FUN_00672be0` derives `turn` **deterministically from the 3-arm entrance room** (`0x1bc..0x1bf`, zero RNG roll) and places the Orifice (`kAct2Specials[11]`) strictly **+90° LEFT (Clockwise)** (`81.4%` Left overall; `97%` of tombs have Left open).

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
