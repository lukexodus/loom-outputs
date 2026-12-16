## Tracing Gate Networks: XOR, NAND, NOR

### Advance Organizer

**Goal:** Given a drawn network of gates, produce its complete truth table by labeling every internal wire for every input row. Along the way you meet three new gates: **NAND**, **NOR**, and **XOR**.

**Refresher (from the first three gates):** AND outputs 1 only when both inputs are 1. OR outputs 1 when at least one input is 1. NOT flips a single input. A **truth table** lists every input pattern and the output for each.

**Refresher (from state and trace tables):** A trace table records values in labeled columns, row by row. Here the columns are *wires* and the rows are *input choices*.

**When to use this procedure:** Any time you have a drawing of gates and need to know what it does. A **network** is gates joined by **wires**. An **internal wire** is a wire between two gates, and it is neither an input nor the final output.

*Verification note: everything here is standard textbook definition. No web search was needed and nothing is marked uncertain.*

> [!question] Entry Prediction  
> A hallway has a light and a switch at each end. With both switches in the "0" position the light is off. Moving *either* switch alone turns the light on. Predict the light for all four positions (switch 1, switch 2): (0,0), (0,1), (1,0), (1,1). Pay special attention to (1,1).
>
> > [!check]- Answer & Why  
> > (0,0) off, (0,1) on, (1,0) on, **(1,1) off**. Starting from (0,1), the light is on. Moving switch 1 as well toggles the light again, so it goes off. Each switch flip toggles the light once, and two flips cancel. The light is on exactly when the two switches *differ*. This is the **XOR** gate, and it is the anchor for this unit.

### Conceptual Why + Worked Example

#### Three new gates

Each is described by its table. Read every column as a function of the two inputs on the left.

| A | B | NAND | NOR | XOR |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 |

- **NAND** is "AND, then NOT". It outputs 0 only when both inputs are 1.
- **NOR** is "OR, then NOT". It outputs 1 only when both inputs are 0.
- **XOR** outputs 1 when the inputs *differ*. It is the hallway light.

The bitwise XOR you will meet in the x86 course is this gate applied to each bit position separately.

#### Why tracing works

A gate's output is fully decided by its current inputs, so its output can only be *written down* once its inputs are known. That is the only ordering rule: **fill a wire's column after the columns of the wires feeding it.** It is a rule about our paperwork, not about when the hardware acts.

#### The method

1. Name every wire: inputs, each gate's output, and the final output.
2. List all input rows. $n$ input bits give $2^n$ rows, so two inputs give 4.
3. Make one column per wire, with each gate's input columns to its left.
4. Fill each column using that gate's rule.
5. The final-output column, read against the input columns, is the network's truth table.

#### Worked example

The network below has two inputs, A and B, and three gates:

- **Gate 1 (OR)** takes A and B. Its output wire is `w1`.
- **Gate 2 (NAND)** takes A and B. Its output wire is `w2`.
- **Gate 3 (AND)** takes `w1` and `w2`. Its output wire is `out`.

```mermaid
graph LR
  A((A)) --> G1[OR]
  B((B)) --> G1
  A --> G2[NAND]
  B --> G2
  G1 -->|w1| G3[AND]
  G2 -->|w2| G3
  G3 -->|out| Y((out))
```

Trace each column in order (`w1` and `w2` first, since `out` needs them):

| A | B | w1 (OR of A, B) | w2 (NAND of A, B) | out (AND of w1, w2) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | **0** |
| 0 | 1 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 0 | **0** |

The `out` column is 0, 1, 1, 0, which is the XOR column from the table above.

**Why it works:** `w1` is 1 when "at least one input is on". `w2` is 1 when "not both are on". `out` needs *both* statements true, which means exactly one input is on. In the row (1,1), `w2` drops to 0 and vetoes the output.

#### Two misconceptions, refuted

**Misconception 1: "Gates take turns like program statements, so gates not yet reached sit idle."**  
In a program, a loop runs one statement after another. In a circuit, *every* gate is wired up and responding to its inputs all the time. The left-to-right filling order above is only our bookkeeping order, because we can't write a value we haven't computed. Also, in the trace table from earlier, rows were *moments in time*. Here, rows are *different input choices*, with no time passing between them.

**Misconception 2: "NAND is the same as ANDing the two inverted inputs."**  
Test it with a table. Flip each input first, then AND:

| A | B | NOT A | NOT B | AND of those | NAND of A, B |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |

The two right-hand columns disagree in rows 2 and 3. NAND inverts the *output* of an AND. Inverting the inputs is a different network, and its column (1, 0, 0, 0) happens to be the NOR column.

