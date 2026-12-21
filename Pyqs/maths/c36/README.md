# C36: Concave Global Maximization (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C36` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 20 |
| **Related Flashcard(s)** | [Card 21 — Convexity, Concavity & Jensen's Inequality](../../../Flashcards/maths/card-21/README.md) |

## Question
Find the value of $x$ that globally maximizes $g(x) = \ln(x) - \dfrac{x}{2}$ on $x > 0$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $2$

Compute the first and second derivatives on $x > 0$:
$$g'(x) = \frac{1}{x} - \frac{1}{2}, \qquad g''(x) = -\frac{1}{x^2}.$$

1. **Stationary point:**
   $$g'(x) = 0 \implies \frac{1}{x} = \frac{1}{2} \implies x = 2.$$

2. **Global optimality via strict concavity:**
   Since $g''(x) = -\frac{1}{x^2} < 0$ for **every** $x > 0$, $g$ is strictly concave on $(0, \infty)$. Therefore, any stationary point is automatically the **unique global maximizer**.

Thus $x = 2$ globally maximizes $g$ (achieving $g(2) = \ln 2 - 1$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** If a function is strictly concave ($g'' < 0$ everywhere on an open interval), a stationary point $g'(x^*) = 0$ is guaranteed to be the **unique global maximizer**.
- **Concept Card:** [Card 21](../../../Flashcards/maths/card-21/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c35/README.md) • [All Maths PYQs](../README.md) • [Next →](../c37/README.md)
