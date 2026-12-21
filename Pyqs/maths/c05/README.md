# C05: Trigonometric Limit (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C05` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
Using radians, evaluate:
$$\lim_{x \to 0} \frac{\sin(3x)}{x}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $3$

**Method 1 (Standard limit):**
Multiply and divide by $3$ and set $u = 3x$ (so $u \to 0$ as $x \to 0$):
$$\lim_{x \to 0} \frac{\sin(3x)}{x} = 3 \cdot \lim_{x \to 0} \frac{\sin(3x)}{3x} = 3 \cdot \lim_{u \to 0} \frac{\sin u}{u} = 3 \times 1 = 3.$$

**Method 2 (L'Hôpital's Rule):**
The limit has indeterminate form $\frac{0}{0}$:
$$\lim_{x \to 0} \frac{3\cos(3x)}{1} = 3\cos(0) = 3.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Memorize $\lim_{x \to 0} \frac{\sin(kx)}{x} = k$ (strictly in **radians**).
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c04/README.md) • [All Maths PYQs](../README.md) • [Next →](../c06/README.md)
