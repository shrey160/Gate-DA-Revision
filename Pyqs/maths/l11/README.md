# L11: Determinant Scaling (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L11` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
If $A$ is an invertible $3 \times 3$ matrix with $\det(A) = 2$, what is $\det(2A^{-1})$?

- **A.** $1/4$
- **B.** $2$
- **C.** $4$
- **D.** $8$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** ($4$)

For an $n \times n$ matrix $M$ and scalar $c$, $\det(cM) = c^n \det(M)$.

1. Here $n = 3$, $c = 2$, and $M = A^{-1}$:
   $$\det(2A^{-1}) = 2^3 \det(A^{-1})$$
2. Using $\det(A^{-1}) = \frac{1}{\det(A)}$:
   $$\det(2A^{-1}) = 8 \cdot \frac{1}{2} = 4$$

**Why the other options are false:**
- **A** ($1/4$) inverts the $2^3$ factor by mistake: $1/(2^3 \cdot 2)$ would be $1/16$, or $1/4 = 1/2^2$.
- **B** ($2$) forgets the power $n = 3$ and wrongly computes $2 \cdot \det(A^{-1}) = 2/2 = 1$, or confuses scaling with $\det(A) = 2$.
- **D** ($8$) forgets to divide by $\det(A) = 2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Scaling an $n \times n$ matrix by $c$ scales its determinant by $c^n$, not $c$.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l10/README.md) • [All Maths PYQs](../README.md) • [Next →](../l12/README.md)
