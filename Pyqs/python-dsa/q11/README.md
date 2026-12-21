# Q11: Functions, Loops and Recursion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q11` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Functions, Mutable Defaults, LEGB, Closures & Recursion](../../../Flashcards/python-dsa/card-03/README.md) |

## Question

What integer is printed?

```python
total = 0
for x in range(1, 8):
    if x == 3:
        continue
    if x == 6:
        break
    total += x
print(total)
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `12`

Trace `range(1, 8)` (values `1, 2, 3, 4, 5, 6, 7`):
- `x = 1`: added → `total = 1`
- `x = 2`: added → `total = 3`
- `x = 3`: triggers `continue` (skips the rest of the iteration) → `total = 3`
- `x = 4`: added → `total = 7`
- `x = 5`: added → `total = 12`
- `x = 6`: triggers `break` (exits the loop immediately before adding `6` or visiting `7`)

Final printed value: `12`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `continue` skips only the current iteration, whereas `break` terminates the entire enclosing loop immediately.
- **Concept Card:** [Card 03](../../../Flashcards/python-dsa/card-03/README.md)
- **Navigation:** [← Previous](../q10/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q12/README.md)
