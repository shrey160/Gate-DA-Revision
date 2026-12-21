# Card 04: Logistic Regression: Sigmoid, Log-Odds & Decision Boundary

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M2 — Logistic Regression & Classification / Regression Metrics |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Conditional Probability) • Downstream: [Card 05](../card-05/README.md) (BCE Loss), [Card 19](../card-19/README.md) (Sigmoid & Softmax activations) |

## Front Prompt
How does logistic regression turn a linear score into a probability, and why is its decision boundary linear?

## Core Card Content
**Why it works:** Linear regression outputs unbounded values in $(-\infty, +\infty)$, which cannot represent probabilities. Logistic regression passes the linear score $z = w^T x + b$ through the S-shaped sigmoid function to squash it cleanly into $(0, 1)$, modeling the log-odds as a linear function of features.

$$p = P(y = 1 \mid x) = \sigma(z) = \frac{1}{1 + e^{-z}} \qquad \Big| \qquad \text{Log-odds (Logit): } \ln\left(\frac{p}{1 - p}\right) = w^T x + b$$

- **Linear boundary:** Predicting class 1 whenever $p \ge 0.5$ is equivalent to $w^T x + b \ge 0$ — a hyperplane! For any threshold $\tau$, the boundary is still a parallel hyperplane $w^T x + b = \ln\!\left(\frac{\tau}{1 - \tau}\right)$.
- **Clean derivative:** $\sigma'(z) = \sigma(z)(1 - \sigma(z))$, peaking at $0.25$ when $z = 0$ and vanishing as $|z| \to \infty$.
- **Multi-class extension:** Softmax regression maps scores $z_1, \ldots, z_K$ to $P(y = k \mid x) = \frac{e^{z_k}}{\sum_j e^{z_j}}$.

> **Exam Trap:** Despite the word "regression", Logistic Regression is a **discriminative linear classifier** (it models $P(y \mid x)$ directly, without modeling $P(x \mid y)$).

## Deeper Explanation
- **Interpreting weights via Odds Ratios:** Since $\frac{p}{1 - p} = e^{w^T x + b}$, increasing feature $x_j$ by $+1$ unit (holding all other features fixed) multiplies the **odds** by $e^{w_j}$ (it does *not* add $w_j$ to the probability!). For $w_j > 0$, odds increase; for $w_j < 0$, odds decrease; for $w_j = 0$, feature $x_j$ has no effect.
- **Cost-sensitive threshold:** Predicting class 1 when $p \ge 0.5$ assumes equal costs for false positives and false negatives. If false positive cost is $C_{\text{FP}}$ and false negative cost is $C_{\text{FN}}$, Bayes optimal decision chooses class 1 when $C_{\text{FP}}(1 - p) \le C_{\text{FN}} p$, i.e.
  $$p \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$$
  Because $\sigma$ is strictly increasing, the boundary simply shifts parallel to $w^T x + b = \ln(C_{\text{FP}} / C_{\text{FN}})$.
- **Symmetry of sigmoid:** $\sigma(-z) = 1 - \sigma(z)$, which ensures $P(y = 0 \mid x) = 1 - \sigma(z) = \sigma(-z)$.
- **Softmax shift invariance:** Adding any constant $c$ to all logits leaves Softmax unchanged: $\frac{e^{z_k + c}}{\sum_j e^{z_j + c}} = \frac{e^{z_k}}{\sum_j e^{z_j}}$. This is why Softmax is numerically stabilized by subtracting $\max_j z_j$ before exponentiating.

## Simple Worked Example
Suppose a binary logistic model has log-odds $z = -2 + 1.5x_1 + 0.5x_2$.
1. **Probability at $x = (2, 0)$:** $z = -2 + 3 + 0 = 1$, so odds $= e^1 \approx 2.718$ and
   $$p = \frac{e^1}{1 + e^1} = \frac{1}{1 + e^{-1}} \approx \mathbf{0.731}$$
2. **Effect of $+1$ in $x_1$:** At $x = (3, 0)$, $z = 2.5$, so the odds multiply by $e^{1.5} \approx 4.482$ (from $e^1$ to $e^{2.5}$).
3. **Decision boundary for $\tau = 0.75$:** Log-odds threshold is $\ln\!\left(\frac{0.75}{0.25}\right) = \ln 3 \approx 1.099$. The boundary is the parallel line
   $$-2 + 1.5x_1 + 0.5x_2 = \ln 3 \iff 1.5x_1 + 0.5x_2 = 2 + \ln 3$$

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q16](../../../Pyqs/ml/q16/README.md), [Q18](../../../Pyqs/ml/q18/README.md), [Q19](../../../Pyqs/ml/q19/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All ML Cards](../README.md) • [Next →](../card-05/README.md)
