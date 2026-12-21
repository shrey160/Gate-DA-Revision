# Q45: Neural Networks — Parameter Count (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation |
| **Question ID** | `Q45` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 18 — Perceptron, XOR Limit & MLP Architecture](../../../Flashcards/ml/card-18/README.md) |

## Question

A fully connected feed-forward network has widths $2$ inputs, $3$ hidden units, and $1$ output, with one bias per hidden/output unit. How many trainable scalar parameters does it have?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `13`

For each adjacent pair of layers with widths $n_{\text{in}}$ and $n_{\text{out}}$ (with biases), the parameter count is $n_{\text{in}} \cdot n_{\text{out}} + n_{\text{out}} = (n_{\text{in}} + 1) n_{\text{out}}$:

1. **Input $\to$ Hidden layer** ($2 \to 3$):
   - Weights: $2 \times 3 = 6$
   - Hidden biases: $3$
   - Subtotal: $6 + 3 = 9$
2. **Hidden $\to$ Output layer** ($3 \to 1$):
   - Weights: $3 \times 1 = 3$
   - Output bias: $1$
   - Subtotal: $3 + 1 = 4$
3. **Total trainable parameters:**
   $$9 + 4 = 13$$

*(Input units do **not** have biases.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\sum_\ell (n_{\ell - 1} + 1) n_\ell$ across all non-input layers; never add biases for the raw input layer.
- **Concept Card:** [Card 18](../../../Flashcards/ml/card-18/README.md)
- **Navigation:** [← Previous](../q44/README.md) • [All ML PYQs](../README.md) • [Next →](../q46/README.md)
