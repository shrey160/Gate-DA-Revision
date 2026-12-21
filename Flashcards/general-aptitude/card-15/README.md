# Card 15: 2D Rigid Transformations: Rotation vs Mirroring (Chirality)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M4 — Spatial Aptitude: 2D/3D Transforms, Paper Folding & Cubes |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Mirrors orthogonal matrices ($\det = +1$ rotation vs $\det = -1$ reflection) in [Maths Deck](../../maths/README.md); powers [Card 16 (Paper Folding)](../card-16/README.md) |

## Front Prompt
How do you instantly tell whether a 2D figure was rotated or mirrored, and what are the coordinate rules for $90^\circ/180^\circ$ turns?

## Core Card Content

**Why it works:** Translation and rotation are **orientation-preserving (proper)** motions — a clockwise loop of features stays clockwise! Mirroring (reflection) is **orientation-reversing** — it flips clockwise into counter-clockwise (**chirality/handedness**), which **NO 2D rotation** can ever undo!

$$\text{90}^\circ\text{ CCW: } (x, y) \to (-y, x) \quad\Big|\quad \text{90}^\circ\text{ CW: } (x, y) \to (y, -x) \quad\Big|\quad \text{180}^\circ: (x, y) \to (-x, -y)$$
$$\text{Reflect } X\text{-axis: } (x, -y) \quad\Big|\quad \text{Reflect } Y\text{-axis: } (-x, y) \quad\Big|\quad \text{2 reflections across axes at angle } \theta = \mathbf{\text{rotation by } 2\theta!}$$

- **Fast GATE elimination trick:** Pick **3 asymmetric landmarks** $(A, B, C)$ on the original shape and trace their cyclic order (CW vs CCW). Any **rotated** option must **preserve** that cyclic order; any **mirrored** option **reverses** it!
- **Water vs Mirror image:**
  - **Vertical mirror** flips **Left $\leftrightarrow$ Right** (Top/Bottom unchanged).
  - **Horizontal / Water reflection** flips **Top $\leftrightarrow$ Bottom** (Left/Right unchanged).

> **Exam Trap:** Two reflections across perpendicular axes (e.g., $X$-axis then $Y$-axis) flip chirality twice ($-1 \times -1 = +1$), producing a **pure $180^\circ$ rotation** — **NOT** a mirror image!

## Deeper Explanation
- **Rotation about an arbitrary center $(h, k)$:** Shift to origin $(x - h, y - k)$, apply the rotation rule above, then shift back $(+h, +k)$.
- **Composition order matters:** Rotation followed by reflection is **not** always the same as reflection followed by rotation — always trace step-by-step on a single point like $(3, 1)$!
- **Chiral letters test:** Asymmetric letters (`F, G, J, L, N, P, Q, R, S, Z`) immediately reveal chirality flips; symmetric ones (`H, I, O, X`) hide them.

## Simple Worked Example
Take triangle $\triangle ABC$ with $A(1, 0)$, $B(3, 0)$, $C(1, 2)$. Tracing $A \to B \to C$ goes right then up-left: **CCW**.
1. **Reflect across the $y$-axis** $(x, y) \to (-x, y)$:
   $$A'(-1, 0), \quad B'(-3, 0), \quad C'(-1, 2)$$
   - Trace $A' \to B' \to C'$: left then up-right → **CW** (chirality reversed! Mirror image).
2. **Rotate $90^\circ$ CCW** $(x, y) \to (-y, x)$:
   $$A''(0, 1), \quad B''(0, 3), \quad C''(-2, 1)$$
   - Trace $A'' \to B'' \to C''$: up then down-left → **CCW** (chirality preserved! Pure rotation).

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [Q33](../../../Pyqs/general-aptitude/q33/README.md), [Q34](../../../Pyqs/general-aptitude/q34/README.md), [Q40](../../../Pyqs/general-aptitude/q40/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All GA Cards](../README.md) • [Next →](../card-16/README.md)
