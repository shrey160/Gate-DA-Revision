# P21: Binomial Distribution (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P21` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
A fair coin is tossed $5$ times. Find the probability of exactly $2$ heads.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.3125`

Let $X \sim \text{Binomial}(n = 5, p = 0.5)$ denote the number of heads:
$$P(X = 2) = \binom{5}{2}(0.5)^2(0.5)^3 = \frac{10}{32} = \frac{5}{16} = 0.3125$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Multiply by $\binom{5}{2} = 10$ to count all orderings of $2$ heads and $3$ tails.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p20/README.md) • [All Maths PYQs](../README.md) • [Next →](../p22/README.md)
