# C21: Maclaurin Coefficient (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C21` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
What is the coefficient of $x^3$ in the Maclaurin expansion of $e^{2x}$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $4/3$ (or $\approx 1.333$)

Start from the standard Maclaurin series of $e^u$:
$$e^u = \sum_{n=0}^{\infty} \frac{u^n}{n!} = 1 + u + \frac{u^2}{2!} + \frac{u^3}{3!} + \cdots.$$

Substitute $u = 2x$:
$$e^{2x} = \sum_{n=0}^{\infty} \frac{(2x)^n}{n!} = 1 + 2x + \frac{4x^2}{2!} + \frac{8x^3}{3!} + \cdots.$$

The coefficient of $x^3$ ($n = 3$) is:
$$\frac{2^3}{3!} = \frac{8}{6} = \frac{4}{3}.$$

*(Cross-check via derivatives: $f'''(x) = 8e^{2x} \implies \frac{f'''(0)}{3!} = \frac{8}{6} = \frac{4}{3}$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** When substituting $u = kx$ into a Maclaurin series, raise the *entire* factor $(kx)^n = k^n x^n$—don't forget $k^n$ alongside $\frac{1}{n!}$.
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c20/README.md) • [All Maths PYQs](../README.md) • [Next →](../c22/README.md)
