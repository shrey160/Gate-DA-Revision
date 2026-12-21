# P28: Student t Statistic (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P28` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 07 — Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals](../../../Flashcards/maths/card-07/README.md) |

## Question
An i.i.d. sample of size $n = 9$ from a normal population has sample mean $12$ and sample SD $s = 3$. Compute $t = \dfrac{\bar{x} - 10}{s / \sqrt{n}}$ for $H_0: \mu = 10$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

1. **Standard error of the mean:**
   $$\text{SE} = \frac{s}{\sqrt{n}} = \frac{3}{\sqrt{9}} = \frac{3}{3} = 1$$
2. **Test statistic:**
   $$t = \frac{\bar{x} - \mu_0}{\text{SE}} = \frac{12 - 10}{1} = 2$$

Under $H_0$, this statistic follows a Student $t$ distribution with $\text{df} = n - 1 = 8$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $s/\sqrt{n}$ (not $s/n$ and not $s/\sqrt{n-1}$) as the denominator of the one-sample $t$ statistic.
- **Concept Card:** [Card 07](../../../Flashcards/maths/card-07/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p27/README.md) • [All Maths PYQs](../README.md) • [Next →](../p29/README.md)
