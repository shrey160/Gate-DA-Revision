# P03: Counting & Inclusion-Exclusion (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P03` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 01 — Counting Principles & Combinatorics](../../../Flashcards/maths/card-01/README.md) |

## Question
A fair six-sided die is rolled twice. Which statements are true?

- **A.** There are $36$ ordered outcomes.
- **B.** There are $6$ outcomes whose sum is $7$.
- **C.** There are $6$ outcomes with at least one result equal to $6$.
- **D.** There are $10$ outcomes with sum at most $5$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A (True):** Each roll has $6$ possibilities, giving $6 \times 6 = 36$ ordered pairs $(d_1, d_2)$.
- **B (True):** The pairs summing to $7$ are $(1,6), (2,5), (3,4), (4,3), (5,2), (6,1)$ — exactly $6$ outcomes.
- **C (False):** By inclusion–exclusion, $|\text{first is } 6 \cup \text{second is } 6| = 6 + 6 - 1 = 11$, not $6$ (since $(6, 6)$ appears in both sets and must not be double-counted).
- **D (True):** Sums at most $5$ are $2, 3, 4, 5$, with counts $1, 2, 3, 4$ respectively: $1 + 2 + 3 + 4 = 10$ outcomes.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use inclusion–exclusion for "at least one" events so the overlap $(6,6)$ is subtracted once.
- **Concept Card:** [Card 01](../../../Flashcards/maths/card-01/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p02/README.md) • [All Maths PYQs](../README.md) • [Next →](../p04/README.md)
