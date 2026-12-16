## Multiplexers and Decoders: Choosing with Bits

### Advance Organizer

**Where you are.** Chapter 2 builds the parts that later combine into a processor's arithmetic-and-logic unit (ALU), the block that does arithmetic and logic on bit patterns. This unit builds two of the simplest parts, and almost every larger circuit uses them.

**Two refreshers.**

- *From ch01.it03:* any truth table becomes a circuit by writing one AND term (a minterm) for every row whose output is 1, then OR-ing those terms together.
- *From ch00.it03:* $n$ bits make $2^n$ patterns, so naming $N$ different things takes $\lceil \log_2 N \rceil$ bits.

**The problem this unit solves.** Circuits often have several candidate values on several wires, but only one is wanted at a time. Likewise, a binary number often has to point at exactly one of several places. Two parts handle these jobs:

| New term | Plain meaning |
| --- | --- |
| **multiplexer** (mux) | A circuit that copies one of several *data inputs* to a single output |
| **select lines** | The control inputs of a mux. Their bit pattern, read as a number, says which data input to copy |
| **decoder** | A circuit that turns a binary number into a "pointer": exactly one output wire is 1 and the rest are 0 |

**Notation used here.** A bar over a letter means NOT. Letters written side by side mean AND. A $+$ means OR. Bit numbering follows the usual convention: $S_1$ is the most significant bit and $S_0$ the least significant bit.

> [!question] Entry Prediction  
> A box has four data inputs, $D_0, D_1, D_2, D_3$ (think of them as four sensor wires), and two select lines, $S_1 S_0$. Its single output $Y$ is a copy of exactly one sensor, the one whose index equals the binary number on $S_1 S_0$.
>
> The current values are $D_0 = 0,\ D_1 = 1,\ D_2 = 0,\ D_3 = 1$ and $S_1 S_0 = 10$.
>
> 1. Predict $Y$ and write down your reasoning in one sentence.
> 2. A second box has **8** data inputs. How many select lines does it need?

> [!check]- Answer & Why
>
> 1. **$Y = 0$.** The pattern $10$ is binary for 2, so the box copies $D_2$, which is 0. Two tempting wrong answers both give 1: reading the select bits backwards ($01 \to D_1$), or thinking the output combines the sensors (for example, "some sensor is 1"). The select number *chooses* one input. It does not blend them.
> 2. **3 select lines.** Naming 8 inputs needs $\lceil \log_2 8 \rceil = 3$ bits, because $2^3 = 8$. Select lines always follow this rule: $n$ select lines can point at $2^n$ data inputs.

### Concrete-to-Abstract Model

#### Step 1: A concrete case (4 sensor bits, 1 wire)

A building has four door/window sensors: $D_0$ front door, $D_1$ back door, $D_2$ window, $D_3$ garage. A bit is 1 when that sensor is open. A single display wire $Y$ shows one sensor at a time, and a 2-bit number on $S_1 S_0$ picks which one. This is a **4-to-1 multiplexer**.

| $S_1$ | $S_0$ | select number | $Y$ |
| --- | --- | --- | --- |
| 0 | 0 | 0 | $D_0$ |
| 0 | 1 | 1 | $D_1$ |
| 1 | 0 | 2 | $D_2$ |
| 1 | 1 | 3 | $D_3$ |

This is a compressed truth table. The full one has 6 inputs ($D_3 D_2 D_1 D_0 S_1 S_0$), so 64 rows. In every row where $S_1 S_0 = 10$, the output equals $D_2$, so one line summarizes 16 rows.

#### Step 2: Structure (how the choice is built from gates)

Apply sum-of-products thinking to the compressed table. Each select pattern gets one AND term, and the terms are OR-ed together:

$$
Y = \overline{S_1}\,\overline{S_0}\,D_0 \;+\; \overline{S_1}\,S_0\,D_1 \;+\; S_1\,\overline{S_0}\,D_2 \;+\; S_1\,S_0\,D_3
$$

```mermaid
flowchart LR
  S1["S1"] --> N1["NOT S1"]
  S0["S0"] --> N0["NOT S0"]
  N1 --> A0["AND3: passes D0 when S1S0 = 00"]
  N0 --> A0
  D0["D0"] --> A0
  N1 --> A1["AND3: passes D1 when S1S0 = 01"]
  S0 --> A1
  D1["D1"] --> A1
  S1 --> A2["AND3: passes D2 when S1S0 = 10"]
  N0 --> A2
  D2["D2"] --> A2
  S1 --> A3["AND3: passes D3 when S1S0 = 11"]
  S0 --> A3
  D3["D3"] --> A3
  A0 --> O["OR4"]
  A1 --> O
  A2 --> O
  A3 --> O
  O --> Y["Y"]
```