### Faded Example

The network below uses different gates:

- **Gate 1 (NOR)** takes A and B. Its output wire is `w1`.
- **Gate 2 (AND)** takes A and B. Its output wire is `w2`.
- **Gate 3 (NOR)** takes `w1` and `w2`. Its output wire is `out`.

Row 1 is done. Fill in rows 2, 3, and 4.

| A | B | w1 (NOR of A, B) | w2 (AND of A, B) | out (NOR of w1, w2) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | ? | ? | ? |
| 1 | 0 | ? | ? | ? |
| 1 | 1 | ? | ? | ? |

> [!question] Fill the missing cells, then name the gate this network behaves like.
>
> > [!check]- Answer & Why
> >
> > | A | B | w1 | w2 | out |
> > | --- | --- | --- | --- | --- |
> > | 0 | 1 | 0 | 0 | **1** |
> > | 1 | 0 | 0 | 0 | **1** |
> > | 1 | 1 | 0 | 1 | **0** |
> >
> > The output column 0, 1, 1, 0 is **XOR** again. `w1` is 1 when both inputs are off. `w2` is 1 when both inputs are on. The final NOR outputs 1 only when *neither* of those happened, so the inputs must differ. This is a different drawing from the worked example with the same truth table, so a truth table says what a network does, not how it is built.

### Boundary Conditions & Failure Modes

- **Wires that loop back.** The method needs every gate's inputs to be computable from the circuit's inputs and earlier gates. If a wire feeds back into an earlier gate, there is no valid column order. You would need the output to fill in its own input. Such circuits exist, and they are the basis of memory, but they need a different tracing method, which comes later.
- **Wrong column order.** If you compute `out` before `w1`, you will be guessing. The fix is to check that every gate's input columns are to its left.
- **Row explosion.** Three inputs give 8 rows and four inputs give 16, because $2^n$ doubles with each added input. The method still works but needs care and a systematic row order (count up in binary).
- **Time is ignored.** The table gives the *settled* result once the wires have stopped changing. Real gates take a tiny but nonzero time to react, and a later unit covers what that does. Tracing predicts the final values, not the in-between flicker.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A network has three inputs A, B, C and two gates:
>
> - **Gate 1 (XOR)** takes A and B. Its output wire is `w1`.
> - **Gate 2 (XOR)** takes `w1` and C. Its output wire is `out`.
>
> Write out the full 8-row trace table with columns A, B, C, `w1`, `out`.
>
> > [!check]- Answer & Why
> >
> > | A | B | C | w1 | out |
> > | --- | --- | --- | --- | --- |
> > | 0 | 0 | 0 | 0 | 0 |
> > | 0 | 0 | 1 | 0 | 1 |
> > | 0 | 1 | 0 | 1 | 1 |
> > | 0 | 1 | 1 | 1 | 0 |
> > | 1 | 0 | 0 | 1 | 1 |
> > | 1 | 0 | 1 | 1 | 0 |
> > | 1 | 1 | 0 | 0 | 0 |
> > | 1 | 1 | 1 | 0 | 1 |
> >
> > `w1` is computed first, since Gate 2 needs it. The output is 1 in exactly the rows with an *odd* number of 1s among A, B, C. Each XOR gate outputs 1 when its inputs differ, so a 1 on `w1` and a 0 on C (or the reverse) gives 1.

> [!question] Transfer  
> A staircase has three switches (bottom, middle, top), all wired into the network above. Starting from any switch positions, what happens to the light when you flip **exactly one** switch? Answer from your table, not from the hallway story.
>
> > [!check]- Answer & Why  
> > The light always toggles. Any two rows that differ in only one input bit have different `out` values. For example, row 000 (out 0) and row 001 (out 1), or row 011 (out 0) and row 111 (out 1). So any one person can flip the light from any switch, whatever the others are doing. This is why XOR chains are used for multi-switch lighting.

### Retention Anchors

**Decision triggers**

- Drawing of gates in front of you → build a trace table with one column per wire.
- Gate X's inputs not yet filled → fill *those* columns first.
- "Outputs 1 when inputs differ" → XOR. "Outputs 0 only when both are 1" → NAND. "Outputs 1 only when both are 0" → NOR.

**Invariants**

- Every gate is always active. Only our paperwork has an order.
- $n$ inputs give $2^n$ rows.
- The final column is the network's behavior. Different drawings can share one table.

**Error traps**

- Treating gates as sequential statements.
- Reading NAND as "invert, then AND". NAND is "AND, then invert".
- Applying this method to a network with a wire looping back.

Next unit: going the other direction, from a truth table to a circuit that produces it.
