## Static Prediction and Earlier Resolution

### Advance Organizer

**Where you are.** In the last unit (*Control Hazards and Flushing*), you saw that a branch's outcome is not known until it reaches the EX stage. The pipeline keeps fetching in address order in the meantime. If the branch turns out to be taken, the two instructions fetched behind it are on the **wrong path** (instructions that should never have run), and they are flushed into bubbles. That cost 2 cycles.

**The problem this unit solves.** Two cycles per branch is expensive, and loops end in a branch every iteration. There are two separate ways to lose fewer cycles:

1. **Guess better before the answer exists.** A **static prediction** is a guess made by a fixed rule that never changes based on what the program did earlier. You will meet two rules: *predict not-taken* and *backward-taken, forward-not-taken*.
2. **Learn the answer sooner.** Move the register comparison from EX to ID, so the outcome is known a stage earlier. This also has a cost, which is the second half of the unit.

**Conventions used here (stated so nothing is hidden).** The pipeline has five stages (IF, ID, EX, MEM, WB). Unless said otherwise, the branch is resolved in EX ("design A"). A branch is *taken* when it jumps to its target and *not taken* when execution continues with the next instruction. Costs are counted as **cycles lost**, meaning how many cycles later the correct next instruction is fetched than it would have been with no branch trouble. Fill and drain cycles at the loop's edges are the same for every policy, so they are ignored.

> [!question] Entry Prediction  
> A loop runs 10 iterations. Its closing branch is taken 9 times and not taken once, on the last pass. From last unit, a taken branch that was fetched past sequentially costs 2 cycles. A *stall-on-every-branch* policy (freeze fetching until each branch resolves) also costs 2 cycles per branch, taken or not.
>
> Commit to numbers: how many cycles does the loop lose under (a) stall-on-every-branch, and (b) the policy "always keep fetching in order and flush if wrong"? How much better do you expect (b) to be?
>
> > [!check]- Answer & Why  
> > (a) $10 \times 2 = 20$ cycles. (b) $9 \times 2 + 1 \times 0 = 18$ cycles. The "keep fetching in order" guess is wrong on exactly the 9 taken passes, so it saves only 2 cycles out of 20. Most people expect a large win. The reason there isn't one is that the closing branch of a loop is mostly taken, so a guess of "not taken" is mostly wrong.

### Concrete-to-Abstract Model

**Concrete case.** Here is the loop, written for the same load/store register machine as earlier chapters. `r1` walks through a 10-word array (4 bytes per element), `r4` holds the end address, which is $\text{base} + 10 \times 4$.

```text
loop:  lw    r2, 0(r1)      # 1: load element
       addi  r5, r5, 1      # 2: count elements (independent of the rest)
       add   r3, r3, r2     # 3: running sum (lw result is 2 instructions back)
       addi  r1, r1, 4      # 4: step pointer to next element
       bne   r1, r4, loop   # 5: jump back unless r1 equals the end address
after: sw    r3, 0(r6)      # runs once, after the loop
```

Here is one taken pass of `bne` under **predict not-taken**, which means fetching the next instruction in address order as if the branch were not there. `✗` marks a wrong-path instruction replaced by a bubble at the end of cycle 3, when the branch resolves in EX.

| Cycle | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| `bne` | IF | ID | EX | MEM | WB |  |
| `sw` (wrong path) |  | IF | ID | ✗ |  |  |
| instruction after `sw` (wrong path) |  |  | IF | ✗ |  |  |
| `lw` (loop top, correct) |  |  |  | IF | ID | EX |

Without branch trouble, `lw` would be fetched in cycle 2. It is fetched in cycle 4, so **2 cycles are lost**.

Notice what the wrong-path instructions did. They reached only IF and ID. Neither one wrote a register (that happens in WB) or memory (that happens in MEM).

### Structure: where each guess costs cycles

