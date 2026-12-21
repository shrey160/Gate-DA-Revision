# Q18: Elementary Sorting (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q18` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 20 — Quadratic Sorts & Inversions](../../../Flashcards/python-dsa/card-20/README.md) |

## Question

Selection sort scans the whole unsorted suffix for its minimum and swaps it into the first unsorted position. What is `[4, 1, 3, 2]` after the first pass?

- **A.** `[1, 4, 3, 2]`
- **B.** `[1, 3, 2, 4]`
- **C.** `[1, 2, 3, 4]`
- **D.** `[4, 1, 2, 3]`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** (`[1, 4, 3, 2]`)

In pass 1 of selection sort:
1. Unsorted suffix is the entire array `[4, 1, 3, 2]` (indices `0..3`).
2. The minimum element is `1` at index `1`.
3. Swap index `1` with index `0` (first unsorted position):
   `[4, 1, 3, 2]` $\to$ `[1, 4, 3, 2]`.

**Why other options are false:**
- **B (`[1, 3, 2, 4]`):** Moves `4` to the end instead of swapping `4` with `1`.
- **C (`[1, 2, 3, 4]`):** Completely sorted; takes multiple passes.
- **D (`[4, 1, 2, 3]`):** Only swaps the last two elements.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Each pass of selection sort performs at most **one** swap, placing the minimum of the unsorted suffix at the front.
- **Concept Card:** [Card 20](../../../Flashcards/python-dsa/card-20/README.md)
- **Navigation:** [← Previous](../q17/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q19/README.md)
