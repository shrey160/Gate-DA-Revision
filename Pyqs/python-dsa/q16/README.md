# Q16: Searching (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M3 — Searching (Binary/Linear) & Elementary Sorting |
| **Question ID** | `Q16` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 19 — Linear & Binary Search](../../../Flashcards/python-dsa/card-19/README.md) |

## Question

In binary search for `15` in `[1, 2, …, 15]`, use inclusive `lo = 0`, `hi = 14` and `mid = (lo + hi) // 2`; update `lo = mid + 1` when the midpoint value is smaller. How many midpoint examinations occur before success? Count one per iteration.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

Note that `arr[i] = i + 1` for 0-based indexing. Trace each iteration searching for target `15`:

| Iteration | `lo` | `hi` | `mid = (lo + hi) // 2` | `arr[mid]` | Comparison | Update |
| :---: | :-: | :-: | :-: | :-: | :---: | :---: |
| 1 | `0` | `14` | `7` | `8` | `8 < 15` | `lo = 8` |
| 2 | `8` | `14` | `11` | `12` | `12 < 15` | `lo = 12` |
| 3 | `12` | `14` | `13` | `14` | `14 < 15` | `lo = 14` |
| 4 | `14` | `14` | `14` | `15` | `15 == 15` | Found! |

Total midpoint examinations = `4`. (Matches $\lfloor \log_2 15 \rfloor + 1 = 3 + 1 = 4$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always trace `lo`, `hi`, and `mid = (lo + hi) // 2` carefully—finding the rightmost element in a 15-element array hits the maximum depth $\lfloor \log_2 n \rfloor + 1 = 4$.
- **Concept Card:** [Card 19](../../../Flashcards/python-dsa/card-19/README.md)
- **Navigation:** [← Previous](../q15/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q17/README.md)