**Why this works.** For any select pattern, exactly one AND gate has all of its select literals equal to 1, so only that gate is "listening" to its data input. Every other gate contains a select literal that is 0, so its output is forced to 0 regardless of its data bit. The final OR therefore sees one live value and three 0s, and passes the live value through.

#### Step 3: Pull out the pointer part (the decoder)

Each AND gate above needed to recognize one select pattern. A **decoder** is exactly that recognizing part, separated from the data. A 2-to-4 decoder has input bits $A_1 A_0$ and four outputs:

| $A_1$ | $A_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

Each output column has a single 1, so by sum-of-products each output is *one minterm*: $Y_0 = \overline{A_1}\,\overline{A_0}$, $Y_1 = \overline{A_1}A_0$, $Y_2 = A_1\overline{A_0}$, $Y_3 = A_1A_0$.

#### Step 4: The invariant and the boundary

> **Invariant.** A mux with $n$ select lines has $2^n$ data inputs, and its output *always equals the one data input whose index is the select number*. A decoder with $n$ inputs has $2^n$ outputs, and *exactly one* is 1: the output whose index is the input number.
>
> **Link.** A mux is a decoder (to pick the pattern), then an AND with each data bit, then an OR.
>
> **Boundary.** A mux only picks among values that already exist on its input wires. It cannot make a new value, and it does not stop the circuits that produce the unpicked values from computing (see the misconception repair below).

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Design a 2-to-1 mux from its truth table

**Goal:** one select line $S$ chooses between $D_0$ (when $S=0$) and $D_1$ (when $S=1$).

**Step 1: write the full truth table** (3 inputs give 8 rows). In each row, copy the input that $S$ points to.

| $S$ | $D_1$ | $D_0$ | $Y$ | Reason |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | $S=0$, copy $D_0 = 0$ |
| 0 | 0 | 1 | **1** | copy $D_0 = 1$ |
| 0 | 1 | 0 | 0 | copy $D_0 = 0$ ($D_1$ ignored) |
| 0 | 1 | 1 | **1** | copy $D_0 = 1$ |
| 1 | 0 | 0 | 0 | $S=1$, copy $D_1 = 0$ |
| 1 | 0 | 1 | 0 | copy $D_1 = 0$ ($D_0$ ignored) |
| 1 | 1 | 0 | **1** | copy $D_1 = 1$ |
| 1 | 1 | 1 | **1** | copy $D_1 = 1$ |

**Step 2: write one minterm per row with output 1** (this is the ch01.it03 recipe):

$$
Y = \overline{S}\,\overline{D_1}\,D_0 + \overline{S}\,D_1\,D_0 + S\,D_1\,\overline{D_0} + S\,D_1\,D_0
$$

**Step 3: simplify with the combining law.** The first two terms differ only in $D_1$, and so do the last two differ only in $D_0$:

$$
\overline{S}D_0(\overline{D_1}+D_1) + S D_1(\overline{D_0}+D_0) = \overline{S}\,D_0 + S\,D_1
$$

**Step 4: read the circuit.** One NOT gate, two AND gates, one OR gate. When $S=0$ the term $S D_1$ is forced to 0 and $\overline{S}D_0$ passes $D_0$. When $S=1$ the roles swap. This is the same "one AND gate listens" mechanism as in the 4-to-1 mux, with one select line.

#### Worked Example 2: Trace a 3-to-8 decoder

A decoder with three inputs $A_2 A_1 A_0$ has $2^3 = 8$ outputs, $Y_0 \ldots Y_7$. Input $A_2A_1A_0 = 110$.

1. Read the input as a number: $1\cdot4 + 1\cdot2 + 0\cdot1 = 6$.
2. Output $Y_6$ is the only one that goes high.
3. Its equation is the minterm for pattern 110: $Y_6 = A_2\,A_1\,\overline{A_0}$. Check: $1 \cdot 1 \cdot \overline{0} = 1$. ✓
4. Another output, say $Y_2 = \overline{A_2}A_1\overline{A_0}$, contains $\overline{A_2} = \overline{1} = 0$, so it is 0.

#### Faded Example A: Mux trace table (watch what stops mattering)

A 4-to-1 mux. Step 1 is done for you. Fill in $Y$ for steps 2-5, and note which data input is being copied.

