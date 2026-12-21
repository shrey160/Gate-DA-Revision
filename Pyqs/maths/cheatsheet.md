# Engineering Mathematics — Master Formula Cheatsheet

> **Quick-Reference Warm-Up & Desk Reference** • GATE 2027 Data Science & AI (DA) — Sections 1–3
>
> **Navigation:** [All Maths PYQs](./README.md) • [Maths Flashcards](../../Flashcards/maths/README.md) • [Master Roadmap](../../INDEX.md)

*Conventions: All matrices are real; trigonometric arguments are in radians; $\ln$ denotes the natural logarithm ($\log_e$).*

---

## 1. Probability & Statistics — Core Laws & Inference

### Counting & Probability Axioms
- **Permutations & Combinations:**
  $$P(n, r) = \frac{n!}{(n - r)!}, \qquad C(n, r) = \binom{n}{r} = \frac{n!}{r!(n - r)!}$$
- **Multiset / Arrangements with Repetition:**
  $$\frac{n!}{n_1!\, n_2!\, \cdots\, n_k!}$$
- **Addition Rule (Inclusion–Exclusion):**
  $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Independence:**
  $$P(A \cap B) = P(A)P(B)$$
- **Bayes' Theorem:**
  $$P(A_k \mid B) = \frac{P(B \mid A_k)P(A_k)}{\sum_i P(B \mid A_i)P(A_i)}$$

### Moments & Conditioning
- **Variance:**
  $$\operatorname{Var}(X) = E[X^2] - (E[X])^2$$
- **Variance of a Linear Combination:**
  $$\operatorname{Var}(aX + bY) = a^2\operatorname{Var}(X) + b^2\operatorname{Var}(Y) + 2ab\operatorname{Cov}(X, Y)$$
- **Pearson Correlation Coefficient:**
  $$\rho = \frac{\operatorname{Cov}(X, Y)}{\sigma_X \sigma_Y} \in [-1, 1]$$
- **Tower Law (Law of Total Expectation):**
  $$E[Y] = E\big[E[Y \mid X]\big]$$
- **Eve's Law (Law of Total Variance):**
  $$\operatorname{Var}(Y) = E\big[\operatorname{Var}(Y \mid X)\big] + \operatorname{Var}\big(E[Y \mid X]\big)$$

### CLT, Confidence Intervals & Hypothesis Tests
- **Central Limit Theorem (CLT):**
  $$\bar{X} \approx \mathcal{N}\!\left(\mu, \frac{\sigma^2}{n}\right), \qquad \sum_{i=1}^n X_i \approx \mathcal{N}(n\mu, n\sigma^2)$$
- **$z$-Confidence Interval (known $\sigma$):**
  $$\bar{x} \pm z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$$
- **$t$-Confidence Interval (unknown $\sigma$):**
  $$\bar{x} \pm t_{\alpha/2,\, n-1}\frac{s}{\sqrt{n}}$$
- **Wald Proportion Confidence Interval:**
  $$\hat{p} \pm z_{\alpha/2}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$$
- **Variance Test Statistic:**
  $$\chi^2 = \frac{(n - 1)s^2}{\sigma_0^2} \sim \chi^2_{n-1}$$
- **Variance Confidence Interval:**
  $$\left[\frac{(n - 1)s^2}{q_{1 - \alpha/2}},\; \frac{(n - 1)s^2}{q_{\alpha/2}}\right]$$
- **Chi-Square Goodness-of-Fit / Independence:**
  $$\chi^2 = \sum \frac{(O - E)^2}{E} \qquad (\text{df} = k - 1 \text{ or } (r - 1)(c - 1))$$

### Standard Probability Distributions

| Distribution | PMF / PDF | Mean | Variance | Key Property |
| :--- | :--- | :---: | :---: | :--- |
| $\text{Binomial}(n, p)$ | $\binom{n}{k} p^k (1 - p)^{n-k}$ | $np$ | $np(1 - p)$ | Sum of $n$ i.i.d. $\text{Bernoulli}(p)$ |
| $\text{Poisson}(\lambda)$ | $\dfrac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ | Sum of independent Poissons adds $\lambda$ |
| $\text{Uniform}[a, b]$ | $\dfrac{1}{b - a}$ | $\dfrac{a + b}{2}$ | $\dfrac{(b - a)^2}{12}$ | Discrete $\{1, \dots, n\}$: $\operatorname{Var} = \dfrac{n^2 - 1}{12}$ |
| $\text{Exponential}(\lambda)$ | $\lambda e^{-\lambda x}\;(x \ge 0)$ | $\dfrac{1}{\lambda}$ | $\dfrac{1}{\lambda^2}$ | $P(X > t) = e^{-\lambda t}$ (memoryless) |
| $\text{Normal}(\mu, \sigma^2)$ | $\dfrac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ | $Z = \dfrac{X - \mu}{\sigma}$; $\Phi(-a) = 1 - \Phi(a)$ |

> **Related Flashcards:** [Cards 01–08](../../Flashcards/maths/README.md) • **Practice PYQs:** [P01–P46](./p01/README.md)

---

## 2. Linear Algebra — Subspaces, Determinants, Eigen, Projections & SVD

### Rank–Nullity & Four Fundamental Subspaces
- For $A \in \mathbb{R}^{m \times n}$ with $\operatorname{rank}(A) = r$:
  $$\dim \mathcal{N}(A) = n - r, \qquad \dim \mathcal{N}(A^T) = m - r$$
- **One-to-one (injective)** $\iff r = n$
- **Onto $\mathbb{R}^m$ (surjective)** $\iff r = m$

