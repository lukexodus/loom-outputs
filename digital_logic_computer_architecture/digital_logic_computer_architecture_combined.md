# Digital Logic & Computer Architecture

## Syllabus

### Pre-training: Bits, Addresses, Traces, and Time
- Counting with Switches: Binary Place Value
- Hexadecimal and Bytes
- Powers of Two and Bit Fields
- Memory as Numbered Bytes
- State and Trace Tables
- Time, Clock Rates, and Weighted Averages

### Boolean Logic: From Switches to Designed Circuits
- Switches, Signals, and the First Three Gates
- Tracing Gate Networks: XOR, NAND, NOR
- Truth Table to Circuit: Sum of Products
- Simplifying with Boolean Laws and De Morgan
- Karnaugh Maps and Don't-Cares

### Combinational Building Blocks and the ALU
- Multiplexers and Decoders: Choosing with Bits
- Half Adders and Full Adders
- Ripple-Carry Addition and Gate Delay
- Two's Complement: Negatives on the Same Wires
- Assembling an ALU

### Sequential Logic: Memory, Clocks, and State Machines
- Feedback and the SR Latch
- From Latches to the Clocked D Flip-Flop
- Registers and the Register File
- Setup, Hold, and the Fastest Safe Clock
- Finite State Machines: Specifying Behavior
- Synthesizing an FSM from Truth Tables
- Design Challenge: Specification to Verified Circuit

### The Single-Cycle Processor
- A Tiny Instruction Set as the Hardware Contract
- Instructions Are Bits: Fields and Decoding
- Datapath I: Fetch and Register Arithmetic
- Datapath II: Loads, Stores, and Branches
- The Control Unit Is a Truth Table
- Clock Period, CPI, and the Cost of One Long Cycle

### Pipelining, Data Hazards, and Forwarding
- Five Stages and Pipeline Registers
- Drawing Pipeline Diagrams
- Data Hazards: Reading Before the Write Lands
- Forwarding Around the Register File
- Load-Use Hazards, Interlocks, and Scheduling

### Control Hazards and Branch Prediction
- Control Hazards and Flushing
- Static Prediction and Earlier Resolution
- Dynamic Prediction with 1-Bit and 2-Bit Counters
- Branch Target Buffer and Effective CPI
- Integrated Trace: A Loop with Every Hazard

### Caches: Locality, Placement, and Misses
- The Speed Gap and Locality
- Blocks and Address Fields
- Tracing a Direct-Mapped Cache
- Set Associativity and Replacement
- Classifying Misses: Compulsory, Capacity, Conflict
- Writes: Write-Through, Write-Back, and Dirty Lines
- From Loop to Miss Pattern: Strides and Thrashing
- Average Access Time and Multi-Level Caches

### Virtual Memory, Page Walks, and the TLB
- Virtual Addresses, Frames, and Offsets
- Page Tables and Protection
- Multi-Level Tables and the Hardware Page Walk
- Page Faults and Demand Paging
- The TLB: A Cache for Translations
- Context Switches and Stale Translations
- One Load End to End: TLB, Walk, and Cache
- Capstone: Diagnosing a Memory-Access Trace

---

# Pre-training: Bits, Addresses, Traces, and Time

## Counting with Switches: Binary Place Value

## Counting with Switches: Binary Place Value

### Advance Organizer

**Goal:** Convert a number between ordinary decimal and a row of on/off switches, in both directions. Then predict how many different settings a row of switches allows, and what the biggest number is that it can show.

**Refresher you will use:** Division with a remainder. For example, $13 \div 2 = 6$ remainder $1$, because $2 \times 6 + 1 = 13$.

**New terms, defined now:**

- A **bit** is one switch with exactly two settings, off and on. We write off as `0` and on as `1`.
- A **bit pattern** is the row of 0s and 1s you get from a row of bits, such as `1101`.
- **Unsigned** means "no minus sign": we only count from 0 upward.

**When this procedure applies:** Any time a row of bits is being used to hold an ordinary counting number (0, 1, 2, ...). The last section explains when that is *not* the case.

> [!question] Entry Prediction  
> A friend says: "Four switches can count up to 16, since there are $2^4 = 16$ patterns." Two parts of that sentence sound related, but one of them is wrong. Before reading on, decide which part you trust and which you doubt. If `0000` is the number zero, what is the biggest number four switches can show?

> [!check]- Answer & Why  
> The number of **patterns** is 16, and that part is correct. But the patterns start counting at 0, and zero uses up one of them. So the numbers shown are 0 through 15, and the biggest is **15**, not 16. The mistake is confusing "how many patterns exist" with "what is the biggest value". They differ by exactly one because of the zero.

### Conceptual Why + Worked Example

#### Step 0: Decimal columns (what you already do)

When you read `305`, each column has a *weight*, and the weights grow by a factor of ten as you move left:

| Column | hundreds | tens | ones |
| --- | --- | --- | --- |
| Weight | 100 | 10 | 1 |
| Digit | 3 | 0 | 5 |
| Adds | 300 | 0 | 5 |

The value is the sum of the "adds" row: $300 + 0 + 5 = 305$. Each column holds a digit from 0 to 9, which is ten choices, so each step left is worth ten times more.

A switch has only **two** choices, so each step left is worth **two** times more. That is the entire idea of binary place value. The weights are $1, 2, 4, 8, 16, \dots$

#### Why the weights *must* double

Suppose you build up a bank one switch at a time:

- Only the weight-1 switch: you can make 0 or 1. That covers 0 to 1.
- Add a weight-2 switch: you can now make 0, 1, 2, 3. That covers 0 to 3.
- Add a weight-4 switch: you can now make 0 to 7.
- Add a weight-8 switch: you can now make 0 to 15.

Each new weight is exactly **one more than the total of all the earlier weights** ($1+2+4 = 7$, so the next weight is $8$). A smaller weight would leave a gap (some number unreachable). A larger one would leave a hole. Doubling is the only choice that covers every number once, with no gaps and no repeats.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 210" width="480" role="img" aria-label="(svg_diagram) Four switches with weights 8, 4, 2, 1 set to 1, 1, 0, 1 contribute 8, 4, 0, 1, which sum to 13">  
<title>(svg_diagram) Switch bank 1101: weights, settings, contributions</title>  
<g font-family="sans-serif" font-size="15" fill="currentColor" stroke="none">  
<text x="8" y="38">weight</text>  
<text x="8" y="82">setting</text>  
<text x="8" y="140">adds</text>  
<g text-anchor="middle">  
<text x="160" y="38">8</text><text x="250" y="38">4</text><text x="340" y="38">2</text><text x="430" y="38">1</text>  
<text x="160" y="84" font-size="22">1</text><text x="250" y="84" font-size="22">1</text><text x="340" y="84" font-size="22">0</text><text x="430" y="84" font-size="22">1</text>  
<text x="160" y="140">8</text><text x="250" y="140">4</text><text x="340" y="140">0</text><text x="430" y="140">1</text>  
<text x="295" y="190" font-size="17">8 + 4 + 0 + 1 = 13</text>  
</g>  
</g>  
<g stroke="currentColor" stroke-width="2">  
<rect x="125" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
<rect x="215" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
<rect x="305" y="52" width="70" height="40" fill="none" />  
<rect x="395" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
</g>  
</svg>

*The shaded boxes are switches that are on (1). Only those weights are added.*

#### Worked Example A: binary pattern → decimal

**Task:** What number does `10110` show?

1. **Write weights under the columns, starting from the right with 1.** The pattern has five bits, so the weights are $16, 8, 4, 2, 1$. *Why start from the right:* the right-hand column is the weight-1 column, just as ones are on the right in decimal.
2. **Line up the digits.**

| Weight | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- |
| Bit | 1 | 0 | 1 | 1 | 0 |
| Adds | 16 | 0 | 4 | 2 | 0 |

   *Why:* a switch that is on contributes its full weight; a switch that is off contributes nothing.
3. **Add the "adds" row:** $16 + 0 + 4 + 2 + 0 = 22$.

**Answer:** `10110` is 22 *when read as an unsigned counting number*.

#### Worked Example B: decimal → binary

**Task:** Show 13 on a bank of four switches (weights 8, 4, 2, 1).

1. **Start at the heaviest weight.** Does 8 fit into 13? Yes, $13 - 8 = 5$ left. Switch 8 is **on** (`1`). *Why:* every number from 8 to 15 needs the weight-8 switch, because the lighter switches only total $4+2+1 = 7$.
2. **Next weight, 4.** Does 4 fit into 5? Yes, $5 - 4 = 1$ left. Switch 4 is **on** (`1`).
3. **Next weight, 2.** Does 2 fit into 1? No. Switch 2 is **off** (`0`). Nothing is subtracted.
4. **Last weight, 1.** Does 1 fit into 1? Yes, $1 - 1 = 0$ left. Switch 1 is **on** (`1`).
5. **Check:** the remainder is 0, and the pattern is `1101`, matching the diagram above.

**Cross-check with division by 2** (using the refresher):

| Divide | Quotient | Remainder |
| --- | --- | --- |
| $13 \div 2$ | 6 | 1 |
| $6 \div 2$ | 3 | 0 |
| $3 \div 2$ | 1 | 1 |
| $1 \div 2$ | 0 | 1 |

Read the remainders **from bottom to top**: `1101`.

*Why this works:* the remainder of dividing by 2 says whether the weight-1 switch is on (an odd number needs it). The quotient is what is left for the columns to the left, each of which has been halved down by one step. The first remainder you get is the rightmost column, so the list comes out backwards and you read it from the bottom.

### How Many Patterns, and What Is the Biggest Value?

Each extra switch can be off or on. So every pattern you already had now appears **twice**: once with the new switch off, once with it on. Adding one switch doubles the patterns.

```mermaid
flowchart LR
  A["1 bit<br/>2 patterns<br/>values 0 to 1"] -->|"add a bit: x2"| B["2 bits<br/>4 patterns<br/>values 0 to 3"]
  B -->|"add a bit: x2"| C["3 bits<br/>8 patterns<br/>values 0 to 7"]
  C -->|"add a bit: x2"| D["4 bits<br/>16 patterns<br/>values 0 to 15"]
```

In general, with $n$ bits:

$$
\text{patterns} = 2^n \qquad\qquad \text{largest unsigned value} = 2^n - 1
$$

| Bits $n$ | Patterns $2^n$ | Largest value $2^n - 1$ |
| --- | --- | --- |
| 1 | 2 | 1 |
| 2 | 4 | 3 |
| 3 | 8 | 7 |
| 4 | 16 | 15 |
| 5 | 32 | 31 |
| 10 | 1024 | 1023 |

> [!warning] Misconception refuted: "$n$ bits count up to $2^n$"  
> The count of *patterns* is $2^n$. The biggest *value* is one less, $2^n - 1$, because the all-zeros pattern is used for the number 0. Check it with 2 bits: the patterns are `00, 01, 10, 11`, which show 0, 1, 2, 3. There are 4 patterns, but the number 4 never appears.

### Faded Example

**Task:** Show 37 on six switches (weights $32, 16, 8, 4, 2, 1$). Steps 1 and 2 are done for you. Finish the rest.

1. Does 32 fit into 37? Yes, $37 - 32 = 5$ left. Bit for weight 32 = `1`.
2. Does 16 fit into 5? No. Bit for weight 16 = `0`. Still 5 left.
3. Does 8 fit into 5? ___ Bit = ___. Left = ___.
4. Does 4 fit into the amount left? ___ Bit = ___. Left = ___.
5. Does 2 fit? ___ Bit = ___. Left = ___.
6. Does 1 fit? ___ Bit = ___. Left = ___.

Write the final six-bit pattern, then convert it back to decimal to check yourself.

> [!question] Your turn  
> Fill in steps 3 to 6, write the pattern, and verify it by adding the weights.

> [!check]- Answer & Why  
> 3. 8 does not fit into 5 → bit `0`, left 5.  
> 4. 4 fits into 5 → bit `1`, left $5 - 4 = 1$.  
> 5. 2 does not fit into 1 → bit `0`, left 1.  
> 6. 1 fits into 1 → bit `1`, left 0.
>
> Pattern: `100101`.  
> **Check:** $32 + 0 + 0 + 4 + 0 + 1 = 37$ ✓.
>
> *Why this is the right check:* converting back uses the *other* direction of the procedure, so an error in one direction will show up as a mismatch. Also, a final "left" of 0 tells you the switches were enough. A nonzero leftover would mean the number does not fit.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The number is too big for the switches (for example, 20 on four switches) | After the weight-1 step, the amount left is still not 0. | Stop. Four switches top out at 15, so you need a fifth switch (weight 16). |
| Leading zeros (`0101` vs `101`) | They look different but have the same value, 5. | Zeros on the left add nothing. They only show how many switches exist. |
| Weights written left-to-right as $1, 2, 4, 8$ | You get the wrong value. | In this unit's convention the weight-1 column is on the **right**. Always write the weights first, from the right. |
| Off-by-one: using $2^n$ as the biggest value | Off by one, as in the entry prediction. | The biggest value is $2^n - 1$. |
| Negative numbers or fractions | This procedure cannot show them. | It is *unsigned* only. Other ways of reading bit patterns exist and come in later units. |

> [!warning] Misconception refuted: "The pattern `1010` inherently means ten"  
> `1010` is only ten if we have *agreed* to read the row as an unsigned number with weights $8, 4, 2, 1$. That agreement is called an **encoding**: a rule that says what a pattern stands for. A control panel could instead treat `1010` as "lamps 1 and 3 are lit" or as a code for "kitchen". The switches are the same; the meaning changes with the rule. **A bit pattern has no meaning until an encoding is chosen.** Everything in this unit is one particular encoding, unsigned binary place value.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> No looking back at the examples.
>
> 1. Convert `101101` to decimal.
> 2. Convert 50 to binary using six switches.
> 3. You have 6 bits. How many patterns exist, and what is the biggest unsigned value?
> 4. You add 3 more switches to a bank of 4. How many patterns does the bigger bank have, and what is its biggest unsigned value?

> [!check]- Answer & Why
>
> 1. Weights $32, 16, 8, 4, 2, 1$ over `1 0 1 1 0 1` give $32 + 0 + 8 + 4 + 0 + 1 = $ **45**.
> 2. 32 fits (left 18) → `1`; 16 fits (left 2) → `1`; 8 does not → `0`; 4 does not → `0`; 2 fits (left 0) → `1`; 1 does not → `0`. Pattern **`110010`**. Check: $32 + 16 + 2 = 50$ ✓.
> 3. $2^6 = $ **64 patterns**; biggest value $64 - 1 = $ **63**.
> 4. Seven switches in total. Each added switch doubles the patterns, three times over: $16 \times 2 \times 2 \times 2 = 16 \times 8 = $ **128 patterns**, which equals $2^7$. The biggest value is $128 - 1 = $ **127**.
>
> *Why:* parts 1 and 2 test both directions. Parts 3 and 4 test the "patterns versus biggest value" distinction, which is the most common slip.

> [!question] Transfer problem (novel case)  
> A technician's panel has four switches, but its labels read **left to right** as $1, 2, 4, 8$ (the opposite of our convention). The switches are set to `1010`, reading left to right. What number does this panel show? Is it the same as `1010` read with our usual weights? What does this tell you about the pattern on its own?

> [!check]- Answer & Why  
> Left to right the weights are 1, 2, 4, 8, and the settings are on, off, on, off. So the panel shows $1 + 0 + 4 + 0 = $ **5**. With our usual weights (8, 4, 2, 1), the same `1010` is $8 + 0 + 2 + 0 = 10$. They are **not** the same. The same four physical switch settings produce different numbers under different weight labelings. This is why a bit pattern alone says nothing; you must also know the encoding (here, which column has which weight).

### Retention Anchors

**Decision triggers**

- Reading a pattern? → Write weights $\dots, 8, 4, 2, 1$ from the right, then add the weights above every `1`.
- Writing a number as bits? → Go heaviest weight to lightest, asking "does it fit?" and subtracting when it does. The leftover must end at 0.
- Asked "how many"? → Patterns are $2^n$. Largest value is $2^n - 1$.

**Invariants (always true in this unit)**

- Each weight is double the one on its right.
- Each new weight is one more than the sum of all lighter weights.
- Adding one bit doubles the number of patterns.

**Common error traps**

- Saying $n$ bits count to $2^n$ (off by one, because of zero).
- Reading the pattern with weights running left-to-right as $1, 2, 4, \dots$
- Believing `1010` "is" ten without any agreed encoding.
- Forgetting to check that the leftover reached 0.

**Next:** Long bit patterns are tedious to write and easy to misread. The next unit introduces a compact way to write them.

## Hexadecimal and Bytes

## Hexadecimal and Bytes

### Advance Organizer

Try reading this aloud, or copying it without a mistake:

`00000000010000000000000000001001`

The same 32 bits can be written as `0x00400009`. By the end of this unit you can switch between those two forms by eye, and name any single bit inside them.

**Goal.** You will be able to:

- translate between binary and hex four bits at a time, without working out the decimal value first
- say what a **byte** is
- name bit positions, including the **most** and **least significant bit**

**What you already have** (from *Counting with Switches*): each bit position, counting from the right, is worth 1, 2, 4, 8 and so on, a number's value is the sum of the positions holding a 1, and $n$ bits give $2^n$ different patterns.

**When to use this procedure.** Use it whenever a string of bits is too long to read comfortably, or when a tool shows you a value starting with `0x` and you need to know which bits are 1.

> [!question] Entry Prediction  
> **Hexadecimal** ("hex") is a way of writing numbers with sixteen digit symbols: `0` to `9`, then `A` to `F`. The label `0x` in front means "what follows is written in hex."
>
> Guess before reading on:
>
> 1. What amount is `0x10`?
> 2. One program is given `0xBC` and another is given binary `10111100`. Do the computers end up holding different things?
> 3. To write `10111100` in hex, must you first work out its decimal value?

> [!check]- Answer & Why
>
> 1. **Sixteen**, not ten. In hex, the second place from the right is worth 16, so `0x10` is one sixteen and zero ones.
> 2. **No.** Both describe the same amount, held as the same bits. Hex is a way for people to write them.
> 3. **No.** You can cut the bits into groups of four and replace each group with one symbol. The rest of this unit shows why that works.

### Conceptual Why + Worked Example

#### Why groups of exactly four?

Four bits give $2^4 = 16$ patterns. Hex has exactly 16 digit symbols. So every 4-bit pattern gets its own symbol, with none missing and none left over.

**A hex digit is a name for a group of 4 bits.**

| Hex | 4 bits | Amount | Hex | 4 bits | Amount |
| --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 0 | 8 | 1000 | 8 |
| 1 | 0001 | 1 | 9 | 1001 | 9 |
| 2 | 0010 | 2 | A | 1010 | 10 |
| 3 | 0011 | 3 | B | 1011 | 11 |
| 4 | 0100 | 4 | C | 1100 | 12 |
| 5 | 0101 | 5 | D | 1101 | 13 |
| 6 | 0110 | 6 | E | 1110 | 14 |
| 7 | 0111 | 7 | F | 1111 | 15 |

You can rebuild any row by adding the weights **8, 4, 2, 1**. For example, `1101` is 8 + 4 + 1 = 13, which is written `D`.

Counting in hex therefore goes `8, 9, A, B, C, D, E, F`, and only then `10` (sixteen).

#### The byte

A **byte** is a group of **8 bits**. It has $2^8 = 256$ patterns, which as plain counting numbers run from 0 to 255.

Eight bits are two groups of four, so **one byte is always exactly two hex digits**, from `0x00` to `0xFF`.

#### Worked Example 1: binary to hex

Convert the byte `10111100`.

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Cut into groups of 4, starting at the right | `1011` `1100` | Each group will become one hex digit |
| 2 | Add the 8, 4, 2, 1 weights in each group | 8+2+1 = 11 and 8+4 = 12 | This finds the row in the table |
| 3 | Replace each group with its symbol | `B` and `C` | 11 is written `B`, 12 is written `C` |
| 4 | Keep the order and add the label | `0xBC` | The left group stays on the left |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="One byte split into two hex digits (svg_diagram)" width="100%" font-family="sans-serif" text-anchor="middle">  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="320" y="20" font-size="15" font-weight="bold" fill="`#111111`">One byte = two hex digits (svg_diagram)</text>  
<text x="158" y="42" font-size="12" font-weight="bold" fill="`#b00020`">MSB</text>  
<text x="574" y="42" font-size="12" font-weight="bold" fill="`#b00020`">LSB</text>  
<text x="62" y="60" font-size="12" fill="`#111111`">bit position</text>  
<text x="62" y="98" font-size="12" fill="`#111111`">bit</text>  
<text x="62" y="136" font-size="12" fill="`#111111`">weight in group</text>  
<g font-size="13" fill="`#111111`"><text x="158" y="60">7</text><text x="214" y="60">6</text><text x="270" y="60">5</text><text x="326" y="60">4</text><text x="406" y="60">3</text><text x="462" y="60">2</text><text x="518" y="60">1</text><text x="574" y="60">0</text></g>  
<g fill="`#e8f0fe`" stroke="`#1a56b0`"><rect x="130" y="70" width="56" height="44" /><rect x="186" y="70" width="56" height="44" /><rect x="242" y="70" width="56" height="44" /><rect x="298" y="70" width="56" height="44" /></g>  
<g fill="`#fff1e0`" stroke="`#a65300`"><rect x="378" y="70" width="56" height="44" /><rect x="434" y="70" width="56" height="44" /><rect x="490" y="70" width="56" height="44" /><rect x="546" y="70" width="56" height="44" /></g>  
<g font-size="22" fill="`#111111`"><text x="158" y="100">1</text><text x="214" y="100">0</text><text x="270" y="100">1</text><text x="326" y="100">1</text><text x="406" y="100">1</text><text x="462" y="100">1</text><text x="518" y="100">0</text><text x="574" y="100">0</text></g>  
<g font-size="13" fill="`#111111`"><text x="158" y="136">8</text><text x="214" y="136">4</text><text x="270" y="136">2</text><text x="326" y="136">1</text><text x="406" y="136">8</text><text x="462" y="136">4</text><text x="518" y="136">2</text><text x="574" y="136">1</text></g>  
<g fill="none" stroke="`#111111`"><path d="M130 146 V156 H354 V146" /><path d="M378 146 V156 H602 V146" /><path d="M242 156 V184" /><path d="M490 156 V184" /></g>  
<g fill="`#111111`"><path d="M236 182 L248 182 L242 192 Z" /><path d="M484 182 L496 182 L490 192 Z" /></g>  
<rect x="214" y="194" width="56" height="44" fill="`#e8f0fe`" stroke="`#1a56b0`" />  
<rect x="462" y="194" width="56" height="44" fill="`#fff1e0`" stroke="`#a65300`" />  
<g font-size="24" font-weight="bold" fill="`#111111`"><text x="242" y="224">B</text><text x="490" y="224">C</text></g>  
<g font-size="12" fill="`#111111`"><text x="242" y="256">8 + 2 + 1 = 11</text><text x="490" y="256">8 + 4 = 12</text></g>  
<text x="366" y="286" font-size="20" font-weight="bold" fill="`#111111`">0xBC</text>  
</svg>

#### Why cutting the byte in two is allowed

Look at the weights of the left four positions: 128, 64, 32, 16. They are just 8, 4, 2, 1, each multiplied by 16. So the left group counts **how many sixteens** you have, and the right group counts the leftover ones:

$$
\texttt{10111100} = (11 \times 16) + 12 = 188
$$

Adding all eight original weights gives the same result: $128 + 32 + 16 + 8 + 4 = 188$. The 188 is only a check here. The conversion itself never needed it.

#### Going back: hex to binary

Replace each hex digit with **exactly four bits**, keeping any leading zeros:

`0x3F` → `3` is `0011`, `F` is `1111` → `00111111`

#### Worked Example 2: naming bit positions

Number the positions from the **right, starting at 0**. Position $n$ is worth $2^n$.

- The **least significant bit (LSB)** is bit 0, the rightmost one. It counts for the least (1).
- The **most significant bit (MSB)** is the leftmost position of the value's size. It counts for the most. In a byte it is bit 7, and in a 32-bit value it is bit 31.

For `0xBC` (`10111100`), the MSB (bit 7) is **1** and the LSB (bit 0) is **0**.

#### Worked Example 3: finding one bit in a 32-bit value

A 32-bit value is 4 bytes, so it has 8 hex digits. Number the hex digits from the right, starting at 0. Here is `0x00400009`:

| Hex digit number | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Digit | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 9 |
| Bit positions covered | 31–28 | 27–24 | 23–20 | 19–16 | 15–12 | 11–8 | 7–4 | 3–0 |

**Question: is bit 22 a 1 or a 0?**

1. **Divide the position by 4:** $22 \div 4 = 5$ remainder $2$. This works because every hex digit covers 4 positions.
2. **The quotient picks the hex digit:** digit number 5 is `4`.
3. **Write that digit as four bits:** `0100`.
4. **The remainder picks the bit, counting from the right from 0:** in `0100`, place 0 is `0`, place 1 is `0`, place 2 is `1`.

So **bit 22 is 1**. You expanded one digit instead of all eight.

### Faded Example

Fill in each blank on paper before opening the key.

> [!question] Faded 1: binary to hex  
> Convert `01101110`.
>
> 1. Cut from the right: `0110` `1110`
> 2. Add the weights: 4 + 2 = 6 and ______
> 3. Replace with symbols: `6` and ______
> 4. Result: ______

> [!check]- Answer & Why
>
> - Step 2: 8 + 4 + 2 = **14**, because the 1s in `1110` sit in the 8, 4 and 2 places.
> - Step 3: **E**, since a single hex digit must stand for 14.
> - Step 4: **`0x6E`**. The left group stays on the left because it counts sixteens.

> [!question] Faded 2: find a bit  
> Is bit 13 of `0x00002C00` a 1 or a 0?
>
> 1. $13 \div 4 = 3$ remainder $1$
> 2. Hex digit number 3, counting from the right from 0, is ______
> 3. As four bits it is ______
> 4. The bit at place 1 in that group is ______

> [!check]- Answer & Why
>
> - Step 2: **`2`**. From the right, the digits are `0` (number 0), `0` (number 1), `C` (number 2), `2` (number 3).
> - Step 3: **`0010`**. All four bits are written so that every place exists.
> - Step 4: **1**. Place 0 is the rightmost bit, so place 1 is the second from the right. Bit 13 is **1**.

### Boundary Conditions & Failure Modes

#### Failure 1: grouping from the left

Take the 6 bits `101101`.

| Method | Groups | Result |
| --- | --- | --- |
| Correct: start at the right, then add zeros on the left to fill the last group | `0010` `1101` | `0x2D` (45) |
| Wrong: start at the left | `1011` `01` | `0xB1` (177) |

Zeros added on the **left** do not change a value, just as 045 is still 45. Grouping must start at the right because that is where position 0 is.

#### Failure 2: dropping zeros inside a number

`0x53` is `0101 0011`. If you write `5` as `101` and `3` as `11`, you get `10111`, which is 23 instead of 83. Every hex digit holds four places.

#### Misconception 1: "`0x10` means ten"

It means sixteen: `0001 0000`. Ten is `0x0A`, or `0000 1010`. When you see `0x`, read the digits as hex. You can say "hex one-zero" to avoid saying "ten."

#### Misconception 2: "Hex data is stored differently from binary data"

The computer stores bits. Hex exists only in how people write or display them. You can test this in Python, where `0b` means "binary follows" and `==` asks "are these equal?":

```python
print(188, 0xBC, 0b10111100)        # shows: 188 188 188
print(0xBC == 0b10111100)           # shows: True
print(hex(188), bin(188))           # shows: 0xbc 0b10111100
```

All three spellings produce the same number. `print` shows it in decimal unless you ask for another form, and lowercase `bc` means the same as `BC`.

#### Where these rules stop

- **Decimal does not split this way.** The digits of 188 do not each match their own group of bits. The shortcut works for hex because 16 is $2^4$.
- **The MSB depends on the size.** In the byte `00000101`, the MSB is bit 7, which holds 0. It is not the leftmost 1.
- **Numbering can differ between documents.** This course uses bit 0 for the LSB. Some technical documents, including IBM Power processor manuals and many internet protocol diagrams, number bit 0 at the MSB end. Check before reading a diagram.
- **Amounts here are plain counting numbers.** Bits can also be interpreted in other ways. Grouping them into hex still works, but "`0xFF` means 255" assumes the counting-number reading.

### Exit Check (Unassisted Problem & Transfer)

Do these without looking back at the table. Rebuild digits with 8, 4, 2, 1.

> [!question] Exit 1: convert and name  
> a. Write the 10 bits `1110010110` in hex.  
> b. Write the byte `0x5D` in binary. Give its MSB, its LSB, and every position that holds a 1.

> [!check]- Answer & Why  
> **a. `0x396`.** Group from the right: `11` `1001` `0110`. Fill the left group with zeros: `0011` `1001` `0110`, giving `3`, `9`, `6`.
>
> **b. `01011101`.** The MSB (bit 7) is **0** and the LSB (bit 0) is **1**. The 1s are at positions **6, 4, 3, 2, 0**. As a check, 64 + 16 + 8 + 4 + 1 = 93, and $5 \times 16 + 13 = 93$.

> [!question] Exit 2: a new setting  
> Web pages often write a color as `#FF8000`. The `#` introduces six hex digits: one byte each for red, green and blue, in that order.
>
> a. How many bits is the whole color?  
> b. Write all of them.  
> c. Numbering the whole value from bit 0 at the right, which positions hold a 1?  
> d. What is the MSB of the green byte, and what is its position in the whole value?

> [!check]- Answer & Why  
> **a. 24 bits**, since 6 hex digits × 4 bits each = 24 (or 3 bytes × 8 bits).
>
> **b. `11111111 10000000 00000000`**, expanding each digit to four bits.
>
> **c. Positions 23 down to 15.** Red fills positions 23–16 with 1s, and the first bit of green is at position 15.
>
> **d. It is 1, at position 15 of the whole value.** The green byte is `0x80`, or `10000000`. Its MSB is bit 7 within the byte, and the blue byte occupies the 8 positions to its right: 7 + 8 = 15.

> [!question] Exit 3: correct a classmate  
> "I turned `10111100` into `0xBC`, so the computer now needs less room. Also, `0x20` is twenty." Fix both claims and explain why.

> [!check]- Answer & Why  
> **Room:** `0xBC` is shorter *on paper* only. It names the same 8 bits, so the computer holds the same byte.
>
> **Value:** `0x20` is **thirty-two**, because the `2` sits in the sixteens place: $2 \times 16 + 0 = 32$. Its bits are `0010 0000`.

### Retention Anchors

**When you see this, do that**

| Trigger | Action |
| --- | --- |
| Long string of bits | Group by 4 **from the right**, then name each group |
| `0x` value and you need the bits | Expand each digit to **exactly 4** bits |
| "What is bit $n$?" | Divide $n$ by 4: quotient picks the digit, remainder picks the bit inside it |

**Always true**

- 1 hex digit = 4 bits
- 1 byte = 8 bits = 2 hex digits
- A 32-bit value = 4 bytes = 8 hex digits
- LSB = bit 0. MSB = bit 7 in a byte, bit 31 in a 32-bit value.

**Common traps**

- Reading `0x10` as ten
- Grouping from the left
- Losing zeros inside a number
- Thinking hex changes what is stored

## Powers of Two and Bit Fields

## Powers of Two and Bit Fields

### Advance Organizer

**Goal.** By the end of this unit you can do three things without help:

1. Find how many bits are needed to give every one of $N$ things its own pattern.
2. Convert KiB, MiB, and GiB into bytes using powers of two.
3. Slice a binary number into a **high field** and a **low field**, and read them as a quotient and a remainder.

**What you already have.**

- From *Counting with Switches* (ch00.it01): $n$ bits give $2^n$ different patterns, and each place value is double the one to its right.
- From *Hexadecimal and Bytes* (ch00.it02): one hex digit is a group of 4 bits, and a byte is 8 bits.

**When this procedure applies.** Use it whenever you have a collection of things and need to label each one with a bit pattern. It also applies whenever a number is made of a "which group" part and a "which one inside the group" part, and the group size is a power of two (2, 4, 8, 16, 32, 64, ...).

**New words, defined as we go.**

- **High field / low field:** the leftmost bits of a number, and the rightmost bits of a number.
- **KiB, MiB, GiB:** size units built from powers of two (defined below).

---

> [!question] Entry Prediction  
> A building has **64 rooms**, and you want to give each room its own pattern of on/off switches (bits). Then a second building is built with **128 rooms**, which is double the rooms.
>
> 1. How many bits does the 64-room building need?
> 2. Does the 128-room building need double that many bits?

> [!check]- Answer & Why
>
> 1. **6 bits.** Six bits give $2^6 = 64$ patterns, exactly one per room.
> 2. **No. It needs 7 bits, not 12.** Seven bits give $2^7 = 128$ patterns.
>
> *Why:* each extra bit doubles the number of patterns, because every old pattern now appears twice, once with a new leftmost 0 and once with a new leftmost 1. Doubling the number of rooms therefore costs only **one more bit**. The tempting answer "double the items, double the bits" confuses the two sides of the relationship. The *patterns* double per bit, so the *bits* grow by one per doubling.

---

### Conceptual Why + Worked Example

#### Part A: How many bits to name $N$ things?

Here are the first ten powers of two. Each row is the row above it, doubled.

| bits $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| patterns $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |

**The rule:** the number of bits needed for $N$ things is the *smallest* $n$ such that $2^n \ge N$.

**Worked example: 100 library books.**

1. **Look for the first row whose patterns reach 100.** Rows 1 to 6 give at most 64, which is too few. Row 7 gives 128, which is enough. *Why this step:* we need at least one distinct pattern per book, so patterns must be $\ge 100$.
2. **Answer: 7 bits.** *Why not 6?* Six bits can name only 64 books, so 36 books would be left without a label.
3. **Note the leftover.** $128 - 100 = 28$ patterns go unused. That is normal. The rule only guarantees *enough* patterns, not a perfect fit.

**Edge check: exactly 64 things.** The patterns are numbered from 0, so the labels run $0$ to $63$. The largest label is $63 = 111111_2$, which is 6 bits. So 64 things need 6 bits. Adding one more thing (65 things) pushes you to 7 bits.

**Scaling rule.** Multiplying the number of items by $2^j$ adds exactly $j$ bits. For example, $64 \to 4096$ is a factor of $64 = 2^6$, so the bits go from 6 to 12.

#### Part B: KiB, MiB, GiB

Computer sizes use powers of two, so a size unit that is a power of two is convenient. The binary size units are:

| Unit | Meaning | Power of two | Bytes |
| --- | --- | --- | --- |
| 1 **KiB** (kibibyte) | 1024 bytes | $2^{10}$ | 1,024 |
| 1 **MiB** (mebibyte) | 1024 KiB | $2^{20}$ | 1,048,576 |
| 1 **GiB** (gibibyte) | 1024 MiB | $2^{30}$ | 1,073,741,824 |

Powers multiply by adding exponents: $2^a \times 2^b = 2^{a+b}$. That is why one step up the ladder (KiB to MiB to GiB) adds 10 to the exponent.

**Worked example: a 4 KiB storage area.**

1. **Bytes:** $4 \times 1024 = 4096$ bytes. *Why:* "4 KiB" means four lots of 1024 bytes.
2. **As a power:** $4 = 2^2$, so $4\ \text{KiB} = 2^2 \times 2^{10} = 2^{12}$ bytes. *Why:* adding exponents is faster than multiplying out.
3. **Bits to name each byte:** $2^{12}$ items need exactly **12 bits**. *Why:* the exponent *is* the bit count when the item count is an exact power of two.

> **Misconception refuted: "1 KiB is exactly 1000 bytes."** It is **1024** bytes. Computers count in doubling steps, and $2^{10} = 1024$ is the power of two nearest to 1000. The **kB** (kilobyte) unit is the decimal one, equal to 1000 bytes. Storage makers often advertise in decimal GB. The gap grows with each step. 1 MiB is about 4.9% more than 1,000,000 bytes, and 1 GiB is about 7.4% more than 1,000,000,000 bytes.

#### Part C: Slicing a number into high and low fields

**Anchor: room numbers.** Picture a hotel with **8 rooms per floor**, and all rooms numbered in order from 0. Room number 53 is on floor $53 \div 8 = 6$ remainder $5$. That is **floor 6, room 5**. You read the number as "which floor, then which room on that floor."

The decimal version is the same idea: $537 \div 10 = 53$ remainder $7$. The "floor" is the leading digits (53), and the "room" is the last digit (7).

Now do it in binary. We have 64 rooms, so 6 bits. Eight rooms per floor means $8 = 2^3$, so the **low 3 bits** are the room and the **high 3 bits** are the floor.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 200" role="img" aria-labelledby="bf-title bf-desc">  
 <title id="bf-title">Room 53 as six bits, split into a 3-bit floor field and a 3-bit room field (svg_diagram)</title>  
 <desc id="bf-desc">Six boxes hold the bits 1 1 0 1 0 1 with place values 32, 16, 8, 4, 2, 1. The left three bits, 110, equal 6 and are the high field, the floor. The right three bits, 101, equal 5 and are the low field, the room.</desc>  
 <g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
 <text x="90" y="40">32</text>  
 <text x="150" y="40">16</text>  
 <text x="210" y="40">8</text>  
 <text x="270" y="40">4</text>  
 <text x="330" y="40">2</text>  
 <text x="390" y="40">1</text>  
 <rect x="60" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="120" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="180" y="50" width="60" height="50" fill="`#dbeafe`" stroke="`#111111`" />  
 <rect x="240" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <rect x="300" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <rect x="360" y="50" width="60" height="50" fill="`#fde68a`" stroke="`#111111`" />  
 <text x="90" y="84" font-size="22">1</text>  
 <text x="150" y="84" font-size="22">1</text>  
 <text x="210" y="84" font-size="22">0</text>  
 <text x="270" y="84" font-size="22">1</text>  
 <text x="330" y="84" font-size="22">0</text>  
 <text x="390" y="84" font-size="22">1</text>  
 <path d="M60 112 V120 H240 V112" fill="none" stroke="`#111111`" />  
 <path d="M240 112 V120 H420 V112" fill="none" stroke="`#111111`" />  
 <text x="150" y="142">high 3 bits = 110</text>  
 <text x="150" y="162">= 6 = floor (quotient)</text>  
 <text x="330" y="142">low 3 bits = 101</text>  
 <text x="330" y="162">= 5 = room (remainder)</text>  
 <text x="240" y="190">53 = 6 × 8 + 5</text>  
 </g>  
</svg>

**Why the slice equals a division.** Look at the place values. The low three bits are worth 1, 2, and 4, so together they can reach at most $1+2+4 = 7$. The high three bits are worth 8, 16, and 32, which is $8 \times (1, 2, 4)$. So the whole number is

$$
53 = 8 \times \underbrace{(\text{high field})}_{6} + \underbrace{(\text{low field})}_{5}.
$$

Because the low field is always less than 8, this is exactly the "quotient times 8 plus remainder" form of division. No arithmetic is needed. You only draw a line between bits.

**General rule.** For any $k$: the **low $k$ bits** are the **remainder** when dividing by $2^k$, and the **remaining high bits** are the **quotient**. Also, the total patterns split cleanly: $2^{h+k} = 2^h \times 2^k$, which is (number of floors) $\times$ (rooms per floor).

**Hex gives you free slices.** One hex digit is 4 bits, so the last hex digit is the low 4 bits. $\texttt{0x2F}$ has low field $\texttt{F} = 15$ and high field $2$. Check: $47 \div 16 = 2$ remainder $15$.

---

### Faded Example

**Problem.** A card catalog has **1000 cards**, numbered $0$ to $999$. Each drawer holds **32 cards**. (a) How many bits to name every card? (b) For card number **700**, which drawer and which slot in the drawer?

Complete the blanks, then open the key.

| Step | Work |
| --- | --- |
| 1. Find the power of two that reaches 1000 | $2^9 = 512 < 1000$ and $2^{10} = 1024 \ge 1000$, so $n =$ **10 bits** *(given)* |
| 2. Drawer size as a power of two | $32 = 2^{\,\_\_}$, so the low field has $k = \_\_$ bits |
| 3. Divide 700 by the drawer size | $700 \div 32 = __$ remainder $\_\_$ |
| 4. Read off the answer | drawer $=$ __, slot $=$ __ |
| 5. Check in binary: write 700 in 10 bits and cut it | high __ bits $=$ __, low __ bits $=$ __ |

> [!question]  
> Fill in steps 2 to 5 yourself, including the 10-bit binary form of 700, before opening the key.

> [!check]- Answer & Why  
> 2. $32 = 2^5$, so $k = 5$ low bits. *Why:* the low $k$ bits give the position inside a group of $2^k$.  
> 3. $32 \times 21 = 672$ and $700 - 672 = 28$, so $700 \div 32 = 21$ remainder $28$.  
> 4. **Drawer 21, slot 28.**  
> 5. $700 = 512 + 128 + 32 + 16 + 8 + 4$, so in 10 bits (place values 512 down to 1) it is $1010111100_2$. The high $10 - 5 = 5$ bits are $10101_2 = 21$. The low 5 bits are $11100_2 = 28$. Both match step 4.
>
> *Why it works:* the high 5 bits count whole groups of 32, and the low 5 bits count the leftover. That is a quotient and a remainder. The number of drawers needed is at most $2^5 = 32$ for the high field, which is plenty, since $1000 \div 32 \approx 31.25$ and 32 drawers can hold 1024 cards.

---

### Boundary Conditions & Failure Modes

**1. The slicing shortcut needs a power-of-two group size.** Suppose a hotel has **10 rooms per floor** and you take room $53 = 110101_2$.

- Cutting the bits as 3 and 3 gives "floor 6, room 5", which is the *8-per-floor* answer.
- The true 10-per-floor answer is $53 \div 10 = 5$ remainder $3$, which is floor 5, room 3.

No place in the binary number gives groups of 10. Bit cuts only give groups of 2, 4, 8, 16, and so on. For any other group size you must actually divide.

**2. Exactly a power of two versus one more.** 64 items need 6 bits, but 65 items need 7. A single extra item can cost a whole bit, so always test the rule with $2^n \ge N$.

**3. "Doubling items doubles bits" (refuted again).** Going from 1 GiB to 2 GiB of things to label adds **one bit** (30 to 31), not 30 more.

**4. Field widths must add up.** If a number has 13 bits and the low field is 6 bits, the high field is $13 - 6 = 7$ bits. Leading zeros count: the number 5 stored in 13 bits is $0000000000101$, and its high field is $0000000$, not "empty."

**5. Unit labels are ambiguous in the wild.** Some software writes "KB" or "GB" and means the binary size. Others mean decimal. Only **KiB / MiB / GiB** are unambiguous powers of two. If a question names KiB, use 1024.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** A storage area holds **8 KiB**.
>
> (a) How many bytes is that?  
> (b) How many bits are needed to give each byte its own number?  
> (c) The bytes are grouped into blocks of **64**. How wide are the low field and high field of a byte's number, and how many blocks are there?  
> (d) Byte number **1000**: which block, and which position inside the block?

> [!check]- Answer & Why  
> (a) $8 \times 1024 = 8192$ bytes.
>
> (b) $8\ \text{KiB} = 2^3 \times 2^{10} = 2^{13}$, so **13 bits**.
>
> (c) $64 = 2^6$, so the **low field is 6 bits**. The **high field is $13 - 6 = 7$ bits**. There are $2^7 = 128$ blocks, which matches $8192 \div 64 = 128$.
>
> (d) $1000 \div 64 = 15$ remainder $40$ (since $64 \times 15 = 960$). So **block 15, position 40**. In binary, $1000 = 1111101000_2$. Its low 6 bits are $101000_2 = 40$, and its remaining high bits are $1111_2 = 15$.
>
> *Why:* the exponent of a power-of-two size is the bit count, and cutting at bit $k$ is dividing by $2^k$.

> [!question]  
> **Transfer.**
>
> (e) A paint app lets users pick from about **1,000,000** distinct colors. What is the minimum number of bits per color label?  
> (f) The 16-bit number $\texttt{0x3A7C}$ is split into a high 8-bit field and a low 8-bit field. What are the two fields in hex and in decimal? As a quotient and remainder, what is $\texttt{0x3A7C} \div 256$?  
> (g) A parking garage has **12 spaces per level**. A friend says, "I'll read the level from the high bits of the space number." Will that work? Explain.

> [!check]- Answer & Why  
> (e) $2^{19} = 524{,}288 < 1{,}000{,}000$ and $2^{20} = 1{,}048{,}576 \ge 1{,}000{,}000$, so **20 bits**. *Why:* the smallest $n$ with $2^n \ge N$.
>
> (f) Each hex digit is 4 bits, so 8 bits is two hex digits. High field $= \texttt{0x3A} = 58$. Low field $= \texttt{0x7C} = 124$. So $\texttt{0x3A7C} \div 256 = 58$ remainder $124$. Check: $58 \times 256 + 124 = 14848 + 124 = 14972$, which equals $\texttt{0x3A7C}$ in decimal. *Why:* $256 = 2^8$, so the low 8 bits are the remainder.
>
> (g) **No.** $12$ is not a power of two, so no bit boundary gives groups of 12. Space number 30 is level 2, space 6 (since $30 \div 12 = 2$ remainder $6$), but cutting at any bit position would produce groups of 8 or 16. The garage would have to divide by 12, or the owner could round the level size up to 16 and leave 4 spaces per level unused, so that bit slicing works.

---

### Retention Anchors

**Decision triggers.**

- "How many bits to name $N$ things?" Find the smallest $n$ with $2^n \ge N$.
- "How big is this in bytes?" KiB $= 2^{10}$, MiB $= 2^{20}$, GiB $= 2^{30}$. Add exponents when multiplying.
- "Which group, and which one inside it?" If the group size is $2^k$, the low $k$ bits are the position and the high bits are the group.

**Invariants.**

- One more bit means twice the patterns. Twice the items means one more bit.
- $\text{number} = 2^k \times (\text{high field}) + (\text{low field})$, with $\text{low field} < 2^k$.
- High field width $+$ low field width $=$ total bits.

**Common error traps.**

- Doubling the items and doubling the bits.
- Treating 1 KiB as 1000 bytes. It is 1024.
- Saying 64 items need 7 bits. They need 6, because the labels run from 0 to 63.
- Slicing bits when the group size is not a power of two. When it isn't, divide.

**Spiral link.** The "each place is double the one to its right" fact from *Counting with Switches* is what makes both results work: adding a bit doubles the patterns, and the high bits are worth multiples of $2^k$. The next unit, *Memory as Numbered Bytes* (ch00.it04), will use these labels and fields to name the bytes inside a memory.

## Memory as Numbered Bytes

## Memory as Numbered Bytes

**Chapter 0, Unit 4 of 55** (ch00.it04)

**Two refreshers**

- **ch00.it02, Hexadecimal and Bytes:** a **byte** is 8 bits, written as exactly two hex digits from `00` to `FF`, and the prefix `0x` marks a number as hexadecimal.
- **ch00.it03, Powers of Two and Bit Fields:** $n$ bits give $2^n$ patterns, and a number's **low bits** are its rightmost bits.

### Advance Organizer

A computer's **processor** (the chip that carries out a program's instructions) works on data that it keeps in **memory**. To fetch or change a piece of data, it has to say *which* piece it means.

This unit answers one question: **where exactly is each piece of data?** Later topics about moving data through a processor, keeping nearby copies of it and translating its location all depend on this answer.

By the end you should be able to:

- name every byte that an array element occupies,
- tell a location apart from what is stored there,
- check whether a multi-byte value starts at a convenient location.

An **array** is a list of same-sized items placed one after another. Each item is an **element**, and its position number is its **index**. In this unit, indexes start at 0.

> [!question] Entry Prediction  
> An array of integers begins at location `0x1000`. Each integer takes 4 bytes. The first integer (element 0) holds the value 7.
>
> Commit to an answer before reading on: **at which locations do element 1 and element 2 begin?**

> [!check]- Answer & Why  
> Element 1 begins at `0x1004` and element 2 begins at `0x1008`.
>
> Each location number names **one byte**. Element 0 uses up four of them (`0x1000`, `0x1001`, `0x1002`, `0x1003`), so the next free one is `0x1004`. The value 7 has no effect on where anything sits.
>
> If you answered `0x1001` and `0x1002`, you counted elements instead of bytes. This unit repairs exactly that.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Imagine a very long row of mailboxes. Every mailbox has a number painted on it, and every mailbox holds **exactly one byte**.

- The painted number is the **address**. It says *where*.
- The byte inside is the **content** (or **value**). It says *what*.

Memory arranged this way is called **byte-addressable**: every single byte has its own address, and neighboring bytes have addresses that differ by 1.

A 4-byte integer is too big for one mailbox, so it takes four neighboring ones. A group of neighboring bytes handled as one value is a **multi-byte word**. The address of the whole word is the address of its **first (lowest-numbered) byte**.

#### Step 2: The picture as a diagram

Take an array of three 4-byte integers holding 7, 42 and 300, starting at `0x1000`. In hex these values are `0x07`, `0x2A` and `0x12C`, each padded with zeros to fill 4 bytes.

The diagram places the **lowest-value byte first**. This is a choice that depends on the machine, explained under boundary conditions below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img" aria-label="(svg_diagram) Twelve byte slots from 0x1000 to 0x100B grouped into three 4-byte elements">  
<title>(svg_diagram) A 4-byte integer array starting at 0x1000</title>  
<rect x="0" y="0" width="640" height="170" fill="`#ffffff`" />  
<g font-family="monospace" text-anchor="middle" fill="`#111111`">  
<text x="120" y="28" font-size="14">element 0 = 7</text>  
<text x="320" y="28" font-size="14">element 1 = 42</text>  
<text x="520" y="28" font-size="14">element 2 = 300</text>  
<g stroke="`#333333`" stroke-width="1.5">  
<rect x="20" y="50" width="200" height="50" fill="`#dbeafe`" />  
<rect x="220" y="50" width="200" height="50" fill="`#fef3c7`" />  
<rect x="420" y="50" width="200" height="50" fill="`#dcfce7`" />  
<path d="M70 50V100M120 50V100M170 50V100M270 50V100M320 50V100M370 50V100M470 50V100M520 50V100M570 50V100" fill="none" />  
</g>  
<g font-size="16">  
<text x="45" y="81">07</text><text x="95" y="81">00</text><text x="145" y="81">00</text><text x="195" y="81">00</text>  
<text x="245" y="81">2A</text><text x="295" y="81">00</text><text x="345" y="81">00</text><text x="395" y="81">00</text>  
<text x="445" y="81">2C</text><text x="495" y="81">01</text><text x="545" y="81">00</text><text x="595" y="81">00</text>  
</g>  
<g font-size="11">  
<text x="45" y="120">0x1000</text><text x="95" y="120">0x1001</text><text x="145" y="120">0x1002</text><text x="195" y="120">0x1003</text>  
<text x="245" y="120">0x1004</text><text x="295" y="120">0x1005</text><text x="345" y="120">0x1006</text><text x="395" y="120">0x1007</text>  
<text x="445" y="120">0x1008</text><text x="495" y="120">0x1009</text><text x="545" y="120">0x100A</text><text x="595" y="120">0x100B</text>  
</g>  
<text x="320" y="152" font-size="13">top row: byte contents (hex) · bottom row: addresses</text>  
</g>  
</svg>

Read the diagram in two directions. Along the bottom, addresses climb by 1 per byte. Across the colored groups, element start addresses climb by 4: `0x1000`, `0x1004`, `0x1008`.

#### Step 3: The abstract rule

To reach element $i$, you must skip over all the elements before it. There are $i$ of them, and each is $\text{size}$ bytes long.

$$
\text{element address} = \text{base} + i \times \text{size}
$$

- **base** is the address where the array begins (the address of element 0).
- **index** $i$ is the element's position, counting from 0.
- **size** is the number of bytes in one element.

The element then occupies `size` bytes: from its start address up to **start + size − 1**.

```mermaid
flowchart LR
    I["index i<br/>elements to skip"] --> M["i × size<br/>bytes to skip"]
    S["size<br/>bytes per element"] --> M
    M --> A["start = base + bytes to skip"]
    B["base<br/>address of element 0"] --> A
    A --> R["occupies start through<br/>start + size − 1"]
    S --> R
```

#### Worked example A: element 3

Array of 4-byte integers, base `0x1000`. Which bytes hold element 3?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Bytes to skip | $3 \times 4 = 12$ | Elements 0, 1 and 2 come first, 4 bytes each |
| 2. Convert to hex | $12 = $ `0xC` | The base is in hex, so add in one number system |
| 3. Start address | `0x1000 + 0xC = 0x100C` | Move forward from the array's beginning |
| 4. Last byte | `0x100C + 3 = 0x100F` | 4 bytes means the start plus 3 more |

Element 3 occupies `0x100C` through `0x100F`.

#### Worked example B: when the hex digit rolls over

Same array, element 5.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Bytes to skip | $5 \times 4 = 20$ | Five elements come before element 5 |
| 2. Convert to hex | $20 = 16 + 4 = $ `0x14` | One group of 16 and 4 left over |
| 3. Start address | `0x1000 + 0x14 = 0x1014` | Writing `0x1020` here would mix decimal 20 into a hex address |
| 4. Last byte | `0x1014 + 3 = 0x1017` | Start plus size minus 1 |

> [!question] Faded Example  
> Same array (4-byte integers, base `0x1000`). Fill the blanks for element 7.
>
> 1. Bytes to skip: $7 \times$ ____ $=$ ____
> 2. In hex: ____
> 3. Start address: ____
> 4. Last byte: ____

> [!check]- Answer & Why
>
> 1. $7 \times 4 = 28$, because seven 4-byte elements come first.
> 2. $28 = 16 + 12 = $ `0x1C`.
> 3. `0x1000 + 0x1C = 0x101C`.
> 4. `0x101C + 3 = 0x101F`.
>
> A last byte of `0x1020` would claim five bytes, and `0x1020` is really where element 8 begins.

### First-Principles Mechanism & Misconceptions

#### Why the formula works

The elements are **packed back to back** and are **all the same size**. So the distance to element $i$ is just repeated addition of one size, which is multiplication. The processor can jump straight to element 1000 without visiting elements 0 to 999.

#### Alignment: where a word starts

A multi-byte value is **aligned** when its start address divides by its size with remainder 0. For a 4-byte word, the start address must be a multiple of 4.

**Why it matters.** Picture a simplified memory system that can only deliver 4 bytes at a time, in fixed blocks starting at multiples of 4.

| Word starts at | Bytes needed | Blocks touched | Result |
| --- | --- | --- | --- |
| `0x1004` | `0x1004`–`0x1007` | block at `0x1004` | one delivery |
| `0x1006` | `0x1006`–`0x1009` | blocks at `0x1004` and `0x1008` | two deliveries, then stitch the pieces |

Real hardware uses various block sizes, but the underlying problem is the same: a value that **straddles a boundary** takes extra work.

**A hex shortcut.** Since 16 is a multiple of 4, every hex digit above the last one contributes a multiple of 4. Only the last digit matters: a 4-byte word is aligned when that digit is `0`, `4`, `8` or `C`. In bits, those addresses have `00` as their two low bits.

**Worked check.** Is `0x2A3E` aligned for a 4-byte word? The last digit is `E`, which is 14. Then $14 \div 4 = 3$ remainder 2, so it is **not** aligned. It is aligned for a 2-byte value, because $14 \div 2$ leaves remainder 0.

> [!question] Faded Check  
> For each address, say whether a 4-byte word starting there is aligned: `0x3008`, `0x300A`. Fill in: last digit ____, remainder after dividing by 4 ____, verdict ____.

> [!check]- Answer & Why  
> `0x3008`: last digit 8, remainder 0, **aligned**.
>
> `0x300A`: last digit A (10), remainder 2, **not aligned**. It is an even address, which is enough for 2-byte values but not for 4-byte ones.

#### Misconception 1: "Neighboring integers have neighboring addresses"

> [!question] Predict  
> A classmate says three 4-byte integers from `0x1000` sit at `0x1000`, `0x1001` and `0x1002`. If that were true, which bytes would the first two integers use?

> [!check]- Answer & Why  
> **Refute:** the first would use `0x1000`–`0x1003` and the second `0x1001`–`0x1004`. They would share three bytes, so writing one would damage the other.
>
> **Repair:** addresses count **bytes**, not elements. Consecutive indexes (0, 1, 2) are multiplied by the size to give start addresses `0x1000`, `0x1004`, `0x1008`.

#### Misconception 2: "An address and its value are the same thing"

> [!question] Predict  
> Address `0x1000` holds the byte `07`. A program changes element 0 from 7 to 9. What happens to the address `0x1000`?

> [!check]- Answer & Why  
> **Refute:** nothing happens to it. If address and value were one thing, changing the value would move the data somewhere else.
>
> **Repair:** the address is the number on the mailbox and stays fixed. Only the content changes, from `07` to `09`. A stored value may even happen to equal some address, but the two still play different roles: one is *where*, the other is *what*.

#### Boundary conditions: when the model changes

| Point | What holds | What can differ |
| --- | --- | --- |
| Byte order inside a word | The word occupies the same set of addresses | **Little-endian** machines (including x86) put the lowest-value byte at the lowest address. **Big-endian** order puts the highest-value byte there |
| Alignment | Aligned access is the safe, efficient choice | Some processors or instructions stop with an error on a misaligned access. Others, including x86 for most ordinary accesses, complete it, possibly more slowly |
| The name "word" | It means a group of bytes | Its size varies. Here the example is 4 bytes, but x86 manuals call **2** bytes a word and 4 bytes a doubleword |
| The formula | Elements are equal-sized, packed, and indexed from 0 | It does not locate items scattered around memory. With indexes starting at 1, you would skip $i - 1$ elements |

The formula also does not check that $i$ is inside the array. For a 3-element array, $i = 5$ still produces a number, but that location does not belong to the array.

### Contrasting Cases

All four arrays below start at `0x2000`. Only the element size changes.

| Element size | Start of element 3 | Bytes occupied | Start must divide by |
| --- | --- | --- | --- |
| 1 byte | `0x2003` | `0x2003` | 1 (any address) |
| 2 bytes | `0x2006` | `0x2006`–`0x2007` | 2 |
| 4 bytes | `0x200C` | `0x200C`–`0x200F` | 4 |
| 8 bytes | `0x2018` | `0x2018`–`0x201F` | 8 |

The index is 3 every time, yet the address differs. **Index and address are different measurements.**

**Aligned base versus misaligned base** (4-byte elements):

| Base | Element starts | Aligned? |
| --- | --- | --- |
| `0x2000` | `0x2000`, `0x2004`, `0x2008` | all of them |
| `0x2002` | `0x2002`, `0x2006`, `0x200A` | none of them |

Adding multiples of 4 never changes the remainder after dividing by 4. So the base decides the alignment of every element in a 4-byte array.

**Non-example.** Three integers are placed at `0x2000`, `0x2430` and `0x2108`, and each one comes with a note saying where the next one is. They form an ordered list, but they are not packed back to back. `base + 2 × 4` gives `0x2008`, which is not where the third integer is. You would have to follow the notes one by one.

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking up, write the element address rule. Explain why it **multiplies** by the size, and give the last byte an element occupies.

> [!check]- Answer & Why  
> Start address = base + index × size. Last byte = start + size − 1.
>
> Multiplication is needed because `index` counts elements while addresses count bytes. Each skipped element accounts for `size` addresses. You subtract 1 for the last byte because the start byte is already one of the `size` bytes.

> [!question] 2. Discrimination  
> An array of 2-byte values has base `0x4000`. Someone reports: "Element 4 is `0x4008`."
>
> Is `0x4008` element 4's address or its value? What can you say about the other one?

> [!check]- Answer & Why  
> It is the **address**: $4 \times 2 = 8$, so element 4 starts at `0x4000 + 0x8 = 0x4008` and also includes `0x4009`.
>
> Its **value** cannot be worked out from this information. The rule tells you where to look, not what you will find there.

> [!question] 3. Novel transfer: work backwards  
> An array of 4-byte integers has base `0x1000`. Which element contains address `0x1016`, and which byte within that element is it (counting from 0)?

> [!check]- Answer & Why  
> Distance from the base: `0x16` = $16 + 6 = 22$ bytes.
>
> $22 \div 4 = 5$ remainder 2, so it is **element 5, byte 2**.
>
> The quotient counts the complete elements skipped, and the remainder says how far into the next one you are. Check: element 5 starts at `0x1000 + 0x14 = 0x1014`, and two bytes later is `0x1016`.

> [!question] 4. Novel transfer: new base and size  
> An array of 8-byte values starts at `0x5010`. Give all the bytes of element 4 and say whether it is aligned.

> [!check]- Answer & Why  
> $4 \times 8 = 32 = $ `0x20`. Start: `0x5010 + 0x20 = 0x5030`. Last byte: `0x5030 + 7 = 0x5037`.
>
> It is **aligned**: `0x5030` is $5 \times 4096 + 3 \times 16 = 20528$, and $20528 \div 8 = 2566$ with remainder 0. A quicker route is that any multiple of 16 is also a multiple of 8.

> [!question] 5. Spiral link: hex and bytes  
> Addresses `0x6000` through `0x6003` hold the bytes `34`, `12`, `00`, `00`, in that order. What 4-byte value is this on a little-endian machine? What would the same bytes mean in big-endian order? How many bits do the four slots hold?

> [!check]- Answer & Why  
> **Little-endian:** the lowest address holds the lowest-value byte, so read from the highest address down: `0x00001234`, which is 4660.
>
> **Big-endian:** read from the lowest address up: `0x34120000`.
>
> **Bits:** $4 \times 8 = 32$. The two hex digits inside each byte keep their order. Only the order of whole bytes changes, so `34` never becomes `43`.

**Gate:** move on when you can do questions 1, 3 and 4 without help. If question 3 or 4 failed, redo worked examples A and B using a new index of your choice.

### Retention Anchors

**Primitives**

- One address names one byte.
- Address means *where*. Value means *what*.
- A multi-byte word is located by its lowest address.
- Element address = base + index × size.

**Causal edges**

- Elements are equal-sized and packed → skipping $i$ of them costs $i \times \text{size}$ bytes → the start can be calculated directly.
- A word straddles a fixed boundary → the hardware has more work to do, or reports an error.
- Aligned base in a 4-byte array → every element is aligned.

**Refuted misconceptions**

- ~~4-byte neighbors sit at `0x1000`, `0x1001`, `0x1002`~~ → they start at `0x1000`, `0x1004`, `0x1008`.
- ~~An address is the value stored there~~ → changing the content leaves the address unchanged.

**Depends on the machine:** byte order inside a word, what happens on misaligned access, and how many bytes "word" means.

## State and Trace Tables

## State and Trace Tables

### Advance Organizer

**Goal.** By the end you can (1) say what a program's *state* is at any moment, (2) fill in a *before-and-after trace table* that records which values change at each step, and (3) list, in order, the memory addresses a short array loop reads.

**Why this comes first.** Later units ask you to follow a processor step by step, watching which values change, and to read lists of memory addresses to judge cache behavior. Both skills start with a trace table on code small enough to run in your head.

**Prerequisites, one line each.**

- *Reading a table:* a row is one case, a column is one kind of fact, and you read across a row to see one case.
- *Loop over an array (reading only):* `for i in 0..3` runs its body once for each value of `i`, and `a[i]` means "the element at position `i`", counting from 0.
- *ch00.it04, memory as numbered bytes:* memory is a long row of byte-sized cells, each with an address. An element's address is `base + index × size`.

**Three new terms.**

- **State** is the complete set of values held at one instant that decides what happens next.
- A **before-and-after trace table** has one row per step. Columns show the relevant values before the step, what the step did, and the values after it.
- An **address trace of a loop** is the ordered list of memory addresses the loop touches, first to last.

**Use this procedure when** you must predict what a short piece of code does, or what memory it touches, without running it.

---

> [!question] Entry Prediction  
> This loop sums a 4-element array. Each element is 4 bytes, and the array starts at address `0x1000`.
>
> 
>
```
sum = 0
for i in 0..3:
    sum = sum + a[i]
```
>
> The names `sum` and `i` each appear several times in this code. Before reading on, predict two things. (a) Roughly how many memory addresses does a "list every memory access" trace contain if you count *every variable use*? (b) After the loop finishes, are the four array elements the same as before, or were they used up?

> [!check]- Answer & Why  
> **Likely naive answers:** (a) a dozen or more accesses, because `sum` and `i` are used on every pass, and (b) the elements are "consumed" because the loop read them.
>
> **Source-level answer:** (a) The trace lists only **4 addresses**, one per array element. `sum` and `i` are *state* that the processor holds while it works, and they are not array cells you fetch from the array. (b) The elements are unchanged, because **reading copies a value out and leaves the original in place**.
>
> Both naive answers feel plausible because we picture "using a variable" as fetching it from somewhere, and "reading" as taking something away. The worked example below tests both ideas against a trace.

---

### Conceptual Why + Worked Example

**Why a trace table works.** A program is a sequence of small steps, and each step changes some values and leaves the rest alone. If you record the state *before* each step and the state *after*, you never have to hold the whole program in your head. You only have to get one row right, and the next row starts from where the last one ended. The "after" of one row is the "before" of the next, which is what keeps the table honest.

**The data.** Array `a` is stored in memory starting at `0x1000`, with 4 bytes per element, holding the values 3, 5, 2, 6. Memory (shaded below) is separate from the processor's own working values.

```mermaid
flowchart LR
  subgraph MEM["Memory (byte-addressable)"]
    A0["0x1000: a[0] = 3"]
    A1["0x1004: a[1] = 5"]
    A2["0x1008: a[2] = 2"]
    A3["0x100C: a[3] = 6"]
  end
  subgraph CPU["Held inside the processor while running"]
    S["sum"]
    I["i"]
  end
  A0 -- "read a[i]: copy value out, cell unchanged" --> S
  I -. "chooses which cell: base + i x 4" .-> A0
```

The solid arrow is the only data transfer from memory in the loop, and the dotted line shows `i` selecting the cell. `sum` and `i` stay on the processor side, so they cause no array reads.

**Step 1: Name the state.** The values that matter are `i`, `sum`, and the four array cells. Before the loop, `sum = 0`, and `i` is about to take the value 0.

**Step 2: Choose columns.** We need `i`, `sum` before, which element is read and its address, the value read, `sum` after, and whether the array changed. The address column uses `base + i × size`, which is exactly the formula from ch00.it04.

**Step 3: Fill one row at a time.**

| Step | `i` | `sum` before | Element read | Address = `0x1000 + i×4` | Value read | `sum` after | Array changed? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `a[0]` | `0x1000` | 3 | 3 | no |
| 2 | 1 | 3 | `a[1]` | `0x1004` | 5 | 8 | no |
| 3 | 2 | 8 | `a[2]` | `0x1008` | 2 | 10 | no |
| 4 | 3 | 10 | `a[3]` | `0x100C` | 6 | 16 | no |

**Why each cell is right.**

- *`sum` before in step 2 is 3.* It is copied from "`sum` after" in step 1, because the state carries forward untouched.
- *The address steps by 4.* Elements are 4 bytes wide, so each next element begins 4 bytes later. `0x1000 + 3×4 = 0x1000 + 0xC = 0x100C`, since 12 in hex is `C`.
- *"Array changed?" is always "no."* Each row copies a value from a cell into `sum`, and no step writes to any array cell.

**Step 4: Read off the two results.**

- **Final state:** `sum = 16`, and the array is still 3, 5, 2, 6.
- **Address trace of the loop:** `0x1000, 0x1004, 0x1008, 0x100C`. It has 4 entries (one per iteration), in that order.

**Both misconceptions refuted by the table.** (1) The code names `sum` and `i` many times, yet the address trace has only 4 entries, so naming a variable does not by itself mean a memory access. (2) The "Array changed?" column never says "yes," so reading does not remove or alter what is read. Only `sum`, a separate piece of state, changed.

---

### Faded Example

Same method, different data. An array `b` has **4 elements of 2 bytes each**, starting at `0x2000`, holding 7, 1, 9, 4.

```
total = 0
for i in 0..3:
    total = total + b[i] * 2
```

The address formula is `0x2000 + i × 2`. Row 1 is done for you. Fill in the rest, then write the address trace.

| Step | `i` | `total` before | Address | Value read | `total` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `0x2000` | 7 | 14 |
| 2 | 1 | 14 | ? | ? | ? |
| 3 | 2 | ? | ? | ? | ? |
| 4 | 3 | ? | ? | ? | ? |

> [!question] Fill in rows 2 to 4, then state the address trace and the final contents of `b`.

> [!check]- Answer & Why
>
| Step | `i` | `total` before | Address | Value read | `total` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `0x2000` | 7 | 14 |
| 2 | 1 | 14 | `0x2002` | 1 | 16 |
| 3 | 2 | 16 | `0x2004` | 9 | 34 |
| 4 | 3 | 34 | `0x2006` | 4 | 42 |
>
> **Address trace:** `0x2000, 0x2002, 0x2004, 0x2006`. **Final `b`:** still 7, 1, 9, 4.
>
> **Why.** The spacing is 2 because the element size is 2 bytes. Using the earlier unit's 4 here is the most common slip. Each "after" is the previous "before" plus twice the value read: $14 + 1\times2 = 16$, $16 + 9\times2 = 34$, $34 + 4\times2 = 42$. The `× 2` changes only `total`. It does not change the stored element, because the multiplication happens on the copied value.

---

### Boundary Conditions & Failure Modes

A source-level trace shows **logical accesses**: the accesses the code as written asks for, in order. It stops being a complete account in these situations.

| Situation | What goes wrong with the trace | What to do |
| --- | --- | --- |
| **Compiler keeps values inside the processor.** | A compiler may hold `sum` in a tiny storage slot inside the processor for the whole loop, so it never goes to memory. The same applies to an array element read twice in the code: the compiler may fetch it once and reuse it. | Treat your trace as "what the source asks for." The real hardware may do fewer accesses. [Inference] For a plain sum loop like the one above, real hardware typically does exactly the 4 array reads. |
| **The loop writes memory.** | If the body assigns `a[i] = ...`, the array state *does* change, and each write is also an access with an address. | Add a "Write?" marker to the address trace, and add the array's contents as state columns. |
| **Code reads the same element twice.** | `if a[i] > m: m = a[i]` reads `a[i]` twice at source level. | Decide in advance whether you are tracing the source as written (two reads) or what hardware may do (possibly one). Say which one you chose. |
| **Wrong element size or loop bounds.** | Stepping by 4 for 2-byte elements, or running `i` from 1 to 4 when the array has indices 0 to 3, gives wrong addresses. | Re-derive each address from `base + i × size`, and check the first and last `i`. |
| **Other memory traffic is invisible.** | The processor also fetches the program's own instructions from memory, which this trace does not list. | This trace covers *data* accesses of the array only. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] **Problem 1 (unassisted).** Array `c` has 4 elements of 4 bytes each, starting at `0x0200`, holding 2, 8, 1, 5. The loop runs **backwards**:
>
> 
>
```
sum = 0
for i from 3 down to 0:
    sum = sum + c[i]
```
>
> Build a before-and-after trace table. Then give (a) the address trace, in order, (b) the final `sum`, (c) the final contents of `c`, and (d) how many array addresses appear in the trace, versus how many times the name `sum` appears in the loop body.

> [!check]- Answer & Why
>
| Step | `i` | `sum` before | Address = `0x0200 + i×4` | Value read | `sum` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 0 | `0x020C` | 5 | 5 |
| 2 | 2 | 5 | `0x0208` | 1 | 6 |
| 3 | 1 | 6 | `0x0204` | 8 | 14 |
| 4 | 0 | 14 | `0x0200` | 2 | 16 |
>
> (a) `0x020C, 0x0208, 0x0204, 0x0200`. (b) `sum = 16`. (c) Still 2, 8, 1, 5. (d) 4 array addresses, while `sum` is named twice in the body (once on each side of the `=`) and produces no array address.
>
> **Why.** Running the loop backwards reverses the order of the trace but not its content, because the address still comes from `base + i × size`. The final sum matches the forward case because adding the same numbers in a different order gives the same total. The trace's order matters for later topics, but the arithmetic result does not change.

> [!question] **Problem 2 (transfer, a case where the array does change).** Array `d` has 3 elements of 4 bytes each, starting at `0x3000`, holding 10, 20, 30.
>
> 
>
```
for i in 0..2:
    d[i] = d[i] + 1
```
>
> List the address trace in order, marking each access as a read (R) or write (W). Then give the final contents of `d`, and say in one sentence how this differs from Problem 1.

> [!check]- Answer & Why  
> **Address trace:** R `0x3000`, W `0x3000`, R `0x3004`, W `0x3004`, R `0x3008`, W `0x3008`.  
> **Final `d`:** 11, 21, 31.
>
> **Why.** Each pass reads the old value, adds 1 to the copy, and then writes the result back to the *same* cell, so the same address appears twice in a row, once for the read and once for the write. The difference from Problem 1 is that here a step writes into the array, so the "Array changed?" column would say *yes*. Even so, the read itself did not change the cell. The change came from the separate write that followed it.

---

### Retention Anchors

**Decision triggers**

- "Predict what code does or touches" → list the state, make one row per step, and fill before/after columns.
- "List the addresses" → compute `base + index × size` for each iteration, and write the results in loop order.

**Invariants**

- The "after" of one row equals the "before" of the next.
- A **read** copies a value out and leaves memory unchanged. Only a **write** changes memory.
- The address spacing equals the element size.

**Common error traps**

- Counting every variable name in the code as a memory access. Only the array reads (and writes) go in the address trace.
- Spacing addresses by the wrong size, or forgetting that hex `C` means 12.
- Treating a source-level trace as the exact hardware behavior. It shows logical accesses, and a compiler may keep values inside the processor and skip some memory reads.

**Next:** the following unit (ch00.it06) turns to time, clock rates, and weighted averages.

## Time, Clock Rates, and Weighted Averages

## Time, Clock Rates, and Weighted Averages

### Advance Organizer

**Where you are.** This is the last pre-training unit before you start building circuits. You can already trace which addresses a loop visits. Now you will learn to say **how long** things take.

**What you bring:**

- **Arithmetic:** you can divide, find a remainder, and turn a percentage into a decimal (90% = 0.9).
- **Linear equations:** you can rearrange something like $4 + 100f = 9$ to find $f$.

**The problem this solves.** To compare two hardware designs, you need to answer three questions:

1. How long is one hardware time step?
2. How many of those steps does a given delay use up?
3. What does an operation cost *typically*, when it is sometimes fast and sometimes slow?

> [!question] Entry Prediction  
> A program reads memory 1,000 times. **950 reads take 2 ns** each and **50 reads take 100 ns** each. (An "ns" is a very short unit of time, defined below.)
>
> Which is closest to the average time per read? Commit to one before opening the answer.
>
> (a) 2 ns (b) 7 ns (c) 51 ns

> [!check]- Answer & Why  
> **(b).** The total time is $950 \times 2 + 50 \times 100 = 6900$ ns. Shared over 1,000 reads, that is **6.9 ns**.
>
> - **51 ns** is the halfway point between 2 and 100. It treats the two kinds of read as equally common, but fast reads happen 19 times as often.
> - **2 ns** ignores the slow reads. They are rare, but they contribute 5,000 of the 6,900 ns.

---

### Concrete-to-Abstract Model

#### 1. A trip you can count

Your trip takes **20 minutes on nine days out of ten** and **70 minutes on the tenth**.

| Kind of day | How many days | Minutes each | Minutes in total |
| --- | --- | --- | --- |
| Normal | 9 | 20 | 180 |
| Bad | 1 | 70 | 70 |
| **All** | **10** |  | **250** |

The average is the total shared equally over all the days: $250 \div 10 = 25$ minutes.

You can get the same result using **fractions**. Normal days are $9/10 = 0.9$ of all days, and bad days are $0.1$:

$$
0.9 \times 20 + 0.1 \times 70 = 18 + 7 = 25
$$

This is a **weighted average**: each cost counts in proportion to how often it happens. That proportion is its **weight**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>Weighted average compared with midpoint (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle">Weighted average vs. midpoint (svg_diagram)</text>  
<line x1="60" y1="80" x2="580" y2="80" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="80" r="12" />  
<circle cx="580" cy="80" r="5" />  
<text x="60" y="55" text-anchor="middle">20 min, 9 days</text>  
<text x="580" y="55" text-anchor="middle">70 min, 1 day</text>  
<path d="M112 84 L104 102 L120 102 Z" />  
<text x="112" y="120" text-anchor="middle">average 25</text>  
<line x1="320" y1="65" x2="320" y2="102" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4" />  
<text x="320" y="120" text-anchor="middle">midpoint 45 (not the average here)</text>  
</svg>

Picture the line as a seesaw. The heavier end (nine days) pulls the balance point toward itself.

#### 2. Very short times

Hardware works in tiny fractions of a second, so we need smaller units.

| Unit | Symbol | How many fit in 1 second |
| --- | --- | --- |
| second | s | 1 |
| **nanosecond** | ns | 1,000,000,000 (one billion) |
| **picosecond** | ps | 1,000,000,000,000 (one trillion) |

The key step is **1 ns = 1,000 ps**. So $0.5$ ns is $500$ ps, and $250$ ps is $0.25$ ns.

#### 3. The clock

A computer's **clock** produces a steady, repeating tick that paces the hardware's steps.

- A **cycle** is the stretch from one tick to the next.
- The **clock period** is how long one cycle lasts.
- The **clock rate**, or **frequency**, is how many cycles happen per second. It is measured in hertz (Hz). **1 GHz** (gigahertz) means one billion cycles per second.

At 2 GHz, two billion equal cycles share one second. One second is one billion ns, so each cycle gets

$$
\frac{1{,}000{,}000{,}000 \text{ ns}}{2{,}000{,}000{,}000 \text{ cycles}} = 0.5 \text{ ns per cycle}
$$

The billions cancel, which gives a shortcut:

$$
\text{period in ns} = \frac{1}{\text{rate in GHz}}
$$

| Clock rate | Period in ns | Period in ps |
| --- | --- | --- |
| 1 GHz | 1 | 1,000 |
| 2 GHz | 0.5 | 500 |
| 4 GHz | 0.25 | 250 |

A faster clock means **more** ticks per second, so each cycle is **shorter**.

#### 4. Turning a delay into a cycle count

A **delay** is the time something takes to produce its result. In this unit we assume that the delay starts exactly on a tick, and that the result can only be used on a tick.

Take a 1,300 ps delay on a 2 GHz clock (500 ps period). Division gives **2 full periods, remainder 300 ps**. The leftover 300 ps still needs a third cycle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 160" role="img" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>A 1300 ps delay occupies three 500 ps cycles (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle">1300 ps delay on a 500 ps clock (svg_diagram)</text>  
<rect x="60" y="48" width="442" height="16" opacity="0.6" />  
<text x="281" y="40" text-anchor="middle">delay: 1300 ps</text>  
<rect x="502" y="48" width="68" height="16" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="536" y="40" text-anchor="middle">waiting</text>  
<line x1="60" y1="95" x2="570" y2="95" stroke="currentColor" stroke-width="2" />  
<path d="M60 75 V110 M230 75 V110 M400 75 V110 M570 75 V110" stroke="currentColor" stroke-width="2" />  
<text x="60" y="128" text-anchor="middle">0 ps</text>  
<text x="230" y="128" text-anchor="middle">500 ps</text>  
<text x="400" y="128" text-anchor="middle">1000 ps</text>  
<text x="570" y="128" text-anchor="middle">1500 ps</text>  
<text x="145" y="150" text-anchor="middle">cycle 1</text>  
<text x="315" y="150" text-anchor="middle">cycle 2</text>  
<text x="485" y="150" text-anchor="middle">cycle 3</text>  
</svg>

So the rule is: **divide the delay by the period, and if there is any remainder, round up.** An exact division needs no rounding: $1000 \div 500 = 2$ cycles.

#### 5. The whole chain

```mermaid
flowchart TD
    A["Clock rate in GHz"] -->|"1 ÷ rate"| B["Period in ns"]
    B --> D["Delay ÷ period, round up"]
    C["Delay of each case in ns"] --> D
    D --> E["Cycles for each case"]
    F["Count of each case"] -->|"count ÷ total"| G["Fraction of each case"]
    E --> H["Add up: fraction × cycles"]
    G --> H
    H --> I["Average cycles"]
    I -->|"× period"| J["Average time in ns"]
```

**What always holds:**

- Period (ns) × rate (GHz) = 1.
- The fractions of all the cases add to 1.
- Average = (fraction × cost) for each case, all added together.
- The average lies between the smallest and largest cost.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** a 2 GHz clock. Out of 200 memory reads, 180 take 1.5 ns and 20 take 60 ns. Find the average cost in cycles and in ns.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Period | $1 \div 2 = 0.5$ ns | Cycles can't be counted until you know how long one is. |
| 2. Fast cycles | $1.5 \div 0.5 = 3$ | Exact division, so no rounding. |
| 3. Slow cycles | $60 \div 0.5 = 120$ | Same rule, applied to the other case. |
| 4. Fractions | $180/200 = 0.9$ and $20/200 = 0.1$ | These are the weights. Check: they add to 1. |
| 5. Weighted average | $0.9 \times 3 + 0.1 \times 120 = 2.7 + 12 = 14.7$ cycles | Each cost counts as often as it happens. |
| 6. Back to time | $14.7 \times 0.5 = 7.35$ ns | Cycles × time per cycle = time. |

**Check by totals:** $(180 \times 1.5 + 20 \times 60) \div 200 = 1470 \div 200 = 7.35$ ns. ✓

An average of 14.7 cycles is fine even though no single read takes 14.7 cycles. **Round each case's delay up, but don't round the average.**

#### Faded example

> [!question] Your turn: fill in the blanks  
> **Given:** a 4 GHz clock. Out of 500 reads, 400 take 0.7 ns and 100 take 12 ns.
>
> 1. Period = $1 \div 4 = 0.25$ ns *(done for you)*
> 2. Fast cycles = ______
> 3. Slow cycles = ______
> 4. Fractions = ______ and ______
> 5. Average cycles = ______
> 6. Average time = ______ ns

> [!check]- Answer & Why  
> 2. $0.7 \div 0.25 = 2.8$, so round up to **3 cycles**. After 2 cycles only 0.5 ns has passed, and the result isn't ready.  
> 3. $12 \div 0.25 = $ **48 cycles**, an exact division.  
> 4. $400/500 = $ **0.8** and $100/500 = $ **0.2**.  
> 5. $0.8 \times 3 + 0.2 \times 48 = 2.4 + 9.6 = $ **12 cycles**.  
> 6. $12 \times 0.25 = $ **3 ns**.
>
> If you average the raw delays you get $0.8 \times 0.7 + 0.2 \times 12 = 2.96$ ns. The gap from 3 ns is the time spent waiting for the next tick on fast reads.

#### Misconception repair: "the average is halfway between fast and slow"

**This is false in general.** Test it on the trip. If the average really were 45 minutes, ten days would total $10 \times 45 = 450$ minutes. You actually travelled 250.

Keep the two costs the same and change only **how often** the bad day happens:

| Bad days out of 10 | Average (min) | Midpoint (min) |
| --- | --- | --- |
| 0 | 20 | 45 |
| 1 | 25 | 45 |
| **5** | **45** | 45 |
| 9 | 65 | 45 |
| 10 | 70 | 45 |

The midpoint is correct **only for a 50/50 mix**. It never looks at the counts, so it cannot respond when they change.

#### A second trap: rounding cycles to the nearest whole number

A delay of 2.2 periods needs **3** cycles, not 2. At the second tick, the result still isn't ready.

#### Where the model stops

- **An average hides the worst case.** The trip averages 25 minutes, but leaving only 25 minutes makes you 45 minutes late on a bad day.
- **An average belongs to the mix you measured.** A different program or a different month can have different fractions, and therefore a different average.
- **The period rule describes one clock rate.** Real processors can change their clock rate while running, for example to save power. Calculate each stretch with the rate in effect then.
- **Not every delay is fixed in nanoseconds.** Some steps are fixed in *cycles*, so their time shrinks when the clock speeds up. Check which kind you were given.

---

### Exit Check (Production & Transfer)

Answer on paper before opening any key.

> [!question] 1. Explain the cause  
> A friend says: "A fast read costs 2 cycles and a slow one costs 100, so a typical read costs 51."
>
> (a) Why is this unjustified, and when would it be right?
>
> (b) Why does a fixed 40 ns delay cost more cycles at 4 GHz than at 2 GHz?

> [!check]- Answer & Why  
> **(a)** The claim leaves out how often each kind of read happens. The average is the total cost divided by the number of reads, so the more common kind contributes more copies of its cost to the total. The value 51 is right only if half the reads are fast and half are slow.
>
> **(b)** At 4 GHz each cycle is 0.25 ns instead of 0.5 ns. The delay is still 40 ns, so more of the shorter cycles are needed to cover it: $40 \div 0.25 = 160$ cycles, compared with $40 \div 0.5 = 80$. The delay itself has not become slower in time.

> [!question] 2. Apply it to a loop  
> A loop reads 32 array elements, each 4 bytes, in order, starting at address `0x1000`. The clock is **2.5 GHz**.
>
> Assume this rule: the first read in each 16-byte block (blocks start at `0x1000`, `0x1010`, and so on) takes **40 ns**. Every other read takes **1 ns**.
>
> Find the average cycles per read, the average time per read, and the longest single read.

> [!check]- Answer & Why
>
> - **Counts:** $32 \times 4 = 128$ bytes, which is $128 \div 16 = 8$ blocks. So there are **8 slow** reads and $32 - 8 = $ **24 fast** reads. The address trace gives you the mix.
> - **Period:** $1 \div 2.5 = 0.4$ ns.
> - **Cycles:** slow is $40 \div 0.4 = 100$. Fast is $1 \div 0.4 = 2.5$, rounded up to **3**.
> - **Fractions:** $8/32 = 0.25$ and $24/32 = 0.75$.
> - **Average:** $0.25 \times 100 + 0.75 \times 3 = 25 + 2.25 = $ **27.25 cycles**, which is $27.25 \times 0.4 = $ **10.9 ns**.
> - **Longest read:** **100 cycles (40 ns)**. The average does not reveal this.

> [!question] 3. Work backwards  
> A fast read costs 4 cycles and a slow read costs 104. You need an average of **9 cycles or less**. What is the largest fraction of reads that may be slow?

> [!check]- Answer & Why  
> Let $f$ be the slow fraction. The fast fraction must then be $1 - f$, because the two add to 1.
>
> $$
> 4(1 - f) + 104f = 9
> $$
>
>
>
> $$
> 4 + 100f = 9
> $$
>
>
>
> $$
> f = 0.05
> $$
>
> At most **5%** of reads may be slow. Each slow read costs an *extra* 100 cycles, so every additional 1% of slow reads adds 1 cycle to the average. That is why a rare event can matter so much.

---

### Retention Anchors

**Core primitives**

- 1 ns = 1,000 ps, and 1 s = 1,000,000,000 ns.
- Period (ns) = 1 ÷ rate (GHz). So 2 GHz means 0.5 ns, or 500 ps.
- Cycles = delay ÷ period, rounded up (under this unit's tick assumption).
- Weighted average = the sum of fraction × cost.

**Causal edges**

- Higher clock rate → shorter period → more cycles for the same delay in ns.
- More frequent case → larger weight → average pulled toward its cost.
- Rare but very costly case → can still dominate the total.

**Boundary conditions**

- The midpoint equals the average of two costs only when they occur equally often.
- An average does not tell you the worst case.
- An average is only as representative as the mix it was measured on.

**Next:** you begin building the hardware itself, starting with switches and signals.

## Chapter 0 Synthesis: Pre-training: Bits, Addresses, Traces, and Time

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Bits with agreed place values"] --> B["n bits give 2^n patterns"]
    A --> C["Group 4 bits into 1 hex digit"]
    C --> D["Byte: 8 bits, 2 hex digits"]
    B --> E["Bit fields: high bits pick group, low bits pick position"]
    D --> F["Memory: one address names one byte"]
    E --> F
    F --> G["Element address = base + index x size"]
    G --> H["Trace table: ordered reads, writes, state changes"]
    E --> I["Classify each access by block or group"]
    H --> I
    I --> J["Fraction of accesses in each case"]
    J --> K["Weighted average cost"]
    L["Clock rate sets period"] --> M["Delay in ns becomes cycles, rounded up"]
    M --> K
```

The chain to remember is that **bits name things, addresses locate them, traces record what gets touched, and time says what that costs.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| Pattern count $2^n$ vs. largest value $2^n - 1$ | Asking how many things can be named | Asking for the biggest unsigned number | Off by one, because zero uses a pattern |
| Bits needed vs. number of items | Sizing a field: smallest $n$ with $2^n \ge N$ | Counting what must be named | Doubling the bits when the items double |
| Address vs. value | Asking *where* a byte is | Asking *what* it holds | Changing an address when only the content changed |
| Element index vs. byte address | Saying which element, as in `a[3]` | Saying where it starts: base $+ 3 \times$ size | Stepping by 1 through 4-byte elements |
| Bit slicing vs. division | The group size is $2^k$, so take the low $k$ bits | Any group size, using quotient and remainder | Slicing for a group size such as 10 |
| Read vs. write | A value is copied out of memory | A value in memory is replaced | Letting a read change memory, or logging register-only work as an access |
| Delay in ns vs. delay in cycles | Stating physical time | Counting clock ticks at a given rate | Comparing cycle counts across different clock rates |
| Weighted average vs. midpoint | Cases occur with different frequencies | Only two cases, occurring equally often | Treating a rare case as half the work |

### Interleaved Practice Set

> [!question] Problem 1: The same loop, a different start  
> A loop reads an array of eight 4-byte elements in order, starting at base `0x40`. The first access to each 16-byte block takes 50 ns. Every other access takes 2 ns. No block has been accessed before the loop starts, and the clock is 2 GHz.
>
> 1. What is the average access time in ns and in cycles?
> 2. What changes if the base is `0x48`?

> [!check]- Answer & Why  
> **Base `0x40`.** The addresses are `0x40, 0x44, 0x48, 0x4C, 0x50, 0x54, 0x58, 0x5C`. A 16-byte block has $2^4$ bytes, so the low hex digit is the position and the digits above it are the block. That gives blocks 4 and 5.
>
> There are 2 slow and 6 fast accesses:
>
> $$
> \frac{2(50) + 6(2)}{8} = 14 \text{ ns}
> $$
>
> The period is 0.5 ns, so the average is **28 cycles**.
>
> **Base `0x48`.** The addresses run from `0x48` to `0x64`, which touches blocks 4, 5, and 6:
>
> $$
> \frac{3(50) + 5(2)}{8} = 20 \text{ ns} = 40 \text{ cycles}
> $$
>
> **Why it matters:** both bases are 4-byte aligned and the loop does the same number of reads. Only the position relative to the block boundaries changed.

> [!question] Problem 2: One byte, two fields  
> A system has 40 sensors, labeled 0 to 39. Each message is one byte. The low bits hold the sensor ID, using as few bits as possible, and the remaining high bits hold a status code.
>
> How many status codes are possible? Is the message `0xAB` valid?

> [!check]- Answer & Why  
> Since $2^5 = 32 < 40 \le 2^6 = 64$, the ID needs **6 bits**. That leaves 2 bits, so there are **4 status codes**.
>
> `0xAB` is `1010 1011`. Split it as `10 | 101011`:
>
> - Status is `10`, which is 2.
> - Sensor ID is $32 + 8 + 2 + 1 = 43$.
>
> The message is **invalid**, because there is no sensor 43. A 6-bit field has 64 patterns, but this system gives meaning to only 40 of them.
>
> The split falls inside a hex digit, so you must expand to bits before slicing.

> [!question] Problem 3: What did memory see?  
> Array `a` holds 4-byte integers at base `0x1008`, with `a[0] = 9` and `a[1] = 7`. The variables `x` and `y` are kept inside the processor.
>
> 
>
```c
x = a[1];
a[0] = x + a[0];
x = x + 1;
y = a[0];
```
>
> Give the memory access trace and the final state. Then write `y` in hex.

> [!check]- Answer & Why
>
| Statement | Memory accesses | `x` | `y` | `a[0]` | `a[1]` |
| --- | --- | --- | --- | --- | --- |
| Start | none | ? | ? | 9 | 7 |
| `x = a[1]` | Read `0x100C` | 7 | ? | 9 | 7 |
| `a[0] = x + a[0]` | Read `0x1008`, then write `0x1008` | 7 | ? | 16 | 7 |
| `x = x + 1` | none | 8 | ? | 16 | 7 |
| `y = a[0]` | Read `0x1008` | 8 | 16 | 16 | 7 |
>
> `y` is **`0x10`**, which means sixteen, not ten.
>
> Changing `x` does not change `a[1]`, because the read made a copy. Which of the four bytes at `0x1008` to `0x100B` holds the `0x10` depends on the machine's byte order.

> [!question] Problem 4: Mapping a region  
> A 4 KiB memory region starts at `0x3000`.
>
> 1. What is its last byte address?
> 2. How many 4-byte words fit in it?
> 3. If it is divided into 256-byte chunks, which chunk and position hold address `0x3A7C`?

> [!check]- Answer & Why
>
> 1. 4 KiB is $2^{12}$ = `0x1000` bytes. The last address is `0x3000 + 0x1000 - 1` = **`0x3FFF`**.
> 2. $2^{12} / 2^2 = 2^{10}$ = **1,024 words**.
> 3. The offset in the region is `0xA7C`. A 256-byte chunk uses the low 8 bits, or two hex digits. That gives **chunk 10** (`0xA`) and **position 124** (`0x7C`).
>
> The "minus 1" is there because the first byte is at offset 0.

### Novel Transfer Challenge

> [!question] Drawing on a tiny screen  
> A black-and-white screen is 64 pixels wide and 32 pixels tall. Each pixel is 1 bit. Pixels are stored row by row, starting at address `0x100`. Within a byte, the leftmost pixel is bit 0.
>
> A program turns on the pixels in **column 10, rows 2, 3, and 4**. For each pixel, it reads the byte, sets one bit, and writes the byte back. The three bytes it will touch currently hold `0x00`, `0x81`, and `0x04`, in row order.
>
> Each read or write takes 15 ns, the clock is 0.5 GHz, and each access takes a whole number of cycles. Accesses happen one at a time. Ignore the time needed to set the bit.
>
> 1. How many bytes does the screen occupy?
> 2. Which addresses and which bit are touched?
> 3. What are the new byte values?
> 4. How many cycles do the memory accesses take?
> 5. Why not write the new pixel without reading first?

> [!check]- Answer & Why  
> **1. Size.** $64 \times 32 = 2^6 \times 2^5 = 2^{11}$ bits. Dividing by $2^3$ gives $2^8$ = **256 bytes**, from `0x100` to `0x1FF`.
>
> **2. Location.** The pixel number is $\text{row} \times 64 + \text{column}$. Divide by 8: the quotient is the byte offset and the remainder is the bit.
>
| Row | Pixel number | Byte offset, bit | Address | Before | After |
| --- | --- | --- | --- | --- | --- |
| 2 | 138 | 17, bit 2 | `0x111` | `0x00` | `0x04` |
| 3 | 202 | 25, bit 2 | `0x119` | `0x81` | `0x85` |
| 4 | 266 | 33, bit 2 | `0x121` | `0x04` | `0x04` |
>
> The addresses are 8 apart because one row is 64 bits, or 8 bytes.
>
> **3. Values.** Bit 2 has weight 4. Add 4 only if that bit is currently 0. In row 4 it is already 1, so the value stays the same, although the program still writes it.
>
> **4. Time.** The period is 2 ns. Each access needs $15 / 2 = 7.5$, rounded up to **8 cycles**. Three reads and three writes make $6 \times 8$ = **48 cycles**, or 96 ns.
>
> Rounding only the 90 ns total would give 45 cycles, which is wrong because each access occupies whole cycles.
>
> **5. Why read first.** An address names a whole byte, which here holds 8 pixels. Writing `0x04` to `0x119` would set the target pixel but erase the two pixels already on in `0x81`.


# Boolean Logic: From Switches to Designed Circuits

## Switches, Signals, and the First Three Gates

## Switches, Signals, and the First Three Gates

### Advance Organizer

Every part of a computer you will study later, the arithmetic unit, the caches, the pipeline, is built from tiny circuits that make yes/no decisions from electrical signals. Before we can design any of them, we need answers to two questions:

1. **How does a messy electrical quantity become a clean "0" or "1"?**
2. **How do we write down a decision rule so exactly that nobody can misread it?**

This unit answers both with one concrete object, a bulb wired to two switches. By the end you will know three basic decision rules (AND, OR, NOT) and a table format, the **truth table**, that lists every case of a rule.

**Refresher from ch00.it01:** $n$ bits can hold $2^n$ different patterns, and counting through them in binary place-value order visits each pattern exactly once. That fact returns when we count table rows.

---

> [!question] Entry Prediction  
> A battery, a lamp, and two switches (A and B) are wired in one single loop, so current has only one route: battery → A → B → lamp → battery. ("Current" is the flow of electricity; the lamp lights only while current flows through it.)
>
> Now rewire so A and B sit on two *separate side-by-side routes* between the same two points, so current can take either one. For each wiring, which of the four switch combinations (A open/closed × B open/closed) light the lamp? Commit to a guess before reading on. ("Closed" means the switch lets current pass; "open" means it blocks it.)
>
> > [!check]- Answer & Why  
> > **One loop (called *series*):** only "A closed and B closed" lights the lamp. Current has a single route, and any open switch breaks it.  
> > **Side-by-side routes (called *parallel*):** the lamp lights in three combinations: A only, B only, or both closed. Either route alone completes the circuit.  
> > Hold on to the "both closed" case in the parallel wiring. It is where a common misunderstanding lives, and we will return to it.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the bulb circuit

Give each switch a number: **1 = closed** (current can pass), **0 = open**. Give the lamp a number too: **1 = lit**, **0 = dark**. The switches are the **inputs** (what we control), and the lamp is the **output** (what results).

(svg_diagram) Two wirings of the same two switches and lamp:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Series wiring (left) needs both switches closed; parallel wiring (right) needs at least one closed</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<rect x="20" y="90" width="50" height="40" />  
<path d="M45 90 V50 H80" /><rect x="80" y="38" width="50" height="24" />  
<path d="M130 50 H150" /><rect x="150" y="38" width="50" height="24" />  
<path d="M200 50 H260 V88" /><circle cx="260" cy="110" r="22" />  
<path d="M260 132 V170 H45 V130" />  
<rect x="350" y="90" width="50" height="40" />  
<path d="M375 90 V70 H410 M410 40 V100" />  
<path d="M410 40 H430" /><rect x="430" y="28" width="50" height="24" /><path d="M480 40 H520" />  
<path d="M410 100 H430" /><rect x="430" y="88" width="50" height="24" /><path d="M480 100 H520" />  
<path d="M520 40 V100 M520 70 H560" /><circle cx="582" cy="70" r="22" />  
<path d="M604 70 H620 V170 H375 V130" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="45" y="115">battery</text>  
<text x="105" y="55">A</text><text x="175" y="55">B</text><text x="260" y="114">lamp</text>  
<text x="150" y="192">SERIES: one route</text>  
<text x="375" y="115">battery</text>  
<text x="455" y="45">A</text><text x="455" y="105">B</text><text x="582" y="74">lamp</text>  
<text x="500" y="192">PARALLEL: two routes</text>  
</g>  
</svg>

#### Stage 2 — Representational: write down every case

A **truth table** lists every combination of input values (one combination per **row**) and the output for each. With two inputs there are $2^2 = 4$ rows, so we list them in binary counting order: 00, 01, 10, 11.

| A | B | Series lamp | Parallel lamp |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

Read it by rows and columns: pick the row matching your switches, then read across to the lamp column.

#### Stage 3 — Abstract: name the rules

- **AND:** output is 1 only when *every* input is 1. (Series wiring.)
- **OR:** output is 1 when *at least one* input is 1. (Parallel wiring.)
- **NOT:** one input; output is the opposite. A NOT circuit can be built from a *normally-closed push button*: it passes current until you press it. Pressed (input 1) gives lamp 0; not pressed (input 0) gives lamp 1.

| A | NOT A |
| --- | --- |
| 0 | 1 |
| 1 | 0 |

A **gate** is a small circuit that implements one such rule: voltages in, a voltage out. For now we describe rules in plain words, not symbols.

---

### First-Principles Mechanism & Misconceptions

#### What a "0" and a "1" physically are

Real circuits do not carry the digits 0 and 1. They carry **voltage**, the electrical "push" at a point on a wire, measured in volts (V). We *agree* that certain voltage ranges mean 0 and others mean 1. The numbers below are typical of one common 3.3 V circuit family; other families use other thresholds. [Inference: treat the exact numbers as illustrative, not universal.]

(svg_diagram) Voltage ranges for a 3.3 V example family:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Voltage axis: below 0.8 V reads as 0, above 2.0 V reads as 1, the middle is undefined</title>  
<rect x="150" y="20" width="200" height="95" fill="`#cfe8cf`" stroke="#333" />  
<rect x="150" y="115" width="200" height="87" fill="`#f3c9c9`" stroke="#333" />  
<rect x="150" y="202" width="200" height="58" fill="`#cfd9f0`" stroke="#333" />  
<g fill="#111" text-anchor="middle">  
<text x="250" y="72">valid 1</text>  
<text x="250" y="152">UNDEFINED</text>  
<text x="250" y="165">(do not trust)</text>  
<text x="250" y="235">valid 0</text>  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="142" y="25">3.3 V</text><text x="142" y="119">2.0 V</text>  
<text x="142" y="206">0.8 V</text><text x="142" y="264">0 V</text>  
</g>  
<text x="370" y="72" fill="currentColor">at or above 2.0 V reads as 1</text>  
<text x="370" y="160" fill="currentColor">0.8 V to 2.0 V: could read either way</text>  
<text x="370" y="235" fill="currentColor">at or below 0.8 V reads as 0</text>  
</svg>

The undefined middle exists on purpose: it gives a safety gap so small electrical noise cannot flip a 0 into a 1.

> **Boundary condition.** A signal is a valid 0 or 1 only once its voltage has **settled** outside the undefined middle. When an input changes from 0 to 1, its voltage passes *through* the middle on the way. Read it mid-trip and the answer is unreliable, so a gate's output counts only after its inputs have settled.

#### Misconception 1: "OR means one or the other, but not both"

> [!question] Predict  
> Parallel wiring, both switches closed (A = 1, B = 1). Does the lamp light?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** It lights (row 11 of the parallel column above). Both routes carry current, and the lamp does not care how many routes are open.  
> > **Repair:** Logic OR means **at least one** input is 1, so "both" is included. Everyday English is ambiguous ("soup *or* salad" usually means pick one), but the logic gate is not. A rule that is 1 for "exactly one input" has a *different* truth table (0, 1, 1, 0). It is not OR, and we will meet it later.

#### Misconception 2: "A 0 means no wire or no signal"

> [!question] Predict  
> An input wire is connected to nothing at all, just dangling. Is it a 0?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** No. A disconnected wire has no controlled voltage; stray electricity can push it anywhere, including into the undefined middle.  
> > **Repair:** A logic 0 is an *actively provided* low voltage (at or below 0.8 V in our example), held there by something connected to the wire. 0 is a signal, just a low one. "Nothing connected" is not a value.

---

### Worked Example: a two-gate rule

**Rule:** "The lamp is on when switch A is closed **AND** button B is **NOT** pressed."

Two gates are involved, so we add a **helper column** and fill it before the output.

1. List the four rows in binary order: AB = 00, 01, 10, 11.
2. Compute the helper, NOT B. This is the opposite of B in every row.
3. The output is AND of A and (NOT B): 1 only if both are 1.

| A | B | NOT B | Lamp |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | 0 |

*Why only one lit row:* AND demands both of its inputs be 1. Row 00 fails because A is 0; rows 01 and 11 fail because NOT B is 0; only row 10 satisfies both.

### Faded Examples

> [!question] Faded 1 (three switches in series)  
> Three switches A, B, C are in series with a lamp. (a) How many rows does the truth table have? (b) In which rows is the lamp on?
>
> > [!check]- Answer & Why  
> > (a) $2^3 = 8$ rows. (b) Only the row A=1, B=1, C=1. Series means AND, and AND is 1 only when *every* input is 1, however many inputs there are.

> [!question] Faded 2 (finish the table)  
> Rule: "Lamp on when A is closed **OR** button B is **NOT** pressed." Fill the lamp column for rows AB = 00, 01, 10, 11. Start with the helper column NOT B.
>
> > [!check]- Answer & Why  
> > NOT B column: 1, 0, 1, 0. Lamp: **1, 0, 1, 1**. Row 00 lights because NOT B = 1 (OR needs just one). Row 01 is dark because *both* OR inputs are 0 (A = 0, NOT B = 0). Rows 10 and 11 light because A = 1.

---

### Contrasting Cases

| Case | Wiring or rule | Truth table (rows 00, 01, 10, 11) | Verdict |
| --- | --- | --- | --- |
| Example 1 | Series switches | 0, 0, 0, 1 | **AND**: all inputs must be 1 |
| Example 2 | Parallel switches | 0, 1, 1, 1 | **OR**: at least one input is 1 |
| Example 3 | Normally-closed button | input 0 → 1, input 1 → 0 | **NOT**: output is the opposite |
| **Non-example** | "Lamp on when exactly one switch is closed" | 0, 1, 1, **0** | Not OR: it differs in row 11. It is also not AND. None of our three gates alone makes it. |

**What to notice:** the *only* thing separating AND, OR, and the non-example is a pattern in the output column. That is why the truth table is the reliable tool: it reveals whether a rule matches a gate row by row, without trusting English wording.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why series wiring behaves as AND and parallel wiring as OR, mentioning current routes.
>
> > [!check]- Answer & Why  
> > In series there is exactly one route, so every switch on it must be closed (all inputs 1). In parallel each switch guards its own route, so one closed switch gives current a complete path (at least one input 1). The causal factor is the number of complete routes available, not the number of switches.

> [!question] 2. Discrimination  
> A signal on a wire measures 1.4 V in our 3.3 V example family (0 to 0.8 V reads as 0, 2.0 V and up reads as 1). (a) Is it a 0, a 1, or neither? (b) A classmate says "a 0 is when the wire carries no signal." Give one reason this is wrong.
>
> > [!check]- Answer & Why  
> > (a) Neither. 1.4 V lies in the undefined middle (0.8 V to 2.0 V), where circuits cannot be trusted to read it either way. (b) A valid 0 is an actively held low voltage (≤ 0.8 V). A disconnected wire has no controlled voltage and can float into the undefined range.

> [!question] 3. Novel transfer  
> A heater runs when the thermostat says "cold" (C = 1) **AND** the window is **NOT** open (W = 1 means open). Write the full truth table (rows CW = 00, 01, 10, 11), including a helper column.
>
> > [!check]- Answer & Why  
> > NOT W: 1, 0, 1, 0. Heater: **0, 0, 1, 0**. Only "cold and window closed" (C=1, W=0) runs the heater. Same structure as the worked example: one NOT, then one AND.

> [!question] 4. Spiral link (binary place value)  
> (a) A rule has 4 inputs. How many truth-table rows are there? (b) If rows are numbered from 0 in binary counting order, what are the four input values in row 11?
>
> > [!check]- Answer & Why  
> > (a) $2^4 = 16$ rows: $n$ inputs are $n$ bits, giving $2^n$ patterns, and a truth table must cover each one. (b) 11 in binary is 1011, so the inputs are 1, 0, 1, 1 (8 + 0 + 2 + 1 = 11).

---

### Retention Anchors

- **Primitives:** a valid 0 or 1 is a voltage settled outside the undefined middle range. AND = all inputs 1. OR = at least one input 1. NOT = opposite. A truth table has one row per input pattern: $2^n$ rows for $n$ inputs.
- **Causal edges:** series → one route → every switch needed → AND. Parallel → many routes → any one suffices → OR. Normally-closed button → pressing breaks the route → NOT. Voltage must settle before an output is trusted.
- **Refuted misconceptions:** OR *includes* "both" (the parallel lamp lights with both closed). 0 is an actively held low voltage, not "no wire" or "no signal."
- **Spiral:** binary place value gave the row count ($2^n$) and the row order.

## Tracing Gate Networks: XOR, NAND, NOR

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

## Truth Table to Circuit: Sum of Products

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

## Simplifying with Boolean Laws and De Morgan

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

## Karnaugh Maps and Don't-Cares

## Karnaugh Maps and Don't-Cares

### Advance Organizer

**Goal.** By the end of this unit you can take a truth table with 3 or 4 inputs, draw it as a grid, circle groups of cells, and read off a **minimal sum of products**. That means an OR of AND terms with as few terms as possible, and then as few literals as possible. A **literal** is one appearance of a variable, either plain ($B$) or inverted ($B'$, meaning NOT $B$).

**What you already have.**

- From ch01.it04 (Simplifying with Boolean Laws and De Morgan): two terms that differ only in one variable's inversion combine, as in $XY + XY' = X$.
- From ch01.it03 (Truth Table to Circuit: Sum of Products): each row with output 1 becomes one **minterm**, an AND that mentions every input, and you OR the minterms together.

**When to use this.** Use it when a sum-of-products circuit straight from a truth table is bigger than it needs to be, and you have only a few inputs. The map lets you *see* which terms combine instead of hunting for them with algebra.

> [!question] Entry Prediction  
> Four inputs $ABCD$ form a binary number, with place values 8, 4, 2, 1.
>
> - Rows 7 (`0111`) and 8 (`1000`) sit next to each other in the truth table.
> - Rows 5 (`0101`) and 7 (`0111`) do not.
>
> Which pair of minterms combines into one shorter term? Predict before opening.

> [!check]- Answer & Why  
> Only rows **5 and 7** combine. They differ in one bit, $C$:
>
> $$
> A'BC'D + A'BCD = A'BD(C' + C) = A'BD
> $$
>
> Rows 7 and 8 differ in all four bits, so no variable can be factored out. Being consecutive numbers says nothing about whether two rows combine. You need a layout where "touching" means "differs in exactly one bit".

### Conceptual Why + Worked Example

#### Idea 1: Neighbors must differ in exactly one bit

A **Karnaugh map** (K-map) is a truth table folded into a grid. Some inputs label the rows and the rest label the columns. Each cell is one truth-table row.

The trick is the order of the labels. We use **Gray-code order**, in which each label differs from the next in exactly one bit:

$$
00,\ 01,\ 11,\ 10
$$

```mermaid
flowchart LR
  A["CD = 00"] -->|"only D changes"| B["CD = 01"]
  B -->|"only C changes"| C["CD = 11"]
  C -->|"only D changes"| D["CD = 10"]
  D -->|"only C changes (wraparound)"| A
```

The order is a loop. The last label, `10`, also differs from the first, `00`, in just one bit. So the left and right edges of the map are neighbors, and so are the top and bottom edges.

**Misconception to drop: "columns count 00, 01, 10, 11."** In counting order, columns `01` and `10` would touch. Both of their bits differ, so combining them gives $C'D + CD'$. That is $C \oplus D$ (XOR), and neither variable disappears. A circle drawn there would be a false promise.

#### The cell numbers

Each cell's number still comes from binary place value (ch00.it01). For example, row `11` with column `01` is `1101`, which is $8 + 4 + 1 = 13$.

| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 0 | 1 | 3 | 2 |
| **01** | 4 | 5 | 7 | 6 |
| **11** | 12 | 13 | 15 | 14 |
| **10** | 8 | 9 | 11 | 10 |

Notice that 3 comes before 2, and that row `11` comes before row `10`. A 3-variable map uses $A$ for two rows and $BC$ for four columns, so its rows read 0, 1, 3, 2 and 4, 5, 7, 6.

#### Idea 2: Groups come in powers of two

| Rule | Why it is true |
| --- | --- |
| A group is a rectangle of 1, 2, 4, 8, or 16 cells | Each combining step merges two equal-sized blocks, so the size doubles |
| A group contains no 0 | Its term would output 1 where the table says 0 |
| Every 1 is in at least one group | A missed 1 would make the circuit output 0 there |
| Make each group as large as possible | Each doubling removes one literal |
| Use as few groups as possible | Each group costs one AND term |
| Groups may overlap and may wrap around edges | Covering a 1 twice changes nothing under OR, and edge cells differ in one bit |

In a 4-variable map, groups of 1, 2, 4, 8, and 16 cells give terms with 4, 3, 2, 1, and 0 literals. A group of 16 means the output is always 1. A group of 3 or 6 is illegal because no single AND term is true on exactly that many cells.

**To read a group,** keep each variable that stays the same across all its cells (plain if it is 1, inverted if it is 0). Drop each variable that changes.

#### The procedure

1. Fill the map from the truth table.
2. Find any 1 that has only one largest group available, and circle that group. You are forced to use it.
3. Cover the remaining 1s with as few large groups as possible.
4. Read one term from each group and OR the terms.
5. Check the result against the truth table.

#### Worked Example A: wraparound and overlap (3 variables)

**Problem.** $F(A,B,C) = 1$ on rows 0, 2, 4, 5, 6. Directly from the table, this takes 5 minterms of 3 literals each, or 15 literals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 200" width="100%" style="max-width:460px" role="img">  
<title>(svg_diagram) Three-variable Karnaugh map with a wraparound group of four and an overlapping pair</title>  
<g stroke="currentColor" stroke-width="1" fill="none" opacity="0.5">  
<path d="M80 60H400V180H80Z M160 60V180 M240 60V180 M320 60V180 M80 120H400" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="240" y="24">BC</text><text x="35" y="125">A</text>  
<text x="120" y="48">00</text><text x="200" y="48">01</text><text x="280" y="48">11</text><text x="360" y="48">10</text>  
<text x="62" y="95">0</text><text x="62" y="155">1</text>  
<text x="120" y="95">1</text><text x="200" y="95">0</text><text x="280" y="95">0</text><text x="360" y="95">1</text>  
<text x="120" y="155">1</text><text x="200" y="155">1</text><text x="280" y="155">0</text><text x="360" y="155">1</text>  
</g>  
<g fill="none" stroke="`#e8590c`" stroke-width="3">  
<path d="M76 66H144Q154 66 154 76V164Q154 174 144 174H76" />  
<path d="M404 66H336Q326 66 326 76V164Q326 174 336 174H404" />  
</g>  
<rect x="90" y="130" width="140" height="38" rx="12" fill="none" stroke="`#1c7ed6`" stroke-width="3" stroke-dasharray="8 4" />  
</svg>

*Solid orange: one group of four that wraps from the right edge to the left. Dashed blue: a pair.*

| Step | Action | Rationale |
| --- | --- | --- |
| 1 | Circle cells 0, 4, 2, 6 as **one** group | Columns `00` and `10` are neighbors. $C = 0$ throughout, while $A$ and $B$ change. Term: $C'$ |
| 2 | Pair cell 5 with cell 4 | Cell 4 is already covered, but reusing it lets 5 join a pair. $A = 1$ and $B = 0$ stay fixed. Term: $AB'$ |
| 3 | OR the terms | $F = C' + AB'$ |
| 4 | Check a 1 and a 0 | Row 5 (`101`): $AB' = 1$, correct. Row 7 (`111`): both terms are 0, correct |

The result has 3 literals instead of 15.

**Misconception to drop: "groups may not overlap or wrap."** Without overlap, cell 5 would be stuck alone as $AB'C$. Without wraparound, the group of four would split into two smaller groups. Both restrictions make the circuit bigger for no reason.

#### Idea 3: Don't-care inputs

**Binary-coded decimal (BCD)** stores one decimal digit, 0 to 9, in 4 bits. Four bits give 16 patterns, so codes 10 to 15 are left over.

If the surrounding system **guarantees** that those codes never arrive, nobody can observe what the circuit does for them. Such an input is called a **don't-care** and is marked **X**. For each X separately, you may treat it as 1 if that enlarges a group, or as 0 otherwise. You never *have* to cover an X.

#### Worked Example B: "Is this digit 5 or more?"

**Problem.** Output 1 for digits 5 to 9 and 0 for digits 0 to 4. Codes 10 to 15 never occur.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 265" width="100%" style="max-width:470px" role="img">  
<title>(svg_diagram) Four-variable Karnaugh map for decimal digits five and above with don't-cares</title>  
<g stroke="currentColor" stroke-width="1" fill="none" opacity="0.5">  
<path d="M90 60H330V252H90Z M150 60V252 M210 60V252 M270 60V252 M90 108H330 M90 156H330 M90 204H330" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="210" y="24">CD</text><text x="30" y="161">AB</text>  
<text x="120" y="48">00</text><text x="180" y="48">01</text><text x="240" y="48">11</text><text x="300" y="48">10</text>  
<text x="70" y="89">00</text><text x="70" y="137">01</text><text x="70" y="185">11</text><text x="70" y="233">10</text>  
<text x="120" y="89">0</text><text x="180" y="89">0</text><text x="240" y="89">0</text><text x="300" y="89">0</text>  
<text x="120" y="137">0</text><text x="180" y="137">1</text><text x="240" y="137">1</text><text x="300" y="137">1</text>  
<text x="120" y="185">X</text><text x="180" y="185">X</text><text x="240" y="185">X</text><text x="300" y="185">X</text>  
<text x="120" y="233">1</text><text x="180" y="233">1</text><text x="240" y="233">X</text><text x="300" y="233">X</text>  
</g>  
<rect x="94" y="160" width="232" height="88" rx="12" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<rect x="155" y="112" width="110" height="88" rx="12" fill="none" stroke="`#1c7ed6`" stroke-width="3" stroke-dasharray="8 4" />  
<rect x="215" y="117" width="110" height="78" rx="12" fill="none" stroke="`#2f9e44`" stroke-width="3" stroke-dasharray="2 4" />  
<g font-family="sans-serif" font-size="14">  
<text x="350" y="130" fill="`#1c7ed6`">dashed: BD</text>  
<text x="350" y="155" fill="`#2f9e44`">dotted: BC</text>  
<text x="350" y="215" fill="`#e8590c`">solid: A</text>  
</g>  
</svg>

| 1s to cover | Largest group | What stays fixed | Term |
| --- | --- | --- | --- |
| 8, 9 | The whole bottom half: cells 8 to 15 | $A = 1$ | $A$ |
| 5 | Cells 5, 7, 13, 15 | $B = 1$, $D = 1$ | $BD$ |
| 6 | Cells 6, 7, 14, 15 | $B = 1$, $C = 1$ | $BC$ |

Each group is forced, because each is the only largest group for at least one 1. Cell 7 is covered by both $BD$ and $BC$, which is fine.

$$
F = A + BD + BC
$$

**Check.** Digit 4 (`0100`) has $A = 0$, $C = 0$, $D = 0$, so $F = 0$. Digit 6 (`0110`) makes $BC = 1$, so $F = 1$.

**What the X's bought you:**

| Design | Expression | Literals |
| --- | --- | --- |
| Straight from the truth table | five 4-literal minterms | 20 |
| Map, treating codes 10 to 15 as 0 | $A'BD + A'BC + AB'C'$ | 9 |
| Map, using don't-cares | $A + BD + BC$ | 5 |

The finished circuit still produces a definite output for codes 10 to 15. Here it is always 1, because $A = 1$ for all of them. "Don't-care" describes your freedom while designing. It does not describe a third voltage or a random output.

### Faded Example

**Problem.** For a BCD input, output 1 for digits **0, 2, 7, 8**. Codes 10 to 15 never occur. The top half of the map is filled in for you.

| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 1 | 0 | 0 | 1 |
| **01** | 0 | 0 | 1 | 0 |
| **11** | ? | ? | ? | ? |
| **10** | ? | ? | ? | ? |

> [!question] Fill the missing steps
>
> 1. Fill rows `11` and `10`.
> 2. Find the largest group containing cell 0. (Look at all four edges.) Which cells are in it, and what is its term?
> 3. Find the largest group containing cell 7. What is its term?
> 4. Write $F$, then check digit 6.

> [!check]- Answer & Why  
> **1.**
>
| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **11** | X | X | X | X |
| **10** | 1 | 0 | X | X |
>
> Row `11` holds codes 12 to 15, all unused. In row `10`, digit 8 is a 1, digit 9 is a 0, and codes 11 and 10 are unused.
>
> **2.** The **four corners**: cells 0, 2, 8, 10. The map wraps left to right and top to bottom at once. Cell 10 is an X, used as 1 to complete the group. $B = 0$ and $D = 0$ stay fixed, so the term is $B'D'$.
>
> **3.** Cells **7 and 15**, giving $BCD$. Cell 15 is an X, used as 1. No group of four works, because each candidate would include a 0.
>
> **4.** $F = B'D' + BCD$. Digit 6 (`0110`) has $B = 1$, so $B'D' = 0$. It has $D = 0$, so $BCD = 0$. Therefore $F = 0$, which is correct.

### Boundary Conditions & Failure Modes

**1. A "never happens" promise that is false.** Suppose code 12 does arrive at the "5 or more" circuit. It outputs 1, with no warning that the input was not a digit. If the specification says invalid codes must give 0, those cells are **0s, not X's**, and the 9-literal design is the correct one. Smaller is only better if it still meets the requirement.

**2. Too many variables.** Each added input doubles the number of cells. Maps work well for 3 or 4 variables. With 5, you must compare two 4-variable maps as stacked layers, and beyond that the neighbors become very hard to see. Larger problems are handed to logic-minimization software.

**3. "Minimal sum of products" is not "smallest possible circuit."** $A + BD + BC$ can be factored into $A + B(C + D)$, which uses fewer gate inputs. The map does not look for that form.

**4. Checkerboard patterns.** For $A \oplus B \oplus C$, no two 1s are neighbors, so nothing groups and you are left with four 3-literal minterms. XOR gates build it far more compactly.

**5. Ties.** Some maps allow two different groupings of equal cost. Both answers are correct. They agree on every 0 and 1 in the specification, though they may treat an X differently.

### Exit Check (Unassisted Problem & Transfer)

Draw your own maps on paper before opening either key.

> [!question] Problem 1: Unassisted  
> For a BCD input $ABCD$, output 1 for digits **2, 3, 4, 5** and 0 for the other digits. Codes 10 to 15 never occur. Find a minimal sum of products.

> [!check]- Answer & Why
>
| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 0 | 0 | 1 | 1 |
| **01** | 1 | 1 | 0 | 0 |
| **11** | X | X | X | X |
| **10** | 0 | 0 | X | X |
>
> - Cells 2, 3, 10, 11 form a group of four that wraps from the top row to the bottom row. It gives $B'C$.
> - Cells 4, 5, 12, 13 form a group of four. It gives $BC'$.
>
> $$
> F = B'C + BC' = B \oplus C
> $$
>
> **Why.** Without wraparound and the X's, you would get $A'B'C + A'BC'$, which is 6 literals instead of 4. The X's in cells 14 and 15 stay uncovered (treated as 0), because no 1 needs them.

> [!question] Problem 2: Transfer  
> A water tank has three wetness sensors at low ($L$), middle ($M$), and high ($H$) positions. A sensor reads 1 when it is under water. Water fills from the bottom, so working sensors can only read $LMH$ = `000`, `100`, `110`, or `111`.
>
> A warning lamp must light when the tank is **empty** (`000`) or **full** (`111`), and stay off for the other two working readings.
>
> - **(a)** Find a minimal sum of products.
> - **(b)** A broken low sensor produces `011`. What does your lamp do, and what does that reveal about your assumption?

> [!check]- Answer & Why  
> **(a)** The four impossible readings are don't-cares.
>
| L ↓ MH → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **0** | 1 | X | X | X |
| **1** | 0 | X | 1 | 0 |
>
> - The whole top row is a group of four, giving $L'$.
> - The two middle columns (cells 1, 3, 5, 7) are a group of four, giving $H$.
>
> $$
> F = L' + H
> $$
>
> The middle sensor drops out entirely. Given working sensors, "empty" means the low sensor is dry, and "full" means the high sensor is wet.
>
> **(b)** For `011`, $L' = 1$, so the lamp lights. That happens to be a warning, but only by the way the X was grouped, not because you designed fault detection. The don't-cares assumed the sensors always work. If faults must be handled, state the required output for each faulty reading and put real 0s or 1s in those cells.

### Retention Anchors

**Decision triggers**

- 3 or 4 inputs and a bulky sum of products: draw a map.
- The specification *guarantees* that some inputs never occur: mark them X.
- The inputs can occur but the output matters: use 0 or 1, never X.

**Invariants**

- Labels run `00, 01, 11, 10`, so every neighbor differs in one bit.
- Edges wrap, and groups may overlap.
- Group sizes are powers of two, and each doubling removes one literal.
- Cover every 1, never a 0, and an X only if it helps.

**Common error traps**

| Trap | Self-check |
| --- | --- |
| Labeling columns in counting order | Does each neighboring label differ in exactly one bit? |
| Missing edge or corner groups | Did I look left to right, top to bottom, and at the four corners? |
| Stopping at a small group | Can this group double without taking in a 0? |
| Adding a group just to cover X's | Does this group cover a 1 that no other chosen group covers? |
| Transposing cells 2 and 3, or rows `11` and `10` | Did I place each row number using the labels 8, 4, 2, 1? |

## Chapter 1 Synthesis: Boolean Logic: From Switches to Designed Circuits

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    V["Voltage settles outside the undefined range: valid 0 or 1"] --> S["Switch networks: series = AND, parallel = OR, normally-closed button = NOT"]
    P["Binary place value"] --> T["Truth table: 2^n rows, ordered by binary count"]
    S --> T
    T -->|"analysis: drawing to table"| TR["Trace table: one column per wire, final column = behavior"]
    TR --> G["Gate vocabulary: XOR = differ, NAND = AND then invert, NOR = both 0"]
    T -->|"synthesis: table to drawing"| SOP["Sum of products: one minterm per 1-row, 0 in row = bar"]
    SOP --> BIG["Correct but bulky circuit"]
    BIG --> L["Boolean laws and De Morgan: same output column, fewer terms"]
    L --> K["Karnaugh map: neighbors differ in one bit, group powers of two"]
    X["Guaranteed-never inputs marked X"] --> K
    K --> SMALL["Smaller circuit, same truth table"]
    L --> NANDONLY["NAND-only version via De Morgan"]
    SMALL -->|"verify by tracing ALL rows"| TR
    G -->|"different drawings can share one table"| T
```

Read the map as a loop. You *analyze* a drawing into a table, then *synthesize* a drawing from a table, then *shrink* it. You always check the shrunken drawing by tracing it back into a table.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode to avoid |
| --- | --- | --- | --- |
| **AND vs OR** (series vs parallel) | Every switch or input must be 1: one route, all switches needed | Any one input is enough: many routes | Thinking OR excludes "both." The parallel lamp lights with both closed |
| **NAND vs NOR vs XOR** | NAND: "0 only when both are 1." NOR: "1 only when both are 0." | XOR: "1 when inputs differ" | Reading NAND as "invert, then AND" |
| **Trace table vs SOP** | You have a drawing and need its behavior | You have a table and need a correct circuit | Treating gates as sequential statements. Adding terms for 0-rows |
| **SOP circuit vs simplified circuit** | You need *correct*, with no cleverness required | You need *small*: apply laws or a K-map | Assuming SOP is the smallest. Assuming fewer letters means a better chip |
| **Algebra laws vs K-map** | Many inputs, or you want to name each step | 3 or 4 inputs and a bulky SOP | Unnamed steps. Counting-order labels (`00,01,10,11`) on the map |
| **X vs 0 or 1** | Specification *guarantees* the input never occurs | The input can occur and the output matters | Using X for "I don't care" when the input can still happen |
| **De Morgan vs the false shortcut** | Split the bar and swap the operator: $\overline{AB} = \overline{A}+\overline{B}$ | Never: $\overline{AB} \neq \overline{A}\,\overline{B}$ | Forgetting to swap the operator. Test with $A=1, B=0$ |

### Interleaved Practice Set

> [!question] **Problem 1: Trace, count, then simplify**  
> A circuit computes $Y = \text{NAND}(\,\text{XOR}(A,B),\ C\,)$.  
> (a) Without listing all rows first, on which input rows is $Y = 0$?  
> (b) How many minterms would a sum of products for $Y$ need?  
> (c) Use De Morgan to write a smaller expression for $Y$.

> [!check]- Answer & Why  
> (a) NAND gives 0 only when *both* inputs are 1. That requires XOR $=1$ (so $A \neq B$) and $C = 1$. The rows are $ABC = 011$ and $101$. These are rows 3 and 5, using binary place value: $011 = 2+1$ and $101 = 4+1$.  
> (b) 3 inputs give $2^3 = 8$ rows. Two are 0-rows, so six are 1-rows. The SOP needs **six** minterms, one per 1-row, each containing all three variables.  
> (c) $Y = \overline{(A \oplus B)\,C} = \overline{A \oplus B} + \overline{C}$. The bar splits and the operator swaps. $\overline{A \oplus B}$ is 1 when $A = B$, so $Y = \overline{A}\,\overline{B} + AB + \overline{C}$. This has 3 terms instead of 6. Check: $Y=1$ when $C=0$ (4 rows) or when $A=B$ with $C=1$ (rows 001 and 111). That is 6 rows total, matching (b).

> [!question] **Problem 2: Table to circuit to smaller circuit**  
> A voting circuit $F$ outputs 1 when **at least two of its three inputs** $A, B, C$ are 1.  
> (a) List the 1-rows by row number and by input pattern.  
> (b) Write the minterm for row 5.  
> (c) Draw a K-map, group the 1s, and write the simplified expression.  
> (d) A classmate's circuit adds a term for row 4 "to be safe." What goes wrong?

> [!check]- Answer & Why  
> (a) At least two 1s: rows 3 (`011`), 5 (`101`), 6 (`110`), 7 (`111`). Four 1-rows means four minterms.  
> (b) Row 5 is $A=1, B=0, C=1$. A 0 gets a bar, so the minterm is $A\,\overline{B}\,C$. It includes all three variables exactly once.  
> (c) Label columns `00, 01, 11, 10`, not counting order. Three overlapping groups of size 2 cover all four 1s: $AB$ (rows 6 and 7), $AC$ (rows 5 and 7), $BC$ (rows 3 and 7). So $F = AB + AC + BC$. Overlap is allowed, and row 7 is used three times. Each group of 2 removes one literal from a 3-literal minterm.  
> (d) Row 4 (`100`) is a 0-row, since only one input is 1. Adding a term that fires there makes the output 1 on a row where the table says 0. Terms come only from 1-rows.

> [!question] **Problem 3: Don't-cares in a display decoder**  
> A 4-bit input $ABCD$ holds a decimal digit 0–9 in binary (so $A$ is the 8s place). The hardware **guarantees** that codes 10–15 never occur. The output $G$ must be 1 for digits 5–9 and 0 for digits 0–4.  
> (a) Which K-map cells are 1, 0, and X?  
> (b) Find a simplified expression for $G$.  
> (c) Now suppose codes 10–15 *can* occur and must give $G = 0$. What changes?

> [!check]- Answer & Why  
> (a) 1s at rows 5, 6, 7, 8, 9. 0s at rows 0–4. X at rows 10–15, because the specification guarantees they never occur.  
> (b) Each group may use X cells but must never include a 0. Group {8, 9, 10, 11, 12, 13, 14, 15} gives $A$. Group {5, 7, 13, 15} gives $BD$. Group {6, 7, 14, 15} gives $BC$. So $G = A + BD + BC$. Check row 4 (`0100`): $A=0$, $BD=0$, $BC=0$, so $G=0$, which is correct. Each group covers a 1 that no other group covers (8–9, 5, and 6 respectively), so none is wasted.  
> (c) Because those inputs can occur and the output matters, the cells must be 0, not X. The big group $A$ is no longer legal because it would cover 0s. A valid result is $G = \overline{A}BD + \overline{A}BC + A\overline{B}\,\overline{C}$, which is larger. X is a promise about inputs, not a convenience.

> [!question] **Problem 4: From switches to NAND-only**  
> A lamp circuit has two routes in parallel. Route 1 has switches $A$ and $B$ in series. Route 2 has one **normally-closed** button $C$ ($C = 1$ means pressed).  
> (a) Write the lamp's expression.  
> (b) Is the lamp on when nothing is pressed or closed?  
> (c) Build the circuit from NAND gates only.

> [!check]- Answer & Why  
> (a) Series means AND, so route 1 is $AB$. A normally-closed button conducts when *not* pressed, so route 2 is $\overline{C}$. Parallel means OR, so $L = AB + \overline{C}$.  
> (b) With $A=B=C=0$, route 2 conducts, so $L = 1$ and the lamp is on. Nothing needs to be pressed, because the button is closed at rest.  
> (c) Turn each product term into a NAND, then combine with a final NAND. $AB$ becomes $\text{NAND}(A,B) = \overline{AB}$. The lone term $\overline{C}$ becomes its own inversion, which is just $C$. So $L = \text{NAND}(\text{NAND}(A,B),\ C)$. By De Morgan, $\overline{\overline{AB}\cdot C} = AB + \overline{C}$. Spot-check $A=B=1$: inner NAND gives 0, outer NAND gives 1, matching $AB = 1$. The outer NAND is not just a wider version of the inner one. It plays the role of OR.

### Novel Transfer Challenge

> [!question] **The 2-bit "Same?" detector**  
> You are asked to design a circuit with two 2-bit numbers, $A = A_1A_0$ and $B = B_1B_0$, and one output $E$ that is 1 exactly when $A$ and $B$ are the same number. You have XOR and NOR gates available.  
> (a) Design $E$ using one NOR and two XOR gates, and explain why it works.  
> (b) Trace it for $A = 10$, $B = 11$.  
> (c) How many rows does the full truth table have? How many are 1-rows? How many minterms would a plain SOP use, and how many variables does each contain?  
> (d) A teammate verifies the design by checking only the 1-rows. Why is that not enough?  
> (e) The company later needs a 3-bit version. By what factor does the table grow?

> [!check]- Answer & Why  
> (a) $E = \text{NOR}(A_1 \oplus B_1,\ A_0 \oplus B_0)$. XOR is 1 when its inputs *differ*, so each XOR flags a mismatched bit position. NOR is 1 only when both inputs are 0, meaning *no* position mismatched, so the numbers are identical.  
> (b) $A_1=1, B_1=1$: XOR gives 0. $A_0=0, B_0=1$: XOR gives 1. $\text{NOR}(0,1) = 0$, so $E=0$. The numbers are different, as expected. Fill the XOR columns first, then NOR. That order is only paperwork, since all gates are active at once.  
> (c) 4 inputs give $2^4 = 16$ rows. $E = 1$ when $A = B$, which has 4 cases (00, 01, 10, 11), so there are 4 one-rows and 4 minterms. Each minterm contains **all four** variables, for example $\overline{A_1}\,\overline{A_0}\,\overline{B_1}\,\overline{B_0}$. Dropping one would make it fire on two rows.  
> (d) Checking only the 1-rows would not catch a circuit that also outputs 1 on a row it shouldn't. Verification means tracing **all 16 rows**, including the 12 zero-rows. That is also why the XOR/NOR design is useful: it is easy to reason about without writing 16 rows.  
> (e) Each added input doubles the table. Going from 4 to 6 inputs multiplies the rows by $2^2 = 4$, from 16 to 64. That growth is why the structured XOR/NOR design scales better than a table-driven SOP.


# Combinational Building Blocks and the ALU

## Multiplexers and Decoders: Choosing with Bits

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

## Half Adders and Full Adders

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

## Ripple-Carry Addition and Gate Delay

## Ripple-Carry Addition and Gate Delay

### Advance Organizer

**Where you are:** Chapter 2, building blocks for the ALU (arithmetic logic unit, the part of a processor that calculates).

**What you bring:**

- **Full adder:** it adds three bits ($A$, $B$, and a carry coming in) and produces a sum bit and a carry going out.
- **Time units:** $1\text{ ns} = 1000\text{ ps}$, and a rate is 1 divided by the time per item.
- **Gate tracing:** you can follow 0s and 1s through a network of gates. Here you will also record *when* each value changes.

**The problem:** one full adder handles one column of bits. Real numbers have many columns, and gates take time to respond. So how do we add whole words, and how long must we wait before the answer can be trusted?

**Notation:** $A = A_3A_2A_1A_0$, where $A_0$ is the least significant bit. $C_i$ is the carry **into** column $i$. In expressions, $\cdot$ means AND, $+$ means OR, and $\oplus$ means XOR.

> [!question] Entry Prediction  
> A 4-bit adder built from gates is showing sum `0000`. At time 0 you apply $A = 0111$ (seven) and $B = 0001$ (one).
>
> Will all four sum bits become correct at the same instant? Could the output briefly show a number that is neither 0 nor 8? Commit to an answer and a reason.

> [!check]- Answer & Why  
> The bits do **not** all become correct together, and the output does pass through other numbers. With the gate timing used below, it shows 0, then 6, then 4, then 0, then 8. A higher column cannot finish until the carry from the columns below has physically reached it.

### Concrete-to-Abstract Model

#### Start with column addition

```text
carries:   1 1 1 0      (C3 C2 C1 C0)
A:         0 1 1 1      = 7
B:       + 0 0 0 1      = 1
           -------
sum:       1 0 0 0      = 8
```

Column 0 makes a carry. That carry causes column 1 to carry, which causes column 2 to carry, which finally changes column 3.

#### Turn each column into a full adder

A **ripple-carry adder** is a chain of full adders, one per column, where each carry-out is wired to the next carry-in. Each full adder in the chain is called a **stage**. The diagram runs from column 0 on the left, which is the reverse of how we write the number.

```mermaid
flowchart LR
    C0["C0 = 0"] --> F0["Stage 0<br/>A0=1, B0=1<br/>S0=0"]
    F0 -->|"C1 = 1"| F1["Stage 1<br/>A1=1, B1=0<br/>S1=0"]
    F1 -->|"C2 = 1"| F2["Stage 2<br/>A2=1, B2=0<br/>S2=0"]
    F2 -->|"C3 = 1"| F3["Stage 3<br/>A3=0, B3=0<br/>S3=1"]
    F3 -->|"C4 = 0"| OUT["Carry-out C4<br/>(worth 16)"]
```

#### Look inside one stage

Each stage is two half adders plus an OR gate. We name the internal wires so we can time them.

| Wire | Gate | Plain meaning |
| --- | --- | --- |
| $P_i = A_i \oplus B_i$ | XOR | exactly one input bit is 1, so an incoming carry will be passed on |
| $G_i = A_i \cdot B_i$ | AND | this column creates a carry by itself |
| $S_i = P_i \oplus C_i$ | XOR | the sum bit |
| $H_i = P_i \cdot C_i$ | AND | an incoming carry is being passed on |
| $C_{i+1} = G_i + H_i$ | OR | carry out: created here or passed on |

```mermaid
flowchart LR
    AB["Ai, Bi"] --> X1["XOR: Pi"]
    AB --> A1["AND: Gi"]
    X1 --> X2["XOR: Si"]
    CIN["Carry in Ci"] --> X2
    X1 --> A2["AND: Hi"]
    CIN --> A2
    A1 --> OR["OR: carry out"]
    A2 --> OR
```

#### Give every gate a delay

A gate's **propagation delay** is the time from a change at its input to the resulting change at its output. A whole circuit also has a propagation delay: the time from applying inputs until the outputs stop changing. An output that has stopped changing has **settled**.

For now, assume **every gate takes 100 ps**, wires take no time, and all inputs arrive at time 0. These are simplifications.

Every gate is working all the time. At each moment, its output reflects what its inputs were 100 ps earlier.

#### Trace 7 + 1 through time

Before time 0, all inputs and outputs are 0.

| Time (ps) | $C_1$ | $C_2$ | $C_3$ | $S_3S_2S_1S_0$ | Reads as | What just happened |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0000 | 0 | inputs applied |
| 100 | 0 | 0 | 0 | 0000 | 0 | $P$ and $G$ wires update |
| 200 | **1** | 0 | 0 | 0110 | 6 | sums computed with no carries yet |
| 300 | 1 | 0 | 0 | 0100 | 4 | $C_1$ corrects $S_1$ |
| 400 | 1 | **1** | 0 | 0100 | 4 | carry leaves stage 1 |
| 500 | 1 | 1 | 0 | 0000 | 0 | $C_2$ corrects $S_2$ |
| 600 | 1 | 1 | **1** | 0000 | 0 | carry leaves stage 2 |
| 700 | 1 | 1 | 1 | **1000** | **8** | $C_3$ corrects $S_3$ |

The carry "ripples" upward, one stage at a time. No gate is faulty at 200 ps. Each gate has correctly processed the values that had reached it.

#### Find the worst case

The table above is for one input pair. A designer needs a waiting time that works for **every** input. Use this rule on each gate:

$$
\text{latest output time} = \text{latest of its input times} + \text{its own delay}
$$

| Stage | $P, G$ ready | $S_i$ ready | $H_i$ ready | $C_{i+1}$ ready |
| --- | --- | --- | --- | --- |
| 0 | 100 | 200 | 200 | 300 |
| 1 | 100 | 400 | 400 | 500 |
| 2 | 100 | 600 | 600 | 700 |
| 3 | 100 | 800 | 800 | **900** |

The **critical path** is the input-to-output route with the largest total delay. Here it runs:

$$
A_0 \to P_0 \to H_0 \to C_1 \to H_1 \to C_2 \to H_2 \to C_3 \to H_3 \to C_4
$$

That is 9 gates, or 900 ps. Why did 7 + 1 finish in 700 ps? Its carry was *created* at $G_0$, a shortcut that skips one gate, and it stopped at column 3. The 900 ps route is exercised by, for example, $1111 + 0000$ with $C_0 = 1$.

**The pattern (invariant):** with equal gate delay $d$ and $n$ stages, the worst-case times are

$$
S_{n-1}: 2n \cdot d \qquad C_n: (2n+1) \cdot d
$$

Each extra column adds $2d$ to the longest path: one AND and one OR.

At 900 ps per addition, doing additions strictly one after another gives at most $1 / (0.9\text{ ns}) \approx 1.11$ billion per second.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: unequal gate delays

Now let XOR take **150 ps**, and AND and OR take **100 ps**. Find when $C_2$ is ready in the worst case.

| Step | Calculation | Why |
| --- | --- | --- |
| $P_0$ | $0 + 150 = 150$ | its inputs arrive at 0 |
| $G_0$ | $0 + 100 = 100$ | same inputs, faster gate |
| $H_0$ | $\max(150, 0) + 100 = 250$ | must wait for $P_0$, the later input |
| $C_1$ | $\max(100, 250) + 100 = 350$ | $H_0$ is later than $G_0$ |
| $S_0$ | $\max(150, 0) + 150 = 300$ | XOR of $P_0$ and $C_0$ |
| $S_1$ | $\max(150, 350) + 150 = 500$ | waits for the carry, not for $P_1$ |
| $H_1$ | $\max(150, 350) + 100 = 450$ | waits for the carry |
| $C_2$ | $\max(100, 450) + 100 = 550$ | $H_1$ is later than $G_1$ |

To **recover the path**, start at the output and repeatedly step back to whichever input arrived last: $C_2 \leftarrow H_1 \leftarrow C_1 \leftarrow H_0 \leftarrow P_0 \leftarrow A_0$ or $B_0$.

#### Faded step A: trace the values

Return to 100 ps for every gate. Start from all zeros and apply $A = 0011$, $B = 0001$, $C_0 = 0$.

| Time (ps) | $C_1$ | $C_2$ | $S_3S_2S_1S_0$ |
| --- | --- | --- | --- |
| 100 | 0 | 0 | 0000 |
| 200 | ? | ? | ? |
| 300 | ? | ? | ? |
| 400 | ? | ? | ? |
| 500 | ? | ? | ? |

> [!check]- Answer & Why
>
| Time (ps) | $C_1$ | $C_2$ | $S_3S_2S_1S_0$ | Why |
| --- | --- | --- | --- | --- |
| 200 | 1 | 0 | 0010 | $S_1$ is computed before the carry arrives |
| 300 | 1 | 0 | 0000 | $C_1$ flips $S_1$ back to 0 |
| 400 | 1 | 1 | 0000 | the carry leaves stage 1 |
| 500 | 1 | 1 | 0100 | $C_2$ sets $S_2$, giving $3 + 1 = 4$ |

#### Faded step B: finish the timing

Using XOR = 150 ps and AND, OR = 100 ps, find $S_2$, $C_3$, $S_3$, and $C_4$. Which output is last?

> [!check]- Answer & Why
>
> - $S_2 = \max(150, 550) + 150 = 700$ ps.
> - $H_2 = 550 + 100 = 650$, so $C_3 = 650 + 100 = 750$ ps.
> - $S_3 = 750 + 150 = 900$ ps.
> - $H_3 = 750 + 100 = 850$, so $C_4 = 850 + 100 = 950$ ps.
>
> $C_4$ is last. Its path goes through one XOR at the start, then an AND and an OR in each of the four stages: $150 + 4 \times 200 = 950$ ps.

#### Misconception repair

**"All output bits become correct at the same instant."** The 7 + 1 trace disproves this: $S_1$ is final at 300 ps, $S_2$ at 500 ps, and $S_3$ at 700 ps. Reading the output at 500 ps gives 0, a wrong answer with no warning attached.

**"Circuit delay is the sum of every gate's delay."** The 4-bit adder has $4 \times 5 = 20$ gates. Adding all of them at 100 ps gives 2000 ps, but the worst case is 900 ps. Gates on separate branches work **at the same time**. Delays add only along a chain where each gate waits for the one before it.

#### Boundary: where this model stops

- **Idealized delays.** Real gate delay depends on the gate type, its number of inputs, how many other gates it drives, temperature, and voltage. Wires take time too. The exact order of temporary wrong values can change.
- **Worst case, not average.** Many input pairs settle early. A weighted average describes typical behavior across a mix of cases, but this adder has no "done" signal, so you must wait long enough for the slowest case.
- **Ripple-carry is one design choice.** You can spend more gates to shorten the path. Substituting $C_1$ into the formula for $C_2$ gives:

$$
C_2 = G_1 + P_1 \cdot G_0 + P_1 \cdot P_0 \cdot C_0
$$

If 3-input AND and OR gates also took 100 ps, $C_2$ would be ready at 300 ps instead of 500 ps. The price is three gates for this step instead of two, with wider inputs. The expressions keep growing for higher carries, and very wide gates are not as fast as small ones.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> While adding 7 + 1 with 100 ps gates, the sum reads `0110` at 200 ps. Explain why this happens with no faulty gate, and what chain of events must finish before $S_3$ is correct.

> [!check]- Answer & Why  
> At 200 ps, each sum XOR has combined $P_i$ with the carry value it could see 100 ps earlier, which was still 0. The output is therefore the column-by-column sum without carries.
>
> $S_3$ needs $C_3$, which needs $C_2$, which needs $C_1$. The chain is $G_0 \to C_1 \to H_1 \to C_2 \to H_2 \to C_3 \to S_3$: seven gates, so 700 ps. The waiting is caused by **dependence**: each gate on the chain needs the previous result.

> [!question] 2. Transfer to an unfamiliar circuit  
> All inputs arrive at time 0.
>
| Wire | Gate | Delay (ps) |
| --- | --- | --- |
| $W = \lnot A$ (NOT A) | NOT | 50 |
| $X = B \cdot C$ | AND | 100 |
| $Y = W + X$ | OR | 100 |
| $Z = X \oplus D$ | XOR | 150 |
| $F = \text{NAND}(Y, Z)$ | NAND | 100 |
>
> (a) Find the delay and the critical path. (b) Does a 50 ps OR gate speed up the circuit? (c) Starting again from the original, what does an 80 ps XOR do?

> [!check]- Answer & Why  
> **(a)** $W = 50$, $X = 100$, $Y = 200$, $Z = 250$, $F = 350$ ps. The critical path is $B$ or $C \to X \to Z \to F$. Adding all five gates would give 500 ps, which is wrong because some work happens in parallel.
>
> **(b)** No. $Y$ improves to 150 ps, but $F$ still waits for $Z$ at 250 ps. Speeding up a gate off the critical path does not reduce the circuit delay.
>
> **(c)** $Z = 180$ ps, so $Y$ (200 ps) is now the later input and $F = 300$ ps. The saving is 50 ps, not the full 70, because the critical path **moves** to $X \to Y \to F$.

> [!question] 3. Scale it up  
> An 8-bit ripple-carry adder uses 100 ps gates. (a) What is its worst-case delay? (b) With $C_0 = 0$, give an input pair whose carry travels through every column, and say when $C_8$ settles, starting from all zeros.

> [!check]- Answer & Why  
> **(a)** $C_8$ is ready at $(2 \times 8 + 1) \times 100 = 1700$ ps, or 1.7 ns.
>
> **(b)** One choice is $11111111 + 00000001$. Column 0 creates a carry ($G_0 = 1$) and every higher column passes it on ($P_i = 1$). $C_1$ settles at 200 ps, and seven more stages add 200 ps each, giving 1600 ps. It is 100 ps under the bound because the carry starts at $G_0$ and skips the XOR-first route.

### Retention Anchors

**Core primitives**

- **Ripple-carry adder:** full adders chained so each carry-out feeds the next carry-in.
- **Propagation delay:** the time from an input change to the resulting output change.
- **Critical path:** the slowest input-to-output chain.

**Causal edges**

- A higher column depends on the carry below it, so it can settle later.
- A gate's latest output time is its latest input time plus its own delay.
- More columns make a longer carry chain: $2d$ more per column.
- Only shortening the critical path reduces the worst case, and the critical path may then move elsewhere.

**Boundary conditions**

- $(2n+1)d$ assumes this full-adder design, equal gate delays, instant wires, and simultaneous inputs.
- A particular input may settle sooner than the worst-case bound.
- Faster adder designs trade extra or wider gates for a shorter path.

## Two's Complement: Negatives on the Same Wires

## Two's Complement: Negatives on the Same Wires

### Advance Organizer

**Goal.** By the end you can read a 4-bit pattern two ways, negate a number, and tell from the top bits whether a signed sum came out wrong.

**Prerequisite refresher (ch02.it03).** A ripple-carry adder is a chain of full adders that adds two bit patterns column by column from the right, passing each carry to the left.

**Two words for this unit:**

- **Unsigned** reading: the pattern stands for zero or a positive number. This is the binary place value from ch00.it01.
- **Signed** reading: the pattern may stand for a negative number. The standard scheme is called **two's complement**.

**When this applies.** Use it whenever a fixed number of bits must hold negative values. The adder circuit does not change. Only your interpretation of the bits changes.

> [!question] Entry Prediction  
> Suppose you guess that the leftmost bit of `1011` is a minus sign, and the other bits `011` are the size. That makes it $-3$.
>
> Feed `1011` and `0011` (which is $+3$) into your 4-bit ripple-carry adder. If the guess is right, the result should be `0000`. What actually comes out?

> [!check]- Answer & Why  
> The adder produces `1110`, not `0000`.
>
> Column by column from the right: $1+1$ gives 0 carry 1, then $1+1+1$ gives 1 carry 1, then $0+0+1$ gives 1 carry 0, then $1+0$ gives 1.
>
> So on this adder, `1011` does not behave like $-3$. The top bit is **not** a minus sign stuck onto an ordinary number. The next section shows what `1011` really is.

### Conceptual Why + Worked Example

#### 1. Start with a wheel

Four bits give $2^4 = 16$ patterns. Place them around a circle in counting order. Adding 1 means moving one step clockwise. After `1111` you arrive back at `0000`, because the adder's 4 result bits cannot hold 16.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 560" width="100%" style="max-width:520px" role="img">  
<title>16-position number wheel (svg_diagram)</title>  
<g fill="currentColor" font-family="monospace" font-size="14" text-anchor="middle">  
<text x="260" y="24">16-position number wheel (svg_diagram)</text>  
<text x="260" y="157">0</text><text x="309" y="167">1</text><text x="351" y="195">2</text><text x="378" y="236">3</text><text x="388" y="285">4</text><text x="378" y="334">5</text><text x="351" y="376">6</text><text x="309" y="403">7</text><text x="260" y="413">8</text><text x="211" y="403">9</text><text x="170" y="376">10</text><text x="142" y="334">11</text><text x="132" y="285">12</text><text x="142" y="236">13</text><text x="170" y="195">14</text><text x="211" y="167">15</text>  
<g font-weight="bold">  
<text x="260" y="119">0000</text><text x="324" y="132">0001</text><text x="377" y="168">0010</text><text x="413" y="222">0011</text><text x="426" y="285">0100</text><text x="413" y="349">0101</text><text x="377" y="402">0110</text><text x="324" y="438">0111</text><text x="260" y="451">1000</text><text x="196" y="438">1001</text><text x="143" y="402">1010</text><text x="107" y="349">1011</text><text x="94" y="285">1100</text><text x="107" y="222">1101</text><text x="143" y="168">1110</text><text x="196" y="132">1111</text>  
</g>  
<text x="260" y="79">0</text><text x="339" y="95">+1</text><text x="406" y="139">+2</text><text x="450" y="206">+3</text><text x="466" y="285">+4</text><text x="450" y="364">+5</text><text x="406" y="431">+6</text><text x="339" y="475">+7</text>  
<g fill="`#d9480f`"><text x="260" y="491">−8</text><text x="181" y="475">−7</text><text x="114" y="431">−6</text><text x="70" y="364">−5</text><text x="54" y="285">−4</text><text x="70" y="206">−3</text><text x="114" y="139">−2</text><text x="181" y="95">−1</text></g>  
<text x="260" y="262">inner: unsigned</text>  
<text x="260" y="282">outer: signed</text>  
<text x="260" y="306">+1 = clockwise</text>  
<text x="260" y="52">unsigned seam: 15 | 0</text>  
<text x="260" y="530" fill="`#d9480f`">signed seam: +7 | −8</text>  
</g>  
<line x1="238" y1="172" x2="216" y2="60" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="282" y1="388" x2="304" y2="501" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="5 4" />  
</svg>

The signed reading keeps the same patterns and the same clockwise stepping. It only **relabels the left half** as negative. So `1111`, one step before zero, is $-1$.

A **seam** is a place where stepping by 1 makes the value jump instead of changing by 1. Each reading has its own seam.

#### 2. The top bit has a negative weight

The **most significant bit** (the top bit) counts as $-8$ instead of $+8$. The other weights stay the same.

| Pattern `1011` | bit 3 | bit 2 | bit 1 | bit 0 | Total |
| --- | --- | --- | --- | --- | --- |
| Bit value | 1 | 0 | 1 | 1 |  |
| Unsigned weights | $8$ | $4$ | $2$ | $1$ | $8+2+1 = 11$ |
| Signed weights | $-8$ | $4$ | $2$ | $1$ | $-8+2+1 = -5$ |

So `1011` is $-5$. The lower bits `011` add $+3$ **upward from** $-8$. They are not the size of the negative number.

In general, for bits $b_3 b_2 b_1 b_0$:

$$
\text{signed value} = -8b_3 + 4b_2 + 2b_1 + b_0
$$

A top bit of 1 still tells you the number is negative, so it is often called the **sign bit**. But it carries a weight, like every other bit.

#### 3. Why the same adder works

Compare the two readings of one pattern. They are either equal (top bit 0) or exactly 16 apart (top bit 1), because $+8$ became $-8$.

The adder's **carry-out**, the carry leaving the leftmost full adder, is worth 16. When you keep only 4 result bits, you drop multiples of 16. On the wheel, 16 steps is one full turn, which lands you where you started.

So the 4 kept bits are correct for either reading, **as long as the true answer fits in that reading's range**.

#### 4. Negating: invert, then add one

To **negate** a number means to turn $x$ into $-x$. The recipe is to flip every bit (apply NOT to each one), then add 1.

**Worked example: negate $+5$.**

| Step | Pattern | Why |
| --- | --- | --- |
| Start | `0101` | This is $+5$. |
| Invert every bit | `1010` | Each column of `0101` + `1010` now holds exactly one 1. |
| (Check that sum) | `1111` | No carries occur, and `1111` is $-1$. So inverted $x$ equals $-1 - x$. |
| Add 1 | `1011` | $(-1 - x) + 1 = -x$. |

The result `1011` is $-5$, matching section 2. Now `0101` + `1011` gives `0000` with a carry-out of 1. The kept bits are zero, as $5 + (-5)$ should be.

The same recipe turns $-5$ back into $+5$: invert `1011` to get `0100`, then add 1 to get `0101`.

#### 5. Carry-out and signed overflow are different questions

**Signed overflow** means the true signed answer lies outside $-8$ to $+7$, so the 4 kept bits read as the wrong number. The two numbers being added are called the **operands**.

**Worked trace A: $(-2) + (-3)$, which is `1110` + `1101`.**

| Column | a | b | carry in | sum bit | carry out |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | **1** |

The kept bits are `1011`, which is $-5$. **There is a carry-out, and the signed answer is correct.**

**Worked trace B: $5 + 4$, which is `0101` + `0100`.**

| Column | a | b | carry in | sum bit | carry out |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | **0** |

The kept bits are `1001`, which is $-7$. **There is no carry-out, and the signed answer is wrong.** Stepping 4 clockwise from $+5$ crossed the signed seam.

All four combinations can happen:

| Addition | Signed meaning | Carry-out | Kept bits read as | Signed overflow? |
| --- | --- | --- | --- | --- |
| `0010` + `0011` | $2 + 3$ | 0 | $5$ | No |
| `1110` + `1101` | $-2 + (-3)$ | 1 | $-5$ | No |
| `0101` + `0100` | $5 + 4$ | 0 | $-7$ | **Yes** |
| `1010` + `1011` | $-6 + (-5)$ | 1 | $+5$ | **Yes** |

#### The overflow rule, and why it holds

**Signed overflow happens exactly when both operands have the same top bit and the result's top bit is different.**

- Two operands with top bit 0 have a true sum from 0 to 14. If it passes 7, the pattern lands in `1000` to `1110`, which reads as negative.
- Two operands with top bit 1 have a true sum from $-16$ to $-2$. If it drops below $-8$, the pattern lands in `0000` to `0111`, which reads as zero or positive.
- One of each gives a true sum from $-8$ to $+6$. That always fits.

```mermaid
flowchart TD
    A["Add two 4-bit patterns"] --> B{"Which reading?"}
    B -->|Unsigned| C{"Carry-out is 1?"}
    C -->|Yes| D["Wrong: true sum is above 15"]
    C -->|No| E["Result is correct"]
    B -->|Signed| F{"Operand top bits equal?"}
    F -->|No| G["Result is correct"]
    F -->|Yes| H{"Result top bit matches them?"}
    H -->|Yes| G
    H -->|No| I["Signed overflow: result is wrong"]
```

### Faded Example

> [!question] Fill in the blanks  
> **Part A: negate $+6$.**
>
> 1. Start: `0110`
> 2. Invert every bit: `____`
> 3. Add 1: `____`
> 4. Check with signed weights: `____`
>
> **Part B: add `1100` + `1011`.**
>
> 1. Signed operands: `____` and `____`
> 2. Carry-out and 4 kept bits: `____` and `____`
> 3. Signed reading of the kept bits: `____`
> 4. Compare the three top bits. Signed overflow? `____`
> 5. Unsigned reading: is the 4-bit result correct? `____`

> [!check]- Answer & Why  
> **Part A.** Invert to get `1001`, then add 1 to get `1010`. The check is $-8 + 2 = -6$. Inverting gives $-1 - 6 = -7$, and adding 1 gives $-6$.
>
> **Part B.**
>
> 1. The operands are $-4$ and $-5$.
> 2. The carry-out is 1 and the kept bits are `0111`.
> 3. The kept bits read as $+7$.
> 4. Yes, overflow. Both operands have top bit 1 and the result has top bit 0. The true answer, $-9$, is below $-8$.
> 5. No. Unsigned, this is $12 + 11 = 23$, but the kept bits say 7. The carry-out of 1 reports the missing 16.
>
> Here both readings fail at once. Trace A showed that a carry-out can also occur with a correct signed answer, so the carry-out alone cannot decide the signed case.

### Boundary Conditions & Failure Modes

**$-8$ has no positive partner.** There are 8 patterns with top bit 1, all negative. The 8 patterns with top bit 0 include zero, leaving only 7 positive numbers. So the range is $-8$ to $+7$.

Watch the recipe on $-8$: invert `1000` to get `0111`, then add 1 to get `1000`. You get $-8$ back. The last step, $7 + 1$, is a signed overflow, because $+8$ does not fit.

**Zero is its own negative, correctly.** Invert `0000` to get `1111`, then add 1 to get `0000` with a carry-out. There is only one pattern for zero.

**The width must be stated.** In 4 bits, `1011` is $-5$. Written as the 8-bit byte `00001011`, it is $+11$, because the top bit is now a different bit. For $n$ bits:

- The top weight is $-2^{n-1}$.
- The range is $-2^{n-1}$ to $2^{n-1} - 1$.

**The bits do not record which reading you meant.** `1011` is 11 or $-5$ depending on how the circuit's user or the program treats it.

**These rules are only for two's complement.** Some other number formats really do keep a separate sign bit beside a size. Do not apply invert-and-add-one to them.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (4 bits)
>
> 1. Read `1101` as unsigned and as signed.
> 2. Negate `1101`.
> 3. For `1001` + `1101`, give the kept bits, the carry-out, and whether signed overflow occurred.
> 4. Do the same for `0111` + `1010`.

> [!check]- Answer & Why
>
> 1. Unsigned it is $8+4+1 = 13$. Signed it is $-8+4+1 = -3$.
> 2. Invert to get `0010`, then add 1 to get `0011`, which is $+3$.
> 3. The kept bits are `0110` with carry-out 1. **Overflow occurred**: both operands have top bit 1 and the result has top bit 0. The true sum is $-7 + (-3) = -10$, which does not fit.
> 4. The kept bits are `0001` with carry-out 1. **No overflow**: the operands have different top bits. The sum $7 + (-6) = 1$ is correct despite the carry.

> [!question] Transfer: 8-bit temperatures  
> A device stores temperatures as signed 8-bit bytes in two's complement.
>
> 1. One stored byte is hex `F6`. What temperature is it?
> 2. A program adds the bytes for 100 and 50 and keeps 8 bits. What signed value results, what is the carry-out, and what went wrong?

> [!check]- Answer & Why
>
> 1. `F6` is `1111 0110`. With a top weight of $-128$, the value is $-128+64+32+16+4+2 = -10$.
> 2. `0110 0100` + `0011 0010` = `1001 0110`. The signed value is $-128+16+4+2 = -106$, and the carry-out is 0. This is signed overflow: two operands with top bit 0 produced a result with top bit 1. The true sum, 150, exceeds the 8-bit limit of $+127$.
>
> The method carries over from 4 bits unchanged. Only the top weight and the range grow.

### Retention Anchors

**Decision triggers**

- "What number is this pattern?" First ask for the width and whether it is signed.
- "I need $-x$." Invert every bit, then add 1.
- "Is this sum right?" For unsigned, check the carry-out. For signed, compare the three top bits.

**Invariants**

- In 4 bits the signed weights are $-8, 4, 2, 1$.
- A pattern plus its inverse is all ones, which is $-1$ when signed.
- Operands with different top bits never cause signed overflow.

**Common traps**

- Reading `1011` as $-3$. It is $-8 + 3 = -5$.
- Treating every carry-out as a signed error. $(-2) + (-3)$ carries out and is correct.
- Treating no carry-out as proof of success. $5 + 4$ does not carry and is wrong.
- Expecting $-(-8)$ to be $+8$ in 4 bits.

## Assembling an ALU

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

## Chapter 2 Synthesis: Combinational Building Blocks and the ALU

This chapter built one idea in five steps. Decoders and muxes let bits **choose**. Adders let bits **add**. Gate delay shows what adding **costs**. Two's complement lets the same wires carry **negatives**. The ALU puts it all together: it computes several candidate answers and a mux picks one.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  SOP["Sum of products from ch01"]
  DEC["Decoder: one-hot minterms"]
  MUX["Mux: decoder + AND with data + OR"]
  XG["XOR and AND gates"]
  HA["Half adder: two bits"]
  FA["Full adder: one column with carry-in"]
  RC["Ripple-carry adder: carry-out feeds next carry-in"]
  DLY["Gate delay: critical path runs along the carry chain"]
  TC["Two's complement: negative = invert bits + 1"]
  OVF["Signed overflow vs carry-out"]
  SUB["Subtract: XOR on B plus carry-in of 1"]
  ALU["ALU: compute candidates, mux selects result R"]
  FLG["Flags: Z, V, C"]
  MEM["Next chapter: remembering a bit"]

  SOP -->|"each minterm is an AND term"| DEC
  DEC -->|"add data bits to the AND terms"| MUX
  XG -->|"S = XOR, C = AND"| HA
  HA -->|"add a carry-in pin"| FA
  FA -->|"chain the columns"| RC
  RC -->|"each column waits for the carry below"| DLY
  TC -->|"x - y = x + inverted y + 1"| SUB
  RC -->|"the adder does the arithmetic"| SUB
  SUB -->|"arithmetic candidate"| ALU
  MUX -->|"picks which candidate becomes R"| ALU
  DEC -->|"decodes the control code"| ALU
  DLY -->|"limits how fast the ALU settles"| ALU
  RC -->|"carries c3 and c4"| OVF
  TC -->|"signed reading of the top bits"| OVF
  OVF -->|"V and C"| FLG
  ALU -->|"Z from R"| FLG
  ALU -->|"forgets when inputs change"| MEM
```

**How to read the map:** the left side is *selecting*, the middle is *adding*, and the right side is *interpreting results*. The ALU is where all three meet.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Mux vs Decoder** | **Mux:** you must *pass one of several values* to a single output. | **Decoder:** you need a *one-hot signal* saying which pattern appeared. | Expecting a decoder to pass data, or a mux to give several enables. A decoder alone never has two outputs at 1. |
| **Choosing vs Combining** | **Mux:** the answers already exist and you pick one. | **Adder or gates:** you need a *new* value built from inputs. | A mux cannot add. It also does not stop the unpicked circuits from computing (the adder still runs during AND). |
| **Half adder vs Full adder** | **Half:** two bits only, like the rightmost column. | **Full:** two bits *plus* an incoming carry. | Using a half adder mid-word silently drops the carry. Writing the carry in the same column instead of to the left. |
| **XOR vs OR for the sum** | **XOR:** $S$ is 1 when an *odd* number of inputs are 1. | **OR:** used inside $C_{out}$ to merge carry cases. | OR for $S$ gives the wrong answer on rows with two 1s. |
| **Unsigned vs signed reading** | **Unsigned:** weights $8,4,2,1$. Check the *carry-out*. | **Signed:** weights $-8,4,2,1$. Compare the *top three bits* ($c_3$ vs $c_4$). | `1011` is 11 unsigned but $-5$ signed, not $-3$. |
| **Carry-out vs signed overflow** | **Carry-out ($C$):** unsigned result did not fit. | **Overflow ($V = S_1(c_3 \oplus c_4)$):** signed result did not fit. | $(-2)+(-3)$ carries out yet is correct. $5+4$ has no carry yet is wrong. |
| **Invert vs Negate** | **Invert only:** the bitwise NOT used for logic. | **Negate:** invert *and add 1*. | Flipping $B$ but skipping the $+1$ makes subtraction one too small. |
| **Worst-case vs actual delay** | **Worst case:** $(2n+1)d$ bounds *all* inputs under the stated model. | **Actual:** a particular input may settle sooner. | Treating $(2n+1)d$ as exact for every input, or applying it to a different adder design. |

### Interleaved Practice Set

> [!question]  
> **Problem 1.** The 4-bit ALU is set to SUB (so $sub = 1$) with $A = 0101$ and $B = 0111$.  
> (a) What are $B'$ and $c_0$?  
> (b) Ripple through the four columns to find $R$ and the carries $c_1$ to $c_4$.  
> (c) Read $R$ as a signed number and say whether it is correct. Give $Z$, $V$ and $C$.  
> (d) What would the ALU output if the designer forgot the $+1$?

> [!check]- Answer & Why  
> (a) The XOR flips every bit of $B$, so $B' = 1000$. $sub = 1$ also drives $c_0 = 1$.
>
> (b) Column by column, starting at the right:
>
> - Bit 0: $1 + 0 + 1 = 2$, so $S = 0$ and $c_1 = 1$.
> - Bit 1: $0 + 0 + 1 = 1$, so $S = 1$ and $c_2 = 0$.
> - Bit 2: $1 + 0 + 0 = 1$, so $S = 1$ and $c_3 = 0$.
> - Bit 3: $0 + 1 + 0 = 1$, so $S = 1$ and $c_4 = 0$.
>
> So $R = 1110$.
>
> (c) Signed, $1110 = -8 + 4 + 2 = -2$, and $5 - 7 = -2$, so it is correct. $Z = 0$ because $R$ is not all zeros. $V = S_1(c_3 \oplus c_4) = 1 \cdot (0 \oplus 0) = 0$. $C = S_1 c_4 = 0$. Both flags are 0, and here the lack of a carry-out is not a problem, because $V$ is the signed check.
>
> (d) Without the $+1$ the sum is $0101 + 1000 = 1101 = -3$, which is one too small. A flipped $B$ alone equals $-B - 1$.
>
> *Blends: two's complement, full-adder columns, ALU subtract trap.*

> [!question]  
> **Problem 2.** You have an 8-to-1 mux and want to build a full adder's $S$ and $C_{out}$ from it, with no other gates.  
> (a) Which signals go on the select lines, and in what order?  
> (b) What constants go on $D_0$ to $D_7$ for $S$? For $C_{out}$?  
> (c) Test $A=1, B=0, C_{in}=1$ and check it with the invariant $2C_{out} + S = A + B + C_{in}$.  
> (d) The mux is "doing the adding." True or false?

> [!check]- Answer & Why  
> (a) Three select lines are needed because $2^3 = 8$ rows. Order them $A, B, C_{in}$ with $A$ as the most significant bit, so the select number is the row index of the truth table.
>
> (b) Write one data constant per row, indexed by the binary number $ABC_{in}$:
>
> - $S$ (odd number of 1s): $D_0 \dots D_7 = 0,1,1,0,1,0,0,1$.
> - $C_{out}$ (two or more 1s): $D_0 \dots D_7 = 0,0,0,1,0,1,1,1$.
>
> (c) $101$ is index 5. $S = D_5 = 0$ and $C_{out} = D_5 = 1$. The invariant: $2\cdot 1 + 0 = 2 = 1 + 0 + 1$. ✓
>
> (d) False. The mux only *picks* values that already exist (the constants). The "arithmetic" was done in advance when you wrote the truth table. This is sum-of-products with data bits attached to the AND terms.
>
> *Blends: mux as decoder + AND + OR, full-adder truth table, the invariant as a self-check.*

> [!question]  
> **Problem 3.** A designer widens the ripple-carry adder inside the ALU from 4 bits to 8 bits. Assume every gate delay is $d$, wires are instant, and the adder uses the chapter's full-adder design with worst-case delay $(2n+1)d$.  
> (a) How long is the worst-case path at each width?  
> (b) A teammate says "doubling the width doubles the delay." Is that right?  
> (c) Another says "adding $0000 + 0000$ will always take the full $17d$." Is that right?  
> (d) The team swaps in a faster adder. What should they expect?

> [!check]- Answer & Why  
> (a) $n=4$ gives $9d$ and $n=8$ gives $17d$.
>
> (b) No. It grows by $8d$, which is four extra columns at $2d$ each. The delay is about $2d$ per column plus a fixed part, so it is not exactly proportional to width.
>
> (c) No. $(2n+1)d$ is a worst-case bound. With no carries to propagate, the output can settle sooner.
>
> (d) Faster adders usually spend extra or wider gates to shorten the carry chain. The critical path may then move to another part of the circuit, such as the XOR on $B$ or the result mux, so only shortening the *current* critical path reduces the worst case.
>
> *Blends: ripple-carry structure, critical path, ALU as a whole.*

> [!question]  
> **Problem 4.** The ALU is set to AND with $A = 1111$ and $B = 0001$ (so $sub = 0$). Assume, as in the chapter's original encoding, that $S_1 = 0$ for the logic operations.  
> (a) What is $R$?  
> (b) Is the adder inside the ALU still computing? What are its $c_4$ and sum?  
> (c) What are $Z$, $V$ and $C$?  
> (d) A classmate says the mux "turns off" the adder during AND. What is wrong?

> [!check]- Answer & Why  
> (a) The control code is decoded and the mux passes the AND candidate. $R = 1111 \cdot 0001 = 0001$.
>
> (b) Yes. The adder always sees $A$ and $B'$ (here $B' = B$), so it computes $1111 + 0001 = 10000$. That gives $c_4 = 1$ and sum $0000$. This result is simply not selected.
>
> (c) $Z$ comes from $R$, and $R = 0001$ is not zero, so $Z = 0$. The flag formulas include $S_1$: $C = S_1 c_4 = 0 \cdot 1 = 0$, and likewise $V = 0$. This stops the ALU from reporting adder carries during AND or OR.
>
> (d) A mux chooses which value reaches the output. It does not stop the circuits that produce the unpicked values from computing. That is why the flags must be gated explicitly.
>
> *Blends: mux boundary condition, decoded control, flag invariants, carry traps.*

### Novel Transfer Challenge

> [!question]  
> A designer needs a small **"negate-or-pass" unit** for 4-bit signed numbers. A control bit $m$ chooses the output: when $m = 0$ it outputs $X$ unchanged, and when $m = 1$ it outputs $-X$. The designer may reuse the chapter's pieces (a 4-bit ripple-carry adder, XOR gates, a mux) but no new kinds of parts.
>
> (a) Show how to build it with the adder and XOR gates only, without a mux. What goes on the adder's $A$ input, $B$ input and $c_0$?  
> (b) Run $X = 0110$ with $m = 1$. Show the carries and $R$.  
> (c) Run $X = 1000$ ($-8$) with $m = 1$. What is $R$, and what does $V$ say?  
> (d) An alternative design computes $-X$ separately and uses a 2-to-1 mux to choose. What does that design need that the first one doesn't, and when might you still prefer it?

> [!check]- Answer & Why  
> (a) Tie the adder's $A$ input to $0000$. Feed $X$ into the $B$ side through XOR gates controlled by $m$, so $b'_i = x_i \oplus m$. Drive $c_0 = m$. This is the ALU's subtract trick: when $m = 1$ it computes $0 + \bar X + 1 = -X$, and when $m = 0$ it computes $0 + X + 0 = X$.
>
> (b) $B' = 1001$ and $c_0 = 1$, so:
>
> - Bit 0: $0 + 1 + 1 = 2$, so $S = 0$ and $c_1 = 1$.
> - Bit 1: $0 + 0 + 1 = 1$, so $S = 1$ and $c_2 = 0$.
> - Bit 2: $0 + 0 + 0 = 0$, so $S = 0$ and $c_3 = 0$.
> - Bit 3: $0 + 1 + 0 = 1$, so $S = 1$ and $c_4 = 0$.
>
> $R = 1010 = -8 + 2 = -6$. ✓
>
> (c) $B' = 0111$ and $c_0 = 1$. Every column gives sum 0 with a carry until the top column, so $R = 1000$, which is still $-8$. The carries are $c_3 = 1$ and $c_4 = 0$, so $c_3 \oplus c_4 = 1$ and overflow is flagged. This matches the trap "expecting $-(-8)$ to be $+8$ in 4 bits": $+8$ does not exist with weights $-8, 4, 2, 1$. As a check, the operands $0$ and $b'_3 = 0$ have the same top bit, but the result's top bit is 1, which is exactly the overflow pattern.
>
> (d) The mux design needs a *second* circuit that already computes $-X$ (an inverter bank plus its own incrementer), because a mux only picks values that exist. It cannot create $-X$ from $X$. The XOR-plus-carry-in design folds negation into one adder, so it is smaller. The mux design could be preferable if both $X$ and $-X$ are needed at the same time, since the first design produces only one at once.
>
> *Synthesizes: two's complement (invert + 1), XOR-controlled B with $c_0$ from the ALU, ripple carries and the $c_3, c_4$ overflow check, and the mux boundary (choosing vs creating).*


# Sequential Logic: Memory, Clocks, and State Machines

## Feedback and the SR Latch

## Feedback and the SR Latch

### Advance Organizer

**Where this fits.** So far you have built circuits such as adders, where signals flow one way, from inputs to outputs. Change the inputs and the old answer is gone. Such a circuit is called **combinational**: it has no memory.

A processor also needs to *keep* values. This unit builds the smallest circuit that does: a **latch**, which stores one bit. A circuit whose behaviour depends on something it stored earlier is called **sequential**.

**The anchor.** You press an elevator call button and let go. The light stays on. It goes off only when the car arrives.

| Elevator | Latch word | Meaning |
| --- | --- | --- |
| You press the button | **set** | make the stored bit 1 |
| The car arrives | **reset** | make the stored bit 0 |
| Nothing happens | **hold** | keep whatever is stored |

A **pulse** is an input that goes to 1 briefly and then returns to 0, like your finger on the button.

**Two refreshers.**

- A **NOR** gate outputs 1 only when both of its inputs are 0.
- A **trace table** has one row per step and records the values after that step.

### Entry Prediction

> [!question] Commit before reading on  
> Take two NOR gates. Gate 1 reads input **R** and the output of gate 2. Gate 2 reads input **S** and the output of gate 1. Gate 1's output is called **Q**.
>
> Right now S = 0 and R = 0. A moment ago, S was pulsed to 1. Is Q now 0, 1, or impossible to tell? What if R had been pulsed instead?

> [!check]- Answer & Why  
> After an S pulse, Q = 1. After an R pulse, Q = 0. The inputs right now are identical (0, 0), but the outputs differ, because the circuit kept a record of which pulse came last.

### Intuition to Formalism

#### The wiring

```mermaid
flowchart LR
    R["R (reset input)"] --> G1["Gate 1: NOR"]
    S["S (set input)"] --> G2["Gate 2: NOR"]
    G1 --> Q["Q (stored bit)"]
    G2 --> P["Q̄ (partner output)"]
    Q -- "fed back" --> G2
    P -- "fed back" --> G1
```

$$
Q = \overline{R + \overline{Q}} \qquad \overline{Q} = \overline{S + Q}
$$

A **feedback loop** is a wire path that leads from a gate's output, possibly through other gates, back to that same gate's input. Here gate 1 feeds gate 2, and gate 2 feeds gate 1. This pair is called **cross-coupled**.

The second output is written $\overline{Q}$ ("not Q") because in normal use it is the opposite of Q. Keep an eye on that promise; one input combination breaks it.

#### Two shortcuts for tracing NOR

1. **A 1 wins.** If either input is 1, the output is 0.
2. **A 0 steps aside.** If one input is 0, the output is NOT of the other input.

Because of the loop, you cannot trace left to right once, since each gate needs the other's answer. Instead, start from the **old** output values, apply the new inputs, and recompute one gate at a time until nothing changes. The circuit has then **settled**.

#### Worked example: a set pulse

Start with Q = 0 and $\overline{Q}$ = 1, both inputs 0.

| Step | S | R | Q | $\overline{Q}$ | What happened and why |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 1 | Resting |
| 1 | 1 | 0 | 0 | 1 | S rises; gates have not reacted yet |
| 2 | 1 | 0 | 0 | **0** | Gate 2 sees S = 1, and a 1 wins |
| 3 | 1 | 0 | **1** | 0 | Gate 1 now sees two 0s |
| 4 | 1 | 0 | 1 | 0 | Gate 2 rechecked: no change, settled |
| 5 | **0** | 0 | 1 | 0 | S falls, and **nothing else changes** |

Step 5 is the key. Gate 2 still sees a 1, now coming from Q instead of from S. **Q has taken over S's job.** That is why the pulse can end.

The pulse must last long enough for the change to get through both gates (their propagation delays). Every trace in this unit assumes it does.

#### Faded example: a reset pulse

> [!question] Fill in the blanks  
> Continue from Q = 1, $\overline{Q}$ = 0.
>
| Step | S | R | Q | $\overline{Q}$ | Reason |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | 0 | Resting |
| 1 | 0 | 1 | 1 | 0 | R rises |
| 2 | 0 | 1 | **0** | 0 | Gate 1 sees R = 1 |
| 3 | 0 | 1 | ? | ? | Which gate reacts, and why? |
| 4 | 0 | 0 | ? | ? | R falls |

> [!check]- Answer & Why  
> Step 3: Q = 0, $\overline{Q}$ = **1**. Gate 2 now sees S = 0 and Q = 0, so it outputs 1.
>
> Step 4: Q = **0**, $\overline{Q}$ = **1**. Gate 1 still sees a 1, now from $\overline{Q}$ instead of from R. The partner output has taken over R's job.

#### The same story over time

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" width="100%" role="img" aria-label="(svg_diagram) Timing of S, R and Q">  
<title>(svg_diagram) Timing of S, R and Q</title>  
<g fill="currentColor" font-size="14" font-family="sans-serif">  
<text x="10" y="18">(svg_diagram) Time runs left to right</text>  
<text x="10" y="65">S</text>  
<text x="10" y="115">R</text>  
<text x="10" y="165">Q</text>  
<text x="55" y="200">hold 0</text>  
<text x="132" y="200">set</text>  
<text x="225" y="200">hold 1</text>  
<text x="328" y="200">reset</text>  
<text x="420" y="200">hold 0</text>  
</g>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<path d="M40 70 H120 V45 H170 V70 H500" />  
<path d="M40 120 H320 V95 H370 V120 H500" />  
<path d="M40 170 H130 V145 H328 V170 H500" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.5">  
<path d="M120 35 V180" />  
<path d="M320 35 V180" />  
</g>  
</svg>

Q changes slightly **after** the input does, because gates take time. It then stays put after the input goes away.

#### The rule

| S | R | Q afterwards | Name |
| --- | --- | --- | --- |
| 0 | 0 | unchanged | **hold** |
| 1 | 0 | 1 | **set** |
| 0 | 1 | 0 | **reset** |
| 1 | 1 | 0, and $\overline{Q}$ is 0 too | **forbidden input combination** |

This circuit is the **SR latch**, named for Set and Reset.

### First-Principles Mechanism & Misconceptions

#### Why holding works

With S = R = 0, both zeros step aside, so each gate acts as a NOT. The loop becomes two NOTs in a ring:

| Try (Q, $\overline{Q}$) | Do both gates agree? |
| --- | --- |
| (1, 0) | Yes, it stays |
| (0, 1) | Yes, it stays |
| (0, 0) | No, both gates want to output 1 |
| (1, 1) | No, both gates want to output 0 |

There are exactly **two** self-consistent resting arrangements. Two possibilities is what one bit can record. The inputs choose which one you land in, and the loop keeps you there.

#### Misconception 1: "Outputs depend only on the current inputs"

> [!question] Predict  
> Two identical latches both have S = 0 and R = 0. Must their Q outputs match?

> [!check]- Answer & Why  
> **No.** One may have been set last and the other reset last.
>
> **Refute:** your two traces both ended with inputs (0, 0), one with Q = 1 and one with Q = 0.
>
> **Repair:** "current inputs decide the output" holds for circuits **without** feedback. With this loop, you need the inputs *and* the stored value.

#### Misconception 2: "S = 0 and R = 0 clears the bit"

> [!question] Predict  
> A latch holds Q = 1. Both inputs stay at 0 for a long time. What is Q?

> [!check]- Answer & Why  
> **Q = 1.** Gate 2 reads Q = 1, so $\overline{Q}$ = 0. Gate 1 reads R = 0 and $\overline{Q}$ = 0, so Q = 1.
>
> **Repair:** two zeros mean "no order given", not "store zero". To clear the bit, you need a 1 on R. Taking your finger off the elevator button does not turn off its light.

#### Boundary: S = R = 1

A 1 wins at both gates, so Q = 0 and $\overline{Q}$ = 0. While the inputs are held, this output is perfectly predictable. The trouble is that the two outputs are no longer opposites.

The bigger problem comes on release. Suppose both inputs drop **together** and the two gates are exactly equally fast:

| Moment | S | R | Q | $\overline{Q}$ |
| --- | --- | --- | --- | --- |
| Both held | 1 | 1 | 0 | 0 |
| Both released | 0 | 0 | 0 | 0 |
| One gate delay later | 0 | 0 | 1 | 1 |
| Two gate delays later | 0 | 0 | 0 | 0 |

In this idealized model it flips forever. In real hardware, tiny differences in speed and electrical noise let one gate win, possibly after an unusually long wavering period. **The logic diagram cannot tell you which gate wins.**

"Together" means the second input drops before the effect of the first has travelled around the loop. Nothing inside the latch prevents S = R = 1, so whoever drives the inputs must avoid it.

**Where this table applies:** to the latch built from NOR gates. A NAND-built version exists, but its inputs behave differently, so do not reuse this table for it.

### Contrasting Cases

Compare the latch with a **non-example** that also uses two NOR gates but has no loop: X = NOR(S, R), then Y = NOR(X, 0). This simplifies to Y = S OR R.

| Case | Circuit | History of (S, R) | Final output | Lesson |
| --- | --- | --- | --- | --- |
| A | Latch | (1,0) → (0,0) | Q = 1 | Remembers the set |
| B | Latch | (0,1) → (0,0) | Q = 0 | Same final inputs as A, different result |
| C | Latch | (1,0) → (0,0) → (1,0) → (0,0) | Q = 1 | A second set adds nothing |
| D | No loop | (1,0) → (0,0) | Y = 0 | **Forgets** as soon as the input ends |

Case D is a doorbell, which sounds only while pressed. Cases A to C are the elevator button. The difference is not the gate type or the gate count. It is the feedback.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain what keeps Q at 1 after S returns to 0. Name what each gate is reading.

> [!check]- Answer & Why  
> Gate 2 reads Q = 1, which forces $\overline{Q}$ = 0. Gate 1 reads R = 0 and $\overline{Q}$ = 0, so it keeps Q = 1. Each output supports the other, so S is no longer needed.

> [!question] 2. Pulse series  
> Q starts at 0. The (S, R) inputs take these values in order, settling each time:  
> (0,0), (1,0), (0,0), (0,1), (0,0), (0,1), (1,0), (0,0).  
> Write Q after each.

> [!check]- Answer & Why  
> **0, 1, 1, 0, 0, 0, 1, 1.**
>
> Every (0,0) copies the previous Q. The sixth input resets a bit that is already 0, so nothing changes. If any (0,0) gave you an automatic 0, revisit Misconception 2.

> [!question] 3. Discrimination  
> A latch is being held at S = R = 1. Find the final Q for each way of releasing it:  
> (a) S drops first, then R much later.  
> (b) R drops first, then S much later.  
> (c) Both drop together.

> [!check]- Answer & Why  
> (a) **Q = 0.** After S drops, the inputs are (0,1), a reset, which is then held.
>
> (b) **Q = 1.** After R drops, the inputs are (1,0), a set, which is then held.
>
> (c) **Cannot be predicted.** The gates race. In (a) and (b), the input released last decides the result.

> [!question] 4. Novel transfer  
> A door alarm must keep sounding after an intruder closes the door, until a guard turns a key. You have a door signal D (1 = open), a key signal K (1 = turned), and an SR latch whose Q drives the siren.
>
> First, wire the simplest version. Then find what goes wrong if the key is turned while the door is open, and fix it with gates you know.

> [!check]- Answer & Why  
> **Simplest version:** S = D, R = K.
>
> **Flaw:** with the door open and the key turned, S = R = 1, so Q = 0 and the siren goes silent while the door is still open. Releasing both together also leaves the result unpredictable.
>
> **Fix:** S = D, R = K AND (NOT D). The reset now works only when the door is closed. R can be 1 only when D = 0, so S and R are never both 1 once signals have settled.

> [!question] 5. Spiral link: tracing gate networks  
> When you traced XOR, NAND and NOR networks earlier, you computed each gate once, from inputs to output. Why does that fail for the latch, and what do you do instead?

> [!check]- Answer & Why  
> There is no first gate to compute, because each needs the other's output. Instead, begin with the old output values, update one gate at a time, and repeat until nothing changes. The starting value of Q must be given or already written by an earlier pulse.

### Retention Anchors

**Primitives**

- **Feedback loop:** an output finds its way back to its own gate's input.
- **Set, reset, hold:** write 1, write 0, keep.
- **Forbidden input combination:** S = R = 1.

**Causal edges**

- S = 1 → $\overline{Q}$ = 0 → Q = 1 → Q keeps $\overline{Q}$ at 0, even after S ends.
- R = 1 → Q = 0 → $\overline{Q}$ = 1 → $\overline{Q}$ keeps Q at 0, even after R ends.
- S = R = 1 → both outputs 0 → releasing together starts a race.

**Refuted**

- ~~Outputs depend only on current inputs.~~ With feedback, history matters.
- ~~S = R = 0 clears the bit.~~ It holds the bit.

**Coming next:** how to control *when* a latch is allowed to change.

## From Latches to the Clocked D Flip-Flop

## From Latches to the Clocked D Flip-Flop

### Advance Organizer

**Where you are:** gates → SR latch → **D latch → D flip-flop** → groups of stored bits.

**The problem:** an SR latch remembers one bit, but it can change *whenever* S or R becomes 1. A large circuit has many memory bits, and it needs an agreed moment for them to update.

**Two refreshers**

- **SR latch:** S = 1 sets Q to 1, R = 1 resets Q to 0, S = R = 0 holds the old Q, and S = R = 1 is forbidden.
- **2-to-1 multiplexer:** a select line chooses which of two data inputs reaches the output.

**We need a few words first**, because every example below uses them.

| Term | Plain meaning |
| --- | --- |
| Signal | The 0 or 1 on a wire, which can change over time |
| Waveform | A drawing of a signal over time: up means 1, down means 0 |
| Rising edge | The instant a signal goes from 0 to 1 |
| Falling edge | The instant a signal goes from 1 to 0 |
| **Clock signal (CLK)** | A signal that alternates 0, 1, 0, 1 at a steady rate, used to say *when* things may happen |

**Worked example: a clock's speed.** One rising edge arrives every 10 ns, so the period is 10 ns. Frequency is 1 / period:

$$
f = \frac{1}{10 \times 10^{-9}\text{ s}} = 100{,}000{,}000 \text{ per second} = 100 \text{ MHz}
$$

MHz means "million cycles per second."

> [!question] Entry Prediction  
> A memory box has a data input D and a clock input CLK. It is told to "take D when the clock says go." CLK is 1 from 5 ns to 10 ns. D is 1 at 5 ns, then drops to 0 at 7 ns.  
> What does the box output at 12 ns? Write down your answer and the rule you used.

> [!check]- Answer & Why  
> It depends on what "go" means, and that is the subject of this unit.
>
> - If the box takes D **the whole time** CLK is 1, it sees the drop at 7 ns and outputs **0**.
> - If the box takes D **only at the instant** CLK rises (5 ns), it outputs **1**.
>
> Both kinds of box exist.

### Intuition to Formalism (Concreteness Fading)

#### The picture to keep in your head

- An **open window**: for as long as it is open, whatever happens outside gets in.
- A **camera shutter**: it clicks at one instant, and the photo stays the same afterwards.

#### Step 1: Build the window (the D latch)

We want one data wire D, and the clock deciding whether D is let in. Put two AND gates in front of an SR latch:

- S = D AND CLK
- R = (NOT D) AND CLK

```mermaid
flowchart LR
  D["D (data)"] --> A1["AND"]
  C["CLK"] --> A1
  D --> N["NOT"]
  N --> A2["AND"]
  C --> A2
  A1 -->|S| SR["SR latch"]
  A2 -->|R| SR
  SR --> Q["Q (stored bit)"]
```

| CLK | D | S | R | Q |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | holds old value |
| 0 | 1 | 0 | 0 | holds old value |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 |

No row has both S and R equal to 1, because D and NOT D are never both 1 once the gates have settled. The forbidden input is designed out.

This is the **level-sensitive D latch**. "Level-sensitive" means it responds to the clock's *level* (whether it is 1 or 0):

- CLK = 1: the latch is **transparent** (window open), so Q follows D.
- CLK = 0: the latch is **closed**, so Q holds.

**The same thing seen as a multiplexer.** Let CLK be the select line. Choice 0 is the latch's own output fed back, and choice 1 is D.

$$
Q_{\text{new}} = \overline{CLK}\cdot Q_{\text{old}} + CLK \cdot D
$$

```mermaid
flowchart LR
  D["D"] -->|input 1| M["2-to-1 multiplexer"]
  C["CLK"] -->|select| M
  M --> Q["Q"]
  Q -->|input 0, feedback| M
```

> [!question] Checkpoint 1  
> A D latch holds Q = 1. In order: CLK is 0 and D changes to 0. Then CLK becomes 1. Then CLK becomes 0. Then D becomes 1. Give Q after each of the four events.

> [!check]- Answer & Why  
> **1, 0, 0, 0.**
>
> 1. The latch is closed, so D is ignored.
> 2. The window opens, and Q takes D = 0.
> 3. The window closes, keeping 0.
> 4. The latch is closed, so the new D is ignored.
>
> If you missed one, ask at each event "is CLK 1 right now?" before looking at D.

#### Step 2: Turn two windows into a camera (the D flip-flop)

**We need the D latch first because** the camera is built from two of them.

Think of an entrance with two doors, wired so that one is shut whenever the other is open. Nobody can walk straight through.

Place two D latches in a row. The first is open when CLK = 0, and the second is open when CLK = 1. M is the wire between them.

```mermaid
flowchart LR
  D["D"] --> L1["First D latch: open when CLK = 0"]
  L1 -->|M| L2["Second D latch: open when CLK = 1"]
  L2 --> Q["Q"]
  C["CLK"] --> N["NOT"]
  N --> L1
  C --> L2
```

| Moment | First latch | Second latch | Effect |
| --- | --- | --- | --- |
| CLK = 0 | open | closed | M follows D, Q holds |
| Rising edge | closes | opens | M keeps the last D, and Q receives it |
| CLK = 1 | closed | open | M cannot change, so Q cannot change |
| Falling edge | opens | closes | Q keeps its value |

This is the **edge-triggered D flip-flop**. "Edge-triggered" means it takes in data at a clock *edge*. Ours uses the rising edge.

#### Worked Example: one input, both devices

Both start with Q = 0. CLK rises at 5, 15, and 25 ns.

| Time (ns) | CLK | D | Latch Q | M | Flip-flop Q | What happens |
| --- | --- | --- | --- | --- | --- | --- |
| 0–3 | 0 | 0 | 0 | 0 | 0 | Starting values |
| 3–5 | 0 | 1 | 0 | 1 | 0 | Only M follows D |
| 5–7 | 1 | 1 | 1 | 1 | **1** | Edge: flip-flop samples 1 |
| 7–10 | 1 | 0 | **0** | 1 | 1 | Latch follows D, flip-flop does not |
| 10–15 | 0 | 0 | 0 | 0 | 1 | Both outputs hold |
| 15–17 | 1 | 0 | 0 | 0 | **0** | Edge: samples 0 |
| 17–20 | 1 | 1 | **1** | 0 | 0 | Only the latch follows |
| 20–25 | 0 | 1 | 1 | 1 | 0 | Both outputs hold |
| 25–27 | 1 | 1 | 1 | 1 | **1** | Edge: samples 1 |
| 27–30 | 1 | 0 | **0** | 1 | 1 | Only the latch follows |
| 30–35 | 0 | 0 | 0 | 0 | 1 | Both outputs hold |

The same data as waveforms (dashed lines mark rising edges):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 260" width="100%" role="img" aria-label="Latch versus flip-flop waveforms (svg_diagram)">  
<title>Latch versus flip-flop waveforms (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="260" fill="`#ffffff`" />  
<g stroke="`#999999`" stroke-dasharray="4 4"><line x1="160" y1="18" x2="160" y2="232" /><line x1="320" y1="18" x2="320" y2="232" /><line x1="480" y1="18" x2="480" y2="232" /></g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`"><text x="8" y="50">CLK</text><text x="8" y="105">D</text><text x="8" y="160">Latch Q</text><text x="8" y="215">FF Q</text><text x="76" y="250">0</text><text x="156" y="250">5</text><text x="233" y="250">10</text><text x="313" y="250">15</text><text x="393" y="250">20</text><text x="473" y="250">25</text><text x="553" y="250">30</text><text x="625" y="250">35 ns</text></g>  
<g fill="none" stroke-width="2.5"><path stroke="`#111111`" d="M80,60 H160 V30 H240 V60 H320 V30 H400 V60 H480 V30 H560 V60 H640" /><path stroke="`#1f5fbf`" d="M80,115 H128 V85 H192 V115 H352 V85 H512 V115 H640" /><path stroke="`#b45309`" d="M80,170 H160 V140 H192 V170 H352 V140 H512 V170 H640" /><path stroke="`#15803d`" d="M80,225 H160 V195 H320 V225 H480 V195 H640" /></g>  
</svg>

#### The abstract rules

- **D latch:** while CLK = 1, Q = D. While CLK = 0, Q holds.
- **Rising-edge D flip-flop:** at each rising edge, Q takes the value D had just before the edge. At all other times, Q holds.

**How to draw a flip-flop output:** mark every rising edge, read D at each mark, and draw Q flat until the next mark.

#### Faded Example: you finish it

> [!question] Complete the last two columns  
> Both start at Q = 0. The first four rows are done for you.
>
| Time (ns) | CLK | D | Latch Q | Flip-flop Q |
| --- | --- | --- | --- | --- |
| 0–3 | 0 | 1 | 0 | 0 |
| 3–5 | 0 | 0 | 0 | 0 |
| 5–7 | 1 | 0 | 0 | 0 |
| 7–10 | 1 | 1 | 1 | 0 |
| 10–15 | 0 | 1 | ? | ? |
| 15–17 | 1 | 1 | ? | ? |
| 17–20 | 1 | 0 | ? | ? |
| 20–25 | 0 | 0 | ? | ? |
| 25–27 | 1 | 0 | ? | ? |
| 27–29 | 1 | 1 | ? | ? |
| 29–30 | 1 | 0 | ? | ? |
| 30–35 | 0 | 0 | ? | ? |

> [!check]- Answer & Why
>
| Time (ns) | Latch Q | Flip-flop Q | Why |
| --- | --- | --- | --- |
| 10–15 | 1 | 0 | Latch holds, flip-flop has seen no new edge |
| 15–17 | 1 | 1 | Edge at 15 samples D = 1 |
| 17–20 | 0 | 1 | Only the latch follows D |
| 20–25 | 0 | 1 | Both hold |
| 25–27 | 0 | 0 | Edge at 25 samples D = 0 |
| 27–29 | 1 | 0 | Short pulse on D passes through the latch only |
| 29–30 | 0 | 0 | Latch follows D back down |
| 30–35 | 0 | 0 | Both hold |

### First-Principles Mechanism & Misconceptions

**Why the latch lets changes through:** while CLK = 1, the AND gates keep passing D to the SR latch. Nothing limits this to one moment.

**Why the flip-flop does not:** there is never an open path from D all the way to Q. One of the two latches is always closed.

#### Misconception 1: "A flip-flop follows D whenever the clock is high"

> [!question] Predict  
> In the worked example, CLK is 1 from 25 to 30 ns, and D drops to 0 at 27 ns. What is the flip-flop's Q at 28 ns?

> [!check]- Answer & Why (Refute and Repair)  
> **Q = 1.**
>
> - **Refute:** at 28 ns the first latch is closed. M is still 1, and the drop in D cannot get past the first latch. The open second latch sees only M.
> - **Repair:** do not read "clock is high" as "flip-flop is listening." Say "it took a picture at 25 ns."

#### Misconception 2: "One edge pushes a value through a whole chain"

```mermaid
flowchart LR
  IN["D_in"] --> F1["Flip-flop 1"]
  F1 -->|Q1| F2["Flip-flop 2"]
  F2 -->|Q2| F3["Flip-flop 3"]
  F3 --> OUT["Q3"]
  C["CLK (shared)"] --> F1
  C --> F2
  C --> F3
```

> [!question] Predict  
> Q1, Q2, and Q3 start at 0. D_in is 1 at the first rising edge. It then changes to 0, well before the second edge, and stays 0. Give Q1 Q2 Q3 after edges 1, 2, and 3.

> [!check]- Answer & Why (Refute and Repair)
>
| After edge | Q1 | Q2 | Q3 |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 0 | 1 | 0 |
| 3 | 0 | 0 | 1 |
>
> - **Refute:** at edge 1, flip-flop 2 samples Q1 as it was *just before* the edge, which is 0. Gates have propagation delay, so Q1's new 1 appears slightly after the edge. By then flip-flop 2's first latch has closed.
> - **Repair:** at each edge, first write down every D value from *before* the edge, then update all the outputs together. The bit moves **one stage per edge**.

#### Boundaries: when this model applies

- **D must hold still around the sampling edge.** If D changes at, or extremely close to, the rising edge, these rules do not tell you what Q will be. Every exercise here keeps D still at that moment.
- A latch has the same kind of sensitive moment at its **closing** edge (CLK going from 1 to 0).
- The waveforms draw outputs as changing instantly. Real outputs change slightly later, which matters for the chain argument above.
- The two-latch drawing is a logical model that treats CLK and NOT CLK as switching at the same instant. Real circuit designs have to account for the NOT gate's delay.
- Falling-edge flip-flops also exist. They sample when CLK goes from 1 to 0.
- A starting value of Q is an assumption stated by each example. The rules above do not determine it.

### Contrasting Cases

| Circuit | When can Q change? | D changes while CLK = 1 | Remembers? |
| --- | --- | --- | --- |
| SR latch | Whenever S or R is 1 | It has no D or CLK input | Yes |
| D latch | The whole time CLK = 1 | Q follows | Yes |
| D flip-flop | Only at rising edges | Q ignores it | Yes |
| **Non-example:** D AND CLK | Whenever D or CLK changes the result | Output follows | **No** |

The AND gate passes D while CLK = 1, just as a latch does. When CLK = 0 its output is 0, whatever D was before. Without feedback there is no memory.

**Same wiring, different device.** Take the three-stage chain, hold CLK at 1, and set D_in to 1:

- With **three D latches** sharing CLK, all are open, so the 1 runs through all three after their gate delays.
- With **three flip-flops**, a CLK that merely stays at 1 has no new rising edge, so nothing moves.

### Exit Check (Unassisted Production)

Answer all five before opening any key.

> [!question] 1. Mechanism recall  
> Using the two latches, explain why changing D while CLK = 1 does not change a rising-edge flip-flop's Q.

> [!check]- Answer & Why  
> The first latch is open only when CLK = 0, so it is closed now. M keeps the value captured at the rising edge. The second latch is open, but it sees only M, not D.

> [!question] 2. Discrimination  
> Both outputs start at 0. Which output, X or Y, comes from the flip-flop? Name one slot that proves it.
>
| Slot | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CLK | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| D | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| X | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| Y | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 |

> [!check]- Answer & Why  
> **Y is the flip-flop, X is the latch.** In slot C, D rises while CLK stays 1. X follows immediately, which only the latch does. Y waits for the next rising edge (slot E). Slot F also proves it: X follows D down while Y holds.

> [!question] 3. Draw it yourself  
> Both outputs start at 0. Write the latch output and the flip-flop output for all ten slots, then sketch them as waveforms.
>
| Slot | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CLK | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| D | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 |

> [!check]- Answer & Why
>
| Slot | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Latch Q | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| Flip-flop Q | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |
>
> The rising edges are at the starts of slots 2, 7, and 10, where the sampled D values are 1, 0, and 1. The flip-flop changes only there. The latch copies D in every slot with CLK = 1 and holds in every slot with CLK = 0.

> [!question] 4. Novel transfer  
> Connect a flip-flop's Q through a NOT gate back to its own D. Start with Q = 0 and use a 100 MHz clock.  
> (a) What is Q after each of four rising edges? (b) What is Q's frequency? (c) Why would a D latch behave badly in the same wiring?

> [!check]- Answer & Why  
> (a) **1, 0, 1, 0.** At each edge, D holds NOT of the old Q. The new D arrives after the edge, so it waits for the next one.  
> (b) **50 MHz.** Q flips once every 10 ns, so one full 0-then-1 cycle takes 20 ns.  
> (c) While CLK = 1, the latch is open. Q changes, NOT Q changes D, and D changes Q again, over and over. How many flips occur depends on gate delays and on how long CLK stays high.

> [!question] 5. Spiral link: multiplexers  
> You have one 2-to-1 multiplexer. What do you connect to its select line and two data inputs to make a D latch? What changes if you swap the two data inputs?

> [!check]- Answer & Why  
> Connect CLK to select, the output Q back to input 0, and D to input 1. Select = 0 means "keep what you have," and select = 1 means "take D."  
> Swapping the data inputs gives a latch that is open when CLK = 0 and holds when CLK = 1. That is exactly the first latch in our flip-flop.

**Ready to move on when** you can do questions 3 and 4 unaided and explain your reasons. If question 3 went wrong in CLK = 0 slots, revisit Step 1. If the flip-flop changed between edges, revisit Step 2.

### Retention Anchors

**Primitives**

- **Clock:** a steady 0/1 signal that sets *when*.
- **D latch:** an open window while CLK = 1.
- **Rising-edge D flip-flop:** a camera shutter at each 0 → 1.

**Causal links**

- SR latch + two AND gates and a NOT → D latch.
- Two D latches with opposite clocks → D flip-flop.
- One latch always closed → no open path from D to Q.
- Each flip-flop samples the old value → one stage per edge in a chain.

**Refuted**

- ✗ "A flip-flop follows D while CLK is high." It samples at the edge and then holds.
- ✗ "One edge carries a bit through the whole chain." Each edge moves it one stage.

## Registers and the Register File

## Registers and the Register File

### Advance Organizer

**Where you are:** Chapter 3 (Sequential Logic), unit 19 of 55. You can already store **one bit**. This unit stores **several numbers**, lets you choose which one to change, and lets you choose which ones to look at.

**What you need from earlier:**

- **D flip-flop:** it copies its input $D$ to its output $Q$ at each **rising edge** (the moment the clock goes from 0 to 1) and holds that value until the next rising edge.
- **Multiplexer and decoder:** a multiplexer (mux) passes along the one data input named by its select bits, and a decoder turns on the one output line named by its input bits.
- **Hexadecimal:** one hex digit stands for 4 bits, so $\texttt{0xA} = 1010$.

**The problem to solve:** a flip-flop takes a new value at *every* rising edge. A useful storage unit must be able to say "keep what you have".

> [!question] Entry Prediction  
> A small storage unit has four 4-bit slots, R0 to R3. R1 holds `0111` and R2 holds `0101`. It has a control bit called **write enable (WE)**, and WE = 0. The value `1100` sits on the data input, aimed at R2. You also want to see the values of both R2 and R1.
>
> 1. What does R2 hold after the next rising edge?
> 2. What is the smallest number of rising edges needed before both values are visible?

> [!check]- Answer & Why
>
> 1. **R2 still holds `0101`.** WE = 0 means "keep". The `1100` is present on the input wires, but the circuit does not route it into storage.
> 2. **Zero**, if the unit has two separate output paths. Looking at a stored value uses only gates and wires, so no clock edge is involved. The sections below build the circuit that makes both answers true.

### Concrete-to-Abstract Model

#### Step 1: Four flip-flops side by side

Take four D flip-flops, connect all of them to the same clock, and give each one bit of a number. This group is a **multi-bit register**: several flip-flops that store one value together. Here it is a 4-bit register.

| Rising edge | Input before the edge | Stored after the edge |
| --- | --- | --- |
| 1 | `1001` (0x9) | `1001` |
| 2 | `0110` (0x6) | `0110` |
| 3 | `0000` (0x0) | `0000` |

The `1001` is lost at edge 2. This plain register cannot hold a value while its input changes.

#### Step 2: Add a choice in front of each flip-flop

Place a 2-to-1 mux before each flip-flop. The mux chooses between the **new bit** and the bit **already stored**. Its select line is the **write enable**: a control bit that decides whether the register takes a new value at the next rising edge.

```mermaid
flowchart LR
    IN["In: new bit"] -->|"mux input 1"| M{"2-to-1 mux"}
    WE["WE: write enable"] -->|"select"| M
    M -->|"D"| FF["D flip-flop"]
    CLK["Clock"] --> FF
    FF --> Q["Q: stored bit"]
    Q -->|"mux input 0: feedback"| M
```

$$
D = \overline{WE}\cdot Q + WE\cdot In
$$

- **WE = 0:** $D = Q$. The flip-flop captures its own value again, so nothing visibly changes.
- **WE = 1:** $D = In$. The flip-flop captures the new bit.

The flip-flop still captures at every rising edge. The mux controls **what** it captures. A 4-bit register has four of these cells sharing one WE and one clock.

#### Step 3: Four registers, one of them chosen for writing

A **register file** is a small set of registers with shared wiring for choosing among them. A **port** is one independent way in or out: the select bits that name a register, plus the data wires for its value.

Four registers need 2 select bits, because $2^2 = 4$. The left bit of the select is the high bit and the right bit is the low bit, so `10` names R2.

The **write port** has three inputs:

| Signal | Width | Meaning |
| --- | --- | --- |
| WD (write data) | 4 bits | the value offered for storage |
| WS (write select) | 2 bits | which register is the target |
| WE (write enable) | 1 bit | whether to store at all |

A decoder turns WS into four lines, exactly one of which is 1. ANDing each line with WE gives a **load** line for each register:

$$
load_2 = WE \cdot WS_1 \cdot \overline{WS_0}
$$

WD is wired to **all four** registers. Only a register whose load line is 1 takes it.

#### Step 4: Choosing what to look at

A **read port** is a 4-to-1 mux. Its two select bits pick which register's value appears on the output. Because a value is 4 bits wide, the port is really four one-bit muxes sharing the same select bits.

Two read ports are two such muxes, each with its own select (RS1, RS2) and its own output (RD1, RD2).

```mermaid
flowchart LR
    subgraph STORE["Storage: four 4-bit registers"]
        R0["R0"]
        R1["R1"]
        R2["R2"]
        R3["R3"]
    end
    WS["WS: write select"] --> DEC["2-to-4 decoder"]
    DEC --> GATE["4 AND gates"]
    WE["WE: write enable"] --> GATE
    GATE -->|"load0 to load3"| STORE
    WD["WD: write data"] --> STORE
    CLK["Clock"] --> STORE
    STORE -->|"all four values"| M1["Read port 1: 4-to-1 mux"]
    STORE -->|"all four values"| M2["Read port 2: 4-to-1 mux"]
    RS1["RS1"] --> M1
    RS2["RS2"] --> M2
    M1 --> RD1["RD1"]
    M2 --> RD2["RD2"]
```

#### The invariant (what is always true)

- **Writing:** at a rising edge, at most one register takes a new value, namely the one named by WS, and only if WE = 1. All others keep their values.
- **Reading:** RD1 and RD2 show the current contents of the registers named by RS1 and RS2. Reading changes nothing and waits for no edge. The signals only need their propagation delay to pass through the mux.

#### Boundary: reading and writing the same register in one cycle

Suppose R1 holds `0x7`, and during one cycle you write `0xC` to R1 while also reading R1. What should the read port show **before** the edge? There are two reasonable answers, and **the designer must state which one applies**.

| Rule | RD shows during the cycle | R1 after the edge | Hardware |
| --- | --- | --- | --- |
| Old-value rule | `0x7` (stored value) | `0xC` | the circuit above, unchanged |
| New-value rule | `0xC` (incoming WD) | `0xC` | extra gates and a mux on each read port |

The new-value rule needs the port to detect "WE is on **and** I am reading the register being written". Two bits match when their XOR is 0, so:

$$
same = \overline{(WS_1 \oplus RS_1) + (WS_0 \oplus RS_0)} \qquad useNew = WE \cdot same
$$

```mermaid
flowchart LR
    WS["WS"] --> EQ["same select? XOR, XOR, NOR"]
    RS["RS"] --> EQ
    EQ --> AND["AND"]
    WE["WE"] --> AND
    OLD["Stored value from read mux"] -->|"input 0"| BM{"2-to-1 mux"}
    WD["WD"] -->|"input 1"| BM
    AND -->|"useNew"| BM
    BM --> RD["RD"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trace four cycles

**Design:** 4 registers × 4 bits, one write port, two read ports, **old-value rule**.  
**Starting contents (already stored):** R0 = 3, R1 = 7, R2 = 5, R3 = A (all hex).  
**Convention:** one row is one clock cycle. Inputs stay steady during the row. RD1 and RD2 are the values seen **before** the rising edge that ends the row. The last four columns show contents **after** that edge.

**Method for each row, and why in this order:**

1. **Read first.** Use the contents from the previous row, because nothing new has been stored yet.
2. **Check WE.** If it is 0, no load line can be 1, so copy all four contents down.
3. **If WE = 1,** change only the register named by WS to WD.

| Cycle | WE | WS | WD | RS1 | RS2 | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  |  |  |  |  | 3 | 7 | 5 | A |
| 1 | 1 | 01 | C | 01 | 11 | 7 | A | 3 | **C** | 5 | A |
| 2 | 0 | 10 | F | 01 | 10 | C | 5 | 3 | C | 5 | A |
| 3 | 1 | 11 | 1 | 11 | 11 | A | A | 3 | C | 5 | **1** |
| 4 | 1 | 00 | 8 | 11 | 00 | 1 | 3 | **8** | C | 5 | 1 |

**Cycle 1 at gate level:**

- The decoder receives WS = `01` and turns on line 1 only.
- ANDing with WE = 1 gives load0 to load3 = 0, 1, 0, 0.
- R1's muxes pass WD = `1100`. The other registers' muxes pass their own stored bits.
- RS1 = `01` selects R1, which **still** holds 7. RS2 = `11` selects R3, which holds A.

**Cycle 3:** both ports may name the same register. They are two separate muxes looking at the same stored bits, so they do not interfere.

#### Faded practice: you finish it

Same design and rules. Starting contents: R0 = 2, R1 = 9, R2 = 4, R3 = E.

> [!question] Complete rows 2 and 3, then write one equation
>
| Cycle | WE | WS | WD | RS1 | RS2 | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  |  |  |  |  | 2 | 9 | 4 | E |
| 1 | 1 | 10 | 6 | 10 | 01 | 4 | 9 | 2 | 9 | 6 | E |
| 2 | 0 | 01 | B | 10 | 01 | ? | ? | ? | ? | ? | ? |
| 3 | 1 | 00 | D | 00 | 11 | ? | ? | ? | ? | ? | ? |
>
> Then write $load_3$ using WE, $WS_1$, and $WS_0$.

> [!check]- Answer & Why
>
| Cycle | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 6 | 9 | 2 | 9 | 6 | E |
| 3 | 2 | E | D | 9 | 6 | E |
>
> - **Row 2:** RD1 shows the 6 stored at the end of cycle 1. WE = 0 forces every load line to 0, so the B aimed at R1 is ignored.
> - **Row 3:** RD1 reads R0 and shows the old 2, because the old-value rule applies. D is stored only at the edge that ends the row.
> - $load_3 = WE \cdot WS_1 \cdot WS_0$. R3 is named by `11`, so both select bits appear uncomplemented.

#### Misconception 1: "A register captures whatever is on its input, even when write enable is off"

**Counterexample:** in cycle 2 of the worked example, WD = F and WS names R2, yet R2 stays 5.

**Why:** with WE = 0, each mux feeds the flip-flop its **own** output. The flip-flops do capture at that edge, but what they capture is the old value. WD never reaches their $D$ inputs.

**Where the idea comes from:** it is true of the plain register in Step 1, which has no write enable.

#### Misconception 2: "Reading two registers always takes two clock cycles"

**Counterexample:** in cycle 4, RD1 = 1 and RD2 = 3 appear in the same cycle.

**Why:** each read port is its own mux, wired to all four registers. The two selections happen side by side, and neither needs a rising edge.

**Boundary:** this requires **two read ports**. With one read port there is only one output, so two different values cannot be shown at the same time. A second port costs more multiplexers.

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A classmate builds the four-register file, but wires input 0 of every write-enable mux to the constant 0 where the feedback from $Q$ should go. Everything else is correct. What happens to the stored values when WE = 1 and WS = `10`? What happens when WE = 0? Explain why.

> [!check]- Answer & Why
>
> - **WE = 1, WS = `10`:** at the rising edge R2 takes WD, but R0, R1, and R3 all become `0000`.
> - **WE = 0:** all four registers become `0000`.
>
> **Why:** a flip-flop captures its $D$ input at every rising edge. "Keeping" a value means handing its own output back to that input. Without the feedback path, a register that is not loading has nothing to capture except 0.

> [!question] 2. Design and trace a new case  
> A scoreboard stores the scores of **8 teams**, each **6 bits** wide. A keypad changes one team's score at a time, and two screens show any two teams at once. It uses the **new-value rule**.
>
> 1. How many flip-flops, select bits per port, and one-bit write-enable muxes are needed? What size is the decoder?
> 2. Write the load equation for team 5.
> 3. Team 5 holds 17 and team 2 holds 9. In cycle A: WE = 1, WS = `101`, WD = `010100`, RS1 = `101`, RS2 = `010`. In cycle B: WE = 0, WS = `010`, WD = `111111`, with the same read selects. Give both screen values in each cycle and both scores after each edge.
> 4. Can the keypad wiring change two teams' scores at the same rising edge?

> [!check]- Answer & Why  
> **1. Sizes**
>
> - Flip-flops: $8 \times 6 = 48$.
> - Select bits: 3 per port, because $2^3 = 8$.
> - Write-enable muxes: 48, one per flip-flop.
> - Decoder: 3-to-8, with 8 AND gates to combine its lines with WE.
> - Each read port uses six one-bit 8-to-1 muxes, one for each bit of a score.
>
> **2.** $load_5 = WE \cdot WS_2 \cdot \overline{WS_1} \cdot WS_0$, because team 5 is `101`.
>
> **3. Trace** (scores in decimal; `010100` is 20)
>
| Cycle | Screen 1 | Screen 2 | Team 5 after edge | Team 2 after edge |
| --- | --- | --- | --- | --- |
| A | 20 | 9 | 20 | 9 |
| B | 20 | 9 | 20 | 9 |
>
> - In cycle A, screen 1 reads the register being written while WE = 1, so the new-value rule sends WD to the screen. Under the old-value rule it would show 17.
> - Screen 2 reads a different register, so it shows the stored 9.
> - In cycle B, WE = 0. The selects match for screen 2, but useNew = 0, so the 63 on WD is neither shown nor stored.
>
> **4. No.** There is one write port: one WS value makes the decoder turn on exactly one line. Changing two scores at the same edge would need a second write port.

### Retention Anchors

**Core primitives**

- **Multi-bit register:** flip-flops sharing a clock that store one value together.
- **Write enable:** the mux select that chooses between a new value (1) and the stored value (0).
- **Write port:** WD, WS, and WE, built from a decoder and AND gates.
- **Read port:** a select and an output, built from multiplexers.

**Causal edges**

- WE = 0 → every load line is 0 → each flip-flop recaptures its own value → contents unchanged.
- WE = 1 → the decoder line named by WS goes to 1 → only that register takes WD at the rising edge.
- RS changes → the read mux picks another register → output changes after propagation delay, with no edge needed.
- $N$ registers → $n$ select bits where $2^n = N$.

**Boundary conditions**

- Same register read and written in one cycle: the output before the edge is old or new **by design choice**, so state the rule before you trace.
- The number of values you can read at once equals the number of read ports.
- The number of registers you can write at one edge equals the number of write ports.
- In this design the clock reaches every flip-flop unchanged, and write enable acts only through the muxes.

## Setup, Hold, and the Fastest Safe Clock

## Setup, Hold, and the Fastest Safe Clock

### Advance Organizer

**Where you are:** Chapter 3, Sequential Logic. You can build circuits that compute (adders) and circuits that remember (registers). This unit joins them and asks **how fast the clock may tick before the answers go wrong.**

**Two refreshers:**

- **D flip-flop:** at each rising clock edge (the clock going from 0 to 1), it copies its input **D** to its output **Q** and keeps it until the next rising edge. A register is a group of flip-flops sharing one clock.
- **Gate delay:** gates take time to respond, and in a ripple-carry adder the carry passes through the full adders one at a time. The slowest route is the **critical path**.

**Time units:** $\text{period} = 1/\text{frequency}$, and 1 ns = 1000 ps. So a 1 GHz clock has a period of 1000 ps.

---

> [!question] Entry Prediction  
> One register feeds an adder, and a second register captures the sum. It works at 2 GHz.
>
> 1. If you keep raising the clock frequency, do you get more correct additions per second forever?
> 2. If some register-to-register circuit captures wrong values, will slowing the clock always fix it?
>
> Commit to yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. The adder needs a certain time to produce its answer, and a faster clock does not shorten that time. Eventually the second register captures before the answer is ready.
> 2. Some failures happen because new data arrives **too soon** after a clock edge. Waiting longer for the next edge does nothing about that.

---

### Concrete-to-Abstract Model

#### The concrete case

```mermaid
flowchart LR
    CLK([Clock]) -.-> RA[Register A]
    CLK -.-> RB[Register B]
    CLK -.-> RS[Result register]
    RA -->|4 bits| ADD[4-bit ripple-carry adder]
    RB -->|4 bits| ADD
    ADD -->|4-bit sum| RS
```

Use these delays. They are simplified teaching values.

| Part | Delay |
| --- | --- |
| Register: clock edge until Q shows the new value | 40 ps |
| Each full adder: any input to either output | 50 ps |
| Result register: D must be steady **before** the edge | 30 ps |
| Result register: D must stay steady **after** the edge | 20 ps |

Registers A and B used to hold `0000` and `0000`. At time 0, a clock edge makes them capture `0111` and `0001`. The correct sum is `1000`.

| Time | What happens | Adder's sum output |
| --- | --- | --- |
| 0 ps | Clock edge | `0000` (old) |
| 40 ps | A and B outputs show the new numbers | `0000` |
| 90 ps | Full adders respond to the new bits; first carry appears | `0110` |
| 140 ps | Carry reaches bit 1 | `0100` |
| 190 ps | Carry reaches bit 2 | `0000` |
| 240 ps | Carry reaches bit 3 | **`1000`** (correct) |

The output passes through **wrong values** before it settles. That is harmless, as long as the result register does not capture during that time.

The result register needs the answer 30 ps before the next edge. So the next edge can come no earlier than $240 + 30 = 270$ ps.

#### Naming the three timing numbers

- **Clock-to-output delay** ($t_{cq}$): the time from a clock edge until Q shows the newly captured value. Here, 40 ps.
- **Setup time** ($t_{su}$): how long D must be steady **before** the edge. Here, 30 ps.
- **Hold time** ($t_h$): how long D must stay steady **after** the edge. Here, 20 ps.

"Steady" means not changing. The diagram shows one flip-flop around one clock edge.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Setup, hold, and clock-to-output timing around a rising clock edge (svg_diagram)">  
<title>Setup, hold, and clock-to-output timing (svg_diagram)</title>  
<rect x="200" y="90" width="200" height="52" fill="currentColor" fill-opacity="0.14" />  
<line x1="320" y1="30" x2="320" y2="230" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="320" y="20" text-anchor="middle" font-size="13" fill="currentColor">rising edge, 0 ps (svg_diagram)</text>  
<text x="10" y="60" font-size="14" fill="currentColor">CLK</text>  
<path d="M70 70 H320 V40 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="260" y="103" text-anchor="middle" font-size="12" fill="currentColor">setup 30 ps</text>  
<text x="362" y="103" text-anchor="middle" font-size="12" fill="currentColor">hold 20 ps</text>  
<text x="10" y="128" font-size="14" fill="currentColor">D</text>  
<path d="M70 110 H155 L175 135 H445 L465 110 H600 M70 135 H155 L175 110 H445 L465 135 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="260" y="127" text-anchor="middle" font-size="12" fill="currentColor">must not change</text>  
<text x="10" y="193" font-size="14" fill="currentColor">Q</text>  
<path d="M70 175 H470 L490 200 H600 M70 200 H470 L490 175 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="220" y="192" text-anchor="middle" font-size="12" fill="currentColor">old value</text>  
<text x="545" y="192" text-anchor="middle" font-size="12" fill="currentColor">new value</text>  
<path d="M320 218 H480 M320 212 V224 M480 212 V224" fill="none" stroke="currentColor" />  
<text x="400" y="240" text-anchor="middle" font-size="12" fill="currentColor">clock-to-output 40 ps</text>  
</svg>

If D changes inside the shaded window, the flip-flop **guarantees nothing**. Q may get the old value, the new value, or hover between 0 and 1 for an unpredictable time before settling.

#### The two rules

Let $T$ be the clock period. For every route from one register, through gates, to another register:

**Setup rule (the slowest route must finish in time):**

$$
t_{cq} + t_{\text{logic, longest}} + t_{su} \le T
$$

**Hold rule (the fastest route must not arrive too soon):**

$$
t_{cq} + t_{\text{logic, shortest}} \ge t_h
$$

The smallest $T$ that satisfies the setup rule on **every** route is the **minimum clock period**:

$$
T_{min} = t_{cq} + t_{\text{logic, longest}} + t_{su}
$$

$$
f_{max} = \frac{1}{T_{min}} \qquad \text{so} \qquad f_{max}\text{ in GHz} = \frac{1000}{T_{min}\text{ in ps}}
$$

For our adder, $T_{min} = 40 + 200 + 30 = 270$ ps, so $f_{max} \approx 3.70$ GHz. Round a maximum frequency **down**, because rounding up would break the limit.

The hold rule uses the shortest route, through one full adder to sum bit 0: $40 + 50 = 90 \ge 20$. It passes.

*Assumption used throughout:* the clock edge reaches every register at exactly the same instant. Real chips have small differences, called clock skew, which this unit ignores.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: an add/subtract circuit

A row of XOR gates (20 ps) now sits between Register B and the adder, so the circuit can invert B for subtraction. The other delays are unchanged. Assume the add/subtract control signal is not changing.

| Step | Work | Why |
| --- | --- | --- |
| 1. List the routes | A → adder; B → XOR → adder | Data from A skips the XOR gates |
| 2. Longest logic delay | $20 + 4 \times 50 = 220$ ps | The setup rule is about the last bit to arrive |
| 3. Minimum period | $40 + 220 + 30 = 290$ ps | Launch, compute, then settle before capture |
| 4. Maximum frequency | $1000 / 290 \approx 3.44$ GHz | Frequency is the reciprocal of period |
| 5. Shortest logic delay | A → first full adder = 50 ps | The hold rule is about the first change to arrive |
| 6. Hold check | $40 + 50 = 90 \ge 20$ ✓ | The old value stays long enough |

At this speed, 1000 additions in a row, one per clock cycle, take $1000 \times 290$ ps $= 290$ ns.

#### Faded example: adding a zero flag

A new circuit has no XOR gates. A 4-input NOR gate reads the four sum bits and feeds a one-bit **zero-flag** flip-flop. The result register still captures the sum.

New delays: $t_{cq} = 50$, each full adder $= 60$, NOR gate $= 40$, $t_{su} = 30$, $t_h = 20$ (all in ps).

> [!question] Finish the analysis  
> Done for you: the longest logic route to the **result register** is $4 \times 60 = 240$ ps.
>
> 1. What is the longest logic route to the **zero-flag flip-flop**?
> 2. What are $T_{min}$ and $f_{max}$ for the whole circuit?
> 3. Does the hold rule pass?

> [!check]- Answer & Why
>
> 1. $240 + 40 = 280$ ps. The NOR gate cannot settle until the last sum bit reaches it.
> 2. $T_{min} = 50 + 280 + 30 = 360$ ps, so $f_{max} \approx 2.77$ GHz. All these registers share one clock, so the slowest route sets the limit for everything.
> 3. The shortest route is one full adder (60 ps) to the result register: $50 + 60 = 110 \ge 20$, so it passes. The route to the flag is even longer at its shortest, so it passes too.

#### Misconception 1: "A faster clock always means faster computation"

Return to the first adder, where `0111 + 0001` finishes at 240 ps.

| Period | Answer must be ready by | Result |
| --- | --- | --- |
| 300 ps | 270 ps | Correct, with 30 ps to spare |
| 270 ps | 240 ps | Correct, with nothing to spare |
| 250 ps | 220 ps | **Setup violation:** bit 3 changes at 240 ps, inside the window |

Raising the frequency does give more additions per second **up to $f_{max}$**. Beyond it, correct results are no longer guaranteed. To go further, you must shorten a delay, usually on the critical path.

A particular chip may still work slightly above the calculated limit if its parts are faster than their quoted delays. That is spare margin, not a guarantee.

#### Misconception 2: "Slowing the clock fixes every timing violation"

Connect one flip-flop's Q **directly** to the next flip-flop's D. Real parts vary, so $t_{cq}$ can have a fastest and a slowest value. Use the **slowest for setup** and the **fastest for hold**.

Suppose the fastest $t_{cq}$ is 10 ps and $t_h$ is 25 ps:

1. At the clock edge, both flip-flops begin to capture.
2. Only 10 ps later, the first one's new output reaches the second one's D.
3. The second one needed its old input until 25 ps. This is a **hold violation**.

The period $T$ is **not in the hold rule**. At 1 MHz the data still changes 10 ps after the edge.

**Repair:** add delay to that route. Two NOT gates in a row keep the same logic value. At 10 ps each, the new arrival time is $10 + 20 = 30 \ge 25$ ps. ✓

---

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences, explain why the clock period appears in the setup rule but not in the hold rule.

> [!check]- Answer & Why  
> The setup rule compares data launched at one edge with the capture at the **next** edge, so the time between edges (the period) matters. The hold rule concerns new data arriving too soon and disturbing the capture happening at the **same** edge. No later edge is involved, so changing the period cannot help.

> [!question] 2. Diagnose a failing chip  
> A chip has two register-to-register routes on one clock:
>
> - **Route P:** through an 8-bit ripple-carry adder, 40 ps per full adder.
> - **Route Q:** a plain wire, with no gates.
>
> Flip-flops: $t_{cq}$ is 20 ps at fastest and 50 ps at slowest, $t_{su} = 40$ ps, $t_h = 30$ ps. The chip gives wrong results at 2 GHz and **still** gives wrong results at 100 MHz.
>
> a) Find $f_{max}$ as set by the setup rule.  
> b) Find the cause of the failure and propose a fix using NOT gates (10 ps each).  
> c) After your fix, a new adder cuts Route P's longest delay to 200 ps and leaves its shortest delay unchanged. What is the new $f_{max}$?

> [!check]- Answer & Why  
> **a)** Route P's longest delay is $8 \times 40 = 320$ ps. $T_{min} = 50 + 320 + 40 = 410$ ps, so $f_{max} \approx 2.43$ GHz. Both 2 GHz (500 ps) and 100 MHz (10,000 ps) satisfy the setup rule, so setup is not the problem.
>
> **b)** Route Q breaks the hold rule: $20 + 0 = 20 < 30$ ps. Add two NOT gates, giving $20 + 20 = 40 \ge 30$. This preserves the logic value. Route Q's setup time requirement becomes $50 + 20 + 40 = 110$ ps, far below 410 ps, so it does not limit the clock.
>
> Route P was already safe for hold: its shortest route is one full adder, and $20 + 40 = 60 \ge 30$.
>
> **c)** $T_{min} = 50 + 200 + 40 = 290$ ps, so $f_{max} \approx 3.44$ GHz. A shorter critical path raises the limit. Hold is unaffected because the shortest delays did not change.

---

### Retention Anchors

**Core primitives**

- $t_{cq}$: clock edge to new output.
- $t_{su}$: input steady **before** the edge.
- $t_h$: input steady **after** the edge.
- $T_{min} = t_{cq} + t_{\text{logic, longest}} + t_{su}$

**Causal edges**

- Longer critical path → larger $T_{min}$ → lower $f_{max}$.
- Data ready too late for the next edge → setup violation.
- New data arriving too soon after the same edge → hold violation.

**Boundary conditions**

- A slower clock cures setup violations, **never** hold violations.
- Check setup with the **slowest** delays and hold with the **fastest**.
- These rules as written assume no clock skew.

## Finite State Machines: Specifying Behavior

## Finite State Machines: Specifying Behavior

### Advance Organizer

You have built two kinds of hardware:

- **Combinational circuits** (gates, multiplexers, adders), whose outputs depend only on the inputs present now.
- **Storage** (latches, flip-flops, registers), which keeps bits from earlier.

This unit combines them as an idea: a system whose response depends on **what happened before**. The tool for describing it is the **finite state machine (FSM)**. "Finite" means it has a fixed, limited number of situations it can remember, and "machine" means it follows rules step by step.

You will write the behavior down completely, on paper. The next unit turns that description into a circuit.

**Two refreshers:**

- A **D flip-flop** stores one bit. It takes in a new value at the rising clock edge and holds it until the next one.
- A **trace table** records, one step at a time, the values before and after each step.

In this unit, **one step means one clock tick**, and each step delivers exactly one input.

> [!question] Entry Prediction  
> A subway turnstile starts locked. A coin unlocks it, and pushing through locks it again.
>
> 1. Two identical turnstiles are each pushed right now. One lets the person through and the other does not. How is that possible?
> 2. Starting locked, the events are: coin, coin, push, push. After each event, is the turnstile open?

> [!check]- Answer & Why
>
> 1. They have different **histories**. One was paid and the other was not. The push is the same, so each turnstile must be remembering something.
> 2. Open, open, locked, locked. The second coin changes nothing, because the turnstile only remembers *whether* it is paid, not *how many* coins it received. So the second push is refused.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete machine

The turnstile needs to remember only one of two situations: **Locked** or **Unlocked**. Each remembered situation is a **state**.

An event that arrives is an **input**: here, `coin` or `push`. A move from one state to another (or back to the same one) in response to an input is a **transition**. What the machine shows to the outside is its **output**: here, `OPEN` is 0 or 1.

#### Step 2: The picture

A **state diagram** draws each state as a node and each transition as an arrow labeled with its input. The arrow from the black dot marks the **start state**, where the story begins.

```mermaid
stateDiagram-v2
    direction LR
    state "Locked (OPEN=0)" as L
    state "Unlocked (OPEN=1)" as U
    [*] --> L
    L --> U : coin
    L --> L : push
    U --> U : coin
    U --> L : push
```

An arrow that returns to its own state is a **self-loop**. It means "this input arrived, and the remembered situation stays the same."

#### Step 3: The table

A **state table** holds the same information as a grid: one row per state, one column per input value.

| Current state | Next state on `coin` | Next state on `push` | `OPEN` |
| --- | --- | --- | --- |
| **Locked** (start) | Unlocked | Locked | 0 |
| **Unlocked** | Unlocked | Locked | 1 |

#### Step 4: Predicting behavior with a trace

To predict outputs, start in the start state. For each input, find the row for the current state and the column for the input. The cell gives the next state, which becomes the current state for the following step.

| Step | State before | Input | State after | `OPEN` after |
| --- | --- | --- | --- | --- |
| 1 | Locked | push | Locked | 0 |
| 2 | Locked | coin | Unlocked | 1 |
| 3 | Unlocked | coin | Unlocked | 1 |
| 4 | Unlocked | push | Locked | 0 |
| 5 | Locked | push | Locked | 0 |

Steps 1 and 4 have the **same input** (push) but start in **different states**. In step 4 the person gets through; in step 1 they do not.

#### Step 5: The general rule

An FSM is fully specified when you have listed all of these:

1. A finite set of **states**.
2. The possible **input values**.
3. One **start state**.
4. For **every** pair of (state, input value), **exactly one** next state.
5. The **outputs**, and what they depend on.

---

### Worked Example: Detecting the Pattern 101

**Behavior in plain language:** one bit $x$ arrives per step. Output $z = 1$ whenever the three most recent bits are `101`. Matches may **overlap**, so `10101` contains two matches that share the middle `1`.

#### Decide what to remember

Storing the whole input history is impossible, since it grows forever. Ask instead: **how far along toward `101` am I?**

A **tail** of the input means its last few bits. The state records the longest tail that is also a beginning of `101`.

| State | Meaning |
| --- | --- |
| S0 | No useful progress |
| S1 | The tail is `1` |
| S2 | The tail is `10` |
| S3 | The tail is `101` (match) |

#### Fill in every arrow, with a reason

For each state, append a 0, then a 1, and ask which row of the table above now applies.

| From | Input | Tail becomes | Go to | Why |
| --- | --- | --- | --- | --- |
| S0 | 0 | `0` | S0 | `101` cannot begin with 0 |
| S0 | 1 | `1` | S1 | First bit matched |
| S1 | 0 | `10` | S2 | Second bit matched |
| S1 | 1 | `11` | S1 | The newest `1` can still start a match |
| S2 | 0 | `100` | S0 | No tail of `100` begins `101` |
| S2 | 1 | `101` | S3 | Match |
| S3 | 0 | `1010` | S2 | The tail `10` is still useful |
| S3 | 1 | `1011` | S1 | The tail `1` is still useful |

```mermaid
stateDiagram-v2
    direction LR
    state "S0 (z=0)" as S0
    state "S1 (z=0)" as S1
    state "S2 (z=0)" as S2
    state "S3 (z=1)" as S3
    [*] --> S0
    S0 --> S0 : 0
    S0 --> S1 : 1
    S1 --> S2 : 0
    S1 --> S1 : 1
    S2 --> S0 : 0
    S2 --> S3 : 1
    S3 --> S2 : 0
    S3 --> S1 : 1
```

#### Trace the input `1 1 0 1 0 1 0 0`

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Input $x$ | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| State before | S0 | S1 | S1 | S2 | S3 | S2 | S3 | S2 |
| State after | S1 | S1 | S2 | S3 | S2 | S3 | S2 | S0 |
| $z$ after | 0 | 0 | 0 | **1** | 0 | **1** | 0 | 0 |

Check against the raw bits: bits 2–4 are `101`, and bits 4–6 are `101`. Both overlapping matches were found.

---

### Moore versus Mealy Outputs

The detector above is a **Moore machine**: the output depends on the **state only**. That is why $z$ is written inside each node.

A **Mealy machine** lets the output depend on the **state and the current input**. The output is then written on the arrow, as `input / output`.

For `101`, a Mealy machine does not need S3. When it is in "seen `10`" and the input is 1, it can announce the match immediately.

```mermaid
stateDiagram-v2
    direction LR
    state "A: no progress" as A
    state "B: seen 1" as B
    state "C: seen 10" as C
    [*] --> A
    A --> A : 0 / 0
    A --> B : 1 / 0
    B --> C : 0 / 0
    B --> B : 1 / 0
    C --> A : 0 / 0
    C --> B : 1 / 1
```

| Current state | $x=0$: next / $z$ | $x=1$: next / $z$ |
| --- | --- | --- |
| **A** (start) | A / 0 | B / 0 |
| **B** | C / 0 | B / 0 |
| **C** | A / 0 | B / **1** |

#### The difference you can see: timing

Here is the same input, showing each output **during** the step, while that step's bit is present and before the clock edge moves the state.

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Input $x$ | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| Mealy $z$ | 0 | 0 | 0 | **1** | 0 | **1** | 0 | 0 |
| Moore $z$ | 0 | 0 | 0 | 0 | **1** | 0 | **1** | 0 |

The Mealy output reports the match while the last `1` is arriving. The Moore machine must first move into S3, so its output appears one step later.

|  | Moore | Mealy |
| --- | --- | --- |
| Output depends on | State | State and current input |
| Written | In the node | On the arrow |
| Output can change | When the state changes | When the state **or input** changes |
| States for this detector | 4 | 3 |

The trade-off: Mealy responds earlier and can use fewer states, but a brief unwanted change on the input can show up directly at the output.

---

### First-Principles Mechanism & Misconceptions

#### Why states work

A circuit cannot look back in time. At any step it has only two sources of information: the input present **now**, and bits it **stored earlier**. The state is those stored bits, a summary of the past that keeps just enough to decide all future behavior.

Two histories may share a state only if no future input could ever require them to behave differently. For the `101` detector, the histories `1` and `0011` both belong in S1, because both have made the same progress.

#### Misconception 1: "The state is the same thing as the current input"

> [!question] Predict  
> The Mealy `101` detector receives $x = 1$. What is $z$?

> [!check]- Answer & Why  
> **It cannot be determined from the input alone.** In state A or B, $z = 0$. In state C, $z = 1$.
>
> **Refute:** if state and input were the same thing, equal inputs would always give equal results.
>
> **Repair:** the **input** is what arrives now. The **state** is what was remembered from before. Together they determine the next state.

#### Misconception 2: "Cases I did not draw can be ignored"

> [!question] Predict  
> Someone leaves out the S2 arrow for input 0 in the Moore detector, assuming "nothing happens, so stay in S2." What does the machine output for `1 0 0 1`?

> [!check]- Answer & Why  
> The states go S1, S2, **S2**, S3, so $z$ becomes 1. This is a **false alarm**, because `1001` does not contain `101`.
>
> **Refute:** "stay here" is not a neutral blank. It is a specific transition, and here it is the wrong one. Guessing "go back to S0" is not safe either: used for the missing S1 arrow on input 1, it makes the machine miss the match in `1101`.
>
> **Repair:** the input arrives whether or not you drew it, and the circuit will hold *some* state after the clock edge. You must choose that state. Every state needs exactly one outgoing transition for every input value.

A quick completeness check:

$$
\text{transitions} = \text{number of states} \times \text{number of input values}
$$

The Moore detector needs $4 \times 2 = 8$. A matching count is not enough by itself, so also confirm that no state has two arrows for the same input.

#### Boundary condition: finite memory

A register of $n$ bits has only $2^n$ patterns, so it can tell apart at most $2^n$ states.

Suppose a machine with 4 states must report the **exact** number of 1s seen so far, with no upper limit. The counts 0, 1, 2, 3, 4 are five different histories but there are only four states, so two counts must share one. From then on the machine cannot tell them apart. The same argument defeats **any** fixed number of states.

So an FSM **cannot count without bound**. It can count up to a chosen limit ("0, 1, 2, 3 or more"), or track a repeating property such as even or odd, for input of any length.

The other assumption to remember is **one input value per step**. If a coin and a push could arrive in the same step, "both" and "neither" would be input values too, and each state would need a transition for them.

---

### Contrasting Cases

| Behavior | What must be remembered | Verdict |
| --- | --- | --- |
| Turnstile | Paid or not | FSM, 2 states |
| Is the number of 1s so far odd? | Even or odd | FSM, 2 states, any input length |
| Last three bits equal `101`? | Progress toward the pattern | FSM, 4 states (Moore) or 3 (Mealy) |
| Full adder | Nothing, since all three input bits are present now | Combinational; no history needed |
| Exact total of 1s, no limit | A number that grows forever | **Not an FSM** |

Notice that "long input" is not the problem. The odd/even machine handles a billion bits with two states. The problem is when the **amount that must be remembered** keeps growing.

---

### Faded Example: Detect 110

Output $z = 1$ (Moore) when the three most recent bits are `110`.

> [!question] Complete the table, then trace  
> The states are T0 (no progress), T1 (tail `1`), T2 (tail `11`), T3 (tail `110`).
>
| State | $x=0$ | $x=1$ | $z$ |
| --- | --- | --- | --- |
| T0 (start) | T0 | T1 | 0 |
| T1 | ? | T2 | 0 |
| T2 | T3 | ? | 0 |
| T3 | T0 | ? | ? |
>
> Then give $z$ after each bit of `1 1 1 0 1 1 0`.

> [!check]- Answer & Why
>
| State | $x=0$ | $x=1$ | $z$ |
| --- | --- | --- | --- |
| T0 | T0 | T1 | 0 |
| T1 | **T0** | T2 | 0 |
| T2 | T3 | **T2** | 0 |
| T3 | T0 | **T1** | **1** |
>
> - T1 on 0: the tail `10` does not begin `110`, so all progress is lost.
> - T2 on 1: the tail `111` still ends in `11`, so two bits remain matched.
> - T3 on 1: the tail `1101` ends in `1`, one bit of progress.
>
> States visited: T1, T2, T2, T3, T1, T2, T3. Outputs: **0 0 0 1 0 0 1**.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: what is a state, why must every state have a transition for every input value, and what separates Moore from Mealy?

> [!check]- Answer & Why
>
> - A state is the stored summary of past inputs that is needed to decide future behavior.
> - Every input value can arrive in any state, and the machine will be in some state after the step. An unlisted case leaves that choice undecided.
> - Moore output depends on the state only. Mealy output depends on the state and the current input.

> [!question] 2. Discrimination  
> Which of these can be an FSM? For each that can, give the number of states.
>
> - (a) Output 1 when the count of 1s so far is a multiple of 3.
> - (b) Output 1 when the count of 0s so far equals the count of 1s.

> [!check]- Answer & Why
>
> - **(a) Yes, 3 states.** Only the remainder after dividing the count by 3 matters (0, 1, or 2). A 1 advances the remainder and wraps from 2 to 0; a 0 leaves it alone. Zero counts as a multiple of 3, so the start state outputs 1.
> - **(b) No.** You must remember the difference between the two counts, which can grow without limit. Any fixed number of states will eventually merge two different differences.

> [!question] 3. Predict outputs  
> The start state is Q.
>
| State | $x=0$: next / $z$ | $x=1$: next / $z$ |
| --- | --- | --- |
| Q | Q / 0 | R / 1 |
| R | Q / 1 | R / 0 |
>
> Give the outputs for `0 1 1 0 1`. Is this Moore or Mealy, and what does it detect?

> [!check]- Answer & Why  
> Outputs: **0 1 0 1 1**, with states after each step Q, R, R, Q, R.
>
> It is **Mealy**, because within one state the output differs depending on $x$. It detects a **change**: $z = 1$ when the current bit differs from the previous one. Q means "previous bit was 0" and R means "previous bit was 1". The start state treats the missing earlier bit as 0.

> [!question] 4. Novel transfer  
> A vending machine takes 5-unit and 10-unit coins, one per step. An item costs 15. Output `RELEASE` = 1 (Moore) once at least 15 has been paid. No change is given and extra money is not carried over. The next coin after a release starts a new purchase.
>
> Write the full state table. Then give `RELEASE` after each of: 10, 10, 5, 10.

> [!check]- Answer & Why  
> Remember only the amount paid toward the current item.
>
| State | on 5 | on 10 | `RELEASE` |
| --- | --- | --- | --- |
| Paid0 (start) | Paid5 | Paid10 | 0 |
| Paid5 | Paid10 | Done | 0 |
| Paid10 | Done | Done | 0 |
| Done | Paid5 | Paid10 | 1 |
>
> Outputs: **0, 1, 0, 1**, with states Paid10, Done, Paid5, Done.
>
> All $4 \times 2 = 8$ transitions are filled. Done cannot be merged with Paid0: both treat the next coin the same way, but their outputs differ, and in a Moore machine the output belongs to the state.

> [!question] 5. Spiral link: state and trace tables  
> Read this loop, with `bits = [1, 1, 0, 1]`:
>
> 
>
```python
odd = 0
for x in bits:
    odd = odd ^ x    # ^ means XOR
```
>
> Which variable is the state and which is the input? Make a before-and-after trace, then say what the loop computes.

> [!check]- Answer & Why  
> `odd` is the **state**, because it is carried from one step to the next. `x` is the **input**, a new value each step.
>
| Step | `odd` before | `x` | `odd` after |
| --- | --- | --- | --- |
| 1 | 0 | 1 | 1 |
| 2 | 1 | 1 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 0 | 1 | 1 |
>
> The loop tracks whether the number of 1s so far is odd. It is the 2-state FSM from the contrasting cases, written as code. Your trace table was already an FSM trace.

---

### Retention Anchors

**Primitives**

- **State:** what is remembered from the past.
- **Input:** what arrives now.
- **Transition:** (state, input) → next state.
- **State table:** every state against every input value.
- **Moore:** output from state. **Mealy:** output from state and input.

**Causal edges**

- The future depends on history → the history must be summarized in stored bits.
- Finite bits → finite states → no unbounded counting.
- Mealy reads the current input → it can respond one step earlier than the matching Moore machine, and input changes can reach its output directly.
- A missing transition → undecided behavior → possible false alarms or missed detections.

**Refuted**

- ✗ "State and input are the same." The same input can give different results in different states.
- ✗ "Undrawn cases can be ignored." Every state needs exactly one transition per input value.

## Synthesizing an FSM from Truth Tables

## Synthesizing an FSM from Truth Tables

### Advance Organizer

**Goal.** Turn a behavior such as "raise a flag when the input shows 1, 0, 1" into a working circuit of gates and flip-flops, then prove cycle by cycle that it works.

**Prerequisite refreshers**

- **Finite state machines (ch03.it05):** an FSM is described by a finite set of states, the transitions between them for each input, and outputs that depend on the state alone (Moore) or on the state and the current input (Mealy).
- **Karnaugh maps (ch01.it05):** a K-map places truth-table outputs in Gray-code order so you can circle power-of-two groups of 1s, using don't-cares (marked `d`) when they help.

**When this procedure applies**

- The output depends on **history**, not only on the present input.
- The history that matters fits into a **finite** number of states.
- The input is read **once per clock cycle** and holds steady around the moment it is read.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **State encoding** | Giving each state name its own bit pattern |
| **Next-state and output logic** | Gates that compute the next pattern to store, and the outputs |
| **Reset to a known state** | Forcing the stored pattern to a chosen value before trusting the machine |

> [!question] Entry Prediction
>
> 1. A D flip-flop's D input is driven by gates. Halfway through a clock cycle, those gates change D from 0 to 1. What does the output Q show just after that change?
> 2. A machine stores its state in two flip-flops and has no reset. Which state is it in when power first comes on?

> [!check]- Answer & Why
>
> 1. **Q keeps its old value.** An edge-triggered D flip-flop copies D into Q only at its clock edge (here, the rising edge). Before then, D is only a proposal for the next value.
> 2. **You cannot know.** Each flip-flop may come up as 0 or 1, so any of the four patterns is possible. The arrow marked "start" on a diagram does nothing unless hardware makes it happen.

### Conceptual Why + Worked Example: the 101 detector

#### The job

One input bit $x$ arrives each clock cycle. Output $z$ must be 1 after the machine has received **1, 0, 1** in three consecutive cycles. Matches may **overlap**: in `10101`, the middle 1 ends one match and starts the next.

We build a **Moore** machine, so $z$ depends only on the stored state. It therefore shows up in the cycle *after* the final 1 arrives.

#### Step 1: Write the states and transitions

Each state remembers how much of `101` the recent input has completed.

```mermaid
stateDiagram-v2
    direction LR
    state "S0 / z=0" as S0
    state "S1 / z=0" as S1
    state "S2 / z=0" as S2
    state "S3 / z=1" as S3
    [*] --> S0: reset
    S0 --> S0: x=0
    S0 --> S1: x=1
    S1 --> S1: x=1
    S1 --> S2: x=0
    S2 --> S0: x=0
    S2 --> S3: x=1
    S3 --> S2: x=0
    S3 --> S1: x=1
```

| State | What it remembers | Next if $x=0$ | Next if $x=1$ | $z$ |
| --- | --- | --- | --- | --- |
| S0 | no useful progress | S0 | S1 | 0 |
| S1 | input ends in `1` | S2 | S1 | 0 |
| S2 | input ends in `10` | S0 | S3 | 0 |
| S3 | input ends in `101` | S2 | S1 | 1 |

Look at S3 with $x=0$. The input now ends in `1010`, whose last two bits `10` are already progress, so we go to S2 and not back to S0.

#### Step 2: Encode the states

A circuit cannot store the name "S2". It stores bits. Since $n$ bits give $2^n$ patterns, four states need two bits, so we use two D flip-flops with outputs $Q_1$ and $Q_0$.

| State | S0 | S1 | S2 | S3 |
| --- | --- | --- | --- | --- |
| $Q_1Q_0$ | 00 | 01 | 10 | 11 |

This assignment is our choice. Another assignment would give the same behavior but possibly a different number of gates.

#### Step 3: Turn the state table into a truth table

A D flip-flop's next Q is whatever sits on D at the rising edge. So to move to a state, the gates only need to **put that state's code on D**. The inputs of the truth table are the present code and $x$. The outputs are $D_1D_0$ (the next code) and $z$.

| Row | $Q_1$ | $Q_0$ | $x$ | Move | $D_1$ | $D_0$ | $z$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | S0→S0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | S0→S1 | 0 | 1 | 0 |
| 2 | 0 | 1 | 0 | S1→S2 | 1 | 0 | 0 |
| 3 | 0 | 1 | 1 | S1→S1 | 0 | 1 | 0 |
| 4 | 1 | 0 | 0 | S2→S0 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | S2→S3 | 1 | 1 | 0 |
| 6 | 1 | 1 | 0 | S3→S2 | 1 | 0 | 1 |
| 7 | 1 | 1 | 1 | S3→S1 | 0 | 1 | 1 |

This is why the method works: "what happens next" is now an ordinary Boolean function, and any truth table can be built from gates (ch01.it03).

#### Step 4: Minimize each output column

K-map for $D_1$, with columns in Gray-code order:

| $x$ \ $Q_1Q_0$ | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **0** | 0 | **1** | **1** | 0 |
| **1** | 0 | 0 | 0 | **1** |

- The pair in the top row has $Q_0=1$ and $x=0$, while $Q_1$ varies. It gives $Q_0\overline{x}$.
- The lone 1 has no neighboring 1, so it stays as $Q_1\overline{Q_0}x$.

For $D_0$, the column is 1 in exactly the rows where $x=1$. For $z$, it is 1 exactly in state 11.

$$
D_1 = Q_0\overline{x} + Q_1\overline{Q_0}x \qquad D_0 = x \qquad z = Q_1Q_0
$$

#### Step 5: Add reset and wire it

All four codes are used, yet reset is still needed. If power-up happens to give `11`, the machine announces a `101` that never arrived.

Add an input $r$. While $r=1$, force both D inputs to 0, so the next rising edge loads S0:

$$
D_1 = \overline{r}\,(Q_0\overline{x} + Q_1\overline{Q_0}x) \qquad D_0 = \overline{r}\,x
$$

Why this works: $\overline{r}=0$ makes each AND produce 0, and $\overline{r}=1$ leaves the logic unchanged. This reset acts **at the clock edge**. Many real flip-flops also offer a dedicated reset pin, which we do not need here.

```mermaid
flowchart LR
    x["input x"] --> NS["next-state logic (gates)"]
    r["reset r"] --> NS
    NS -->|"D1, D0"| FF["two D flip-flops"]
    clk["clock"] --> FF
    FF -->|"Q1, Q0 fed back"| NS
    FF -->|"Q1, Q0"| OL["output logic (gates)"]
    OL --> z["output z"]
```

The clock goes **only** to the flip-flops. The feedback loop passes through them, so a new state cannot race around the loop within one cycle.

#### Step 6: Verify cycle by cycle

First apply $r=1$ for one edge. Then set $r=0$ and feed `1 1 0 1 0 1 0 0`. Each row shows the values during one cycle. The "next" column is loaded at the edge that ends it.

| Cycle | $Q_1Q_0$ now | $x$ | $z$ | $D_1D_0$ (next) |
| --- | --- | --- | --- | --- |
| 1 | 00 | 1 | 0 | 01 |
| 2 | 01 | 1 | 0 | 01 |
| 3 | 01 | 0 | 0 | 10 |
| 4 | 10 | 1 | 0 | 11 |
| 5 | 11 | 0 | **1** | 10 |
| 6 | 10 | 1 | 0 | 11 |
| 7 | 11 | 0 | **1** | 10 |
| 8 | 10 | 0 | 0 | 00 |

The pattern `101` ends in cycles 4 and 6, and $z=1$ in cycles 5 and 7. Overlap works.

This stream never exercised rows 0 and 7 of the truth table, so check them directly. Row 0 gives $D_1D_0=00$ and row 7 gives $01$, both as required.

#### Refuting "the state changes as soon as the logic settles"

**Timing diagram (svg_diagram):** follow $D_1$ and $Q_1$ between the clock edges.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 285" role="img" aria-label="D1 changes mid-cycle but Q1 waits for the rising edge (svg_diagram)" style="max-width:100%;height:auto">  
<title>D1 changes mid-cycle but Q1 waits for the rising edge (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5">  
<line x1="120" y1="28" x2="120" y2="250" />  
<line x1="360" y1="28" x2="360" y2="250" />  
<line x1="600" y1="28" x2="600" y2="250" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M80 70 H120 V40 H240 V70 H360 V40 H480 V70 H600 V40 H640" />  
<path d="M80 95 H210 V125 H640" />  
<path d="M80 180 H225 V150 H375 V180 H640" />  
<path d="M80 235 H365 V205 H605 V235 H640" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="25" y="60">clk</text>  
<text x="25" y="115">x</text>  
<text x="25" y="170">D1</text>  
<text x="25" y="225">Q1</text>  
<text x="120" y="20" text-anchor="middle">edge A</text>  
<text x="360" y="20" text-anchor="middle">edge B</text>  
<text x="600" y="20" text-anchor="middle">edge C</text>  
<text x="292" y="143" text-anchor="middle" font-size="12">D1 is already 1</text>  
<text x="292" y="227" text-anchor="middle" font-size="12">Q1 is still 0</text>  
<text x="240" y="270" text-anchor="middle" font-size="12">state S1 (01)</text>  
<text x="480" y="270" text-anchor="middle" font-size="12">state S2 (10)</text>  
<text x="630" y="270" text-anchor="middle" font-size="12">S0</text>  
</g>  
</svg>

When $x$ falls, $D_1$ rises a gate delay later, but $Q_1$ does not move until edge B. After edge B the new state feeds back and changes $D_1$ again, and that change waits for edge C.

#### Timing check (revisits ch03.it02)

Assume these delays: clock-to-output 40 ps, NOT 10 ps, each AND or OR 20 ps, setup 30 ps. Assume also that $x$ and $r$ arrive early enough.

The longest path from a flip-flop back to a D input is NOT → AND → OR → reset AND, which takes $10+20+20+20=70$ ps.

$$
T_{\min} = 40 + 70 + 30 = 140 \text{ ps}
$$

A shorter clock period would let edge B arrive before D is safely ready.

### Faded Example: a Mealy 101 detector

A Mealy version needs only three states, because $z$ can react to the final 1 while it is still on the input.

| State | Meaning | $x=0$: next, $z$ | $x=1$: next, $z$ |
| --- | --- | --- | --- |
| A = `00` | nothing useful | A, 0 | B, 0 |
| B = `01` | ends in `1` | C, 0 | B, 0 |
| C = `10` | ends in `10` | A, 0 | B, **1** |

Code `11` belongs to no state.

> [!question] Faded Step: finish the synthesis
>
| $Q_1Q_0x$ | $D_1D_0$ | $z$ |
| --- | --- | --- |
| 000 | 00 | 0 |
| 001 | 01 | 0 |
| 010 | **(1)** | **(1)** |
| 011 | 01 | 0 |
| 100 | 00 | 0 |
| 101 | **(2)** | **(2)** |
| 110 | **(3)** | **(3)** |
| 111 | **(3)** | **(3)** |
>
> 4. Use K-maps to find $D_1$, $D_0$ and $z$.
> 5. Add reset.
> 6. Suppose your circuit powers up in `11` with no reset, and then receives $x=0$ followed by $x=1$. What does it do?

> [!check]- Answer & Why  
> **(1)** $D_1D_0=10$, $z=0$. State B with a 0 moves to C.
>
> **(2)** $D_1D_0=01$, $z=1$. State C with a 1 completes the match, and that 1 starts the next one.
>
> **(3)** All don't-cares (`dd`, `d`). We are *assuming* normal operation never reaches `11`.
>
> **4.**
>
> - $D_1 = Q_0\overline{x}$, by pairing the 1 at `010` with the don't-care at `110`.
> - $D_0 = x$, because every $x=1$ cell is 1 or `d`.
> - $z = Q_1x$, by pairing the 1 at `101` with the don't-care at `111`.
>
> **5.** $D_1 = \overline{r}\,Q_0\overline{x}$ and $D_0 = \overline{r}\,x$.
>
> **6.** From `11` with $x=0$: $D_1D_0=10$ and $z=0$, so it moves to C as if it had just seen `10`. Then $x=1$ gives $z=1$. It reports `101` after receiving only `01`. The don't-cares did not remove behavior for `11`. They let the minimization **choose it for you**.

### Boundary Conditions & Failure Modes

#### Unused codes can occur

**Misconception:** "No arrow leads to `11`, so the machine can never be there."

Arrows describe moves made by correctly operating logic. Power-up, or an electrical disturbance, can leave any bit pattern in the flip-flops. You have two defenses:

| Defense | How | Trade-off |
| --- | --- | --- |
| Reset | Load a legal state before use | Does not help if the state is disturbed later |
| Define unused codes | Replace `d` with a move to a safe state | Usually costs more gates |

For the Mealy detector, sending `11` to A with $z=0$ gives $D_1=\overline{Q_1}Q_0\overline{x}$, $D_0=x(\overline{Q_1}+\overline{Q_0})$ and $z=Q_1\overline{Q_0}x$.

Reset takes effect only at an edge. Before that first edge, ignore the outputs.

#### Inputs that change at arbitrary times

A button press does not wait for your clock. If $x$ changes inside the setup and hold window, a flip-flop may hover between 0 and 1 for a while before settling. Different parts of the logic may also disagree about what $x$ was.

In the Moore detector at S1 (`01`), the old $x=1$ calls for `01` and the new $x=0$ calls for `10`. If $D_1$ reflects the new value while $D_0$ still reflects the old one, the machine loads `11` and falsely reports a match.

**Fix:** pass $x$ through two D flip-flops in a chain, on the same clock, and let the logic read only the second one. These are **synchronizing flip-flops**. The first has a full cycle to settle before the second samples it.

This adds a delay of roughly one to two cycles and makes failure very unlikely, though not impossible. It also cannot catch a pulse that begins and ends between two edges.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: count 1s in groups of three  
> Design a Moore machine with input $x$ and reset $r$. It tracks the number of 1s received since reset, divided by 3. Output $z=1$ exactly when the remainder is 2.
>
> Use states T0, T1, T2 (the remainder), encoded `00`, `01`, `10`.
>
> 1. Write the next-state and output truth table.
> 2. Minimize, using don't-cares for `11`, then add reset.
> 3. Starting in T0, trace $x$ = `1 0 1 1 1`.
> 4. Without a reset, what happens if it powers up in `11` and $x$ stays 0?

> [!check]- Answer & Why  
> **1.** A 1 advances the remainder and a 0 holds it.
>
| $Q_1Q_0x$ | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_1D_0$ | 00 | 01 | 01 | 10 | 10 | 00 | dd | dd |
| $z$ | 0 | 0 | 0 | 0 | 1 | 1 | d | d |
>
> **2.** $D_1=\overline{r}\,(Q_1\overline{x}+Q_0x)$, $D_0=\overline{r}\,(Q_0\overline{x}+\overline{Q_1}\,\overline{Q_0}x)$, $z=Q_1$.
>
> **3.**
>
| Cycle | State | $x$ | $z$ | Next |
| --- | --- | --- | --- | --- |
| 1 | T0 | 1 | 0 | T1 |
| 2 | T1 | 0 | 0 | T1 |
| 3 | T1 | 1 | 0 | T2 |
| 4 | T2 | 1 | 1 | T0 |
| 5 | T0 | 1 | 0 | T1 |
>
> The final state is T1. Four 1s arrived, and 4 divided by 3 leaves remainder 1, which agrees.
>
> **4.** With $r=0$ and $x=0$: $D_1=1$ and $D_0=1$. It stays in `11` **forever**, with $z=1$. An unused code can be a trap, not merely a one-cycle glitch.

> [!question] Transfer: the flickering lamp  
> A colleague wants each button press to toggle a lamp. They use one flip-flop $L$ (the lamp) with $D_L = L \oplus b$, where $b$ is the button wired straight in. There is no reset. A press lasts many clock cycles.
>
> 1. Name three separate faults.
> 2. Redesign it. Write the state bits and next-state equations.

> [!check]- Answer & Why  
> **1. Faults**
>
> - The lamp toggles on **every cycle** while the button is held, because the circuit responds to the level of $b$ and not to the moment it changes from 0 to 1.
> - $b$ changes at arbitrary times and is not synchronized.
> - $L$ has no known starting value.
>
> **2. Redesign.** First pass $b$ through two synchronizing flip-flops, giving $s$. To recognize a new press, the machine must remember the previous value of $s$. Call that bit $P$. The state is $(L, P)$, and a new press means $s=1$ and $P=0$.
>
> $$
> D_L = \overline{r}\,\big(L \oplus (s\,\overline{P})\big) \qquad D_P = \overline{r}\,s
> $$
>
> The output is the lamp bit $L$ itself.
>
> **Check** with $s$ = `0 1 1 1 0`, starting from $L=0$, $P=0$: after each edge, $L$ = `0 1 1 1 1`. The press toggles the lamp exactly once.
>
> **One subtlety:** if the button is already held when reset is released, $P=0$ makes this look like a new press. Whether that is acceptable depends on what the lamp is for.

### Retention Anchors

**Decision triggers**

- "The answer depends on what came before" → you need state.
- "How many flip-flops?" → the smallest $n$ with $2^n \ge$ the number of states, for a binary-style encoding like the ones here.
- "Input comes from a person or another clock" → synchronize it first.

**The recipe:** states → codes → truth table → K-maps → flip-flops and reset → cycle trace.

**Invariants**

- $Q$ is the present state. $D$ is the proposed next state.
- State changes at the clock edge, not when the gates settle.
- Moore outputs read only $Q$. Mealy outputs read $Q$ and the input.

**Error traps**

| Trap | Check |
| --- | --- |
| Treating $D$ as already stored | Draw the edge between "now" and "next" |
| Skipping reset because every code is used | Power-up can still pick the wrong *legal* state |
| Forgetting what don't-cares did | Substitute each unused code into your final equations |
| Losing overlapping matches | Ask what useful suffix remains after a match |
| Testing only one friendly stream | Confirm every truth-table row |

## Design Challenge: Specification to Verified Circuit

## Design Challenge: Specification to Verified Circuit

### Advance Organizer

**Goal.** Start from a few plain sentences about a controller and finish, unaided, with a state table, minimized logic, a circuit, evidence that it behaves, and the fastest safe clock.

**Refreshers**

- **Synthesizing a finite state machine (FSM):** give each state a binary code, store it in D flip-flops, and build logic that computes the next code (the D inputs) and the outputs.
- **Fastest safe clock:** the minimum period is clock-to-output delay + longest logic delay + setup time.
- **Choosing with bits:** a multiplexer picks one of several inputs using select lines, and a decoder turns a binary code into one active line per code.

**Notation.** $Q'$ means NOT $Q$, $\cdot$ means AND, and $+$ means OR.

**When to use this procedure.** Use it when the right output depends on what happened earlier, so the circuit needs memory. If the output depends only on the present inputs, a truth table is enough.

**Two new ideas**

1. **Closing specification gaps.** A *specification* is the statement of what a circuit must do. It has a *gap* when some situation has no stated behavior.
2. **Adversarial testing.** You choose input sequences with the aim of breaking your own design.

```mermaid
flowchart LR
    A["Plain description"] --> B["Close every gap"]
    B --> C["State table"]
    C --> D["Encode and minimize"]
    D --> E["Circuit"]
    E --> F["Attack with traces"]
    F --> G["Check the clock"]
    F -- "bug found" --> B
```

> [!question] Entry Prediction  
> A description says: *"The main road stays green until a car waits on the side road. Then the main road turns yellow and the side road gets green. When the car has gone, the side road turns yellow and the main road gets green again."*
>
> Input $C = 1$ means the sensor sees a car on the side road. A builder writes this table (MG = main green, MY = main yellow, SG = side green, SY = side yellow):
>
| State | Next if C = 0 | Next if C = 1 |
| --- | --- | --- |
| MG | MG | MY |
| MY | (not written) | SG |
| SG | SY | SG |
| SY | MG | (not written) |
>
> The builder tests one car that arrives, waits, and drives through. Everything works. Is the design correct? Give one input sequence that breaks it.

> [!check]- Answer & Why  
> It is not correct. Hold $C = 1$ forever (a parked car or a stuck sensor). The machine goes MG, MY, SG, SG, SG, and so on. The main road stays red forever.
>
> There are also two blank cells. A real circuit has no "blank": its gates output 0 or 1 for every input. Whatever you leave unsaid still gets decided, by accident.
>
> The one-car test passed because it only asked the question the builder already had in mind.

---

### Conceptual Why + Worked Example

#### Why the steps come in this order

A sentence describes a *story*. A circuit needs a *complete rule*: for every state and every input combination, what comes next and what is output.

So you write a **gap grid** (states down the side, input combinations across the top) and fill every cell. Then you ask four questions the grid does not raise by itself:

- What state does the machine start in?
- How long does each state last?
- What if an input does something "impossible", or never changes?
- What must **never** happen, and what must **eventually** happen?

The last answers are your **promises**: statements you can test the design against. Without them, a trace shows what the circuit does but cannot say whether that is wrong.

#### Worked example, step 1: inputs, outputs, and gaps

Inputs are $C$ (car on side road) and $R$ (reset). Outputs are green, yellow, and red lamps for each road.

| Gap | Decision | Reason |
| --- | --- | --- |
| Starting state? | $R = 1$ leads to MG | The main road is the usual case |
| How long is each state? | One clock tick = 10 s | Gives yellow a fixed length |
| Car leaves during MY? | Go to SG anyway | A started change finishes predictably |
| Sensor stuck at 1? | SG lasts exactly one tick | A side car cannot hold the light |
| Car arrives during SY? | Ignore until back in MG | Main gets at least one green tick |

**Promises**

- P1: at least one road is red in every tick.
- P2: without reset, the main road is green again at most 3 ticks after it leaves green.

#### Step 2: the complete state table

| State | Next if C = 0 | Next if C = 1 | Main | Side |
| --- | --- | --- | --- | --- |
| MG | MG | MY | green | red |
| MY | SG | SG | yellow | red |
| SG | SY | SY | red | green |
| SY | MG | MG | red | yellow |

Reset overrides every row and leads to MG. Outputs depend only on the state, so this is a **Moore** machine.

```mermaid
stateDiagram-v2
    [*] --> MG : reset
    MG --> MG : C = 0
    MG --> MY : C = 1
    MY --> SG : any C
    SG --> SY : any C
    SY --> MG : any C
```

#### Step 3: encode and minimize

Four states need 2 bits. Use Gray order, so each step around the loop changes one bit: MG = 00, MY = 01, SG = 11, SY = 10.

Each next-state bit gets its own Karnaugh map (K-map). Reset is left out for now.

| $Q_1Q_0$ | $D_1$ (C=0) | $D_1$ (C=1) | $D_0$ (C=0) | $D_0$ (C=1) |
| --- | --- | --- | --- | --- |
| 00 | 0 | 0 | 0 | 1 |
| 01 | 1 | 1 | 1 | 1 |
| 11 | 1 | 1 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 |

- $D_1$: the four 1s in rows 01 and 11 form one group, so $D_1 = Q_0$.
- $D_0$: row 01 gives $Q_1'Q_0$. The C=1 cells of rows 00 and 01 give $Q_1'C$. Together, $D_0 = Q_1'(Q_0 + C)$.

Now add reset. Going to MG means loading 00, so force both D inputs to 0 when $R = 1$:

$$
D_1 = R' \cdot Q_0 \qquad D_0 = R' \cdot Q_1' \cdot (Q_0 + C)
$$

Outputs come straight from the state:

- Main: green $= Q_1'Q_0'$, yellow $= Q_1'Q_0$, red $= Q_1$.
- Side: green $= Q_1Q_0$, yellow $= Q_1Q_0'$, red $= Q_1'$.

#### Step 4: the circuit

```mermaid
flowchart LR
    C["C"] --> OR1["OR"]
    R["R"] --> NR["NOT"]
    OR1 --> A1["AND"]
    N1["NOT"] --> A1
    A1 --> A2["AND"]
    NR --> A2
    A2 -- "D0" --> F0["D flip-flop Q0"]
    NR --> A3["AND"]
    A3 -- "D1" --> F1["D flip-flop Q1"]
    F0 -- "Q0" --> OR1
    F0 -- "Q0" --> A3
    F1 -- "Q1" --> N1
    CLK["Clock"] --> F0
    CLK --> F1
    F0 --> OUT["Lamp logic"]
    F1 --> OUT
```

#### Step 5: attack it

There are two different checks, and you need both.

**Check A: does the circuit match the table?** Put all 8 cells through the equations (with $R = 0$).

| State | C | $D_1D_0$ | Table says |
| --- | --- | --- | --- |
| 00 | 0 / 1 | 00 / 01 | MG / MY ✓ |
| 01 | 0 / 1 | 11 / 11 | SG / SG ✓ |
| 11 | 0 / 1 | 10 / 10 | SY / SY ✓ |
| 10 | 0 / 1 | 00 / 00 | MG / MG ✓ |

**Check B: does the table do what we want?** Run hostile sequences and judge them against the promises. Each row below is one tick: the state during the tick, the inputs during it, and the state captured at the rising edge that ends it.

*Attack: sensor stuck at 1.*

| Tick | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| State | MG | MY | SG | SY | MG | MY |
| C | 1 | 1 | 1 | 1 | 1 | 1 |
| Next | MY | SG | SY | MG | MY | SG |

The main road returns to green at tick 4, three ticks after leaving. P2 holds.

*Attack: reset while the side road is green.*

| Tick | 0 | 1 |
| --- | --- | --- |
| State | SG | MG |
| R | 1 | 0 |
| Next | MG | depends on C |

The side road jumps from green to red with **no yellow**. P1 still holds, but drivers get no warning. We close this newly found gap with a written condition: *reset is used only at power-on or with the road closed*. If that were unacceptable, we would have to change the table.

**P1 for all four states:** main red is $Q_1$ and side red is $Q_1'$. One of them is always 1.

#### Step 6: check the clock

Assume NOT = 20 ps, AND = OR = 40 ps, clock-to-output = 80 ps, setup = 60 ps, hold = 30 ps. Assume $C$ and $R$ change no later than the flip-flop outputs do.

- Longest logic path: $Q_0$ → OR → AND → AND = $40 + 40 + 40 = 120$ ps.
- Minimum period: $80 + 120 + 60 = 260$ ps, about 3.85 GHz.
- Hold: the shortest path, $Q_0$ → AND → $D_1$, gives $80 + 40 = 120$ ps, which exceeds 30 ps. ✓

A 10 s tick is far slower than the limit, so timing is safe.

---

### Faded Example

**Description:** *"Pressing the button sends an unlock pulse to the door."* A **pulse** here means output $Z = 1$ for exactly one clock tick.

Gap decisions already made: one pulse per press, however long the button is held. The button must be released before another press counts. Reset leads to the idle state. Input $B = 1$ means pressed.

States: **I** (idle), **P** (pulsing), **W** (waiting for release).

> [!question] Faded Step 1: fill the four missing cells
>
| State | Next if B = 0 | Next if B = 1 | Z |
| --- | --- | --- | --- |
| I | I | P | 0 |
| P | ? | ? | 1 |
| W | ? | ? | 0 |

> [!check]- Answer & Why
>
| State | Next if B = 0 | Next if B = 1 | Z |
| --- | --- | --- | --- |
| I | I | P | 0 |
| P | I | W | 1 |
| W | I | W | 0 |
>
> P always leaves after one tick, so the pulse cannot stretch. A held button parks the machine in W, which outputs 0. Release from either P or W returns to I.

> [!question] Faded Step 2: minimize the rest  
> Codes: I = 00, P = 01, W = 10. Code 11 is unused, so mark it X (don't-care). With $R = 0$, one result is given: $D_0 = Q_1'Q_0'B$. Find $D_1$ and $Z$, then add reset to $D_1$.

> [!check]- Answer & Why  
> $D_1$ is 1 in cells (01, B=1) and (10, B=1). Each pairs with the neighboring X in row 11:
>
> $$
> D_1 = R' \cdot B \cdot (Q_1 + Q_0)
> $$
>
> $Z$ is 1 in state 01, and pairing it with the X in state 11 gives $Z = Q_0$.
>
> Using X cells makes the gates simpler. It also means those cells now have real values that you have not yet looked at.

> [!question] Faded Step 3: attack the unused code  
> Suppose the flip-flops power up holding 11, before any reset. With $R = 0$, what are the next state and $Z$? Is this acceptable for a door lock? Fix it if not.

> [!check]- Answer & Why  
> $D_1 = B$ and $D_0 = 0$, so the machine reaches W or I in one tick. It recovers. But $Z = Q_0 = 1$ during that tick, so **the door unlocks with no press**.
>
> Use $Z = Q_1'Q_0$, which treats the X as 0. It costs one extra gate input and removes the false pulse.
>
> One more attack: hold $B = 1$ through a reset. After reset the machine is in I, sees $B = 1$, and pulses again. If that is unacceptable, make reset lead to W, so a release is required first.

---

### Boundary Conditions & Failure Modes

**Hand checking works only for small machines.** With $n$ state bits and $m$ input bits, the grid has $2^{n+m}$ cells.

| Machine | State bits + input bits | Cells |
| --- | --- | --- |
| Traffic light with reset | 2 + 2 | 16 |
| Small controller | 4 + 4 | 256 |
| Larger controller | 10 + 8 | 262,144 |

Past a few hundred cells, hand checking stops being realistic. You then need automated checking, or a design split into smaller machines.

**Other limits**

- **Passing traces do not prove correctness.** They show only that the tried sequences met the stated promises. A missing promise hides a bug.
- **Real sensors ignore your clock.** An input that changes near a rising edge can violate setup or hold time. The timing check above assumes inputs are already lined up with the clock, and extra hardware is needed when they are not.
- **One physical event can last many ticks.** A held button or a passing coin looks like many events unless it is first turned into a one-tick pulse.
- **Mealy outputs react within the tick.** Their values depend on present inputs, so test input combinations during a tick as well as the next state.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper. Finish each part before opening its key.

> [!question] Part A: find the gaps  
> *"A machine sells one drink for ₱15. It takes ₱5 and ₱10 coins. When the customer has paid enough, it drops the drink."*
>
> List every gap you can find and write your decision for each. Then write at least one promise the machine must keep.

> [!check]- Answer & Why  
> Compare your list with this one. Use these decisions for Part B so that your answer can be checked.
>
| Gap | Decision for Part B |
| --- | --- |
| How long does a coin signal last? | $N$ (₱5) and $T$ (₱10) are one-tick pulses |
| Paying ₱20? | Drop the drink ($V = 1$) and return ₱5 ($G = 1$) |
| $N = T = 1$ together? | Fault: keep the current credit, no outputs |
| No coin? | Keep the credit indefinitely |
| Reset? | Credit becomes ₱0, $V = G = 0$, no refund (service use only) |
| Coin right after a sale? | Accepted as the start of a new sale |
| Unused state code? | Go to ₱0 with no outputs |
>
> **Promise:** without faults or resets, money inserted = 15 × drinks + 5 × change coins + credit held. This catches both lost money and free drinks.

> [!question] Part B: build the vending controller  
> Use a **Mealy** machine with states S0, S5, S10 (credit held), coded 00, 01, 10.
>
> 1. Write the state table, including $V$ and $G$.
> 2. Minimize $D_1$, $D_0$, $V$, $G$, then handle reset and code 11.
> 3. Sketch the circuit.
> 4. Write four attack sequences. Record the expected result **before** tracing each one.
> 5. Find the minimum clock period for your circuit using 2-input gates: NOT = 20 ps, AND = OR = 40 ps, XNOR = 60 ps, clock-to-output = 80 ps, setup = 60 ps. $N$, $T$, $R$ arrive no later than the flip-flop outputs.

> [!check]- Answer & Why  
> **State table.** Each entry is next state, then any output that is 1.
>
| State | NT=00 | NT=01 (₱10) | NT=11 | NT=10 (₱5) |
| --- | --- | --- | --- | --- |
| S0 | S0 | S10 | S0 | S5 |
| S5 | S5 | S0, V | S5 | S10 |
| S10 | S10 | S0, V, G | S10 | S0, V |
>
> **Minimized, with code 11 as don't-care.** Let $H$ = XNOR$(N, T)$, which is 1 when there is no single valid coin.
>
> - $D_1$ core: $Q_1H + Q_0NT' + Q_1'Q_0'N'T$
> - $D_0$ core: $Q_0H + Q_1'Q_0'NT'$
> - $V$ core: $N'T(Q_1 + Q_0) + Q_1NT'$
> - $G$ core: $Q_1N'T$
>
> **Attack code 11 before accepting this.** With no coin, $H = 1$ gives $D_1D_0 = 11$, so the machine is **stuck there**. One ₱5 coin then gives $V = 1$ and moves to S10: a free drink *and* ₱10 of credit.
>
> **Fix.** Define $K = R' \cdot (Q_1Q_0)'$ and AND it with all four cores. Now reset and code 11 both lead to 00 with no outputs. Filling row 11 with zeros in the K-maps is also correct, with larger expressions.
>
> 
>
```mermaid
flowchart LR
    IN["Inputs N, T"] --> NS["Next-state cores"]
    IN --> OC["Output cores"]
    NS --> GD["AND with K"]
    OC --> GV["AND with K"]
    R["Reset R"] --> K["K logic"]
    K --> GD
    K --> GV
    GD -- "D1, D0" --> FF["Two D flip-flops"]
    FF -- "Q1, Q0" --> NS
    FF -- "Q1, Q0" --> OC
    FF -- "Q1, Q0" --> K
    GV --> O["V, G"]
    CLK["Clock"] --> FF
```
>
> **Attack traces** (yours may differ; each should target a distinct risk):
>
| Inputs by tick | Expected | Risk targeted |
| --- | --- | --- |
| ₱10, ₱10 | Second tick: V and G | Overpayment |
| ₱5, both, ₱10 | One drink on tick 3, no change | Fault keeps credit |
| ₱5, ₱5, then R with ₱5 | No drink, back to S0 | Reset beats a coin |
| ₱10, ₱5, ₱10 | Drink on tick 2, then ₱10 credit | Back-to-back sales |
| $N = 1$ for 3 ticks | Circuit sells a drink | Breaks the pulse assumption |
>
> The last trace is not a logic error. It shows that a single ₱5 coin seen for three ticks buys a drink, so a one-pulse stage (like the Faded Example) must sit in front.
>
> **Clock.** The longest path ends at $D_1$. Each product term is ready by 100 ps. Two levels of OR bring the sum to 180 ps, and the final AND with $K$ brings it to 220 ps. ($K$ is ready at 100 ps, so it is not the limit.)
>
> $$
> T_{min} = 80 + 220 + 60 = 360 \text{ ps} \approx 2.78 \text{ GHz}
> $$
>
> A different gate arrangement can give a different, equally valid number. At this speed a real coin would last millions of ticks, which is another reason the pulse stage is required.

> [!question] Part C (transfer): the water tank  
> A pump fills a tank. Sensor $L = 1$ means water is at or above the low mark, and $H = 1$ means at or above the high mark. The description is: *"Start pumping when below low. Stop when at high."*
>
> A colleague uses one state bit $Q$ (1 = pumping) with $D = Q'L' + QH'$. Normal fill-and-drain tests pass. Find a constant input that makes the pump misbehave, state the missing decision, and give corrected logic.

> [!check]- Answer & Why  
> Hold $L = 0$, $H = 1$: "below low, yet at high". Water cannot do this, but a broken sensor can.
>
> From $Q = 0$, $D = 1$. From $Q = 1$, $D = 0$. The pump **switches on and off every tick**.
>
> The missing decision is what to do on contradictory sensors. To prevent overflow, choose pump off:
>
> $$
> D = H' \cdot (L' + Q)
> $$
>
> Check: $H = 1$ always stops the pump. With $H = 0$, low water starts it, and between the marks it keeps its previous state. The trade-off is that a faulty sensor can now let the tank run empty, so the decision belongs in the specification.
>
> The transferable move is to attack input combinations that the physical story says cannot happen.

---

### Retention Anchors

**Decision triggers**

- The description says "when X happens": ask what happens if X stays, vanishes early, or repeats.
- Some inputs "can't happen": decide their behavior anyway.
- You used don't-cares: trace what the finished circuit does in those cells.
- A code is unused: check that it recovers **and** produces no harmful output.

**Invariants**

- Every state and input combination has exactly one next state and defined outputs.
- Promises are written before traces are run.
- Check A asks whether circuit matches table. Check B asks whether table matches intent.
- Minimum period = clock-to-output + longest logic + setup. Check hold separately.

**Error traps**

- "My expected sequence works, so the design is correct." It tests only the path you designed for.
- "The description already covers everything." Fill the grid and count the blanks.
- "Don't-care means it doesn't matter." It means *you* are responsible for whatever the gates do there.

## Chapter 3 Synthesis: Sequential Logic: Memory, Clocks, and State Machines

This chapter answers one question in layers: **how can a circuit remember, and how do we control when its memory changes?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    FB["Feedback loop"] --> SR["SR latch: set, reset, hold"]
    SR -->|"add D and clock gating"| DL["D latch: open while CLK = 1"]
    DL -->|"two in series, opposite clocks"| FF["D flip-flop: samples at rising edge"]
    FF -->|"add mux for write enable"| REG["Register"]
    REG -->|"add decoder and read muxes"| RF["Register file"]
    FF -->|"D must be steady around the edge"| TIM["Setup and hold"]
    TIM --> TMIN["Minimum period, maximum frequency"]
    FF -->|"stores state bits"| FSM["Finite state machine"]
    SPEC["Behavior in words"] -->|"states and transitions"| FSM
    FF -->|"two in a row"| SYNC["Input synchronizer"]
    SYNC --> FSM
    FSM --> SYN["Truth tables, K-maps, D equations"]
    SYN --> VER["Verify circuit, intent, and timing"]
    TMIN -.->|"limits clock speed"| RF
    TMIN -.->|"checked in"| VER
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **D latch** vs **D flip-flop** | Latch: output may follow D for the whole time CLK = 1 | Flip-flop: capture once per rising edge | A latch in a feedback path can change many times in one clock pulse |
| **Hold** (S = R = 0) vs **forbidden** (S = R = 1) | Hold: keep the stored bit | Forbidden: both outputs are forced to 0 | Releasing S and R together starts a race |
| **Clock** vs **write enable** | Clock: says *when* storage may change | Write enable: says *whether* a new value is taken | Expecting WE = 1 alone to write without an edge |
| **Read port** vs **write port** | Read: the output follows the select after a delay | Write: the chosen register changes at the edge | Waiting for an edge to read, or expecting an instant write |
| **Setup** vs **hold** | Setup: data arrives early enough *before* the next edge | Hold: data stays long enough *after* the current edge | Slowing the clock to fix a hold violation, which does nothing |
| **Moore** vs **Mealy** | Moore: you want output that depends only on state | Mealy: you want to respond in the current cycle | Reading outputs in the wrong cycle, or passing input glitches to the output |
| **Present state Q** vs **next state D** | Q: what is stored now | D: what will be stored at the edge | Tracing a whole chain of changes within one cycle |
| **Check circuit against table** vs **check table against intent** | Circuit check: did you build what you wrote? | Intent check: did you write what was wanted? | A perfectly built circuit that does the wrong job |

### Interleaved Practice Set

Try each problem on paper before opening its answer.

> [!question] Problem 1: The toggle that would not sit still  
> A student wants one stored bit to flip once per clock cycle, so she connects $D = \overline{Q}$. She uses a **D latch** instead of a flip-flop.
>
> 1. What happens while CLK = 1?
> 2. What changes if she uses a rising-edge D flip-flop?
> 3. The D latch contains an SR latch. Why does its gating never ask for S = R = 1 in steady operation?

> [!check]- Answer & Why
>
> 1. The latch is open, so the new Q passes back through the inverter to D, which flips Q again. **Q keeps toggling** for as long as CLK stays high and the pulse is long compared with the loop delay. The value left when CLK falls depends on exact delays and pulse width, so you can't rely on it.
> 2. The flip-flop samples $\overline{Q}$ **once** at each rising edge. Q changes once per cycle, so Q has half the clock's frequency. Add a reset if the starting value matters.
> 3. $S = D \cdot CLK$ and $R = \overline{D} \cdot CLK$. D and $\overline{D}$ are not both 1 in steady operation, so S and R are not both 1.
>
> **Why it matters:** feedback gives memory, but feedback through an *open* path gives repeated change.

> [!question] Problem 2: Add and store  
> A register file has four 8-bit registers: R0 = 5, R1 = 9, R2 = 12, R3 = 7. It has two read ports and one write port. An adder takes both read outputs and drives WD.
>
> The controls are set well before the edge and held: read A = R1, read B = R2, WS = 1, WE = 1.
>
> Delays: $t_{cq}$ = 2 ns, read mux = 3 ns, adder = 6 ns, write-enable mux = 1 ns, $t_{su}$ = 1 ns.
>
> 1. What is R1 after one edge, and after two edges?
> 2. What does the adder show shortly after the first edge?
> 3. What is the maximum clock frequency set by this data path?

> [!check]- Answer & Why
>
> 1. After edge 1, R1 = 9 + 12 = **21**. After edge 2, R1 = 21 + 12 = **33**.
> 2. After the new R1 passes through the read mux and adder, it shows **33**. That value is *not stored* until the next edge.
> 3. The path runs from register output, through read mux, adder, and write mux, to D:
>
> $$
> T_{min} = 2 + 3 + 6 + 1 + 1 = 13 \text{ ns}
> $$
>
>
>
> $$
> f_{max} = \frac{1}{13 \text{ ns}} \approx 76.9 \text{ MHz}
> $$
>
> **Why it works:** before each edge the adder uses the old R1. The edge stores the result, and only then does the next calculation begin.

> [!question] Problem 3: Two detectors, one stream  
> You want Z = 1 when the last two sampled inputs were both 1, with overlaps allowed. Input X is already synchronized. The values of X in cycles 1 to 5 are **0, 1, 1, 1, 0**. Both machines start in reset.
>
> 1. A Mealy design uses one flip-flop with $D = X$ and $Z = Q \cdot X$. In which cycles is Z = 1?
> 2. A Moore design uses states "no 1s", "one 1", and "two or more 1s". In which cycles is Z = 1?
> 3. How many flip-flops does the Moore design need, using binary codes?
> 4. If X glitches between edges, which output can show it directly?

> [!check]- Answer & Why
>
| Cycle | X | Mealy Q | Mealy Z | Moore state | Moore Z |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | no 1s | 0 |
| 2 | 1 | 0 | 0 | no 1s | 0 |
| 3 | 1 | 1 | **1** | one 1 | 0 |
| 4 | 1 | 1 | **1** | two or more | **1** |
| 5 | 0 | 1 | 0 | two or more | **1** |
>
> 1. Cycles **3 and 4**.
> 2. Cycles **4 and 5**, one cycle later.
> 3. **Two**, because $2^2 = 4 \ge 3$. The unused fourth code still needs a safe recovery.
> 4. The **Mealy** output, when Q = 1, because X feeds Z through combinational logic.

> [!question] Problem 4: "Just slow it down"  
> A circuit has these timing values, with no clock skew:
>
> - $t_{cq}$: fastest 1 ns, slowest 3 ns
> - $t_{su}$ = 2 ns and $t_h$ = 2 ns
> - Longest logic path: slowest delay 10 ns
> - Shortest path: a direct wire from one flip-flop to the next (0 ns)
> - Clock period: 14 ns
>
> Find every violation. Your teammate says a 20 ns clock will fix everything. Is that right?

> [!check]- Answer & Why  
> **Setup:** $3 + 10 + 2 = 15$ ns, which is more than 14 ns. This is a **violation**.
>
> **Hold:** the new data can arrive after $1 + 0 = 1$ ns, but the old data must stay for 2 ns. This is also a **violation**.
>
> The teammate is **half right**. A 20 ns period fixes setup. It does not fix hold, because hold compares events following the *same* edge, and the period does not appear in that check.
>
> **Fix:** add at least 1 ns of *fastest-case* delay to the short path, such as with a buffer. Then recheck setup on that path.

### Novel Transfer Challenge

> [!question] The one-press temperature logger  
> A lab logger has a 4-bit temperature reading T and a push button B. **Each press must store exactly one reading**, even if the button is held for seconds. Readings go into R0, R1, R2, R3, then wrap back to R0.
>
> Assume that T comes from a circuit using the same clock, and that the button produces a clean signal with no mechanical bouncing.
>
> 1. What goes wrong if B is wired straight to WE?
> 2. Design the circuit: what do you store, and what drives WE and WS?
> 3. Show that a long press writes only once.
> 4. With $t_{cq}$ = 2 ns, press-detect logic = 2 ns, decoder plus AND = 3 ns, write-enable mux = 1 ns, and $t_{su}$ = 1 ns, what is the minimum period for the path that writes a reading?

> [!check]- Answer & Why  
> **1. Two problems.** A held button keeps WE = 1, so a new write happens at *every* edge. The button can also change too close to an edge, violating setup or hold.
>
> **2. The design has four parts.**
>
> - **Synchronizer:** B goes into flip-flop M, and M goes into flip-flop S.
> - **Memory of the previous value:** flip-flop P, with $D_P = S$.
> - **Press detector:** $pulse = S \cdot \overline{P}$, which means "1 now, but 0 last cycle."
> - **Slot pointer:** a 2-bit register $N_1N_0$ with write enable = pulse, $D_{N0} = \overline{N_0}$, and $D_{N1} = N_1 \oplus N_0$. The symbol $\oplus$ means XOR: the result is 1 when the two bits differ.
>
> Connect **WE = pulse**, **WS = $N_1N_0$**, and **WD = T**. Reset M, S, P, and the pointer to 0.
>
> **3. Trace a press.** B is sampled as 1 at edges 1 to 4, then as 0.
>
| After edge | M | S | P | pulse |
| --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | **1** |
| 3 | 1 | 1 | 1 | 0 |
| 4 | 1 | 1 | 1 | 0 |
| 5 | 0 | 1 | 1 | 0 |
| 6 | 0 | 0 | 1 | 0 |
| 7 | 0 | 0 | 0 | 0 |
>
> Only **edge 3** sees pulse = 1 just before it arrives. At that edge, the selected register takes T and the pointer advances. Both use the *old* pointer value, so the reading goes into the intended slot.
>
> **4. Minimum period:**
>
> $$
> T_{min} = 2 + 2 + 3 + 1 + 1 = 9 \text{ ns}
> $$
>
> **Boundaries to state in a real design:**
>
> - The stored reading is T just before edge 3, slightly after the finger pressed.
> - A press shorter than one clock period can be missed.
> - A button held while reset is released will cause one write.
> - A synchronizer lowers the risk from badly timed inputs but cannot remove it completely.
> - A real mechanical button usually bounces, so it needs debouncing, or one press may store several readings.


# The Single-Cycle Processor

## A Tiny Instruction Set as the Hardware Contract

## A Tiny Instruction Set as the Hardware Contract

### Advance Organizer

**Where this fits.** In Chapters 1 to 3 you built the parts of a computer: gates, an adder and ALU with an operation-select control, registers and a register file with read and write ports, and finite-state machines. Chapter 4 wires those parts into a working processor. Before any wiring, we need to say exactly what the finished machine must *do*, one step at a time.

**The problem this unit solves.** A processor is useful only if software and hardware agree on a small list of allowed steps. That list is the **instruction set**, and it acts as a contract. Software promises to use only those steps. Hardware promises to carry each one out exactly. Every circuit in the rest of the chapter exists to keep that promise.

**Two quick refreshers.**

- **Memory as numbered bytes (ch00.it04):** memory is a long row of bytes, each with its own address. A 4-byte word sits at an address divisible by 4, and element address = base + index × size.
- **State and trace tables (ch00.it05):** the *state* is everything that could change the future. A before-and-after table records it at each step.

**Three new ideas (and nothing else):**

1. An **instruction as a state change**.
2. A **load/store register machine**.
3. The **program counter (PC)**.

---

> [!question] Entry Prediction  
> Memory holds the number 7 at address 100 and the number 5 at address 104. You want their sum stored at address 108. Suppose the adder can only read its two inputs from a few small, fast registers, and cannot reach into the big memory directly. **Predict the smallest number of separate instructions you would need, and say what each one does.** Commit to a guess before reading on.

> [!check]- Answer & Why  
> **Four instructions:** (1) copy the word at 100 into a register, (2) copy the word at 104 into a second register, (3) add the two registers into a third register, (4) copy that third register out to address 108.  
> **Why:** the adder only sees registers, so each memory value must be *moved in* first, and the result must be *moved out* afterward. Three steps (two moves in, one add) would leave the sum stranded in a register, and the task asks for it in memory. The rest of the unit explains why hardware is built this way.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture a clerk at a small desk next to a huge filing cabinet.

- The **desk** has only a few slots (registers). The clerk can do arithmetic only on numbers lying on the desk.
- The **filing cabinet** is huge (memory). Every drawer has a number (an address).
- A **sticky note** says which line of the recipe to do next. That note is the PC.
- The **recipe** is the program, written as numbered lines.

To add two numbers from the cabinet, the clerk fetches each one to the desk, adds them on the desk, then files the answer back in a drawer.

> **Where the analogy breaks:** the sticky note holds a *line number*, not the text of the line. Keep that in mind, because it matters in the misconceptions section.

#### Stage 2: Representational (our six instructions)

The teaching set has six instructions. Registers are named `r0` to `r5`. All registers hold 32-bit values.

| Instruction | Plain meaning | Changes |
| --- | --- | --- |
| `add rd, rs, rt` | `rd` ← `rs` + `rt` | one register |
| `sub rd, rs, rt` | `rd` ← `rs` − `rt` | one register |
| `addi rd, rs, K` | `rd` ← `rs` + the constant `K` written in the instruction | one register |
| `lw rd, N(rs)` | **l**oad **w**ord: copy the memory word at address (`rs` + `N`) into `rd` | one register |
| `sw rt, N(rs)` | **s**tore **w**ord: copy `rt` into the memory word at address (`rs` + `N`) | one memory word |
| `bne rs, rt, L` | **b**ranch if **n**ot **e**qual: if `rs` ≠ `rt`, go to instruction slot `L`; otherwise go to the next slot | only the PC |

Here `N` is a number of bytes. If `r1` holds the base address of an array, `4(r1)` is element 1 of a 4-byte-word array. That is the base + index × size rule from ch00.it04, with the multiplication already done.

**Conventions for this unit** (defaults chosen to keep focus):

- Instructions sit in numbered **slots** 0, 1, 2, and so on. The PC holds a slot number. Real machines number instruction *bytes*, and the next unit shows how instructions are stored as bits.
- `r0` is an ordinary register that our programs never write, so it always holds 0.
- The program ends when the PC points at a slot with no instruction.

#### Stage 3: The structure

```mermaid
flowchart LR
  PC["PC: holds a slot NUMBER"] -->|"selects which instruction runs"| IM["Instruction slots 0, 1, 2, ..."]
  IM -->|"add, sub, addi: registers in, one register out"| R["Registers r0..r5 (small, fast)"]
  M["Data memory: numbered bytes (huge, slower)"] -->|"lw: copy a word in"| R
  R -->|"sw: copy a word out"| M
  R -->|"bne: compare two registers"| PC
```

*The diagram shows three places that hold information (PC, registers, memory). Only `lw` and `sw` cross between registers and memory.*

---

### First-Principles Mechanism & Misconceptions

#### An instruction as a state change

The **machine state** is the triple (PC, all registers, all memory words). An instruction is a rule that takes the state *before* and produces the state *after*:

$$
S_{\text{after}} = f_{\text{instruction}}(S_{\text{before}})
$$

This is the before-and-after trace table from ch00.it05, with a name attached. Each instruction changes at most one register or one memory word, plus the PC.

#### Worked Example A: add two memory values, store the sum

Starting state: PC = 0, `r1` = 100 (base address of the data), `r2` = `r3` = `r4` = 0. Memory: word at 100 = 7, word at 104 = 5, word at 108 = 0.

| Slot | Instruction |
| --- | --- |
| 0 | `lw r2, 0(r1)` |
| 1 | `lw r3, 4(r1)` |
| 2 | `add r4, r2, r3` |
| 3 | `sw r4, 8(r1)` |

| After executing | PC | r1 | r2 | r3 | r4 | mem[100] | mem[104] | mem[108] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| (start) | 0 | 100 | 0 | 0 | 0 | 7 | 5 | 0 |
| slot 0 | 1 | 100 | **7** | 0 | 0 | 7 | 5 | 0 |
| slot 1 | 2 | 100 | 7 | **5** | 0 | 7 | 5 | 0 |
| slot 2 | 3 | 100 | 7 | 5 | **12** | 7 | 5 | 0 |
| slot 3 | 4 | 100 | 7 | 5 | 12 | 7 | 5 | **12** |

**Causal rationale, step by step:**

- **Slot 0:** the PC says 0, so we run slot 0. The address is 100 + 0 = 100, and the word there is 7, so `r2` becomes 7. Only `r2` and the PC changed.
- **Slot 1:** the address is 100 + 4 = 104, so `r3` becomes 5. The PC says 1, not 0, because the previous step moved it to the next slot.
- **Slot 2:** `add` reads two registers and writes one: 7 + 5 = 12 into `r4`. No memory is touched.
- **Slot 3:** `sw` reads `r4` and writes memory address 100 + 8 = 108. This is the only step that changes memory. The PC becomes 4, which has no instruction, so the program ends.

#### Why hardware is built this way

[Inference, from the standard design rationale] Registers are few, so the machine can name each one in a short bit pattern and answer reads quickly. Memory is huge, so naming and reaching one word takes longer. Illustrative magnitudes: a small register file answers in a fraction of a nanosecond, while main memory takes tens of nanoseconds. Keeping arithmetic on registers and putting all memory traffic in two dedicated instructions keeps the common case fast and each instruction simple. That is why this style is called a **load/store register machine**: only loads and stores touch memory.

#### Worked Example B: `bne` and the PC in a loop

Starting state: PC = 0, `r0` = 0, `r1` = 3 (loop counter), `r2` = 0 (running sum), `r3` = 5.

| Slot | Instruction |
| --- | --- |
| 0 | `add r2, r2, r3` |
| 1 | `addi r1, r1, -1` |
| 2 | `bne r1, r0, 0` |

| Step | Slot run | r1 | r2 | `bne` test | PC after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 5 | n/a | 1 |
| 2 | 1 | 2 | 5 | n/a | 2 |
| 3 | 2 | 2 | 5 | 2 ≠ 0, so **taken** | **0** |
| 4 | 0 | 2 | 10 | n/a | 1 |
| 5 | 1 | 1 | 10 | n/a | 2 |
| 6 | 2 | 1 | 10 | 1 ≠ 0, **taken** | **0** |
| 7 | 0 | 1 | 15 | n/a | 1 |
| 8 | 1 | 0 | 15 | n/a | 2 |
| 9 | 2 | 0 | 15 | 0 = 0, **not taken** | **3** |

**Why:** a branch is the only way to *choose* the next slot. Every other instruction just moves the PC to the next slot. When `bne` finds the registers unequal it overwrites the PC with 0, which sends us back and makes a loop. When they are equal the PC moves on to slot 3, which is empty, so the program stops. Nine instructions ran, and `r2` = 15, which is 3 × 5.

#### Faded Example 1 (you finish the trace)

Starting state: PC = 0, `r1` = 200, `r2` = 0. Memory: word at 200 = 6, word at 204 = 0.

| Slot | Instruction |
| --- | --- |
| 0 | `lw r2, 0(r1)` |
| 1 | `addi r2, r2, 10` |
| 2 | `sw r2, 4(r1)` |

> [!question]  
> After the program ends, what are the PC, `r2`, and the word at address 204? Which instructions changed a register, and which changed memory?

> [!check]- Answer & Why  
> **PC = 3, `r2` = 16, mem[204] = 16.** Slot 0 loads 6 from address 200 + 0 into `r2`. Slot 1 adds the constant 10, giving 16. Slot 2 stores `r2` at address 200 + 4 = 204. Slots 0 and 1 changed a register, and slot 2 changed memory. The word at 200 is still 6, because a load only *copies* and never erases the source.

#### Faded Example 2 (you do more of it)

Starting state: PC = 0, `r0` = 0, `r1` = 3, `r5` = 1.

| Slot | Instruction |
| --- | --- |
| 0 | `sub r1, r1, r5` |
| 1 | `bne r1, r0, 0` |

> [!question]  
> What is the final PC and final `r1`? How many instructions are executed in total?

> [!check]- Answer & Why  
> **Final PC = 2, `r1` = 0, 6 instructions executed.** Each pass subtracts 1 and then tests. The values of `r1` after each `sub` are 2, 1, 0. The `bne` is taken twice (2 ≠ 0, 1 ≠ 0) and not taken on the third pass (0 = 0). The PC then moves from slot 1 to slot 2, which is empty. That is 3 passes × 2 instructions = 6.

---

#### Misconception 1: "The processor can add numbers straight from memory"

> [!question]  
> **Predict:** Is `add r4, mem[100], mem[104]` a legal instruction in our set? If not, what is the smallest correct replacement?

> [!check]- Answer & Why  
> **Refute:** it is not legal. `add` has three register slots and no way to name a memory address. Only `lw` and `sw` reach memory.  
> **Repair:** use `lw`, `lw`, `add`, `sw` as in Worked Example A. The hardware reason is that the adder is wired to registers and memory is a separate, slower, much larger structure.  
> **Boundary:** x86 is *not* a load/store machine. One x86 instruction can read memory, add, and write memory back. Modern x86 chips split such an instruction internally into simpler pieces much like our load, add, and store. So "arithmetic on memory" is a property of a particular instruction set, and it does not hold for every processor, including our teaching set.

#### Misconception 2: "The PC holds the instruction"

> [!question]  
> **Predict:** In Worked Example B after step 3, the PC is 0. Does that mean the machine is holding "add r2, r2, r3"?

> [!check]- Answer & Why  
> **Refute:** no. The PC holds the number 0, which is a *location* (slot 0). The instruction lives in the instruction slots, and the PC only says which one to run next.  
> **Repair:** read "PC = 0" as "the next instruction to run is in slot 0." That is why `bne` can create a loop: it only has to overwrite one number.  
> **Boundary:** the PC is a multi-bit register like the ones from Chapter 3. It holds an address-like number, not an instruction.

---

### Contrasting Cases

| Case | PC after | Register change | Memory change | Legal in our set? |
| --- | --- | --- | --- | --- |
| `lw r2, 0(r1)` | next slot | `r2` | none | yes |
| `sw r2, 0(r1)` | next slot | none | one word | yes |
| `add r4, r2, r3` | next slot | `r4` | none | yes |
| `bne r1, r0, 0` with `r1` ≠ 0 | slot 0 | none | none | yes |
| `bne r1, r0, 0` with `r1` = 0 | next slot | none | none | yes |
| `add r4, mem[100], r3` (**non-example**) | n/a | n/a | n/a | **no**: `add` cannot name memory |

**What varies and what stays the same:**

- `lw` and `sw` are mirror images. Data moves memory → register or register → memory, and they are the only two instructions that touch memory.
- `bne` is the only instruction that can make the PC do something other than "next slot," and it changes nothing else.
- The invariant across all legal rows is that each instruction changes at most one register or one memory word, plus the PC.
- The non-example looks like arithmetic, but it asks one instruction to do two jobs (reach memory and add). This contract separates those jobs.

---

### Exit Check (Unassisted Production)

> [!question]  
> **1. Mechanism recall.** Name the three parts of machine state in our set. For each of the six instructions, say which parts it can change.

> [!check]- Answer & Why  
> **Three parts:** the PC, the registers, and memory. `add`, `sub`, `addi`, and `lw` change one register and the PC. `sw` changes one memory word and the PC. `bne` changes only the PC. Every instruction changes the PC, because even "go to the next slot" is a PC change.

> [!question]  
> **2. Discrimination.** (a) `lw r2, 8(r1)`, (b) `add r2, 8(r1), r3`, (c) `sw r2, 0(r1)`, (d) `bne r1, r2, 0`. Which are legal in our set? And if the PC holds 3, what does that tell you?

> [!check]- Answer & Why  
> **(a), (c), and (d) are legal.** (b) is not legal, because `add` takes only registers and cannot name a memory location. PC = 3 means "the next instruction to run is the one in slot 3." It does not mean the machine holds the instruction or the number 3 as data.

> [!question]  
> **3. Novel transfer.** Starting state: PC = 0, `r0` = 0, `r1` = 300. Memory: mem[300] = 9, mem[304] = 9, mem[308] = 0, mem[312] = 0.
>
| Slot | Instruction |
| --- | --- |
| 0 | `lw r2, 0(r1)` |
| 1 | `lw r3, 4(r1)` |
| 2 | `sub r4, r2, r3` |
| 3 | `bne r4, r0, 5` |
| 4 | `sw r2, 8(r1)` |
| 5 | `sw r3, 12(r1)` |
>
> (a) What are mem[308], mem[312], and the final PC? (b) If instead mem[304] starts as 4, what changes?

> [!check]- Answer & Why  
> **(a)** `r2` = 9, `r3` = 9, `r4` = 0. The `bne` compares 0 with `r0` = 0, so they are equal and it is **not taken**, and the PC goes to slot 4. Slot 4 stores 9 into mem[308]. Slot 5 stores 9 into mem[312]. The final PC is 6. **(b)** Now `r3` = 4 and `r4` = 5, which differs from 0, so `bne` is **taken** and the PC jumps to slot 5, skipping slot 4. Then mem[308] stays 0 and mem[312] = 4. The final PC is still 6. The branch decided which instructions ran, and that is all it did.

> [!question]  
> **4. Spiral link (memory as bytes, trace tables).** (a) In Worked Example A, which byte addresses does the program touch? (b) Why would `lw r3, 2(r1)` with `r1` = 100 cause trouble? (c) Which earlier tool is the before-and-after table, and what does each row represent?

> [!check]- Answer & Why  
> **(a)** Words at 100, 104, and 108 are touched. Each is 4 bytes, so the bytes are 100 to 103, 104 to 107, and 108 to 111. **(b)** Address 102 is not divisible by 4, so the word would straddle two aligned words. Many simple machines reject or slow down misaligned access (from ch00.it04). **(c)** It is the state trace table from ch00.it05. Each row is the full machine state (PC, registers, memory) after one instruction, and the instruction is the rule that moves one row to the next.

---

### Retention Anchors

**Primitives**

- **State** = (PC, registers, memory).
- **Instruction** = a rule from state-before to state-after.
- **PC** = a *number* naming the slot of the next instruction. It never holds the instruction itself.
- **Load/store machine** = arithmetic touches only registers, and only `lw` and `sw` touch memory.

**Causal edges**

- The adder is wired to the small, fast registers, so memory values must be loaded first and results stored afterward.
- Every instruction moves the PC to the next slot, except a taken `bne`, which overwrites it. That one exception is what makes loops and choices possible.
- `bne` changes only the PC, so a branch decides *which* instructions run and nothing else.

**Refuted misconceptions**

- ✗ "Every processor can do arithmetic directly on memory operands." Our set cannot, and modern x86 splits such instructions into simpler pieces inside the chip.
- ✗ "The PC holds the instruction." It holds the location of the next instruction.

**Boundary:** this six-instruction set is a *teaching contract*, not x86. Next, in ch04.it02, we look at how each instruction is encoded as bits that the hardware can decode.

## Instructions Are Bits: Fields and Decoding

## Instructions Are Bits: Fields and Decoding

### Advance Organizer

**Goal.** Given a 32-bit instruction written in hexadecimal, work out which operation it asks for, which registers it names, and what constant it carries, including a negative one.

**Three refreshers**

- **ch04.it01:** An *instruction set architecture* (ISA) is the contract listing which instructions a processor understands and what state each one changes.
- **ch00.it03:** A *bit field* is a run of neighboring bits inside a larger pattern that is read as its own small value.
- **ch02.it04:** In *two's complement*, the top bit of a pattern has a negative weight, so a top bit of 1 means the number is negative.

**When this applies.** Use this procedure when an instruction has a fixed width and the ISA publishes where each field sits.

**Default for this unit.** The encodings come from the 32-bit base instruction set of RISC-V (pronounced "risk five"), a published, real ISA. It has 32 registers, named `x0` to `x31`.

> [!question] Entry Prediction
>
> 1. A program contains the line `lw x5, -8(x10)`. Do you think the processor's circuits receive the letters `l` and `w`?
> 2. The 4-bit two's-complement pattern `1101` means $-3$. You must widen it to 8 bits. If you put four zeros in front, what value do you get?

> [!check]- Answer & Why
>
> 1. **No.** The circuits receive 32 voltage levels, each read as 0 or 1. The letters are for people. A translating program called an **assembler** turns each line of text into bits before the processor runs it.
> 2. `00001101` is $+13$, not $-3$. The new top bit is 0, so nothing has a negative weight any more. The correct widening is `11111101`, which is $-3$.

---

### Conceptual Why + Worked Example

#### The load we will decode

`lw x5, -8(x10)` means "load word": copy a 4-byte value from memory into register `x5`. The line also names register `x10` and the constant $-8$, which together say *where* in memory. How the processor combines those two is a later unit. Here the job is only to **recover them from the bits**.

As 32 bits, this line is `0xFF852283`.

#### Three kinds of field

| Term | Plain meaning |
| --- | --- |
| **Opcode field** | Bits that say what kind of instruction this is |
| **Register-number fields** | 5-bit groups that each name one register, since $2^5 = 32$ |
| **Immediate** | A constant stored inside the instruction itself |

For a load, the ISA fixes these positions. Bit 31 is the leftmost and bit 0 the rightmost.

| Bits | 31–20 | 19–15 | 14–12 | 11–7 | 6–0 |
| --- | --- | --- | --- | --- | --- |
| Name | `imm` | `rs1` | `funct3` | `rd` | `opcode` |
| Width | 12 | 5 | 3 | 5 | 7 |
| Role | constant | source register | extra opcode bits | destination register | main opcode |

`rs1` stands for "register source 1" and `rd` for "register destination". The opcode information is split in two: `opcode` says "this is a load", and `funct3` says how much to load (`010` means a 4-byte word).

#### Worked decode of `0xFF852283`

**Step 1: Expand each hex digit into 4 bits.**

```text
hex      F    F    8    5    2    2    8    3
binary   1111 1111 1000 0101 0010 0010 1000 0011
```

*Why:* fields are defined by bit positions, and hex is only shorthand.

**Step 2: Read the opcode (bits 6–0) first.**

```text
opcode = 0000011  ->  load
```

*Why:* the opcode tells you which layout to use for everything else.

**Step 3: Cut the same 32 bits at the load's boundaries.**

```text
  31..20         19..15   14..12   11..7    6..0
  111111111000   01010    010      00101    0000011
  imm            rs1      funct3   rd       opcode
```

*Why:* the cuts do not follow the hex digit edges. You must cut the binary, not the hex.

**Step 4: Read the register numbers as ordinary non-negative binary.**

- `rs1 = 01010` $= 8 + 2 = 10$, so register `x10`.
- `rd = 00101` $= 4 + 1 = 5$, so register `x5`.

*Why:* a register number is a name, so it is never negative. These 5 bits can drive the select lines of the register file directly.

**Step 5: Widen the immediate from 12 bits to 32.**

The field is `111111111000`. Its top bit (bit 11 of the constant) is 1, so copy a 1 into all 20 new positions.

```text
12-bit:                        1111 1111 1000
32-bit:  1111 1111 1111 1111 1111 1111 1111 1000  =  0xFFFFFFF8  =  -8
```

*Why:* the rest of the machine works on 32-bit values, so the constant must be 32 bits wide **and keep its value**. This operation is called **sign extension**, and the result is the **sign-extended immediate**.

**Result:** a word load, destination `x5`, naming `x10` and $-8$. This matches the original line.

#### Why copying the top bit keeps the value

Widen by just one bit, from 12 to 13, when the top bit is 1.

- Before: the old top bit contributes $-2048$.
- After: that same bit now contributes $+2048$, and the new top bit contributes $-4096$.
- Total: $-4096 + 2048 = -2048$.

The contribution is unchanged. Repeating this 20 times reaches 32 bits. When the top bit is 0, the copies are zeros and add nothing.

#### Where the bits go

```mermaid
flowchart TB
    W["32-bit instruction 0xFF852283"]
    W -->|"bits 31 to 20"| IMM["imm = 0xFF8"]
    W -->|"bits 19 to 15"| RS1["rs1 = 10"]
    W -->|"bits 14 to 12"| F3["funct3 = 010"]
    W -->|"bits 11 to 7"| RD["rd = 5"]
    W -->|"bits 6 to 0"| OP["opcode = 0000011"]
    IMM -->|"12 bits pass straight through"| EXT["32-bit immediate = -8"]
    IMM -->|"bit 11 is copied onto 20 upper wires"| EXT
    RS1 --> RP["Register file: read port number"]
    RD --> WP["Register file: write port number"]
    OP --> KIND["Kind of instruction: word load"]
    F3 --> KIND
```

Splitting out a field takes no calculation in hardware: it is just choosing which wires go where. Sign extension is also wiring, with one wire branching to many places.

#### Two misconceptions to drop

**"The hardware reads the text `lw`."** The text `lw x5, -8(x10)` is 14 characters, which is 112 bits at one byte per character. The instruction is 32 bits and contains no letters. `lw` is a human-friendly label (a **mnemonic**) for a particular pattern of opcode bits.

**"Widening means adding zeros."** Zero-padding `0xFF8` gives `0x00000FF8`, which is $4088$, not $-8$.

---

### Faded Example

> [!question] Fill the blanks: decode `0xFEC12383`  
> **Given (Steps 1 and 2):**
>
> 
>
```text
1111 1110 1100 0001 0010 0011 1000 0011
opcode (bits 6..0) = 0000011  ->  load
```
>
> **Your turn:**
>
> - Step 3: `imm` = ______ `rs1` = ______ `funct3` = ______ `rd` = ______
> - Step 4: source register `x`**, destination register `x`**
> - Step 5: 32-bit immediate in hex = ______, in decimal = ______
> - Assembly line: `lw x__, ___(x__)`

> [!check]- Answer & Why
>
> - **Step 3:** `imm = 111111101100`, `rs1 = 00010`, `funct3 = 010`, `rd = 00111`. The widths are 12, 5, 3, 5, which with the 7 opcode bits make 32.
> - **Step 4:** source `x2`, destination `x7`. Register numbers are read as non-negative.
> - **Step 5:** `0xFFFFFFEC` $= -20$. Bit 11 of the constant is 1, so the upper 20 bits are all 1. To check: inverting `111111101100` gives `000000010011`, and adding 1 gives `000000010100` $= 20$.
> - **Line:** `lw x7, -20(x2)`

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| A different ISA | The same 32 bits mean something else, because field layout is a design choice | Get that ISA's format table |
| A different kind of instruction in the same ISA | A field position may hold something else | Read the opcode first |
| x86 processors | Instructions vary in length, from 1 to 15 bytes, so there are no fixed cut positions | The decoder must work out the length as it goes |
| RISC-V's optional compressed instructions | Some instructions are only 16 bits long | Outside this unit |
| A constant outside $-2048$ to $2047$ | It does not fit in a 12-bit signed field | It cannot be encoded in this one instruction |
| An ISA instruction defined to **zero-extend** its constant | Copying the top bit gives the wrong value | Follow the ISA's rule; some MIPS logic instructions do this |

#### A second layout: the store

`sw` ("store word") copies a register's value into memory. It needs **two source registers** (`rs1` as in the load, and `rs2`, which holds the value to store) and **no destination register**. RISC-V therefore arranges the bits differently:

| Bits | 31–25 | 24–20 | 19–15 | 14–12 | 11–7 | 6–0 |
| --- | --- | --- | --- | --- | --- | --- |
| Name | `imm` upper 7 | `rs2` | `rs1` | `funct3` | `imm` lower 5 | `opcode` |

The constant is split into two pieces. Join them, upper piece first, **and then** sign-extend. The store's main opcode is `0100011`.

The split lets `rs1` and `rs2` stay in the same bit positions across formats. The sign bit of the constant is also still bit 31, which keeps the wiring simple.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Problem 1: unassisted  
> Decode `0xFC01A603`. Give each field in binary, the 32-bit immediate in hex and decimal, and the assembly line.

> [!check]- Answer & Why
>
> 
>
```text
1111 1100 0000 0001 1010 0110 0000 0011
imm = 111111000000 | rs1 = 00011 | funct3 = 010 | rd = 01100 | opcode = 0000011
```
>
> - The opcode `0000011` with `funct3 = 010` means a word load, so the load layout applies.
> - `rs1` is `x3` and `rd` is `x12`.
> - The constant's top bit is 1, so it sign-extends to `0xFFFFFFC0` $= -64$.
> - **Line:** `lw x12, -64(x3)`
>
> If you got $4032$, you padded with zeros.

> [!question] Problem 2: transfer  
> Decode `0xFE552A23`. A classmate slices it with the load layout and reports "destination `x20`, constant $-27$". Find the correct reading and explain the mistake.

> [!check]- Answer & Why
>
> 
>
```text
1111 1110 0101 0101 0010 1010 0010 0011
opcode = 0100011  ->  store, so use the store layout
imm upper = 1111111 | rs2 = 00101 | rs1 = 01010 | funct3 = 010 | imm lower = 10100
```
>
> - Joined constant: `1111111` followed by `10100` gives `111111110100`.
> - Sign-extended: `0xFFFFFFF4` $= -12$.
> - `rs2` is `x5` and `rs1` is `x10`.
> - **Line:** `sw x5, -12(x10)`
>
> **The mistake:** the classmate skipped the opcode. In a store, bits 11–7 are the lower part of the constant, not a destination register, and bits 24–20 name a register rather than belonging to the constant.

---

### Retention Anchors

**Decision triggers**

- Given an instruction in hex: expand to binary, then **read the opcode first**.
- A signed field must feed a wider circuit: **copy its top bit** into every new position.
- The constant is split: **join the pieces, then extend**.

**Invariants**

- The field widths add up to 32.
- A 5-bit register-number field always gives a value from 0 to 31.
- Sign extension changes the width, never the value.

**Error traps**

- Cutting fields along hex digit edges.
- Padding a negative constant with zeros.
- Reading bits 11–7 as `rd` in every instruction.
- Treating one ISA's layout as universal.
- Thinking the processor reads mnemonic text.

**One-line anchor:** `lw x5, -8(x10)` is `0xFF852283`, and its top field `0xFF8` widens to `0xFFFFFFF8`.

## Datapath I: Fetch and Register Arithmetic

## Datapath I: Fetch and Register Arithmetic

### Advance Organizer

**Goal:** Draw every wire that `add x3, x1, x2` uses in one clock cycle, write the value on each wire, and say exactly which values change at the clock edge and which do not.

**Prerequisites (one-line refreshers):**

- **ch04.it02:** An instruction is a 32-bit word cut into fields: an opcode, register numbers, and sometimes an immediate.
- **ch03.it03:** The register file has two read ports that output the contents of two chosen registers, and one write port that stores a value into one chosen register only when write enable is 1 at a clock edge.
- **ch02.it05:** The ALU takes two inputs plus an operation-select setting, and outputs a result (for add, the sum).

**Three new ideas** (a *datapath* is the set of units and wires that values travel through while an instruction runs):

1. **Instruction fetch and PC + 4:** the program counter (PC) addresses the instruction memory, and a dedicated adder computes the address of the next instruction.
2. **The register → ALU → write-back path:** *write-back* means sending the ALU result back to the register file's write-data input.
3. **Update only at the clock edge:** the PC and the destination register keep their old values for the whole cycle and take their new values together at the edge.

**Applies when:** an instruction reads two registers, computes on them, and writes a third. **Assumption (boundary):** instructions come from their own instruction memory, separate from wherever program data lives. This unit uses only the instruction memory.

**Instruction layout used here:** the 32-bit word has operation bits `[31:25]`, rs2 `[24:20]`, rs1 `[19:15]`, more operation bits `[14:12]`, rd `[11:7]`, and opcode `[6:0]`. The operation bits and opcode together say "add"; this unit treats them as one "operation" group. *rs1* and *rs2* are the source register numbers and *rd* is the destination register number.

---

> [!question] Entry Prediction  
> At the start of a cycle, PC = `0x100`, x1 = 5, x2 = 7, x3 = 99. The instruction at `0x100` is `add x3, x1, x2`. Shortly after the ALU output wire settles to its result, but **before** the next clock edge:  
> (a) What value does x3 hold?  
> (b) Which adder produces the address of the next instruction: the ALU, or something else?
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> (a) **99.** The ALU wire shows 12, but x3 is a bank of edge-triggered flip-flops. They only sample their input at the clock edge, so for the whole cycle they keep the old value.  
> (b) **Something else.** During this cycle the ALU's two inputs are x1 and x2 (5 and 7). The next-address calculation needs the inputs PC and 4. One adder cannot take both input pairs at the same moment, so a separate dedicated adder computes PC + 4.

---

### Conceptual Why + Worked Example

#### The picture (structure first)

```mermaid
flowchart LR
  PC["PC register<br/>holds 0x100"] -->|"address 0x100"| IM["Instruction memory"]
  PC -->|"0x100"| PA["PC+4 adder"]
  C4["constant 4"] --> PA
  PA -->|"0x104, waits at PC input"| PC
  IM -->|"word 0x002081B3"| F["Field split"]
  F -->|"rs1 = 1"| RF["Register file"]
  F -->|"rs2 = 2"| RF
  F -->|"rd = 3, write enable = 1"| RF
  F -->|"operation bits: add"| ALU["ALU"]
  RF -->|"read port A: x1 = 5"| ALU
  RF -->|"read port B: x2 = 7"| ALU
  ALU -->|"12, write-back wire"| RF
```

Two loops close back onto state elements: PC + 4 feeds back to the PC, and the ALU result feeds back to the register file. Both loops are cut by flip-flops, which is why they are safe. Values reach the flip-flop inputs and wait there until the edge.

#### Trace through one cycle

**Starting state:** PC = `0x100` (256 decimal), x1 = 5, x2 = 7, x3 = 99. The word stored at `0x100` is `0x002081B3`.

1. **Fetch.** The PC's output wire carries `0x100` to the instruction memory as an address. The memory outputs the 32-bit word stored there: `0x002081B3` = `0000000 00010 00001 000 00011 0110011`. *Why:* the program is just bits in memory, and the PC says which bits to read.
2. **Compute PC + 4.** The dedicated adder gets `0x100` and the constant 4 and outputs `0x104` (256 + 4 = 260). *Why 4:* memory is byte-addressable, and each instruction is 32 bits = 4 bytes, so the next instruction sits at address + 4. This is the element-address rule, base + index × size, with index 1 and size 4. `0x104` now waits at the PC's input.
3. **Split the fields.** rs1 = `00001` = 1, rs2 = `00010` = 2, rd = `00011` = 3, and the operation bits mean add. *Why:* these bit groups are wired directly to the register file's port inputs and the ALU's operation-select, with no computation needed.
4. **Read two registers.** Port A outputs x1 = 5 and port B outputs x2 = 7.
5. **ALU add.** The ALU outputs 5 + 7 = **12**. This travels on the write-back wire to the register file's write-data input.
6. **Waiting.** The write register number is 3 and write enable is 1, so x3 is *scheduled* to take 12. But x3 still reads **99**, and the PC still reads `0x100`.
7. **Clock edge.** In the same instant, PC ← `0x104` and x3 ← 12. Setup time applies: the 12 and the `0x104` must be stable on their wires a short moment before the edge, or the flip-flops can capture garbage.

| Moment | PC | PC+4 wire | x1 | x2 | ALU out | x3 |
| --- | --- | --- | --- | --- | --- | --- |
| Cycle start (after clock-to-output delay) | `0x100` | settling | 5 | 7 | settling | 99 |
| Wires settled, just before edge | `0x100` | `0x104` | 5 | 7 | 12 | **99** |
| Just after edge | `0x104` | settling (next cycle) | 5 | 7 | settling | **12** |

> [!warning] Misconception 1: "x3 changes the moment the ALU produces 12"  
> It does not. The ALU output is a wire; x3 is stored state. Stored state changes only at the edge. This matters for `add x1, x1, x2`: the instruction reads x1 and writes x1 in the same cycle, and it works only because both reads see the *old* x1. If x1 changed mid-cycle, the ALU would see a different input while computing.

> [!warning] Misconception 2: "the one ALU computes both PC + 4 and the sum"  
> In one cycle the ALU is already occupied with x1 + x2. A single adder cannot take two different input pairs at once, so the datapath contains a second adder wired permanently to PC and the constant 4.

---

### Faded Example

> [!question] Fill in the blanks  
> Same datapath. PC = `0x200`, x4 = 100, x5 = 250, x6 = 77. The instruction at `0x200` is `add x6, x4, x5`, encoded as `0x00520333` = `0000000 00101 00100 000 00110 0110011`.
>
| Item | Your value |
| --- | --- |
| rs1, rs2, rd | ? , ? , ? |
| PC + 4 wire (hex) | ? |
| Read port A, read port B | ? , ? |
| ALU output | ? |
| x6 just **before** the edge | ? |
| x6 and PC just **after** the edge | ? , ? |
>
> Fill every row, then open the key.

> [!check]- Answer & Why
>
| Item | Value | Why |
| --- | --- | --- |
| rs1, rs2, rd | 4, 5, 6 | Bits `00100`, `00101`, `00110` in the rs1, rs2, rd fields |
| PC + 4 wire | `0x204` | `0x200` is 512; 512 + 4 = 516 = `0x204` |
| Read ports | 100, 250 | Port A reads x4, port B reads x5 |
| ALU output | 350 | 100 + 250 |
| x6 before edge | **77** | Registers update only at the edge |
| x6 after edge, PC after edge | 350, `0x204` | Both update together at the edge |
>
> The most common slip is writing 350 for "x6 before the edge" because the sum already exists on a wire.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | Why |
| --- | --- | --- |
| Destination equals a source (`add x1, x1, x2`) | Works correctly | The read sees the old x1; the new x1 appears only after the edge |
| Registers were level-sensitive latches instead of edge-triggered flip-flops | Breaks | While the latch is open, the new x1 flows back to the ALU input, so the sum changes and feeds back again (a feedback loop with no stable answer) |
| Clock period too short | Wrong value captured | The ALU output or `0x104` has not settled by the setup deadline, so a flip-flop can capture a half-settled value |
| Sum exceeds 32 bits | The low 32 bits are stored | The write-back wire is only 32 bits wide |
| Instruction needs program data memory or changes the PC some other way | This picture is incomplete | Only register arithmetic and sequential PC + 4 are drawn here; **ch04.it04** extends the datapath |
| Instruction and program data share one memory | Outside this unit's assumption | Separate instruction memory is assumed so the fetch has its own memory |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Start state: PC = `0x2000`, x10 = 40, x11 = 2. The word fetched from `0x2000` is `0x00B50533`, which is `0000000 01011 01010 000 01010 0110011`.
>
> 1. Read off rs1, rs2, and rd.
> 2. Give the PC + 4 wire value in hex.
> 3. Give both ALU inputs and the ALU output.
> 4. Give x10 and PC just before the edge, and just after.
>
> Do this without looking at the worked example.

> [!check]- Answer & Why
>
> 1. rs1 = `01010` = 10, rs2 = `01011` = 11, rd = `01010` = 10. The destination is the same register as the first source.
> 2. `0x2004` (`0x2000` + 4).
> 3. Inputs 40 (x10) and 2 (x11); output **42**.
> 4. Before the edge: x10 = **40**, PC = `0x2000`. After the edge: x10 = **42**, PC = `0x2004`.
>
> *Why:* the register read happens with the old x10 = 40, and the write of 42 is held at the flip-flop input until the edge. Reading and writing the same register in one cycle is safe only because of that delay.

> [!question] Transfer Case  
> A designer replaces the register file's edge-triggered flip-flops with level-sensitive D latches that are open (transparent) while the clock is high. Describe what `add x10, x10, x11` (x10 = 40, x11 = 2) does while the clock stays high. Which two established ideas explain it?

> [!check]- Answer & Why  
> When the ALU output reaches 42, the open latch for x10 passes it straight through, so x10 reads 42 on read port A. The ALU then computes 42 + 2 = 44, which goes back into x10, and so on. The register keeps climbing for as long as the clock is high, and the number of times it loops depends on delay, not on the program. The instruction should have produced exactly 42.  
> The two ideas are the **level-sensitive latch versus edge-triggered flip-flop** distinction (ch03) and the **feedback loop** from the ALU result back to its own input. The flip-flop's edge sampling cuts that loop and gives every instruction one well-defined before and after.

---

### Retention Anchors

**Decision triggers**

- See "what does register X hold now?" → ask whether the edge has happened yet. Before it, the old value; after it, the new one.
- See "where does PC + 4 come from?" → a dedicated adder fed by the PC and the constant 4, not the ALU.
- See a field number in an instruction word → it addresses a register-file port; it is not a data value.

**Invariants**

- Fetch reads at address PC; the next address is PC + 4 because each instruction is 4 bytes.
- The ALU inputs are register *contents* (5 and 7), never the register numbers (1 and 2).
- PC and the destination register update together, at the same edge, from values that settled earlier in the cycle.

**Common error traps**

- Writing the new destination value in the "before edge" row of a trace table.
- Using the ALU for PC + 4 and then having no way to add x1 + x2 in the same cycle.
- Confusing register *number* (3) with register *value* (99 or 12).
- Forgetting that `add x1, x1, x2` is safe only because of edge-triggered storage.

**Next:** ch04.it04, Datapath II: Loads, Stores, and Branches in The Single-Cycle Processor.

## Datapath II: Loads, Stores, and Branches

## Datapath II: Loads, Stores, and Branches

### Advance Organizer

**Goal.** By the end you can trace `lw`, `sw`, and `bne` through one set of hardware, naming every mux choice, every state change, and the next PC.

- `lw` ("load word") copies a 4-byte word **from memory into a register**.
- `sw` ("store word") copies a word **from a register into memory**.
- `bne` ("branch if not equal") compares two registers and, if they differ, jumps to another instruction.

**Prerequisite refresher (Datapath I).** The program counter (PC) holds the address of the current instruction. The hardware fetches that instruction, reads two registers, sends their values through the ALU (arithmetic logic unit), writes the result to a register at the clock edge, and sets the PC to PC + 4.

**When this procedure applies.** It applies to a machine that finishes one whole instruction in one clock cycle. Registers, addresses, and words are 32 bits (4 bytes).

**Notation.** `M[0x1008]` means the 4-byte word in memory starting at address `0x1008`. The arrow `←` means "gets the new value".

> [!question] Entry Prediction  
> Take the Datapath I hardware **unchanged**: the ALU receives two register values, and the ALU result goes back to a register.
>
> You want to run `lw x4, 8(x1)`, which means "load into `x4` the word at address `x1 + 8`". Suppose `x1 = 0x1000` and `M[0x1008] = 42`.
>
> Name **two** places where the old hardware fails.

> [!check]- Answer & Why
>
> 1. **The ALU cannot receive the 8.** Its second input is wired to a register, but the 8 is a number stored inside the instruction (the *immediate*).
> 2. **The wrong value reaches `x4`.** Even if the ALU computed `0x1008`, the old path would write that *address* into `x4`. You want the *contents* at that address, which is 42.
>
> Each failure is a place where two possible sources compete for one input. A multiplexer (mux), which passes one of its inputs through according to a select line, solves that.

---

### Conceptual Why + Worked Example

#### Idea 1: effective address = base + offset

In `lw x4, 8(x1)`:

- `x1` is the **base**, a starting address held in a register.
- `8` is the **offset**, a signed distance in bytes held in the instruction.
- Their sum, `0x1000 + 8 = 0x1008`, is the **effective address**: the memory address the instruction actually uses.

You have seen this as element address = base + index × size. If `x1` points to an array of 4-byte words, offset 8 selects element 2, because $2 \times 4 = 8$.

**Why reuse the ALU?** An effective address is just an addition, and the ALU already contains an adder.

#### Idea 2: data memory can be read or written

**Data memory** is the memory that loads and stores access. It is kept separate from the **instruction memory** that the PC reads, so that one cycle can fetch an instruction and also access data.

| Data memory connection | What it carries |
| --- | --- |
| Address (input) | Which word, supplied by the ALU result |
| Write data (input) | The value to store, supplied by the second register read |
| Write enable (input) | 1 means "store at the clock edge"; 0 means "change nothing" |
| Read data (output) | The word currently at that address |

> [!warning] Misconception: "a load writes memory and a store writes a register"  
> It is the other way around. Name them from the processor's point of view: you **load** something *into* the processor, and you **store** something *away* in memory.
>
| Instruction | Data flows | What changes |
| --- | --- | --- |
| `lw` | memory → register | one register |
| `sw` | register → memory | one memory word |

#### Idea 3: branch target and the next-PC mux

A branch chooses between two possible next instructions:

- **PC + 4**, the instruction that follows.
- The **branch target**, equal to PC + the sign-extended offset in the branch instruction. (*Sign-extended* means widened to 32 bits while keeping its positive or negative value.)

A **next-PC mux** picks one. A branch that chooses the target is called **taken**.

**Why a second adder?** During `bne`, the ALU is busy subtracting the two registers to compare them. It cannot also add PC + offset in the same cycle, so a separate small adder does that.

**Why the zero flag?** $a - b = 0$ exactly when $a = b$. The ALU's zero flag $Z$ is 1 when its result is zero. So `bne` is taken when:

$$
\text{take target} = (\text{opcode says bne}) \text{ AND } (\text{NOT } Z)
$$

#### The whole datapath

```mermaid
flowchart LR
    PC["PC"] --> IM["Instruction memory"]
    IM -->|"register numbers"| RF["Register file"]
    IM -->|"immediate bits"| IMM["Sign-extend"]
    RF -->|"value A"| ALU["ALU"]
    RF -->|"value B"| M1{{"Mux 1: ALU second input"}}
    IMM --> M1
    M1 --> ALU
    ALU -->|"address"| DM["Data memory"]
    RF -->|"value B as store data"| DM
    ALU -->|"ALU result"| M2{{"Mux 2: write-back"}}
    DM -->|"read data"| M2
    M2 -->|"register write data"| RF
    PC --> A4["Adder: PC + 4"]
    PC --> AT["Adder: PC + offset"]
    IMM --> AT
    A4 --> M3{{"Mux 3: next PC"}}
    AT --> M3
    IM -->|"opcode"| G["Gate: is bne AND NOT Z"]
    ALU -->|"zero flag Z"| G
    G -->|"select"| M3
    M3 -->|"loaded at clock edge"| PC
```

> [!warning] Misconception: "the branch target is computed only when the branch is taken"  
> The target adder is a circuit permanently wired to the PC and the immediate. It produces a sum during **every** instruction, including loads and stores. Nothing "calls" it. Mux 3 decides only whether that sum is **used**.

#### The tracing procedure

Ask these five questions in order for any instruction:

1. **Registers:** which values are read?
2. **ALU:** what does Mux 1 pick, which operation runs, and what are the result and $Z$?
3. **Data memory:** what is the address, and is the write enable on?
4. **Register write:** is it enabled, and if so what does Mux 2 pick?
5. **Next PC:** compute *both* candidates, then apply Mux 3.

#### Worked example

**Starting state:** PC = `0x0040`, `x1 = 0x1000`, `x2 = 7`, `x4 = 99`, `M[0x1008] = 42`, `M[0x100C] = 0`.

```
0x0040:  lw  x4, 8(x1)
0x0044:  sw  x2, 12(x1)
0x0048:  bne x4, x2, -16
```

**Instruction 1: `lw x4, 8(x1)`**

1. **Registers:** `x1` gives `0x1000`. The second read output is unused by a load.
2. **ALU:** Mux 1 picks the **immediate** 8, because the offset lives in the instruction. The ALU adds: `0x1008`, so $Z = 0$.
3. **Data memory:** address `0x1008`, write enable **0**, read data is 42. A load must leave memory unchanged.
4. **Register write:** enabled. Mux 2 picks **memory read data**, because we want the contents (42), not the address.
5. **Next PC:** PC + 4 = `0x0044`. The target adder also produces `0x0040 + 8 = 0x0048`. This is not a `bne`, so Mux 3 picks `0x0044`.

At the clock edge: `x4 ← 42` and PC `← 0x0044`.

**Instruction 2: `sw x2, 12(x1)`**

1. **Registers:** `x1` gives the base `0x1000`, and `x2` gives the data 7.
2. **ALU:** Mux 1 picks the **immediate** 12. The result is `0x100C`. The 7 does *not* go through the ALU.
3. **Data memory:** address `0x100C`, write data 7, write enable **1**.
4. **Register write:** **disabled**, because a store produces no register result. Mux 2 still outputs something, but nothing records it.
5. **Next PC:** `0x0048`. The target adder produces `0x0044 + 12 = 0x0050`, which is ignored.

At the clock edge: `M[0x100C] ← 7` and PC `← 0x0048`.

**Instruction 3: `bne x4, x2, -16`**

1. **Registers:** `x4` gives 42 (the value loaded two cycles ago, not 99), and `x2` gives 7.
2. **ALU:** Mux 1 picks **register value B**, because we are comparing two registers. The ALU subtracts: $42 - 7 = 35$, so $Z = 0$.
3. **Data memory:** write enable **0**. The number 35 arrives at the address input, but the read data is ignored.
4. **Register write:** **disabled**.
5. **Next PC:** PC + 4 = `0x004C`. Target = `0x0048 - 16 = 0x0038`. This is `bne` and $Z = 0$, so Mux 3 picks **`0x0038`**.

| After | PC | `x4` | `M[0x100C]` |
| --- | --- | --- | --- |
| Start | `0x0040` | 99 | 0 |
| `lw` | `0x0044` | **42** | 0 |
| `sw` | `0x0048` | 42 | **7** |
| `bne` | **`0x0038`** | 42 | 7 |

**Why is one cycle enough?** Within a cycle, signals ripple through registers, ALU, memory, and muxes. Stored state changes only at the clock edge, after those signals have settled.

---

### Faded Example

> [!question] Fill in blanks (a) through (k)  
> **Starting state:** PC = `0x0100`, `x1 = 0x2000`, `x3 = 30`, `x6 = 5`, `M[0x1FFC] = 30`, `M[0x2000] = 8`.
>
> 
>
```
0x0100:  lw  x6, -4(x1)
0x0104:  sw  x6, 0(x1)
0x0108:  bne x6, x3, 24
```
>
| Question | `lw` | `sw` | `bne` |
| --- | --- | --- | --- |
| Mux 1 picks | immediate (-4) | (d) | (h) |
| ALU result | (a) | `0x2000` | (i) |
| Data memory action | read | (e) | none |
| Register change | (b) | (f) | none |
| PC + 4 | `0x0104` | `0x0108` | `0x010C` |
| Branch target adder output | (c) | (g) | (j) |
| Next PC | `0x0104` | `0x0108` | (k) |

> [!check]- Answer & Why
>
> - **(a)** `0x1FFC`. The offset is negative: `0x2000 - 4`.
> - **(b)** `x6 ← 30`. Mux 2 picks the memory data.
> - **(c)** `0x00FC`, which is `0x0100 - 4`. The adder runs even though this is a load.
> - **(d)** The immediate, 0. A store's address is base + offset, even when the offset is zero.
> - **(e)** Write 30, so `M[0x2000]` changes from 8 to 30. The load's register write has already happened.
> - **(f)** None. A store writes memory.
> - **(g)** `0x0104`, which is `0x0104 + 0`. Mux 3 ignores it.
> - **(h)** Register value B, which is `x3`.
> - **(i)** $30 - 30 = 0$, so $Z = 1$.
> - **(j)** `0x0120`, which is `0x0108 + 24`.
> - **(k)** `0x010C`. The registers are equal, so `bne` is **not taken**.
>
> If you chose `0x0120` for (k), check whether you compared the old `x6 = 5` instead of the loaded value 30.

---

### Boundary Conditions & Failure Modes

**Memory answers within one cycle.** This is an idealization. Real main memory takes far longer than a typical processor cycle. Later chapters remove this assumption.

**Two memories (or two access points) are required.** A load reads its instruction and its data in the same cycle. A memory that can serve only one address per cycle could not do both in this design.

**Offsets must be sign-extended.** In RISC-V, the instruction set whose style we use, a load or store offset is a 12-bit signed number (-2048 to +2047). The bits for -4 are `0xFFC`. If the hardware padded them with zeros, it would read +4092 and access `0x2FFC` instead of `0x1FFC` in the faded example.

**Word addresses should be aligned.** In our model, `lw` and `sw` addresses must be multiples of 4. Misaligned accesses are outside this design.

**Unused reads are harmless only in this model.** During `bne`, our data memory may output a word nobody wants. Real designs usually add a read enable to prevent unwanted accesses.

**Branch conventions differ.** RISC-V measures the offset from the branch's own address. Some other processors, such as MIPS, measure from PC + 4. Our sign-extend box also hands over a finished byte offset, hiding how the bits are arranged inside the instruction.

**Same register as base and destination.** `lw x1, 0(x1)` still works. The old `x1` supplies the address throughout the cycle, and the new value replaces it only at the edge.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: full trace  
> **Starting state:** PC = `0x0200`, `x5 = 0x3000`, `x7 = 12`, `x8 = 12`, `M[0x3010] = 25`, `M[0x2FF8] = 0`.
>
> 
>
```
0x0200:  lw  x7, 16(x5)
0x0204:  sw  x7, -8(x5)
0x0208:  bne x7, x8, -8
```
>
> For each instruction, give all three mux choices (or say "unused"), the ALU result, any register or memory change, both next-PC candidates, and the chosen PC.

> [!check]- Answer & Why
>
|  | `lw` | `sw` | `bne` |
| --- | --- | --- | --- |
| Mux 1 | immediate 16 | immediate -8 | register `x8` |
| ALU result | `0x3010` | `0x2FF8` | $25 - 12 = 13$, $Z=0$ |
| Mux 2 | memory data | unused | unused |
| State change | `x7 ← 25` | `M[0x2FF8] ← 25` | none besides PC |
| PC + 4 | `0x0204` | `0x0208` | `0x020C` |
| Target | `0x0210` | `0x01FC` | `0x0200` |
| Mux 3 | PC + 4 | PC + 4 | target |
| Next PC | `0x0204` | `0x0208` | `0x0200` |
>
> **Why:** the store and the branch both see `x7 = 25`, because the load updated it at an earlier clock edge. Both adders work every cycle, but only a `bne` with $Z = 0$ selects the target.

> [!question] Problem 2: transfer to a new case  
> **(a)** A wiring mistake makes the Mux 3 select equal to just `NOT Z`, with the "opcode says bne" input missing. What happens when you run `lw x4, 8(x1)` with `x1 = 0x1000` at address `0x0040`? Would a test program containing only `bne` instructions catch the fault?
>
> **(b)** Now repair the circuit and also support `beq` ("branch if equal"). Write the Boolean expression for "Mux 3 picks the target".

> [!check]- Answer & Why  
> **(a)** The ALU result is `0x1008`, which is not zero, so $Z = 0$ and the faulty select is 1. The PC becomes `0x0040 + 8 = 0x0048`, **skipping** the instruction at `0x0044`. The load still writes `x4` correctly, so only the program's path is wrong.
>
> A test with only `bne` instructions would **not** catch this. For a `bne`, the missing input would have been 1, and $1 \text{ AND } (\text{NOT } Z) = \text{NOT } Z$. You need to test non-branch instructions too.
>
> **(b)**
>
> $$
> \text{take target} = (\text{is bne} \text{ AND } \text{NOT } Z) \text{ OR } (\text{is beq} \text{ AND } Z)
> $$
>
> Both branches subtract and use the same target adder and mux. Only the condition on $Z$ is reversed.

---

### Retention Anchors

**Decision triggers**

- You see `offset(register)`: compute base + offset first. That sum is an **address**.
- You see `lw`: data goes memory → register.
- You see `sw`: data goes register → memory.
- You see `bne`: subtract, check $Z$, then choose the next PC.

**Invariants**

- Registers, memory, and the PC change only at the clock edge.
- Every adder produces an output every cycle. Muxes and write enables decide what has an effect.
- `lw` and `sw` use the same address calculation.

**Error traps**

- Writing the effective address into the register instead of the word stored there.
- Sending store data through the ALU. The ALU computes the *address*; the data goes straight from the register file to memory.
- Computing the branch target from PC + 4 on this machine. Use the branch's own PC.
- Forgetting that an earlier instruction has already changed a register.

**Coming next:** you chose every mux setting and write enable by reading the instruction. The next unit builds the circuit that makes those choices from the opcode.

## The Control Unit Is a Truth Table

## The Control Unit Is a Truth Table

### Advance Organizer

**Goal.** By the end, you can do three things unaided:

- Fill in the hardware settings for any instruction in a small processor.
- Turn a column of those settings into logic gates.
- Predict what breaks when one setting wire is stuck.

**Refresher: Datapath II (ch04.it04).** One set of hardware (register file, ALU, data memory, next-PC mux) can carry out arithmetic, loads, stores and branches, depending on which paths are selected and which writes are allowed.

**Refresher: Karnaugh maps (ch01.it05).** A don't-care cell, written X, may be treated as 0 or 1, whichever gives bigger groups and simpler gates.

**When this procedure applies.** Use it when each instruction finishes in one clock cycle and needs only one fixed setting of the hardware during that cycle.

**New words**

- A **control signal** is a wire that tells a piece of hardware what to do. Here, each one carries a single bit.
- The **control unit** is the circuit that produces those bits from the opcode.
- An **opcode-to-control table** lists, for each opcode, the value of every control signal.

**The machine.** It has a 3-bit opcode $op_2op_1op_0$. Its other instruction fields are two source register numbers (`rs1`, `rs2`), a destination register number (`rd`) and an immediate. These fields are wired straight to the hardware, so an instruction that does not use a field still has *some bits* sitting in it.

| Instruction | Opcode | State change (besides moving the PC) |
| --- | --- | --- |
| `ADD rd, rs1, rs2` | 000 | rd ← rs1 + rs2 |
| `SUB rd, rs1, rs2` | 001 | rd ← rs1 − rs2 |
| `LOAD rd, imm(rs1)` | 010 | rd ← memory[rs1 + imm] |
| `STORE rs2, imm(rs1)` | 011 | memory[rs1 + imm] ← rs2 |
| `BEQ rs1, rs2, target` | 100 | if rs1 = rs2, PC ← target |

Opcodes 101, 110 and 111 are unused.

> [!question] Entry Prediction  
> A manufacturing defect leaves the "write a register" wire **stuck at 1**. The machine runs `STORE r2, 8(r1)` with r1 = 100, r2 = 7, r5 = 33 and memory[108] = 55. The unused `rd` field of this STORE happens to hold the bits 101, which name r5.
>
> Does the store still work? Does anything else change?

> [!check]- Answer & Why  
> The store still works: memory[108] becomes 7.
>
> **r5 is also overwritten.** The register file cannot know that this is a STORE. It sees "write enabled" and a destination number, 5, so it writes at the clock edge.
>
> The value written depends on a setting that a healthy STORE never cares about. You will pin it down under Failure Modes.

### Conceptual Why + Worked Example

#### Why a table is enough

All the paths in the datapath exist all the time. An instruction does not build a path. It only **chooses** among existing inputs (with muxes) and **permits** or blocks actions (with enables). Those choices depend on which instruction it is, and the opcode says which. So the control unit is a truth table: opcode bits in, control bits out.

| Signal | When 0 | When 1 |
| --- | --- | --- |
| RegWrite | no register changes | write register `rd` at the clock edge |
| ALUSrc | second ALU input is register `rs2` | second ALU input is the immediate |
| ALUSub | ALU adds | ALU subtracts |
| MemRead | data memory outputs 0 (idle) | data memory outputs the addressed word |
| MemWrite | memory is unchanged | write `rs2` to memory at the clock edge |
| MemToReg | write-back value is the ALU result | write-back value is the memory output |
| Branch | next PC is PC + 4 | next PC is the target *if* the ALU's Zero flag is 1 |

In the diagram, solid arrows carry data and dashed arrows carry control.

```mermaid
flowchart LR
    IM["Current instruction"] -->|"opcode, 3 bits"| CU["Control unit: gates only"]
    IM -->|"register numbers"| RF["Register file"]
    IM -->|"immediate"| SE["Sign extend"]
    RF -->|"rs1 value"| ALU["ALU"]
    RF -->|"rs2 value"| BM["ALUSrc mux"]
    SE --> BM
    BM --> ALU
    ALU -->|"address"| DM["Data memory"]
    RF -->|"store data"| DM
    ALU -->|"result"| WM["MemToReg mux"]
    DM -->|"read data"| WM
    WM -->|"write-back value"| RF
    ALU -->|"Zero flag"| AG["AND gate"]
    AG -->|"select"| PM["Next-PC mux"]
    P4["PC + 4"] --> PM
    TG["Branch target adder"] --> PM
    SE --> TG
    CU -.->|"RegWrite"| RF
    CU -.->|"ALUSrc"| BM
    CU -.->|"ALUSub"| ALU
    CU -.->|"MemRead, MemWrite"| DM
    CU -.->|"MemToReg"| WM
    CU -.->|"Branch"| AG
```

#### The row-filling procedure

1. Write the instruction as a state change.
2. For each **enable** (RegWrite, MemRead, MemWrite, Branch), ask: *must this action happen?*
3. For each **selector** (ALUSrc, ALUSub, MemToReg), ask: *which choice gives the needed value, and does anything use that value?*

#### Worked row 1: `LOAD r4, 8(r1)`

State change: r4 ← memory[r1 + 8].

| Signal | Value | Causal reason |
| --- | --- | --- |
| RegWrite | 1 | r4 must receive a new value. |
| ALUSrc | 1 | The address needs the immediate 8, not a second register. |
| ALUSub | 0 | The address is base **plus** offset. |
| MemRead | 1 | The wanted word is in data memory. |
| MemWrite | 0 | A load must not change memory. |
| MemToReg | 1 | r4 gets the memory word, not the address. |
| Branch | 0 | Execution continues at PC + 4. |

| State | Before | After the clock edge |
| --- | --- | --- |
| PC | 200 | 204 |
| r1 | 100 | 100 |
| r4 | 12 | **55** |
| memory[108] | 55 | 55 |

> [!warning] Misconception: "the control unit runs a little program for each instruction"  
> It does not, in this design. The control unit has no flip-flops, no clock input and no memory of a "current step". When opcode 010 arrives, gates work out all seven bits side by side. They settle after a short propagation delay and stay put while the instruction is current.
>
> The list above is the order in which *you* reasoned, not an order in which the hardware acts. The clock edge only tells registers and memory when to capture values.

#### Worked row 2: `STORE r2, 8(r1)`

State change: memory[r1 + 8] ← r2.

| Signal | Value | Causal reason |
| --- | --- | --- |
| RegWrite | 0 | A store changes no register. |
| ALUSrc | 1 | The address is again r1 + 8. |
| ALUSub | 0 | Add the offset. |
| MemRead | 0 | No memory word is needed. |
| MemWrite | 1 | Memory must capture r2. |
| MemToReg | **X** | It only chooses what is *offered* to the register file, and RegWrite = 0 refuses the offer. |
| Branch | 0 | Continue at PC + 4. |

| State | Before | After the clock edge |
| --- | --- | --- |
| PC | 204 | 208 |
| r2 | 7 | 7 |
| r5 | 33 | 33 |
| memory[108] | 55 | **7** |

A **don't-care control value** is an X in this table: either bit gives the same state after the clock edge, *provided the other signals are correct*. Check it here. With MemToReg = 0 the mux offers 108, and with 1 it offers 0. Neither is stored, because RegWrite = 0.

#### Rows for ADD and SUB

`ADD` reads two registers, adds them and writes the result. `SUB` differs in exactly one bit.

A "?" marks an entry you will supply in the Faded Example.

| Instr | $op_2op_1op_0$ | RegWrite | ALUSrc | ALUSub | MemRead | MemWrite | MemToReg | Branch |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADD | 000 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| SUB | 001 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| LOAD | 010 | 1 | 1 | 0 | 1 | 0 | 1 | 0 |
| STORE | 011 | 0 | 1 | 0 | 0 | 1 | X | 0 |
| BEQ | 100 | 0 | ? | ? | 0 | 0 | ? | ? |

#### From a column to gates

Read **down** one column and you have an ordinary truth table with three inputs. Unused opcodes are also marked X, on the assumption that they never arrive.

In the formulas, an overbar means NOT, a dot means AND, and + means OR.

**RegWrite.** Sum of products gives one minterm for each row containing a 1:

$$
\overline{op_2}\cdot\overline{op_1}\cdot\overline{op_0} + \overline{op_2}\cdot\overline{op_1}\cdot op_0 + \overline{op_2}\cdot op_1\cdot\overline{op_0}
$$

A Karnaugh map shrinks it:

| RegWrite | $op_1op_0$ = 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| $op_2 = 0$ | 1 | 1 | 0 | 1 |
| $op_2 = 1$ | 0 | X | X | X |

- Group cells 000 and 001 to get $\overline{op_2}\cdot\overline{op_1}$.
- Group cells 000 and 010 (the outer columns are neighbors) to get $\overline{op_2}\cdot\overline{op_0}$.

$$
\text{RegWrite} = \overline{op_2}\cdot(\overline{op_1} + \overline{op_0})
$$

Cell 010 could instead pair with the X in cell 110. That would be equally correct for legal instructions, but unused opcode 110 would then write a register. The chosen grouping avoids this.

**MemRead.** The only 1 is at 010. The X below it, at 110, is free to use:

| MemRead | $op_1op_0$ = 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| $op_2 = 0$ | 0 | 0 | 0 | 1 |
| $op_2 = 1$ | 0 | X | X | X |

$$
\text{MemRead} = op_1\cdot\overline{op_0}
$$

The don't-care removed one input from the AND gate.

### Faded Example

#### Part A: complete the BEQ row

Run `BEQ r1, r2, target` with r1 = 9, r2 = 9, PC = 200 and target = 240. The PC must become 240, and nothing else may change.

> [!question] Fill in the four "?" entries  
> Already known: RegWrite = 0, MemRead = 0, MemWrite = 0.
>
> 1. Branch = ___ because ___
> 2. ALUSub = ___ because ___
> 3. ALUSrc = ___ because ___
> 4. MemToReg = ___ because ___

> [!check]- Answer & Why
>
> 1. **Branch = 1.** The target must be allowed to replace PC + 4.
> 2. **ALUSub = 1.** Subtracting tests equality: 9 − 9 = 0 sets Zero = 1.
> 3. **ALUSrc = 0.** The comparison is between two registers. The immediate is used by the separate target adder, not by this ALU.
> 4. **MemToReg = X.** RegWrite = 0, so nothing captures the mux output.
>
> Branch AND Zero = 1 AND 1 = 1, so the PC becomes 240. The control unit never looks at r1 or r2. Data reaches the PC decision only through the Zero flag and that AND gate.

#### Part B: turn the ALUSub column into gates

> [!question] Fill the two blank cells, circle groups, and write the formula
>
| ALUSub | $op_1op_0$ = 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| $op_2 = 0$ | 0 | ___ | 0 | 0 |
| $op_2 = 1$ | ___ | X | X | X |

> [!check]- Answer & Why  
> Cell 001 (SUB) = 1 and cell 100 (BEQ) = 1.
>
> - The whole bottom row is a group of four (one 1 and three X cells), giving $op_2$.
> - Cell 001 pairs with the X at 101, giving $\overline{op_1}\cdot op_0$.
>
> $$
> \text{ALUSub} = op_2 + \overline{op_1}\cdot op_0
> $$
>
> Check the zeros: opcodes 000, 010 and 011 all give 0. Each group contains only 1s and X cells, and its size is a power of two.

### Boundary Conditions & Failure Modes

#### Failure mode 1: a stuck signal

A **stuck** signal holds one value whatever the control unit intends. To predict the damage:

1. Find the rows that require the **opposite** value. Those instructions are at risk.
2. Trace one with concrete numbers, asking which state now changes differently.
3. Recheck each X that depended on the stuck signal, because it may now matter.

Now finish the Entry Prediction. RegWrite is stuck at 1, so STORE's MemToReg is no longer harmless. In the MemToReg column, the single wire $op_1$ satisfies every required entry:

$$
\text{MemToReg} = op_1
$$

STORE has $op_1 = 1$, so the mux selects the memory output. MemRead = 0, so that output is 0. **r5 becomes 0**, and memory[108] still becomes 7.

> [!warning] Misconception: "a don't-care signal has no voltage"  
> X exists only in the designer's table. The finished circuit always drives a 0 or a 1. During this STORE, the MemToReg wire really carries 1.
>
> Another designer could choose $\text{MemToReg} = op_1\cdot\overline{op_0}$, which gives 0 during STORE. Both machines behave identically when healthy. With RegWrite stuck at 1, the second would write the address, 108, into r5 instead of 0.

#### Failure mode 2: an unused opcode arrives

The gate for MemWrite, using don't-cares, is $op_1\cdot op_0$. Opcode 111 makes it 1, so a garbage instruction **writes to memory**.

The safer gate is $\overline{op_2}\cdot op_1\cdot op_0$. It costs one more input and keeps memory unchanged for opcode 111. Real processors go further: they detect unrecognized opcodes and report an error. A don't-care for an unused opcode is safe only if something guarantees that the opcode never takes effect.

#### Where hardwired control stops fitting

**Hardwired control** means control built directly from gates, as above. It suits this small instruction set.

One fixed row cannot describe an instruction that needs the same hardware twice with different settings. An example is "read a number from memory, add 1, write it back to another address computed by the ALU".

Processors with complex instruction sets also use **microcode**: a small internal read-only memory holding a sequence of control settings for one complex instruction. There, step-by-step control really does occur. Many real designs combine gates for simple instructions with microcode for complex ones.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back. The finished five-instruction gates are:

| Signal | Gates |
| --- | --- |
| RegWrite | $\overline{op_2}\cdot(\overline{op_1}+\overline{op_0})$ |
| ALUSrc | $op_1$ |
| ALUSub | $op_2 + \overline{op_1}\cdot op_0$ |
| MemRead | $op_1\cdot\overline{op_0}$ |
| MemWrite | $\overline{op_2}\cdot op_1\cdot op_0$ |
| MemToReg | $op_1$ |
| Branch | $op_2$ |

> [!question] 1. Add an instruction  
> `ADDI rd, rs1, imm` (rd ← rs1 + imm) gets opcode **101**.
>
> a. Write its control row.  
> b. Which of the seven gates now produce a wrong value?  
> c. Redesign those gates. Opcodes 110 and 111 remain unused.

> [!check]- Answer & Why  
> **a.** RegWrite 1, ALUSrc 1, ALUSub 0, MemRead 0, MemWrite 0, MemToReg 0, Branch 0.
>
> It takes the ALU input choice from LOAD (use the immediate) and the write-back choice from ADD (use the ALU result).
>
> **b.** At 101 the old gates give RegWrite 0, ALUSrc 0, ALUSub 1 and Branch 1. **All four are wrong.** MemRead, MemWrite and MemToReg already give 0. Opcode 101 used to be a free X cell, and it is now a requirement.
>
> **c.**
>
| Signal | New gates | Why this grouping works |
| --- | --- | --- |
| RegWrite | $\overline{op_1}\cdot op_0 + \overline{op_2}\cdot\overline{op_0}$ | pairs 001 with 101, and 000 with 010 |
| ALUSrc | $op_1 + op_2\cdot op_0$ | $op_1$ covers LOAD and STORE; 101 pairs with X at 111 |
| ALUSub | $op_2\cdot\overline{op_0} + \overline{op_2}\cdot\overline{op_1}\cdot op_0$ | 100 pairs with X at 110; 001 stands alone |
| Branch | $op_2\cdot\overline{op_0}$ | 100 pairs with X at 110 |
>
> Branch and ALUSub can share the $op_2\cdot\overline{op_0}$ gate. Other formulas are valid if they match all six used opcodes.

> [!question] 2. Predict a fault  
> **MemWrite is stuck at 1.** The machine runs `ADD r3, r1, r2` with r1 = 100 and r2 = 8. What state changes, apart from the PC?

> [!check]- Answer & Why  
> r3 becomes 108, as intended. In addition, **memory[108] becomes 8**.
>
> ADD requires MemWrite = 0, so it is at risk. The data memory takes its address from the ALU result (108) and its data from the `rs2` value (8). Those wires carry values during every instruction, and only MemWrite normally stops them from being stored.

> [!question] 3. Transfer: diagnose from symptoms  
> Exactly one control signal is stuck. ADD and STORE behave correctly. `LOAD r4, 8(r1)`, with r1 = 100 and memory[108] = 55, leaves **r4 = 108**. Which signal is stuck, at which value, and why do ADD and STORE pass?

> [!check]- Answer & Why  
> **MemToReg is stuck at 0.** The value 108 is the ALU result, so the write-back mux chose the ALU instead of memory.
>
> ADD requires MemToReg = 0 anyway. STORE has X there and writes no register.
>
> MemRead stuck at 0 is ruled out: LOAD would then receive the idle memory's output, giving r4 = 0. RegWrite stuck at 0 is ruled out because r4 would keep its old value and ADD would fail too.

### Retention Anchors

**Decision triggers**

- "What should this instruction do?" → Write the state change, then fill the row.
- "Which gates produce this signal?" → Read down its column, then use a Karnaugh map.
- "This wire is stuck" → Check the rows that require the opposite value.
- "I added an opcode" → Recheck every gate, because a former X is now a real requirement.

**Invariants**

- In this design, the control unit is combinational: the same opcode always gives the same control bits.
- Every instruction that must not change a register or memory has that write enable at 0.
- X means the designer may choose. The built wire still carries 0 or 1.

**Error traps**

- **Marking an enable X because the instruction "doesn't use it."** Unused means the action must be blocked, so write 0.
- **Assuming idle hardware is disconnected.** The ALU, muxes and wires carry values during every instruction.
- **Treating an X as harmless in a broken machine.** Its harmlessness depends on the other signals being correct.
- **Trusting one passing test.** A fault shows only in instructions, and with data, that expose the wrong value.

## Clock Period, CPI, and the Cost of One Long Cycle

## Clock Period, CPI, and the Cost of One Long Cycle

### Advance Organizer

**Where you are.** Chapter 4 gave you a complete single-cycle processor: a program counter (PC), instruction memory, a register file, an ALU, data memory, and a control table. Each instruction runs entirely between one clock edge and the next. The diagram so far has no numbers on it.

**Two refreshers.**

- *ch04.it05:* the control unit is a truth table that turns the opcode into control signals, and those signals decide which datapath parts a given instruction uses.
- *ch03.it04:* the clock period must be at least the clock-to-output delay, plus the longest logic delay, plus the setup time. A shorter period makes registers capture values that have not finished settling.

**The problem this unit solves.** Once the parts have delays, two practical questions arise:

1. How short can the clock period be?
2. How long will a whole program take to run?

**Three new ideas** (all defined when first used):

- **Per-instruction critical path:** the longest chain of parts, each feeding the next, that one particular instruction must wait for.
- **Cycles per instruction (CPI):** the average number of clock cycles an instruction takes.
- **Run-time equation:** time = instructions × CPI × period.

> [!question] Entry Prediction  
> A machine has one clock for every instruction. After all signals settle, an `add` needs 530 ps from the starting clock edge. A `load` needs 730 ps. Predict two things:
>
> 1. What is the smallest safe clock period for this machine?
> 2. A program contains only `add` instructions. How long does each `add` occupy on the clock timeline, and what happens to the extra time?
>
> Commit to numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **730 ps.** The period must be safe for every instruction the machine can ever decode, and the slowest one is the load. A shorter period breaks the setup-time rule from ch03.it04 whenever a load runs.
> 2. **730 ps, not 530 ps.** The `add` result is stable after 530 ps, but nothing can use it earlier. The PC and the registers change only at a clock edge, and the next edge comes 730 ps after the last one. The extra 200 ps is idle waiting. The clock is one fixed signal and is not told which instruction is running.

### Concrete-to-Abstract Model

#### Step 1: Put delays on the parts

These numbers are **illustrative**, not from a real chip. Wire and multiplexer (mux) delays are ignored. The control table, the PC + 4 adder, and the sign-extender run in parallel with slower parts (the control table beside the register read, the PC + 4 adder beside the instruction fetch). They finish early, so they add nothing.

| Part | Job | Delay (ps) |
| --- | --- | --- |
| Register overhead | PC clock-to-output (30) + setup at the last register captured (20) | 50 |
| Instruction memory read | fetch the instruction at the PC | 200 |
| Register file read | read the source registers | 100 |
| ALU | add, compare, or compute effective address = base + offset | 120 |
| Data memory access | read or write one word | 200 |
| Register file write logic | route the result into the destination register | 60 |

#### Step 2: Mark which parts each instruction uses

| Instruction | Overhead | Instr. mem | Reg. read | ALU | Data mem | Reg. write |
| --- | --- | --- | --- | --- | --- | --- |
| `add` | ✓ | ✓ | ✓ | ✓ | – | ✓ |
| `load` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `store` | ✓ | ✓ | ✓ | ✓ | ✓ | – |
| `beq` (branch if equal) | ✓ | ✓ | ✓ | ✓ | – | – |

#### Step 3: Trace two instructions

Each used part waits for the output of the one before it, so their delays **add**:

- `add`: $50 + 200 + 100 + 120 + 60 = 530$ ps
- `load`: $50 + 200 + 100 + 120 + 200 + 60 = 730$ ps

The load is longer because its ALU computes an address, then data memory is read, and only then can the register be written. Those steps cannot run side by side. Each instruction's total is its **per-instruction critical path**.

#### Step 4: See the structure

```mermaid
flowchart LR
  PC["PC register<br/>50 ps overhead"] --> IM["Instruction memory<br/>200 ps"]
  IM --> RR["Register read<br/>100 ps"]
  RR --> ALU["ALU<br/>120 ps"]
  ALU -->|"load, store"| DM["Data memory<br/>200 ps"]
  DM -->|"load: data to register"| RW["Register write<br/>60 ps"]
  ALU -->|"add: skips data memory"| RW
  ALU -->|"beq: zero flag picks next PC"| NP["Next PC chosen"]
```

#### Step 5: State the invariant

In a single-cycle machine one period $T$ serves all instructions, so

$$
T \ge \max_{\text{instruction types}} (\text{path time}).
$$

Every instruction takes exactly one cycle, so $\text{CPI} = 1$. In general CPI is total clock cycles divided by instructions executed. If 70% of instructions took 1 cycle and 30% took 4, then $\text{CPI} = 0.7 \times 1 + 0.3 \times 4 = 1.9$. The run-time equation is

$$
\text{time} = N \times \text{CPI} \times T,
$$

where $N$ is the instruction count. The units check: instructions × (cycles per instruction) × (ps per cycle) = ps.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: The clock, the run time, and the waste

**Given:** the Step 1 table, and a program of $N = 1000$ instructions with this mix: 50% `add`, 25% `load`, 15% `store`, 10% `beq`.

1. **Remaining paths.**
   - `store` skips the register write: $50 + 200 + 100 + 120 + 200 = 670$ ps.
   - `beq` ends once the ALU compare picks the next PC: $50 + 200 + 100 + 120 = 470$ ps.
2. **Period.** The maximum of 530, 730, 670 and 470 is the load, so $T = 730$ ps. The frequency is $1 / 730\text{ ps} \approx 1.37$ GHz.
3. **Run time.** $1000 \times 1 \times 730 = 730{,}000$ ps $= 730$ ns.
4. **Cost of the long cycle.** Suppose a machine could give each instruction only its own path time. The weighted average would be $0.50(530) + 0.25(730) + 0.15(670) + 0.10(470) = 595$ ps. This is a thought experiment, because the single clock forbids it. It shows the waste: $730 - 595 = 135$ ps per instruction on average, about 18.5% of every cycle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Path time of each instruction inside the single shared 730 ps clock period</title>  
<text x="309" y="16" text-anchor="middle">one clock period = 730 ps (same for every instruction)</text>  
<rect x="90" y="24" width="438" height="150" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="82" y="52" text-anchor="end">add</text>  
<rect x="90" y="34" width="318" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="52">530 ps</text>  
<rect x="408" y="34" width="120" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="52">idle 200 ps</text>  
<text x="82" y="88" text-anchor="end">beq</text>  
<rect x="90" y="70" width="282" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="88">470 ps</text>  
<rect x="372" y="70" width="156" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="88">idle 260 ps</text>  
<text x="82" y="124" text-anchor="end">store</text>  
<rect x="90" y="106" width="402" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="124">670 ps</text>  
<rect x="492" y="106" width="36" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="124">idle 60 ps</text>  
<text x="82" y="160" text-anchor="end">load</text>  
<rect x="90" y="142" width="438" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="160">730 ps (sets the period)</text>  
<text x="536" y="160">idle 0 ps</text>  
<text x="90" y="196">blue = signals still settling; gray = finished, waiting for the next clock edge</text>  
</svg>

#### Faded Step 1: Speed up one part

> [!question] Your turn  
> Data memory is redesigned and now takes **150 ps** instead of 200 ps. Everything else is unchanged. Recompute the four path times, the new period, the frequency, and the run time for the same 1000-instruction program. Then say which instructions did *not* benefit and why.

> [!check]- Answer & Why
>
> - `add` 530 (unchanged), `load` 680, `store` 620, `beq` 470 (unchanged).
> - $T = 680$ ps, frequency $1 / 680\text{ ps} \approx 1.47$ GHz, and run time $1000 \times 680 = 680$ ns. That is 50 ns (about 6.8%) faster.
> - `add` and `beq` do not use data memory, so their paths did not change. Even so, they now get a shorter cycle, because the load was setting the period for everyone. A speedup helps only because the changed part sits on the critical path. Speeding up a part that is off it changes nothing.

#### Misconception 1: "A fast add finishes early, so the next instruction starts sooner"

The *first half* is true: the `add` signals really are stable at 530 ps. The conclusion is false. The next instruction needs a new PC value. The PC is state, and state updates only at the clock edge. The edge arrives every $T = 730$ ps, so the 200 ps of slack in the figure is dead time. The hardware could not fire an edge early either. The clock is not told which instruction is running, and an edge at 530 ps would be unsafe whenever a load is in flight.

#### Worked Example 2: Frequency and CPI together

All three machines run the same program on the same instruction set, so $N = 1000$ for each. Period and frequency are linked by $T = 1 / f$.

| Machine | Period | Frequency | CPI | Time = 1000 × CPI × period |
| --- | --- | --- | --- | --- |
| A (our single-cycle design) | 730 ps | ≈ 1.37 GHz | 1.0 | 730 ns |
| B | 500 ps | 2.0 GHz | 1.8 | 1000 × 1.8 × 500 ps = 900 ns |
| C | 400 ps | 2.5 GHz | 1.2 | 1000 × 1.2 × 400 ps = 480 ns |

CPI above 1 means some instructions need more than one clock cycle. This unit does not design such machines and only uses their CPI. Reading the table:

- B has a higher frequency than A but is **slower**, because its CPI is higher.
- A has the best possible CPI, 1.0, but C **beats it** with a shorter period.
- Neither number alone predicts run time. Only the product does.

#### Faded Step 2: One more machine

> [!question] Your turn  
> Machine D has a 600 ps period and CPI = 1.25. Find its frequency and its run time for the 1000-instruction program, and compare it with machine A.

> [!check]- Answer & Why
>
> - Frequency: $1 / 600\text{ ps} \approx 1.67$ GHz, higher than A's 1.37 GHz.
> - Time: $1000 \times 1.25 \times 600 = 750{,}000$ ps $= 750$ ns.
> - **A wins by 20 ns** despite D's higher frequency. D's per-instruction time is $1.25 \times 600 = 750$ ps, while A's is $1 \times 730 = 730$ ps. Every comparison reduces to the product CPI × period.

#### Misconception 2: "Higher frequency always means a faster program"

Frequency is only one factor, as machines B and D show. A fair comparison uses time $= N \times \text{CPI} \times T$, and it requires the *same program and instruction set* so that $N$ matches.

### Exit Check (Production & Transfer)

> [!question] Question 1 (causal explanation)  
> An engineer notes that `add` needs only 530 ps and proposes running the clock at a 530 ps period "for add-heavy programs." Explain what goes wrong when a `load` arrives. Name the rule from ch03.it04 that is violated.

> [!check]- Answer & Why  
> The load needs 730 ps for its signals to travel through data memory and the register write logic. At 530 ps the clock edge arrives while those signals are still changing. The destination register then violates its **setup time** and captures a half-settled value, so the machine produces wrong results. The period must cover the slowest instruction the machine can run, not the average or the most common one.

> [!question] Question 2 (transfer)  
> A new `mul` instruction is added. It follows the `add` path but uses a multiplier of **400 ps** in place of the 120 ps ALU. In a 1000-instruction program, 2% of the instructions are `mul`. Find the new period and run time. How much slower is the program than the 730 ns baseline, and why do the 980 non-`mul` instructions suffer?

> [!check]- Answer & Why
>
> - `mul` path: $50 + 200 + 100 + 400 + 60 = 810$ ps, longer than the load's 730 ps, so $T = 810$ ps.
> - Run time: $1000 \times 1 \times 810 = 810$ ns. That is 80 ns slower, about 11%.
> - All 1000 instructions pay the longer cycle, even the 980 that never touch the multiplier. One clock serves everyone, so the slowest instruction type sets the cycle even when it is rare.

> [!question] Question 3 (spiral link to ch02.it03)  
> The ALU's 120 ps comes from its adder's slowest carry chain, the critical path you found in ripple-carry addition. A better adder design cuts the ALU to **80 ps**. Using the original memory (200 ps), find the new period and run time. Why does the ALU speedup help every instruction type?

> [!check]- Answer & Why
>
> - New paths: `add` 490, `load` 690, `store` 630, `beq` 430. So $T = 690$ ps and run time is 690 ns. That is 40 ns (about 5.5%) faster.
> - Every row in the Step 2 matrix has an ALU ✓, so all four paths shrink by exactly 40 ps. The same longest-chain reasoning now applies at two levels. The adder's critical path sets the ALU delay, and the ALU delay feeds each instruction's critical path.

### Retention Anchors

**Core primitives**

- Per-instruction critical path = sum of the delays of the parts that instruction uses in series, including the register overhead.
- CPI = total cycles ÷ instructions. It is exactly 1 in a single-cycle machine.
- Time $= N \times \text{CPI} \times T$, with $T = 1 / f$.

**Causal edges**

- State changes only at clock edges, so an instruction that settles early still occupies the whole cycle.
- One clock serves all instructions, so the longest path (here, the load) sets $T$ for everyone.
- A speedup shortens run time only if it shortens the critical path, as the memory and ALU speedups did.
- A rare slow instruction still lengthens the cycle for every instruction, as the `mul` example showed.

**Boundary conditions**

- The delays here are illustrative, with muxes and wires ignored. Real values differ, and the method of summing the series chain and taking the maximum still applies.
- CPI = 1 alone does not mean fast, and high frequency alone does not mean fast. Compare the product.
- The run-time equation compares machines fairly only for the same program and instruction set, so $N$ matches.
- Later chapters attack the waste measured here. This unit only quantifies it.

## Chapter 4 Synthesis: The Single-Cycle Processor

This chapter built one machine from five ideas: a tiny instruction contract, instructions as bits, a datapath, a control truth table, and a cost model for the clock. Use this sheet to see how the ideas depend on each other, to separate the pairs that look alike, and to practise mixing them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["ISA contract<br/>state = PC, registers, memory<br/>instruction = state-before to state-after"]
  B["Load/store rule<br/>arithmetic touches registers only<br/>only lw and sw touch memory"]
  C["Encoding<br/>32-bit word split into fields<br/>sign extension keeps the value"]
  D["Datapath I<br/>fetch at PC, PC+4 adder<br/>register file feeds the ALU"]
  E["Datapath II<br/>address = base + offset<br/>memory read or write, branch mux"]
  F["Clock edge<br/>PC, registers, memory<br/>all update together"]
  G["Control unit<br/>opcode in, control bits out<br/>combinational truth table"]
  H["Critical path<br/>slowest instruction sets T<br/>for every instruction"]
  I["CPI = 1<br/>one instruction per cycle"]
  J["Time = N x CPI x T"]

  A -->|"why values must be loaded first"| B
  A -->|"hardware can only read bits"| C
  B -->|"lw and sw are the memory users"| E
  C -->|"register-number fields address ports"| D
  C -->|"split constant joined then extended"| E
  C -->|"opcode field picks the table row"| G
  G -->|"mux selects and write enables"| D
  G -->|"mux selects and write enables"| E
  D -->|"values settle during the cycle"| F
  E -->|"taken bne overwrites the PC"| F
  F -->|"one instruction per edge-to-edge cycle"| I
  E -->|"lw uses the most parts in series"| H
  F -->|"state changes only at edges"| H
  H --> J
  I --> J
```

How to read the map: the contract (A, B) says what must happen. The encoding (C) turns that into bits. The datapath (D, E) has the parts that do the work. The control unit (G) decides which parts matter for each instruction. The clock (F) forces all of this into one fixed-length cycle, and that cycle length (H) together with CPI (I) gives the run time (J).

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when… | Think of B when… | Failure mode if you swap them |
| --- | --- | --- | --- |
| **Register number** vs **register value** | **Number:** you see a 5-bit field in the instruction word. It addresses a register-file port. | **Value:** you are asking what the ALU adds or what memory stores. | The ALU "adds" 1 + 2 instead of the contents 5 + 7. |
| **PC** vs **instruction** | **PC:** you need the *location* of the next instruction. It is a number. | **Instruction:** you need the 32-bit word fetched *at* that location. | You think the PC holds the instruction and cannot explain fetch. |
| **PC + 4 adder** vs **ALU** | **Adder:** the next sequential address. It is a dedicated adder fed by the PC and 4. | **ALU:** the instruction's own arithmetic, such as `add`, the address calculation, or the `bne` subtraction. | With only the ALU, you cannot compute `x1 + x2` and `PC + 4` in the same cycle. |
| **Before the edge** vs **after the edge** | **Before:** any value read *during* the cycle. It is still the old state. | **After:** the new value that appears once the edge has passed. | The new destination value gets written in the "before" row of a trace. |
| **`lw`** vs **`sw`** | **`lw`:** data flows memory → register, with RegWrite = 1 and MemWrite = 0. | **`sw`:** data flows register → memory, with MemWrite = 1 and RegWrite = **0**. | A load that writes nothing, or a store that corrupts a register. |
| **Effective address** vs **data** | **Address:** `base + offset`. The ALU computes it, and memory uses it to pick a slot. | **Data:** the word stored at that slot, or the register value being stored. | The address gets written into the register, or store data is sent through the ALU. |
| **Branch target** vs **next sequential PC** | **Target:** a *taken* `bne` uses the branch's own PC plus the offset. | **PC + 4:** every other case, including a `bne` that is *not* taken. | Computing the target from PC + 4 lands one instruction off. |
| **Control 0** vs **control X** | **0:** a write enable on an instruction that must not change that state. | **X:** a signal whose value truly cannot matter for that instruction, so the designer may pick. | Marking an enable X "because it's unused" lets a stray write happen. |
| **Sign extension** vs **zero padding** | **Sign extension:** widening a signed constant. Copy the top bit into every new position. | **Zero padding:** only for fields that are genuinely unsigned. | `-8` (`0xFF8`) becomes `+4088`, not `0xFFFFFFF8`. |
| **CPI** vs **clock frequency** | **CPI:** cycles per instruction. It is 1 in this machine. | **Frequency:** cycles per second, so 1 / T. | Judging speed by one number. Only N × CPI × T compares machines fairly. |
| **Critical path** vs **average path** | **Critical path:** the longest chain for any instruction. It sets T for all. | **Average path:** how long a typical instruction actually needs. | Expecting a mostly-`add` program to run on a shorter clock. It does not. |

### Interleaved Practice Set

Try each problem on paper before opening the answer. The problems deliberately mix ideas from different units.

> [!question] **Problem 1: One word, start to finish**  
> The processor fetches the instruction word `0x00652623` from address `0x200`. In this contract, opcode `0100011` means `sw`. Before the instruction runs, `x10 = 4096` and `x6 = 77`.  
> (a) Expand the word to binary and cut it into fields. What are the opcode, the two register numbers, and the constant?  
> (b) What address does the ALU produce, and what does memory hold there afterward?  
> (c) What is the PC afterward?  
> (d) What should RegWrite and MemWrite be, and does the store data pass through the ALU?

> [!check]- Answer & Why  
> **(a)** `0x00652623` = `0000 0000 0110 0101 0010 0110 0010 0011`. Cut by *field widths*, not by hex digits:
>
> - bits 31–25 = `0000000` (upper part of the constant)
> - bits 24–20 = `00110` → **rs2 = x6**
> - bits 19–15 = `01010` → **rs1 = x10**
> - bits 14–12 = `010`
> - bits 11–7 = `01100` (lower part of the constant)
> - bits 6–0 = `0100011` → **opcode = sw**
>
> The constant is split, so **join, then extend**: `0000000` + `01100` = `000000001100` = **12**. Extended to 32 bits it is `0x0000000C`. Bits 11–7 are *not* `rd` here, because a store has no destination register.
>
> **(b)** The ALU adds the *contents* of x10 and the constant: 4096 + 12 = **4108** (`0x100C`). Memory at 4108 now holds **77**, which is the *value* in x6, not the number 6.
>
> **(c)** The PC becomes `0x200 + 4` = **`0x204`**, because nothing overwrites it.
>
> **(d)** **RegWrite = 0** and **MemWrite = 1**. The store data goes straight from the register file to memory's write-data input. The ALU computes only the address.
>
> *Why this matters:* it uses the field-cutting traps, the load/store rule, the datapath path for stores, and the control row together.

> [!question] **Problem 2: Trace a tiny loop**  
> A program sits at these addresses. Before it starts, `x10 = 200`, `memory[200] = 6`, `x4 = 10`, `x5 = 16`, `x3 = 0`, and `PC = 100`.
>
> 
>
```
100: lw  x3, 0(x10)
104: add x4, x4, x3
108: bne x4, x5, -8
```
>
> (a) Give the state (PC, x3, x4) *after* each of the three instructions.  
> (b) For the `bne`, what is the subtraction result, what is Z, and is the branch taken?  
> (c) Now suppose `x5 = 20` instead. What does the `bne` do, and to which address does it send the PC? Show the common wrong answer too.

> [!check]- Answer & Why  
> **(a)**
>
| After instruction | PC | x3 | x4 |
| --- | --- | --- | --- |
| `lw` at 100 | 104 | 6 | 10 |
| `add` at 104 | 108 | 6 | 16 |
| `bne` at 108 | 112 | 6 | 16 |
>
> The `lw` loads the word at address 200 (a *memory → register* move). The `add` uses the already-updated x3 = 6, which is why it gives 16. An earlier instruction has already changed a register.
>
> **(b)** `x4 - x5 = 16 - 16 = 0`, so **Z = 1**. The values are equal, so `bne` is **not taken**. The PC takes the normal path to 112, and x4 stays 16. `bne` changes only the PC.
>
> **(c)** `16 - 20 = -4`, so Z = 0 and the branch is **taken**. The target uses the branch's *own* PC: 108 + (−8) = **100**. The common wrong answer computes from PC + 4: 112 − 8 = 104, which lands one instruction off and skips the `lw`.
>
> *Why this matters:* it blends clock-edge thinking (new values appear only after each edge), the datapath, and the rule that a taken `bne` is the one exception to PC + 4.

> [!question] **Problem 3: The machine that passes one test**  
> A designer builds the control unit. For `sw`, they mark RegWrite as **X**, reasoning that "a store doesn't use a destination register." The built wire ends up always carrying 1. They test with `add x1, x2, x3` and `lw x5, -8(x10)`, and both give correct results.  
> (a) Why did both tests pass?  
> (b) Which instructions expose the fault, and what exactly goes wrong when `0x00652623` (from Problem 1) runs?  
> (c) What should the designer have written, and what kind of test catches it?

> [!check]- Answer & Why  
> **(a)** Both instructions *should* have RegWrite = 1, so a wire stuck at 1 is correct for them. A passing test proves nothing about rows that need the opposite value.
>
> **(b)** Any instruction that must not change a register: **`sw`** and **`bne`**. For `0x00652623`, bits 11–7 are `01100` = 12, which is part of the constant. The register file still reads them as a destination number, so at the clock edge the machine writes *something* into **x12**. What it writes depends on how the other mux was built: the ALU result (4108) or a memory output. The wire is never "disconnected" just because the instruction doesn't use it.
>
> **(c)** RegWrite must be **0** for `sw` and `bne`. "Unused" means the action has to be *blocked*, so it is a real requirement, not an X. To catch the fault, run a `sw` or `bne` and then **check the registers**, not just memory, with x12 holding a value that differs from what the stray write would put there. A test that only checks the stored memory word passes.
>
> *Why this matters:* it ties the control-table rules (0 vs X, one passing test) to instruction encoding (bits 11–7 are not always `rd`) and to the edge-time writes of the datapath.

> [!question] **Problem 4: Whose fault is the slow clock?**  
> These delays are illustrative, and muxes and wires are ignored. Instruction memory is 200 ps, register read is 80 ps, the ALU is 100 ps, data memory is 200 ps, and register/state setup overhead is 20 ps. Each instruction's path uses only the parts it needs, in series, plus the 20 ps overhead. The program has N = 1,000,000 instructions on a single-cycle machine.  
> (a) Find the path for `add`, `lw`, `sw`, and `bne`. What are T, the frequency, and the run time?  
> (b) Upgrade A halves the ALU delay (100 → 50 ps). Upgrade B halves data memory (200 → 100 ps). Which gives the shorter run time, and by what factor?  
> (c) If a program contained no `lw` or `sw` at all, would the clock be faster? Why?

> [!check]- Answer & Why  
> **(a)**
>
> - `add`: 200 + 80 + 100 + 20 = **400 ps**
> - `bne`: 200 + 80 + 100 + 20 = **400 ps** (the branch-target adder runs alongside)
> - `lw`: 200 + 80 + 100 + 200 + 20 = **600 ps**
> - `sw`: 200 + 80 + 100 + 200 + 20 = **600 ps**
>
> The longest path sets T for every instruction, so **T = 600 ps**. The frequency is 1 / 600 ps ≈ **1.67 GHz**. With CPI = 1, time = 1,000,000 × 1 × 600 ps = **600 µs**.
>
> **(b)** Upgrade A: `lw` and `sw` drop to 550 ps, so T = 550 ps and time = **550 µs**, a 600/550 ≈ **1.09×** speedup. Upgrade B: `lw` and `sw` drop to 500 ps, `add` and `bne` stay at 400 ps, so T = 500 ps and time = **500 µs**, a **1.2×** speedup. **B wins**, because it removes more time from the critical path. Both help only because they sit on that path.
>
> **(c)** **No.** The clock is set by the *hardware design*, which must handle every instruction it supports. The chip cannot know the program has no loads. Also, `add` still occupies a full 600 ps cycle even though its own logic settles at 400 ps, because state changes only at clock edges.
>
> *Why this matters:* it uses the critical-path rule, CPI = 1, the run-time equation, and the datapath's series chains. It shows that CPI = 1 alone does not make a machine fast.

### Novel Transfer Challenge

> [!question] **The indexed load**  
> A designer proposes a new instruction, `lwx x5, x10, x11`. It computes the address `x10 + x11` (the *sum of two register contents*), loads the word at that address, and puts it in x5. There is no constant in the instruction. The PC then advances normally.  
> Before it runs, `x10 = 1000`, `x11 = 24`, and `memory[1024] = 99`.  
> (a) Give the state change this instruction makes, in the contract's "state-before to state-after" style.  
> (b) Which existing datapath parts does it reuse, and does it need a new adder or memory port?  
> (c) Describe its control row in plain words: which of RegWrite, MemWrite, the ALU's second input, and the writeback source are set, and which signal can be X?  
> (d) Does it change the clock period from Problem 4? Does the load/store rule still hold?  
> (e) The control unit is already built with simplified gates. Why must the designer recheck every gate after adding this opcode?

> [!check]- Answer & Why  
> **(a)** Registers: x5 becomes **99**. The PC becomes PC + 4. Memory is unchanged, and x10 and x11 are unchanged. The ALU adds the *contents* 1000 + 24 = 1024, which is the address, not the register numbers 10 and 11. The word at 1024 (99) goes into x5.
>
> **(b)** No new hardware is needed. The ALU's two inputs both come from the register file, exactly as in `add`. The ALU output goes to the data-memory address input, exactly as in `lw`. The memory read data goes back to the register file, exactly as in `lw`. The PC + 4 adder is used as usual. The only difference from `lw` is where the ALU's second input comes from: a register, not a constant.
>
> **(c)** RegWrite = **1**. MemWrite = **0**, a firm 0 because this instruction must not change memory. The ALU's second input is set to **register contents** (as in `add`). The writeback source is set to **memory data** (as in `lw`). The ALU operation is **add**. The immediate-format selection is **X**, because there is no constant and nothing downstream looks at it, though the wire still carries some 0 or 1. The branch signal must be **0**, so the PC takes PC + 4. The row is a new combination of signals already used by other instructions.
>
> **(d)** The path is instruction memory + register read + ALU + data memory + register write overhead = 200 + 80 + 100 + 200 + 20 = **600 ps**, the same as `lw`. T does not change, and CPI stays 1. The load/store rule still holds: arithmetic (the address sum) is done by the ALU on register values, and only a memory-touching instruction (this one is another loader) reaches memory.
>
> **(e)** The new opcode used to be an input combination the designer could treat as a don't-care (X) when simplifying gates. Now it is a real row with required outputs. Any gate that was simplified using that don't-care may now give a wrong value for `lwx`, or may even change the outputs of existing instructions. One new row means rechecking all columns, not just adding one.
>
> *Synthesis:* this uses decoding the register fields, the datapath from both halves of the chapter, the truth-table rules about 0 vs X and added opcodes, and the critical-path calculation, all on an instruction the chapter never showed.


# Pipelining, Data Hazards, and Forwarding

## Five Stages and Pipeline Registers

## Five Stages and Pipeline Registers

### Advance Organizer

You have built a **single-cycle** processor: each instruction does all its work in one clock period. From ch04.it06, the period must fit the slowest instruction's whole path, so time = instructions × 1 CPI × period.

The problem is that most of the hardware sits idle most of the time. While data memory is working, the instruction memory finished long ago and is waiting.

**Pipelining** cuts the work into steps and lets different instructions occupy different steps at the same moment. This unit covers the steps, what separates them, and what they cost.

> [!question] Entry Prediction  
> These are illustrative logic delays for the slowest instruction, a load (`lw`), which reads a value from memory into a register.
>
| Work | Delay |
| --- | --- |
| Fetch the instruction | 200 ps |
| Decode and read registers | 100 ps |
| ALU | 200 ps |
| Data memory | 200 ps |
| Write the register | 100 ps |
| **Total** | **800 ps** |
>
> You cut this into 5 steps and put a register between neighbouring steps.
>
> 1. Does **one** instruction now finish sooner, later, or at the same time?
> 2. For a very long program, is the machine exactly 5 times faster, more, or less?
>
> Write down both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Later.** It still has to do all the work, and it now also waits for the slowest step's time slot at every step.
> 2. **Less than 5 times.** The steps take unequal times, and each added register costs delay. With the numbers used below, the result is about 3.4 times.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A laundry line

You have a washer (30 min), a dryer (40 min) and a folding table (20 min).

- **One load at a time:** each load takes 30 + 40 + 20 = 90 min. Four loads take 360 min.
- **As a line:** when the dryer starts on load A, the washer starts on load B.

To keep the line orderly, everything moves forward **together**, once every 40 minutes. It cannot move faster, because the dryer needs 40.

| Load | Finishes at |
| --- | --- |
| A | 120 min (three turns of 40) |
| B | 160 min |
| C | 200 min |
| D | 240 min |

Notice three things:

- Load A took 120 minutes, which is **longer** than 90.
- After A, a load finishes every 40 minutes.
- Four loads took 240 minutes instead of 360. That is 1.5 times faster, even though there are 3 stations.

Two words name what you just saw:

- **Latency** is the time for *one* item to get from start to finish (120 min here).
- **Throughput** is how many items finish per unit of time (in the steady line, one per 40 min).

A line can make latency worse while making throughput better.

#### Step 2: The processor's five stations

Each station in the processor is called a **stage**. A processor organised as a line of stages is a **pipeline**.

| Stage | Name | Work done |
| --- | --- | --- |
| **IF** | Instruction Fetch | Read the instruction at the program counter (PC); compute PC + 4 |
| **ID** | Instruction Decode | Work out the control signals; read registers; sign-extend the immediate |
| **EX** | Execute | The ALU computes a result or an address |
| **MEM** | Memory access | Read or write data memory |
| **WB** | Write Back | Write a result into the register file |

A **pipeline register** is a multi-bit register placed between two neighbouring stages. At each clock edge it captures what the stage on its left just produced, and it holds that steady while the stage on its right works. It is named after the two stages it separates.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 250" role="img" aria-label="Five-stage pipeline datapath (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor" width="100%">  
 <title>Five stages and four pipeline registers (svg_diagram)</title>  
 <text x="10" y="18" font-weight="bold">Five stages, four pipeline registers (svg_diagram)</text>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <rect x="10" y="70" width="100" height="80" />  
 <rect x="160" y="70" width="110" height="80" />  
 <rect x="320" y="70" width="96" height="80" />  
 <rect x="466" y="70" width="110" height="80" />  
 <rect x="626" y="70" width="100" height="80" />  
 <path d="M110 110 H127 M142 110 H159 M270 110 H287 M302 110 H319 M416 110 H433 M448 110 H465 M576 110 H593 M608 110 H625" marker-end="url(#pl-arrow)" />  
 <path d="M110 110 H127" marker-end="url(#pl-arrow)" />  
 <path d="M270 110 H287" marker-end="url(#pl-arrow)" />  
 <path d="M416 110 H433" marker-end="url(#pl-arrow)" />  
 <path d="M576 110 H593" marker-end="url(#pl-arrow)" />  
 <path d="M142 110 H159" marker-end="url(#pl-arrow)" />  
 <path d="M302 110 H319" marker-end="url(#pl-arrow)" />  
 <path d="M448 110 H465" marker-end="url(#pl-arrow)" />  
 <path d="M676 150 V195 H215 V152" marker-end="url(#pl-arrow)" />  
 </g>  
 <g fill="`#4a90d9`">  
 <rect x="128" y="55" width="14" height="110" />  
 <rect x="288" y="55" width="14" height="110" />  
 <rect x="434" y="55" width="14" height="110" />  
 <rect x="594" y="55" width="14" height="110" />  
 </g>  
 <path d="M129 165 L135 156 L141 165 M289 165 L295 156 L301 165 M435 165 L441 156 L447 165 M595 165 L601 156 L607 165" fill="none" stroke="`#ffffff`" stroke-width="1.5" />  
 <g text-anchor="middle" font-size="12">  
 <text x="135" y="46">IF/ID</text>  
 <text x="295" y="46">ID/EX</text>  
 <text x="441" y="46">EX/MEM</text>  
 <text x="601" y="46">MEM/WB</text>  
 </g>  
 <g text-anchor="middle">  
 <text x="60" y="92" font-weight="bold">IF</text><text x="60" y="110">instruction</text><text x="60" y="126">memory</text><text x="60" y="142">PC + 4</text>  
 <text x="215" y="92" font-weight="bold">ID</text><text x="215" y="114">decode,</text><text x="215" y="132">read registers</text>  
 <text x="368" y="92" font-weight="bold">EX</text><text x="368" y="122">ALU</text>  
 <text x="521" y="92" font-weight="bold">MEM</text><text x="521" y="114">data</text><text x="521" y="132">memory</text>  
 <text x="676" y="92" font-weight="bold">WB</text><text x="676" y="114">choose</text><text x="676" y="132">write value</text>  
 <text x="445" y="214">write-back: value and destination register number, both from MEM/WB</text>  
 <text x="370" y="240" font-size="12">One shared clock edge updates the PC and all four pipeline registers together.</text>  
 </g>  
</svg>

All five stages work during the same clock period, so each needs its own hardware. That is why instruction memory and data memory are drawn separately, and why IF has its own adder for PC + 4 instead of borrowing the ALU.

#### Step 3: Worked Example, following one load

Take `lw r1, 8(r2)`, meaning r1 ← memory[r2 + 8]. It sits at address 100, with r2 = 1000, memory[1008] = 77, and r1 currently 5.

| Period | Stage | Work | Captured at the end of the period | Why it must be saved |
| --- | --- | --- | --- | --- |
| 1 | IF | Fetch from address 100; PC becomes 104 | **IF/ID:** the instruction bits | IF will fetch a different instruction next period |
| 2 | ID | Read r2 = 1000; extend the 8 | **ID/EX:** 1000, 8, destination number 1, control signals | IF/ID is about to be overwritten by the next instruction |
| 3 | EX | 1000 + 8 = 1008 | **EX/MEM:** 1008, destination 1, remaining controls | MEM needs the address; WB still needs the destination |
| 4 | MEM | Read memory[1008] = 77 | **MEM/WB:** 77, destination 1, "write a register", "use memory data" | WB happens one period later |
| 5 | WB | Write 77 into register 1 | Register file: r1 changes from 5 to **77** | The instruction is complete |

The destination number 1 is read from the instruction in period 2 but **not used until period 5**. It has to ride along through three pipeline registers.

#### Step 4: What every pipeline register carries

Now generalise to the three instructions in this unit: `lw`; `add` (add two registers into a third); and `sw` (store a register's value into memory).

| Register | Data it carries | Control signals it still carries |
| --- | --- | --- |
| IF/ID | The instruction | None yet (decoding has not happened) |
| ID/EX | Two register values, extended immediate, destination number | For EX, MEM and WB |
| EX/MEM | ALU result, value to be stored, destination number | For MEM and WB |
| MEM/WB | Memory data, ALU result, destination number | For WB |

Designs that need the PC value in a later stage carry it too. These three instructions do not.

> **Invariant rule:** everything a later stage will need about an instruction must travel with that instruction, one pipeline register per clock edge.

#### Step 5: The new clock period

From ch03.it04, a path between registers needs

$$
T \ge t_{\text{clock-to-output}} + t_{\text{logic}} + t_{\text{setup}}
$$

Use clock-to-output = 30 ps and setup = 20 ps, for **50 ps of register overhead**.

**Single-cycle:** all the logic lies on one path.

$$
T_{\text{single}} = 30 + 800 + 20 = 850 \text{ ps}
$$

**Pipelined:** there are five shorter paths, but one clock serves them all, so the **slowest stage** sets the period.

$$
T_{\text{pipe}} = \max(200, 100, 200, 200, 100) + 50 = 250 \text{ ps}
$$

ID and WB need only 100 ps of logic, yet each is given the same 250 ps period.

#### Step 6: Worked Example, time for N instructions

1. **Latency of one instruction.** It passes through 5 stages at one period each: 5 × 250 = **1250 ps**.
2. **Count the periods.** The first instruction needs 5. Each of the other N − 1 finishes one period after the one ahead of it. The total is 5 + (N − 1) = **N + 4**.
3. **Multiply by the period.** Time = (N + 4) × 250 ps.
4. **Compare.**

| N | Single-cycle: N × 850 ps | Pipelined: (N + 4) × 250 ps | Speedup (single ÷ pipelined) |
| --- | --- | --- | --- |
| 1 | 850 ps | 1,250 ps | 0.68 (slower) |
| 1,000 | 850,000 ps | 251,000 ps | 3.39 |
| Very large | N × 850 ps | about N × 250 ps | approaches 3.4 |

In throughput terms, the single-cycle machine finishes one instruction per 850 ps. A long run on the pipeline finishes one per 250 ps.

For a pipeline with $k$ stages, the time is $(N + k - 1) \times T_{\text{pipe}}$.

#### Faded Example

> [!question] Complete the calculation  
> Stage logic delays are IF 250, ID 150, EX 200, MEM 300 and WB 100 ps. Register overhead is 40 ps. N = 500.
>
> - Given: $T_{\text{single}}$ = (250 + 150 + 200 + 300 + 100) + 40 = 1040 ps
> - Given: the slowest stage is MEM, at 300 ps
> - You: $T_{\text{pipe}}$ = ____
> - You: latency of one instruction = ____
> - You: pipelined time for 500 instructions = ____
> - You: speedup = ____

> [!check]- Answer & Why
>
> - $T_{\text{pipe}}$ = 300 + 40 = **340 ps**, because the clock must fit the slowest stage plus one register's overhead.
> - Latency = 5 × 340 = **1700 ps**, because every instruction spends a full period in all five stages.
> - Time = (500 + 4) × 340 = **171,360 ps** (171.36 ns).
> - Speedup = (500 × 1040) ÷ 171,360 = 520,000 ÷ 171,360 ≈ **3.03**.

### First-Principles Mechanism & Misconceptions

#### Why the registers are necessary

A stage is combinational logic: its outputs follow its current inputs. If IF were wired straight into ID, then as soon as IF began fetching the next instruction, ID's inputs would change before it had finished with the current one. The pipeline register holds ID's inputs still for a whole period.

Here is one single clock period in a busy pipeline:

| Stage | Instruction inside it right now |
| --- | --- |
| IF | `add r11, r12, r13` |
| ID | `add r8, r9, r10` |
| EX | `sw r6, 12(r7)` |
| MEM | `add r3, r4, r5` |
| WB | `lw r1, 8(r2)` |

Five instructions are present, and each stage must act on **its own** instruction. So WB takes the destination number 1 from MEM/WB. The instruction bits in IF/ID now belong to a different instruction.

#### Who does nothing where

| Instruction | IF | ID | EX | MEM | WB |
| --- | --- | --- | --- | --- | --- |
| `lw` | fetch | read base register | address | **read** | **write register** |
| `add` | fetch | read two registers | sum | passes through | **write register** |
| `sw` | fetch | read base and value | address | **write** | passes through |

An instruction never skips a stage. It passes through with that stage's write signals off, so instructions keep moving in order, one stage per edge.

#### Misconception 1: "Pipelining makes a single instruction finish sooner"

> [!question] Predict  
> `add` does not use data memory, so its useful logic is only 200 + 100 + 200 + 100 = 600 ps. How long does one `add` take from start to finish in the 250 ps pipeline?

> [!check]- Answer & Why  
> **Refute:** it takes **1250 ps**, not 600 ps, and longer than the 850 ps of the single-cycle machine. It still spends a period in MEM, and every period is 250 ps however little work the stage does.
>
> **Repair:** pipelining raises **throughput**. It usually makes each instruction's **latency** worse. The gain comes from overlapping many instructions.

#### Misconception 2: "Five stages give exactly a 5x speedup"

> [!question] Predict  
> Suppose the registers cost 0 ps. Using the stage delays 200, 100, 200, 200, 100, is the long-run speedup now 5?

> [!check]- Answer & Why  
> **Refute:** no. $T_{\text{single}}$ = 800 and $T_{\text{pipe}}$ = 200, so the speedup is **4**. The 100 ps stages waste half of each period.
>
> **Repair:** a speedup of 5 needs all of the following.
>
| Condition | $T_{\text{pipe}}$ | Long-run speedup |
| --- | --- | --- |
| Equal stages (160 ps), free registers | 160 ps | 800 ÷ 160 = **5** |
| Unequal stages, free registers | 200 ps | 800 ÷ 200 = **4** |
| Unequal stages, 50 ps overhead | 250 ps | 850 ÷ 250 = **3.4** |
>
> A short program loses even more, because of the 4 extra periods in N + 4. At N = 10 the speedup is 8500 ÷ 3500 ≈ 2.4.

#### Boundary conditions

- **This timing model assumes** a new instruction can enter on every clock edge and none ever has to wait. Real programs can break this assumption, and later units in this chapter examine how. Until then, treat (N + 4) periods as the best case.
- **More stages give shrinking returns.** Even with perfectly equal splitting, 10 stages give 850 ÷ (80 + 50) ≈ 6.5, and 20 stages give 850 ÷ (40 + 50) ≈ 9.4. The 50 ps overhead never shrinks, so the long-run speedup here stays below 850 ÷ 50 = 17.
- **Speeding up a stage that is not the slowest** leaves the pipeline's clock unchanged. Cutting ID from 100 to 50 ps keeps $T_{\text{pipe}}$ at 250 ps.

### Contrasting Cases

All three pipelines below contain the same 800 ps of logic, with 50 ps overhead per register. Only the split differs.

| Case | Stage delays (ps) | $T_{\text{pipe}}$ | Latency | Long-run speedup |
| --- | --- | --- | --- | --- |
| A: balanced | 160, 160, 160, 160, 160 | 210 ps | 1050 ps | 4.05 |
| B: our table | 200, 100, 200, 200, 100 | 250 ps | 1250 ps | 3.4 |
| C: lopsided | 100, 100, 100, 400, 100 | 450 ps | 2250 ps | 1.89 |

All three have five stages. The slowest stage decides how much you gain.

**Non-example: five steps, no overlap.** Keep the four registers, but admit a new instruction only after the previous one has left WB. Each instruction takes 1250 ps and nothing overlaps, so 1000 instructions take 1,250,000 ps. That is **slower** than the single-cycle machine's 850,000 ps. Cutting the work into stages is not enough; the gain comes from keeping the stages filled.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the four pipeline registers in order. For `sw r6, 12(r7)`, state what each one must hold that matters to this instruction.

> [!check]- Answer & Why
>
> - **IF/ID:** the instruction bits, because decoding happens in the next period.
> - **ID/EX:** the value of r7 (base), the value of r6 (to be stored), the extended 12, and the control signals.
> - **EX/MEM:** the address r7 + 12, the value of r6, and the signal to write memory. The r6 value is not used in EX, but it must pass through to reach MEM.
> - **MEM/WB:** nothing useful beyond the control signal saying **do not write a register**. A store produces no register result.

> [!question] 2. Discrimination  
> A designer removes the destination number from ID/EX, EX/MEM and MEM/WB. Instead, the register file takes it directly from the instruction bits in IF/ID. In the five-instruction snapshot above, what goes wrong as `lw r1, 8(r2)` writes back?

> [!check]- Answer & Why  
> The loaded value is written into **r8**, not r1. IF/ID currently holds `add r8, r9, r10`, the instruction three places behind the load. Register r1 keeps its old value and r8 is corrupted. The destination number must travel with the instruction that owns it.

> [!question] 3. Novel transfer  
> An image-filter circuit (not a processor) has 4 stages with logic delays of 3, 7, 4 and 2 ns. Register overhead is 0.5 ns. It processes 100 pixels.
>
> 1. Find the pipelined period, the latency and the total time.
> 2. Find the speedup over an unpipelined version.
> 3. You can split the 7 ns stage into two stages of 3.5 ns. Find the new period, latency and total time.

> [!check]- Answer & Why
>
> 1. Period = 7 + 0.5 = **7.5 ns**. Latency = 4 × 7.5 = **30 ns**. Time = (100 + 3) × 7.5 = **772.5 ns**. With 4 stages the formula is N + 3.
> 2. Unpipelined time = 100 × (16 + 0.5) = 1650 ns, so the speedup is 1650 ÷ 772.5 ≈ **2.14**.
> 3. The slowest stage is now the **4 ns** one, so the period is **4.5 ns**, not 4.0. Latency = 5 × 4.5 = **22.5 ns**. Time = 104 × 4.5 = **468 ns**.
>
> Latency improved compared with the 4-stage pipeline because the stages are better balanced. It is still worse than the unpipelined 16.5 ns.

> [!question] 4. Spiral link (ch03.it04 and ch04.it06)  
> In the main example (clock-to-output 30 ps, setup 20 ps), a new ALU raises EX logic from 200 to 215 ps. Find both clock periods and both times for 1000 instructions.

> [!check]- Answer & Why
>
> - **Pipelined:** EX is now the slowest stage, so $T$ = 30 + 215 + 20 = **265 ps**. Time = 1004 × 265 = **266,060 ps**.
> - **Single-cycle:** the whole path grows by 15 ps, so $T$ = **865 ps**. Time = **865,000 ps**.
>
> The same 15 ps costs the pipeline 6% in clock period but the single-cycle machine under 2%, because the pipeline's period is much shorter.

### Retention Anchors

- **Stages:** IF → ID → EX → MEM → WB.
- **Pipeline registers:** IF/ID, ID/EX, EX/MEM, MEM/WB. Each carries what later stages still need: data, destination number and control signals.
- **Period:** slowest stage logic + register overhead.
- **Latency:** stages × period.
- **Time for N instructions (no waiting):** (N + stages − 1) × period.
- **Causal chain:** shorter paths → shorter clock period → higher throughput.
- **Refuted:** "one instruction finishes sooner". Its latency usually gets worse.
- **Refuted:** "5 stages means 5 times faster". Unequal stages, register overhead and the initial filling periods all reduce the gain.

## Drawing Pipeline Diagrams

## Drawing Pipeline Diagrams

### Advance Organizer

**Goal.** Given a short list of instructions, you will draw which stage each one occupies in every clock cycle, name what every stage holds in any cycle, and spot two instructions that need the same hardware at once.

**What you need from before (ch05.it01).** A five-stage pipeline splits each instruction into five one-cycle steps, with **pipeline registers** between the steps to hold each instruction's information as it moves along.

| Stage | What happens | Hardware used |
| --- | --- | --- |
| IF (instruction fetch) | Read the instruction and compute PC + 4 | Instruction memory, a small adder |
| ID (instruction decode) | Decode it and read registers | Register-file read ports |
| EX (execute) | Calculate a result or an address | ALU |
| MEM (memory) | A load reads data, a store writes data, others do nothing | Data memory |
| WB (write back) | Write a result into a register | Register-file write port |

**Notation used here.** `ADD R2, R3, R4` puts R3 + R4 into R2. `LOAD R1, 0(R10)` copies the data at address R10 + 0 into R1. `STORE R7, 0(R10)` copies R7 into memory at that address.

**When this procedure applies.** For now, the instructions must be **independent** (none uses a value that another one in the list produces), none may change which instruction comes next, and every memory access must take one cycle.

> [!question] Entry Prediction  
> Four independent instructions each pass through five one-cycle stages. Write down your guesses:
>
> 1. How many cycles pass from the first fetch to the last write back?
> 2. During cycle 4, how many instructions are being worked on?

> [!check]- Answer & Why  
> **8 cycles, and 4 instructions.**
>
> The tempting answer is $4 \times 5 = 20$ cycles with one instruction at a time. That would leave four of the five stages idle in every cycle. A pipeline starts the next instruction as soon as IF is free, which is one cycle later.

### Conceptual Why + Worked Example

#### Why the chart looks like a staircase

Each stage has its own hardware. At each clock edge, every instruction's information is saved into the next pipeline register, so it moves one stage along. That frees IF, and the next instruction enters.

An **instruction-by-cycle chart** records this movement:

- Each **row** is one instruction, in program order (the order they are listed).
- Each **column** is one clock cycle.
- Each **cell** names the stage that instruction is in during that cycle.

This is the state and trace table idea from ch00.it05 applied to a processor: each column is a snapshot of where everything is between two clock edges.

#### Worked example: four instructions, eight cycles

```
I1: LOAD R1, 0(R10)
I2: ADD  R2, R3, R4
I3: SUB  R5, R6, R7
I4: AND  R8, R9, R11
```

Assume nothing comes before or after these four.

**Step 1. Check that the rules apply.** Each instruction writes a different register (R1, R2, R5, R8), and none of those registers is read by any of the four. No instruction changes the order. They qualify.

**Step 2. Size the grid.** The first instruction needs 5 cycles. Each of the other 3 finishes 1 cycle after the one before it. So there are $5 + 3 = 8$ columns. For $n$ instructions, that is $n + 4$.

**Step 3. Fill the first row.** I1 starts in cycle 1 and moves one stage per cycle.

**Step 4. Shift each later row one column right.** IF can take only one instruction per cycle, so I2 starts in cycle 2, I3 in cycle 3, and I4 in cycle 4.

| Instr. | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I1 `LOAD` | IF | ID | EX | MEM | WB |  |  |  |
| I2 `ADD` |  | IF | ID | EX | MEM | WB |  |  |
| I3 `SUB` |  |  | IF | ID | EX | MEM | WB |  |
| I4 `AND` |  |  |  | IF | ID | EX | MEM | WB |

**Step 5. Read down a column to name each stage's occupant.** The same facts, rearranged with one row per cycle:

| Cycle | IF | ID | EX | MEM | WB |
| --- | --- | --- | --- | --- | --- |
| 1 | I1 | – | – | – | – |
| 2 | I2 | I1 | – | – | – |
| 3 | I3 | I2 | I1 | – | – |
| **4** | **I4** | **I3** | **I2** | **I1** | – |
| 5 | – | I4 | I3 | I2 | I1 |
| 6 | – | – | I4 | I3 | I2 |
| 7 | – | – | – | I4 | I3 |
| 8 | – | – | – | – | I4 |

You can also compute any cell. Number the stages 1 (IF) through 5 (WB). In cycle $c$, instruction number $i$ is in stage number $c - i + 1$. If that result is below 1 or above 5, the instruction has not started or has already left. For I2 in cycle 4: $4 - 2 + 1 = 3$, which is EX.

#### Misconception 1: "Only one instruction is worked on in any cycle"

Cycle 4 shows otherwise. I1 is reading data, I2 is using the ALU, I3 is reading registers, and I4 is being fetched, all at once. Each still takes 5 cycles from start to end (its **latency**). What improves is how often one finishes (**throughput**).

#### Misconception 2: "An ADD skips MEM, so it finishes sooner"

> [!question] Predict the collision  
> Suppose I2, the `ADD`, jumped from EX straight to WB. The register file has one write port. In which cycle would I2 write, and what else happens in that cycle?

> [!check]- Answer & Why  
> I2 would run IF, ID, EX, WB in cycles 2, 3, 4, 5. I1, the `LOAD`, also writes back in **cycle 5**. Two instructions would need the single write port at once.
>
> So in this design an `ADD` **passes through MEM**. It does not touch data memory there. Its result simply waits in a pipeline register and moves on at the next clock edge. Every instruction uses the same five columns, which keeps write backs one per cycle.

#### Ideal CPI after filling

In cycles 1 to 4 nothing has finished yet. The pipeline is **filling**. From cycle 5 on, one instruction finishes every cycle for as long as instructions keep arriving.

CPI (cycles per instruction) for the whole run is total cycles divided by instruction count:

$$
\text{CPI} = \frac{n + 4}{n}
$$

| Instructions $n$ | Total cycles | CPI |
| --- | --- | --- |
| 1 | 5 | 5 |
| 4 | 8 | 2 |
| 100 | 104 | 1.04 |
| 1000 | 1004 | 1.004 |

The 4 extra cycles are paid once, so their share shrinks as the program grows. The **ideal CPI after filling** is therefore **1**: one completion per cycle, even though each instruction still spends 5 cycles inside.

With a 200 ps clock period, 1000 instructions take $1004 \times 200 \text{ ps} = 200{,}800 \text{ ps} = 200.8 \text{ ns}$.

#### Structural hazard: two users, one piece of hardware

A **hazard** is a situation that stops the pipeline from running the way the ideal chart is drawn. A **structural hazard** happens when two instructions need the same hardware in the same cycle and that hardware cannot serve both.

So far we have assumed separate instruction and data memories. Now suppose there is only **one memory with one port**, meaning one access per cycle. IF needs it to read an instruction, and a load or store in MEM needs it for data.

```mermaid
flowchart LR
    A["I4 in IF, cycle 4<br/>wants to read an instruction"] -->|request 1| M[("Single memory<br/>one access per cycle")]
    B["I1 LOAD in MEM, cycle 4<br/>wants to read data"] -->|request 2| M
    M --> C["Conflict: only one request<br/>can be served"]
```

To find these conflicts, check each column for **both** of these:

1. The instruction in MEM is a `LOAD` or `STORE`.
2. Some instruction is in IF.

In the example, only cycle 4 meets both. The chart as drawn cannot be carried out on that hardware. Giving instructions and data separate memories removes this conflict.

Sharing a unit is not automatically a conflict. In cycle 5, I1 writes the register file while I4 reads it in ID. The register file has separate read and write ports, so both can proceed.

### Faded Example

```
J1: ADD   R1, R2, R3
J2: LOAD  R4, 8(R10)
J3: SUB   R5, R6, R7
J4: STORE R8, 4(R11)
J5: OR    R9, R12, R13
```

These are independent, and nothing follows J5.

> [!question] Complete the missing steps
>
| Instr. | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| J1 `ADD` | IF | ID | EX | MEM | WB |  |  |  |  |
| J2 `LOAD` |  | IF | ID | EX | MEM | WB |  |  |  |
| J3 `SUB` |  |  | IF | ? | ? | ? | ? |  |  |
| J4 `STORE` |  |  |  |  |  |  |  |  |  |
| J5 `OR` |  |  |  |  |  |  |  |  |  |
>
> 1. Fill in the rows for J3, J4, and J5.
> 2. Name the occupant of all five stages in cycle 5.
> 3. With one shared memory, check cycles 4, 5, and 7. Which have a conflict?
> 4. What is the CPI for these five instructions?

> [!check]- Answer & Why  
> **1. The staircase continues, one column per instruction.**
>
| Instr. | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| J3 `SUB` |  |  | IF | ID | EX | MEM | WB |  |  |
| J4 `STORE` |  |  |  | IF | ID | EX | MEM | WB |  |
| J5 `OR` |  |  |  |  | IF | ID | EX | MEM | WB |
>
> J4 still occupies WB in cycle 8, although a store writes no register.
>
> **2.** IF = J5, ID = J4, EX = J3, MEM = J2, WB = J1. All five stages are busy, which needs at least five instructions.
>
> **3. Only cycle 5 has a conflict.**
>
> - Cycle 4: J1 is in MEM, but an `ADD` makes no data access. J4's fetch is the only request.
> - Cycle 5: J2 is a `LOAD` in MEM while J5 is in IF. Two requests.
> - Cycle 7: J4 is a `STORE` in MEM, but no instruction is left to fetch. One request.
>
> **4.** $9 / 5 = 1.8$. It is above 1 because the 4 filling cycles are spread over only five instructions.

### Boundary Conditions & Failure Modes

The simple staircase is a model with conditions. Check them before drawing.

| Assumption | What goes wrong without it |
| --- | --- |
| Instructions are independent | An instruction may need a value that is not ready in its register when ID reads it. A correct-looking staircase can then give wrong results. This is the next unit. |
| No instruction changes the order | With a branch, you may not know which instruction belongs in the next row when it is time to fetch it. |
| Every memory access takes one cycle | A slower access does not fit in one column, so "one stage per cycle" no longer holds. |
| No two stages fight over hardware | The chart shows a plan that the hardware cannot carry out. |

Also keep two numbers apart. **CPI near 1** describes how often instructions finish in a long run. It does not mean an instruction takes 1 cycle. It is also the ideal for this design, which starts at most one instruction per cycle, and real programs can do worse.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on paper.

> [!question] Unassisted problem
>
> 
>
```
K1: SUB   R1, R2, R3
K2: ADD   R4, R5, R6
K3: STORE R7, 0(R10)
K4: AND   R8, R9, R11
K5: LOAD  R12, 4(R13)
K6: OR    R14, R15, R16
```
>
> The instructions are independent, nothing follows K6, and the clock period is 200 ps.
>
> 1. Draw the instruction-by-cycle chart.
> 2. Name the occupant of every stage in cycle 6.
> 3. With one shared, single-port memory, in which cycles is there a conflict?
> 4. Using separate memories, find the total cycles, CPI, and run time.

> [!check]- Answer & Why  
> **1.** There are $6 + 4 = 10$ columns.
>
| Instr. | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 | C10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| K1 | IF | ID | EX | MEM | WB |  |  |  |  |  |
| K2 |  | IF | ID | EX | MEM | WB |  |  |  |  |
| K3 |  |  | IF | ID | EX | MEM | WB |  |  |  |
| K4 |  |  |  | IF | ID | EX | MEM | WB |  |  |
| K5 |  |  |  |  | IF | ID | EX | MEM | WB |  |
| K6 |  |  |  |  |  | IF | ID | EX | MEM | WB |
>
> **2.** IF = K6, ID = K5, EX = K4, MEM = K3, WB = K2. K1 has already left.
>
> **3. Cycle 6 only.** The `STORE` K3 is in MEM while K6 is fetched. The `LOAD` K5 is in MEM in cycle 8, but nothing is being fetched then. A store counts because writing is also a memory access.
>
> **4.** 10 cycles, $\text{CPI} = 10/6 \approx 1.67$, and time $= 10 \times 200 \text{ ps} = 2000 \text{ ps} = 2 \text{ ns}$.

> [!question] Transfer: a cheaper design  
> To save hardware, a designer removes the small PC + 4 adder and makes IF use the **ALU** for that addition. The memories stay separate. The ALU can do one operation per cycle.
>
> For the same six instructions, which cycles now have a structural hazard? Is this more or less serious than the shared memory?

> [!check]- Answer & Why  
> **Cycles 3, 4, 5, and 6.**
>
> IF now needs the ALU in cycles 1 to 6. EX is occupied in cycles 3 to 8, and all six instructions use the ALU there: for arithmetic, logic, or an address. The two ranges overlap in cycles 3 to 6.
>
> It is **more serious**. A shared memory causes trouble only when a load or store reaches MEM while something is being fetched. A shared ALU causes trouble whenever these ALU-using instructions overlap with later fetches, which in a long run of them is nearly every cycle. A small extra adder is a sensible price to avoid that.
>
> The method carries over: list what each stage uses, then look for two users of one unit in the same column.

### Retention Anchors

**Decision triggers**

- "Which stage is instruction $i$ in during cycle $c$?" Compute $c - i + 1$ and read it as 1 = IF through 5 = WB.
- "What is in the processor right now?" Read **down** one column.
- "Can the hardware do this?" Look in each column for two users of one unit.

**Invariants of the ideal five-stage chart**

- Each row is IF, ID, EX, MEM, WB with no skips.
- Each row starts one column after the row above it.
- A stage holds at most one instruction per cycle.
- $n$ instructions take $n + 4$ cycles.

**Error traps**

- Drawing one instruction to completion before starting the next.
- Dropping MEM for an `ADD`, or WB for a `STORE`.
- Calling it a memory conflict when the instruction in MEM is not a load or store, or when nothing is in IF.
- Quoting CPI = 1 for a very short program, or reading it as a 1-cycle latency.
- Drawing the plain staircase without first checking its assumptions.

## Data Hazards: Reading Before the Write Lands

## Data Hazards: Reading Before the Write Lands

### Advance Organizer

**Position:** Chapter 5 of 9, unit 32 of 55: the first time overlapping instructions can interfere through the **values** they pass to each other.

**Prerequisite refresher (ch05.it02):** a pipeline diagram has one row per instruction and one column per clock cycle, and each cell names the stage (IF, ID, EX, MEM, WB) that the instruction occupies.

**Link back to ch03.it03:** the register file returns whatever is stored *at the moment of the read*. It has no record that a newer value is still on its way.

**Problem solved:** given a short instruction sequence, determine which instructions would read a register too early, and how many cycles each must wait.

**Notation:** in `add x1, x2, x3`, the **first** register is the destination (written) and the other two are sources (read). This means x1 = x2 + x3. Registers are read in **ID** and written in **WB**.

> [!question] Entry Prediction  
> Start with x1 = 7, x2 = 10, x3 = 20, x5 = 4. A five-stage pipeline runs these two instructions, and **nothing ever holds an instruction back**:
>
> 
>
```
add x1, x2, x3
sub x4, x1, x5
```
>
> What value ends up in x4? Commit to a number and name the cycle in which `sub` reads x1.

> [!check]- Answer & Why  
> **x4 = 3**, not 26. `sub` reads x1 in cycle 3, but `add` does not write x1 until cycle 5. The read returns the old value 7, so the result is 7 − 4 = 3. The program intended (10 + 20) − 4 = 26.

### Concrete-to-Abstract Model

#### The concrete failure

| Instruction | C1 | C2 | C3 | C4 | C5 | C6 |
| --- | --- | --- | --- | --- | --- | --- |
| `add x1, x2, x3` | IF | ID | EX | MEM | **WB: writes x1** |  |
| `sub x4, x1, x5` |  | IF | **ID: reads x1** | EX | MEM | WB |

The adder computes 30 during cycle 3, but the 30 does not reach the register file until cycle 5. In cycle 3, x1 still holds 7.

`sub` needs a value that `add` produces. This relationship is a **read-after-write (RAW) dependence**: a later instruction reads a register that an earlier instruction writes. The name states the order that must happen: the write first, *then* the read.

- The **producer** is the instruction that writes (`add`).
- The **consumer** is the instruction that reads (`sub`).

A **data hazard** exists when the pipeline's timing would perform that read before that write.

#### The repair: wait

A **stall** is a cycle in which an instruction is held in its stage instead of advancing. Here `sub` is held in ID until x1 is ready.

| Instruction | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `add x1, x2, x3` | IF | ID | EX | MEM | **WB** |  |  |  |
| `sub x4, x1, x5` |  | IF | ID (held) | ID (held) | **ID: reads 30** | EX | MEM | WB |

Cycle 5 works because of this unit's register-file assumption: **the write happens in the first half of the cycle and the read in the second half.** A value written in WB can therefore be read by an ID in that same cycle.

While `sub` waits, the EX stage receives no instruction. That empty slot is a **bubble**: it moves through EX, MEM, and WB like an instruction but changes no register and no memory. The same run, viewed by stage (`next` is the instruction after `sub`, `later` the one after that):

| Cycle | IF | ID | EX | MEM | WB |
| --- | --- | --- | --- | --- | --- |
| C3 | next | `sub` | `add` |  |  |
| C4 | next (held) | `sub` (held) | **bubble** | `add` |  |
| C5 | next (held) | `sub` reads 30 | **bubble** | **bubble** | `add` writes 30 |
| C6 | later | next | `sub` | **bubble** | **bubble** |

Two stall cycles create two bubbles. Instructions cannot pass one another, so `next` waits in IF while `sub` waits in ID.

#### Distance decides

**Dependence distance** $d$ is the consumer's position minus the producer's position in program order (the order the instructions are written). Adjacent instructions have $d = 1$; one instruction in between gives $d = 2$.

With the producer in row 1 and no waiting:

| $d$ | Consumer would read in | Producer writes in | Hazard? | Stalls needed |
| --- | --- | --- | --- | --- |
| 1 | C3 | C5 | Yes | 2 |
| 2 | C4 | C5 | Yes | 1 |
| 3 | C5 | C5 (earlier half) | No | 0 |
| 4 | C6 | C5 | No | 0 |

**Invariant:** the cycle in which a consumer successfully reads in ID must be **no earlier than** the producer's WB cycle.

#### Counting when bubbles already exist

A stall delays every instruction behind it, which can push a later consumer far enough from its producer that it needs less waiting or none. Let $b$ be the number of bubbles already inserted **between** the producer and the consumer. Then:

$$
\text{gap} = d + b \qquad\qquad \text{stalls} = \max(0,\; 3 - \text{gap})
$$

Here $\max(0, \ldots)$ means a negative result counts as zero.

```mermaid
flowchart TD
    A["Consumer reads register r in ID"] --> B{"Does an earlier instruction write r?"}
    B -- "No" --> Z["No RAW dependence: no wait for r"]
    B -- "Yes: use the nearest earlier writer" --> C{"Is distance d equal to 1 or 2?"}
    C -- "No" --> E["Dependence but no hazard: 0 stalls"]
    C -- "Yes: data hazard" --> F["gap = d + bubbles already between the two"]
    F --> G["stalls = 3 - gap, never below 0"]
```

### Worked -> Faded Practice + Misconception Repair

#### Procedure

1. For each instruction, list the register it **writes** and the registers it **reads**.
2. For each read, scan upward to the **nearest** earlier writer of that register, and record $d$. An older writer of the same register is irrelevant because its value gets replaced.
3. Mark each dependence with $d \le 2$ as a hazard.
4. Process instructions **top to bottom**. For each source, compute $\max(0, 3 - (d + b))$.
5. If an instruction has two sources, take the **larger** stall count, not the sum: both waits pass during the same cycles.

| Instruction form | Writes | Reads |
| --- | --- | --- |
| `add`, `sub`, `and`, `or` `rd, rs1, rs2` | rd | rs1, rs2 |
| `addi rd, rs1, imm` (add a constant) | rd | rs1 |
| `lw rd, imm(rs1)` (load from memory) | rd | rs1 |
| `sw rs2, imm(rs1)` (store to memory) | **none** | rs2, rs1 |

#### Worked example

```
I1  add x1, x2, x3
I2  sub x4, x1, x5
I3  or  x6, x1, x4
I4  and x7, x1, x6
```

**Steps 1 to 3: find and classify the dependences.**

| Dependence | Register | $d$ | Hazard? |
| --- | --- | --- | --- |
| I1 → I2 | x1 | 1 | Yes |
| I1 → I3 | x1 | 2 | Yes |
| I2 → I3 | x4 | 1 | Yes |
| I1 → I4 | x1 | 3 | **No** |
| I3 → I4 | x6 | 1 | Yes |

**Steps 4 and 5: count stalls in order.**

| Consumer | Calculation | Why | Stalls |
| --- | --- | --- | --- |
| I2 | from I1: gap = 1 + 0 = 1 | Nothing separates them yet. | **2** |
| I3 | from I1: gap = 2 + 2 = 4, needs 0 | I2's two bubbles already provide the delay. |  |
|  | from I2: gap = 1 + 0 = 1, needs 2 | I2's bubbles are ahead of I2, not between I2 and I3. | **2** |
| I4 | from I1: gap = 3 + 4 = 7, needs 0 | The value was written long ago. |  |
|  | from I3: gap = 1 + 0 = 1, needs 2 | Adjacent pair. | **2** |

**Total: 6 stalls.** Check with a diagram, where lowercase `if` and `id` mark held cycles:

```
      C1  C2  C3  C4  C5  C6  C7  C8  C9  C10 C11 C12 C13 C14
I1    IF  ID  EX  MEM WB
I2        IF  id  id  ID  EX  MEM WB
I3            if  if  IF  id  id  ID  EX  MEM WB
I4                        if  if  IF  id  id  ID  EX  MEM WB
```

Each consumer's successful `ID` lines up with its producer's `WB` (C5, C8, C11). The total is 4 instructions + 4 cycles to drain the pipeline + 6 stalls = **14 cycles**.

**Trap:** adding up $3 - d$ over the four hazards gives 2 + 1 + 2 + 2 = 7. That overcounts, because it ignores that I2's wait already covers I3's need for x1.

#### Faded example

```
I1  lw   x5, 0(x2)
I2  addi x6, x2, 4
I3  add  x7, x5, x6
I4  sw   x7, 8(x2)
```

> [!question] Complete the trace  
> Given: I1 writes x5, and I1 → I3 has $d = 2$. I2 only reads x2, which nothing here writes, so I2 needs 0 stalls.
>
> 1. Find the other two dependences and their distances.
> 2. Compute the stalls for I3 and for I4.
> 3. State the total cycle count.

> [!check]- Answer & Why
>
> 1. I2 → I3 through x6 ($d = 1$) and I3 → I4 through x7 ($d = 1$). Both are hazards. `sw` **reads** x7: it sends that value to memory and writes no register.
> 2. I3 needs 1 stall for x5 (gap 2) and 2 stalls for x6 (gap 1). Take the larger, **2**, since one two-cycle wait satisfies both. I4 has gap 1 from I3, so it needs **2**.
> 3. Total stalls = 4, so cycles = 4 + 4 + 4 = **12**.

#### Misconception repair

**"Every dependence causes a stall."** False. In the worked example, I1 → I4 is a real dependence: I4 needs I1's result. With $d = 3$, I1 has written x1 by the time I4 reads it. A **dependence** is a fact about the program. A **hazard** is a fact about the program *and* the pipeline's timing. A hazard can also add no stalls of its own when earlier bubbles already cover it, as with I1 → I3.

**"Ignoring a hazard only costs time."** False, and it is the reverse of what happens. Ignoring the hazard saves time and **produces a wrong answer**:

| `add` then `sub` | x1 value used by `sub` | Final x4 | Cycles |
| --- | --- | --- | --- |
| No waiting | 7 (old) | **3, wrong** | 6 |
| Two stalls | 30 (new) | 26, correct | 8 |

The register file raises no error when it supplies an old value. Any later instruction that uses x4 inherits the wrong result. The stall spends time to preserve correctness.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Causal explanation  
> Why does a consumer immediately after its producer need exactly **two** stalls? Explain what goes wrong with one and what is wasted with three.

> [!check]- Answer & Why  
> The producer writes in WB, three cycles after its own ID. An adjacent consumer would reach ID only one cycle after the producer's ID, leaving it two cycles early. With one stall it reads in the producer's MEM cycle, before the write, and gets the old value. With two it reads in the second half of the producer's WB cycle, just after the write. A third stall is unnecessary because the value is already available.

> [!question] 2. Transfer  
> Find every RAW dependence, mark the hazards, and give the total stalls and cycles.
>
> 
>
```
I1  addi x3, x9, 1
I2  add  x3, x3, x3
I3  lw   x8, 0(x9)
I4  sub  x2, x3, x8
I5  sw   x2, 0(x3)
```

> [!check]- Answer & Why
>
| Dependence | $d$ | Hazard? |
| --- | --- | --- |
| I1 → I2 (x3) | 1 | Yes |
| I2 → I4 (x3) | 2 | Yes |
| I3 → I4 (x8) | 1 | Yes |
| I4 → I5 (x2) | 1 | Yes |
| I2 → I5 (x3) | 3 | No |
>
> I4 and I5 depend on **I2** for x3, not I1, because I2 is the nearest earlier writer. I2 reads I1's x3 and then writes its own.
>
> Stalls: I2 needs **2**. I3 needs **0**. I4 needs 1 for x3 and 2 for x8, so **2**. I5 needs **2** for x2; for x3 its gap is 3 + 2 = 5, so nothing more.
>
> **Total: 6 stalls and 5 + 4 + 6 = 15 cycles.**

> [!question] 3. Change the boundary condition  
> A different register file cannot deliver a newly written value until the **following** cycle. What is the new stall formula? Apply it to the sequence in question 2.

> [!check]- Answer & Why  
> The consumer must now read at least one cycle **after** the producer's WB, so $\text{stalls} = \max(0,\; 4 - \text{gap})$, and $d = 3$ becomes a hazard too.
>
> I2 needs **3**, I3 needs **0**, I4 needs **3** (the larger of 2 for x3 and 3 for x8), and I5 needs **3** for x2. I5's x3 gap is 3 + 3 = 6, so it adds nothing.
>
> **Total: 9 stalls and 18 cycles.** The dependences are unchanged because the program is the same. Only the hardware timing changed.

### Retention Anchors

**Core primitives**

- **RAW dependence:** a later instruction reads a register written by an earlier one.
- **Dependence distance $d$:** consumer position minus producer position.
- **Data hazard:** the pipeline would read before the write. In this pipeline, $d = 1$ or $2$.
- **Stall:** a cycle spent held. **Bubble:** the empty slot that moves down the pipeline as a result.

**Causal edges**

- Read in ID + write in WB → a close consumer arrives too early.
- Too early and not held → old value → **wrong result**.
- Held → bubbles → correct result, more cycles.
- Earlier bubbles → larger gap for later consumers → fewer additional stalls.

**Formula:** $\text{stalls} = \max(0,\; 3 - (d + b))$, taking the largest over an instruction's sources.

**Boundary conditions**

- Applies to a five-stage pipeline that keeps instructions in program order, reads in ID, writes in WB, and passes register results **only through the register file**.
- The threshold of 3 assumes write in the first half-cycle and read in the second. Without that, use 4.
- Counts here are for straight-line code, where every instruction runs once in the order written.
- The rule covers values passed through **registers**. A `sw` followed by a `lw` of the same address needs no wait in this pipeline, because both use memory in MEM, in program order.

**Next (ch05.it04):** hardware that removes much of this waiting.

## Forwarding Around the Register File

## Forwarding Around the Register File

### Advance Organizer

**Goal.** For each input of the ALU (arithmetic logic unit), in each cycle, you will choose where its value comes from, write the logic that makes that choice, and draw the matching arrow on the pipeline chart.

**What you need from last unit.** A *read-after-write dependence* means a later instruction reads a register that an earlier one writes. In a pipeline, the later instruction can read before the write has happened and get the old value. Waiting (stall cycles filled with empty *bubbles*) fixes this, but costs time.

**When this procedure applies.** An instruction is in EX, and an older instruction still in the pipeline is going to write one of the registers it reads.

**Notation and assumptions used throughout:**

| Item | Meaning |
| --- | --- |
| `add r1, r2, r3` | r1 ← r2 + r3 |
| `rd` | number of the **destination** register (here 1) |
| `rs1`, `rs2` | numbers of the first and second **source** registers (here 2 and 3) |
| `RegWrite` | control signal that is 1 if the instruction writes a register |
| Register file | 8 registers, `r0` to `r7`, so a register number is 3 bits. `r0` is hardwired to zero: it always reads 0, and writes to it are thrown away |
| Same-cycle rule | the register file writes in the first half of a cycle and reads in the second half, so a read gets a value written in that same cycle |

> [!question] Entry Prediction  
> Start with r1 = 10, r2 = 1, r3 = 2, r4 = 3. The pipeline has **no** stalls and no extra hardware.
>
> 
>
```
I1: add r1, r1, r2
I2: add r1, r1, r3
I3: add r1, r1, r4
```
>
> 1. What value ends up in r1?
> 2. During cycle 4, when I2 is in EX, does I1's correct result exist anywhere in the processor?

> [!check]- Answer & Why
>
> 1. **13**, although the correct answer is 16. I2 reads r1 in cycle 3 and I3 reads it in cycle 4. I1 does not write r1 until cycle 5, so both read the old value 10. I3 writes last: 10 + 3 = 13.
> 2. **Yes.** I1 computed 11 during cycle 3. At the clock edge ending that cycle, 11 was stored in the EX/MEM pipeline register. It exists, but it has not reached the register file yet.
>
> Stalling would give 16, but needs 4 bubbles and 11 cycles instead of 7. We can do better by taking the value from where it already is.

### Conceptual Why + Worked Example

#### Where is the value?

A pipeline register is named after the two stages it sits between. **During** a cycle, it holds information about the instruction now in the stage on its right.

- **EX/MEM** holds the result of the instruction now in **MEM** (one instruction older than the one in EX).
- **MEM/WB** holds the result of the instruction now in **WB** (two instructions older).

**Forwarding** (also called *bypassing*) adds wires from these two registers back to the ALU inputs. These wires are the **EX/MEM bypass path** and the **MEM/WB bypass path**. A multiplexer on each ALU input picks one of three sources.

```mermaid
flowchart LR
    IDEX["ID/EX: values read from<br/>register file in ID"]
    EXMEM["EX/MEM: ALU result of<br/>instruction now in MEM"]
    MEMWB["MEM/WB: write-back value of<br/>instruction now in WB"]
    FA{{"Forward mux A"}}
    FB{{"Forward mux B"}}
    SRC{{"Immediate mux"}}
    IMM["Sign-extended immediate"]
    ALU["ALU"]
    ST["Store data, passed on to MEM"]
    IDEX -->|"00"| FA
    EXMEM -->|"10"| FA
    MEMWB -->|"01"| FA
    IDEX -->|"00"| FB
    EXMEM -->|"10"| FB
    MEMWB -->|"01"| FB
    FA --> ALU
    FB --> SRC
    IMM --> SRC
    SRC --> ALU
    FB --> ST
```

The labels 00, 10 and 01 are the values on each mux's two **select lines**. "Register file" as a choice means code 00: the value read back in ID and carried in ID/EX.

#### Worked trace: three adds to one register

| Cycle | Instruction in EX | EX/MEM holds | MEM/WB holds | Input A (r1) | Input B | ALU result |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | I1 `add r1,r1,r2` | nothing relevant | nothing relevant | register file: 10 | register file: 1 | **11** |
| 4 | I2 `add r1,r1,r3` | I1: r1 = 11 | nothing relevant | **EX/MEM: 11** | register file: 2 | **13** |
| 5 | I3 `add r1,r1,r4` | I2: r1 = 13 | I1: r1 = 11 | **EX/MEM: 13** | register file: 3 | **16** |

The reasons, row by row:

- **Cycle 3.** No older instruction is producing r1 or r2, so the values read in ID are correct.
- **Cycle 4.** I2's copy of r1 from ID is 10, which is out of date. The instruction in MEM writes register 1, and I2 reads register 1, so mux A takes EX/MEM. Register 3 matches nothing, so input B stays on the register file.
- **Cycle 5.** *Both* older instructions write register 1. In program order, I3 must see the effect of I2, which came after I1. So EX/MEM wins. This rule is **newest-value priority**.

The register writes still happen normally: r1 becomes 11 in cycle 5, 13 in cycle 6 and 16 in cycle 7. Forwarding only supplies early copies.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" width="100%" role="img">  
<title>Forwarding arrows for three back-to-back adds (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="270" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="80" y="28">cycle</text><text x="182" y="28">1</text><text x="252" y="28">2</text><text x="322" y="28">3</text><text x="392" y="28">4</text><text x="462" y="28">5</text><text x="532" y="28">6</text><text x="602" y="28">7</text>  
</g>  
<g font-family="monospace" font-size="13" fill="`#111827`">  
<text x="10" y="73">I1 add r1,r1,r2</text><text x="10" y="143">I2 add r1,r1,r3</text><text x="10" y="213">I3 add r1,r1,r4</text>  
</g>  
<g fill="`#e5e7eb`" stroke="`#374151`">  
<rect x="150" y="50" width="64" height="36" /><rect x="220" y="50" width="64" height="36" /><rect x="290" y="50" width="64" height="36" fill="`#fde68a`" /><rect x="360" y="50" width="64" height="36" /><rect x="430" y="50" width="64" height="36" />  
<rect x="220" y="120" width="64" height="36" /><rect x="290" y="120" width="64" height="36" /><rect x="360" y="120" width="64" height="36" fill="`#fde68a`" /><rect x="430" y="120" width="64" height="36" /><rect x="500" y="120" width="64" height="36" />  
<rect x="290" y="190" width="64" height="36" /><rect x="360" y="190" width="64" height="36" /><rect x="430" y="190" width="64" height="36" fill="`#fde68a`" /><rect x="500" y="190" width="64" height="36" /><rect x="570" y="190" width="64" height="36" />  
</g>  
<g font-family="monospace" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="182" y="73">IF</text><text x="252" y="73">ID</text><text x="322" y="73">EX</text><text x="392" y="73">MEM</text><text x="462" y="73">WB</text>  
<text x="252" y="143">IF</text><text x="322" y="143">ID</text><text x="392" y="143">EX</text><text x="462" y="143">MEM</text><text x="532" y="143">WB</text>  
<text x="322" y="213">IF</text><text x="392" y="213">ID</text><text x="462" y="213">EX</text><text x="532" y="213">MEM</text><text x="602" y="213">WB</text>  
</g>  
<line x1="357" y1="86" x2="377" y2="119" stroke="`#c2410c`" stroke-width="2.5" marker-end="url(#fwdHead)" />  
<line x1="422" y1="156" x2="442" y2="189" stroke="`#c2410c`" stroke-width="2.5" marker-end="url(#fwdHead)" />  
<polyline points="427,86 427,160 470,189" fill="none" stroke="`#6b7280`" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#oldHead)" />  
<g font-family="sans-serif" font-size="12">  
<text x="352" y="108" text-anchor="end" fill="`#c2410c`">11 via EX/MEM</text>  
<text x="420" y="177" text-anchor="end" fill="`#c2410c`">13 via EX/MEM wins</text>  
<text x="478" y="177" fill="`#4b5563`">11 via MEM/WB ignored</text>  
<text x="330" y="255" text-anchor="middle" fill="`#111827`">Solid: chosen path. Dashed: register number matches, but the value is older.</text>  
</g>  
</svg>

#### Two misconceptions to remove

**"Forwarding sends a value backward in time."** It does not. In a hardware drawing, the wire runs right to left, from a later stage to the ALU. On the time chart, every arrow runs **left to right**: 11 is stored at the end of cycle 3 and used in cycle 4. An arrow that had to point left would describe impossible hardware.

**"If both match, the older MEM/WB value should win because it is further along."** Being closer to the register file says nothing about being correct. In cycle 5, choosing MEM/WB gives 11 + 3 = 14 instead of 16.

#### The rule as logic

The hardware cannot tell from the number 10 that it is out of date. Instead it does **register-number comparison**: it checks which register each older instruction will write.

For input A:

```
E = EX/MEM.RegWrite AND (EX/MEM.rd ≠ 0) AND (EX/MEM.rd = ID/EX.rs1)
M = MEM/WB.RegWrite AND (MEM/WB.rd ≠ 0) AND (MEM/WB.rd = ID/EX.rs1)
```

For input B, replace `rs1` with `rs2`.

- **Equal?** XOR the two register numbers bit by bit, then NOR the three results. The output is 1 only if no bit differs.
- **Not zero?** OR the three bits of `rd`.

Now turn the choice into a truth table, with select lines $S_1 S_0$:

| $E$ | $M$ | $S_1$ | $S_0$ | Source |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | register file |
| 0 | 1 | 0 | 1 | MEM/WB |
| 1 | 0 | 1 | 0 | EX/MEM |
| 1 | 1 | 1 | 0 | EX/MEM (newest wins) |

Sum of products, then the combining law:

$$
S_1 = E\overline{M} + EM = E \qquad S_0 = \overline{E}M
$$

The priority rule is simply the $\overline{E}$ in $S_0$. All of this is combinational: it remembers nothing and is recomputed every cycle.

#### The procedure

1. Draw the chart and find the instruction in EX. **Why:** this is where values are consumed.
2. Write its `rs1` and `rs2`. Treat them separately. **Why:** each ALU input has its own mux.
3. Test $E$ against the instruction in MEM. **Why:** it is the newest possible producer.
4. Only if $E = 0$, test $M$ against the instruction in WB. If both are 0, use the register file.
5. Draw an arrow from the producer's pipeline register to the consumer's EX.

### Faded Example

> [!question] Fill in the blanks  
> Start with r2 = 12, r3 = 5, r5 = 100, r6 = 200.
>
> 
>
```
I1: sub r5, r2, r3     (r5 ← r2 − r3)
I2: add r6, r5, r2
I3: add r7, r6, r5
```
>
| Cycle | In EX | EX/MEM (rd, value) | MEM/WB (rd, value) | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | I1 | none | none | 00 (12) | 00 (5) | 7 |
| 4 | I2 | r5, 7 | none | 10 (7) | ______ | ______ |
| 5 | I3 | ______ | ______ | ______ | ______ | ______ |
>
> Then list every forwarding arrow as *producer → consumer, path, input*.

> [!check]- Answer & Why
>
| Cycle | In EX | EX/MEM | MEM/WB | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | I2 | r5, 7 | none | 10 (7) | 00 (12) | **19** |
| 5 | I3 | r6, 19 | r5, 7 | 10 (19) | 01 (7) | **26** |
>
> Arrows:
>
> - I1 → I2, EX/MEM, input A
> - I2 → I3, EX/MEM, input A
> - I1 → I3, MEM/WB, input B
>
> **Why cycle 4, input B is 00:** no older instruction writes r2.
>
> **Why cycle 5 uses both paths:** the two inputs read different registers with different producers. Priority matters only when both producers match the *same* input.
>
> Without forwarding or stalls, I3 would compute 200 + 100 = 300.

### Boundary Conditions & Failure Modes

#### Forwarding moves only values that already exist

A load, `load r6, 0(r2)` (r6 ← memory[r2 + 0]), gets its value from data memory during MEM. If the **very next** instruction needs r6, it is in EX during that same cycle, so the value is not ready when the ALU needs it. EX/MEM holds only the load's **address**, which must not be forwarded as data. The conditions above do not catch this case. The next unit handles it. A load two instructions ahead is fine, because its data is in MEM/WB.

#### Guards that are easy to forget

| Situation | What goes wrong without care |
| --- | --- |
| `add r0, r2, r3` then `add r4, r0, r2`, with r2 = 12, r3 = 5 | Without the `rd ≠ 0` test, the discarded 17 is forwarded and r4 becomes 29 instead of 12 |
| Older instruction is a store or branch (`RegWrite = 0`) | The bits in the `rd` position are not a destination. They may look like a matching register number |
| Consumer uses an immediate | The immediate mux comes **after** forward mux B, so a forwarded value never replaces the immediate |
| Consumer is a store | The register being stored may need forwarding, even though the ALU's second input is the offset |

#### Limits of this design

- **Three or more instructions apart** (with no stalls between): the register file supplies the value, thanks to the same-cycle rule. A register file without that rule would need more forwarding or waiting.
- **Not free:** the forward muxes add propagation delay to the EX stage. If EX is on the critical path, the clock period may have to grow.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Start with r0 = 0, r1 = 3, r2 = 4, r3 = 5, r4 = 10.
>
> 
>
```
I1: add r4, r1, r3
I2: add r4, r4, r1
I3: add r0, r4, r2
I4: add r2, r0, r4
```
>
> For each instruction, give both mux selections, both ALU input values and the result. Draw or list every arrow. State which part of a condition blocks forwarding from I3 to I4.

> [!check]- Answer & Why
>
| Cycle | In EX | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- |
| 3 | I1 | 00 (3) | 00 (5) | 8 |
| 4 | I2 | 10 (8) | 00 (3) | 11 |
| 5 | I3 | 10 (11) | 00 (4) | 15, discarded |
| 6 | I4 | 00 (0) | 01 (11) | 11 |
>
> Arrows:
>
> - I1 → I2, EX/MEM, input A
> - I2 → I3, EX/MEM, input A
> - I2 → I4, MEM/WB, input B
>
> **Cycle 5:** both I1 and I2 write r4. I2 is newer, so EX/MEM wins. Choosing I1's value would give 12.
>
> **Cycle 6:** `EX/MEM.rd ≠ 0` is false for I3, so $E = 0$ for input A. Without that test, I4 would compute 15 + 11 = 26.

> [!question] Transfer: new instruction types, then a new pipeline  
> **A.** Start with r2 = 1000, r5 = 2000, r6 = 9, memory[1000] = 77. `addi` adds an immediate. `store r6, 0(r5)` means memory[r5 + 0] ← r6.
>
> 
>
```
I1: addi r5, r5, 4
I2: load r6, 0(r2)
I3: addi r5, r5, 4
I4: store r6, 0(r5)
```
>
> What address does I4 write, what data does it write, and which paths deliver them?
>
> **B.** A different pipeline has stages IF, ID, EX, M1, M2, WB (memory access split in two). For ALU-result instructions only, with the same-cycle register file, how many sources does each forward mux need, and in what priority?

> [!check]- Answer & Why  
> **A.** I4 writes **77** to address **2008**.
>
> - I3 gets r5 = 2004 from **MEM/WB** (I1 is in WB; the load in MEM writes r6, not r5).
> - I4 gets its base r5 = 2008 from **EX/MEM** (from I3).
> - I4 gets its store data r6 = 77 from **MEM/WB** (from the load) through mux B. The ALU's second input is still the offset 0.
>
> The load's value can be forwarded here because it was read in cycle 5 and is used in cycle 6.
>
> **B.** **Four sources**, in this priority: EX/M1, then M1/M2, then M2/WB, then the register file. An extra stage between EX and WB means one more place where a finished but unwritten result can be. Among matches, the youngest producer still wins. Four sources use all four codes of two select lines.

### Retention Anchors

**Decision triggers** (ask these for each ALU input, in order):

1. Does the instruction in MEM write my source register, and is that register not r0? Use **EX/MEM**.
2. Otherwise, does the instruction in WB do so? Use **MEM/WB**.
3. Otherwise, use the **register file** value.

**Invariants:**

- Each input sees the value from the most recent earlier instruction that writes that register.
- Every forwarding arrow runs forward in time.
- Forwarding changes what the ALU reads, not when registers are written.

**Common traps:**

| Trap | Correction |
| --- | --- |
| Comparing register values | Compare register **numbers** |
| Letting MEM/WB win a double match | Newest wins: EX/MEM |
| Forwarding a write to r0 | Test `rd ≠ 0` |
| Ignoring `RegWrite` | A matching bit pattern is not necessarily a destination |
| Forwarding EX/MEM from a load | That is an address, not the loaded value |

**Three-add memory hook:** 11 comes from EX/MEM; then 13 and 11 compete, and 13 wins.

## Load-Use Hazards, Interlocks, and Scheduling

## Load-Use Hazards, Interlocks, and Scheduling

### Advance Organizer

**Goal.** By the end you can do three things without help:

1. Predict the stall caused by using a loaded value immediately.
2. State exactly which parts of the pipeline freeze during that stall.
3. Reorder instructions to hide the stall without changing the program's results.

**Prerequisite refresher (ch05.it04).** *Forwarding* sends a result from the EX/MEM or MEM/WB pipeline register straight to an ALU input, so a later instruction does not have to wait for the register file to be updated.

**When this applies.** Use this procedure when a *load* (an instruction that copies a word from data memory into a register) is close to an instruction that reads that register.

**The machine assumed throughout**

- It has five stages, IF, ID, EX, MEM, WB, and each takes one cycle.
- Data memory answers within one cycle.
- Forwarded values arrive at the start of EX, from EX/MEM or MEM/WB.
- The register file writes in the first half of a cycle and reads in the second half, so a read can see a value written in that same cycle.

**Notation**

| Written | Meaning |
| --- | --- |
| `lw x1, 0(x4)` | Load word: read memory at address `x4 + 0` into `x1` |
| `sw x1, 0(x4)` | Store word: write the value of `x1` to memory at address `x4 + 0` |
| `add x2, x1, x3` | `x2 = x1 + x3` (`sub` subtracts in the same way) |
| `rd` | Number of the destination register (the one written) |
| `rs1`, `rs2` | Numbers of the source registers (the ones read) |

> [!question] Entry Prediction  
> All the forwarding paths are in place. How many stall cycles does this pair need, and why?
>
> 
>
```text
lw  x1, 0(x4)
add x2, x1, x3
```

> [!check]- Answer & Why  
> **One stall cycle.** A natural first guess is zero, because forwarding fixed back-to-back `add` instructions. But forwarding can only deliver a value that already exists. The load's value comes out of data memory at the *end* of its MEM stage, and the `add` would need it at the *start* of that same cycle.

### Conceptual Why + Worked Example

#### Part 1: Why forwarding is not enough

Draw the pair with no stall:

| Instruction | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| `lw x1, 0(x4)` | IF | ID | EX | **MEM** | WB |  |
| `add x2, x1, x3` |  | IF | ID | **EX** | MEM | WB |

Now compare two possible producers of `x1`:

| Producer | New `x1` first exists | The next instruction needs it | Result |
| --- | --- | --- | --- |
| `add x1, x5, x6` | end of cycle 3 (ALU output) | start of cycle 4 | Forward it, no stall |
| `lw x1, 0(x4)` | end of cycle 4 (memory output) | start of cycle 4 | One cycle too late |

In cycle 3 the load's ALU computes only the **address**. The data is still in memory. A forwarding wire can carry a value to a different stage, but it cannot carry it back to an earlier time.

This is a **load-use hazard**: the instruction immediately after a load reads the register that the load writes. It is a special case of the read-after-write dependence from ch05.it03, at dependence distance 1.

This refutes a common belief, "forwarding removes every data hazard." It removes the wait only when the value exists by the time it is needed.

#### Part 2: The interlock freezes and injects a bubble

An **interlock** is hardware that detects a hazard and holds an instruction back until it is safe to proceed. The detector looks while the load is in EX and the next instruction is in ID:

$$
\text{Stall} = \text{ID/EX.MemRead} \cdot \big[(\text{ID/EX.rd} = \text{IF/ID.rs1}) + (\text{ID/EX.rd} = \text{IF/ID.rs2})\big]
$$

Here `ID/EX.rd` means "the `rd` number held in the ID/EX pipeline register." `MemRead` is the control signal that is 1 only for a load. As in earlier Boolean notation, $\cdot$ is AND and $+$ is OR.

```mermaid
flowchart LR
    A["ID/EX register: instruction in EX<br/>MemRead, rd"] --> H{"Is EX a load whose rd<br/>is read by ID?"}
    B["IF/ID register: instruction in ID<br/>rs1, rs2"] --> H
    H -->|"Stall = 1"| P["PC: write enable = 0<br/>(hold)"]
    H -->|"Stall = 1"| F["IF/ID: write enable = 0<br/>(hold)"]
    H -->|"Stall = 1"| M["Mux before ID/EX picks<br/>zeroed control signals<br/>(bubble)"]
```

When Stall = 1, the hardware performs a **freeze and bubble injection**:

| Action | Why it is needed | What breaks without it |
| --- | --- | --- |
| Hold the PC | The instruction now in IF must be fetched again | The PC moves on and that instruction is skipped |
| Hold IF/ID | The waiting instruction must stay in ID | It is overwritten and lost |
| Send a bubble into ID/EX | EX must do nothing harmful next cycle | The waiting instruction runs early with the old value |
| Let EX/MEM and MEM/WB update normally | The load must finish | The value never arrives |

"Hold" uses what you know about clocked D flip-flops (ch03.it02): with write enable at 0, the register keeps its old contents through the clock edge.

A **bubble** has every state-changing control signal set to 0: no register write, no memory write, no PC change. Its `MemRead` is also 0. That ensures the detector does not mistake the bubble for a load and stall again.

#### Part 3: Worked trace

```text
address 0:  lw  x1, 0(x4)
address 4:  add x2, x1, x3
address 8:  sub x6, x7, x8
```

**Step 1. Check the pair.** The instruction in EX is a load with `rd = 1`, and the `add` in ID has `rs1 = 1`. So Stall = 1 during cycle 3.

**Step 2. Draw the chart.** The `add` repeats ID, and the `sub` behind it repeats IF.

| Instruction | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `lw x1, 0(x4)` | IF | ID | EX | MEM | WB |  |  |  |
| `add x2, x1, x3` |  | IF | ID | **ID** | EX | MEM | WB |  |
| `sub x6, x7, x8` |  |  | IF | **IF** | ID | EX | MEM | WB |
| bubble |  |  |  | EX | MEM | WB |  |  |

**Step 3. Trace the stored state.** Each row shows what is held *during* that cycle.

| Cycle | PC | IF/ID | ID/EX | EX/MEM | MEM/WB | Stall |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | 8 | `add` | `lw` | older work | older work | **1** |
| 4 | **8** (held) | **`add`** (held) | **bubble** | `lw` | older work | 0 |
| 5 | 12 | `sub` | `add` | bubble | `lw` | 0 |

**Step 4. Finish with forwarding.** In cycle 5 the `add` is in EX and the load's value sits in MEM/WB. The MEM/WB bypass delivers it. The stall did not replace forwarding; it made forwarding possible.

**Step 5. Count cycles.** The first instruction takes 5 cycles, each later one adds 1, and each stall adds 1. For $n$ instructions:

$$
\text{cycles} = n + 4 + \text{stalls} = 3 + 4 + 1 = 8
$$

#### Part 4: Hiding the stall by reordering

**Safe instruction reordering** means changing the order of instructions while every result stays the same. Software, usually the *compiler* (the program that translates source code into instructions), can place useful work between a load and its use.

To move instruction M above instruction K, where K currently comes first, all of these must be true:

1. **M does not read a register that K writes.** Otherwise M gets the old value.
2. **M does not write a register that K reads.** Otherwise K gets the new value too soon.
3. **M and K do not write the same register.** Otherwise the wrong write lands last.
4. **Memory order is preserved.** If either one is a store and the other accesses memory, you must know their addresses do not overlap.
5. **Both are in the same straight-line run**, with no branch or branch target between them.

If M moves past several instructions, apply the test to **each one**.

**Worked reorder.** Start with `x10 = 100`, memory word 100 = 7, memory word 104 = 20, `x3 = 1`, `x6 = 5`.

```text
I1  lw  x1, 0(x10)
I2  add x2, x1, x3     <- stalls (needs x1)
I3  lw  x4, 4(x10)
I4  sub x5, x4, x6     <- stalls (needs x4)
```

This takes $4 + 4 + 2 = 10$ cycles. Test moving I3 above I2:

- I3 reads `x10`, and I2 writes `x2`, so rule 1 passes.
- I3 writes `x4`, and I2 reads `x1` and `x3`, so rule 2 passes.
- Their destinations differ, so rule 3 passes.
- I2 does not access memory, so rule 4 passes.

```text
I1  lw  x1, 0(x10)
I3  lw  x4, 4(x10)     <- fills the slot after I1
I2  add x2, x1, x3
I4  sub x5, x4, x6     <- now two places after I3
```

Both loads are now two places ahead of their users, so this takes **8 cycles**. Both orders end with `x1 = 7`, `x2 = 8`, `x4 = 20`, `x5 = 15`.

**Refuting "any two instructions may be swapped."**

```text
lw  x1, 0(x10)
add x2, x1, x3
add x3, x7, x7
```

Moving the last `add` up would fill the slot, but it writes `x3`, which the first `add` reads (rule 2). With `x1` loaded as 7, `x3 = 1`, and `x7 = 50`, the original order gives `x2 = 8`. The swapped order gives `x2 = 107`. It runs without a stall and computes the wrong answer.

### Faded Example

```text
I1  lw  x5, 8(x10)
I2  add x6, x5, x9
I3  sub x7, x12, x13
I4  lw  x8, 0(x6)
I5  add x14, x8, x7
```

The first step is done for you:

| Instruction | Writes | Reads | Load? |
| --- | --- | --- | --- |
| I1 | `x5` | `x10` | yes |
| I2 | `x6` | `x5`, `x9` | no |
| I3 | `x7` | `x12`, `x13` | no |
| I4 | `x8` | `x6` | yes |
| I5 | `x14` | `x8`, `x7` | no |

> [!question] Fill in the missing steps
>
> 1. I1 → I2 is a load-use hazard because ____.
> 2. I2 → I4 (through `x6`) causes ____ stalls because ____.
> 3. I4 → I5 causes ____ stalls.
> 4. The original cycle count is ____.
> 5. A safe reorder is ____, and it takes ____ cycles.
> 6. Can every stall be removed? Explain.

> [!check]- Answer & Why
>
> 1. I1 is a load writing `x5`, and the very next instruction reads `x5`.
> 2. **Zero.** The producer I2 is an `add`, not a load. Its result exists at the end of EX and is forwarded. It does not matter that the *consumer* is a load.
> 3. **One**, since I5 reads `x8` immediately after it is loaded.
> 4. $5 + 4 + 2 = 11$.
> 5. **I1, I3, I2, I4, I5** takes $5 + 4 + 1 = 10$ cycles. I3 shares no registers with I2 in a conflicting way. The order I1, I2, I4, I3, I5 is also safe and also takes 10 cycles.
> 6. **No.** I1 → I2 → I4 → I5 is a chain in which each instruction needs the one before. Only I3 is free to move, and one instruction cannot fill two separate slots.

### Boundary Conditions & Failure Modes

| Situation | What changes |
| --- | --- |
| At least one instruction separates the load from its user | No load-use stall; forwarding or the register file supplies the value |
| Data memory takes more than one cycle | "One stall" is no longer enough |
| No forwarding at all | The immediate user waits longer: two cycles with this register file |
| `lw x1, ...` then `sw x1, ...` | This design stalls once, because store data is picked up in EX. An extra bypass into MEM could remove the stall |
| `lw x1, ...` then an access using `x1` as its **address** | Stalls once, because the ALU needs the address at the start of EX |
| An instruction's unused `rs2` bit positions happen to match the load's `rd` | The simple formula stalls needlessly. A refined detector also checks that the register is really read |
| No independent instruction is available | The stall remains. Inserting a `nop` (an instruction that changes nothing) saves no time |

**Correctness versus speed.** In this design the interlock makes the program correct even if nobody reorders it. Reordering only makes it faster. A machine *without* this interlock must have software separate the load from its user, or the user gets the wrong value. The early MIPS I processors had such a rule, called the *load delay slot*.

**Reordering caution.** Two different register names can hold the same address. `sw x9, 0(x11)` and `lw x7, 0(x12)` touch the same word if `x11 = x12`. If you cannot show the addresses differ, keep the order.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> I1 is at address 0, each instruction is 4 bytes, and each word is 4 bytes. `x20` is not changed by this code.
>
> 
>
```text
I1  lw  x1, 0(x20)
I2  lw  x2, 4(x20)
I3  add x3, x1, x2
I4  sw  x3, 12(x20)
I5  lw  x4, 8(x20)
I6  sub x5, x1, x4
I7  sw  x5, 16(x20)
```
>
> (a) Find every stall and the total cycle count.   
> (b) For the first stall, give the cycle in which it is detected, what holds, and what receives the bubble.   
> (c) Reorder to remove the stalls, justify the move, and give the new cycle count.

> [!check]- Answer & Why  
> **(a)** There are two stalls: I2 → I3 through `x2`, and I5 → I6 through `x4`. The total is $7 + 4 + 2 = 13$ cycles. I1 → I3 causes none, because they are two places apart.
>
> **(b)** It is detected in **cycle 4**, with I2 in EX and I3 in ID. The PC holds at 12 (the address of I4), IF/ID holds I3, and ID/EX receives the bubble. I2 carries on into MEM.
>
> **(c)** Move I5 up to follow I2: **I1, I2, I5, I3, I4, I6, I7**. It takes $7 + 4 = 11$ cycles.
>
> - Past I4: I4 stores to bytes `x20+12` through `x20+15`, while I5 loads bytes `x20+8` through `x20+11`. With the same unchanged base, they cannot overlap.
> - Past I3: there is no register conflict, and I3 does not access memory.
> - I5 now separates I2 from I3, and I3 and I4 separate I5 from I6.

> [!question] Transfer 1: a slower memory  
> MEM is split into two stages, M1 and M2, and loaded data exists only at the end of M2. Assume a bypass from the register after M2 into EX.   
> (a) How many stalls does `lw x1, 0(x4)` followed by `add x2, x1, x3` need?   
> (b) What must the detector now check?

> [!check]- Answer & Why  
> **(a) Two.** With the load fetched in cycle 1, it is in EX in cycle 3, M1 in cycle 4, and M2 in cycle 5. The value can first be used at the start of cycle 6. The `add` would normally be in EX in cycle 4, so it is two cycles early.
>
> **(b)** It must compare the instruction in ID with a load in **EX** and also with a load in **M1**. Checking only EX would release the `add` after one stall, one cycle too soon.

> [!question] Transfer 2: choose the filler
>
> 
>
```text
I1  lw  x1, 0(x10)
I2  add x2, x1, x3
I3  sw  x9, 0(x11)
I4  lw  x7, 0(x12)
```
>
> Nothing is known about whether `x11` and `x12` are equal. Which can safely move between I1 and I2: I3, I4, both, or neither?

> [!check]- Answer & Why  
> **Only I3.** It moves past I2 alone. I2 does not access memory, and the two have no register conflict. I3 stays after I1, so it never passes that load.
>
> **I4 is unsafe.** To get there it must pass the store I3. If `x11 = x12`, I4 is supposed to read the value I3 just wrote, and moving it earlier would read the old value. The registers look unrelated, but the memory addresses might not be.

### Retention Anchors

- **Trigger:** "Is the instruction in EX a load, and does the instruction in ID read its `rd`?" If yes, stall one cycle in this design.
- **Stall recipe:** hold the PC, hold IF/ID, bubble into ID/EX, and let older instructions finish.
- **Timing invariant:** a value can be forwarded only after it has been produced.
- **Reorder test:** check register reads, register writes, memory addresses, and straight-line boundaries against **every** instruction you pass.
- **Error trap:** not every instruction after a load stalls. It must *read* the loaded register.
- **Error trap:** a faster order that changes a result is a bug.
- **Scope:** "one cycle" belongs to this five-stage design with one-cycle memory. In another design, redraw the chart and find when the value is produced and when it is needed.

## Chapter 5 Synthesis: Pipelining, Data Hazards, and Forwarding

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Split the work into IF, ID, EX, MEM, WB"] --> B["Pipeline registers keep each instruction's information separate"]
    A --> C["Shorter paths allow a shorter clock period"]
    B --> D["Instructions overlap, one new one per cycle ideally"]
    C --> E["Higher throughput, though one instruction is not finished sooner"]
    D --> E
    D --> F["Pipeline diagram shows who is in which stage"]
    F --> G["A consumer may reach ID before its producer reaches WB"]
    G --> H["Data hazard"]
    H -->|"ignore it"| I["Old value read, wrong result"]
    H -->|"wait"| J["Stall and bubble, correct but slower"]
    H -->|"bypass"| K["Forward from EX/MEM or MEM/WB"]
    K --> L["Load data arrives only after MEM"]
    L --> M["Load-use interlock, one bubble"]
    M -->|"software can avoid it"| N["Move a safe, independent instruction into the slot"]
    J --> O["Extra cycles reduce the throughput gain"]
    M --> O
    E --> P["Run time = cycles x clock period"]
    O --> P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first idea when... | Use the second idea when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Latency** vs **throughput** | You ask how long one instruction takes | You ask how often instructions finish | Claiming pipelining makes each instruction faster |
| **Dependence** vs **hazard** | A later instruction reads what an earlier one writes (a property of the code) | The pipeline would read it too early (depends on code *and* hardware) | Adding stalls for every dependence |
| **Stall** vs **bubble** | An instruction is held where it is | An empty slot moves on down the pipeline | Freezing older instructions, so the producer never finishes |
| **Stalling** vs **forwarding** | The value has not been produced yet | The value exists in a pipeline register but not yet in the register file | Drawing a forwarding arrow backward in time |
| **EX/MEM** vs **MEM/WB** forwarding | The producer is in MEM and is not a load | The producer is in WB, and no newer match is in MEM | Using an older value, or using a load's address as its data |
| **ALU-use** vs **load-use** | The producer's result is ready after EX (no stall with forwarding) | The producer's data is ready after MEM (one stall if used immediately) | Missing a needed bubble, or adding a useless one |
| **Interlock** vs **scheduling** | Hardware must keep the given order correct | Software can safely reorder to avoid the wait | Reordering in a way that changes the answer |

### Interleaved Practice Set

**Shared assumptions:** five stages; the destination register is written first (`add rd, rs, rt`); the register file writes in the first half-cycle and reads in the second; instruction and data memory are separate and take one cycle; code is straight-line. "With forwarding" means EX/MEM and MEM/WB paths into EX, plus the load-use interlock.

> [!question] Problem 1: The impatient machine  
> A faulty processor has **no forwarding and no stalling**. Initially r1 = 10, r2 = 5 and r3 = 100.
>
> 
>
```
I1: add r3, r1, r2
I2: add r4, r3, r1
I3: add r5, r3, r2
I4: add r6, r3, r3
```
>
> (a) What ends up in r4, r5 and r6?  
> (b) Which stage is each instruction in during cycle 4? Is there a memory conflict in that cycle?

> [!check]- Answer & Why  
> **(a)** r4 = **110**, r5 = **105**, r6 = **30**. A correct machine gives 25, 20 and 30.
>
> I1 writes r3 in cycle 5. I2 reads in cycle 3 and I3 reads in cycle 4, so both get the old value 100. I4 reads in cycle 5, after the first-half write, so it gets 15.
>
> **(b)** I1 is in MEM, I2 in EX, I3 in ID and I4 in IF.
>
> There is **no memory conflict**. I1 is an `add`, so it does not access data memory in MEM. Instruction and data memory are also separate here.

> [!question] Problem 2: Faster by how much?  
> Stage delays are IF 200, ID 150, EX 180, MEM 250 and WB 100 ps. Pipeline register overhead is 20 ps.
>
> 
>
```
I1: lw  r2, 0(r1)
I2: add r3, r2, r4
I3: sub r5, r3, r2
```
>
> Find the run time (a) using only stalls, with no forwarding, and (b) with forwarding. Assume forwarding does not change the clock period.

> [!check]- Answer & Why  
> **Clock period:** the slowest stage plus overhead is $250 + 20 = 270$ ps.
>
> **(a) Stalls only**
>
> - I2 reads r2 at $d = 1$, so it stalls $3 - 1 = 2$ cycles.
> - I3 reads r3 from I2 at $d = 1$, so it also stalls 2 cycles. Its r2 is ready by then.
> - Cycles: $3 + 4 + 4 = 11$. Time: $11 \times 270 = 2970$ ps.
>
> **(b) With forwarding**
>
> 
>
```
Cycle   1    2    3    4    5    6    7    8
I1      IF   ID   EX   MEM  WB
I2           IF   ID   ID   EX   MEM  WB
I3                IF   IF   ID   EX   MEM  WB
```
>
> - Only the load-use pair stalls. Cycles: $3 + 4 + 1 = 8$. Time: $8 \times 270 = 2160$ ps.
> - I2 gets r2 from **MEM/WB**.
> - I3 gets r3 from **EX/MEM**, and reads r2 normally from the register file in cycle 5.
>
> The speedup from forwarding is $2970 / 2160 = 1.375$. The clock is the same, so all of the gain comes from fewer cycles.

> [!question] Problem 3: Who supplies the value?  
> With forwarding, name the source of **every register input to the ALU** for I2 through I5. Also give the total cycle count.
>
> 
>
```
I1: add r1, r2, r3
I2: lw  r1, 0(r1)
I3: add r4, r1, r1
I4: add r0, r4, r1
I5: add r5, r0, r4
```

> [!check]- Answer & Why
>
| Instruction | Input | Source | Reason |
| --- | --- | --- | --- |
| I2 | r1 (base) | EX/MEM | I1's ALU result is one instruction ahead |
| I3 | both r1 | MEM/WB | The loaded value, after one bubble |
| I4 | r4 | EX/MEM | I3 is in MEM |
| I4 | r1 | Register file | I2 writes r1 in the cycle I4 reads it |
| I5 | r0 | Register file (zero) | A write to r0 is never forwarded |
| I5 | r4 | MEM/WB | I3 is in WB |
>
> Total: $5 + 4 + 1 = 10$ cycles.
>
> The key trap is I3. While I3 waits in ID, the load is in EX, so the interlock must fire. EX/MEM will next hold the load's **address**, not its data.

> [!question] Problem 4: Fix it without breaking it  
> With forwarding:
>
> 
>
```
I1: lw  r2, 0(r1)
I2: add r3, r2, r5
I3: sw  r7, 4(r1)
I4: lw  r4, 4(r6)
I5: add r8, r4, r3
I6: add r9, r10, r11
```
>
> (a) How many cycles does this take?  
> (b) A classmate moves I4 to just after I1. Is that safe?  
> (c) Find a safe order with no stalls.

> [!check]- Answer & Why  
> **(a)** There are two load-use stalls (I1→I2 and I4→I5), so $6 + 4 + 2 = 12$ cycles.
>
> **(b)** **Not safe.** I4 would pass the store I3. If r6 holds the same value as r1, both use the same memory address, and I4 would load the old contents. The register names alone do not prove the addresses differ.
>
> **(c)** One safe order is **I1, I3, I2, I4, I6, I5**, which takes **10 cycles**.
>
> - The store moves above I2. They share no register that either one writes, and I2 does not touch memory.
> - I6 moves above I5. It is independent of I5.
> - Each load now has one instruction between it and its consumer.
> - The store and the second load keep their original order.

### Novel Transfer Challenge

> [!question] Splitting the slow memory stage  
> A five-stage processor has delays IF 200, ID 150, EX 180, MEM 300 and WB 100 ps, with 20 ps register overhead. A designer splits MEM into **MEM1** and **MEM2**, 150 ps each. Loaded data is ready only at the **end of MEM2**. A new load can still start every cycle.
>
> A straight-line program has 1000 instructions. In 200 places, a load is immediately followed by an instruction that reads its result. No other dependence causes a stall in either design. Both designs have all useful forwarding paths.
>
> (a) How many stalls does each load-use pair need in the six-stage design?  
> (b) Which pipeline registers must now be able to forward an ALU result to EX?  
> (c) Which design runs the program faster, and by how much?

> [!check]- Answer & Why  
> **(a) Two stalls.**
>
> 
>
```
Cycle      1    2    3    4     5     6
load       IF   ID   EX   MEM1  MEM2  WB
consumer        IF   ID   ID    ID    EX
```
>
> The data exists only after cycle 5, so the consumer's EX cannot start before cycle 6. The interlock must check for a matching load in **EX or MEM1**.
>
> **(b)** **EX/MEM1, MEM1/MEM2 and MEM2/WB.** If several match the same register, the youngest producer wins, in that order. As before, check that the instruction writes a register and that the destination is not r0.
>
> **(c)**
>
| Design | Period | Cycles | Time |
| --- | --- | --- | --- |
| Five stages | $300 + 20 = 320$ ps | $1000 + 4 + 200 = 1204$ | 385,280 ps |
| Six stages | $200 + 20 = 220$ ps | $1000 + 5 + 400 = 1405$ | 309,100 ps |
>
> The **six-stage design is about 1.25 times faster**. It needs more cycles, but the shorter period more than makes up for them.
>
> Notice that the new period is set by **IF**, not by the 150 ps memory halves. Splitting MEM further would not shorten the clock. It would only risk adding stalls.
>
> **The transferable method:** find the new clock period, mark when each value is produced and needed, count stalls, then compare cycles × period.


# Control Hazards and Branch Prediction

## Control Hazards and Flushing

## Control Hazards and Flushing

### Advance Organizer

**Goal.** Given the stage where a branch is decided, you will mark which instructions get thrown away and count the lost cycles.

**Refresher (ch05.it05).** A load-use hazard occurs when an instruction needs a value from the load directly ahead of it, so the hardware freezes it for one cycle and inserts a **bubble** (an empty slot that changes nothing).

**When this procedure applies.** Use it whenever a pipelined processor meets a **branch**, an instruction that chooses which instruction runs next.

| Term | Plain meaning |
| --- | --- |
| `bne a, b, T` | "Branch if not equal": if registers `a` and `b` differ, continue at address `T` |
| **Taken** | The branch goes to `T` |
| **Not taken** | Execution continues at the next address, PC + 4 |
| **Target** | The address `T` |
| **Older / younger** | Earlier / later in program order |
| **Branch resolution stage** | The pipeline stage where the hardware learns whether the branch is taken and acts on it |
| **Wrong-path instruction** | A younger instruction that was fetched but should not run |
| **Flush** (or squash) | Turning a wrong-path instruction into a bubble |
| **Branch penalty** | The number of cycles lost because of the branch |

In this unit's pipeline (IF, ID, EX, MEM, WB), the **branch resolution stage is EX**. Until then, fetch simply keeps going at PC + 4.

Other notation: `add x3, x4, x5` means x3 = x4 + x5, `addi` adds a constant, `lw` loads a word from memory, `sw` stores a word to memory, and register `x0` always reads 0.

> [!question] Entry Prediction  
> The `bne` below is taken. The pipeline has **no** flushing hardware. Which later instructions have entered the pipeline by the time `bne` is in EX, and what could go wrong?
>
> 
>
```text
0x00  addi x1, x1, -1        # x1 starts at 5
0x04  bne  x1, x0, 0x14      # go to 0x14 if x1 is not 0
0x08  sub  x4, x5, x6
0x0C  sw   x4, 0(x7)
0x10  and  x2, x2, x3
0x14  add  x8, x9, x10
```

> [!check]- Answer & Why  
> `sub` (in ID) and `sw` (in IF) have entered. Fetch adds 4 to the PC each cycle, and the branch has not yet said otherwise. With nothing to stop them, `sub` would overwrite `x4` and `sw` would overwrite a memory word, although the program says to skip both.

### Conceptual Why + Worked Example

#### Why the outcome arrives late

To decide a `bne`, the hardware must:

1. **IF:** read the instruction from memory. At the start of this stage it has only an address.
2. **ID:** work out that it is a branch and read the two registers.
3. **EX:** subtract the registers and check the zero flag (1 when the result is 0).

The decision is a small piece of Boolean logic:

$$
\text{Taken} = \text{Branch} \cdot \overline{\text{Zero}}
$$

`Branch` is the control signal meaning "this is a `bne`". When `Taken` is 1, the next-PC multiplexer selects the target, as in your single-cycle branch datapath.

Meanwhile, one new instruction has been fetched in each cycle. Two younger instructions are therefore already inside.

#### What a flush does

At the clock edge that ends the branch's EX cycle, the hardware does three things together:

```mermaid
flowchart TD
    A["bne in EX: registers differ, so Taken = 1"] --> B["PC is loaded with the target address"]
    A --> C["IF/ID gets a bubble: instruction in IF is squashed"]
    A --> D["ID/EX gets a bubble: instruction in ID is squashed"]
    A --> E["bne itself moves on to MEM as normal"]
```

A bubble has its write controls off (`RegWrite = 0`, `MemWrite = 0`) and `Branch = 0`. It still travels down the pipeline, but it cannot change a register, change memory or redirect the PC.

#### Worked trace

Use the program from the prediction, with `x1 = 5`.

**Step 1: Locate the branch's EX cycle.** `bne` is fetched in cycle 2, so it is in ID in cycle 3 and EX in **cycle 4**.

**Step 2: Decide the outcome.** `addi` produces x1 = 4. That value has not been written back yet, so the EX/MEM bypass forwards it to `bne`. Since 4 ≠ 0, the branch is taken.

**Step 3: Find the younger instructions in earlier stages.** In cycle 4, `sub` is in ID and `sw` is in IF. Both are wrong-path.

**Step 4: Squash them and redirect.** Both become bubbles at the end of cycle 4. The target `add x8` is fetched in cycle 5.

**Step 5: Count.** Two instruction slots produce nothing, so the penalty is 2 cycles.

In the chart, `--` marks a bubble.

| Instruction | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `addi x1` | IF | ID | EX | MEM | WB |  |  |  |  |
| `bne` |  | IF | ID | **EX** | MEM | WB |  |  |  |
| `sub` (wrong path) |  |  | IF | ID | -- | -- | -- |  |  |
| `sw` (wrong path) |  |  |  | IF | -- | -- | -- | -- |  |
| `add x8` (target) |  |  |  |  | IF | ID | EX | MEM | WB |

**Check the count.** Three instructions really complete. Without lost cycles they would need 3 + 4 = 7 cycles. They take 9, and 9 − 7 = 2.

**Why this is safe.** `sub` only reached ID, where registers are read but not written. `sw` only reached IF. Registers are written in WB and data memory in MEM, and neither instruction got that far.

`and x2` at 0x10 was never fetched, so there is nothing to squash for it.

### Faded Example

Initial values: `x3 = 2`, `x4 = 3`, `x5 = 9`.

```text
0x20  add  x2, x3, x4
0x24  bne  x2, x5, 0x40
0x28  lw   x6, 0(x7)
0x2C  bne  x8, x9, 0x60
0x30  sw   x6, 4(x7)
 ...
0x40  or   x10, x11, x12
```

> [!question] Fill the missing steps  
> **Step 1 (done).** The first `bne` is fetched in cycle 2, so it is in EX in cycle 4.
>
> **Step 2.** x2 = ____, so the branch is ____.
>
> **Step 3.** In cycle 4, ____ is in ID and ____ is in IF.
>
> **Step 4.** The target is fetched in cycle ____.
>
> **Step 5.** The penalty is ____ cycles.
>
> Also: can the second `bne` at 0x2C send the PC to 0x60?

> [!check]- Answer & Why  
> **Step 2.** x2 = 2 + 3 = 5, forwarded from `add`. Since 5 ≠ 9, the branch is **taken**.
>
> **Step 3.** `lw` is in ID and the second `bne` is in IF, because they are the two instructions fetched after the first branch.
>
> **Step 4.** **Cycle 5**, right after the branch's EX cycle.
>
> **Step 5.** **2 cycles**, one per squashed instruction.
>
> **Second branch.** No. It is squashed while still in IF, so it never reaches EX, the only place where it could redirect the PC. The `sw` at 0x30 is never fetched.
>
| Instruction | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `add` | IF | ID | EX | MEM | WB |  |  |  |  |
| `bne` (first) |  | IF | ID | EX | MEM | WB |  |  |  |
| `lw` |  |  | IF | ID | -- | -- | -- |  |  |
| `bne` (second) |  |  |  | IF | -- | -- | -- | -- |  |
| `or` |  |  |  |  | IF | ID | EX | MEM | WB |

### Boundary Conditions & Failure Modes

#### Misconception 1: "The outcome is known when the branch is fetched"

It is not. During IF, the registers have not been read or compared. You may see the answer by reading the code with the values in your head, but the hardware learns it only in EX. That gap is why wrong-path instructions get in.

#### Misconception 2: "A flush undoes the wrong-path instructions' memory writes"

A flush **undoes nothing**. It stops a write **before it happens**. Once `sw` has written memory in MEM, this hardware keeps no copy of the old value and cannot restore it.

So flushing is safe only if every squashed instruction has not yet changed registers or memory.

#### When the situation changes

| Situation | What happens |
| --- | --- |
| Branch not taken | The PC + 4 instructions are correct: no flush, 0 lost cycles |
| Instructions older than the branch | Never flushed; the program requires them to finish |
| Branch resolves in MEM instead of EX | Instructions in EX, ID and IF are squashed: 3 cycles. Still safe, since none has performed its MEM or WB |
| Branch resolves in WB | **Unsafe with flushing alone:** the first younger instruction is already in MEM, so a store would have written memory |
| Taken target is PC + 8 | This hardware still squashes both younger instructions, then fetches the one at PC + 8 again |

> [!question] Quick Check  
> A branch resolves in MEM. The first instruction after it is `sw`. When the branch is found to be taken, has that `sw` changed memory?

> [!check]- Answer & Why  
> No. While the branch is in MEM, the `sw` directly behind it is in EX. It would write memory only in the following cycle, and the flush turns it into a bubble first.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: a loop  
> Use the five-stage pipeline with branches resolved in EX. Assume forwarding is complete and the program ends after 0x14.
>
> 
>
```text
0x00  addi x1, x0, 3
0x04  add  x2, x2, x1        # loop starts here
0x08  addi x1, x1, -1
0x0C  bne  x1, x0, 0x04
0x10  sw   x2, 0(x3)
0x14  add  x4, x4, x4
```
>
> (a) How many times is `bne` taken?  
> (b) How many cycles are lost to flushing?  
> (c) How many times does `sw` write memory?  
> (d) How many cycles does the whole program take?

> [!check]- Answer & Why  
> **(a) 2 times.** After each pass x1 is 2, then 1, then 0. The third `bne` is not taken.
>
> **(b) 4 cycles.** Each taken branch squashes `sw` and `add x4`: 2 × 2 = 4.
>
> **(c) Once.** `sw` is fetched three times, but the first two copies are squashed in IF or ID, before MEM. Only the copy fetched after the final, not-taken branch writes.
>
> **(d) 20 cycles.** Completed instructions: 1 + (3 × 3) + 2 = 12. Filling the pipeline adds 4 and flushing adds 4, giving 12 + 4 + 4 = 20.

> [!question] Problem 2: transfer to new hardware  
> A processor has six stages: IF, ID, RR, EX, MEM, WB. RR is a separate register-read stage. Branches resolve in EX. Registers are written in WB and memory in MEM.
>
> (a) How many instructions does a taken branch squash?  
> (b) A designer adds a `push` instruction that updates the stack pointer register (which tracks the top of a region of memory used as a stack) during **ID**. Is flushing still enough?

> [!check]- Answer & Why  
> **(a) 3.** The instructions in IF, ID and RR are younger than the branch in EX. The penalty is 3 cycles, and all three are safe to squash under the stated write stages.
>
> **(b) No.** A wrong-path `push` can be in ID or RR when the branch is in EX. By then it has already changed the stack pointer, and turning the rest of it into a bubble does not restore the old value. The design would need to delay that update or add a way to restore it.

### Retention Anchors

**Decision triggers**

- See a branch: first ask **which stage resolves it**.
- Taken: squash every younger instruction in the stages before that one.
- Not taken: squash nothing in this pipeline.

**Invariants**

- With resolution in EX, each taken branch costs **2 cycles**.
- Older instructions and the branch itself continue.
- Squashed instructions never write registers or memory.

For this five-stage pipeline with no other stalls:

$$
\text{total cycles} = \text{completed instructions} + 4 + 2 \times \text{taken branches}
$$

**Error traps**

- Counting a penalty for every branch instead of only taken ones.
- Charging a loop's branch once, even though it is taken many times.
- Drawing a squashed instruction continuing into MEM or WB as real work.
- Saying a flush "rolls back" a write.

**Related Topics:** next-PC multiplexer and branch targets (ch04.it04), pipeline diagrams (ch05.it02), forwarding and interlocks (Chapter 5).

**Next Steps:** The next unit asks how a processor can lose fewer cycles than the two counted here.

## Static Prediction and Earlier Resolution

## Static Prediction and Earlier Resolution

### Advance Organizer

**Where you are.** In the last unit (*Control Hazards and Flushing*), you saw that a branch's outcome is not known until it reaches the EX stage. The pipeline keeps fetching in address order in the meantime. If the branch turns out to be taken, the two instructions fetched behind it are on the **wrong path** (instructions that should never have run), and they are flushed into bubbles. That cost 2 cycles.

**The problem this unit solves.** Two cycles per branch is expensive, and loops end in a branch every iteration. There are two separate ways to lose fewer cycles:

1. **Guess better before the answer exists.** A **static prediction** is a guess made by a fixed rule that never changes based on what the program did earlier. You will meet two rules: *predict not-taken* and *backward-taken, forward-not-taken*.
2. **Learn the answer sooner.** Move the register comparison from EX to ID, so the outcome is known a stage earlier. This also has a cost, which is the second half of the unit.

**Conventions used here (stated so nothing is hidden).** The pipeline has five stages (IF, ID, EX, MEM, WB). Unless said otherwise, the branch is resolved in EX ("design A"). A branch is *taken* when it jumps to its target and *not taken* when execution continues with the next instruction. Costs are counted as **cycles lost**, meaning how many cycles later the correct next instruction is fetched than it would have been with no branch trouble. Fill and drain cycles at the loop's edges are the same for every policy, so they are ignored.

> [!question] Entry Prediction  
> A loop runs 10 iterations. Its closing branch is taken 9 times and not taken once, on the last pass. From last unit, a taken branch that was fetched past sequentially costs 2 cycles. A *stall-on-every-branch* policy (freeze fetching until each branch resolves) also costs 2 cycles per branch, taken or not.
>
> Commit to numbers: how many cycles does the loop lose under (a) stall-on-every-branch, and (b) the policy "always keep fetching in order and flush if wrong"? How much better do you expect (b) to be?
>
> > [!check]- Answer & Why  
> > (a) $10 \times 2 = 20$ cycles. (b) $9 \times 2 + 1 \times 0 = 18$ cycles. The "keep fetching in order" guess is wrong on exactly the 9 taken passes, so it saves only 2 cycles out of 20. Most people expect a large win. The reason there isn't one is that the closing branch of a loop is mostly taken, so a guess of "not taken" is mostly wrong.

### Concrete-to-Abstract Model

**Concrete case.** Here is the loop, written for the same load/store register machine as earlier chapters. `r1` walks through a 10-word array (4 bytes per element), `r4` holds the end address, which is $\text{base} + 10 \times 4$.

```text
loop:  lw    r2, 0(r1)      # 1: load element
       addi  r5, r5, 1      # 2: count elements (independent of the rest)
       add   r3, r3, r2     # 3: running sum (lw result is 2 instructions back)
       addi  r1, r1, 4      # 4: step pointer to next element
       bne   r1, r4, loop   # 5: jump back unless r1 equals the end address
after: sw    r3, 0(r6)      # runs once, after the loop
```

Here is one taken pass of `bne` under **predict not-taken**, which means fetching the next instruction in address order as if the branch were not there. `✗` marks a wrong-path instruction replaced by a bubble at the end of cycle 3, when the branch resolves in EX.

| Cycle | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| `bne` | IF | ID | EX | MEM | WB |  |
| `sw` (wrong path) |  | IF | ID | ✗ |  |  |
| instruction after `sw` (wrong path) |  |  | IF | ✗ |  |  |
| `lw` (loop top, correct) |  |  |  | IF | ID | EX |

Without branch trouble, `lw` would be fetched in cycle 2. It is fetched in cycle 4, so **2 cycles are lost**.

Notice what the wrong-path instructions did. They reached only IF and ID. Neither one wrote a register (that happens in WB) or memory (that happens in MEM).

### Structure: where each guess costs cycles

The next diagram shows the second static rule. Branch offsets are signed numbers, and the top bit has negative weight. A **backward branch** has a negative offset, so its target address is lower than its own address. This is the shape of a loop-closing branch. A **forward branch** has a non-negative offset and jumps ahead, which is the shape of an "if" that skips some code. The rule **backward-taken, forward-not-taken** (BTFN) guesses taken for backward branches and not taken for forward ones. It reads only the offset's sign bit, which is already in the instruction.

```mermaid
flowchart TD
  A["Cycle 2: branch is in ID and decoded"] --> B{"Offset sign bit"}
  B -->|"1: backward"| C["Guess taken: redirect fetch to the target next cycle"]
  B -->|"0: forward"| D["Guess not-taken: keep fetching in order"]
  C --> E["Cycle 3: branch in EX compares registers"]
  D --> E
  E --> F{"Guess matches actual outcome?"}
  F -->|"yes"| G["Right guess: lost 1 if taken, 0 if not taken"]
  F -->|"no"| H["Flush wrong-path instructions: lost 2 in total"]
```

**Why does a correct "taken" guess still cost 1 cycle?** In cycle 2, the fetch stage fetches the next instruction in order. The hardware cannot yet know that the instruction in ID is a branch. It learns that, and computes the target address with an adder in ID, only at the end of cycle 2. The earliest it can fetch the target is cycle 3. This extra adder in ID is an assumption of design A with BTFN.

**Cost table for design A (cycles lost per branch):**

| Policy | Branch taken | Branch not taken |
| --- | --- | --- |
| Stall every branch | 2 | 2 |
| Predict not-taken | 2 | 0 |
| Guess taken (backward) | 1 | 2 |
| Guess not-taken (forward) | 2 | 0 |

> **Invariant.** A wrong guess costs *(the stage where the true next address becomes known) − 1* cycles, which is 2 when resolving in EX. A right guess costs 0 if it needs nothing beyond fetching in order. It costs 1 if it needs the target address, because that exists only after ID.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: the ten-iteration loop, all policies

Step by step, with the reason for each line:

| Policy | Calculation | Cycles lost |
| --- | --- | --- |
| Stall every branch | 10 branches × 2 (cost does not depend on outcome) | **20** |
| Predict not-taken | 9 taken × 2 + 1 not-taken × 0 | **18** |
| BTFN (`bne` is backward, so guess taken) | 9 taken × 1 + 1 not-taken × 2 | **11** |

BTFN wins here. Its 9 right guesses each cost 1, and its single wrong guess is the loop exit.

> [!warning] Misconception: "Predict not-taken is free for a loop-closing branch"  
> It would be free only if the branch were mostly *not* taken. The table shows 18 cycles lost, within 2 cycles of stalling. A "free" policy is one whose guesses are usually right, and a loop-closing branch makes this guess wrong on every pass but the last. The rule that costs nothing in general (keep fetching in order) is the wrong rule for this particular branch.

#### Misconception repair: "A wrong guess corrupts the program's result"

Look back at the timeline. When `bne` resolves in EX, the two wrong-path instructions sit in IF and ID. Registers change only at WB and memory only at MEM, so neither wrong-path instruction has changed any state. The flush turns them into bubbles, and the program continues exactly as if they had never been fetched. **A wrong guess costs time, never correctness.**

The safety depends on a condition. Resolution must happen before any wrong-path instruction reaches a state-changing stage. A pipeline that resolved branches so late that a wrong-path `sw` had already reached MEM would need extra protection.

#### Worked example 2: resolving in ID, and what it costs (design B)

Move the comparison into ID. Registers are read in ID anyway, so add a comparator there. Equality is just 32 XORs (each flags a differing bit pair) combined by a NOR-style reduction. Keep the target adder in ID too. At the end of cycle 2, both the outcome and the target are known, so no guess is needed.

- **Taken:** the instruction fetched in cycle 2 was wrong, so $1$ cycle is lost.
- **Not taken:** fetching in order was right, so $0$ cycles are lost.

This is cheaper than design A's 2-cycle penalty. But the branch now needs its operands **one stage earlier**, and the forwarding built for EX inputs does not reach ID. Trace `addi r1` directly followed by `bne r1, r4`:

| Cycle | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `addi r1` | IF | ID | EX | MEM | WB |  |  |
| `bne` |  | IF | ID (r1 not ready) | ID (compare, forwarded) | EX | MEM | WB |
| `sw` (wrong path) |  |  | IF | IF (held) | ✗ |  |  |
| `lw` (loop top) |  |  |  |  | IF | ID | EX |

`addi` produces `r1` at the end of cycle 3, but `bne` needs it *during* cycle 3. So `bne` repeats ID for one cycle (a **stall**) and takes `r1` from the EX/MEM pipeline register through a **new bypass path into the ID comparator**. `lw` is fetched in cycle 5 instead of 3, so 2 cycles are lost: 1 stall and 1 redirect.

**Extra stalls for a branch that compares in ID, by dependence distance:**

| Producer of the compared register | Distance 1 | Distance 2 | Distance 3 |
| --- | --- | --- | --- |
| ALU instruction (ID compare) | 1 stall | 0 | 0 |
| `lw` (ID compare) | 2 stalls | 1 stall | 0 |
| ALU, for comparison: EX compare (design A) | 0 | 0 | 0 |
| `lw`, for comparison: EX compare (design A) | 1 (load-use) | 0 | 0 |

Distance 3 and above needs a MEM/WB bypass into ID. ID resolution costs about **one extra stall cycle in every dependent case**, plus two new bypass paths.

Our loop has `addi r1` adjacent to `bne` in all 10 iterations: $10 \times 1 + 9 \times 1 = 19$ cycles lost. That is **worse** than BTFN's 11 in design A.

> [!question] Faded step 1: a loop with two branches  
> Design A, 10 iterations. The loop body from before gains a forward branch, `beq r2, r0, skip`, that jumps over the `add` when the loaded element is zero. Assume an independent instruction sits between the `lw` and the `beq`, so there is no data stall. The `beq` is taken in 4 of the 10 iterations. The closing `bne` behaves as before. That is 20 branches in total. The stall row is done for you. Fill in predict not-taken and BTFN.
>
| Policy | Forward `beq` (10×) | Closing `bne` (10×) | Total |
| --- | --- | --- | --- |
| Stall every branch | 10 × 2 = 20 | 10 × 2 = 20 | 40 |
| Predict not-taken | ? | ? | ? |
| BTFN | ? | ? | ? |
>
> > [!check]- Answer & Why  
> > **Predict not-taken:** forward `beq` is wrong only when taken: $4 \times 2 = 8$. Closing `bne` is $9 \times 2 = 18$. Total **26**.  
> > **BTFN:** the forward `beq` is guessed not-taken, which is the same guess as above, so $8$. The closing `bne` is guessed taken: $9 \times 1 + 1 \times 2 = 11$. Total **19**.  
> > BTFN's whole advantage over predict not-taken (26 − 19 = 7) comes from the backward branch. The rules agree on forward branches.

> [!question] Faded step 2: is ID resolution worth it in time?  
> Back to the single-branch loop (50 instruction-cycles of work, fill/drain ignored). Reorder the loop so `addi r1, r1, 4` is the *second* instruction. It is then 3 back from `bne`, giving design B **0** data stalls. Design A with BTFN has a clock period of 1.00 ns. Design B's longer ID stage (register read, bypass mux, comparator, and target adder in one stage) forces a period of 1.10 ns. These numbers are invented for illustration. Compute total time, using $T = \text{cycles} \times \text{period}$, for both.
>
> > [!check]- Answer & Why  
> > Design A, BTFN: $(50 + 11) \times 1.00 = 61$ ns.  
> > Design B, reordered: lost cycles are $9 \times 1 = 9$, so $(50 + 9) \times 1.10 = 64.9$ ns.  
> > Design B loses despite using fewer cycles. This echoes the lesson of *Clock Period, CPI, and the Cost of One Long Cycle*: one slow stage sets the period for **every** cycle. Design B breaks even only if its period grows by less than about $61/59 \approx 1.034$, or 3.4%.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> In your own words, explain (a) why a wrong static guess in design A never changes the registers or memory, and (b) what single property of the pipeline this depends on.
>
> > [!check]- Answer & Why  
> > (a) When the branch resolves in EX, the wrong-path instructions occupy only IF and ID. Registers are written in WB and memory in MEM, so these instructions have changed nothing. The flush converts them to bubbles. (b) It depends on the branch resolving **before any wrong-path instruction reaches a state-changing stage** (MEM for stores, WB for register writes). If resolution came late enough that a wrong-path store reached MEM, the damage would be done before the flush.

> [!question] Exit Check 2: novel application  
> A search loop runs 8 iterations with no match found. It has two branches per iteration. The forward early-exit `beq r2, r6, found` is never taken. The backward closing `bne` is taken 7 times and not taken once. The `lw` that loads `r2` sits immediately before the `beq`.
>
> (a) In design A, how many cycles are lost to branches under stall-every-branch, predict not-taken, and BTFN? Ignore the `lw`-to-`beq` data stall for this part.  
> (b) In design B, how many stall cycles does the `lw`-to-`beq` adjacency cost per iteration, compared with design A? Over 8 iterations, does design B's saving on the closing branch cover it?
>
> > [!check]- Answer & Why  
> > (a) **Stall:** $16 \times 2 = 32$. **Predict not-taken:** forward $8 \times 0 = 0$, backward $7 \times 2 = 14$, total **14**. **BTFN:** forward guessed not-taken and right, so $0$. Backward $7 \times 1 + 1 \times 2 = 9$. Total **9**.  
> > (b) A `lw` adjacent to a branch that compares in ID costs **2** stalls, versus **1** (an ordinary load-use stall) in design A. That is 1 extra cycle per iteration, so 8 extra over the loop. Design B's saving is on the closing branch: $9$ (design A, BTFN) versus $7 \times 1 = 7$ (design B), a gain of 2. The net result is design B **6 cycles worse** (8 lost, 2 gained), before even counting a possibly longer clock period.

### Retention Anchors

**Core primitives**

- **Static prediction:** a fixed guess rule, never changing with program history.
- **Predict not-taken:** keep fetching in order. It needs no extra information, so a right guess costs 0.
- **Backward-taken, forward-not-taken (BTFN):** read the offset's sign bit and guess taken for backward (loop-closing) branches and not taken for forward (skip) branches.
- **Resolving in ID:** compare registers and compute the target in ID, so the outcome is known one stage earlier.

**Causal edges**

- Wrong-path instructions reach only IF and ID before the flush, so a wrong guess costs time and never changes results.
- A taken guess needs the target address, which exists only after the instruction is decoded, so a right "taken" guess costs 1 cycle, not 0.
- Loop-closing branches are taken on all but the last pass, so predict not-taken loses nearly as much as stalling (18 versus 20 cycles on a ten-iteration loop), while BTFN loses 11.
- Comparing in ID shortens the penalty by 1 cycle but needs operands one stage earlier, adding a stall in each dependent case plus new bypass paths into ID.
- A longer ID stage can raise the clock period for every cycle, so fewer cycles lost does not guarantee less time.

**Boundary conditions**

- Guessing taken helps only if the target is available early. If the target were computed in EX, a taken guess would arrive no sooner than resolution itself.
- BTFN's results depend on the branch mix. A forward branch taken 9 times in 10 is guessed wrong 9 times in 10, and no fixed rule can adapt to that.
- A comparator in ID handles equality cheaply. Magnitude compares need a subtraction, which is slower.
- Safe flushing assumes branches resolve before any wrong-path instruction reaches MEM or WB.

**Next unit:** *Dynamic Prediction with 1-Bit and 2-Bit Counters* lets the guess change based on what each branch did before, which addresses the "fixed rule cannot adapt" boundary above.

## Dynamic Prediction with 1-Bit and 2-Bit Counters

## Dynamic Prediction with 1-Bit and 2-Bit Counters

### Advance Organizer

**Goal:** given a branch's history of outcomes, step a 1-bit and a 2-bit predictor through it by hand and count the wrong guesses.

**Two refreshers:**

- **Static prediction** (ch06.it02) guesses using a fixed rule, such as "backward branches are taken", and resolving a branch earlier in the pipeline shrinks the cost of a wrong guess.
- A **finite state machine** (FSM, ch03.it05) stores a state, computes the next state from that state and an input, and changes only at the clock edge.

**When this applies:** the pipeline must choose which instruction to fetch before it knows whether a branch is **taken** (T, jump to the target) or **not taken** (N, continue to PC + 4). **Dynamic prediction** means guessing from what that branch did earlier in this same run of the program.

**Scope:** we predict only the direction, T or N. Assume the processor already knows that the instruction is a branch and where it goes. The next unit removes that assumption.

### Start with a concrete branch

```c
for (run = 0; run < 2; run++)
    for (i = 0; i < 4; i++)
        total = total + a[i];
```

Suppose the inner loop ends in a backward branch that means "go round again". In each run it is taken three times, then not taken once on exit. Across both runs, its outcome string is **TTTNTTTN**.

> [!question] Entry Prediction  
> A predictor remembers only the last outcome and guesses that it will happen again. It starts by guessing N. TTTNTTTN contains only two N's. How many guesses are wrong?

> [!check]- Answer & Why  
> **Four**, at positions 1, 4, 5 and 8. Each loop exit (position 4 or 8) is a surprise. The exit also overwrites the memory with N, so the first branch of the next run (position 5) is wrong too. Position 1 is wrong because of the starting guess. One unusual outcome can cost two wrong guesses.

### Conceptual Why + Worked Example

#### Where the memory lives

A **branch history table** (BHT) is a small, fast table inside the processor. Each entry holds a few bits describing how a branch has behaved.

The branch's address (its PC) chooses the entry. Instructions here are 4 bytes and aligned, so the lowest two PC bits are always 00. A 4-entry table therefore uses the next two bits, PC bits 3 to 2.

```mermaid
flowchart LR
    PC["Branch PC"] -->|"bits 3..2"| BHT["Branch history table<br/>entries 0 to 3"]
    BHT -->|"stored bits"| G["Guess T or N"]
    R["Branch resolves:<br/>real outcome"] -->|"update same entry"| BHT
```

The guess is read early, and the entry is updated later, when the real outcome is known. In this unit, assume each update finishes before that branch is guessed again.

#### Design 1: the last-outcome (1-bit) predictor

A **last-outcome predictor** stores one bit per entry: 0 means N, 1 means T.

1. **Guess** the stored bit.
2. **Compare** it with the real outcome.
3. **Store** the real outcome, whether or not the guess was right.

#### Design 2: the 2-bit saturating counter

A **2-bit saturating counter** holds a number from 0 to 3. T adds 1 and N subtracts 1. "Saturating" means it stops at the ends: 3 + 1 stays 3, and 0 − 1 stays 0. It guesses T when the value is 2 or 3.

**Four-state anchor diagram:**

```mermaid
stateDiagram-v2
    direction LR
    SN : 00 strong N (guess N)
    WN : 01 weak N (guess N)
    WT : 10 weak T (guess T)
    ST : 11 strong T (guess T)
    SN --> SN : N
    SN --> WN : T
    WN --> SN : N
    WN --> WT : T
    WT --> WN : N
    WT --> ST : T
    ST --> WT : N
    ST --> ST : T
```

**Why two bits help:** from a strong state, one odd outcome only weakens the counter. The guess stays the same unless a second outcome pushes it across the middle.

#### Worked trace of TTTNTTTN

Start states are choices we make here: 1-bit starts at N, and 2-bit starts at WN (01). Each row shows the state **before** the guess. ✗ marks a wrong guess.

| # | Real | 1-bit guess | 2-bit state → guess | Why the 2-bit counter moves |
| --- | --- | --- | --- | --- |
| 1 | T | N ✗ | WN → N ✗ | up to WT |
| 2 | T | T | WT → T | up to ST |
| 3 | T | T | ST → T | stays at the top |
| 4 | N | T ✗ | ST → T ✗ | down only to WT |
| 5 | T | N ✗ | WT → **T** | **still guesses T**, then up to ST |
| 6 | T | T | ST → T | stays |
| 7 | T | T | ST → T | stays |
| 8 | N | T ✗ | ST → T ✗ | down to WT |

**Totals:** 1-bit has 4 wrong guesses, and 2-bit has 3. Row 5 is the whole difference. After the first run, each further run costs the 1-bit design two wrong guesses and the 2-bit design one.

#### Two misconceptions to remove

**"A 2-bit counter reverses its guess after any single miss."** Row 4 disproves this: ST saw one N and still guessed T. The opposite slogan, "it always takes two misses to reverse", is also wrong. From a **weak** state (WN or WT), one miss does reverse the guess, as in row 1.

**"The predictor knows the loop runs 4 times."** It never sees `i < 4`. It receives only the branch's address and outcomes. That is why it is surprised at row 4 and again at row 8. A loop bound typed in by a user would look exactly the same to it, given the same outcomes.

#### The counter as hardware

This reconnects to FSM synthesis (ch03.it06). Call the state bits $S_1 S_0$ and the real outcome $T$ (1 = taken). The guess is simply $S_1$. It depends only on the state, so this is a Moore output.

| $S_1 S_0 T$ | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Next $N_1 N_0$ | 00 | 01 | 00 | 10 | 01 | 11 | 10 | 11 |

$N_1$ is 1 for inputs 011, 101, 110 and 111, which is whenever at least two of the three inputs are 1:

$$
N_1 = S_1 S_0 + S_1 T + S_0 T
$$

### Faded Example

A loop with 3 iterations, run twice, gives **TTNTTN**. Use the same start states (1-bit N, 2-bit WN).

> [!question] Fill rows 4 to 6, then total both designs
>
| # | Real | 1-bit guess | 2-bit state → guess |
| --- | --- | --- | --- |
| 1 | T | N ✗ | WN → N ✗ |
| 2 | T | T | WT → T |
| 3 | N | T ✗ | ST → T ✗ |
| 4 | T | ? | ? |
| 5 | T | ? | ? |
| 6 | N | ? | ? |

> [!check]- Answer & Why
>
| # | Real | 1-bit guess | 2-bit state → guess |
| --- | --- | --- | --- |
| 4 | T | N ✗ (stored the N from row 3) | WT → T (one N only weakened it) |
| 5 | T | T | ST → T |
| 6 | N | T ✗ | ST → T ✗ |
>
> Totals: **1-bit 4, 2-bit 3**.

> [!question] Finish the circuit  
> Using the truth table above, write a sum-of-products expression for $N_0$ and simplify it.

> [!check]- Answer & Why  
> $N_0 = 1$ for $S_1 S_0 T$ = 001, 100, 101 and 111. Pair adjacent cases:
>
> - 001 and 101 give $\overline{S_0}\,T$.
> - 100 and 101 give $S_1\overline{S_0}$.
> - 101 and 111 give $S_1 T$.
>
> $$
> N_0 = S_1\overline{S_0} + \overline{S_0}\,T + S_1 T
> $$
>
> Each pair drops the one variable that changes within it. In hardware, the two bits $N_1 N_0$ are written back into the chosen table entry at a clock edge.

### Boundary Conditions & Failure Modes

#### Strict alternation: TNTNTNTN

The last outcome is always the opposite of the next one, so a 1-bit predictor starting at N gets **all 8 wrong**.

A 2-bit counter depends on where it starts:

| Start | States visited | Wrong out of 8 |
| --- | --- | --- |
| WN | WN, WT, WN, WT, … | 8 |
| WT | WT, ST, WT, ST, … | 4 |

The pattern is perfectly regular, but neither design stores the *order* of past outcomes. More elaborate predictors can use that order.

#### Two branches sharing one entry

The table has no record of which branch wrote an entry. In a 4-entry table, addresses 0x40 and 0x50 both have bits 3 to 2 equal to 00, so they share entry 0.

Let branch A (0x40) always be T and branch B (0x50) always be N, running A, B, A, B. A shared 2-bit counter starting at WN bounces between WN and WT and gets **every guess wrong**. With separate entries, each starting at WN, only A's first guess would be wrong.

Sharing is harmless or even helpful when both branches lean the same way. A larger table makes sharing less likely but cannot rule it out in a large program.

#### "Dynamic" does not mean "always better"

On TTTNTTTN, the static backward-taken rule is wrong only twice (the two exits), beating both designs here because they pay for warm-up. Dynamic prediction earns its hardware on branches whose usual direction cannot be guessed from whether they jump backward or forward.

Some textbooks and processors also wire a 2-bit state machine's arrows differently. Check the diagram you are given before tracing.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before trying these.

> [!question] Problem: trace and cost  
> The outcome string is **TTNTTTNN**. The 1-bit predictor starts at N, and the 2-bit counter starts at SN (00).
>
> 1. Count the wrong guesses for each.
> 2. With a 2-cycle branch penalty per wrong guess, how many cycles does each lose?

> [!check]- Answer & Why  
> **1-bit:** guesses are N, T, T, N, T, T, T, N. Wrong at positions 1, 3, 4 and 7, for **4**.
>
> **2-bit:** states before each guess are SN, WN, WT, WN, WT, ST, ST, WT. Guesses are N, N, T, N, T, T, T, T. Wrong at 1, 2, 3, 4, 7 and 8, for **6**.
>
> **Cycles lost:** 4 × 2 = **8** and 6 × 2 = **12**.
>
> The 2-bit design does worse here. Starting at SN costs extra warm-up, the early N arrives before the counter has become strong, and the final NN takes it two steps to follow. Extra memory of this kind resists change, which helps only when the change is a one-off.

> [!question] Transfer: a new situation  
> A 2-bit table has **16 entries**, chosen by PC bits 5 to 2. Branch P is at 0x1008 (always T), Q is at 0x1048 (always N), and R is at 0x104C.
>
> 1. Which branches share an entry?
> 2. All counters start at WN. P and Q execute as P, Q, P, Q, P, Q. How many guesses are wrong?
> 3. Does growing the table to 32 entries (bits 6 to 2) separate the pair?

> [!check]- Answer & Why
>
> 1. The low byte 0x08 is 0000 1000, so bits 5 to 2 are 0010 (entry 2). 0x48 is 0100 1000, also entry 2. 0x4C is 0100 1100, giving entry 3. **P and Q share**; R does not.
> 2. **All 6 are wrong.** P moves the shared counter from WN to WT, then Q moves it back to WN, over and over. Each branch is perfectly predictable alone, but each undoes the other's training.
> 3. **Yes.** With bits 6 to 2, 0x08 gives 00010 (entry 2) and 0x48 gives 10010 (entry 18). Bit 6 is where the two addresses differ. Only P's first guess would then be wrong.

### Retention Anchors

**Decision triggers**

- When given an outcome string, first write down the **starting state**. Without it the count is undefined.
- When given several branches, first work out **which entry each one uses**. Then trace each entry in time order.

**Invariants**

- For every row: read the state, guess, compare, then update.
- The 1-bit predictor stores the latest outcome.
- The 2-bit counter moves at most one step per outcome, and its high bit is the guess.

**Common traps**

- Updating before guessing, which makes every guess look right.
- Flipping ST straight to a not-taken guess after one N.
- Assuming that one miss never flips a weak state.
- Assuming the predictor can see the loop bound.
- Assuming that 2-bit always beats 1-bit or a static rule.

## Branch Target Buffer and Effective CPI

## Branch Target Buffer and Effective CPI

### Advance Organizer

**Where you are.** Chapter 6 (Control Hazards and Branch Prediction), unit 38 of 55. You can already predict whether a branch will be taken. This unit asks what else the front of the pipeline needs, and how to total up all the stall cycles into one honest performance number.

**Two refreshers.**

- From *Dynamic Prediction with 1-Bit and 2-Bit Counters*: a table of small counters remembers each branch's recent outcomes and guesses *taken* or *not taken*.
- From *Clock Period, CPI, and the Cost of One Long Cycle*: run time = instructions × CPI × clock period.

**The problem.** "Taken" is only half of an answer. A taken branch jumps to a *target*, the address where execution continues. Fetch must name the next address before the current cycle ends, so it needs a direction and a target at the same moment.

**Three ideas, defined as they arrive.**

| New term | Plain meaning |
| --- | --- |
| Branch target buffer (BTB) | A small table, looked up during fetch, that remembers "the branch at address A jumped to address B last time" |
| Misprediction rate | Mispredicted branches ÷ total branches |
| CPI with stall sources | CPI = 1 + (extra stall cycles per instruction), summed over each cause of stalls |

**Defaults for this unit** (stated so nothing is hidden): a classic 5-stage in-order pipeline (IF, ID, EX, MEM, WB) with forwarding. Branches resolve in EX, so a mispredicted branch flushes the 2 wrong-path instructions behind it, a penalty of 2 cycles. A load-use hazard costs 1 bubble. Stall sources never overlap.

---

> [!question] Entry Prediction  
> A branch sits at address `0x100`. Its target is `0x180`. Suppose the direction predictor is *perfect*: it always says "taken" for this branch, and it is always right. The pipeline has no other help. Does fetch still waste any cycles on this branch? Commit to yes or no, and name the thing fetch does not yet know.

> [!check]- Answer & Why  
> **Yes, 1 wasted cycle.** During the fetch cycle, fetch holds only the *address* `0x100`. The jump distance is a field inside the instruction's bits, and those bits are only decoded in the next stage (ID), where an adder computes the target. Until then, fetch cannot say where "taken" leads. Fetch has already started fetching the next sequential instruction, `0x104`, which will be thrown away.
>
> A perfect direction predictor fixes *whether* to jump, but not *where*.

---

### Concrete-to-Abstract Model

**Concrete case: no BTB.** The branch at `0x100` is taken to `0x180`, and the direction is predicted correctly.

| Cycle | IF (fetch) | ID (decode) | EX |
| --- | --- | --- | --- |
| 1 | `beq` at `0x100` | — | — |
| 2 | `0x104` (guess: next in line) | `beq`: offset decoded, target `0x180` computed | — |
| 3 | `0x180` (correct; `0x104` squashed) | bubble | `beq` |

Fetch spent cycle 2 on `0x104`, which is the wrong path. That slot is the bubble. **Every taken branch pays 1 cycle**, even when predicted perfectly.

**Concrete case: with a BTB.** The BTB is a small table that fetch consults *using the current PC*. Each row pairs a branch's address with its last-known target:

| Branch address | Target address |
| --- | --- |
| `0x100` | `0x180` |
| `0x2A4` | `0x240` |

In cycle 1, fetch looks up `0x100`. Finding a row does two jobs:

1. It tells fetch "an instruction here has jumped before."
2. It supplies the target `0x180` immediately.

If the direction predictor also says *taken*, the next PC is `0x180` and cycle 2 fetches the right instruction. No bubble.

**Structural picture.**

```mermaid
flowchart LR
  PC["PC (current address)"] --> BTB["BTB: branch address to target address"]
  PC --> BHT["Direction predictor: taken or not taken"]
  PC --> P4["PC + 4 (next in line)"]
  BTB -->|"row found, target"| SEL{"Row found AND predicted taken?"}
  BHT -->|"taken?"| SEL
  P4 --> SEL
  SEL -->|"yes: use stored target"| NPC["Next PC"]
  SEL -->|"no: use PC + 4"| NPC
  NPC --> PC
```

**Invariant.** Fetch needs two answers within one cycle: *which way* (direction predictor) and *where to* (BTB). If either is missing, fetch falls back to PC + 4. The first time a taken branch ever runs, no row exists. Fetch guesses PC + 4 and is wrong, so the full penalty is paid once. When the branch resolves, its address and target are written into the BTB.

---

**Now the cost model: CPI with stall sources.** Ideal CPI is 1: one instruction finishes per cycle once the pipeline is full. Each stall adds cycles on top.

**Anchor:** 100 instructions, 20 of them branches, 4 of those mispredicted, plus 15 load-use bubbles.

- Misprediction rate = $4 \div 20 = 0.20$, or 20% of *branches*. (Per instruction it is $4 \div 100 = 4\%$. Keep the two denominators apart.)

| Stall source | Events | Cycles each | Stall cycles |
| --- | --- | --- | --- |
| Load-use bubble | 15 | 1 | 15 |
| Mispredicted branch | 4 | 2 | 8 |
| **Total** |  |  | **23** |

$$
\text{CPI} = \frac{100 + 23}{100} = 1.23
$$

**The general form,** with $f_{lu}$ the load-use bubbles per instruction, $f_{br}$ the branch fraction, $r$ the misprediction rate, and $P$ the penalty in cycles:

$$
\text{CPI} = 1 + f_{lu}\cdot 1 + f_{br}\cdot r\cdot P = 1 + 0.15 + (0.20)(0.20)(2) = 1.23
$$

**Spiral link: a weighted average (ch00.it06).** The same CPI comes from counting instruction classes:

| Class | Count | Cycles each | Cycles |
| --- | --- | --- | --- |
| Plain | 81 | 1 | 81 |
| Followed by a load-use bubble | 15 | 2 | 30 |
| Mispredicted branch | 4 | 3 | 12 |
| **Total** | **100** |  | **123** |

$123 \div 100 = 1.23$. ✔

**Spiral link: time (ch04.it06).** With a 0.5 ns clock period (2 GHz):

$$
\text{time} = 100 \times 1.23 \times 0.5\ \text{ns} = 61.5\ \text{ns}
$$

An ideal run would take 50 ns. The stalls cost 11.5 ns, a 23% slowdown.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: what does the BTB buy?

Same program as the anchor. Of the 16 correctly predicted branches, 10 are taken. The clock is 0.5 ns.

1. **Stalls from loads and mispredictions:** $15 + 4\times 2 = 23$ cycles. *Why:* these are unchanged by the BTB, since a wrong guess still flushes 2 instructions.
2. **Without a BTB:** each of the 10 correct taken branches pays 1 bubble waiting for decode to produce the target, so $10$ extra cycles. *Why:* this is the cycle table above, repeated 10 times.
3. **CPI without BTB:** $(100 + 23 + 10) \div 100 = 1.33$.
4. **CPI with BTB:** those 10 bubbles vanish because the target arrives during fetch, so $1.23$.
5. **Time per 100 instructions:** $133 \times 0.5 = 66.5$ ns versus $123 \times 0.5 = 61.5$ ns. Speedup $= 1.33 \div 1.23 \approx 1.08$, about 8% faster.

*Why this matters:* the BTB does not make predictions more accurate. It removes a cost that accuracy alone cannot remove.

#### Faded example

> [!question]  
> A program has 200 instructions: 40 load-use bubbles (1 cycle each) and 30 branches. A BTB is present. The misprediction rate is 10%. The pipeline resolves branches late enough that the penalty is **3 cycles**.
>
> **Step 1 (given):** mispredictions $= 30 \times 0.10 = 3$.  
> **Step 2:** How many stall cycles come from mispredictions?  
> **Step 3:** How many stall cycles in total?  
> **Step 4:** What is the CPI?

> [!check]- Answer & Why  
> **Step 2:** $3 \times 3 = 9$ cycles. Each misprediction flushes 3 wrong-path instructions.  
> **Step 3:** $40 + 9 = 49$ cycles. The sources are added because we assumed they never overlap.  
> **Step 4:** $\text{CPI} = (200 + 49) \div 200 = 1.245 \approx 1.25$.
>
> Check by formula: $1 + 40/200 + (30/200)(0.10)(3) = 1 + 0.20 + 0.045 = 1.245$. ✔ Notice that loads here cost more than branches. Always tally *every* source before deciding which one to optimize.

#### Misconception repair

> [!question]  
> **Spot the flaw (1).** A classmate says: "Fetch already knows the branch target, since it's written in the instruction. So a good direction predictor is all the front end needs." Find the error.

> [!check]- Answer & Why  
> The target is written in the instruction's bits, but at the moment fetch must choose the next address, it holds only the **PC**. The instruction is still arriving, and it is decoded a stage later. Fetch cannot even tell *that* the instruction is a branch. The BTB solves both problems: finding a row for this PC means "branch," and the row stores the target. Without it, every taken branch costs a bubble (10 bubbles, or +0.10 CPI, in the worked example).

> [!question]  
> **Spot the flaw (2).** "Our predictor is 95% accurate, so branches cost almost nothing, whatever the pipeline looks like." Test the claim with $f_{br} = 0.20$ and penalties of 2, 5, and 20 cycles.

> [!check]- Answer & Why  
> Mispredictions per instruction are $0.20 \times 0.05 = 0.01$. The cost is that number times the penalty:
>
| Penalty $P$ | Extra CPI $= 0.01 \times P$ | CPI (branches only) | Slowdown |
| --- | --- | --- | --- |
| 2 | 0.02 | 1.02 | 2% |
| 5 | 0.05 | 1.05 | 5% |
| 20 | 0.20 | 1.20 | 20% |
>
> The claim holds only for a shallow pipeline. The penalty is the number of wrong-path instructions in flight, so it grows with pipeline depth. A 5% error rate that costs 2% at $P=2$ costs 20% at $P=20$. Accuracy and penalty must be judged *together*.

#### Boundary conditions

- **The BTB can be wrong.** A branch whose target changes between executions (for example, one that jumps through a register) leaves a stale target in its row. A wrong target costs the same flush as a wrong direction and counts as a misprediction. The table is also finite, so some branches have no row.
- **The additive formula is for simple pipelines.** Processors that issue several instructions per cycle or run them out of order *overlap* stalls: work continues around a bubble, and several penalties can hide inside one another. Adding them up then overestimates the cost, and CPI can even fall below 1. The $1 + \ldots$ model is a tool for in-order, one-instruction-per-cycle designs.
- **Load-use and branch stalls are assumed not to overlap.** In a real run, a bubble can occur on a wrong path that is flushed anyway. We ignore that here.

---

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In two or three sentences, explain why a processor with a perfect direction predictor but no BTB still loses a cycle on every taken branch. Then say what the BTB changes about *when* the target becomes known.

> [!check]- Answer & Why  
> At fetch the processor holds only the PC, and the target is an offset inside the instruction bits that decode (ID) adds to the PC. So fetch must pick the next address a cycle before the target exists, and the sequential instruction it fetches instead is flushed. The BTB stores the target from the branch's last execution, so the target is known *during fetch*, one stage earlier than decode could supply it. Direction says whether to jump, and the BTB says where. Both are needed in the same cycle.

> [!question]  
> **Novel application.** A pipeline has a BTB, a 2 GHz clock (period 0.5 ns), and a misprediction penalty of 3 cycles. A program runs 500 instructions with 100 branches, a misprediction rate of 12%, and 50 load-use bubbles (1 cycle each).
>
> (a) Compute the CPI.  
> (b) Compute the run time.  
> (c) A redesign deepens the pipeline so the penalty becomes 6 cycles (everything else equal, including the clock). What are the new CPI and run time?  
> (d) A colleague proposes using the formula from (a) on a 4-wide out-of-order processor. Why might it be unreliable there?

> [!check]- Answer & Why  
> **(a)** Mispredictions: $100 \times 0.12 = 12$. Misprediction stalls: $12 \times 3 = 36$. Total stalls: $50 + 36 = 86$. $\text{CPI} = (500 + 86) \div 500 = 1.172$.
>
> **(b)** Cycles: $586$. Time: $586 \times 0.5 = 293$ ns.
>
> **(c)** Misprediction stalls double to $12 \times 6 = 72$. Total stalls: $50 + 72 = 122$. Cycles: $622$, so $\text{CPI} = 1.244$ and time $= 622 \times 0.5 = 311$ ns. That is about 6% slower, and only the branch term changed. Doubling the penalty doubles that term, which is the point of misconception 2: a deeper pipeline makes the same accuracy more expensive.
>
> **(d)** A wide out-of-order processor keeps executing other instructions while one waits, so stalls overlap and do not simply add. The formula would typically overestimate the cost. (A rigorous treatment of such machines is beyond this unit.)

---

### Retention Anchors

**Core primitives**

- Fetch needs a **direction** (taken or not) *and* a **target** (where to jump) before the cycle ends.
- **BTB:** a small table that fetch looks up by the current PC, storing the last-known target of each branch.
- **Misprediction rate** $= \text{mispredicted branches} \div \text{branches}$. Do not confuse it with mispredictions per instruction.
- $\text{CPI} = 1 + \sum(\text{events per instruction} \times \text{cycles each})$.
- Anchor: 100 instructions, 20 branches, 4 mispredicted, 15 load-use → 23 stall cycles → CPI 1.23.

**Causal edges**

- Target lives in instruction bits → known only after decode → without a BTB every taken branch loses 1 cycle.
- BTB row found + predicted taken → next PC chosen during fetch → no bubble.
- Penalty = wrong-path instructions flushed → deeper pipeline → larger penalty → the same accuracy costs more.
- Stalls add into total cycles → total cycles ÷ instructions = CPI → time = instructions × CPI × period.

**Boundary conditions**

- A stale or absent BTB row still costs a flush.
- The additive model assumes in-order, one-at-a-time issue and non-overlapping stalls. Wide or out-of-order machines overlap stalls.

**Next:** *Integrated Trace: A Loop with Every Hazard* (ch06.it05) puts load-use bubbles, branches, and these stall costs into a single cycle-by-cycle trace.

## Integrated Trace: A Loop with Every Hazard

## Integrated Trace: A Loop with Every Hazard

### Advance Organizer

**Goal.** Chart two iterations of an array-sum loop with every forward, stall and flush labeled. Then derive the loop's long-run CPI (cycles per instruction) and check it against your chart.

**Refreshers.**

- **Load-use hazard:** an instruction that needs a loaded value immediately after the load must wait one cycle, even with forwarding.
- **Branch target buffer (BTB) and effective CPI:** a BTB supplies a predicted branch target during fetch, and effective CPI adds the average lost cycles to the ideal value of 1.

**When this applies.** Use this procedure for a short loop on an in-order five-stage pipeline, where every memory access takes one cycle.

**Two new ideas.**

1. A **combined hazard-tracing procedure**, which handles data hazards and branch hazards on one chart.
2. **Steady-state loop CPI**, the CPI of the repeating pattern once start-up effects are over.

### The Loop and the Machine

`R1` to `R4` are registers. Each element is 4 bytes, `R1` starts at the first element, `R3` holds the address just past the last one, `R2` starts at 0, and the array has at least one element.

```plaintext
loop:
I1  LOAD  R4, 0(R1)     ; R4 = memory[R1 + 0]
I2  ADD   R2, R2, R4    ; sum = sum + element   (destination is written first)
I3  ADDI  R1, R1, 4     ; add the constant 4: point at next element
I4  BNE   R1, R3, loop  ; branch if R1 is not equal to R3
```

**Machine A** follows these rules:

| Feature | Rule |
| --- | --- |
| Stages | IF, ID, EX, MEM, WB, one instruction per stage |
| Forwarding | EX/MEM and MEM/WB pipeline registers feed EX |
| Register file | A value written in WB can be read by ID in the same cycle |
| Load-use | Detected in ID: hold IF and ID, send a bubble into EX |
| Branch | Predict not-taken; resolved in EX |
| Taken branch | Flush the two younger instructions |

> [!question] Entry Prediction  
> The loop has 4 instructions. Once it is running, how many cycles pass between fetching `I1` in one iteration and fetching `I1` in the next? Would swapping `I2` and `I3` change your answer?

> [!check]- Answer & Why  
> It takes **7 cycles**, not 4: 4 for the instructions, 1 load-use stall and 2 for flushing the taken branch. Swapping `I2` and `I3` gives **6**, because an unrelated instruction then fills the gap after the load. Counting instructions alone misses both effects.

### Conceptual Why: Follow the Values

Before charting, find who needs whose result. Each arrow below is a value or a decision that one instruction passes to another.

```mermaid
flowchart TD
    I1["I1: LOAD R4 from address R1"] -->|"R4, very next instruction"| I2["I2: ADD R2 = R2 + R4"]
    I3["I3: ADDI R1 = R1 + 4"] -->|"R1, very next instruction"| I4["I4: BNE R1, R3"]
    I2 -->|"R2, next iteration"| I2
    I3 -->|"R1, next iteration"| I1
    I3 -->|"R1, next iteration"| I3
    I4 -.->|"taken: decides next fetch"| I1
```

The chart is a **trace table** like the ones you built earlier: each column records where every instruction is during one clock cycle. Because this pipeline keeps instructions in order, an instruction's timing depends only on instructions ahead of it. So you can fill the chart one row at a time, top to bottom.

### The Procedure

1. **Write the machine's rules.** The same code gives different charts on different machines.
2. **List rows in fetch order,** including wrong-path instructions.
3. **For each source register, find its newest producer** and use the gap rule below.
4. **At each branch, compare prediction with outcome.** If wrong, kill the younger rows.
5. **Audit each column:** no stage may hold two instructions.
6. **Find the repeat distance** and divide by the instructions per iteration.

The **gap** is the consumer's EX cycle minus the producer's EX cycle, measured after any stalls:

| Gap | Producer is ADD or ADDI | Producer is LOAD |
| --- | --- | --- |
| 1 | Forward from EX/MEM | Too early: stall 1, so the gap becomes 2 |
| 2 | Forward from MEM/WB | Forward from MEM/WB |
| 3 or more | Read the register file | Read the register file |

### Worked Example: Two Iterations

Rows `a1` to `a4` are iteration 1 and `b1` to `b4` are iteration 2. `W1` and `W2` are whatever instructions sit after the loop. `id*` and `if*` mean "held in the same stage for another cycle", and `XX` means "flushed".

```plaintext
          1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16
a1 LOAD   IF  ID  EX  MEM WB
a2 ADD        IF  ID  id* EX  MEM WB
a3 ADDI           IF  if* ID  EX  MEM WB
a4 BNE                    IF  ID  EX  MEM WB
W1                            IF  ID  XX
W2                                IF  XX
b1 LOAD                               IF  ID  EX  MEM WB
b2 ADD                                    IF  ID  id* EX  MEM WB
b3 ADDI                                       IF  if* ID  EX  MEM WB
b4 BNE                                                IF  ID  EX  MEM WB
```

#### Iteration 1, with reasons

- **Cycle 3, stall detected.** `a2` needs `R4`, and the load directly ahead is only in EX. The data does not exist yet, so `a2` and `a3` hold during cycle 4 and a bubble enters EX.
- **Cycle 5, MEM/WB forward of `R4` to `a2`.** The gap is $5 - 3 = 2$.
- **Cycle 7, EX/MEM forward of `R1` to `a4`.** The gap is $7 - 6 = 1$. Without it, the branch would compare the old pointer.
- **Cycle 7, the branch is taken.** It was predicted not-taken, so `W1` and `W2` are wrong. Neither has reached MEM or WB, so killing them leaves memory and registers untouched.
- **Cycle 8, `b1` is fetched** from the branch target.

#### Iteration 2, with reasons

- **Cycle 9, `b1` reads `R1` from the register file.** `a3` wrote it in cycle 8. The flush pushed these instructions far enough apart that no forward is needed.
- **Cycle 11, `b2` is held again** (detected in cycle 10). This is the same load-use hazard.
- **Cycle 12, MEM/WB forward of `R4` to `b2`.** `b2` gets `R2` from the register file, since `a2` wrote it back in cycle 7.
- **Cycle 14, EX/MEM forward of `R1` to `b4`.**
- **Cycle 14, taken again.** Two more wrong-path instructions (fetched in cycles 13 and 14, not drawn) are flushed, and iteration 3 starts fetching in cycle 15.

### From Chart to CPI

`I1` is fetched in cycles **1, 8, 15**. The repeat distance is 7:

$$
7 = \underbrace{4}_{\text{instructions}} + \underbrace{1}_{\text{load-use stall}} + \underbrace{2}_{\text{flush}}
$$

$$
\text{steady-state CPI} = \frac{\text{cycles per iteration}}{\text{instructions per iteration}} = \frac{7}{4} = 1.75
$$

Flushed instructions never complete, so they do not count as instructions. Their cost appears only as cycles.

**Check against the chart.** For $N$ iterations, add 4 cycles to fill the pipeline, then 7 per iteration, then subtract 2 because the final branch is not taken and causes no flush:

$$
\text{cycles} = 4 + 7N - 2 = 7N + 2
$$

For $N = 2$ this gives 16, which matches the last WB on the chart. ✓

#### Refuting "the first iteration costs the same as every other"

Iteration 1 finishes in cycle **9**, while iteration 2 adds only **7** more (cycle 16). The first one pays to fill an empty pipeline. Whole-run CPI is $16/8 = 2.0$ for two iterations but $702/400 = 1.755$ for 100. It approaches 1.75 as the loop runs longer.

### Faded Example: Change the Order

Refute the idea that order does not matter. Move `ADDI` up one place:

```plaintext
I1  LOAD  R4, 0(R1)
I3  ADDI  R1, R1, 4
I2  ADD   R2, R2, R4
I4  BNE   R1, R3, loop
```

This is safe: the load has already read the old `R1`, and `ADD` does not use `R1`.

> [!question] Fill the missing steps (Machine A)
>
> 
>
```plaintext
          1   2   3   4   5   6   7
a1 LOAD   IF  ID  EX  MEM WB
a2 ADDI       IF  ID  EX  MEM WB
a3 ADD            ?
a4 BNE                ?
b1 LOAD                       ?
```
>
> 1. Finish rows `a3` and `a4`. Is there a stall?
> 2. Where does `a3` get `R4`, and where does `a4` get `R1`?
> 3. In which cycle is `b1` fetched?
> 4. What is the steady-state CPI, and the total for 2 iterations?

> [!check]- Answer & Why
>
> 
>
```plaintext
          1   2   3   4   5   6   7   8
a1 LOAD   IF  ID  EX  MEM WB
a2 ADDI       IF  ID  EX  MEM WB
a3 ADD            IF  ID  EX  MEM WB
a4 BNE                IF  ID  EX  MEM WB
b1 LOAD                           IF  ...
```
>
> 1. **No stall.** `ADD` is now two instructions behind the load.
> 2. `R4` comes from **MEM/WB** (gap $5-3=2$). `R1` also comes from **MEM/WB** (gap $6-4=2$).
> 3. **Cycle 7.** The branch resolves in cycle 6, after two wrong-path fetches in cycles 5 and 6.
> 4. The repeat distance is $7-1=6$, so CPI is $6/4 = 1.5$. The total is $6N+2 = 14$ cycles for $N=2$.
>
> Instruction count and clock period are unchanged, so steady-state time falls to $6/7$ of the original, about 14% less.

### Boundary Conditions and Failure Modes

#### A better predictor changes the pattern

Replace predict not-taken with a BTB plus a 2-bit counter. Assume the BTB starts empty, the counter starts at weakly not-taken, and the BTB entry is written when the branch first resolves as taken.

| Iteration (original order) | What happens at the branch | Repeat distance |
| --- | --- | --- |
| First | BTB has no entry: mispredict, 2 cycles lost | 7 |
| Middle | Correctly predicted taken | 5 |
| Last | Predicted taken, falls through: 2 cycles lost after the loop | does not repeat |

The steady-state CPI is now $5/4 = 1.25$. The data paths change too: with no flush separating iterations, `b1` needs `R1` from **MEM/WB** forwarding.

**Trap:** the first two iterations are not always representative. Keep charting until both the pipeline pattern and the predictor state repeat.

#### When one repeat distance is not enough

- **Different paths through the loop.** An `if` inside the loop can make iterations cost different amounts. You then need an average weighted by how often each path runs.
- **Slower memory.** This unit assumes every memory access takes one cycle. If a load stayed in MEM longer, the pipeline behind it would wait and these cycle counts would be too low.
- **Different hardware.** Removing a forwarding path or moving branch resolution changes the gap rule, so rewrite step 1 first.

### Exit Check (Unassisted Problem and Transfer)

> [!question] Unassisted problem: sum two arrays (Machine A)
>
> 
>
```plaintext
J1  LOAD  R4, 0(R1)
J2  ADD   R2, R2, R4
J3  LOAD  R5, 0(R6)
J4  ADD   R2, R2, R5
J5  ADDI  R6, R6, 4
J6  ADDI  R1, R1, 4
J7  BNE   R1, R3, loop
```
>
> 1. Chart two iterations, labeling every forward, stall and flush.
> 2. Derive the steady-state CPI and check it against your chart.
> 3. Reorder the instructions to remove every stall, and give the new CPI.

> [!check]- Answer & Why  
> Iteration 1 (rows are `a1` to `a7`):
>
> 
>
```plaintext
          1   2   3   4   5   6   7   8   9   10  11  12  13
a1 LOAD   IF  ID  EX  MEM WB
a2 ADD        IF  ID  id* EX  MEM WB
a3 LOAD           IF  if* ID  EX  MEM WB
a4 ADD                    IF  ID  id* EX  MEM WB
a5 ADDI                       IF  if* ID  EX  MEM WB
a6 ADDI                               IF  ID  EX  MEM WB
a7 BNE                                    IF  ID  EX  MEM WB
W1                                            IF  ID  XX
W2                                                IF  XX
```
>
> Iteration 2 has the same shape shifted by 11 cycles: `b1` is fetched in cycle 12 and `b7` writes back in cycle 24.
>
> - **Stalls:** `a2` waits for `R4`, and `a4` waits for `R5`.
> - **Forwards:** MEM/WB gives `R4` to `a2` (cycle 5) and `R5` to `a4` (cycle 8). EX/MEM gives `R1` to `a7` (cycle 11).
> - **A subtle one:** `a4` reads `R2` from the register file, not a forward. The stall stretched the gap from `a2` to $8-5=3$.
> - **Flush:** `W1` and `W2`, caused by the taken branch in cycle 11.
>
> **CPI:** $(7 + 2 + 2)/7 = 11/7 \approx 1.57$. The total is $4 + 11N - 2 = 11N + 2$, which is 24 for $N=2$. ✓
>
> **Reorder:** `J1, J3, J2, J4, J5, J6, J7`. Each load now has one instruction between it and its user, so there are no stalls. CPI is $(7+2)/7 = 9/7 \approx 1.29$.

> [!question] Transfer: resolve the branch earlier  
> Change Machine A so that `BNE` compares and redirects in **ID**, still predicting not-taken. A taken branch now flushes one instruction. EX/MEM can forward to the ID comparator, but a result still being computed in EX cannot. Find the steady-state CPI of the array-sum loop in its original order (`I1, I2, I3, I4`) and in the reordered form (`I1, I3, I2, I4`).

> [!check]- Answer & Why  
> **Original order: $7/4 = 1.75$.** The repeat distance is 4 instructions + 1 load-use stall + **1 branch data stall** + 1 flush. `BNE` reaches ID while `ADDI` is still computing `R1` in EX, so it must wait. The saved flush cycle is lost to this new stall.
>
> **Reordered: $5/4 = 1.25$.** `ADDI` is two instructions ahead of `BNE`, so its result is in EX/MEM when the branch needs it. The load-use stall is also gone, leaving 4 instructions + 1 flush.
>
> Earlier branch resolution pays off here only when the code order gives the branch its value in time.

### Retention Anchors

**Decision triggers**

- A load followed immediately by a user of its result means one stall.
- A source register means: find the newest producer, then compute the gap.
- A branch means: compare prediction with outcome before adding the next row.

**Invariants**

- One instruction per stage per cycle.
- Flushed instructions never change registers or memory.
- On Machine A: cycles per iteration = instructions + stall cycles + flush cycles.

**Common traps**

- Assuming instruction order cannot change the stall count.
- Using iteration 1's cost, including pipeline fill, as the per-iteration cost.
- Computing gaps before adding the stalls that come earlier.
- Charging the taken-branch penalty to a final branch that was correctly predicted not-taken.
- Assuming a better predictor or earlier resolution leaves the forwarding pattern unchanged.

## Chapter 6 Synthesis: Control Hazards and Branch Prediction

This chapter has one story. A branch makes fetch guess before the answer is known, and every wrong guess costs cycles. The units give you ways to lose fewer cycles: guess better, resolve earlier, and supply the target sooner. Then you add the costs up into CPI.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Branch enters the pipeline<br/>Fetch must pick the next PC now"] --> B["Fetch needs two things:<br/>DIRECTION (taken or not) and TARGET (where to)"]
    B --> C["Outcome is only known<br/>when the branch is RESOLVED"]
    C --> D["Resolve in EX:<br/>2 younger instructions are in IF and ID"]
    D --> E{"Was the guess right?"}
    E -->|"Wrong"| F["FLUSH: squash wrong-path instructions<br/>They never write registers or memory"]
    F --> G["Penalty = 2 cycles in this pipeline<br/>(more in a deeper pipeline)"]
    E -->|"Right"| H["No flush<br/>Cost 0 if the target is ready,<br/>else 1 cycle waiting for decode"]

    B --> I["DIRECTION guess"]
    I --> I1["Static: fixed rule<br/>not-taken or BTFN"]
    I --> I2["Dynamic: learns from history<br/>1-bit or 2-bit counter"]

    B --> J["TARGET supply:<br/>BTB lookup by PC during fetch"]
    J --> H

    C --> K["Resolve earlier in ID:<br/>penalty drops by 1"]
    K --> K1["Costs: operands needed sooner,<br/>extra stalls and bypass paths,<br/>possibly a longer clock period"]
    K --> G

    G --> L["Add stall events:<br/>load-use bubbles, mispredictions"]
    H --> L
    I1 --> E
    I2 --> E
    L --> M["CPI = 1 + sum of events per instruction x cycles each"]
    M --> N["Time = instructions x CPI x clock period"]
    K1 --> N
```

How to read the map:

- **Top path:** a branch forces a guess, and a wrong guess forces a flush.
- **Middle branches:** a predictor improves the direction guess, and a BTB supplies the target.
- **Bottom path:** CPI and time total up all the costs. Resolving earlier is a trade-off, because it can raise the clock period.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to avoid |
| --- | --- | --- | --- |
| **Taken vs. not-taken branch** (cost) | **Taken:** guess was "not taken" and the branch jumps, so squash the younger instructions in earlier stages. | **Not taken:** fetch kept going in order, so squash nothing. | Charging a penalty to *every* branch. |
| **Branch seen once vs. loop branch** | **Single branch:** charge once. | **Loop branch:** charge on *each* taken pass. | Charging a loop's branch once even though it is taken many times. |
| **Predict not-taken vs. BTFN** | **Not-taken:** simplest rule, needs no information, and a right guess costs 0. Fine for forward "skip" branches. | **BTFN:** read the offset's sign bit and guess taken for backward (loop) branches. | Using not-taken on a loop, which loses almost as much as stalling (18 vs. 20 cycles on 10 iterations). |
| **Static vs. dynamic prediction** | **Static:** fixed rule that never changes. | **Dynamic:** a counter learns from history. | Assuming dynamic always wins. It can lose to a static rule on some patterns. |
| **1-bit vs. 2-bit counter** | **1-bit:** remembers only the latest outcome, so one surprise flips the guess. | **2-bit:** moves one step per outcome and its high bit is the guess, so one surprise from a strong state doesn't flip it. | Flipping ST straight to a not-taken guess after one N. Also updating before guessing. |
| **Direction vs. target** | **Direction** comes from the predictor (taken or not). | **Target** comes from the BTB (the address). | Thinking a right "taken" guess is free without a BTB. Without it the target isn't known until decode, so it costs 1 cycle. |
| **Resolve in EX vs. resolve in ID** | **EX:** penalty 2 per taken branch, with fewer operand-timing problems. | **ID:** penalty 1, but operands are needed a stage sooner, so there are extra stalls and bypass paths. | Assuming fewer cycles means less time. A longer ID stage can raise the clock period. |
| **Misprediction rate vs. mispredictions per instruction** | **Rate** = mispredicted ÷ *branches*. | **Per instruction** = mispredicted ÷ *all instructions*, which is what CPI needs once multiplied by the penalty. | Mixing the two denominators. |
| **Flush vs. "rollback"** | **Flush:** the wrong-path instructions were *squashed* and never wrote anything. | **Rollback** would undo a write that already happened, which does not occur here. | Drawing a squashed instruction continuing into MEM or WB, or saying a flush "rolls back" a write. |

### Interleaved Practice Set

Unless stated otherwise, assume the five-stage pipeline from this chapter: branches resolve in EX, the taken-branch penalty is 2 cycles, and there are no other stalls.

> [!question]  
> **Problem 1: A ten-iteration loop under three rules.**  
> A loop runs 10 times. Its closing branch is *taken* on iterations 1 to 9 and *not taken* on iteration 10. Ignoring every other instruction, how many cycles are lost to this one branch under each rule?  
> (a) always stall 2 cycles on every execution  
> (b) predict not-taken  
> (c) BTFN with no BTB (a right "taken" guess costs 1, a wrong guess costs 2)  
> (d) BTFN with a BTB that holds this branch's target from the start

> [!check]- Answer & Why  
> **(a) 20, (b) 18, (c) 11, (d) 2.**
>
> - **(a)** The branch runs 10 times, 2 cycles each, so 20.
> - **(b)** Predict not-taken is wrong on the 9 taken passes (9 × 2 = 18). The final pass is correctly not-taken and costs 0. This is why not-taken barely beats stalling on a loop.
> - **(c)** The branch goes backward, so BTFN guesses taken. On passes 1 to 9 the guess is right, but the target isn't known until decode, so each costs 1 (9 × 1 = 9). On pass 10 the guess is wrong and costs 2. Total 9 + 2 = 11.
> - **(d)** With the target already in the BTB, the nine right "taken" guesses cost 0. Only the wrong guess on the last pass costs 2.
>
> Trap avoided: charging the loop's branch once, or charging the correctly predicted last pass.

> [!question]  
> **Problem 2: A counter trace that becomes a CPI.**  
> A stretch of code has **30 instructions**, including **6 executions of one branch** with outcomes **T, T, N, T, T, N**, and **3 load-use stalls** of 1 cycle each. A BTB supplies the target, so a correct guess costs 0 and a misprediction costs 2.  
> Compare a **1-bit predictor starting at N** with a **2-bit counter starting at WN** (states SN, WN, WT, ST). Find the misprediction count and the CPI for each.

> [!check]- Answer & Why  
> Write the **starting state first**, then for each row read the state, guess, compare, and only then update.
>
> **1-bit (start N):**
>
| # | State | Guess | Actual | Result | New state |
| --- | --- | --- | --- | --- | --- |
| 1 | N | N | T | miss | T |
| 2 | T | T | T | hit | T |
| 3 | T | T | N | miss | N |
| 4 | N | N | T | miss | T |
| 5 | T | T | T | hit | T |
| 6 | T | T | N | miss | N |
>
> 4 misses.
>
> **2-bit (start WN):**
>
| # | State | Guess | Actual | Result | New state |
| --- | --- | --- | --- | --- | --- |
| 1 | WN | N | T | miss | WT |
| 2 | WT | T | T | hit | ST |
| 3 | ST | T | N | miss | WT |
| 4 | WT | T | T | hit | ST |
| 5 | ST | T | T | hit | ST |
| 6 | ST | T | N | miss | WT |
>
> 3 misses.
>
> **CPI**
>
> - **2-bit:** stall cycles = 3 (load-use) + 3 × 2 (flushes) = 9, so CPI = 1 + 9/30 = **1.30**.
> - **1-bit:** stall cycles = 3 + 4 × 2 = 11, so CPI = 1 + 11/30 ≈ **1.37**.
>
> The 2-bit counter wins here because one N from ST only weakens the guess. It does not flip it. Don't generalize this to "2-bit always wins", since other outcome patterns can favor 1-bit or a static rule.

> [!question]  
> **Problem 3: Counting total cycles, then moving resolution to ID.**  
> A program completes **8 instructions**, 5 of them branches. **3 of the branches are taken.** The pipeline guesses not-taken and resolves in EX.  
> (a) How many total cycles does it take?  
> (b) Now resolve branches in ID (penalty 1). Assume exactly one of the taken branches uses the result of the instruction right before it, costing 1 extra stall. How many cycles now?  
> (c) Does (b) prove the machine is faster?

> [!check]- Answer & Why  
> **(a)** Total = completed instructions + 4 + 2 × taken branches = 8 + 4 + 2 × 3 = **18** cycles. Only the 3 taken branches pay. The 2 not-taken branches cost nothing, and squashed instructions are not counted as completed.
>
> **(b)** Penalty is now 1 per taken branch: 8 + 4 + 1 × 3 = 15. Add the dependency stall: **16** cycles.
>
> **(c)** No. Fewer *cycles* doesn't guarantee less *time*. Time = cycles × clock period, and doing the compare and target computation in ID can lengthen that stage and raise the period on every cycle. You would also need the extra bypass paths into ID.
>
> Traps avoided: charging all 5 branches (that would give 8 + 4 + 10 = 22), and treating earlier resolution as free.

> [!question]  
> **Problem 4: Same accuracy, deeper pipeline.**  
> A program has **100 instructions**, **20 branches**, **4 mispredicted**, and **15 load-use stalls** (1 cycle each).  
> (a) What is the misprediction rate?  
> (b) What is the CPI with a 2-cycle misprediction penalty?  
> (c) The same program runs on a deeper pipeline where a misprediction costs 5 cycles, with the same predictor accuracy. What is the CPI?  
> (d) The BTB row for one of the *correctly guessed* taken branches is stale (it holds an old target). What happens to that branch?

> [!check]- Answer & Why  
> **(a)** Misprediction rate = mispredicted ÷ *branches* = 4 ÷ 20 = **20%**. (Mispredictions per *instruction* would be 4 ÷ 100 = 0.04, a different number.)
>
> **(b)** Stalls = 15 + 4 × 2 = 23 cycles, so CPI = 1 + 23/100 = **1.23**.
>
> **(c)** Stalls = 15 + 4 × 5 = 35, so CPI = **1.35**. The same accuracy costs more because more wrong-path instructions are in flight when the flush happens.
>
> **(d)** A stale or absent BTB row still costs a flush. The direction guess may be right, but fetch went to the wrong address, so the branch is effectively a misprediction.
>
> This additive model assumes in-order, one-at-a-time issue and stalls that don't overlap. Wide or out-of-order machines overlap stalls, so the sums would not hold.

### Novel Transfer Challenge

> [!question]  
> A new teaching processor has a **six-stage pipeline: IF, ID, EX1, EX2, MEM, WB**. Branches **resolve in EX2** (the fourth stage). It has no other stalls. A loop body has **5 instructions**, the last being the closing branch. The loop runs **6 iterations**, so the branch is taken 5 times and not taken once (outcomes T, T, T, T, T, N).  
> (a) Under predict-not-taken, how many total cycles does the loop take?  
> (b) With a BTB (right guesses cost 0) and a **2-bit counter starting at ST**, how many total cycles?  
> (c) If the loop is re-entered many times, how many mispredictions per run does a 2-bit counter have in the steady state, versus a 1-bit predictor? (Each run ends with an N.)

> [!check]- Answer & Why  
> **Step 1: new penalty.** A taken branch squashes every younger instruction in the stages *before* the resolving stage. Here those are IF, ID, and EX1, so the penalty is **3 cycles**. Fill time is (number of stages − 1) = 5. The general formula becomes  
> total cycles = completed instructions + 5 + 3 × taken branches.
>
> **(a)** Completed instructions = 5 × 6 = 30. Taken branches = 5. Total = 30 + 5 + 3 × 5 = **50** cycles. The final not-taken pass costs nothing.
>
> **(b)** Starting at ST, the counter guesses taken for outcomes 1 to 5, and all are right (it stays at ST). On outcome 6 it guesses taken but the branch is not taken, so one misprediction costs 3. Total = 30 + 5 + 3 = **38** cycles.
>
> **(c)** **2-bit: 1 misprediction per run.** After the final N it sits at WT. On the next run it still guesses taken, the first branch is taken (hit), and the counter returns to ST. Only the loop exit mispredicts.  
> **1-bit: 2 mispredictions per run.** After the final N it stores N, so the first branch of the next run is guessed not-taken (miss), and the exit mispredicts again.
>
> Synthesis check: this uses the flush rule (penalty depends on the resolving stage), the BTB (right "taken" guesses cost 0), and the counter trace (read, guess, compare, then update). The predictor never knows the loop bound, so the exit miss is unavoidable here.


# Caches: Locality, Placement, and Misses

## The Speed Gap and Locality

## The Speed Gap and Locality

### Advance Organizer

Your pipelined processor assumed that the MEM stage finishes in one clock cycle. This unit removes that assumption.

A large main memory is far slower than a processor. Computers reduce the damage with a small fast memory, and it works only because of *patterns* in which addresses programs use. You will learn to see those patterns in an address trace.

**We need three earlier ideas first**, because every example below uses them:

| Prerequisite | One-sentence refresher | Why we need it |
| --- | --- | --- |
| State and trace tables | A trace table records the state before and after each step. | What the fast memory holds is state. |
| Time and clock rates | A 1 GHz clock has a period of 1 ns, and total time adds up the time of every counted event. | We will compare running times. |
| Loads | A load reads data memory at effective address = base + offset. | Each load adds one address to the trace. |

A **memory access** is one read or write of memory at some address. This unit uses reads only.

#### How bad is the gap?

Take these **model numbers**, chosen for easy arithmetic and not measured on any particular computer:

- One clock cycle takes 1 ns.
- One read from main memory takes 100 ns, which is 100 cycles.
- 25% of instructions are loads.

If every load goes to main memory, each one makes the pipeline wait 99 extra cycles. Ignoring other stalls and the time to fetch instructions:

$$
\text{CPI} = 1 + 0.25 \times 99 = 25.75
$$

A pipeline designed for a CPI near 1 now runs about 26 times slower than that.

---

> [!question] Entry Prediction  
> A **cache** is a small, fast memory between the processor and main memory that keeps copies of some data.
>
> Two loops each perform 8 reads of 4 bytes:
>
> - **Loop A** adds up 8 array elements stored one after another.
> - **Loop B** follows a chain: each location holds the address of the next, and the locations are scattered.
>
> Will a cache help A, B, both, or neither? Write down your choice and one reason.

> [!check]- Answer & Why  
> In this unit's model, A gets much faster (800 ns drops to 206 ns) and B does not improve at all (800 ns stays 800 ns). The number of reads is the same. What differs is *which addresses* are read. You will derive both figures below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A desk and a distant library

You study at a small desk, and the library is across town.

- If you need the same book again, it is already on your desk.
- When you make the trip, you also grab the books shelved next to the one you wanted, because you will probably want them soon.
- If each book you need is in an unrelated place and you never reopen one, the desk saves you nothing.

The analogy breaks in one important place: you know books by title, while a cache knows data only by **address**.

#### Step 2: The memory hierarchy

A **memory hierarchy** is an arrangement of several memories, from small and fast near the processor to large and slow farther away.

| Level (nearest first) | Model size | Model time per access |
| --- | --- | --- |
| Registers | 32 values | within one 1 ns cycle |
| Cache | 64 KiB | 1 ns |
| Main memory | 16 GiB | 100 ns |
| Storage drive (keeps files with power off) | 1000 GiB | 100,000 ns |

Real sizes and times differ between machines. The pattern to keep is that moving down the table gives **more space, more delay, and lower cost per byte**.

> [!question] Checkpoint 1  
> Why not build all 16 GiB to be as fast as the cache? Give one reason using what you know about circuits.

> [!check]- Answer & Why  
> A bigger memory needs more selection logic (larger decoders and multiplexers) and longer wires, so its propagation delay grows. The fastest kinds of storage circuit also use more circuitry per bit, which makes a large amount of them bulky and expensive. The hierarchy is a compromise: a little fast memory and a lot of slow memory.

#### Step 3: What happens on a load

```mermaid
flowchart TD
    L["Load instruction produces address a"] --> Q{"Does the cache hold a copy of address a?"}
    Q -->|"Yes: hit"| H["Cache supplies the value in 1 ns"]
    Q -->|"No: miss"| M["Main memory is read, 100 ns in total"]
    M --> F["Hardware copies the data and its neighbors into the cache"]
    F --> V["Value reaches the register"]
    H --> V
```

A **hit** means the cache has the data. A **miss** means it does not, so main memory must be read.

**This unit's cache model:**

1. The cache starts empty.
2. A miss at address $a$ copies 16 bytes into the cache: addresses $a$ through $a+15$.
3. Nothing is thrown out during our short traces.

This model is simplified. The exact rule for which neighbors get copied comes next in the course.

#### Step 4: Marking a trace

Give each access one mark by looking only at **earlier** accesses:

| Mark | Meaning | Test |
| --- | --- | --- |
| **R** (reuse) | Same location again | This address appeared before. |
| **N** (neighbor) | Close to an earlier one | Not R, but fewer than 16 bytes from an earlier address. |
| **X** (new) | Unrelated so far | Neither R nor N. |

"Close" has no single universal distance. The 16-byte limit is this unit's working rule.

> [!question] Checkpoint 2  
> Mark this trace: 300, 304, 300, 900.

> [!check]- Answer & Why  
> **X, N, R, X.** 300 is the first access. 304 is 4 bytes from 300. The second 300 is an exact repeat. 900 is far from everything seen.

#### Worked Example A: the array sum

```python
total = 0
for i in range(8):
    total = total + a[i]
```

Assume `a` starts at address 2000, each element is 4 bytes, and `total` and `i` stay in registers. So only the array reads appear in the data trace.

**Step 1: find the addresses.** Element address = $2000 + i \times 4$.

**Step 2: mark each one, then ask whether the cache already holds it.**

| # | Address | Mark | Result | Why | Time (ns) |
| --- | --- | --- | --- | --- | --- |
| 1 | 2000 | X | miss | Cache is empty. Copies 2000–2015. | 100 |
| 2 | 2004 | N | hit | Inside 2000–2015 | 1 |
| 3 | 2008 | N | hit | Inside 2000–2015 | 1 |
| 4 | 2012 | N | hit | Inside 2000–2015 | 1 |
| 5 | 2016 | N | miss | Not copied yet. Copies 2016–2031. | 100 |
| 6 | 2020 | N | hit | Inside 2016–2031 | 1 |
| 7 | 2024 | N | hit | Inside 2016–2031 | 1 |
| 8 | 2028 | N | hit | Inside 2016–2031 | 1 |

**Step 3: add the time.** $2 \times 100 + 6 \times 1 = 206$ ns. Without a cache it would be $8 \times 100 = 800$ ns.

> [!question] Checkpoint 3  
> Access 5 is marked N but it misses. Is that a contradiction?

> [!check]- Answer & Why  
> No. The **mark** describes the program's pattern: 2016 is near 2012. The **hit or miss** also depends on the machine: one miss copied only 16 bytes, ending at 2015. A nearby address helps only if it was actually copied.

#### Worked Example B: the scattered chain

```python
p = 5000
for step in range(8):
    p = memory[p]   # read the address stored at p
```

Suppose the stored values lead through these locations:

| # | Address read | Value found (next address) | Mark | Result |
| --- | --- | --- | --- | --- |
| 1 | 5000 | 9200 | X | miss |
| 2 | 9200 | 1300 | X | miss |
| 3 | 1300 | 7700 | X | miss |
| 4 | 7700 | 3100 | X | miss |
| 5 | 3100 | 8400 | X | miss |
| 6 | 8400 | 2600 | X | miss |
| 7 | 2600 | 6800 | X | miss |
| 8 | 6800 | 0 | X | miss |

Total: $8 \times 100 = 800$ ns. Each miss does copy neighbors, but the program never asks for them.

#### Faded Example: a repeated factor

```python
for i in range(4):
    total = total + a[i] * scale
```

`a` starts at 3200 and `scale` is at 6000. Assume `scale` is read from memory on every pass, after `a[i]`.

> [!question] Complete rows 4 to 8 and the total time
>
| # | Address | Mark | Result |
| --- | --- | --- | --- |
| 1 | 3200 | X | miss |
| 2 | 6000 | X | miss |
| 3 | 3204 | N | hit |
| 4 | ? | ? | ? |
| 5 | ? | ? | ? |
| 6 | ? | ? | ? |
| 7 | ? | ? | ? |
| 8 | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Address | Mark | Result |
| --- | --- | --- | --- |
| 4 | 6000 | R | hit |
| 5 | 3208 | N | hit |
| 6 | 6000 | R | hit |
| 7 | 3212 | N | hit |
| 8 | 6000 | R | hit |
>
> Total: $2 \times 100 + 6 \times 1 = 206$ ns. Rereading `scale` hits because its copy is still in the cache. Walking along `a` hits because the first miss copied the neighbors.

#### The abstract rule

You have now seen both patterns, so here are their names:

- **Temporal locality** (nearness in time): a location used now is likely to be used again soon. These are your **R** marks.
- **Spatial locality** (nearness in space): after a location is used, nearby addresses are likely to be used soon. These are your **N** marks.

**Locality** is the general name for both. It is a tendency of many programs, not a guarantee.

**Invariant for this model:** a hit can happen only on an access marked R or N. An R access always hits, because nothing is thrown out. An N access hits only if an earlier miss copied it.

---

### First-Principles Mechanism & Misconceptions

#### Why a cache works

The hardware cannot know the future. It makes two bets based on the past:

| Hardware action | Bet | Pays off when the trace has |
| --- | --- | --- |
| Keep a copy of fetched data | "You will want this again." | temporal locality |
| Copy the neighbors too | "You will want what is beside it." | spatial locality |

#### Boundary conditions

- **No reuse and no adjacency:** the cache gains almost nothing. On real hardware, checking the cache before going to main memory also costs some time.
- **Reuse that comes too late:** a cache is small and cannot keep everything. Our "nothing is thrown out" assumption is reasonable only for tiny traces.
- **Pattern versus machine:** R and N marks describe opportunities. Actual hits depend on how the cache is built.

#### Misconception 1: "A cache stores whole variables or files by name"

Suppose memory holds these 4-byte items:

| Address | 2000 | 2004 | 2008 | 2012 |
| --- | --- | --- | --- | --- |
| Name in the source code | `a[0]` | `a[1]` | `count` | `flag` |

> [!question] Predict  
> The cache is empty. The program reads `a[0]`, then reads `count`. Does the second read hit?

> [!check]- Answer & Why  
> **Refute:** it hits, although `count` is a different variable and is not part of the array. The miss at 2000 copied addresses 2000–2015.
>
> **Repair:** the cache works with **addresses and bytes**. It does not know variable names, where an array ends, or which file data came from. It may hold only part of a large array, along with unrelated neighbors.

#### Misconception 2: "A program must load data into the cache itself"

> [!question] Predict  
> Look at Worked Example A. Which line of code puts the array into the cache?

> [!check]- Answer & Why  
> **Refute:** no line does. The loop only asks to read `a[i]`.
>
> **Repair:** the load instruction is the same for a hit and a miss. Cache **hardware** checks for the data, fetches it on a miss, and keeps the copy automatically. Some processors offer optional hint instructions that request data early, but programs do not need them for the cache to work. A program influences the cache through *which addresses it reads, and in what order*.

---

### Contrasting Cases

| Case | Address trace | Marks | Locality | Time with cache | Time without |
| --- | --- | --- | --- | --- | --- |
| Same value reread | 400, 400, 400, 400 | X R R R | temporal | 103 ns | 400 ns |
| Array walk | 2000, 2004, 2008, 2012 | X N N N | spatial | 103 ns | 400 ns |
| Chain with locations side by side | 4000, 4004, 4008, 4012 | X N N N | spatial | 103 ns | 400 ns |
| **Non-example:** scattered chain | 5000, 9200, 1300, 7700 | X X X X | neither | 400 ns | 400 ns |

Compare the last two rows. The code that follows the chain can be identical, yet the result differs. **Locality belongs to the address trace**, not to the look of the code or the name of the data structure.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> The array sum never reads an address twice. Why does the cache still help?

> [!check]- Answer & Why  
> A miss copies the requested data **and its neighbors**. Later elements sit at those neighboring addresses, so they are already in the cache. This is spatial locality, and it can pay off on the first pass.

> [!question] 2. Discrimination  
> Mark each trace and name its locality: temporal, spatial, both, or neither.
>
> - P: 100, 900, 100, 900
> - Q: 800, 804, 800, 804
> - R: 100, 900, 1700, 2500

> [!check]- Answer & Why
>
> - **P:** X X R R, **temporal** only. The jumps are large, but the same locations come back.
> - **Q:** X N R R, **both**. 804 is beside 800, and both are then reused.
> - **R:** X X X X, **neither**. A regular pattern is not enough: these addresses are evenly spaced but far apart.

> [!question] 3. Novel transfer: instruction fetch  
> Instruction fetches are memory accesses too. A loop has four 4-byte instructions at 640, 644, 648, and 652, and runs 3 times. Apply this unit's model to the fetches. What are the marks, the number of misses, and the total time?

> [!check]- Answer & Why  
> The trace has 12 fetches. The first pass is X N N N, and the next two passes are all R. Only the fetch at 640 misses, because it copies 640–655.
>
> Time: $1 \times 100 + 11 \times 1 = 111$ ns, compared with 1200 ns without a cache. Running instructions in order (PC + 4) gives spatial locality, and looping gives temporal locality.

> [!question] 4. Produce your own  
> Write one 6-read trace with temporal but no spatial locality, and another with spatial but no temporal locality.

> [!check]- Answer & Why  
> Sample answers:
>
> - Temporal only: 100, 500, 900, 100, 500, 900
> - Spatial only: 800, 804, 808, 812, 816, 820
>
> Check the first: it has repeats, and all *different* addresses are at least 16 bytes apart. Check the second: it has no repeats, and each address after the first is fewer than 16 bytes from an earlier one.

> [!question] 5. Spiral link: trace the state  
> Starting with an empty cache, read 2000, 2008, 2112, 2004. Build a table showing the cache contents before and after each read, plus hit or miss. Then find the total time.

> [!check]- Answer & Why
>
| Read | Cache before | Result | Cache after |
| --- | --- | --- | --- |
| 2000 | empty | miss | 2000–2015 |
| 2008 | 2000–2015 | hit | 2000–2015 |
| 2112 | 2000–2015 | miss | 2000–2015, 2112–2127 |
| 2004 | 2000–2015, 2112–2127 | hit | 2000–2015, 2112–2127 |
>
> Total: $2 \times 100 + 2 \times 1 = 202$ ns. A miss changes the state. In this model, a hit leaves the contents unchanged. The last read hits because the far read in between did not remove the earlier copy.

**Ready to move on** when you can mark a new trace, say whether caching helps, and explain why without looking back.

---

### Retention Anchors

**Primitives**

- **Memory hierarchy:** small and fast near the processor, large and slow farther away.
- **Cache:** a small fast memory that hardware fills automatically. Found is a hit, not found is a miss.
- **Temporal locality:** the same location again soon.
- **Spatial locality:** a nearby location soon.

**Causal edges**

- Large speed gap → loads that go to main memory stall the pipeline.
- Keeping copies → rewards reuse.
- Copying neighbors → rewards adjacent accesses.
- Neither reuse nor adjacency → almost no gain.

**Refuted misconceptions**

- A cache does **not** store variables or files by name. It holds copies of bytes identified by address.
- A program does **not** have to load the cache itself. Hardware does it during ordinary memory accesses.

**Your learning arc:** speed gap → memory hierarchy → marking a trace → two kinds of locality → predicting whether a cache helps.

## Blocks and Address Fields

## Blocks and Address Fields

### Advance Organizer

**Goal.** Given a direct-mapped cache's geometry (address width, total cache size, block size), compute how many bits go to the *offset*, *index* and *tag*. Then split any address into those three fields. A direct-mapped cache gives each block of memory exactly one place to live. Every number here is a power of two.

**Refreshers (one line each).**

- *ch07.it01:* A cache is a small, fast memory near the processor. It pays off because programs reuse bytes they just touched (temporal locality) and touch the neighbors of bytes they just used (spatial locality).
- *ch00.it03:* $n$ bits name $2^n$ things, so naming $N$ things takes $\log_2 N$ bits. A binary number can be cut into a high field and a low field.
- *ch00.it04:* Memory is a row of numbered bytes, and an address is just a byte's number.

**New vocabulary (all defined below).** *Block*, *offset*, *line*, *index*, *tag*.

**When this applies.** Whenever you are asked "which part of this address does what?" for a direct-mapped cache. It assumes power-of-two sizes and treats an address as a plain number.

> [!question] Entry Prediction  
> A processor uses 8-bit addresses. Its cache holds 64 bytes, arranged as 4 slots of 16 bytes each. The program reads the byte at address `0x37`, and the cache doesn't yet contain it (this situation is called a *miss*).
>
> **(a)** How many bytes does the memory system bring into the cache, and which ones?
>
> **(b)** Later, a loop reads `0x00`, `0x10`, `0x20` and `0x30`. A designer proposes choosing the slot number from the **top 2 bits** of the address. Which slots do these four reads use? What goes wrong?

> [!check]- Answer & Why  
> **(a)** 16 bytes, `0x30` through `0x3F`, not just `0x37`. Reaching main memory is the slow part, and by spatial locality the neighbors are likely to be wanted next. So the hardware moves a whole aligned chunk per trip. Fetching one byte would waste the trip.
>
> **(b)** The top 2 bits of `0x00`, `0x10`, `0x20` and `0x30` are all `00`, so all four reads would pile onto slot 0 while slots 1–3 sit empty. Slots should be chosen by the 2 bits just *above* the position-within-block bits. Those bits are `00`, `01`, `10`, `11` for these four addresses, so they spread across all four slots. Both naive guesses fail for the same reason: they ignore how the address splits by role.

### Conceptual Why + Worked Example

#### Concrete picture: memory cut into blocks

Cut the 256-byte memory into aligned chunks of 16 bytes. Each chunk is a **block**. Block 0 is bytes `0x00`–`0x0F`, block 1 is `0x10`–`0x1F`, and so on, giving $256 / 16 = 16$ blocks. The cache has room for $64 / 16 = 4$ blocks. Each of its 4 slots is called a **line**.

In a direct-mapped cache each block is assigned to one fixed line. The rule is "block number mod 4", so blocks go round-robin:

| Line | Blocks that map to it | Their first addresses | Position among the 4 (the *tag*) |
| --- | --- | --- | --- |
| 0 | 0, 4, 8, 12 | `0x00`, `0x40`, `0x80`, `0xC0` | 0, 1, 2, 3 |
| 1 | 1, 5, 9, 13 | `0x10`, `0x50`, `0x90`, `0xD0` | 0, 1, 2, 3 |
| 2 | 2, 6, 10, 14 | `0x20`, `0x60`, `0xA0`, `0xE0` | 0, 1, 2, 3 |
| 3 | 3, 7, 11, 15 | `0x30`, `0x70`, `0xB0`, `0xF0` | 0, 1, 2, 3 |

Two facts fall out of the table:

- Consecutive blocks land on consecutive lines. A sequential walk through memory therefore uses all four lines, which is the answer to part (b) above.
- Each line is shared by 4 blocks. Something must say *which* of the 4 a given address belongs to.

#### Why the address splits in this order

An 8-bit address must answer three questions, and each question gets one field of bits:

1. **Offset (lowest bits):** which byte *inside* the block? 16 positions need $\log_2 16 = 4$ bits.
2. **Index (the next bits up):** which *line* does this block go to? 4 lines need $\log_2 4 = 2$ bits.
3. **Tag (all remaining top bits):** which of the blocks sharing that line is this? $8 - 2 - 4 = 2$ bits, matching the 4 blocks per line. What the cache does with the tag is the next unit's job.

The index sits *just above* the offset, not at the top. Dividing by 16 is the same as dropping the 4 offset bits. That leaves the block number, and "block number mod 4" is simply the block number's low 2 bits. The tag is what's left over: block number divided by 4.

```svg_diagram
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 170" role="img" aria-label="(svg_diagram) Address 0xB7 split into tag, index and offset fields">
  <title>(svg_diagram) 8-bit address 0xB7 = 1011 0111 split into tag (bits 7-6), index (bits 5-4), offset (bits 3-0)</title>
  <rect width="520" height="170" fill="#ffffff" />
  <g font-family="sans-serif" font-size="13" fill="#222" text-anchor="middle">
    <text x="64" y="22">7</text><text x="120" y="22">6</text><text x="176" y="22">5</text><text x="232" y="22">4</text>
    <text x="288" y="22">3</text><text x="344" y="22">2</text><text x="400" y="22">1</text><text x="456" y="22">0</text>
    <rect x="36" y="30" width="112" height="40" fill="#e8e3f5" stroke="#555" />
    <rect x="148" y="30" width="112" height="40" fill="#dcecf7" stroke="#555" />
    <rect x="260" y="30" width="224" height="40" fill="#e5f2e0" stroke="#555" />
    <line x1="92" y1="30" x2="92" y2="70" stroke="#999" />
    <line x1="204" y1="30" x2="204" y2="70" stroke="#999" />
    <line x1="316" y1="30" x2="316" y2="70" stroke="#999" />
    <line x1="372" y1="30" x2="372" y2="70" stroke="#999" />
    <line x1="428" y1="30" x2="428" y2="70" stroke="#999" />
    <text x="64" y="57" font-size="16">1</text><text x="120" y="57" font-size="16">0</text>
    <text x="176" y="57" font-size="16">1</text><text x="232" y="57" font-size="16">1</text>
    <text x="288" y="57" font-size="16">0</text><text x="344" y="57" font-size="16">1</text>
    <text x="400" y="57" font-size="16">1</text><text x="456" y="57" font-size="16">1</text>
    <line x1="40" y1="78" x2="144" y2="78" stroke="#555" />
    <line x1="152" y1="78" x2="256" y2="78" stroke="#555" />
    <line x1="264" y1="78" x2="480" y2="78" stroke="#555" />
    <text x="92" y="97">Tag = 10 = 2</text>
    <text x="204" y="97">Index = 11 = 3</text>
    <text x="372" y="97">Offset = 0111 = 7</text>
    <text x="92" y="114" font-size="11">which of 4 blocks</text>
    <text x="204" y="114" font-size="11">which line</text>
    <text x="372" y="114" font-size="11">which byte inside block</text>
    <line x1="36" y1="128" x2="260" y2="128" stroke="#555" />
    <text x="148" y="146">Block number = 1011 = 11</text>
    <text x="148" y="162" font-size="11">(everything left of the offset)</text>
  </g>
</svg>
```

#### Worked example: split `0xB7`

Geometry: 8-bit addresses, 64-byte cache, 16-byte blocks.

1. **Offset width.** The block size is 16 bytes, and $16 = 2^4$, so the offset is **4 bits**. This uses the "bits needed to name $N$ items" idea from ch00.it03. *The offset depends only on block size.*
2. **Number of lines.** $64 / 16 = 4$ lines, so the index is $\log_2 4 =$ **2 bits**. *Here the total cache size enters, because it decides how many blocks fit.*
3. **Tag width.** $8 - 2 - 4 =$ **2 bits**. *The tag is whatever bits remain, so the three widths always add up to the address width.*
4. **Binary.** `0xB7` is `B` = `1011` and `7` = `0111`, giving `1011 0111`.
5. **Slice from the right.** Offset = low 4 bits = `0111` = 7. Index = next 2 bits = `11` = 3. Tag = remaining 2 bits = `10` = 2. *We slice from the right because the offset and index widths are fixed by the hardware, and the tag takes what is left.*
6. **Verify with arithmetic.** $183 = 11 \times 16 + 7$, so the block number is 11 and the offset is 7. Then $11 = 2 \times 4 + 3$, so the tag is 2 and the line is 3. ✓
7. **What moves.** Block 11 is `0xB0`–`0xBF`, so all 16 bytes arrive. The requested byte is the one at position 7 within them. *The fetch is the whole block, as in the Entry Prediction.*

Sanity check: $2^2$ tags $\times\ 2^2$ lines $\times\ 2^4$ bytes $= 256 = 2^8$. Every address has exactly one (tag, index, offset) label.

#### The general procedure

| Step | Rule |
| --- | --- |
| 1 | $\text{offset bits} = \log_2(\text{block size})$ |
| 2 | $\text{index bits} = \log_2(\text{cache size} / \text{block size})$ |
| 3 | $\text{tag bits} = \text{address bits} - \text{index bits} - \text{offset bits}$ |
| 4 | Write the address in binary, padded to the full width |
| 5 | Slice right to left: offset, then index, then tag |
| 6 | Verify: block number $= \lfloor \text{address} / \text{block size} \rfloor$, and index $=$ block number mod number of lines |

### Faded Example

> [!question] Faded Example A: same geometry, you slice  
> Same cache as above (8-bit addresses, 64-byte cache, 16-byte blocks), so the widths are tag 2, index 2, offset 4. Split address `0x6D`.
>
> 1. Binary: `0110 1101`
> 2. Offset = ____ (decimal)
> 3. Index = ____ (decimal)
> 4. Tag = ____ (decimal)
> 5. The block it belongs to covers addresses `0x__` through `0x__`.
> 6. Verify with division: $109 = __ \times 16 + __$.

> [!check]- Answer & Why
>
> - Offset: low 4 bits `1101` = **13**.
> - Index: next 2 bits `10` = **2**.
> - Tag: top 2 bits `01` = **1**.
> - Block: `0x60` through `0x6F` (the 16 bytes sharing everything but the offset).
> - Verify: $109 = 6 \times 16 + 13$. The block number is 6, and $6 = 1 \times 4 + 2$, so tag 1 and line 2. ✓
>
> This is the same slicing as the worked example. The only new work is doing it on your own bits.

> [!question] Faded Example B: new geometry, you derive the widths  
> 8-bit addresses, a **32-byte** cache, **8-byte** blocks. Split `0xD9`.
>
> 1. Offset bits: $8 = 2^3$, so **3 bits** (given).
> 2. Number of lines $= 32 / 8 =$ ____, so index bits = ____.
> 3. Tag bits $=$ ____.
> 4. `0xD9` in binary: ____
> 5. Offset = ____, index = ____, tag = ____.
> 6. The block covers `0x__` through `0x__`.

> [!check]- Answer & Why
>
> - Lines: $32 / 8 = 4$, so index = **2 bits**.
> - Tag: $8 - 2 - 3 =$ **3 bits**.
> - Binary: `1101 1001`.
> - Offset = low 3 bits `001` = **1**. Index = next 2 bits `11` = **3**. Tag = top 3 bits `110` = **6**.
> - Block: $217 = 27 \times 8 + 1$, so block 27 starts at $27 \times 8 = 216 =$ `0xD8` and ends at `0xDF`. Check: $27 = 6 \times 4 + 3$, so tag 6 and line 3. ✓
>
> Notice that the 3-bit offset cuts through the middle of the hex digit `9` (`1001`): its low 3 bits are offset and its top bit is index. Fields only line up with hex digits when the block size is 16 bytes, so convert to binary before slicing.

### Boundary Conditions & Failure Modes

| Situation | What happens | Response |
| --- | --- | --- |
| **Sizes not powers of two** (48-byte cache, 16-byte blocks → 3 lines) | 2 index bits can name 4 lines, not 3. "Take the low bits" no longer equals "mod 3", so bit slicing breaks. | This unit assumes powers of two. Real designs keep them so that slicing is free wiring. |
| **Block size of 1 byte** | Offset is 0 bits and each fetch brings one byte. | The procedure still works, but the cache gets no spatial-locality benefit. |
| **Cache as big as memory** (256 B cache, 16 B blocks) | 16 lines, so index = 4 bits and tag = $8 - 4 - 4 = 0$ bits. | A tag of 0 bits is legal. No two blocks share a line. |
| **Multi-byte word** | An aligned 4-byte word at `0xB4` lies entirely inside block `0xB0`–`0xBF`. A block size that is a multiple of the word size means alignment keeps a word from straddling blocks. | Unaligned accesses that cross a block boundary are outside this model. |
| **Fields vs. hex digits** | Fields line up with hex digits only by luck (16-byte blocks, 4-bit offset). | Always convert to binary. |
| **Address kinds** | Later in the course you will learn that the address a program uses and the address the memory system sees can differ. | Here they are the same plain number. |
| **Out of scope** | This unit only splits addresses. It does not say what the cache does when a line is already occupied, or how it knows whether it holds your byte. | That is the next unit, *Tracing a Direct-Mapped Cache*. |

Common slicing errors:

- Counting from the left instead of the right.
- Deriving offset bits from the cache size instead of the block size.
- Deriving index bits from the number of blocks in *memory* instead of lines in the *cache*.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted)  
> 8-bit addresses, a **64-byte** cache, **8-byte** blocks.
>
> **(a)** Give the offset, index and tag widths.
>
> **(b)** Split `0x9E` into offset, index and tag (decimal values), and give the first and last address of the block that gets loaded.
>
> **(c)** Split `0x5E` too. Compare it with `0x9E`. What do the two have in common, and what differs?

> [!check]- Answer & Why  
> **(a)** Offset: $8 = 2^3$ → **3 bits**. Lines: $64 / 8 = 8$ → index **3 bits**. Tag: $8 - 3 - 3 =$ **2 bits**.
>
> **(b)** `0x9E` = `1001 1110`. Offset = `110` = **6**. Index = `011` = **3**. Tag = `10` = **2**. Check: $158 = 19 \times 8 + 6$, and $19 = 2 \times 8 + 3$. ✓ The block is `0x98` ($19 \times 8 = 152$) through `0x9F`.
>
> **(c)** `0x5E` = `0101 1110`. Offset = `110` = 6, index = `011` = 3, tag = `01` = 1. (Check: $94 = 11 \times 8 + 6$ and $11 = 1 \times 8 + 3$. ✓) The two addresses have the same offset and the same index, so they map to the same line. Their tags differ (2 vs 1), so they belong to different blocks that share that line (`0x98`–`0x9F` and `0x58`–`0x5F`). This is the job of the tag: telling blocks apart when they share a line.

> [!question] Transfer (new address width)  
> A tiny machine has **10-bit** addresses, a **256-byte** direct-mapped cache and **32-byte** blocks.
>
> **(a)** Give the three field widths.
>
> **(b)** Split `0x2C5` (in binary, `10 1100 0101`).
>
> **(c)** A teammate says, "Reading `0x2C5` pulls just that one byte into the cache." Using your split, say how many bytes actually move and which ones.

> [!check]- Answer & Why  
> **(a)** Offset: $32 = 2^5$ → **5 bits**. Lines: $256 / 32 = 8$ → index **3 bits**. Tag: $10 - 3 - 5 =$ **2 bits**.
>
> **(b)** Bits `1 0 1 1 0 0 0 1 0 1`. Offset = low 5 bits `00101` = **5**. Index = next 3 bits `110` = **6**. Tag = top 2 bits `10` = **2**. Check: $709 = 22 \times 32 + 5$, and $22 = 2 \times 8 + 6$. ✓
>
> **(c)** The teammate is wrong. All **32 bytes** of block 22 move: `0x2C0` ($22 \times 32 = 704$) through `0x2DF`. The requested byte is just the one at offset 5 within the block. The unit's method applies unchanged to a new address width, because only the three width formulas change.

### Retention Anchors

**Decision triggers**

- You are asked what an address field means → compute the three widths from the geometry first (offset from block size, index from lines, tag by subtraction), *then* slice.
- You are about to read bits off a hex digit → stop and convert to binary first.

**Invariants**

- Top to bottom the order is **Tag | Index | Offset**.
- $\text{offset bits} + \text{index bits} + \text{tag bits} = \text{address bits}$.
- Block size $= 2^{\text{offset bits}}$ and number of lines $= 2^{\text{index bits}}$.
- Cache size enters *only* through the number of lines.
- A block is the aligned chunk that shares every bit except the offset.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The miss fetches only my byte." | The whole block moves, which pays off through spatial locality. |
| "The index comes from the top bits." | The index sits just above the offset. The top bits are the tag. |
| "Offset bits come from the cache size." | Offset bits come from the block size. |
| "Fields follow hex digits." | Only when the offset is 4 bits wide. Use binary. |

*Spiral link (ch00.it03):* This whole unit is the high-field/low-field idea from Powers of Two and Bit Fields, applied three times in a row.

## Tracing a Direct-Mapped Cache

## Tracing a Direct-Mapped Cache

### Advance Organizer

**Goal.** Given a list of memory addresses in order (a **trace**), you will decide for each one whether the cache already has the byte, and keep a table of what the cache holds. You will also build the circuit that makes that decision.

**What you already have:**

- **Blocks and address fields:** memory is copied into the cache one block at a time, and an address splits into **tag** (high bits), **index** (middle bits) and **offset** (low bits).
- **Multiplexers and decoders:** a multiplexer passes one of several inputs through, and a decoder turns on exactly one of several outputs, each chosen by select bits.
- **Registers and register files:** registers store bits, a read port picks one register by number, and a write enable controls which register loads new bits.

**Four words for this unit:**

| Word | Meaning |
| --- | --- |
| **Line** | One storage slot in the cache that can hold one block |
| **Hit** | The requested byte is already in the cache |
| **Miss** | It is not, so its block must be copied from memory |
| **Fill** | Copying that block into a line |

**When this procedure applies.** The cache is **direct-mapped**, meaning each memory block is allowed in exactly one line, the one named by its index. All accesses here are one-byte reads.

**Our example cache** has 8-bit addresses, 4 lines and 4 bytes per block. So the offset is 2 bits, the index is 2 bits, and the tag is the remaining 4 bits.

| Address | Tag (bits 7–4) | Index (bits 3–2) | Offset (bits 1–0) |
| --- | --- | --- | --- |
| `0x24` | `0010` = 2 | `01` = line 1 | `00` = byte 0 |

Shortcut for this cache only: the first hex digit is the tag.

> [!question] Entry Prediction  
> The cache starts empty. It reads `0x14`, then `0x54`, then `0x14` again. There are four lines and only two different blocks. How many of the three reads are hits?

> [!check]- Answer & Why  
> **Zero hits.** Both addresses have index `01`, so both blocks must use line 1. `0x14` has tag 1 and `0x54` has tag 5.
>
> The second read replaces the first block, so the third read misses. Lines 0, 2 and 3 stay empty the whole time, because neither block is allowed to use them.
>
> If you predicted one hit, you probably assumed a new block can go in any free line. It cannot.

---

### Conceptual Why + Worked Example

#### Why each line stores more than data

Many blocks share each line. The blocks starting at `0x04`, `0x14`, `0x24`, and so on all have index `01`. So a line must record **which** of them it currently holds. Each line therefore stores three things:

| Field | Question it answers |
| --- | --- |
| **Valid bit** | Has this line been filled with real data? (1 = yes) |
| **Stored tag** | Which of the competing blocks is here? |
| **Data block** | What are its 4 bytes? |

The index is not stored, because the line's position already tells you it.

The valid bit is needed because storage always holds *some* bit pattern, even before anything useful has been put there. Reset clears every valid bit to 0, which marks all lines as empty.

#### The procedure

1. **Split** the address into tag, index and offset.
2. **Go** to the line named by the index. Look at no other line.
3. **Test:** it is a hit only if the valid bit is 1 **and** the stored tag equals the address tag.
4. **On a miss, fill** that line: copy in the block, store the new tag, set valid to 1. If the line was already valid, its old block is thrown out. That is an **eviction**.

#### Worked trace

In the line columns, a number is the stored tag of a valid line, and `–` means the valid bit is 0. Each row shows the cache **after** the access.

| # | Address | Tag, index, offset | Test | Result | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x24` | 2, 1, 0 | L1 not valid | miss | – | **2** | – | – |
| 2 | `0x26` | 2, 1, 2 | valid, 2 = 2 | **hit** | – | 2 | – | – |
| 3 | `0x30` | 3, 0, 0 | L0 not valid | miss | **3** | 2 | – | – |
| 4 | `0x64` | 6, 1, 0 | valid, 2 ≠ 6 | miss, evict | 3 | **6** | – | – |
| 5 | `0x25` | 2, 1, 1 | valid, 6 ≠ 2 | miss, evict | 3 | **2** | – | – |
| 6 | `0x33` | 3, 0, 3 | valid, 3 = 3 | **hit** | 3 | 2 | – | – |

**Why each step goes this way:**

1. Line 1 is empty, so this must miss. The fill brings in all of `0x24`–`0x27`, not just the one byte.
2. `0x26` was never requested, but it arrived with that block. This is spatial locality paying off.
3. A different index means a different line, so line 1 is left alone.
4. Line 1 is valid but holds tag 2. The index matches and the tag does not, so it is a miss. Block `0x24`–`0x27` is evicted.
5. `0x25` was in the cache after step 1, but step 4 removed it. Fetching it again evicts `0x64`–`0x67`.
6. Line 0 was not disturbed by the fight over line 1.

**Total:** 2 hits, 4 misses, 2 evictions. Steps 4 and 5 show **two blocks fighting over one line** while lines 2 and 3 sit empty.

To name an evicted block, rebuild its first address from the **old** tag, the line number, and offset `00`. At step 4 that is `0010 01 00` = `0x24`.

#### From the table to a circuit

Each part of the procedure is hardware you have already met.

```mermaid
flowchart TD
    A["8-bit address"] --> T["Tag: bits 7 to 4"]
    A --> I["Index: bits 3 to 2"]
    A --> O["Offset: bits 1 to 0"]
    I --> D["2-to-4 decoder"]
    D -->|"selects one line"| S["4 lines, each with valid bit, tag, 4 data bytes"]
    S -->|"stored tag"| X["4 XOR gates"]
    T -->|"address tag"| X
    X -->|"difference bits"| N["4-input NOR: 1 if tags are equal"]
    N --> H["AND gate: output is HIT"]
    S -->|"valid bit"| H
    S -->|"4 data bytes"| M["4-to-1 byte multiplexer"]
    O --> M
    M --> B["Selected byte, usable only if HIT is 1"]
    H --> B
```

**Decoder.** The index turns on one of four select signals. Each line's stored bits are ANDed with its select signal, and the four results are ORed together. Only the chosen line gets through, just like a register-file read port.

**Comparator.** XOR outputs 1 where two bits differ. NOR outputs 1 only when all its inputs are 0, meaning no bit differs.

| Stored tag | Address tag | XOR result | NOR (equal?) |
| --- | --- | --- | --- |
| `0010` | `0010` | `0000` | 1 |
| `0010` | `0110` | `0100` | 0 |

The second row is step 4 of the trace.

**Byte multiplexer.** The offset picks one of the 4 bytes. The offset plays no part in deciding hit or miss.

**Fill.** When a missed block arrives from memory, the same decoder output serves as that line's write enable, so only one line loads.

---

### Faded Example

Use the same cache, starting empty again. Rows 1 and 2 are done. Finish rows 3 to 7.

> [!question] Fill in the missing entries
>
| # | Address | Tag, index, offset | Result | Evicted block | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x48` | 4, 2, 0 | miss | none | – | – | 4 | – |
| 2 | `0x4A` | 4, 2, 2 | hit | none | – | – | 4 | – |
| 3 | `0x5C` | 5, 3, 0 | ? | ? | ? | ? | ? | ? |
| 4 | `0x88` | 8, 2, 0 | ? | ? | ? | ? | ? | ? |
| 5 | `0x49` | ? | ? | ? | ? | ? | ? | ? |
| 6 | `0x5F` | ? | ? | ? | ? | ? | ? | ? |
| 7 | `0x44` | ? | ? | ? | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Address | Tag, index, offset | Result | Evicted block | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | `0x5C` | 5, 3, 0 | miss | none | – | – | 4 | 5 |
| 4 | `0x88` | 8, 2, 0 | miss | `0x48`–`0x4B` | – | – | 8 | 5 |
| 5 | `0x49` | 4, 2, 1 | miss | `0x88`–`0x8B` | – | – | 4 | 5 |
| 6 | `0x5F` | 5, 3, 3 | hit | none | – | – | 4 | 5 |
| 7 | `0x44` | 4, 1, 0 | miss | none | – | 4 | 4 | 5 |
>
> - **Row 3:** line 3 was empty. Filling an empty line evicts nothing.
> - **Row 4:** line 2 is valid with tag 4, not 8, so the old block leaves.
> - **Row 5:** the block evicted in row 4 is needed again.
> - **Row 6:** same block as `0x5C`, different offset.
> - **Row 7:** line 2 stores tag 4, but `0x44` must check line **1**, which is empty. A matching tag in another line counts for nothing.
>
> **Total:** 2 hits, 5 misses, 2 evictions.

---

### Boundary Conditions & Failure Modes

#### Two wrong rules to discard

**"A new block can go into any empty line."** In a direct-mapped cache the index fixes the line. Empty lines elsewhere cannot absorb a collision, as rows 4 and 5 of the worked trace showed.

**"The index matches, so it is a hit."** A matching index only tells you **where to look**. Every block that competes for that line has the same index. The valid bit and the tag decide the result.

#### Collisions depend on the cache's shape

Two addresses collide when they need the same line but belong to different blocks. You can find the line with division:

1. Block number = address ÷ block size, discarding the remainder.
2. Line number = the remainder after dividing the block number by the number of lines.

| Address | Block number | Line with 4 lines | Line with 8 lines |
| --- | --- | --- | --- |
| `0x24` (36) | 9 | 1 | 1 |
| `0x34` (52) | 13 | 1 | 5 |

These two collide with 4 lines but not with 8. If the number of lines or the block size changes, split every address again.

#### Where the one-lookup rule stops

A multi-byte read that crosses a block boundary needs two blocks. A 4-byte read starting at `0x26` covers `0x26`–`0x29`, so it needs a lookup for each of blocks `0x24` and `0x28`. An aligned 4-byte read in this cache stays inside one block.

This unit also leaves out what happens when a program **changes** data. The traces here are reads only.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening any answer.

> [!question] Problem 1: a new cache shape  
> A cache has **8 lines** and 4 bytes per block, with 8-bit addresses. It starts empty.
>
> (a) Trace `0x24`, `0x34`, `0x26`, `0x44`, `0x24`, `0x37`. Mark each hit, miss and eviction, and give the final valid lines.
>
> (b) State the decoder size, the number of XOR gates in the comparator, and the byte multiplexer size.

> [!check]- Answer & Why  
> Three index bits are needed to name 8 lines, so the split is 3 tag bits, 3 index bits and 2 offset bits. The hex-digit shortcut no longer works.
>
| Address | Bits (tag, index, offset) | Result |
| --- | --- | --- |
| `0x24` | `001 001 00` | miss, fill line 1 |
| `0x34` | `001 101 00` | miss, fill line 5 |
| `0x26` | `001 001 10` | hit |
| `0x44` | `010 001 00` | miss, evict `0x24`–`0x27` |
| `0x24` | `001 001 00` | miss, evict `0x44`–`0x47` |
| `0x37` | `001 101 11` | hit |
>
> **(a)** 2 hits, 4 misses, 2 evictions. At the end, line 1 holds tag 1 and line 5 holds tag 1. Equal tags in different lines are different blocks.
>
> **(b)** A 3-to-8 decoder, 3 XOR gates (followed by a 3-input NOR and an AND with the valid bit), and a 4-to-1 byte multiplexer. The multiplexer is unchanged because the block size is unchanged.

> [!question] Problem 2: transfer to a loop  
> Use the original 4-line cache, starting empty. Each array element is 1 byte. Array `A` starts at `0x40` and array `B` starts at `0x80`. The variables `i`, `x` and `y` stay in registers.
>
> 
>
```python
for i in range(4):
    x = A[i]
    y = B[i]
```
>
> (a) How many hits occur?
>
> (b) `B` is moved to start at `0x84`. How many hits occur now, and why?

> [!check]- Answer & Why  
> The trace alternates: `A[0]`, `B[0]`, `A[1]`, `B[1]`, and so on.
>
> **(a) Zero hits.** Every `A[i]` has tag 4, index 0. Every `B[i]` has tag 8, index 0. Each access evicts the block the next access to the other array will need. That gives 8 misses and 7 evictions (the first fill uses an empty line). The loop has spatial locality, but the cache never gets to use it.
>
> **(b) 6 hits out of 8, or 75%.** `B` now has index 1. `A[0]` and `B[0]` miss and fill two different lines. The other six accesses hit, with no evictions. The amount of data and the cache size did not change. Only the placement did.
>
> Using 8 lines would not fix case (a): block numbers 16 and 32 both leave remainder 0 when divided by 8.

> [!question] Problem 3: a broken design  
> A designer removes the valid bit from the original cache. Reset sets every stored tag and data byte to 0. The first access reads `0x09`, and memory holds the value 57 there. What does the cache return?

> [!check]- Answer & Why  
> **It returns 0, which is wrong.** `0x09` is `0000 10 01`, so its tag is 0 and its index is 2. Line 2 holds tag `0000` after reset, so the comparator reports equal and the circuit calls it a hit. Memory is never consulted.
>
> A tag of 0 is a legitimate tag, so it cannot also mean "empty". A separate valid bit, cleared at reset and ANDed with the comparator output, prevents this false hit.

---

### Retention Anchors

**Decision rule for every access:**

| What you find in the indexed line | Result | Action |
| --- | --- | --- |
| Valid = 0 | miss | fill, nothing evicted |
| Valid = 1, tags differ | miss | evict old block, fill |
| Valid = 1, tags equal | hit | pick the byte with the offset |

**Invariants (always true here):**

- A block can be in only one line.
- A line holds only one block at a time.
- HIT = valid AND (stored tag equals address tag).

**Error traps:**

- Putting a block in a free line that its index does not name.
- Calling it a hit because the index matches.
- Searching other lines for a matching tag.
- Reusing the old field widths after the cache's shape changes.
- Forgetting that a fill brings in the whole block, including neighbors you have not asked for yet.

**Picture to keep:** two addresses fighting over one line while the line next to it stays empty. The next unit changes the placement rule to deal with this.

## Set Associativity and Replacement

## Set Associativity and Replacement

### Advance Organizer

**Goal.** Given a cache's size, block size and arrangement, you will split each address into its fields and trace hits, misses and evictions by hand.

**Refresher (ch07.it03).** In a direct-mapped cache, the index picks exactly one place for a block, the valid bit and tag decide hit or miss, and a miss replaces whatever was there.

**When this applies.** Use this procedure when a block is allowed to sit in more than one place, so the hardware must *search* a few places and sometimes *choose* which block to throw out.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| **slot** | One place that holds one block, plus its valid bit and tag (often called a *line*) |
| **set** | A group of slots. The index picks one set |
| **way** | One slot position within a set: way 0, way 1, and so on |
| **associativity** | The number of ways in each set. "2-way" means 2 slots per set |
| **comparator** | A circuit that outputs 1 when two groups of bits are equal |
| **hit time** | The time the cache needs to deliver data on a hit |

**Running example.** The cache holds **64 bytes** of data in **16-byte blocks**, so it has 4 slots. Addresses are 8 bits, written in hex.

> [!question] Entry Prediction  
> The cache is direct-mapped. A program reads `0x00`, `0x40`, `0x00`, `0x40`.
>
> 1. How many hits occur?
> 2. Suppose you keep the same 4 slots but let each of these blocks live in either of **two** slots. How many hits now?
> 3. Does the number of index bits stay the same?

> [!check]- Answer & Why
>
> 1. **Zero hits.** Block number = address ÷ 16, so these are blocks 0 and 4. Both have remainder 0 when divided by 4, so both need slot 0. Each read evicts the block the next read wants, even though three slots sit empty.
> 2. **Two hits** (the third and fourth reads). The two blocks can now stay in the cache together.
> 3. **No.** Four slots grouped in pairs make only 2 groups. Naming 1 of 2 groups takes 1 bit, not 2.

---

### Conceptual Why + Worked Example

#### Concrete picture: the same four slots, regrouped

| Arrangement | Set 0 | Set 1 | Set 2 | Set 3 |
| --- | --- | --- | --- | --- |
| Direct-mapped (1 way) | 1 slot | 1 slot | 1 slot | 1 slot |
| 2-way | 2 slots | 2 slots |  |  |
| **Fully associative** (4 ways) | all 4 slots |  |  |  |

**Fully associative** is the extreme case: there is only one set, so a block may go in *any* slot. Nothing needs choosing by index, so there are **no index bits**.

Every row has 4 slots × 16 bytes = 64 bytes of data. Regrouping changes *where a block may go*, not *how much data fits*.

#### The field recipe

1. slots = capacity ÷ block size
2. sets = slots ÷ ways
3. offset bits = bits needed to name a byte in a block
4. index bits = bits needed to name a set
5. tag bits = address bits − index bits − offset bits

Apply it to address `0x40` = `0100 0000`:

| Arrangement | Sets | Tag | Index | Offset |
| --- | --- | --- | --- | --- |
| Direct-mapped | 4 | `01` | `00` | `0000` |
| 2-way | 2 | `010` | `0` | `0000` |
| Fully associative | 1 | `0100` | none | `0000` |

**Why the tag grows.** A bit that leaves the index no longer helps choose the set. Blocks that differ only in that bit can now land in the same set, so the tag must record it to tell them apart.

**Two traps to refute**

- *"Adding ways leaves the index width alone."* False at fixed capacity. Each doubling of ways halves the number of sets, removing **one index bit** and adding **one tag bit**.
- *"A 2-way 64-byte cache holds 128 bytes."* False. The stated size already counts every way: 2 sets × 2 ways × 16 bytes = 64 bytes.

#### How the hardware searches a set

Here is the 2-way lookup. The decoder (ch02.it01) uses the index to pick one set. Both ways are compared **at the same time**, and a multiplexer passes through the data from the way that matched.

```mermaid
flowchart LR
  A["Address: tag, index, offset"]
  A -->|index| D["Decoder picks one set"]
  D --> W0["Way 0 of set: valid, tag, data"]
  D --> W1["Way 1 of set: valid, tag, data"]
  A -->|tag| C0["Comparator 0, gated by valid"]
  A -->|tag| C1["Comparator 1, gated by valid"]
  W0 -->|stored tag| C0
  W1 -->|stored tag| C1
  C0 -->|match0| H["OR gives hit"]
  C1 -->|match1| H
  W0 -->|data| M["2-to-1 multiplexer"]
  W1 -->|data| M
  C1 -->|match1 is select| M
  M --> B["Byte selector"]
  A -->|offset| B
```

If `match1` is 1, the multiplexer passes way 1; otherwise it passes way 0. On a miss, `hit` is 0 and that output is ignored.

#### Which block leaves? Least-recently-used

When a set is full and a new block arrives, one block must go. **Least-recently-used (LRU)** replacement evicts the block *in that set* whose last use is furthest in the past.

The reason is temporal locality: a block used recently is a good bet to be used again soon. It is a bet, not a guarantee.

For each access:

1. Use the index to find the set.
2. Compare the tag with **every valid way** in that set.
3. **Hit:** mark that way as most recently used.
4. **Miss:** fill an empty way if there is one (lowest number first, our convention). Otherwise evict the LRU way. Mark the new block most recently used.

With 2 ways, one bit per set is enough to remember which way is LRU.

#### Worked Example: 2-way, 64 bytes, 16-byte blocks

Layout: **3 tag bits · 1 index bit · 4 offset bits**. Set contents are written as tags, `[way0, way1]`.

| # | Address | tag · index · offset | Set before | Result | Set after | LRU next |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x04` | `000·0·0100` | set 0: [–, –] | miss | [000, –] | way 1 empty |
| 2 | `0x40` | `010·0·0000` | set 0: [000, –] | miss | [000, 010] | way 0 |
| 3 | `0x0C` | `000·0·1100` | set 0: [000, 010] | **hit** | [000, 010] | way 1 |
| 4 | `0x80` | `100·0·0000` | set 0: [000, 010] | miss | [000, 100] | way 0 |
| 5 | `0x08` | `000·0·1000` | set 0: [000, 100] | **hit** | [000, 100] | way 1 |
| 6 | `0x40` | `010·0·0000` | set 0: [000, 100] | miss | [000, 010] | way 0 |
| 7 | `0x10` | `000·1·0000` | set 1: [–, –] | miss | [000, –] | way 1 empty |
| 8 | `0x00` | `000·0·0000` | set 0: [000, 010] | **hit** | [000, 010] | way 1 |

**Why each step goes that way**

- **Steps 1–2:** These are the colliding pair from the prediction. They now share set 0 and sit side by side.
- **Step 3:** `0x0C` is in the same block as `0x04`, only at a different offset. The hit makes way 1 the LRU.
- **Step 4:** The set is full, so tag `010` leaves. Tag `000` *arrived* first but was *used* more recently. LRU goes by use, not arrival.
- **Steps 5–6:** Using `000` again protects it, so `100` is evicted when `010` returns.
- **Step 7:** Tag `000` with index 1 is a different block from tag `000` with index 0. Each set keeps its own LRU record.
- **Step 8:** Set 0 still holds tag `000`, so this hits.

**Result: 3 hits out of 8.** A direct-mapped cache of the same size gets **0 hits**: blocks 0, 4 and 8 keep replacing one another in slot 0, and step 7 uses slot 1 for the first time.

---

### Faded Example

Make the same 64-byte cache **fully associative**. Track the tags in a list ordered from **least** recently used (left) to **most** recently used (right).

First fill in: offset bits = ___, index bits = ___, tag bits = ___. Then complete rows 6–8.

| # | Address | Tag (hex) | Result | Order after (LRU → newest) |
| --- | --- | --- | --- | --- |
| 1 | `0x00` | 0 | miss | 0 |
| 2 | `0x40` | 4 | miss | 0, 4 |
| 3 | `0x80` | 8 | miss | 0, 4, 8 |
| 4 | `0xC0` | C | miss | 0, 4, 8, C |
| 5 | `0x04` | 0 | hit | 4, 8, C, 0 |
| 6 | `0x10` | ___ | ___ | ___ |
| 7 | `0x48` | ___ | ___ | ___ |
| 8 | `0x0C` | ___ | ___ | ___ |

> [!question] Complete the blanks  
> Give the three field widths and rows 6–8. For each miss, name the evicted tag.

> [!check]- Answer & Why  
> **Fields:** offset 4, index 0, tag 4. There is one set, so there is nothing for an index to choose.
>
| # | Tag | Result | Order after | Why |
| --- | --- | --- | --- | --- |
| 6 | 1 | miss, evict 4 | 8, C, 0, 1 | All slots are full and 4 is leftmost |
| 7 | 4 | miss, evict 8 | C, 0, 1, 4 | 4 was just evicted, so it must be fetched again |
| 8 | 0 | hit | C, 1, 4, 0 | 0 moves to the newest end |
>
> Total: 2 hits out of 8. If you evicted tag 0 at step 6, you went by arrival order and forgot that the hit at step 5 refreshed it.

---

### Boundary Conditions & Failure Modes

#### More ways cost hardware and time

An N-way cache needs **N comparators** per lookup, plus wider logic to select the matching way's data. That selection sits on the path to the data, so it can lengthen the critical path and increase hit time.

At a more realistic size (32 KiB, 64-byte blocks, 32-bit addresses):

| Ways | Sets | Tag / index / offset | Comparators used per lookup |
| --- | --- | --- | --- |
| 1 | 512 | 17 / 9 / 6 | 1 |
| 4 | 128 | 19 / 7 / 6 | 4 |
| 8 | 64 | 20 / 6 / 6 | 8 |
| 512 (fully associative) | 1 | 26 / 0 / 6 | 512 |

Tracking exact LRU order also takes more bits and logic as ways increase, so real designs often only approximate it. An LRU trace may then differ from what such hardware does.

#### LRU can lose every time

Cycle through **one more block than a set holds**. Read blocks starting at `0x00`, `0x20`, `0x40`, then repeat, using our 64-byte cache. Call them blocks 0, 2 and 4.

| Access | 0 | 2 | 4 | 0 | 2 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct-mapped | miss | miss | miss | miss | **hit** | miss |
| 2-way LRU | miss | miss | miss | miss | miss | miss |

In the 2-way cache all three blocks map to set 0. LRU always evicts exactly the block that will be needed next. The direct-mapped cache puts block 2 alone in slot 2, where it survives.

So **more ways do not guarantee more hits** for every trace.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either key.

> [!question] Exit Problem  
> A cache holds **128 bytes**, uses **16-byte blocks**, is **2-way** with LRU, and takes **8-bit addresses**.
>
> a. Give the number of sets and the tag, index and offset widths.  
> b. Trace: `0x00`, `0x40`, `0x00`, `0x80`, `0x50`, `0x00`, `0x40`, `0x88`. Mark each hit or miss and name any evicted block.  
> c. Repeat for a direct-mapped cache of the same size. Compare the results.

> [!check]- Answer & Why  
> **a.** 128 ÷ 16 = 8 slots, and 8 ÷ 2 = **4 sets**. Offset 4, index 2, tag 2.
>
> **b.** 2-way:
>
| Address | Set | Tag | Result | Set's tags after (LRU → newest) |
| --- | --- | --- | --- | --- |
| `0x00` | 0 | 00 | miss | 00 |
| `0x40` | 0 | 01 | miss | 00, 01 |
| `0x00` | 0 | 00 | hit | 01, 00 |
| `0x80` | 0 | 10 | miss, evict `0x40` block | 00, 10 |
| `0x50` | 1 | 01 | miss | 01 |
| `0x00` | 0 | 00 | hit | 10, 00 |
| `0x40` | 0 | 01 | miss, evict `0x80` block | 00, 01 |
| `0x88` | 0 | 10 | miss, evict `0x00` block | 01, 10 |
>
> **2 hits** (third and sixth accesses).
>
> **c.** Direct-mapped has 8 sets: offset 4, index 3, tag 1. `0x00` and `0x80` use slot 0, `0x40` uses slot 4, and `0x50` uses slot 5.
>
> In order: miss, miss, **hit**, miss (evicts `0x00`), miss, miss (evicts `0x80`), **hit**, miss (evicts `0x00`).
>
> Also **2 hits**, but different ones (third and seventh). With 8 slots, `0x00` and `0x40` never collided in the direct-mapped cache. Associativity helps only when it relieves competition that the trace actually creates.

> [!question] Transfer: From a Loop to a Design Choice  
> Arrays `A`, `B` and `C` each hold four 4-byte integers. They start at `0x00`, `0x40` and `0x80`.
>
> 
>
```python
for i in range(4):
    total += A[i] + B[i] + C[i]   # reads A[i], then B[i], then C[i]
```
>
> Count only the array reads. The cache starts empty, holds 64 bytes, uses 16-byte blocks and is 2-way with LRU.
>
> a. How many of the 12 reads hit?  
> b. Which helps: doubling capacity to 128 bytes while staying 2-way, or keeping 64 bytes and going 4-way?

> [!check]- Answer & Why  
> **a. Zero hits.** Each array is 16 bytes, so it fits in one block. The three blocks all map to set 0, which has only 2 ways. The reads cycle A, B, C, so LRU evicts the next one needed every time.
>
> **b. Going 4-way helps.** With 64 bytes and 4 ways there is one set holding all three blocks. The first 3 reads miss and the other **9 hit**.
>
> Doubling capacity while staying 2-way gives 4 sets and index bits 5–4. All three starting addresses have `00` in those bits, so they still share one 2-way set: **0 hits**. The problem was the number of places these particular blocks could go, not the total space.

---

### Retention Anchors

**Decision triggers**

- "Capacity" plus "N-way": compute **sets = capacity ÷ block size ÷ N** before splitting any address.
- Several busy blocks with the same index: check whether the set has enough ways for all of them.
- A full set on a miss: look at **last use**, within **that set only**.

**Invariants**

- capacity = sets × ways × block size
- address bits = tag + index + offset
- At fixed capacity and block size, doubling the ways means one less index bit, one more tag bit and the same offset.
- Direct-mapped is 1-way. Fully associative is one set with no index.

**Error traps**

- Keeping the old index width after changing associativity.
- Multiplying the stated capacity by the number of ways.
- Forgetting that a **hit** updates the LRU order.
- Evicting the oldest arrival instead of the least recently used.
- Assuming more ways must always give more hits.

**Connections.** ch07.it03 is the 1-way case of this procedure. The decoder and multiplexer from ch02.it01 are the parts that pick the set and the matching way. Next, you will sort misses by *why* they happened.

## Classifying Misses: Compulsory, Capacity, Conflict

## Classifying Misses: Compulsory, Capacity, Conflict

### Advance Organizer

**Where you are.** You can already build a cache whose blocks are found by *index* (which set to look in) and *tag* (which block is stored there). In the last unit, ch07.it04, you gave each set several *ways* (slots), so two blocks that map to the same set can coexist, and *LRU* (least recently used) picks which block leaves when a set is full.

**The problem this unit solves.** A cache reports one number: misses. That number does not say what to change. More total storage, more ways per set, and larger blocks each fix some misses and do nothing for others. Buying the wrong fix wastes hardware.

**The tool.** Sort every miss into one of three named causes. Each cause points to a different fix.

**Reading convention.** To keep traces short, each reference below is already a **block number**: the address with the offset bits dropped. In a cache with $S$ sets, the index is `block number mod S`, which is the low bits of the block number. Every cache here holds 4 blocks in total unless stated.

> [!question] Entry Prediction  
> A 4-block **direct-mapped** cache (1 way per set, 4 sets) sees the block trace `0, 4, 0, 4`. Blocks 0 and 4 both have index $0 \bmod 4 = 4 \bmod 4 = 0$.
>
> 1. How many of the 4 references miss?
> 2. A **fully associative** 4-block LRU cache (one set, 4 ways) sees the same trace. How many references miss there?
> 3. Both caches hold 4 blocks. Which of the misses in part 1 are "the cache's fault" and which are unavoidable?

> [!check]- Answer & Why
>
> 1. All 4 miss. Block 0 and block 4 share set 0, which has one slot, so each reference evicts the other.
> 2. Only 2 miss (the first touch of 0 and of 4). The other two hit, because there is room for both blocks.
> 3. The first touch of each block is unavoidable. A block cannot be in the cache before anyone has asked for it, so those 2 misses happen in any cache. The other 2 misses (references 3 and 4) are caused by the *placement rule*: a more flexible cache of the same size would have avoided them. That difference is the core of this unit.

### Concrete-to-Abstract Model

**Concrete case: one trace, two cache shapes.**

- **Shape DM4:** direct-mapped, 4 sets × 1 way. Index = block mod 4.
- **Shape FA4:** fully associative, 1 set × 4 ways, LRU replacement. Any block can sit in any way.

Trace of 10 block references: `0, 4, 0, 4, 1, 2, 3, 5, 0, 4`.

The FA column lists the cache contents after each reference, from least recently used (left) to most recently used (right).

| Ref | Block | DM4 set | DM4 slot before → after | DM4 | FA4 contents after (LRU → MRU) | FA4 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | empty → 0 | miss | [0] | miss |
| 2 | 4 | 0 | 0 → 4 | miss | [0, 4] | miss |
| 3 | 0 | 0 | 4 → 0 | miss | [4, 0] | hit |
| 4 | 4 | 0 | 0 → 4 | miss | [0, 4] | hit |
| 5 | 1 | 1 | empty → 1 | miss | [0, 4, 1] | miss |
| 6 | 2 | 2 | empty → 2 | miss | [0, 4, 1, 2] | miss |
| 7 | 3 | 3 | empty → 3 | miss | [4, 1, 2, 3] (evict 0) | miss |
| 8 | 5 | 1 | 1 → 5 | miss | [1, 2, 3, 5] (evict 4) | miss |
| 9 | 0 | 0 | 4 → 0 | miss | [2, 3, 5, 0] (evict 1) | miss |
| 10 | 4 | 0 | 0 → 4 | miss | [3, 5, 0, 4] (evict 2) | miss |

DM4 misses all 10 references. FA4 misses 8 and hits 2. Same 4 blocks of storage, different outcomes.

**Representational model: the classification test.** Apply two questions, in this order, to every miss in the cache under study.

```mermaid
flowchart TD
  A["A reference misses in the cache under study"] --> B{"Is this the first time this block is ever referenced?"}
  B -- "yes" --> C["COMPULSORY<br/>fix: larger blocks or fetching before first use"]
  B -- "no" --> D{"Would a fully associative LRU cache with the same total number of blocks also miss?"}
  D -- "yes" --> E["CAPACITY<br/>fix: more total blocks"]
  D -- "no" --> F["CONFLICT<br/>fix: more ways per set"]
```

**Abstract statement.** The three names are:

- **Compulsory miss** (also called a cold miss): the first reference ever to that block. No cache of any size or shape can avoid it, because the block has never been loaded.
- **Capacity miss**: not a first reference, but even a fully associative LRU cache with the same total number of blocks would also miss. The cache is too small for the blocks the program keeps cycling through.
- **Conflict miss**: not a first reference, and the fully associative LRU cache would have hit, but this cache misses. Blocks crowded into one set while other sets had room.

**Invariant:** every miss gets exactly one label, and the order of the two questions matters. Ask "first time ever?" before consulting the fully associative cache, because the fully associative cache also misses on first touches.

**Shortcut for the fully associative question.** A fully associative LRU cache with $N$ blocks hits on a reuse exactly when **fewer than $N$ distinct other blocks** were referenced since this block's last use. If $N$ or more distinct others intervened, LRU has pushed the block out.

### Worked → Faded Practice + Misconception Repair

**Worked example: classify DM4's misses on the trace above.**

*Ref 1 (block 0).* Step 1: has block 0 been referenced before? No. **Compulsory.** *Why:* the cache cannot hold something never requested. Refs 2 (block 4) is the same.

*Ref 3 (block 0).* Step 1: block 0 appeared at ref 1, so it is not compulsory. Step 2: what did FA4 do at ref 3? **Hit.** Check with the shortcut: since ref 1, only 1 distinct other block (block 4) intervened, and $1 < 4$. DM4 missed anyway, because block 4 took over set 0's only slot. **Conflict.** *Why:* the data would have fit; the placement rule threw it out. Ref 4 is the same by the same reasoning.

*Ref 9 (block 0).* Step 1: not first. Step 2: FA4 **missed** at ref 9 (block 0 was evicted at ref 7). Shortcut check: since the last use of block 0 at ref 3, the distinct other blocks are 4, 1, 2, 3, 5, which is 5 blocks, and $5 \ge 4$. **Capacity.** *Why:* no placement rule could have helped, because a 4-block cache cannot keep block 0 alive across 5 other blocks under LRU.

> [!question] Faded Step  
> Classify refs 5–8 and 10, then tally DM4's misses as (compulsory, conflict, capacity).
>
> - Ref 8 (block 5): DM4 evicted block 1 from set 1. Is that eviction evidence of a conflict miss?
> - Ref 10 (block 4): apply the shortcut starting from the last use of block 4.

> [!check]- Answer & Why
>
> - Refs 5, 6, 7 (blocks 1, 2, 3) and ref 8 (block 5) are **compulsory**: each block appears for the first time. Ref 8 evicting block 1 does not make it a conflict miss. The label depends on whether the block was seen before, and block 5 never was.
> - Ref 10 (block 4): last used at ref 4. Distinct others since: 0 (ref 9 counts), 1, 2, 3, 5, which is 5 blocks, and $5 \ge 4$. FA4 misses too, so **capacity**.
> - Tally: compulsory = refs 1, 2, 5, 6, 7, 8 → **6**. Conflict = refs 3, 4 → **2**. Capacity = refs 9, 10 → **2**. Total $6 + 2 + 2 = 10$, matching DM4's 10 misses.

**Does the label predict the fix?** Re-run the same trace on three redesigned caches. Each is a *prediction check* on the table of causes.

| Cache | Total blocks | Misses | Compulsory | Conflict | Capacity |
| --- | --- | --- | --- | --- | --- |
| DM4 (original) | 4 | 10 | 6 | 2 | 2 |
| 2-way, 2 sets (index = block mod 2) | 4 | 8 | 6 | 0 | 2 |
| FA4, LRU | 4 | 8 | 6 | 0 | 2 |
| DM8 (index = block mod 8) | 8 | 6 | 6 | 0 | 0 |

- Adding ways (2-way) removed exactly the 2 conflict misses and left capacity untouched.
- Doubling total blocks (DM8) removed the capacity misses. Blocks 0, 1, 2, 3, 4, 5 all get different indexes mod 8, so nothing collides either.
- Neither change touched the 6 compulsory misses.

**Misconception 1: "Any miss on a block that was cached before is a conflict miss."**  
Refs 9 and 10 are misses on blocks that *were* in DM4 earlier. Yet they are capacity misses, because FA4 missed them too. "It was here before" only rules out compulsory. The fully associative comparison is what separates conflict from capacity. If you relabelled refs 9 and 10 as conflicts, you would buy more ways, and the table shows that 2-way and FA4 still miss both.

**Misconception 2: "A bigger cache with the same block size removes compulsory misses."**  
DM8 has twice the storage of DM4, yet still misses 6 times, exactly the 6 first touches. A block that has never been loaded misses no matter how much empty space exists. Compulsory misses shrink only if one miss loads more useful data (larger blocks, which exploit spatial locality: a later reference to a neighbor lands in the same block) or if the block is fetched before it is first requested.

**Boundary condition: the convention can behave oddly under LRU.**

> [!question] Boundary Check  
> Trace: `0, 1, 2, 3, 4, 0, 1, 2, 3, 4` (5 distinct blocks, repeated). Which has **fewer** misses on it, DM4 or FA4 with LRU? Then say what the convention's "conflict = DM misses minus FA misses" gives.

> [!check]- Answer & Why
>
> - **FA4:** refs 1–4 miss. Ref 5 (block 4) evicts block 0. Then block 0 misses and evicts 1, block 1 misses and evicts 2, and so on. LRU always evicts the block needed soonest. All **10** miss.
> - **DM4:** blocks 1, 2, 3 sit in sets 1, 2, 3 and are never disturbed; only blocks 0 and 4 fight over set 0. Misses are refs 1, 2, 3, 4, 5 (block 4), 6 (block 0), and 10 (block 4), which is **7**. Refs 7, 8, 9 hit.
> - Conflict = $7 - 10 = -3$. A negative conflict count is meaningless as a count of "avoidable" misses. The fully associative LRU cache is a *reference yardstick*, not a perfect cache, and cyclic patterns slightly bigger than the cache can make it worse than a simple one. Treat the three labels as a **diagnostic convention**, not a law about every access pattern.
>
> Also, when several processors each have their own cache and share data, a block can disappear from one cache because another processor changed it. Those misses fit none of the three labels.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> In your own words, explain why a miss on a block that was previously in the cache is *not automatically* a conflict miss, and say which single extra question decides between capacity and conflict.

> [!check]- Answer & Why  
> Being previously cached only proves the block is not a first touch (so not compulsory). A block can leave a cache for two different reasons: the whole cache was too small to hold everything in use (capacity), or the placement rule forced it out even though other slots were free (conflict). The deciding question: "Would a fully associative LRU cache with the same total number of blocks also miss here?" If yes, size was the limit, so capacity. If no, placement was the limit, so conflict. Because the two causes have different fixes (more blocks vs. more ways), mixing them up means buying the wrong hardware.

> [!question] Exit Check 2: Novel Application  
> A 4-block direct-mapped cache (index = block mod 4) runs the trace `2, 6, 10, 2, 6, 10`. Compare against a 4-block fully associative LRU cache.
>
> 1. Classify all 6 references.
> 2. A colleague proposes switching to a 2-way cache with 2 sets (index = block mod 2), same 4 blocks. Predict its miss count on this trace, and say whether it fixes the problem.

> [!check]- Answer & Why
>
> 1. In DM4, $2 \bmod 4 = 6 \bmod 4 = 10 \bmod 4 = 2$, so all three blocks fight over set 2 and all 6 references miss. FA4 misses refs 1–3 (first touches) and then hits refs 4–6, since only 2 distinct other blocks intervened ($2 < 4$). Refs 1–3 are **compulsory**; refs 4–6 are **conflict**; capacity = 0.
> 2. Blocks 2, 6, 10 are all even, so with index = block mod 2 they all land in set 0, which has only 2 ways. Three blocks cycling through a 2-way LRU set evict each other every time, giving **6 misses**. The change does *not* fix the problem. Removing a conflict requires enough ways in the crowded set to hold every block that collides there (here, at least 3, which the 4-way/fully associative shape provides). The label "conflict" says more flexibility would help, but the fix must add enough of it.

### Retention Anchors

**Core primitives**

- **Compulsory miss:** the first-ever reference to a block; unavoidable in any cache.
- **Capacity miss:** non-first reference that a same-size fully associative LRU cache also misses.
- **Conflict miss:** non-first reference that a same-size fully associative LRU cache would hit, but this cache misses.

**Causal edges**

- First touch → compulsory → fix by loading more per miss (larger blocks) or fetching early; more total blocks does not help.
- Too many distinct blocks in use for the total size → capacity → fix by adding total blocks.
- Placement crowds blocks into one set while other slots are free → conflict → fix by adding ways to the crowded set.
- Test order: first-ever? Then ask what a fully associative LRU cache of equal size would do.
- Shortcut: a reuse hits in fully associative LRU with $N$ blocks only if fewer than $N$ distinct other blocks came between the two uses.

**Boundary conditions**

- The fully associative LRU cache is a yardstick, not an optimum; on cyclic patterns slightly larger than the cache it can miss more than a direct-mapped cache, giving a negative "conflict" count.
- Misses caused by other processors' changes to shared blocks fall outside these three labels.
- Conflict fixes must add enough ways in the crowded set; a 2-way set still thrashes on 3 colliding blocks.

**Next:** ch07.it06 asks what a cache does when the processor changes the contents of a block, not just reads it.

## Writes: Write-Through, Write-Back, and Dirty Lines

## Writes: Write-Through, Write-Back, and Dirty Lines

### Advance Organizer

**Where we are.** Chapter 7 asks how a small, fast cache can stand in for a large, slow main memory. So far every trace has been about *loads*: finding a block, missing, and choosing a victim. Last unit (Set Associativity and Replacement) showed that a set can hold several ways, and that a rule such as LRU picks the **victim**, the line that gets thrown out to make room.

**The problem this unit solves.** A program also *stores*. A store changes data that exists in two places at once: the copy in the cache and the original in main memory. If the two copies disagree, which one is right, and when must the other catch up? The answer changes how much traffic reaches the slow memory.

**What you will be able to do.** Take a trace of mixed loads and stores, apply a write policy, and count how many writes reach main memory, including the ones hidden inside evictions.

**Connection to earlier work.**

- A cache line is the same kind of storage you met in the register file (ch03.it03). It holds a value, and it changes only when a write signal fires. This unit adds one more bit of state to each line, and that bit behaves like a tiny register: set on a store, cleared on a fill, otherwise holding its value.
- The traces use the direct-mapped cache from ch07.it03. Everything here applies unchanged to set-associative caches. The replacement rule picks the victim, and the policies below decide whether the victim must be saved.

> [!question] Entry Prediction  
> A cache already holds the block containing address `0x24`. A program stores a new value to `0x24` **ten times in a row** and touches nothing else. Predict how many times main memory receives a write during those ten stores under each rule:  
> (a) "every store is sent to memory immediately", and  
> (b) "a store changes only the cache, and memory is updated later".  
> Under rule (b), when does memory eventually learn the final value?

> [!check]- Answer & Why  
> (a) Ten writes, one per store. (b) Zero during the ten stores. Memory is updated only when the cached block is eventually evicted, with **one** write of the whole block carrying the final value. Rule (b) merges many stores into a single trip to memory, which is why it exists. The price is that memory is out of date until that eviction.

### Concrete-to-Abstract Model

**Two vocabulary items first.**

- **Stale** means out of date: a copy that no longer matches the newest value.
- **Main memory** is the big, slow memory behind the cache. One "memory write" in this unit is one trip that sends data to it.

**Two answers to "when does memory find out?"**

| Policy | What a store hit does | Is memory always up to date? |
| --- | --- | --- |
| **Write-through** | Updates the cache word **and** sends the write to memory right away | Yes |
| **Write-back** | Updates the cache word only, then marks the line **dirty** | No, memory is stale until the line is evicted |

A **dirty bit** is a new 1-bit field in each line. Dirty = 1 means "this line was changed after it came in, so memory's copy is stale." Dirty = 0 (a **clean** line) means "memory has the same data." A line now holds four fields:

| valid | dirty | tag | data (the block) |
| --- | --- | --- | --- |

Write-through does not need a dirty bit, because its lines are never ahead of memory.

**A second, separate choice: what does a store *miss* do?** Here **write-allocate** means "allocate (reserve) a cache line for this block." On a store miss it brings the block into the cache first and then performs the store as a hit. The alternative, **no-write-allocate**, skips the cache and writes the word straight to memory, leaving the cache untouched. The common pairings are write-back with write-allocate, and write-through with no-write-allocate. Other pairings are legal.

```mermaid
flowchart TD
  S["Store arrives"] --> H{"Valid and tag matches?"}
  H -->|"hit"| P{"Write policy"}
  P -->|"write-through"| T1["Update cache word AND write word to memory"]
  P -->|"write-back"| B1["Update cache word, set dirty = 1, memory untouched"]
  H -->|"miss"| A{"Write-allocate?"}
  A -->|"yes"| F["Pick victim. If victim dirty, write its block to memory. Read new block. Then redo as a hit"]
  A -->|"no"| M["Write word to memory only. Cache unchanged"]
```

**The invariant to remember:** *a dirty line holds the only up-to-date copy of its block.* Everything else follows from that:

- Evicting a dirty line without saving it would destroy the newest data, so it **must** be written to memory.
- Evicting a clean line destroys nothing, since memory already has the same data, so it is simply dropped.

### Worked → Faded Practice + Misconception Repair

**Setup (assumed for every trace here).** Addresses are 8 bits. Blocks are 16 bytes (4-bit offset). The cache is direct-mapped with 4 lines (2-bit index). A word is 4 bytes. Decode each address with the division-with-remainder you already know. The block number is $\lfloor \text{addr}/16 \rfloor$, the index is block mod 4, and the tag is $\lfloor \text{block}/4 \rfloor$.

| Address | Block | Index | Tag |
| --- | --- | --- | --- |
| `0x10`, `0x14`, `0x18` | 1 | 1 | 0 |
| `0x50` | 5 | 1 | 1 |
| `0x80` | 8 | 0 | 2 |
| `0xC0` | 12 | 0 | 3 |

**Worked example: write-back + write-allocate, all lines start invalid.** Dirty is written D.

| # | Access | Result | What happens and why | Line state after | Block writes to memory so far |
| --- | --- | --- | --- | --- | --- |
| 1 | Load `0x10` | miss (empty) | Read block 1 in. A fill brings in data identical to memory, so D = 0. | idx1: tag 0, D=0 | 0 |
| 2 | Store `0x14` | hit | Change the cache word only and set D = 1. Memory is deliberately not touched. | idx1: tag 0, D=1 | 0 |
| 3 | Store `0x18` | hit | Same line. D is already 1 and stays 1. | idx1: tag 0, D=1 | 0 |
| 4 | Store `0x14` | hit | The same word is overwritten again, still with no memory traffic. | idx1: tag 0, D=1 | 0 |
| 5 | Load `0x50` | miss (tag 0 ≠ 1) | The victim, block 1, has D = 1, so its newest data exists nowhere else. **Write the 16-byte block to memory**, then read block 5. | idx1: tag 1, D=0 | 1 |
| 6 | Load `0x10` | miss | The victim, block 5, has D = 0, so memory already matches. **Drop it silently**, then read block 1. | idx1: tag 0, D=0 | 1 |
| 7 | Store `0x80` | miss (empty) | Write-allocate: read block 8 first, then store into it, so D = 1. No victim, and no memory write yet. | idx0: tag 2, D=1 | 1 |
| 8 | Load `0xC0` | miss (tag 2 ≠ 3) | The victim, block 8, has D = 1, so **write it back**, then read block 12. | idx0: tag 3, D=0 | 2 |

**Result: 2 block writes and 5 block reads.** Steps 2 to 4 were three stores that became one block write at step 5.

**Same trace under write-through + no-write-allocate** (here a store hit is a memory write, and lines are never dirty):

- Stores 2, 3 and 4 hit, so that is 3 word writes.
- Store 7 misses, so the word goes straight to memory. That is a 4th word write, and block 8 is never loaded.
- Evictions at steps 5, 6 and 8 cost nothing. At step 8, index 0 is still empty.
- Result: **4 word writes and 4 block reads.**

|  | Write operations | Bytes written | Block reads |
| --- | --- | --- | --- |
| Write-back + allocate | 2 | 2 × 16 = 32 | 5 |
| Write-through + no-allocate | 4 | 4 × 4 = 16 | 4 |

Fewer write *operations* is not always fewer *bytes*. Here each dirty line held only one or two changed words, yet the whole block was sent. Write-back wins when the same block is stored to many times before eviction, as in the entry prediction: ten stores cost 40 bytes through, versus one 16-byte write back. Write-allocate also adds a read on a store miss, as step 7 shows.

**Faded practice.** Same cache, write-back + write-allocate, all lines start invalid. Rows 1–4 are done for you:

| # | Access | Block / idx / tag | Outcome | Block writes so far |
| --- | --- | --- | --- | --- |
| 1 | Store `0x20` | 2 / 2 / 0 | miss, empty: read block 2, store, D=1 | 0 |
| 2 | Store `0x2C` | 2 / 2 / 0 | hit, D stays 1 | 0 |
| 3 | Load `0x60` | 6 / 2 / 1 | miss: victim block 2 dirty, write it, read block 6, D=0 | 1 |
| 4 | Store `0x60` | 6 / 2 / 1 | hit, D=1 | 1 |
| 5 | Load `0xA0` | 10 / 2 / 2 | ? | ? |
| 6 | Load `0x20` | 2 / 2 / 0 | ? | ? |

> [!question]  
> Complete rows 5 and 6 (is the victim dirty, and was a memory write needed?). Then give the totals of block writes and block reads for this trace.

> [!check]- Answer & Why  
> Row 5: the victim is block 6, which was dirtied by the store in row 4 (D = 1), so it is written back. Block writes = 2. Block 10 is read in with D = 0. Row 6: the victim is block 10, which was only loaded (D = 0), so it is dropped with no write. Block writes stay at 2. **Totals: 2 block writes, 4 block reads** (rows 1, 3, 5, 6). The dirty bit alone decides whether an eviction costs a write.

> [!question]  
> Now run the same six accesses under write-through + no-write-allocate. How many word writes and block reads?

> [!check]- Answer & Why  
> Row 1: store miss, so write the word to memory (1) and leave the cache alone. Row 2: block 2 is *still not cached*, so it misses again and writes again (2). Row 3: load miss into empty index 2, a read. Row 4: store hit, write through (3). Rows 5 and 6: load misses whose victims are clean, so reads only. **Totals: 3 word writes, 3 block reads.** No-write-allocate means a store miss never fills the cache, so a later store to the same block misses again.

**Misconception 1: "A write hit in a write-back cache updates main memory immediately."**  
It does not. After step 4 of the worked trace, the cache holds the newest value of `0x14` and memory still holds the value it had before step 1. The dirty bit exists to record that this gap is open. The *CPU* never sees the stale value, because it checks the cache first and a hit returns the cache's word. Only something that reads memory *without* going through this cache can see it.

**Misconception 2: "Every evicted line must be written to memory."**  
Only dirty lines must be. In step 6 the clean victim was dropped with no write. In a write-through cache no line is ever dirty, so evictions never write.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In one or two sentences, explain why a write-back cache may evict a clean line with no memory write, but must write back a dirty line. Use the words *stale* and *only up-to-date copy*.

> [!check]- Answer & Why  
> A clean line's data equals memory's data, so discarding it loses nothing. A dirty line is the only up-to-date copy, and memory's version is stale. Discarding it would permanently lose the program's stores, so it has to be saved to memory first.

> [!question]  
> **Novel application.** Array `a` has 4 words starting at `0x40`, and the cache is empty. The loop is `for i in range(4): a[i] = a[i] + 1`. It loads each element and then stores it back. After the loop, the program loads `0x80` and then loads `0xC0`. Using the same cache geometry and write-back + write-allocate, count the memory writes (a) during the loop, (b) at the load of `0x80`, and (c) at the load of `0xC0`. Then give the memory write count during the loop under write-through.

> [!check]- Answer & Why  
> `0x40`–`0x4C` is block 4 (index 0, tag 1), so all four elements share one line. The first load misses and fills it. The other seven accesses hit, and each store sets D = 1. (a) **0** writes during the loop. (b) `0x80` is block 8 (index 0, tag 2), so it evicts the dirty block 4: **1** block write. (c) `0xC0` is block 12 (index 0, tag 3), so it evicts block 8, which was only loaded and is clean: **0** writes. Under write-through the four store hits each send a word: **4** word writes during the loop, and the later evictions cost nothing.

> [!question]  
> **Boundary case.** In the worked trace, after step 4 a network card (a device that reads main memory directly, bypassing the CPU's cache) reads address `0x14`. What value does it get under write-through, and under write-back? Name one other kind of hardware that has the same problem.

> [!check]- Answer & Why  
> Under write-through it gets the newest value, because memory is always current. Under write-back it gets the **old** value, because the new one exists only in the dirty cache line, and memory is stale until the line is evicted. The same problem affects a second CPU core with its own cache and its own view of memory. Making these cases agree takes extra mechanisms that are outside this unit.

### Retention Anchors

**Core primitives**

- Write-through: every store hit updates the cache and memory. Memory is always current.
- Write-back: a store hit updates only the cache and sets the line's dirty bit. Memory is stale until eviction.
- Dirty bit: a 1-bit field per line. It is set by a store hit, cleared by a fill, and held otherwise. Dirty = 1 means this line is the only up-to-date copy.
- Write-allocate: a store miss fills the line first, then stores. No-write-allocate: a store miss writes memory only and leaves the cache alone.

**Causal edges**

- Repeated stores to one block become one block write, because the dirty bit merges them until eviction.
- Eviction writes to memory only if dirty = 1, because only dirty data would otherwise be lost.
- Write-allocate turns a store miss into a block read, so it spends memory reads to make later stores hit.
- No-write-allocate lets repeated store misses to one block each write memory.

**Boundary conditions**

- Memory writes counted as operations and as bytes can rank the policies differently: write-back sends whole blocks even when one word changed.
- The CPU never reads stale data from its own cache. Devices and other cores that read memory directly can.
- The policies apply the same way in set-associative caches. The replacement rule picks the victim, and the dirty bit decides whether it is saved.

## From Loop to Miss Pattern: Strides and Thrashing

## From Loop to Miss Pattern: Strides and Thrashing

### Advance Organizer

**Goal.** Given a nested loop, a matrix and a cache, you will predict the miss count by hand and, where possible, repair the loop.

**What you need from earlier units**

- **Trace table (ch00.it05):** one row per step, recording what changed.
- **Miss kinds (ch07.it05):** a *compulsory* miss is the first touch of a block. A *capacity* miss happens because the cache is too small to have kept it. A *conflict* miss happens because too many blocks competed for the same set.
- **Locality (ch07.it01):** *spatial* locality means using neighbors of recent data. *Temporal* locality means reusing the same data soon.
- **Memory as numbered bytes (ch00.it04):** memory is one long line of bytes, even when your data looks like a grid.

**Use this procedure when** loops walk through arrays in a regular pattern. **Miss rate** here means misses ÷ accesses.

---

> [!question] Entry Prediction  
> `M` is an 8×8 matrix of 4-byte integers. The cache holds **4 blocks of 16 bytes**, is fully associative, uses LRU (least-recently-used) replacement, and starts empty.
>
> 
>
```c
// Loop R                          // Loop C
for (i = 0; i < 8; i++)            for (j = 0; j < 8; j++)
  for (j = 0; j < 8; j++)            for (i = 0; i < 8; i++)
    sum += M[i][j];                    sum += M[i][j];
```
>
> Both do 64 additions on the same 64 elements. How many misses does each have?

> [!check]- Answer & Why  
> **Loop R: 16 misses (25%). Loop C: 64 misses (100%).** The arithmetic and data are identical, but the *order* differs. Loop R uses all four numbers in a block right after loading it. Loop C uses one number, moves on, and the block is thrown out before the loop comes back for its neighbor.

---

### Conceptual Why + Worked Example

#### Step 1: Flatten the grid

A matrix is two-dimensional, but memory is not. C uses **row-major layout**: all of row 0 is stored first, then all of row 1, and so on.

$$
\text{address} = \text{base} + (i \times \text{COLS} + j) \times \text{element size}
$$

Here base = 0, COLS = 8 and size = 4, so `M[i][j]` is at byte $(i \times 8 + j) \times 4$. Its block number is the address ÷ 16, dropping the remainder.

|  | columns 0–3 | columns 4–7 |
| --- | --- | --- |
| row 0 | block 0 | block 1 |
| row 1 | block 2 | block 3 |
| row 2 | block 4 | block 5 |
| … | … | … |
| row 7 | block 14 | block 15 |

The same blocks as they sit in memory, with the first jumps of a walk down column 0:

```mermaid
flowchart LR
    B0["Block 0<br/>row 0, cols 0-3"] --> B1["Block 1<br/>row 0, cols 4-7"]
    B1 --> B2["Block 2<br/>row 1, cols 0-3"]
    B2 --> B3["Block 3<br/>row 1, cols 4-7"]
    B3 --> B4["Block 4<br/>row 2, cols 0-3"]
    B0 -. "column walk: +32 bytes" .-> B2
    B2 -. "+32 bytes" .-> B4
```

#### Step 2: Find the stride

The **stride** is the distance in bytes between one access and the next, as the *inner* loop advances.

- Loop R: `j` grows by 1, so the stride is **4 bytes**.
- Loop C: `i` grows by 1, which skips a whole row, so the stride is $8 \times 4 =$ **32 bytes**.

For one pass over data not yet in the cache, with block size $B$ and stride $s$:

- If $s < B$, about $B/s$ accesses share each block, so the miss rate is about $s/B$. Loop R gets $4/16 = 25\%$.
- If $s \ge B$, every access lands in a new block, so that pass misses every time.

The second case does not yet mean *every* access in the whole loop misses. A block loaded in one pass might still be there for the next one.

#### Step 3: Trace both loops

The cache column lists block numbers from least recently used (left) to most recent (right).

**Loop R**

| access | address | block | result | cache after |
| --- | --- | --- | --- | --- |
| M[0][0] | 0 | 0 | miss | 0 |
| M[0][1] | 4 | 0 | hit | 0 |
| M[0][2] | 8 | 0 | hit | 0 |
| M[0][3] | 12 | 0 | hit | 0 |
| M[0][4] | 16 | 1 | miss | 0, 1 |

The pattern *miss, hit, hit, hit* repeats for all 16 blocks: **16 misses**.

**Loop C**

| access | address | block | result | cache after |
| --- | --- | --- | --- | --- |
| M[0][0] | 0 | 0 | miss | 0 |
| M[1][0] | 32 | 2 | miss | 0, 2 |
| M[2][0] | 64 | 4 | miss | 0, 2, 4 |
| M[3][0] | 96 | 6 | miss | 0, 2, 4, 6 |
| M[4][0] | 128 | 8 | miss, evicts 0 | 2, 4, 6, 8 |
| … | … | … | … | … |
| M[7][0] | 224 | 14 | miss, evicts 6 | 8, 10, 12, 14 |
| M[0][1] | 4 | 0 | **miss again**, evicts 8 | 10, 12, 14, 0 |

Block 0 was needed again, but it had already been evicted. This repeats to the end: **64 misses** (16 compulsory, 48 capacity).

#### Step 4: Compare the working set with the cache

A loop's **working set** is the group of blocks it needs to keep in the cache so that its upcoming reuses will hit.

- Loop R needs **1** block at a time. It finishes with a block before moving on.
- Loop C needs **8** blocks: all those touched going down one column, because the next column wants them again. The cache holds 4.

**Thrashing** is what happens next: blocks are repeatedly evicted shortly before they are needed again, so the cache keeps loading data and gets little or no reuse from it.

#### Step 5: Repair by reordering

Swap the two `for` lines in Loop C, which gives Loop R. Misses fall from 64 to 16. The swap is safe here because an integer sum (without overflow) is the same in any order.

> [!warning] Two tempting beliefs, refuted by this trace  
> **"Identical arithmetic means identical speed."** Both loops do 64 additions, but one waits on memory 16 times and the other 64 times. A miss is much slower than a hit.
>
> **"Miss rate depends only on how much data is touched."** Both loops touch the same 16 blocks. Order alone changed the miss rate from 25% to 100%.

---

### Faded Example

`M` is now **16×16**, holding **8-byte** numbers. The cache has **8 blocks of 64 bytes**, fully associative, LRU, initially empty. `M` starts at address 0.

```c
for (j = 0; j < 16; j++)
  for (i = 0; i < 16; i++)
    total += M[i][j];
```

> [!question] Fill in the missing steps
>
> 1. Address of `M[i][j]` = $(i \times 16 + j) \times 8$ *(given)*
> 2. Inner-loop stride = ______ bytes
> 3. In one inner pass, accesses that share a block = ______
> 4. Distinct blocks touched in one inner pass = ______
> 5. Cache holds 8 blocks, so the verdict is ______
> 6. Total misses = ______ out of 256, a rate of ______
> 7. After swapping the loops, misses = ______
> 8. Keeping the *original* order, the smallest number of cache blocks that stops the thrashing = ______

> [!check]- Answer & Why  
> 2. **128.** Advancing `i` skips one row of 16 × 8 bytes.  
> 3. **1.** The stride exceeds the 64-byte block, so each access lands in a different block.  
> 4. **16.** There are 16 rows, and each contributes a different block.  
> 5. **Thrashing.** The working set of 16 blocks exceeds 8. With LRU and the same repeating order, each block is evicted before its turn comes again.  
> 6. **256, or 100%.**  
> 7. **32, or 12.5%.** The stride becomes 8, so each block gives 1 miss and 7 hits. The matrix is $256 \times 8 / 64 = 32$ blocks.  
> 8. **16 blocks.** Columns 0–7 then share 16 loaded blocks, and columns 8–15 share another 16. That is 32 misses in total.

---

### Boundary Conditions & Failure Modes

#### "It fits" may still thrash

Return to the 8×8 integer matrix. Use a **direct-mapped** cache (one possible slot per block) with 8 slots of 16 bytes. Capacity now equals Loop C's working set of 8 blocks.

The slot is `block mod 8` (the remainder after dividing by 8). Column 0 uses blocks 0, 2, 4, …, 14, which map to slots 0, 2, 4, 6, 0, 2, 4, 6. Blocks 8–14 evict blocks 0–6 immediately, and the odd-numbered slots sit unused.

Result: **64 misses**. A fully associative cache of the same size would have only 16, so the extra 48 are **conflict** misses. Always check the sets as well as the total capacity.

#### A big working set is not automatically fatal

A row-by-row walk over a huge matrix still hits on neighbors, because it uses them before eviction. It loses reuse *between* passes, but keeps reuse *within* a block.

#### When the recipe needs adjusting

| Situation | What changes |
| --- | --- |
| Later steps use results from earlier steps | Swapping loops may change the answer. Check dependences first. |
| Decimal (floating-point) sums | A new order can change rounding slightly. |
| Column-major languages (Fortran, MATLAB, Julia) | Columns are stored together, so the fast order flips. |
| Array does not start on a block boundary | Block groupings shift, so recount from real addresses. |

#### Real machines must be measured

Hand predictions ignore two things. **Hardware prefetching** is the processor guessing which block comes next and loading it early. **Compiler transformations** are rewrites of your code by the compiler, which can include swapping your loops.

If you have a C compiler, this experiment is optional. You only need to read the code. Build it with `cc -O1`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N 4096

int main(void) {
    int *a = malloc((size_t)N * N * sizeof *a);
    if (!a) return 1;
    for (int k = 0; k < N * N; k++) a[k] = 1;

    long long sum = 0;
    clock_t t0 = clock();
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) sum += a[i * N + j];
    clock_t t1 = clock();
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++) sum += a[i * N + j];
    clock_t t2 = clock();

    printf("row %.3f s, column %.3f s, sum %lld\n",
           (double)(t1 - t0) / CLOCKS_PER_SEC,
           (double)(t2 - t1) / CLOCKS_PER_SEC, sum);
    free(a);
    return 0;
}
```

Expect the column walk to be slower, but do not expect the time ratio to match a hand-counted miss ratio.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> `G` has **32 rows and 64 columns** of 4-byte numbers, row-major, starting at address **4096**. The cache has **16 blocks of 64 bytes**, fully associative, LRU, initially empty. Only accesses to `G` use it.
>
> 
>
```c
for (c = 0; c < 64; c++)
  for (r = 0; r < 32; r++)
    total += G[r][c];
```
>
> 1. What are the address and block number of `G[3][5]`?
> 2. What is the inner-loop stride?
> 3. How many misses are there, and what is the miss rate?
> 4. Repair the loop and recount.
> 5. If `G` had only **16 rows**, how would the *original* order behave?

> [!check]- Answer & Why
>
> 1. Address $= 4096 + (3 \times 64 + 5) \times 4 = 4884$. Block $= 4884 \div 64$, dropping the remainder, $= 76$.
> 2. $64 \times 4 = 256$ bytes, which is one full row.
> 3. One inner pass touches 32 different blocks, and the cache holds 16. It thrashes: **2048 misses, 100%**.
> 4. Put `r` outside and `c` inside. The stride becomes 4, and 16 elements share each block: $2048 / 16 =$ **128 misses, 6.25%**.
> 5. The working set is now 16 blocks, which exactly fits. There are 1024 accesses and **64 misses (6.25%)**. The loop order is unchanged, but the working set shrank enough to preserve reuse.

> [!question] Transfer: two matrices at once  
> This loop copies `A` into `B` with rows and columns swapped. Both are 8×8 matrices of 4-byte integers, stored separately, each starting on a block boundary.
>
> 
>
```c
for (i = 0; i < 8; i++)
  for (j = 0; j < 8; j++)
    B[j][i] = A[i][j];    // read A, then write B
```
>
> The cache has 4 blocks of 16 bytes, fully associative, LRU, initially empty. A write miss loads the block (write-allocate).
>
> Predict the misses for `A`, for `B`, and in total. Does swapping the two loops help?

> [!check]- Answer & Why  
> **As written: A has 16 misses, B has 64, for 80 of 128 (62.5%).**
>
> - `A` is read along its rows (stride 4). Its current block is reused often enough to stay recent, giving 1 miss per 4 accesses.
> - `B` is written down its columns (stride 32). It touches 8 different blocks before returning to any of them, so each is already gone.
>
> **Swapped: A has 64 misses, B has 16, and the total is still 80.** The problem has only moved from `B` to `A`. Element `(i, j)` of one matrix pairs with `(j, i)` of the other, so a short stride for one forces a long stride for the other. Loop swapping is a useful repair, but not a universal one.

---

### Retention Anchors

**Decision triggers**

- When you see nested loops over a matrix, ask which index changes fastest and how many bytes it jumps.
- When the inner stride is at least one block, count the blocks in a full inner pass and ask whether they survive until reused.
- When two arrays want opposite orders, expect swapping to fall short.

**Invariants**

- Flatten first: row-major index = $i \times \text{COLS} + j$.
- Stride decides how much you get from each loaded block.
- Working set, compared against capacity **and** sets, decides whether blocks survive for reuse.

**Error traps**

- Reading the stride from the outer loop instead of the inner one.
- Forgetting to multiply by the element size.
- Saying "stride ≥ block, so everything misses" without checking for reuse on the next pass.
- Saying "it fits in the cache" without checking the sets.
- Treating a hand count as a measured running time.

**Next:** you can now count misses. The next unit turns hits and misses into an average time per access, and adds more than one level of cache.

## Average Access Time and Multi-Level Caches

## Average Access Time and Multi-Level Caches

### Advance Organizer

**Where you are:** Chapter 7, unit 47 of 55. You can already decide whether one access hits or misses. This unit turns those outcomes into a **cost**, so you can compare two designs with numbers.

**Refreshers:**

- A miss can be **compulsory** (first touch of a block), **capacity** (the working set does not fit), or **conflict** (blocks collide in one set).
- A **write-back** cache marks a changed line as **dirty** and writes it to memory only when the line is evicted.
- From the branch target buffer unit, **effective CPI** is the base CPI plus the average stall cycles added per instruction.

**Terms for this unit:**

- **L1** is the small, fast cache closest to the processor. **L2** is a larger, slower cache that is checked only when L1 misses.
- **Hit time** is the time to look in a cache and get the data when it is there.
- **Miss rate** is misses divided by accesses. A 5% miss rate means a 95% hit rate.

> [!question] Entry Prediction  
> A cache hit takes 1 cycle. 95% of accesses hit. A miss costs 100 cycles **on top of** that 1 cycle. Is the average cost per access closest to 1.05, 5, 6, or 95 cycles? Write down your choice and your reason.

> [!check]- Answer & Why  
> **6 cycles.** All accesses pay the 1-cycle lookup. In addition, 5 out of every 100 pay 100 more cycles, which spreads to 5 extra cycles per access. The total is $1 + 5 = 6$. Misses are rare, but each one is so expensive that they account for most of the time.

### Concrete-to-Abstract Model

#### Grounded case: count 1000 accesses

| What happens | How many accesses | Cycles each | Total cycles |
| --- | --- | --- | --- |
| Look in the cache | 1000 | 1 | 1000 |
| Miss, so also go to main memory | 50 | 100 | 5000 |
| **All** |  |  | **6000** |

The average is $6000 / 1000 = 6$ cycles.

The **miss penalty** is the *extra* time a miss costs beyond the hit time, here 100 cycles. The **average memory access time (AMAT)** is the weighted average you just computed:

$$
\text{AMAT} = \text{hit time} + \text{miss rate} \times \text{miss penalty}
$$

$$
\text{AMAT} = 1 + 0.05 \times 100 = 6 \text{ cycles}
$$

The hit time is not multiplied by 95%, because misses also had to look in the cache before discovering they missed.

#### Now add an L2

Keep the same L1. Add an L2 that takes 10 cycles to check. Of the accesses that **reach L2**, half miss there and continue to main memory for another 100 cycles.

```mermaid
flowchart LR
    CPU["Processor: 1000 accesses"] --> L1["L1 lookup: 1 cycle<br/>paid by all 1000"]
    L1 -->|"950 hit"| D1["Done: 1 cycle total"]
    L1 -->|"50 miss"| L2["L2 lookup: +10 cycles<br/>paid by 50"]
    L2 -->|"25 hit"| D2["Done: 11 cycles total"]
    L2 -->|"25 miss"| MEM["Main memory: +100 cycles<br/>paid by 25"]
    MEM --> D3["Done: 111 cycles total"]
```

Total cycles are $1000 \times 1 + 50 \times 10 + 25 \times 100 = 4000$, so AMAT is **4 cycles** instead of 6.

L2 has two different miss rates, depending on what you divide by:

| Name | Question it answers | Here |
| --- | --- | --- |
| **Local** miss rate | Of the accesses that reached L2, what fraction missed? | $25/50 = 50\%$ |
| **Global** miss rate | Of all accesses from the processor, what fraction missed L2 too? | $25/1000 = 2.5\%$ |

The global rate is the product of the miss rates along the path: $0.05 \times 0.50 = 0.025$.

#### The general rule

The L1 miss penalty is now itself an average access time, this time for L2 and everything behind it:

$$
\text{AMAT} = t_{L1} + m_{L1} \times (t_{L2} + m_{L2,\text{local}} \times t_{mem})
$$

Here $t$ means time and $m$ means miss rate. With the numbers above, $1 + 0.05 \times (10 + 0.5 \times 100) = 4$.

**Invariant:** every access that reaches a level pays that level's time, and only the misses travel farther.

#### From access time to CPI

A pipeline's base CPI already includes the 1-cycle hits in IF and MEM. Only the **miss penalties** add stalls:

$$
\text{stall cycles per instruction} = \text{accesses per instruction} \times \text{miss rate} \times \text{miss penalty}
$$

Every instruction makes one access to be fetched. A load or store makes a second access for its data. This has the same shape as branch cost: how often the event happens per instruction, times what it costs.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: pick a design

**Given:**

- Base CPI is 1.2, including hazard and branch stalls but assuming all cache accesses hit.
- 30% of instructions are loads or stores.
- There are separate L1 caches for instructions and data. The instruction miss rate is 1% and the data miss rate is 5%.
- Main memory costs 100 ns. The clock period is 1 ns, so that is 100 cycles.

**Step 1: cost of the current design.**

| Source | Calculation | Added CPI |
| --- | --- | --- |
| Instruction misses | $1 \times 0.01 \times 100$ | 1.0 |
| Data misses | $0.3 \times 0.05 \times 100$ | 1.5 |

CPI is $1.2 + 1.0 + 1.5 = 3.7$. *Why:* stalls from separate causes add, because this processor waits for each one in turn.

**Step 2: Design X adds an L2** (10 cycles, 50% local miss rate for both instructions and data).

The L1 miss penalty becomes $10 + 0.5 \times 100 = 60$ cycles.

CPI is $1.2 + (0.01 \times 60) + (0.3 \times 0.05 \times 60) = 1.2 + 0.6 + 0.9 = 2.7$.

*Why:* L2 leaves the number of L1 misses unchanged and makes the average L1 miss cheaper.

**Step 3: Design Y instead enlarges L1.** The miss rates fall to 0.6% (instructions) and 3% (data), but the slower L1 forces a 1.25 ns clock.

The memory penalty is now $100 / 1.25 = 80$ cycles. *Why:* memory still takes 100 ns, and each cycle is longer.

CPI is $1.2 + (0.006 \times 80) + (0.3 \times 0.03 \times 80) = 1.2 + 0.48 + 0.72 = 2.4$.

**Step 4: compare time, using time = instructions × CPI × period.** Both designs run the same instructions.

| Design | CPI | Period | Time per instruction |
| --- | --- | --- | --- |
| Current | 3.7 | 1 ns | 3.70 ns |
| **X: add L2** | 2.7 | 1 ns | **2.70 ns** |
| Y: bigger L1 | 2.4 | 1.25 ns | 3.00 ns |

**Choose X.** Y has the lower CPI but is slower, because every instruction pays for its longer clock.

#### Faded example

> [!question] Complete steps 2 to 4  
> L1 hit time is 1 cycle and its data miss rate is 8%. L2 takes 12 cycles and has a 25% local miss rate. Memory costs 200 cycles. Base CPI is 1.0, 25% of instructions are loads or stores, and instruction fetches always hit.
>
> 1. L1 miss penalty $= 12 + 0.25 \times 200 = 62$ cycles.
> 2. AMAT for data $=$ ____
> 3. L2 global miss rate $=$ ____
> 4. CPI $=$ ____

> [!check]- Answer & Why  
> 2. $1 + 0.08 \times 62 = 5.96$ cycles. Only the 8% that miss L1 pay the 62.  
> 3. $0.08 \times 0.25 = 0.02 = 2\%$. An access must miss both levels to reach memory.  
> 4. $1.0 + 0.25 \times 0.08 \times 62 = 2.24$. Multiply by 0.25 because only loads and stores access data. The 1-cycle hit is already in the base CPI, so do not add 5.96.

#### Misconception repair

**"A 95% hit rate costs only about 5% more than a perfect cache."** This compares how *often* misses happen and ignores how *much* each costs. In the anchor case, AMAT is 6 cycles against 1, which is **500% more**. Program time grows by less, since not every cycle is a memory access, but it is still large: in the worked example, CPI rose from 1.2 to 3.7, about 3.1 times as much.

**"An L2 with a 50% local miss rate is useless."** L2 only sees accesses that L1 already failed to serve, so the easiest reuse has been filtered out and a high local rate is unsurprising. What matters is whether checking L2 costs less than it saves. In the anchor case it cuts AMAT from 6 to 4.

An L2 is not automatically useful, though. It lowers AMAT only if

$$
t_{L2} + m_{L2,\text{local}} \times t_{mem} < t_{mem}
$$

With 10 and 100 cycles, the local miss rate must be below 90%. At 95%, the average L1 miss would cost $10 + 95 = 105$ cycles, which is worse than going straight to memory.

#### Which term does a design change affect?

| Change | What can improve | What can get worse |
| --- | --- | --- |
| Larger L1 | Fewer capacity misses | Longer hit time |
| More ways | Fewer conflict misses | Longer hit time |
| Larger block | Fewer compulsory misses, through spatial locality | Larger miss penalty, possibly more conflict or capacity misses |
| Add L2 | Smaller L1 miss penalty | Extra lookup time on accesses that miss both, plus chip area |

#### Where the simple model breaks

- **The processor must wait on every miss.** An *out-of-order* core can keep executing later instructions that do not need the missing data, and several misses can be in progress at once. Part of the penalty is then hidden, so adding full penalties tends to overestimate CPI.
- **Write-backs can add cost.** Suppose 20% of misses evict a dirty line, and writing it back takes another 100 cycles that the processor must wait for. The average penalty is then $100 + 0.2 \times 100 = 120$ cycles.
- **Miss rates belong to a particular program and cache design.** Changing L1 changes which accesses reach L2, so you cannot assume L2's local miss rate stays the same.
- **Hits longer than the pipeline allows also stall.** If a data hit needs extra cycles, add those stalls to CPI separately.

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] Causal explanation  
> A teammate says, "Our L2 misses 60% of the time, so remove it." L2 takes 8 cycles and memory takes 120. Explain whether removing it helps, and why.

> [!check]- Answer & Why  
> Removing it would hurt. With L2, the average L1 miss costs $8 + 0.6 \times 120 = 80$ cycles. Without L2, it costs 120. The 60% is a **local** rate: the other 40% of accesses reaching L2 avoid the trip to memory, and that saving far exceeds the 8-cycle check paid by every access that reaches L2.

> [!question] Novel application  
> A processor has base CPI 1.0 and a 0.5 ns clock. Memory takes 60 ns. 35% of instructions access data, the L1 data miss rate is 4%, and instruction fetches always hit.
>
> - **Design P:** add an L2 with an 8-cycle access time and a 60% local miss rate.
> - **Design Q:** no L2. Use a better L1 with a 2% miss rate, which stretches the clock to 0.6 ns. Base CPI is unchanged.
>
> Find each design's CPI and time per instruction, and choose one. Also give P's L2 global miss rate, and name one reason a real processor's CPI might be lower than your estimate.

> [!check]- Answer & Why  
> **P:** memory is $60 / 0.5 = 120$ cycles. The L1 miss penalty is $8 + 0.6 \times 120 = 80$. CPI is $1.0 + 0.35 \times 0.04 \times 80 = 2.12$. Time is $2.12 \times 0.5 = 1.06$ ns.
>
> **Q:** memory is $60 / 0.6 = 100$ cycles. CPI is $1.0 + 0.35 \times 0.02 \times 100 = 1.70$. Time is $1.70 \times 0.6 = 1.02$ ns.
>
> **Choose Q**, which is about 4% faster. Its halved miss rate saves more than the slower clock costs. This differs from the worked example, so "add an L2" is not a rule: compute the time.
>
> **P's global L2 miss rate:** $0.04 \times 0.6 = 2.4\%$.
>
> **Why real CPI might be lower:** an out-of-order core can do independent work during a miss or overlap several misses. This could also change which design wins, so a close result like this one should be checked by simulation or measurement.

### Retention Anchors

**Core primitives**

- **AMAT** = hit time + miss rate × miss penalty.
- **Miss penalty** = the extra time beyond the hit time.
- **Local miss rate** = misses ÷ accesses reaching that level.
- **Global miss rate** = misses ÷ all processor accesses.

**Causal edges**

- A rare miss with a large penalty can dominate the average.
- L2 lowers the L1 miss penalty.
- Miss stalls per instruction add to base CPI.
- A change that lowers miss rate but lengthens the clock must be judged by **CPI × period**.

**Boundary conditions**

- Adding full penalties assumes the processor waits on every miss.
- The two-level formula assumes L2 is checked after L1 misses, and memory after L2 misses.
- Write-back waits and longer hit times must be counted if they stall the processor.

**Anchor to remember:** 1-cycle hit, 5% miss rate, 100-cycle penalty gives **6 cycles**. Add a 10-cycle L2 with a 50% local miss rate and it becomes **4 cycles**.

## Chapter 7 Synthesis: Caches: Locality, Placement, and Misses

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GAP["Processor is much faster than main memory"] --> HIER["Memory hierarchy: add a small, fast cache"]
    HIER --> LOC["Cache pays off only if the program has locality"]
    LOC --> TEMP["Temporal: same location again soon"]
    LOC --> SPAT["Spatial: nearby location soon"]

    TEMP --> KEEP["Keep recently used blocks"]
    SPAT --> BLOCK["Copy a whole block on a miss"]

    BLOCK --> FIELDS["Split the address: Tag, Index, Offset"]
    WAYS["Associativity: number of ways per set"] --> FIELDS
    FIELDS --> LOOKUP["Indexed set: any way valid with a matching tag?"]
    KEEP --> LOOKUP

    LOOP["Loop order, stride, working set"] --> LOOKUP

    LOOKUP -->|yes| HIT["Hit: update LRU order"]
    LOOKUP -->|no| MISS["Miss: fill, evicting the LRU way if the set is full"]

    MISS --> COMP["Compulsory: first touch of the block"]
    MISS --> CAP["Capacity: too many blocks for the total size"]
    MISS --> CONF["Conflict: too many blocks for one set"]

    STORE["Store instruction"] --> POLICY["Write-through or write-back, allocate or not"]
    POLICY --> LOOKUP
    POLICY --> TRAFFIC["Memory write traffic and stale memory"]
    MISS -->|dirty victim| TRAFFIC

    HIT --> AMAT["AMAT = hit time + miss rate x miss penalty"]
    MISS --> AMAT
    L2["L2 cache"] -->|lowers L1 miss penalty| AMAT
    AMAT --> PERF["CPI x clock period decides real speed"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **A:** Temporal locality **B:** Spatial locality | The *same* address comes back soon | A *neighbor* comes back soon | Expecting bigger blocks to help reuse of one isolated byte |
| **A:** Index **B:** Tag | You are choosing *which set* to look in | You are checking *which block* is in that set | Calling it a hit because the index matches |
| **A:** More ways **B:** More capacity | Blocks crowd one set while other sets have room | The blocks in use do not fit in the whole cache | Adding ways to fix a working set that is simply too big |
| **A:** Compulsory miss **B:** Capacity or conflict miss | The block has never been referenced | The block was referenced before but is missing now | Adding total blocks to remove first-touch misses |
| **A:** Capacity miss **B:** Conflict miss | A same-size fully associative LRU cache also misses | That cache would have hit | Saying "it fits, so it hits" without checking the sets |
| **A:** Write-through **B:** Write-back | Memory must stay current | Many stores hit the same block and you want to merge them | Assuming memory is up to date under write-back |
| **A:** Write-allocate **B:** No-write-allocate | You will use the block again soon | You store once and move on | Forgetting that allocating costs a block read |
| **A:** Local miss rate **B:** Global miss rate | Dividing by accesses that *reach* this level | Dividing by *all* processor accesses | Plugging the wrong rate into the two-level AMAT formula |
| **A:** LRU **B:** Oldest arrival first | Evict by **last use** | Evict by fill time (not LRU) | Forgetting that a hit refreshes a block's place |

### Interleaved Practice Set

> [!question] 1. Two blocks, one line  
> A cache holds 64 bytes in 16-byte blocks. Addresses are 12 bits. Starting empty, the processor loads `0x010`, `0x050`, `0x014`, `0x054`.
>
> (a) Trace it as direct-mapped and classify each miss.  
> (b) Trace it again as 2-way set associative with LRU.

> [!check]- Answer & Why  
> **(a) Direct-mapped:** 4 lines, so offset = 4 bits, index = 2 bits, tag = 6 bits.
>
| Address | Index | Tag | Result | Type |
| --- | --- | --- | --- | --- |
| `0x010` | 1 | 0 | miss | compulsory |
| `0x050` | 1 | 1 | miss, evicts tag 0 | compulsory |
| `0x014` | 1 | 0 | miss, evicts tag 1 | conflict |
| `0x054` | 1 | 1 | miss, evicts tag 0 | conflict |
>
> The last two are conflict misses because a 4-block fully associative cache would have kept both blocks.
>
> **(b) 2-way:** sets = 64 ÷ 16 ÷ 2 = 2, so offset = 4, index = **1**, tag = **7**. Both blocks still land in set 1 (tags 0 and 2), but the set now has two ways. Result: **miss, miss, hit, hit**.
>
> **Why:** Associativity removed the conflict misses. It could not remove the two first touches. Note that the tag *values* changed because the field widths changed.

> [!question] 2. Which policy moves less?  
> A direct-mapped cache has 64 bytes and 16-byte blocks. Starting empty, a program does 4-byte stores to `0x020`, `0x024`, `0x028`, `0x02C`, then a load from `0x060`.
>
> Compare **write-back + write-allocate** with **write-through + no-write-allocate**. Count the hits, the memory operations and the bytes moved.

> [!check]- Answer & Why  
> `0x020` and `0x060` both have index 2, with tags 0 and 1.
>
|  | Write-back + allocate | Write-through + no-allocate |
| --- | --- | --- |
| Stores | 1 miss, then 3 hits | 4 misses |
| Load `0x060` | miss, evicts a dirty line | miss, fills an empty line |
| Memory reads | 2 blocks (32 B) | 1 block (16 B) |
| Memory writes | 1 block (16 B) | 4 words (16 B) |
| Total operations | **3** | **5** |
| Total bytes | **48** | **32** |
>
> **Why:** Write-back wins on operation count, but loses on bytes here. Its extra cost is the block it read on the first store miss, even though the program then overwrote all 16 bytes. "Which policy is better?" depends on what you count and on what the program does next.

> [!question] 3. It fits, so why does it miss?  
> `int A[32][32]` starts at address 0, with 4-byte ints stored row-major. L1 is 1 KiB, direct-mapped, with 16-byte blocks. Hit time is 1 cycle and the memory miss penalty is 40 cycles. A loop reads every element once.
>
> (a) Find the miss rate and AMAT for row order and for column order.  
> (b) Classify the column-order misses.  
> (c) Add an L2 that takes 8 cycles and misses only on the first touch of each block. Memory still costs 40 cycles beyond that. Find both AMATs again.

> [!check]- Answer & Why  
> **(a)** L1 has 64 lines.
>
> - **Row order:** stride is 4 B, so there is 1 miss per 4 ints. Miss rate is 25% and AMAT = 1 + 0.25 × 40 = **11 cycles**.
> - **Column order:** stride is 128 B, or 8 blocks. One column touches 32 blocks, but they map to only 8 different lines, 4 blocks per line. Each is evicted before the next column needs it. Miss rate is 100% and AMAT = 1 + 1.0 × 40 = **41 cycles**.
>
> **(b)** Of 1024 misses, **256 are compulsory** (one per block) and **768 are conflict**. There are no capacity misses: only 31 other blocks come between reuses, so a 64-block fully associative cache would hit.
>
> **(c)**
>
| Order | L2 local miss rate | L2 global miss rate | L1 miss penalty | AMAT |
| --- | --- | --- | --- | --- |
| Row | 256 ÷ 256 = 100% | 25% | 8 + 1.0 × 40 = 48 | 1 + 0.25 × 48 = **13** |
| Column | 256 ÷ 1024 = 25% | 25% | 8 + 0.25 × 40 = 18 | 1 + 1.0 × 18 = **19** |
>
> **Why:** L2 rescues the bad loop by making L1 misses cheaper. It slightly *hurts* the good loop on this single pass, because every L2 lookup there is a first touch. Fixing the loop order still beats adding hardware.

> [!question] 3½ is not a thing, so here is 4. Is more flexible always better?  
> A cache holds just 2 blocks. The program references blocks numbered `0, 1, 2, 0, 1, 2`. Compare direct-mapped with fully associative LRU. Then compute the number of "conflict" misses for the direct-mapped cache.

> [!check]- Answer & Why
>
| Block | Direct-mapped (line = block mod 2) | Fully associative LRU |
| --- | --- | --- |
| 0 | miss | miss |
| 1 | miss | miss |
| 2 | miss, evicts 0 | miss, evicts 0 |
| 0 | miss, evicts 2 | miss, evicts 1 |
| 1 | **hit** | miss, evicts 2 |
| 2 | miss | miss |
>
> Direct-mapped has 5 misses and fully associative has 6. Compulsory = 3. Capacity = 6 − 3 = 3. Conflict = 5 − 3 − 3 = **−1**.
>
> **Why:** LRU does badly on a cycle slightly larger than the cache, since it always evicts the block needed next. Direct mapping accidentally protected block 1. The fully associative cache is a yardstick, not the best possible cache.

### Novel Transfer Challenge

> [!question] The game server  
> A server stores 1024 players. Each player record is 64 bytes, and only the 4-byte field `x` changes every frame. Each frame runs `x = x + 1` for every player (one load and one store each).
>
> The cache is 16 KiB, 4-way, with 64-byte blocks, LRU, write-back and write-allocate. Hit time is 1 cycle and miss penalty is 100 cycles. Ignore any extra stall for write-backs.
>
> - **Layout P:** one array of 1024 full records.
> - **Layout Q:** all the `x` values packed into their own array, with other fields stored elsewhere.
>
> (a) After the first frame, what are the miss rate, AMAT and miss type for each layout?  
> (b) How many blocks are written back per frame?  
> (c) A network card reads `x` values **directly from main memory** after each frame. Which layout exposes a bug, and why?

> [!check]- Answer & Why  
> The cache has 16 KiB ÷ 64 ÷ 4 = **64 sets**, or 256 blocks in total.
>
> **(a)**
>
> - **Layout P:** each player has its own block, so the loop uses 1024 blocks. That is 16 blocks per 4-way set. Every load misses and every store hits. Miss rate is **50%** and AMAT is **51 cycles**. These are **capacity** misses, since even a fully associative 256-block cache would miss.
> - **Layout Q:** the values fill 4 KiB, or 64 blocks, with 16 values per block. They spread one per set and all stay cached. Miss rate is **0%** and AMAT is **1 cycle**. On the first frame it had only 64 compulsory misses in 2048 accesses (about 3.1%, AMAT about 4.1).
>
> **(b)** Layout P writes back **1024 blocks** (64 KiB) per frame to save 4 KiB of real changes. Layout Q writes back **none**, because nothing gets evicted, assuming no other data competes for the cache.
>
> **(c)** **Layout Q** exposes it most clearly. Its new values sit in dirty lines while memory still holds old ones, so the card reads stale data. Layout P is not safe either: the last 256 players updated are still dirty in the cache at the end of a frame.
>
> **Fix:** have software write the dirty lines back to memory (a cache clean or flush) before the card reads, or use write-through for that region. Some hardware instead keeps devices coherent with the cache automatically.
>
> **Why:** Layout decides spatial locality, which decides the working set, which decides the misses and the AMAT. Write policy then decides *where the newest value lives*. A change that makes the CPU much faster can make a hidden memory-visibility bug obvious.


# Virtual Memory, Page Walks, and the TLB

## Virtual Addresses, Frames, and Offsets

## Virtual Addresses, Frames, and Offsets

### Advance Organizer

**Where this fits.** So far, every memory address in this course has been treated as naming a real byte in the RAM chips: the effective address (base + offset) that the load/store datapath computes, and the address you cut into tag, index, and block offset for a cache. This unit splits that idea in two. The number a program computes is a **virtual address**. The number that finally reaches the RAM chips is a **physical address**. Hardware converts one into the other on every memory access.

**The problem it solves.** Many programs run at the same time on one machine, and each wants to use addresses starting near zero, as if it owned all of memory. Without a conversion step, they would overwrite each other.

**Scope of this unit.** You are *handed* the assignments that say which RAM region each program's chunk landed in, and you practice the arithmetic of converting one address. How the hardware stores and finds those assignments quickly is the next unit.

**Refreshers on prerequisites (one sentence each):**

- *Powers of two and bit fields (ch00.it03):* a value with $n$ bits has $2^n$ patterns, and you can cut a number into a high field and a low field by position.
- *Memory as numbered bytes (ch00.it04):* memory is a long row of bytes, each with its own number, and one hex digit is exactly 4 bits.
- *Loads and stores in the datapath (ch04.it04):* the ALU adds a base register and an immediate to form the effective address, and that number is sent to data memory.

**Pre-trained terms.**

- The **operating system (OS)** is the always-running program that manages shared hardware and decides who gets which part of memory.
- A **pointer** is a variable whose value is a memory address.
- `0x` marks a hex number. `0x4000` is shorthand for `0x00004000`; we pad to 8 hex digits (32 bits) when we need to see every digit.

**Toy machine used throughout (stated defaults):** virtual addresses are 32 bits, and RAM is 256 MiB, so physical addresses are 28 bits ($256\ \text{MiB} = 2^8 \times 2^{20} = 2^{28}$ bytes, which is 7 hex digits).

---

> [!question] Entry Prediction  
> Programs A and B run at the same time on one machine with one set of RAM chips. Each executes the same code:
>
> 
>
```c
int x = 0;
int *p = &x;
printf("%p\n", p);   // prints the address stored in p
x = VALUE;           // A stores 7, B stores 99
```
>
> **Both programs print `0x00004000`.** After both have stored their values, each program reads `x` back.  
> Predict: (1) what does each program read? (2) What does that tell you about whether the printed number `0x00004000` can be the actual position of the byte in the RAM chips?

> [!check]- Answer & Why  
> Program A reads 7 and program B reads 99. Each sees its own value.  
> If `0x00004000` were a physical RAM location, both programs would write to the *same byte*. The second write would overwrite the first, and one program would read the other's value. Since each program reads its own value back, the two writes went to *different* physical bytes, even though the printed numbers were identical. So the printed number is not the RAM position. Something between the program and the chips converts it, and it converts differently for each program.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: binders and a filing cabinet

Picture each program owning a **binder** whose sheets are numbered 0, 1, 2, … and each sheet holds exactly 4096 bytes. The program only knows "sheet 4, position 0xA3C on that sheet." The OS keeps all the real sheets in one shared **filing cabinet** with numbered slots. Program A's sheet 4 sits in slot `0x0120`. Program B's sheet 4 sits in slot `0x0377`.

Two things follow:

- Both programs say "sheet 4" and mean different physical sheets.
- Position-on-the-sheet never changes when a sheet is placed in a slot. The sheet moves whole.

The vocabulary:

| Binder story | Technical term | Size here |
| --- | --- | --- |
| Sheet in a program's binder | **page** (a fixed-size chunk of virtual addresses) | 4 KiB = 4096 bytes |
| Slot in the shared cabinet | **frame** (a chunk of physical RAM, same size as a page) | 4 KiB |
| Sheet number | **page number** | — |
| Position on the sheet | **offset** | 0 to 4095 |

#### Step 2 — Representational: the assignments and the bit picture

This is the list of assignments the OS made. You are given it; how hardware finds it is next unit's topic.

| Program | Page number | Assigned frame number |
| --- | --- | --- |
| A | `0x00004` | `0x0120` |
| A | `0x00005` | `0x00F3` |
| A | `0x0001B` | `0x0A55` |
| B | `0x00004` | `0x0377` |
| B | `0x00005` | `0x02C1` |
| B | `0x7FFFE` | `0x1F00` |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" aria-label="(svg_diagram) Address split">  
 <title>(svg_diagram) A 32-bit virtual address splits into a 20-bit page number and a 12-bit offset. The physical address keeps the 12-bit offset unchanged and replaces the page number with a 16-bit frame number.</title>  
 <text x="40" y="18" font-size="14" fill="currentColor" font-weight="bold">Virtual address (32 bits)</text>  
 <text x="40" y="36" font-size="12" fill="currentColor">bit 31</text>  
 <text x="396" y="36" font-size="12" fill="currentColor" text-anchor="end">bit 12</text>  
 <text x="404" y="36" font-size="12" fill="currentColor">bit 11</text>  
 <text x="616" y="36" font-size="12" fill="currentColor" text-anchor="end">bit 0</text>  
 <rect x="40" y="42" width="360" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="220" y="72" font-size="14" fill="currentColor" text-anchor="middle">page number (20 bits)</text>  
 <rect x="400" y="42" width="216" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="508" y="72" font-size="14" fill="currentColor" text-anchor="middle">offset (12 bits)</text>  
 <line x1="150" y1="90" x2="200" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text x="215" y="125" font-size="13" fill="currentColor">replaced by the OS's assigned frame</text>  
 <line x1="508" y1="90" x2="508" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text x="520" y="125" font-size="13" fill="currentColor">copied unchanged</text>  
 <rect x="112" y="152" width="288" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="256" y="182" font-size="14" fill="currentColor" text-anchor="middle">frame number (16 bits)</text>  
 <rect x="400" y="152" width="216" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="508" y="182" font-size="14" fill="currentColor" text-anchor="middle">offset (12 bits)</text>  
 <text x="112" y="218" font-size="12" fill="currentColor">bit 27</text>  
 <text x="616" y="218" font-size="12" fill="currentColor" text-anchor="end">bit 0</text>  
 <text x="40" y="240" font-size="14" fill="currentColor" font-weight="bold">Physical address (28 bits)</text>  
</svg>

The same virtual address in two programs ends up at two different physical places:

```mermaid
flowchart LR
  A["Program A<br/>pointer 0x00004000"] -->|"page 0x00004 to frame 0x0120"| PA["Physical 0x0120000"]
  B["Program B<br/>pointer 0x00004000"] -->|"page 0x00004 to frame 0x0377"| PB["Physical 0x0377000"]
  PA --> RAM[("Shared RAM: two different bytes")]
  PB --> RAM
```

This resolves the entry prediction. A stores 7 at physical `0x0120000`, B stores 99 at physical `0x0377000`, and neither disturbs the other.

#### Step 3 — Abstract: the invariant rule

Let the page size be $P = 2^k$ bytes (here $k = 12$, so $P = 4096$). For any virtual address VA:

$$
\text{page number} = \lfloor \text{VA} / P \rfloor, \qquad \text{offset} = \text{VA} \bmod P
$$

$$
\text{PA} = \text{frame number} \times P + \text{offset}
$$

The first two lines are division with a remainder. Because $P$ is a power of two, that division is a **bit slice**: the low $k$ bits are the remainder and the high bits are the quotient. With $k = 12$, the low 12 bits are exactly the **low 3 hex digits**, since one hex digit is 4 bits. Joining "frame number followed by offset" in hex is the same as the multiply-and-add.

---

#### Worked Example 1 — Program A reads virtual address `0x00004A3C`

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Pick offset width | 12 bits = 3 hex digits | $4096 = 2^{12}$, and 1 hex digit = 4 bits |
| 2 | Split `0x0000 4 A3C` | page number `0x00004`, offset `0xA3C` | The top 5 hex digits (20 bits) are the page; the bottom 3 are the offset |
| 3 | Find A's frame for page `0x00004` | `0x0120` | Read the row for program A, page `0x00004` |
| 4 | Join frame and offset | PA = `0x0120` then `A3C` = **`0x0120A3C`** | The frame replaces the page number; the offset rides along unchanged |

**Check with division.** `0x4A3C` = $4 \times 4096 + 2620 = 19004$. And $19004 \div 4096 = 4$ remainder $2620$, and `0xA3C` $= 10\cdot256 + 3\cdot16 + 12 = 2620$ ✓. Physical: $\text{0x0120} = 288$, so $288 \times 4096 + 2620 = 1{,}182{,}268$, which is `0x0120A3C` ✓.

---

#### Worked Example 2 — Where do neighboring array elements land?

Program A has an array of 4-byte ints starting at virtual `0x00004FF8`. Element address = base + index × size (established), so:

| Element | Virtual address | Page `|` offset | Frame (from A's list) | Physical address |
| --- | --- | --- | --- | --- |
| `a[0]` | `0x00004FF8` | `0x00004` | `FF8` | `0x0120` | `0x0120FF8` |
| `a[1]` | `0x00004FFC` | `0x00004` | `FFC` | `0x0120` | `0x0120FFC` |
| `a[2]` | `0x00005000` | `0x00005` | `000` | `0x00F3` | `0x00F3000` |
| `a[3]` | `0x00005004` | `0x00005` | `004` | `0x00F3` | `0x00F3004` |

**Reading the result.** Inside one page, neighbors stay neighbors: `a[0]` and `a[1]` are 4 bytes apart both virtually and physically, because the offset is untouched. But `a[1]` and `a[2]` are 4 bytes apart *virtually* and nowhere near each other *physically*. The sheet boundary at `0x5000` is where the frame can change, and here `a[2]` even has a lower physical address than `a[1]`.

---

#### Faded Example 1 — Program B reads `0x00005B10`

Steps 1–3 are done for you:

1. Offset is the low 3 hex digits.
2. Split: page `0x00005`, offset `0xB10`.
3. B's frame for page `0x00005` is `0x02C1` (from the list).

> [!question]  
> Do step 4: write the physical address, and say what happens to the offset digits.

> [!check]- Answer & Why  
> PA = `0x02C1B10`. The frame number `0x02C1` replaces the page number, and the offset digits `B10` are copied across as they are. This is the same join as in Example 1; only the program and page changed.

#### Faded Example 2 — Program A reads `0x0001B2E8`

Only the outline is given: split → find frame → join.

> [!question]  
> Carry out all three steps. Use A's rows in the assignment list.

> [!check]- Answer & Why  
> Split `0x0001B2E8`: top 5 digits `0x0001B` = page number, low 3 digits `0x2E8` = offset. A's frame for page `0x0001B` is `0x0A55`. Join: **`0x0A552E8`**. The `2` in `2E8` belongs to the offset (it is digit 3 from the right), not to the page number, which is why we count digits from the right.

---

### First-Principles Mechanism & Misconceptions

#### Why the offset must survive untouched

A page and a frame are the **same size** (4096 bytes), and the OS moves a page into a frame *whole*. The byte at position $j$ inside the page is therefore at position $j$ inside the frame. Nothing about where the frame sits changes how far the byte is from the start of its own chunk, so the offset needs no conversion.

Related facts that follow from this:

- **Slicing works because $4096 = 2^{12}$.** Division and remainder by a power of two is just "high bits and low bits" (the same trick as the cache's block offset).
- **Aligned words never straddle a page.** A 4-byte aligned address is a multiple of 4, and 4096 is a multiple of 4, so an aligned word lies entirely inside one page and therefore entirely inside one frame.
- **Assignments are made per page, not per byte.** There are $2^{32}$ virtual bytes but only $2^{32}/2^{12} = 2^{20} = 1{,}048{,}576$ pages. Keeping one assignment per page is about four thousand times less bookkeeping than one per byte. RAM has $2^{28}/2^{12} = 2^{16} = 65{,}536$ frames, so a frame number needs 16 bits.
- **Different programs can use the same virtual address** because the OS assigns each program's pages to different frames. Two programs can also have their pages land in frames in any order, which is why adjacent pages need not be adjacent frames.

#### Misconception 1 — "A pointer value is a physical RAM location"

> [!question]  
> **Predict.** A student says: "`printf` showed `0x00004000`, so the data is at byte number `0x4000` of the RAM chips." Use what you know about programs A and B to test the claim. What goes wrong?

> [!check]- Answer & Why  
> **Refute.** In the entry experiment, two programs printed the same number yet kept different values. They cannot both be at physical byte `0x4000`.  
> **Repair.** Any address a program can see or print (a pointer, a register holding an address, the effective address from base + offset) is a **virtual address**. Only the converted result, physical address, is placed on the RAM's address wires. The program never sees the physical address. Real operating systems often randomize where things are placed, but whatever number a program prints, it is virtual.

#### Misconception 2 — "Translation changes the whole address, offset included"

> [!question]  
> **Predict.** An int sits at virtual `0x00004A3C..0x00004A3F` in program A (page 4, frame `0x0120`). A student claims translation remaps the *entire* number, so the four bytes could end up scattered anywhere in the frame or beyond. Using the rule "aligned words stay inside one frame," what goes wrong with that claim?

> [!check]- Answer & Why  
> **Refute.** If the offset could be scrambled, the four bytes of one int could land in four unrelated places, and a single 4-byte load would need up to four separate RAM accesses. Hardware is built on the assumption that adjacent bytes within a page are adjacent in RAM.  
> **Repair.** Only the upper field (page number → frame number) is replaced. The offset is copied. The four bytes map to `0x0120A3C`, `0x0120A3D`, `0x0120A3E`, `0x0120A3F`, consecutive, as expected.

#### Boundary conditions

- **One page size (4 KiB) is assumed here.** Real hardware supports other sizes; larger pages use more offset bits and fewer page-number bits (see the contrasting cases below).
- **The offset-unchanged rule requires equal page and frame sizes.** That is a design choice, not a law of nature.
- **Frame-number width depends on RAM size.** Our 16 bits come from 256 MiB; a machine with more RAM has more frame bits.
- **Machines with no translation exist.** On a small microcontroller, pointers really are physical.
- **Out of scope:** how the hardware stores and finds the assignments, and what happens when something goes wrong. That begins in the next unit.

---

### Contrasting Cases

| # | Case | Page size | Virtual address | Split (page | offset) | Frame | Physical address | What it teaches |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Program A | 4 KiB | `0x00004A3C` | `0x00004` | `0xA3C` | `0x0120` | `0x0120A3C` | The baseline: replace top, copy bottom |
| 2 | Program B, **same** address | 4 KiB | `0x00004A3C` | `0x00004` | `0xA3C` | `0x0377` | `0x0377A3C` | Same virtual address, different frame: different physical byte |
| 3 | Program A, next page | 4 KiB | `0x00005000` | `0x00005` | `0x000` | `0x00F3` | `0x00F3000` | Offset 0 is still copied; crossing a page boundary changes the frame |
| 4 | Same bits, larger pages | 64 KiB | `0x00014A3C` | `0x0001` | `0x4A3C` | (say) `0x0A7` | `0x0A74A3C` | The split point moves with page size |

**Case 4, step by step.** 64 KiB $= 2^{16}$ bytes, so the offset is the low 16 bits = 4 hex digits. The same digits `00014A3C` that split as `00014 | A3C` under 4 KiB pages now split as `0001 | 4A3C`. The digit `4` moves from the page number into the offset. The frame field is then $28 - 16 = 12$ bits (3 hex digits). The frame `0x0A7` is an invented example value.

**Non-examples (these are *not* translation as defined here):**

| Situation | Why it does not fit |
| --- | --- |
| A small microcontroller with no translation: pointer `0x4000` *is* RAM byte `0x4000` | Here the misconception is actually true; there is no conversion step, so the virtual/physical distinction does not exist |
| A student computes PA by *adding*: `0x0120 + 0x4A3C = 0x4B5C` | Adding mixes frame bits into the offset's bit positions. The correct operation is *joining* (frame × 4096 + offset), which keeps the offset digits `A3C` intact |

---

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** With 4 KiB pages, which bits of a virtual address form the offset, why that many, and what does translation do to it?

> [!check]- Answer & Why  
> The low 12 bits (the low 3 hex digits). A page holds $4096 = 2^{12}$ bytes, so naming a byte within a page takes 12 bits. Translation copies the offset unchanged. Frames and pages are the same size, so a byte's position within its chunk is the same before and after the chunk is placed. Only the upper bits (page number → frame number) are replaced.

> [!question]  
> **Discrimination.** Virtual address `0x00002ABC` in program A is translated with 4 KiB pages to a physical address. Which of these physical addresses is possible? (a) `0x0150ABC` (b) `0x0150ABD` (c) `0x07FFABC` (d) `0x0150C2A`

> [!check]- Answer & Why  
> **(a) and (c).** The offset of `0x00002ABC` is `ABC`, so the physical address must end in `ABC`; the frame (`0x0150` or `0x07FF`) can be any frame the OS chose. (b) changes the offset to `ABD`. (d) ends in `C2A`, which is the offset digits scrambled. Both break the "offset is copied" rule.

> [!question]  
> **Novel transfer.** A tiny machine has 16-bit virtual addresses and **1 KiB pages**. Program X reads virtual address `0xA7F3`, and the OS has assigned X's page 41 to frame `0x1C`. (1) How many offset bits are there, and how many page-number bits? (2) Find the page number and offset. (3) Find the physical address. (Hint: 1 KiB is not a multiple of a hex digit's 16 values, so you may want binary or division with remainder.)

> [!check]- Answer & Why  
> (1) $1\ \text{KiB} = 2^{10}$, so the offset is 10 bits. The page number is the remaining $16 - 10 = 6$ bits (64 pages).  
> (2) In binary, `0xA7F3` = `1010 0111 1111 0011`. Low 10 bits: `11 1111 0011` = `0x3F3` = 1011. Top 6 bits: `101001` = 41. Check by division: $42995 \div 1024 = 41$ remainder $1011$ ✓.  
> (3) PA = frame × 1024 + offset = $28 \times 1024 + 1011 = 29683 = $ `0x73F3`. In hex, `0x1C` shifted left 10 bits is `0x7000`, and adding `0x3F3` gives `0x73F3` ✓.  
> Note that the split does not fall on a hex-digit boundary here, so reading digits is not enough. The rule (divide by $2^k$, keep remainder) still works.

> [!question]  
> **Spiral link (powers of two and bit fields).** (1) For a 32-bit virtual address with 4 KiB pages, how many pages are there, and how do you get that from the bit fields? (2) In the cache unit, a 64-byte block's address was split into block number and a 6-bit offset by the same rule. State one thing that is the same and one thing that is different between that split and this page split.

> [!check]- Answer & Why  
> (1) The page number is 20 bits, so there are $2^{20} = 1{,}048{,}576$ pages. Equivalently, $2^{32}/2^{12} = 2^{20}$.  
> (2) **Same:** both cut an address into a high field and a low field, and the low field is the position within a chunk whose size is a power of two (offset = address mod chunk size). **Different:** in the cache, the high field is compared against stored tags to decide hit or miss, and the address stays the same number. In translation, the high field is *replaced* by a frame number, and the result is a different address that goes to RAM.

---

### Retention Anchors

- **Primitives**
  - **Virtual address:** the number a program computes and prints.
  - **Physical address:** the number that reaches the RAM chips.
  - **Page / frame:** equal-sized chunks (4 KiB here), virtual and physical respectively.
  - **Page number + offset:** the high and low fields of a virtual address.
- **Causal edges**
  - Page size $= 2^{12}$ ⇒ the offset is the low 12 bits (3 hex digits) and the page number is the rest.
  - Page and frame are the same size and moved whole ⇒ the offset is copied unchanged.
  - Per-program frame assignments ⇒ the same virtual address can be different physical bytes.
  - Frames can be anywhere ⇒ neighboring pages need not be neighboring frames, but neighbors inside one page stay neighbors.
- **The rule:** PA = frame number × page size + offset (in hex: frame digits followed by offset digits).
- **Refuted misconceptions**
  - A printed pointer is *not* a physical RAM location; it is virtual.
  - Translation does *not* change the offset; only the page number is replaced by a frame number.
- **Boundary:** page size moves the split (64 KiB pages: 16-bit offset); some small machines have no translation at all.
- **Left open for next unit:** how the hardware finds the assigned frame for a page, quickly and safely.

## Page Tables and Protection

## Page Tables and Protection

### Advance Organizer

**Goal.** Given a single-level page table and a list of memory accesses, decide for each access whether it succeeds or **faults** (is refused, so no physical address is produced), give the physical address or the reason, and estimate the table's size.

**Prerequisite refresher.** A virtual address splits into a **virtual page number (VPN)** and an **offset** within the page, and translation replaces the VPN with a **physical frame number (PFN)** while keeping the offset unchanged.

**When this applies.** Every time a running program touches memory on a machine that uses virtual memory: fetching an instruction, reading data, or writing data. Memory is still a row of numbered bytes; translation only decides *which number* reaches it.

**Toy machine used throughout**

| Property | Value |
| --- | --- |
| Virtual address | 16 bits (4 hex digits) |
| Page and frame size | 4 KiB = `0x1000` bytes |
| Offset | low 12 bits (last 3 hex digits) |
| VPN | top 4 bits (first hex digit) |
| Virtual pages | $2^4 = 16$ |
| Physical frames | 16 (PFN is 1 hex digit) |

> [!question] Entry Prediction  
> Two rows of a translation table:
>
| VPN | Present | Write allowed | PFN |
| --- | --- | --- | --- |
| `3` | 1 | 0 | `B` |
| `6` | 0 | 1 | `9` |
>
> A naive translator just swaps the first hex digit for the PFN. Which of these should yield a physical address: (a) read `0x3A7C`, (b) write `0x3A7C`, (c) read `0x6008`?

> [!check]- Answer & Why  
> Only **(a)**, giving `0xBA7C`.
>
> (b) is refused because this page may not be written. The naive swap would let the write overwrite protected bytes.
>
> (c) is refused because the entry is marked not present, so the `9` in it means nothing. The naive swap would read frame 9, which might now belong to another program.
>
> Translation is therefore a **lookup followed by checks**.

### Conceptual Why + Worked Example

#### 1. Page-table lookup

A **page table** is an array with one **entry** per virtual page. The **operating system** (OS, the software that manages the machine and its programs) writes the entries. The hardware reads them on each access. An ordinary program cannot edit its own table.

**Page-table lookup** means using the VPN as the array index. Nothing is searched: VPN `3` selects entry number 3, just as `a[3]` selects an array element. The VPN therefore does not need to be stored inside the entry.

Each running program has its own table. A program can reach only the frames that its table lets it reach, which keeps programs apart.

**The table holds no program data.** An entry holds a frame number and a few control bits. The program's bytes are in the frame. In the toy machine, one entry is 8 bits (4 control bits and a 4-bit PFN) and it describes a page of 4096 bytes.

#### 2. Present bit

The **present bit (P)** answers one question: does this virtual page currently have a usable frame?

- `P = 1`: the rest of the entry is meaningful.
- `P = 0`: the access faults. The hardware ignores the other fields.

**`P = 0` does not mean RAM is damaged.** It is a value the OS wrote to say "no frame is assigned to this page". Programs normally use only part of their address range, so many entries are not present. The OS also commonly leaves page `0` not present, so that a mistaken use of address 0 faults instead of silently succeeding.

#### 3. Permission bits

**Permission bits** say which kinds of access a present page allows.

| Bit | Allows | Triggered by |
| --- | --- | --- |
| **R** (read) | reading data | a load |
| **W** (write) | changing data | a store |
| **X** (execute) | running bytes as instructions | an instruction fetch |

The reason for separate bits is damage control. Instructions marked not writable cannot be overwritten by a bug. Data marked not executable cannot be run as instructions.

In gate terms, a multiplexer uses the access type to select R, W, or X, and then:

$$
\text{allowed} = P \text{ AND } (\text{selected permission bit})
$$

#### 4. The procedure

```mermaid
flowchart TD
    VA["Virtual address + access type"] --> S["Split into VPN and offset"]
    S --> E["Read entry number VPN"]
    E --> P{"P = 1?"}
    P -->|No| F1["FAULT: not present"]
    P -->|Yes| Q{"Bit for this access type = 1?"}
    Q -->|No| F2["FAULT: permission"]
    Q -->|Yes| PA["Physical address = PFN followed by offset"]
```

P is checked first because the permission bits of a not-present entry carry no meaning.

#### 5. Worked example: the 16-entry table

| VPN | P | R | W | X | PFN | Used for |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | 0 | - | - | - | - | deliberately empty |
| `1` | 1 | 1 | 0 | 1 | `4` | instructions |
| `2` | 1 | 1 | 0 | 1 | `5` | instructions |
| `3` | 1 | 1 | 0 | 0 | `B` | constants |
| `4` | 1 | 1 | 1 | 0 | `2` | variables |
| `5` | 1 | 1 | 1 | 0 | `E` | variables |
| `6` | 0 | 1 | 1 | 0 | `9` | leftover values, not in use |
| `7` to `D` | 0 | - | - | - | - | unused |
| `E` | 1 | 1 | 1 | 0 | `7` | working space |
| `F` | 1 | 1 | 1 | 0 | `1` | working space |

**Full steps for one access: instruction fetch at `0x1204`**

| Step | Result | Why |
| --- | --- | --- |
| Split | VPN `1`, offset `0x204` | 4 KiB pages use 12 offset bits, which is 3 hex digits |
| Index | entry 1 | the VPN is the array index |
| Present? | P = 1 | the entry may be used |
| Permitted? | X = 1 | a fetch needs X |
| Join | `0x4204` | $4 \times 4096 + \text{0x204}$; the offset is unchanged |

**Trace of further accesses** (the table stays the same throughout)

| # | Access | VPN, offset | Check | Outcome | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | read `0x3A7C` | `3`, `A7C` | P=1, R=1 | `0xBA7C` | constants may be read |
| 2 | write `0x3A7C` | `3`, `A7C` | P=1, W=0 | **permission fault** | same entry, different access type |
| 3 | write `0x5010` | `5`, `010` | P=1, W=1 | `0xE010` | variables may be written |
| 4 | read `0x6008` | `6`, `008` | P=0 | **not-present fault** | leftover R=1 and PFN `9` are ignored |
| 5 | fetch `0x4100` | `4`, `100` | P=1, X=0 | **permission fault** | data may not run as instructions |
| 6 | read `0x4FFF` | `4`, `FFF` | P=1, R=1 | `0x2FFF` | last byte of page 4 |
| 7 | read `0x5000` | `5`, `000` | P=1, R=1 | `0xE000` | the next virtual byte is in a distant frame |

Rows 6 and 7 show that neighbouring virtual pages need not occupy neighbouring frames.

### Faded Example

> [!question] Complete the trace using the 16-entry table above
>
| # | Access | VPN | Offset | P | Needed bit | Outcome |
| --- | --- | --- | --- | --- | --- | --- |
| a | read `0x2ABC` | `2` | `ABC` | 1 | R=1 | `0x5ABC` |
| b | write `0xE7F0` | `E` | `7F0` | 1 | ___ | ___ |
| c | write `0x2ABC` | `2` | `ABC` | ___ | ___ | ___ |
| d | fetch `0x0000` | ___ | ___ | ___ | ___ | ___ |
| e | read `0xF001` | ___ | ___ | ___ | ___ | ___ |
>
> Then explain why rows a and c differ although the address is identical.

> [!check]- Answer & Why
>
| # | VPN | Offset | P | Needed bit | Outcome |
| --- | --- | --- | --- | --- | --- |
| b | `E` | `7F0` | 1 | W=1 | `0x77F0` |
| c | `2` | `ABC` | 1 | W=0 | permission fault |
| d | `0` | `000` | 0 | not consulted | not-present fault |
| e | `F` | `001` | 1 | R=1 | `0x1001` |
>
> Rows a and c use the same entry, but a read selects R and a write selects W. A verdict belongs to the pair **(address, access type)**, not to the address alone.

### Boundary Conditions & Failure Modes

#### Where the checks can mislead

| Situation | What happens |
| --- | --- |
| One access crosses a page boundary | **Both** pages must pass. A 4-byte read at `0x2FFE` takes 2 bytes from frame `5` and 2 from frame `B`. A 4-byte write there faults. Aligned 4-byte words never cross a 4 KiB boundary. |
| A bug stays inside a writable page | No fault. Permissions cover whole pages, not individual variables. An array overrun from `0x4000` to `0x40C8` is allowed by the table. |
| PFN is `0` | Frame 0 is an ordinary frame. Only `P = 0` means "no frame". |
| Real hardware formats | Bit layouts differ from the toy. For example, x86-64 has no separate read bit, and its execute control is inverted (a "no-execute" bit, where 1 forbids). |

#### Where the flat table stops being practical

A **flat** (single-level) table needs an entry for **every** virtual page, including unused ones, because the VPN is a direct array index. The table itself occupies memory.

$$
\text{table size} = 2^{\text{VPN bits}} \times \text{bytes per entry}
$$

| Virtual address | Page size | VPN bits | Entry size (assumed) | Table size per program |
| --- | --- | --- | --- | --- |
| 16 bits | 4 KiB | 4 | 1 byte | 16 bytes |
| 32 bits | 4 KiB | 20 | 4 bytes | 4 MiB |
| 48 bits | 4 KiB | 36 | 8 bytes | 512 GiB |

A 32-bit program using 8 MiB of memory needs 2048 present entries out of 1,048,576, about 0.2%. The other entries still take space. At 48 bits the flat table is far too large to build for each program. The next unit changes the table's structure so that large unused stretches need not be stored.

### Exit Check (Unassisted Problem & Transfer)

Work all four before opening any key.

> [!question] Problem 1: access list  
> Same toy machine, new table. Every VPN not listed has `P = 0`.
>
| VPN | P | R | W | X | PFN |
| --- | --- | --- | --- | --- | --- |
| `1` | 1 | 1 | 0 | 0 | `8` |
| `2` | 1 | 1 | 1 | 0 | `3` |
| `3` | 0 | 1 | 1 | 0 | `C` |
| `7` | 1 | 1 | 0 | 1 | `A` |
| `8` | 1 | 1 | 1 | 0 | `0` |
| `9` | 1 | 1 | 1 | 0 | `6` |
>
> For each access give the physical address, or the fault type and reason:
>
> 1. fetch `0x7F00`
> 2. write `0x7F00`
> 3. read `0x8123`
> 4. write `0x1004`
> 5. read `0x3FFF`
> 6. write `0x2C40`
> 7. fetch `0x9000`
> 8. read `0xC010`

> [!check]- Answer & Why
>
| # | Outcome | Why |
| --- | --- | --- |
| 1 | `0xAF00` | P=1, X=1 |
| 2 | permission fault | W=0; being executable does not make a page writable |
| 3 | `0x0123` | PFN `0` is a valid frame |
| 4 | permission fault | W=0 |
| 5 | not-present fault | P=0, so PFN `C` and the permission bits are ignored |
| 6 | `0x3C40` | P=1, W=1 |
| 7 | permission fault | X=0 |
| 8 | not-present fault | unlisted VPN, so P=0 |

> [!question] Problem 2: transfer to a loop  
> Use the Problem 1 table. Array `a` holds 4-byte integers and starts at virtual address `0x9FF8`.
>
> 
>
```c
for (i = 0; i < 4; i++)
    a[i] = a[i] + 1;
```
>
> Each iteration does one read, then one write, of `a[i]`. Ignore instruction fetches and the variable `i`. Which access faults first, and what are the physical addresses of the accesses before it?

> [!check]- Answer & Why  
> The **read of `a[2]`** faults as not present.
>
| i | Virtual address | Read | Write |
| --- | --- | --- | --- |
| 0 | `0x9FF8` | `0x6FF8` | `0x6FF8` |
| 1 | `0x9FFC` | `0x6FFC` | `0x6FFC` |
| 2 | `0xA000` | not-present fault | not reached |
>
> The element address is base + index × 4. At $i = 2$ it moves into VPN `A`, which has its own entry. Success on page `9` says nothing about page `A`.

> [!question] Problem 3: transfer to two programs  
> Programs A and B have separate tables.
>
| Program | VPN | P | R | W | PFN |
| --- | --- | --- | --- | --- | --- |
| A | `4` | 1 | 1 | 1 | `D` |
| B | `4` | 0 | - | - | - |
| B | `9` | 1 | 1 | 0 | `D` |
>
> In order: A writes `0x4020`; B reads `0x9020`; B writes `0x9020`; B reads `0x4020`. Give each outcome. Does B's read see A's write?

> [!check]- Answer & Why
>
| Access | Outcome |
| --- | --- |
| A writes `0x4020` | `0xD020` |
| B reads `0x9020` | `0xD020` |
| B writes `0x9020` | permission fault |
| B reads `0x4020` | not-present fault |
>
> B's read **does** see A's write, because both translate to the same physical byte. Permissions belong to each table **entry**, not to the frame, so A may write frame `D` while B may only read it. The same virtual address `0x4020` works in A and faults in B because each program uses its own table.

> [!question] Problem 4: table size  
> A machine has 32-bit virtual addresses, 8 KiB pages, and 4-byte entries. How large is one flat table? How large is it for a program using only two pages?

> [!check]- Answer & Why  
> $8 \text{ KiB} = 2^{13}$ bytes, so the offset is 13 bits and the VPN is $32 - 13 = 19$ bits.
>
> $$
> 2^{19} \times 4 = 2^{21} \text{ bytes} = 2 \text{ MiB}
> $$
>
> It is **still 2 MiB** for a two-page program. A flat table's size depends on the number of possible virtual pages, not the number in use.

### Retention Anchors

**Procedure:** split → index → present → permission → join.

| Trigger | Action |
| --- | --- |
| Given a virtual address | split off the offset using the page size |
| Entry has `P = 0` | stop: not-present fault |
| Entry has `P = 1` | pick R, W, or X from the access type |
| Access spans two pages | check both entries |
| Asked for flat table size | count **all** virtual pages × entry size |

**Invariants**

- The offset is identical in the virtual and physical address.
- A faulting access produces no physical address and changes no data.
- The table stores frame numbers and control bits; frames store the program's bytes.

**Error traps**

- Using the PFN of a not-present entry.
- Treating "not present" as broken hardware.
- Treating PFN `0` as empty.
- Judging an address without its access type.
- Assuming that no fault means the program is correct.

## Multi-Level Tables and the Hardware Page Walk

## Multi-Level Tables and the Hardware Page Walk

### Advance Organizer

**Goal.** By the end you can take a virtual address, split it into per-level index fields, and list every physical memory read the hardware performs to reach the data. You will also be able to explain why a split table uses far less memory than one flat table.

**Refresher (ch08.it02).** A page table is an array indexed by virtual page number. Each entry holds a frame number plus present and permission bits, and the address offset passes through unchanged.

**Refresher (ch00.it03).** A bit field is a slice of an address, and slicing off the low $k$ bits leaves a number you can use as an index.

**Three new terms**, each defined here before use:

| Term | Meaning |
| --- | --- |
| **Per-level index field** | One slice of the virtual page number. Each slice picks one entry in one table. |
| **Page-table root register** | A CPU register that holds the location of the top table. It is the starting point of every lookup. On x86-64 it is called CR3. |
| **Page-walk memory read** | One ordinary memory read performed by the hardware, not by your program, to fetch one table entry. The full sequence is a *page walk*. |

**When this procedure applies.** Use it whenever a processor translates a virtual address using a table split into levels. This unit stops at "the walk finds a mapping" or "the walk finds none." What the machine then does about a missing mapping is the next unit's subject.

---

> [!question] Entry Prediction  
> A machine has a two-level page table. Your program executes one load of one byte, and that load's virtual address has a valid mapping.
>
> **(a)** How many physical memory reads happen in total, counting the reads that fetch table entries and the final read of your byte?
>
> **(b)** A 64-bit machine uses 48-bit virtual addresses and 4 KiB pages. Naive plan: keep one flat table with one 8-byte entry per page. How large is it, per program?
>
> Write both guesses before opening the answer.

> [!check]- Answer & Why  
> **(a)** The answer is 3. The top table is read once, the second-level table is read once, and the data is read once. A common guess is 1, because the load "is one instruction." The page-table reads are extra reads the hardware adds before the load can proceed.
>
> **(b)** The page number has $48 - 12 = 36$ bits, so there are $2^{36}$ pages. The flat table needs $2^{36} \times 8 = 2^{39}$ bytes, which is **512 GiB per program**, and most of those entries would describe address space the program never touches. The naive "one table, one lookup" plan fails on size, and splitting the table is the fix.

---

### Conceptual Why + Worked Example

#### Why split the table?

A flat table needs an entry for every possible page, even pages nobody uses. A **multi-level** table is a tree. The top table's entries point to *second-level tables* instead of to data. If a whole region of the address space is unused, the top-table entry for it is marked not present, and the second-level table for that region **is never created**. You pay table memory only for regions that are in use.

Two facts make the hardware walk work:

1. **Table entries hold physical frame numbers.** If an entry held a virtual address, reading it would itself need translating, and the walk could never start. Every walk read goes straight to physical memory.
2. **Each read's address depends on the previous read's result.** The second-level table's location is unknown until the top-table entry is read, so the reads happen one after another and cannot overlap.

#### The toy machine

The toy mirrors the real x86-64 layout at small scale.

- **Virtual address:** 12 bits, split as `[L1 index: 3 bits | L2 index: 3 bits | offset: 6 bits]`.
- **Page size:** $2^6 = 64$ bytes.
- **Table size:** each entry is 8 bytes and each table has $2^3 = 8$ entries, so a table is exactly $8 \times 8 = 64$ bytes and fills one frame.
- **Physical address of byte $b$ in frame $F$:** $F \times 64 + b$.
- **Root register:** holds frame **5**.

Contents of physical memory (all entries not listed are not present):

| Table | Frame | Base address | Present entries |
| --- | --- | --- | --- |
| Top table | 5 | $5 \times 64 = 320$ | entry 0 → frame 9, entry 3 → frame 12 |
| Second-level A | 9 | $9 \times 64 = 576$ | entry 0 → frame 20, entry 1 → frame 21 |
| Second-level B | 12 | $12 \times 64 = 768$ | entry 2 → frame 30 |

Frames 20, 21, and 30 hold program data.

#### Worked example: load from virtual address `0x057`

**Step 1: Split the bits.** `0x057` $= 0000\,0101\,0111_2$. Taking 3 + 3 + 6 bits gives `000 | 001 | 010111`.

- L1 index $= 0$, L2 index $= 1$, offset $= 010111_2 = 23$.
- *Why first:* every later step needs these three numbers, and nothing else about the address matters.

**Step 2: Walk read 1 (top table).** Entry address $=$ base $+$ index $\times$ size $= 320 + 0 \times 8 = 320$.

- The root register told us the top table is in frame 5, so its base is 320.
- Memory at 320 holds "frame 9," so the second-level table is in frame 9.

**Step 3: Walk read 2 (second-level table).** Entry address $= 576 + 1 \times 8 = 584$.

- The base 576 comes from read 1's answer, which is why this read could not start earlier.
- Memory at 584 holds "frame 21," so the data frame is 21.

**Step 4: Form the physical address.** $21 \times 64 + 23 = 1344 + 23 = 1367$.

- The offset skips translation and is simply added to the frame's start.

**Step 5: Read the data** at physical address 1367. This is read 3.

```mermaid
flowchart LR
  ROOT["Root register: frame 5<br/>(base 320)"]
  T1["Top table, frame 5<br/>entry 0 holds frame 9"]
  T2["Second-level table, frame 9<br/>entry 1 holds frame 21"]
  DATA["Data frame 21<br/>byte 23 = physical 1367"]
  VA["Virtual address 0x057<br/>L1 = 0 | L2 = 1 | offset = 23"]
  ROOT -->|"start here"| T1
  T1 -->|"walk read 1 at 320"| T2
  T2 -->|"walk read 2 at 584"| DATA
  DATA -->|"read 3 at 1367 = the data itself"| OUT["Value returned to program"]
  VA -.->|"L1 field picks entry"| T1
  VA -.->|"L2 field picks entry"| T2
  VA -.->|"offset added to frame start"| DATA
```

The solid arrows are the dependent chain of reads. The dashed arrows show which slice of the virtual address steers each step.

#### Table memory: toy numbers

Only 3 pages are mapped (frames 20, 21, 30). The split table uses 3 tables $\times$ 64 B $= 192$ B. A flat table would need $2^6 = 64$ entries $\times$ 8 B $= 512$ B. The split table saves $(512 - 192)/512 = 62.5\%$, because the top-table entries for regions 1, 2, and 4–7 never got second-level tables.

#### Scaling to x86-64

Real x86-64 uses the same pattern with `9-9-9-9-12`: four 9-bit index fields, then a 12-bit offset.

- $4 \times 9 + 12 = 48$ address bits.
- A table has $2^9 = 512$ entries $\times$ 8 B $= 4096$ B, exactly one 4 KiB frame, just as the toy table exactly filled a 64-byte frame.
- The root register (CR3) names the top table.

A four-level walk costs **4 walk reads + 1 data read = 5 reads**. In general, $\text{reads} = L + 1$ for $L$ levels. If one memory read took 80 ns with no caching, the access would take $5 \times 80 = 400$ ns instead of 80 ns.

A program that has mapped a single page needs only one table per level, so $4 \times 4$ KiB $= 16$ KiB. The flat table was 512 GiB, which is $2^{39}/2^{14} = 2^{25}$, about 33 million times larger. The pattern is the same as in the toy, just at a much larger scale.

---

### Faded Example

Use the same toy machine and tables. Load from virtual address **`0x684`**. The first steps are done for you.

1. **Split.** `0x684` $= 0110\,1000\,0100_2$ → `011 | 010 | 000100`. L1 $= 3$, L2 $= 2$, offset $= 4$.
2. **Read 1.** Address $= 320 + 3 \times 8 = 344$. The entry holds frame 12.
3. **Read 2.** Address $=$ ______. The entry holds frame ______.
4. **Physical address of the data** $=$ ______.
5. **Total physical reads** $=$ ______.

> [!question] Fill in steps 3–5  
> Use the tables above. Write your numbers before opening the answer.

> [!check]- Answer & Why  
> **3.** Read 1 said the second-level table is in frame 12, whose base is $12 \times 64 = 768$. Read 2's address is $768 + 2 \times 8 = 784$. Second-level table B has entry 2 → **frame 30**.
>
> **4.** $30 \times 64 + 4 = 1920 + 4 = \mathbf{1924}$.
>
> **5.** 2 walk reads + 1 data read $= \mathbf{3}$ reads.
>
> *Why:* the index for the second read comes from the L2 field, but the *base* comes from read 1. Mixing these up, for example by using base 576 from the earlier example, would read the wrong table.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "A four-level walk costs one memory read."** It costs four walk reads plus the data read, and they cannot overlap because each address depends on the previous result. Real hardware can often find recently used table entries in its caches, which makes a walk cheaper. The reads are still dependent, so a four-level walk is slower than a one-level one. Later units add hardware that avoids repeating walks.

**Misconception 2: "Every lower-level table must exist for the whole address space."** Only tables on a path to a mapped page exist. A not-present top-table entry means its subtree was never built. The walk stops there, after one read in the toy, with no translation.

**Where the model bends or breaks:**

| Situation | What changes |
| --- | --- |
| Entry marked not present | The walk ends early with no frame. What the machine does next is the next unit's subject. |
| Pages scattered across *many* top-table regions | Each region needs its own second-level table. A fully populated toy needs $1 + 8 = 9$ tables $= 576$ B, which is more than the 512 B flat table. Splitting wins only when the space is sparse. |
| Different level counts | Each added level adds exactly one walk read. Some newer x86-64 processors offer a fifth level (57-bit addresses) [Established], which would make a walk $5 + 1 = 6$ reads. |
| Who performs the walk | x86 hardware walks the tables itself. Some architectures instead make software do the walk; classic MIPS is an example [Established]. The tree structure is the same, but the reads are performed by instructions. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem and transfer  
> **Part 1 (toy machine, same tables as above).** Give the physical address and the total number of physical reads for a load from virtual address `0x02A`. Show the three fields and each read's address.
>
> **Part 2 (toy machine).** Repeat for virtual address `0x205`. What is the outcome, and how many walk reads occur?
>
> **Part 3 (transfer).** A different machine has 39-bit virtual addresses, 4 KiB pages, and 8-byte table entries; each table fills one frame. (i) How many index bits does each level use, and how many levels are needed? (ii) How many physical reads does one successful one-byte load take? (iii) How big would a flat table be? (iv) How much table memory does a program need if it has mapped only one page?

> [!check]- Answer & Why  
> **Part 1.** `0x02A` $= 0000\,0010\,1010_2$ → `000 | 000 | 101010`, so L1 $= 0$, L2 $= 0$, offset $= 42$.
>
> - Read 1 at $320 + 0 = 320$ → frame 9.
> - Read 2 at $576 + 0 = 576$ → frame 20.
> - Physical address $= 20 \times 64 + 42 = 1322$.
> - Total: 2 walk reads + 1 data read $= \mathbf{3}$ reads.
>
> **Part 2.** `0x205` $= 0010\,0000\,0101_2$ → `001 | 000 | 000101`, so L1 $= 1$.
>
> - Read 1 at $320 + 1 \times 8 = 328$. That entry is **not present**, so the walk stops after **1 walk read**.
> - There is no frame, no second-level table to read, and no data read.
> - This is the sparse-table payoff: the whole region has no second-level table at all. What the machine does after the failed translation belongs to the next unit.
>
> **Part 3.**
>
> - **(i)** The page number has $39 - 12 = 27$ bits. A table of 8-byte entries filling a 4 KiB frame holds $4096/8 = 512 = 2^9$ entries, so each level uses 9 bits. $27/9 = 3$ levels.
> - **(ii)** $3 + 1 = \mathbf{4}$ reads.
> - **(iii)** $2^{27}$ entries $\times$ 8 B $= 2^{30}$ B $= \mathbf{1}$ **GiB**.
> - **(iv)** One table per level, so $3 \times 4$ KiB $= \mathbf{12}$ **KiB**.
>
> The index width is not a free choice. It is fixed by "one table fills one frame," which is why the toy had 3 bits for 8-entry tables and x86-64 has 9 bits for 512-entry tables. This 39-bit layout is the one RISC-V's Sv39 scheme uses [Established].

---

### Retention Anchors

**Decision triggers**

- Given a virtual address and level layout, first **split the bits** into index fields and an offset.
- Start every walk at the **root register**, then repeat "base + index × 8 → read entry → next base."
- Count reads as $L + 1$ for a successful access.
- If an entry is **not present**, stop. Count the reads done so far and report that no translation was found.

**Invariants**

- Every walk read targets **physical** memory, and entries hold **frame numbers**.
- Each read's address depends on the previous read, so the reads are **serial**.
- Index bits per level $= \log_2(\text{entries per table})$, and a table normally fills exactly one frame.
- Offset bits pass through untranslated.

**Error traps**

| Trap | Correction |
| --- | --- |
| Answering "1 read" for a multi-level walk | Reads $= L + 1$, and the walk reads happen before the data read. |
| Using the first table's base for the second read | The second base comes from read 1's entry. |
| Assuming all tables exist | A not-present upper entry means its subtree was never built. |
| Assuming splitting always saves memory | It saves only when the address space is sparse. A fully populated space needs the extra top table. |
| Forgetting frame × page size | Physical address $=$ frame $\times$ page size $+$ offset. |

**Spiral link.** The index fields are the same bit-slicing as in ch00.it03, applied to the page-number half of the address you already split in ch08.it02. The next unit, ch08.it04, asks what the machine does when a walk ends at a not-present entry.

## Page Faults and Demand Paging

## Page Faults and Demand Paging

### Advance Organizer

**Where this fits.** In *Page Tables and Protection* you saw that every load or store carries a virtual address. Hardware splits it into a page number and an offset, looks up the page number in a page table, and checks the entry's **present bit** (1 means the page is in a physical frame) and its **permission bits**. In *Datapath II* you saw that a load computes an effective address (base + offset), reads data memory in the MEM stage, and writes a register in WB. This unit covers what happens when the present bit is **0**.

**The problem.** Physical memory is finite, and programs routinely ask for more memory than they use right away. Two jobs follow:

1. Something must notice that a page is missing and get it into a frame.
2. Something must decide whether the access was legal in the first place.

**Three terms to pre-train:**

- **Operating system (OS):** the always-present program that manages memory, storage, and other programs.
- **Exception:** an unplanned, hardware-triggered jump to a fixed OS routine, like a function call the program never wrote.
- **Storage:** the large, slow, permanent memory (SSD or disk), far slower than main memory.

**New ideas in this unit (three):**

- **Page-fault exception and restart.** The hardware stops an instruction whose page is missing, hands control to the OS, and later re-executes that instruction.
- **Demand paging.** A page gets a frame only when a fault shows it is actually needed.
- **Page eviction to storage.** When no frame is free, the OS pushes a page out to storage to make room.

> [!question] Entry Prediction  
> A C program allocates a 16 KiB array, and the allocation call returns. The program then reads `a[0]` for the first time. Commit to answers before reading on:  
> (a) Right after the allocation call returns, how many physical frames hold this array's data?  
> (b) What does the hardware do on the first read of `a[0]`: finish it, stop, or crash the program?  
> (c) After the OS gets involved, does the load continue from where it stopped, skip ahead, or start over?

> [!check]- Answer & Why  
> (a) **Zero.** Allocation only records "this address range is allowed". No frame is assigned yet (demand paging).  
> (b) The hardware **stops** the load, because the page-table entry has present = 0. It does not crash the program. It raises a page-fault exception so the OS can decide what to do.  
> (c) The load **starts over**. After the OS installs a frame, the same load instruction re-executes, and its translation now succeeds. Skipping it would leave the destination register without the data.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Use 4 KiB pages, so the offset is 12 bits. The program has a 16 KiB array of 4-byte integers (4096 elements) starting at virtual address `0x40000`. Its loop is `total = total + a[i]` for `i = 0 … 4095`.

The array covers four virtual pages:

| Virtual page number (VPN) | Addresses | Elements |
| --- | --- | --- |
| `0x40` | `0x40000`–`0x40FFF` | `a[0]`–`a[1023]` |
| `0x41` | `0x41000`–`0x41FFF` | `a[1024]`–`a[2047]` |
| `0x42` | `0x42000`–`0x42FFF` | `a[2048]`–`a[3071]` |
| `0x43` | `0x43000`–`0x43FFF` | `a[3072]`–`a[4095]` |

Check the boundary: `a[1023]` is at $\texttt{0x40000} + 1023 \times 4 = \texttt{0x40FFC}$, still in page `0x40`. `a[1024]` is at `0x41000`, the first byte of page `0x41`.

#### Stage 2: Representational trace of the first touch

When the loop runs `a[0]`, this sequence happens:

1. Translation looks up VPN `0x40` and finds **present = 0**.
2. **Hardware** stops the load before it changes any state (no register write). It saves the load's own address (its PC) and the faulting virtual address `0x40000`, then jumps to the OS fault routine (the **handler**).
3. **OS** checks that `0x40000` lies inside a region the program allocated and that reading is permitted. It does, so the fault is *recoverable*.
4. **OS** picks a free frame, say frame `0x2A7`, and fills all 4096 bytes with zeros. No storage read is needed, because nothing existed before.
5. **OS** sets the entry for VPN `0x40` to present = 1, frame = `0x2A7`.
6. **OS** returns from the exception to the saved PC, so the *same* load runs again.
7. **Hardware** translates again: frame `0x2A7` with offset `0x000` gives physical address `0x2A7000`. The read returns 0.

| What is tracked | After allocation returns | After the fault on VPN `0x40` is handled |
| --- | --- | --- |
| OS record of allowed ranges | `0x40000`–`0x43FFF` read/write | unchanged |
| Entry for VPN `0x40` | present = 0 | present = 1, frame `0x2A7` |
| Entries for VPNs `0x41`–`0x43` | present = 0 | present = 0 |
| Frames used by the array | 0 | 1 |

```mermaid
flowchart TD
  A["Load: translate virtual address"] --> B{"Present bit = 1?"}
  B -- "yes" --> C["Frame + offset gives physical address; read proceeds"]
  B -- "no" --> D["HARDWARE: stop instruction, save PC and faulting address, jump to OS handler"]
  D --> E{"OS: address inside an allocated region and permission OK?"}
  E -- "no" --> F["Illegal access: OS terminates the program"]
  E -- "yes" --> G{"Free frame available?"}
  G -- "no" --> H["OS evicts a victim page: write to storage only if dirty; mark its entry not present"]
  H --> I["OS fills frame: zeros for a first touch, or read from storage"]
  G -- "yes" --> I
  I --> J["OS sets entry: present = 1, frame number"]
  J --> K["Return from exception: re-execute the SAME load"]
  K --> A
```

#### Stage 3: Abstract rules

- **Rule 1 (fault = request, not verdict).** A page fault means "translation could not finish". The OS then decides whether it is *recoverable* (legal address, page just not loaded) or *illegal* (outside any allocated range, or a forbidden kind of access).
- **Rule 2 (demand paging).** Allocation creates a promise (an allowed range) and no frames. A frame is bound to a page at its first fault.
- **Rule 3 (restart).** The faulting instruction must leave no partial effects, and the OS resumes at that instruction's own address, so the program cannot tell a fault occurred except by elapsed time.

### First-Principles Mechanism & Misconceptions

#### Why the work is split between hardware and OS

| Duty | Who | Why this owner |
| --- | --- | --- |
| Notice present = 0 or a permission violation | Hardware | Only translation hardware sees every access, at full speed |
| Stop the instruction cleanly, save PC and faulting address | Hardware | Only hardware knows the pipeline state |
| Decide legal vs illegal | OS | It holds the record of what the program was allowed to allocate |
| Find or free a frame; zero-fill or read storage | OS | Needs policy (which page to evict) and storage drivers, too complex for fixed logic |
| Update the page-table entry | OS | The table lives in memory and the OS owns it |
| Re-execute the instruction | Hardware, after the OS returns | The PC is simply set back to the faulting instruction |

**Pipeline detail (spiral to Datapath II).** A load discovers its fault in the MEM stage. Older instructions ahead of it finish normally. The load never reaches WB's register write, and younger instructions behind it are flushed, exactly like wrong-path instructions after a mispredicted branch. A fetch can fault too, in IF, if the code's own page is missing.

**Why restart at the load, not PC + 4.** The load never delivered its value. Resuming after it would leave the destination register holding an old value, silently corrupting the program.

#### Eviction to storage

Physical memory can run out of frames. The OS then chooses a **victim** page, using a rule such as the LRU idea from the cache units, and frees its frame:

- If the victim was **modified** since it was loaded (the OS tracks this with a per-page **dirty bit**, the same idea as the dirty line in write-back caches), its contents must be written to a reserved area of storage first.
- If it is **clean**, with an identical copy already in storage, the OS can simply drop it.

In both cases the victim's entry is set to present = 0. If the program touches that page later, it faults again, and this time the OS *reads the page back from storage*.

#### Misconception 1: "Every page fault means the program crashed"

> [!question] Predict  
> Our loop takes 4 page faults while reading 4096 integers. Is the program crashing four times? What would make a fault fatal?

> [!check]- Answer & Why  
> **Refute:** Three of the four faults would be fatal only if faults meant failure, yet the program finishes correctly. The faults are handled invisibly, and the loop gets the right total.  
> **Repair:** A fault is the hardware asking the OS for help. Only an *illegal* access ends the program, such as touching an address in no allocated range or writing a read-only page. The OS makes that call in step 3 of the trace. Programs take large numbers of recoverable faults, especially at startup. A program that does not terminate at an ordinary page fault is behaving correctly.

#### Misconception 2: "Allocation immediately reserves physical frames for all requested memory"

> [!question] Predict  
> A program allocates 16 GiB on a machine with 8 GiB of RAM, then touches only the first 100 MiB. Does the allocation need 16 GiB of frames?

> [!check]- Answer & Why  
> **Refute:** If allocation grabbed frames, 16 GiB could never be granted on 8 GiB of RAM, yet many systems grant such requests.  
> **Repair:** Allocation only adds an allowed range to the OS's record, and all entries start with present = 0. Frames are consumed one page at a time as pages are first touched, here about 100 MiB worth. **Boundary:** Whether huge requests are accepted is an OS policy that varies. Some systems let a program ask for pages to be filled in advance, which moves the fault cost to allocation time. If the program later touched more than memory could hold, the OS would have to evict, or fail the program.

#### Cost: why a fault is not "just a cache miss"

A cache miss is handled entirely by hardware: the instruction waits while a block is fetched from memory. A page fault runs OS software. These are illustrative round numbers, not measurements, and real systems vary:

| Event | Typical cost | Ratio to a ~100 ns memory access |
| --- | --- | --- |
| Cache miss served by main memory | ~100 ns | 1× |
| Fault on a first-touch (zero-filled) page, no storage read | ~2 µs = 2,000 ns | ~20× |
| Fault served from an SSD | ~100 µs = 100,000 ns | ~1,000× |
| Fault served from a spinning disk | ~10 ms = 10,000,000 ns | ~100,000× |

The key boundary is this. **A zero-fill fault costs software time but no storage read, and a fault served from storage costs far more.** Because of that gap, a program that keeps evicting and reloading pages (thrashing) slows down catastrophically.

#### Worked example: cost of our loop

Assume each non-faulting access costs 1 ns (a cache hit), and a zero-fill fault adds 2,000 ns of handler time before the load re-executes for another 1 ns.

1. **Accesses without faults:** $4096 - 4 = 4092$ accesses at 1 ns = 4,092 ns. The four faulting accesses are counted separately below.
2. **Faulting accesses:** each costs $2000 + 1 = 2001$ ns, so $4 \times 2001 = 8004$ ns.
3. **Total:** $4092 + 8004 = 12{,}096$ ns.
4. **Share of time spent on faults:** $8000 / 12096 \approx 66\%$.

Only 4 of 4096 accesses (about 0.1%) fault, yet faults take about two-thirds of the run time. The program's reading is cheap, and the first touches dominate.

> [!question] Faded Example  
> The same loop reads an **8 KiB** array (2048 integers) with the same costs. Fill in the blanks:  
> (1) Number of faults = ___  
> (2) Non-faulting accesses = ___ at 1 ns = ___ ns  
> (3) Faulting accesses = ___ × 2001 ns = ___ ns  
> (4) Total = ___ ns, and the share spent in handler time is ___ %

> [!check]- Answer & Why  
> (1) 8192 bytes / 4096 = **2 faults**, one per page.  
> (2) $2048 - 2 = 2046$ accesses × 1 ns = **2,046 ns**.  
> (3) $2 \times 2001 =$ **4,002 ns**.  
> (4) Total = $2046 + 4002 =$ **6,048 ns**. Handler time is $2 \times 2000 = 4000$, and $4000 / 6048 \approx$ **66%**.  
> The share stays near 66% because both faults and accesses scale together: every extra page adds 1,024 cheap accesses and one expensive fault.

### Contrasting Cases

| Case | What the program does | Present bit | OS verdict | Storage read? | Outcome |
| --- | --- | --- | --- | --- | --- |
| **A.** First touch of newly allocated array | Reads `a[0]` | 0 | Legal | **No** (zero-fill) | Frame filled with zeros, load re-executes (~2 µs) |
| **B.** Re-touch of an evicted page that was modified | Reads a page the OS earlier pushed out | 0 | Legal | **Yes** | Page read from storage into a frame, load re-executes (SSD ~100 µs); eviction earlier cost a storage write |
| **C.** Write to an address outside any allocated range | Stores through a stray pointer | 0 | **Illegal** | No | OS terminates the program |
| **Non-example:** Cache miss | Reads data absent from the cache but present in memory | 1 (page is resident) | n/a, OS not involved | No | Hardware fetches the block, no exception (~100 ns) |

**Sorting by two questions:**

- *Did the OS get involved?* A, B, C yes; the cache miss no. Translation succeeded in the cache-miss case, so no exception fired.
- *Was it recoverable?* A and B yes; C no.
- Between A and B, the difference is whether the data already existed in storage. A creates a zero page. B must retrieve real data.

### Exit Check (Unassisted Production)

> [!question] Q1: Mechanism recall  
> From memory, list the steps from "present bit = 0" to "load completes", and say for each step whether hardware or the OS does it.

> [!check]- Answer & Why  
> (1) Hardware detects present = 0 and stops the load before it changes state. (2) Hardware saves the load's PC and the faulting address and jumps to the handler. (3) OS checks whether the access is legal. (4) OS gets a frame, evicting a victim if none is free (writing it to storage only if dirty). (5) OS fills the frame with zeros or reads the page from storage. (6) OS sets present = 1 and the frame number in the entry. (7) OS returns, and the hardware re-executes the same load, whose translation now succeeds.  
> The split follows who has the information: hardware sees the access and the pipeline, and the OS knows what the program may use and manages frames and storage.

> [!question] Q2: Discrimination  
> Classify each as recoverable fault, illegal access, or not a page fault at all, and say whether a storage read occurs:  
> (a) A program reads a page of its own array that the OS evicted to an SSD earlier.  
> (b) A program writes to address `0x0` when no allocated range includes it.  
> (c) A load's data is absent from the cache but its page is present in memory.  
> (d) A program's first store to a page of a freshly allocated array.

> [!check]- Answer & Why  
> (a) **Recoverable fault, storage read yes.** The page is legal but not resident, and its contents exist only in storage.  
> (b) **Illegal access.** No allocated range covers it, so the OS ends the program, and no storage read happens.  
> (c) **Not a page fault.** Translation succeeded; this is an ordinary cache miss handled by hardware.  
> (d) **Recoverable fault, no storage read.** It is a first touch, so the OS zero-fills a frame and re-executes the store.

> [!question] Q3: Novel transfer  
> A program may use only **2 frames**. It *writes* `a[i] = i` over a 12 KiB array (3 pages: P0, P1, P2) in order, then *reads* the whole array in order once. Use LRU eviction, a dirty page needs a storage write when evicted, and a page read back from storage and only read is clean. Count: total faults, storage reads, storage writes.

> [!check]- Answer & Why  
> **Pass 1 (writes):**
>
| Page | Fault? | Action |
| --- | --- | --- |
| P0 | Yes | Zero-fill, free frame used, becomes dirty |
| P1 | Yes | Zero-fill, last free frame used, dirty |
| P2 | Yes | No free frame: evict LRU P0 (dirty), 1 storage write, then zero-fill P2 |
>
> **Pass 2 (reads), resident P1, P2:**
>
| Page | Fault? | Action |
| --- | --- | --- |
| P0 | Yes | Storage read; evict LRU P1 (dirty), 1 storage write |
| P1 | Yes | Storage read; evict LRU P2 (dirty), 1 storage write |
| P2 | Yes | Storage read; evict LRU P0 (clean, only read), dropped with no write |
>
> **Totals: 6 faults, 3 storage reads, 3 storage writes.** The three pass-1 faults cost no reads (zero-fill). In pass 2 every page is evicted just before it is needed again, which is thrashing in miniature: the sequential sweep is the worst case for LRU with too few frames.

> [!question] Q4: Spiral link to the ISA contract (ch04.it01)  
> The ISA contract says each instruction appears to execute completely, in program order. How does fault handling preserve that, and what breaks if the OS resumed at PC + 4?

> [!check]- Answer & Why  
> The hardware stops the faulting load before any register or memory update, so it appears to execute *not at all* until restart. After the OS fixes the page, the load re-executes whole, and nothing earlier or later is disturbed. Older instructions finish, and younger ones are flushed and refetched.  
> Resuming at PC + 4 would skip the load, so its destination register would keep a stale value. The program would still be running, but with a wrong value, which is the worst kind of failure because nothing signals it.

> [!question] Q5: Spiral link to write-back and dirty lines (ch07.it06)  
> Compare a dirty cache line in a write-back cache with a dirty page. What is the same, and what differs in size and cost?

> [!check]- Answer & Why  
> **Same idea:** a dirty bit records "modified since loaded". On eviction, dirty data must be written to the next level down, and clean data can be dropped because a good copy exists below.  
> **Different scale:** a cache line holds tens of bytes and writes back to main memory in about 100 ns. A page holds 4096 bytes and writes back to storage, taking microseconds to milliseconds. The same bookkeeping is therefore far more costly here, so the OS tries hard to avoid needless eviction.

### Retention Anchors

**Lean primitives**

- Page fault = translation cannot finish (present = 0, or a forbidden access), so an exception hands control to the OS.
- Recoverable fault = legal address, page not loaded. Illegal access = no allocated range, or a forbidden kind of access, and the program is terminated.
- Demand paging = frames are bound to pages at first touch, not at allocation.
- Eviction = reclaim a frame; write the victim to storage only if dirty; mark its entry not present.

**Causal edges**

- Allocation → only records an allowed range → entries stay present = 0 → first touch faults.
- Fault → hardware stops the instruction cleanly → OS fixes the table → the *same* instruction re-executes → program sees only elapsed time.
- No free frame → OS evicts a victim → victim touched again later → storage-read fault.
- Zero-fill fault (~20× a memory access) ≪ storage-served fault (~1,000× to 100,000×), which is why thrashing is catastrophic.

**Refuted misconceptions**

- "Every page fault is a crash": no, most are routine and invisible to the program.
- "Allocation reserves frames": no, it only reserves the *right* to use an address range, and frames arrive at first touch.

**Boundary:** the costs above are illustrative orders of magnitude. The model assumes an OS that supports demand paging. Some systems fill pages up front, or forbid overcommitting.

## The TLB: A Cache for Translations

## The TLB: A Cache for Translations

### Advance Organizer

**Goal.** Given a list of virtual addresses, a TLB size, a page size, and a page-table depth, you will trace the TLB by hand and count three things: hits, misses, and page-walk reads. You will also compute the TLB's reach and judge whether it covers a program's working set.

**Two refreshers (one sentence each).**

- *ch08.it03:* A page walk is the hardware's chain of table reads, one per level of the page table, ending at the last-level entry that holds the frame number plus the present and permission bits.
- *ch07.it04:* Least-recently-used (LRU) replacement means that when a full cache must make room, it evicts the entry that has gone unused the longest.

**Three new ideas.** *TLB entry*, *TLB miss and refill*, and *TLB reach*. "TLB" is short for *translation lookaside buffer*. The name is historical. Treat it as "a small cache of translations."

**The problem it solves.** With a 2-level page table and no shortcut, every memory access costs 2 table reads for the walk plus 1 read for the data you wanted, so 3 reads to get 1 useful value. A program that touches the same pages over and over repeats identical walks. This is the speed gap from ch07.it01, and the cure is the same: keep recent results close.

**Use this procedure when** you are handed an address trace plus TLB capacity, page size, and number of table levels, and must count events or judge whether the TLB is "big enough."

> [!question] Entry Prediction  
> A program loops over six different pages, one access per page, round after round. The TLB holds 4 translations and uses LRU. Four of the six pages always fit, so what fraction of accesses will hit once the loop is running? Make a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > **Zero hits.** The tempting guess is about two-thirds (4 of 6). It fails because LRU evicts the page that has gone unused the longest. In a repeating scan of six pages, that page is exactly the one the loop will ask for next. Each access evicts the entry that is about to be needed, so every access misses. You will trace this below. It is the same thrashing you met with caches in ch07.

### Conceptual Why + Worked Example

#### What a TLB entry holds

A **TLB entry** is one saved translation. Its key is a virtual page number. Its value is the frame number plus the permission bits copied from the page-table entry.

| Field | Example | Role |
| --- | --- | --- |
| Valid bit | 1 | Slot is in use |
| Virtual page number (VPN) | 0x40 | The "tag" compared against the page number of each access |
| Frame number | 0x1A2 | Where that page lives in physical memory |
| Permission bits | read/write | Checked on each use |

> **Misconception refuted: "the TLB caches program data."** It does not. An entry maps *page number to frame number* and nothing else. Suppose a program reads the array element at 0x40004. A TLB hit on VPN 0x40 only tells the hardware the physical address is $0x1A2 \times 4096 + 4 = $ `0x1A2004`. The value stored at that address still comes from memory (or the data cache). The TLB answers "where?", never "what?"

#### Hit, miss, refill

- **Hit:** the access's page number matches a valid entry. The frame comes straight from the entry, with **0 walk reads**.
- **Miss and refill:** no entry matches. The hardware page walk runs, costing one read per table level. It finds the frame, and the **refill** stores a new entry for that page, evicting the LRU entry if every slot is full. The new entry becomes the most recently used.

```mermaid
flowchart TD
  A["Virtual address: page number + offset"] --> B{"Page number in TLB?"}
  B -- "hit" --> C["Frame number taken from TLB entry"]
  B -- "miss" --> D["Hardware page walk: one table read per level"]
  D --> E{"Present bit = 1 and access permitted?"}
  E -- "yes" --> F["Refill: store new entry, evict LRU if full"]
  F --> C
  E -- "no" --> G["Exception raised, e.g. page fault when present bit = 0"]
  C --> H["Physical address = frame + offset"]
```

This diagram shows the whole procedure. The miss path leads to either a refill or an exception, and those are different outcomes.

#### The procedure

1. **Split the address.** With 4 KiB pages ($2^{12}$ bytes), the offset is 12 bits. That is 3 hex digits, since each hex digit is 4 bits. The VPN is the address with its last 3 hex digits removed.
2. **Look up the VPN** in the TLB. If it is there, record a hit and mark that entry most recently used.
3. **On a miss,** add one walk read per table level to your tally.
4. **Refill.** Use a free slot if one exists, otherwise evict the LRU entry. The new entry becomes the most recently used.
5. **Tally:** hits, misses, and walk reads $= \text{misses} \times \text{levels}$.

#### Worked example: the anchor

**Setup.** A 6-row matrix `M` starts at virtual address 0x40000. Each row is exactly 4096 bytes (0x1000), so each row is one page. Elements are 4 bytes. The TLB has 4 entries, is fully associative with LRU, and starts empty. The page table has 2 levels, and every page is present and permitted. The loop reads down columns:

```
for col in 0..1:
    for row in 0..5:
        total = total + M[row][col]
```

The address is $\text{base} + \text{row} \times 4096 + \text{col} \times 4$. Dropping the last three hex digits gives the VPN, so the loop touches pages 0x40 through 0x45. The state column lists the TLB's contents from least recent to most recent.

| # | Address | VPN | Result | TLB after (LRU → MRU) | Walk reads |
| --- | --- | --- | --- | --- | --- |
| 1 | 0x40000 | 40 | miss | 40 | 2 |
| 2 | 0x41000 | 41 | miss | 40 41 | 2 |
| 3 | 0x42000 | 42 | miss | 40 41 42 | 2 |
| 4 | 0x43000 | 43 | miss | 40 41 42 43 | 2 |
| 5 | 0x44000 | 44 | miss, evict 40 | 41 42 43 44 | 2 |
| 6 | 0x45000 | 45 | miss, evict 41 | 42 43 44 45 | 2 |
| 7 | 0x40004 | 40 | miss, evict 42 | 43 44 45 40 | 2 |
| 8 | 0x41004 | 41 | miss, evict 43 | 44 45 40 41 | 2 |
| 9 | 0x42004 | 42 | miss, evict 44 | 45 40 41 42 | 2 |
| 10 | 0x43004 | 43 | miss, evict 45 | 40 41 42 43 | 2 |
| 11 | 0x44004 | 44 | miss, evict 40 | 41 42 43 44 | 2 |
| 12 | 0x45004 | 45 | miss, evict 41 | 42 43 44 45 | 2 |

**Why the key rows behave this way.**

- **Rows 1–4:** empty slots exist, so refills evict nothing.
- **Row 5:** the TLB is full. The LRU entry is 40, so it is evicted.
- **Row 7:** the loop returns to page 0x40, which row 5 just evicted. Every later row repeats this pattern. The page being requested is always the one evicted six accesses ago.

**Totals:** 0 hits, 12 misses, $12 \times 2 = 24$ walk reads. In ch07 vocabulary, the first six misses are compulsory (first touches) and the rest are capacity misses. A fully associative TLB has no conflict misses.

#### TLB reach

**TLB reach** is how much memory the TLB can cover at once:

$$
\text{reach} = \text{entries} \times \text{page size} = 4 \times 4\text{ KiB} = 16\text{ KiB}
$$

The loop's working set is $6 \times 4\text{ KiB} = 24\text{ KiB}$, which is more than the reach, and that is why it thrashes.

**Contrast: the same matrix, read along rows.** Consecutive elements share a page (spatial locality from ch07.it01):

| # | Address | VPN | Result | Walk reads |
| --- | --- | --- | --- | --- |
| 1 | 0x40000 | 40 | miss (refill: VPN 0x40 → frame 0x1A2) | 2 |
| 2 | 0x40004 | 40 | hit | 0 |
| 3 | 0x40008 | 40 | hit | 0 |
| 4 | 0x4000C | 40 | hit | 0 |

A page holds $4096 / 4 = 1024$ elements. That is 1 miss followed by 1023 hits, and only 2 walk reads for the whole page.

### Faded Example

**Setup.** The TLB has 4 entries with LRU and starts empty. Pages are 4 KiB, and the page table has **3 levels**, so each miss costs 3 reads. A loop scans five pages, VPNs 0x10 through 0x14, twice. Rows 1–5 are done. Complete rows 6–10, then answer (a) and (b).

> [!question] Complete the trace
>
| # | VPN | Result | TLB after (LRU → MRU) | Walk reads |
| --- | --- | --- | --- | --- |
| 1 | 10 | miss | 10 | 3 |
| 2 | 11 | miss | 10 11 | 3 |
| 3 | 12 | miss | 10 11 12 | 3 |
| 4 | 13 | miss | 10 11 12 13 | 3 |
| 5 | 14 | miss, evict 10 | 11 12 13 14 | 3 |
| 6 | 10 | ? | ? | ? |
| 7 | 11 | ? | ? | ? |
| 8 | 12 | ? | ? | ? |
| 9 | 13 | ? | ? | ? |
| 10 | 14 | ? | ? | ? |
>
> (a) Total hits, misses, and walk reads? (b) Reach versus the five-page working set?
>
> > [!check]- Answer & Why
> >
> > | # | VPN | Result | TLB after (LRU → MRU) | Walk reads |
> > | --- | --- | --- | --- | --- |
> > | 6 | 10 | miss, evict 11 | 12 13 14 10 | 3 |
> > | 7 | 11 | miss, evict 12 | 13 14 10 11 | 3 |
> > | 8 | 12 | miss, evict 13 | 14 10 11 12 | 3 |
> > | 9 | 13 | miss, evict 14 | 10 11 12 13 | 3 |
> > | 10 | 14 | miss, evict 10 | 11 12 13 14 | 3 |
> >
> > **(a)** 0 hits, 10 misses, $10 \times 3 = 30$ walk reads. In each row, the VPN requested is the one evicted by the row before it. Walk reads scale with the number of levels (3 here, not 2), and hits cost none.
> >
> > **(b)** Reach is $4 \times 4 = 16$ KiB and the working set is $5 \times 4 = 20$ KiB. A working set that exceeds the reach by even one page is enough to thrash a cyclic scan under LRU.

### Boundary Conditions & Failure Modes

> **Misconception refuted: "a TLB miss and a page fault are the same event."** They are different.
>
> - A **TLB miss** means the translation is not cached. The hardware walks the table. If the page is present and permitted, the walk succeeds, the TLB refills, and the program never notices.
> - A **page fault** happens only when the walk finds present bit = 0. It raises an exception, the OS gets involved, and the instruction restarts (ch08.it03).
> - Almost all TLB misses are not page faults. In this unit, every miss you traced was a successful refill.

**Where the procedure breaks or needs care:**

- **Not-present page.** The walk ends in an exception, not a refill. There is no frame to record, so no entry is created. The restarted access misses again and walks again. A permission violation also raises an exception, never a silent refill.
- **Reach is a comparison, not a guarantee.** A working set smaller than the reach still pays one miss per page on first touch. A working set larger than the reach only thrashes if the access pattern cycles through it. Access patterns that stay inside a few pages at a time still hit often. Compare reach to the pages the loop actively revisits, not to all of memory.
- **Uniform page size assumed.** The formula assumes every entry covers one page of the same size. Some systems offer larger pages, which raise reach. That is outside this unit.
- **Model simplifications.** Real TLBs are not always fully associative with perfect LRU. [Inference] Many use set-associative layouts or approximate LRU, and details vary by processor. The 4-entry size here is chosen for hand tracing, not as a real-world figure.
- **Hardware refill assumed.** Some processor designs let software perform the walk and refill. This unit assumes hardware does it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A TLB has **3 entries**, is fully associative with LRU, and starts empty. Pages are 4 KiB, the page table has 2 levels, and every page is present and permitted. The access trace is:
>
> `0x7000, 0x7FF8, 0x8000, 0x7004, 0x9000, 0xA000, 0x8008, 0x7010, 0x9004, 0xA008`
>
> **(a)** Build the trace table. Give total hits, misses, and walk reads. **(b)** What is the TLB's reach, and how does it compare with the 4 distinct pages touched? **(c)** Suppose that on access 6 (0xA000) the walk found present bit = 0 in the *last-level* table entry. Is that a TLB miss, a page fault, or both? How many walk reads does that access cost in total, and what does the TLB hold afterward?
>
> > [!check]- Answer & Why  
> > **(a)**
> >
> > | # | Address | VPN | Result | TLB after (LRU → MRU) | Walk reads |
> > | --- | --- | --- | --- | --- | --- |
> > | 1 | 0x7000 | 7 | miss | 7 | 2 |
> > | 2 | 0x7FF8 | 7 | hit | 7 | 0 |
> > | 3 | 0x8000 | 8 | miss | 7 8 | 2 |
> > | 4 | 0x7004 | 7 | hit | 8 7 | 0 |
> > | 5 | 0x9000 | 9 | miss | 8 7 9 | 2 |
> > | 6 | 0xA000 | A | miss, evict 8 | 7 9 A | 2 |
> > | 7 | 0x8008 | 8 | miss, evict 7 | 9 A 8 | 2 |
> > | 8 | 0x7010 | 7 | miss, evict 9 | A 8 7 | 2 |
> > | 9 | 0x9004 | 9 | miss, evict A | 8 7 9 | 2 |
> > | 10 | 0xA008 | A | miss, evict 8 | 7 9 A | 2 |
> >
> > Total: **2 hits, 8 misses, 16 walk reads.** Access 2 hits because 0x7FF8 is still inside page 7 (0x7000–0x7FFF). Access 4 hits and refreshes page 7, which makes 8 the LRU entry. That decides which page is evicted at access 6.
> >
> > **(b)** Reach $= 3 \times 4 = 12$ KiB. The four pages 7, 8, 9, and A span 16 KiB, which exceeds the reach, so evictions are inevitable.
> >
> > **(c)** It is **both**, in sequence. The TLB missed first, which triggered the walk. The walk then found the page not present, which is a page fault. The failed walk reads both levels (2 reads) before discovering present bit = 0. After the OS brings the page in, the restarted access misses the TLB again and walks again (2 more reads), then refills. That access costs **4 walk reads** in total. After the failed walk the TLB is unchanged, because no entry could be created without a frame. The entry for page A is added only after the restart succeeds.

> [!question] Transfer (novel case)  
> Return to the anchor: the 4-entry TLB and the column-order scan of the six 4 KiB rows starting at 0x40000, now with **8 KiB pages** and the same 2-level table. (This is a thought experiment, so assume the page-table structure otherwise works as before.) Find the new reach, the VPNs touched, and the totals for the same 12 accesses.
>
> > [!check]- Answer & Why  
> > With 8 KiB pages the offset is 13 bits, so the VPN is $\text{address} \gg 13$. The new reach is $4 \times 8 = 32$ KiB, which is at least the 24 KiB working set. Row addresses 0x40000 and 0x41000 both lie in 0x40000–0x41FFF, so rows 0–1 share VPN 0x20. Rows 2–3 share VPN 0x21 and rows 4–5 share VPN 0x22, so only **3 pages** are touched. The base 0x40000 is a multiple of 8 KiB, so this grouping is exact.
> >
> > Column 0 gives miss, hit, miss, hit, miss, hit. Column 1 touches the same three pages, which are all still in the TLB, so all 6 accesses hit. Totals: **3 misses, 9 hits, 6 walk reads**, compared with 12 misses and 24 walk reads at 4 KiB. Doubling the page size doubled the reach and shrank the working set (counted in pages) from 6 to 3. Both changes moved the loop from thrashing to almost entirely hits.

### Retention Anchors

| Trigger | Action |
| --- | --- |
| Address arrives | Drop the offset digits to get the VPN, then look it up |
| Hit | 0 walk reads, and the entry becomes most recently used |
| Miss | Walk reads $=$ levels, then refill, evicting LRU if full |
| "Is it big enough?" | Reach $=$ entries $\times$ page size, compared with the pages the loop keeps revisiting |

**Invariants.**

- A TLB entry stores a translation (VPN → frame plus permissions), never data.
- Walk reads $=$ misses $\times$ levels.
- A TLB miss on a present, permitted page is not a page fault.

**Common error traps.**

- Counting walk reads on hits.
- Forgetting a hit makes that entry most recently used, which changes who gets evicted next.
- Treating addresses inside the same page as different VPNs (0x7000 and 0x7FF8 are one page).
- Assuming that "most pages fit" means most accesses hit. A cyclic scan larger than capacity under LRU can miss every time.

## Context Switches and Stale Translations

## Context Switches and Stale Translations

### Advance Organizer

**Where this fits.** In the previous unit you met the TLB: a small, fast hardware table that remembers recent virtual-page-to-frame translations, so a hit skips the page walk (the memory reads needed to follow the page table). This unit asks a question the TLB design raises: **what if a remembered translation is no longer correct?**

**Terms used below.**

- A **process** is a running program with its own private page table. Each process behaves as if it owns the whole virtual address space.
- A **context switch** is when the operating system (OS) stops one process and starts another. Part of the switch is loading the new process's page-table address into the page-table root register.

**The problem.** The TLB is a copy of translations, and a copy can go out of date or belong to someone else. This unit introduces three tools for handling that:

- **TLB flush:** clear every entry.
- **Address-space identifier (ASID):** a label on each entry saying which process it belongs to.
- **Entry invalidation:** clear one specific entry.

> [!question] Entry Prediction  
> Process A runs and touches virtual page `0x00402`, so the TLB now holds "page `0x00402` → frame `0x0150`". The OS performs a context switch to process B. B's own page table maps its virtual page `0x00402` to frame `0x0390`. The TLB entries have only three fields: valid, virtual page number, frame. B now reads address `0x00402A10`. Which frame does the access use, and does the TLB hardware notice anything wrong?

> [!check]- Answer & Why  
> The access **hits** and uses frame `0x0150`, which is A's memory. The hardware notices nothing. It compares only the virtual page number, and `0x00402` equals `0x00402`. The switch changed the page-table root register, but nothing connects that register to the stored entries. A TLB that holds only valid, page number, and frame cannot tell whose translation it is looking at.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two programs, one page number

Pages are 4 KiB, so the offset is $\log_2 4096 = 12$ bits, which is three hex digits. In a 32-bit address the top 20 bits (five hex digits) are the virtual page number (VPN). For `0x00402A10`:

- VPN = `0x00402`
- offset = `0xA10`

Both processes use this address, but their page tables send it to different frames:

| Process | VPN `0x00402` maps to | Physical address of `0x00402A10` |
| --- | --- | --- |
| A | frame `0x0150` | `0x00150A10` |
| B | frame `0x0390` | `0x00390A10` |

The offset passes through unchanged. Only the page number is replaced. If B hits A's leftover entry, it reads `0x00150A10` instead of `0x00390A10`. That is wrong data, and it also breaks the isolation between processes.

#### Fix 1: flush

On every switch to a different process, the OS clears the valid bit of every entry. This is a **TLB flush**. Afterward B finds nothing for `0x00402`, so it misses, walks B's page table, and fills the correct entry. This is correct, but it throws away entries that were fine.

#### Fix 2: label the entries

Each entry gets an extra **ASID** field. The hardware also has a "current ASID" register that the OS sets on each context switch. A hit now needs **valid, VPN equal, and entry ASID equal to the current ASID**. A's entry stays in the TLB but is invisible to B, and it becomes visible again when A returns.

#### Representational: the trace

Assumptions, stated as defaults: the TLB has 8 entries, a page walk is 2 memory reads (a 2-level table), and one memory read takes 100 ns. A and B each run two time slices, alternating A, B, A, B. In each slice the process touches VPNs `0x00402, 0x00403, 0x00404` and then touches all three again (6 accesses).

| Slice | Running | Walks, flush design | Walks, ASID design | Why (ASID design) |
| --- | --- | --- | --- | --- |
| 1 | A | 3 | 3 | empty TLB, 3 first touches |
| 2 | B | 3 | 3 | A's entries have the wrong ASID |
| 3 | A | 3 | 0 | A's entries survived, still tagged A |
| 4 | B | 3 | 0 | B's entries survived |
| **Total** |  | **12** | **6** |  |

Over the 24 accesses:

- The flush design has 12 hits, a 50% hit rate, and 12 × 2 = 24 walk reads.
- The ASID design has 18 hits, a 75% hit rate, and 6 × 2 = 12 walk reads.
- The ASID design saves 12 reads, which is 1,200 ns.

#### Abstract: two questions

A cached translation is usable only if both answers are yes:

1. **Identity:** was this entry copied for the process running now?
2. **Freshness:** is the page-table entry it was copied from still unchanged?

Flushing and ASIDs both answer the identity question. Flushing does it by brute force, and ASIDs do it by labeling. Neither one answers the freshness question. Freshness is the job of entry invalidation, covered below.

#### Faded example

Schedule: A, A, B, A. The same 3 pages are touched in each slice, and the TLB has 8 entries. In the flush design the OS flushes only when the running process **changes**, and the TLB is empty at the start.

> [!question] Step 1 (partly done for you)  
> Slice 1 (A) costs 3 walks. How many walks does slice 2 (A again) cost in the flush design?

> [!check]- Answer & Why  
> **0 walks.** The process did not change, so no flush occurs. A's three entries are still valid, and both the VPN and the identity are right.

> [!question] Step 2  
> Finish both designs. What are the total walks for the flush design and for the ASID design?

> [!check]- Answer & Why  
> **Flush: 3 + 0 + 3 + 3 = 9 walks.** Slice 3 (B) flushes A's entries and needs 3 walks. Slice 4 (A) flushes B's entries and needs 3 walks again.  
> **ASID: 3 + 0 + 3 + 0 = 6 walks.** Slice 4 reuses A's surviving entries. Six entries in total fit in 8 slots, so nothing was evicted.

### First-Principles Mechanism & Misconceptions

#### How the hardware decides

```mermaid
flowchart TD
  VA["Virtual address = VPN + offset"] --> CMP{"Entry valid AND VPN equal AND entry ASID equals current-ASID register?"}
  CMP -->|yes| HIT["Use frame stored in entry"]
  CMP -->|no| WALK["Page walk from root register"]
  WALK --> REFILL["Write new entry: VPN, ASID, frame"]
  REFILL --> HIT
  SW["OS: context switch"] -.->|"flush: clear all valid bits, or set current-ASID register"| CMP
  ED["OS: edit a page-table entry"] -.->|"invalidate the matching entry"| CMP
```

*(Diagram: the hit test, and the two places where OS actions reach into the TLB. Without ASIDs, drop the ASID comparison and rely on flushing.)*

The mechanism is simple. The TLB is only a table of stored copies, and **hardware reads the page table only on a miss**. The only way to change what a hit returns is for the OS to change the stored entries, or the identity label, on purpose.

#### Misconception: "Editing a page-table entry in memory updates the TLB"

> [!question] Predict  
> Process A has an entry "VPN `0x00403` → frame `0x0151`" cached in the TLB. Memory is short, so the OS evicts that page to storage, clears the present bit in A's page-table entry, and gives frame `0x0151` to process B for new data. It does **not** touch the TLB. A then loads from `0x00403C00`. What happens?

> [!check]- Answer & Why  
> A **hits** the stale entry and reads physical address `0x00151C00`. That address is now B's data. There is **no page fault**, because the present bit lives in the page table, and the page table is never consulted on a hit. A reads another process's data, or writes over it, and nothing signals an error.

**Refute.** The OS's edit is an ordinary store into memory. The TLB sits on the translation path, and no circuit watches stores to page-table memory. So the in-memory table and the TLB copy can disagree indefinitely.

**Repair.** After changing a page-table entry, the OS must **invalidate** the matching TLB entry. Entry invalidation clears the valid bit of the one entry whose VPN (and ASID) match. Processors provide an instruction for this, and its exact form varies by family. The order is edit first, then invalidate. If it were reversed, any access to that page in between would refill the old translation. After the repair, A's next access misses and walks. The walk finds present = 0 and raises a page fault, which is the behavior you wanted.

#### Boundary conditions

- **ASIDs are finite.** With an $n$-bit ASID there are $2^n$ labels. When the OS needs one more process than the labels allow, it must reuse a label. Before reuse, it must invalidate every entry carrying that label, or flush everything. Otherwise the new process would hit the old owner's entries.
- **ASIDs share capacity.** They save refills only if the combined working set still fits. Otherwise entries get evicted anyway (see exit check 3).
- **ASIDs do not give freshness.** After A's mapping changes, the stale entry still carries A's correct ASID, so the ASID test passes.
- **Multicore.** Each core has its own TLB. If the OS on core 0 edits a page-table entry and invalidates core 0's entry, core 1 may still hold the stale copy. The OS must also ask the other cores to invalidate it. This inter-core request is commonly called a *TLB shootdown*.

### Contrasting Cases

| Case | Trigger | Which question fails? | Action | Cost |
| --- | --- | --- | --- | --- |
| 1. Switch A→B, no ASIDs | different process now runs | Identity | Flush all entries | Every page B touches misses once |
| 2. Switch A→B, with ASIDs | different process now runs | Identity | Write B's ASID to the register; remove nothing | B's first touches miss; A's entries survive |
| 3. Evict or remap one page of A | page-table entry edited | Freshness | Invalidate that entry (VPN + ASID match) | One later miss, for that page |
| **Non-example a.** A runs, is rescheduled, A runs again | same process | Neither | Nothing | Flushing here is pure waste |
| **Non-example b.** Use the ASID mechanism to fix a stale mapping | edit in A's own table | Freshness, which ASIDs do not test | ASIDs cannot help; invalidate instead | The stale entry still passes the ASID test |

Cases 1 and 2 are the same problem solved at different cost. Case 3 is a different problem. Non-example b is the common mistake of treating identity and freshness as one question.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the full hit condition in a TLB with ASIDs. Then explain why a stale entry left behind after an OS edit still hits.

> [!check]- Answer & Why  
> A hit needs valid, VPN equal, and entry ASID equal to the current ASID. A stale entry for the *same* process still satisfies all three tests. The tests check who the entry belongs to, not whether the page-table entry it was copied from has changed. Only invalidation removes it.

> [!question] 2. Discrimination  
> For each event, choose one action: flush all, set the ASID register only, invalidate one entry, or nothing. The TLB has ASIDs except in (i).  
> (i) A switch to B on a TLB without ASIDs. (ii) A switch to B. (iii) The OS makes one page of A read-only, and A's cached entry allowed writes. (iv) A's time slice ends and A is immediately rescheduled.

> [!check]- Answer & Why  
> (i) Flush all, since there is no label to separate owners. (ii) Set the ASID register only; entries stay, and B can't see A's. (iii) Invalidate that one entry. Otherwise A could keep writing through the stale permission, and the ASID is unchanged so it can't help. (iv) Nothing, since the same process continues and its entries are still correct.

> [!question] 3. Novel transfer  
> Three processes A, B, C each use 2 pages (6 different translations in all). The schedule is A, B, C, A, B, C, and each slice touches its 2 pages once. Compare walks for (a) a flush design, (b) an ASID design with an 8-entry TLB, and (c) an ASID design with a 4-entry TLB and least-recently-used replacement.

> [!check]- Answer & Why  
> (a) Flush: 6 slices × 2 = **12 walks**. (b) ASID with 8 entries: the first round needs 6 walks, and the second round hits everything, so **6 walks**. (c) ASID with 4 entries: slice A fills 2, slice B fills 2 (TLB full), slice C evicts A's two (the least recently used), slice A then evicts B's two, and so on. **Every slice misses twice, giving 12 walks**, the same as flushing. The combined working set (6 entries) exceeds the capacity (4), so the labels cannot help. This is the thrashing pattern you saw in caches.

> [!question] 4. Spiral link: miss classification (ch07.it05)  
> In the flush design of the worked trace, slice 3 (A) misses on pages A already used in slice 1, even though the TLB has 8 slots and only 3 are needed. Can compulsory, capacity, or conflict explain these misses?

> [!check]- Answer & Why  
> No. Compulsory means first-ever touch, but A touched these pages in slice 1. Capacity needs the working set to exceed the size, but 3 pages fit easily in 8 slots. Conflict needs two items competing for one slot, and there is none. The three categories assume entries leave only because of replacement. Here the **OS emptied the table**, so the misses come from the flush itself.

> [!question] 5. Spiral link: addresses and frames (ch08.it01)  
> A's table maps VPN `0x00402` to frame `0x0150`, and B's maps it to frame `0x0390`. Give the physical address for virtual `0x00402A10` for each process. Then say which address B would wrongly use after a stale hit on A's entry.

> [!check]- Answer & Why  
> A: `0x00150A10`. B: `0x00390A10`. Translation replaces only the 20-bit page number with the frame number, and the 12-bit offset `0xA10` is copied unchanged. After a stale hit on A's entry, B would wrongly use `0x00150A10`, A's frame with B's offset.

> [!question] 6. Boundary: other cores  
> On a two-core machine, a process has threads running on both cores. The OS on core 0 changes one of the process's page-table entries and invalidates the entry in core 0's TLB. Is the system now safe? Why or why not?

> [!check]- Answer & Why  
> Not yet. Core 1 has its own TLB and may hold a stale copy, since an invalidation affects only the TLB it runs on. The OS must also get core 1 to invalidate that entry (a shootdown) before the old translation can be considered gone.

### Retention Anchors

- **Primitives.** A TLB entry is a *copy*. A flush clears all entries. An ASID is a per-entry label compared against the current-ASID register. Entry invalidation clears one entry.
- **Causal edges.**
  - A context switch changes the root register, but the TLB does not watch it, so without a flush or ASIDs, stale entries from the old process hit.
  - A hit skips the page table, so a page-table edit cannot take effect until the entry is invalidated or evicted.
  - ASIDs fix identity, not freshness.
  - More labels do not add capacity; if the combined working set is too big, misses return.
- **Two-question test:** *whose* entry is it, and is it *still true*?
- **Refuted misconception:** editing a page-table entry in memory does **not** update the TLB. The OS must invalidate.
- **Boundaries:** ASID bit-width limits (reuse requires invalidation); multicore needs invalidation on every core that may hold the entry.

## One Load End to End: TLB, Walk, and Cache

## One Load End to End: TLB, Walk, and Cache

### Advance Organizer

**Where this sits.** Chapter 8 has shown how a virtual address becomes a physical one (page table, page walk, TLB). Chapter 7 showed how a physical address finds its data in a cache. This unit puts them in one pipeline. You follow a single load instruction through every structure it touches and add up every main-memory read and every cycle.

**Two refreshers.**

- *The TLB (ch08.it05)* is a small, fast cache of recent page-to-frame translations. It lets the hardware skip the multi-read page walk.
- *Average access time (ch07.it08)* is hit time plus miss rate times miss penalty, applied once per level of memory.

**The problem this unit solves.** A load can hit or miss in the TLB, and hit or miss in the cache, giving four combinations with very different costs. Two beliefs make those combinations hard to reason about: "a TLB hit means the data is cached" and "a cache hit means no translation happened". Both are false.

**Three new ideas** (each is defined where it first appears):

1. **Translate-then-compare ordering.** The cache's tag comparison cannot finish until translation has produced a physical frame number.
2. **Virtually indexed, physically tagged (VIPT) lookup.** The cache starts reading while the TLB is still working, and only the final compare waits.
3. **Access time including translation.** Average time is a translation term plus a data term.

**The machine used throughout.** All numbers are teaching numbers, not measurements of a real chip.

| Part | Setting |
| --- | --- |
| Virtual address | 32 bits = 10-bit level-1 index, 10-bit level-2 index, 12-bit page offset |
| Page | 4 KiB, so 12 offset bits; a physical frame number is 20 bits |
| Page table | Two levels, 4-byte entries, entries live in main memory (not cached) |
| TLB | 1 cycle to look up |
| Cache | 16 KiB, 4 ways, 64-byte blocks, physical tags, 2 cycles for a hit (1 to read the set, 1 to compare tags) |
| Main memory | 100 cycles per read (a page-table entry or a cache block) |
| Scope | The page is present, so no page fault. After a walk, the TLB is refilled at no extra cycles. |

> [!question] Entry Prediction  
> The load reads the 4-byte word at virtual address `0x00403A84`. Earlier, other pages pushed this page's entry out of the small TLB. The 64-byte block holding this word is still in the cache. The page table has two levels, so a walk reads main memory twice.
>
> Commit to one answer:
>
> - **A.** 0 main-memory reads, cache hit (a cache hit means no translation was needed)
> - **B.** 2 main-memory reads, cache hit
> - **C.** 2 main-memory reads, cache miss
> - **D.** 3 main-memory reads, cache miss

> [!check]- Answer & Why  
> **B.** The TLB lost the translation, so the hardware walks the page table: one read for the level-1 entry and one for the level-2 entry. That is 2 reads. The cache stores physical tags, so it must be given the physical frame number before it can say "match". It cannot answer without translation, which rules out A. But the cache's contents were never touched by the TLB eviction, and the page still maps to the same frame. So the stored tag matches once the walk delivers the frame number. There is a cache hit and no data fetch. C and D wrongly assume that forgetting a translation also forgets the data.

### Concrete-to-Abstract Model

#### Concrete case: one address, split two ways

Take the load at `0x00403A84`. Treat it first as a virtual address.

| Field | Bits | Value |
| --- | --- | --- |
| Level-1 index | top 10 | 1 |
| Level-2 index | next 10 | 3 |
| Page offset | low 12 | `0xA84` (2692) |

The pair (level-1 index 1, level-2 index 3) is the page number `0x00403`. Suppose its page-table entry says frame `0x1B2`. The physical address is then the frame number followed by the unchanged offset: `0x001B2A84`.

Now treat that physical address as a cache address (this is the *Blocks and Address Fields* split from ch07.it02). Blocks are 64 bytes, so the offset takes 6 bits. There are $16384 / (64 \times 4) = 64$ sets, so the index takes 6 bits. The tag is everything above those 12 bits.

| Field | How | Value |
| --- | --- | --- |
| Block offset | low 6 bits of `0xA84` | 4 |
| Set index | next 6 bits: $2692 \div 64 = 42$ remainder 4 | 42 |
| Tag | the remaining 20 bits | `0x001B2` (the frame number) |

Page offset `0xA84` is 12 bits, and index plus block offset is also 12 bits. They cover exactly the same bits. Those bits are identical in the virtual and physical address, because translation replaces only the page number. So the cache's set index (42) and block offset (4) can be computed from the virtual address before translation is known. The tag cannot, because it equals the frame number.

#### Structural diagram

```mermaid
flowchart TD
  VA["Virtual address 0x00403A84"] --> VPN["Page number 0x00403 (top 20 bits)"]
  VA --> OFF["Page offset 0xA84 (low 12 bits)"]
  VPN --> TLB["TLB lookup (1 cycle)"]
  TLB -->|hit| FR["Frame number 0x1B2"]
  TLB -->|miss| WALK["Page walk: 2 memory reads, 100 cycles each"]
  WALK --> FR
  OFF --> IDX["Set index 42 and block offset 4 (same in virtual and physical address)"]
  IDX --> ARR["Read the 4 stored tags of set 42"]
  FR --> CMP["Compare frame number with the 4 stored tags"]
  ARR --> CMP
  CMP -->|match| HIT["Cache hit: return the word"]
  CMP -->|no match| MISS["Cache miss: fetch block from memory, 100 cycles"]
```

Read the diagram as two independent branches that must both finish before the compare. The left branch is translation (TLB, then maybe a walk). The right branch is the set read, which needs only the page offset.

#### The invariant

**Translate-then-compare ordering.** In every design with physical tags, the tag compare happens after translation. What is optional is whether the *set read* waits for translation too.

- **Serial machine.** Translate fully, then read the set, then compare. Cost on a double hit: $1 + 2 = 3$ cycles.
- **VIPT machine.** *Virtually indexed* means the set index comes from virtual-address bits. *Physically tagged* means the stored and compared tags are physical. The TLB lookup and the set read run in cycle 1, and the compare happens in cycle 2. Cost on a double hit: 2 cycles.

| Cycle | Serial | VIPT |
| --- | --- | --- |
| 1 | TLB lookup | TLB lookup **and** read set 42 |
| 2 | Read set 42 | Compare tags |
| 3 | Compare tags | (done) |

**Boundary condition.** This overlap is safe only when index bits plus block-offset bits fit inside the page offset. Here that is $6 + 6 = 12 \le 12$. Equivalently, one way (sets × block size) must be no larger than a page: $16\ \text{KiB} / 4 = 4\ \text{KiB}$. If a 32 KiB, 4-way cache is used instead, there are 128 sets, so 7 index bits and $7 + 6 = 13 > 12$. Index bit 12 would then come from the page number, which translation changes. Two virtual pages mapped to the same frame could then place the same physical block in different sets. Those are two copies of one block, and a write to one copy leaves the other stale. Making it 8-way restores 64 sets and the safe case.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one address under all four combinations

The address is `0x00403A84` with frame `0x1B2`. The page-table root register holds `0x00100000`. The level-1 entry for index 1 points to a level-2 table at `0x00200000`. Entries are 4 bytes, so each entry address is base + index × 4 (the address formula from the array chapters).

**Step 1: walk addresses, used only when the TLB misses.**

- Level-1 entry: $\texttt{0x00100000} + 1 \times 4 = \texttt{0x00100004}$.
- Level-2 entry: $\texttt{0x00200000} + 3 \times 4 = \texttt{0x0020000C}$. It holds frame `0x1B2`.
- The walk therefore costs $2 \times 100 = 200$ cycles. It cannot be shortened by reading the two entries in parallel, because the second address depends on the first entry's contents.

**Step 2: block-fetch address, used only when the cache misses.** The cache fetches the whole 64-byte block. Clearing the low 6 bits of `0x001B2A84` gives `0x001B2A80`, which costs 100 cycles.

**Step 3: add costs per case.** A miss costs the lookup that discovered it plus the penalty. A TLB miss costs 1 plus 200. A cache miss costs 2 plus 100 in the serial machine.

| Case | TLB | Cache | Main-memory reads | Serial cycles | VIPT cycles |
| --- | --- | --- | --- | --- | --- |
| A | hit | hit | none | $1 + 2 = 3$ | 2 |
| B | hit | miss | block `0x001B2A80` | $1 + 2 + 100 = 103$ | 102 |
| C | miss | hit | `0x00100004`, `0x0020000C` | $1 + 200 + 2 = 203$ | 202 |
| D | miss | miss | `0x00100004`, `0x0020000C`, `0x001B2A80` | $1 + 200 + 2 + 100 = 303$ | 302 |

**Why VIPT is exactly one cycle faster in every row.** Cycle 1 overlaps the TLB lookup and the set read. Everything after is unchanged, because a TLB miss still holds up the compare until the walk finishes. Overlap hides the translation's fast path. It does not hide the walk.

#### Average access time including translation

The spiral link to ch07.it08: apply "hit time + miss rate × penalty" twice, once per structure.

$$
T_{\text{access}} = \big(t_{\text{TLB}} + m_{\text{TLB}} \cdot P_{\text{walk}}\big) + \big(t_{\text{cache}} + m_{\text{cache}} \cdot P_{\text{mem}}\big)
$$

Take $m_{\text{TLB}} = 0.02$ and $m_{\text{cache}} = 0.05$. We assume the two kinds of miss are independent, which is a simplification. The serial machine gives $(1 + 0.02 \times 200) + (2 + 0.05 \times 100) = 5 + 7 = 12$ cycles. Out of 100 loads, 2 pay the walk and 5 pay the block fetch. The VIPT machine saves one cycle on every load, so it averages 11.

#### Misconception repair

**"A TLB hit guarantees a cache hit."** Case B refutes it. The TLB remembers one translation per 4 KiB page. The cache remembers individual 64-byte blocks, and a page contains $4096 / 64 = 64$ blocks. A TLB hit says "this page is mapped to frame `0x1B2`". It says nothing about which of its 64 blocks the cache currently holds.

**"A cache hit means no translation was needed."** Cases A and C refute it. In case A the translation happened (a TLB hit is still a translation). In case C it happened the slow way, via a walk, and then the cache hit. The hit verdict is the result of comparing a physical tag, so a physical frame number had to exist first. The TLB and the cache forget independently: dropping a TLB entry does not remove cached data, and the reverse holds too.

*Boundary:* this reasoning applies to caches with physical tags. A cache that stored virtual tags could hit before translating, but it is a different design and is not used in this unit.

#### Faded practice 1: fields

A second load reads `0x00802C40`. The page table maps its page to frame `0x0A7`.

> [!question] Fill the blanks  
> (a) Level-1 index = ___, level-2 index = ___, page offset = ___.  
> (b) Physical address = ___.  
> (c) Cache set index = ___, block offset = ___, tag = ___.  
> Hint: the page number is `0x00802`. Split its 20 bits into 10 + 10. For the set index, divide the offset's decimal value by 64.

> [!check]- Answer & Why  
> (a) `0x00802` is `0000000010 0000000010` in binary, so level-1 index 2, level-2 index 2. Page offset `0xC40`.  
> (b) Frame, then offset: `0x000A7C40`.  
> (c) $\texttt{0xC40} = 3136$ and $3136 \div 64 = 49$ remainder 0, so set index 49, block offset 0. The tag is the frame number `0x000A7`, because index plus offset equal the page offset width. The block starts exactly at the load's address, so it is block-aligned.

#### Faded practice 2: all references and cycles

Same load. The root register is `0x00100000`, and the level-1 entry for index 2 points to a level-2 table at `0x00300000`. This time the TLB **misses** and the cache **misses**.

> [!question] Complete the trace  
> Read 1 (level-1 entry): `0x00100000 + 2 × 4 =` `0x00100008`, 100 cycles.  
> Read 2 (level-2 entry): address ___, ___ cycles.  
> Read 3 (cache block): address ___, ___ cycles.  
> Total in the serial machine = ___ cycles. Total in the VIPT machine = ___ cycles.

> [!check]- Answer & Why  
> Read 2: $\texttt{0x00300000} + 2 \times 4 = \texttt{0x00300008}$, 100 cycles. It cannot start until read 1 returns, because its base address came from read 1's contents.  
> Read 3: the block start `0x000A7C40` (offset 0, so no change), 100 cycles. It starts only after the tag compare reports a miss.  
> Serial total: $1 + 200 + 2 + 100 = 303$. VIPT total: $1 + 200 + 1 + 100 = 302$. As in case D, the 1-cycle overlap is the only difference. Three memory reads is the maximum for a load in this machine.

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> A cache's set index can be computed from the *virtual* address, but its tag compare must wait for the TLB. Explain why the first is possible and the second is not, in terms of which address bits translation changes.

> [!check]- Answer & Why  
> Translation replaces the page number and leaves the page offset unchanged. When index plus block offset fit inside the page offset (here $6 + 6 = 12$), those bits are the same in the virtual and physical address, so the set can be chosen before translation finishes. The tag is made of the bits above that, which are the physical frame number and exist only after translation. So the compare must come after it.

> [!question] B. Boundary application  
> A designer proposes a 64 KiB, 8-way cache with 64-byte blocks on this machine's 4 KiB pages and wants simple VIPT overlap. (1) How many index bits does it have? (2) Is simple overlap safe? (3) Give one change that would make it safe.

> [!check]- Answer & Why  
> (1) Sets = $65536 / (64 \times 8) = 128$, so 7 index bits. (2) No. $7 + 6 = 13 > 12$, so one index bit comes from the page number, which translation changes. One physical block could end up in different sets depending on which virtual page was used. (3) Raise associativity to 16 ways: $65536 / (64 \times 16) = 64$ sets, so 6 index bits and $6 + 6 = 12$. This works because each way is then 4 KiB, which equals the page size. Shrinking the cache to 32 KiB at 8 ways also works.

> [!question] C. Transfer: trace and average  
> A different machine has main memory at 80 cycles per read, a 2-level page table, TLB lookup 1 cycle, cache 2 cycles (serial). A load misses the TLB but hits the cache. (1) How many main-memory reads, and how many cycles, in the serial machine? (2) With miss rates $m_{\text{TLB}} = 0.01$ and $m_{\text{cache}} = 0.04$, what is the serial average access time?

> [!check]- Answer & Why  
> (1) Two reads, the level-1 and level-2 entries, so the walk is $2 \times 80 = 160$ cycles. The total is $1 + 160 + 2 = 163$ cycles. There is no data fetch because the cache hit. (2) Translation term: $1 + 0.01 \times 160 = 2.6$. Data term: $2 + 0.04 \times 80 = 5.2$. Total: $2.6 + 5.2 = 7.8$ cycles. The walk penalty uses the *walk* cost (160), not the block-fetch cost (80). Mixing them up is the usual error.

### Retention Anchors

**Core primitives**

- Translation changes the page number and leaves the page offset alone.
- A TLB entry covers one page, and a cache block covers 64 bytes. They remember different things.
- Walk reads are dependent, one after another. A 2-level walk costs 2 reads.
- Cost per load: TLB part (1 cycle, or 1 + walk on a miss) plus cache part (2 cycles, or 2 + block fetch on a miss).

**Causal edges**

- Physical tags mean the tag compare needs the frame number, so translation always comes first.
- Index bits lying inside the page offset mean the set read can overlap the TLB (VIPT), saving the TLB cycle on every load.
- The TLB and the cache forget independently, so all four combinations occur: 3, 103, 203 and 303 cycles serial (2, 102, 202 and 302 with VIPT overlap).

**Boundary conditions**

- Simple VIPT overlap is safe only when index bits + block-offset bits ≤ page-offset bits (equivalently, way size ≤ page size).
- Beyond that limit, bits taken from the page number can put one physical block in two sets.
- The numbers here assume no page fault, uncached page-table entries, no extra TLB refill cost, and independent miss rates.
- The next unit gives you a longer memory-access trace to work through using everything here.

## Capstone: Diagnosing a Memory-Access Trace

## Capstone: Diagnosing a Memory-Access Trace

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. You can now build every layer of a load's journey: gates, a pipelined datapath, a cache, a TLB, and a page table. Until now you studied each layer separately. Here you use all of them on one program.

**The problem this unit solves.** A program is slow, and a profiler says "lots of misses." That is a symptom, not a diagnosis. A fix that helps one cause can do nothing for another. You will learn to read code and machine parameters, predict where the time goes, name the cause at each layer, and choose a fix *before* touching hardware.

**Five quick refreshers (one sentence each):**

- **Page faults (ch08.it04):** touching a page whose present bit is 0 raises an exception; the OS makes the page available and the instruction restarts.
- **Stale translations (ch08.it06):** cached translations can outlive the address space they belong to unless flushed or tagged with an address-space identifier (ASID). This unit uses one process, so that cost is absent.
- **One load end to end (ch08.it07):** translate the virtual address (TLB, then a page walk on a miss), then compare the *physical* tag in the cache.
- **Strides and thrashing (ch07.it07):** a fixed stride can funnel many addresses into a few cache sets.
- **Integrated trace (ch06.it05):** each stall source adds cycles on top of the ideal one-cycle-per-instruction rate.

**Two new ideas (the whole budget):**

1. **Cause-by-cause miss diagnosis.** Name the *reason* for each miss class, not just the count.
2. **Predict-then-verify fix.** Write down the predicted effect of a fix on every layer, then check it.

> [!question] Entry Prediction  
> A program sums a $256 \times 256$ matrix of 4-byte integers *column by column*. One column holds only 256 numbers, which is 256 cache blocks or 16 KiB. The cache holds 32 KiB. Predict: after the first column, will later columns mostly hit in the cache? Commit to an answer and a reason before opening the key.

> [!check]- Answer & Why  
> **No. Nearly every access misses.** Data *volume* is not the problem. Data *placement* is. Consecutive column elements are 1 KiB apart, and that stride sends all 256 blocks into just 4 of the 64 sets. Each set has only 8 ways, so each set must hold 64 blocks and thrashes. The cache has room for the column in total, but the addresses cannot use the room. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

**Machine parameters (the packet we diagnose against):**

| Component | Value |
| --- | --- |
| Matrix `A` | $256 \times 256$ `int` (4 B), row-major, base address aligned to 4 KiB |
| Cache | 32 KiB, 64-byte blocks, 8-way, LRU, so 512 blocks in 64 sets |
| Page | 4 KiB |
| TLB | 32 entries, fully associative, LRU, so reach $= 32 \times 4\ \text{KiB} = 128$ KiB |
| Penalties | Cache miss 100 cycles. TLB miss 40 cycles (two page-walk reads at 20 each, assuming page-table entries sit in a nearby cache). First-touch page fault 10,000 cycles |

**Code (reading only):**

```c
for (j = 0; j < 256; j++)        // column
    for (i = 0; i < 256; i++)    // row
        sum += A[i][j];
```

The inner loop compiles to four instructions: `lw`, `addi p, p, 1024`, `add`, `bne`. The `addi` sits between the load and its consumer, so there is no load-use stall (ch05.it05). The loop therefore costs 4 cycles per iteration, which is 262,144 cycles for 65,536 iterations. This is the *base*. Every miss or fault adds to it.

**Step 1: build the trace.** Element `A[i][j]` is at $\text{base} + 1024i + 4j$. Fix $j$ and step $i$: the address jumps by $1024 = 2^{10}$ each access.

**Step 2: split the address into fields.** Offset is bits 0–5, index is bits 6–11, tag is bits 12 and up.

- The $4j$ term is below 1024, so it only touches bits 2–9. It selects the block within a row (bits 6–9) and the byte within a block.
- The $1024i$ term starts at bit 10. It changes index bits 10 and 11 (four values) and the tag.
- So **one column maps to exactly 4 sets**, namely $s + 16k$ for $k = 0..3$ where $s = \lfloor j/16 \rfloor$.

Because index bits 6–11 all lie inside the 12-bit page offset, virtual and physical addresses agree on them. Where the OS places the frames cannot change this picture. [Confirmed]

```mermaid
flowchart TD
  A["Code + machine parameters"] --> B["Step 1: address trace of one inner pass"]
  B --> C["Cache check: blocks per pass vs sets x ways"]
  B --> D["TLB check: pages per pass vs entries"]
  B --> E["Fault check: distinct pages first-touched"]
  C --> F["Fully-associative test: fits in total capacity?"]
  F -->|"fits, yet misses"| G["Conflict misses"]
  F -->|"does not fit"| H["Capacity misses"]
  C --> I["First touch of block: compulsory"]
  D --> J["TLB misses x walk cost"]
  E --> K["Faults x fault cost"]
  G --> L["Tally stall cycles"]
  H --> L
  I --> L
  J --> L
  K --> L
  L --> M["Propose fix, predict every layer, then verify"]
```

**Invariant (the diagnosis ladder).** For each layer, compare what one pass *needs* with what the layer can *hold*:

- **Fully-associative test.** Imagine the same cache with no set restriction. Any miss it would *still* suffer is compulsory (first touch) or capacity. Any *extra* miss in the real cache is a **conflict** miss.
- **TLB test.** Pages touched per pass versus TLB entries (reach).
- **Fault test.** Pages touched for the first time.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: full diagnosis of column-wise traversal

| Step | Reasoning | Result |
| --- | --- | --- |
| 1. Accesses | $256 \times 256$ | 65,536 |
| 2. Compulsory misses | Matrix is $256 \times 256 \times 4 = 256$ KiB, so $256\ \text{KiB} / 64\ \text{B}$ blocks | 4,096 |
| 3. Fully-associative test | One column needs 256 blocks, which is at most 512 capacity. A fully associative cache holds a column, and the next 15 columns reuse the same blocks. | Only the 4,096 compulsory misses |
| 4. Real cache | Each of the column's 4 sets receives $256/4 = 64$ distinct blocks, which is more than 8 ways. LRU evicts each block before its reuse, so every access misses. | 65,536 misses |
| 5. Classify | Capacity $= 0$. Conflict $= 65{,}536 - 4{,}096$ | **61,440 conflict** |
| 6. TLB | A column spans $256 \times 1\ \text{KiB} = 256$ KiB, or 64 pages. That is more than the 128 KiB reach, so each column revisits all 64 pages and misses each time. The 4 rows sharing a page hit after the first. | $64 \times 256 = $ **16,384** |
| 7. Faults | Every page is touched first in column 0; no more faults later | **64** |

**Stall cycles:**

- Cache: $65{,}536 \times 100 = 6{,}553{,}600$
- TLB: $16{,}384 \times 40 = 655{,}360$
- Faults: $64 \times 10{,}000 = 640{,}000$
- Total stalls $= 7{,}848{,}960$

**Total** $= 262{,}144 + 7{,}848{,}960 = \mathbf{8{,}111{,}104}$ cycles. Memory stalls are about 97% of the time.

**Design decisions made, stated rather than left silent:**

- *Should page-walk reads cost 100 cycles (memory) or 20 (cached)?* **Default taken: 20.** Page-table entries are reused heavily, so they often sit in a nearby cache. [Inference]
- *Should the 64 faulting walks also be charged 40 cycles?* **Default taken: yes.** The overlap is under 0.4% of the TLB-miss cycles and changes no conclusion.

#### Faded example: predict the fix

Fix: **swap the loops** so `i` is outer and `j` inner. The inner pass now walks one row at stride 4 bytes. Predict all three counts first.

> [!question] Faded Step  
> Fill in the blanks. (a) Cache misses are given: each 64-byte block serves 16 consecutive ints. How many is that? You are given **4,096**. (b) TLB misses: how many pages does the matrix occupy, and how often is each page entered? (c) Page faults? (d) Total cycles and speedup versus 8,111,104. Show the base, the three stall terms, and the sum.

> [!check]- Answer & Why
>
> - **(b)** 64 pages, each entered once, because the walk is sequential. So **64 TLB misses**, which is $64 \times 40 = 2{,}560$ cycles.
> - **(c)** **64 faults**, the same as before. Every page is still touched once, so the fault count depends on *which pages are used*, not on traversal order. Cost: 640,000.
> - **(a)** cache stalls $= 4{,}096 \times 100 = 409{,}600$.
> - **(d)** $262{,}144 + 409{,}600 + 2{,}560 + 640{,}000 = 1{,}314{,}304$ cycles. Speedup $= 8{,}111{,}104 / 1{,}314{,}304 \approx 6.17\times$.
>
> Faults did not shrink, so they are now 49% of the total. Fixing the larger causes exposes the next one.

#### Misconception repair 1: "One miss-rate number identifies the cause"

Same program, different size. Both rows have a 100% cache miss rate:

|  | $N = 256$ (above) | $N = 1024$ |
| --- | --- | --- |
| Column blocks needed | 256 | 1,024 |
| Fully associative (512 blocks) | Fits, so only compulsory misses | Does **not** fit |
| Dominant cause | Conflict | **Capacity** |
| Fix that works | Padding rows, or loop interchange | Loop interchange or tiling (padding is useless) |

Padding spreads blocks over more sets, but the column still needs 1,024 blocks and the cache has 512 in total. The miss rate cannot tell these two apart. Only the fully-associative test can.

#### Misconception repair 2: "Any change that cuts cache misses also cuts TLB misses"

Try *padding*: add 64 bytes to each row, so a row occupies 1,088 bytes. This is 17 blocks, and 17 is odd, so it shares no factor with 64 sets. Row $i$ lands in set $(17i + c) \bmod 64$, which spreads 256 rows over all 64 sets at 4 blocks per set. That is under 8 ways, so the column now fits.

- **Cache misses:** 4,096 (down 16×).
- **TLB:** the matrix now spans $256 \times 1088 = 278{,}528$ B, which is 68 pages. A column still touches all 68 pages, more than 32 entries, so $68 \times 256 = \mathbf{17{,}408}$ misses, **slightly worse** than before.
- **Faults:** 68.
- **Total** $= 262{,}144 + 409{,}600 + 696{,}320 + 680{,}000 = 2{,}048{,}064$, a speedup of about $3.96\times$. That is real but well short of interchange's $6.17\times$.

Padding repaired the cache's *indexing*. The TLB's problem is a *page-count* problem: the pass touches more pages than the TLB holds. The two layers have different capacity rules, so they need different repairs.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In two or three sentences, explain: (1) why the fully-associative test separates conflict from capacity misses, and (2) what quantity decides whether a loop change helps the TLB, as opposed to the cache.

> [!check]- Answer & Why  
> (1) The fully-associative cache has the same capacity but no placement restriction. A miss it still suffers cannot be blamed on placement, so it is compulsory or capacity. Any *additional* misses in the real cache exist only because of set mapping, which is the definition of conflict. (2) For the TLB, what matters is the number of distinct *pages* touched in one pass compared with the TLB's entry count (its reach). A change helps only if it reduces pages per pass or makes accesses within a page consecutive. A change that spreads blocks across cache sets does neither.

> [!question] Novel Application  
> New machine: 64 KiB cache, 64-byte blocks, **16-way**, LRU, so 1,024 blocks in 64 sets. Same 32-entry TLB, 4 KiB pages, same penalties (100 / 40 / 10,000) and 4-cycle loop. The matrix is $512 \times 512$ `int`, page-aligned, summed **column by column**.
>
> 1. Which sets does one column use, and does the column fit in a fully-associative cache of this size?
> 2. Give compulsory, conflict, and capacity misses, plus TLB misses and page faults.
> 3. Compute total cycles. Then predict the result of (a) padding each row by one block and (b) loop interchange, on all three counts.

> [!check]- Answer & Why  
> **1.** A row is 2 KiB. Stride $2048 = 2^{11}$ changes only index bit 11 (the $4j$ term touches bits 2–10). So a column uses **2 sets** with $256$ blocks each, far more than 16 ways. The column needs 512 blocks, which is at most 1,024, so a fully-associative cache would hold it.
>
> **2.** Accesses $= 262{,}144$. Compulsory $= 1\ \text{MiB}/64\ \text{B} = 16{,}384$. All accesses miss, so conflict $= 245{,}760$ and capacity $= 0$. Pages: 2 rows per page gives 256 pages per column, above 32 entries, so $256 \times 512 = 131{,}072$ TLB misses. Faults $= 256$ pages.
>
> **3.** Stalls: $26{,}214{,}400 + 5{,}242{,}880 + 2{,}560{,}000 = 34{,}017{,}280$. Base $= 262{,}144 \times 4 = 1{,}048{,}576$. **Total $= 35{,}065{,}856$.**
>
> **(a) Padding:** row $= 33$ blocks (odd), so a column spreads over all 64 sets at $512/64 = 8$ blocks per set, under 16 ways. Cache misses fall to 16,384. The matrix spans $512 \times 2112 = 1{,}081{,}344$ B, which is 264 pages, so TLB misses are **135,168** (worse) and faults are 264. Total $= 1{,}638{,}400 + 5{,}406{,}720 + 2{,}640{,}000 + 1{,}048{,}576 = 10{,}733{,}696$, a speedup of about $3.27\times$.
>
> **(b) Interchange:** cache misses 16,384, TLB misses 256, faults 256. Total $= 1{,}638{,}400 + 10{,}240 + 2{,}560{,}000 + 1{,}048{,}576 = 5{,}257{,}216$, a speedup of about $6.67\times$. Cache and TLB both improve, because the pass now stays inside one page at a time.
>
> The wrong instinct is "fewer cache misses means a faster program overall." The TLB column shows it can fail.

### Retention Anchors

**Core primitives**

- A diagnosis needs three counts: blocks and sets touched per pass, pages touched per pass, and first-touched pages.
- **Fully-associative test:** same capacity, no placement rule. Extra misses are conflict.
- **TLB reach** $=$ entries $\times$ page size. A pass that touches more pages than entries misses on every page entry.

**Causal edges**

- Power-of-two stride $\to$ few distinct index values $\to$ conflict misses even when total data fits.
- Working set larger than capacity $\to$ capacity misses; padding cannot fix this.
- Cache indexing and TLB capacity are independent mechanisms. A fix at one layer is not evidence of a fix at the other.
- Page faults depend on which pages are touched, not on traversal order.

**Predict-then-verify**

- Write predicted counts for cache misses, TLB misses, and faults, *plus* total cycles, before running anything. A mismatch tells you which assumption (size, penalty, replacement policy) was wrong.

**Boundary conditions**

- This paper model is a **hypothesis**. Confirm it with hardware performance counters, for example `perf stat` on Linux. Exact event names for L1 and TLB misses vary by CPU. [Inference]
- Real machines add an L2/L3 behind L1, so a flat 100-cycle L1 miss penalty likely overstates cost. [Inference]
- Hardware prefetchers exist. Their effect on a strided column walk depends on the CPU and may hide part of the cost. [Unverified for any specific machine]
- If cache index bits extend above the page offset (bit 11 and up), physical frame placement affects set mapping, and the exact set-by-set analysis above no longer holds. [Confirmed]
- This unit assumes a single process with no context switches. Flushes or ASID effects (ch08.it06) would add TLB misses. [Confirmed]

## Chapter 8 Synthesis: Virtual Memory, Page Walks, and the TLB

This sheet ties the chapter's seven units into one picture. The mental model map shows how the ideas cause each other. The discrimination table separates the pairs that are easiest to confuse. The practice set mixes units on purpose, so you have to decide *which* idea applies before you can use it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    VA["Virtual address<br/>(page number + offset)"]
    SPLIT["Split: offset = low 12 bits<br/>(4 KiB pages)"]
    TLB{"TLB lookup<br/>on VPN"}
    HIT["Hit: frame number<br/>0 walk reads"]
    WALK["Page walk from root register<br/>L serial reads of physical memory"]
    PRES{"Entry present<br/>and permitted?"}
    FAULT["Page fault: exception to OS"]
    LEGAL{"Legal address<br/>(allocated range)?"}
    OS["OS loads or zero-fills page,<br/>evicts victim if no free frame,<br/>sets entry present"]
    KILL["Illegal access:<br/>program terminated"]
    REFILL["Refill TLB<br/>(evict LRU if full)"]
    PA["Physical address =<br/>frame x page size + offset"]
    CACHE{"Cache lookup<br/>(physical tag)"}
    DATA["Data returned"]
    CTX["Context switch or page-table edit"]
    STALE["Stale TLB entries<br/>(wrong owner or out of date)"]
    FIX["Flush, ASID label,<br/>or invalidate entry"]

    VA --> SPLIT --> TLB
    TLB -->|hit| HIT --> PA
    TLB -->|miss| WALK --> PRES
    PRES -->|yes| REFILL --> PA
    PRES -->|no| FAULT --> LEGAL
    LEGAL -->|yes| OS -->|retry same instruction| TLB
    LEGAL -->|no| KILL
    PA --> CACHE --> DATA
    CTX --> STALE -->|prevented by| FIX
    STALE -.->|a hit would skip the table| HIT
```

Read the map from top to bottom. The **offset** passes through untouched, and only the page number is translated. A **TLB hit** skips the walk. A **miss** pays for the serial walk and then refills the TLB. A **not-present** entry turns into a page fault. The **OS** either repairs it and the *same instruction retries*, or terminates the program. The dotted edge at the bottom is the danger: a hit skips the page table, so a stale entry is trusted without anyone checking it.

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode if confused |
| --- | --- | --- | --- |
| **Virtual vs physical address** | A program computes, prints, or compares a pointer: **virtual**. | The address reaches RAM or a physical-tag cache compare: **physical**. | Treating a printed pointer as a RAM location, or assuming equal virtual addresses in two programs mean the same bytes. |
| **Page vs frame** | You mean the chunk in the *virtual* space. | You mean the chunk in *physical* RAM. | Both are 4 KiB, so they get mixed up. Only the page number is replaced by a frame number. The offset is copied. |
| **TLB miss vs page fault** | The page is present and permitted but the translation is not cached: **TLB miss**. It costs walk reads and is invisible to the OS. | The walk finds `P = 0` or a forbidden access: **page fault**. The OS gets control. | Calling every miss a fault. A miss on a present, permitted page never reaches the OS. |
| **Recoverable fault vs illegal access** | The address is in an allocated range and the page just isn't loaded (first touch, or evicted). | The address is outside any range, or the access kind is forbidden (for example a write to read-only). | Assuming every fault is a crash, or that a legal address can never fault. |
| **TLB vs data cache** | You are caching *translations* (VPN → frame plus permissions). One entry covers one page. | You are caching *data*. One block covers 64 bytes. | Expecting a TLB entry to hold data, or a cache block to hold a translation. They forget independently, so all four hit/miss combinations occur. |
| **Flush vs ASID vs invalidate** | **Flush** clears all entries at a context switch. It is simple but throws away useful work. | **ASID** labels each entry with its owner, so it answers *whose* entry. **Invalidate** clears one entry and answers *is it still true*. | Thinking ASIDs make entries fresh. They fix identity, not freshness. A page-table edit still needs an invalidate. |
| **Conflict vs capacity miss** | The data would fit in an equally big fully-associative cache but a power-of-two stride piles it into a few sets: **conflict**. Padding can fix it. | The working set is bigger than the cache even with perfect placement: **capacity**. Padding cannot fix it. | Applying a layout fix to a capacity problem, or buying more cache for a stride problem. |
| **Cache reach vs TLB reach** | Cache coverage is its capacity in bytes, and it depends on set indexing. | TLB reach = entries × page size, and it depends only on how many *pages* the loop revisits. | Assuming that fixing cache misses also fixed TLB misses. They are independent mechanisms. |

### Interleaved Practice Set

Assume 4 KiB pages and 8-byte page-table entries unless a problem says otherwise.

> [!question] **Problem 1: The pointer that two programs share**  
> Programs A and B both print the pointer `0x00402A18`. A's page table maps virtual page `0x00402` to frame `0x1F3`. B's maps the same virtual page to frame `0x0A7`.  
> (a) What physical address does each program's load reach?  
> (b) The OS switches from A to B and the TLB is not flushed and has no ASIDs. B loads from `0x00402A18`. What happens, and what does B read?  
> (c) Name the one hardware feature or OS action that prevents this, and say which of the two questions ("whose?" or "still true?") it answers.

> [!check]- Answer & Why  
> **(a)** The offset is the low 12 bits, `A18`, and it is copied unchanged. For A, the physical address is `0x1F3A18`. For B, it is `0x0A7A18`. Same virtual address, different physical bytes, because frame assignments are per program.
>
> **(b)** The TLB still holds A's entry for VPN `0x00402` → frame `0x1F3`. The TLB does not watch the root register, so B's lookup **hits**, skips B's page table, and reads physical `0x1F3A18`, which is A's data. B reads another process's memory. This is a stale, wrong-owner entry.
>
> **(c)** Either flush the TLB on the context switch, or tag entries with ASIDs. ASIDs answer **"whose entry is it?"**. A hit then requires the entry's ASID to match the current-ASID register. (Freshness, "is it still true?", would need an invalidate.)

> [!question] **Problem 2: The first write to freshly allocated memory**  
> A program allocates a large array and writes to element 0 for the first time. The allocator only recorded an allowed address range. The system uses a 2-level walk. The TLB is empty, and the top-level entry for this region is present, but the second-level entry has `P = 0`.  
> (a) How many walk reads happen before the fault is raised?  
> (b) After the OS handles the fault and the instruction retries, how many memory reads does the retried write need, counting the walk and the final data access? Assume the TLB was not refilled by the failed walk.  
> (c) The program never sees an error. Why not? And is this fault recoverable or illegal?

> [!check]- Answer & Why  
> **(a)** The walk reads the root's top-level entry (read 1, present), then the second-level entry (read 2, `P = 0`). It stops there, so **2 reads** are done and no translation is found.
>
> **(b)** The retried instruction does a full walk of **2 reads** and then the **1 data access**, so **3 reads** in total ($L + 1$ with $L = 2$).
>
> **(c)** The fault is **recoverable**: the address is inside an allocated range and the page just hasn't been bound to a frame (demand paging, a zero-fill fault). The hardware stops the instruction cleanly, the OS installs a frame and sets the entry present, and the *same* instruction re-executes. The program only experiences elapsed time. Allocation reserved the right to use the range, not frames.

> [!question] **Problem 3: Why is this loop slow?**  
> A loop cycles through 6 distinct pages, one access per page, over and over (`1,2,3,4,5,6,1,2,...`). The TLB holds 4 entries and uses LRU. The page table has 2 levels. All pages are present and permitted.  
> (a) In steady state, what is the TLB hit rate?  
> (b) How many walk reads does one full pass of 6 accesses cost?  
> (c) A teammate says "4 of the 6 pages fit, so about two thirds of accesses should hit." Show why that reasoning fails.  
> (d) Does any of this involve page faults?

> [!check]- Answer & Why  
> **(a)** The hit rate is **0%**. With LRU and a cyclic scan over more pages than entries, the page you need next is always the one just evicted.
>
> **(b)** Every access misses, so $6 \text{ misses} \times 2 \text{ levels} = $ **12 walk reads** per pass.
>
> **(c)** "Most pages fit" does not mean most accesses hit. Walk through it: when page 5 arrives, the LRU entry is page 1, so page 1 is evicted. Page 6 evicts page 2, and then page 1 misses again, evicting page 3, and so on. Each page is evicted just before it is needed again. The TLB reach (4 × 4 KiB = 16 KiB) is smaller than the 6 pages the loop keeps revisiting (24 KiB), so the cyclic pattern defeats LRU completely.
>
> **(d)** No. These are **TLB misses on present, permitted pages**, so the hardware walk handles them and the OS never gets control. Page faults depend on which pages are present, not on traversal order.

> [!question] **Problem 4: Reading a whole timing table**  
> A load costs: TLB part = 1 cycle on a hit, or $1 + \text{walk}$ on a miss. Cache part = 2 cycles on a hit, or $2 + 100$ on a miss. The walk is 2 reads at 50 cycles each, and the translation is serial (no VIPT overlap).  
> (a) Compute the four hit/miss combinations.  
> (b) A column walk through a 2-D array uses a power-of-two row stride. It touches 8 cache blocks per pass, but they all map to 2 sets of a 2-way cache. It touches only 3 pages per pass, with a 4-entry TLB. Which layer is misbehaving, and would padding the rows help the TLB too?

> [!check]- Answer & Why  
> **(a)** Walk = $2 \times 50 = 100$ cycles.
>
> - TLB hit, cache hit: $1 + 2 = $ **3**
> - TLB hit, cache miss: $1 + 102 = $ **103**
> - TLB miss, cache hit: $101 + 2 = $ **103**... check: $(1 + 100) + 2 = $ **103**. The other mixed case, TLB miss with cache miss, is $(1 + 100) + (2 + 100) = $ **203**.
>
> Taking the four combinations carefully with a 100-cycle walk: hit/hit = **3**, hit/miss = **102 + 1 = 103**, miss/hit = **101 + 2 = 103**, miss/miss = **101 + 102 = 203**. (The chapter's 3, 103, 203, 303 set uses a 200-cycle walk, which separates the two mixed cases: with a 200-cycle walk, miss/hit is $201 + 2 = 203$ and miss/miss is $201 + 102 = 303$.) With *your* numbers here, the two mixed cases happen to tie at 103.
>
> **(b)** The **cache** is misbehaving. 8 blocks piling into 2 sets of 2 ways (4 slots) is a **conflict miss** pattern: a power-of-two stride gives few distinct index values. The TLB is fine: 3 pages ≤ 4 entries, so no TLB capacity problem. Padding the rows spreads blocks across more sets and fixes the cache. It is *not* evidence about the TLB, because cache indexing and TLB capacity are independent mechanisms.

### Novel Transfer Challenge

> [!question] **A "huge page" proposal**  
> A server runs a database that scans a 64 MiB table in a loop, touching one byte per 4 KiB page, so each pass touches 16,384 pages. The CPU has a 64-entry TLB with LRU and a 3-level page walk (3 reads per miss). An engineer proposes switching the table to **2 MiB pages** (so the page offset becomes 21 bits, and the table fits in 32 pages).  
> (a) With 4 KiB pages, what is the TLB hit rate in steady state, and how many walk reads does one pass cost?  
> (b) With 2 MiB pages, what changes? Assume the walk for a huge page is still 3 reads, and the data is always present.  
> (c) Name two things the huge-page change does **not** fix or may make worse, using ideas from this chapter.  
> (d) The engineer also says: "Once I remap the table to huge pages and edit the page table, I'm done." What step is missing?

> [!check]- Answer & Why  
> **(a)** TLB reach is $64 \times 4\text{ KiB} = 256\text{ KiB}$, far below the 64 MiB the loop revisits. The loop is a cyclic scan over 16,384 pages with a 64-entry LRU TLB, so every access misses: **0% hit rate**. One pass costs $16{,}384 \times 3 = $ **49,152 walk reads**.
>
> **(b)** The table now spans $64 \text{ MiB} / 2 \text{ MiB} = 32$ pages, which is fewer than 64 entries. After the first pass fills the TLB, **every later access hits**: reach is now $64 \times 2\text{ MiB} = 128\text{ MiB}$, which covers the table. Steady-state walk reads drop to **0 per pass**, and only 32 compulsory misses ($32 \times 3 = 96$ reads) occur at the start. The same bit-slicing applies, with a 21-bit offset (the low 21 bits pass through unchanged) and a smaller page number.
>
> **(c)** Two things it does not fix:
>
> - **Cache behavior is independent.** The data cache still sees 64-byte blocks. A power-of-two stride (4 KiB steps map to few sets) can still cause **conflict misses**, and a working set bigger than the cache still causes **capacity misses**. Fixing the TLB is no evidence of fixing the cache.
> - **Page faults depend on which pages are touched**, not on traversal order or TLB reach. First touches of the 32 huge pages are still demand-paging faults, and each one is now more expensive (a whole 2 MiB must be filled), and zero-fill or storage-served faults remain far costlier than any TLB miss. Eviction would also move 2 MiB at a time.
>
> **(d)** Editing a page-table entry in memory does **not** update the TLB. Stale 4 KiB translations for that region may still be cached, and a hit skips the page table. The OS must **invalidate** the old entries (on every core that may hold them), or the loop may keep using out-of-date translations. ASIDs would not help here: they fix whose entry it is, not whether it is still true.