| Step | $S_1 S_0$ | $D_3 D_2 D_1 D_0$ | Copied input | $Y$ |
| --- | --- | --- | --- | --- |
| 1 | 00 | 1 0 0 1 | $D_0$ | 1 |
| 2 | 01 | 1 0 0 1 | ? | ? |
| 3 | 01 | 1 **1** 0 1 ($D_2$ changes 0→1) | ? | ? |
| 4 | 10 | 1 1 0 1 | ? | ? |
| 5 | 10 | 1 1 0 **0** ($D_0$ changes 1→0) | ? | ? |

> [!question] Faded Step  
> Complete steps 2-5. Then state in one sentence what happened to $Y$ in steps 3 and 5, and why.

> [!check]- Answer & Why
>
| Step | Copied input | $Y$ |
| --- | --- | --- |
| 2 | $D_1$ | 0 |
| 3 | $D_1$ | 0 |
| 4 | $D_2$ | 1 |
| 5 | $D_2$ | 1 |
>
> In steps 3 and 5, $Y$ did not change even though a data input changed. In both cases the changed input was *not* the selected one. Its AND gate contains a 0 select literal, so that gate outputs 0 whatever its data bit does. Only the selected input's AND gate passes its data bit to the OR.

#### Faded Example B: One decoder output, from the truth table

For the 3-to-8 decoder in Worked Example 2, you now do the next case.

> [!question] Faded Step
>
> 1. Write the equation for $Y_5$ (as a minterm of $A_2 A_1 A_0$).
> 2. For input $A_2A_1A_0 = 101$, evaluate $Y_5$ and $Y_6$.
> 3. Which single literal inside $Y_6$ forces it to 0 for this input?

> [!check]- Answer & Why
>
> 1. Index 5 is binary 101, so $Y_5 = A_2\,\overline{A_1}\,A_0$.
> 2. $Y_5 = 1\cdot\overline{0}\cdot1 = 1$. $Y_6 = A_2A_1\overline{A_0} = 1\cdot0\cdot\overline{1} = 0$.
> 3. Either $A_1 = 0$ or $\overline{A_0} = 0$ would force it. Both are 0 here. The general reason: two different outputs belong to two different bit patterns, so at least one bit position differs. That position puts a bit in one minterm and its complement in the other, and for any given input one of them is 0.

#### Misconception Repair 1: "A mux is like an if statement that skips the unchosen input"

In C-like code, you read this as only one branch running:

```c
if (s == 0) y = x & z;   // only runs when s is 0
else        y = x | z;   // only runs when s is 1
```

Hardware is different. A mux has no "skip" mechanism. The gates that produce *both* candidate values are physical parts, and they keep computing on every input change.

```mermaid
flowchart LR
  X["X = 1"] --> G1["AND gate"]
  Z["Z = 0"] --> G1
  X --> G2["OR gate"]
  Z --> G2
  G1 -->|"0 (D0)"| M["2-to-1 mux"]
  G2 -->|"1 (D1), still computed"| M
  S["S = 0"] --> M
  M --> Y["Y = 0"]
```

With $X=1,\ Z=0,\ S=0$: the AND gate outputs 0, the OR gate outputs 1, and the mux copies the AND result. The OR gate's 1 exists on a real wire and is never connected to $Y$. The mux selected a value, but it did not prevent the other value from being computed. A mux also cannot *combine* values. If you want "$D_0$ OR $D_1$," you need an OR gate, because a mux only picks.

**Boundary:** treating the mux like an `if` is fine for predicting the *output value*. It fails when you reason about what the circuit *does*: every branch's logic is present and active.

#### Misconception Repair 2: "A decoder can raise several outputs at once"

Look back at the 2-to-4 table. Each output equals a *different minterm* of the same inputs. For any two minterms, there is at least one input bit where one has the bit and the other has its complement, so when that bit is 1 or 0, one of the two outputs is forced to 0. Two outputs can never be 1 together.

**Boundary:** if you wire several decoder outputs into an OR gate, that OR *can* be 1 when any of its inputs is 1. That is not the decoder raising several outputs. It is a new circuit built on top, and it is exactly sum-of-products: decoder outputs are the minterms, and the OR collects the rows whose output should be 1. Any truth table can be built as a decoder plus one OR gate.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why a mux output copies only one data input even though the AND-OR circuit inside it receives all of them. Then explain why a decoder never has two outputs high. Use "select literal" or "minterm" in your answer.

