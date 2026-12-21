# C29: Higher-Order Derivative Test (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C29` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
Which statements about $x = 0$ are correct?

- **A.** $x^4$ has a strict local minimum at $0$.
- **B.** $-x^4$ has a strict local maximum at $0$.
- **C.** $x^3$ has no local extremum at $0$.
- **D.** $f'(0) = f''(0) = 0 \implies 0$ must be a local minimum.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, B, C

When $f'(0) = f''(0) = 0$, the second derivative test is **inconclusive**. Use the first nonzero higher-order derivative $f^{(k)}(0)$:
- If $k$ is **even**: $f^{(k)}(0) > 0 \implies$ strict local minimum; $f^{(k)}(0) < 0 \implies$ strict local maximum.
- If $k$ is **odd**: **no local extremum** (inflection point / saddle in 1D).

Check each option:
- **A (True):** For $f(x) = x^4$, the first nonzero derivative at $0$ is $f^{(4)}(0) = 24 > 0$ ($k = 4$, even) $\implies$ strict local minimum (also immediate since $x^4 > 0$ for all $x \neq 0$).
- **B (True):** For $f(x) = -x^4$, $f^{(4)}(0) = -24 < 0$ ($k = 4$, even) $\implies$ strict local maximum.
- **C (True):** For $f(x) = x^3$, $f^{(3)}(0) = 6 \neq 0$ ($k = 3$, odd) $\implies$ no local extremum (inflection point).
- **D (False):** All three functions in A, B, C satisfy $f'(0) = f''(0) = 0$ yet exhibit three different behaviors (min, max, and neither).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $f'(0) = f''(0) = 0$ is strictly inconclusive—check the first nonzero derivative $f^{(k)}(0)$ (even $k \implies$ extremum, odd $k \implies$ no extremum).
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c28/README.md) • [All Maths PYQs](../README.md) • [Next →](../c30/README.md)
