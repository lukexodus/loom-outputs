## CPU Fetch-Decode-Execute, Registers, and Flags

### Advance Organizer

**Where this fits.** Chapter 0 builds the machine underneath C. Unit 1 gave you bit patterns, hex, and two's complement. Unit 2 gave you memory as a numbered array of byte cells. This unit adds the part that *does* things: the part that reads those cells, computes, and writes results back. The next unit (ch01.it01) replaces the toy names used here with the names of a real instruction set.

**The problem it solves.** The bugs you will fight later (dangling pointers, two programs corrupting one value, surprising arithmetic results) are all statements about what the machine does one tiny step at a time. Without a step-level model, those bugs feel like folklore. With one, you can trace them.

**Two refreshers you need:**

- *From ch00.it01:* a byte is 8 bits, written as two hex digits, and in two's complement its top bit marks "negative", so one bit pattern (for example `0x90`) can be read as 144 or as −112.
- *From ch00.it02:* memory is a long array of one-byte cells, each named by a numeric address, and a cell is read or written by giving its address.

**Defaults taken in this unit.** The machine is a *toy* with 8-bit registers, so every value fits in two hex digits. No C is written here, because every C feature you would need is introduced later. The skill you build is a by-hand trace you can reproduce from a blank page, which is the tool you will use later to explain pointer, lifetime, and concurrency bugs.

### Entry Prediction

> [!question] Entry Prediction  
> A machine can do only three things. It can (a) copy one memory cell into one of its 4 scratch slots, (b) add two scratch slots, keeping only 8 bits as in unit 1, and (c) copy a scratch slot into a memory cell. Memory holds `a = 200` (`0xC8`) at address `0x80`, `b = 100` (`0x64`) at `0x81`, and `total = 0x00` at `0x82`. The goal is the line `total = a + b`.
>
> Before reading on, commit to answers:
>
> 1. How many separate steps does the machine need?
> 2. Right after the add step, where does the answer sit, and what is in cell `0x82`?
> 3. The true sum 300 does not fit in 8 bits. Does the machine crash, or what does it do?

> [!check]- Answer & Why
>
> 1. **Four steps:** copy `a` in, copy `b` in, add, copy the result out. The machine cannot add two memory cells directly, so a single source line becomes several steps.
> 2. After the add, the answer sits **in a scratch slot**, and cell `0x82` is still `0x00`. Only the final copy writes memory.
> 3. It does not crash. Fixed-width wraparound from unit 1 applies: 300 − 256 = 44 = `0x2C`. The new idea here is that the machine also **records a status flag** saying the unsigned answer did not fit. Later instructions can read that flag.
>
> If you predicted a different count or location, keep your guess in mind. The next sections explain exactly where it differs.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a clerk at a desk)

A clerk has a numbered board of instruction slips, a desk with 4 scratch slots, a filing cabinet with numbered drawers, and 4 indicator lamps. The clerk follows strict rules:

- A finger rests on exactly one slip. The clerk reads that slip, does *only* what it says, then moves the finger to the next slip.
- Arithmetic happens only on the desk. To use a number from the cabinet, the clerk must first copy it onto the desk. To keep a result, the clerk copies it back into a drawer.
- After each arithmetic slip, the lamps are updated to describe the answer just produced.
- The clerk never reads ahead and never does half a slip.

| Clerk's world | Real machine term |
| --- | --- |
| Finger on a slip | **Program counter (PC)**: a special register holding the address of the next instruction |
| Desk scratch slots | **Registers**: a few fast storage slots inside the CPU |
| Numbered drawers | Memory (unit 2) |
| One slip | One **instruction**: an *operation* (what to do) plus *operands* (what to do it to) |
| Lamps | **Status flags**: single bits describing the last arithmetic result |

#### Stage 2: Representational (the toy machine on paper)

