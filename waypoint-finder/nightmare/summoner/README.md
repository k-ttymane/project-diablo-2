# Nightmare — Arcane Sanctuary (The Summoner — 4 Fixed Arms)

Source-code-verified Arcane Sanctuary analysis (`maze.cpp`, `FUN_006719f0`, `FUN_00672e50`, Level `74`, **61 rooms**, no growth).

> **Hard Code Truth:** Arcane Sanctuary has **ZERO visual tells** in the game code (`turn = seed.next() & 3` gives an exact **25% × 4** roll). Optimize strictly by clearing the fastest-to-walk arms first: **🟢 1ST Flat → 🔵 2ND Escher → 🟡 3RD Stairs → 🟠 4TH Portals**. On a dead end, TP to town → WP back to center.

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">PRIMARY — Optimal Speedrun Arm Order (25% × 4)</th>
    <th width="50%">EDGE CASES — Portals Arm & Side-Loop Shortcuts</th>
  </tr>
  <tr>
    <td><a href="../../assets/summoner/arcane-primary-order.jpg"><img src="../../assets/summoner/arcane-primary-order.jpg" width="100%" alt="PRIMARY — Optimal Speedrun Arm Order (25% × 4)"/></a></td>
    <td><a href="../../assets/summoner/arcane-edge-cases.jpg"><img src="../../assets/summoner/arcane-edge-cases.jpg" width="100%" alt="EDGE CASES — Portals Arm & Side-Loop Shortcuts"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Flat Arm (25%) · 🔵 **2ND:** Escher Arm (25%) · 🟡 **3RD:** Stairs Arm (25%) · 🟠 **4TH:** Portals Arm (25%)</td>
    <td>Enter the inner portal pads to skip dead-end chest loops; read the 6 floating Tomb symbols on Summoner's platform (the missing 7th is True Tal Rasha's Tomb!).</td>
  </tr>
</table>

| Priority | Arm Style | Code Odds | Why This Order |
| :---: | :--- | :---: | :--- |
| 🟢 **1ST** | **Flat / Straight** | **25%** | Zero elevation/portal interruptions; fastest walk & teleport |
| 🔵 **2ND** | **Escher / Loops** | **25%** | Clean sightlines, quick corner cuts |
| 🟡 **3RD** | **Stairs** | **25%** | Narrow staircases slow non-teleport builds |
| 🟠 **4TH** | **Portals** | **25%** | Mandatory portal hops & fake side dead-ends |

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_006719f0` (`maze.cpp`):** Builds 4 identical 15-room arms (`0..3`), assigns visual style `(arm + rotation) & 3` where `rotation = seed & 3`, and keeps center WP room as `file = 4`.
- **`FUN_00672e50` (`kArcaneSpecials`):** Independent roll `turn = seed.next() & 3` converts one of the 4 arm tips (`517/511/513/510`) into the Summoner (`528/526/527/525`).

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
