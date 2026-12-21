# DBMS & Data Warehousing (`dbms-warehousing`) — Flashcards Deck

> **GATE 2027 • Data Science & Artificial Intelligence (DA) • Section 5**
>
> **24 Concept & Formula Cards** • **16 Worked Revision Checkpoints (Q1–Q16)** • **7 Syllabus Modules (M1–M7)**

| Field | Details |
| :--- | :--- |
| **Roadmap Stage** | Stage 2 of 7 (Layer 2 — Data Systems, Code & Algorithms) |
| **Syllabus Coverage** | Official GATE 2027 DA Section 5 (ER-model, relational algebra, tuple calculus, SQL, integrity constraints, normal forms, file organization, indexing, data types, data transformation, and multidimensional warehouse modelling) |
| **Checkpoints** | [All 16 Worked Checkpoints (Q1–Q16)](./checkpoints/README.md) |
| **Practice Bank** | [DBMS & Data Warehousing Revision Bank — 56 Q&A (`q01`–`q56`)](../../Pyqs/dbms-warehousing/README.md) |
| **Original PDF** | [GATE_DA_DBMS_Warehousing_Flashcards.pdf](../GATE_DA_DBMS_Warehousing_Flashcards.pdf) |
| **Master Roadmap** | [INDEX.md — GATE DA 2027 Master Index](../../INDEX.md) |

---

## Syllabus Scope & Semantics Note

- **Included:** All 9 official GATE 2027 DA Section 5 topics across Units 1–16 (ER modelling, relational model & integrity constraints, relational algebra, tuple relational calculus, SQL, functional dependencies & normal forms, file organization & indexing/B+ trees, data types & transformations, and data warehousing/OLAP).
- **Explicitly Excluded:** Transactions, concurrency control, and crash recovery are **outside** GATE DA Section 5.
- **Set vs. Bag & 3VL:** Classical relational algebra uses **set semantics** without `NULL` (so $\pi$ eliminates duplicates). SQL uses **bag (multiset) semantics** and **three-valued logic (3VL: `TRUE`, `FALSE`, `UNKNOWN`)**.

> **Master First Tip:** Distinguish `WHERE` vs. `ON` vs. `HAVING`, memorize the binary lossless join test $(R_1 \cap R_2) \to R_1 \text{ or } R_2$, and nail B+ tree node order inequalities ($p \cdot P_{\text{block}} + (p - 1) \cdot K \le B$).

> **How to Use This Deck:** On every card, read the **Front Prompt** and state the rule, formula, or edge case aloud before reading the rest of the card. On the 16 [Checkpoints](./checkpoints/README.md), solve on paper before expanding `<details>`.

---

## Downstream Connections ("Feeds Into")

| DBMS Concept | Downstream Payoff |
| :--- | :--- |
| **Quantifiers & Double Negation** ([Card 06](./card-06/README.md), TRC `¬∃r ¬∃t`) | [AI — Cards 14–16](../ai/README.md) (FOL, Skolemization, Resolution) & [General Aptitude — Card 11](../general-aptitude/card-11/README.md) (Syllogisms & Logic) |
| **B+ Trees & Dynamic Hashing** ([Cards 13–15](./card-14/README.md)) | [Python & DSA — Cards 11–15](../python-dsa/README.md) (Trees, Hashing) & [ML — Cards 13–15](../ml/card-13/README.md) (Decision Tree splits) |
| **Attribute Scales, Scaling & Leakage** ([Cards 16–19](./card-16/README.md)) | [ML — Cards 03, 07, 12, 17, 21, 23, 24](../ml/README.md) (kNN, Ridge, SVM, k-Means, PCA; fit scalers inside CV folds) |
| **Mergeable Statistics & Variance** ([Card 24](./card-24/README.md)) | [Maths — Prob/Stats](../maths/README.md) (weighted mean, population vs. sample variance) |

---

## Syllabus Module Map (M1–M7)

