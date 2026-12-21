# Card 18: 2D/3D Assembling, Grouping & Gear / Projection Rules

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M4 — Spatial Aptitude: 2D/3D Transforms, Paper Folding & Cubes |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | None directly (closest: [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) — 3D spatial reasoning; module Q12–Q14) |
| **Cross-Subject Bridges** | Builds on chirality from [Card 15](../card-15/README.md) and 3D visualization from [Card 17](../card-17/README.md) |

## Front Prompt
What fast invariants solve shape-assembly, hidden-block counting, and gear/pulley spatial questions?

## Core Card Content

**Why it works:** Rather than mentally rotating every piece at once, check simple **conserved invariants** first — total area/tile count, corner angles, and alternating rotation signs eliminate 2–3 options in seconds!

- **Assembling & Grouping:** Count exact unit-grid area (or number of triangles/squares) of the pieces — the assembled shape must match the exact sum! Check whether pieces are allowed to be **flipped (mirrored)** or **only rotated in 2D**.
- **3D Block Counting (column method):** Project onto the top-view grid and write the **height (stack count)** in each cell, then sum all cells — never miss hidden support cubes underneath elevated blocks!
- **Meshed Gears & Racks:**
  - Adjacent meshed gears rotate in **opposite directions** (`CW ↔ CCW`).
  - Two gears on the **same shaft** rotate in the **same direction**.
  - An **odd-length closed loop** of meshed gears **locks / jams!**

> **Exam Trap:** In *"which piece fits the missing cutout?"* questions, check whether the puzzle asks for the piece **as shown** vs **rotated** — and watch out for **mirror-image distractors**!

## Deeper Explanation
- **Orthographic views quick reference:**
  - **Front + side = identical isosceles triangles, Top = circle with center dot** → right circular **cone**.
  - **Front + side = rectangles, Top = circle** → right circular **cylinder**.
  - **All three views = circles** → **sphere**.
  - **Front + side = triangles, Top = square with crossed diagonals** → **square pyramid**.
- **Gear parity shortcut:** In any open chain of $n$ meshed gears $G_1, G_2, \dots, G_n$, gear $G_k$ spins the **same** direction as $G_1$ if $k$ is **odd**, and **opposite** if $k$ is **even**.
- **Belts / pulleys:** Open (parallel) belt keeps both pulleys spinning the **same** direction; crossed (figure-8) belt **reverses** direction.
- **Hidden-block assumption:** In GATE isometric stack puzzles, every visible raised cube rests solidly on cubes beneath it down to the floor (no floating cubes unless stated).

## Simple Worked Example
1. **Gear chain & loop:**
   - Open line of meshed gears `A–B–C`: if $A$ turns **CW**, then $B$ turns **CCW**, and $C$ turns **CW** (odd position matches $A$). If gear $D$ shares the **same shaft** as $B$, $D$ also turns **CCW**.
   - If `A–B–C` instead mesh into a closed **3-gear triangle** (odd length), $C$ (CW) would try to force $A$ (CCW) — **the mechanism locks/jams!**
2. **Column method (3D block count):** Top-view height grid:
   ```text
   3  1
   2  1
   ```
   Sum all cells: $3 + 1 + 2 + 1 = \mathbf{7}$ unit cubes (including the $2$ hidden base cubes under column `3` and $1$ hidden base cube under column `2`).

## Practice & Cross-Links
- **Checkpoints:** Module M4 Checkpoints [Q12](../checkpoints/README.md#checkpoint-q12)–[Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q39](../../../Pyqs/general-aptitude/q39/README.md), [Q36](../../../Pyqs/general-aptitude/q36/README.md), [Q38](../../../Pyqs/general-aptitude/q38/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All GA Cards](../README.md)
