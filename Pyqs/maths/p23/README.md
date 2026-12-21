# P23: Discrete Uniform Distribution (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P23` |
| **Type** | `MSQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$X$ is uniformly distributed on $\{1, 2, 3, 4\}$. Which statements are true?

- **A.** $E[X] = 2.5$.
- **B.** $\operatorname{Var}(X) = 1.25$.
- **C.** $P(X \text{ is even}) = 1/2$.
- **D.** $P(X \le 2) = 1/4$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

For $X \sim \text{Discrete Uniform}\{1, \dots, n\}$ with $n = 4$:
- **A (True):** $E[X] = \dfrac{1 + 4}{2} = 2.5$.
- **B (True):** $\operatorname{Var}(X) = \dfrac{n^2 - 1}{12} = \dfrac{4^2 - 1}{12} = \dfrac{15}{12} = 1.25$.
- **C (True):** Even outcomes are $\{2, 4\}$, so $P(X \text{ is even}) = 2/4 = 1/2$.
- **D (False):** Outcomes $\le 2$ are $\{1, 2\}$, so $P(X \le 2) = 2/4 = 1/2 \neq 1/4$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Discrete uniform variance is $\frac{n^2 - 1}{12}$ (not the continuous $\frac{(b - a)^2}{12}$).
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p22/README.md) • [All Maths PYQs](../README.md) • [Next →](../p24/README.md)
