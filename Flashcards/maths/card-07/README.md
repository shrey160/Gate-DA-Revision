# Card 07: Sampling Distributions ($t$, $\chi^2$), CLT & Confidence Intervals

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M3 — Standard Distributions, CLT & Hypothesis Testing |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Downstream: [ML — model evaluation & CV](../../ml/README.md) (standard error of empirical accuracy/error across folds) |

## Front Prompt
State the Central Limit Theorem, $\chi^2$ and $t$-distribution definitions, and Confidence Interval formulas.

## Core Card Content
- **Central Limit Theorem** (i.i.d. $X_i$, mean $\mu$, finite variance $\sigma^2$):
  $$\bar{X} \approx \mathcal{N}\!\left(\mu,\; \frac{\sigma^2}{n}\right), \qquad Z = \frac{\bar{X} - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} \mathcal{N}(0, 1)$$
- **Chi-Squared ($\chi^2_k$):** Sum of squares of $k$ i.i.d. $\mathcal{N}(0, 1)$ RVs.
  $$\text{Mean} = k, \qquad \text{Variance} = 2k$$
- **Student's $t$ ($t_\nu$):**
  $$t_\nu = \frac{Z}{\sqrt{\chi^2_\nu / \nu}} \quad \text{(with } Z \perp \chi^2_\nu\text{)}$$
  Symmetric about $0$, heavier tails than Normal; approaches $\mathcal{N}(0, 1)$ as $\nu \to \infty$.
- **Confidence Interval for $\mu$:**
  - Known $\sigma$: $\bar{x} \pm z_{\alpha/2}\!\left(\dfrac{\sigma}{\sqrt{n}}\right)$ ($z_{0.025} = 1.96$ for 95%).
  - Unknown $\sigma$: $\bar{x} \pm t_{n-1,\,\alpha/2}\!\left(\dfrac{s}{\sqrt{n}}\right)$.

> **Exam Trap:** Sample variance $s^2 = \dfrac{1}{n - 1} \sum (x_i - \bar{x})^2$ uses $n - 1$ (**Bessel's correction**) to be unbiased for $\sigma^2$.

## Deeper Explanation
- **CLT does NOT make $X_i$ Normal:** Only the *sample mean* $\bar{X}$ (and equivalently the sample sum $\sum X_i \approx \mathcal{N}(n\mu, n\sigma^2)$) becomes approximately Normal as $n$ grows. Individual observations stay whatever shape they started as.
- **Why $n - 1$ in $s^2$ (Bessel's correction):** Deviations around the sample mean $\bar{x}$ satisfy $\sum_{i=1}^n (x_i - \bar{x}) = 0$, leaving only $n - 1$ independent degrees of freedom. Moreover, $\bar{x}$ minimizes the sum of squared deviations, so $\sum (x_i - \bar{x})^2$ is systematically *smaller* than $\sum (x_i - \mu)^2$; dividing by $n - 1$ corrects the downward bias so $E[s^2] = \sigma^2$.
- **Key variance sampling fact (normal population):** $\dfrac{(n - 1)s^2}{\sigma^2} \sim \chi^2_{n-1}$. That directly yields the exact variance CI:
  $$\left[\frac{(n - 1)s^2}{q_{1 - \alpha/2}},\; \frac{(n - 1)s^2}{q_{\alpha/2}}\right]$$
  Notice the lower quantile $q_{\alpha/2}$ goes in the denominator of the *upper* bound!
- **Student's $t$ moments edge case:** $t_\nu$ is symmetric about $0$ for all $\nu \ge 1$, *but* its mean exists only for $\nu > 1$ (at $\nu = 1$, $t_1$ is the Cauchy distribution with undefined mean!) and its variance $\nu/(\nu - 2)$ exists only for $\nu > 2$.
- **Frequentist CI meaning:** "95% confidence" refers to the *procedure* across repeated samples—a specific realized interval either contains the fixed true $\mu$ or it does not. Also, width $\propto 1/\sqrt{n}$, so quadrupling $n$ halves the width.

## Simple Worked Example
An i.i.d. sample of size $n = 16$ from a Normal population gives $\bar{x} = 20$ and sample SD $s = 4$ (so $\sigma$ is unknown). Find the 95% CI for $\mu$ using $t_{15,\,0.025} = 2.131$.
1. **Standard error:** $\text{SE} = s/\sqrt{n} = 4/\sqrt{16} = 1$.
2. **Margin of error:** $\text{ME} = 2.131 \times 1 = 2.131$.
3. **95% CI:** $20 \pm 2.131 = [17.869,\; 22.131]$.
   *(Compare with a known-$\sigma$ z-interval using $1.96$: $[18.04, 21.96]$ — the $t$-interval is wider to account for estimating $\sigma$ from $s$.)*

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [P28](../../../Pyqs/maths/p28/README.md), [P30](../../../Pyqs/maths/p30/README.md), [P31](../../../Pyqs/maths/p31/README.md), [P32](../../../Pyqs/maths/p32/README.md), [P33](../../../Pyqs/maths/p33/README.md), [P34](../../../Pyqs/maths/p34/README.md), [P35](../../../Pyqs/maths/p35/README.md), [P43](../../../Pyqs/maths/p43/README.md), [P44](../../../Pyqs/maths/p44/README.md), [P45](../../../Pyqs/maths/p45/README.md), [P46](../../../Pyqs/maths/p46/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All Maths Cards](../README.md) • [Next →](../card-08/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
