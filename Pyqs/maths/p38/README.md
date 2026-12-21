# P38: Chi-Square Goodness-of-Fit (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P38` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)](../../../Flashcards/maths/card-08/README.md) |

## Question
A die is rolled $60$ times with observed counts $8, 12, 9, 11, 10, 10$. Under $H_0$ (fair die), compute the Pearson $\chi^2$ statistic to $3$ decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.000`

Under $H_0$ (fair die), each of the $k = 6$ faces has expected count:
$$E_i = \frac{60}{6} = 10$$

Compute $(O_i - E_i)^2$ for each face:
- $(8 - 10)^2 = 4$
- $(12 - 10)^2 = 4$
- $(9 - 10)^2 = 1$
- $(11 - 10)^2 = 1$
- $(10 - 10)^2 = 0$
- $(10 - 10)^2 = 0$

Sum and divide by $E_i = 10$:
$$\chi^2 = \sum_{i=1}^6 \frac{(O_i - E_i)^2}{E_i} = \frac{4 + 4 + 1 + 1 + 0 + 0}{10} = \frac{10}{10} = 1.000$$

*(With $\text{df} = k - 1 = 5$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always divide each squared difference $(O_i - E_i)^2$ by the **expected** count $E_i$, never the observed count $O_i$.
- **Concept Card:** [Card 08](../../../Flashcards/maths/card-08/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p37/README.md) • [All Maths PYQs](../README.md) • [Next →](../p39/README.md)
