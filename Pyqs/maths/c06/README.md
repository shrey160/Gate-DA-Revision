# C06: Logarithmic Limit (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C06` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
Evaluate:
$$\lim_{x \to 0} \frac{\ln(1 + 2x)}{x}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $2$

Direct substitution yields $\frac{\ln 1}{0} = \frac{0}{0}$.

**Method 1 (Standard limit with substitution):**
Let $u = 2x$, so $u \to 0$ as $x \to 0$:
$$\lim_{x \to 0} \frac{\ln(1 + 2x)}{x} = 2 \cdot \lim_{u \to 0} \frac{\ln(1 + u)}{u} = 2 \times 1 = 2.$$

**Method 2 (L'Hôpital's Rule):**
$$\lim_{x \to 0} \frac{\frac{d}{dx}\ln(1 + 2x)}{\frac{d}{dx}x} = \lim_{x \to 0} \frac{\frac{2}{1 + 2x}}{1} = \frac{2}{1} = 2.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use the standard identity $\lim_{x \to 0} \frac{\ln(1 + kx)}{x} = k$ (for natural log $\ln$).
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c05/README.md) • [All Maths PYQs](../README.md) • [Next →](../c07/README.md)
