# Nightmare — Kurast Bazaar → Ruined Temple (Lam Esen's Tome)

Source-code-verified Kurast Bazaar & Ruined Temple guide (`outdoor.cpp:FUN_0067ec30`, Level `80` + Static Preset `94`).

> **Instant Staircase Tell (100% Guaranteed):** In Kurast Bazaar, there are only 2 temple staircases placed via `anywhere(0x276)`: **Ruined Temple (`file 0`) ALWAYS faces SW ↙ (bottom-left)**, while **Disused Fane (`file 1`) ALWAYS faces SE ↘ (bottom-right)**. Never enter a SE-facing staircase!

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">PRIMARY — Kurast Bazaar (SW Stairs Tell)</th>
    <th width="50%">STEP 2 — Ruined Temple (Static Preset 94 Interior)</th>
  </tr>
  <tr>
    <td><a href="../../assets/lam-esens-tome/kurast-bazaar-primary.jpg"><img src="../../assets/lam-esens-tome/kurast-bazaar-primary.jpg" width="100%" alt="PRIMARY — Kurast Bazaar (SW Stairs Tell)"/></a></td>
    <td><a href="../../assets/lam-esens-tome/ruined-temple-interior.jpg"><img src="../../assets/lam-esens-tome/ruined-temple-interior.jpg" width="100%" alt="STEP 2 — Ruined Temple (Static Preset 94 Interior)"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Sweep inner city blocks for **SW-facing ↙** Ruined Temple · 🔴 **SKIP:** SE-facing ↘ Disused Fane & fixed top-corner Sewers</td>
    <td>🟢 **1ST:** Left Wing → 🔵 **2ND:** Center Hall → 🟡 **3RD:** Right Wing (locate Battlemaid Sarina & Tome Stand)</td>
  </tr>
</table>



---

## DRLG Source Verification (`d2decomped`)

- **`outdoor.cpp` (`case kKurastBazaar`):** Places Sewers (`0x275`) at fixed top corners `(3, 3)` and `(right, 3)`, then places `0x276 file 0` (Ruined Temple — SW stairs), `0x276 file 1` (Disused Fane — SE stairs), and WP (`0x277`) via `anywhere()`.
- **Ruined Temple (`Level 94`):** `DrlgType 2` static preset — identical 3-wing geometry across Normal, Nightmare, and Hell.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
