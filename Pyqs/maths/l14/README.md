# L14: Rank Deficiency Parameter (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L14` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
Let $A(t) = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & t \\ 0 & 1 & 1 \end{bmatrix}$. Find the value of $t$ for which $\operatorname{rank}(A(t)) < 3$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

A $3 \times 3$ matrix has $\operatorname{rank}(A(t)) < 3$ if and only if $\det(A(t)) = 0$.

1. Expand $\det(A(t))$ along Row 1:
   $$\det(A(t)) = 1\begin{vmatrix} 4 & t \\ 1 & 1 \end{vmatrix} - 2\begin{vmatrix} 2 & t \\ 0 & 1 \end{vmatrix} + 1\begin{vmatrix} 2 & 4 \\ 0 & 1 \end{vmatrix}$$
   $$= 1(4 - t) - 2(2 - 0) + 1(2 - 0)$$
   $$= 4 - t - 4 + 2 = 2 - t$$
2. Set $\det(A(t)) = 0$:
   $$2 - t = 0 \implies t = 2$$

**Row-reduction check:** $R_2 \leftarrow R_2 - 2R_1$ yields $\begin{bmatrix} 1 & 2 & 1 \\ 0 & 0 & t - 2 \\ 0 & 1 & 1 \end{bmatrix}$. When $t = 2$, Row 2 becomes the zero row, so $\operatorname{rank}(A(2)) = 2 < 3$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a square $n \times n$ matrix, $\operatorname{rank}(A) < n \iff \det(A) = 0$; row reduction immediately reveals the exact parameter making rows dependent.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l13/README.md) • [All Maths PYQs](../README.md) • [Next →](../l15/README.md)
