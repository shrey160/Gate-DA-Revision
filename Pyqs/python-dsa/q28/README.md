# Q28: Stacks and Queues (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q28` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Stacks (LIFO), Catalan Numbers & Expressions](../../../Flashcards/python-dsa/card-08/README.md) |

## Question

Evaluate the postfix expression: `5 2 3 * +`. Operators are binary integer multiplication and addition.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `11`

Scan left to right with an operand stack (bottom $\to$ top):

| Token | Action | Stack |
| :-: | :--- | :--- |
| `5` | Push operand `5` | `[5]` |
| `2` | Push operand `2` | `[5, 2]` |
| `3` | Push operand `3` | `[5, 2, 3]` |
| `*` | Pop right `3`, pop left `2`, push $2 \times 3 = 6$ | `[5, 6]` |
| `+` | Pop right `6`, pop left `5`, push $5 + 6 = 11$ | `[11]` |

Equivalent infix expression: $5 + (2 \times 3) = 11$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** When evaluating postfix with a stack, the **first** popped value is always the **right** operand and the second popped value is the **left** operand (crucial for `-` and `/`).
- **Concept Card:** [Card 08](../../../Flashcards/python-dsa/card-08/README.md)
- **Navigation:** [← Previous](../q27/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q29/README.md)
