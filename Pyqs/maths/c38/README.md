# C38: Convexity Theorems (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C38` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 20 |
| **Related Flashcard(s)** | [Card 21 — Convexity, Concavity & Jensen's Inequality](../../../Flashcards/maths/card-21/README.md) |

## Question
For real functions on an open interval, which statements are correct?

- **A.** Twice differentiable with $f'' \ge 0 \implies$ convex.
- **B.** Differentiable convex with $f'(x^*) = 0 \implies$ global minimizer.
- **C.** Every convex function has exactly one global minimizer.
- **D.** Strictly convex has at most one global minimizer.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, B, D

Verify each core theorem of 1D convex optimization:
- **A (True):** The second-order characterization of convexity states that a twice-differentiable function on an open interval is convex if and only if $f''(x) \ge 0$ for all $x$ in the interval.
- **B (True):** For a differentiable convex function, the first-order condition $f(y) \ge f(x^*) + f'(x^*)(y - x^*)$ holds for all $y$. If $f'(x^*) = 0$, then $f(y) \ge f(x^*)$ for all $y$, so $x^*$ is a **global minimizer**.
- **C (False):** A convex function can have **zero** minimizers (e.g., $f(x) = e^x$ on $\mathbb{R}$, or $f(x) = x$ on $\mathbb{R}$) or **infinitely many** minimizers (e.g., a constant function $f(x) = 5$).
- **D (True):** If a strictly convex function had two distinct global minimizers $x_1 \neq x_2$ with value $m$, then at their midpoint $f\!\left(\frac{x_1+x_2}{2}\right) < \frac{f(x_1) + f(x_2)}{2} = m$, contradicting optimality. Hence it has **at most one** global minimizer (it may still have zero, e.g., $e^x$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Strictly convex guarantees **at most one** global minimizer—never assume existence without checking behavior at the boundaries (e.g., $e^x$ is strictly convex with *no* global minimizer on $\mathbb{R}$).
- **Concept Card:** [Card 21](../../../Flashcards/maths/card-21/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c37/README.md) • [All Maths PYQs](../README.md) • [Next →](../c39/README.md)
