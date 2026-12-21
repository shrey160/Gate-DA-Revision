# C40: Double-Well Potential Minima (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C40` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 20 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
Let $f_a(x) = x^4 - ax^2$ on $\mathbb{R}$. How many strict local minima does it have as $a$ varies?

- **A.** One for every real $a$.
- **B.** Two if $a > 0$; one if $a \le 0$.
- **C.** Two if $a < 0$; one if $a \ge 0$.
- **D.** None if $a = 0$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — Two if $a > 0$; one if $a \le 0$.

Compute the first and second derivatives:
$$f_a'(x) = 4x^3 - 2ax = 2x(2x^2 - a), \qquad f_a''(x) = 12x^2 - 2a.$$

Analyze the three cases of $a$:

1. **Case $a > 0$:**
   Critical points are $x = 0$ and $x = \pm\sqrt{a/2}$ (three distinct real points).
   - At $x = 0$: $f_a''(0) = -2a < 0 \implies$ **local maximum**.
   - At $x = \pm\sqrt{a/2}$: $f_a''(\pm\sqrt{a/2}) = 12(a/2) - 2a = 4a > 0 \implies$ **two strict local minima** (double-well potential).

2. **Case $a = 0$:**
   $f_0(x) = x^4$ has a single critical point $x = 0$. Although $f_0''(0) = 0$, $x^4 > 0 = f_0(0)$ for all $x \neq 0$, so $x = 0$ is the **unique strict local minimum** (one minimum).

3. **Case $a < 0$:**
   Since $2x^2 - a > 0$ for all $x \in \mathbb{R}$, the only critical point is $x = 0$. Here $f_a''(0) = -2a > 0$, so $x = 0$ is the **unique strict local minimum** (one minimum).

Thus $f_a$ has **two** strict local minima for $a > 0$, and **one** strict local minimum for $a \le 0$.

**Why the other options are false:**
- **A** misses the bifurcation into two wells when $a > 0$.
- **C** reverses the sign condition on $a$.
- **D** wrongly concludes that $f_0''(0) = 0$ eliminates the minimum of $x^4$ at $0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always test the boundary parameter case ($a = 0$) directly—$f_0(x) = x^4$ has $f_0''(0) = 0$ yet still has a strict local minimum at $x = 0$.
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c39/README.md) • [All Maths PYQs](../README.md)