The next diagram shows the second static rule. Branch offsets are signed numbers, and the top bit has negative weight. A **backward branch** has a negative offset, so its target address is lower than its own address. This is the shape of a loop-closing branch. A **forward branch** has a non-negative offset and jumps ahead, which is the shape of an "if" that skips some code. The rule **backward-taken, forward-not-taken** (BTFN) guesses taken for backward branches and not taken for forward ones. It reads only the offset's sign bit, which is already in the instruction.

```mermaid
flowchart TD
  A["Cycle 2: branch is in ID and decoded"] --> B{"Offset sign bit"}
  B -->|"1: backward"| C["Guess taken: redirect fetch to the target next cycle"]
  B -->|"0: forward"| D["Guess not-taken: keep fetching in order"]
  C --> E["Cycle 3: branch in EX compares registers"]
  D --> E
  E --> F{"Guess matches actual outcome?"}
  F -->|"yes"| G["Right guess: lost 1 if taken, 0 if not taken"]
  F -->|"no"| H["Flush wrong-path instructions: lost 2 in total"]
```

**Why does a correct "taken" guess still cost 1 cycle?** In cycle 2, the fetch stage fetches the next instruction in order. The hardware cannot yet know that the instruction in ID is a branch. It learns that, and computes the target address with an adder in ID, only at the end of cycle 2. The earliest it can fetch the target is cycle 3. This extra adder in ID is an assumption of design A with BTFN.

**Cost table for design A (cycles lost per branch):**

| Policy | Branch taken | Branch not taken |
| --- | --- | --- |
| Stall every branch | 2 | 2 |
| Predict not-taken | 2 | 0 |
| Guess taken (backward) | 1 | 2 |
| Guess not-taken (forward) | 2 | 0 |

> **Invariant.** A wrong guess costs *(the stage where the true next address becomes known) − 1* cycles, which is 2 when resolving in EX. A right guess costs 0 if it needs nothing beyond fetching in order. It costs 1 if it needs the target address, because that exists only after ID.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: the ten-iteration loop, all policies

Step by step, with the reason for each line:

| Policy | Calculation | Cycles lost |
| --- | --- | --- |
| Stall every branch | 10 branches × 2 (cost does not depend on outcome) | **20** |
| Predict not-taken | 9 taken × 2 + 1 not-taken × 0 | **18** |
| BTFN (`bne` is backward, so guess taken) | 9 taken × 1 + 1 not-taken × 2 | **11** |

BTFN wins here. Its 9 right guesses each cost 1, and its single wrong guess is the loop exit.

> [!warning] Misconception: "Predict not-taken is free for a loop-closing branch"  
> It would be free only if the branch were mostly *not* taken. The table shows 18 cycles lost, within 2 cycles of stalling. A "free" policy is one whose guesses are usually right, and a loop-closing branch makes this guess wrong on every pass but the last. The rule that costs nothing in general (keep fetching in order) is the wrong rule for this particular branch.

#### Misconception repair: "A wrong guess corrupts the program's result"

Look back at the timeline. When `bne` resolves in EX, the two wrong-path instructions sit in IF and ID. Registers change only at WB and memory only at MEM, so neither wrong-path instruction has changed any state. The flush turns them into bubbles, and the program continues exactly as if they had never been fetched. **A wrong guess costs time, never correctness.**

The safety depends on a condition. Resolution must happen before any wrong-path instruction reaches a state-changing stage. A pipeline that resolved branches so late that a wrong-path `sw` had already reached MEM would need extra protection.

#### Worked example 2: resolving in ID, and what it costs (design B)

Move the comparison into ID. Registers are read in ID anyway, so add a comparator there. Equality is just 32 XORs (each flags a differing bit pair) combined by a NOR-style reduction. Keep the target adder in ID too. At the end of cycle 2, both the outcome and the target are known, so no guess is needed.

- **Taken:** the instruction fetched in cycle 2 was wrong, so $1$ cycle is lost.
- **Not taken:** fetching in order was right, so $0$ cycles are lost.

