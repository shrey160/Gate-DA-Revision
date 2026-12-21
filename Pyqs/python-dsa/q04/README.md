# Q04: Python Values and Expressions (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q04` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 02 — Slicing & Built-in Containers (List, Tuple, Dict, Set)](../../../Flashcards/python-dsa/card-02/README.md) |

## Question

What string is printed?

```python
s = 'PYTHON'
print(s[1:5:2])
```

- **A.** `YH`
- **B.** `YHN`
- **C.** `PTO`
- **D.** `YTO`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** (`YH`)

Map each character of `'PYTHON'` to its 0-based index:

| Index | `0` | `1` | `2` | `3` | `4` | `5` |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| Char | `P` | `Y` | `T` | `H` | `O` | `N` |

The slice `s[1:5:2]` starts at index `1`, steps by `2`, and stops strictly before index `5`:
- Index `1` → `'Y'`
- Index `3` → `'H'`
- Next index would be `5`, which equals `stop = 5` and is excluded.

Concatenated result: `'YH'`.

**Why other options are false:**
- **B (`YHN`):** Incorrectly includes the excluded `stop` index `5` (`'N'`).
- **C (`PTO`):** Corresponds to `s[0:5:2]` (starting at index `0`).
- **D (`YTO`):** Uses an invalid step sequence (indices `1, 2, 4`).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Python slicing `s[start:stop:step]` uses 0-based indexing and always excludes `stop`.
- **Concept Card:** [Card 02](../../../Flashcards/python-dsa/card-02/README.md)
- **Navigation:** [← Previous](../q03/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q05/README.md)
