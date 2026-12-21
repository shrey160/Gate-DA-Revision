# P02: Arrangements with Repetition (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P02` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 01 — Counting Principles & Combinatorics](../../../Flashcards/maths/card-01/README.md) |

## Question
How many distinct arrangements of the letters in `LEVEL` are there?

- **A.** $20$
- **B.** $30$
- **C.** $60$
- **D.** $120$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B ($30$)**

The word `LEVEL` has $5$ letters with multiplicities:
- `L`: $2$
- `E`: $2$
- `V`: $1$

By the multiset permutation formula:
$$\frac{5!}{2!\,2!\,1!} = \frac{120}{4} = 30$$

- **Why A is false:** $20 = 120 / 6$, which would correspond to a letter repeated $3$ times ($3! = 6$), not two pairs.
- **Why C is false:** $60 = 120 / 2!$, which only divides out one repeated pair instead of both `L` and `E`.
- **Why D is false:** $120 = 5!$ treats all $5$ letters as distinct.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always divide $n!$ by the factorial of the count of *every* repeated letter.
- **Concept Card:** [Card 01](../../../Flashcards/maths/card-01/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p01/README.md) • [All Maths PYQs](../README.md) • [Next →](../p03/README.md)
