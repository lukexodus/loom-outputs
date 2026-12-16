---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Pipeline Timing] Why does adding pipeline registers to a datapath raise throughput?
A: They split one long logic path into shorter ones, so the clock can run faster while an instruction can still finish every cycle.
Extra: The one-per-cycle rate applies only after the pipeline fills and while nothing stalls.

---

Q: [Ch05 / Clock Period] Stage delays are 200, 100, 150, 250 and 100 ps, and register overhead is 20 ps. What is the minimum clock period?
A: 270 ps.
Extra: The slowest stage (250 ps) sets the pace for every stage, then register overhead is added.

---

Q: [Ch05 / Latency vs Throughput] An unpipelined datapath takes 800 ps per instruction. Its five-stage version has a 270 ps clock. What happens to one instruction's latency?
A: It rises to 5 × 270 = 1350 ps.
Extra: Short stages are padded to the common period, and every stage adds register overhead.

---

Q: [Ch05 / Execution Time] A five-stage pipeline has a 270 ps period. How long do 100 instructions take with no waiting?
A: (100 + 4) × 270 ps = 28,080 ps.
Extra: The extra 4 cycles come from filling the pipeline before the first instruction completes.

---

Q: [Ch05 / Bottleneck Stage] Stage delays are 200, 100, 150, 250 and 100 ps. Why does halving the 100 ps decode stage not speed up the pipeline?
A: The 250 ps stage still sets the clock period.
Extra: Only shortening the longest stage, or the register overhead, can reduce the period here.

---

Q: [Ch05 / Pipeline Registers] Why must the destination register number travel along with an instruction to WB?
A: By the time it reaches WB, ID is decoding a later instruction, whose register fields belong to someone else.
Extra: Using the decoder's current destination field would write the result to the wrong register.

---

Q: [Ch05 / Pipeline Diagrams] In an ideal five-stage pipeline, which stage holds instruction 4 during cycle 6?
A: EX.
Extra: Stage number = c − i + 1 = 3, counting IF as stage 1.

---

Q: [Ch05 / Pipeline Diagrams] What different questions do a row and a column of a pipeline chart answer?
A: A row shows one instruction's progress over time; a column shows everything in the processor during one cycle.
Extra: Resource conflicts appear as two users of one unit in the same column.

---

Q: [Ch05 / Uniform Stage Path] An `add` follows an `lw`. What would go wrong if `add` skipped its unused MEM stage?
A: Both would reach WB in the same cycle and compete to write the register file.
Extra: A uniform path keeps each stage used by at most one instruction per cycle.

---

Q: [Ch05 / Structural Conflict] With one single-port memory for instructions and data, an `add` is in MEM while another instruction is in IF. Is there a conflict?
A: No.
Extra: `add` passes through MEM without accessing memory; a load or store there would conflict with the fetch.

---

Q: [Ch05 / CPI] What is the CPI of a 4-instruction program on an ideal five-stage pipeline, counting from the first fetch?
A: (4 + 4) / 4 = 2.
Extra: CPI approaches 1 only when the fill cycles are spread over many instructions.

---

Q: [Ch05 / Data Hazards] How does a RAW dependence differ from a data hazard?
A: A dependence is a relationship in the program; it is a hazard only if the pipeline would read before the value is available.
Extra: With register-file-only passing and split-cycle access, distances 1 and 2 are hazardous, but distance 3 is not.

---

Q: [Ch05 / Data Hazards] No forwarding; the register file writes in the first half-cycle and reads in the second. How many stalls are needed?

```
add r1, r2, r3
sub r4, r1, r5
```

A: Two.
Extra: stalls = 3 − (d + b) = 3 − (1 + 0).

---

Q: [Ch05 / Earlier Bubbles] No forwarding, split-cycle register file. After `sub` has stalled two cycles, how many more stalls does `or` need?

```
add r1, r2, r3
sub r4, r1, r5
or  r6, r1, r7
```

A: None.
Extra: `or` has d = 2 and already b = 2 bubbles after `add`, giving an effective gap of 4.

---

Q: [Ch05 / Register Timing] No forwarding, and a register read cannot see a write made in the same cycle. How many stalls does an immediately dependent instruction need?
A: Three.
Extra: The threshold becomes 4, so stalls = 4 − 1.

