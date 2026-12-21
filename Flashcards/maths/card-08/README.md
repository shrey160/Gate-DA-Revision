# Card 08: Hypothesis Testing ($Z$, $t$ & $\chi^2$ Tests)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M3 — Standard Distributions, CLT & Hypothesis Testing |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Downstream: [ML — model evaluation & feature selection](../../ml/README.md) ($\chi^2$ test of independence, significance comparisons) |

## Front Prompt
Define Type I/II errors, $p$-value, and the test statistics & degrees of freedom for $Z$, $t$, and $\chi^2$ tests.

## Core Card Content
- **Errors & Power:**
  - **Type I ($\alpha$):** $P(\text{reject } H_0 \mid H_0 \text{ true})$ (false positive / significance level).
  - **Type II ($\beta$):** $P(\text{fail to reject } H_0 \mid H_1 \text{ true})$ (false negative).
  - **Power:** $1 - \beta = P(\text{reject } H_0 \mid H_1 \text{ true})$.
- **$p$-value rule:** Reject $H_0$ iff $p \le \alpha$ (smaller $p$-value $=$ stronger evidence against $H_0$).
- **$Z$-test (known $\sigma$):**
  $$Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}}$$
- **One-sample $t$-test (unknown $\sigma$):**
  $$t = \frac{\bar{X} - \mu_0}{s / \sqrt{n}}, \qquad \text{df} = n - 1$$
- **Chi-Squared ($\chi^2$) Test:**
  $$\chi^2 = \sum \frac{(O_i - E_i)^2}{E_i}$$
  - **Goodness-of-fit:** $\text{df} = k - 1 - m$ ($k$ categories, $m$ estimated parameters).
  - **Independence on $r \times c$ contingency table:** $\text{df} = (r - 1)(c - 1)$.

> **Exam Trap:** $p$-value is **not** $P(H_0 \text{ is true} \mid \text{data})$; it is $P(\text{data as extreme or more} \mid H_0 \text{ is true})$.

## Deeper Explanation
- **2×2 decision matrix:**
  | Decision \ Reality | $H_0$ True | $H_1$ True |
  | :--- | :---: | :---: |
  | **Fail to reject $H_0$** | Correct ($1 - \alpha$) | Type II error ($\beta$) |
  | **Reject $H_0$** | Type I error ($\alpha$) | Correct — Power ($1 - \beta$) |
  Notice lowering $\alpha$ (stricter rejection threshold) reduces Type I error but *increases* $\beta$ (lowers power) for a fixed sample size $n$.
- **One-sided vs two-sided critical values at $\alpha = 0.05$:**
  - One-sided $Z$: critical value is $z_{0.05} = 1.645$ (all 5% in one tail).
  - Two-sided $Z$: critical value is $z_{0.025} = 1.96$ (2.5% in each tail).
- **Why $\chi^2$ df $= (r - 1)(c - 1)$:** Given fixed row totals and column totals in an $r \times c$ table, once you fill $(r - 1)(c - 1)$ cells, the last row and last column are uniquely forced by subtraction. Expected count for cell $(i, j)$ is $E_{ij} = \dfrac{(\text{row } i \text{ total})(\text{col } j \text{ total})}{N}$.
- **Bonus variance test (from `p29`, `p40`):** For $H_0: \sigma^2 = \sigma_0^2$ under normality, $\chi^2 = \dfrac{(n - 1)s^2}{\sigma_0^2} \sim \chi^2_{n-1}$. Unlike $Z/t$ tests for large $n$, this test is *not* robust to non-normality.

## Simple Worked Example
A fair 4-sided die is rolled $80$ times with observed counts $O = [24, 16, 22, 18]$. Test fairness ($H_0$) at $\alpha = 0.05$ (critical $\chi^2_{3,\,0.05} = 7.815$).
1. **Expected counts under $H_0$:** $E_i = 80/4 = 20$ for all 4 faces.
2. **Pearson $\chi^2$ statistic:**
   $$\chi^2 = \frac{(24-20)^2}{20} + \frac{(16-20)^2}{20} + \frac{(22-20)^2}{20} + \frac{(18-20)^2}{20} = \frac{16 + 16 + 4 + 4}{20} = \frac{40}{20} = 2.0.$$
3. **Degrees of freedom:** $k = 4$, no estimated parameters ($m = 0$) $\implies \text{df} = 4 - 1 = 3$.
4. **Decision:** Since $2.0 < 7.815$, **fail to reject $H_0$**—there is insufficient evidence that the die is unfair.

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [P29](../../../Pyqs/maths/p29/README.md), [P36](../../../Pyqs/maths/p36/README.md), [P37](../../../Pyqs/maths/p37/README.md), [P38](../../../Pyqs/maths/p38/README.md), [P39](../../../Pyqs/maths/p39/README.md), [P40](../../../Pyqs/maths/p40/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All Maths Cards](../README.md) • [Next →](../card-09/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
