# Q08: Collections and Aliasing (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q08` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Slicing & Built-in Containers (List, Tuple, Dict, Set)](../../../Flashcards/python-dsa/card-02/README.md) |

## Question

Which of these values can be keys in a Python dictionary?

- **A.** `7`
- **B.** `(1, 2)`
- **C.** `[1, 2]`
- **D.** `'DA'`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

Python dictionary keys must be **hashable** (their hash value must remain constant during their lifetime).
- **A (`7`):** `int` is immutable and hashable. ✅
- **B (`(1, 2)`):** A `tuple` whose elements are all hashable (here two `int`s) is itself hashable. ✅
- **C (`[1, 2]`):** `list` is mutable and therefore unhashable; using it as a dict key raises `TypeError: unhashable type: 'list'`. ❌
- **D (`'DA'`):** `str` is immutable and hashable. ✅

*Note:* A tuple containing a mutable element, such as `([1], 2)`, is also **unhashable** and cannot be a dictionary key.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Dictionary keys must be hashable—tuples are hashable only if **all** of their contained elements are hashable.
- **Concept Card:** [Card 02](../../../Flashcards/python-dsa/card-02/README.md)
- **Navigation:** [← Previous](../q07/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q09/README.md)
