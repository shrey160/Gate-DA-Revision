# Q14: Tuple Calculus — Universal Quantification (`NOT EXISTS`) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q14` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Relational Division (÷)](../../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06 — Tuple Relational Calculus (TRC) & Safety](../../../Flashcards/dbms-warehousing/card-06/README.md), [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md) |

## Question
For a fixed student $s$, which condition expresses that $s$ takes every required course? (All IDs are non-`NULL`.)

- **A.** `EXISTS r in Required: EXISTS matching Takes tuple`
- **B.** `NOT EXISTS r in Required: EXISTS matching Takes tuple`
- **C.** `EXISTS r in Required: NOT EXISTS matching Takes tuple`
- **D.** `NOT EXISTS r in Required: NOT EXISTS matching Takes tuple`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D — `NOT EXISTS r in Required: NOT EXISTS matching Takes tuple`**

Universal quantification ($\forall$) is expressed in TRC and SQL via **double negation**:
$$\forall r \in \text{Required},\; P(s, r) \;\equiv\; \neg \exists r \in \text{Required},\; \neg P(s, r)$$

Read literally: *"There does not exist a required course $r$ for which no matching `Takes` tuple exists for student $s$."* This also handles an empty `Required` set correctly (vacuously true).

Why the other options are incorrect:
- **A:** Expresses "$s$ takes *at least one* required course" ($\exists r\, P$).
- **B:** Expresses "$s$ takes *no* required course" ($\neg \exists r\, P \equiv \forall r\, \neg P$).
- **C:** Expresses "$s$ is *missing at least one* required course" ($\exists r\, \neg P$ — the exact negation of what we want).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** "For all $r$, $s$ takes $r$" translates to `NOT EXISTS r (NOT EXISTS matching Takes)` — double negation is the canonical SQL/TRC idiom for division.
- **Concept Card:** [Card 05](../../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06](../../../Flashcards/dbms-warehousing/card-06/README.md), [Card 09](../../../Flashcards/dbms-warehousing/card-09/README.md)
- **Navigation:** [← Previous](../q13/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q15/README.md)
