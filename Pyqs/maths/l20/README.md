# L20: LU Decomposition with Pivoting (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L20` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
Let $A = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$. $A = LU$ without row exchanges fails. After swapping rows first, which convention is correct?

- **A.** $PA = LU$ ($P$ swaps rows)
- **B.** $AP = LU$ ($P$ swaps cols)
- **C.** $A = LU$ (no permutation)
- **D.** $A = ULP$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($PA = LU$ ($P$ swaps rows))

Left-multiplying $A$ by a permutation matrix $P$ performs **row exchanges**.

Let $P = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Then:
$$PA = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$$

This is already upper triangular, so with $L = I = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$ and $U = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, we obtain the exact factorization:
$$PA = LU$$

**Why the other options are false:**
- **B** ($AP = LU$): right-multiplying by $P$ swaps **columns**, not rows (and here $AP = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$ puts the zero in the $(1,2)$ position, which works for this specific matrix only as a different pivoting convention, not row-swap partial pivoting).
- **C** ($A = LU$): fails because the $(1,1)$ pivot is $0$ (if $L$ is unit lower triangular, $l_{11} u_{11} = u_{11} = 0$, making the first column of $LU$ impossible to match $[0, 1]^T$).
- **D** ($A = ULP$): not the standard pivoted LU convention.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Standard partial pivoting exchanges rows via left multiplication by $P$, giving the factorization $PA = LU$.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l19/README.md) • [All Maths PYQs](../README.md) • [Next →](../l21/README.md)
