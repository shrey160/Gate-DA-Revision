# Card 12: Traversals, Unique Reconstruction & Counting Trees

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M4 — Binary Trees, Traversals, BSTs, Catalan Counts & Heaps |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8), [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Connects to [Card 08](../card-08/README.md) (Catalan numbers $C_n$) & [Card 13](../card-13/README.md) (BST inorder sorted property) |

## Front Prompt
Which traversal pairs uniquely determine a binary tree, and how many trees exist on $n$ nodes?

## Core Card Content
- **Traversals (all $\Theta(n)$ time, $O(h)$ stack):**
  - Preorder (`Root–L–R`)
  - Inorder (`L–Root–R`, **sorted for BST**)
  - Postorder (`L–R–Root`)
  - Level-order (BFS queue; $O(w)$ max-width queue space, up to $O(n)$)
- **Unique reconstruction (distinct keys):**
  - `In + Pre` or `In + Post` **always** uniquely rebuilds any binary tree.
  - `Pre + Post` works **only** for a **full (strict)** binary tree (each node has $0$ or $2$ children).
  - For a **BST**, `Preorder` or `Postorder` **alone** suffices (since `Inorder` is just the sorted keys).
- **Tree Counts ($n$ nodes):**
  - Unlabelled shapes / BSTs / binary trees matching a given preorder = $C_n$
  - Labelled binary trees = $n! \, C_n$
  - Binary trees of **max height** ($n - 1$, skewed chain) = $2^{n-1}$

> **Exam Trap:** Given `Pre + Post` for a general binary tree with $k$ single-child nodes, there are $2^k$ valid trees.

## Deeper Explanation
- **Why `Pre + Post` is ambiguous on single-child nodes:** Suppose node `A` has a single child `B`. Both "B is the **left** child of A" and "B is the **right** child of A" yield identical Preorder (`A B`) and identical Postorder (`B A`). Each of the $k$ single-child nodes gives an independent Left/Right choice $\implies 2^k$ valid trees.
- **Why `In + Pre` works:** The first element of Preorder is the root. Finding that root in Inorder splits the remaining nodes strictly into the left subtree (elements before root) and right subtree (elements after root). Recurse!
- **Why $2^{n-1}$ max-height unlabelled shapes:** From the root down to the unique deepest leaf, at each of the $n - 1$ parent-to-child links we pick either Left or Right $\implies 2^{n-1}$ skewed shapes.
- **Why Catalan $C_n$ counts binary trees with fixed preorder:** Pushing nodes onto a stack in preorder and popping them in inorder matches stack permutations of `1..n` bijectively!

## Simple Worked Example
Reconstruct Postorder from `Pre: A B D E C F` and `In: D B E A F C`:
1. Root is `Pre[0] = A`. Split `In` around `A`: left `{D, B, E}` (size 3), right `{F, C}` (size 2).
2. Left subtree: `Pre = B D E`, `In = D B E` $\implies$ root `B`, left leaf `D`, right leaf `E`.
3. Right subtree: `Pre = C F`, `In = F C` $\implies$ root `C`, left leaf `F`, right empty.
4. Postorder (`L–R–Root`): left `D E B`, right `F C`, root `A` $\implies$ **`D E B F C A`**.

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8), [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q32](../../../Pyqs/python-dsa/q32/README.md), [Q34](../../../Pyqs/python-dsa/q34/README.md), [Q35](../../../Pyqs/python-dsa/q35/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-13/README.md)