(svg_diagram) The snapshot below is the toy machine after step 2 of the worked trace later in this section.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" role="img" aria-labelledby="mach-title" font-family="monospace" font-size="13" fill="currentColor">  
<title id="mach-title">Toy machine: CPU with PC, registers, flags beside byte-addressed memory (svg_diagram)</title>  
<rect x="10" y="10" width="310" height="300" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="165" y="30" text-anchor="middle" font-weight="bold">CPU: PC, 4 registers, flags</text>  
<rect x="28" y="42" width="274" height="30" fill="none" stroke="currentColor" />  
<text x="38" y="62">PC = 0x02 (address of next)</text>  
<rect x="28" y="86" width="274" height="26" fill="none" stroke="currentColor" /><text x="38" y="104">R0 = 0xC8</text>  
<rect x="28" y="118" width="274" height="26" fill="none" stroke="currentColor" /><text x="38" y="136">R1 = 0x64</text>  
<rect x="28" y="150" width="274" height="26" fill="none" stroke="currentColor" /><text x="38" y="168">R2 = 0x00</text>  
<rect x="28" y="182" width="274" height="26" fill="none" stroke="currentColor" /><text x="38" y="200">R3 = 0x00</text>  
<text x="28" y="232" font-size="12">Flags (from last ADD/SUB)</text>  
<rect x="28" y="242" width="60" height="30" fill="none" stroke="currentColor" /><text x="58" y="262" text-anchor="middle">Z=0</text>  
<rect x="98" y="242" width="60" height="30" fill="none" stroke="currentColor" /><text x="128" y="262" text-anchor="middle">S=0</text>  
<rect x="168" y="242" width="60" height="30" fill="none" stroke="currentColor" /><text x="198" y="262" text-anchor="middle">C=0</text>  
<rect x="238" y="242" width="60" height="30" fill="none" stroke="currentColor" /><text x="268" y="262" text-anchor="middle">O=0</text>  
<text x="165" y="298" text-anchor="middle" font-size="11">snapshot: after step 2 of the worked trace</text>  
<rect x="380" y="10" width="310" height="300" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="535" y="28" text-anchor="middle" font-weight="bold">Memory: byte-addressed array</text>  
<text x="398" y="40" font-size="10">instructions</text>  
<rect x="398" y="46" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="64">0x00 LOAD R0, @0x80</text>  
<rect x="398" y="72" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="90">0x01 LOAD R1, @0x81</text>  
<rect x="398" y="98" width="274" height="26" fill="none" stroke="currentColor" stroke-width="3" /><text x="406" y="116">0x02 ADD R0, R1</text>  
<rect x="398" y="124" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="142">0x03 STORE @0x82, R0</text>  
<rect x="398" y="150" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="168">0x04 HALT</text>  
<text x="535" y="192" text-anchor="middle">⋮</text>  
<text x="398" y="206" font-size="10">data</text>  
<rect x="398" y="212" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="230">0x80 0xC8</text>  
<rect x="398" y="238" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="256">0x81 0x64</text>  
<rect x="398" y="264" width="274" height="26" fill="none" stroke="currentColor" /><text x="406" y="282">0x82 0x00</text>  
<line x1="302" y1="57" x2="396" y2="111" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="338" y="76" font-size="11">fetch</text>  
<line x1="302" y1="165" x2="396" y2="225" stroke="currentColor" stroke-width="2" marker-start="url(#arr)" marker-end="url(#arr)" />  
<text x="350" y="250" text-anchor="middle" font-size="11">LOAD /</text>  
<text x="350" y="264" text-anchor="middle" font-size="11">STORE</text>  
</svg>

Notice that the PC's arrow points at an *instruction stored in memory*. The program itself lives in the same array of cells as the data. In the toy, each instruction takes one address slot so the PC simply goes up by 1. Real instructions are encoded in several bytes, so a real PC advances by that many.

**The toy's complete rule book:**

