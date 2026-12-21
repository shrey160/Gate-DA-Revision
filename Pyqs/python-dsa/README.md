# Python & DSA (`python-dsa`) — PYQ Revision Bank

> **GATE DA 2027 • Section 4 (Stages 3–4 of Master Roadmap)**
> All 48 GATE-style active-recall practice questions (MCQ, MSQ & NAT) with worked solutions, execution traces, complexity proofs, and cross-links to the [Python & DSA Flashcards](../../Flashcards/python-dsa/README.md).

| Bank Summary | Count |
| :--- | :---: |
| **Total Questions** | 48 (`q01`–`q48`) |
| **Syllabus Modules** | 7 (`M1`–`M7`) |
| **Companion Flashcards** | 22 cards (`card-01`–`card-22`) in [Flashcards/python-dsa/](../../Flashcards/python-dsa/README.md) |
| **Source PDF** | [GATE_DA_Python_DSA_Revision_Bank.pdf](../GATE_DA_Python_DSA_Revision_Bank.pdf) |

---

## Conventions & How to Revise

- **Runtime:** All Python 3 snippets are verified against **CPython 3.12**.
- **Indexing:** **0-based indexing** throughout arrays, strings, lists, and binary search bounds (unless a problem explicitly states otherwise).
- **Tree Height:** Tree height counts **edges** from root to deepest leaf (single node = $0$, empty tree = $-1$).
- **Logarithms:** Asymptotic logarithms in CS bounds default to base $2$.
- **Active Recall:** Solve each question on scratch paper first (watch for **MSQ** cards requiring the full set of correct options!), then expand the `<details>` block to verify your trace and reasoning.

---

## Module Map (M1–M7)

