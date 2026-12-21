# Q01: ER Modelling — Weak Entity Key (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q01` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md) |

## Question
A weak entity `Dependent` is identified by `employee_id` together with a `dependent_name` that is unique only within one employee. Which is the appropriate key for its mapped relation?

- **A.** `employee_id` only
- **B.** `dependent_name` only
- **C.** `(employee_id, dependent_name)`
- **D.** `birth_date` only

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — `(employee_id, dependent_name)`**

A weak entity type does not have enough attributes to form a primary key on its own. When mapped to a relation, its primary key is the **composite key** formed by combining:
1. The **primary key of its identifying (owner) entity** (`employee_id`), and
2. The weak entity's **partial key / discriminator** (`dependent_name`).

Why the other options are incorrect:
- **A (`employee_id` only):** Cannot distinguish multiple dependents belonging to the same employee.
- **B (`dependent_name` only):** Is only unique *within* one employee, not globally (two different employees can both have a dependent named `"Alex"`).
- **D (`birth_date` only):** Neither uniquely identifies a dependent (twins or coincidences across employees) nor serves as the identifying owner key.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A weak entity's mapped primary key is always `(Owner_PK, Partial_Key)`, and `Owner_PK` is also a `NOT NULL` foreign key referencing the owner relation.
- **Concept Card:** [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md)
- **Navigation:** [All DBMS PYQs](../README.md) • [Next →](../q02/README.md)
