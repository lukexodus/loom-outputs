## Half Adders and Full Adders

### Advance Organizer

**Goal:** By the end you can build the circuit that adds *one column* of two binary numbers. You will derive its two output bits from a truth table and wire them from gates without looking anything up.

**Where this applies:** any time you must add binary numbers with hardware. This unit covers a single column. Wiring several columns together is the next unit.

**Quick refreshers you will lean on:**

- *Binary place value* (ch00): each column is worth twice the column to its right, and a column holds only 0 or 1.
- *Karnaugh maps* (ch01): a K-map groups adjacent 1s into rectangles of size 1, 2, 4, or 8, so the groups give the simplest sum-of-products expression.

**Three new terms**, each pinned to something you already know:

| Term | Meaning |
| --- | --- |
| **Sum bit** | The bit you *write down* in the column you are adding. |
| **Carry bit** | The bit you *pass left* to the next column when the column total is too big for one bit. |
| **Half adder** / **full adder** | A half adder adds two bits. A full adder adds three: two data bits plus a carry that arrived from the right. |

---

> [!question] Entry Prediction  
> Someone builds a column circuit from a **half adder**: sum = $A \oplus B$ and carry = $A \cdot B$, with two inputs. They use it for *every* column of $011 + 011$, reasoning that "the carries take care of themselves." Before reading on, predict which column goes wrong and why.
>
> > [!check]- Answer & Why  
> > The **middle column** fails. It holds 1 + 1 plus a carry of 1 from the column on its right, which is *three* bits to add. A half adder has only two input pins, so the incoming carry has nowhere to enter and is simply ignored. The circuit would compute 1 + 1 = 10 and lose the extra 1, giving 100 (4) instead of 110 (6). Carries do not handle themselves. Each column needs an input for the carry from its right neighbor.

---

### Conceptual Why + Worked Example

#### Why adding a column works this way

When you add a column by hand, you count how many 1s are in it. The column total can only be 0, 1, 2, or 3 (two data bits plus at most one carry in). In binary:

| Total of 1s | Binary | Sum bit (write here) | Carry out (pass left) |
| --- | --- | --- | --- |
| 0 | 00 | 0 | 0 |
| 1 | 01 | 1 | 0 |
| 2 | 10 | 0 | 1 |
| 3 | 11 | 1 | 1 |

The binary form of the total has two digits. The right digit is the sum bit, and the left digit is the carry out. Since "right digit" and "left digit" is just place value, this gives one rule that never fails:

$$
2 \cdot C_{out} + S = A + B + C_{in}
$$

#### Concrete first: adding $011 + 011$ by hand

Work right to left. This is $3 + 3$, so the answer should be $6 = 110_2$.

| Column | Bits in column | Total | Write (sum) | Carry to next |
| --- | --- | --- | --- | --- |
| 0 (rightmost) | 1 + 1 (no carry in yet) | 2 = `10` | 0 | 1 |
| 1 | 1 + 1 + carry 1 | 3 = `11` | 1 | 1 |
| 2 | 0 + 0 + carry 1 | 1 = `01` | 1 | 0 |

Reading the sum bits from column 2 down to column 0 gives `110`, which is 6. ✓

Column 1 is the one a half adder cannot do. It needs three inputs.

#### Half adder from the 4-row table

With only $A$ and $B$ as inputs:

| A | B | Cout | S |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

The $S$ column is 1 exactly when the inputs *differ*, so $S = A \oplus B$. The $C_{out}$ column is 1 only in the last row, which is a single minterm, so $C_{out} = A \cdot B$. This is one XOR gate plus one AND gate.

#### Full adder from the 8-row table

Now add the carry-in $C_{in}$ as a third input. Each row's total of 1s determines the outputs, using the rule above:

| A | B | Cin | Total | Cout | S |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 2 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 2 | 1 | 0 |
| 1 | 1 | 0 | 2 | 1 | 0 |
| 1 | 1 | 1 | 3 | 1 | 1 |

**Deriving Sum.** Place the $S$ column on a K-map. The columns are in Gray-code order, so neighbors differ by one bit:

