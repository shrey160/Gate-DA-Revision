# P14: Law of Total Variance (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P14` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
Let $X \sim \text{Bernoulli}(0.5)$. Given $X = 0$, $Y \sim \mathcal{N}(0, 1)$; given $X = 1$, $Y \sim \mathcal{N}(2, 1)$. Which statements are true?

- **A.** $E[Y] = 1$.
- **B.** $E[\operatorname{Var}(Y \mid X)] = 1$.
- **C.** $\operatorname{Var}(E[Y \mid X]) = 1$.
- **D.** $\operatorname{Var}(Y) = 2$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C, D**

- **A (True):** By the Tower Law, $E[Y] = E[E[Y \mid X]] = 0.5(0) + 0.5(2) = 1$.
- **B (True):** $\operatorname{Var}(Y \mid X = 0) = 1$ and $\operatorname{Var}(Y \mid X = 1) = 1$, so $\operatorname{Var}(Y \mid X) = 1$ always, hence $E[\operatorname{Var}(Y \mid X)] = 1$.
- **C (True):** The random variable $E[Y \mid X]$ takes values $0$ and $2$ with equal probability $0.5$ each, around its mean $1$:
  $$\operatorname{Var}(E[Y \mid X]) = 0.5(0 - 1)^2 + 0.5(2 - 1)^2 = \frac{1^2 + 1^2}{2} = 1$$
- **D (True):** By **Eve's Law (Law of Total Variance)**:
  $$\operatorname{Var}(Y) = E[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(E[Y \mid X]) = 1 + 1 = 2$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A mixture distribution's total variance equals the average within-component variance *plus* the variance between component means (Eve's Law).
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p13/README.md) • [All Maths PYQs](../README.md) • [Next →](../p15/README.md)
