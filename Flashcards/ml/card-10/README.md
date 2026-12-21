# Card 10: Hard-Margin SVM & Geometric Margin

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M4 — Support Vector Machines (Hard/Soft Margin, Dual & Kernels) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Vector norms & Convexity) • Downstream: [Card 11](../card-11/README.md) (Soft Margin), [Card 12](../card-12/README.md) (Dual & Kernels) |

## Front Prompt
How does Hard-Margin SVM pick the "best" separating hyperplane, and what is the optimization problem?

## Core Card Content
**Why it works:** Infinitely many hyperplanes can separate linearly separable classes. SVM chooses the unique hyperplane that maximizes the street width (margin) between the closest positive and negative points, giving the largest safety buffer against test-time perturbations.

$$\text{Primal: } \min_{w, b} \frac{1}{2}\|w\|_2^2 \quad \text{subject to} \quad y_i(w^T x_i + b) \ge 1 \;\; \forall i \qquad \Big| \qquad \text{Total Margin Width} = \frac{2}{\|w\|_2}$$

- **Canonical scaling:** Setting the closest points (support vectors) to lie on $w^T x + b = \pm 1$ fixes the scale ambiguity of $(w, b)$. The perpendicular distance from each gutter to the hyperplane is $\frac{1}{\|w\|_2}$, so maximizing $\frac{2}{\|w\|_2}$ is equivalent to minimizing $\frac{1}{2}\|w\|_2^2$ (a convex quadratic program!).
- **Sparsity of solution:** Moving or deleting any non-support vector (points with $y_i(w^T x_i + b) > 1$) does **not** change the optimal hyperplane at all!

> **Exam Trap:** Always check whether a question asks for **margin width** ($\frac{2}{\|w\|}$) or **half-margin** (distance from hyperplane to nearest point, $\frac{1}{\|w\|}$). Also verify that labels are $y_i \in \{-1, +1\}$, not $\{0, 1\}$.

## Deeper Explanation
- **Deriving the distance formula:** Take any point $x_+$ on the positive gutter ($w^T x_+ + b = +1$) and project onto the hyperplane ($w^T x_0 + b = 0$) along the unit normal $\hat{w} = w / \|w\|_2$. Writing $x_+ = x_0 + r \frac{w}{\|w\|_2}$ and dotting with $w$ gives $w^T x_+ + b = r \|w\|_2 = 1 \implies r = \frac{1}{\|w\|_2}$. By symmetry, the negative gutter lies at distance $\frac{1}{\|w\|_2}$ on the opposite side, so total street width $= \frac{2}{\|w\|_2}$.
- **Why minimize $\frac{1}{2}\|w\|_2^2$ instead of maximizing $\frac{2}{\|w\|_2}$?** Maximizing $\frac{2}{\|w\|_2}$ is equivalent to minimizing $\|w\|_2$, which is equivalent to minimizing $\frac{1}{2}\|w\|_2^2$. Squaring removes the square root, makes the objective smooth and strictly convex in $w$, and the factor $\frac{1}{2}$ cancels cleanly when taking the gradient ($\nabla_w \frac{1}{2}\|w\|_2^2 = w$).
- **Minimum number of support vectors:** For non-degenerate separable data in $\mathbb{R}^d$, there are always at least $2$ support vectors (one from each class), and generically at most $d + 1$ support vectors determine a hyperplane uniquely.
- **Scale sensitivity:** Multiplying feature $x_1$ by $1000$ changes the Euclidean distance geometry, so the max-margin hyperplane changes completely—always standardize features before fitting an SVM!

## Simple Worked Example
Suppose a 2D dataset has positive support vector $x_+ = (1, 1)$ ($y = +1$) and negative support vector $x_- = (-1, -1)$ ($y = -1$).
1. **Optimal boundary by symmetry:** Midpoint is $(0, 0)$ and vector $x_+ - x_- = (2, 2)$ points normal to the separating line $x_1 + x_2 = 0$, so $w = c(1, 1)$ and $b = 0$.
2. **Apply canonical scaling:** $w^T x_+ + b = 1 \implies c(1 + 1) = 1 \implies c = 0.5$. Thus $w = (0.5, 0.5),\; b = 0$.
3. **Compute norm & margins:**
   $$\|w\|_2 = \sqrt{0.5^2 + 0.5^2} = \frac{1}{\sqrt{2}}$$
   - **Half-margin (one-sided):** $\frac{1}{\|w\|_2} = \sqrt{2} \approx 1.414$.
   - **Full margin width:** $\frac{2}{\|w\|_2} = 2\sqrt{2} \approx \mathbf{2.828}$ (matches Euclidean distance $\|(1,1) - (-1,-1)\|_2 = \sqrt{8}$!).

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q30](../../../Pyqs/ml/q30/README.md), [Q31](../../../Pyqs/ml/q31/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All ML Cards](../README.md) • [Next →](../card-11/README.md)
