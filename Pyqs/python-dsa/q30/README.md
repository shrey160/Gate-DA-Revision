# Q30: Linked Lists (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q30` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 10 — Linked Lists & Two-Pointer Techniques](../../../Flashcards/python-dsa/card-10/README.md) |

## Question

What value is printed by this linked-list reversal?

```python
class Node:
    def __init__(self, value, next_node=None):
        self.value = value
        self.next = next_node

head = Node(1, Node(2, Node(3)))
previous = None
while head is not None:
    following = head.next
    head.next = previous
    previous, head = head, following
print(previous.value)
```

- **A.** `1`
- **B.** `2`
- **C.** `3`
- **D.** The program loses the suffix and raises an exception.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** (`3`)

Saving `following = head.next` **before** overwriting `head.next = previous` preserves the remainder of the list. Trace each iteration:

| Iteration | `head` before | `following` | Reversed chain (`previous`) | `head` after |
| :---: | :-: | :-: | :--- | :-: |
| 1 | `1` | `2` | `1 → None` | `2` |
| 2 | `2` | `3` | `2 → 1 → None` | `3` |
| 3 | `3` | `None` | `3 → 2 → 1 → None` | `None` |

When the loop exits (`head is None`), `previous` points to the new head node with value **`3`**.

**Why other options are false:**
- **A (`1`):** `1` was the original head and becomes the new **tail**.
- **B (`2`):** `2` remains the middle node.
- **D:** The suffix is properly saved in `following` before mutating `head.next`, so no nodes are lost and no exception occurs.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Iterative linked-list reversal requires three pointers (`previous`, `head`, `following`)—always save `head.next` before redirecting it to `previous`.
- **Concept Card:** [Card 10](../../../Flashcards/python-dsa/card-10/README.md)
- **Navigation:** [← Previous](../q29/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q31/README.md)
