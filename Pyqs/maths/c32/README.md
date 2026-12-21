# C32: Inflection Point Trap (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C32` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 21 — Convexity, Concavity & Jensen's Inequality](../../../Flashcards/maths/card-21/README.md) |

## Question
Which statement about $f(x) = x^4$ at $x = 0$ is correct?

- **A.** Inflection point because $f''(0) = 0$.
- **B.** Local maximum.
- **C.** Strict local minimum, NOT an inflection point.
- **D.** Neither extremum nor inflection.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** C — Strict local minimum, NOT an inflection point.

Compute the derivatives of $f(x) = x^4$:
$$f'(x) = 4x^3, \qquad f''(x) = 12x^2.$$

1. **Test for inflection point:**
   An inflection point requires $f''(x)$ to **change sign** across $x = 0$. Here, $f''(x) = 12x^2 > 0$ for both $x < 0$ and $x > 0$—it never changes sign! The function is strictly convex everywhere on $\mathbb{R}$, so $x = 0$ is **NOT** an inflection point.

2. **Test for local extremum:**
   Since $f(0) = 0$ and $f(x) = x^4 > 0$ for all $x \neq 0$, $x = 0$ is a **strict local (and global) minimum**.

**Why the other options are false:**
- **A** falls for the classic trap that $f''(0) = 0$ alone implies an inflection point.
- **B** contradicts $x^4 > 0 = f(0)$ for $x \neq 0$.
- **D** misses that $x = 0$ is a strict minimum.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $f''(x_0) = 0$ is *necessary* (for twice-differentiable functions) but **not sufficient** for an inflection point—$f''$ must actually **change sign** across $x_0$.
- **Concept Card:** [Card 21](../../../Flashcards/maths/card-21/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c31/README.md) • [All Maths PYQs](../README.md) • [Next →](../c33/README.md)
