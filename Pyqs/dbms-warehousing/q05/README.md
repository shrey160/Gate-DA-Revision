# Q05: Keys & Integrity — Candidate Keys vs. Superkeys (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q05` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Relational Model & Keys](../../../Flashcards/dbms-warehousing/card-02/README.md) |

## Question
Under declared business rules, both `eid` and `email` are unique non-`NULL` attributes of `Employee(eid, email, name)`. Which statement is correct?

- **A.** Only the primary key can be a candidate key
- **B.** `{eid}` and `{email}` can both be candidate keys
- **C.** `{eid, name}` must be a candidate key
- **D.** `name` is a candidate key if its current values happen to be distinct

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B**

A **candidate key** is a **minimal superkey** — a set of attributes that uniquely identifies every tuple under the schema constraints such that no proper subset also does so.

Because both `eid` and `email` are declared unique and non-`NULL`, each singleton `{eid}` and `{email}` uniquely determines every row and is trivially minimal (its only proper subset is $\emptyset$). Therefore, both are candidate keys (and one of them is chosen as the primary key).

Why the other options are incorrect:
- **A (False):** A relation can have multiple candidate keys; the primary key is simply the one selected by the designer.
- **C (False):** `{eid, name}` is a **superkey**, not a candidate key, because its proper subset `{eid}` is already a superkey (not minimal).
- **D (False):** Keys are schema-level constraints that must hold over *all legal instances*, never inferred from accidental uniqueness in a single snapshot.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Candidate key = minimal superkey guaranteed by schema constraints; accidental uniqueness in current rows does not make an attribute a key.
- **Concept Card:** [Card 02 — Relational Model & Keys](../../../Flashcards/dbms-warehousing/card-02/README.md)
- **Navigation:** [← Previous](../q04/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q06/README.md)
