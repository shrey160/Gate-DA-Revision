# Q43: Data Types — Postcode Measurement Scale (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q43` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 16 — Attribute Scales & Data Cleaning](../../../Flashcards/dbms-warehousing/card-16/README.md) |

## Question
A postcode is stored as `INTEGER` but is used only as a geographic label. What is its measurement type?

- **A.** Nominal
- **B.** Ordinal by necessity
- **C.** Ratio
- **D.** Continuous by necessity

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — Nominal**

Measurement scale (Nominal / Ordinal / Interval / Ratio) depends on the **real-world semantics** of the attribute, **not** its SQL storage data type.

Postcode digits (e.g., `600036`, `110001`) are purely categorical identifiers. Adding, subtracting, averaging, or ordering them numerically has no arithmetic meaning → **Nominal**.

Why the other options are incorrect:
- **B (Ordinal):** Being stored as an integer does not confer a meaningful rank ordering.
- **C (Ratio):** Has neither meaningful differences nor a true zero.
- **D (Continuous):** Discrete finite label codes, not continuous real measurements.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always classify attribute scale by **semantics**, never by storage type (`INTEGER` IDs, phone numbers, and postcodes are **nominal**).
- **Concept Card:** [Card 16 — Attribute Scales & Data Cleaning](../../../Flashcards/dbms-warehousing/card-16/README.md)
- **Navigation:** [← Previous](../q42/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q44/README.md)
