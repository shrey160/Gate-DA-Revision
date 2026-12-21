# P24: Exponential Distribution (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P24` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$X \sim \text{Exponential}(\lambda = 0.5\text{ per hour})$. Find $P(X > 3)$ rounded to $3$ decimal places.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.223`

The survival function of $\text{Exponential}(\lambda)$ is:
$$P(X > t) = \int_t^\infty \lambda e^{-\lambda x}\,dx = e^{-\lambda t}$$

Substituting $\lambda = 0.5$ and $t = 3$:
$$P(X > 3) = e^{-0.5 \times 3} = e^{-1.5} \approx 0.22313 \approx 0.223$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $e^{-\lambda t}$ directly for the upper tail $P(X > t)$—do not confuse the rate parameterization $\lambda$ with the mean $1/\lambda$.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p23/README.md) • [All Maths PYQs](../README.md) • [Next →](../p25/README.md)
