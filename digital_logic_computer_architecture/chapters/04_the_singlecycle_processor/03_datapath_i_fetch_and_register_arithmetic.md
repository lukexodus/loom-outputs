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
