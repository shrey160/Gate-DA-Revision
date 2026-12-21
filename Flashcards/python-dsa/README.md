# Python, Data Structures & Algorithms (`python-dsa`) — Flashcards

> **GATE DA 2027 • Section 4 (Stages 3–4 of Master Roadmap)**
> Active-recall deck covering core CPython semantics, asymptotics & recurrences, linear/tree/hash/graph structures, sorting math, exam traps, and 16 revision checkpoints.

| Deck Summary | Count |
| :--- | :---: |
| **Concept & Formula Cards** | 22 (`card-01`–`card-22`) |
| **Worked Checkpoints** | 16 (`Q1`–`Q16`) |
| **Syllabus Modules** | 7 (`M1`–`M7`) |
| **Companion Revision Bank** | 48 Qs (`q01`–`q48`) in [Pyqs/python-dsa/](../../Pyqs/python-dsa/README.md) |
| **Source PDF** | [GATE_DA_Python_DSA_Flashcards.pdf](../GATE_DA_Python_DSA_Flashcards.pdf) |

---

## Roadmap Placement (Stages 3–4)

- **Stage 3 — Part A (Python Programming):** Module M1 (`card-01`–`card-04`) — execution model, containers & aliasing, scope/closures/recursion, comprehensions/generators/OOP/MRO.
- **Stage 4 — Part B (Data Structures & Algorithms):** Modules M2–M7 (`card-05`–`card-22`) — complexity & recurrences, linear structures, trees & heaps, hashing, graphs & shortest paths, searching & sorting.

**Scope Note:** Covers all official GATE 2027 DA Section 4 topics (Programming in Python; stacks, queues, linked lists, trees, hash tables; linear/binary search; selection, bubble, insertion, merge, and quicksort; graph theory, traversals, and shortest paths) plus essential complexity analysis and PYQ patterns from GATE DA 2024–2026.

**How to use this deck:** Read the **Front Prompt** on each card and recall the rule, complexity, or formula aloud before checking **Core Card Content**. On every checkpoint in [checkpoints/README.md](./checkpoints/README.md), trace or compute on paper first, then expand the `<details>` answer strip.

---

## Master First & Feeds Into

### Master First
- **Python (Part A):** Trace code by drawing **object references and frames** rather than guessing — GATE tests exact CPython semantics (floor division toward $-\infty$, mutable defaults, shallow copying, late binding).
- **DSA (Part B):** Memorize worst/average complexities and **hand-trace** priority-queue pops, stack/queue transitions, DFS timestamps, and BFS/Dijkstra visit orders cleanly.
- **Conventions:** 0-based array indexing (except where a problem explicitly states 1-based), tree height counts **edges** (single node = $0$, empty = $-1$), and logarithms in asymptotic CS bounds default to base $2$.

### Feeds Into Downstream Subjects
- **AI ([Flashcards/ai/](../ai/README.md)):** Heaps (`card-13`), BFS/DFS (`card-17`), and Dijkstra (`card-18`) directly power UCS, A* reopening, IDS, and Minimax/Alpha–Beta search trees (AI Cards 02–09).
- **DBMS & Warehousing ([Flashcards/dbms-warehousing/](../dbms-warehousing/README.md)):** Tree height/fanout math (`card-11`–`card-13`) and hashing (`card-14`–`card-15`) bridge into B+ Tree indexing and hash join I/O costs (DBMS Cards 13–15).
- **Machine Learning ([Flashcards/ml/](../ml/README.md)):** Binary tree structure (`card-11`–`card-12`) underpins Decision Trees (ML Cards 13–15), and asymptotic analysis (`card-05`–`card-07`) supports runtime comparisons for kNN, k-Means, and sorting/training loops.

---

## Module Map (M1–M7)

