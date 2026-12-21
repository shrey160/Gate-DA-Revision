# Q26: Stacks and Queues (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q26` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 08 — Stacks (LIFO), Catalan Numbers & Expressions](../../../Flashcards/python-dsa/card-08/README.md) |

## Question

Start with an empty stack. Perform `push(1)`, `push(2)`, `pop()`, `push(3)`, `pop()`, `pop()`. Which sequence is returned by the pops?

- **A.** `1, 2, 3`
- **B.** `2, 3, 1`
- **C.** `2, 1, 3`
- **D.** `3, 2, 1`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (`2, 3, 1`)

A stack is **LIFO** (Last-In, First-Out). Trace top at the right:

| Operation | Stack (bottom $\to$ top) | Popped |
| :--- | :--- | :-: |
| `push(1)` | `[1]` | — |
| `push(2)` | `[1, 2]` | — |
| `pop()` | `[1]` | `2` |
| `push(3)` | `[1, 3]` | — |
| `pop()` | `[1]` | `3` |
| `pop()` | `[]` | `1` |

Pop sequence: **`2, 3, 1`**.

**Why other options are false:**
- **A (`1, 2, 3`):** Corresponds to FIFO queue order, not LIFO stack order.
- **C (`2, 1, 3`):** Impossible because `pop()` removes `3` before `1` is exposed.
- **D (`3, 2, 1`):** Would only occur if all three pushes happened before any pop.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A stack always pops the most recently pushed item (LIFO)—always write out the stack state after each push/pop.
- **Concept Card:** [Card 08](../../../Flashcards/python-dsa/card-08/README.md)
- **Navigation:** [← Previous](../q25/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q27/README.md)
