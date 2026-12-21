# L15: Eigenvalues of Triangular Matrix (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L15` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 13 — Eigenvalues, Cayley–Hamilton & Diagonalization](../../../Flashcards/maths/card-13/README.md) |

## Question
For $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & -1 \end{bmatrix}$, what are the eigenvalues with algebraic multiplicity?

- **A.** $2, 2, -1$
- **B.** $2, -1$
- **C.** $2, 1, -1$
- **D.** $3, -1, -1$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($2, 2, -1$)

Since $A$ is **upper triangular**, its characteristic polynomial factors directly along the diagonal:
$$\det(A - \lambda I) = \begin{vmatrix} 2 - \lambda & 1 & 0 \\ 0 & 2 - \lambda & 0 \\ 0 & 0 & -1 - \lambda \end{vmatrix} = (2 - \lambda)^2(-1 - \lambda) = 0$$

Thus the eigenvalues **with algebraic multiplicities** are:
- $\lambda = 2$ (algebraic multiplicity $2$)
- $\lambda = -1$ (algebraic multiplicity $1$)

Listing with multiplicity: **$2, 2, -1$**.

**Sanity checks:**
- Trace: $2 + 2 + (-1) = 3 = \operatorname{tr}(A)$. ✓
- Determinant: $2 \cdot 2 \cdot (-1) = -4 = \det(A)$. ✓

**Why the other options are false:**
- **B** ($2, -1$) omits the algebraic multiplicity of $2$.
- **C** ($2, 1, -1$) erroneously includes the off-diagonal entry $a_{12} = 1$.
- **D** ($3, -1, -1$) does not match either the diagonal entries or the trace/determinant.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The eigenvalues of any triangular matrix are its diagonal entries, and off-diagonal entries have zero effect on eigenvalues or algebraic multiplicities.
- **Concept Card:** [Card 13](../../../Flashcards/maths/card-13/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l14/README.md) • [All Maths PYQs](../README.md) • [Next →](../l16/README.md)
