# Q46: Neural Networks — ReLU Forward Pass (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation |
| **Question ID** | `Q46` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 18 — Perceptron, XOR Limit & MLP Architecture](../../../Flashcards/ml/card-18/README.md), [Card 19 — Activation Functions, Derivatives & Vanishing Gradients](../../../Flashcards/ml/card-19/README.md) |

## Question

Input $x = (1, 2)$, hidden $W = \begin{bmatrix} 1 & -1 \\ 2 & 1 \end{bmatrix}$, $b = (1, -1)$, and ReLU activation. A linear output uses weights $(2, -1)$ and bias $1$. What is its scalar prediction?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `-2`

1. **Hidden pre-activations** $z = Wx + b$:
   $$z = \begin{bmatrix} 1 & -1 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 1(1) + (-1)(2) \\ 2(1) + 1(2) \end{bmatrix} + \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} -1 \\ 4 \end{bmatrix} + \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 0 \\ 3 \end{bmatrix}$$
2. **Apply ReLU** ($\text{ReLU}(u) = \max(0, u)$) elementwise:
   $$h = \begin{bmatrix} \max(0, 0) \\ \max(0, 3) \end{bmatrix} = \begin{bmatrix} 0 \\ 3 \end{bmatrix}$$
3. **Linear output:**
   $$\hat{y} = v^T h + c = 2(0) + (-1)(3) + 1 = 0 - 3 + 1 = -2$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because the output unit is **linear** (no ReLU/sigmoid on the output), the final prediction can legitimately be negative (`-2`).
- **Concept Card:** [Card 18](../../../Flashcards/ml/card-18/README.md), [Card 19](../../../Flashcards/ml/card-19/README.md)
- **Navigation:** [← Previous](../q45/README.md) • [All ML PYQs](../README.md) • [Next →](../q47/README.md)