| Piece | Rule |
| --- | --- |
| Registers | `R0`–`R3`, 8 bits each. The trace tells you their starting values. |
| PC | Starts at `0x00`. |
| `LOAD Rd, @addr` | Copy the byte in memory cell `addr` into register `Rd` (`Rd` = destination). |
| `STORE @addr, Rs` | Copy register `Rs` into memory cell `addr` (`Rs` = source). |
| `ADD Rd, Rs` | `Rd ← Rd + Rs`, keeping the low 8 bits. **Updates all four flags.** |
| `SUB Rd, Rs` | `Rd ← Rd − Rs`, keeping the low 8 bits. **Updates all four flags.** |
| `HALT` | Stop. Not counted as work. |
| Flags | Only `ADD` and `SUB` change them. Every other instruction leaves them as they were. All start at 0. |

The `@` marks a **memory cell**, so `R0` is a register and `@0x80` is a cell. Keep that distinction in view.

**The four flags (for 8-bit results):**

| Flag | Lamp is 1 when… | Plain question it answers |
| --- | --- | --- |
| **Z** (zero) | all 8 bits of the result are 0 | "Was the result zero?" |
| **S** (sign) | bit 7 (the top bit) of the result is 1 | "Is the result negative *if* read as two's complement?" |
| **C** (carry) | `ADD`: the unsigned sum was ≥ 256 (a carry left bit 7). `SUB`: the first operand was smaller than the second, read as unsigned (a *borrow* was needed). | "Did the **unsigned** answer fail to fit?" |
| **O** (overflow) | the true answer, with both operands read as signed two's complement, is outside −128…127 | "Did the **signed** answer fail to fit?" |

*Real-machine note:* on subtraction, some CPU families report carry with the opposite polarity from this toy. The toy uses the "borrow" convention.

#### Worked example: single-step a 4-instruction program

Start state: `PC = 0x00`, all registers `0x00`, all flags 0. Memory: `mem[0x80] = 0xC8` (200), `mem[0x81] = 0x64` (100), `mem[0x82] = 0x00`. The code at `0x00`–`0x03` is the one in the diagram, with `HALT` at `0x04`. This is exactly the entry-prediction line `total = a + b`.

| Step | PC at fetch | Instruction | Effect | R0 | R1 | PC after | Z S C O | mem[0x82] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 (start) | — | — | initial state | 0x00 | 0x00 | 0x00 | 0 0 0 0 | 0x00 |
| 1 | 0x00 | `LOAD R0, @0x80` | R0 ← mem[0x80] | **0xC8** | 0x00 | **0x01** | 0 0 0 0 | 0x00 |
| 2 | 0x01 | `LOAD R1, @0x81` | R1 ← mem[0x81] | 0xC8 | **0x64** | **0x02** | 0 0 0 0 | 0x00 |
| 3 | 0x02 | `ADD R0, R1` | R0 ← 0xC8 + 0x64, keep 8 bits | **0x2C** | 0x64 | **0x03** | **0 0 1 0** | 0x00 |
| 4 | 0x03 | `STORE @0x82, R0` | mem[0x82] ← R0 | 0x2C | 0x64 | **0x04** | 0 0 1 0 | **0x2C** |

The machine then fetches `HALT` at `0x04` and stops. Bold marks what changed.

**Why each step looks the way it does:**

- **Steps 1–2.** Fetch reads the instruction at the address in the PC, and the PC moves to the next slot as part of fetching. Execute then copies a cell into a register. The flags do not move, because `LOAD` is not an arithmetic instruction in the toy.
- **Step 3, the sum.** `0xC8 + 0x64 = 0x12C`. The register holds 8 bits, so only `0x2C` is kept (the wraparound from unit 1).
- **Step 3, Z.** `0x2C` is not all zeros, so Z = 0.
- **Step 3, S.** `0x2C = 0010 1100`, and its top bit is 0, so S = 0.
- **Step 3, C.** The unsigned sum 300 is ≥ 256, so a carry left bit 7 and C = 1. As an *unsigned* calculation, "200 + 100 = 44" is wrong, and C says so.
- **Step 3, O.** `0xC8` read as signed is −56, and −56 + 100 = 44 fits in −128…127, so O = 0. As a *signed* calculation, 44 is right. The same bits are "wrong" under one reading and "right" under the other, which is why C and O are separate lamps.
- **Step 4.** `STORE` is the only step that changes memory. Until now, the answer existed only in `R0`.

