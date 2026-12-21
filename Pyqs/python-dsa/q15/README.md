# Q15: Searching (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q15` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 19 — Linear & Binary Search](../../../Flashcards/python-dsa/card-19/README.md) |

## Question

An ordinary binary search on a nondecreasing random-access array returns immediately on finding equality at its midpoint. Which statement is correct if duplicate keys exist?

- **A.** It always returns the first occurrence.
- **B.** It always returns the last occurrence.
- **C.** It can return a matching occurrence that is neither first nor last.
- **D.** Binary search cannot be used if duplicate keys exist.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C**

Consider the array `[2, 2, 2]` with target `2` (`lo = 0, hi = 2`):
- The first midpoint checked is `mid = (0 + 2) // 2 = 1`.
- Since `arr[1] == 2`, ordinary binary search immediately returns index `1`—which is neither the first (`0`) nor the last (`2`) occurrence.

To guarantee finding the **first** or **last** occurrence, you must use a boundary-search variant (`lower_bound` / `upper_bound`) that records the match and continues narrowing the left or right half.

**Why other options are false:**
- **A & B:** Ordinary binary search stops at whichever midpoint hits the target first, which depends on array length and target position.
- **D:** Binary search works properly on nondecreasing arrays with duplicates; it simply guarantees *some* matching index, not a specific boundary index.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Standard binary search guarantees *a* matching index on duplicate keys, never necessarily the first or last occurrence.
- **Concept Card:** [Card 19](../../../Flashcards/python-dsa/card-19/README.md)
- **Navigation:** [← Previous](../q14/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q16/README.md)
