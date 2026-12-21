# Card 01: Execution Model, Identity & Operators

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 3 (Python) — Section 4 |
| **Module** | M1 — Python Core, Containers, Scope, Closures, Recursion & OOP |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Builds into [Card 02](../card-02/README.md) (Hashable keys) & [Card 14](../card-14/README.md) (Python dict/set hashing) |

## Front Prompt
How do Python's `//`, `%`, `**`, short-circuit boolean ops, identity (`is` vs `==`), and truthiness behave?

## Core Card Content
- **Floor division & modulo:** `/` always returns `float`; `//` floors toward $-\infty$; `a % b` has the sign of `b` and satisfies `a == (a // b) * b + a % b`. Example: `-7 // 2 = -4`, `-7 % 2 = 1`, `int(-3.7) = -3`.
- **Power & precedence:** `**` is right-associative and binds tighter than unary `-`: `2**3**2 = 512`, `-2**2 = -4`.
- **Short-circuit ops:** `x or y` returns `x` if truthy else `y`; `x and y` returns `x` if falsy else `y` (returns an operand, not necessarily `bool`).
- **Identity & equality:** `==` compares values; `is` compares object identity (`id()`). Falsy values: `False`, `None`, `0`, `0.0`, `''`, `[]`, `()`, `{}`, `set()`, `range(0)`.

> **Exam Trap:** `1 == 1.0 == True` is `True`, so `{1: 'a', 1.0: 'b', True: 'c'}` collapses to `{1: 'c'}`. `round(2.5) = 2` and `round(3.5) = 4` (banker's rounding to even).

## Deeper Explanation
- **Floor vs truncation:** C/Java integer division truncates toward `0`, whereas Python `//` strictly computes $\lfloor a / b \rfloor$ toward $-\infty$. By contrast, `int(-3.7)` truncates toward `0` and gives `-3`.
- **Dict key collision of `1`, `1.0`, `True`:** In CPython, `bool` subclasses `int` (`True == 1`), and `hash(1) == hash(1.0) == hash(True)`. When inserting `{1: 'a', 1.0: 'b', True: 'c'}`, the original key `1` is **kept**, while its value is overwritten successively to `'b'`, then `'c'`.
- **Chained comparisons:** `a == b == c` evaluates as `(a == b) and (b == c)` with `b` evaluated only once — watch out for `(False == False) in [False]` (`True in [False]` is `False`) vs `False == False in [False]` (`(False == False) and (False in [False])` is `True`).
- **Short-circuit value return:** Python stops evaluating as soon as the outcome is determined, returning the *last evaluated operand* rather than casting to `bool`.

## Simple Worked Example
Trace the expression:
```python
x = (-7 // 3) + (-7 % 3)
y = 0 or (3 and 4)
z = -2 ** 2 ** 3
```
1. `-7 / 3 = -2.333...`, floored toward $-\infty$ gives `-7 // 3 = -3`.
2. Using `a == (a // b) * b + (a % b)`: `-7 = (-3) * 3 + r` $\implies$ `r = 2`, so `-7 % 3 = 2`. Thus `x = -3 + 2 = -1`.
3. `3 and 4`: `3` is truthy, so evaluate and return `4`. Then `0 or 4`: `0` is falsy, so evaluate and return `4`. Thus `y = 4`.
4. Precedence: `2 ** 3 = 8`, then `2 ** 8 = 256`, then unary `-` gives `z = -256`.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [Q01](../../../Pyqs/python-dsa/q01/README.md), [Q02](../../../Pyqs/python-dsa/q02/README.md), [Q03](../../../Pyqs/python-dsa/q03/README.md), [Q08](../../../Pyqs/python-dsa/q08/README.md)
- **Navigation:** [All Python & DSA Cards](../README.md) • [Next →](../card-02/README.md)
