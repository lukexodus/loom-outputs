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
