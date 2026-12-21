# L01: Vector Spaces & Subspaces (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L01` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 09 — Vector Spaces, Basis & Rank-Nullity Theorem](../../../Flashcards/maths/card-09/README.md) |

## Question
Over $\mathbb{R}$, let $W = \{(x, y, z) \in \mathbb{R}^3 : x + 2y - z = 0\}$. Which statement is correct?

- **A.** Subspace of dimension 1.
- **B.** Subspace of dimension 2.
- **C.** Not a subspace (non-homogeneous).
- **D.** All of $\mathbb{R}^3$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (Subspace of dimension 2)

1. Rewrite the defining condition as a matrix equation $A\mathbf{x} = \mathbf{0}$:
   $$\begin{bmatrix} 1 & 2 & -1 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = 0$$
2. Because the equation is **homogeneous** (RHS $= 0$), $W = \operatorname{null}(A)$ is automatically a subspace of $\mathbb{R}^3$.
   - Equivalently, solving for $z = x + 2y$ gives:
     $$\begin{bmatrix} x \\ y \\ z \end{bmatrix} = x\begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} + y\begin{bmatrix} 0 \\ 1 \\ 2 \end{bmatrix}$$
3. The two spanning vectors $(1, 0, 1)^T$ and $(0, 1, 2)^T$ are linearly independent (neither is a scalar multiple of the other), so they form a basis of $W$.
4. By Rank–Nullity: $\operatorname{rank}(A) = 1$, so $\dim(W) = 3 - 1 = 2$ (a plane through the origin).

**Why the other options are false:**
- **A** is false: a single homogeneous linear constraint in $\mathbb{R}^3$ removes 1 degree of freedom, leaving dimension 2, not 1.
- **C** is false: the equation $x + 2y - z = 0$ *is* homogeneous and contains $(0,0,0)$.
- **D** is false: e.g., $(0, 0, 1) \notin W$ since $0 + 0 - 1 = -1 \neq 0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A single nonzero homogeneous linear equation in $\mathbb{R}^n$ always defines a subspace (hyperplane) of dimension $n - 1$.
- **Concept Card:** [Card 09](../../../Flashcards/maths/card-09/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p46/README.md) • [All Maths PYQs](../README.md) • [Next →](../l02/README.md)
