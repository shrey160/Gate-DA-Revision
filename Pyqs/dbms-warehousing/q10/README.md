# Q10: Relational Algebra — Natural Join Cardinality (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q10` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md) |

## Question
$R(K, X) = \{(1, a), (1, b), (2, c)\}$ and $S(K, Y) = \{(1, p), (1, q), (3, r)\}$ are sets. What is the cardinality of their natural join $R \bowtie S$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`4`**

The common attribute between $R$ and $S$ is $K$. Match tuples by value of $K$:
- $K = 1$: 2 tuples in $R$ (`(1, a)`, `(1, b)`) and 2 tuples in $S$ (`(1, p)`, `(1, q)`) $\implies 2 \times 2 = 4$ matches:
  - `(1, a, p)`
  - `(1, a, q)`
  - `(1, b, p)`
  - `(1, b, q)`
- $K = 2$: present only in $R$ $\implies 0$ matches.
- $K = 3$: present only in $S$ $\implies 0$ matches.

All 4 joined tuples are distinct, so $|R \bowtie S| = 4$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For each common key value $k$, natural join contributes $(\text{count in } R) \times (\text{count in } S)$ tuples; unmatched keys contribute $0$.
- **Concept Card:** [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md)
- **Navigation:** [← Previous](../q09/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q11/README.md)
