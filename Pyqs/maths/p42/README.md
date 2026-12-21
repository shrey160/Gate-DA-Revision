# P42: Conditional Expectation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P42` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
Joint density $f(x, y) = 2$ for $0 < x < y < 1$ ($0$ elsewhere). Find $E[X \mid Y = 0.6]$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.3`

1. **Marginal density $f_Y(y)$:** For fixed $y \in (0, 1)$, $x$ ranges over $(0, y)$:
   $$f_Y(y) = \int_0^y 2\,dx = 2y, \qquad 0 < y < 1$$
2. **Conditional density $f_{X \mid Y}(x \mid y)$:**
   $$f_{X \mid Y}(x \mid y) = \frac{f(x, y)}{f_Y(y)} = \frac{2}{2y} = \frac{1}{y}, \qquad 0 < x < y$$
   Thus $X \mid Y = y \sim \text{Uniform}(0, y)$.
3. **Conditional expectation:**
   $$E[X \mid Y = y] = \frac{y}{2} \implies E[X \mid Y = 0.6] = \frac{0.6}{2} = 0.3$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A constant joint density over a triangle gives uniform conditional slices — read the slice bounds carefully ($0 < x < y$ gives $\text{Uniform}(0, y)$).
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p41/README.md) • [All Maths PYQs](../README.md) • [Next →](../p43/README.md)
