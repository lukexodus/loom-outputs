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
