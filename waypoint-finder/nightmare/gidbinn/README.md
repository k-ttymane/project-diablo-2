# Nightmare — Flayer Jungle (The Gidbinn — 2×6 River Grid)

Source-code-verified Act 3 jungle analysis (`drlg.cpp:act3_layout`, `outdoor.cpp:lay_jungle()`, Level `78`, `64×192`).

> **2-Second Rule:** Follow the **Flayer Jungle river spine** and check every **2-pole tree-line gap** opening into off-river clearings. `lay_jungle()` permutes 3 branch clearings (`kFiles[6]`): **Flayer Village (Gidbinn + Flayer Dungeon)**, **WP + Swampy Pit**, and **Empty Ruins**. Gidbinn never spawns on the river or the top Lower Kurast row (`0x23e`).

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">PRIMARY — River Spine → 3 Branch Clearings</th>
    <th width="50%">EDGE CASES — Great Marsh Detour & Bridge Crossings</th>
  </tr>
  <tr>
    <td><a href="../../assets/gidbinn/flayer-primary.jpg"><img src="../../assets/gidbinn/flayer-primary.jpg" width="100%" alt="PRIMARY — River Spine → 3 Branch Clearings"/></a></td>
    <td><a href="../../assets/gidbinn/flayer-edge-cases.jpg"><img src="../../assets/gidbinn/flayer-edge-cases.jpg" width="100%" alt="EDGE CASES — Great Marsh Detour & Bridge Crossings"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Branch Gap #1 · 🔵 **2ND:** Branch Gap #2 (opposite bank) · 🟡 **3RD:** Upper Branch Gap #3</td>
    <td>🔵 **2ND:** Cross river bridges to check SE-bank clearings · 🔴 **AVOID:** Great Marsh side-cell never contains Gidbinn</td>
  </tr>
</table>



---

## DRLG Source Verification (`d2decomped`)

- **`drlg.cpp:act3_layout`:** Builds 3 `64×192` (`2×6` cell) jungle strips sorted by `y` (`76` Spider Forest, `77` Great Marsh, `78` Flayer Jungle). Each strip climbs a river spine with 2–3 off-river branch clearings (`def > 0x23e`).
- **`outdoor.cpp:lay_jungle()`:** Assigns the 3 special clearings via `kFiles[seed(6)]` (`0, 1, 2` permutations) and locks Flayer Jungle row `0` to `0x23e` (Lower Kurast entrance).

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
