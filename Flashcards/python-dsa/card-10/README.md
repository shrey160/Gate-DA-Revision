# Card 10: Linked Lists & Two-Pointer Techniques

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M3 — Stacks, Queues, Circular Queues, Deques & Linked Lists |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Connects to [Card 04](../card-04/README.md) (`class Node` OOP), [Card 14](../card-14/README.md) (Chaining lists) & [Card 19](../card-19/README.md) (No $O(\log n)$ binary search) |

## Front Prompt
Compare Singly, Doubly, and Array complexities, pointer update order, and Floyd's cycle detection.

## Core Card Content

| Operation | Singly LL | Doubly LL | Array |
| :--- | :---: | :---: | :---: |
| Access $k$-th element | $O(k)$ | $O(k)$ | $O(1)$ |
| Insert / delete at head | $O(1)$ | $O(1)$ | $O(n)$ |
| Insert at tail (with tail ptr) / Delete tail | $O(1) / O(n)$ | $O(1) / O(1)$ | $O(1) / O(1)$ |
| Delete given pointer to node | $O(n)^*$ | $O(1)$ | $O(n)$ |

- **Floyd's cycle detection:** Slow ($+1$) and Fast ($+2$) meet inside cycle iff one exists. Reset one pointer to head and advance both by $+1$ $\to$ they meet at the **cycle start**.
- **Iterative reversal:** `head.next, prev, head = prev, head, head.next` $\to O(n)$ time, $O(1)$ space.

> **Exam Trap:** Singly insert `q` after `p` must do `q.next = p.next; p.next = q` (reversing loses the list). \*Copy-next trick fails on the last node.

## Deeper Explanation
- **Why deleting tail of a Singly LL is $O(n)$:** Even with a `tail` pointer, unlinking the tail requires setting the **second-to-last** node's `.next` to `None`. Finding that predecessor takes an $O(n)$ walk from `head`. A Doubly LL stores `.prev`, making tail deletion $O(1)$.
- **Why Floyd's cycle-start reset works:** Let $\mu$ be the distance from head to cycle start, $\lambda$ the cycle length, and $k$ the distance past cycle start where slow and fast meet. Since fast travels twice as far: $2(\mu + k) = \mu + k + c\lambda \implies \mu + k = c\lambda \implies \mu \equiv -k \pmod{\lambda}$. Advancing one pointer from head by $\mu$ and the other from the meeting point by $\mu$ brings both to the cycle start simultaneously!
- **Copy-next trick (and its edge case):** Given only pointer `p` to a non-tail node in a singly LL, copy `p.val = p.next.val` and bypass `p.next = p.next.next` in $O(1)$. This fails if `p` is the last node (no `p.next` to copy from).

## Simple Worked Example
Trace iterative reversal on `1 → 2 → 3 → None`:
```python
previous = None
while head is not None:
    following = head.next
    head.next = previous
    previous, head = head, following
```
| Step | `head` (before) | `following` | Reversed chain (`previous` after) | `head` (after) |
| :---: | :---: | :---: | :--- | :---: |
| Init | `1` | — | `None` | `1` |
| 1 | `1` | `2` | `1 → None` | `2` |
| 2 | `2` | `3` | `2 → 1 → None` | `3` |
| 3 | `3` | `None` | `3 → 2 → 1 → None` | `None` |

Loop exits when `head is None`; `previous` points to the new head (`3`).

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q29](../../../Pyqs/python-dsa/q29/README.md), [Q30](../../../Pyqs/python-dsa/q30/README.md), [Q31](../../../Pyqs/python-dsa/q31/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-11/README.md)
