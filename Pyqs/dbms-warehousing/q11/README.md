# Q11: Relational Algebra — Division with Empty Divisor (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q11` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 05 — Relational Division (÷)](../../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06 — Tuple Relational Calculus (TRC) & Safety](../../../Flashcards/dbms-warehousing/card-06/README.md) |

## Question
A division-style query uses `Candidates` $= \pi_{\text{sid}}(\text{Student})$ and returns candidates paired with every `cid` in `Required`. If `Required` is empty, what is the result?

- **A.** Every candidate student
- **B.** No students
- **C.** Only students with at least one `Takes` row
- **D.** The query is undefined

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — Every candidate student**

The query asks for all $s \in \text{Candidates}$ satisfying:
$$\forall c \in \text{Required},\; (s, c) \in \text{Takes}$$

When `Required` $= \emptyset$, universal quantification over an empty set is **vacuously true**: there is *no* required course $c$ that any student fails to take. In relational algebra difference form:
$$\text{Candidates} - \pi_{\text{sid}}\bigl((\text{Candidates} \times \text{Required}) - \text{Takes}\bigr)$$
Because $\text{Candidates} \times \emptyset = \emptyset$, the subtracted set is $\emptyset$, leaving all of `Candidates`.

Why the other options are incorrect:
- **B (False):** Confuses universal quantification ($\forall$, vacuously true on $\emptyset$) with existential quantification ($\exists$, false on $\emptyset$).
- **C (False):** Even a student with zero `Takes` rows takes every course in $\emptyset$.
- **D (False):** Relational division is well-defined when the divisor is empty (unlike numeric division by zero).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unlike arithmetic division, relational division by an empty set $\emptyset$ is well-defined and returns **all** candidates (vacuous truth).
- **Concept Card:** [Card 05](../../../Flashcards/dbms-warehousing/card-05/README.md), [Card 06](../../../Flashcards/dbms-warehousing/card-06/README.md)
- **Navigation:** [← Previous](../q10/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q12/README.md)
