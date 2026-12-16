## Simplifying with Boolean Laws and De Morgan

### Advance Organizer

**Goal:** make a circuit smaller without changing what it does, then rebuild it from a single kind of gate.

**Refresher (Truth Table to Circuit):** for every row whose output is 1, write one **minterm** (an AND of all the inputs, with NOT on each input that is 0 in that row), then OR the minterms together.

**Notation:** $AB$ means A AND B, $A+B$ means A OR B, and $\overline{A}$ means NOT A.

**When to use this procedure:** you have a correct expression, such as a sum of products, and it repeats itself or needs more gate types than you have.

**The anchor problem** is the **majority circuit**. Its output $M$ is 1 when at least two of three inputs are 1. Its sum of products is:

$$
M = \overline{A}BC + A\overline{B}C + AB\overline{C} + ABC
$$

That takes three NOT gates, four 3-input ANDs and one 4-input OR: **8 gates**. You will get it down to 4.

> [!question] Entry Prediction  
> Commit to an answer for both before reading on.
>
> 1. A student claims $\overline{AB} = \overline{A}\,\overline{B}$. Do the two sides agree for $A=1, B=0$?
> 2. In ordinary arithmetic $1+1=2$. What is $1+1$ when $+$ means OR?

> [!check]- Answer & Why
>
> 1. **No.** On the left, $AB = 0$, so $\overline{AB} = 1$. On the right, $\overline{A} = 0$, so $\overline{A}\,\overline{B} = 0$. NOT cannot simply be handed to each input while AND stays AND.
> 2. **1.** OR asks "is at least one input 1?", and the answer is yes or no. There is no output called 2. It follows that $X + X = X$, which is the key move in reducing the majority circuit.

### Conceptual Why + Worked Example

#### Part 1: the small moves

A **law** here is a rewrite that gives the same output for every input. Because each signal is only 0 or 1, you can prove a law by trying every case.

| Law name | Rewrite | Why it is true |
| --- | --- | --- |
| **Complement** | $X + \overline{X} = 1$ and $X\overline{X} = 0$ | One of $X$, $\overline{X}$ is 1 and the other is 0 |
| Identity | $X \cdot 1 = X$ and $X + 0 = X$ | ANDing with 1 or ORing with 0 changes nothing |
| Duplicate | $X + X = X$ and $XX = X$ | Try $X=0$, then $X=1$ |
| Factoring | $XY + XZ = X(Y+Z)$ | If $X=0$ both sides are 0; if $X=1$ both sides are $Y+Z$ |

The **combining law** chains three of these. Take a concrete case: "rain and windy, or rain and not windy" just means "rain".

$$
XY + X\overline{Y} \;=\; X(Y+\overline{Y}) \;=\; X \cdot 1 \;=\; X
$$

The steps are factoring, complement, then identity. **Trigger:** two AND terms that are identical except that one input has NOT in one term and not in the other. That input does not affect the result, so it drops out.

#### Part 2: worked example, reducing the majority circuit

$ABC$ can pair with each of the other three terms. The duplicate law lets you write as many copies of it as you need.

| Step | Expression | Law and reason |
| --- | --- | --- |
| 0 | $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC$ | Start |
| 1 | $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC + ABC + ABC$ | **Duplicate:** one partner for each term |
| 2 | $(\overline{A}BC + ABC) + (A\overline{B}C + ABC) + (AB\overline{C} + ABC)$ | Reorder: OR does not care about order |
| 3 | $BC(\overline{A}+A) + AC(\overline{B}+B) + AB(\overline{C}+C)$ | **Factoring:** pull out what each pair shares |
| 4 | $BC \cdot 1 + AC \cdot 1 + AB \cdot 1$ | **Complement** |
| 5 | $AB + AC + BC$ | **Identity** |

The result reads as plain English: "some pair of inputs is both 1".

**Proof by truth table.** Two expressions are equivalent when their output columns match on every row.

| A B C | Original sum of products | AB | AC | BC | AB + AC + BC |
| --- | --- | --- | --- | --- | --- |
| 0 0 0 | 0 | 0 | 0 | 0 | 0 |
| 0 0 1 | 0 | 0 | 0 | 0 | 0 |
| 0 1 0 | 0 | 0 | 0 | 0 | 0 |
| 0 1 1 | 1 | 0 | 0 | 1 | 1 |
| 1 0 0 | 0 | 0 | 0 | 0 | 0 |
| 1 0 1 | 1 | 0 | 1 | 0 | 1 |
| 1 1 0 | 1 | 1 | 0 | 0 | 1 |
| 1 1 1 | 1 | 1 | 1 | 1 | 1 |

All 8 rows match. On the last row, $1+1+1 = 1$.

```mermaid
flowchart LR
    A["A"] --> G1["AND gives AB"]
    B["B"] --> G1
    A --> G2["AND gives AC"]
    C["C"] --> G2
    B --> G3["AND gives BC"]
    C --> G3
    G1 --> O["OR"]
    G2 --> O
    G3 --> O
    O --> M["M"]
```

