# P31: Central Limit Theorem (Mean) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P31` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An i.i.d. population has $\mu = 50$ and $\sigma = 12$. For $n = 36$, using CLT and $\Phi(1) = 0.8413$, approximate $P(\bar{X} \le 52)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.8413`

By the Central Limit Theorem, $\bar{X} \approx \mathcal{N}(\mu, \sigma^2/n)$:
- **Standard error:** $\text{SE} = \dfrac{\sigma}{\sqrt{n}} = \dfrac{12}{\sqrt{36}} = \dfrac{12}{6} = 2$
- **Standardize:**
  $$z = \frac{52 - 50}{2} = 1$$

Therefore:
$$P(\bar{X} \le 52) \approx P(Z \le 1) = \Phi(1) = 0.8413$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For the sample *mean* $\bar{X}$, divide $\sigma$ by $\sqrt{n}$—do not use $\sigma$ directly.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p30/README.md) • [All Maths PYQs](../README.md) • [Next →](../p32/README.md)
