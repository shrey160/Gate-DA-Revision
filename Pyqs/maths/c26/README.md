# C26: Limit via Taylor Expansion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C26` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Evaluate:
$$\lim_{x \to 0} \frac{e^x - 1 - x}{x^2}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1/2$ (or $0.5$)

**Method 1 (Taylor/Maclaurin expansion):**
Expand $e^x$ to order $x^2$:
$$e^x = 1 + x + \frac{x^2}{2!} + O(x^3).$$

Substitute into the numerator:
$$\frac{\left(1 + x + \frac{x^2}{2} + O(x^3)\right) - 1 - x}{x^2} = \frac{\frac{x^2}{2} + O(x^3)}{x^2} = \frac{1}{2} + O(x).$$

Taking the limit as $x \to 0$:
$$\lim_{x \to 0} \frac{e^x - 1 - x}{x^2} = \frac{1}{2}.$$

**Method 2 (L'Hôpital's Rule twice):**
$$\lim_{x \to 0} \frac{e^x - 1 - x}{x^2} = \lim_{x \to 0} \frac{e^x - 1}{2x} = \lim_{x \to 0} \frac{e^x}{2} = \frac{1}{2}.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Taylor expansion handles $\frac{0}{0}$ limits with canceled lower-order terms in one line—expand to the same degree as the denominator ($x^2$).
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c25/README.md) • [All Maths PYQs](../README.md) • [Next →](../c27/README.md)
