# Card 04: PMF, PDF, CDF, Expectation & Variance

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M2 — Random Variables, Expectation, Variance & Joint Distributions |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Downstream: [DBMS — Card 16 (Z-score scaling)](../../dbms-warehousing/card-16/README.md), [ML — Card 08 (Naive Bayes)](../../ml/card-08/README.md) & loss/risk expectations |

## Front Prompt
State the properties of CDF, PDF, expectation linearity, variance scaling, and Chebyshev's inequality.

## Core Card Content
- **CDF & PDF:** $F(x) = P(X \le x)$; $f(x) = F'(x)$ (where differentiable).
- **Variance:** $\operatorname{Var}(X) = E[X^2] - (E[X])^2$.
- **Affine rules:**
  $$E[aX + b] = aE[X] + b, \qquad \operatorname{Var}(aX + b) = a^2\operatorname{Var}(X), \qquad \operatorname{SD}(aX + b) = |a|\operatorname{SD}(X)$$
- **Continuous RV:**
  $$P(X = c) = 0, \qquad P(a < X \le b) = F(b) - F(a) = \int_a^b f(x)\,dx$$
  Median $m$ satisfies $F(m) = 0.5$.
- **Linearity of Expectation:**
  $$E[X + Y] = E[X] + E[Y] \quad \text{(holds ALWAYS, even if } X, Y \text{ are dependent!)}$$
- **Concentration Inequalities:**
  - **Markov** ($X \ge 0$, $a > 0$): $P(X \ge a) \le \dfrac{E[X]}{a}$.
  - **Chebyshev** ($k > 0$): $P(|X - \mu| \ge k\sigma) \le \dfrac{1}{k^2}$.

> **Exam Trap:** $f(x)$ is a **density**, NOT a probability — $f(x)$ can exceed $1$ as long as $\int_{-\infty}^{\infty} f(x)\,dx = 1$.

## Deeper Explanation
- **CDF universal properties:** $F(x)$ is non-decreasing, right-continuous, satisfies $\lim_{x \to -\infty} F(x) = 0$ and $\lim_{x \to +\infty} F(x) = 1$. For discrete RVs, $F(x)$ is a step function where the jump size at $x_i$ equals $P(X = x_i)$.
- **Why $f(x)$ can exceed $1$:** Think of $\operatorname{Uniform}(0, 0.5)$: its height is $f(x) = 2$ on $(0, 0.5)$, and its area is $2 \times 0.5 = 1$. Only *integrals* (areas) over intervals are probabilities.
- **Why shifting doesn't affect variance:** Adding a constant $b$ shifts the entire distribution rigidly, leaving spread unchanged. Scaling by $a$ multiplies all deviations by $a$, so squared deviations multiply by $a^2$ and standard deviation by $|a|$ (watch the absolute value when $a < 0$!).
- **Power of Linearity of Expectation:** Even when variables are intricately correlated, $E[\sum X_i] = \sum E[X_i]$. Combined with indicator random variables ($I_A \in \{0, 1\}$, $E[I_A] = P(A)$), this solves hard counting-expectation problems in two lines (e.g., expected fixed points in a random permutation is $n \cdot \frac{1}{n} = 1$).
- **Distribution-free bounds:** Markov needs only $X \ge 0$ and $E[X]$; Chebyshev is just Markov applied to $(X - \mu)^2 \ge k^2\sigma^2$. Both bounds are conservative but hold for *any* distribution with finite mean/variance.

## Simple Worked Example
Let $X \sim \operatorname{Uniform}(0, 0.5)$, so $f(x) = 2$ for $0 \le x \le 0.5$ (notice $f(x) = 2 > 1$!).
1. **CDF:** $F(x) = \int_0^x 2\,dt = 2x$ on $[0, 0.5]$. Median satisfies $2m = 0.5 \implies m = 0.25$.
2. **Moments:** $E[X] = \int_0^{0.5} 2x\,dx = [x^2]_0^{0.5} = 0.25$; $E[X^2] = \int_0^{0.5} 2x^2\,dx = \frac{2}{3}(0.125) = \frac{1}{12}$.
3. **Variance:** $\operatorname{Var}(X) = \frac{1}{12} - \left(\frac{1}{4}\right)^2 = \frac{1}{12} - \frac{1}{16} = \frac{1}{48}$.
4. **Affine transform:** For $Y = -4X + 10$, $E[Y] = -4(0.25) + 10 = 9$, $\operatorname{Var}(Y) = (-4)^2 \cdot \frac{1}{48} = \frac{16}{48} = \frac{1}{3}$, and $\operatorname{SD}(Y) = \frac{1}{\sqrt{3}}$.

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [P10](../../../Pyqs/maths/p10/README.md), [P11](../../../Pyqs/maths/p11/README.md), [P15](../../../Pyqs/maths/p15/README.md), [P16](../../../Pyqs/maths/p16/README.md), [P18](../../../Pyqs/maths/p18/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All Maths Cards](../README.md) • [Next →](../card-05/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
