# P18: Population Variance (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P18` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 04 — PMF, PDF, CDF, Expectation & Variance](../../../Flashcards/maths/card-04/README.md) |

## Question
The population consists of the five values $1, 3, 5, 7, 9$. Find its population variance.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

1. **Population mean:**
   $$\mu = \frac{1 + 3 + 5 + 7 + 9}{5} = \frac{25}{5} = 5$$
2. **Squared deviations:**
   $$(1-5)^2 = 16, \quad (3-5)^2 = 4, \quad (5-5)^2 = 0, \quad (7-5)^2 = 4, \quad (9-5)^2 = 16$$
   $$\sum (x_i - \mu)^2 = 16 + 4 + 0 + 4 + 16 = 40$$
3. **Population variance (divide by $N = 5$):**
   $$\sigma^2 = \frac{40}{5} = 8$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because the question explicitly specifies *population*, divide by $N = 5$ (not $n - 1 = 4$, which would give $10$).
- **Concept Card:** [Card 04](../../../Flashcards/maths/card-04/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p17/README.md) • [All Maths PYQs](../README.md) • [Next →](../p19/README.md)
