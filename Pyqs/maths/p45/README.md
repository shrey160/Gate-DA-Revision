# P45: Confidence Interval for Variance (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P45` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An i.i.d. sample of size $6$ from a normal population has $s^2 = 4$. Using $\chi^2_5$ quantiles $q_{0.025} = 0.831$ and $q_{0.975} = 12.833$, find the upper endpoint of the $95\%$ CI for $\sigma^2$ ($2$ decimals).

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `24.07`

Starting from the pivotal quantity $\dfrac{(n - 1)s^2}{\sigma^2} \sim \chi^2_{n-1}$:
$$P\!\left(q_{0.025} \le \frac{(n - 1)s^2}{\sigma^2} \le q_{0.975}\right) = 0.95$$

Solving for $\sigma^2$ **reverses the inequality** (and swaps the quantiles):
$$\sigma^2 \in \left[\frac{(n - 1)s^2}{q_{0.975}},\; \frac{(n - 1)s^2}{q_{0.025}}\right]$$

For the **upper endpoint**, divide $(n - 1)s^2$ by the **lower** quantile $q_{0.025}$:
$$\text{Upper} = \frac{(6 - 1) \times 4}{0.831} = \frac{20}{0.831} = 24.06738\ldots \approx 24.07$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always divide by the *smaller* $\chi^2$ quantile ($q_{0.025}$) for the *upper* CI endpoint, and the *larger* quantile ($q_{0.975}$) for the *lower* endpoint.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p44/README.md) • [All Maths PYQs](../README.md) • [Next →](../p46/README.md)
