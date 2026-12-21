# Card 17: Feature Normalization Formulas

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M6 — Data Types & Data Transformation (Scaling, Binning, Sampling) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Upstream: [Card 16](../card-16/README.md) (Attribute Scales) • Downstream: [ML — Card 03](../../ml/card-03/README.md) (Ridge), [ML — Card 07](../../ml/card-07/README.md) (kNN), [ML — Card 12](../../ml/card-12/README.md) (SVM), [ML — Card 23](../../ml/card-23/README.md) (PCA) |

## Front Prompt
Write the exact formulas for Min-Max scaling, Z-Score standardization, and Decimal Scaling.

## Core Card Content
- **Min-Max** $[m, M] \to [a, b]$:
  $$x' = a + \frac{(x - m)(b - a)}{M - m}$$
- **Z-Score:**
  $$z = \frac{x - \mu}{\sigma}$$
- **Decimal Scaling:**
  $$x' = \frac{x}{10^j}, \quad \text{smallest integer } j \ge 0 \text{ s.t. } \max(|x'|) < 1$$
- **Out-of-range test data:** Applying training $[m, M]$ to a larger test value produces $x' > b$ unless explicitly clipped.
- **Constant feature:** When $M = m$ or $\sigma = 0$, division by zero occurs — needs an explicit constant-feature policy.

> **Exam Trap:** Feature normalization (rescaling numbers) is completely unrelated to database normal forms (1NF–BCNF).

## Deeper Explanation
- **Special case Min-Max to $[0, 1]$:** Plugging $a = 0, b = 1$ gives $x' = (x - m)/(M - m)$. Remember the general target range $[a, b]$ (e.g., $[-1, 1]$) in case GATE specifies a non-unit interval!
- **Sensitivity to outliers:**
  - *Min-Max:* Extreme outliers stretch $M - m$, squashing all normal points into a tiny sub-interval.
  - *Z-Score:* Still affected by outliers (via $\mu$ and $\sigma$), though unbounded and better suited when exact min/max bounds are unknown.
  - *Note:* When $x = \mu$, $z = 0$; after z-score standardization on training data, the transformed training column has mean $0$ and std dev $1$ (using the matching $\sigma$ denominator convention, $n$ vs $n - 1$).
- **Decimal scaling boundary trap:** The condition is **strictly less than $1$** ($\max |x'| < 1$). So if $\max|x| = 100$:
  - $j = 2 \implies 100/10^2 = 1.0$ (fails strict `< 1`!)
  - $j = 3 \implies 100/10^3 = 0.1 < 1$ → **$j = 3$**!
- **Where scaling matters downstream:** Distance- and penalty-based ML algorithms (kNN, SVM, Ridge/Lasso, k-Means, PCA) depend heavily on feature scales; pure axis-aligned Decision Trees are scale-invariant.

## Simple Worked Example
Suppose training data for `income` has $m = 20$, $M = 100$, $\mu = 50$, $\sigma = 10$, and values include `[-95, 20, 50, 100]` (for decimal scaling, illustrate separately on `[-95, 20, 100]`):
1. **Min-Max $[20, 100] \to [-1, 1]$** for $x = 40$:
   $$x' = -1 + \frac{(40 - 20)(1 - (-1))}{100 - 20} = -1 + \frac{20 \times 2}{80} = -1 + 0.5 = \mathbf{-0.5}$$
2. **Z-Score** for $x = 75$ ($\mu = 50, \sigma = 10$):
   $$z = \frac{75 - 50}{10} = \mathbf{2.5}$$
3. **Decimal Scaling** for `[-95, 20, 100]`: $\max|x| = 100$. Since $100/10^2 = 1 \not< 1$ and $100/10^3 = 0.1 < 1$, **$j = 3$** → `[-0.095, 0.020, 0.100]`.

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [Q45](../../../Pyqs/dbms-warehousing/q45/README.md), [Q46](../../../Pyqs/dbms-warehousing/q46/README.md), [Q47](../../../Pyqs/dbms-warehousing/q47/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-18/README.md)