#### Faded example: finish a second program's table

Same code shape, but with `SUB` at `0x02`. Memory: `mem[0x80] = 0x05`, `mem[0x81] = 0x09`, `mem[0x82] = 0x00`. Steps 0–2 are done. Fill in steps 3 and 4 yourself.

| Step | PC at fetch | Instruction | R0 | R1 | PC after | Z S C O | mem[0x82] |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 (start) | — | — | 0x00 | 0x00 | 0x00 | 0 0 0 0 | 0x00 |
| 1 | 0x00 | `LOAD R0, @0x80` | 0x05 | 0x00 | 0x01 | 0 0 0 0 | 0x00 |
| 2 | 0x01 | `LOAD R1, @0x81` | 0x05 | 0x09 | 0x02 | 0 0 0 0 | 0x00 |
| 3 | 0x02 | `SUB R0, R1` | ? | ? | ? | ? ? ? ? | ? |
| 4 | 0x03 | `STORE @0x82, R0` | ? | ? | ? | ? ? ? ? | ? |

> [!question] Faded step 3  
> Fill the step-3 row. Hint: 5 − 9 is −4 in ordinary arithmetic. What is −4 as an 8-bit two's complement byte? Then decide each flag using the table of flag questions.

> [!check]- Answer & Why  
> **R0 = 0xFC, R1 = 0x09, PC = 0x03, flags Z S C O = 0 1 1 0, mem[0x82] = 0x00.**
>
> - −4 in 8-bit two's complement is `1111 1100 = 0xFC` (equivalently 0x05 + 0x100 − 0x09).
> - Z = 0 because the bits are not all zero.
> - S = 1 because the top bit of `0xFC` is 1.
> - C = 1 because 5 < 9 when read as unsigned, so a borrow was needed. The unsigned answer "−4" cannot exist.
> - O = 0 because the signed answer −4 fits in −128…127.
> - R1 is untouched because `SUB` writes only its destination. Memory is untouched because `SUB` never touches memory.

> [!question] Faded step 4  
> Fill the step-4 row. Which columns can change, and which cannot?

> [!check]- Answer & Why  
> **R0 = 0xFC, R1 = 0x09, PC = 0x04, flags 0 1 1 0, mem[0x82] = 0xFC.**
>
> `STORE` changes memory and the PC and nothing else. The flags must stay exactly as step 3 left them, because only `ADD` and `SUB` write flags in the toy. A common slip is to "refresh" the flags from the value being stored.

#### Stage 3: Abstract invariant

The whole machine is one repeated rule:

$$
\text{state}_{n+1} = \text{step}\big(\text{state}_n,\ \text{mem}[\text{PC}_n]\big)
$$

where *state* means the PC, the registers, the flags, and memory. For 8-bit `ADD` with unsigned operands $a, b$, the stored result is $r = (a + b) \bmod 256$ and $C = 1 \iff a + b \ge 256$. $O = 1$ exactly when the true signed answer lies outside $[-128, 127]$.

**Invariants to carry forward:**

1. One instruction per cycle, and no instruction is ever half-applied.
2. Arithmetic works on registers. Memory is touched only by explicit load and store instructions.
3. Flags describe the *most recent flag-writing instruction* only. They are rewritten each time, never accumulated.
4. Between any two instructions the whole state is observable and consistent, even though it may match no source-level "moment".

### First-Principles Mechanism & Misconceptions

#### Why the machine is built this way

