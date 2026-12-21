# Card 19: Activation Functions, Derivatives & Vanishing Gradients

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M7 — Multi-Layer Perceptron (MLP), Activations & Backpropagation |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 14 |
| **Related Checkpoint(s)** | — *(See [Q14](../checkpoints/README.md#checkpoint-q14) for a sigmoid derivative backprop step)* |
| **Cross-Subject Bridges** | Upstream: [Card 04](../card-04/README.md) (Sigmoid & Softmax) • Downstream: [Card 20](../card-20/README.md) (Backpropagation chain rule) |

## Front Prompt
Compare Sigmoid, Tanh, ReLU, Leaky ReLU, and Softmax — their ranges, derivatives, and gradient pathologies.

## Core Card Content
**Why it works:** During backpropagation, gradients are multiplied by each layer's activation derivative. If those derivatives are consistently $< 1$ (like Sigmoid's max $0.25$), multiplying them across many layers shrinks early-layer gradients exponentially toward zero — the **vanishing gradient problem**.

| Activation | Formula $g(z)$ | Range | Derivative $g'(z)$ | Key Issue / Use |
| :--- | :--- | :---: | :--- | :--- |
| **Sigmoid** | $\dfrac{1}{1 + e^{-z}}$ | $(0, 1)$ | $g(1 - g) \le 0.25$ | Vanishing grad; non-zero-centered; binary output |
| **Tanh** | $\dfrac{e^z - e^{-z}}{e^z + e^{-z}}$ | $(-1, 1)$ | $1 - g^2 \le 1$ | Zero-centered; still saturates at extremes |
| **ReLU** | $\max(0, z)$ | $[0, \infty)$ | $1\;(z > 0),\; 0\;(z < 0)$ | No saturation for $z > 0$; **Dying ReLU** if $z \le 0$ |
| **Leaky ReLU** | $\max(\alpha z, z)$ | $(-\infty, \infty)$ | $1\;(z > 0),\; \alpha\;(z < 0)$ | Fixes dying ReLU (small slope $\alpha \approx 0.01$) |
| **Softmax** | $\dfrac{e^{z_k}}{\sum e^{z_j}}$ | $(0, 1)$, $\sum = 1$ | Jacobian | Multi-class output + Categorical Cross-Entropy |

> **Exam Trap:** Initializing all MLP weights to **zero** (or any identical constant) breaks learning completely due to **symmetry** — every neuron in a hidden layer computes identical gradients and stays identical forever! Always use random initialization (e.g., Xavier/He).

## Deeper Explanation
- **Identity linking Tanh and Sigmoid:** $\tanh(z) = 2\sigma(2z) - 1$. That is why $\tanh$ is zero-centered (helping gradient updates avoid zig-zagging all the same sign) and has maximum derivative $1$ at $z = 0$ (4× larger than Sigmoid's $0.25$), though both still saturate ($g'(z) \to 0$) as $|z| \to \infty$.
- **Why "Dying ReLU" happens:** If a large negative gradient step pushes a neuron's weights/bias so that $z = w^T x + b \le 0$ for *every* training example, then $g'(z) = 0$ permanently—that neuron outputs $0$ and receives $0$ gradient forever. Leaky ReLU gives a small non-zero slope $\alpha > 0$ for $z < 0$ so gradients can still flow back.
- **Exact Softmax Jacobian (for completeness):** For $s_k = \operatorname{softmax}(z)_k$,
  $$\frac{\partial s_k}{\partial z_j} = s_k(\delta_{kj} - s_j) = \begin{cases} s_k(1 - s_k) & k = j \\ -s_k s_j & k \neq j \end{cases}$$
  Notice the shift-invariance property: $\operatorname{softmax}(z + c\mathbf{1}) = \operatorname{softmax}(z)$ for any scalar $c$.
- **Matching output activation to loss:** Regression $\to$ Linear + MSE; Binary classification $\to$ Sigmoid + BCE; Multi-class mutually exclusive $\to$ Softmax + Categorical Cross-Entropy.

## Simple Worked Example
1. **Quantify Vanishing Gradient (Sigmoid):** Even in the *best possible case* ($z = 0$ at every layer), $\sigma'(0) = 0.25$. Across **10 hidden layers**, the product of derivatives alone is:
   $$(0.25)^{10} = \frac{1}{4^{10}} = \frac{1}{1{,}048{,}576} \approx \mathbf{9.54 \times 10^{-7}}$$
   With **ReLU** in the active region ($z > 0$), $g'(z) = 1$, so $1^{10} = \mathbf{1}$ (zero attenuation!).
2. **Softmax on logits $(0,\; \ln 2,\; \ln 3)$:**
   - Exponentiate: $(e^0,\; e^{\ln 2},\; e^{\ln 3}) = (1,\; 2,\; 3)$; sum $= 6$.
   - Probabilities: $\left(\frac{1}{6},\; \frac{2}{6},\; \frac{3}{6}\right) \approx (\mathbf{0.167},\; \mathbf{0.333},\; \mathbf{0.500})$.
   - Add $+100$ to all logits: $e^{100}$ cancels from numerator and denominator—exact same probabilities!

## Practice & Cross-Links
- **Checkpoints:** *(Review [Q14](../checkpoints/README.md#checkpoint-q14))*
- **Related PYQs:** [Q46](../../../Pyqs/ml/q46/README.md), [Q47](../../../Pyqs/ml/q47/README.md), [Q49](../../../Pyqs/ml/q49/README.md)
- **Navigation:** [← Previous](../card-18/README.md) • [All ML Cards](../README.md) • [Next →](../card-20/README.md)
