# L25: Rank-1 Update Determinant (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L25` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
For $A = \operatorname{diag}(1, 2, 3)$ and $\mathbf{u} = (1, 1, 1)^T$, find $\det(A + \mathbf{u}\mathbf{u}^T)$.

- **A.** $6$
- **B.** $11$
- **C.** $17$
- **D.** $36$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** ($17$)

Apply the **Matrix Determinant Lemma**: for any invertible $A$ and column vectors $\mathbf{u}, \mathbf{v}$,
$$\det(A + \mathbf{u}\mathbf{v}^T) = \det(A)\bigl(1 + \mathbf{v}^T A^{-1}\mathbf{u}\bigr)$$

1. Compute $\det(A)$:
   $$\det(A) = 1 \times 2 \times 3 = 6$$
2. Compute $A^{-1}$:
   $$A^{-1} = \operatorname{diag}\!\left(1,\; \frac{1}{2},\; \frac{1}{3}\right)$$
3. Compute $\mathbf{u}^T A^{-1} \mathbf{u}$:
   $$\mathbf{u}^T A^{-1} \mathbf{u} = 1^2(1) + 1^2\!\left(\frac{1}{2}\right) + 1^2\!\left(\frac{1}{3}\right) = 1 + \frac{1}{2} + \frac{1}{3} = \frac{6 + 3 + 2}{6} = \frac{11}{6}$$
4. Apply the lemma:
   $$\det(A + \mathbf{u}\mathbf{u}^T) = 6\left(1 + \frac{11}{6}\right) = 6\left(\frac{17}{6}\right) = 17$$

**Direct verification:** $A + \mathbf{u}\mathbf{u}^T = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 3 & 1 \\ 1 & 1 & 4 \end{bmatrix}$. Expanding along row 1: $2(12 - 1) - 1(4 - 1) + 1(1 - 3) = 22 - 3 - 2 = 17$. ✓

**Why the other options are false:**
- **A** ($6$) is $\det(A)$ without the rank-1 update.
- **B** ($11$) forgets the "$1 +$" term inside the lemma ($6 \times 11/6 = 11$).
- **D** ($36$) is $(\det A)^2$, unrelated to the rank-1 update.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Matrix Determinant Lemma $\det(A + \mathbf{u}\mathbf{u}^T) = \det(A)(1 + \mathbf{u}^T A^{-1}\mathbf{u})$ turns rank-1 determinant updates into a trivial dot product.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l24/README.md) • [All Maths PYQs](../README.md) • [Next →](../l26/README.md)
