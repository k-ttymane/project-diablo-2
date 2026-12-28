# Diablo II (Hell) — Durance of Hate Level 2 Pathing Guide

Source-code-verified Hell Mephisto pathing reference built from `d2decomped` (`components/drlg/maze.cpp` / `game.exe 1.14d`, Level `101`, LevelType `22`).

Every Hell Durance of Hate Level 2 seed is split into two fast stages per Waypoint (WP) exit direction:
1. **Primary Routes (Direct Exit from WP):** Check **1ST Green** and **2ND Blue** first to catch shared-branch spawns right next to the WP in seconds.
2. **Edge-Case Fallbacks:** If the immediate branch is dry, pivot to **3RD Yellow → 4TH Orange → 5TH Red**.

---

## 2-Second Hell Triage Table

| WP Exits | 1ST Green (Immediate Left) | 2ND Blue (Straight → Left Cut) | 3RD Yellow (Left Jog → Straight) | 4TH Orange (Full Wrap) | 5TH Red (Last Resort) | Enter Lvl 3 Walking | Purple Door Wall |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SW** | Left (**SE**) perimeter | 1–2 rooms **SW** → cut **SE** | Jog **SE** → **SW** edge | Wrap clockwise to **NW** edge | Center pocket | **SE** (from NW) | **NE wall** |
| **NW** | Left (**SW**) perimeter | 1–2 rooms **NW** → cut **SW** | Jog **SW** → **NW** edge | Wrap clockwise to **NE** edge | Center pocket | **SW** (from NE) | **NW wall** |
| **NE** | Left (**NW**) perimeter | 1–2 rooms **NE** → cut **NW** | Jog **NW** → **NE** edge | Wrap clockwise to **SE** edge | Center pocket | **NW** (from SE) | **NW wall** |
| **SE** | Left (**NE**) perimeter | 1–2 rooms **SE** → cut **NE** | Jog **NE** → **SE** edge | Wrap clockwise to **SW** edge | Center pocket | **NE** (from SW) | **NE wall** |

> **Automap Shortcut:** If your WP exits **upward** (`NE` or `NW`), scan exclusively for a purple doorway on a **top-left (`NW`)** wall. If your WP exits **downward** (`SW` or `SE`), scan exclusively for a purple doorway on a **top-right (`NE`)** wall.

---

## Part 1: Direct Exit from WP — Primary Routes (Start Here)

| WP Exits SW (Bottom-Left) | WP Exits NW (Top-Left) |
| :---: | :---: |
| ![Hell Durance 2 — WP Exits SW Primary Routes](images/wp-sw-primary.jpg) | ![Hell Durance 2 — WP Exits NW Primary Routes](images/wp-nw-primary.jpg) |
| **1ST Green:** Immediate **SE** · **2ND Blue:** **SW → SE** · **Door:** `NE wall` | **1ST Green:** Immediate **SW** · **2ND Blue:** **NW → SW** · **Door:** `NW wall` |

| WP Exits NE (Top-Right) | WP Exits SE (Bottom-Right) |
| :---: | :---: |
| ![Hell Durance 2 — WP Exits NE Primary Routes](images/wp-ne-primary.jpg) | ![Hell Durance 2 — WP Exits SE Primary Routes](images/wp-se-primary.jpg) |
| **1ST Green:** Immediate **NW** · **2ND Blue:** **NE → NW** · **Door:** `NW wall` | **1ST Green:** Immediate **NE** · **2ND Blue:** **SE → NE** · **Door:** `NE wall` |

---

## Part 2: Edge-Case Fallbacks (Fast Triage)

Use these only when the WP's immediate left/nearby branch comes up empty.

| WP Exits SW — Edge Cases | WP Exits NW — Edge Cases |
| :---: | :---: |
| ![Hell Durance 2 — WP Exits SW Edge Cases](images/wp-sw-edge-cases.jpg) | ![Hell Durance 2 — WP Exits NW Edge Cases](images/wp-nw-edge-cases.jpg) |
| **3RD Yellow:** Jog **SE → SW** · **4TH Orange:** Wrap **NW** · **5TH Red:** Center | **3RD Yellow:** Jog **SW → NW** · **4TH Orange:** Wrap **NE** · **5TH Red:** Center |

| WP Exits NE — Edge Cases | WP Exits SE — Edge Cases |
| :---: | :---: |
| ![Hell Durance 2 — WP Exits NE Edge Cases](images/wp-ne-edge-cases.jpg) | ![Hell Durance 2 — WP Exits SE Edge Cases](images/wp-se-edge-cases.jpg) |
| **3RD Yellow:** Jog **NW → NE** · **4TH Orange:** Wrap **SE** · **5TH Red:** Center | **3RD Yellow:** Jog **NE → SE** · **4TH Orange:** Wrap **SW** · **5TH Red:** Center |

---

## Why These Patterns Happen (DRLG Source Breakdown)

In `generate_maze` (`components/drlg/maze.cpp`, matching `FUN_00673b30` in `game.exe 1.14d`), Hell Durance of Hate Level 2 (Level `101`, LevelType `22`) builds its 48-room layout in three deterministic steps:

1. **2×2 Center Ring + Newest-First Growth (`FUN_00670f60(2)` → `FUN_00671210`):**
   The generator starts with a centered 2×2 ring, then repeatedly selects a random existing room, sprouts a neighbor on a rolled side, links both rooms, and runs `merge` (`FUN_00670c70`) against adjacent non-special rooms (`other.seed % 1000 < Merge`). Every newly placed room is inserted at the **front** of the room list (`list.insert(list.begin(), index)` / `FUN_0066b970`).
2. **Strict 90° Tile Orientation Lock (`FUN_00672f60`):**
   The special-room pass rolls one starting turn `k = next & 3`, then places:
   - Entrance from Level 1 (`0x6f0238`) at `k`
   - Waypoint (`0x6f0278`) at `(k + 1) & 3`
   - Exit to Level 3 (`0x6f02b8`) at `(k + 2) & 3`
   
   This guarantees the Level 3 exit tile's doorway orientation is always rotated **90° clockwise (character's left)** relative to the Waypoint room's exit—never breaking on any difficulty or seed.
3. **Why "Right There" Spawns vs. Edge Cases Happen (`FUN_006724e0` / `FUN_00670eb0`):**
   Older rooms in the maze accumulate extra merged edges over dozens of Hell growth steps, turning them into 2-, 3-, or 4-way junctions. The **newest rooms at index `0` of `list`** are overwhelmingly the surviving 1-link dead-end leaves. Because both the Waypoint and Level 3 scan `list` from index `0` for the first matching 1-link dead-end (or attach a new room to the first open edge from index `0`), a fresh final growth cluster often grabs **both** rooms right next to each other (**Primary 1ST Green / 2ND Blue**). Only when that newest branch lacks a leaf facing Level 3's 90°-rotated direction does the scan walk backward into older branches (**Edge Cases 3RD Yellow / 4TH Orange / 5TH Red**).

---

## Repository Structure

```text
.
├── README.md
└── images/
    ├── wp-sw-primary.jpg
    ├── wp-nw-primary.jpg
    ├── wp-ne-primary.jpg
    ├── wp-se-primary.jpg
    ├── wp-sw-edge-cases.jpg
    ├── wp-nw-edge-cases.jpg
    ├── wp-ne-edge-cases.jpg
    └── wp-se-edge-cases.jpg
```