- **Why registers and load/store.** The arithmetic circuitry sits right next to the registers. Memory is large but far away. So the efficient design computes on the nearby slots and copies values in and out.
- **Why a PC.** The program is stored in memory, so "where am I in the program?" is just an address. The PC is a register holding that address, and fetch means "read the cell the PC names, then advance."
- **Why flags.** The adder produces facts about its result (all zeros? top bit? carry out?) as byproducts. Registers are fixed-width, so results can fail to fit, and the machine cannot widen a register. A flag records that fact so later instructions can use it. Later units show instructions that read the lamps.

```mermaid
flowchart LR
  F["FETCH<br/>read the instruction at the address in PC,<br/>then advance PC to the next slot"] --> D["DECODE<br/>split into operation + operands"]
  D --> E["EXECUTE<br/>change registers, memory, or flags<br/>as the instruction says"]
  E -->|"next cycle"| F
```

Fetch reads memory and changes the PC. Decode changes nothing visible to a program. Execute does the visible work. Instructions that change *which instruction runs next* do so by writing a new value into the PC during execute. You meet them in later units, and until then the PC simply counts upward.

#### Misconception 1: "The CPU runs a whole program, or a whole source line, at once"

> [!question] Predict  
> In the worked trace, `total = a + b` looks like one line. Pause the machine after step 2. Is `total` computed yet? Does the CPU have any notion of "the line" at all?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** After step 2, `R0 = 0xC8`, `R1 = 0x64`, and `mem[0x82]` is still `0x00`. This is a real, reachable state that matches *no* moment of the source line: the line is half done. The CPU never sees source text. It sees only encoded instructions at addresses, and it performs exactly one per cycle.
>
> **Repair.** One source line is usually several machine instructions. The toy shows the shape (copy in, compute, copy out), though a real compiler's output differs, which is a later unit. Later chapters rely on this: the operating system can switch to other work between any two instructions, so "halfway" states can matter to other code.

#### Misconception 2: "Variables live in the CPU"

> [!question] Predict  
> After step 4, you wipe every register to `0x00`. Is `total` lost? And what happens if a program has 1,000 variables but the CPU has 4 registers?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** `total` is in memory at `0x82` and survives the wipe. The registers only held temporary *copies*. Real CPUs have roughly 16–32 general-purpose registers, far fewer than a program's variables, so variables cannot live there.
>
> **Repair.** A variable is a named memory location, and the machine knows only the address. A register is a workbench slot used briefly during computation. Names like `total` do not exist at run time.

#### Boundary conditions: where this model stops

- **Pipelining and out-of-order execution.** Real CPUs overlap work and may reorder it internally, but they preserve the same *visible* results (registers, memory, flags), as if one instruction ran at a time. This trace predicts results correctly and says nothing reliable about timing.
- **Sizes and counts.** Real registers are typically 64 bits wide, with the same rules at that width. Real CPUs have more registers and variable-length instructions.
- **Flag details.** Which instructions set which flags, and the carry polarity on subtraction, vary by CPU family.
- **Single-byte copies.** The toy moves one byte at a time. Multi-byte values bring in byte order (little-endian) and alignment from unit 2, which this unit deliberately avoids.
- **Language rules.** The flags report what the hardware arithmetic did. What C promises about arithmetic is a later topic.

### Contrasting Cases

Four ADDs on 8-bit values plus two non-examples, side by side. Read the last two columns first.

| Case | Operation | 8-bit result | Z S C O | Unsigned reading fits? | Signed reading fits? |
| --- | --- | --- | --- | --- | --- |
| A | `0x64 + 0x1B` (100 + 27) | `0x7F` | 0 0 0 0 | yes (127) | yes (127) |
| B | `0x50 + 0x50` (80 + 80) | `0xA0` | 0 1 0 1 | yes (160) | **no** (160 > 127) |
| C | `0xFF + 0x01` (255 + 1 / −1 + 1) | `0x00` | 1 0 1 0 | **no** (256) | yes (0) |
| D | `0x80 + 0x80` (128 + 128 / −128 + −128) | `0x00` | 1 0 1 1 | **no** (256) | **no** (−256) |
| Non-example 1 | `LOAD R0, @addr` where the cell holds `0x00` | `R0 = 0x00` | **unchanged** | n/a | n/a |
| Non-example 2 | Read S as "the number is negative" for case B | `0xA0` | S = 1 | the same bits mean +160 | the same bits mean −96 |

