# L19: Least Squares Estimate (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L19` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
For $A = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}$ and $\mathbf{b} = (1, 2, 4)^T$, what $\hat{x}$ minimizes $\|A\mathbf{x} - \mathbf{b}\|_2^2$?

- **A.** $1$
- **B.** $2$
- **C.** $7/3$
- **D.** $4$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** ($7/3$)

Solve the **Normal Equations** $A^T A \hat{x} = A^T \mathbf{b}$:

1. Compute $A^T A$:
   $$A^T A = \begin{bmatrix} 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} = 3$$
2. Compute $A^T \mathbf{b}$:
   $$A^T \mathbf{b} = \begin{bmatrix} 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 4 \end{bmatrix} = 1 + 2 + 4 = 7$$
3. Solve for $\hat{x}$:
   $$3\hat{x} = 7 \implies \hat{x} = \frac{7}{3}$$

**Intuition:** Minimizing $\sum_{i=1}^3 (x - b_i)^2$ over a constant $x$ always yields the **arithmetic mean** of the observations: $\bar{b} = (1 + 2 + 4)/3 = 7/3$.

**Why the other options are false:**
- **A** ($1$), **B** ($2$, the median), and **D** ($4$) do not minimize the sum of squared residuals. (Note: the median $2$ minimizes the $L_1$ loss $\sum |x - b_i|$, whereas the mean $7/3$ minimizes the $L_2$ loss.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The least-squares ($L_2$) constant fit to a vector $\mathbf{b}$ is its arithmetic mean; the $L_1$ constant fit is its median.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l18/README.md) • [All Maths PYQs](../README.md) • [Next →](../l20/README.md)
