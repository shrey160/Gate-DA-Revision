# C19: Lagrange Mean Value Theorem (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C19` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 18 — Rolle's, Lagrange & Cauchy Mean Value Theorems](../../../Flashcards/maths/card-18/README.md) |

## Question
For $f(x) = x^2$ on $[1, 3]$, find $c \in (1, 3)$ where $f'(c)$ equals the secant slope over $[1, 3]$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $2$

Since $f(x) = x^2$ is a polynomial, it is continuous on $[1, 3]$ and differentiable on $(1, 3)$, so Lagrange's Mean Value Theorem guarantees at least one $c \in (1, 3)$ such that:
$$f'(c) = \frac{f(3) - f(1)}{3 - 1}.$$

Compute the secant slope:
$$\frac{3^2 - 1^2}{3 - 1} = \frac{9 - 1}{2} = \frac{8}{2} = 4.$$

Set $f'(c) = 2c$ equal to $4$:
$$2c = 4 \implies c = 2.$$

Check: $c = 2 \in (1, 3)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For any quadratic function on $[a, b]$, the Lagrange MVT point is always the midpoint $c = \frac{a + b}{2}$.
- **Concept Card:** [Card 18](../../../Flashcards/maths/card-18/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c18/README.md) • [All Maths PYQs](../README.md) • [Next →](../c20/README.md)
