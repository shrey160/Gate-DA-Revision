# L26: Least-Squares Residual Orthogonality (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L26` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
For full-column-rank $A$, if $\hat{\mathbf{x}}$ minimizes $\|A\mathbf{x} - \mathbf{b}\|_2$, which condition characterizes residual $\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$?

- **A.** $A^T\mathbf{r} = \mathbf{0}$
- **B.** $A\mathbf{r} = \mathbf{0}$
- **C.** $A^T A\mathbf{r} = \mathbf{0}$
- **D.** $\mathbf{r} = \mathbf{0}$ always

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($A^T\mathbf{r} = \mathbf{0}$)

To minimize $f(\mathbf{x}) = \|A\mathbf{x} - \mathbf{b}\|_2^2 = (A\mathbf{x} - \mathbf{b})^T(A\mathbf{x} - \mathbf{b})$, set the gradient with respect to $\mathbf{x}$ to zero:
$$\nabla_{\mathbf{x}} f(\mathbf{x}) = 2A^T(A\mathbf{x} - \mathbf{b}) = \mathbf{0} \implies A^T A\hat{\mathbf{x}} = A^T\mathbf{b}$$

Rearranging gives the **Normal Equations** in terms of the residual $\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$:
$$A^T(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0} \implies A^T\mathbf{r} = \mathbf{0}$$

Geometrically, the residual vector $\mathbf{r}$ lies in the **left nullspace** $\operatorname{null}(A^T) = C(A)^\perp$, meaning $\mathbf{r}$ is orthogonal to every column of $A$.

**Why the other options are false:**
- **B** ($A\mathbf{r} = \mathbf{0}$) is dimensionally invalid for rectangular $A_{m \times n}$ since $\mathbf{r} \in \mathbb{R}^m$ while $A$ expects vectors in $\mathbb{R}^n$.
- **C** ($A^T A\mathbf{r} = \mathbf{0}$) is likewise dimensionally invalid for rectangular $A_{m \times n}$.
- **D** ($\mathbf{r} = \mathbf{0}$ always) only holds when $\mathbf{b} \in C(A)$ (an exact solution exists).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Least-squares optimality means the residual $\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$ is orthogonal to the column space $C(A)$, i.e., $A^T\mathbf{r} = \mathbf{0}$ (so $\mathbf{r} \in N(A^T)$).
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l25/README.md) • [All Maths PYQs](../README.md) • [Next →](../l27/README.md)
