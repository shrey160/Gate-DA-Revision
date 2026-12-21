# L40: Full SVD Dimensions (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L40` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 15 — Singular Value Decomposition (SVD)](../../../Flashcards/maths/card-15/README.md) |

## Question
Let $A = U\Sigma V^T$ be a full SVD of a real $5 \times 3$ matrix of rank $2$. Which statement is correct?

- **A.** $2$ positive singular values and $1$ zero in its $3$-entry list.
- **B.** $5$ positive singular values.
- **C.** $U$ is $3 \times 3$ and $V$ is $5 \times 5$.
- **D.** $A^T A$ has rank $3$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($2$ positive singular values and $1$ zero in its $3$-entry list.)

For a **full SVD** $A = U\Sigma V^T$ of an $m \times n$ matrix ($m = 5$, $n = 3$) of rank $r = 2$:
- $U$ is an orthogonal **$m \times m = 5 \times 5$** matrix.
- $\Sigma$ is a rectangular **$m \times n = 5 \times 3$** diagonal matrix.
- $V$ is an orthogonal **$n \times n = 3 \times 3$** matrix (so $V^T$ is $3 \times 3$).
- The number of diagonal entries (singular values) in $\Sigma$ is $\min(m, n) = \min(5, 3) = 3$:
  - Exactly $r = 2$ are strictly positive ($\sigma_1 \ge \sigma_2 > 0$).
  - The remaining $3 - 2 = 1$ is zero ($\sigma_3 = 0$).

**Why the other options are false:**
- **B** is false: a $5 \times 3$ matrix has at most $\min(5, 3) = 3$ singular values, and here only $\operatorname{rank}(A) = 2$ are positive.
- **C** is false: the dimensions of $U$ and $V$ are swapped! $U$ is $5 \times 5$ and $V$ is $3 \times 3$.
- **D** is false: for every real matrix, $\operatorname{rank}(A^T A) = \operatorname{rank}(A) = 2$, not $3$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In full SVD of $A_{m \times n}$, $U$ is $m \times m$, $\Sigma$ is $m \times n$ with $\min(m,n)$ singular values ($r$ positive, $\min(m,n)-r$ zero), and $V$ is $n \times n$.
- **Concept Card:** [Card 15](../../../Flashcards/maths/card-15/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l39/README.md) • [All Maths PYQs](../README.md) • [Next →](../c01/README.md)
