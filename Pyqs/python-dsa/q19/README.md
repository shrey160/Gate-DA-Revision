# Q19: Elementary Sorting (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q19` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 20 — Quadratic Sorts & Inversions](../../../Flashcards/python-dsa/card-20/README.md) |

## Question

A left-to-right bubble-sort pass compares adjacent pairs once, swapping if the left value is larger. What is `[3, 2, 1]` after one full pass?

- **A.** `[1, 2, 3]`
- **B.** `[2, 1, 3]`
- **C.** `[1, 3, 2]`
- **D.** `[2, 3, 1]`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (`[2, 1, 3]`)

Trace adjacent pairs left to right on `[3, 2, 1]`:
1. Compare indices `(0, 1)`: `3 > 2` → swap → `[2, 3, 1]`.
2. Compare indices `(1, 2)`: `3 > 1` → swap → `[2, 1, 3]`.

The largest element (`3`) has "bubbled" to the rightmost slot.

**Why other options are false:**
- **A (`[1, 2, 3]`):** Would require a second pass to swap `2` and `1`.
- **C (`[1, 3, 2]`):** Does not place the maximum `3` at index `2`.
- **D (`[2, 3, 1]`):** Stops after only the first comparison `(0, 1)`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** After $k$ left-to-right passes of bubble sort, the $k$ **largest** elements are fixed in their final sorted positions on the right.
- **Concept Card:** [Card 20](../../../Flashcards/python-dsa/card-20/README.md)
- **Navigation:** [← Previous](../q18/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q20/README.md)