| Module | Syllabus Area (GATE DA Section 5) | Flashcards | Checkpoints |
| :---: | :--- | :--- | :--- |
| **M1** | ER Model, Relational Model, Keys & Integrity Constraints | [Cards 01–03](#module-1-er-model-relational-model--integrity-constraints) | [Q1](./checkpoints/README.md#checkpoint-q1), [Q2](./checkpoints/README.md#checkpoint-q2) |
| **M2** | Relational Algebra & Tuple Relational Calculus (TRC) | [Cards 04–06](#module-2-relational-algebra--tuple-relational-calculus) | [Q3](./checkpoints/README.md#checkpoint-q3), [Q4](./checkpoints/README.md#checkpoint-q4) |
| **M3** | SQL Pipeline, Joins, Grouping, NULL (3VL) & Subqueries | [Cards 07–09](#module-3-sql-pipeline-joins-grouping-null--subqueries) | [Q5](./checkpoints/README.md#checkpoint-q5), [Q6](./checkpoints/README.md#checkpoint-q6) |
| **M4** | Functional Dependencies, Normal Forms & Decompositions | [Cards 10–12](#module-4-functional-dependencies-normal-forms--decompositions) | [Q7](./checkpoints/README.md#checkpoint-q7), [Q8](./checkpoints/README.md#checkpoint-q8) |
| **M5** | File Organization, Block Math, Indexing, B+ Trees & Hashing | [Cards 13–15](#module-5-file-organization-block-math-indexing--b-trees) | [Q9](./checkpoints/README.md#checkpoint-q9), [Q10](./checkpoints/README.md#checkpoint-q10), [Q11](./checkpoints/README.md#checkpoint-q11) |
| **M6** | Data Types & Data Transformation (Scaling, Binning, Sampling) | [Cards 16–19](#module-6-data-types--data-transformation) | [Q12](./checkpoints/README.md#checkpoint-q12), [Q13](./checkpoints/README.md#checkpoint-q13) |
| **M7** | Data Warehousing, Schemas, OLAP Cubes & Measures | [Cards 20–24](#module-7-data-warehousing-olap-cubes--measures) | [Q14](./checkpoints/README.md#checkpoint-q14), [Q15](./checkpoints/README.md#checkpoint-q15), [Q16](./checkpoints/README.md#checkpoint-q16) |

---

## Complete Card Index (Cards 01–24)

### Module 1: ER Model, Relational Model & Integrity Constraints

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [01](./card-01/README.md) | ER-to-Relational Mapping | p. 2 | [Q1](./checkpoints/README.md#checkpoint-q1) | [q01](../../Pyqs/dbms-warehousing/q01/README.md), [q02](../../Pyqs/dbms-warehousing/q02/README.md), [q03](../../Pyqs/dbms-warehousing/q03/README.md), [q04](../../Pyqs/dbms-warehousing/q04/README.md) |
| [02](./card-02/README.md) | Relational Model & Keys | p. 2 | [Q2](./checkpoints/README.md#checkpoint-q2) | [q05](../../Pyqs/dbms-warehousing/q05/README.md), [q06](../../Pyqs/dbms-warehousing/q06/README.md), [q07](../../Pyqs/dbms-warehousing/q07/README.md) |
| [03](./card-03/README.md) | Integrity Constraints & SQL Actions | p. 3 | [Q1](./checkpoints/README.md#checkpoint-q1) | [q03](../../Pyqs/dbms-warehousing/q03/README.md), [q07](../../Pyqs/dbms-warehousing/q07/README.md), [q08](../../Pyqs/dbms-warehousing/q08/README.md) |

### Module 2: Relational Algebra & Tuple Relational Calculus

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [04](./card-04/README.md) | Relational Algebra Operators & Join Bounds | p. 4 | [Q3](./checkpoints/README.md#checkpoint-q3) | [q09](../../Pyqs/dbms-warehousing/q09/README.md), [q10](../../Pyqs/dbms-warehousing/q10/README.md), [q12](../../Pyqs/dbms-warehousing/q12/README.md) |
| [05](./card-05/README.md) | Relational Division (÷) | p. 4 | [Q4](./checkpoints/README.md#checkpoint-q4) | [q11](../../Pyqs/dbms-warehousing/q11/README.md), [q14](../../Pyqs/dbms-warehousing/q14/README.md) |
| [06](./card-06/README.md) | Tuple Relational Calculus (TRC) & Safety | p. 4 | [Q4](./checkpoints/README.md#checkpoint-q4) | [q11](../../Pyqs/dbms-warehousing/q11/README.md), [q13](../../Pyqs/dbms-warehousing/q13/README.md), [q14](../../Pyqs/dbms-warehousing/q14/README.md) |

### Module 3: SQL Pipeline, Joins, Grouping, NULL & Subqueries

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [07](./card-07/README.md) | SQL Execution Pipeline & Duplicates | p. 5 | [Q5](./checkpoints/README.md#checkpoint-q5) | [q17](../../Pyqs/dbms-warehousing/q17/README.md), [q18](../../Pyqs/dbms-warehousing/q18/README.md), [q20](../../Pyqs/dbms-warehousing/q20/README.md), [q21](../../Pyqs/dbms-warehousing/q21/README.md) |
| [08](./card-08/README.md) | Three-Valued Logic (3VL) & NULL Aggregates | p. 6 | [Q5](./checkpoints/README.md#checkpoint-q5), [Q6](./checkpoints/README.md#checkpoint-q6) | [q15](../../Pyqs/dbms-warehousing/q15/README.md), [q16](../../Pyqs/dbms-warehousing/q16/README.md), [q17](../../Pyqs/dbms-warehousing/q17/README.md), [q20](../../Pyqs/dbms-warehousing/q20/README.md), [q24](../../Pyqs/dbms-warehousing/q24/README.md) |
| [09](./card-09/README.md) | LEFT JOIN Placement, NOT IN & Universal SQL | p. 6 | [Q5](./checkpoints/README.md#checkpoint-q5), [Q6](./checkpoints/README.md#checkpoint-q6) | [q14](../../Pyqs/dbms-warehousing/q14/README.md), [q19](../../Pyqs/dbms-warehousing/q19/README.md), [q22](../../Pyqs/dbms-warehousing/q22/README.md), [q23](../../Pyqs/dbms-warehousing/q23/README.md) |

### Module 4: Functional Dependencies, Normal Forms & Decompositions

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [10](./card-10/README.md) | FDs, Attribute Closure & Minimal Cover | p. 7 | [Q7](./checkpoints/README.md#checkpoint-q7) | [q25](../../Pyqs/dbms-warehousing/q25/README.md), [q26](../../Pyqs/dbms-warehousing/q26/README.md), [q27](../../Pyqs/dbms-warehousing/q27/README.md), [q28](../../Pyqs/dbms-warehousing/q28/README.md) |
| [11](./card-11/README.md) | Normal Forms Hierarchy (1NF → BCNF → 4NF) | p. 7 | [Q7](./checkpoints/README.md#checkpoint-q7), [Q8](./checkpoints/README.md#checkpoint-q8) | [q29](../../Pyqs/dbms-warehousing/q29/README.md), [q30](../../Pyqs/dbms-warehousing/q30/README.md), [q31](../../Pyqs/dbms-warehousing/q31/README.md) |
| [12](./card-12/README.md) | Lossless Join & Dependency Preservation | p. 8 | [Q8](./checkpoints/README.md#checkpoint-q8) | [q31](../../Pyqs/dbms-warehousing/q31/README.md), [q32](../../Pyqs/dbms-warehousing/q32/README.md), [q33](../../Pyqs/dbms-warehousing/q33/README.md), [q34](../../Pyqs/dbms-warehousing/q34/README.md) |

### Module 5: File Organization, Block Math, Indexing & B+ Trees

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [13](./card-13/README.md) | File Organization & Block Calculations | p. 9 | [Q9](./checkpoints/README.md#checkpoint-q9) | [q35](../../Pyqs/dbms-warehousing/q35/README.md), [q36](../../Pyqs/dbms-warehousing/q36/README.md), [q37](../../Pyqs/dbms-warehousing/q37/README.md), [q38](../../Pyqs/dbms-warehousing/q38/README.md) |
| [14](./card-14/README.md) | Index Classification & B+ Tree Order Formulas | p. 9 | [Q10](./checkpoints/README.md#checkpoint-q10), [Q11](./checkpoints/README.md#checkpoint-q11) | [q39](../../Pyqs/dbms-warehousing/q39/README.md), [q40](../../Pyqs/dbms-warehousing/q40/README.md), [q42](../../Pyqs/dbms-warehousing/q42/README.md) |
| [15](./card-15/README.md) | B+ Tree Splits, Height & Dynamic Hashing | p. 10 | [Q10](./checkpoints/README.md#checkpoint-q10), [Q11](./checkpoints/README.md#checkpoint-q11) | [q38](../../Pyqs/dbms-warehousing/q38/README.md), [q41](../../Pyqs/dbms-warehousing/q41/README.md), [q42](../../Pyqs/dbms-warehousing/q42/README.md) |

### Module 6: Data Types & Data Transformation

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [16](./card-16/README.md) | Attribute Scales & Data Cleaning | p. 11 | — | [q43](../../Pyqs/dbms-warehousing/q43/README.md), [q44](../../Pyqs/dbms-warehousing/q44/README.md) |
| [17](./card-17/README.md) | Feature Normalization Formulas | p. 11 | [Q12](./checkpoints/README.md#checkpoint-q12) | [q45](../../Pyqs/dbms-warehousing/q45/README.md), [q46](../../Pyqs/dbms-warehousing/q46/README.md), [q47](../../Pyqs/dbms-warehousing/q47/README.md) |
| [18](./card-18/README.md) | Discretization (Binning) & Smoothing | p. 12 | [Q13](./checkpoints/README.md#checkpoint-q13) | [q48](../../Pyqs/dbms-warehousing/q48/README.md) |
| [19](./card-19/README.md) | Sampling & Data Compression | p. 12 | [Q13](./checkpoints/README.md#checkpoint-q13) | [q49](../../Pyqs/dbms-warehousing/q49/README.md) |

### Module 7: Data Warehousing, OLAP Cubes & Measures

| Card | Title | PDF Page | Checkpoints | Key PYQs |
| :---: | :--- | :---: | :--- | :--- |
| [20](./card-20/README.md) | OLTP vs OLAP & Grain-First Design | p. 13 | — | [q50](../../Pyqs/dbms-warehousing/q50/README.md), [q51](../../Pyqs/dbms-warehousing/q51/README.md) |
| [21](./card-21/README.md) | Multidimensional Schemas | p. 13 | — | [q50](../../Pyqs/dbms-warehousing/q50/README.md), [q51](../../Pyqs/dbms-warehousing/q51/README.md) |
| [22](./card-22/README.md) | Concept Hierarchies, OLAP Ops & Summarizability | p. 14 | [Q14](./checkpoints/README.md#checkpoint-q14) | [q52](../../Pyqs/dbms-warehousing/q52/README.md), [q53](../../Pyqs/dbms-warehousing/q53/README.md), [q54](../../Pyqs/dbms-warehousing/q54/README.md) |
| [23](./card-23/README.md) | Data Cube Math: Cuboids vs Cells & SQL CUBE/ROLLUP | p. 14 | [Q14](./checkpoints/README.md#checkpoint-q14) | [q52](../../Pyqs/dbms-warehousing/q52/README.md), [q53](../../Pyqs/dbms-warehousing/q53/README.md), [q54](../../Pyqs/dbms-warehousing/q54/README.md) |
| [24](./card-24/README.md) | Measure Categorization & Mergeable Computation | p. 15 | [Q15](./checkpoints/README.md#checkpoint-q15), [Q16](./checkpoints/README.md#checkpoint-q16) | [q55](../../Pyqs/dbms-warehousing/q55/README.md), [q56](../../Pyqs/dbms-warehousing/q56/README.md) |

---

*Sources: Official GATE 2027 DA Syllabus (IIT Madras, Section 5: `DA_GATE2027_Syllabus.pdf`) and DBMS & Warehousing Study Guide (Units 1–16; Silberschatz/Korth/Sudarshan 7th ed., Han/Kamber/Pei, Gray et al. Data Cube).*