This is cheaper than design A's 2-cycle penalty. But the branch now needs its operands **one stage earlier**, and the forwarding built for EX inputs does not reach ID. Trace `addi r1` directly followed by `bne r1, r4`:

| Cycle | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `addi r1` | IF | ID | EX | MEM | WB |  |  |
| `bne` |  | IF | ID (r1 not ready) | ID (compare, forwarded) | EX | MEM | WB |
| `sw` (wrong path) |  |  | IF | IF (held) | ✗ |  |  |
| `lw` (loop top) |  |  |  |  | IF | ID | EX |

`addi` produces `r1` at the end of cycle 3, but `bne` needs it *during* cycle 3. So `bne` repeats ID for one cycle (a **stall**) and takes `r1` from the EX/MEM pipeline register through a **new bypass path into the ID comparator**. `lw` is fetched in cycle 5 instead of 3, so 2 cycles are lost: 1 stall and 1 redirect.

**Extra stalls for a branch that compares in ID, by dependence distance:**

| Producer of the compared register | Distance 1 | Distance 2 | Distance 3 |
| --- | --- | --- | --- |
| ALU instruction (ID compare) | 1 stall | 0 | 0 |
| `lw` (ID compare) | 2 stalls | 1 stall | 0 |
| ALU, for comparison: EX compare (design A) | 0 | 0 | 0 |
| `lw`, for comparison: EX compare (design A) | 1 (load-use) | 0 | 0 |

Distance 3 and above needs a MEM/WB bypass into ID. ID resolution costs about **one extra stall cycle in every dependent case**, plus two new bypass paths.

Our loop has `addi r1` adjacent to `bne` in all 10 iterations: $10 \times 1 + 9 \times 1 = 19$ cycles lost. That is **worse** than BTFN's 11 in design A.

> [!question] Faded step 1: a loop with two branches  
> Design A, 10 iterations. The loop body from before gains a forward branch, `beq r2, r0, skip`, that jumps over the `add` when the loaded element is zero. Assume an independent instruction sits between the `lw` and the `beq`, so there is no data stall. The `beq` is taken in 4 of the 10 iterations. The closing `bne` behaves as before. That is 20 branches in total. The stall row is done for you. Fill in predict not-taken and BTFN.
>
| Policy | Forward `beq` (10×) | Closing `bne` (10×) | Total |
| --- | --- | --- | --- |
| Stall every branch | 10 × 2 = 20 | 10 × 2 = 20 | 40 |
| Predict not-taken | ? | ? | ? |
| BTFN | ? | ? | ? |
>
> > [!check]- Answer & Why  
> > **Predict not-taken:** forward `beq` is wrong only when taken: $4 \times 2 = 8$. Closing `bne` is $9 \times 2 = 18$. Total **26**.  
> > **BTFN:** the forward `beq` is guessed not-taken, which is the same guess as above, so $8$. The closing `bne` is guessed taken: $9 \times 1 + 1 \times 2 = 11$. Total **19**.  
> > BTFN's whole advantage over predict not-taken (26 − 19 = 7) comes from the backward branch. The rules agree on forward branches.

> [!question] Faded step 2: is ID resolution worth it in time?  
> Back to the single-branch loop (50 instruction-cycles of work, fill/drain ignored). Reorder the loop so `addi r1, r1, 4` is the *second* instruction. It is then 3 back from `bne`, giving design B **0** data stalls. Design A with BTFN has a clock period of 1.00 ns. Design B's longer ID stage (register read, bypass mux, comparator, and target adder in one stage) forces a period of 1.10 ns. These numbers are invented for illustration. Compute total time, using $T = \text{cycles} \times \text{period}$, for both.
>
> > [!check]- Answer & Why  
> > Design A, BTFN: $(50 + 11) \times 1.00 = 61$ ns.  
> > Design B, reordered: lost cycles are $9 \times 1 = 9$, so $(50 + 9) \times 1.10 = 64.9$ ns.  
> > Design B loses despite using fewer cycles. This echoes the lesson of *Clock Period, CPI, and the Cost of One Long Cycle*: one slow stage sets the period for **every** cycle. Design B breaks even only if its period grows by less than about $61/59 \approx 1.034$, or 3.4%.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> In your own words, explain (a) why a wrong static guess in design A never changes the registers or memory, and (b) what single property of the pipeline this depends on.
>
> > [!check]- Answer & Why  
> > (a) When the branch resolves in EX, the wrong-path instructions occupy only IF and ID. Registers are written in WB and memory in MEM, so these instructions have changed nothing. The flush converts them to bubbles. (b) It depends on the branch resolving **before any wrong-path instruction reaches a state-changing stage** (MEM for stores, WB for register writes). If resolution came late enough that a wrong-path store reached MEM, the damage would be done before the flush.

