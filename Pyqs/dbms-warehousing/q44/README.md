# Q44: Data Types — Ordinal, Interval, Ratio & Discrete (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q44` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 16 — Attribute Scales & Data Cleaning](../../../Flashcards/dbms-warehousing/card-16/README.md) |

## Question
Select all correct classifications.

- **A.** Low/medium/high satisfaction is ordinal
- **B.** Celsius temperature is a ratio scale
- **C.** Duration in seconds is ordinarily ratio-scaled
- **D.** Number of orders is discrete

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluating each classification:
- **A (True):** `Low < Medium < High` has a meaningful rank order without guaranteed equal spacing between categories → **Ordinal**.
- **B (False):** $0^\circ\text{C}$ is an **arbitrary** zero (freezing point of water, not absence of thermal energy), so $20^\circ\text{C}$ is *not* "twice as hot" as $10^\circ\text{C}$. Celsius is **interval**, not ratio. (Kelvin *is* ratio.)
- **C (True):** Duration in seconds has a **true zero** (0 seconds = no duration), so both differences and ratios ($20\text{s} = 2 \times 10\text{s}$) are meaningful → **Ratio**.
- **D (True):** Counts of orders take integer values $\{0, 1, 2, \dots\}$ → **Discrete**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Interval** scales have meaningful differences but an arbitrary zero (Celsius, calendar year); **Ratio** scales have a true absolute zero (Kelvin, duration, mass, counts).
- **Concept Card:** [Card 16 — Attribute Scales & Data Cleaning](../../../Flashcards/dbms-warehousing/card-16/README.md)
- **Navigation:** [← Previous](../q43/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q45/README.md)
