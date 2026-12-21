# L29: LU Factorization Properties (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L29` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
Which statements about Gaussian elimination and LU factorization are true?

- **A.** Every nonsingular matrix has $A = LU$ with no row swaps.
- **B.** A zero pivot can require a row swap even when nonsingular.
- **C.** Partial pivoting gives $PA = LU$.
- **D.** In $PA = LU$, $P$ is always $I$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B, C**

- **A is false:** Counterexample: $A = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ is nonsingular ($\det(A) = -1 \neq 0$), yet its $(1,1)$ entry is $0$. A leading principal minor is zero, so $A = LU$ without row swaps does not exist.
  *(In general, a nonsingular matrix has $A = LU$ with no row swaps iff all leading principal minors are nonzero.)*
- **B is true:** As shown by $A = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$, a zero can appear in the pivot position even for invertible matrices; a row swap brings a nonzero entry into the pivot position.
- **C is true:** Every invertible matrix admits a pivoted LU factorization $PA = LU$, where $P$ is a permutation matrix recording row exchanges, $L$ is unit lower triangular, and $U$ is upper triangular.
- **D is false:** Whenever any row swap is needed (as in $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$), $P \neq I$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Invertibility guarantees $PA = LU$, NOT $A = LU$ — a zero pivot requires row exchange even when $\det(A) \neq 0$.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l28/README.md) • [All Maths PYQs](../README.md) • [Next →](../l30/README.md)
