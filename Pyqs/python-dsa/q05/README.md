# Q05: Collections and Aliasing (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q05` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Slicing & Built-in Containers (List, Tuple, Dict, Set)](../../../Flashcards/python-dsa/card-02/README.md) |

## Question

What integer is printed after the shallow copy and mutations?

```python
a = [[1], [2]]
b = a[:]
b[0].extend([3, 4])
b.append([5])
print(len(a[0]))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

Step-by-step reference trace:
1. `a = [[1], [2]]` creates an outer list holding references to two inner lists: `L0 = [1]` and `L1 = [2]`.
2. `b = a[:]` creates a **shallow copy**: `b` is a brand-new outer list, but its elements still point to the exact same inner list objects `L0` and `L1`.
3. `b[0].extend([3, 4])` mutates `L0` in place to `[1, 3, 4]`. Since `a[0]` also points to `L0`, `a[0]` is now `[1, 3, 4]`.
4. `b.append([5])` mutates only the **outer** list `b` (`b` now has 3 elements: `[L0, L1, [5]]`). `a` still has 2 elements (`[L0, L1]`).
5. `len(a[0])` returns `len([1, 3, 4]) = 3`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Slicing `a[:]` performs a shallow copy—outer list mutations are isolated, but inner mutable objects remain shared aliases.
- **Concept Card:** [Card 02](../../../Flashcards/python-dsa/card-02/README.md)
- **Navigation:** [← Previous](../q04/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q06/README.md)
