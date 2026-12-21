# Card 23: Principal Component Analysis (PCA): Variance & Error Views

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M8 — Unsupervised Learning: k-Means, k-Medoids, Hierarchical & PCA |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 16 |
| **Related Checkpoint(s)** | [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Eigenvalues & PSD), [Maths — Card 15](../../maths/card-15/README.md) (SVD `A = UΣVᵀ`), [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Scaling) • Compare with: [Card 09](../card-09/README.md) (LDA) |

## Front Prompt
State the two equivalent formulations of PCA, its exact algorithm, and the SVD connection.

## Core Card Content
**Why it works:** PCA finds a new orthogonal coordinate system where the 1st axis (PC1) captures the maximum possible variance of the data, PC2 captures the maximum remaining variance orthogonal to PC1, and so on. Equivalently, projecting onto the top-$k$ PCs **minimizes the mean squared reconstruction error**!

$$\text{Center data: } X_c = X - \mathbf{1}\mu^T \qquad \Big| \qquad \text{Covariance: } S = \frac{1}{n} X_c^T X_c \;\; \left(\text{or } \frac{1}{n - 1}\right)$$

$$\text{Eigen-decomp: } S v_i = \lambda_i v_i \;\; (\lambda_1 \ge \lambda_2 \ge \cdots \ge \lambda_d \ge 0) \qquad \Big| \qquad \text{Projected coords: } Z = X_c V_k$$

- **SVD connection:** If $X_c = U \Sigma V^T$, the right singular vectors (columns of $V$) are the principal components, $\lambda_i = \sigma_i^2 / n$ (or $\sigma_i^2 / (n - 1)$ for sample covariance), and projected coordinates are simply $Z_k = U_k \Sigma_k$ — faster and numerically stabler than forming $X_c^T X_c$!
- **Variance & Reconstruction Error:** Total variance $= \operatorname{tr}(S) = \sum_{i=1}^d \lambda_i$. Fraction explained by top $k$ PCs $= \frac{\sum_{i=1}^k \lambda_i}{\sum_{i=1}^d \lambda_i}$. Mean squared reconstruction error $= \sum_{i=k+1}^d \lambda_i$ (exact sum of dropped eigenvalues!).

> **Exam Trap:** Always **mean-center** before PCA (otherwise PC1 points toward the data mean instead of maximum spread!). Also **standardize** features if units differ, since PCA is NOT scale-invariant. Projected PCs are **uncorrelated** ($\operatorname{Cov}(Z_i, Z_j) = 0$), but not necessarily statistically independent unless data is Gaussian.

## Deeper Explanation
- **Denominator watch ($n$ vs. $n - 1$):** Check every GATE NAT question carefully!
  - If sample covariance uses $S = \frac{1}{n - 1} X_c^T X_c$, then $\lambda_k = \frac{\sigma_k^2}{n - 1}$.
  - If population covariance uses $S = \frac{1}{n} X_c^T X_c$, then $\lambda_k = \frac{\sigma_k^2}{n}$.
  - Either way, **variance-explained ratios** $\frac{\lambda_k}{\sum \lambda_j} = \frac{\sigma_k^2}{\sum \sigma_j^2}$ are identical!
- **Maximum number of positive-variance PCs:** Centering $n$ rows introduces 1 linear constraint ($\sum_{i=1}^n x_i = 0$), so $\operatorname{rank}(X_c) \le \min(n - 1, d)$. Therefore, there are **at most $\min(n - 1, d)$** strictly positive eigenvalues!
- **Sign ambiguity of eigenvectors:** If $v_k$ is a unit loading vector, so is $-v_k$. Flipping both the loading ($v_k \to -v_k$) and its scores ($z_k = X_c v_k \to -z_k$) leaves the reconstruction $(-z_k)(-v_k^T) = z_k v_k^T$ completely unchanged!
- **Pythagorean equivalence:** Because $V$ is orthogonal, for any centered point $\|x\|_2^2 = \sum_{i=1}^d z_i^2 = \underbrace{\sum_{i=1}^k z_i^2}_{\text{retained}} + \underbrace{\sum_{i=k+1}^d z_i^2}_{\text{recon. error}}$. Maximizing retained variance and minimizing dropped squared error are literally the exact same optimization problem!

## Simple Worked Example
Sample covariance matrix is $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$:
1. **Eigenvalues & unit loadings:**
   - $\lambda_1 = 2 + 1 = \mathbf{3}$ with $v_1 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ 1 \end{bmatrix}$ (PC1).
   - $\lambda_2 = 2 - 1 = \mathbf{1}$ with $v_2 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ -1 \end{bmatrix}$ (PC2).
2. **Variance explained by PC1:** $\frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{3}{3 + 1} = \mathbf{0.75}$ ($75\%$). Expected MSRE $= \lambda_2 = \mathbf{1}$.
3. **Project & reconstruct a single centered point $x = (2, 0)^T$ using PC1 only:**
   - Score: $z_1 = x^T v_1 = \frac{2(1) + 0(1)}{\sqrt{2}} = \sqrt{2}$.
   - Reconstruction: $\hat{x} = z_1 v_1 = \sqrt{2}\cdot \frac{1}{\sqrt{2}}(1, 1)^T = (1, 1)^T$.
   - Residual: $x - \hat{x} = (2, 0)^T - (1, 1)^T = (1, -1)^T \implies$ squared reconstruction error $= 1^2 + (-1)^2 = \mathbf{2}$.

## Practice & Cross-Links
- **Checkpoints:** [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [Q57](../../../Pyqs/ml/q57/README.md), [Q58](../../../Pyqs/ml/q58/README.md), [Q59](../../../Pyqs/ml/q59/README.md), [Q60](../../../Pyqs/ml/q60/README.md)
- **Navigation:** [← Previous](../card-22/README.md) • [All ML Cards](../README.md) • [Next →](../card-24/README.md)
