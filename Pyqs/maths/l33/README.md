# L33: Orthogonal Matrices (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L33` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
Let $Q$ be a real square matrix with $Q^T Q = I$. Which statements MUST hold?

- **A.** $\det(Q) = 1$
- **B.** $Q^{-1} = Q^T$
- **C.** $\|Q\mathbf{x}\|_2 = \|\mathbf{x}\|_2$ for all $\mathbf{x}$
- **D.** Every real eigenvalue is $+1$ or $-1$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B, C, D**

- **A is false:** Taking determinants of $Q^T Q = I$ gives $(\det Q)^2 = 1$, so $\det(Q) = \pm 1$. Reflections (e.g., $Q = \operatorname{diag}(1, -1)$) are orthogonal with $\det(Q) = -1$. (Only *special orthogonal* matrices, rotations, satisfy $\det(Q) = +1$.)
- **B is true:** Because $Q$ is square, $Q^T Q = I$ implies $Q$ is invertible and $Q^{-1} = Q^T$ (and consequently $QQ^T = I$ as well).
- **C is true:** Orthogonal matrices preserve Euclidean norms (isometries):
  $$\|Q\mathbf{x}\|_2^2 = (Q\mathbf{x})^T(Q\mathbf{x}) = \mathbf{x}^T(Q^T Q)\mathbf{x} = \mathbf{x}^T I \mathbf{x} = \|\mathbf{x}\|_2^2 \implies \|Q\mathbf{x}\|_2 = \|\mathbf{x}\|_2$$
- **D is true:** If $Q\mathbf{v} = \lambda\mathbf{v}$ with real $\lambda$ and $\mathbf{v} \neq \mathbf{0}$, then by property C:
  $$\|\mathbf{v}\|_2 = \|Q\mathbf{v}\|_2 = \|\lambda\mathbf{v}\|_2 = |\lambda|\,\|\mathbf{v}\|_2 \implies |\lambda| = 1 \implies \lambda \in \{+1, -1\}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Orthogonal matrices satisfy $\det(Q) = \pm 1$, NOT necessarily $+1$ — reflections have determinant $-1$.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l32/README.md) • [All Maths PYQs](../README.md) • [Next →](../l34/README.md)
