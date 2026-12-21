# Q09: Functions, Loops and Recursion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q09` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Functions, Mutable Defaults, LEGB, Closures & Recursion](../../../Flashcards/python-dsa/card-03/README.md) |

## Question

Run this as a fresh standalone program. What integer is printed?

```python
def f(x, items=[]):
    items.append(x)
    return len(items)

print(f(1) + f(2))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

In Python, default argument expressions are evaluated **once at function definition time** (`def`), not on each call. Thus `items` points to the same list object across every call that omits the second argument:

1. `f(1)` executes first (left-to-right operand evaluation): appends `1` to `items` (`[1]`) and returns `len(items) = 1`.
2. `f(2)` executes second: appends `2` to the **same** list `items` (`[1, 2]`) and returns `len(items) = 2`.
3. `print(1 + 2)` outputs `3`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never assume `items=[]` resets on every call—mutable defaults persist across calls; the idiomatic safe pattern is `items=None`.
- **Concept Card:** [Card 03](../../../Flashcards/python-dsa/card-03/README.md)
- **Navigation:** [← Previous](../q08/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q10/README.md)
