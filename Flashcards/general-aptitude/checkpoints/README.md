# General Aptitude — 14 Worked Checkpoints (`Q1`–`Q14`)

> **Active-Recall Protocol:** Attempt each checkpoint in **< 90 seconds** before expanding the collapsible answer strip. Combined source boxes (`Q1 & Q2`, `Q4 & Q5`, `Q6, Q7 & Q8`, `Q9, Q10 & Q11`, `Q12 & Q13`) are split below into individual headings so every `#checkpoint-qN` anchor works cleanly.
>
> **Back to Deck:** [All GA Flashcards](../README.md) • **More Practice:** [40 Q&A Revision Bank](../../../Pyqs/general-aptitude/README.md)

---

## Module 1 — Verbal Aptitude (Q1–Q3)

### Checkpoint Q1
**Topic:** Subject–Verb Agreement (MCQ) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 3 • **Card:** [Card 01](../card-01/README.md)

Which is correct?
- (A) Neither the professor nor the students was present.
- (B) Neither the students nor the professor was present.
- (C) The team, along with its coaches, are traveling.

<details>
<summary>Reveal Answer</summary>

**(B)** — By the **proximity rule**, with *Neither…nor*, the verb agrees with the closer subject. In (B), singular *professor* sits closest to the verb → **was**. In (A), plural *students* requires *were*. In (C), *along with its coaches* is parenthetical, so singular *team* needs **is**.

</details>

---

### Checkpoint Q2
**Topic:** Confusable Words & Prepositions (MCQ) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 3 • **Cards:** [Card 02](../card-02/README.md), [Card 03](../card-03/README.md)

Fill in the blanks:

> "The policy had an immediate \_\_\_ (*affect* / *effect*) on morale, \_\_\_ (*beside* / *besides*) cutting costs."

<details>
<summary>Reveal Answer</summary>

**effect** (noun: "result") and **besides** ("in addition to").

- *Affect* is normally a verb ("to influence"), whereas the blank follows *an immediate* and requires a noun (*effect*).
- *Beside* means "next to", while *besides* means "in addition to".

</details>

---

### Checkpoint Q3
**Topic:** Narrative Sequencing / Para-Jumble (MCQ) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 4 • **Card:** [Card 04](../card-04/README.md)

Arrange into a coherent paragraph:
- **(P)** However, this convenience came with hidden privacy costs.
- **(Q)** Smartphones quickly replaced standalone cameras and maps.
- **(R)** Consequently, regulators began drafting stricter data laws.
- **(S)** In the 2010s, mobile apps transformed everyday life.

<details>
<summary>Reveal Answer</summary>

**S → Q → P → R**

- **(S)** is the broad, time-anchored independent opener.
- **(Q)** gives concrete examples of convenience.
- **(P)** pivots with *"However"* and references *"this convenience"*.
- **(R)** states the resulting regulatory action (*"Consequently"*).

</details>

---

## Module 2 — Quantitative Aptitude (Q4–Q8)

