# C08: Cosine Limit (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C08` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
Using radians, evaluate:
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2}$$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1/2$ (or $0.5$)

Direct substitution gives $\frac{0}{0}$.

**Method 1 (Taylor expansion):**
Using $\cos x = 1 - \frac{x^2}{2!} + O(x^4)$:
$$\lim_{x \to 0} \frac{1 - \left(1 - \frac{x^2}{2} + O(x^4)\right)}{x^2} = \lim_{x \to 0} \left(\frac{1}{2} + O(x^2)\right) = \frac{1}{2}.$$

**Method 2 (Half-angle identity):**
Using $1 - \cos x = 2\sin^2(x/2)$:
$$\lim_{x \to 0} \frac{2\sin^2(x/2)}{x^2} = \frac{1}{2} \lim_{x \to 0} \left(\frac{\sin(x/2)}{x/2}\right)^2 = \frac{1}{2} \cdot 1^2 = \frac{1}{2}.$$

**Method 3 (L'Hôpital's Rule applied twice):**
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{\sin x}{2x} = \lim_{x \to 0} \frac{\cos x}{2} = \frac{1}{2}.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}$ is a core standard limit; don't confuse it with $\lim_{x \to 0} \frac{1 - \cos x}{x} = 0$.
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c07/README.md) • [All Maths PYQs](../README.md) • [Next →](../c09/README.md)
