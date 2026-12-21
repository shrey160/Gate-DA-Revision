# P37: One-Sample t Test (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P37` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
An i.i.d. sample of size $n = 25$ from a normal population has $\bar{x} = 10$ and $s = 5$. For $H_0: \mu = 8$ vs $H_1: \mu > 8$, compute the $t$ statistic.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

1. **Standard error:**
   $$\text{SE} = \frac{s}{\sqrt{n}} = \frac{5}{\sqrt{25}} = \frac{5}{5} = 1$$
2. **Test statistic:**
   $$t = \frac{\bar{x} - \mu_0}{\text{SE}} = \frac{10 - 8}{1} = 2$$

*(Since $2 > t_{0.95, 24} = 1.711$, we would reject $H_0$ at $\alpha = 0.05$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\text{df} = n - 1 = 24$ when comparing the observed $t$ statistic against the critical value.
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p36/README.md) • [All Maths PYQs](../README.md) • [Next →](../p38/README.md)
