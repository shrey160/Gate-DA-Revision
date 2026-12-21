# Card 19: Sampling & Data Compression

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M6 — Data Types & Data Transformation (Scaling, Binning, Sampling) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 12 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Probability & Sampling) • Downstream: [ML — Card 23](../../ml/card-23/README.md) (PCA as lossy dimensionality reduction) |

## Front Prompt
Compare sampling methods, lossless vs lossy compression, and compression ratio vs space saving.

## Core Card Content
- **SRSWOR (without replacement):** Each size-$n$ subset equally likely; inclusion prob $= n / N$.
- **SRSWR (with replacement):** Repeats allowed.
- **Stratified sampling:** Sample within predefined strata (ensures rare groups appear; needs weighting if disproportionate).
- **Systematic sampling:** Random start + every $k$-th item — distorted if input has periodic ordering.
- **Compression:**
  - *Lossless* (exact recovery): RLE, Dictionary/LZ
  - *Lossy* (approximate): PCA, Wavelets, truncation
- **Compression Ratio:** $\text{CR} = \dfrac{\text{Original}}{\text{Compressed}}$
- **Space Saving:** $1 - \dfrac{\text{Compressed}}{\text{Original}} = 1 - \dfrac{1}{\text{CR}}$

> **Exam Trap:** RLE of `A,A,A,A,A,B,B` is `(A,5),(B,2)` — actual byte savings depend on symbol and count encoding sizes.

## Deeper Explanation
- **SRSWOR vs. SRSWR inclusion probability:**
  - In SRSWOR (no repeats), there are $\binom{N}{n}$ equally likely subsets, and every item's probability of being included in the sample is exactly $n / N$.
  - In SRSWR (repeats allowed), an item's probability of being picked *at least once* in $n$ draws is $1 - (1 - 1/N)^n$.
- **Why stratified beats SRS for skewed populations:** If a minority class is only 1% of the data, a small SRS might miss it completely. Stratified sampling guarantees representation from every stratum (proportional or disproportionate with inverse-probability weights).
- **Systematic sampling periodicity trap:** If daily sales data is sorted chronologically with a 7-day weekend spike, picking every $k = 7$-th record samples *only Sundays* (or *only Mondays*)—massively biasing the estimate!
- **Negative compression (expansion) is possible:** On high-entropy or non-repeating data like `A,B,C,D,E`, RLE produces `(A,1),(B,1),(C,1),(D,1),(E,1)` — doubling the number of tokens ($\text{CR} < 1$, negative space saving).

## Simple Worked Example
A sensor log has $800\text{ KB}$ of data compressed losslessly via RLE to $200\text{ KB}$:
- **Compression Ratio:** $\text{CR} = 800 / 200 = \mathbf{4.0}$ (i.e., `4:1`).
- **Space Saving:** $1 - 200/800 = 1 - 1/4 = \mathbf{0.75\;(75\%)}$.
- **Reverse check:** If $\text{CR} = 5$, Space Saving $= 1 - 1/5 = \mathbf{80\%}$ (not `20%`—`20%` is the *remaining* size!).

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [Q49](../../../Pyqs/dbms-warehousing/q49/README.md)
- **Navigation:** [← Previous](../card-18/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-20/README.md)
