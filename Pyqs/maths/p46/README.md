# P46: CLT Conditions (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P46` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
Let $X_i$ be i.i.d. with mean $\mu$ and $0 < \sigma^2 < \infty$. Which statements are correct?

- **A.** $\sqrt{n}(\bar{X} - \mu)/\sigma$ converges in distribution to $\mathcal{N}(0, 1)$.
- **B.** Each $X_i$ becomes normal as $n$ increases.
- **C.** $\operatorname{Var}(\bar{X}) = \sigma^2 / n$ for every $n \ge 1$.
- **D.** If $X_i$ are normal, $\bar{X}$ is exactly normal for every $n \ge 1$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (True):** This is the exact statement of the classical (Lindeberg–Lévy) Central Limit Theorem for i.i.d. random variables with finite positive variance.
- **B (False):** The distribution of each individual $X_i$ never changes with $n$; only the *standardized sum / sample mean* converges in distribution to $\mathcal{N}(0, 1)$.
- **C (True):** By independence and identical distribution, $\operatorname{Var}\!\left(\frac{1}{n}\sum_{i=1}^n X_i\right) = \frac{1}{n^2}\sum_{i=1}^n \sigma^2 = \frac{\sigma^2}{n}$ holds *exactly* for every $n \ge 1$ (no large-$n$ assumption needed).
- **D (True):** Linear combinations of independent normal random variables are *exactly* normal for every $n \ge 1$, so $\bar{X} \sim \mathcal{N}(\mu, \sigma^2/n)$ exactly.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** CLT makes the standardized *sample mean* $\bar{X}$ asymptotically normal—it does *not* change the distribution of individual observations $X_i$.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p45/README.md) • [All Maths PYQs](../README.md) • [Next →](../l01/README.md)
