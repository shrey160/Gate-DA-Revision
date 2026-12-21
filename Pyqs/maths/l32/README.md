# L32: Semidefinite Quadratic Form (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L32` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 14 — Quadratic Forms & Definiteness](../../../Flashcards/maths/card-14/README.md) |

## Question
Classify $q(x, y) = x^2 + 2xy + y^2$.

- **A.** Positive definite
- **B.** Positive semidefinite with 1D nullspace
- **C.** Indefinite
- **D.** Negative definite

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (Positive semidefinite with 1D nullspace)

1. Factor the quadratic form:
   $$q(x, y) = x^2 + 2xy + y^2 = (x + y)^2 \ge 0 \quad \text{for all } (x, y) \in \mathbb{R}^2$$
2. It vanishes whenever $x + y = 0$, i.e., along the 1-dimensional line $\operatorname{span}\{(1, -1)\}$.
3. Equivalently, its symmetric matrix is:
   $$Q = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$$
   - $\operatorname{tr}(Q) = 2$, $\det(Q) = 0 \implies$ eigenvalues are $\lambda_1 = 2 > 0$ and $\lambda_2 = 0$.
   - One positive eigenvalue and one zero eigenvalue $\implies$ **positive semidefinite (PSD)** with a **1D nullspace**.

**Why the other options are false:**
- **A** (Positive definite) requires $q(x, y) > 0$ for all $(x, y) \neq (0, 0)$, which fails at $(1, -1)$.
- **C** (Indefinite) requires $q$ to take both positive and negative values, which never happens here.
- **D** (Negative definite) requires $q(x, y) < 0$ for all $(x, y) \neq (0, 0)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A symmetric matrix with eigenvalues $\ge 0$ and at least one zero eigenvalue is positive **semi**definite (PSD), NOT positive definite (PD).
- **Concept Card:** [Card 14](../../../Flashcards/maths/card-14/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l31/README.md) • [All Maths PYQs](../README.md) • [Next →](../l33/README.md)
