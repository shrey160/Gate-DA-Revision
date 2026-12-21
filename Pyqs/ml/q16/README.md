# Q16: Logistic Regression — Log-Odds to Probability (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q16` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 04 — Logistic Regression: Sigmoid, Log-Odds & Decision Boundary](../../../Flashcards/ml/card-04/README.md) |

## Question

A binary logistic model has log-odds $z = -\ln(3) + x \cdot \ln(3)$. At $x = 2$, what is $P(Y = 1 \mid X)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.75`

1. Evaluate the log-odds $z$ at $x = 2$:
   $$z = -\ln(3) + 2\ln(3) = \ln(3)$$
2. Exponentiate to get the odds:
   $$\text{odds} = \frac{p}{1 - p} = e^z = e^{\ln(3)} = 3$$
3. Convert odds to probability using the sigmoid function:
   $$P(Y = 1 \mid X = 2) = \sigma(z) = \frac{e^z}{1 + e^z} = \frac{3}{1 + 3} = \frac{3}{4} = 0.75$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\sigma(z) = \frac{e^z}{1 + e^z} = \frac{\text{odds}}{1 + \text{odds}}$ directly when $z$ is given in terms of $\ln(\cdot)$.
- **Concept Card:** [Card 04](../../../Flashcards/ml/card-04/README.md)
- **Navigation:** [← Previous](../q15/README.md) • [All ML PYQs](../README.md) • [Next →](../q17/README.md)
