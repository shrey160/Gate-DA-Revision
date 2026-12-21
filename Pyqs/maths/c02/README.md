# C02: Function Range (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C02` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Let $f(x) = x^2$ on $\mathbb{R}$ and $g(x) = f(x - 2) + 1$. What is the range of $g$?

- **A.** $\mathbb{R}$
- **B.** $(1, \infty)$
- **C.** $[1, \infty)$
- **D.** $[0, \infty)$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** C — $[1, \infty)$

Substitute $f(u) = u^2$ with $u = x - 2$:
$$g(x) = (x - 2)^2 + 1.$$

Since $(x - 2)^2 \ge 0$ for all $x \in \mathbb{R}$, we have:
$$g(x) \ge 1 \quad \forall x \in \mathbb{R}.$$

The minimum value $1$ is **attained** at $x = 2$, and as $|x| \to \infty$, $g(x) \to +\infty$. Because $g$ is continuous, it takes every value in $[1, \infty)$.

**Why the other options are false:**
- **A** ignores the lower bound $g(x) \ge 1$.
- **B** excludes $1$, even though $g(2) = 1$ is attained.
- **D** is the range of $f(x) = x^2$ before the vertical shift $+1$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A horizontal shift $f(x - h)$ does not change the range, while a vertical shift $+k$ shifts the range upward by $k$; always check whether the boundary value is attained.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c01/README.md) • [All Maths PYQs](../README.md) • [Next →](../c03/README.md)