| Module | Syllabus Area (GATE DA Section 4) | Flashcards | Checkpoints |
| :---: | :--- | :--- | :--- |
| **M1** | Python Core, Containers, Scope, Closures, Recursion & OOP | [Cards 01–04](#complete-card-index) | [Q1–Q3](./checkpoints/README.md#checkpoint-q1) |
| **M2** | Algorithm Analysis, Sums, Loop Patterns & Recurrences | [Cards 05–07](#complete-card-index) | [Q4–Q5](./checkpoints/README.md#checkpoint-q4) |
| **M3** | Stacks, Queues, Circular Queues, Deques & Linked Lists | [Cards 08–10](#complete-card-index) | [Q6–Q7](./checkpoints/README.md#checkpoint-q6) |
| **M4** | Binary Trees, Traversals, BSTs, Catalan Counts & Heaps | [Cards 11–13](#complete-card-index) | [Q8–Q9](./checkpoints/README.md#checkpoint-q8) |
| **M5** | Hash Functions, Load Factor, Chaining & Open Addressing | [Cards 14–15](#complete-card-index) | [Q10](./checkpoints/README.md#checkpoint-q10) |
| **M6** | Graph Theory, BFS, DFS, Topo Sort & Shortest Paths | [Cards 16–18](#complete-card-index) | [Q11–Q12](./checkpoints/README.md#checkpoint-q11) |
| **M7** | Searching, Quadratic & D&C Sorting, Lower Bounds | [Cards 19–22](#complete-card-index) | [Q13–Q16](./checkpoints/README.md#checkpoint-q13) |

---

## Complete Card Index

| Card | Title | Module | Checkpoint(s) | Key Exam Trap |
| :---: | :--- | :---: | :--- | :--- |
| [01](./card-01/README.md) | Execution Model, Identity & Operators | M1 | [Q1](./checkpoints/README.md#checkpoint-q1) | `1 == 1.0 == True`; banker's rounding (`round(2.5) = 2`) |
| [02](./card-02/README.md) | Slicing & Built-in Containers (List, Tuple, Dict, Set) | M1 | [Q1](./checkpoints/README.md#checkpoint-q1) | `[[0]*2]*2` aliases rows; `t[1] += [3]` raises `TypeError` yet mutates |
| [03](./card-03/README.md) | Functions, Mutable Defaults, LEGB, Closures & Recursion | M1 | [Q2](./checkpoints/README.md#checkpoint-q2), [Q3](./checkpoints/README.md#checkpoint-q3) | Shared default list evaluated once; `print(g(1), g(2), g(3))` |
| [04](./card-04/README.md) | Comprehensions, Generators & OOP / MRO | M1 | [Q2](./checkpoints/README.md#checkpoint-q2) | Defining `__eq__` without `__hash__` makes class unhashable |
| [05](./card-05/README.md) | Asymptotic Notation & Growth Hierarchy | M2 | [Q5](./checkpoints/README.md#checkpoint-q5) | $f = O(g) \not\Rightarrow 2^f = O(2^g)$; input cases $\ne$ bounds |
| [06](./card-06/README.md) | Essential Sums & Loop Analysis Patterns | M2 | [Q5](./checkpoints/README.md#checkpoint-q5) | Halving outer loop with inner `1..i` is $\Theta(n)$, not $\Theta(n \log n)$ |
| [07](./card-07/README.md) | Master Theorem & Standard Recurrences | M2 | [Q4](./checkpoints/README.md#checkpoint-q4) | `2T(n/2) + n/log n` needs extended $p = -1$ rule $\to \Theta(n \log\log n)$ |
| [08](./card-08/README.md) | Stacks (LIFO), Catalan Numbers & Expressions | M3 | [Q6](./checkpoints/README.md#checkpoint-q6) | In postfix, first popped value is the **right** operand $y$ |
| [09](./card-09/README.md) | Queues (FIFO), Circular Array, Deques & Simulations | M3 | [Q7](./checkpoints/README.md#checkpoint-q7) | One-slot-empty capacity is $n-1$; `front = -1` capacity is $n$ |
| [10](./card-10/README.md) | Linked Lists & Two-Pointer Techniques | M3 | [Q7](./checkpoints/README.md#checkpoint-q7) | Reversing `q.next = p.next; p.next = q` loses the list tail |
| [11](./card-11/README.md) | Binary Tree Properties & Exact Formulas | M4 | [Q8](./checkpoints/README.md#checkpoint-q8) | Height by edges (single node = $0$, empty = $-1$) vs nodes ($1$) |
| [12](./card-12/README.md) | Traversals, Unique Reconstruction & Counting Trees | M4 | [Q8](./checkpoints/README.md#checkpoint-q8), [Q9](./checkpoints/README.md#checkpoint-q9) | Pre + Post with $k$ single-child nodes gives $2^k$ valid trees |
| [13](./card-13/README.md) | Binary Search Trees (BST) & Binary Heaps | M4 | [Q9](./checkpoints/README.md#checkpoint-q9) | Immediate-child check fails BST validation; min in max-heap is $\Theta(n)$ |
| [14](./card-14/README.md) | Hash Functions, Load Factor & Separate Chaining | M5 | [Q10](./checkpoints/README.md#checkpoint-q10) | Birthday paradox triggers collisions around $\sqrt{m}$ keys |
| [15](./card-15/README.md) | Open Addressing & Expected Probe Formulas | M5 | [Q10](./checkpoints/README.md#checkpoint-q10) | Insert cost = unsuccessful search cost $= \frac{1}{1-\alpha}$ |
| [16](./card-16/README.md) | Graph Counting Identities & Representations | M6 | [Q11](./checkpoints/README.md#checkpoint-q11) | Any 2 of `{connected, acyclic, e = n-1}` imply the 3rd |
| [17](./card-17/README.md) | BFS, DFS Edge Classification & Topological Sort | M6 | [Q11](./checkpoints/README.md#checkpoint-q11) | Undirected DFS has only Tree & Back edges; cycle $\iff$ Back edge |
| [18](./card-18/README.md) | Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall | M6 | [Q12](./checkpoints/README.md#checkpoint-q12) | Adding $+c$ to all edges breaks negative-weight fix; SPT $\ne$ MST |
| [19](./card-19/README.md) | Linear & Binary Search | M7 | [Q13](./checkpoints/README.md#checkpoint-q13) | Binary search is **not** $O(\log n)$ on linked list or unsorted array |
| [20](./card-20/README.md) | Quadratic Sorts & Inversions | M7 | [Q14](./checkpoints/README.md#checkpoint-q14) | Changing `a[j] > key` to `>=` in Insertion Sort breaks stability |
| [21](./card-21/README.md) | Divide & Conquer Sorts: Merge Sort & Quicksort | M7 | [Q15](./checkpoints/README.md#checkpoint-q15) | Use `L[i] <= R[j]` in Merge Sort for stability; Quick stack $O(n)$ worst |
| [22](./card-22/README.md) | Lower Bounds, Non-Comparison Sorts & Master Table | M7 | [Q13](./checkpoints/README.md#checkpoint-q13), [Q16](./checkpoints/README.md#checkpoint-q16) | Comparison lower bound $\lceil \log_2(n!) \rceil = \Omega(n \log n)$ |

---

## Quick Navigation
- [All 16 Worked Checkpoints (Q1–Q16)](./checkpoints/README.md)
- [Revision Bank: 48 Practice Q&As (`q01`–`q48`)](../../Pyqs/python-dsa/README.md)
- [Original Flashcards PDF](../GATE_DA_Python_DSA_Flashcards.pdf)
- [All Flashcard Decks](../README.md) • [Master Roadmap & INDEX](../../INDEX.md)
