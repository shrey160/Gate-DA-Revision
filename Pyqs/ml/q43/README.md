# Q43: Cross-Validation — OLS LOOCV Hat Shortcut (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q43` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — Cross-Validation: k-Fold, Stratified & LOOCV](../../../Flashcards/ml/card-17/README.md) |

## Question

For an intercept-only OLS fit, residuals are $(1, -1, 0)$ and hat diagonal is $\left(\frac{1}{3}, \frac{1}{3}, \frac{1}{3}\right)$. What is its LOOCV MSE?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.5`

Use the exact OLS Leave-One-Out Cross-Validation (LOOCV) shortcut:
$$e_i^{\text{LOO}} = \frac{e_i}{1 - h_{ii}}, \qquad \text{LOOCV MSE} = \frac{1}{n} \sum_{i=1}^{n} \left(\frac{e_i}{1 - h_{ii}}\right)^2$$

1. Here $1 - h_{ii} = 1 - \frac{1}{3} = \frac{2}{3}$ for every observation $i = 1, 2, 3$.
2. Compute the leave-one-out residuals:
   - $e_1^{\text{LOO}} = \frac{1}{2/3} = 1.5$
   - $e_2^{\text{LOO}} = \frac{-1}{2/3} = -1.5$
   - $e_3^{\text{LOO}} = \frac{0}{2/3} = 0$
3. Square and average over $n = 3$:
   $$\text{LOOCV MSE} = \frac{1.5^2 + (-1.5)^2 + 0^2}{3} = \frac{2.25 + 2.25 + 0}{3} = \frac{4.5}{3} = 1.5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The OLS LOOCV shortcut divides each training residual by $(1 - h_{ii})$ **before** squaring and averaging—requiring only a single OLS fit.
- **Concept Card:** [Card 17](../../../Flashcards/ml/card-17/README.md)
- **Navigation:** [← Previous](../q42/README.md) • [All ML PYQs](../README.md) • [Next →](../q44/README.md)
