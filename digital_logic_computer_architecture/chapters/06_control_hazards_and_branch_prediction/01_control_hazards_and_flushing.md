## Control Hazards and Flushing

### Advance Organizer

**Goal.** Given the stage where a branch is decided, you will mark which instructions get thrown away and count the lost cycles.

**Refresher (ch05.it05).** A load-use hazard occurs when an instruction needs a value from the load directly ahead of it, so the hardware freezes it for one cycle and inserts a **bubble** (an empty slot that changes nothing).

**When this procedure applies.** Use it whenever a pipelined processor meets a **branch**, an instruction that chooses which instruction runs next.

| Term | Plain meaning |
| --- | --- |
| `bne a, b, T` | "Branch if not equal": if registers `a` and `b` differ, continue at address `T` |
| **Taken** | The branch goes to `T` |
| **Not taken** | Execution continues at the next address, PC + 4 |
| **Target** | The address `T` |
| **Older / younger** | Earlier / later in program order |
| **Branch resolution stage** | The pipeline stage where the hardware learns whether the branch is taken and acts on it |
| **Wrong-path instruction** | A younger instruction that was fetched but should not run |
| **Flush** (or squash) | Turning a wrong-path instruction into a bubble |
| **Branch penalty** | The number of cycles lost because of the branch |

In this unit's pipeline (IF, ID, EX, MEM, WB), the **branch resolution stage is EX**. Until then, fetch simply keeps going at PC + 4.

Other notation: `add x3, x4, x5` means x3 = x4 + x5, `addi` adds a constant, `lw` loads a word from memory, `sw` stores a word to memory, and register `x0` always reads 0.

> [!question] Entry Prediction  
> The `bne` below is taken. The pipeline has **no** flushing hardware. Which later instructions have entered the pipeline by the time `bne` is in EX, and what could go wrong?
>
> 
>
```text
0x00  addi x1, x1, -1        # x1 starts at 5
0x04  bne  x1, x0, 0x14      # go to 0x14 if x1 is not 0
0x08  sub  x4, x5, x6
0x0C  sw   x4, 0(x7)
0x10  and  x2, x2, x3
0x14  add  x8, x9, x10
```

> [!check]- Answer & Why  
> `sub` (in ID) and `sw` (in IF) have entered. Fetch adds 4 to the PC each cycle, and the branch has not yet said otherwise. With nothing to stop them, `sub` would overwrite `x4` and `sw` would overwrite a memory word, although the program says to skip both.

### Conceptual Why + Worked Example

#### Why the outcome arrives late

To decide a `bne`, the hardware must:

1. **IF:** read the instruction from memory. At the start of this stage it has only an address.
2. **ID:** work out that it is a branch and read the two registers.
3. **EX:** subtract the registers and check the zero flag (1 when the result is 0).

The decision is a small piece of Boolean logic:

$$
\text{Taken} = \text{Branch} \cdot \overline{\text{Zero}}
$$

`Branch` is the control signal meaning "this is a `bne`". When `Taken` is 1, the next-PC multiplexer selects the target, as in your single-cycle branch datapath.

Meanwhile, one new instruction has been fetched in each cycle. Two younger instructions are therefore already inside.

#### What a flush does

At the clock edge that ends the branch's EX cycle, the hardware does three things together:

```mermaid
flowchart TD
    A["bne in EX: registers differ, so Taken = 1"] --> B["PC is loaded with the target address"]
    A --> C["IF/ID gets a bubble: instruction in IF is squashed"]
    A --> D["ID/EX gets a bubble: instruction in ID is squashed"]
    A --> E["bne itself moves on to MEM as normal"]
```

A bubble has its write controls off (`RegWrite = 0`, `MemWrite = 0`) and `Branch = 0`. It still travels down the pipeline, but it cannot change a register, change memory or redirect the PC.

#### Worked trace

Use the program from the prediction, with `x1 = 5`.

**Step 1: Locate the branch's EX cycle.** `bne` is fetched in cycle 2, so it is in ID in cycle 3 and EX in **cycle 4**.

