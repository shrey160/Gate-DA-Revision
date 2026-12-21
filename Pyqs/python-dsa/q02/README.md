# Q02: Python Values and Expressions (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q02` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — Execution Model, Identity & Operators](../../../Flashcards/python-dsa/card-01/README.md) |

## Question

What does this Python 3 program print?

```python
print(0 or (3 and 4))
```

- **A.** `False`
- **B.** `True`
- **C.** `3`
- **D.** `4`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D** (`4`)

Python's `and` and `or` are short-circuit operators that return **one of their actual operands**, not necessarily a Boolean (`True`/`False`):
1. Evaluate the parenthesized subexpression `3 and 4`:
   - `3` is truthy, so `and` must evaluate and return its second operand: `4`.
2. Evaluate `0 or 4`:
   - `0` is falsy, so `or` must evaluate and return its second operand: `4`.

**Why other options are false:**
- **A (`False`) & B (`True`):** Python does not coerce the return value of `and`/`or` to `bool`.
- **C (`3`):** For `and`, when the first operand is truthy, Python returns the **second** operand (`4`), not the first (`3`).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `a and b` returns `a` if `a` is falsy else `b`; `a or b` returns `a` if `a` is truthy else `b`—always returning the actual operand value.
- **Concept Card:** [Card 01](../../../Flashcards/python-dsa/card-01/README.md)
- **Navigation:** [← Previous](../q01/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q03/README.md)
