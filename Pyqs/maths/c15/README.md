# C15: Product Rule (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C15` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
For $f(x) = (x^2 + 1) \cdot \ln(x)$ on $x > 0$, calculate $f'(1)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $2$

Apply the product rule $(uv)' = u'v + uv'$ with $u = x^2 + 1$ and $v = \ln(x)$:
$$f'(x) = (2x) \cdot \ln(x) + (x^2 + 1) \cdot \frac{1}{x} = 2x \ln(x) + \frac{x^2 + 1}{x}.$$

Evaluate at $x = 1$ (remembering $\ln 1 = 0$):
$$f'(1) = 2(1)\ln(1) + \frac{1^2 + 1}{1} = 0 + \frac{2}{1} = 2.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never differentiate a product term-by-term; apply $(uv)' = u'v + uv'$ and substitute $x = 1$ cleanly using $\ln(1) = 0$.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c14/README.md) • [All Maths PYQs](../README.md) • [Next →](../c16/README.md)
