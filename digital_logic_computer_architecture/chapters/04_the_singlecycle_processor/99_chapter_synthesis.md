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