**Step 2: Decide the outcome.** `addi` produces x1 = 4. That value has not been written back yet, so the EX/MEM bypass forwards it to `bne`. Since 4 ≠ 0, the branch is taken.

**Step 3: Find the younger instructions in earlier stages.** In cycle 4, `sub` is in ID and `sw` is in IF. Both are wrong-path.

**Step 4: Squash them and redirect.** Both become bubbles at the end of cycle 4. The target `add x8` is fetched in cycle 5.

**Step 5: Count.** Two instruction slots produce nothing, so the penalty is 2 cycles.

In the chart, `--` marks a bubble.

| Instruction | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `addi x1` | IF | ID | EX | MEM | WB |  |  |  |  |
| `bne` |  | IF | ID | **EX** | MEM | WB |  |  |  |
| `sub` (wrong path) |  |  | IF | ID | -- | -- | -- |  |  |
| `sw` (wrong path) |  |  |  | IF | -- | -- | -- | -- |  |
| `add x8` (target) |  |  |  |  | IF | ID | EX | MEM | WB |

**Check the count.** Three instructions really complete. Without lost cycles they would need 3 + 4 = 7 cycles. They take 9, and 9 − 7 = 2.

**Why this is safe.** `sub` only reached ID, where registers are read but not written. `sw` only reached IF. Registers are written in WB and data memory in MEM, and neither instruction got that far.

`and x2` at 0x10 was never fetched, so there is nothing to squash for it.

### Faded Example

Initial values: `x3 = 2`, `x4 = 3`, `x5 = 9`.

```text
0x20  add  x2, x3, x4
0x24  bne  x2, x5, 0x40
0x28  lw   x6, 0(x7)
0x2C  bne  x8, x9, 0x60
0x30  sw   x6, 4(x7)
 ...
0x40  or   x10, x11, x12
```

> [!question] Fill the missing steps  
> **Step 1 (done).** The first `bne` is fetched in cycle 2, so it is in EX in cycle 4.
>
> **Step 2.** x2 = ____, so the branch is ____.
>
> **Step 3.** In cycle 4, ____ is in ID and ____ is in IF.
>
> **Step 4.** The target is fetched in cycle ____.
>
> **Step 5.** The penalty is ____ cycles.
>
> Also: can the second `bne` at 0x2C send the PC to 0x60?

> [!check]- Answer & Why  
> **Step 2.** x2 = 2 + 3 = 5, forwarded from `add`. Since 5 ≠ 9, the branch is **taken**.
>
> **Step 3.** `lw` is in ID and the second `bne` is in IF, because they are the two instructions fetched after the first branch.
>
> **Step 4.** **Cycle 5**, right after the branch's EX cycle.
>
> **Step 5.** **2 cycles**, one per squashed instruction.
>
> **Second branch.** No. It is squashed while still in IF, so it never reaches EX, the only place where it could redirect the PC. The `sw` at 0x30 is never fetched.
>
| Instruction | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `add` | IF | ID | EX | MEM | WB |  |  |  |  |
| `bne` (first) |  | IF | ID | EX | MEM | WB |  |  |  |
| `lw` |  |  | IF | ID | -- | -- | -- |  |  |
| `bne` (second) |  |  |  | IF | -- | -- | -- | -- |  |
| `or` |  |  |  |  | IF | ID | EX | MEM | WB |

### Boundary Conditions & Failure Modes

#### Misconception 1: "The outcome is known when the branch is fetched"

It is not. During IF, the registers have not been read or compared. You may see the answer by reading the code with the values in your head, but the hardware learns it only in EX. That gap is why wrong-path instructions get in.

#### Misconception 2: "A flush undoes the wrong-path instructions' memory writes"

A flush **undoes nothing**. It stops a write **before it happens**. Once `sw` has written memory in MEM, this hardware keeps no copy of the old value and cannot restore it.

So flushing is safe only if every squashed instruction has not yet changed registers or memory.

#### When the situation changes

