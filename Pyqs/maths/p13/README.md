# P13: Law of Total Expectation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P13` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
$X$ takes values $0$ and $1$ with equal probability. Given $X = 0$, $E[Y \mid X] = 2$; given $X = 1$, $E[Y \mid X] = 7$. Find $E[Y]$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4.5`

By the **Law of Total Expectation (Tower Law)**:
$$E[Y] = E\big[E[Y \mid X]\big] = E[Y \mid X = 0]P(X = 0) + E[Y \mid X = 1]P(X = 1)$$
$$= 2(0.5) + 7(0.5) = 1 + 3.5 = 4.5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Tower Law $E[Y] = E[E[Y \mid X]]$ simply takes the probability-weighted average of the conditional expectations.
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p12/README.md) • [All Maths PYQs](../README.md) • [Next →](../p14/README.md)
