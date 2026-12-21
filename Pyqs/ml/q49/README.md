# Q49: Neural Networks — Affine Composition, GD & Softmax Shift (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation |
| **Question ID** | `Q49` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 18 — Perceptron, XOR Limit & MLP Architecture](../../../Flashcards/ml/card-18/README.md), [Card 19 — Activation Functions, Derivatives & Vanishing Gradients](../../../Flashcards/ml/card-19/README.md), [Card 20 — Backpropagation, Chain Rule & Gradient Descent Variants](../../../Flashcards/ml/card-20/README.md) |

## Question

Which statements about neural networks are correct?

- **A.** A network of only affine layers represents an affine function.
- **B.** Gradient descent always finds a global optimum for an MLP.
- **C.** Backpropagation applies the chain rule to compute gradients.
- **D.** Adding the same constant to all softmax logits leaves probabilities unchanged.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** Composing affine maps $W_2(W_1 x + b_1) + b_2 = (W_2 W_1)x + (W_2 b_1 + b_2)$ collapses into a single affine map. Nonlinear activations are what give MLPs their expressive power.
- **B (false):** MLP loss landscapes are generally **nonconvex** (with local minima, saddle points, and symmetry plateaus), so gradient descent has **no global-optimum guarantee**.
- **C (true):** Backpropagation is reverse-mode automatic differentiation—efficiently applying the calculus **chain rule** from output back to input to reuse intermediate gradients.
- **D (true):** Shifting every logit by a constant $c$ multiplies numerator and denominator by $e^c$, which cancels identically:
  $$\frac{e^{z_k + c}}{\sum_j e^{z_j + c}} = \frac{e^c e^{z_k}}{e^c \sum_j e^{z_j}} = \frac{e^{z_k}}{\sum_j e^{z_j}}$$
  (This shift-invariance is used in practice with $c = -\max_j z_j$ for numerical stability.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Softmax is **shift-invariant** ($z + c$ leaves outputs identical), and depth without nonlinearity adds **zero** expressive power over a single linear layer.
- **Concept Card:** [Card 18](../../../Flashcards/ml/card-18/README.md), [Card 19](../../../Flashcards/ml/card-19/README.md), [Card 20](../../../Flashcards/ml/card-20/README.md)
- **Navigation:** [← Previous](../q48/README.md) • [All ML PYQs](../README.md) • [Next →](../q50/README.md)