**What to notice:**

- **C and O answer different questions.** C is about the unsigned reading and O is about the signed reading. Cases B and C show each can fire without the other, and D fires both.
- **Z is not a live "register is zero" meter.** In case C the result is zero *and* a carry occurred. In non-example 1, R0 becomes zero but nothing records it, because Z reflects the last flag-writing instruction only.
- **S is a copy of bit 7, not a verdict.** It means "negative" only if you choose the signed reading.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Without looking back: (a) name the three stages of the cycle in order and say, for each, what it reads and what it changes. (b) Open a plain-text file called `trace.txt` and type out, from memory, the column headings you would use for a trace table (PC at fetch, instruction, registers, PC after, flags, and the memory cell of interest).

> [!check]- Answer & Why  
> (a) **Fetch** reads the memory cell at the address in the PC, and changes the PC (advances it). **Decode** reads the fetched instruction and splits it into operation and operands, changing nothing a program can see. **Execute** reads the named registers or memory and changes the destination register, a memory cell, and/or the flags (only for `ADD`/`SUB` in the toy).
>
> (b) Any table that records state *per step* works. What matters is that it has a PC column and a flags column, since forgetting either is how traces go wrong. Being able to rebuild the table from a blank page is the skill. Doing it is practice for tracing real programs later.

> [!question] Discrimination 1  
> For each 8-bit operation, give Z S C O and the result: (a) `ADD 0x40, 0x40` (b) `SUB 0x00, 0x01` (c) `ADD 0xFF, 0xFF`

> [!check]- Answer & Why
>
> - (a) Result `0x80`, **Z S C O = 0 1 0 1**. 64 + 64 = 128 fits unsigned (C = 0) but exceeds 127 signed (O = 1), and bit 7 is set (S = 1).
> - (b) Result `0xFF`, **0 1 1 0**. Unsigned 0 < 1 means a borrow (C = 1). The signed answer −1 fits (O = 0). Bit 7 is set (S = 1).
> - (c) Result `0xFE`, **0 1 1 0**. Unsigned 510 ≥ 256 (C = 1). Signed −1 + −1 = −2 fits (O = 0). Bit 7 is set (S = 1).

> [!question] Discrimination 2  
> Alex says: "After `LOAD R0, @0x83` brings in `0x00`, Z must be 1, because R0 is zero." Sam says: "If C = 1 after an ADD, the bits stored in the register are wrong." Who is right, and why?

> [!check]- Answer & Why  
> **Alex is wrong.** In the toy, only `ADD` and `SUB` write flags, and Z describes the last such result, not the current contents of a register. **Sam is only half right.** C = 1 means the *unsigned* reading did not fit. The bits can still be correct under the *signed* reading, as in the worked example, where `0x2C` is right for −56 + 100. Which reading is "the right one" depends on what the program intends.

> [!question] Novel transfer (unaided gate)  
> Trace this unseen program on a blank table that you draw yourself. Start state: `PC = 0x00`, `R0 = R1 = R2 = 0x00`, flags `0 0 0 0`. Memory: `mem[0x80] = 0x70`, `mem[0x81] = 0x20`, `mem[0x82] = 0x90`, `mem[0x83] = 0xFF`. Code (`HALT` at `0x06`):
>
> 
>
```
0x00  LOAD R0, @0x80
0x01  LOAD R1, @0x81
0x02  ADD  R0, R1
0x03  LOAD R2, @0x82
0x04  SUB  R0, R2
0x05  STORE @0x83, R0
```
>
> Give R0, R1, R2, PC after, Z S C O, and `mem[0x83]` after every step.

