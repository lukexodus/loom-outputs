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
