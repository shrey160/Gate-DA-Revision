# C03: Removable-Discontinuity Limit (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C03` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
Evaluate:
$$\lim_{x \to 2} \frac{x^2 - 4}{x - 2}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $4$

Direct substitution at $x = 2$ gives the indeterminate form $\frac{0}{0}$.

**Method 1 (Factoring):**
For $x \neq 2$, cancel the common factor $(x - 2)$:
$$\frac{x^2 - 4}{x - 2} = \frac{(x - 2)(x + 2)}{x - 2} = x + 2.$$
Taking the limit as $x \to 2$:
$$\lim_{x \to 2} (x + 2) = 2 + 2 = 4.$$

**Method 2 (L'Hôpital's Rule):**
Since the limit is $\frac{0}{0}$:
$$\lim_{x \to 2} \frac{\frac{d}{dx}(x^2 - 4)}{\frac{d}{dx}(x - 2)} = \lim_{x \to 2} \frac{2x}{1} = 4.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A limit as $x \to a$ depends only on values near $a$ with $x \neq a$, so canceling $(x - a)$ removes the hole discontinuity without affecting the limit.
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c02/README.md) • [All Maths PYQs](../README.md) • [Next →](../c04/README.md)