### Determinants & Special Matrices
- **Scaling & Inverse:** $\det(cA_{n \times n}) = c^n \det(A)$, $\quad \det(A^{-1}) = \dfrac{1}{\det(A)}$
- **Block Triangular Determinant:**
  $$\det\!\begin{bmatrix} B & C \\ 0 & D \end{bmatrix} = \det(B)\det(D)$$
- **Matrix Determinant Lemma:**
  $$\det(A + uu^T) = \det(A)\big(1 + u^T A^{-1} u\big)$$
- **Orthogonal Matrix ($Q^T Q = I$):** $Q^{-1} = Q^T$, $\|Qx\| = \|x\|$, $\det(Q) = \pm 1$, real $\lambda = \pm 1$.
- **Idempotent Matrix ($P^2 = P$):** $\lambda \in \{0, 1\}$, $\operatorname{rank}(P) = \operatorname{trace}(P)$.
- **Orthogonal Projection:** $P^2 = P \text{ and } P^T = P \iff P^T P = P$.

### Projections & Least Squares
- **Projection onto a line spanned by $u$:**
  $$\operatorname{proj}_u(b) = \frac{u^T b}{u^T u}\,u$$
- **Projection onto $\mathcal{C}(A)$ & Normal Equations:**
  $$A^T A \hat{x} = A^T b \implies A^T(b - A\hat{x}) = 0$$
- **Pivoted LU Decomposition:**
  $$PA = LU$$

### Eigenvalues, Quadratic Forms & SVD
- **Characteristic Equation:** $\det(A - \lambda I) = 0$
- **Trace & Determinant:** $\sum \lambda_i = \operatorname{tr}(A)$, $\quad \prod \lambda_i = \det(A)$
- **Matrix Polynomials:** $p(A)$ has eigenvalues $p(\lambda_i)$.
- **Spectral Theorem (Symmetric $A$):** $A = Q\Lambda Q^T$ (real $\lambda$, orthogonal eigenvectors).
- **Sylvester's Criterion (Positive Definite):** All leading principal minors $\Delta_k > 0$.
- **Singular Value Decomposition ($A_{m \times n} = U\Sigma V^T$):**
  $$\sigma_i = \sqrt{\lambda_i(A^T A)}, \quad \operatorname{rank}(A) = \#\{\sigma_i > 0\}, \quad \|A\|_2 = \sigma_1, \quad \|A^+\|_2 = \frac{1}{\sigma_{\min > 0}}$$

> **Related Flashcards:** [Cards 09–15](../../Flashcards/maths/README.md) • **Practice PYQs:** [L01–L40](./l01/README.md)

---

## 3. Calculus & Optimization — Limits, Derivatives, Taylor & Convexity

### Core Limits
As $x \to 0$:
$$\frac{\sin(kx)}{x} \to k, \qquad \frac{1 - \cos x}{x^2} \to \frac{1}{2}, \qquad \frac{e^x - 1}{x} \to 1$$
$$\frac{\ln(1 + kx)}{x} \to k, \qquad \frac{e^x - 1 - x}{x^2} \to \frac{1}{2}$$
As $x \to \infty$:
$$\left(1 + \frac{a}{x}\right)^{bx} \to e^{ab}$$

### Continuity, Derivatives & Mean Value Theorem
- **Continuous on $[a, b]$** $\implies$ Bounded, achieves Global Max/Min (**EVT**), satisfies **IVT**.
- **Differentiable $\implies$ Continuous** (converse is false, e.g., $|x|$, $x\sin(1/x)$).
- **Logarithmic Differentiation:** $(x^x)' = x^x(\ln x + 1)$.
- **Inverse Function Derivative:** $(f^{-1})'(b) = \dfrac{1}{f'(a)}$ where $f(a) = b$.
- **Mean Value Theorem (MVT):** $f'(c) = \dfrac{f(b) - f(a)}{b - a}$.

### Taylor / Maclaurin Series & Remainder
$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x - a)^n, \qquad |R_n| \le \frac{M|x - a|^{n+1}}{(n + 1)!}$$

**Standard Expansions to Memorize:**
- $e^x = 1 + x + \dfrac{x^2}{2!} + \dfrac{x^3}{3!} + \cdots$
- $\cos x = 1 - \dfrac{x^2}{2!} + \dfrac{x^4}{4!} - \cdots$
- $\sin x = x - \dfrac{x^3}{3!} + \cdots$
- $\ln(1 + x) = x - \dfrac{x^2}{2} + \dfrac{x^3}{3} - \cdots \quad (-1 < x \le 1)$
- $\sqrt{1 + x} = 1 + \dfrac{x}{2} - \dfrac{x^2}{8} + \cdots$

### Extrema & Convexity
- **Closed Interval $[a, b]$:** Test all interior critical points **plus both endpoints**.
- **Higher-Order Test:** $f'(0) = f''(0) = 0$ is inconclusive — check the first nonzero $f^{(k)}(0)$:
  - $k$ even $\implies$ local extremum
  - $k$ odd $\implies$ inflection point
- **Inflection Point:** Requires $f''$ to **change sign**.
- **Convexity:**
  - Twice-differentiable convex $\iff f'' \ge 0$
  - Differentiable convex + $f'(x^*) = 0 \implies$ global minimum
  - Strictly convex $\implies$ at most $1$ global minimum
- **AM–GM Inequality:** $x + \dfrac{a}{x} \ge 2\sqrt{a}$ for $x > 0, \; a > 0$.

> **Related Flashcards:** [Cards 16–21](../../Flashcards/maths/README.md) • **Practice PYQs:** [C01–C40](./c01/README.md)

---

*Source: `GATE_DA_Maths_Revision_Bank.pdf`, Page 2 of 20.*
