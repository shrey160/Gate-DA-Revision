# Q29: Linked Lists (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q29` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 10 — Linked Lists & Two-Pointer Techniques](../../../Flashcards/python-dsa/card-10/README.md) |

## Question

A singly linked list is `10 → 20 → 30 → None`. Insert `5` at the head, then delete the node with value `10` by bypassing it. What value is stored immediately AFTER the final head?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `20`

Trace the pointer chain step by step:
1. Initial list: `10 → 20 → 30 → None`
2. Insert `5` at head: `5 → 10 → 20 → 30 → None` (head is now `5`)
3. Delete `10` by setting `head.next = head.next.next` (bypassing `10`): `5 → 20 → 30 → None`

The final head is `5`, and the node immediately after it (`head.next`) stores **`20`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Deleting a node from a singly linked list bypasses it by updating its **predecessor's** `next` pointer to skip over the target node.
- **Concept Card:** [Card 10](../../../Flashcards/python-dsa/card-10/README.md)
- **Navigation:** [← Previous](../q28/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q30/README.md)
