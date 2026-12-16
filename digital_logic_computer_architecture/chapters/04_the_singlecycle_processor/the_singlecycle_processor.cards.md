---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Tiny ISA] Why must a value in memory be loaded into a register before the add instruction can use it?
A: The adder is wired to the register file, not to memory, so arithmetic can only read registers.
Extra: This is the load/store design. Only `lw` and `sw` touch memory, which keeps the arithmetic datapath small and fast.

---

Q: [Ch4 / Tiny ISA] Contrast: what does the PC hold, versus what does the instruction memory hold?
A: The PC holds a number, the address of the next instruction. The instruction memory holds the instruction bits stored at that address.
Extra: Fetch uses the PC as an address into instruction memory. The PC itself is never the instruction.

---

Q: [Ch4 / Tiny ISA] Why can a taken `bne` create loops and choices when every other instruction just advances the PC?
A: A taken `bne` is the only instruction that overwrites the PC with something other than the next slot, so it changes which instruction runs next.
Extra: `bne` writes nothing but the PC. It decides which instructions execute and never changes register or memory data.

---

Q: [Ch4 / Tiny ISA] Transfer: x86 can add directly to a memory operand. Does that contradict the claim that arithmetic needs register operands?
A: No. The chip internally splits such an instruction into simpler load, add, and store pieces.
Extra: The visible instruction set can be richer than the datapath underneath, and our six-instruction set exposes the simple form directly.

---

Q: [Ch4 / Instruction Fields] Given an instruction in hex, what is the right first decoding step, and why?
A: Expand to binary, then read the opcode first.
Extra: The opcode determines the instruction format, which determines where every other field's boundaries lie.

---

Q: [Ch4 / Instruction Fields] Why is cutting instruction fields along hex-digit boundaries a decoding error?
A: Fields such as 5-bit register numbers and 7-bit opcodes do not align to 4-bit hex digits, so fields straddle digit edges.
Extra: Always convert to the full 32-bit binary string, then cut by field widths that sum to 32.

---

Q: [Ch4 / Sign Extension] Why is a negative constant widened by copying its top bit instead of padding with zeros?
A: Copying the sign bit into every new position preserves the value. Zero padding turns a negative number into a large positive one.
Extra: Sign extension changes the width, never the value. For example, 12-bit `0xFF8` (−8) becomes `0xFFFFFFF8`.

---

Q: [Ch4 / Sign Extension] Transfer: when a constant is split across two fields in the instruction word, what is the correct order of operations?
A: Join the pieces into the full-width field first, then sign-extend the joined result.
Extra: The sign bit is the top bit of the whole constant, so extending before joining would copy the wrong bit.

---

Q: [Ch4 / Instruction Fields] Contrast: is bits 11–7 always the destination register `rd`?
A: No. Field layout depends on the instruction format, and in some formats those bits hold part of a constant instead.
Extra: Never treat one ISA's layout as universal. Identify the opcode, then look up that format.

---

Q: [Ch4 / Datapath I] Why is PC + 4 computed by a dedicated adder instead of the ALU?
A: The ALU is busy computing the instruction's own operation, such as x1 + x2, in the same cycle. A shared unit could not do both jobs.
Extra: Each instruction is 4 bytes, so the next sequential address is PC + 4.

---

Q: [Ch4 / Datapath I] In a trace table, why must the new value of the destination register go in the "after edge" row and not the "before edge" row?
A: Registers and the PC update only at the clock edge, so before the edge they still hold their old values.
Extra: Edge-triggered storage is also why `add x1, x1, x2` is safe. It reads the old x1 and writes the new one at the same edge.

---

Q: [Ch4 / Datapath I] In `add x3, x1, x2`, what are the ALU's two inputs?
A: The contents of x1 and x2, such as 5 and 7. The register numbers 1 and 2 only address the register-file read ports.
Extra: A field number in an instruction word selects a port and is never a data value.

---

Q: [Ch4 / Datapath II] In `sw`, why does the stored data bypass the ALU?
A: The ALU is used to compute the address, base + offset. The data to store goes straight from the register file to memory.
Extra: `lw` and `sw` share the same address calculation and differ in the direction of data flow.

---

Q: [Ch4 / Datapath II] Contrast: what does `lw x5, 8(x10)` write into x5, the effective address or the word at that address?
A: The word read from memory at that address.
Extra: The sum x10 + 8 is only an address. Writing it into the register is a common error.

