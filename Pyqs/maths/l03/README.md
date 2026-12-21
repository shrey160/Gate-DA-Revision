# L03: Linear Dependence (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L03` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
For which real value of $a$ are $(1, 0, 1)$, $(0, 1, 1)$, and $(1, 1, a)$ linearly dependent?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

Three vectors in $\mathbb{R}^3$ are linearly dependent if and only if the determinant of the $3 \times 3$ matrix formed by them is zero.

1. Form the matrix (rows or columns give the same determinant):
   $$M = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & a \end{bmatrix}$$
2. Expand along Row 1:
   $$\det(M) = 1\begin{vmatrix} 1 & 1 \\ 1 & a \end{vmatrix} - 0\begin{vmatrix} 0 & 1 \\ 1 & a \end{vmatrix} + 1\begin{vmatrix} 0 & 1 \\ 1 & 1 \end{vmatrix}$$
   $$= 1(a - 1) + 1(0 - 1) = a - 2$$
3. Set $\det(M) = 0 \implies a - 2 = 0 \implies a = 2$.

**Sanity check:** When $a = 2$, $(1, 1, 2) = (1, 0, 1) + (0, 1, 1)$, which is explicitly a linear combination of the first two vectors.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $n$ vectors in $\mathbb{R}^n$ are linearly dependent $\iff$ the determinant of the matrix containing them is $0$.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l02/README.md) • [All Maths PYQs](../README.md) • [Next →](../l04/README.md)
