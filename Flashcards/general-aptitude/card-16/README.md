# Card 16: Paper Folding & Cutting Patterns

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M4 — Spatial Aptitude: 2D/3D Transforms, Paper Folding & Cubes |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Applies reflection rules from [Card 15 (2D Rigid Transforms)](../card-15/README.md) and crease-unfolding thinking from [Card 17 (Cube Nets)](../card-17/README.md) |

## Front Prompt
How do you predict the exact unfolded pattern after $k$ folds and cuts without guessing?

## Core Card Content

**Why it works:** Unfolding a sheet reverses the folds in **LIFO (last-in, first-out)** order, applying an exact **mirror reflection** across each crease line!

- **Interior punch count:** A hole punched strictly inside the folded region (not touching any crease) duplicates across every unfold:
  $$k \text{ full folds} \longrightarrow \mathbf{2^k \text{ symmetric holes!}}$$
- **Crease-edge cut rule:**
  - A **semicircle cut on a crease** unfolds into a **full circle**.
  - A **quarter-circle cut at the intersection of 2 perpendicular creases** unfolds into **1 central full circle** (merged, *not* 4 separate holes!).
- **Diagonal fold rule:** Unfolding across a $45^\circ$ diagonal reflects coordinates $(x, y) \to (y, x)$ — **horizontal features become vertical** and vice versa!

> **Exam Trap:** Always check the **distance from the crease**! A hole punched close to the folded edge stays close to the crease on both sides after unfolding; a hole near the open outer edge lands near the outer corners!

## Deeper Explanation
- **Why LIFO order matters for non-symmetric folds:** If Fold 1 is vertical and Fold 2 is diagonal, unfolding Fold 2 *first* reflects across the diagonal (producing a horizontal-vertical pair), and only *then* unfolding Fold 1 reflects that entire pattern across the vertical line!
- **Partial overlap trap:** If a fold does *not* cover the entire sheet (e.g., folding only a corner flap to the center), a punch outside the overlapping flap only pierces **1 layer**, not 2! Check layer thickness at the punch point before multiplying by $2$.
- **Shaped cutouts (triangles/arrows):** Don't just count holes — track the **pointing direction** of asymmetric punches; each unfold mirrors the arrow across the crease!

## Simple Worked Example
A square sheet is folded in half vertically (left onto right), then horizontally (bottom onto top), yielding a folded top-right quarter-square.
- **Case A (outer corner punch):** Punch a single circular hole strictly near the **top-right outer corner** (away from both creases).
  - Unfold bottom-top: mirrors to top-right and bottom-right ($2$ outer holes).
  - Unfold left-right: mirrors both across the vertical midline → **$4$ holes near the 4 outer corners** of the square!
- **Case B (center-vertex notch):** Cut a quarter-circle notch **at the bottom-left vertex** (intersection of both creases).
  - Unfolding twice merges all 4 quarter-circles around the center → **$1$ full circular hole** right at the center.

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q34](../../../Pyqs/general-aptitude/q34/README.md), [Q33](../../../Pyqs/general-aptitude/q33/README.md), [Q37](../../../Pyqs/general-aptitude/q37/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All GA Cards](../README.md) • [Next →](../card-17/README.md)
