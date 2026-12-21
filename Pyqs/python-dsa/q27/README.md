# Q27: Stacks and Queues (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q27` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 09 — Queues (FIFO), Circular Array, Deques & Simulations](../../../Flashcards/python-dsa/card-09/README.md) |

## Question

Start with an empty FIFO queue. Enqueue `1`, enqueue `2`, dequeue once, enqueue `3`, then dequeue again. What value does the SECOND dequeue return?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

A queue is **FIFO** (First-In, First-Out). Trace front at the left, rear at the right:

| Operation | Queue (front $\to$ rear) | Returned |
| :--- | :--- | :-: |
| `enqueue(1)` | `[1]` | — |
| `enqueue(2)` | `[1, 2]` | — |
| 1st `dequeue()` | `[2]` | `1` |
| `enqueue(3)` | `[2, 3]` | — |
| 2nd `dequeue()` | `[3]` | **`2`** |

The second dequeue returns `2`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A FIFO queue removes elements in exact insertion order—unlike a stack, interleaved enqueues never cut in front of waiting items.
- **Concept Card:** [Card 09](../../../Flashcards/python-dsa/card-09/README.md)
- **Navigation:** [← Previous](../q26/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q28/README.md)
