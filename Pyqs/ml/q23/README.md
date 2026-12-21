# Q23: Naive Bayes — Binary Posterior Calculation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q23` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 08 — Naive Bayes Classifier & Laplace Smoothing](../../../Flashcards/ml/card-08/README.md) |

## Question

$P(A) = 0.6$ and $P(B) = 0.4$. For observed binary features $x_1 = x_2 = 1$, conditional probabilities are $(0.5, 0.2)$ in $A$ and $(0.25, 0.8)$ in $B$. Under Naive Bayes, give $P(B \mid x)$ to three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.571`

Under the Naive Bayes conditional independence assumption, the unnormalized posterior score for class $c$ is $S(c) = P(c) \prod_j P(x_j \mid c)$:

1. Score for class $A$:
   $$S(A) = P(A) \cdot P(x_1 = 1 \mid A) \cdot P(x_2 = 1 \mid A) = 0.6 \times 0.5 \times 0.2 = 0.06$$
2. Score for class $B$:
   $$S(B) = P(B) \cdot P(x_1 = 1 \mid B) \cdot P(x_2 = 1 \mid B) = 0.4 \times 0.25 \times 0.8 = 0.08$$
3. Normalize to obtain $P(B \mid x)$:
   $$P(B \mid x) = \frac{S(B)}{S(A) + S(B)} = \frac{0.08}{0.06 + 0.08} = \frac{0.08}{0.14} = \frac{4}{7} \approx 0.571$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never forget to multiply by the class prior $P(c)$ AND normalize by $S(A) + S(B)$ when asked for the posterior probability (not just the argmax class).
- **Concept Card:** [Card 08](../../../Flashcards/ml/card-08/README.md)
- **Navigation:** [← Previous](../q22/README.md) • [All ML PYQs](../README.md) • [Next →](../q24/README.md)
