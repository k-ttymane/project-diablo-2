# Nightmare — Cold Plains → Burial Grounds (Blood Raven)

Source-code-verified Act 1 outdoor pathing (`drlg.cpp:act1_layout`, `outdoor.cpp:waypoint()`, `FUN_00681420`).

> **2-Second Rule:** The Cold Plains WP is **always clamped directly beside the Blood Moor exit** (`g2c & 0x400`). Follow the dirt road straight to the **center Road Hub** and take the fork leading toward a **map corner** (Burial Grounds); Stony Field sits on a different edge (never the same side as Burial Grounds).

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">PRIMARY — Road Hub → Corner Exit</th>
    <th width="50%">EDGE CASES — Curved Road / Stony Field Decoy</th>
  </tr>
  <tr>
    <td><a href="../../assets/blood-raven/cold-plains-primary.jpg"><img src="../../assets/blood-raven/cold-plains-primary.jpg" width="100%" alt="PRIMARY — Road Hub → Corner Exit"/></a></td>
    <td><a href="../../assets/blood-raven/cold-plains-edge-cases.jpg"><img src="../../assets/blood-raven/cold-plains-edge-cases.jpg" width="100%" alt="EDGE CASES — Curved Road / Stony Field Decoy"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Follow Road from WP to Hub → Corner branch to Burial Grounds · 🔵 **2ND:** Early side cut</td>
    <td>🟡 **3RD:** If the main road dead-ends at Stony Field, sweep the adjacent edge · 🟠 **4TH:** Back-corner wrap</td>
  </tr>
</table>



---

## DRLG Source Verification (`d2decomped`)

- **`outdoor.cpp:waypoint()`:** Explicitly scans Cold Plains cells for the Blood Moor contact bit + `0x400` exit flag and clamps the WP to `(1..w-2, 1..h-2)` right beside it.
- **`drlg.cpp:FUN_00676dd0`:** Act 1 chain validation explicitly forbids Burial Grounds (`17`) from sharing the same edge of Cold Plains (`3`) as Stony Field (`4`).
- **`FUN_00681420` (Roads):** IDA* road builder links Blood Moor, Stony Field, and Burial Grounds through a single center hub.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
