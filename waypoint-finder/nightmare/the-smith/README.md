# Nightmare — Outer Cloister → Barracks (The Smith)

Source-code-verified Barracks pathing from `d2decomped` (`components/drlg/maze.cpp`, `FUN_00673120`, `docs/research/re/drlg-barracks.md`, Level `28`, LevelType `7`, **10 rooms** across all difficulties).

> **2-Second Rule:** Outer Cloister only ever connects to Barracks in **3 orientations** (`court_file = 0 West/NW`, `1 North/NE`, `2 East/SE`). Inside Barracks, `seed.next() & 1` flips a 50/50 coin assigning **The Smith's Forge** and **Jail Level 1** to **Straight (`turn`)** and **Left (`turn+1`)** — Smith **never** rolls Right or Back. If you find Jail first, pivot immediately to the other Straight/Left slot.

---

## Quick-Jump Orientation Strip (3 Possible Outer Cloister Exits)

<table>
  <tr>
    <th align="center" width="33%"><a href="#court-nw">West Court (Exits NW ↖)</a></th>
    <th align="center" width="33%"><a href="#court-ne">North Court (Exits NE ↗)</a></th>
    <th align="center" width="33%"><a href="#court-se">East Court (Exits SE ↘)</a></th>
  </tr>
  <tr>
    <td align="center"><a href="#court-nw"><img src="../../assets/the-smith/court-nw-primary.jpg" width="100%" alt="West Court"/></a></td>
    <td align="center"><a href="#court-ne"><img src="../../assets/the-smith/court-ne-primary.jpg" width="100%" alt="North Court"/></a></td>
    <td align="center"><a href="#court-se"><img src="../../assets/the-smith/court-se-primary.jpg" width="100%" alt="East Court"/></a></td>
  </tr>
</table>

---

## Side-by-Side Tactical Pairings (Primary | Edge Cases)

### <a id="court-nw"></a>1. West Court (Exits NW ↖)
<table>
  <tr>
    <th width="50%">PRIMARY — Straight / Left Split (75%)</th>
    <th width="50%">EDGE CASES — Jail Took Left (25%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/the-smith/court-nw-primary.jpg"><img src="../../assets/the-smith/court-nw-primary.jpg" width="100%" alt="West Court (Exits NW ↖) Primary"/></a></td>
    <td><a href="../../assets/the-smith/court-nw-edge-cases.jpg"><img src="../../assets/the-smith/court-nw-edge-cases.jpg" width="100%" alt="West Court (Exits NW ↖) Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight NW / Fwd-Left SW (51%) · 🔵 **2ND:** Left SW Wing (24%)</td>
    <td>🟡 **3RD:** Fwd-Right NE Detour (25%) · 🟠 **4TH:** Back Wrap (<1%)</td>
  </tr>
</table>
### <a id="court-ne"></a>2. North Court (Exits NE ↗)
<table>
  <tr>
    <th width="50%">PRIMARY — Straight / Left Split (75%)</th>
    <th width="50%">EDGE CASES — Jail Took Left (25%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/the-smith/court-ne-primary.jpg"><img src="../../assets/the-smith/court-ne-primary.jpg" width="100%" alt="North Court (Exits NE ↗) Primary"/></a></td>
    <td><a href="../../assets/the-smith/court-ne-edge-cases.jpg"><img src="../../assets/the-smith/court-ne-edge-cases.jpg" width="100%" alt="North Court (Exits NE ↗) Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight NE / Fwd-Left NW (51%) · 🔵 **2ND:** Left NW Wing (24%)</td>
    <td>🟡 **3RD:** Fwd-Right SE Detour (25%) · 🟠 **4TH:** Back Wrap (<1%)</td>
  </tr>
</table>
### <a id="court-se"></a>3. East Court (Exits SE ↘)
<table>
  <tr>
    <th width="50%">PRIMARY — Straight / Left Split (75%)</th>
    <th width="50%">EDGE CASES — Jail Took Left (25%)</th>
  </tr>
  <tr>
    <td><a href="../../assets/the-smith/court-se-primary.jpg"><img src="../../assets/the-smith/court-se-primary.jpg" width="100%" alt="East Court (Exits SE ↘) Primary"/></a></td>
    <td><a href="../../assets/the-smith/court-se-edge-cases.jpg"><img src="../../assets/the-smith/court-se-edge-cases.jpg" width="100%" alt="East Court (Exits SE ↘) Edge Cases"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Straight SE / Fwd-Left NE (51%) · 🔵 **2ND:** Left NE Wing (24%)</td>
    <td>🟡 **3RD:** Fwd-Right SW Detour (25%) · 🟠 **4TH:** Back Wrap (<1%)</td>
  </tr>
</table>

---

## DRLG Source Verification (`d2decomped`)
- **`FUN_00673120` (`drlg-barracks.md`):** Reads Outer Cloister (`Level 27`) `court_file` (`0`, `1`, or `2`), attaches `Court Connect` (`0xa7`) to the extreme edge room (`largest x` / `largest y` / `smallest x`), initializes `turn = court_file`, then flips `seed.next() & 1` to place Jail (`kSpecials[17]`) and Smith's Forge (`kSpecials[18]`) in either `(turn, turn+1)` or `(turn+1, turn)` order.
- **3,000-Seed Result:** `50.9%` Fwd / Fwd-Left, `24.0%` Left Wing, `25.1%` Fwd-Right detour (when Jail claims the near Left branch), `0.1%` interior.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
