# P33: Confidence Interval (Known $\sigma$) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P33` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
A normal population has known $\sigma = 10$. A sample of size $25$ has mean $40$. Find the lower endpoint of the two-sided $95\%$ $z$ CI ($z_{0.975} = 1.96$).

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `36.08`

Since $\sigma$ is known and the population is normal, use the $z$-interval $\bar{x} \pm z_{0.975}\dfrac{\sigma}{\sqrt{n}}$:
- **Standard error:** $\text{SE} = \dfrac{10}{\sqrt{25}} = \dfrac{10}{5} = 2$
- **Margin of error:** $\text{ME} = 1.96 \times 2 = 3.92$
- **Lower endpoint:**
  $$40 - 3.92 = 36.08$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A two-sided $95\%$ CI puts $\alpha/2 = 0.025$ in each tail, so use $z_{0.975} = 1.96$ (not $z_{0.95} = 1.645$).
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p32/README.md) • [All Maths PYQs](../README.md) • [Next →](../p34/README.md)
