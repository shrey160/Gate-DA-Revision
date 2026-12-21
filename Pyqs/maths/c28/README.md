# C28: Local Extrema Classification (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C28` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
For $f(x) = x^3 - 3x$ on $\mathbb{R}$, which statement is correct?

- **A.** $-1$ is local min, $1$ is local max.
- **B.** $-1$ is local max, $1$ is local min.
- **C.** Both are local minima.
- **D.** Neither is a local extremum.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — $-1$ is local max, $1$ is local min.

1. **Find critical points ($f'(x) = 0$):**
   $$f'(x) = 3x^2 - 3 = 3(x^2 - 1) = 3(x - 1)(x + 1) = 0 \implies x = -1, \; x = 1.$$

2. **Apply the Second Derivative Test:**
   $$f''(x) = 6x.$$
   - At $x = -1$: $f''(-1) = -6 < 0 \implies$ **local maximum** (value $f(-1) = -1 + 3 = 2$).
   - At $x = 1$: $f''(1) = +6 > 0 \implies$ **local minimum** (value $f(1) = 1 - 3 = -2$).

**Why the other options are false:**
- **A** reverses the sign rule of the second derivative test.
- **C** and **D** ignore the opposite signs of $f''(-1) = -6$ and $f''(1) = +6$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Second Derivative Test: $f''(x^*) < 0$ is concave down $\implies$ local **max**; $f''(x^*) > 0$ is concave up $\implies$ local **min**.
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c27/README.md) • [All Maths PYQs](../README.md) • [Next →](../c29/README.md)
