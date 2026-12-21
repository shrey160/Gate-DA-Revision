# Card 05: Joint, Marginal, Conditional, Covariance & Correlation

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M2 — Random Variables, Expectation, Variance & Joint Distributions |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 23 (PCA covariance matrix)](../../ml/card-23/README.md), [ML — Card 09 (LDA)](../../ml/card-09/README.md), [AI — Bayes Nets](../../ai/README.md) |

## Front Prompt
Write the formulas for marginal/conditional PDFs, covariance, correlation, and the Laws of Total $E$ & $\operatorname{Var}$.

## Core Card Content
- **Marginal, Conditional & Independence:**
  $$f_X(x) = \int_{-\infty}^{\infty} f(x, y)\,dy, \qquad f_{Y \mid X}(y \mid x) = \frac{f(x, y)}{f_X(x)}, \qquad \text{Indep} \iff f(x, y) = f_X(x)\,f_Y(y)$$
- **Covariance & Correlation:**
  $$\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y], \qquad \rho = \frac{\operatorname{Cov}(X, Y)}{\sigma_X \sigma_Y} \in [-1, 1]$$
- **Variance of a linear combination:**
  $$\operatorname{Var}(aX \pm bY) = a^2\operatorname{Var}(X) + b^2\operatorname{Var}(Y) \pm 2ab\,\operatorname{Cov}(X, Y)$$
- **Law of Total Expectation (Tower Law):**
  $$E[X] = E\big[E[X \mid Y]\big]$$
- **Law of Total Variance (Eve's Law):**
  $$\operatorname{Var}(X) = E\big[\operatorname{Var}(X \mid Y)\big] + \operatorname{Var}\big(E[X \mid Y]\big)$$

> **Exam Trap:** Independent $\implies \operatorname{Cov}(X, Y) = 0$, but $\operatorname{Cov}(X, Y) = 0$ does **NOT** imply independence (except for jointly Normal RVs)!

## Deeper Explanation
- **Reading the integration limits:** In joint PDF problems, always sketch the support region first! For example, on $0 < y < x < 1$, integrating out $y$ runs from $0$ to $x$ (giving $f_X(x)$ depending on $x$), whereas integrating out $x$ runs from $y$ to $1$.
- **Geometric meaning of correlation:** If you center $X$ and $Y$ around their means, $\rho$ is literally the **cosine of the angle** between the centered random variables in inner-product space ($\langle X - \mu_X, Y - \mu_Y \rangle / (\|X - \mu_X\|\|Y - \mu_Y\|)$). That's why Cauchy–Schwarz forces $|\rho| \le 1$, with $|\rho| = 1$ iff $Y = aX + b$ ($a \neq 0$) almost surely.
- **Why correlation misses nonlinear dependence:** Symmetric nonlinear curves like $Y = X^2$ around $X = 0$ cancel positive and negative slopes symmetrically, giving $\operatorname{Cov}(X, Y) = 0$ even though $Y$ is 100% determined by $X$.
- **Eve's Law intuition:** "Total variance = average *within-group* variance + *between-group* variance of group means." Mnemonic: **EVVE** = $E[V] + V[E]$. Notice both terms are nonnegative, so conditioning *on average* never increases variance: $E[\operatorname{Var}(X \mid Y)] \le \operatorname{Var}(X)$.
- **Independent sum variance:** For independent $X, Y$, $\operatorname{Var}(X - Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$ — variances **add**, they never subtract!

## Simple Worked Example
Suppose a fair coin flip $Y \in \{0, 1\}$ ($P(Y=0) = P(Y=1) = 0.5$) selects a random variable $X$:
- If $Y = 0$: $X \sim \operatorname{Uniform}(0, 2)$ $\implies E[X \mid Y=0] = 1$, $\operatorname{Var}(X \mid Y=0) = \frac{4}{12} = \frac{1}{3}$.
- If $Y = 1$: $X \sim \operatorname{Uniform}(2, 4)$ $\implies E[X \mid Y=1] = 3$, $\operatorname{Var}(X \mid Y=1) = \frac{4}{12} = \frac{1}{3}$.

1. **Tower Law:** $E[X] = 0.5(1) + 0.5(3) = 2$.
2. **Expected within-group variance:** $E[\operatorname{Var}(X \mid Y)] = 0.5\left(\frac{1}{3}\right) + 0.5\left(\frac{1}{3}\right) = \frac{1}{3}$.
3. **Variance of conditional mean:** $E[X \mid Y]$ takes values $1$ and $3$ equally (mean $2$), so $\operatorname{Var}(E[X \mid Y]) = 0.5(1-2)^2 + 0.5(3-2)^2 = 1$.
4. **Eve's Law:** $\operatorname{Var}(X) = \frac{1}{3} + 1 = \frac{4}{3}$.
   *(Sanity check: $X$ is just $\operatorname{Uniform}(0, 4)$, whose variance is $\frac{4^2}{12} = \frac{16}{12} = \frac{4}{3}$!)*

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4), [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [P12](../../../Pyqs/maths/p12/README.md), [P13](../../../Pyqs/maths/p13/README.md), [P14](../../../Pyqs/maths/p14/README.md), [P19](../../../Pyqs/maths/p19/README.md), [P20](../../../Pyqs/maths/p20/README.md), [P41](../../../Pyqs/maths/p41/README.md), [P42](../../../Pyqs/maths/p42/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All Maths Cards](../README.md) • [Next →](../card-06/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
