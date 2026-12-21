# P20: Covariance & Variance of Sums (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P20` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
$X$ and $Y$ have finite variances. Which statements are always true?

- **A.** $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$.
- **B.** $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\operatorname{Cov}(X, Y)$.
- **C.** If $X$ and $Y$ are independent, $\operatorname{Cov}(X, Y) = 0$.
- **D.** If $\operatorname{Cov}(X, Y) = 0$, $X$ and $Y$ must be independent.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

- **A (True):** Symmetry: $E[(X - \mu_X)(Y - \mu_Y)] = E[(Y - \mu_Y)(X - \mu_X)]$.
- **B (True):** Standard bilinear expansion of $\operatorname{Var}(X + Y) = \operatorname{Cov}(X+Y, X+Y)$.
- **C (True):** Independence implies $E[XY] = E[X]E[Y]$, so $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y] = 0$.
- **D (False):** Zero covariance only means no *linear* association. Counterexample: let $X \sim \text{Uniform}\{-1, 0, 1\}$ and $Y = X^2$. Then $E[X] = 0$ and $E[XY] = E[X^3] = 0$, so $\operatorname{Cov}(X, Y) = 0$, yet $Y$ is completely determined by $X$ (strongly dependent).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Independent $\implies$ uncorrelated, but uncorrelated $\not\implies$ independent in general (exception: jointly Gaussian RVs).
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p19/README.md) • [All Maths PYQs](../README.md) • [Next →](../p21/README.md)
