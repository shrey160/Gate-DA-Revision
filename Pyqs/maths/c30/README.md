# C30: Global Maximum on Closed Interval (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C30` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
Find the global maximum **VALUE** of $f(x) = x^3 - 3x$ on $[-2, 2]$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $2$

By the Extreme Value Theorem, a continuous function on the closed interval $[-2, 2]$ attains its global maximum at either an interior critical point or an endpoint.

1. **Find interior critical points:**
   $$f'(x) = 3x^2 - 3 = 0 \implies x = \pm 1 \quad (\text{both lie in } (-2, 2)).$$

2. **Evaluate $f$ at all candidates (critical points + both endpoints):**
   - $f(-2) = (-2)^3 - 3(-2) = -8 + 6 = -2$
   - $f(-1) = (-1)^3 - 3(-1) = -1 + 3 = \mathbf{2}$
   - $f(1) = (1)^3 - 3(1) = 1 - 3 = -2$
   - $f(2) = (2)^3 - 3(2) = 8 - 6 = \mathbf{2}$

The global maximum **value** on $[-2, 2]$ is $2$ (attained at both $x = -1$ and $x = 2$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** On a closed interval $[a, b]$, always evaluate **both endpoints and all interior critical points**, and read carefully whether the question asks for the *maximizer* ($x$) or the *maximum value* ($f(x)$).
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c29/README.md) • [All Maths PYQs](../README.md) • [Next →](../c31/README.md)
