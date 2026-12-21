# Q21: k-Nearest Neighbors — Uniform 3NN Regression (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q21` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 07 — k-Nearest Neighbour (k-NN)](../../../Flashcards/ml/card-07/README.md) |

## Question

Training regression pairs are $(0, 0)$, $(2, 4)$, $(3, 10)$, $(7, 20)$. Use uniform 3NN at $x = 2.2$. Give the prediction to three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4.667`

Compute the absolute distance $|x_i - 2.2|$ from each training point:
- $x = 2$ ($y = 4$): $|2 - 2.2| = 0.2$ (1st nearest)
- $x = 3$ ($y = 10$): $|3 - 2.2| = 0.8$ (2nd nearest)
- $x = 0$ ($y = 0$): $|0 - 2.2| = 2.2$ (3rd nearest)
- $x = 7$ ($y = 20$): $|7 - 2.2| = 4.8$ (excluded)

Under **uniform** 3NN regression, take the unweighted arithmetic mean of the 3 nearest targets:
$$\hat{y}(2.2) = \frac{4 + 10 + 0}{3} = \frac{14}{3} \approx 4.667$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Uniform kNN regression averages the $K$ nearest **target values** $y_i$ equally—do not weight by distance unless the prompt explicitly asks for distance-weighted kNN.
- **Concept Card:** [Card 07](../../../Flashcards/ml/card-07/README.md)
- **Navigation:** [← Previous](../q20/README.md) • [All ML PYQs](../README.md) • [Next →](../q22/README.md)
