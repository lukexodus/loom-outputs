## Assembling an ALU

### Advance Organizer

**Goal:** build a 4-bit **ALU** (arithmetic logic unit, the circuit that does a processor's basic calculations). It takes two 4-bit inputs, $A$ and $B$, and a 2-bit **control code** $S_1S_0$. It produces a 4-bit result $R$ and some 1-bit reports about that result.

We choose this encoding:

| $S_1S_0$ | Operation | $R$ |
| --- | --- | --- |
| 00 | AND | $A$ AND $B$, bit by bit |
| 01 | OR | $A$ OR $B$, bit by bit |
| 10 | ADD | $A + B$ |
| 11 | SUB | $A - B$ |

**Prerequisites**

- A **multiplexer (mux)** copies one of several data inputs to its output, chosen by its select lines.
- A **full adder** adds two bits and a carry-in, giving a sum bit and a carry-out; chaining four makes a 4-bit ripple-carry adder.
- In **two's complement**, the top bit of a 4-bit number is worth $-8$, and $-B$ equals (NOT $B$) $+ 1$.
- **XOR** outputs 1 when its two inputs differ.

**When this applies:** whenever one piece of hardware must offer several operations on the same inputs. Everything here is **combinational**, meaning the outputs depend only on the present inputs.

> [!question] Entry Prediction  
> You have a 4-bit adder, and it can only add. To compute $5 - 3$, a friend feeds it $A = 0101$ and NOT $3 = 1100$. What 4-bit result comes out, and is it right?

> [!check]- Answer & Why  
> $0101 + 1100 = 1\,0001$, so the low four bits are $0001 = 1$. The right answer is 2.
>
> Flipping the bits of 3 gives $-4$, not $-3$, because $-B =$ (NOT $B$) $+ 1$. The missing $+1$ has to go in somewhere, and the adder has an unused place for it: the carry-in of bit 0.

### Conceptual Why + Worked Example

#### Idea 1: operation-select control

Hardware does not "decide which gates to run". All the gates work on whatever is at their inputs. So we **compute the candidates side by side and use a mux to keep one**. This is **operation-select control**: the control code chooses which answer reaches the output.

**Example:** $A = 1100$, $B = 1010$.

| Candidate | Value | Reaches $R$ when $S_1S_0$ is |
| --- | --- | --- |
| AND | 1000 | 00 |
| OR | 1110 | 01 |
| Adder output (here $A + B$) | 0110 (carry-out 1) | 10 |

Each result bit gets its own 4-to-1 mux. All four muxes share the same $S_1S_0$, so they switch together. Inside each mux, the select bits are decoded so that exactly one data input gets through.

#### Idea 2: one adder for add and subtract

Since $A - B = A + (\text{NOT } B) + 1$, subtraction is an addition with two changes: flip $B$, and add 1.

Define one internal signal that is 1 only for SUB (code 11):

$$
sub = S_1 \cdot S_0
$$

An XOR gate works as a **controllable inverter**:

| $b$ | $sub$ | $b' = b \oplus sub$ | Effect |
| --- | --- | --- | --- |
| 0 | 0 | 0 | passes $b$ |
| 1 | 0 | 1 | passes $b$ |
| 0 | 1 | 1 | flips $b$ |
| 1 | 1 | 0 | flips $b$ |

So each bit of $B$ goes through an XOR with $sub$, and $sub$ also feeds the carry-in: $c_0 = sub$. One wire does both jobs.

```mermaid
flowchart LR
    A["A (4 bits)"] --> ADD["One 4-bit adder"]
    A --> AND["4 AND gates"]
    A --> OR["4 OR gates"]
    B["B (4 bits)"] --> AND
    B --> OR
    B --> XOR["4 XOR gates: B XOR sub"]
    S["Control S1 S0"] --> SUB["sub = S1 AND S0"]
    SUB --> XOR
    SUB -->|"carry-in c0"| ADD
    XOR --> ADD
    AND -->|"mux input 00"| MUX["Four 4-to-1 muxes"]
    OR -->|"mux input 01"| MUX
    ADD -->|"mux inputs 10 and 11"| MUX
    S -->|"select"| MUX
    MUX --> R["Result R"]
    R --> Z["Z: 4-input NOR"]
    ADD -->|"c3 and c4"| CV["C and V logic"]
    S -->|"S1"| CV
```

#### Idea 3: zero and overflow flags

A **flag** is a single output bit that reports a fact about the result. Gates produce flags directly from the adder and result wires.

**Zero flag $Z$** is 1 only when every result bit is 0. That is a 4-input NOR:

$$
Z = \overline{R_3 + R_2 + R_1 + R_0}
$$

**Overflow flag $V$** is 1 when the true signed answer does not fit in $-8 \ldots 7$. Call the carry into the top bit $c_3$ and the carry out of it $c_4$. Check the top column, using the bit $b'_3$ that actually enters the adder:

| $a_3, b'_3$ | What $c_4$ is | Overflow happens when | Meaning |
| --- | --- | --- | --- |
| 0, 0 | 0 | $c_3 = 1$ | two non-negatives give a negative |
| 1, 1 | 1 | $c_3 = 0$ | two negatives give a non-negative |
| different | equals $c_3$ | never | opposite signs always fit |

In every row, overflow happens exactly when $c_3$ and $c_4$ differ.

We also output the **carry flag $C$**, taken from $c_4$. Carry and overflow mean nothing for AND and OR, but the adder is still producing carries then. In this design we force both flags to 0 unless $S_1 = 1$:

$$
V = S_1 \cdot (c_3 \oplus c_4) \qquad C = S_1 \cdot c_4
$$

#### Worked example: $5 - 3$

**Example:** $A = 0101$, $B = 0011$, $S_1S_0 = 11$.

**Step 1, decode the control.** $sub = 1 \cdot 1 = 1$. *Why first:* it determines what the adder receives.

**Step 2, prepare $B$.** $b' = 0011 \oplus 1111 = 1100$ and $c_0 = 1$. *Why:* together these supply $-3$.

**Step 3, ripple from bit 0 upward.** *Why this order:* each column needs the carry from the one below.

| Bit $i$ | $a_i$ | $b'_i$ | $c_i$ | Sum bit | $c_{i+1}$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |

**Step 4, select.** The AND gates are producing 0001 and the OR gates 0111 at the same moment. The muxes ignore both and pass input 11, the adder.

**Step 5, read the flags.** $c_3 = 1$ and $c_4 = 1$.

**Output:** $R = 0010$ (that is, 2), $Z = 0$, $V = 1 \cdot (1 \oplus 1) = 0$, $C = 1$.

The carry-out is 1 and yet nothing is wrong: **carry-out is not signed overflow**. For subtraction in this design, $C = 1$ means that, reading $A$ and $B$ as unsigned, no borrow was needed ($A \ge B$).

**Misconception: "subtraction needs a separate subtractor."** The trace used the ordinary adder. The only extra hardware is four XOR gates, one AND gate for $sub$, and a wire to $c_0$.

**Misconception: "software works out the flags after the result appears."** $Z$, $V$ and $C$ are gate outputs wired to the adder and result lines. They become valid as the signals pass through, with no extra instruction. Software can only *read* them.

### Faded Example

> [!question] Fill in the blanks  
> $A = 0110$ (6), $B = 0101$ (5), $S_1S_0 = 10$.
>
> 1. $sub =$ ____ , so $b' =$ ____ and $c_0 =$ ____
> 2. Complete the trace:
>
| Bit $i$ | $a_i$ | $b'_i$ | $c_i$ | Sum bit | $c_{i+1}$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | ____ | ____ |
| 2 | 1 | 1 | ____ | ____ | ____ |
| 3 | 0 | 0 | ____ | ____ | ____ |
>
> 3. $R =$ ____ , $Z =$ ____ , $V =$ ____ , $C =$ ____
> 4. Is $R$ the true value of $6 + 5$?

> [!check]- Answer & Why
>
> 1. $sub = 1 \cdot 0 = 0$, so $b' = 0101$ (unchanged) and $c_0 = 0$.
> 2. Bit 1: sum 1, carry 0. Bit 2: carry-in 0, sum 0, carry 1. Bit 3: carry-in 1, sum 1, carry 0.
> 3. $R = 1011$, $Z = 0$, $V = 1 \cdot (1 \oplus 0) = 1$, $C = 0$.
> 4. No. Read as signed, 1011 is $-5$. The true answer, 11, exceeds 7, and $V = 1$ reports this. Read as *unsigned*, 1011 is 11 and is correct, which matches $C = 0$.

### Boundary Conditions & Failure Modes

**The hardware does not know whether your numbers are signed.** $1111 + 0001 = 0000$ gives $C = 1$, $V = 0$. As unsigned ($15 + 1$) the result is wrong. As signed ($-1 + 1$) it is right. Use $C$ for unsigned range and $V$ for signed range.

**$Z$ describes the 4 bits, not the true mathematical answer.** $1000 + 1000$ gives $R = 0000$, so $Z = 1$, although $-8 + (-8) = -16$. Here $V = 1$ warns you.

**$-8$ has no 4-bit positive partner.** $0 - (-8)$ gives $0000 + 0111 + 1 = 1000$, which still reads as $-8$. $V = 1$ is correct, since $+8$ does not fit.

**Unselected work still takes place, and the output takes time.** The result is trustworthy only after the slowest relevant path has finished changing. For SUB, that path runs through an XOR, the carry chain and a mux. $Z$ comes later still, after the NOR. A wider ripple-carry adder makes the critical path longer.

**Outside this unit's ALU:** multiply, divide and floating point (numbers with a movable decimal point, in binary form) need separate hardware, often taking more than one clock period. A 2-bit code has no room for more than four operations.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Predict result and flags  
> Give $R$, $Z$, $V$ and $C$ for each:
>
> - (a) $A = 0011$, $B = 0011$, $S_1S_0 = 11$
> - (b) $A = 1000$, $B = 0001$, $S_1S_0 = 11$
> - (c) $A = 1000$, $B = 0001$, $S_1S_0 = 00$

> [!check]- Answer & Why
>
| Case | Adder or gate work | $R$ | $Z$ | $V$ | $C$ |
| --- | --- | --- | --- | --- | --- |
| (a) | $0011 + 1100 + 1$ | 0000 | 1 | 0 | 1 |
| (b) | $1000 + 1110 + 1$ | 0111 | 0 | 1 | 1 |
| (c) | $1000$ AND $0001$ | 0000 | 1 | 0 | 0 |
>
> (a) Equal inputs subtract to zero; $c_3 = c_4 = 1$, so no overflow.  
> (b) $-8 - 1 = -9$ does not fit; $c_3 = 0$ and $c_4 = 1$ differ.  
> (c) $S_1 = 0$ forces $V$ and $C$ to 0. $Z$ still works, because it looks at $R$.

> [!question] 2. Design: a new encoding  
> A teammate wants 00 = ADD, 01 = SUB, 10 = AND, 11 = OR. Using the same adder, write $sub$, the mux wiring, $V$ and $C$.

> [!check]- Answer & Why
>
> - $sub = \overline{S_1} \cdot S_0$, feeding both the XOR gates and $c_0$.
> - Mux inputs 00 and 01 take the adder, 10 takes AND, 11 takes OR.
> - $V = \overline{S_1} \cdot (c_3 \oplus c_4)$ and $C = \overline{S_1} \cdot c_4$.
>
> "Arithmetic" is now signalled by $S_1 = 0$. The datapath parts stay the same; only the control logic and mux wiring change.

> [!question] 3. Transfer: signed "less than"  
> You want to know whether $A < B$ for signed values. A classmate says: "Run SUB and look at $R_3$, the sign bit of $A - B$." Find a failing case and repair the rule with one gate.

> [!check]- Answer & Why  
> Case (b) fails: $-8 < 1$ is true, but $R = 0111$ has $R_3 = 0$. Overflow has flipped the sign bit.
>
> The repair is $LT = R_3 \oplus V$. With no overflow ($V = 0$), trust the sign bit. With overflow ($V = 1$), invert it. For case (b), $0 \oplus 1 = 1$, which is correct.

### Retention Anchors

**Key Points**

- **Several operations, same inputs:** compute the candidates and let a mux choose.
- **Subtract:** flip $B$ with XOR and put 1 into $c_0$, both driven by $sub$.
- **Predicting any code:** decode control → prepare $B'$ and $c_0$ → ripple → select $R$ → flags.
- **Invariants:** $Z$ comes from $R$; $V = S_1(c_3 \oplus c_4)$; $C = S_1 c_4$ (for the original encoding).

**Common error traps**

- Flipping $B$ but forgetting the $+1$ gives an answer one too small.
- Treating carry-out as signed overflow.
- Judging overflow for SUB from the sign of $B$ instead of $b'$.
- Reporting adder carries during AND or OR.

**Next Steps:** this ALU forgets its answer as soon as its inputs change. The next chapter begins with how a circuit can remember a bit.
