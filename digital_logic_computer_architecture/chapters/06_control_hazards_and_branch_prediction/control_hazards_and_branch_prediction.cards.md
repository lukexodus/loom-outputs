---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Flushing] In a five-stage pipeline that keeps fetching in order and resolves branches in EX, why does a taken branch cost exactly 2 cycles?
A: Two younger wrong-path instructions, one in IF and one in ID, must be squashed.
Extra: The penalty follows from how many stages fetch ahead of the resolving stage.

---

Q: [Ch6 / Flushing] Why does a flush after a taken branch in a five-stage, EX-resolving pipeline need no register or memory rollback?
A: The squashed instructions are only in IF and ID, so none has written anything.
Extra: Registers are written in WB and memory in MEM, and wrong-path work never reaches either.

---

Q: [Ch6 / Flushing] A branch resolves taken in EX. What happens to the instructions older than the branch?
A: They continue and complete normally.
Extra: Only instructions younger than the branch are on the wrong path.

---

Q: [Ch6 / Cycle Count] A five-stage pipeline resolves branches in EX, fetches in order, and has no other stalls. It completes 30 instructions, including 8 branches of which 5 are taken. How many total cycles?
A: 30 + 4 + (2 × 5) = 44 cycles.
Extra: The 4 is pipeline fill, and the 3 not-taken branches cost nothing.

---

Q: [Ch6 / Predict Not-Taken vs Stalling] Why does predict not-taken save very little over stalling on a long-running loop's closing branch?
A: That branch is taken on every pass except the last, so the guess is almost always wrong.
Extra: With EX resolution over ten iterations, the loss is 18 cycles versus 20 for stalling.

---

Q: [Ch6 / BTFN] What instruction information lets backward-taken, forward-not-taken guess a direction without any history?
A: The sign of the branch offset: negative means guess taken, positive means guess not taken.
Extra: Backward branches usually close loops, so they are usually taken.

---

Q: [Ch6 / BTFN Boundary] Under BTFN, what happens to a forward branch that is usually taken?
A: It is usually mispredicted.
Extra: BTFN's accuracy depends on the branch mix because the rule cannot learn from outcomes.

---

Q: [Ch6 / Taken Prediction] Without a BTB, why does a correct "taken" guess still cost 1 cycle while a correct "not-taken" guess costs 0?
A: The taken target is known only after decode, while the sequential address is available during fetch.
Extra: Knowing the direction is not enough; fetch also needs the address.

---

Q: [Ch6 / Taken Prediction Boundary] A pipeline computes the branch target in EX, the same stage that resolves the branch. What does guessing "taken" gain?
A: Nothing, because the target arrives no sooner than the actual outcome.
Extra: A taken prediction helps only if the target is available before resolution.

---

Q: [Ch6 / Resolve in ID] An ALU instruction is immediately followed by a branch that reads its result. With forwarding, what new cost appears when resolution moves from EX to ID?
A: A 1-cycle data-hazard stall.
Extra: The branch needs its operand one stage earlier, which also requires bypass paths into ID.

---

Q: [Ch6 / CPI vs Time] Design X has CPI 1.23 at a 200 ps period. Design Y resolves branches earlier, with CPI 1.19 at 210 ps. For the same instruction count, which is faster?
A: X: 246 ps per instruction versus 249.9 ps for Y.
Extra: A lower CPI can be cancelled by a longer clock period that affects every cycle.

---

Q: [Ch6 / 2-bit Counter] A 2-bit counter is in strongly taken. What does it predict immediately after one not-taken outcome?
A: Still taken, because it moves only to weakly taken.
Extra: From a strong state, two consecutive surprises are needed to flip the guess.

---

Q: [Ch6 / 2-bit Counter Boundary] A 2-bit counter is in weakly taken and the branch is not taken. What happens to the next prediction?
A: It flips to not taken.
Extra: A weak state is only one outcome away from the opposite guess.

---

Q: [Ch6 / 1-bit vs 2-bit] A loop branch produces TTTN on every run, and the loop is re-run many times. How many steady-state mispredictions per run does each predictor make?
A: 1-bit: 2. 2-bit: 1.
Extra: The single N flips the 1-bit state, so it also misses the first T of the next run.

---

Q: [Ch6 / 1-bit vs 2-bit Boundary] A branch has long been taken, then switches permanently to not taken. Which predictor adapts with fewer misses, a saturated 1-bit or 2-bit one?
A: The 1-bit predictor, with 1 miss versus 2.
Extra: The hysteresis that ignores a one-off exception also slows a real change in behavior.

---

Q: [Ch6 / Predictor Aliasing] An always-taken branch and a never-taken branch share one 1-bit entry and execute alternately. What is the steady-state accuracy?
A: 0%, because each branch leaves the wrong prediction for the other.
Extra: Trace shared entries in global time order, not one branch at a time.

---

Q: [Ch6 / Direction vs Target] What does a branch target buffer provide that a direction predictor alone does not?
A: The target address during fetch, looked up using the current PC.
Extra: This lets a correct taken prediction proceed with no bubble.

---

Q: [Ch6 / BTB Boundary] The direction predictor correctly says "taken", but the BTB holds a stale target. Is there still a penalty?
A: Yes, the wrongly fetched instructions must be flushed.
Extra: Fetch needs both the correct direction and the correct target.

---

Q: [Ch6 / Pipeline Depth] Why does the same branch predictor accuracy cost more cycles in a deeper pipeline that resolves branches later?
A: Each misprediction flushes more wrong-path instructions.
Extra: The loss is misprediction frequency × penalty, so depth raises the second factor.

---

Q: [Ch6 / Misprediction Rate] A program has 20 branches per 100 instructions, and 4 of those 20 are mispredicted. What is the misprediction rate?
A: 4 ÷ 20 = 20%.
Extra: Mispredictions per instruction is a different measure, here 4%.

---

Q: [Ch6 / Effective CPI] Base CPI is 1. There are 200 instructions, 40 branches with a 10% misprediction rate at 2 cycles per miss, and 30 load-use stalls of 1 cycle. Correct predictions are free and pipeline fill is ignored. What is the CPI?
A: 1 + (4 × 2 + 30) ÷ 200 = 1.19.
Extra: Adding penalties this way assumes an in-order pipeline whose stalls do not overlap.

---

Q: [Ch6 / Load-Use Scheduling] A load is immediately followed by a user of its result. How can the 1-cycle stall be removed without changing the hardware or the program's result?
A: Move an independent instruction between the load and its user.
Extra: The move must preserve all data and control dependences.

---

Q: [Ch6 / Steady-State Loop] A loop has 6 instructions, 1 load-use stall per iteration, and a closing branch resolved in EX under predict not-taken. How many cycles does a middle iteration take?
A: 6 + 1 + 2 = 9 cycles.
Extra: Pipeline fill is excluded because it is paid once, not on every iteration.

---

Q: [Ch6 / Final Iteration] Under predict not-taken, why is a loop's final iteration cheaper than its middle iterations?
A: The closing branch is not taken, so the guess is correct and nothing is flushed.
Extra: Data-hazard stalls in that iteration still apply.

---

Q: [Ch6 / Trace Method] In a cycle-by-cycle pipeline trace, why must earlier stalls be placed before computing a later producer-consumer gap?
A: Stalls change the distance in cycles between instructions, which can change whether a later hazard exists.
Extra: Program-order spacing alone can overcount stalls.
