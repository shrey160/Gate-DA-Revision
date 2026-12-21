# P12: Conditional PDF (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P12` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
Joint density of $(X, Y)$ is $f(x, y) = 2$ on $0 < y < x < 1$ ($0$ otherwise). Find the conditional density $f_{Y \mid X}(0.25 \mid 0.5)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

1. **Find the marginal density $f_X(x)$:** For a fixed $x \in (0, 1)$, $y$ ranges over $(0, x)$:
   $$f_X(x) = \int_0^x 2\,dy = 2x, \qquad 0 < x < 1$$
2. **Compute the conditional density $f_{Y \mid X}(y \mid x)$:**
   $$f_{Y \mid X}(y \mid x) = \frac{f(x, y)}{f_X(x)} = \frac{2}{2x} = \frac{1}{x}, \qquad 0 < y < x$$
   *(So $Y \mid X = x \sim \text{Uniform}(0, x)$.)*
3. **Evaluate at $x = 0.5, y = 0.25$:** Check support: $0 < 0.25 < 0.5 < 1$ holds. Thus:
   $$f_{Y \mid X}(0.25 \mid 0.5) = \frac{1}{0.5} = 2$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A density value *can* exceed $1$ (here $2$); what must equal $1$ is the integral $\int_0^{0.5} 2\,dy = 1$.
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p11/README.md) • [All Maths PYQs](../README.md) • [Next →](../p13/README.md)
