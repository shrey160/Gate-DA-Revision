# L27: Trace of Orthogonal Projection (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L27` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
An orthogonal projection $P$ on $\mathbb{R}^5$ has rank $3$. Find $\operatorname{trace}(P)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

1. Any orthogonal projection $P$ satisfies $P^2 = P$ (idempotent) and $P^T = P$ (symmetric).
2. Because $P$ is symmetric (and idempotent), it is orthogonally diagonalizable with eigenvalues strictly in $\{0, 1\}$.
3. The number of eigenvalues equal to $1$ equals $\operatorname{rank}(P) = 3$, and the remaining $5 - 3 = 2$ eigenvalues equal $0$.
4. The trace is the sum of the eigenvalues:
   $$\operatorname{trace}(P) = 1 + 1 + 1 + 0 + 0 = 3$$

*(More generally, for any projection matrix onto a $k$-dimensional subspace of $\mathbb{R}^n$, $\operatorname{tr}(P) = \operatorname{rank}(P) = k$, and for the complementary projection $I - P$, $\operatorname{tr}(I - P) = n - k$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For any projection matrix ($P^2 = P$), $\operatorname{trace}(P) = \operatorname{rank}(P)$ equals the dimension of the subspace being projected onto.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l26/README.md) • [All Maths PYQs](../README.md) • [Next →](../l28/README.md)
