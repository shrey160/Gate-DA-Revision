# C14: Piecewise Differentiability (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C14` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Let
$$f(x) = \begin{cases} ax^2, & x < 1 \\ bx + 1, & x \ge 1 \end{cases}$$
If $f$ is differentiable at $1$, find $a + b$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $-3$

Differentiability at $x = 1$ implies **two** conditions:

1. **Continuity at $x = 1$** ($\text{LHL} = \text{RHL} = f(1)$):
   $$a(1)^2 = b(1) + 1 \implies a = b + 1.$$

2. **Equal one-sided derivatives at $x = 1$** ($\text{LHD} = \text{RHD}$):
   - Left piece derivative: $\frac{d}{dx}(ax^2) = 2ax \implies \text{LHD}(1) = 2a$.
   - Right piece derivative: $\frac{d}{dx}(bx + 1) = b \implies \text{RHD}(1) = b$.
   $$2a = b.$$

Substitute $b = 2a$ into $a = b + 1$:
$$a = 2a + 1 \implies a = -1.$$
Then:
$$b = 2(-1) = -2.$$

Check: at $x = 1$, $ax^2 = -1$ and $bx + 1 = -2 + 1 = -1$ (continuous); $2ax = -2$ and $b = -2$ (differentiable).

Therefore:
$$a + b = (-1) + (-2) = -3.$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For piecewise differentiability at a junction, always enforce **both** continuity and matching one-sided derivatives—forgetting continuity loses one equation.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c13/README.md) • [All Maths PYQs](../README.md) • [Next →](../c15/README.md)
