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
