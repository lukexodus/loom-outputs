## Chapter 6 Synthesis: Control Hazards and Branch Prediction

This chapter has one story. A branch makes fetch guess before the answer is known, and every wrong guess costs cycles. The units give you ways to lose fewer cycles: guess better, resolve earlier, and supply the target sooner. Then you add the costs up into CPI.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Branch enters the pipeline<br/>Fetch must pick the next PC now"] --> B["Fetch needs two things:<br/>DIRECTION (taken or not) and TARGET (where to)"]
    B --> C["Outcome is only known<br/>when the branch is RESOLVED"]
    C --> D["Resolve in EX:<br/>2 younger instructions are in IF and ID"]
    D --> E{"Was the guess right?"}
    E -->|"Wrong"| F["FLUSH: squash wrong-path instructions<br/>They never write registers or memory"]
    F --> G["Penalty = 2 cycles in this pipeline<br/>(more in a deeper pipeline)"]
    E -->|"Right"| H["No flush<br/>Cost 0 if the target is ready,<br/>else 1 cycle waiting for decode"]

    B --> I["DIRECTION guess"]
    I --> I1["Static: fixed rule<br/>not-taken or BTFN"]
    I --> I2["Dynamic: learns from history<br/>1-bit or 2-bit counter"]

    B --> J["TARGET supply:<br/>BTB lookup by PC during fetch"]
    J --> H

    C --> K["Resolve earlier in ID:<br/>penalty drops by 1"]
    K --> K1["Costs: operands needed sooner,<br/>extra stalls and bypass paths,<br/>possibly a longer clock period"]
    K --> G

    G --> L["Add stall events:<br/>load-use bubbles, mispredictions"]
    H --> L
    I1 --> E
    I2 --> E
    L --> M["CPI = 1 + sum of events per instruction x cycles each"]
    M --> N["Time = instructions x CPI x clock period"]
    K1 --> N
