# Nightmare — River of Flame (WP → Hellforge — 6 Rooms)

Source-code-verified guide (`maze.cpp`, `FUN_00673320`, Level `107`, LevelType `28`, **6 rooms** across all difficulties).

> **2-Second Rule:** From the River of Flame WP (near the topmost NE Chaos Bridge), head **SW down the 6-room lava spine**. The Forge rolls a single bit (`seed & 1`) between **SE Flank (`853`: 47%)** and **NW Flank (`854`: 46%)** — check both flanks as you move SW. Stairs back to City of the Damned (`852`) are always the lowest SW room.

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">PRIMARY — 50% SE Flank / 50% NW Flank</th>
    <th width="50%">EDGE CASES — NW Flank & Spine Loops</th>
  </tr>
  <tr>
    <td><a href="../../assets/hellforge/rof-primary.jpg"><img src="../../assets/hellforge/rof-primary.jpg" width="100%" alt="PRIMARY — 50% SE Flank / 50% NW Flank"/></a></td>
    <td><a href="../../assets/hellforge/rof-edge-cases.jpg"><img src="../../assets/hellforge/rof-edge-cases.jpg" width="100%" alt="EDGE CASES — NW Flank & Spine Loops"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** SE Flank (`853` — 47%) · 🔵 **2ND:** NW Flank (`854` — 46%) · 🟡 **3RD:** Center Spine (7%)</td>
    <td>Check opposite flank immediately if the first side dead-ends; Chaos Bridge is always topmost NE.</td>
  </tr>
</table>

| Forge Variant (`FUN_00673320`) | Tile Def | Opens Toward | Empirical Hit Rate |
| :--- | :---: | :--- | :---: |
| **SE Flank (`ForgeW`)** | `853` | NW (protrudes SE) | **46.8%** |
| **NW Flank (`ForgeE`)** | `854` | SE (protrudes NW) | **46.4%** |
| **Center Spine Flush** | `853`/`854` | Inline on 6-room spine | **6.8%** |

---

## DRLG Source Verification (`d2decomped`)

- **`FUN_00673320` (`maze.cpp`):** Grows 6 rooms (`24×24`, no ring), attaches City Stairs (`852`) below the lowest room (`largest y`, SW), attaches Chaos Bridge (`855` + 2×`856`) above the topmost room (`smallest y`, NE), then flips `seed.next() & 1` between `{838 → 854, side 0}` (NW flank) and `{837 → 853, side 2}` (SE flank).

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
