# C10: Jump Discontinuity (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C10` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Let $f(x) = 1$ for $x < 0$, $f(0) = a$, and $f(x) = 2$ for $x > 0$. For which real $a$ is $f$ continuous at $0$?

- **A.** $a = 1$
- **B.** $a = 2$
- **C.** $a = 3/2$
- **D.** No such real $a$ exists.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** D — No such real $a$ exists.

Compute the one-sided limits at $x = 0$:
$$\text{LHL} = \lim_{x \to 0^-} f(x) = 1, \qquad \text{RHL} = \lim_{x \to 0^+} f(x) = 2.$$

Because $\text{LHL} \neq \text{RHL}$, the two-sided limit $\lim_{x \to 0} f(x)$ does not exist (this is a **jump discontinuity**). Continuity at $0$ requires $\lim_{x \to 0} f(x) = f(0)$, which cannot hold for any real value of $a$.

**Why the other options are false:**
- **A** ($a = 1$) makes $f$ only *left*-continuous at $0$.
- **B** ($a = 2$) makes $f$ only *right*-continuous at $0$.
- **C** ($a = 3/2$) is the midpoint of the jump, matching neither one-sided limit.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A jump discontinuity ($\text{LHL} \neq \text{RHL}$) can never be repaired by redefining $f$ at a single point.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c09/README.md) • [All Maths PYQs](../README.md) • [Next →](../c11/README.md)
