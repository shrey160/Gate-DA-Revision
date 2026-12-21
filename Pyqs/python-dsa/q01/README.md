# Q01: Python Values and Expressions (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M1 — Python Values, Expressions, Collections & Aliasing |
| **Question ID** | `Q01` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — Execution Model, Identity & Operators](../../../Flashcards/python-dsa/card-01/README.md) |

## Question

In Python 3, what integer does the program print?

```python
print((-7 // 3) + (-7 % 3))
```

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `-1`

Python's floor division (`//`) always rounds toward $-\infty$ (not toward $0$ like C/Java integer truncation):
- $-7 / 3 \approx -2.333\ldots \implies \lfloor -2.333\ldots \rfloor = -3$, so `-7 // 3 == -3`.

Python preserves the Euclidean division identity:
$$a == (a \mathbin{//} b) \cdot b + (a \bmod b)$$
with the remainder matching the sign of the divisor $b$ (here $b = 3 > 0$):
$$-7 = (-3) \cdot 3 + (-7 \bmod 3) \implies -7 \bmod 3 = -7 + 9 = 2$$

Adding the two results:
$$(-7 \mathbin{//} 3) + (-7 \bmod 3) = -3 + 2 = -1$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In Python, `//` floors toward $-\infty$ and `%` takes the sign of the **divisor**, preserving `a == (a // b) * b + (a % b)`.
- **Concept Card:** [Card 01](../../../Flashcards/python-dsa/card-01/README.md)
- **Navigation:** [All Python & DSA PYQs](../README.md) • [Next →](../q02/README.md)
