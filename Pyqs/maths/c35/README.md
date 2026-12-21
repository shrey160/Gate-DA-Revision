# C35: 1D Optimization — AM–GM (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C35` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 21 — Convexity, Concavity & Jensen's Inequality](../../../Flashcards/maths/card-21/README.md) |

## Question
What is the global minimum **VALUE** of $f(x) = x + \dfrac{9}{x}$ on $x > 0$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $6$

**Method 1 (Calculus & Convexity):**
Differentiate on $x > 0$:
$$f'(x) = 1 - \frac{9}{x^2}, \qquad f''(x) = \frac{18}{x^3}.$$

Set $f'(x) = 0$:
$$x^2 = 9 \implies x = 3 \quad (\text{since } x > 0).$$

Because $f''(x) = \frac{18}{x^3} > 0$ for all $x > 0$, $f$ is **strictly convex** on $(0, \infty)$, so $x = 3$ is the unique global minimizer. The minimum value is:
$$f(3) = 3 + \frac{9}{3} = 3 + 3 = 6.$$

**Method 2 (AM–GM Inequality):**
For $x > 0$, both $x$ and $\frac{9}{x}$ are positive:
$$\frac{x + \frac{9}{x}}{2} \ge \sqrt{x \cdot \frac{9}{x}} = \sqrt{9} = 3 \implies x + \frac{9}{x} \ge 6,$$
with equality when $x = \frac{9}{x}$, i.e., $x = 3$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** AM–GM gives the instant shortcut $x + \frac{a}{x} \ge 2\sqrt{a}$ for $x > 0, a > 0$, with equality at $x = \sqrt{a}$.
- **Concept Card:** [Card 21](../../../Flashcards/maths/card-21/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c34/README.md) • [All Maths PYQs](../README.md) • [Next →](../c36/README.md)
