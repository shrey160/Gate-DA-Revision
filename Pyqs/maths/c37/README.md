# C37: Quadratic Minimization (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C37` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 20 |
| **Related Flashcard(s)** | [Card 21 — Convexity, Concavity & Jensen's Inequality](../../../Flashcards/maths/card-21/README.md) |

## Question
For $J(t) = (t - 1)^2 + (t - 3)^2 + 2t^2$ on $\mathbb{R}$, find the minimizing value of $t$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1$

Differentiate with respect to $t$:
$$J'(t) = 2(t - 1) + 2(t - 3) + 4t = 2t - 2 + 2t - 6 + 4t = 8t - 8.$$

Set $J'(t) = 0$:
$$8t - 8 = 0 \implies t = 1.$$

Verify global optimality:
$$J''(t) = 8 > 0 \quad \forall t \in \mathbb{R}.$$
Since $J$ is strictly convex everywhere on $\mathbb{R}$, $t = 1$ is the unique global minimizer (with minimum value $J(1) = 0 + 4 + 2 = 6$).

*(Intuition: $J(t)$ is the weighted sum of squared distances to $1, 3, 0, 0$, so its minimizer is their arithmetic mean $\frac{1 + 3 + 0 + 0}{4} = 1$!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Minimizing a sum of squared errors $\sum w_i(t - y_i)^2$ always yields the weighted mean $t^* = \frac{\sum w_i y_i}{\sum w_i}$.
- **Concept Card:** [Card 21](../../../Flashcards/maths/card-21/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c36/README.md) • [All Maths PYQs](../README.md) • [Next →](../c38/README.md)
