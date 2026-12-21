# Q34: Decision Trees — Symmetric Gini Decrease (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q34` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 13 — Impurity Measures: Entropy, Gini Index & Information Gain](../../../Flashcards/ml/card-13/README.md) |

## Question

A node contains $4$ positives and $4$ negatives. Children contain $(3\text{ pos}, 1\text{ neg})$ and $(1\text{ pos}, 3\text{ neg})$. What is the decrease in Gini impurity?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.125`

Recall the Gini impurity formula:
$$\text{Gini} = 1 - \sum_{k} p_k^2$$

1. **Parent Gini** ($4$ pos, $4$ neg; total $= 8$):
   $$\text{Gini}_{\text{parent}} = 1 - \left(\frac{4}{8}\right)^2 - \left(\frac{4}{8}\right)^2 = 1 - 0.5^2 - 0.5^2 = 1 - 0.25 - 0.25 = 0.5$$
2. **Left Child Gini** ($3$ pos, $1$ neg; total $= 4$):
   $$\text{Gini}_{\text{left}} = 1 - \left(\frac{3}{4}\right)^2 - \left(\frac{1}{4}\right)^2 = 1 - \frac{9}{16} - \frac{1}{16} = \frac{6}{16} = 0.375$$
3. **Right Child Gini** ($1$ pos, $3$ neg; total $= 4$):
   By symmetry, $\text{Gini}_{\text{right}} = 0.375$.
4. **Weighted Child Gini:**
   $$\text{Gini}_{\text{children}} = \frac{4}{8}(0.375) + \frac{4}{8}(0.375) = 0.375$$
5. **Gini Decrease (Gain):**
   $$\Delta \text{Gini} = 0.5 - 0.375 = 0.125$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Gini decrease (impurity gain) is $\text{Gini}_{\text{parent}} - \sum_j \frac{n_j}{n} \text{Gini}_{\text{child}, j}$; binary Gini peaks at $0.5$ when classes are 50/50.
- **Concept Card:** [Card 13](../../../Flashcards/ml/card-13/README.md)
- **Navigation:** [← Previous](../q33/README.md) • [All ML PYQs](../README.md) • [Next →](../q35/README.md)
