# L23: Idempotent Matrices (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L23` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
Let $P$ be a real square matrix satisfying $P^2 = P$. Which statements MUST hold?

- **A.** Every eigenvalue is $0$ or $1$.
- **B.** $\det(P)$ is $0$ or $1$.
- **C.** $P$ is symmetric.
- **D.** $\operatorname{trace}(P) = \operatorname{rank}(P)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A is true:** Suppose $P\mathbf{v} = \lambda\mathbf{v}$ with $\mathbf{v} \neq \mathbf{0}$. Applying $P$ again gives $P^2\mathbf{v} = \lambda^2\mathbf{v}$. Since $P^2 = P$, we get $\lambda^2\mathbf{v} = \lambda\mathbf{v} \implies (\lambda^2 - \lambda)\mathbf{v} = \mathbf{0} \implies \lambda(\lambda - 1) = 0 \implies \lambda \in \{0, 1\}$.
- **B is true:** $\det(P) = \prod_i \lambda_i$. Since every eigenvalue is $0$ or $1$, the product is $0$ (if any $\lambda_i = 0$) or $1$ (if all $\lambda_i = 1$, which implies $P = I$).
  - Alternatively: $\det(P^2) = \det(P) \implies (\det P)^2 = \det P \implies \det P \in \{0, 1\}$.
- **C is false:** An idempotent matrix need not be symmetric (oblique projections). Counterexample: $P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ satisfies $P^2 = P$, yet $P^T \neq P$.
- **D is true:** Since $P^2 - P = 0$, the minimal polynomial of $P$ divides $t(t - 1)$, which has distinct linear factors. Therefore $P$ is **diagonalizable**, so:
  $$\operatorname{trace}(P) = \sum_i \lambda_i = \text{multiplicity of } 1 = \#\{\text{nonzero eigenvalues}\} = \operatorname{rank}(P)$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Every idempotent matrix ($P^2 = P$) is diagonalizable with eigenvalues in $\{0, 1\}$, so $\operatorname{tr}(P) = \operatorname{rank}(P)$ — even when $P$ is **not** symmetric.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l22/README.md) • [All Maths PYQs](../README.md) • [Next →](../l24/README.md)
