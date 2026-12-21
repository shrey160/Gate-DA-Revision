# Card 16: Bias–Variance Trade-Off & Learning Curves

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M6 — Bias–Variance Trade-Off & Cross-Validation (k-Fold, LOOCV) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Expectation & Variance) • Connects to: [Card 03](../card-03/README.md) (Ridge $\lambda$), [Card 07](../card-07/README.md) (k-NN $k$), [Card 11](../card-11/README.md) (SVM $C$), [Card 15](../card-15/README.md) (Tree depth) |

## Front Prompt
State the exact Bias–Variance decomposition of expected test squared error and explain how to diagnose underfitting vs overfitting.

## Core Card Content
**Why it works:** Imagine retraining your model on many independent training sets drawn from the same world. **Bias** is how far your average prediction is from the true function $f(x)$ (oversimplification). **Variance** is how wildly your predictions jump around from one training set to another (memorizing noise).

$$\mathbb{E}\bigl[(y - \hat{f}(x))^2\bigr] = \bigl[\operatorname{Bias}(\hat{f}(x))\bigr]^2 + \operatorname{Var}(\hat{f}(x)) + \sigma_\varepsilon^2$$

$$\text{where } \operatorname{Bias}(\hat{f}) = \mathbb{E}[\hat{f}(x)] - f(x), \quad \operatorname{Var}(\hat{f}) = \mathbb{E}\bigl[(\hat{f}(x) - \mathbb{E}[\hat{f}(x)])^2\bigr], \quad \sigma_\varepsilon^2 = \text{irreducible noise}$$

- **Underfitting (High Bias, Low Variance):** Both training error and validation error are high and close together. Fix: increase model complexity (higher polynomial degree, deeper tree, lower $\lambda$, add better features). **More data alone will NOT fix high bias!**
- **Overfitting (Low Bias, High Variance):** Training error is very low, but validation error is much higher (large generalization gap). Fix: add more training data, increase regularization ($\uparrow \lambda$, $\downarrow C$), prune trees, reduce features, or increase $k$ in k-NN.

> **Exam Trap:** No model — no matter how complex or how much data you collect — can reduce expected test MSE below the irreducible noise floor $\sigma_\varepsilon^2$.

## Deeper Explanation
- **Quick 3-line proof of the decomposition:** Let $y = f(x) + \varepsilon$ with $\mathbb{E}[\varepsilon] = 0$, $\operatorname{Var}(\varepsilon) = \sigma_\varepsilon^2$, and $\varepsilon$ independent of the training set (so independent of $\hat{f}(x)$). Add and subtract $\mathbb{E}[\hat{f}(x)]$:
  $$\mathbb{E}\bigl[(f + \varepsilon - \hat{f})^2\bigr] = \mathbb{E}\bigl[(f - \mathbb{E}[\hat{f}])^2\bigr] + \mathbb{E}\bigl[(\mathbb{E}[\hat{f}] - \hat{f})^2\bigr] + \mathbb{E}[\varepsilon^2]$$
  All three cross terms vanish because $\mathbb{E}[\varepsilon] = 0$ and $\mathbb{E}[\mathbb{E}[\hat{f}] - \hat{f}] = 0$!
- **Crucial exam traps:**
  1. **Bias is squared** ($\mathrm{Bias}^2$), never unsquared! Even a negative bias (e.g., $\mathbb{E}[\hat{f}] = 2$, $f = 4 \implies \mathrm{Bias} = -2$) contributes $(-2)^2 = +4$ to MSE.
  2. **0/1 classification loss** does *not* obey this exact additive `Bias² + Var + Noise` identity!
  3. **What Variance averages over:** Variance measures fluctuation of $\hat{f}(x)$ across **repeated random training samples** (not variation of $y$ or $x$).
- **Hyperparameter knob summary (direction that reduces overfitting / lowers variance):**
  - Ridge: $\uparrow \lambda$ • SVM: $\downarrow C$ (and $\downarrow \gamma$ in RBF) • k-NN: $\uparrow k$ • Decision Tree: $\downarrow$ depth / $\uparrow \alpha$ • MLP: $\uparrow$ weight decay / fewer units.

## Simple Worked Example
At a fixed point $x$, true value is $f(x) = 3$, and independent test noise has mean $0$ and variance $\sigma_\varepsilon^2 = 2$.
1. **Unbiased variable estimator:** Two equally likely training sets produce $\hat{f}(x) = 2$ and $\hat{f}(x) = 4$.
   - $\mathbb{E}[\hat{f}] = \frac{2 + 4}{2} = 3 \implies \mathrm{Bias} = 3 - 3 = 0 \implies \mathrm{Bias}^2 = \mathbf{0}$.
   - $\operatorname{Var}(\hat{f}) = \frac{(2 - 3)^2 + (4 - 3)^2}{2} = \frac{1 + 1}{2} = \mathbf{1}$.
   - Expected test MSE $= 0 + 1 + 2 = \mathbf{3}$.
2. **Constant biased estimator:** $\hat{f}(x) = 1$ always, regardless of training set.
   - $\mathrm{Bias} = 1 - 3 = -2 \implies \mathrm{Bias}^2 = (-2)^2 = \mathbf{4}$; $\operatorname{Var}(\hat{f}) = \mathbf{0}$.
   - Expected test MSE $= 4 + 0 + 2 = \mathbf{6}$.

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q38](../../../Pyqs/ml/q38/README.md), [Q39](../../../Pyqs/ml/q39/README.md), [Q40](../../../Pyqs/ml/q40/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All ML Cards](../README.md) • [Next →](../card-17/README.md)