|  | $BC_{in}$=00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **A=0** | 0 | 1 | 0 | 1 |
| **A=1** | 1 | 0 | 1 | 0 |

The 1s form a checkerboard, so no two are adjacent and **no grouping is possible**. The K-map cannot simplify it. The pattern tells you what $S$ means: it is 1 exactly when an *odd* number of inputs are 1, which is a chain of XORs:

$$
S = A \oplus B \oplus C_{in}
$$

**Deriving Carry-out.** Place the $C_{out}$ column on the same kind of map:

|  | $BC_{in}$=00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **A=0** | 0 | 0 | 1 | 0 |
| **A=1** | 0 | 1 | 1 | 1 |

Three groups of two cover every 1:

- Row A=1, columns 11 and 10 gives $A \cdot B$.
- Row A=1, columns 01 and 11 gives $A \cdot C_{in}$.
- Both rows, column 11 gives $B \cdot C_{in}$.

$$
C_{out} = AB + AC_{in} + BC_{in}
$$

This says carry out happens when *at least two* of the three inputs are 1.

**Wiring it.** The first XOR is already needed for $S$, so reuse it for the carry. Another correct form is $C_{out} = AB + C_{in}(A \oplus B)$. To check it, look at two cases:

- If $A \oplus B = 1$, exactly one of $A,B$ is 1, so $AB = 0$ and $C_{out} = C_{in}$. That is correct, because the total reaches 2 only when $C_{in}$ adds the second 1.
- If $A \oplus B = 0$, the inputs are both 1 (giving $AB=1$, so $C_{out}=1$) or both 0 (giving $C_{out}=0$). Both are correct.

```mermaid
flowchart LR
  A[A] --> X1[XOR 1]
  B[B] --> X1
  A --> N1[AND 1]
  B --> N1
  X1 -->|A xor B| X2[XOR 2]
  Cin[Cin] --> X2
  X1 -->|A xor B| N2[AND 2]
  Cin --> N2
  X2 --> S[Sum S]
  N1 --> O[OR]
  N2 --> O
  O --> Co[Cout]
```

XOR 1 and AND 1 together form a half adder. The rest of the circuit folds the carry-in into that half adder's result, which is why the full adder uses 2 XOR, 2 AND, and 1 OR gates.

---

### Faded Example

Use the full adder above with inputs $A=1$, $B=1$, $C_{in}=0$.

**Step 1.** Compute the shared wire: $A \oplus B = $ **(a)**.

**Step 2.** Sum: $S = (A \oplus B) \oplus C_{in} = $ **(b)**.

**Step 3.** Carry: $AND_1 = A \cdot B = $ **(c)**, and $AND_2 = C_{in} \cdot (A \oplus B) = $ **(d)**. Then $C_{out} = AND_1 + AND_2 = $ **(e)**.

**Step 4.** Check with the rule $2 \cdot C_{out} + S = A + B + C_{in}$: left side = **(f)**, right side = **(g)**.

> [!question] Fill in (a) through (g)
>
> > [!check]- Answer & Why
> >
> > - (a) $1 \oplus 1 = 0$, because XOR is 1 only when the inputs differ.
> > - (b) $0 \oplus 0 = 0$.
> > - (c) $1 \cdot 1 = 1$.
> > - (d) $0 \cdot 0 = 0$. The AND is 0 because $C_{in}$ is 0 (and also because $A \oplus B$ is 0).
> > - (e) $1 + 0 = 1$.
> > - (f) $2 \cdot 1 + 0 = 2$.
> > - (g) $1 + 1 + 0 = 2$. ✓
> >
> > This matches row 7 of the table (110: Cout = 1, S = 0). The check in Step 4 is worth keeping as a habit. If the two sides disagree, one of your gate values is wrong.

---

### Boundary Conditions & Failure Modes

**1. One full adder handles exactly one bit column.** It outputs a sum bit and a carry bit, and nothing else. A number with several bits needs one adder per column, with each column's $C_{out}$ delivered to the next column's $C_{in}$. How to arrange that wiring is the next unit's topic.

