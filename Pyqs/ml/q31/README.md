# Q31: Support Vector Machines — 1D One-Sided Margin (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q31` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — Hard-Margin SVM & Geometric Margin](../../../Flashcards/ml/card-10/README.md) |

## Question

For $x = -3, -1$ labelled $-1$ and $x = 2, 4$ labelled $+1$, what is the **one-sided** maximum geometric margin of a 1D hard-margin SVM?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.5`

1. Identify the two closest opposite-class points (the support vectors):
   - Negative class ($y = -1$): rightmost point is $x = -1$
   - Positive class ($y = +1$): leftmost point is $x = 2$
2. Compute the full gap between the support vectors:
   $$|2 - (-1)| = 3$$
3. The maximum-margin separating point sits halfway between them:
   $$x^* = \frac{-1 + 2}{2} = 0.5$$
4. Compute the **one-sided** geometric margin (distance from $x^*$ to either support vector):
   $$\gamma = \frac{3}{2} = 1.5$$

*(Canonical form check: $w x + b = 0$ at $x = 0.5$ with $w(2) + b = +1$ and $w(-1) + b = -1$ gives $3w = 2 \implies w = \frac{2}{3}$, so one-sided margin $= \frac{1}{|w|} = \frac{3}{2} = 1.5$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The **one-sided** margin is half the distance between the closest opposite-class points ($\frac{d}{2} = 1.5$), whereas the **full** margin width is $d = 3$.
- **Concept Card:** [Card 10](../../../Flashcards/ml/card-10/README.md)
- **Navigation:** [← Previous](../q30/README.md) • [All ML PYQs](../README.md) • [Next →](../q32/README.md)