> [!question] Exit Check 2: novel application  
> A search loop runs 8 iterations with no match found. It has two branches per iteration. The forward early-exit `beq r2, r6, found` is never taken. The backward closing `bne` is taken 7 times and not taken once. The `lw` that loads `r2` sits immediately before the `beq`.
>
> (a) In design A, how many cycles are lost to branches under stall-every-branch, predict not-taken, and BTFN? Ignore the `lw`-to-`beq` data stall for this part.  
> (b) In design B, how many stall cycles does the `lw`-to-`beq` adjacency cost per iteration, compared with design A? Over 8 iterations, does design B's saving on the closing branch cover it?
>
> > [!check]- Answer & Why  
> > (a) **Stall:** $16 \times 2 = 32$. **Predict not-taken:** forward $8 \times 0 = 0$, backward $7 \times 2 = 14$, total **14**. **BTFN:** forward guessed not-taken and right, so $0$. Backward $7 \times 1 + 1 \times 2 = 9$. Total **9**.  
> > (b) A `lw` adjacent to a branch that compares in ID costs **2** stalls, versus **1** (an ordinary load-use stall) in design A. That is 1 extra cycle per iteration, so 8 extra over the loop. Design B's saving is on the closing branch: $9$ (design A, BTFN) versus $7 \times 1 = 7$ (design B), a gain of 2. The net result is design B **6 cycles worse** (8 lost, 2 gained), before even counting a possibly longer clock period.

### Retention Anchors

**Core primitives**

- **Static prediction:** a fixed guess rule, never changing with program history.
- **Predict not-taken:** keep fetching in order. It needs no extra information, so a right guess costs 0.
- **Backward-taken, forward-not-taken (BTFN):** read the offset's sign bit and guess taken for backward (loop-closing) branches and not taken for forward (skip) branches.
- **Resolving in ID:** compare registers and compute the target in ID, so the outcome is known one stage earlier.

**Causal edges**

- Wrong-path instructions reach only IF and ID before the flush, so a wrong guess costs time and never changes results.
- A taken guess needs the target address, which exists only after the instruction is decoded, so a right "taken" guess costs 1 cycle, not 0.
- Loop-closing branches are taken on all but the last pass, so predict not-taken loses nearly as much as stalling (18 versus 20 cycles on a ten-iteration loop), while BTFN loses 11.
- Comparing in ID shortens the penalty by 1 cycle but needs operands one stage earlier, adding a stall in each dependent case plus new bypass paths into ID.
- A longer ID stage can raise the clock period for every cycle, so fewer cycles lost does not guarantee less time.

**Boundary conditions**

- Guessing taken helps only if the target is available early. If the target were computed in EX, a taken guess would arrive no sooner than resolution itself.
- BTFN's results depend on the branch mix. A forward branch taken 9 times in 10 is guessed wrong 9 times in 10, and no fixed rule can adapt to that.
- A comparator in ID handles equality cheaply. Magnitude compares need a subtraction, which is slower.
- Safe flushing assumes branches resolve before any wrong-path instruction reaches MEM or WB.

**Next unit:** *Dynamic Prediction with 1-Bit and 2-Bit Counters* lets the guess change based on what each branch did before, which addresses the "fixed rule cannot adapt" boundary above.
