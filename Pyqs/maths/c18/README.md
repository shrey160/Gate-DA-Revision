# C18: Implicit Differentiation (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C18` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
On the circle $x^2 + y^2 = 25$, calculate $\dfrac{dy}{dx}$ at $(3, 4)$.

- **A.** $3/4$
- **B.** $-3/4$
- **C.** $-4/3$
- **D.** $0$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — $-3/4$

Differentiate both sides of $x^2 + y^2 = 25$ implicitly with respect to $x$:
$$2x + 2y \frac{dy}{dx} = 0.$$

Solve for $\frac{dy}{dx}$:
$$\frac{dy}{dx} = -\frac{x}{y}.$$

Substitute $(x, y) = (3, 4)$ (which indeed lies on the circle since $3^2 + 4^2 = 9 + 16 = 25$):
$$\left.\frac{dy}{dx}\right|_{(3,4)} = -\frac{3}{4}.$$

**Why the other options are false:**
- **A** ($3/4$) drops the minus sign (the tangent line is perpendicular to the radius vector $(3, 4)$ of slope $4/3$).
- **C** ($-4/3$) inverts the ratio to $-y/x$.
- **D** ($0$) only occurs at the top and bottom points $(0, \pm 5)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The tangent to a circle centered at the origin is perpendicular to the radius $(x, y)$, so its slope is the negative reciprocal $-\frac{x}{y}$.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c17/README.md) • [All Maths PYQs](../README.md) • [Next →](../c19/README.md)
