# Q48: Neural Networks — Backpropagation Chain Rule (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation |
| **Question ID** | `Q48` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Backpropagation, Chain Rule & Gradient Descent Variants](../../../Flashcards/ml/card-20/README.md) |

## Question

Let $h = \text{ReLU}(wx + b)$, $\hat{y} = vh + c$, and $L = \frac{1}{2}(\hat{y} - y)^2$. At $x = 2$, $w = 1$, $b = 0$, $v = 3$, $c = 0$, $y = 5$, what is $\frac{\partial L}{\partial w}$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `6`

1. **Forward pass:**
   - Pre-activation: $z = wx + b = (1)(2) + 0 = 2$
   - Hidden activation: $h = \text{ReLU}(2) = 2$
   - Output: $\hat{y} = vh + c = (3)(2) + 0 = 6$
2. **Backward pass (chain rule):**
   $$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial \hat{y}} \cdot \frac{\partial \hat{y}}{\partial h} \cdot \frac{\partial h}{\partial z} \cdot \frac{\partial z}{\partial w}$$
   - $\frac{\partial L}{\partial \hat{y}} = \hat{y} - y = 6 - 5 = 1$
   - $\frac{\partial \hat{y}}{\partial h} = v = 3$
   - $\frac{\partial h}{\partial z} = \text{ReLU}'(2) = 1$ (since $z = 2 > 0$)
   - $\frac{\partial z}{\partial w} = x = 2$
3. **Multiply all local derivatives:**
   $$\frac{\partial L}{\partial w} = 1 \times 3 \times 1 \times 2 = 6$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always run the forward pass first to verify whether the ReLU pre-activation $z$ is positive ($\text{ReLU}' = 1$) or negative ($\text{ReLU}' = 0$, killing the gradient).
- **Concept Card:** [Card 20](../../../Flashcards/ml/card-20/README.md)
- **Navigation:** [← Previous](../q47/README.md) • [All ML PYQs](../README.md) • [Next →](../q49/README.md)
