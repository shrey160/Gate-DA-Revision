# Q07: Collections and Aliasing (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q07` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Slicing & Built-in Containers (List, Tuple, Dict, Set)](../../../Flashcards/python-dsa/card-02/README.md) |

## Question

What is printed on the single output line?

```python
a = [3, 1, 2]
b = a.sort()
print(b, a)
```

- **A.** `[1, 2, 3] [3, 1, 2]`
- **B.** `[1, 2, 3] [1, 2, 3]`
- **C.** `None [1, 2, 3]`
- **D.** `None [3, 1, 2]`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** (`None [1, 2, 3]`)

`list.sort()` sorts the list `a` **in place** and returns `None` (Python's convention for mutating methods).
- After `b = a.sort()`: `b` is `None` and `a` is `[1, 2, 3]`.
- Therefore `print(b, a)` outputs `None [1, 2, 3]`.

By contrast, the built-in function `sorted(a)` returns a **new** sorted list and leaves `a` unchanged.

**Why other options are false:**
- **A:** Confuses `a.sort()` with `sorted(a)`.
- **B:** Assumes `a.sort()` both mutates `a` and returns `a`.
- **D:** Assumes `a.sort()` neither modifies `a` nor returns a list.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `a.sort()` mutates `a` in place and returns `None`; use `sorted(a)` when you need a new sorted list.
- **Concept Card:** [Card 02](../../../Flashcards/python-dsa/card-02/README.md)
- **Navigation:** [← Previous](../q06/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q08/README.md)
