# Card 09: Queues (FIFO), Circular Array, Deques & Simulations

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M3 — Stacks, Queues, Circular Queues, Deques & Linked Lists |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Connects to [Card 17](../card-17/README.md) (BFS FIFO queue) & AI UCS/BFS frontiers ([AI Cards 02–09](../../ai/README.md)) |

## Front Prompt
State circular queue formulas, deque operations, and stack/queue simulation complexities.

## Core Card Content
- **Circular Array (size $n$, 1 slot empty):**
  - Enqueue pointer advance: `rear = (rear + 1) % n`
  - Dequeue pointer advance: `front = (front + 1) % n`
  - Empty: `front == rear`
  - Full: `(rear + 1) % n == front`
  - Capacity: $n - 1$
  - Size: `(rear - front + n) % n`
- **Python Queue/Deque:** Always use `collections.deque` ($O(1)$ `append` / `popleft`); `list.pop(0)` is $O(n)$.
- **Queue from 2 stacks:** Push to `S1`; on dequeue, if `S2` empty pour all of `S1` into `S2`, then pop `S2` $\to$ **amortized $O(1)$**.
- **Stack from 2 queues:** Enqueue `x` to empty `Q2`, move all of `Q1` behind it, swap $\to$ Push $O(n)$, Pop $O(1)$.

> **Exam Trap:** Check the question's circular-queue convention ("one slot empty" has capacity $n - 1$; "`front = -1`" has capacity $n$).

## Deeper Explanation
- **Why sacrifice one slot?** With only `front` and `rear` (and no separate `count` variable), both an completely empty queue and a completely full queue would satisfy `front == rear`. Leaving one slot unused guarantees `rear` stops one step before `front` when full: `(rear + 1) % n == front`.
- **Amortized proof for Queue from 2 stacks:** Each element is pushed onto `S1` once, popped from `S1` and pushed onto `S2` at most once, and popped from `S2` once — at most **4 stack operations per element** across any sequence of $m$ operations, so total time is $O(m)$ (amortized $O(1)$ per op), even though a single dequeue can take $O(n)$ worst-case!
- **Deque dual-cost warning:** A Python `list` is a contiguous dynamic array, so `list.pop(0)` shifts all remaining $n - 1$ elements left in $\Theta(n)$. `collections.deque` is a doubly-linked list of fixed-size blocks, giving $O(1)$ at **both** ends (but $O(n)$ middle indexing).

## Simple Worked Example
Trace a circular array of size $n = 5$ (1-slot-empty convention), `front = rear = 0`:
1. **Enqueue `A, B, C, D`:** placed at indices `0, 1, 2, 3`; `rear` advances to `4`. Now `(4 + 1) % 5 == 0 == front` (full, size `4`).
2. **Dequeue twice:** removes `A` (idx `0`) and `B` (idx `1`); `front` becomes `2`. Size $= (4 - 2 + 5) \bmod 5 = 2$.
3. **Enqueue `E`:** placed at idx `4`; `rear = (4 + 1) % 5 = 0`.
4. **Enqueue `F`:** placed at idx `0`; `rear = (0 + 1) % 5 = 1`.
5. **Final state:** `front = 2`, `rear = 1`, size $= (1 - 2 + 5) \bmod 5 = 4$ (full again!).

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q27](../../../Pyqs/python-dsa/q27/README.md), [Q42](../../../Pyqs/python-dsa/q42/README.md), [Q44](../../../Pyqs/python-dsa/q44/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-10/README.md)
