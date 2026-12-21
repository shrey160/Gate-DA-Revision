# Q33: 2D Rotation & Reflection (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part IV — Spatial Aptitude: Transformations, Folding, 3D Nets & Geometry |
| **Question ID** | `Q33` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 15 — 2D Rigid Transformations: Rotation vs Mirroring (Chirality)](../../../Flashcards/general-aptitude/card-15/README.md) |

## Question

Point $P(3, 1)$ is rotated $90^\circ$ counter-clockwise about the origin, and the resulting point is then reflected across the $y$-axis. What are the final coordinates?

- **A.** $(-1, 3)$
- **B.** $(1, 3)$
- **C.** $(1, -3)$
- **D.** $(-3, 1)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. $(1, 3)$**

Apply each transformation **in the exact order stated**:

1. **$90^\circ$ CCW rotation about the origin:** $(x, y) \mapsto (-y, x)$
   $$(3, 1) \longrightarrow (-1, 3)$$
2. **Reflection across the $y$-axis:** $(x, y) \mapsto (-x, y)$
   $$(-1, 3) \longrightarrow (1, 3)$$

Option check:
- **A. $(-1, 3)$** — Incorrect (stops after step 1; omits the reflection).
- **B. $(1, 3)$** — Correct.
- **C. $(1, -3)$** — Incorrect (reflects across the *origin* instead of the $y$-axis).
- **D. $(-3, 1)$** — Incorrect (applies only a $y$-axis reflection to the original point).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Order matters in 2D rigid transformations — applying the reflection *before* the rotation gives $(-3, 1) \to (-1, -3)$, not $(1, 3)$.
- **Concept Card:** [Card 15](../../../Flashcards/general-aptitude/card-15/README.md)
- **Navigation:** [← Previous](../q32/README.md) • [All GA PYQs](../README.md) • [Next →](../q34/README.md)
