# Q48: Data Transformation — Equal-Frequency Binning (Means) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q48` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 18 — Discretization (Binning) & Smoothing](../../../Flashcards/dbms-warehousing/card-18/README.md) |

## Question
Sorted data `[2, 4, 6, 8, 10, 30]` are partitioned into two equal-frequency bins of three values each. After smoothing by bin means, what value replaces `30`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`16`**

1. **Partition into 2 equal-frequency (equal-depth) bins** of 3 values each:
   - Bin 1: `[2, 4, 6]`
   - Bin 2: `[8, 10, 30]`
2. **Compute the mean of Bin 2** (which contains `30`):
   $$\mu_{\text{Bin 2}} = \frac{8 + 10 + 30}{3} = \frac{48}{3} = 16$$

Smoothing by bin means replaces every value in Bin 2 with `16`, so `[8, 10, 30]` becomes `[16, 16, 16]`. Thus **`30` is replaced by `16`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Equal-**frequency** (equal-depth) binning puts the same *count* of points in each bin, whereas equal-**width** binning gives each bin the same numeric *interval length* $((\max - \min)/k)$.
- **Concept Card:** [Card 18 — Discretization (Binning) & Smoothing](../../../Flashcards/dbms-warehousing/card-18/README.md)
- **Navigation:** [← Previous](../q47/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q49/README.md)
