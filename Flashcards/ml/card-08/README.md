# Card 08: Naive Bayes Classifier & Laplace Smoothing

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M3 — k-NN, Naive Bayes & Linear Discriminant Analysis (LDA) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Bayes' Theorem & Conditional Independence) • Downstream: [AI — Cards 17–21](../../ai/README.md) (Bayesian Networks: Naive Bayes is a star-shaped BN with class as root!) |

## Front Prompt
What is the "naive" assumption in Naive Bayes, how do we prevent zero-probability failure, and why does it work despite correlated features?

## Core Card Content
**Why it works:** Estimating the full joint distribution $P(x_1, \ldots, x_d \mid y)$ requires exponentially many parameters. Naive Bayes assumes all features are conditionally independent given the class label $y$, factoring the joint into a simple product of 1D marginals — a **generative classifier**.

$$\hat{y} = \arg\max_y \left[ P(y) \prod_i P(x_i \mid y) \right] = \arg\max_y \left[ \ln P(y) + \sum_i \ln P(x_i \mid y) \right]$$

$$\text{Laplace (add-}\alpha\text{) smoothing: } P(x_i = v \mid y) = \frac{\operatorname{count}(v, y) + \alpha}{N_y + \alpha \cdot V} \qquad (\alpha = 1 \text{ standard; } V = \text{vocab/categories})$$

- **Three variants:** **Gaussian NB** (continuous features modeled as $\mathcal{N}(\mu_{y,i}, \sigma^2_{y,i})$), **Multinomial NB** (word counts/frequencies in text), **Bernoulli NB** (binary presence/absence — explicitly penalizes absent features!).
- **Zero-frequency problem:** If a test word never appeared in class $y$, $P(x_i \mid y) = 0$ wipes out the entire product. Laplace smoothing adds $\alpha$ to every count.
- **Why it works with correlated features:** Classification only needs the ranking ($\arg\max$) of posteriors to be right, even if the estimated probabilities themselves are poorly calibrated (pushed near 0 or 1).

> **Exam Trap:** Naive Bayes assumes **conditional independence given $y$** ($x_i \perp x_j \mid y$), **NOT** marginal independence ($x_i \perp x_j$)!

## Deeper Explanation
- **Bayesian Network view:** Naive Bayes is the simplest Bayesian Network: $Y \to X_1, Y \to X_2, \ldots, Y \to X_d$. Marginally, $X_1$ and $X_2$ are *dependent* through the common cause $Y$; conditioning on $Y$ blocks every fork and makes them independent.
- **Multinomial vs. Bernoulli NB trap:** In Multinomial NB, only *observed* words contribute ($P(w \mid y)^{\text{count}(w)}$). In Bernoulli NB, every vocabulary feature $i$ contributes $\theta_{y,i}^{x_i}(1 - \theta_{y,i})^{1 - x_i}$, so an **absent** word ($x_i = 0$) explicitly multiplies by $(1 - \theta_{y,i})$!
- **Laplace smoothing denominator trap:** The $V$ in $N_y + \alpha V$ is the number of **possible values of that feature** (or vocabulary size for text), *not* the number of classes $C$. Adding $\alpha$ to each of the $V$ outcomes ensures $\sum_{v=1}^V P(x_i = v \mid y) = 1$.
- **Numerical underflow & log-space:** Multiplying hundreds of tiny probabilities underflows floating point to `0.0`. Because $\ln(\cdot)$ is strictly increasing, taking $\arg\max$ over log-scores $\ln P(y) + \sum_i \ln P(x_i \mid y)$ preserves the exact winning class without underflow.
- **Decision boundary shape:** Gaussian NB with *shared* variance across classes produces a **linear** boundary (equivalent to diagonal LDA); with class-specific variances $\sigma^2_{y,i}$, it yields a **quadratic** boundary. Multinomial/Bernoulli NB are linear in log-space.

## Simple Worked Example
Binary features $x_1 = x_2 = 1$ with priors $P(A) = 0.6$, $P(B) = 0.4$. Likelihoods: $P(x_1=1 \mid A) = 0.5$, $P(x_2=1 \mid A) = 0.2$; $P(x_1=1 \mid B) = 0.25$, $P(x_2=1 \mid B) = 0.8$.
1. **Unnormalized scores:**
   - Class $A$: $0.6 \times 0.5 \times 0.2 = 0.06$
   - Class $B$: $0.4 \times 0.25 \times 0.8 = 0.08$
2. **Normalized posterior:**
   $$P(B \mid x) = \frac{0.08}{0.06 + 0.08} = \frac{4}{7} \approx \mathbf{0.571} \implies \text{predict } \mathbf{B}$$
3. **Laplace quick check:** If a 3-value categorical feature ($V = 3$) occurs $0$ times in a class with $N_y = 5$ samples, add-1 smoothing gives $\frac{0 + 1}{5 + 3} = \frac{1}{8} = \mathbf{0.125}$ (not $1/(5+2)$!).

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q23](../../../Pyqs/ml/q23/README.md), [Q24](../../../Pyqs/ml/q24/README.md), [Q25](../../../Pyqs/ml/q25/README.md), [Q26](../../../Pyqs/ml/q26/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All ML Cards](../README.md) • [Next →](../card-09/README.md)
