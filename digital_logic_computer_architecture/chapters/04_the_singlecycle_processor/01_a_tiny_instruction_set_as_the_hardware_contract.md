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
