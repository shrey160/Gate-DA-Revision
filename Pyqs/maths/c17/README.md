# C17: Inverse Function Derivative (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C17` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Let $f(x) = x^3 + x$ on $\mathbb{R}$ and let $g = f^{-1}$. Calculate $g'(2)$.

- **A.** $1/4$
- **B.** $1/2$
- **C.** $4$
- **D.** $12$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A — $1/4$

By the **Inverse Function Derivative Rule**, if $f(a) = b$ and $f'(a) \neq 0$, then:
$$g'(b) = (f^{-1})'(b) = \frac{1}{f'(a)}.$$

1. **Confirm $f$ is invertible:** $f'(x) = 3x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, so $f$ is strictly increasing and globally invertible.
2. **Find $a$ such that $f(a) = 2$:**
   $$a^3 + a = 2 \implies a = 1 \quad (\text{since } 1^3 + 1 = 2).$$
   Because $f$ is strictly increasing, $a = 1$ is the unique solution.
3. **Evaluate $f'(a)$:**
   $$f'(1) = 3(1)^2 + 1 = 4.$$
4. **Apply the inverse rule:**
   $$g'(2) = \frac{1}{f'(1)} = \frac{1}{4}.$$

**Why the other options are false:**
- **B** ($1/2$) is a miscalculation of $f'(1)$.
- **C** ($4$) forgets to take the reciprocal.
- **D** ($12$) evaluates $f'(2) = 13$? No, $3(2)^2 = 12$, forgetting both the $+1$ term and that you must evaluate $f'$ at $a = 1$, not $b = 2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In $(f^{-1})'(b) = \frac{1}{f'(a)}$, always plug in the *pre-image* $a = f^{-1}(b)$ into $f'$, never $b$ itself.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c16/README.md) • [All Maths PYQs](../README.md) • [Next →](../c18/README.md)
