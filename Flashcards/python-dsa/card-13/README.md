# Card 13: Binary Search Trees (BST) & Binary Heaps

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M4 — Binary Trees, Traversals, BSTs, Catalan Counts & Heaps |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Powers priority queues in [Card 18](../card-18/README.md) (Dijkstra) & [AI UCS / A*](../../ai/card-02/README.md) |

## Front Prompt
How do BST operations (especially 2-child delete) and Binary Heap operations & complexities work?

## Core Card Content
- **BST property:** Every key in left subtree $<$ node $<$ every key in right subtree. Search/insert/delete: $O(h)$ — $O(\log n)$ average (balanced), $O(n)$ worst (sorted input).
- **BST Delete:**
  - **Leaf** $\to$ remove.
  - **1 child** $\to$ splice child up.
  - **2 children** $\to$ replace with **inorder successor** (min of right subtree) or **inorder predecessor** (max of left subtree), then delete that node (which has at most 1 child!).
- **Binary Heap (complete tree in array):**
  - **Max-heap:** parent $\ge$ children.
  - Insert (sift up) & Extract-max (swap with last, sift down): **$O(\log n)$**.
  - Bottom-up `Build-Heap`: **$O(n)$**.
  - Heapsort: **$O(n \log n)$**, in-place, unstable.
- **Heap node bounds:** Height $h$ (edges) has between **$2^h$** and **$2^{h+1} - 1$** nodes.

> **Exam Trap:** Checking each node only against its immediate children does **not** verify a BST. Finding the **minimum in a max-heap** takes $\Theta(n)$ (it lies among the $\lceil n/2 \rceil$ leaves).

## Deeper Explanation
- **BST validation trap:** Consider root `10`, left child `5`, and right child of `5` equal to `12`. Every node satisfies `left < parent < right` locally, yet `12` sits in the left subtree of `10`! Proper validation passes `(low, high)` bounds down recursively (or verifies strictly increasing inorder traversal).
- **Why bottom-up `Build-Heap` is $O(n)$:** Calling `sift-down` only on internal nodes $\lfloor n/2 \rfloor - 1$ down to $0$: at height $h$ above the leaves there are at most $\lceil n / 2^{h+1} \rceil$ nodes, each costing $O(h)$ work. Summing:
  $$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil O(h) = O\!\left(n \sum_{h=0}^{\infty} \frac{h}{2^h}\right) = O(2n) = O(n)$$
  By contrast, $n$ sequential top-down insertions take $\Theta(n \log n)$ worst case (each leaf can sift up all $\log n$ levels).
- **Heap height vs BST height:** A binary heap is **always** a complete binary tree, so $h = \lfloor \log_2 n \rfloor$ is guaranteed. An unbalanced BST has no shape guarantee and degenerates to height $n - 1$ on sorted input.

## Simple Worked Example
Insert `5, 3, 7, 2, 4, 6, 8` into an empty BST, then delete `5`:
1. Root `5`; left subtree `3(2, 4)`; right subtree `7(6, 8)`.
   - Preorder: `5, 3, 2, 4, 7, 6, 8`; Inorder: `2, 3, 4, 5, 6, 7, 8`.
2. To delete `5` (2 children): find inorder successor = leftmost node of right subtree (`7 → 6`), so successor is **`6`**.
3. Replace `5` with `6`, then delete leaf `6` from `7`'s left pointer.
4. Resulting tree: root `6`; left `3(2, 4)`; right `7(None, 8)`. Inorder stays sorted: `2, 3, 4, 6, 7, 8`.

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q32](../../../Pyqs/python-dsa/q32/README.md), [Q33](../../../Pyqs/python-dsa/q33/README.md), [Q34](../../../Pyqs/python-dsa/q34/README.md), [Q45](../../../Pyqs/python-dsa/q45/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-14/README.md)