#### Part 3: De Morgan's laws

A car sounds a warning unless **both** the door is closed ($D=1$) and the belt is fastened ($S=1$). So the warning is $\overline{DS}$. Said another way, it sounds when the door is open **or** the belt is unfastened: $\overline{D} + \overline{S}$.

That is De Morgan's first law. The second is its mirror image:

$$
\overline{AB} = \overline{A} + \overline{B} \qquad\qquad \overline{A+B} = \overline{A}\,\overline{B}
$$

**Procedure:** split the long NOT bar over the two parts **and** swap the operator (AND becomes OR, OR becomes AND).

| A B | $\overline{AB}$ (NAND) | $\overline{A}+\overline{B}$ | $\overline{A+B}$ (NOR) | $\overline{A}\,\overline{B}$ |
| --- | --- | --- | --- | --- |
| 0 0 | 1 | 1 | 1 | 1 |
| 0 1 | 1 | 1 | 0 | 0 |
| 1 0 | 1 | 1 | 0 | 0 |
| 1 1 | 0 | 0 | 0 | 0 |

Columns 2 and 3 match, and so do columns 4 and 5. The student in the Entry Prediction wrote the **NOR** column while meaning NAND.

#### Part 4: NAND universality

Recall from tracing gate networks that NAND outputs 0 only when **all** its inputs are 1. NAND is **universal**: any truth table can be built using NAND gates alone. To show this, it is enough to build NOT, AND and OR, because a sum of products uses nothing else.

| Wanted | NAND-only build | Why it works | Gates |
| --- | --- | --- | --- |
| $\overline{A}$ | NAND(A, A) | $\overline{AA} = \overline{A}$ by duplicate | 1 |
| $AB$ | NAND the result of NAND(A, B) with itself | NOT of NOT restores $AB$ | 2 |
| $A+B$ | NAND( NAND(A,A), NAND(B,B) ) | $\overline{\overline{A}\,\overline{B}} = A + B$ by De Morgan | 3 |

(Two NOTs in a row cancel: $\overline{\overline{X}} = X$.)

**Worked build of the majority circuit.** Replacing gates one by one works but wastes gates. Use laws instead:

1. $M = AB + AC + BC$
2. $M = \overline{\overline{AB + AC + BC}}$, because two NOTs cancel.
3. $M = \overline{\;\overline{AB}\cdot\overline{AC}\cdot\overline{BC}\;}$, by De Morgan applied to the inner NOT. It works for three terms just as for two.

Step 3 is a NAND of three NANDs.

```mermaid
flowchart LR
    A["A"] --> P["NAND gives p"]
    B["B"] --> P
    A --> Q["NAND gives q"]
    C["C"] --> Q
    B --> R["NAND gives r"]
    C --> R
    P --> N["3-input NAND"]
    Q --> N
    R --> N
    N --> M["M"]
```

**Trace it:**

| A B C | p = NAND(A,B) | q = NAND(A,C) | r = NAND(B,C) | M = NAND(p,q,r) |
| --- | --- | --- | --- | --- |
| 1 0 1 | 1 | 0 | 1 | 1 |
| 1 0 0 | 1 | 1 | 1 | 0 |

If you only have 2-input NANDs, first make $pq$ with two gates: $t$ = NAND(p, q), then $u$ = NAND(t, t). Finish with $M$ = NAND(u, r). That is **6 gates** in total.

### Faded Example

Reduce this expression, then build it from 2-input NANDs. Fill in blanks ① to ⑥.

$$
F = \overline{A}\,\overline{B}C + \overline{A}BC + AB\overline{C} + ABC
$$

> [!question] Fill the blanks
>
> 1. Group: $(\overline{A}\,\overline{B}C + \overline{A}BC) + (AB\overline{C} + ABC)$
> 2. Factor: ① $(\overline{B}+B)$ + ② $(\overline{C}+C)$
> 3. Name the two laws that remove the brackets: ③
> 4. Result: $F$ = ④
> 5. NAND form: $F$ = NAND( ⑤ , ⑥ )

> [!check]- Answer & Why
>
> - ① $\overline{A}C$. Both terms in the first pair contain it, and only $B$ differs.
> - ② $AB$. Only $C$ differs in the second pair.
> - ③ **Complement** (each bracket equals 1), then **identity** ($X \cdot 1 = X$).
> - ④ $F = \overline{A}C + AB$
> - ⑤ NAND( NAND(A, A), C ). The inner gate makes $\overline{A}$.
> - ⑥ NAND(A, B)
>
> The outer NAND works because $\overline{\,\overline{\overline{A}C}\cdot\overline{AB}\,} = \overline{A}C + AB$. The total is 4 gates.
>
> **Check row** $A=0, B=1, C=1$: $\overline{A}=1$. Then NAND(1,1) = 0 and NAND(0,1) = 1. Finally NAND(0,1) = 1, which matches the original term $\overline{A}BC$.

### Boundary Conditions & Failure Modes

