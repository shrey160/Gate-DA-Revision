# Q10: Functions, Loops and Recursion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q10` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Functions, Mutable Defaults, LEGB, Closures & Recursion](../../../Flashcards/python-dsa/card-03/README.md) |

## Question

What integer is printed?

```python
def fact(n):
    if n == 0:
        return 1
    return n * fact(n - 1)

print(fact(5))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `120`

Trace the recursive calls down to the base case `fact(0) = 1`, then unwind:
- `fact(5) = 5 * fact(4)`
- `fact(4) = 4 * fact(3)`
- `fact(3) = 3 * fact(2)`
- `fact(2) = 2 * fact(1)`
- `fact(1) = 1 * fact(0)`
- `fact(0) = 1` (base case)

Unwinding:
$$5 \times 4 \times 3 \times 2 \times 1 \times 1 = 120$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always verify the base case (`fact(0) == 1`)—and note that calling `fact(5)` makes 6 total stack frames (`5` down to `0`).
- **Concept Card:** [Card 03](../../../Flashcards/python-dsa/card-03/README.md)
- **Navigation:** [← Previous](../q09/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q11/README.md)
