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
