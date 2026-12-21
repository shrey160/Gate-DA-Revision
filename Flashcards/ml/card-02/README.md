# Card 02: Multiple Linear Regression & Geometry of OLS

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M1 — Simple Linear, Multiple Linear & Ridge Regression |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | — *(See [Q1](../checkpoints/README.md#checkpoint-q1) for 1D OLS)* |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Eigenvalues & PSD), [Maths — Card 15](../../maths/card-15/README.md) (SVD) • Downstream: [Card 03](../card-03/README.md) (Ridge), [Card 17](../card-17/README.md) (Hat matrix LOOCV shortcut) |

## Front Prompt
State the Normal Equations for multiple linear regression, their geometric meaning, and when OLS fails.

## Core Card Content
**Why it works:** With design matrix $X \in \mathbb{R}^{n \times d}$ (including a column of 1s for bias), every prediction $\hat{y} = Xw$ lies inside the column space $\mathcal{C}(X)$. Minimizing $\|y - Xw\|_2^2$ orthogonally projects $y$ onto $\mathcal{C}(X)$, forcing the residual vector $e = y - \hat{y}$ to be perpendicular to every feature column.

$$\text{Normal Eq: } X^T X w = X^T y \implies \hat{w} = (X^T X)^{-1} X^T y \qquad \Big| \qquad \text{Hat matrix: } H = X(X^T X)^{-1} X^T \;\; (\hat{y} = Hy)$$

- **Orthogonality property:** $X^T(y - X\hat{w}) = 0$, which also implies $\hat{y}^T e = 0$.
- **When $(X^T X)^{-1}$ does not exist:** When features are linearly dependent (perfect multicollinearity) or when $d > n$ (more features than samples). Even near-collinearity makes eigenvalues of $X^T X$ tiny, blowing up weight variance $\operatorname{Var}(\hat{w}) = \sigma^2 (X^T X)^{-1}$.
- **Gauss–Markov Theorem:** Under zero-mean, uncorrelated, constant-variance (homoscedastic) errors, OLS is **BLUE** (*Best Linear Unbiased Estimator* — minimum variance among all linear unbiased estimators).

> **Exam Trap:** Under Gaussian noise $\varepsilon \sim \mathcal{N}(0, \sigma^2 I)$, minimizing squared error (OLS) is mathematically identical to Maximum Likelihood Estimation (MLE).

## Deeper Explanation
- **Key properties of the Hat matrix $H = X(X^TX)^{-1}X^T$:** Because $H$ is an orthogonal projection onto $\mathcal{C}(X)$, it is **symmetric** ($H^T = H$) and **idempotent** ($H^2 = H$). Its eigenvalues are only $0$ and $1$, and for full column rank $d$, $\operatorname{tr}(H) = \operatorname{rank}(H) = d$ (the effective degrees of freedom). Its diagonal entries satisfy $0 \le h_{ii} \le 1$ (and if an intercept column is included, $h_{ii} \ge 1/n$).
- **Nonunique $\hat{w}$ vs. unique $\hat{y}$:** When $X$ is rank-deficient (e.g., two identical columns), $(X^TX)^{-1}$ fails to exist and infinitely many weight vectors $\hat{w}$ solve the normal equations (differing by any vector in $\ker(X)$). Yet the fitted prediction vector $\hat{y} = X\hat{w}$—the orthogonal projection of $y$ onto $\mathcal{C}(X)$—is **always unique**.
- **Pythagorean theorem for residuals:** Because $\hat{y} \perp e$, $\|y\|_2^2 = \|\hat{y}\|_2^2 + \|e\|_2^2$. When an intercept is included, the column of all 1s is in $\mathcal{C}(X)$, so $\mathbf{1}^T e = \sum e_i = 0$ and $(y - \bar{y}\mathbf{1}) = (\hat{y} - \bar{y}\mathbf{1}) + e$ gives $\mathrm{SST} = \mathrm{SSE} + \mathrm{SSR}$.
- **Gauss–Markov caveat:** Gauss–Markov does **not** require Gaussian noise! Gaussian noise is only needed to equate OLS with MLE and to perform exact $t$/$F$ hypothesis tests. Also, BLUE only restricts to *unbiased* estimators—biased estimators like Ridge can achieve strictly lower total MSE.

## Simple Worked Example
Fit a no-intercept model $\hat{y} = w_1 x_1 + w_2 x_2$ to rows of $X$: $(1, 0)$, $(0, 1)$, $(1, 1)$ with $y = (1, 2, 2)^T$, and check orthogonality $X^T e = 0$:
1. **Compute $X^T X$ and $X^T y$:**
   $$X^T X = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad X^T y = \begin{bmatrix} 1 + 0 + 2 \\ 0 + 2 + 2 \end{bmatrix} = \begin{bmatrix} 3 \\ 4 \end{bmatrix}$$
2. **Invert $X^T X$:** $\det = 4 - 1 = 3$, so
   $$\hat{w} = \frac{1}{3} \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \begin{bmatrix} 3 \\ 4 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} 2 \\ 5 \end{bmatrix} = \begin{bmatrix} 2/3 \\ 5/3 \end{bmatrix}$$
3. **Predictions & residuals:** $\hat{y} = X\hat{w} = (2/3,\; 5/3,\; 7/3)^T$, so $e = y - \hat{y} = (1/3,\; 1/3,\; -1/3)^T$.
4. **Verify orthogonality:**
   $$X^T e = \begin{bmatrix} 1/3 + 0 - 1/3 \\ 0 + 1/3 - 1/3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}, \qquad \hat{y}^T e = \frac{2 + 5 - 7}{9} = 0$$
   Every column of $X$ and the fitted vector $\hat{y}$ are strictly perpendicular to $e$.

## Practice & Cross-Links
- **Checkpoints:** *(Review [Q1](../checkpoints/README.md#checkpoint-q1) and [PYQ Q43](../../../Pyqs/ml/q43/README.md) for hat-matrix LOOCV)*
- **Related PYQs:** [Q09](../../../Pyqs/ml/q09/README.md), [Q10](../../../Pyqs/ml/q10/README.md), [Q11](../../../Pyqs/ml/q11/README.md), [Q43](../../../Pyqs/ml/q43/README.md)
- **Navigation:** [← Previous](../card-01/README.md) • [All ML Cards](../README.md) • [Next →](../card-03/README.md)
