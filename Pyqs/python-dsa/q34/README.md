# Q34: Trees and BSTs (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q34` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 12 — Traversals, Unique Reconstruction & Counting Trees](../../../Flashcards/python-dsa/card-12/README.md), [Card 13 — Binary Search Trees (BST) & Binary Heaps](../../../Flashcards/python-dsa/card-13/README.md) |

## Question

Which statements are correct?

- **A.** Inorder traversal of a BST with distinct keys lists them in increasing order.
- **B.** Every BST has height $O(\log n)$, regardless of insertion order.
- **C.** Preorder and inorder together uniquely determine a binary tree whose node labels are distinct.
- **D.** Every complete binary tree is a BST.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A:** Fundamental BST invariant: every key in the left subtree is strictly smaller than the root, and every key in the right subtree is strictly larger. Hence Left–Root–Right (inorder) outputs keys in strictly increasing order. ✅
- **B:** Unbalanced BSTs can degenerate into skewed chains of height $\Theta(n)$ on sorted input (as seen in Q33). Only self-balancing BSTs (AVL, Red–Black) guarantee $O(\log n)$ height. ❌
- **C:** Preorder uniquely identifies each subtree's root, and inorder uniquely splits the remaining nodes into left and right subtrees (assuming distinct labels). Hence `(preorder, inorder)` uniquely reconstructs the binary tree. ✅
- **D:** "Complete" describes a binary tree's **structural shape** (levels filled left-to-right), not key ordering. A complete binary tree with root `1` and children `2, 3` is not a BST. ❌

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unbalanced BSTs have worst-case height $\Theta(n)$, and structural properties (complete/full) are independent of the BST ordering property.
- **Concept Card:** [Card 12](../../../Flashcards/python-dsa/card-12/README.md) • [Card 13](../../../Flashcards/python-dsa/card-13/README.md)
- **Navigation:** [← Previous](../q33/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q35/README.md)