```

How to read the map:

- **Top path:** a branch forces a guess, and a wrong guess forces a flush.
- **Middle branches:** a predictor improves the direction guess, and a BTB supplies the target.
- **Bottom path:** CPI and time total up all the costs. Resolving earlier is a trade-off, because it can raise the clock period.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to avoid |
| --- | --- | --- | --- |
| **Taken vs. not-taken branch** (cost) | **Taken:** guess was "not taken" and the branch jumps, so squash the younger instructions in earlier stages. | **Not taken:** fetch kept going in order, so squash nothing. | Charging a penalty to *every* branch. |
| **Branch seen once vs. loop branch** | **Single branch:** charge once. | **Loop branch:** charge on *each* taken pass. | Charging a loop's branch once even though it is taken many times. |
| **Predict not-taken vs. BTFN** | **Not-taken:** simplest rule, needs no information, and a right guess costs 0. Fine for forward "skip" branches. | **BTFN:** read the offset's sign bit and guess taken for backward (loop) branches. | Using not-taken on a loop, which loses almost as much as stalling (18 vs. 20 cycles on 10 iterations). |
| **Static vs. dynamic prediction** | **Static:** fixed rule that never changes. | **Dynamic:** a counter learns from history. | Assuming dynamic always wins. It can lose to a static rule on some patterns. |
| **1-bit vs. 2-bit counter** | **1-bit:** remembers only the latest outcome, so one surprise flips the guess. | **2-bit:** moves one step per outcome and its high bit is the guess, so one surprise from a strong state doesn't flip it. | Flipping ST straight to a not-taken guess after one N. Also updating before guessing. |
| **Direction vs. target** | **Direction** comes from the predictor (taken or not). | **Target** comes from the BTB (the address). | Thinking a right "taken" guess is free without a BTB. Without it the target isn't known until decode, so it costs 1 cycle. |
| **Resolve in EX vs. resolve in ID** | **EX:** penalty 2 per taken branch, with fewer operand-timing problems. | **ID:** penalty 1, but operands are needed a stage sooner, so there are extra stalls and bypass paths. | Assuming fewer cycles means less time. A longer ID stage can raise the clock period. |
| **Misprediction rate vs. mispredictions per instruction** | **Rate** = mispredicted ÷ *branches*. | **Per instruction** = mispredicted ÷ *all instructions*, which is what CPI needs once multiplied by the penalty. | Mixing the two denominators. |
| **Flush vs. "rollback"** | **Flush:** the wrong-path instructions were *squashed* and never wrote anything. | **Rollback** would undo a write that already happened, which does not occur here. | Drawing a squashed instruction continuing into MEM or WB, or saying a flush "rolls back" a write. |

### Interleaved Practice Set

Unless stated otherwise, assume the five-stage pipeline from this chapter: branches resolve in EX, the taken-branch penalty is 2 cycles, and there are no other stalls.

> [!question]  
> **Problem 1: A ten-iteration loop under three rules.**  
> A loop runs 10 times. Its closing branch is *taken* on iterations 1 to 9 and *not taken* on iteration 10. Ignoring every other instruction, how many cycles are lost to this one branch under each rule?  
> (a) always stall 2 cycles on every execution  
> (b) predict not-taken  
> (c) BTFN with no BTB (a right "taken" guess costs 1, a wrong guess costs 2)  
> (d) BTFN with a BTB that holds this branch's target from the start

> [!check]- Answer & Why  
> **(a) 20, (b) 18, (c) 11, (d) 2.**
>
> - **(a)** The branch runs 10 times, 2 cycles each, so 20.
> - **(b)** Predict not-taken is wrong on the 9 taken passes (9 × 2 = 18). The final pass is correctly not-taken and costs 0. This is why not-taken barely beats stalling on a loop.
> - **(c)** The branch goes backward, so BTFN guesses taken. On passes 1 to 9 the guess is right, but the target isn't known until decode, so each costs 1 (9 × 1 = 9). On pass 10 the guess is wrong and costs 2. Total 9 + 2 = 11.
> - **(d)** With the target already in the BTB, the nine right "taken" guesses cost 0. Only the wrong guess on the last pass costs 2.
>
> Trap avoided: charging the loop's branch once, or charging the correctly predicted last pass.

> [!question]  
> **Problem 2: A counter trace that becomes a CPI.**  
> A stretch of code has **30 instructions**, including **6 executions of one branch** with outcomes **T, T, N, T, T, N**, and **3 load-use stalls** of 1 cycle each. A BTB supplies the target, so a correct guess costs 0 and a misprediction costs 2.  
> Compare a **1-bit predictor starting at N** with a **2-bit counter starting at WN** (states SN, WN, WT, ST). Find the misprediction count and the CPI for each.

> [!check]- Answer & Why  
> Write the **starting state first**, then for each row read the state, guess, compare, and only then update.
>
> **1-bit (start N):**
>
| # | State | Guess | Actual | Result | New state |
| --- | --- | --- | --- | --- | --- |
| 1 | N | N | T | miss | T |
| 2 | T | T | T | hit | T |
| 3 | T | T | N | miss | N |
| 4 | N | N | T | miss | T |
| 5 | T | T | T | hit | T |
| 6 | T | T | N | miss | N |
>
> 4 misses.
>
> **2-bit (start WN):**
>
| # | State | Guess | Actual | Result | New state |
| --- | --- | --- | --- | --- | --- |
| 1 | WN | N | T | miss | WT |
| 2 | WT | T | T | hit | ST |
| 3 | ST | T | N | miss | WT |
| 4 | WT | T | T | hit | ST |
| 5 | ST | T | T | hit | ST |
| 6 | ST | T | N | miss | WT |
>
> 3 misses.
>
> **CPI**
>
> - **2-bit:** stall cycles = 3 (load-use) + 3 × 2 (flushes) = 9, so CPI = 1 + 9/30 = **1.30**.
> - **1-bit:** stall cycles = 3 + 4 × 2 = 11, so CPI = 1 + 11/30 ≈ **1.37**.
>
> The 2-bit counter wins here because one N from ST only weakens the guess. It does not flip it. Don't generalize this to "2-bit always wins", since other outcome patterns can favor 1-bit or a static rule.

> [!question]  
> **Problem 3: Counting total cycles, then moving resolution to ID.**  
> A program completes **8 instructions**, 5 of them branches. **3 of the branches are taken.** The pipeline guesses not-taken and resolves in EX.  
> (a) How many total cycles does it take?  
> (b) Now resolve branches in ID (penalty 1). Assume exactly one of the taken branches uses the result of the instruction right before it, costing 1 extra stall. How many cycles now?  
> (c) Does (b) prove the machine is faster?

> [!check]- Answer & Why  
> **(a)** Total = completed instructions + 4 + 2 × taken branches = 8 + 4 + 2 × 3 = **18** cycles. Only the 3 taken branches pay. The 2 not-taken branches cost nothing, and squashed instructions are not counted as completed.
>
> **(b)** Penalty is now 1 per taken branch: 8 + 4 + 1 × 3 = 15. Add the dependency stall: **16** cycles.
>
> **(c)** No. Fewer *cycles* doesn't guarantee less *time*. Time = cycles × clock period, and doing the compare and target computation in ID can lengthen that stage and raise the period on every cycle. You would also need the extra bypass paths into ID.
>
> Traps avoided: charging all 5 branches (that would give 8 + 4 + 10 = 22), and treating earlier resolution as free.

> [!question]  
> **Problem 4: Same accuracy, deeper pipeline.**  
> A program has **100 instructions**, **20 branches**, **4 mispredicted**, and **15 load-use stalls** (1 cycle each).  
> (a) What is the misprediction rate?  
> (b) What is the CPI with a 2-cycle misprediction penalty?  
> (c) The same program runs on a deeper pipeline where a misprediction costs 5 cycles, with the same predictor accuracy. What is the CPI?  
> (d) The BTB row for one of the *correctly guessed* taken branches is stale (it holds an old target). What happens to that branch?

> [!check]- Answer & Why  
> **(a)** Misprediction rate = mispredicted ÷ *branches* = 4 ÷ 20 = **20%**. (Mispredictions per *instruction* would be 4 ÷ 100 = 0.04, a different number.)
>
> **(b)** Stalls = 15 + 4 × 2 = 23 cycles, so CPI = 1 + 23/100 = **1.23**.
>
> **(c)** Stalls = 15 + 4 × 5 = 35, so CPI = **1.35**. The same accuracy costs more because more wrong-path instructions are in flight when the flush happens.
>
> **(d)** A stale or absent BTB row still costs a flush. The direction guess may be right, but fetch went to the wrong address, so the branch is effectively a misprediction.
>
> This additive model assumes in-order, one-at-a-time issue and stalls that don't overlap. Wide or out-of-order machines overlap stalls, so the sums would not hold.

### Novel Transfer Challenge

> [!question]  
> A new teaching processor has a **six-stage pipeline: IF, ID, EX1, EX2, MEM, WB**. Branches **resolve in EX2** (the fourth stage). It has no other stalls. A loop body has **5 instructions**, the last being the closing branch. The loop runs **6 iterations**, so the branch is taken 5 times and not taken once (outcomes T, T, T, T, T, N).  
> (a) Under predict-not-taken, how many total cycles does the loop take?  
> (b) With a BTB (right guesses cost 0) and a **2-bit counter starting at ST**, how many total cycles?  
> (c) If the loop is re-entered many times, how many mispredictions per run does a 2-bit counter have in the steady state, versus a 1-bit predictor? (Each run ends with an N.)

> [!check]- Answer & Why  
> **Step 1: new penalty.** A taken branch squashes every younger instruction in the stages *before* the resolving stage. Here those are IF, ID, and EX1, so the penalty is **3 cycles**. Fill time is (number of stages − 1) = 5. The general formula becomes  
> total cycles = completed instructions + 5 + 3 × taken branches.
>
> **(a)** Completed instructions = 5 × 6 = 30. Taken branches = 5. Total = 30 + 5 + 3 × 5 = **50** cycles. The final not-taken pass costs nothing.
>
> **(b)** Starting at ST, the counter guesses taken for outcomes 1 to 5, and all are right (it stays at ST). On outcome 6 it guesses taken but the branch is not taken, so one misprediction costs 3. Total = 30 + 5 + 3 = **38** cycles.
>
> **(c)** **2-bit: 1 misprediction per run.** After the final N it sits at WT. On the next run it still guesses taken, the first branch is taken (hit), and the counter returns to ST. Only the loop exit mispredicts.  
> **1-bit: 2 mispredictions per run.** After the final N it stores N, so the first branch of the next run is guessed not-taken (miss), and the exit mispredicts again.
>
> Synthesis check: this uses the flush rule (penalty depends on the resolving stage), the BTB (right "taken" guesses cost 0), and the counter trace (read, guess, compare, then update). The predictor never knows the loop bound, so the exit miss is unavoidable here.
