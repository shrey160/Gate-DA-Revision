# Card 07: k-Nearest Neighbour (k-NN)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M3 — k-NN, Naive Bayes & Linear Discriminant Analysis (LDA) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Upstream: [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Min–Max & Z-Score Scaling) • Downstream: [Card 16](../card-16/README.md) (Bias–Variance), [Card 23](../card-23/README.md) (PCA to mitigate curse of dimensionality) |

## Front Prompt
How does k-NN make predictions, how does $k$ control bias–variance, and why does dimensionality hurt it?

## Core Card Content
**Why it works:** k-NN makes no assumptions about the global functional form of the boundary (non-parametric). It simply memorizes the training set (lazy learner: $O(1)$ training, $O(nd)$ query) and assumes nearby points share similar labels — majority vote for classification, average for regression.

$$\text{Minkowski: } d_p(x, z) = \left(\sum |x_i - z_i|^p\right)^{1/p} \quad \Big| \quad p = 1: \text{Manhattan},\;\; p = 2: \text{Euclidean},\;\; p = \infty: \text{Chebyshev } \max |x_i - z_i|$$

- **Effect of $k$:** Small $k$ (e.g., $k = 1$) gives jagged Voronoi boundaries, 0% training error, low bias, high variance (sensitive to noise). Large $k$ smooths the boundary, increasing bias and lowering variance ($k = n$ always predicts the global majority class).
- **Feature scaling is mandatory:** An unscaled feature in range $[0, 10000]$ completely dominates Euclidean distance over a feature in $[0, 1]$.
- **Curse of Dimensionality:** As $d \to \infty$, distances to the nearest and farthest neighbors converge $\left(\frac{d_{\max} - d_{\min}}{d_{\min}} \to 0\right)$, making "nearest" meaningless without exponentially more data.

> **Exam Trap:** Use an odd $k$ for binary classification to avoid ties. Distance-weighted k-NN (weights $1/d$ or $1/d^2$) lets closer neighbors dominate even when $k$ is larger.

## Deeper Explanation
- **Binary vs. multiclass tie trap:** While odd $k$ prevents ties in *binary* (2-class) classification (assuming distinct points), odd $k$ does **not** guarantee no ties in multiclass problems—for example, with 3 classes and $k = 3$, a `1–1–1` vote tie is still possible!
- **Training error for $1$-NN:** On the training set itself (with no duplicate inputs having conflicting labels), $1$-NN gets **0% training error** because every point is its own nearest neighbor at distance $0$. That does *not* mean good test error (remember Cover–Hart: asymptotically, $1$-NN error is at most $2 \times$ Bayes optimal error).
- **k-NN regression at extremes:** With $k = n$ and uniform weights, k-NN regression always outputs the global training mean $\bar{y}$ (constant predictor: maximum bias, minimum variance). Note also that k-NN regression cannot extrapolate outside $[\min y_{\text{train}}, \max y_{\text{train}}]$.
- **Storage & query bottleneck:** Unlike parametric models (which discard training data after learning $w$), brute-force k-NN must store all $n$ points in $\mathbb{R}^d$ and compute $n$ distances of cost $O(d)$ per test query.

## Simple Worked Example
Given 1D regression training pairs $(0, 0),\; (2, 4),\; (3, 10),\; (7, 20)$, predict at $x = 2.2$ with uniform $k = 3$:
1. **Distances $|x_i - 2.2|$:**
   - $x = 2 \to |2 - 2.2| = 0.2$ ($y = 4$)
   - $x = 3 \to |3 - 2.2| = 0.8$ ($y = 10$)
   - $x = 0 \to |0 - 2.2| = 2.2$ ($y = 0$)
   - $x = 7 \to |7 - 2.2| = 4.8$ ($y = 20$)
2. **Select $k = 3$ nearest:** $x = 2, 3, 0$.
3. **Average targets:**
   $$\hat{y}(2.2) = \frac{4 + 10 + 0}{3} = \frac{14}{3} \approx \mathbf{4.667}$$
   *(With $k = 4 = n$, it would output $\frac{0 + 4 + 10 + 20}{4} = 8.5$, the training mean.)*

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q20](../../../Pyqs/ml/q20/README.md), [Q21](../../../Pyqs/ml/q21/README.md), [Q22](../../../Pyqs/ml/q22/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All ML Cards](../README.md) • [Next →](../card-08/README.md)
