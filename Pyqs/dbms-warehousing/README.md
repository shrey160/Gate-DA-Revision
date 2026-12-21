# DBMS & Data Warehousing (`dbms-warehousing`) — 56 Q&A Revision Bank

> **GATE 2027 • Data Science & Artificial Intelligence (DA) • Section 5**
>
> All 56 GATE-style practice questions spanning ER modelling, relational algebra, SQL, normalization, B+ tree indexing, data preprocessing, and OLAP cubes — each with a cover-and-reveal worked solution.

| Field | Details |
| :--- | :--- |
| **Total Questions** | 56 (`Q01`–`Q56`) — MCQ / MSQ / NAT |
| **Companion Flashcards** | [DBMS & Data Warehousing Flashcards Deck (24 Cards + 16 Checkpoints)](../../Flashcards/dbms-warehousing/README.md) |
| **Original PDF** | [GATE_DA_DBMS_Warehousing_Revision_Bank.pdf](../GATE_DA_DBMS_Warehousing_Revision_Bank.pdf) |
| **Master Roadmap** | [INDEX.md — GATE DA 2027 Master Index](../../INDEX.md) |

> **How to use this bank:** Cover (do not expand) the **Reveal Answer & Worked Solution** `<details>` section while you solve each question, then expand immediately to verify your reasoning. Classical relational algebra uses **set semantics** without `NULL`; SQL uses **bag (multiset) semantics** and **three-valued logic (`TRUE` / `FALSE` / `UNKNOWN`)**.

---

## Parts I–V Overview

| Part | Topic Coverage (GATE DA Section 5) | Question IDs | Count |
| :--- | :--- | :--- | :---: |
| **Part I** | ER Modelling, Keys & Integrity, Relational Algebra, Tuple Calculus | `Q01` – `Q14` | 14 Qs |
| **Part II** | SQL Joins, Grouping, `HAVING`, `NULL` 3VL & Subqueries | `Q15` – `Q24` | 10 Qs |
| **Part III** | Functional Dependencies, Normal Forms (2NF/3NF/BCNF), Decomposition | `Q25` – `Q34` | 10 Qs |
| **Part IV** | File Organization, Unspanned Blocking & B+ Tree Indexing | `Q35` – `Q42` | 8 Qs |
| **Part V** | Data Types, Normalization/Binning, Sampling, Star/Snowflake & OLAP Cubes | `Q43` – `Q56` | 14 Qs |

---

## High-Yield Formulas & Classic Exam Traps

- **SQL 3-Valued Logic:** `CHECK` rejects **only** `FALSE` (allows `UNKNOWN`); `WHERE` keeps **only** `TRUE` (drops `UNKNOWN`). `x NOT IN (..., NULL)` evaluates to `UNKNOWN`.
- **Aggregates on Empty Tables:** Without `GROUP BY`, `COUNT(*)` / `COUNT(x)` return `0`; `SUM` / `AVG` return `NULL` (**1 row**).
- **Lossless Binary Split $(R_1, R_2)$:** Lossless iff $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$. BCNF is always lossless, not always FD-preserving.
- **Storage & B+ Trees:** Unspanned blocking factor $= \lfloor B / R \rfloor$; internal B+ node order: $p \cdot P + (p - 1) \cdot K \le B$.
- **OLAP Cubes & Measures:** $d$ dimensions (detail + `ALL`) $\Rightarrow 2^d$ cuboids and $\prod (c_i + 1)$ dense cells. **Distributive:** `SUM`/`COUNT`/`MIN`/`MAX`; **Algebraic:** `AVG`; **Holistic:** `MEDIAN` / `COUNT(DISTINCT)`.

---

## Complete Question Index (`Q01`–`Q56`)

### Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus (`Q01`–`Q14`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q01](./q01/README.md) | ER Modelling — Weak Entity Key | `MCQ` | [Card 01 — ER-to-Relational Mapping](../../Flashcards/dbms-warehousing/card-01/README.md) |
| [Q02](./q02/README.md) | ER Modelling — M:N Max Relationship Instances | `NAT` | [Card 01 — ER-to-Relational Mapping](../../Flashcards/dbms-warehousing/card-01/README.md) |
| [Q03](./q03/README.md) | ER Modelling — 1:N Foreign Key & Participation | `MSQ` | [Card 01](../../Flashcards/dbms-warehousing/card-01/README.md), [Card 03](../../Flashcards/dbms-warehousing/card-03/README.md) |
| [Q04](./q04/README.md) | ER Modelling — Ternary vs. Three Binary Relationships | `MCQ` | [Card 01 — ER-to-Relational Mapping](../../Flashcards/dbms-warehousing/card-01/README.md) |
| [Q05](./q05/README.md) | Keys & Integrity — Candidate Keys vs. Superkeys | `MCQ` | [Card 02 — Relational Model & Keys](../../Flashcards/dbms-warehousing/card-02/README.md) |
| [Q06](./q06/README.md) | Keys & Integrity — Counting Superkeys | `NAT` | [Card 02 — Relational Model & Keys](../../Flashcards/dbms-warehousing/card-02/README.md) |
| [Q07](./q07/README.md) | Keys & Integrity — Primary Key & Foreign Key Properties | `MSQ` | [Card 02](../../Flashcards/dbms-warehousing/card-02/README.md), [Card 03](../../Flashcards/dbms-warehousing/card-03/README.md) |
| [Q08](./q08/README.md) | Keys & Integrity — `CHECK` Constraint with `NULL` | `MCQ` | [Card 03 — Integrity Constraints & SQL Actions](../../Flashcards/dbms-warehousing/card-03/README.md) |
| [Q09](./q09/README.md) | Relational Algebra — Projection Cardinality (Set Semantics) | `NAT` | [Card 04 — Relational Algebra Operators & Join Bounds](../../Flashcards/dbms-warehousing/card-04/README.md) |
| [Q10](./q10/README.md) | Relational Algebra — Natural Join Cardinality | `NAT` | [Card 04 — Relational Algebra Operators & Join Bounds](../../Flashcards/dbms-warehousing/card-04/README.md) |
| [Q11](./q11/README.md) | Relational Algebra — Division with Empty Divisor | `MCQ` | [Card 05](../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06](../../Flashcards/dbms-warehousing/card-06/README.md) |
| [Q12](./q12/README.md) | Relational Algebra — Set-Semantics Properties | `MSQ` | [Card 04 — Relational Algebra Operators & Join Bounds](../../Flashcards/dbms-warehousing/card-04/README.md) |
| [Q13](./q13/README.md) | Tuple Calculus — Unsafe Expression | `MCQ` | [Card 06 — Tuple Relational Calculus (TRC) & Safety](../../Flashcards/dbms-warehousing/card-06/README.md) |
| [Q14](./q14/README.md) | Tuple Calculus — Universal Quantification (`NOT EXISTS`) | `MCQ` | [Card 05](../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06](../../Flashcards/dbms-warehousing/card-06/README.md), [Card 09](../../Flashcards/dbms-warehousing/card-09/README.md) |

### Part II — SQL: Joins, Grouping, `NULL`s & Subqueries (`Q15`–`Q24`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q15](./q15/README.md) | SQL Joins & Grouping — `LEFT JOIN` with `COUNT(*)` | `NAT` | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../Flashcards/dbms-warehousing/card-08/README.md) |
| [Q16](./q16/README.md) | SQL Joins & Grouping — `LEFT JOIN` with `COUNT(col)` | `NAT` | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../Flashcards/dbms-warehousing/card-08/README.md) |
| [Q17](./q17/README.md) | SQL Joins & Grouping — `INNER JOIN`, `WHERE` & `SUM` | `NAT` | [Card 07](../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08](../../Flashcards/dbms-warehousing/card-08/README.md) |
| [Q18](./q18/README.md) | SQL Joins & Grouping — Filtering Groups with `HAVING` | `MCQ` | [Card 07 — SQL Execution Pipeline & Duplicates](../../Flashcards/dbms-warehousing/card-07/README.md) |
| [Q19](./q19/README.md) | SQL `NULL` & Subqueries — `NOT IN` with `NULL` | `MCQ` | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../Flashcards/dbms-warehousing/card-09/README.md) |
| [Q20](./q20/README.md) | SQL `NULL` & Subqueries — Bag Semantics & `NULL` | `MSQ` | [Card 07](../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08](../../Flashcards/dbms-warehousing/card-08/README.md) |
| [Q21](./q21/README.md) | SQL `NULL` & Subqueries — `UNION ALL` Row Count | `NAT` | [Card 07 — SQL Execution Pipeline & Duplicates](../../Flashcards/dbms-warehousing/card-07/README.md) |
| [Q22](./q22/README.md) | SQL `NULL` & Subqueries — Anti-Join via `NOT EXISTS` | `NAT` | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../Flashcards/dbms-warehousing/card-09/README.md) |
| [Q23](./q23/README.md) | SQL `NULL` & Subqueries — `LEFT JOIN`: `ON` vs `WHERE` | `MCQ` | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../Flashcards/dbms-warehousing/card-09/README.md) |
| [Q24](./q24/README.md) | SQL `NULL` & Subqueries — Aggregates on Empty Table | `MSQ` | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../Flashcards/dbms-warehousing/card-08/README.md) |

