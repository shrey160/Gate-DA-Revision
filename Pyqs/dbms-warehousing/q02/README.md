# Q02: ER Modelling — M:N Max Relationship Instances (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q02` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md) |

## Question
An M:N relationship connects 7 students and 5 courses. Each student–course pair can appear at most once. What is the maximum number of relationship instances?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`35`**

In a binary many-to-many (`M:N`) relationship set between entity set $S$ with $|S| = 7$ and entity set $C$ with $|C| = 5$, each relationship instance corresponds to a distinct pair $(s, c) \in S \times C$.

Because each student–course pair can appear at most once, the relationship set is a subset of the Cartesian product $S \times C$:

$$\max |R| = |S| \times |C| = 7 \times 5 = 35$$

Total participation is not required to achieve this upper bound—every student simply being enrolled in all 5 courses reaches 35 instances.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For an M:N binary relationship with unique entity pairs, the maximum number of instances is simply $|E_1| \times |E_2|$ (the full Cartesian product size).
- **Concept Card:** [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md)
- **Navigation:** [← Previous](../q01/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q03/README.md)
