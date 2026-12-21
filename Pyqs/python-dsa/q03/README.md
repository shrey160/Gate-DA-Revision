# Q03: Python Values and Expressions (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q03` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — Execution Model, Identity & Operators](../../../Flashcards/python-dsa/card-01/README.md) |

## Question

What integer is printed?

```python
print(sum(range(1, 8, 2)))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `16`

`range(start, stop, step)` starts at `start`, increments by `step`, and **excludes** `stop`.
For `range(1, 8, 2)`:
- `1` ($< 8$) ✓
- `3` ($< 8$) ✓
- `5` ($< 8$) ✓
- `7` ($< 8$) ✓
- `9` ($\ge 8$) stops.

The generated sequence is `1, 3, 5, 7`, whose sum is:
$$1 + 3 + 5 + 7 = 16$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `range(start, stop, step)` is half-open `[start, stop)`—always exclude the `stop` boundary.
- **Concept Card:** [Card 01](../../../Flashcards/python-dsa/card-01/README.md)
- **Navigation:** [← Previous](../q02/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q04/README.md)
