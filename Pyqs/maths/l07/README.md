# L07: Quadratic Forms (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L07` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 14 — Quadratic Forms & Definiteness](../../../Flashcards/maths/card-14/README.md) |

## Question
Classify $q(x, y) = 3x^2 + 4xy + 3y^2$.

- **A.** Positive definite
- **B.** Positive semidefinite only
- **C.** Indefinite
- **D.** Negative definite

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** (Positive definite)

1. Write $q(x, y) = \mathbf{x}^T Q \mathbf{x}$ with a **symmetric** matrix $Q$ (split the cross-term coefficient $4$ equally as $2$ and $2$):
   $$Q = \begin{bmatrix} 3 & 2 \\ 2 & 3 \end{bmatrix}$$
2. Apply **Sylvester's Criterion** (leading principal minors):
   - $\Delta_1 = 3 > 0$
   - $\Delta_2 = \det(Q) = (3)(3) - (2)(2) = 9 - 4 = 5 > 0$
3. Since all leading principal minors are strictly positive, $Q$ is **positive definite** (PD).

**Cross-check via eigenvalues:** $\operatorname{tr}(Q) = 6$, $\det(Q) = 5 \implies \lambda^2 - 6\lambda + 5 = (\lambda - 5)(\lambda - 1) = 0 \implies \lambda \in \{5, 1\}$, both strictly positive.
- Equivalently, completing the square: $q(x, y) = 2(x + y)^2 + x^2 + y^2 > 0$ for all $(x, y) \neq (0, 0)$.

**Why the other options are false:**
- **B** is false: both eigenvalues are strictly positive (no zero eigenvalue).
- **C** and **D** are false: $q(x, y)$ is strictly positive for every nonzero $(x, y)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always halve the cross-term coefficient ($2a_{12}xy$) when building the symmetric matrix $Q$, then check leading principal minors via Sylvester's criterion.
- **Concept Card:** [Card 14](../../../Flashcards/maths/card-14/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l06/README.md) • [All Maths PYQs](../README.md) • [Next →](../l08/README.md)
