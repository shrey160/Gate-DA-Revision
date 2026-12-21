# Q13: Complexity and Invariants (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M2 — Functions, Loops, Recursion & Asymptotic Complexity |
| **Question ID** | `Q13` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 06 — Essential Sums & Loop Analysis Patterns](../../../Flashcards/python-dsa/card-06/README.md) |

## Question

How many times does the innermost increment execute? Enter the printed value.

```python
count = 0
for i in range(5):
    for j in range(i + 1):
        count += 1
print(count)
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `15`

Count inner-loop iterations for each value of `i` in `range(5)` (`0, 1, 2, 3, 4`):
- `i = 0`: `range(1)` → `1` iteration
- `i = 1`: `range(2)` → `2` iterations
- `i = 2`: `range(3)` → `3` iterations
- `i = 3`: `range(4)` → `4` iterations
- `i = 4`: `range(5)` → `5` iterations

Total executions:
$$\sum_{i=0}^{4} (i + 1) = 1 + 2 + 3 + 4 + 5 = \frac{5 \times 6}{2} = 15$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A triangular nested loop running `1..i+1` for `i = 0..n-1` executes exactly $\frac{n(n+1)}{2} = \Theta(n^2)$ times.
- **Concept Card:** [Card 06](../../../Flashcards/python-dsa/card-06/README.md)
- **Navigation:** [← Previous](../q12/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q14/README.md)
