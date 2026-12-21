# Card 12: SVM Dual Formulation, KKT Conditions & Kernel Trick

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M4 — Support Vector Machines (Hard/Soft Margin, Dual & Kernels) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Positive Semi-Definite Matrices), [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Scaling for RBF/Poly kernels) |

## Front Prompt
Why solve the SVM Dual problem, what do the Lagrange multipliers $\alpha_i$ tell us, and how does the Kernel Trick enable nonlinear boundaries?

## Core Card Content
**Why it works:** In the Dual formulation, data points appear only inside pairwise dot products $x_i^T x_j$. By replacing $x_i^T x_j$ with a Kernel function $K(x_i, x_j) = \phi(x_i)^T \phi(x_j)$, we implicitly fit a linear SVM in a high- (or infinite-) dimensional feature space without ever computing $\phi(x)$ explicitly!

$$\text{Dual: } \max_\alpha \sum \alpha_i - \frac{1}{2} \sum_i \sum_j \alpha_i \alpha_j y_i y_j K(x_i, x_j) \quad \text{s.t.} \quad 0 \le \alpha_i \le C \;\text{ and }\; \sum \alpha_i y_i = 0$$

$$\text{Weights \& Prediction: } w = \sum \alpha_i y_i \phi(x_i) \qquad \Big| \qquad f(x) = \operatorname{sign}\!\left(\sum_{i \in \text{SV}} \alpha_i y_i K(x_i, x) + b\right)$$

- **KKT / Support Vectors:** $\alpha_i = 0 \to$ non-SV (outside margin); $0 < \alpha_i < C \to$ free SV lying **exact**ly on the margin ($\xi_i = 0$, used to solve for $b$); $\alpha_i = C \to$ bounded SV inside margin or misclassified ($\xi_i \ge 0$).
- **Standard Kernels (Mercer's condition: Gram matrix $K$ is symmetric PSD):** Linear $x^T z$; Polynomial $(x^T z + c)^p$ (dim $\binom{d + p}{p}$); RBF/Gaussian $\exp(-\gamma \|x - z\|_2^2)$ (maps to infinite-dimensional space; large $\gamma \to$ wiggly boundary / overfitting).

> **Exam Trap:** Valid kernels are closed under positive scaling, addition, and multiplication ($K_1 + K_2$, $K_1 \cdot K_2$), but **NOT** subtraction ($K_1 - K_2$ may lose positive semi-definiteness).

## Deeper Explanation
- **Exact KKT complementary slackness:** Two conditions determine every point's role:
  1. $\alpha_i \bigl[y_i(w^T \phi(x_i) + b) - 1 + \xi_i\bigr] = 0$
  2. $(C - \alpha_i) \xi_i = 0$
  - If $\alpha_i = 0$, the point cannot violate the margin and contributes zero to $w$.
  - If $0 < \alpha_i < C$, condition (2) forces $\xi_i = 0$ and condition (1) forces $y_i f(x_i) = 1$ (on the exact gutter, letting you solve $b = y_i - \sum_j \alpha_j y_j K(x_j, x_i)$).
  - If $\alpha_i = C$, the point can sit on the margin ($\xi_i = 0$), inside the margin ($0 < \xi_i < 1$), or be misclassified ($\xi_i > 1$).
- **Role of $\gamma$ in RBF kernel $K(x, z) = e^{-\gamma \|x - z\|_2^2}$:** Since $\gamma = \frac{1}{2\sigma^2}$:
  - **Very large $\gamma$** (tiny $\sigma$): each support vector only influences its immediate neighborhood $\to$ narrow peaks, wiggly island-like decision boundary (**low bias, high variance / overfitting**).
  - **Very small $\gamma$** (huge $\sigma$): Gaussian becomes wide and flat $\to$ smoother, nearly linear boundary (**high bias, low variance / underfitting**).
- **Mercer's theorem trap:** Symmetry alone ($K(x, z) = K(z, x)$) is **necessary but NOT sufficient**! The Gram matrix $K_{ij} = K(x_i, x_j)$ must be **positive semi-definite** ($v^T K v \ge 0$ for all $v$) for every finite set of inputs. Also, $e^{K(x, z)}$ is valid (since its Taylor series uses only positive sums and products of $K$), and SVM scores are *uncalibrated* distances—not probabilities!

## Simple Worked Example
For $x = [1, 2]^T$ and $z = [3, -1]^T$:
1. **Linear kernel:** $K_{\text{lin}}(x, z) = x^T z = 1(3) + 2(-1) = \mathbf{1}$.
2. **Homogeneous quadratic kernel:** $K(x, z) = (x^T z)^2 = 1^2 = \mathbf{1}$.
   - Explicit map $\phi(x) = [x_1^2,\; x_2^2,\; \sqrt{2} x_1 x_2]^T$ has dimension $\binom{d + p - 1}{p} = \binom{3}{2} = 3$.
   - Verify: $\phi(x) = [1, 4, 2\sqrt{2}]^T$, $\phi(z) = [9, 1, -3\sqrt{2}]^T \implies \phi(x)^T\phi(z) = 9 + 4 - 12 = \mathbf{1}$.
3. **RBF kernel ($\gamma = 0.5$):** $\|x - z\|_2^2 = (1-3)^2 + (2-(-1))^2 = 4 + 9 = 13$, so
   $$K_{\text{RBF}}(x, z) = e^{-0.5 \times 13} = e^{-6.5} \approx \mathbf{0.00150}$$
   *(Note: $K_{\text{RBF}}(x, x) = e^0 = 1$ for every point!)*

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q33](../../../Pyqs/ml/q33/README.md), [Q30](../../../Pyqs/ml/q30/README.md), [Q31](../../../Pyqs/ml/q31/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All ML Cards](../README.md) • [Next →](../card-13/README.md)
