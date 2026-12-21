# Q35: Decision Trees — Weighted Gini Decrease (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q35` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 13 — Impurity Measures: Entropy, Gini Index & Information Gain](../../../Flashcards/ml/card-13/README.md) |

## Question

A parent has $6$ positives and $4$ negatives. A split makes a pure child of $2$ positives and another child with $4$ positives and $4$ negatives. What is the Gini decrease?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.08`

1. **Parent Gini** ($6$ pos, $4$ neg; total $= 10$):
   $$\text{Gini}_{\text{parent}} = 1 - \left(\frac{6}{10}\right)^2 - \left(\frac{4}{10}\right)^2 = 1 - 0.36 - 0.16 = 0.48$$
2. **Child 1 Gini** ($2$ pos, $0$ neg; total $= 2$, pure):
   $$\text{Gini}_1 = 1 - 1^2 - 0^2 = 0$$
3. **Child 2 Gini** ($4$ pos, $4$ neg; total $= 8$):
   $$\text{Gini}_2 = 1 - 0.5^2 - 0.5^2 = 0.5$$
4. **Weighted Child Gini:**
   $$\text{Gini}_{\text{children}} = \frac{2}{10}(0) + \frac{8}{10}(0.5) = 0 + 0.40 = 0.40$$
5. **Gini Decrease:**
   $$\Delta \text{Gini} = 0.48 - 0.40 = 0.08$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always weight each child's impurity by its sample fraction $\frac{n_j}{n}$—never take the unweighted average of child Gini values.
- **Concept Card:** [Card 13](../../../Flashcards/ml/card-13/README.md)
- **Navigation:** [← Previous](../q34/README.md) • [All ML PYQs](../README.md) • [Next →](../q36/README.md)
