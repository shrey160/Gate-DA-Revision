# Card 16: Attribute Scales & Data Cleaning

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M6 — Data Types & Data Transformation (Scaling, Binning, Sampling) |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | — *(supports [Q12](../checkpoints/README.md#checkpoint-q12) & [Q13](../checkpoints/README.md#checkpoint-q13))* |
| **Cross-Subject Bridges** | Downstream: [Card 17](../card-17/README.md) (Scaling), [ML — Cards 03, 07, 12, 17, 21, 23, 24](../../ml/README.md) (Scaling sensitivity & CV fold isolation) |

## Front Prompt
Distinguish Nominal, Ordinal, Interval, and Ratio attributes, and state key cleaning/leakage rules.

## Core Card Content
| Scale | Meaning & Example | Valid Operations |
| :--- | :--- | :--- |
| **Nominal** | Unordered labels (Student ID, Postcode) | $=$, $\ne$, Mode, Count distinct |
| **Ordinal** | Ordered, unequal gaps (Low/Med/High) | Nominal + $<$, $>$, Median, Percentiles |
| **Interval** | Equal gaps, arbitrary zero (°C, Calendar year) | Ordinal + $+$, $-$, Mean, Std Dev |
| **Ratio** | True zero (Duration, Kelvin, Order count) | Interval + $\times$, $\div$, Ratios ($2\times$) |

> **Exam Trap:** Storage type (`INTEGER`) $\ne$ measurement scale (postcode is nominal). Reconcile units/currencies before summing, and fit imputation/scaling on training data only to avoid data leakage.

## Deeper Explanation
- **Cumulative hierarchy of operations:** Nominal $\subset$ Ordinal $\subset$ Interval $\subset$ Ratio. Every higher level supports all operations of the lower levels plus new ones.
- **Classic GATE trick — °C / °F vs. Kelvin:**
  - $20^\circ\text{C}$ is **not** "twice as hot" as $10^\circ\text{C}$ because $0^\circ\text{C}$ is an arbitrary zero point (freezing point of water). You *can* subtract: $20^\circ\text{C} - 10^\circ\text{C} = 10^\circ\text{C}$ difference (equal gaps → **Interval**).
  - $200\text{ K}$ **is** twice as hot as $100\text{ K}$ because $0\text{ K}$ is absolute zero (absence of thermal energy → **Ratio**).
- **Discrete vs. Continuous (orthogonal axis):**
  - *Discrete:* Countable values (number of orders, postcode).
  - *Continuous:* Uncountably many values on an interval (height, duration, temperature).
- **Data leakage rule:** Always split into Train/Test (or CV folds) *before* computing means, medians, modes, min/max, or standard deviations for imputation and scaling. Transform validation/test using the *training* parameters only.

## Simple Worked Example
Classify each column of an e-commerce table:
- `user_id = 4012` (stored as `INT`): **Nominal, Discrete** (averaging two user IDs is meaningless!).
- `rating = "High"` (from `Low < Med < High`): **Ordinal, Discrete** (median is valid; mean is generally invalid).
- `order_year = 2026`: **Interval, Discrete** (`2026 - 2020 = 6` years is meaningful; `2026 / 1013` is meaningless).
- `delivery_secs = 180.5`: **Ratio, Continuous** (`0` means zero elapsed time; `361` s is truly `2×` longer).

## Practice & Cross-Links
- **Checkpoints:** — *(apply before [Q12](../checkpoints/README.md#checkpoint-q12))*
- **Related PYQs:** [Q43](../../../Pyqs/dbms-warehousing/q43/README.md), [Q44](../../../Pyqs/dbms-warehousing/q44/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-17/README.md)
