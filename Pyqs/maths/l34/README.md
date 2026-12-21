# L34: Symmetric Positive Definite (SPD) (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L34` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 13 — Eigenvalues, Cayley–Hamilton & Diagonalization](../../../Flashcards/maths/card-13/README.md), [Card 14 — Quadratic Forms & Definiteness](../../../Flashcards/maths/card-14/README.md) |

## Question
Let $A$ be a real symmetric positive definite matrix. Which statements are ALWAYS true?

- **A.** Every eigenvalue is positive.
- **B.** $A$ is invertible.
- **C.** Eigenvectors of distinct eigenvalues are orthogonal.
- **D.** $A$ must be diagonal in the given basis.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

- **A is true:** For any eigenpair $(\lambda, \mathbf{v})$ with $\mathbf{v} \neq \mathbf{0}$, positive definiteness implies:
  $$0 < \mathbf{v}^T A \mathbf{v} = \lambda (\mathbf{v}^T \mathbf{v}) = \lambda \|\mathbf{v}\|_2^2 \implies \lambda > 0$$
  (And symmetry guarantees all eigenvalues are real.)
- **B is true:** Since every eigenvalue satisfies $\lambda_i > 0$, we have $\det(A) = \prod_i \lambda_i > 0 \neq 0$, so $A$ is invertible.
- **C is true:** By the **Spectral Theorem** for real symmetric matrices: if $A\mathbf{v}_1 = \lambda_1\mathbf{v}_1$ and $A\mathbf{v}_2 = \lambda_2\mathbf{v}_2$ with $\lambda_1 \neq \lambda_2$, then:
  $$\lambda_1 (\mathbf{v}_1^T\mathbf{v}_2) = (A\mathbf{v}_1)^T\mathbf{v}_2 = \mathbf{v}_1^T A^T\mathbf{v}_2 = \mathbf{v}_1^T A\mathbf{v}_2 = \lambda_2(\mathbf{v}_1^T\mathbf{v}_2)$$
  so $(\lambda_1 - \lambda_2)(\mathbf{v}_1^T\mathbf{v}_2) = 0 \implies \mathbf{v}_1^T\mathbf{v}_2 = 0$.
- **D is false:** SPD matrices are orthogonally *diagonalizable* ($A = Q\Lambda Q^T$), not necessarily already diagonal in the standard basis. Counterexample: $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ is SPD ($\lambda = 3, 1$) but not diagonal.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Every real SPD matrix has strictly positive real eigenvalues, is invertible, and admits an orthonormal eigenbasis ($A = Q\Lambda Q^T$), though it need not be diagonal as given.
- **Concept Card:** [Card 13](../../../Flashcards/maths/card-13/README.md) • [Card 14](../../../Flashcards/maths/card-14/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l33/README.md) • [All Maths PYQs](../README.md) • [Next →](../l35/README.md)
