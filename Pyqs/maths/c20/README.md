# C20: Rolle's Theorem Hypotheses (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C20` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 18 — Rolle's, Lagrange & Cauchy Mean Value Theorems](../../../Flashcards/maths/card-18/README.md) |

## Question
Which statements are correct?

- **A.** Continuous on $[a, b]$, differentiable on $(a, b)$, $f(a) = f(b) \implies \exists c \in (a, b): f'(c) = 0$.
- **B.** Continuity on $[a, b]$ and $f(a) = f(b)$ alone guarantee $f'(c) = 0$.
- **C.** $f'(c) = 0$ at one interior point $\implies f$ is constant.
- **D.** For $x^2$ on $[-1, 1]$, $c = 0$ satisfies Rolle's theorem.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, D

Check each statement carefully:
- **A (True):** Exact statement of **Rolle's Theorem**.
- **B (False):** Differentiability on $(a, b)$ is essential. Counterexample: $f(x) = |x|$ on $[-1, 1]$ is continuous with $f(-1) = f(1) = 1$, yet $f'(x) \in \{-1, +1\}$ everywhere it exists—there is no $c$ with $f'(c) = 0$.
- **C (False):** A single stationary point does not force $f$ to be constant. Counterexample: $f(x) = x^2$ has $f'(0) = 0$ but is not constant.
- **D (True):** For $f(x) = x^2$ on $[-1, 1]$, $f$ is continuous on $[-1, 1]$, differentiable on $(-1, 1)$, and $f(-1) = f(1) = 1$; at $c = 0 \in (-1, 1)$, $f'(0) = 2(0) = 0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Rolle's Theorem requires all three hypotheses: continuity on $[a, b]$, differentiability on $(a, b)$, and $f(a) = f(b)$—dropping differentiability breaks it (e.g., $|x|$ on $[-1, 1]$).
- **Concept Card:** [Card 18](../../../Flashcards/maths/card-18/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c19/README.md) • [All Maths PYQs](../README.md) • [Next →](../c21/README.md)