### Checkpoint Q4
**Topic:** Successive Percentage Change (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 • **Card:** [Card 05](../card-05/README.md)

A laptop is marked up by $25\%$ and then discounted by $20\%$. Find the net percentage change.

<details>
<summary>Reveal Answer</summary>

**$0\%$**

Using the successive percentage-change formula with $a = +25$, $b = -20$:
$$\text{Net \%} = 25 - 20 + \frac{(25)(-20)}{100} = 5 - 5 = 0\%$$

Multiplier check: $1.25 \times 0.80 = 1.00$.

</details>

---

### Checkpoint Q5
**Topic:** Power Cyclicity & Logarithms (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 • **Card:** [Card 06](../card-06/README.md)

- **(i)** Find the units digit of $7^{2027}$.
- **(ii)** Solve $\log_2(x) + \log_4(x) = 6$ for $x$.

<details>
<summary>Reveal Answer</summary>

**(i) $3$** — The units-digit cycle of powers of $7$ has length $4$: $(7, 9, 3, 1)$. Since $2027 \equiv 3 \pmod 4$, the units digit matches $7^3 = 343 \to \mathbf{3}$.

**(ii) $x = 16$** — Using base change $\log_{2^2}(x) = \frac{1}{2}\log_2(x)$:
$$\left(1 + \frac{1}{2}\right)\log_2(x) = 6 \implies \frac{3}{2}\log_2(x) = 6 \implies \log_2(x) = 4 \implies x = 2^4 = \mathbf{16}$$

Domain check: $x = 16 > 0$ ✓.

</details>

---

### Checkpoint Q6
**Topic:** Average Speed & Combined Work (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 • **Card:** [Card 07](../card-07/README.md)

- Round-trip speeds are $60\text{ km/h}$ and $40\text{ km/h}$; find the average speed.
- Pipe A fills a tank in $6\text{ hr}$, and Pipe B empties it in $10\text{ hr}$; find the net fill time when both are open.

<details>
<summary>Reveal Answer</summary>

- **Average speed $= 48\text{ km/h}$** (harmonic mean for equal distances):
  $$v_{\text{avg}} = \frac{2v_1 v_2}{v_1 + v_2} = \frac{2(60)(40)}{60 + 40} = \frac{4800}{100} = 48\text{ km/h}$$
- **Net fill time $= 15\text{ hr}$** (subtract outlet rate):
  $$\frac{1}{T} = \frac{1}{6} - \frac{1}{10} = \frac{5 - 3}{30} = \frac{1}{15} \implies T = 15\text{ hr}$$

</details>

---

### Checkpoint Q7
**Topic:** 3D Similarity Scaling (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 • **Card:** [Card 08](../card-08/README.md)

If the radius of a sphere is increased by $20\%$, find the percentage increase in its surface area and volume.

<details>
<summary>Reveal Answer</summary>

- **Surface Area: $+44\%$**
- **Volume: $+72.8\%$**

Linear scaling factor $k = 1.2$:
- Area scales by $k^2 = 1.2^2 = 1.44 \implies \mathbf{+44\%}$.
- Volume scales by $k^3 = 1.2^3 = 1.728 \implies \mathbf{+72.8\%}$.

</details>

---

### Checkpoint Q8
**Topic:** Data Interpretation — Percentage Points & Pie Charts (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 • **Card:** [Card 09](../card-09/README.md)

A company's market share rises from $20\%$ to $25\%$. Find:
1. the percentage-point rise,
2. the relative percentage increase, and
3. the pie-chart sector angle for $25\%$.

<details>
<summary>Reveal Answer</summary>

1. **Percentage-point rise:** $25 - 20 = \mathbf{5\text{ percentage points}}$.
2. **Relative percentage increase:** $\dfrac{25 - 20}{20} \times 100\% = \mathbf{+25\%}$.
3. **Pie angle for $25\%$:** $25 \times 3.6^\circ = \mathbf{90^\circ}$ (equivalently $\frac{25}{100} \times 360^\circ = 90^\circ$).

</details>

---

## Module 3 — Analytical Aptitude (Q9–Q11)

### Checkpoint Q9
**Topic:** Syllogisms & Contrapositive (MCQ) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 8 • **Card:** [Card 11](../card-11/README.md)

Premises: *"All engineers are logical"* and *"Some logical people are artists."*

Which conclusion(s) **MUST** follow?
- **(I)** Some engineers are artists.
- **(II)** Non-logical $\implies$ non-engineer.

<details>
<summary>Reveal Answer</summary>

**Only (II)**

- **(II)** is the exact contrapositive of *"All engineers are logical"* ($E \to L \equiv \neg L \to \neg E$), so it always holds.
- **(I)** need **not** follow because the artists who are logical could lie entirely outside the set of engineers.

</details>

---

### Checkpoint Q10
**Topic:** 2-Set Venn Diagram (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 8 • **Card:** [Card 14](../card-14/README.md)

In a class of $100$ students, $70$ like Python, $60$ like SQL, and $10$ like neither. How many like both?

<details>
<summary>Reveal Answer</summary>

**$40$**

$|P \cup S| = 100 - 10 = 90$. Using inclusion–exclusion:
$$|P \cap S| = |P| + |S| - |P \cup S| = 70 + 60 - 90 = \mathbf{40}$$

</details>

---

### Checkpoint Q11
**Topic:** Clock Angle (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 8 • **Card:** [Card 13](../card-13/README.md)

Find the smaller angle (in degrees) between the hour and minute hands at $3:40$.

<details>
<summary>Reveal Answer</summary>

**$130^\circ$**

$$\theta = |30H - 5.5M| = |30(3) - 5.5(40)| = |90 - 220| = \mathbf{130^\circ}$$

Since $130^\circ \le 180^\circ$, it is already the smaller angle.

</details>

---

## Module 4 — Spatial Aptitude (Q12–Q14)

### Checkpoint Q12
**Topic:** 2D Chirality & Double Reflection (MCQ) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 10 • **Card:** [Card 15](../card-15/README.md)

An asymmetric letter **L** is reflected across the $y$-axis, then across the $x$-axis. Is the result a rotation or a mirror image?

<details>
<summary>Reveal Answer</summary>

**Rotation by $180^\circ$**

Reflecting across the $y$-axis maps $(x, y) \to (-x, y)$; reflecting again across the $x$-axis maps $(-x, y) \to (-x, -y)$. Two reflections flip chirality twice ($-1 \times -1 = +1$), preserving orientation as a pure $180^\circ$ rotation (since the two axes meet at $\theta = 90^\circ$, rotation angle is $2\theta = 180^\circ$).

</details>

---

### Checkpoint Q13
**Topic:** Paper Folding & Hole Punch (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 10 • **Card:** [Card 16](../card-16/README.md)

A square sheet is folded in half vertically, then horizontally, and a hole is punched near (not on) the folded center corner. How many holes appear when unfolded?

<details>
<summary>Reveal Answer</summary>

**$4$ symmetric holes**

With $k = 2$ full folds and an interior punch not touching any crease, each unfold doubles the count: $2^2 = \mathbf{4}$ symmetric holes clustered near the center of the sheet.

*(Note: if punched directly through the corner vertex itself, the quarter-circle cuts would merge into $1$ central hole.)*

</details>

---

### Checkpoint Q14
**Topic:** 3D Painted Cube (NAT) • **Source:** `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 10 • **Card:** [Card 17](../card-17/README.md)

A $4 \times 4 \times 4$ solid cube is painted red on all $6$ faces and cut into $64$ unit cubes. Find the counts of unit cubes with $3$, $2$, $1$, and $0$ painted faces.

<details>
<summary>Reveal Answer</summary>

With $n = 4$:
- **3 painted faces (corners):** $8$
- **2 painted faces (edges):** $12(n - 2) = 12(4 - 2) = \mathbf{24}$
- **1 painted face (face centers):** $6(n - 2)^2 = 6(4 - 2)^2 = \mathbf{24}$
- **0 painted faces (interior):** $(n - 2)^3 = (4 - 2)^3 = \mathbf{8}$

**Sanity check:** $8 + 24 + 24 + 8 = 64 = 4^3$ ✓.

</details>
