# Card 03: Integrity Constraints & SQL Actions

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M1 — ER Model, Relational Model, Keys & Integrity Constraints |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Downstream: [Card 08](../card-08/README.md) (3VL `UNKNOWN` semantics) |

## Front Prompt
What are entity/referential integrity rules, `CHECK` + `NULL` semantics, and FK delete actions?

## Core Card Content
- **Entity integrity:** Primary key attributes can never be `NULL`.
- **Referential integrity:** Every non-`NULL` FK value must match an existing referenced PK/`UNIQUE` value.
- **`CHECK` constraint:** Rejects only `FALSE`; accepts both `TRUE` and `UNKNOWN` (when column is `NULL`). Add `NOT NULL` if mandatory.
- **FK `ON DELETE` actions:**
  - `RESTRICT` / `NO ACTION`: reject parent delete
  - `CASCADE`: delete matching child rows
  - `SET NULL`: requires nullable FK column

> **Exam Trap:** Declaring a foreign key does not imply `CASCADE` by default, and a nullable `UNIQUE` column does not behave identically to a `PRIMARY KEY`.

## Deeper Explanation
- **Opposite 3VL polarity (`CHECK` vs. `WHERE`):** This is one of the most tested SQL subtleties in GATE!
  - `WHERE` / `HAVING` **keep only `TRUE`** (drop `FALSE` and `UNKNOWN`).
  - `CHECK` **rejects only `FALSE`** (allows `TRUE` and `UNKNOWN`).
- **Why a `NULL` FK passes referential integrity:** Referential integrity asks *"if a child references a parent, does that parent exist?"* A `NULL` FK expresses *"no parent referenced yet"*, so it is permitted unless the FK column also has `NOT NULL`.
- **FK repeating values:** Unlike a primary key, an FK in the referencing (child) table can freely repeat across many rows (that is precisely how 1:N works). It only needs to reference a PK or `UNIQUE` key in the *parent* table.
- **`UNIQUE` vs. `PRIMARY KEY`:** A table can have multiple `UNIQUE` constraints (and in standard SQL/PostgreSQL, multiple `NULL` rows do not violate `UNIQUE`), whereas a table has at most one `PRIMARY KEY` and none of its columns may be `NULL`.
- **Default `ON DELETE` behavior:** In standard SQL and PostgreSQL, omitting `ON DELETE` defaults to `NO ACTION` (or `RESTRICT` depending on deferral), never `CASCADE`.

## Simple Worked Example
```sql
CREATE TABLE ExamResult (
    roll_no INT PRIMARY KEY,
    dept_id INT REFERENCES Department(dept_id) ON DELETE SET NULL,
    score   INT CHECK (score >= 0)
);
```
Test inserts (assuming `Department` has `dept_id = 10`):
1. `(1, 10, 85)` → **Accepted** (`score >= 0` is `TRUE`, parent `10` exists).
2. `(2, NULL, NULL)` → **Accepted** (nullable FK bypasses referential check; `NULL >= 0` is `UNKNOWN`, which `CHECK` allows!).
3. `(3, 10, -5)` → **Rejected** (`-5 >= 0` is `FALSE`).
4. `(4, 99, 70)` → **Rejected** (`dept_id = 99` not in `Department`).
5. `DELETE FROM Department WHERE dept_id = 10;` → **Succeeds**, setting `dept_id = NULL` on row `roll_no = 1`.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [Q03](../../../Pyqs/dbms-warehousing/q03/README.md), [Q07](../../../Pyqs/dbms-warehousing/q07/README.md), [Q08](../../../Pyqs/dbms-warehousing/q08/README.md)
- **Navigation:** [← Previous](../card-02/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-04/README.md)
