# L06: Partition (Block) Matrices (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L06` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
A square matrix is block upper triangular $A = \begin{bmatrix} B & C \\ 0 & D \end{bmatrix}$ with square blocks $B, D$. Which statements are ALWAYS true?

- **A.** $\det(A) = \det(B) + \det(D)$
- **B.** $\det(A) = \det(B)\cdot\det(D)$
- **C.** $A$ invertible $\iff$ $B$ and $D$ invertible
- **D.** $\operatorname{rank}(A) = \operatorname{rank}(B) + \operatorname{rank}(D)$ for every $C$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B, C**

- **A is false:** Determinants multiply across diagonal blocks, not add. Counterexample: $B = [1], D = [1], C = [0] \implies \det(A) = 1 \neq 1 + 1 = 2$.
- **B is true:** For any block upper (or lower) triangular matrix with square diagonal blocks $B$ and $D$, $\det\begin{bmatrix} B & C \\ 0 & D \end{bmatrix} = \det(B)\det(D)$.
- **C is true:** $A$ is invertible $\iff \det(A) \neq 0 \iff \det(B)\det(D) \neq 0 \iff \det(B) \neq 0 \text{ and } \det(D) \neq 0 \iff B$ and $D$ are both invertible.
- **D is false:** The off-diagonal block $C$ can strictly increase the rank when $B$ or $D$ is singular. Counterexample: $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ has $B = [0], D = [0], C = [1]$. Here $\operatorname{rank}(A) = 1 \neq 0 + 0 = 0$. (In general, only $\operatorname{rank}(A) \ge \operatorname{rank}(B) + \operatorname{rank}(D)$ holds.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Block triangular determinant depends only on diagonal blocks ($\det B \cdot \det D$), whereas rank can exceed $\operatorname{rank}(B) + \operatorname{rank}(D)$ due to $C$.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l05/README.md) • [All Maths PYQs](../README.md) • [Next →](../l07/README.md)
