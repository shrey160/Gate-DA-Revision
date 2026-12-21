# C31: Open-Interval Extrema (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C31` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
For $f(x) = x^2$ on the open interval $(0, 1)$, which statement is correct?

- **A.** Global min $0$, global max $1$.
- **B.** Global min only.
- **C.** Global max only.
- **D.** Neither global min nor max ($\inf = 0$, $\sup = 1$).

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** D — Neither global min nor max ($\inf = 0$, $\sup = 1$).

On $(0, 1)$, $f'(x) = 2x > 0$, so $f$ is strictly increasing throughout the interval:
- For any $x \in (0, 1)$, $\frac{x}{2} \in (0, 1)$ satisfies $f(x/2) < f(x)$, so no global minimum exists in $(0, 1)$.
- For any $x \in (0, 1)$, $\frac{x + 1}{2} \in (0, 1)$ satisfies $f((x+1)/2) > f(x)$, so no global maximum exists in $(0, 1)$.

The endpoints $0$ and $1$ are excluded from the domain $(0, 1)$. Thus:
$$\inf_{x \in (0, 1)} f(x) = 0, \qquad \sup_{x \in (0, 1)} f(x) = 1,$$
but neither value is attained on $(0, 1)$.

**Why the other options are false:**
- **A**, **B**, and **C** assume the Extreme Value Theorem applies to an *open* interval, which fails because the endpoints are missing.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Extreme Value Theorem requires a **closed and bounded** interval $[a, b]$; on an open interval $(a, b)$, a continuous function may have finite $\inf$ and $\sup$ without attaining either.
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c30/README.md) • [All Maths PYQs](../README.md) • [Next →](../c32/README.md)