> [!check]- Answer & Why  
> **Mux:** each data input is ANDed with a minterm of the select lines. For any select pattern, exactly one of those minterms is 1 and the rest contain a 0 literal, so the other AND gates output 0. The final OR then sees one live value and zeros, so $Y$ equals the live value.
>
> **Decoder:** its outputs are different minterms of the same inputs. Any two differ in at least one bit position, where one contains the bit and the other its complement. For a given input one of them is 0, so no two outputs are 1 together. The two answers share one cause: different minterms cannot be true at the same time.

> [!question] Exit Check 2: Transfer to memory addresses  
> A byte-addressable memory is built from four equal chips holding 16 KiB each, for 64 KiB in total. Addresses are 16 bits. The **top two address bits** must pick the chip, and the lower bits address a byte inside the chip.
>
> 1. How many low bits address a byte *inside* one chip? Which decoder picks the chip?
> 2. Address $\texttt{0xB2C4}$ is requested. Which chip's decoder output goes high?
> 3. Each chip outputs one data byte. To read the chosen chip's byte, you need a mux per data bit, with the same two address bits as select lines. How many 4-to-1 muxes are needed for the whole byte?

> [!check]- Answer & Why
>
> 1. $16\ \text{KiB} = 2^{14}$ bytes, so **14 low bits** address inside a chip. Splitting off the high 2 bits leaves 16 - 2 = 14, which matches. A **2-to-4 decoder** takes the top two address bits as inputs.
> 2. The leading hex digit B is 1011 in binary, so the top two bits are $10 = 2$. Output **$Y_2$** goes high, selecting chip 2 (addresses $\texttt{0x8000}$-$\texttt{0xBFFF}$). $\texttt{0xB2C4}$ lies in that range. ✓
> 3. **8 muxes**, one per data bit, each a 4-to-1 mux with $S_1 S_0$ = the top two address bits. Each mux picks that bit from the four chips' outputs, and all four chips' outputs exist on wires the whole time. The mux only chooses which one reaches the processor side.
>
> The decoder pointed *at* one chip, and the mux collected the answer *from* one chip.

> [!question] Exit Check 3: Unaided production  
> An 8-to-1 mux has data inputs $D_7 \ldots D_0 = 1\,1\,0\,0\,1\,0\,1\,0$ (that is, $D_7=1$ on the left down to $D_0=0$ on the right) and select lines $S_2 S_1 S_0 = 101$.
>
> 1. What is $Y$?
> 2. Written as sum-of-products, how many AND terms does this mux have, and how many inputs does each AND gate have?
> 3. Write the select-line part of the AND term that passes $D_5$.

> [!check]- Answer & Why
>
> 1. $101 = 5$, so $Y = D_5$. Reading $D_7 \ldots D_0$ from the left: $D_7=1,\ D_6=1,\ D_5=0,\ D_4=0,\ D_3=1,\ D_2=0,\ D_1=1,\ D_0=0$. So **$Y = 0$**.
> 2. **8 AND terms**, one per data input. Each has **4 inputs**: 3 select literals plus 1 data bit.
> 3. $S_2\,\overline{S_1}\,S_0$ (index 5 is binary 101), so the full term is $S_2\,\overline{S_1}\,S_0\,D_5$. This is the same minterm as the 3-to-8 decoder output $Y_5$ from Faded Example B, ANDed with $D_5$.

### Retention Anchors

**Core primitives**

- **Mux:** $n$ select lines choose one of $2^n$ data inputs, and $Y$ equals the data input at the select number's index.
- **Decoder:** $n$ input bits drive $2^n$ outputs, and exactly one is 1, at the input number's index.
- **Select lines** are read as a binary number (most significant bit first, as in all earlier units). $N$ items need $\lceil\log_2 N\rceil$ of them.

**Causal edges**

- Select pattern → exactly one minterm is 1 → exactly one AND gate listens → the OR passes that value.
- Every decoder output is a distinct minterm → two outputs can never be 1 together.
- Mux = decoder (pick the pattern) + AND with each data bit + OR. This is sum-of-products from ch01.it03, with data bits added to the AND terms.

**Boundary conditions**

- A mux picks among values that already exist. It cannot combine values, and it does not stop the circuits producing the unpicked values from computing.
- A decoder outputs exactly one 1 on its own. Several outputs can reach 1 together only if a *later* gate (such as an OR) combines them.
- If a design has only $N$ sources where $N$ is not a power of two, the leftover data inputs are don't-cares (for example, 3 sensors on a 4-to-1 mux can leave $D_3$ tied to 0).

**Next:** ch02.it02 starts doing arithmetic on bits using gates like these.
