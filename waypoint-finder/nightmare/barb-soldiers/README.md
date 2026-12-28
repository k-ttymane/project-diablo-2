# Nightmare — Frigid Highlands (Rescue on Mount Arreat — 3 Barbarian Pens)

Source-code-verified Frigid Highlands guide (`drlg.cpp:act5_layout`, `outdoor.cpp:lay_barricade()` & `highlands_doors()`, Level `111`).

> **2-Second Rule:** Frigid Highlands rolls 1 bit for strip orientation — either **Tall NE (`64×160`)** or **Wide NW (`160×64`)**. From the WP (near Bloody Foothills), push straight along the strip axis through the 3–4 transverse siege walls, checking **both flanks of every wall** (`highlands_doors()` places 3 pens across the barricade pieces `915..922`, and 2 pens can share the same wall).

---

## Side-by-Side Tactical Maps

*Click any map to open full resolution in a new tab.*

<table>
  <tr>
    <th width="50%">LAYOUT A — Tall Strip (64×160 · Push NE ↗)</th>
    <th width="50%">LAYOUT B — Wide Strip (160×64 · Push NW ↖)</th>
  </tr>
  <tr>
    <td><a href="../../assets/barb-soldiers/frigid-tall-ne.jpg"><img src="../../assets/barb-soldiers/frigid-tall-ne.jpg" width="100%" alt="LAYOUT A — Tall Strip (64×160 · Push NE ↗)"/></a></td>
    <td><a href="../../assets/barb-soldiers/frigid-wide-nw.jpg"><img src="../../assets/barb-soldiers/frigid-wide-nw.jpg" width="100%" alt="LAYOUT B — Wide Strip (160×64 · Push NW ↖)"/></a></td>
  </tr>
  <tr>
    <td>🟢 **1ST:** Push NE through transverse siege gates · 🔵 **2ND:** Check both ends of each wall before advancing</td>
    <td>🟢 **1ST:** Push NW through transverse siege gates · 🔵 **2ND:** Check both ends of each wall before advancing</td>
  </tr>
</table>



---

## DRLG Source Verification (`d2decomped`)

- **`drlg.cpp:act5_layout` (`FUN_0067d830`):** Rolls 1 bit (`& 1`) for `64×160` (Tall NE) vs `160×64` (Wide NW).
- **`outdoor.cpp:highlands_doors()` (`FUN_0067e240`):** Runs up to 90 random even-cell tries (followed by a deterministic sweep) to convert exactly **3 barricade pieces** (`def 915..922 → def + 16`) into the 3 Barbarian prisoner pens.

---
[← Back to Nightmare Hub](../README.md) · [Master Index](../../README.md)
