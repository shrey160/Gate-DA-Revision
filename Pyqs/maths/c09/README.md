# C09: Continuity at a Point (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C09` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Define $f(x) = \dfrac{e^x - 1}{x}$ for $x \neq 0$ and $f(0) = a$. What value of $a$ makes $f$ continuous at $0$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1$

For $f$ to be continuous at $x = 0$, we need:
$$f(0) = \lim_{x \to 0} f(x) = \lim_{x \to 0} \frac{e^x - 1}{x}.$$

Evaluate the limit using the standard limit (or Maclaurin series $e^x = 1 + x + \frac{x^2}{2!} + \cdots$, or L'Hôpital's Rule):
$$\lim_{x \to 0} \frac{e^x - 1}{x} = \lim_{x \to 0} \frac{e^x}{1} = e^0 = 1.$$

Setting $a = f(0) = 1$ removes the discontinuity and makes $f$ continuous at $0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A removable discontinuity at $x_0$ is fixed by defining $f(x_0) = \lim_{x \to x_0} f(x)$; here the standard limit is $\lim_{x \to 0} \frac{e^x - 1}{x} = 1$.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c08/README.md) • [All Maths PYQs](../README.md) • [Next →](../c10/README.md)
