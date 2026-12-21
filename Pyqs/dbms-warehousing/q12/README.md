# Q12: Relational Algebra — Set-Semantics Properties (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q12` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md) |

## Question
Select all correct statements about classical relational algebra with set semantics.

- **A.** Selection cannot increase tuple count
- **B.** Projection cannot increase tuple count
- **C.** Union is legal whenever the inputs have the same tuple count
- **D.** Natural join compares all common attribute names

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

Evaluating each statement:
- **A (True):** Selection $\sigma_P(R)$ keeps a subset of rows from $R$, so $0 \le |\sigma_P(R)| \le |R|$.
- **B (True):** Projection $\pi_X(R)$ drops columns and eliminates duplicates under set semantics, so $|\pi_X(R)| \le |R|$ (assuming $R$ is non-empty, $1 \le |\pi_X(R)| \le |R|$).
- **C (False):** Union $R \cup S$ requires **union-compatible schemas** (same arity / number of attributes and compatible domains), *not* equal tuple counts.
- **D (True):** Natural join $R \bowtie S$ automatically equates **all** attributes sharing the same name in $R$ and $S$, keeping one copy of each common attribute.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Union requires union-compatible schemas (same arity + compatible domains), never equal cardinalities.
- **Concept Card:** [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md)
- **Navigation:** [← Previous](../q11/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q13/README.md)
