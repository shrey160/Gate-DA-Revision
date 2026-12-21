# C16: Logarithmic Differentiation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C16` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
For $f(x) = x^x$ on $x > 0$, calculate $f'(1)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1$

Since both base and exponent depend on $x$, take the natural logarithm of both sides (valid for $x > 0$):
$$\ln f(x) = x \ln x.$$

Differentiate both sides with respect to $x$ using the chain rule and product rule:
$$\frac{f'(x)}{f(x)} = 1 \cdot \ln x + x \cdot \frac{1}{x} = \ln x + 1.$$

Multiply both sides by $f(x) = x^x$:
$$f'(x) = x^x (\ln x + 1).$$

Evaluate at $x = 1$:
$$f'(1) = 1^1 (\ln 1 + 1) = 1 \cdot (0 + 1) = 1.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Do not misuse the power rule ($x \cdot x^{x-1}$) or exponential rule ($x^x \ln x$) alone—$(x^x)' = x^x(\ln x + 1)$ combines both.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c15/README.md) • [All Maths PYQs](../README.md) • [Next →](../c17/README.md)
