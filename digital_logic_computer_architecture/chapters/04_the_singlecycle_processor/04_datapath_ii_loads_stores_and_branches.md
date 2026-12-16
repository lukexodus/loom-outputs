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
