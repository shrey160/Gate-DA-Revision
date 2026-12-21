# Q06: Collections and Aliasing (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q06` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Slicing & Built-in Containers (List, Tuple, Dict, Set)](../../../Flashcards/python-dsa/card-02/README.md) |

## Question

What list is printed?

```python
rows = [[0] * 2] * 3
rows[0][1] = 7
print(rows)
```

- **A.** `[[0, 7], [0, 0], [0, 0]]`
- **B.** `[[0, 7], [0, 7], [0, 7]]`
- **C.** `[[7, 0], [7, 0], [7, 0]]`
- **D.** The assignment raises `TypeError`.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (`[[0, 7], [0, 7], [0, 7]]`)

1. `[0] * 2` creates a single inner list object `R = [0, 0]`.
2. `[R] * 3` duplicates the **reference** to `R` three times, producing `[R, R, R]` where `rows[0] is rows[1] is rows[2]` is `True`.
3. `rows[0][1] = 7` mutates `R[1]` in place, changing `R` to `[0, 7]`.
4. Printing `rows` displays that single shared object three times: `[[0, 7], [0, 7], [0, 7]]`.

To create three independent rows, use a list comprehension: `[[0] * 2 for _ in range(3)]`.

**Why other options are false:**
- **A:** Assumes each row is an independent copy (which only happens with a comprehension).
- **C:** Updates index `0` instead of index `1`.
- **D:** Lists are mutable, so `rows[0][1] = 7` is completely valid.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** List repetition `[[0] * 2] * 3` aliases the same inner list across all rows; always use `[[0] * 2 for _ in range(3)]` for independent 2D grids.
- **Concept Card:** [Card 02](../../../Flashcards/python-dsa/card-02/README.md)
- **Navigation:** [← Previous](../q05/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q07/README.md)
