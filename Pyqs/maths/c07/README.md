# C07: Limit at Infinity (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C07` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
Evaluate:
$$\lim_{x \to +\infty} \frac{3x^2 - x + 1}{2x^2 + 5}$$

- **A.** $0$
- **B.** $1$
- **C.** $3/2$
- **D.** $+\infty$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** C — $3/2$

This is a rational function whose numerator and denominator both have degree $2$ (yielding $\frac{\infty}{\infty}$). Divide both numerator and denominator by the highest power of $x$, which is $x^2$:
$$\lim_{x \to +\infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{2 + \frac{5}{x^2}} = \frac{3 - 0 + 0}{2 + 0} = \frac{3}{2}.$$

**Why the other options are false:**
- **A** ($0$) would occur only if the degree of the numerator were strictly smaller than that of the denominator.
- **B** ($1$) ignores the leading coefficients $3$ and $2$.
- **D** ($+\infty$) would occur only if the degree of the numerator were strictly larger than that of the denominator.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For rational functions as $x \to \pm\infty$ with equal numerator and denominator degrees, the limit equals the ratio of their leading coefficients.
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c06/README.md) • [All Maths PYQs](../README.md) • [Next →](../c08/README.md)
