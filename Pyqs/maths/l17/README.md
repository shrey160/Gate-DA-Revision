# L17: Eigenvalues of Matrix Polynomial (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L17` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 13 — Eigenvalues, Cayley–Hamilton & Diagonalization](../../../Flashcards/maths/card-13/README.md) |

## Question
A real $3 \times 3$ matrix $A$ has eigenvalues $1, 2, -3$. Find $\det(A^2 + I)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `100`

By the **Spectral Mapping Theorem** for polynomials: if $A$ has eigenvalues $\lambda_1, \dots, \lambda_n$ (counted with algebraic multiplicity), then for any polynomial $p(x)$, the matrix $p(A)$ has eigenvalues $p(\lambda_1), \dots, p(\lambda_n)$.

1. Here $p(x) = x^2 + 1$ and eigenvalues of $A$ are $1, 2, -3$.
2. Compute the eigenvalues of $A^2 + I$:
   - $p(1) = 1^2 + 1 = 2$
   - $p(2) = 2^2 + 1 = 5$
   - $p(-3) = (-3)^2 + 1 = 9 + 1 = 10$
3. The determinant equals the product of the eigenvalues:
   $$\det(A^2 + I) = 2 \times 5 \times 10 = 100$$

*(Note: Even though $A$ is real, since $A$ has 3 distinct eigenvalues, it is diagonalizable, and this spectral mapping holds even for non-diagonalizable matrices.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For any polynomial $p$, the eigenvalues of $p(A)$ are $p(\lambda_i)$, so $\det(p(A)) = \prod_i p(\lambda_i)$.
- **Concept Card:** [Card 13](../../../Flashcards/maths/card-13/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l16/README.md) • [All Maths PYQs](../README.md) • [Next →](../l18/README.md)