---

Q: [Ch4 / Datapath II] If every adder and the ALU compute a result every cycle, what keeps unwanted results from changing state?
A: Mux selects and write enables decide which results are used and which writes happen. Computing a value does not change state.
Extra: Idle hardware is still connected and carrying values, so blocking a write requires an enable of 0.

---

Q: [Ch4 / Datapath II] On this machine, what base should a taken `bne` use to compute its branch target?
A: The branch's own PC plus the offset, not PC + 4.
Extra: This convention is part of this machine's contract, and it matters because the hardware offset is relative to the branch's own address.

---

Q: [Ch4 / Datapath II] Transfer: a program has `add x1, x1, x2` followed by `lw x5, 0(x1)`. What does the `lw` use for x1?
A: The value written by the add. The earlier instruction's edge has already updated the register.
Extra: Forgetting that earlier instructions changed registers is a classic tracing error.

---

Q: [Ch4 / Control Truth Table] Why should the register-write enable for `sw` be 0 rather than X?
A: `sw` must not change any register. Not using the enable means the write must be blocked, and X would let the built wire carry 1.
Extra: X means "designer's choice", but the built wire still carries 0 or 1.

---

Q: [Ch4 / Control Truth Table] Why does adding a new opcode force a recheck of every control gate?
A: Rows that were X for the old opcodes may now have to be real 0 or 1 requirements, so the old gate simplifications can break.
Extra: A K-map grouping that used an X for a free simplification may be invalid once that X becomes a requirement.

---

Q: [Ch4 / Control Truth Table] A control wire seems stuck at one value. How do you diagnose it?
A: Look at the truth-table rows that require the opposite value. The instructions in those rows are the ones that will misbehave.
Extra: A fault shows up only for instructions, with data, that expose the wrong value, so one passing test proves little.

---

Q: [Ch4 / Control Truth Table] Why does the same opcode always produce the same control bits in this design?
A: The control unit is purely combinational, a function of the opcode only, with no memory of earlier instructions.
Extra: That is why a truth table with one row per instruction fully describes it.

---

Q: [Ch4 / Clock Period] In a single-cycle machine, why does an `add` that settles early still take as long as a `lw`?
A: State changes only at clock edges, and one clock serves every instruction, so each instruction occupies a full cycle.
Extra: CPI is exactly 1, but the cycle length is set by the slowest instruction.

---

Q: [Ch4 / Clock Period] What sets the clock period $T$ of a single-cycle processor?
A: The longest per-instruction critical path, which is the sum of the delays of the parts used in series plus register overhead. In the unit's example this is the load.
Extra: Every instruction pays for the worst case, so a rarely used slow instruction such as `mul` lengthens the cycle for all.

---

Q: [Ch4 / Clock Period] Transfer: when does speeding up a component shorten total run time?
A: Only when the component lies on the critical path, the longest chain that sets $T$. Speeding up a part off that path leaves $T$ unchanged.
Extra: The memory and ALU speedups helped because they were in the load's path.

---

Q: [Ch4 / Clock Period] Contrast: does CPI = 1 mean a single-cycle processor is fast?
A: No. Run time is $N \times \text{CPI} \times T$, so a low CPI can be offset by a long $T$. Compare the product, not one factor.
Extra: The same logic applies to high frequency alone.

---

Q: [Ch4 / Clock Period] Hypothetical: a single-cycle CPU has a slowest instruction path of 800 ps and runs 10⁹ instructions. What is the run time?
A: $10^9 \times 1 \times 800\text{ ps} = 0.8\text{ s}$.
Extra: Only the longest path matters, even if most of the instructions run faster paths.

---

Q: [Ch4 / Clock Period] Under what condition does the run-time equation compare two machines fairly?
A: When they run the same program on the same instruction set, so that $N$ is equal.
Extra: With different ISAs, $N$ differs and a CPI or $T$ comparison alone is misleading.

---

Q: [Ch4 / Clock Period] Do the specific delay numbers in the unit's example matter, or the method?
A: The method matters. The delays were illustrative, and with muxes and wires ignored, real values differ. Summing the series chain per instruction and taking the maximum still applies.
Extra: Later chapters attack the waste of one long cycle that this unit only quantifies.
