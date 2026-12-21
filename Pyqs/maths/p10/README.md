# P10: PMF and CDF (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P10` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 04 — PMF, PDF, CDF, Expectation & Variance](../../../Flashcards/maths/card-04/README.md) |

## Question
A discrete RV $X$ has $P(X = 0) = 0.2$, $P(X = 1) = 0.5$, $P(X = 2) = 0.3$. Find $F(1.5) = P(X \le 1.5)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.7`

The cumulative distribution function (CDF) accumulates all probability mass at or below $1.5$:
$$F(1.5) = P(X \le 1.5) = \sum_{x \le 1.5} P(X = x) = P(X = 0) + P(X = 1) = 0.2 + 0.5 = 0.7$$

*(Notice $P(X = 2) = 0.3$ is excluded because $2 > 1.5$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A discrete CDF is a right-continuous step function—at non-integer points like $1.5$, it equals the CDF at the largest support point $\le 1.5$.
- **Concept Card:** [Card 04](../../../Flashcards/maths/card-04/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p09/README.md) • [All Maths PYQs](../README.md) • [Next →](../p11/README.md)
