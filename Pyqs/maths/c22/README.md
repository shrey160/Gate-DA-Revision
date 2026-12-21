# C22: Taylor Polynomial at $x = 1$ (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C22` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Which is the 2nd-degree Taylor polynomial of $\ln(x)$ centered at $x = 1$?

- **A.** $x - \dfrac{x^2}{2}$
- **B.** $(x - 1) + \dfrac{(x - 1)^2}{2}$
- **C.** $(x - 1) - \dfrac{(x - 1)^2}{2}$
- **D.** $1 + (x - 1) - \dfrac{(x - 1)^2}{2}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** C — $(x - 1) - \dfrac{(x - 1)^2}{2}$

The 2nd-degree Taylor polynomial of $f(x)$ centered at $a = 1$ is:
$$T_2(x) = f(1) + f'(1)(x - 1) + \frac{f''(1)}{2!}(x - 1)^2.$$

Compute the derivatives of $f(x) = \ln(x)$ at $x = 1$:
- $f(x) = \ln(x) \implies f(1) = \ln(1) = 0$
- $f'(x) = \dfrac{1}{x} \implies f'(1) = 1$
- $f''(x) = -\dfrac{1}{x^2} \implies f''(1) = -1$

Substitute into $T_2(x)$:
$$T_2(x) = 0 + 1(x - 1) + \frac{-1}{2}(x - 1)^2 = (x - 1) - \frac{(x - 1)^2}{2}.$$

**Why the other options are false:**
- **A** is the expansion of $\ln(1 + x)$ around $0$, not $\ln(x)$ around $1$.
- **B** gets the sign of $f''(1) = -1$ wrong.
- **D** wrongly sets $\ln(1) = 1$ instead of $0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Writing $\ln(x) = \ln(1 + (x - 1))$ lets you plug $u = x - 1$ directly into $\ln(1 + u) = u - \frac{u^2}{2} + \frac{u^3}{3} - \cdots$.
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c21/README.md) • [All Maths PYQs](../README.md) • [Next →](../c23/README.md)
