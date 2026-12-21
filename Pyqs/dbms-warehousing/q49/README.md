# Q49: Sampling & Compression — Sampling Methods & Lossless (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q49` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 19 — Sampling & Data Compression](../../../Flashcards/dbms-warehousing/card-19/README.md) |

## Question
Select all correct statements.

- **A.** Simple random sampling without replacement cannot select an item twice
- **B.** Lossy compression guarantees exact reconstruction
- **C.** Stratified sampling draws within predefined groups
- **D.** Systematic sampling can be affected by periodic input order

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluating each statement:
- **A (True):** In simple random sampling *without replacement* (`SRSWOR`), once an item is selected it is removed from the pool, so it cannot be picked again.
- **B (False):** Only **lossless** compression guarantees exact bit-for-bit reconstruction. **Lossy** compression discards information to achieve higher compression ratios and gives only an approximation.
- **C (True):** Stratified sampling partitions the population into homogeneous predefined strata (groups) and samples within each stratum (preserving rare classes/groups).
- **D (True):** Systematic sampling selects every $k$-th item. If the data has an underlying periodicity with period matching (or dividing) $k$, the sample can become severely biased.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use **stratified sampling** for imbalanced classes; watch for **periodicity bias** in systematic sampling; only **lossless** compression reconstructs exact originals.
- **Concept Card:** [Card 19 — Sampling & Data Compression](../../../Flashcards/dbms-warehousing/card-19/README.md)
- **Navigation:** [← Previous](../q48/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q50/README.md)
