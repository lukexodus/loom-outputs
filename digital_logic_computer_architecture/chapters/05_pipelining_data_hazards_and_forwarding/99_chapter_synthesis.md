## Chapter 5 Synthesis: Pipelining, Data Hazards, and Forwarding

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Split the work into IF, ID, EX, MEM, WB"] --> B["Pipeline registers keep each instruction's information separate"]
    A --> C["Shorter paths allow a shorter clock period"]
    B --> D["Instructions overlap, one new one per cycle ideally"]
    C --> E["Higher throughput, though one instruction is not finished sooner"]
    D --> E
    D --> F["Pipeline diagram shows who is in which stage"]
    F --> G["A consumer may reach ID before its producer reaches WB"]
    G --> H["Data hazard"]
    H -->|"ignore it"| I["Old value read, wrong result"]
    H -->|"wait"| J["Stall and bubble, correct but slower"]
    H -->|"bypass"| K["Forward from EX/MEM or MEM/WB"]
    K --> L["Load data arrives only after MEM"]
    L --> M["Load-use interlock, one bubble"]
    M -->|"software can avoid it"| N["Move a safe, independent instruction into the slot"]
    J --> O["Extra cycles reduce the throughput gain"]
    M --> O
    E --> P["Run time = cycles x clock period"]
    O --> P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first idea when... | Use the second idea when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Latency** vs **throughput** | You ask how long one instruction takes | You ask how often instructions finish | Claiming pipelining makes each instruction faster |
| **Dependence** vs **hazard** | A later instruction reads what an earlier one writes (a property of the code) | The pipeline would read it too early (depends on code *and* hardware) | Adding stalls for every dependence |
| **Stall** vs **bubble** | An instruction is held where it is | An empty slot moves on down the pipeline | Freezing older instructions, so the producer never finishes |
| **Stalling** vs **forwarding** | The value has not been produced yet | The value exists in a pipeline register but not yet in the register file | Drawing a forwarding arrow backward in time |
| **EX/MEM** vs **MEM/WB** forwarding | The producer is in MEM and is not a load | The producer is in WB, and no newer match is in MEM | Using an older value, or using a load's address as its data |
| **ALU-use** vs **load-use** | The producer's result is ready after EX (no stall with forwarding) | The producer's data is ready after MEM (one stall if used immediately) | Missing a needed bubble, or adding a useless one |
| **Interlock** vs **scheduling** | Hardware must keep the given order correct | Software can safely reorder to avoid the wait | Reordering in a way that changes the answer |

### Interleaved Practice Set

**Shared assumptions:** five stages; the destination register is written first (`add rd, rs, rt`); the register file writes in the first half-cycle and reads in the second; instruction and data memory are separate and take one cycle; code is straight-line. "With forwarding" means EX/MEM and MEM/WB paths into EX, plus the load-use interlock.

> [!question] Problem 1: The impatient machine  
> A faulty processor has **no forwarding and no stalling**. Initially r1 = 10, r2 = 5 and r3 = 100.
>
> 
>
```
I1: add r3, r1, r2
I2: add r4, r3, r1
I3: add r5, r3, r2
I4: add r6, r3, r3
```
>
> (a) What ends up in r4, r5 and r6?  
> (b) Which stage is each instruction in during cycle 4? Is there a memory conflict in that cycle?

> [!check]- Answer & Why  
> **(a)** r4 = **110**, r5 = **105**, r6 = **30**. A correct machine gives 25, 20 and 30.
>
> I1 writes r3 in cycle 5. I2 reads in cycle 3 and I3 reads in cycle 4, so both get the old value 100. I4 reads in cycle 5, after the first-half write, so it gets 15.
>
> **(b)** I1 is in MEM, I2 in EX, I3 in ID and I4 in IF.
>
> There is **no memory conflict**. I1 is an `add`, so it does not access data memory in MEM. Instruction and data memory are also separate here.

> [!question] Problem 2: Faster by how much?  
> Stage delays are IF 200, ID 150, EX 180, MEM 250 and WB 100 ps. Pipeline register overhead is 20 ps.
>
> 
>
```
I1: lw  r2, 0(r1)
I2: add r3, r2, r4
I3: sub r5, r3, r2
```
>
> Find the run time (a) using only stalls, with no forwarding, and (b) with forwarding. Assume forwarding does not change the clock period.

> [!check]- Answer & Why  
> **Clock period:** the slowest stage plus overhead is $250 + 20 = 270$ ps.
>
> **(a) Stalls only**
>
> - I2 reads r2 at $d = 1$, so it stalls $3 - 1 = 2$ cycles.
> - I3 reads r3 from I2 at $d = 1$, so it also stalls 2 cycles. Its r2 is ready by then.
> - Cycles: $3 + 4 + 4 = 11$. Time: $11 \times 270 = 2970$ ps.
>
> **(b) With forwarding**
>
> 
>
```
Cycle   1    2    3    4    5    6    7    8
I1      IF   ID   EX   MEM  WB
I2           IF   ID   ID   EX   MEM  WB
I3                IF   IF   ID   EX   MEM  WB
```
>
> - Only the load-use pair stalls. Cycles: $3 + 4 + 1 = 8$. Time: $8 \times 270 = 2160$ ps.
> - I2 gets r2 from **MEM/WB**.
> - I3 gets r3 from **EX/MEM**, and reads r2 normally from the register file in cycle 5.
>
> The speedup from forwarding is $2970 / 2160 = 1.375$. The clock is the same, so all of the gain comes from fewer cycles.