| Situation | What happens |
| --- | --- |
| Branch not taken | The PC + 4 instructions are correct: no flush, 0 lost cycles |
| Instructions older than the branch | Never flushed; the program requires them to finish |
| Branch resolves in MEM instead of EX | Instructions in EX, ID and IF are squashed: 3 cycles. Still safe, since none has performed its MEM or WB |
| Branch resolves in WB | **Unsafe with flushing alone:** the first younger instruction is already in MEM, so a store would have written memory |
| Taken target is PC + 8 | This hardware still squashes both younger instructions, then fetches the one at PC + 8 again |

> [!question] Quick Check  
> A branch resolves in MEM. The first instruction after it is `sw`. When the branch is found to be taken, has that `sw` changed memory?

> [!check]- Answer & Why  
> No. While the branch is in MEM, the `sw` directly behind it is in EX. It would write memory only in the following cycle, and the flush turns it into a bubble first.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: a loop  
> Use the five-stage pipeline with branches resolved in EX. Assume forwarding is complete and the program ends after 0x14.
>
> 
>
```text
0x00  addi x1, x0, 3
0x04  add  x2, x2, x1        # loop starts here
0x08  addi x1, x1, -1
0x0C  bne  x1, x0, 0x04
0x10  sw   x2, 0(x3)
0x14  add  x4, x4, x4
```
>
> (a) How many times is `bne` taken?  
> (b) How many cycles are lost to flushing?  
> (c) How many times does `sw` write memory?  
> (d) How many cycles does the whole program take?

> [!check]- Answer & Why  
> **(a) 2 times.** After each pass x1 is 2, then 1, then 0. The third `bne` is not taken.
>
> **(b) 4 cycles.** Each taken branch squashes `sw` and `add x4`: 2 × 2 = 4.
>
> **(c) Once.** `sw` is fetched three times, but the first two copies are squashed in IF or ID, before MEM. Only the copy fetched after the final, not-taken branch writes.
>
> **(d) 20 cycles.** Completed instructions: 1 + (3 × 3) + 2 = 12. Filling the pipeline adds 4 and flushing adds 4, giving 12 + 4 + 4 = 20.

> [!question] Problem 2: transfer to new hardware  
> A processor has six stages: IF, ID, RR, EX, MEM, WB. RR is a separate register-read stage. Branches resolve in EX. Registers are written in WB and memory in MEM.
>
> (a) How many instructions does a taken branch squash?  
> (b) A designer adds a `push` instruction that updates the stack pointer register (which tracks the top of a region of memory used as a stack) during **ID**. Is flushing still enough?

> [!check]- Answer & Why  
> **(a) 3.** The instructions in IF, ID and RR are younger than the branch in EX. The penalty is 3 cycles, and all three are safe to squash under the stated write stages.
>
> **(b) No.** A wrong-path `push` can be in ID or RR when the branch is in EX. By then it has already changed the stack pointer, and turning the rest of it into a bubble does not restore the old value. The design would need to delay that update or add a way to restore it.

### Retention Anchors

**Decision triggers**

- See a branch: first ask **which stage resolves it**.
- Taken: squash every younger instruction in the stages before that one.
- Not taken: squash nothing in this pipeline.

**Invariants**

- With resolution in EX, each taken branch costs **2 cycles**.
- Older instructions and the branch itself continue.
- Squashed instructions never write registers or memory.

For this five-stage pipeline with no other stalls:

$$
\text{total cycles} = \text{completed instructions} + 4 + 2 \times \text{taken branches}
$$

**Error traps**

- Counting a penalty for every branch instead of only taken ones.
- Charging a loop's branch once, even though it is taken many times.
- Drawing a squashed instruction continuing into MEM or WB as real work.
- Saying a flush "rolls back" a write.

**Related Topics:** next-PC multiplexer and branch targets (ch04.it04), pipeline diagrams (ch05.it02), forwarding and interlocks (Chapter 5).

**Next Steps:** The next unit asks how a processor can lose fewer cycles than the two counted here.
