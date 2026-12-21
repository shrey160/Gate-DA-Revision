# Card 11: Binary Tree Properties & Exact Formulas

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M4 — Binary Trees, Traversals, BSTs, Catalan Counts & Heaps |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Connects to [DBMS B+ Trees](../../dbms-warehousing/card-14/README.md) (fanout & height bounds) & [ML Decision Trees](../../ml/card-13/README.md) |

## Front Prompt
State all key binary tree bounds, leaf-internal identities, and array index formulas (height $h$ in edges).

## Core Card Content
- **Nodes & Height:**
  $$h + 1 \le n \le 2^{h+1} - 1 \quad \Big| \quad \text{Min height} = \lfloor \log_2 n \rfloor \quad \Big| \quad \text{Max height} = n - 1$$
- **Every non-empty binary tree:** $n_0 = n_2 + 1$ ($\implies L \le I + 1$) $|$ $n$ nodes $\implies n - 1$ edges, $n + 1$ null pointers.
- **Full (strict, 0 or 2 children):** $L = I + 1$, $n = 2I + 1 = 2L - 1$.
  **Full $k$-ary tree:** $L = (k - 1)I + 1$, $n = kI + 1$.
- **Internal & Leaf bounds:** $h \le I \le 2^h - 1$; $1 \le L \le 2^h$.
- **Array representation:**
  - **0-indexed:** children $2i + 1$, $2i + 2$; parent $\lfloor (i - 1)/2 \rfloor$; leaves at $\lfloor n/2 \rfloor \dots n - 1$.
  - **1-indexed:** children $2i$, $2i + 1$; parent $\lfloor i/2 \rfloor$.

> **Exam Trap:** Single-node tree has height `0` in **edges** (empty = `-1`) but `1` **level**. Always check whether the problem defines height by edges or nodes.

## Deeper Explanation
- **Handshaking proof for $n_0 = n_2 + 1$:** Let $n_0, n_1, n_2$ count nodes with $0, 1, 2$ children. Total nodes $n = n_0 + n_1 + n_2$. Counting edges via parents gives $e = n_1 + 2n_2$; since any tree has $e = n - 1$:
  $$n_1 + 2n_2 = n_0 + n_1 + n_2 - 1 \implies n_0 = n_2 + 1$$
  One-child nodes ($n_1$) cancel completely!
- **Why $n + 1$ null pointers?** Every node in a binary tree has $2$ child pointer slots, totaling $2n$ slots. Exactly $n - 1$ slots point to actual children (one per edge), leaving $2n - (n - 1) = n + 1$ null pointers.
- **Full $k$-ary derivation:** Every internal node emits $k$ edges, so $kI = (I + L) - 1 \implies L = (k - 1)I + 1$.

## Simple Worked Example
A binary tree has $n_2 = 12$ nodes with two children and $n_1 = 7$ nodes with one child:
1. Leaves: $n_0 = n_2 + 1 = 12 + 1 = 13$ (regardless of $n_1 = 7$).
2. Total nodes: $n = n_0 + n_1 + n_2 = 13 + 7 + 12 = 32$.
3. Edges: $n - 1 = 31$. Null child pointers: $n + 1 = 33$.
4. Minimum possible height (edges): $\lfloor \log_2 32 \rfloor = 5$.

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q33](../../../Pyqs/python-dsa/q33/README.md), [Q34](../../../Pyqs/python-dsa/q34/README.md), [Q35](../../../Pyqs/python-dsa/q35/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-12/README.md)