**1. These are not arithmetic rules.** They apply to signals that are only 0 or 1. $X + X = X$ is true for OR and false for adding integers.

**2. Split one NOT bar at a time, and keep the brackets.** For $\overline{AB + C}$, the outermost operator under the bar is OR:

$$
\overline{AB+C} = \overline{AB}\cdot\overline{C} = (\overline{A}+\overline{B})\,\overline{C}
$$

Dropping the brackets gives $\overline{A} + \overline{B}\,\overline{C}$, which is wrong. At $A=0, B=0, C=1$ it outputs 1, but the original outputs 0.

**3. NANDs cannot be regrouped freely.** AND and OR can be regrouped, but NAND cannot. With $A=0, B=0, C=1$:

- A 3-input NAND(A, B, C) gives 1.
- NAND( NAND(A,B), C ) gives NAND(1, 1) = 0.

This is why the 2-input build needed the extra gate $u$.

**4. The shortest expression is not automatically the cheapest or fastest circuit.** Chip gates are built from **transistors** (tiny electronic switches). In the common CMOS chip technology, typical textbook counts are:

| Build of the majority circuit | Gates | Transistors |
| --- | --- | --- |
| $AB+AC+BC$ with AND and OR | 4 | 26 (three ANDs at 6, one 3-input OR at 8) |
| Same expression with NANDs, one 3-input | 4 | 18 (three at 4, one at 6) |
| $AB + C(A+B)$ with AND and OR | 4 | 24 (four 2-input gates at 6) |

The third row has fewer letters (5 against 6), yet costs more than the NAND build. It also makes signal $A$ pass through three gates in a row instead of two, which matters for speed. Real chip libraries vary, so count the actual gates rather than the letters.

**5. Truth-table proof grows quickly.** With $n$ inputs there are $2^n$ rows. Three inputs need 8 rows, while twenty need 1,048,576. Laws let you work without listing every row.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: reduce and build  
> $G$ is 1 on exactly these rows of $ABC$: 000, 001, 100, 101, 111.
>
> 1. Write the sum of products.
> 2. Reduce it, naming each law.
> 3. Build it with as few 2-input NANDs as you can.
> 4. Check your circuit on rows 101 and 010.

> [!check]- Answer & Why
>
> 1. $G = \overline{A}\,\overline{B}\,\overline{C} + \overline{A}\,\overline{B}C + A\overline{B}\,\overline{C} + A\overline{B}C + ABC$
> 2. Reduce:
>    - **Combining** the first two terms gives $\overline{A}\,\overline{B}$, and the next two give $A\overline{B}$.
>    - **Combining** those two results gives $\overline{B}$.
>    - $ABC$ needs a partner. The **duplicate** law lets you reuse $A\overline{B}C$, and combining them gives $AC$.
>    - Result: $G = \overline{B} + AC$
> 3. By De Morgan, $\overline{B} + AC = \overline{B\cdot\overline{AC}}$. So $G$ = NAND( B, NAND(A, C) ), which is **2 gates**. No NOT gate is needed for $B$.
> 4. Row 101: NAND(A,C) = 0, and NAND(0, 0) = 1 ✓. Row 010: NAND(A,C) = 1, and NAND(1, 1) = 0 ✓.
>
> If you stopped at $\overline{B} + ABC$, your answer is correct but not fully reduced. The missing move was reusing a term that had already been paired.

> [!question] Problem 2: transfer to a new gate  
> A workshop stocks only 2-input **NOR** gates. A motor may run ($R=1$) only when the guard is closed ($K=1$) **and** the stop button is **not** pressed ($T=0$). Design the circuit, justify it with a law, and check all four input cases.

> [!check]- Answer & Why  
> The requirement is $R = K\overline{T}$. NOR produces an AND of inverted signals, so rewrite using De Morgan's second law:
>
> $$
> K\overline{T} = \overline{\overline{K} + T}
> $$
>
> So $R$ = NOR( NOR(K, K), T ). NOR(K, K) makes $\overline{K}$, and the circuit uses **2 gates**.
>
| K T | NOR(K,K) | R |
| --- | --- | --- |
| 0 0 | 1 | 0 |
| 0 1 | 1 | 0 |
| 1 0 | 0 | 1 |
| 1 1 | 0 | 0 |
>
> Only "guard closed, stop not pressed" runs the motor. The same method used for NAND carries over: put the expression into "NOT of an OR" form, which is exactly what one NOR gate computes.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Two terms differing in one NOT | Combine them and drop that input |
| One term that could pair more than once | Duplicate it |
| A NOT bar over an AND or OR | De Morgan: split the bar and swap the operator |
| "Use only NAND" with a sum of products | Turn each AND and the final OR into NAND |

**Invariants**

- Every legal step leaves the truth-table output column unchanged.
- Name one law per step. A step you cannot name is a step to check.

**Error traps**

- $\overline{AB} \neq \overline{A}\,\overline{B}$. Test with $A=1, B=0$.
- $1+1 = 1$ for OR.
- NAND of a NAND is not a wider NAND.
- Fewer letters does not prove a better chip.
