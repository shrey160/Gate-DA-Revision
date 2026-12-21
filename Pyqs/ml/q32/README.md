# Q32: Support Vector Machines — Summed Hinge Loss (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q32` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 11 — Soft-Margin SVM, Slack Variables & Hinge Loss](../../../Flashcards/ml/card-11/README.md) |

## Question

Three examples have labelled scores $y_i f(x_i) = 1.4, 0.3, -0.4$. What is their summed hinge loss $\sum \max(0, 1 - y_i f(x_i))$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2.1`

Evaluate the hinge loss $\ell_i = \max(0, 1 - y_i f(x_i))$ for each example:
1. $y_1 f(x_1) = 1.4$ (correctly classified, outside margin):
   $$\max(0, 1 - 1.4) = \max(0, -0.4) = 0$$
2. $y_2 f(x_2) = 0.3$ (correctly classified, **inside** margin):
   $$\max(0, 1 - 0.3) = \max(0, 0.7) = 0.7$$
3. $y_3 f(x_3) = -0.4$ (misclassified):
   $$\max(0, 1 - (-0.4)) = \max(0, 1.4) = 1.4$$

Sum all three hinge losses:
$$\sum_{i=1}^{3} \max(0, 1 - y_i f(x_i)) = 0 + 0.7 + 1.4 = 2.1$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Hinge loss is $0$ only when $y_i f(x_i) \ge 1$; points correctly classified **inside** the margin ($0 < y_i f(x_i) < 1$) still incur positive hinge loss.
- **Concept Card:** [Card 11](../../../Flashcards/ml/card-11/README.md)
- **Navigation:** [← Previous](../q31/README.md) • [All ML PYQs](../README.md) • [Next →](../q33/README.md)
