# Q37: Hashing (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M6 — Trees, Binary Search Trees (BSTs) & Hashing |
| **Question ID** | `Q37` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 14 — Hash Functions, Load Factor & Separate Chaining](../../../Flashcards/python-dsa/card-14/README.md) |

## Question

A separate-chaining table contains `12` keys in `5` buckets. What is its load factor $\alpha = n / m$? Enter the decimal value.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2.4`

The load factor is the ratio of stored keys ($n$) to table slots/buckets ($m$):
$$\alpha = \frac{n}{m} = \frac{12}{5} = 2.4$$

Unlike open addressing (where each slot holds at most one key so $\alpha \le 1$), **separate chaining** stores a linked list (or chain) in each bucket, so $\alpha > 1$ is completely valid.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Load factor $\alpha = n / m$ represents the average chain length in separate chaining and can exceed $1$; in open addressing, $\alpha$ is always $\le 1$.
- **Concept Card:** [Card 14](../../../Flashcards/python-dsa/card-14/README.md)
- **Navigation:** [← Previous](../q36/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q38/README.md)
