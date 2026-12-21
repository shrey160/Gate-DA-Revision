# Q31: Linked Lists (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M5 — Stacks, Queues & Linked Lists |
| **Question ID** | `Q31` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 10 — Linked Lists & Two-Pointer Techniques](../../../Flashcards/python-dsa/card-10/README.md) |

## Question

Under the usual pointer model (with head/tail references maintained and nodes already allocated), which statements are correct?

- **A.** Accessing the $i$-th node of a singly linked list from its head takes $O(i + 1)$ time.
- **B.** Inserting a new node after a known singly linked node takes $O(1)$ pointer-update time.
- **C.** Knowing only the tail of a singly linked list always permits deleting that tail in $O(1)$ time.
- **D.** Deleting a known node from a doubly linked list takes $O(1)$ pointer-update time.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A:** Singly linked lists do not support $O(1)$ random access; reaching the $i$-th node requires walking $i$ links from the head, taking $O(i + 1)$ time. ✅
- **B:** Given pointer `p`, inserting `new_node` after `p` only updates two pointers (`new_node.next = p.next; p.next = new_node`) in $O(1)$ time. ✅
- **C:** Deleting the tail of a **singly** linked list requires updating the **predecessor's** `next` pointer to `None`. Because there are no backward pointers, finding the predecessor takes $O(n)$ traversal from `head`, even when `tail` is known. ❌
- **D:** In a **doubly** linked list, each node holds both `prev` and `next` pointers, so bypassing a known node takes $O(1)$ time. ✅

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Maintaining a `tail` pointer makes **tail insertion** $O(1)$ in a singly linked list, but **tail deletion** remains $\Theta(n)$ without a `prev` pointer.
- **Concept Card:** [Card 10](../../../Flashcards/python-dsa/card-10/README.md)
- **Navigation:** [← Previous](../q30/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q32/README.md)
