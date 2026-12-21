# Q21: Elementary Sorting (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q21` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 20 — Quadratic Sorts & Inversions](../../../Flashcards/python-dsa/card-20/README.md), [Card 21 — Divide & Conquer Sorts: Merge Sort & Quicksort](../../../Flashcards/python-dsa/card-21/README.md) |

## Question

Records are compared only by their keys. Which described sorting methods preserve the relative order of records with equal keys (stability)?

- **A.** Bubble sort swapping only when left key > right key.
- **B.** Insertion sort shifting only keys strictly greater than the inserted key.
- **C.** Merge sort taking from the left run when front keys are equal, with stable recursive halves.
- **D.** Standard selection sort swapping the suffix minimum with the first unsorted item.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

A sort is **stable** if whenever two records have equal keys and record $x$ appears before record $y$ in the input, $x$ still appears before $y$ in the output.

- **A (Bubble sort with strict `>`):** Equal adjacent keys are never swapped, so relative order is preserved. ✅
- **B (Insertion sort with strict `>`):** Equal keys in the sorted prefix are never shifted past the inserted key, so the new key is placed after earlier equal keys. ✅
- **C (Merge sort taking from left on tie):** On equal front keys, taking from the left run (which preceded the right run in the input) preserves relative order. ✅
- **D (Standard selection sort):** **Unstable.** Long-range swaps can jump an equal key past another. Counterexample:
  `[(2, 'a'), (2, 'b'), (1, 'c')]` $\xrightarrow{\text{swap index } 0, 2}$ `[(1, 'c'), (2, 'b'), (2, 'a')]`, reversing `'a'` and `'b'`. ❌

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Bubble, Insertion, and Merge sort are stable **only** with strict tie-breaking (`>`, `>`, and `<=` favoring left); standard Selection sort is unstable due to long-range swaps.
- **Concept Card:** [Card 20](../../../Flashcards/python-dsa/card-20/README.md) • [Card 21](../../../Flashcards/python-dsa/card-21/README.md)
- **Navigation:** [← Previous](../q20/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q22/README.md)
