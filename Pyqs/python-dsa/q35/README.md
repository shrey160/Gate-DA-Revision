# Q35: Trees and BSTs (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q35` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 11 — Binary Tree Properties & Exact Formulas](../../../Flashcards/python-dsa/card-11/README.md) |

## Question

A nonempty full binary tree has `7` internal nodes; every internal node has exactly two children. How many leaves does it have?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

Let $I$ be the number of internal nodes and $L$ be the number of leaves. Count the total number of edges $E$ in two ways:
1. From parents (each internal node has exactly $2$ children, leaves have $0$): $E = 2I$.
2. For any nonempty tree with $N = I + L$ vertices: $E = N - 1 = I + L - 1$.

Equating the two expressions:
$$2I = I + L - 1 \implies L = I + 1$$

Substituting $I = 7$:
$$L = 7 + 1 = 8$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In any nonempty full (proper) binary tree where every internal node has 2 children, $L = I + 1$ and total nodes $N = 2I + 1$.
- **Concept Card:** [Card 11](../../../Flashcards/python-dsa/card-11/README.md)
- **Navigation:** [← Previous](../q34/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q36/README.md)
