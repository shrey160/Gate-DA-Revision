# Q33: Trees and BSTs (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q33` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 11 — Binary Tree Properties & Exact Formulas](../../../Flashcards/python-dsa/card-11/README.md), [Card 13 — Binary Search Trees (BST) & Binary Heaps](../../../Flashcards/python-dsa/card-13/README.md) |

## Question

Insert `1, 2, 3, 4, 5, 6` in that order into an empty ordinary BST with no balancing. What is its height, measured in edges from root to deepest leaf?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `5`

Because keys are inserted in strictly ascending order, every new key is larger than all existing keys and goes to the **right child** of the previous node:
```text
1 → 2 → 3 → 4 → 5 → 6
```

This degenerates into a right-skewed chain of `6` nodes. Counting **edges** from root `1` to deepest leaf `6`:
$$\text{height} = n - 1 = 6 - 1 = 5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether height counts **edges** (6-node chain $\to 5$) or nodes ($\to 6$); GATE DA convention defaults to **edges**.
- **Concept Card:** [Card 11](../../../Flashcards/python-dsa/card-11/README.md) • [Card 13](../../../Flashcards/python-dsa/card-13/README.md)
- **Navigation:** [← Previous](../q32/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q34/README.md)
