# C23: Maclaurin Series of $\cos(x)$ (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C23` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Using radians, what is the coefficient of $x^4$ in the Maclaurin expansion of $\cos(x)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1/24$ (or $\approx 0.0417$)

The standard Maclaurin series of $\cos(x)$ is:
$$\cos(x) = \sum_{k=0}^{\infty} \frac{(-1)^k x^{2k}}{(2k)!} = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \cdots.$$

For the $x^4$ term ($k = 2$), the coefficient is:
$$\frac{(-1)^2}{4!} = +\frac{1}{24}.$$

*(Cross-check: $f^{(4)}(x) = \cos(x) \implies \frac{f^{(4)}(0)}{4!} = \frac{1}{24}$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\cos(x)$ is an even function with alternating signs starting at $+1$ ($1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$), so the $x^4$ coefficient is *positive* $+\frac{1}{24}$.
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c22/README.md) • [All Maths PYQs](../README.md) • [Next →](../c24/README.md)
