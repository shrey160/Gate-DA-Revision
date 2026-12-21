# Q12: Functions, Loops and Recursion (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q12` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 03 — Functions, Mutable Defaults, LEGB, Closures & Recursion](../../../Flashcards/python-dsa/card-03/README.md) |

## Question

What integer is printed?

```python
def depth(n):
    if n == 0:
        return 0
    return 1 + depth(n // 2)

print(depth(8))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

Trace the chain of recursive calls:
- `depth(8) = 1 + depth(4)`
- `depth(4) = 1 + depth(2)`
- `depth(2) = 1 + depth(1)`
- `depth(1) = 1 + depth(0)`
- `depth(0) = 0` (base case)

Unwinding: $1 + 1 + 1 + 1 + 0 = 4$.
In general, for any integer $n \ge 1$, `depth(n)` returns $\lfloor \log_2 n \rfloor + 1$ (here $\lfloor \log_2 8 \rfloor + 1 = 3 + 1 = 4$).

*Note:* Total function calls made = `5` (`8, 4, 2, 1, 0`), while the returned value is `4`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Halving by `n // 2` down to `0` executes $\lfloor \log_2 n \rfloor + 1$ non-base steps—don't confuse total calls (`5`) with return value (`4`).
- **Concept Card:** [Card 03](../../../Flashcards/python-dsa/card-03/README.md)
- **Navigation:** [← Previous](../q11/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q13/README.md)
