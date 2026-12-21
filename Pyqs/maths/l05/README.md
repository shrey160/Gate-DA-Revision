# L05: Orthogonal Projection Matrices (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L05` |
| **Type** | `MSQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
Let $P$ be a real square matrix. Which conditions characterize an orthogonal projection (Euclidean inner product)?

- **A.** $P^2 = P$ and $P^T = P$
- **B.** $P^T P = I$ and $P^T = P$
- **C.** $P^T P = P$
- **D.** $P^2 = P$ alone

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A is true:** By definition, a matrix $P$ is an orthogonal projection onto its column space if and only if it is both **idempotent** ($P^2 = P$) and **symmetric** ($P^T = P$).
- **B is false:** $P^T P = I$ and $P^T = P$ characterizes a **symmetric orthogonal** matrix (e.g., a reflection or $I$), not a general orthogonal projection (which is singular whenever it projects onto a proper subspace).
- **C is true:** $P^T P = P$ is *equivalent* to A:
  - $(\Rightarrow)$ Taking transposes of $P^T P = P$ gives $P^T = (P^T P)^T = P^T (P^T)^T = P^T P = P$. Substituting $P^T = P$ back into $P^T P = P$ yields $P^2 = P$.
  - $(\Leftarrow)$ If $P^T = P$ and $P^2 = P$, then $P^T P = P \cdot P = P^2 = P$.
- **D is false:** $P^2 = P$ alone allows **oblique** (non-orthogonal) projections, e.g., $P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ satisfies $P^2 = P$ but $P^T \neq P$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For real square matrices, $P^T P = P \iff (P^2 = P \text{ and } P^T = P)$; idempotence alone permits oblique projections.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l04/README.md) • [All Maths PYQs](../README.md) • [Next →](../l06/README.md)
