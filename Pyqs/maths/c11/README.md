# C11: Continuous Functions on $[a, b]$ (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C11` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Suppose $f$ is real-valued and continuous on $[a, b]$ ($a < b$). Which statements MUST hold?

- **A.** $f$ is bounded on $[a, b]$.
- **B.** $f$ attains a global maximum on $[a, b]$.
- **C.** $f$ is differentiable everywhere on $(a, b)$.
- **D.** $f$ takes every value between $f(a)$ and $f(b)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, B, D

Evaluate each statement for a continuous function on a compact (closed and bounded) interval $[a, b]$:
- **A (True):** By the **Extreme Value Theorem (EVT)** (Weierstrass), a continuous function on $[a, b]$ is bounded both above and below.
- **B (True):** By the **EVT**, $f$ attains both its global maximum and global minimum at points in $[a, b]$.
- **C (False):** Continuity does *not* imply differentiability. Counterexample: $f(x) = |x|$ is continuous on $[-1, 1]$ but not differentiable at $x = 0 \in (-1, 1)$.
- **D (True):** By the **Intermediate Value Theorem (IVT)**, for every $y$ strictly between $f(a)$ and $f(b)$, there exists $c \in (a, b)$ with $f(c) = y$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Continuity on a closed bounded interval $[a, b]$ guarantees boundedness, attained extrema (EVT), and intermediate values (IVT), but never differentiability.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c10/README.md) • [All Maths PYQs](../README.md) • [Next →](../c12/README.md)
