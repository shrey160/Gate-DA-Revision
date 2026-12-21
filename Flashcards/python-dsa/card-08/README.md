# Card 08: Stacks (LIFO), Catalan Numbers & Expressions

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M3 — Stacks, Queues, Circular Queues, Deques & Linked Lists |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Connects to [Card 12](../card-12/README.md) (Catalan numbers count BSTs/binary trees) & [Card 03](../card-03/README.md) (Recursion call stack) |

## Front Prompt
What are the stack permutation counting rules, 3-1-2 test, shunting-yard rules, and postfix evaluation?

## Core Card Content
- **Catalan Number:**
  $$C_n = \frac{1}{n+1}\binom{2n}{n} \longrightarrow 1, 1, 2, 5, 14, 42, 132 \quad (n = 0..6)$$
- **Stack permutations:** Pushing `1..n` in order yields $C_n$ valid outputs (also balanced parentheses with $n$ pairs). An output is **impossible iff** it has pattern $\dots c \dots a \dots b \dots$ with $a < b < c$ (**3-1-2 pattern**).
- **Infix $\to$ Postfix:** Operand $\to$ output; `(` $\to$ push; `)` $\to$ pop until `(`. Operator $o$: pop while top has **higher** precedence, or **equal** precedence and $o$ is **left-associative**, then push $o$. Precedence: `^` (right-assoc) $>$ `* /` $>$ `+ -`.
- **Evaluate Postfix:** Operand $\to$ push; Operator $\to$ pop $y$ (top), pop $x$, push `x op y`. (**Prefix:** scan right-to-left, pop $x$ then $y$.)

> **Exam Trap:** For non-commutative ops (`-`, `/`, `^`), the **first** popped value in postfix is the **right** operand $y$.

## Deeper Explanation
- **Why the 3-1-2 pattern is impossible:** Suppose input arrives as $1, 2, \dots, n$. To output $c$ before $a$ and $b$ (with $a < b < c$), both $a$ and $b$ must already have been pushed onto the stack before $c$ is popped. Since $b$ was pushed *after* $a$, $b$ sits **above** $a$ in the stack. Therefore $b$ **must** be popped before $a$ — outputting $a$ before $b$ is impossible.
- **Associativity in shunting-yard:** For left-associative ops (`+ - * /`), equal precedence on top of the stack gets popped first (`a - b - c` $\to$ `ab-c-`). For right-associative `^`, equal precedence is **not** popped (`2 ^ 3 ^ 2` $\to$ `232^^`).
- **Prefix vs Postfix evaluation:** In postfix, the first pop is $y$ (right operand) and second pop is $x$ (left operand). In prefix (scanning right-to-left), the first pop is $x$ (left operand) and second pop is $y$ (right operand) because the leftmost operand was pushed last!

## Simple Worked Example
Evaluate postfix `8 2 3 ^ / 2 3 * + 5 1 * -` step by step:

| Token | Action | Stack (bottom $\to$ top) |
| :---: | :--- | :--- |
| `8, 2, 3` | Push operands | `[8, 2, 3]` |
| `^` | Pop `y=3, x=2`; push $2^3 = 8$ | `[8, 8]` |
| `/` | Pop `y=8, x=8`; push $8/8 = 1$ | `[1]` |
| `2, 3` | Push operands | `[1, 2, 3]` |
| `*` | Pop `y=3, x=2`; push $2 \cdot 3 = 6$ | `[1, 6]` |
| `+` | Pop `y=6, x=1`; push $1+6 = 7$ | `[7]` |
| `5, 1` | Push operands | `[7, 5, 1]` |
| `*` | Pop `y=1, x=5`; push $5 \cdot 1 = 5$ | `[7, 5]` |
| `-` | Pop `y=5, x=7`; push $7-5 = 2$ | **`[2]`** |

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q26](../../../Pyqs/python-dsa/q26/README.md), [Q28](../../../Pyqs/python-dsa/q28/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-09/README.md)