| Module | Topic Coverage (Python 3 & DSA) | Questions | Count | Matching Flashcard(s) |
| :---: | :--- | :---: | :---: | :--- |
| **M1** | Python Values, Expressions, Collections & Aliasing | `Q01`–`Q08` | 8 Qs | [Card 01](../../Flashcards/python-dsa/card-01/README.md), [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| **M2** | Functions, Loops, Recursion & Asymptotic Complexity | `Q09`–`Q14` | 6 Qs | [Card 03](../../Flashcards/python-dsa/card-03/README.md), [Card 05](../../Flashcards/python-dsa/card-05/README.md), [Card 06](../../Flashcards/python-dsa/card-06/README.md) |
| **M3** | Searching (Binary/Linear) & Elementary Sorting | `Q15`–`Q21` | 7 Qs | [Card 19](../../Flashcards/python-dsa/card-19/README.md), [Card 20](../../Flashcards/python-dsa/card-20/README.md) |
| **M4** | Merge Sort & Quicksort | `Q22`–`Q25` | 4 Qs | [Card 07](../../Flashcards/python-dsa/card-07/README.md), [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| **M5** | Stacks, Queues & Linked Lists | `Q26`–`Q31` | 6 Qs | [Card 08](../../Flashcards/python-dsa/card-08/README.md), [Card 09](../../Flashcards/python-dsa/card-09/README.md), [Card 10](../../Flashcards/python-dsa/card-10/README.md) |
| **M6** | Trees, Binary Search Trees (BSTs) & Hashing | `Q32`–`Q38` | 7 Qs | [Card 11](../../Flashcards/python-dsa/card-11/README.md)–[Card 15](../../Flashcards/python-dsa/card-15/README.md) |
| **M7** | Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) | `Q39`–`Q48` | 10 Qs | [Card 16](../../Flashcards/python-dsa/card-16/README.md)–[Card 18](../../Flashcards/python-dsa/card-18/README.md) |

---

## Complete Question Index (`Q01`–`Q48`)

| ID | Module | Topic | Type | Difficulty | Related Flashcard(s) |
| :---: | :---: | :--- | :---: | :---: | :--- |
| [Q01](./q01/README.md) | M1 | Floor Division & Modulo (`-7 // 3 + -7 % 3`) | NAT | FOUNDATION | [Card 01](../../Flashcards/python-dsa/card-01/README.md) |
| [Q02](./q02/README.md) | M1 | Short-Circuit Boolean Operators (`and` / `or`) | MCQ | FOUNDATION | [Card 01](../../Flashcards/python-dsa/card-01/README.md) |
| [Q03](./q03/README.md) | M1 | `range()` Step & Sum | NAT | FOUNDATION | [Card 01](../../Flashcards/python-dsa/card-01/README.md) |
| [Q04](./q04/README.md) | M1 | String Slicing with Step | MCQ | FOUNDATION | [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| [Q05](./q05/README.md) | M1 | Shallow Copy & Inner List Aliasing | NAT | STANDARD | [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| [Q06](./q06/README.md) | M1 | Nested List Repetition Aliasing (`[[0]*2]*3`) | MCQ | STANDARD | [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| [Q07](./q07/README.md) | M1 | In-Place `list.sort()` Return Value | MCQ | FOUNDATION | [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| [Q08](./q08/README.md) | M1 | Hashable Dictionary Keys | MSQ | STANDARD | [Card 02](../../Flashcards/python-dsa/card-02/README.md) |
| [Q09](./q09/README.md) | M2 | Mutable Default Argument Persistence | NAT | STANDARD | [Card 03](../../Flashcards/python-dsa/card-03/README.md) |
| [Q10](./q10/README.md) | M2 | Recursive Factorial | NAT | FOUNDATION | [Card 03](../../Flashcards/python-dsa/card-03/README.md) |
| [Q11](./q11/README.md) | M2 | Loop Control (`continue` & `break`) | NAT | STANDARD | [Card 03](../../Flashcards/python-dsa/card-03/README.md) |
| [Q12](./q12/README.md) | M2 | Logarithmic Recursion Depth | NAT | STANDARD | [Card 03](../../Flashcards/python-dsa/card-03/README.md) |
| [Q13](./q13/README.md) | M2 | Triangular Nested Loop Iteration Count | NAT | FOUNDATION | [Card 06](../../Flashcards/python-dsa/card-06/README.md) |
| [Q14](./q14/README.md) | M2 | Asymptotic Bounds of $n \log_2 n$ | MSQ | STANDARD | [Card 05](../../Flashcards/python-dsa/card-05/README.md) |
| [Q15](./q15/README.md) | M3 | Binary Search with Duplicate Keys | MCQ | STANDARD | [Card 19](../../Flashcards/python-dsa/card-19/README.md) |
| [Q16](./q16/README.md) | M3 | Binary Search Midpoint Examination Count | NAT | STANDARD | [Card 19](../../Flashcards/python-dsa/card-19/README.md) |
| [Q17](./q17/README.md) | M3 | Unsuccessful Linear Search Comparisons | NAT | FOUNDATION | [Card 19](../../Flashcards/python-dsa/card-19/README.md) |
| [Q18](./q18/README.md) | M3 | Selection Sort First Pass | MCQ | FOUNDATION | [Card 20](../../Flashcards/python-dsa/card-20/README.md) |
| [Q19](./q19/README.md) | M3 | Bubble Sort First Pass | MCQ | FOUNDATION | [Card 20](../../Flashcards/python-dsa/card-20/README.md) |
| [Q20](./q20/README.md) | M3 | Insertion Sort Element Shifts | NAT | FOUNDATION | [Card 20](../../Flashcards/python-dsa/card-20/README.md) |
| [Q21](./q21/README.md) | M3 | Stability of Sorting Algorithms | MSQ | STANDARD | [Card 20](../../Flashcards/python-dsa/card-20/README.md), [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| [Q22](./q22/README.md) | M4 | Maximum Comparisons in Merging Two Runs | NAT | STANDARD | [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| [Q23](./q23/README.md) | M4 | Recurrence $T(n) = 2T(n/2) + n$ | MCQ | STANDARD | [Card 07](../../Flashcards/python-dsa/card-07/README.md), [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| [Q24](./q24/README.md) | M4 | Lomuto Quicksort Worst-Case Comparisons | NAT | STANDARD | [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| [Q25](./q25/README.md) | M4 | Quicksort Properties (Time, Stability, Space) | MSQ | STANDARD | [Card 21](../../Flashcards/python-dsa/card-21/README.md) |
| [Q26](./q26/README.md) | M5 | Stack (LIFO) Push/Pop Sequence | MCQ | FOUNDATION | [Card 08](../../Flashcards/python-dsa/card-08/README.md) |
| [Q27](./q27/README.md) | M5 | Queue (FIFO) Enqueue/Dequeue Trace | NAT | FOUNDATION | [Card 09](../../Flashcards/python-dsa/card-09/README.md) |
| [Q28](./q28/README.md) | M5 | Postfix Expression Evaluation | NAT | STANDARD | [Card 08](../../Flashcards/python-dsa/card-08/README.md) |
| [Q29](./q29/README.md) | M5 | Singly Linked List Head Insert & Bypass | NAT | FOUNDATION | [Card 10](../../Flashcards/python-dsa/card-10/README.md) |
| [Q30](./q30/README.md) | M5 | Iterative Linked-List Reversal | MCQ | STANDARD | [Card 10](../../Flashcards/python-dsa/card-10/README.md) |
| [Q31](./q31/README.md) | M5 | Linked List Operation Complexities | MSQ | STANDARD | [Card 10](../../Flashcards/python-dsa/card-10/README.md) |
| [Q32](./q32/README.md) | M6 | BST Insertion & Preorder Traversal | MCQ | STANDARD | [Card 12](../../Flashcards/python-dsa/card-12/README.md), [Card 13](../../Flashcards/python-dsa/card-13/README.md) |
| [Q33](./q33/README.md) | M6 | Skewed BST Height (Edge Count) | NAT | FOUNDATION | [Card 11](../../Flashcards/python-dsa/card-11/README.md), [Card 13](../../Flashcards/python-dsa/card-13/README.md) |
| [Q34](./q34/README.md) | M6 | BST & Binary Tree Reconstruction Properties | MSQ | STANDARD | [Card 12](../../Flashcards/python-dsa/card-12/README.md), [Card 13](../../Flashcards/python-dsa/card-13/README.md) |
| [Q35](./q35/README.md) | M6 | Leaves in a Full (Proper) Binary Tree | NAT | STANDARD | [Card 11](../../Flashcards/python-dsa/card-11/README.md) |
| [Q36](./q36/README.md) | M6 | Linear Probing Slot Placement | NAT | STANDARD | [Card 15](../../Flashcards/python-dsa/card-15/README.md) |
| [Q37](./q37/README.md) | M6 | Separate-Chaining Load Factor | NAT | FOUNDATION | [Card 14](../../Flashcards/python-dsa/card-14/README.md) |
| [Q38](./q38/README.md) | M6 | Tombstones in Open Addressing | MCQ | STANDARD | [Card 15](../../Flashcards/python-dsa/card-15/README.md) |
| [Q39](./q39/README.md) | M7 | Max Edges in a Simple Undirected Graph | NAT | FOUNDATION | [Card 16](../../Flashcards/python-dsa/card-16/README.md) |
| [Q40](./q40/README.md) | M7 | Handshaking Lemma | NAT | FOUNDATION | [Card 16](../../Flashcards/python-dsa/card-16/README.md) |
| [Q41](./q41/README.md) | M7 | Graph Representation Space & BFS Time | MSQ | STANDARD | [Card 16](../../Flashcards/python-dsa/card-16/README.md) |
| [Q42](./q42/README.md) | M7 | BFS Dequeue Order | MCQ | STANDARD | [Card 17](../../Flashcards/python-dsa/card-17/README.md) |
| [Q43](./q43/README.md) | M7 | Recursive DFS Discovery Order | MCQ | STANDARD | [Card 17](../../Flashcards/python-dsa/card-17/README.md) |
| [Q44](./q44/README.md) | M7 | Unweighted Shortest-Path Distance (BFS) | NAT | FOUNDATION | [Card 17](../../Flashcards/python-dsa/card-17/README.md) |
| [Q45](./q45/README.md) | M7 | Dijkstra Shortest-Path Distance | NAT | STANDARD | [Card 18](../../Flashcards/python-dsa/card-18/README.md) |
| [Q46](./q46/README.md) | M7 | Dijkstra Failure on Negative Edge | MCQ | CHALLENGE | [Card 18](../../Flashcards/python-dsa/card-18/README.md) |
| [Q47](./q47/README.md) | M7 | Bellman–Ford, Negative Cycles & Dijkstra | MSQ | CHALLENGE | [Card 18](../../Flashcards/python-dsa/card-18/README.md) |
| [Q48](./q48/README.md) | M7 | Unreachable Vertex Distance | MCQ | FOUNDATION | [Card 18](../../Flashcards/python-dsa/card-18/README.md) |

---

## Quick Navigation

- [Python & DSA Flashcards Deck (`card-01`–`card-22`)](../../Flashcards/python-dsa/README.md)
- [Flashcards Worked Checkpoints (`Q1`–`Q16`)](../../Flashcards/python-dsa/checkpoints/README.md)
- [Original Revision Bank PDF](../GATE_DA_Python_DSA_Revision_Bank.pdf)
- [All Revision Banks](../README.md) • [Master Roadmap & INDEX](../../INDEX.md)
