# Q32: Trees and BSTs (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q32` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 12 — Traversals, Unique Reconstruction & Counting Trees](../../../Flashcards/python-dsa/card-12/README.md), [Card 13 — Binary Search Trees (BST) & Binary Heaps](../../../Flashcards/python-dsa/card-13/README.md) |

## Question

Insert distinct keys `5, 3, 7, 2, 4, 6, 8` into an initially empty ordinary BST. What is its preorder traversal (root, left, right)?

- **A.** `2, 3, 4, 5, 6, 7, 8`
- **B.** `5, 3, 2, 4, 7, 6, 8`
- **C.** `2, 4, 3, 6, 8, 7, 5`
- **D.** `5, 3, 7, 2, 4, 6, 8`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (`5, 3, 2, 4, 7, 6, 8`)

Inserting `5, 3, 7, 2, 4, 6, 8` produces a balanced BST:
- Root: `5`
- Left subtree of `5`: root `3`, left child `2`, right child `4`
- Right subtree of `5`: root `7`, left child `6`, right child `8`

Preorder traversal (**Root → Left → Right**):
1. Visit root `5`
2. Preorder of left subtree (`3`): `3, 2, 4`
3. Preorder of right subtree (`7`): `7, 6, 8`

Result: **`5, 3, 2, 4, 7, 6, 8`**.

**Why other options are false:**
- **A (`2, 3, 4, 5, 6, 7, 8`):** Inorder traversal (Left–Root–Right).
- **C (`2, 4, 3, 6, 8, 7, 5`):** Postorder traversal (Left–Right–Root).
- **D (`5, 3, 7, 2, 4, 6, 8`):** Level-order (BFS) traversal.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Don't mix up the 4 traversals: Preorder = Root–L–R, Inorder = L–Root–R (sorted for BST), Postorder = L–R–Root, Level-order = BFS.
- **Concept Card:** [Card 12](../../../Flashcards/python-dsa/card-12/README.md) • [Card 13](../../../Flashcards/python-dsa/card-13/README.md)
- **Navigation:** [← Previous](../q31/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q33/README.md)