---

Q: [Ch05 / Memory Dependences] Why does this pipeline need no wait for a `sw` followed by a `lw` of the same address?
A: Both access data memory in MEM, in program order, so the store happens before the load reads.
Extra: This depends on the pipeline design; the register hazard formula does not cover memory.

---

Q: [Ch05 / Forwarding] The instructions in both MEM and WB write the source register needed in EX. Which value is forwarded?
A: The one from EX/MEM.
Extra: The instruction in MEM is younger, so it holds the most recent value in program order.

---

Q: [Ch05 / Double Match] Initially r2 = 5, r3 = 6 and r4 = 2. What value of r1 must the third instruction's ALU receive?

```
add r1, r2, r3
add r1, r1, r4
add r5, r1, r6
```

A: 13, from EX/MEM.
Extra: MEM/WB holds the older value 11 at the same time.

---

Q: [Ch05 / Forwarding and r0] Why must the forwarding unit reject a destination of r0?
A: Otherwise a reader of r0 could receive the discarded ALU result instead of zero.
Extra: A write to r0 has no architectural effect, so it must not be visible through a bypass either.

---

Q: [Ch05 / Forwarding Control] Why is a matching destination-field number not enough to trigger forwarding?
A: The instruction might not write a register, so `RegWrite` must also be set.
Extra: In instructions such as `sw`, the bits in that position may mean something else.

---

Q: [Ch05 / Forwarding vs Write-back] With forwarding, does an `add` result enter the register file any earlier?
A: No, it is still written in WB.
Extra: Forwarding only changes where the ALU gets its input.

---

Q: [Ch05 / Load-Use] Why can't EX/MEM forwarding supply a load's result to the next instruction?
A: For a load, EX/MEM holds the memory address, not the loaded data.
Extra: The data is not produced until the load's MEM stage.

---

Q: [Ch05 / Load-Use] Why does an immediately dependent instruction still stall after a load, even with forwarding?
A: It would need the data at the start of the same cycle in which the load is still reading it from memory.
Extra: One stall lets MEM/WB supply the value; forwarding cannot send data backward in time.

---

Q: [Ch05 / Load-Use Detection] With forwarding, does this sequence need a load-use stall?

```
lw  r1, 0(r2)
add r3, r4, r5
add r6, r1, r7
```

A: No.
Extra: The independent `add` provides the needed one-cycle gap, so MEM/WB can forward r1.

---

Q: [Ch05 / Interlock] During a load-use stall, why are the PC and IF/ID held?
A: So the waiting instruction and the one being fetched behind it are not overwritten or lost.
Extra: The front of the pipeline pauses while the load continues.

---

Q: [Ch05 / Interlock] During a load-use stall, why is a bubble written into ID/EX?
A: So the held instruction does not also advance into EX before its operand is ready.
Extra: A bubble must have its state-changing controls, such as register and memory writes, disabled.

---

Q: [Ch05 / Interlock] Why would freezing the entire pipeline fail to resolve a load-use hazard?
A: The load would also stop, so the awaited value would not move forward to where it can be forwarded.
Extra: Hold the younger instructions and let the older ones finish.

---

Q: [Ch05 / Scheduling] Why is it illegal to move `sub` above `add` here to remove the stall?

```
lw  r1, 0(r2)
add r3, r1, r4
sub r4, r6, r7
```

A: `add` needs the old r4, which `sub` would overwrite first.
Extra: A reorder must check the registers written as well as the registers read.

---

Q: [Ch05 / Scheduling Memory] When may this `lw` be moved above the `sw`, as far as memory dependence is concerned?

```
sw r5, 0(r6)
lw r7, 0(r8)
```

A: Only when the two addresses are known to be different.
Extra: Different register names do not prove different addresses; register dependences and block boundaries must also be checked.

---

Q: [Ch05 / Changed Design] Data memory now takes two stages, MEM1 and MEM2, with data ready at the end of MEM2 and full forwarding. How many stalls does an immediate load consumer need?
A: Two.
Extra: Find when the value is produced and needed; the one-cycle rule belongs to the five-stage design with one-cycle memory.
