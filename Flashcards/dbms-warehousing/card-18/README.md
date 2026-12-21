# Card 18: Discretization (Binning) & Smoothing

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M6 — Data Types & Data Transformation (Scaling, Binning, Sampling) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Upstream: [Card 16](../card-16/README.md) (Ordinal vs Interval) • Downstream: [ML — Card 13](../../ml/card-13/README.md) (Decision Tree continuous-to-discrete splits) |

## Front Prompt
Compare Equal-Width vs Equal-Frequency binning and the three bin-smoothing methods.

## Core Card Content
- **Equal-Width ($k$ bins):** Interval width $w = (\max - \min) / k$. Declare boundary convention (e.g., $[0, 10), [10, 20), [20, 30]$). Sensitive to outliers.
- **Equal-Frequency (Equal-Depth):** Sort values and place $\approx N / k$ items per bin. Ties may prevent exact equal counts if equal values stay together.
- **Smoothing:** Replace each bin's values by its:
  - **bin mean**
  - **bin median**
  - **closest bin boundary** ($\min$ or $\max$ of that bin; break exact midpoint ties by stated rule)
- **Supervised vs Unsupervised:** Binning is **unsupervised**; entropy / chi-merge discretization uses class labels (fit on training set only).

> **Exam Trap:** Bin-mean smoothing loses exact individual values and is therefore a **lossy** transformation.

## Deeper Explanation
- **Why equal-width suffers from outliers:** Suppose ages are `{18, 19, 20, 21, 22, 98}` with $k = 2$. Equal-width gives $w = (98 - 18)/2 = 40$: bin 1 is `[18, 58)` (5 values), bin 2 is `[58, 98]` (1 value)—heavily skewed! Equal-frequency gives `{18, 19, 20}` and `{21, 22, 98}` (balanced counts, though wide range in bin 2).
- **Smoothing by bin boundaries step by step:** For a bin `[a, ..., x, ..., b]` where `a = min` and `b = max`, each value `x` is replaced by `a` if `x - a ≤ b - x`, else `b`. (Notice the endpoints `a` and `b` stay unchanged!)
- **Always sort first:** Both equal-frequency binning and bin-boundary smoothing require sorted data.
- **Impact of outliers on mean vs. median smoothing:** Within a bin `[8, 10, 30]`, the mean is pulled to `16`, whereas the median stays robust at `10`.

## Simple Worked Example
Sorted data: `[4, 8, 9, 15, 21, 24]`, $k = 2$ equal-frequency bins (`3` items each):
- **Bin 1:** `[4, 8, 9]` (min $= 4$, max $= 9$)
  - Mean $= 21/3 = 7$ → `[7, 7, 7]`
  - Median $= 8$ → `[8, 8, 8]`
  - Boundaries: `8` is closer to `9` (`|8-9|=1 < |8-4|=4`) → `[4, 9, 9]`
- **Bin 2:** `[15, 21, 24]` (min $= 15$, max $= 24$)
  - Mean $= 60/3 = 20$ → `[20, 20, 20]`
  - Median $= 21$ → `[21, 21, 21]`
  - Boundaries: `21` is closer to `24` (`|21-24|=3 < |21-15|=6`) → `[15, 24, 24]`

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q48](../../../Pyqs/dbms-warehousing/q48/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-19/README.md)
