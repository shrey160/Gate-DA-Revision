# Q07: Keys & Integrity — Primary Key & Foreign Key Properties (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q07` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Relational Model & Keys](../../../Flashcards/dbms-warehousing/card-02/README.md), [Card 03 — Integrity Constraints & SQL Actions](../../../Flashcards/dbms-warehousing/card-03/README.md) |

## Question
Select all correct statements under ordinary relational/SQL key meanings.

- **A.** A primary key is unique and non-`NULL`
- **B.** A foreign key must be unique in the referencing table
- **C.** A foreign key may occur in many referencing rows
- **D.** Current uniqueness of a column proves it is a key for all legal future instances

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

Evaluating each statement:
- **A (True):** Entity integrity requires every primary key attribute to be both `UNIQUE` and `NOT NULL`.
- **B (False):** A foreign key references a candidate/primary key in the *parent* table, but it does not need to be unique in the *child* (referencing) table.
- **C (True):** In `1:N` relationships (e.g., many orders referencing the same `customer_id`), the same foreign key value routinely repeats across multiple referencing rows.
- **D (False):** Keys are schema-level integrity constraints declared over *all* valid database states; observing distinct values in one current table instance never proves uniqueness for future inserts.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A foreign key must reference a unique key in the parent table, but it can repeat freely (and even be `NULL`, unless constrained) in the referencing table.
- **Concept Card:** [Card 02](../../../Flashcards/dbms-warehousing/card-02/README.md), [Card 03](../../../Flashcards/dbms-warehousing/card-03/README.md)
- **Navigation:** [← Previous](../q06/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q08/README.md)
