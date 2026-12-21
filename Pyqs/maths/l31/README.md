# L31: Dimension of Span (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L31` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
Find the dimension of the span of $(1, 0, 1)$, $(0, 1, 1)$, $(1, 1, 2)$, and $(1, 1, 0)$ in $\mathbb{R}^3$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

1. Notice immediately that the third vector is the sum of the first two:
   $$(1, 1, 2) = (1, 0, 1) + (0, 1, 1)$$
   So $(1, 1, 2)$ is redundant and can be dropped without changing the span.
2. Check linear independence of the remaining three vectors $(1, 0, 1)$, $(0, 1, 1)$, $(1, 1, 0)$ by computing their determinant:
   $$\det\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 0 \end{bmatrix} = 1\begin{vmatrix} 1 & 1 \\ 1 & 0 \end{vmatrix} - 0 + 1\begin{vmatrix} 0 & 1 \\ 1 & 1 \end{vmatrix} = (0 - 1) + (0 - 1) = -2 \neq 0$$
3. Since the determinant is nonzero, these three vectors are linearly independent in $\mathbb{R}^3$ and therefore span all of $\mathbb{R}^3$.
4. Hence the dimension of the span is `3`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The dimension of a span in $\mathbb{R}^m$ is the rank of the matrix formed by those vectors (at most $m$); discard obvious linear combinations first, then check a maximal minor.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l30/README.md) • [All Maths PYQs](../README.md) • [Next →](../l32/README.md)
