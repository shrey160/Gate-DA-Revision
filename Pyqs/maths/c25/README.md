# C25: Series Convergence of $\ln(1 + x)$ (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C25` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Consider $S(x) = x - \dfrac{x^2}{2} + \dfrac{x^3}{3} - \dfrac{x^4}{4} + \cdots$. Which statements are correct?

- **A.** $S(x) = \ln(1 + x)$ for $|x| < 1$.
- **B.** $S$ converges at $x = 1$.
- **C.** $S$ converges at $x = -1$.
- **D.** $S$ converges for every real $x$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, B

Analyze the power series $S(x) = \sum_{n=1}^{\infty} (-1)^{n-1} \dfrac{x^n}{n}$:
- **A (True):** Integrating $\frac{1}{1+t} = \sum_{n=0}^{\infty} (-1)^n t^n$ term-by-term on $|t| < 1$ yields $S(x) = \ln(1 + x)$ for all $|x| < 1$ (radius of convergence $R = 1$).
- **B (True):** At $x = 1$, $S(1) = 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots$, the **alternating harmonic series**, which converges conditionally (by the Alternating Series Test) to $\ln 2$.
- **C (False):** At $x = -1$, $S(-1) = -1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{4} - \cdots = -\sum_{n=1}^{\infty} \frac{1}{n}$, the negative **harmonic series**, which diverges to $-\infty$.
- **D (False):** Since the radius of convergence is $R = 1$, the series diverges for all $|x| > 1$ (as well as at $x = -1$).

Hence the exact interval of convergence is $(-1, 1]$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Maclaurin series for $\ln(1 + x)$ converges on the half-open interval $(-1, 1]$—it converges at $x = +1$ (to $\ln 2$) and diverges at $x = -1$.
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c24/README.md) • [All Maths PYQs](../README.md) • [Next →](../c26/README.md)