### Part III — Functional Dependencies, Normal Forms & Decomposition (`Q25`–`Q34`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q25](./q25/README.md) | Functional Dependencies — Attribute Closure `(AC)+` | `NAT` | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../Flashcards/dbms-warehousing/card-10/README.md) |
| [Q26](./q26/README.md) | Functional Dependencies — Counting Candidate Keys | `NAT` | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../Flashcards/dbms-warehousing/card-10/README.md) |
| [Q27](./q27/README.md) | Functional Dependencies — Minimal (Canonical) Cover | `MCQ` | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../Flashcards/dbms-warehousing/card-10/README.md) |
| [Q28](./q28/README.md) | Functional Dependencies — Armstrong's Axioms | `MSQ` | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../Flashcards/dbms-warehousing/card-10/README.md) |
| [Q29](./q29/README.md) | Normal Forms — Highest Normal Form (3NF vs BCNF) | `MCQ` | [Card 11 — Normal Forms Hierarchy](../../Flashcards/dbms-warehousing/card-11/README.md) |
| [Q30](./q30/README.md) | Normal Forms — Partial Dependency & 2NF Violation | `MCQ` | [Card 11 — Normal Forms Hierarchy](../../Flashcards/dbms-warehousing/card-11/README.md) |
| [Q31](./q31/README.md) | Normal Forms — Properties of BCNF, 3NF & Prime Attributes | `MSQ` | [Card 11](../../Flashcards/dbms-warehousing/card-11/README.md), [Card 12](../../Flashcards/dbms-warehousing/card-12/README.md) |
| [Q32](./q32/README.md) | Decomposition — Lossless & Dependency Preserving | `MCQ` | [Card 12 — Lossless Join & Dependency Preservation](../../Flashcards/dbms-warehousing/card-12/README.md) |
| [Q33](./q33/README.md) | Decomposition — Counting Spurious Tuples | `NAT` | [Card 12 — Lossless Join & Dependency Preservation](../../Flashcards/dbms-warehousing/card-12/README.md) |
| [Q34](./q34/README.md) | Decomposition — Lossless BCNF Not Preserving FDs | `MSQ` | [Card 12 — Lossless Join & Dependency Preservation](../../Flashcards/dbms-warehousing/card-12/README.md) |

### Part IV — File Organization, Storage & B+ Tree Indexing (`Q35`–`Q42`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q35](./q35/README.md) | File Organization — Unspanned Blocking Factor | `NAT` | [Card 13 — File Organization & Block Calculations](../../Flashcards/dbms-warehousing/card-13/README.md) |
| [Q36](./q36/README.md) | File Organization — Minimum Data Pages Needed | `NAT` | [Card 13 — File Organization & Block Calculations](../../Flashcards/dbms-warehousing/card-13/README.md) |
| [Q37](./q37/README.md) | File Organization — Heap Unsuccessful Lookup Cost | `MCQ` | [Card 13 — File Organization & Block Calculations](../../Flashcards/dbms-warehousing/card-13/README.md) |
| [Q38](./q38/README.md) | File Organization — Ordered, Hash & Slotted Pages | `MSQ` | [Card 13](../../Flashcards/dbms-warehousing/card-13/README.md), [Card 15](../../Flashcards/dbms-warehousing/card-15/README.md) |
| [Q39](./q39/README.md) | Indexing (B+ Trees) — Internal Node Order `p` | `NAT` | [Card 14 — Index Classification & B+ Tree Order Formulas](../../Flashcards/dbms-warehousing/card-14/README.md) |
| [Q40](./q40/README.md) | Indexing (B+ Trees) — Fully Packed Leaf Pages | `NAT` | [Card 14 — Index Classification & B+ Tree Order Formulas](../../Flashcards/dbms-warehousing/card-14/README.md) |
| [Q41](./q41/README.md) | Indexing (B+ Trees) — Equality Search Page Reads | `NAT` | [Card 15 — B+ Tree Splits, Height & Dynamic Hashing](../../Flashcards/dbms-warehousing/card-15/README.md) |
| [Q42](./q42/README.md) | Indexing (B+ Trees) — B+ Tree vs. Hash Index Workload | `MCQ` | [Card 14](../../Flashcards/dbms-warehousing/card-14/README.md), [Card 15](../../Flashcards/dbms-warehousing/card-15/README.md) |

### Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures (`Q43`–`Q56`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q43](./q43/README.md) | Data Types — Postcode Measurement Scale | `MCQ` | [Card 16 — Attribute Scales & Data Cleaning](../../Flashcards/dbms-warehousing/card-16/README.md) |
| [Q44](./q44/README.md) | Data Types — Ordinal, Interval, Ratio & Discrete | `MSQ` | [Card 16 — Attribute Scales & Data Cleaning](../../Flashcards/dbms-warehousing/card-16/README.md) |
| [Q45](./q45/README.md) | Data Transformation — Min–Max Normalization | `NAT` | [Card 17 — Feature Normalization Formulas](../../Flashcards/dbms-warehousing/card-17/README.md) |
| [Q46](./q46/README.md) | Data Transformation — Z-Score Standardization | `NAT` | [Card 17 — Feature Normalization Formulas](../../Flashcards/dbms-warehousing/card-17/README.md) |
| [Q47](./q47/README.md) | Data Transformation — Decimal Scaling (`j`) | `NAT` | [Card 17 — Feature Normalization Formulas](../../Flashcards/dbms-warehousing/card-17/README.md) |
| [Q48](./q48/README.md) | Data Transformation — Equal-Frequency Binning (Means) | `NAT` | [Card 18 — Discretization (Binning) & Smoothing](../../Flashcards/dbms-warehousing/card-18/README.md) |
| [Q49](./q49/README.md) | Sampling & Compression — Sampling Methods & Lossless | `MSQ` | [Card 19 — Sampling & Data Compression](../../Flashcards/dbms-warehousing/card-19/README.md) |
| [Q50](./q50/README.md) | Warehouse Design — Fact Table Grain & Surrogate Key | `MCQ` | [Card 20](../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21](../../Flashcards/dbms-warehousing/card-21/README.md) |
| [Q51](./q51/README.md) | Warehouse Design — Snowflake, Constellation & Grain | `MSQ` | [Card 20](../../Flashcards/dbms-warehousing/card-20/README.md), [Card 21](../../Flashcards/dbms-warehousing/card-21/README.md) |
| [Q52](./q52/README.md) | Cubes & Hierarchies — Total Cuboids in Full Lattice | `NAT` | [Card 22](../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../Flashcards/dbms-warehousing/card-23/README.md) |
| [Q53](./q53/README.md) | Cubes & Hierarchies — Dense Full Cube Cells | `NAT` | [Card 22](../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../Flashcards/dbms-warehousing/card-23/README.md) |
| [Q54](./q54/README.md) | Cubes & Hierarchies — Roll-up OLAP Operation | `MCQ` | [Card 22](../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../Flashcards/dbms-warehousing/card-23/README.md) |
| [Q55](./q55/README.md) | Warehouse Measures — Weighted Mean Across Partitions | `NAT` | [Card 24 — Measure Categorization & Mergeable Computation](../../Flashcards/dbms-warehousing/card-24/README.md) |
| [Q56](./q56/README.md) | Warehouse Measures — Distributive, Algebraic & Holistic | `MSQ` | [Card 24 — Measure Categorization & Mergeable Computation](../../Flashcards/dbms-warehousing/card-24/README.md) |

---

*Source: Compiled from `DBMS_and_Warehousing_QnA.pdf` (Q01–Q56), aligned to the official GATE 2027 DA Syllabus (Section 5, IIT Madras).*