> [!check]- Answer & Why
>
| Step | PC at fetch | Instruction | R0 | R1 | R2 | PC after | Z S C O | mem[0x83] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | — | start | 00 | 00 | 00 | 0x00 | 0 0 0 0 | FF |
| 1 | 0x00 | `LOAD R0, @0x80` | 70 | 00 | 00 | 0x01 | 0 0 0 0 | FF |
| 2 | 0x01 | `LOAD R1, @0x81` | 70 | 20 | 00 | 0x02 | 0 0 0 0 | FF |
| 3 | 0x02 | `ADD R0, R1` | 90 | 20 | 00 | 0x03 | 0 1 0 1 | FF |
| 4 | 0x03 | `LOAD R2, @0x82` | 90 | 20 | 90 | 0x04 | 0 1 0 1 | FF |
| 5 | 0x04 | `SUB R0, R2` | 00 | 20 | 90 | 0x05 | 1 0 0 0 | FF |
| 6 | 0x05 | `STORE @0x83, R0` | 00 | 20 | 90 | 0x06 | 1 0 0 0 | 00 |
>
> **Why the tricky rows come out this way:**
>
> - **Step 3.** 0x70 + 0x20 = 0x90, which is 112 + 32 = 144. S = 1 (bit 7 set), C = 0 (144 < 256), and O = 1 (144 > 127 as a signed answer).
> - **Step 4.** `LOAD` is not a flag-writing instruction, so the flags carry over from step 3.
> - **Step 5.** `0x90 − 0x90 = 0`, so Z = 1. S = 0, C = 0 (no borrow, because the operands are equal), and O = 0 (−112 − (−112) = 0 fits). The old S and O lamps are *overwritten*, not accumulated.
> - **Step 6.** `STORE` changes only memory (`0xFF → 0x00`) and the PC.
>
> If your PC or flags column went wrong, the usual cause is updating flags on a `LOAD` or `STORE`.

> [!question] Spiral link (unit 1 and unit 2)  
> (a) Using two's complement, what signed value does `0x90` hold, and how does that explain why step 3 of the gate sets O = 1? (b) Suppose registers were 16 bits wide and a `LOAD` copied two adjacent cells, `mem[0x80] = 0x34` and `mem[0x81] = 0x12`. Under little-endian byte order, what does the register hold?

> [!check]- Answer & Why  
> (a) `0x90 = 1001 0000`. The top bit set means negative: 144 − 256 = **−112**. The same bits read as unsigned are 144. The signed meaning of "112 + 32" would be +144, which is outside the range −128…127, so the machine lights O. It also sets S = 1, because the stored bits now *look* negative.
>
> (b) Little-endian puts the **least significant byte at the lowest address**, so `0x34` is the low byte and `0x12` the high byte. The register holds **`0x1234`**. The toy avoids this by copying single bytes, but real wider loads must obey it.

### Retention Anchors

**Primitives**

- PC = a register holding the address of the next instruction. Registers = a few fast slots inside the CPU. Memory holds both code and data.
- Cycle = fetch (read at PC, advance PC) → decode → execute, one instruction at a time.
- Flags = four bits describing the last flag-writing result: **Z** all zeros, **S** top bit, **C** unsigned answer did not fit, **O** signed answer did not fit.

**Causal edges**

- Arithmetic happens near the registers, so values are copied in with `LOAD` and out with `STORE`.
- Fixed-width registers can overflow their range, so the hardware wraps and records C and O.
- The same bits have an unsigned and a signed meaning, so C and O are separate questions.
- Flags are rewritten by each flag-writing instruction, so they never accumulate.

**Refuted misconceptions**

- ✗ "The CPU runs a program or a source line at once" → ✓ one machine instruction per cycle, with half-finished states observable.
- ✗ "Variables live in the CPU" → ✓ variables live at memory addresses, and registers hold temporary copies.

**Boundary**

- This sequential model predicts *results*, not timing. Pipelining and reordering preserve the same visible results.

**Next:** ch01.it01 replaces `R0`–`R3` and the toy mnemonics with a real instruction set's registers and addressing notation, on the same machine model.
