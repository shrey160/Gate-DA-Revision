# Q17: Searching (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q17` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 19 — Linear & Binary Search](../../../Flashcards/python-dsa/card-19/README.md) |

## Question

A linear search checks one array item at a time from the start. If a target is absent from an eight-item array, how many item-target equality comparisons are required?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

Without any ordering guarantee (or extra sentinel), an unsuccessful linear search cannot stop early—it must inspect every single element to be certain the target is absent:
$$1 \text{ comparison per item} \times 8 \text{ items} = 8 \text{ comparisons}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unsuccessful linear search always requires exactly $n$ item-target comparisons—best, average, and worst case are all $\Theta(n)$.
- **Concept Card:** [Card 19](../../../Flashcards/python-dsa/card-19/README.md)
- **Navigation:** [← Previous](../q16/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q18/README.md)