> [!question] Problem 3: Who supplies the value?  
> With forwarding, name the source of **every register input to the ALU** for I2 through I5. Also give the total cycle count.
>
> 
>
```
I1: add r1, r2, r3
I2: lw  r1, 0(r1)
I3: add r4, r1, r1
I4: add r0, r4, r1
I5: add r5, r0, r4
```

> [!check]- Answer & Why
>
| Instruction | Input | Source | Reason |
| --- | --- | --- | --- |
| I2 | r1 (base) | EX/MEM | I1's ALU result is one instruction ahead |
| I3 | both r1 | MEM/WB | The loaded value, after one bubble |
| I4 | r4 | EX/MEM | I3 is in MEM |
| I4 | r1 | Register file | I2 writes r1 in the cycle I4 reads it |
| I5 | r0 | Register file (zero) | A write to r0 is never forwarded |
| I5 | r4 | MEM/WB | I3 is in WB |
>
> Total: $5 + 4 + 1 = 10$ cycles.
>
> The key trap is I3. While I3 waits in ID, the load is in EX, so the interlock must fire. EX/MEM will next hold the load's **address**, not its data.

> [!question] Problem 4: Fix it without breaking it  
> With forwarding:
>
> 
>
```
I1: lw  r2, 0(r1)
I2: add r3, r2, r5
I3: sw  r7, 4(r1)
I4: lw  r4, 4(r6)
I5: add r8, r4, r3
I6: add r9, r10, r11
```
>
> (a) How many cycles does this take?  
> (b) A classmate moves I4 to just after I1. Is that safe?  
> (c) Find a safe order with no stalls.

> [!check]- Answer & Why  
> **(a)** There are two load-use stalls (I1→I2 and I4→I5), so $6 + 4 + 2 = 12$ cycles.
>
> **(b)** **Not safe.** I4 would pass the store I3. If r6 holds the same value as r1, both use the same memory address, and I4 would load the old contents. The register names alone do not prove the addresses differ.
>
> **(c)** One safe order is **I1, I3, I2, I4, I6, I5**, which takes **10 cycles**.
>
> - The store moves above I2. They share no register that either one writes, and I2 does not touch memory.
> - I6 moves above I5. It is independent of I5.
> - Each load now has one instruction between it and its consumer.
> - The store and the second load keep their original order.

### Novel Transfer Challenge

> [!question] Splitting the slow memory stage  
> A five-stage processor has delays IF 200, ID 150, EX 180, MEM 300 and WB 100 ps, with 20 ps register overhead. A designer splits MEM into **MEM1** and **MEM2**, 150 ps each. Loaded data is ready only at the **end of MEM2**. A new load can still start every cycle.
>
> A straight-line program has 1000 instructions. In 200 places, a load is immediately followed by an instruction that reads its result. No other dependence causes a stall in either design. Both designs have all useful forwarding paths.
>
> (a) How many stalls does each load-use pair need in the six-stage design?  
> (b) Which pipeline registers must now be able to forward an ALU result to EX?  
> (c) Which design runs the program faster, and by how much?

> [!check]- Answer & Why  
> **(a) Two stalls.**
>
> 
>
```
Cycle      1    2    3    4     5     6
load       IF   ID   EX   MEM1  MEM2  WB
consumer        IF   ID   ID    ID    EX
```
>
> The data exists only after cycle 5, so the consumer's EX cannot start before cycle 6. The interlock must check for a matching load in **EX or MEM1**.
>
> **(b)** **EX/MEM1, MEM1/MEM2 and MEM2/WB.** If several match the same register, the youngest producer wins, in that order. As before, check that the instruction writes a register and that the destination is not r0.
>
> **(c)**
>
| Design | Period | Cycles | Time |
| --- | --- | --- | --- |
| Five stages | $300 + 20 = 320$ ps | $1000 + 4 + 200 = 1204$ | 385,280 ps |
| Six stages | $200 + 20 = 220$ ps | $1000 + 5 + 400 = 1405$ | 309,100 ps |
>
> The **six-stage design is about 1.25 times faster**. It needs more cycles, but the shorter period more than makes up for them.
>
> Notice that the new period is set by **IF**, not by the 150 ps memory halves. Splitting MEM further would not shorten the clock. It would only risk adding stalls.
>
> **The transferable method:** find the new clock period, mark when each value is produced and needed, count stalls, then compare cycles × period.
