# Q17: Logistic Regression — Binary Cross-Entropy Gradient (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q17` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Binary Cross-Entropy (Log-Loss), MLE & Separable Data](../../../Flashcards/ml/card-05/README.md) |

## Question

For one example, the sigmoid probability is $p = 0.25$, target $y = 1$, and a feature equals $x = 2$. For unaveraged binary cross-entropy without regularization, what is $\frac{\partial L}{\partial w}$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `-1.5`

The binary cross-entropy loss for a single example is:
$$L = -\left[y \ln p + (1 - y) \ln(1 - p)\right], \qquad p = \sigma(z) = \frac{1}{1 + e^{-z}}, \quad z = wx + b$$

By the chain rule, since $\frac{dp}{dz} = p(1 - p)$:
$$\frac{\partial L}{\partial z} = -\left(\frac{y}{p} - \frac{1 - y}{1 - p}\right) p(1 - p) = -\left[y(1 - p) - (1 - y)p\right] = p - y$$

Therefore:
$$\frac{\partial L}{\partial w} = (p - y) x$$

Substitute $p = 0.25$, $y = 1$, $x = 2$:
$$\frac{\partial L}{\partial w} = (0.25 - 1) \times 2 = (-0.75) \times 2 = -1.5$$

(Intuition check: $p = 0.25 < y = 1$, so the gradient is negative; gradient descent $w \leftarrow w - \eta(-1.5)$ **increases** $w$ to raise $p$ toward $1$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Watch the sign: $\frac{\partial L}{\partial w} = (p - y)x$ (prediction minus target), **not** $(y - p)x$.
- **Concept Card:** [Card 05](../../../Flashcards/ml/card-05/README.md)
- **Navigation:** [← Previous](../q16/README.md) • [All ML PYQs](../README.md) • [Next →](../q18/README.md)
