# Card 11: Soft-Margin SVM, Slack Variables & Hinge Loss

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M4 — Support Vector Machines (Hard/Soft Margin, Dual & Kernels) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Upstream: [Card 03](../card-03/README.md) (Regularization trade-off: $C \approx 1/\lambda$), [Card 10](../card-10/README.md) (Hard Margin) • Downstream: [Card 16](../card-16/README.md) (Bias–Variance) |

## Front Prompt
How does Soft-Margin SVM handle overlapping classes/outliers, and how does the hyperparameter $C$ control bias–variance?

## Core Card Content
**Why it works:** Real data is noisy and rarely perfectly separable. Soft-Margin SVM introduces non-negative slack variables $\xi_i \ge 0$ that allow points to violate the margin (or even be misclassified) at a linear penalty controlled by $C > 0$.

$$\min \frac{1}{2}\|w\|_2^2 + C \sum \xi_i \quad \text{s.t.} \quad y_i(w^T x_i + b) \ge 1 - \xi_i, \;\; \xi_i \ge 0$$

$$\text{Unconstrained view (Hinge Loss): } \min \frac{1}{2}\|w\|_2^2 + C \sum \max\!\bigl(0,\; 1 - y_i(w^T x_i + b)\bigr)$$

- **Interpreting $\xi_i$:** $\xi_i = 0 \to$ strictly outside or on margin; $0 < \xi_i < 1 \to$ inside margin but still on the correct side; $\xi_i = 1 \to$ on the hyperplane; $\xi_i > 1 \to$ misclassified.
- **Role of $C$:** Large $C$ heavily punishes violations $\to$ narrow margin, fewer training errors, low bias / high variance (approaches hard-margin as $C \to \infty$). Small $C$ tolerates violations $\to$ wider margin, more support vectors, higher bias / lower variance.

> **Exam Trap:** $C$ in SVM behaves as the **inverse** of Ridge's $\lambda$ ($C \approx 1/\lambda$): increasing $C$ **reduces** regularization!

## Deeper Explanation
- **Equivalence to Hinge Loss:** For fixed $(w, b)$, the smallest valid slack variable satisfying both $\xi_i \ge 0$ and $\xi_i \ge 1 - y_i(w^T x_i + b)$ is literally $\xi_i^* = \max\bigl(0,\, 1 - y_i(w^T x_i + b)\bigr)$. Substituting $\xi_i^*$ directly turns the constrained QP into regularized empirical risk minimization with **Hinge Loss**.
- **Hinge loss vs. Logistic (Log) loss vs. 0–1 loss:**
  - **0–1 loss** penalizes only misclassifications ($y f(x) < 0$), is non-convex and flat almost everywhere.
  - **Hinge loss** is a convex upper bound on 0–1 loss that becomes **exactly zero** once $y f(x) \ge 1$ — producing *sparse* support vectors.
  - **Log loss** $\ln(1 + e^{-y f(x)})$ is smooth and strictly positive everywhere (never exactly zero), so every point contributes to the logistic regression fit, and logistic outputs are calibrated probabilities (unlike raw SVM margins!).
- **Upper bound on training errors:** Since every misclassified point has $\xi_i > 1$ (and all $\xi_i \ge 0$), $\sum \xi_i$ is always an upper bound on the number of training misclassifications!
- **One-sided vs. raw score trap:** Hinge loss uses the *functional* margin $y_i f(x_i) = y_i(w^T x_i + b)$, **not** the normalized geometric margin $y_i f(x_i) / \|w\|_2$.

## Simple Worked Example
Three training examples have functional margins $y_i f(x_i) = 1.4,\; 0.3,\; -0.4$. Compute each slack variable $\xi_i$, classify its geometric region, and find total hinge loss (plus penalty for $C = 2$):
1. **$y_1 f(x_1) = 1.4$:** $\xi_1 = \max(0, 1 - 1.4) = \mathbf{0}$ (strictly outside margin, correct, non-SV).
2. **$y_2 f(x_2) = 0.3$:** $\xi_2 = \max(0, 1 - 0.3) = \mathbf{0.7}$ (inside margin, still correctly classified).
3. **$y_3 f(x_3) = -0.4$:** $\xi_3 = \max(0, 1 - (-0.4)) = \mathbf{1.4}$ (misclassified, since $\xi_3 > 1$).
4. **Summed hinge loss:** $0 + 0.7 + 1.4 = \mathbf{2.1}$. (Notice number of misclassifications $= 1 \le 2.1$!)
5. **Slack penalty at $C = 2$:** $C \sum \xi_i = 2(2.1) = \mathbf{4.2}$.

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q32](../../../Pyqs/ml/q32/README.md), [Q33](../../../Pyqs/ml/q33/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All ML Cards](../README.md) • [Next →](../card-12/README.md)
