# Card 06: Master Table of Standard Distributions

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M3 — Standard Distributions, CLT & Hypothesis Testing |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 08 (Bernoulli/Gaussian Naive Bayes)](../../ml/card-08/README.md), [ML — Card 09 (LDA multivariate Gaussian)](../../ml/card-09/README.md), [AI — Bayes Nets](../../ai/README.md) |

## Front Prompt
Recall the PMF/PDF, Mean, Variance, and key property of every GATE DA distribution.

## Core Card Content

| Distribution | PMF / PDF | Mean | Variance | Key Fact |
| :--- | :--- | :---: | :---: | :--- |
| **$\operatorname{Bernoulli}(p)$** | $p^x(1 - p)^{1-x}$ ($x \in \{0, 1\}$) | $p$ | $p(1 - p)$ | 1 trial |
| **$\operatorname{Binomial}(n, p)$** | $C(n, k)\,p^k(1 - p)^{n-k}$ | $np$ | $np(1 - p)$ | Sum of $n$ i.i.d. Bern. |
| **$\operatorname{Poisson}(\lambda)$** | $e^{-\lambda}\lambda^k / k!$ | $\lambda$ | $\lambda$ | Mean $=$ Var |
| **$\operatorname{Uniform}(a, b)$** | $1 / (b - a)$ | $(a + b)/2$ | $(b - a)^2 / 12$ | Flat density |
| **$\operatorname{Exponential}(\lambda)$** | $\lambda e^{-\lambda x}$ ($x \ge 0$) | $1/\lambda$ | $1/\lambda^2$ | Memoryless |
| **$\operatorname{Normal}(\mu, \sigma^2)$** | $\dfrac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2 / (2\sigma^2)}$ | $\mu$ | $\sigma^2$ | 68–95–99.7% rule |

> **Exam Trap:** Exponential memorylessness: $P(X > s + t \mid X > s) = P(X > t) = e^{-\lambda t}$. Sum of independent $\operatorname{Poisson}(\lambda_1) + \operatorname{Poisson}(\lambda_2) \sim \operatorname{Poisson}(\lambda_1 + \lambda_2)$.

## Deeper Explanation
- **How the discrete family connects:** $\operatorname{Bernoulli}(p)$ is one coin flip. Add $n$ independent ones to get $\operatorname{Binomial}(n, p)$. Take $n \to \infty, p \to 0$ with $np = \lambda$ fixed and you get $\operatorname{Poisson}(\lambda)$—the distribution of rare event counts in a fixed interval.
- **How Poisson and Exponential connect:** If arrivals follow a Poisson process at rate $\lambda$ per unit time, then the *count* of arrivals in time $t$ is $\operatorname{Poisson}(\lambda t)$, and the *waiting time* between consecutive arrivals is $\operatorname{Exponential}(\lambda)$.
- **Rate vs scale warning:** GATE DA typically parameterizes $\operatorname{Exponential}(\lambda)$ by **rate** $\lambda$ ($E[X] = 1/\lambda$), NOT scale $\beta = 1/\lambda$. Always check whether the problem gives "rate $\lambda$" or "mean $\mu$"!
- **Normal 68–95–99.7% rule:** Roughly $68\%$ within $\mu \pm 1\sigma$, $95\%$ within $\mu \pm 2\sigma$ (precisely $1.96\sigma$), and $99.7\%$ within $\mu \pm 3\sigma$. Also, linear combinations of independent Normals are *exactly* Normal: $aX + bY \sim \mathcal{N}(a\mu_X + b\mu_Y,\; a^2\sigma_X^2 + b^2\sigma_Y^2)$.
- **Bonus discrete uniform:** On $\{1, 2, \dots, n\}$, $E[X] = (n + 1)/2$ and $\operatorname{Var}(X) = (n^2 - 1)/12$ (tested in `p23`).

## Simple Worked Example
A server receives requests according to a Poisson process at rate $\lambda = 3$ per minute.
1. **Counts in 1 minute:** $N \sim \operatorname{Poisson}(3)$, so $E[N] = \operatorname{Var}(N) = 3$.
   $$P(N \le 1) = P(N=0) + P(N=1) = e^{-3} + 3e^{-3} = 4e^{-3} \approx 0.199.$$
2. **Sum over 2 independent minutes:** $N_1 + N_2 \sim \operatorname{Poisson}(3 + 3) = \operatorname{Poisson}(6)$.
3. **Wait time $T$ until next request:** $T \sim \operatorname{Exp}(\lambda = 3)$ minutes, so $E[T] = 1/3$ min ($20$ s), $\operatorname{Var}(T) = 1/9\text{ min}^2$.
   If you have already waited $1$ minute with no request, the probability of waiting *another* $0.5$ minutes is simply $P(T > 1.5 \mid T > 1) = P(T > 0.5) = e^{-3(0.5)} = e^{-1.5} \approx 0.223$.

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [P21](../../../Pyqs/maths/p21/README.md), [P22](../../../Pyqs/maths/p22/README.md), [P23](../../../Pyqs/maths/p23/README.md), [P24](../../../Pyqs/maths/p24/README.md), [P25](../../../Pyqs/maths/p25/README.md), [P26](../../../Pyqs/maths/p26/README.md), [P27](../../../Pyqs/maths/p27/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All Maths Cards](../README.md) • [Next →](../card-07/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
