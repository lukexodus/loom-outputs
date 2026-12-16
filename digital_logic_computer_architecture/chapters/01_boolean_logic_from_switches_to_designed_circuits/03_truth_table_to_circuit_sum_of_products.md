## Truth Table to Circuit: Sum of Products

### Advance Organizer

**Goal:** Given any small truth table, build an AND-OR-NOT circuit for it, then prove the circuit is right by tracing every row.

**Prerequisites, and why we need them first:**

- **Reading a truth table by rows and columns.** The method starts by scanning the output column.
- **AND, OR, NOT as signal-tracing rules.** AND gives 1 only when all inputs are 1. OR gives 1 when at least one input is 1. NOT flips its input.
- **Binary place value** (spiral link to ch00.it01). Each row's input pattern is a binary number, so row 5 is `101` = 4 + 1.
- **Refresher from ch01.it02.** You traced signals through networks containing XOR (1 when the two inputs differ), NAND, and NOR. This unit uses only AND, OR, and NOT.

**New ideas (three):** Boolean expression notation, minterm, and sum-of-products synthesis. *Synthesis* means building a circuit from a description of what it must do.

**When it applies:** You have a complete truth table and need a circuit that is guaranteed correct. You are not yet asking for a small one.

**Anchor problem:** A three-voter majority circuit. Voters A, B, C each press yes (1) or no (0). The output M is 1 when at least two voters say yes.

---

> [!question] Entry Prediction  
> Two quick guesses for the majority circuit. For each, list the rows (numbered 0 to 7, as 3-bit binary) where it gives the wrong answer:
>
> 1. Wire A, B, C into one OR gate.
> 2. Wire A, B, C into one AND gate.

> [!check]- Answer & Why  
> **OR is wrong on rows 1, 2, 4** (`001`, `010`, `100`). Only one voter said yes, so the majority is 0, but OR fires on a single 1.
>
> **AND is wrong on rows 3, 5, 6** (`011`, `101`, `110`). Two voters said yes, so the majority is 1, but AND needs all three.
>
> Neither gate "knows" which *specific* rows should fire. The method below fixes that by building one detector per row that must output 1.

---

### Conceptual Why + Worked Example

#### Notation first

A *variable* is a named input signal (A, B, C). An *expression* is a written recipe for combining variables with gates. Boolean notation writes the three gates compactly:

| In words | Gate | Notation |
| --- | --- | --- |
| A AND B | AND | $AB$ (also written $A \cdot B$) |
| A OR B | OR | $A + B$ |
| NOT A | NOT | $\overline{A}$ (bar over the variable) |

Watch the symbols. Here **$+$ means OR, not addition**, so $1 + 1 = 1$. Writing letters side by side, as in $AB$, means AND.

#### Why the method works: a one-row detector

A **minterm** is an AND of *every* input variable, where each variable appears once, either plain or with a bar. A minterm is built to be 1 for **exactly one** input row and 0 on all the others.

The rule for choosing the bar: *if the row has a 1 for that variable, use it plain. If the row has a 0, use it with a bar.* The bar turns a required 0 into a 1 for the AND gate.

> [!question] Checkpoint  
> Consider $A\overline{B}C$. Which input pattern makes it equal 1? Why does no other pattern work?

> [!check]- Answer & Why  
> $A=1$, $B=0$, $C=1$, which is row 5 (`101`). The AND gate sees $A$, $\overline{B}$, $C$. All three must be 1, so $A$ must be 1, $B$ must be 0 (so that $\overline{B}$ is 1), and $C$ must be 1. Any other pattern makes at least one AND input 0, so the output is 0.

A **sum of products** (SOP) is an OR (the "sum") of several AND terms (the "products"). The synthesis recipe is:

1. Find every row whose output is 1.
2. Write one minterm for each such row.
3. OR all the minterms together.
4. Verify by tracing **every** row.

The OR works as a collection of switches. Each minterm fires on its own row and no other, and OR passes a 1 if any of them fires. If no minterm fires, the output stays 0.

#### Worked example: three-voter majority

**Step 1: write the table and mark the 1-rows.** The row number is the binary number $ABC$.

| Row | A | B | C | M |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 2 | 0 | 1 | 0 | 0 |
| **3** | 0 | 1 | 1 | **1** |
| 4 | 1 | 0 | 0 | 0 |
| **5** | 1 | 0 | 1 | **1** |
| **6** | 1 | 1 | 0 | **1** |
| **7** | 1 | 1 | 1 | **1** |

