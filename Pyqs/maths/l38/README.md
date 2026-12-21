# L38: Block Triangular Determinant (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L38` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
Find $\det\begin{bmatrix} 1 & 2 & 7 \\ 3 & 4 & 8 \\ 0 & 0 & 5 \end{bmatrix}$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `-10`

Partition the matrix as a **block upper triangular** matrix:
$$A = \begin{bmatrix} B & C \\ 0 & D \end{bmatrix}, \quad \text{where } B = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, \;\; C = \begin{bmatrix} 7 \\ 8 \end{bmatrix}, \;\; D = \begin{bmatrix} 5 \end{bmatrix}$$

1. Use the block triangular determinant formula $\det(A) = \det(B)\cdot\det(D)$ (the off-diagonal block $C$ has no effect):
   - $\det(B) = (1)(4) - (2)(3) = 4 - 6 = -2$
   - $\det(D) = 5$
2. Multiply:
   $$\det(A) = (-2)(5) = -10$$

**Row-3 expansion cross-check:** $0 - 0 + 5\begin{vmatrix} 1 & 2 \\ 3 & 4 \end{vmatrix} = 5(-2) = -10$. ✓

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For any block triangular matrix $\begin{bmatrix} B & C \\ 0 & D \end{bmatrix}$ with square blocks $B, D$, the determinant is simply $\det(B)\det(D)$ — ignore $C$.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l37/README.md) • [All Maths PYQs](../README.md) • [Next →](../l39/README.md)
