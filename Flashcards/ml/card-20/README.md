# Card 20: Backpropagation, Chain Rule & Gradient Descent Variants

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M7 — Multi-Layer Perceptron (MLP), Activations & Backpropagation |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 14 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14) |
| **Cross-Subject Bridges** | Upstream: [Card 05](../card-05/README.md) (Logistic gradient), [Card 18](../card-18/README.md), [Card 19](../card-19/README.md) |

## Front Prompt
Write the backpropagation delta equations and contrast Batch, Stochastic (SGD), and Mini-Batch Gradient Descent.

## Core Card Content
**Why it works:** Backpropagation is simply **reverse-mode automatic differentiation** (the multivariable chain rule) caching forward activations so we compute gradients for all weights in one backward pass instead of redoing work per weight.

$$\text{Error signal: } \delta^{(L)} = \frac{\partial L}{\partial z^{(L)}} \qquad \Big| \qquad \text{Hidden: } \delta^{(l)} = \bigl((W^{(l+1)})^T \delta^{(l+1)}\bigr) \odot g'(z^{(l)})$$

$$\text{Gradients: } \frac{\partial L}{\partial W^{(l)}} = \delta^{(l)} (a^{(l-1)})^T, \quad \frac{\partial L}{\partial b^{(l)}} = \delta^{(l)} \qquad \Big| \qquad \text{Update: } W \leftarrow W - \eta \frac{\partial L}{\partial W}$$

- **Clean output delta:** For Sigmoid+BCE or Softmax+Cross-Entropy, the derivative cancels cleanly to $\delta^{(L)} = \hat{y} - y$!
- **GD Variants:** **Batch GD** uses all $n$ samples per step (smooth, slow); **SGD** uses 1 sample (noisy, escapes shallow local minima, fast per step); **Mini-Batch GD** uses $B$ samples (vectorized GPU efficiency + regularization noise).
- **Non-convexity:** Unlike OLS/Logistic/SVM, MLP loss surfaces are **non-convex** with many saddle points and local minima.

> **Exam Trap:** Too large a learning rate $\eta$ causes divergence/oscillation; too small makes convergence crawl. Adding **weight decay** (L2 penalty) shrinks weights every step via $W \leftarrow (1 - \eta\lambda)W - \eta \nabla L$.

## Deeper Explanation
- **Reading the backpropagation equations intuitively:**
  - $\delta^{(l)}$ is the sensitivity of loss $L$ to layer $l$'s pre-activation $z^{(l)}$.
  - To send blame backward from layer $l + 1$ to layer $l$, we multiply by $(W^{(l+1)})^T$ (routing error proportional to outgoing weight strength) and elementwise multiply ($\odot$) by $g'(z^{(l)})$ (if a neuron was saturated or inactive, it receives zero blame!).
  - Note the matrix dimensions always match: if $W^{(l)} \in \mathbb{R}^{n_l \times n_{l-1}}$, then $\delta^{(l)} \in \mathbb{R}^{n_l}$ and $a^{(l-1)} \in \mathbb{R}^{n_{l-1}}$, so the outer product $\delta^{(l)}(a^{(l-1)})^T \in \mathbb{R}^{n_l \times n_{l-1}}$.
- **Weight decay derivation:** Adding $\frac{\lambda}{2}\|W\|_F^2$ to the loss adds $+\lambda W$ to the gradient, turning $W \leftarrow W - \eta(\nabla L + \lambda W)$ into $(1 - \eta\lambda)W - \eta \nabla L$.
- **Gradient updates per epoch:** With $n$ training examples and batch size $B$:
  - Batch GD ($B = n$): **1** update per epoch.
  - Mini-batch GD: $\lceil n / B \rceil$ updates per epoch.
  - SGD ($B = 1$): **$n$** updates per epoch.
- **No global optimum guarantee:** Because composition of nonlinear layers creates symmetries and non-convex valleys, gradient descent only finds a stationary point (local minimum or saddle point)—never guaranteed globally optimal on general MLPs!

## Simple Worked Example
Trace forward & backward on $h = \operatorname{ReLU}(wx + b)$, $\hat{y} = vh + c$, and squared loss $L = \frac{1}{2}(\hat{y} - y)^2$ with $x = 2,\; w = 1,\; b = 0,\; v = 3,\; c = 0,\; y = 5$, and $\eta = 0.1$:
1. **Forward pass:**
   - $z = wx + b = 1(2) + 0 = 2 > 0 \implies h = \operatorname{ReLU}(2) = 2$ (and $\operatorname{ReLU}'(2) = 1$).
   - $\hat{y} = vh + c = 3(2) + 0 = 6$.
   - $L = \frac{1}{2}(6 - 5)^2 = 0.5$.
2. **Backward pass (chain rule):**
   - $\frac{\partial L}{\partial \hat{y}} = \hat{y} - y = 6 - 5 = 1$.
   - $\frac{\partial L}{\partial v} = \frac{\partial L}{\partial \hat{y}} \cdot h = 1 \cdot 2 = 2$.
   - $\frac{\partial L}{\partial h} = \frac{\partial L}{\partial \hat{y}} \cdot v = 1 \cdot 3 = 3$.
   - $\delta = \frac{\partial L}{\partial z} = \frac{\partial L}{\partial h} \cdot \operatorname{ReLU}'(2) = 3 \cdot 1 = 3$.
   - $\frac{\partial L}{\partial w} = \delta \cdot x = 3 \cdot 2 = \mathbf{6}$, $\quad \frac{\partial L}{\partial b} = \delta = \mathbf{3}$.
3. **One GD step on $w$:** $w_{\text{new}} = 1 - 0.1(6) = \mathbf{0.4}$.

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14)
- **Related PYQs:** [Q48](../../../Pyqs/ml/q48/README.md), [Q49](../../../Pyqs/ml/q49/README.md)
- **Navigation:** [← Previous](../card-19/README.md) • [All ML Cards](../README.md) • [Next →](../card-21/README.md)