The 1-rows are 3, 5, 6, 7. That gives four minterms, and the four 0-rows get no term.

**Step 2: one minterm per 1-row** (plain for a 1, bar for a 0):

| Row | Pattern | Minterm |
| --- | --- | --- |
| 3 | `011` | $\overline{A}BC$ |
| 5 | `101` | $A\overline{B}C$ |
| 6 | `110` | $AB\overline{C}$ |
| 7 | `111` | $ABC$ |

**Step 3: OR them.**

$$
M = \overline{A}BC + A\overline{B}C + AB\overline{C} + ABC
$$

**Step 4: the circuit.** Each NOT gate is built once and shared.

```mermaid
graph LR
  A((A)) --> NA[NOT A]
  B((B)) --> NB[NOT B]
  C((C)) --> NC[NOT C]
  NA --> T3[AND: row 3]
  B --> T3
  C --> T3
  A --> T5[AND: row 5]
  NB --> T5
  C --> T5
  A --> T6[AND: row 6]
  B --> T6
  NC --> T6
  A --> T7[AND: row 7]
  B --> T7
  C --> T7
  T3 --> OR[OR]
  T5 --> OR
  T6 --> OR
  T7 --> OR
  OR --> M((M))
```

*Structure: inputs feed NOT gates, then one AND per 1-row, then a single OR. Every SOP circuit has this three-layer shape.*

**Step 5: verify every row by tracing.**

| Row | ABC | $\overline{A}BC$ | $A\overline{B}C$ | $AB\overline{C}$ | $ABC$ | OR | Table says |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 000 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |
| 1 | 001 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |
| 2 | 010 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |
| 3 | 011 | **1** | 0 | 0 | 0 | 1 | 1 ✓ |
| 4 | 100 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |
| 5 | 101 | 0 | **1** | 0 | 0 | 1 | 1 ✓ |
| 6 | 110 | 0 | 0 | **1** | 0 | 1 | 1 ✓ |
| 7 | 111 | 0 | 0 | 0 | **1** | 1 | 1 ✓ |

Every 1-row has exactly one minterm firing. Every 0-row has none firing.

---

### Faded Example

A different function, **E**, is 1 when *exactly one* of the three inputs is 1.

| Row | A | B | C | E |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 |
| 5 | 1 | 0 | 1 | 0 |
| 6 | 1 | 1 | 0 | 0 |
| 7 | 1 | 1 | 1 | 0 |

**Step 1 (given):** The 1-rows are 1, 2, 4.  
**Step 2:** Row 1 (`001`) gives $\overline{A}\,\overline{B}C$. *You write* the minterms for rows 2 and 4.  
**Step 3:** *You write* E as the OR of all three minterms.  
**Step 4:** *You trace* rows 3, 4, and 7 through your expression.

> [!question] Your Turn  
> Complete Steps 2 to 4 before opening the answer.

> [!check]- Answer & Why  
> **Step 2:** Row 2 (`010`) gives $\overline{A}B\overline{C}$. Row 4 (`100`) gives $A\overline{B}\,\overline{C}$. In each, the single 1 stays plain and the two 0s get bars.
>
> **Step 3:** $E = \overline{A}\,\overline{B}C + \overline{A}B\overline{C} + A\overline{B}\,\overline{C}$
>
> **Step 4:**
>
> - Row 3 (`011`): the first term has $\overline{B}=0$, the second has $\overline{C}=0$, and the third has $A=0$. All are 0, so E = 0 ✓. The row has two 1s, so no one-row detector matches it.
> - Row 4 (`100`): the third term is $1\cdot1\cdot1 = 1$, so E = 1 ✓.
> - Row 7 (`111`): every term contains at least one barred variable whose value is 0 here, so E = 0 ✓.
>
> The common slip is giving row 0 (`000`) a term because "no inputs on" feels special. Its output is 0, so it gets no term.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "Output-0 rows also need their own terms."** No. The OR gate outputs 0 whenever no term fires. In the majority trace, row 0 had four zeros feeding the OR, and the output was 0 with no extra work. SOP lists *only* the rows that must switch on.

**Misconception 2: "Each truth table has exactly one correct circuit."** No. SOP gives one correct circuit, and others exist. For majority, consider $AB + AC + BC$. Trace it on all eight rows:

