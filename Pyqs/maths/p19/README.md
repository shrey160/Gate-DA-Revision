# P19: Covariance & Correlation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P19` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
For paired values $(X, Y) = (1, 2), (2, 4), (3, 6)$, find the correlation coefficient.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

Observe that $Y = 2X$ holds exactly for every pair, with a strictly positive slope $a = +2 > 0$.

For any exact linear relationship $Y = aX + b$ with $a \neq 0$:
$$\rho(X, Y) = \frac{\operatorname{Cov}(X, aX + b)}{\sigma_X \sigma_{aX+b}} = \frac{a\operatorname{Var}(X)}{|a|\operatorname{Var}(X)} = \operatorname{sgn}(a) = +1$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Pearson correlation depends only on the *sign* of the slope for exact linear relationships—never on its magnitude ($+2$ gives $\rho = 1$, not $2$).
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p18/README.md) • [All Maths PYQs](../README.md) • [Next →](../p20/README.md)
