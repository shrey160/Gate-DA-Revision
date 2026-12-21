# P26: Normal Distribution (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P26` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$X \sim \mathcal{N}(\mu = 10, \sigma = 2)$. Find $P(X \le 14)$, given $\Phi(2) = 0.9772$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.9772`

Standardize $X$ to $Z = \dfrac{X - \mu}{\sigma} \sim \mathcal{N}(0, 1)$:
$$Z = \frac{14 - 10}{2} = \frac{4}{2} = 2$$

Therefore:
$$P(X \le 14) = P(Z \le 2) = \Phi(2) = 0.9772$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether the second parameter is given as $\sigma$ (standard deviation, here $2$) or $\sigma^2$ (variance) before dividing.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p25/README.md) • [All Maths PYQs](../README.md) • [Next →](../p27/README.md)
