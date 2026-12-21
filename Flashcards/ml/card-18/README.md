# Card 18: Perceptron, XOR Limit & MLP Architecture

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M7 — Multi-Layer Perceptron (MLP), Activations & Backpropagation |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 13 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Matrix multiplication & linear maps) • Downstream: [Card 19](../card-19/README.md) (Activations), [Card 20](../card-20/README.md) (Backpropagation) |

## Front Prompt
Why can't a single perceptron solve XOR, how does an MLP fix this, and how do you count trainable parameters?

## Core Card Content
**Why it works:** A single perceptron computes $\hat{y} = \operatorname{sign}(w^T x + b)$, which only draws one straight line — so it can learn AND/OR/NAND but never **XOR** (not linearly separable). Adding a hidden layer with a nonlinear activation warps the input space so classes become linearly separable in the hidden representation!

$$\text{Layer } l \text{ forward pass: } z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = g(z^{(l)})$$

$$\text{Trainable parameters from layer } n_{\text{in}} \to n_{\text{out}} \text{ (with bias): } (n_{\text{in}} + 1) \times n_{\text{out}}$$

- **Perceptron Convergence Theorem:** If data is linearly separable, the perceptron update ($w \leftarrow w + \eta y_i x_i$ on mistakes) is guaranteed to converge in finitely many steps; if not separable, it oscillates forever.
- **Why nonlinear activations are mandatory:** Stacking linear layers without nonlinearities collapses to a single linear map ($W_2(W_1 x) = (W_2 W_1)x$) — **zero extra expressive power**!
- **Universal Approximation Theorem:** A feed-forward network with just **one** sufficiently wide hidden layer and a non-polynomial activation can approximate any continuous function on a compact domain to arbitrary precision.

> **Exam Trap:** Always check whether a parameter-counting question includes bias terms (default: **YES**, add $+1$ per incoming layer) and remember the **input layer has 0 trainable parameters**.

## Deeper Explanation
- **Geometric proof that XOR is impossible for 1 perceptron:** Plot the 4 corners of the unit square: $(0, 0)$ and $(1, 1)$ are class $0$; $(0, 1)$ and $(1, 0)$ are class $1$. Any straight line that puts $(0, 1)$ and $(1, 0)$ on one side must satisfy $w_1 \cdot 0 + w_2 \cdot 1 + b > 0$ and $w_1 \cdot 1 + w_2 \cdot 0 + b > 0$, whose sum gives $w_1 + w_2 + 2b > 0$. Meanwhile, putting $(0, 0)$ and $(1, 1)$ on the other side demands $b \le 0$ and $w_1 + w_2 + b \le 0$, whose sum gives $w_1 + w_2 + 2b \le 0$ — **direct contradiction**!
- **Affine composition check:** Even *with* biases, composing two affine maps stays affine:
  $$W_2(W_1 x + b_1) + b_2 = (W_2 W_1)x + (W_2 b_1 + b_2) = W_{\text{eff}} x + b_{\text{eff}}$$
  A 100-layer linear MLP has the exact same hypothesis class as a single linear layer!
- **Matrix shape check:** For layer $l$ mapping $n_{l-1}$ inputs to $n_l$ outputs: $W^{(l)} \in \mathbb{R}^{n_l \times n_{l-1}}$ ($n_l \cdot n_{l-1}$ weights) and $b^{(l)} \in \mathbb{R}^{n_l}$ ($n_l$ biases), totaling $(n_{l-1} + 1) n_l$ scalars.

## Simple Worked Example
Solve **XOR** with a minimal 2–2–1 MLP using step activation $H(z) = \mathbb{I}(z \ge 0)$:
- **Hidden neuron 1 (OR):** $h_1 = H(x_1 + x_2 - 0.5)$
- **Hidden neuron 2 (AND):** $h_2 = H(x_1 + x_2 - 1.5)$
- **Output neuron ($h_1 \text{ AND NOT } h_2$):** $\hat{y} = H(h_1 - h_2 - 0.5)$

| $(x_1, x_2)$ | $h_1$ (OR) | $h_2$ (AND) | $h_1 - h_2 - 0.5$ | Output $\hat{y}$ | True XOR |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $(0, 0)$ | $0$ | $0$ | $-0.5$ | **$0$** | $0$ |
| $(0, 1)$ | $1$ | $0$ | $+0.5$ | **$1$** | $1$ |
| $(1, 0)$ | $1$ | $0$ | $+0.5$ | **$1$** | $1$ |
| $(1, 1)$ | $1$ | $1$ | $-0.5$ | **$0$** | $0$ |

Notice $(0, 1)$ and $(1, 0)$ both map to $(1, 0)$ in hidden space, making the 3 hidden points linearly separable! **Parameter count (with biases):** $(2 + 1)\times 2 + (2 + 1)\times 1 = 6 + 3 = \mathbf{9}$ trainable parameters.

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q45](../../../Pyqs/ml/q45/README.md), [Q46](../../../Pyqs/ml/q46/README.md), [Q49](../../../Pyqs/ml/q49/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All ML Cards](../README.md) • [Next →](../card-19/README.md)