**2. The three inputs are not interchangeable with "more inputs."** The largest total a full adder sees is $1+1+1 = 3 = 11_2$, which fits in two output bits. A column with *four* 1s would total $100_2$, which needs three output bits. A full adder cannot do this, and the column design is not meant to.

**3. The rightmost column is a special case.** Nothing arrives from the right, so $C_{in}$ is simply 0 there. You may use a half adder in that column, or a full adder with $C_{in}$ held at 0. Both give the same answer. Every *other* column needs the full adder.

**4. Failure modes to avoid:**

- Using $S = A + B + C_{in}$ (OR) instead of XOR. The two differ on row 111 (OR gives 1 for $S$ and is right, but for row 011 it gives $S=1$ when the correct value is 0).
- Treating carry as "just another sum bit" and writing both in the same column. Carry goes to the *next* column.
- Forgetting that $C_{out}$ is 1 for *two or more* 1s, not exactly two. Row 111 has $C_{out}=1$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without looking back:
>
> 1. Write the 8-row truth table for a full adder, with columns $A, B, C_{in}, C_{out}, S$.
> 2. State $S$ and $C_{out}$ as Boolean expressions and the gate types and count needed to wire them.
> 3. Trace the inputs $A=0$, $B=1$, $C_{in}=1$ through your gates and confirm the rule $2 \cdot C_{out} + S = A + B + C_{in}$.
>
> > [!check]- Answer & Why
> >
> > 1. The table is the 8-row table in the worked example, where $S$ is 1 when an odd number of inputs are 1 and $C_{out}$ is 1 when at least two are.
> > 2. $S = A \oplus B \oplus C_{in}$ and $C_{out} = AB + C_{in}(A \oplus B)$. This takes 2 XOR, 2 AND, and 1 OR gates, with the first XOR's output shared by both expressions.
> > 3. $A \oplus B = 0 \oplus 1 = 1$. Then $S = 1 \oplus 1 = 0$. $AND_1 = 0 \cdot 1 = 0$, $AND_2 = 1 \cdot 1 = 1$, so $C_{out} = 0 + 1 = 1$. Check: $2 \cdot 1 + 0 = 2$ and $0 + 1 + 1 = 2$. ✓ The total of 2 is written as `10`: sum bit 0, carry 1.

> [!question] Novel case  
> A three-judge panel passes a motion when **at least two judges vote yes**. Each judge's vote is 1 (yes) or 0 (no). (a) Which output of the full adder already computes "passes," and what gates does it use? (b) Why could you *not* use a single full adder to count the yes-votes of a *four*-judge panel?
>
> > [!check]- Answer & Why  
> > (a) $C_{out}$, because it is 1 exactly when at least two of the three inputs are 1. Feed the three votes into $A$, $B$, $C_{in}$ and use $AB + AC_{in} + BC_{in}$. The sum output is a bonus: it says whether the number of yes-votes is odd.
> >
> > (b) Four yes-votes total $100_2$ (4), which needs three output bits. A full adder produces only two, and it has only three input pins anyway. The key limit is that one full adder is built for one column: two data bits plus one carry-in, a total of at most 3.

---

### Retention Anchors

**Decision triggers**

- Two bits to add (like the rightmost column) → half adder: $S = A \oplus B$, $C = AB$.
- Two bits plus an incoming carry → full adder: $S = A \oplus B \oplus C_{in}$, $C_{out} = AB + C_{in}(A \oplus B)$.
- A K-map checkerboard (no groupable 1s) → look for XOR.

**Invariants**

- $2 \cdot C_{out} + S = A + B + C_{in}$ holds in every one of the 8 rows. Use it as your self-check.
- $S$ = odd number of 1s among the inputs. $C_{out}$ = two or more 1s.
- One full adder = one column. It never sees more than three input bits.

**Common error traps**

- "Carries are handled automatically." No. Without a carry-in pin, the column silently drops the carry.
- Writing the carry in the same column as the sum. Carry goes *left*.
- Using OR where XOR is needed for $S$, which gives the wrong answer on rows with two 1s.
