# Card 17: 3D Cube Nets, Dice Opposite Faces & Painted-Cube Formulas

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M4 — Spatial Aptitude: 2D/3D Transforms, Paper Folding & Cubes |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Connects to 3D geometry in [Card 08](../card-08/README.md) and orthographic reasoning in [Card 18](../card-18/README.md) |

## Front Prompt
How do you identify opposite faces on a cube net, and what are the 4 painted-cube count formulas for an $n \times n \times n$ cube?

## Core Card Content

**Why it works:** On any unfolded 2D net of a cube, two faces that end up opposite in 3D can **never** share an edge or corner — in a straight strip of 3 squares, the 1st and 3rd squares always fold opposite each other!

**$n \times n \times n$ Painted Cube (cut into $n^3$ unit cubes, $n \ge 2$):**
- **3 faces (corners):** $8$
- **2 faces (edges):** $12(n - 2)$
- **1 face (centers):** $6(n - 2)^2$
- **0 faces (interior):** $(n - 2)^3$

- **Valid Cube Nets:** Exactly **$11$ distinct nets** fold into a cube. Any net with a **$2 \times 2$ solid block of $4$ squares**, or **$5$ squares in a straight line**, is **IMPOSSIBLE** (faces overlap!).
- **Opposite-face "Z-rule" (skip-one):**
  - In any **3-in-a-row strip** (`A–B–C`), **$A$ is opposite $C$**.
  - In a **Z-shape of $4$ squares**, the two end squares are opposite.
  - Adjacent faces on a net stay adjacent in 3D (so **opposite faces can NEVER both be visible** in one 3-face perspective view!).

> **Exam Trap:** Always run the sanity sum: **$8 + 12(n - 2) + 6(n - 2)^2 + (n - 2)^3 = n^3$**! Also check if only *some* faces (e.g., opposite pairs) are painted — adapt counts rather than blindly applying the all-6-faces formula.

## Deeper Explanation
- **Edge case $n = 1$:** A single $1 \times 1 \times 1$ painted cube has **6** painted faces (not $8$ corner cubes!) — the standard formulas require **$n \ge 2$**.
- **At-least-$k$ painted faces:** Read wording carefully! *"At least 2 painted faces"* = (2 faces) + (3 faces) $= 12(n - 2) + 8$.
- **Partially painted cubes:** Suppose only **2 opposite faces** are painted (top and bottom). Then no cube has 3 painted faces, edge cubes with 2 painted faces = $0$, 1-face painted = $2n^2$, and 0-face painted = $n^2(n - 2)$.
- **Perspective elimination for dice:** Once you pair all 3 opposite pairs `(A, C)`, `(B, D)`, `(E, F)` using the skip-one/Z-rule, immediately eliminate any 3D view showing both faces from the same pair.

## Simple Worked Example
A **$5 \times 5 \times 5$** solid cube ($n = 5$) is painted on all $6$ faces and sliced into $5^3 = 125$ unit cubes:
- **3 painted faces (corners):** $8$
- **2 painted faces (edges):** $12(5 - 2) = 12 \times 3 = \mathbf{36}$
- **1 painted face (face centers):** $6(5 - 2)^2 = 6 \times 9 = \mathbf{54}$
- **0 painted faces (interior):** $(5 - 2)^3 = 3^3 = \mathbf{27}$

**Sanity check:** $8 + 36 + 54 + 27 = \mathbf{125}$ ✓.

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q35](../../../Pyqs/general-aptitude/q35/README.md), [Q36](../../../Pyqs/general-aptitude/q36/README.md), [Q37](../../../Pyqs/general-aptitude/q37/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All GA Cards](../README.md) • [Next →](../card-18/README.md)
