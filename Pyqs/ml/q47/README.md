# Q47: Neural Networks — Softmax Probability (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part IV — Feed-Forward Neural Networks, Softmax & Backpropagation |
| **Question ID** | `Q47` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 19 — Activation Functions, Derivatives & Vanishing Gradients](../../../Flashcards/ml/card-19/README.md) |

## Question

For softmax logits $(0, \ln 2, \ln 3)$, what is the probability of the third class?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.5`

The softmax probability for class $k$ given logits $z = (z_1, z_2, z_3)$ is:
$$p_k = \frac{e^{z_k}}{\sum_{j=1}^{3} e^{z_j}}$$

1. Exponentiate each logit:
   - $e^{0} = 1$
   - $e^{\ln 2} = 2$
   - $e^{\ln 3} = 3$
2. Sum the exponentials:
   $$1 + 2 + 3 = 6$$
3. Compute the probability of the third class:
   $$p_3 = \frac{3}{6} = 0.5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Softmax outputs are always positive and sum to $1$; with logits given as $\ln(\cdot)$, simply exponentiate first to get exact integer ratios.
- **Concept Card:** [Card 19](../../../Flashcards/ml/card-19/README.md)
- **Navigation:** [← Previous](../q46/README.md) • [All ML PYQs](../README.md) • [Next →](../q48/README.md)
