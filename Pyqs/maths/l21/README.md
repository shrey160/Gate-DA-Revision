# L21: Largest Singular Value (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L21` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 15 — Singular Value Decomposition (SVD)](../../../Flashcards/maths/card-15/README.md) |

## Question
For $A = \begin{bmatrix} 3 & 0 \\ 0 & 0 \\ 0 & 4 \end{bmatrix}$, find its largest singular value $\sigma_1$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

The singular values of $A$ are the square roots of the eigenvalues of $A^T A$: $\sigma_i = \sqrt{\lambda_i(A^T A)}$.

1. Compute $A^T A$ ($2 \times 2$):
   $$A^T A = \begin{bmatrix} 3 & 0 & 0 \\ 0 & 0 & 4 \end{bmatrix}\begin{bmatrix} 3 & 0 \\ 0 & 0 \\ 0 & 4 \end{bmatrix} = \begin{bmatrix} 9 & 0 \\ 0 & 16 \end{bmatrix}$$
2. Since $A^T A$ is diagonal, its eigenvalues (sorted descending) are $\lambda_1 = 16$ and $\lambda_2 = 9$.
3. Take square roots:
   $$\sigma_1 = \sqrt{16} = 4, \qquad \sigma_2 = \sqrt{9} = 3$$
4. The largest singular value is $\sigma_1 = 4$.

*(Recall that by convention singular values are ordered $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$, and $\|A\|_2 = \sigma_1$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always compute $\sigma_i = \sqrt{\lambda_i(A^T A)}$ and sort in descending order so $\sigma_1 = \|A\|_2$ is the largest singular value.
- **Concept Card:** [Card 15](../../../Flashcards/maths/card-15/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l20/README.md) • [All Maths PYQs](../README.md) • [Next →](../l22/README.md)