| Row | ABC | $AB$ | $AC$ | $BC$ | OR | Table |
| --- | --- | --- | --- | --- | --- | --- |
| 0, 1, 2, 4 | 000, 001, 010, 100 | 0 | 0 | 0 | 0 | 0 ✓ |
| 3 | 011 | 0 | 0 | 1 | 1 | 1 ✓ |
| 5 | 101 | 0 | 1 | 0 | 1 | 1 ✓ |
| 6 | 110 | 1 | 0 | 0 | 1 | 1 ✓ |
| 7 | 111 | 1 | 1 | 1 | 1 | 1 ✓ |

Same table, different circuit. Counting gates, the SOP version uses 3 NOT + 4 three-input AND + 1 four-input OR = 8 gates. This one uses 3 two-input AND + 1 three-input OR = 4 gates. The next unit teaches how to shrink expressions like this systematically.

**Where the procedure strains:**

| Situation | What happens |
| --- | --- |
| Any table, any number of 1-rows | The method **always works**, which makes it a dependable first circuit. |
| Result size | It is **rarely the smallest** circuit, as the majority example showed. |
| More inputs | Rows follow $2^n$. 3 inputs → 8 rows, 4 → 16, 5 → 32, 10 → 1024. A 10-input table has up to 1024 minterms, each with 10 variables. |
| Output is 1 on every row | You need $2^n$ minterms, the worst case. |
| Output is 0 on every row | No minterms are needed. The output is just a constant 0. |

**Slips to catch while tracing:** flipping the bar rule (bar on the 1s instead of the 0s), leaving a variable out of a minterm, and reading $+$ as ordinary addition.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Let F be 1 when the 3-bit number $ABC$ (A is the most significant bit) is **at least 5**, and 0 otherwise.
>
> 1. List the rows where F = 1.
> 2. Write F as a sum of products.
> 3. Trace rows 4 and 6 through your expression and confirm the table's values.

> [!check]- Answer & Why
>
> 1. Rows 5, 6, 7 (`101`, `110`, `111`). They are the binary numbers 4+1, 4+2, 4+2+1, all at least 5.
> 2. $F = A\overline{B}C + AB\overline{C} + ABC$
> 3. Row 4 (`100`): $A\overline{B}C$ has $C=0$, $AB\overline{C}$ has $B=0$, and $ABC$ has $B=0$. All are 0, so F = 0 ✓, since 4 is not at least 5. Row 6 (`110`): $AB\overline{C} = 1\cdot1\cdot1 = 1$, so F = 1 ✓.
>
> Rows 0 to 4 get no terms because their outputs are 0.

> [!question] Transfer  
> (a) Build the two-input XOR (1 when A and B differ) from AND, OR, NOT using this method. How many gates does it need?  
> (b) A 4-input function ($A$, $B$, $C$, $D$) is 1 on row 10. Write that row's minterm.  
> (c) What is the largest number of minterms any 4-input SOP could need?

> [!check]- Answer & Why  
> **(a)** The 1-rows are row 1 (`01`) and row 2 (`10`). Plain-for-1 and bar-for-0 give $\overline{A}B$ and $A\overline{B}$, so XOR $= \overline{A}B + A\overline{B}$. That is 2 NOT, 2 AND, and 1 OR, or 5 gates. A single XOR gate does the same job, which shows the same behavior can be built in different ways.
>
> **(b)** Row 10 is $8 + 2 = $ `1010`, so $A=1, B=0, C=1, D=0$. The minterm is $A\overline{B}C\overline{D}$. All four variables must appear.
>
> **(c)** A 4-input table has $2^4 = 16$ rows. The worst case is output 1 on all of them, giving 16 minterms.

---

### Retention Anchors

**Decision triggers**

- Given a complete truth table and a need for a *correct* circuit → use SOP.
- Need a *small* circuit → SOP is only a starting point. Shrinking comes next unit.

**Invariants (check these every time)**

- A minterm is 1 on exactly one row.
- The number of minterms equals the number of 1-rows.
- Every minterm contains every input variable exactly once.
- Bar rule: a **0** in the row means a **bar**. A 1 stays plain.
- Verification means tracing *all* rows, not just the 1-rows.

**Error traps**

- Adding terms for 0-rows.
- Flipping which value gets the bar.
- Dropping a variable from a minterm, which makes it fire on more than one row.
- Reading $+$ as addition.
- Assuming the SOP circuit is the only or smallest one.
- Forgetting that table size doubles with every added input.

**Spiral link:** Reading row numbers as binary (`101` = 4 + 1) is the same place-value skill from ch00.it01. It lets you find "row 10" or "at least 5" without listing the whole table.
