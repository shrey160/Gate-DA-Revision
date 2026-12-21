# L28: Unique Solution Condition (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L28` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 13 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
For what real values of $a$ does $x + y + z = 1$, $x + 2y + 3z = 2$, $2x + 3y + az = 3$ have a unique solution?

- **A.** $a \neq 4$
- **B.** $a \neq 5$
- **C.** $a = 4$ only
- **D.** Every real $a$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** ($a \neq 4$)

A square system $A\mathbf{x} = \mathbf{b}$ has a **unique solution** if and only if $\det(A) \neq 0$ (equivalently, $A$ is invertible).

1. Form the coefficient matrix:
   $$A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 2 & 3 & a \end{bmatrix}$$
2. Compute $\det(A)$ by expanding along Row 1:
   $$\det(A) = 1\begin{vmatrix} 2 & 3 \\ 3 & a \end{vmatrix} - 1\begin{vmatrix} 1 & 3 \\ 2 & a \end{vmatrix} + 1\begin{vmatrix} 1 & 2 \\ 2 & 3 \end{vmatrix}$$
   $$= (2a - 9) - (a - 6) + (3 - 4)$$
   $$= 2a - 9 - a + 6 - 1 = a - 4$$
3. Require $\det(A) \neq 0$:
   $$a - 4 \neq 0 \implies a \neq 4$$

*(Notice that when $a = 4$, Row 3 $=$ Row 1 $+$ Row 2 and RHS $3 = 1 + 2$, so the system has infinitely many solutions.)*

**Why the other options are false:**
- **B** ($a \neq 5$): misses $a = 4$, which is singular.
- **C** ($a = 4$ only): gives infinitely many solutions, not a unique solution.
- **D** (every real $a$): fails at $a = 4$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A square linear system $A\mathbf{x} = \mathbf{b}$ has a unique solution $\iff \det(A) \neq 0$, regardless of the right-hand side $\mathbf{b}$.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l27/README.md) • [All Maths PYQs](../README.md) • [Next →](../l29/README.md)
