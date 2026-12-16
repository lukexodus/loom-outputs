---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Signals] Why must a gate's output voltage settle before you trust it?
A: While changing, it can pass through the undefined middle range, where it is neither 0 nor 1.
Extra: A valid bit is a settled voltage inside one of the two defined ranges.

---

Q: [Ch01 / Signals] A gate outputs 0. How does this differ from an output wire that is disconnected?
A: A 0 is actively held at a low voltage. A disconnected wire is not being held at any value.
Extra: 0 is a signal, not the absence of one.

---

Q: [Ch01 / Switches] A press must run only while the operator holds both of two buttons. Should the switches be in series or parallel?
A: Series.
Extra: Series gives one route, so every switch on it must close (AND).

---

Q: [Ch01 / OR] Two parallel switches both feed one lamp. Why does the lamp stay lit when both are closed?
A: Each closed switch provides a complete route, and a second route does not cancel the first.
Extra: OR includes the "both" case, so in Boolean OR $1+1=1$.

---

Q: [Ch01 / NOT] Why does a normally closed push button behave as NOT?
A: Its route is complete when unpressed, and pressing it breaks the route.
Extra: Input "pressed = 1" gives output 0, and the reverse.

---

Q: [Ch01 / Truth tables] Why does adding one input double the number of truth-table rows?
A: Every earlier input pattern now appears twice: once with the new input 0 and once with it 1.
Extra: This is why $n$ inputs give $2^n$ rows.

---

Q: [Ch01 / Tracing] All gates are active at once, so why fill a trace table's columns in a particular order?
A: You can calculate a gate's column only after all its input columns are filled.
Extra: The order belongs to your paperwork, not to the circuit's operation.

---

Q: [Ch01 / Tracing] Why does the column-by-column trace method fail when an output wire loops back to an earlier gate?
A: A gate's input then depends on its own result, so there may be no column whose inputs are all known first.
Extra: The method applies to networks without loops.

---

Q: [Ch01 / XOR vs OR] On which input row do XOR and OR give different outputs?
A: $A=1, B=1$: XOR gives 0 and OR gives 1.
Extra: XOR means "the inputs differ".

---

Q: [Ch01 / NAND] For $A=1, B=0$, why do NAND and "invert both inputs, then AND" disagree?
A: NAND ANDs first and then inverts, giving 1. Inverting first gives $0 \cdot 1 = 0$.
Extra: $\overline{AB} \neq \overline{A}\,\overline{B}$.

---

Q: [Ch01 / NOR] A lamp must light only when two sensors both read 0. Which single gate does this?
A: NOR.
Extra: NOR outputs 1 only when both inputs are 0.

---

Q: [Ch01 / Equivalence] Two circuits are drawn differently. What shows that they behave the same?
A: Their final output columns match on every input row.
Extra: A truth table records behavior, not wiring.

---

Q: [Ch01 / Minterm] For inputs $A,B,C$, which minterm is 1 only on row 6?
A: $AB\overline{C}$
Extra: Row 6 is `110` in binary, and each 0 gets a bar.

---

Q: [Ch01 / Minterm] In a three-input circuit, why is $A\overline{B}$ not a minterm?
A: It omits $C$, so it is 1 on two rows (`100` and `101`).
Extra: A minterm names every input exactly once.

---

Q: [Ch01 / Sum of Products] Why do the 0-rows need no terms of their own?
A: On those rows none of the chosen minterms is 1, so their OR is already 0.
Extra: Each minterm fires on exactly one row, and you include only those for 1-rows.

---

Q: [Ch01 / Verification] Your SOP circuit is correct on every 1-row. Why must you still check the 0-rows?
A: An extra or incomplete term could make the output 1 where it should be 0.
Extra: Correct means matching the whole output column.

---

Q: [Ch01 / Combining] Simplify $A\overline{B}C + ABC$.
A: $AC$
Extra: $AC(\overline{B}+B) = AC \cdot 1$, so the one input that differs drops out.

---

Q: [Ch01 / Reusing terms] Why may one product term be used in two different simplification pairs?
A: Because $X + X = X$, writing a second copy leaves the output unchanged.
Extra: This is also why Karnaugh-map groups may overlap.

---

Q: [Ch01 / De Morgan] Rewrite $\overline{A+B}$ so that no bar spans more than one variable.
A: $\overline{A}\,\overline{B}$
Extra: Split the bar and swap the operator.

---

Q: [Ch01 / NAND-only design] Why can $AB + CD$ be built by replacing all three gates with NANDs?
A: De Morgan gives $\overline{\overline{AB}\cdot\overline{CD}} = AB + CD$.
Extra: The last NAND acts as an OR on inverted inputs, and the two inversions cancel.

---

Q: [Ch01 / NAND boundary] Is NAND(NAND($A,B$), $C$) a three-input NAND?
A: No. It equals $AB + \overline{C}$, while a three-input NAND is $\overline{ABC}$.
Extra: At $A=B=C=1$, the first gives 1 and the second gives 0.

---

Q: [Ch01 / Cost] Why does an expression with fewer letters not prove a better chip?
A: Letter count ignores which gates are available and how they must be arranged.
Extra: Compare the actual implementations, not just the algebra.

---

Q: [Ch01 / K-map labels] Why are Karnaugh-map labels ordered `00, 01, 11, 10`?
A: So that neighboring cells differ in exactly one input bit.
Extra: Only then can neighbors combine by dropping that input.

---

Q: [Ch01 / K-map edges] Why are the leftmost and rightmost cells of a map row neighbors?
A: Their column labels, `00` and `10`, differ in only one bit.
Extra: The same wraparound applies to the top and bottom rows.

---

Q: [Ch01 / K-map placement] With rows labeled $AB$ and columns $CD$, where does row number 6 go?
A: In the cell at row `01`, column `10`.
Extra: $6 = 4+2$, or `0110`. Column `10` is fourth on the map, not third.

---

Q: [Ch01 / K-map groups] In a four-input map, how many literals does a group of four 1s leave?
A: Two.
Extra: Each doubling of group size removes one input that takes both values inside the group.

---

Q: [Ch01 / Don't-cares] When is it legitimate to mark an input pattern X rather than 0 or 1?
A: When the specification guarantees that pattern never occurs, or that its output does not matter.
Extra: If it can occur and the output matters, choose 0 or 1.

---

Q: [Ch01 / Don't-cares] A possible group contains only X cells and already covered 1s. Should you add it?
A: No.
Extra: It adds hardware without covering any new required output.
