# Card 05: Binary Cross-Entropy (Log-Loss), MLE & Separable Data

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M2 — Logistic Regression & Classification / Regression Metrics |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Probability / Likelihood) • Downstream: [Card 20](../card-20/README.md) (Backprop output delta $\delta^{(L)} = \hat{y} - y$) |

## Front Prompt
Why does logistic regression minimize Cross-Entropy instead of MSE, and what happens if data is linearly separable?

## Core Card Content
**Why it works:** Plugging sigmoid into MSE creates a non-convex loss with flat regions and bad local minima. Instead, assuming $y \mid x \sim \operatorname{Bernoulli}(p)$ and maximizing log-likelihood yields Binary Cross-Entropy (BCE), which is strictly convex in $(w, b)$ and penalizes confident wrong predictions infinitely.

$$L(w) = -\sum \bigl[ y_i \ln(p_i) + (1 - y_i)\ln(1 - p_i) \bigr] \qquad \Big| \qquad \text{Gradient: } \nabla_w L = \sum (p_i - y_i) x_i = X^T(p - y)$$

- **No closed-form solution:** Unlike OLS, setting $\nabla_w L = 0$ is transcendental in $w$, so we optimize iteratively via Gradient Descent or Newton–Raphson (IRLS).
- **Linearly separable data blow-up:** If a hyperplane perfectly separates the classes, scaling $w \to c \cdot w$ ($c \to \infty$) drives $p_i \to 1$ for positives and $0$ for negatives, pushing $L \to 0$ so unregularized MLE weights diverge to $\infty$! Adding L2 regularization ($+ \frac{\lambda}{2}\|w\|_2^2$) keeps $\|w\|$ finite and unique.

> **Exam Trap:** Notice the gradient $(p_i - y_i)x_i$ looks identical in form to OLS gradient $(\hat{y}_i - y_i)x_i$, except $p_i = \sigma(w^T x_i)$ is nonlinear.

## Deeper Explanation
- **Deriving BCE from Bernoulli MLE:** For i.i.d. labels $y_i \in \{0, 1\}$, $P(y_i \mid x_i) = p_i^{y_i}(1 - p_i)^{1 - y_i}$. Taking the negative log-likelihood turns the product into $-\sum [y_i \ln p_i + (1 - y_i)\ln(1 - p_i)]$.
- **Why $\sigma'(z)$ cancels in the gradient:** Using $\frac{dp}{dz} = p(1 - p)$,
  $$\frac{\partial L_i}{\partial z_i} = -\left(\frac{y_i}{p_i} - \frac{1 - y_i}{1 - p_i}\right) p_i(1 - p_i) = -\bigl[y_i(1 - p_i) - (1 - y_i)p_i\bigr] = p_i - y_i$$
  That cancellation eliminates gradient saturation when the model is confidently wrong (unlike Sigmoid + MSE, where $\sigma'(z) \approx 0$ kills the gradient!).
- **Convexity check:** The Hessian of BCE is $H = X^T W X$, where $W = \operatorname{diag}\bigl(p_i(1 - p_i)\bigr)$ has strictly positive entries. Thus $H \succeq 0$ everywhere (and $H \succ 0$ when $X$ has full column rank), proving convexity.
- **L2 regularization effect:** Adding $\frac{\lambda}{2}\|w\|_2^2$ adds $+\lambda w$ to the gradient, makes the Hessian strictly positive definite ($X^T W X + \lambda I \succ 0$), and guarantees a unique finite minimizer *even under complete linear separation*.

## Simple Worked Example
Take a single sample $x = [2, -1]^T$, $y = 1$, current weights $w = [0, 0]^T$, $b = 0$, and learning rate $\eta = 0.5$:
1. **Forward pass:** $z = 0 \implies p = \sigma(0) = 0.5$.
2. **BCE loss:** $L = -\bigl[1\cdot \ln(0.5) + 0\bigr] = \ln 2 \approx 0.693$.
3. **Gradient:** $\nabla_w L = (p - y)x = (0.5 - 1)[2, -1]^T = [-1, 0.5]^T$; $\frac{\partial L}{\partial b} = p - y = -0.5$.
4. **One GD step:**
   $$w_{\text{new}} = [0, 0]^T - 0.5[-1, 0.5]^T = [0.5, -0.25]^T, \qquad b_{\text{new}} = 0 - 0.5(-0.5) = 0.25$$
5. **Check improvement:** $z_{\text{new}} = 0.5(2) + (-0.25)(-1) + 0.25 = 1.5 \implies p_{\text{new}} = \sigma(1.5) \approx 0.818$, and loss drops from $0.693$ to $-\ln(0.818) \approx \mathbf{0.201}$!

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q17](../../../Pyqs/ml/q17/README.md), [Q19](../../../Pyqs/ml/q19/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All ML Cards](../README.md) • [Next →](../card-06/README.md)
