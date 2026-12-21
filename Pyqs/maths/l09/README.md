# L09: Linear Systems Consistency (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L09` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 11 — Systems of Linear Equations (Ax = b) & LU Decomposition](../../../Flashcards/maths/card-11/README.md) |

## Question
When is the system $x + y + z = 1$, $2x + 3y + 4z = 3$, $3x + 4y + (a+3)z = b$ inconsistent?

- **A.** $a = 2$ and $b = 4$
- **B.** $a = 2$ and $b \neq 4$
- **C.** $a \neq 2$ for every $b$
- **D.** $a = 2$ for every $b$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** ($a = 2$ and $b \neq 4$)

Write the augmented matrix $[A \mid \mathbf{b}]$ and perform row reduction:
$$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 1 \\ 2 & 3 & 4 & 3 \\ 3 & 4 & a+3 & b \end{array}\right]$$

1. Eliminate $x$ from rows 2 and 3 ($R_2 \leftarrow R_2 - 2R_1$, $R_3 \leftarrow R_3 - 3R_1$):
   $$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 1 \\ 0 & 1 & 2 & 1 \\ 0 & 1 & a & b-3 \end{array}\right]$$
2. Eliminate $y$ from row 3 ($R_3 \leftarrow R_3 - R_2$):
   $$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 1 \\ 0 & 1 & 2 & 1 \\ 0 & 0 & a-2 & b-4 \end{array}\right]$$

The last row represents $(a - 2)z = b - 4$:
- If $a \neq 2$: unique solution ($\operatorname{rank}(A) = \operatorname{rank}([A \mid \mathbf{b}]) = 3$).
- If $a = 2$ and $b = 4$: infinitely many solutions ($0 = 0$, both ranks $= 2$).
- If $a = 2$ and $b \neq 4$: **inconsistent** ($0 = \text{nonzero}$, $\operatorname{rank}(A) = 2 < \operatorname{rank}([A \mid \mathbf{b}]) = 3$).

**Why the other options are false:**
- **A** gives infinitely many solutions, not inconsistency.
- **C** always yields a unique solution.
- **D** fails when $b = 4$ (consistent with infinitely many solutions).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A system $A\mathbf{x} = \mathbf{b}$ is inconsistent iff row reduction yields a contradiction $[0\; 0\; \cdots\; 0 \mid c]$ with $c \neq 0$, i.e., $\operatorname{rank}(A) < \operatorname{rank}([A \mid \mathbf{b}])$.
- **Concept Card:** [Card 11](../../../Flashcards/maths/card-11/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l08/README.md) • [All Maths PYQs](../README.md) • [Next →](../l10/README.md)
