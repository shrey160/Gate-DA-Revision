# L16: Diagonalizability (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L16` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 13 — Eigenvalues, Cayley–Hamilton & Diagonalization](../../../Flashcards/maths/card-13/README.md) |

## Question
For which real $a$ is $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & a \end{bmatrix}$ diagonalizable over $\mathbb{R}$?

- **A.** Every real $a$
- **B.** Every $a \neq 1$
- **C.** Only $a = 1$
- **D.** No real $a$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D** (No real $a$)

A matrix is diagonalizable if and only if for **every** eigenvalue $\lambda$, its geometric multiplicity $\operatorname{GM}(\lambda) = \dim(\operatorname{null}(A - \lambda I))$ equals its algebraic multiplicity $\operatorname{AM}(\lambda)$.

Here $A$ is upper triangular, so its eigenvalues are $1, 1, a$. Examine $\lambda = 1$:
$$A - I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & a - 1 \end{bmatrix}$$

Consider both cases:
- **Case 1: $a \neq 1$.**
  - $\operatorname{AM}(1) = 2$.
  - $\operatorname{rank}(A - I) = 2$ (rows 1 and 3 are pivots), so $\operatorname{GM}(1) = 3 - 2 = 1 < 2$. Not diagonalizable!
- **Case 2: $a = 1$.**
  - $\operatorname{AM}(1) = 3$.
  - $\operatorname{rank}(A - I) = 1$ (only row 1 is nonzero), so $\operatorname{GM}(1) = 3 - 1 = 2 < 3$. Not diagonalizable!

In both cases, $\operatorname{GM}(1) = \operatorname{AM}(1) - 1 < \operatorname{AM}(1)$ because the upper-left $2 \times 2$ block $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ is a nontrivial Jordan block. Therefore $A$ is **never** diagonalizable for any real $a$.

**Why the other options are false:**
- **A**, **B**, **C** all fail because $\operatorname{GM}(1) < \operatorname{AM}(1)$ for every $a \in \mathbb{R}$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A repeated eigenvalue with a nontrivial Jordan block (e.g., nonzero superdiagonal entry linking identical diagonals) destroys diagonalizability regardless of other blocks.
- **Concept Card:** [Card 13](../../../Flashcards/maths/card-13/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l15/README.md) • [All Maths PYQs](../README.md) • [Next →](../l17/README.md)
