# L37: Oblique vs Orthogonal Projection (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L37` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
Let $P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$. Which statement is correct?

- **A.** Orthogonal projection onto $\operatorname{span}((1, 0))$.
- **B.** Idempotent, NOT orthogonal projection.
- **C.** Orthogonal, not idempotent.
- **D.** Has no eigenvalue $1$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (Idempotent, NOT orthogonal projection.)

1. Check **idempotence** ($P^2 = P$):
   $$P^2 = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = P \quad \checkmark$$
2. Check **symmetry** ($P^T = P$):
   $$P^T = \begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix} \neq \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = P \quad \times$$

Because $P^2 = P$ and $P^T \neq P$, $P$ is an **oblique** (non-orthogonal) projection onto $C(P) = \operatorname{span}\{(1, 0)\}$ along $\operatorname{null}(P) = \operatorname{span}\{(1, -1)\}$.

**Why the other options are false:**
- **A** is false: the orthogonal projection onto $\operatorname{span}\{(1, 0)\}$ is $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, not $P$.
- **C** is false: $P$ *is* idempotent, and it is *not* an orthogonal matrix ($P^T P = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \neq I$) nor an orthogonal projection.
- **D** is false: $P$ is upper triangular with diagonal entries $1$ and $0$, so its eigenvalues are $1$ and $0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $P^2 = P$ proves $P$ is a projection, but you MUST also check $P^T = P$ to confirm it is an *orthogonal* projection.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l36/README.md) • [All Maths PYQs](../README.md) • [Next →](../l38/README.md)
