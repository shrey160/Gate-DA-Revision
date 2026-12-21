# C01: Function Domain (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C01` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
What is the real domain of $f(x) = \dfrac{\ln(x - 1)}{x - 3}$?

- **A.** $(1, \infty)$
- **B.** $(1, 3) \cup (3, \infty)$
- **C.** $[1, 3) \cup (3, \infty)$
- **D.** $\mathbb{R} \setminus \{1, 3\}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — $(1, 3) \cup (3, \infty)$

For $f(x)$ to be a well-defined real number, two conditions must hold simultaneously:
1. **Logarithm argument must be strictly positive:**
   $$x - 1 > 0 \implies x > 1$$
2. **Denominator must be nonzero:**
   $$x - 3 \neq 0 \implies x \neq 3$$

Intersecting both conditions gives:
$$\text{Domain}(f) = (1, \infty) \setminus \{3\} = (1, 3) \cup (3, \infty).$$

**Why the other options are false:**
- **A** fails to exclude $x = 3$, where the denominator vanishes.
- **C** wrongly includes $x = 1$, where $\ln(0)$ is undefined in $\mathbb{R}$.
- **D** includes values $x < 1$, where $\ln(x - 1)$ is not a real number.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always intersect *every* domain restriction—logarithms require strictly positive arguments ($> 0$, not $\ge 0$), and denominators cannot be zero.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l40/README.md) • [All Maths PYQs](../README.md) • [Next →](../c02/README.md)
