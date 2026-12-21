# L24: Intersection of Subspaces (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L24` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
Let $U = \{(x, y, z) \in \mathbb{R}^3 : x + y + z = 0\}$ and $V = \{(x, y, z) \in \mathbb{R}^3 : x - y = 0\}$. Find $\dim(U \cap V)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

A vector $(x, y, z)$ lies in $U \cap V$ iff it satisfies **both** homogeneous equations simultaneously:
$$\begin{cases} x + y + z = 0 \\ x - y = 0 \end{cases}$$

1. From the second equation, $y = x$.
2. Substitute $y = x$ into the first equation:
   $$x + x + z = 0 \implies z = -2x$$
3. Therefore, every vector in $U \cap V$ has the form:
   $$\begin{bmatrix} x \\ y \\ z \end{bmatrix} = x \begin{bmatrix} 1 \\ 1 \\ -2 \end{bmatrix}, \quad x \in \mathbb{R}$$
4. Thus $U \cap V = \operatorname{span}\{(1, 1, -2)\}$, which is a 1-dimensional line through the origin. Hence $\dim(U \cap V) = 1$.

**Cross-check via Grassmann's Formula:** $\dim(U) = 2$, $\dim(V) = 2$. Since the two planes are non-parallel, $U + V = \mathbb{R}^3$ ($\dim = 3$). Therefore:
$$\dim(U \cap V) = \dim(U) + \dim(V) - \dim(U + V) = 2 + 2 - 3 = 1 \quad \checkmark$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The intersection of subspaces defined by homogeneous equations is simply the nullspace of all constraints stacked together.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l23/README.md) • [All Maths PYQs](../README.md) • [Next →](../l25/README.md)
