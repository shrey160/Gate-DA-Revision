# P35: Wald CI for Proportion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P35` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An i.i.d. sample of $100$ Bernoulli trials has $60$ successes. Using the Wald normal CI with $z_{0.975} = 1.96$, find the lower endpoint of the $95\%$ CI (round to $3$ decimals).

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.504`

1. **Sample proportion:**
   $$\hat{p} = \frac{60}{100} = 0.6$$
2. **Wald standard error:**
   $$\text{SE} = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} = \sqrt{\frac{0.6 \times 0.4}{100}} = \sqrt{0.0024} \approx 0.04899$$
3. **Lower endpoint:**
   $$\hat{p} - z_{0.975}\cdot\text{SE} = 0.6 - 1.96(0.04899) = 0.6 - 0.09602 = 0.50398 \approx 0.504$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Wald proportion CI uses $\sqrt{\hat{p}(1 - \hat{p})/n}$ — remember to divide by $n$ *inside* the square root.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p34/README.md) • [All Maths PYQs](../README.md) • [Next →](../p36/README.md)
