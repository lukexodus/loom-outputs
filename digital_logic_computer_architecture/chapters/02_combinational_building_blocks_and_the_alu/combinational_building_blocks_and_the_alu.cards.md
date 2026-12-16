---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Mux & Decoders] How many select lines does a mux need to choose among $N$ sources?
A: $\lceil\log_2 N\rceil$.
Extra: $n$ select bits give $2^n$ distinct patterns, so you need the smallest $n$ with $2^n \ge N$.

---

Q: [Ch02 / Mux & Decoders] Why can a decoder never have two of its own outputs equal to 1 at the same time?
A: Each output is a distinct minterm of the input bits, and only one input pattern is present at a time.
Extra: Several outputs can reach 1 together only if a later gate, such as an OR, combines them.

---

Q: [Ch02 / Mux & Decoders] A mux is built from a decoder plus two more gate layers. What does each added layer do?
A: An AND pairs each decoder output with its data bit, and an OR merges the AND outputs.
Extra: It is ch01 sum-of-products with data bits added to the AND terms.

---

Q: [Ch02 / Mux & Decoders] How does a mux's select pattern end up passing exactly one data input to $Y$?
A: The select pattern makes exactly one minterm 1, so only that data input's AND gate passes its data bit into the OR.
Extra: The other AND gates see a 0 from the decoder and output 0.

---

Q: [Ch02 / Mux & Decoders] Mux vs. combining: can a mux compute $A + B$ or $A \cdot B$ from its data inputs?
A: No. It only picks among values that already exist.
Extra: Any combining must happen in gates before the mux inputs; the mux just chooses.

---

Q: [Ch02 / Mux & Decoders] When a mux selects one input, do the circuits that produce the unselected inputs stop working?
A: No. They keep computing, and their results are ignored.
Extra: This is why an ALU can compute every candidate result in parallel and let a mux choose.

---

Q: [Ch02 / Mux & Decoders] You have 3 sensors and a 4-to-1 mux. How do you handle the leftover input $D_3$?
A: Treat it as a don't-care and tie it to 0.
Extra: With $N$ not a power of two, the unused select pattern never occurs in the design, so $D_3$ is never chosen.

---

Q: [Ch02 / Half & Full Adders] What is the half adder's sum and carry, and why can it not serve every column of a multi-bit add?
A: $S = A \oplus B$ and $C = AB$. It has no carry-in pin.
Extra: Any column above the rightmost one may receive a carry from below, which needs a third input.

---

Q: [Ch02 / Half & Full Adders] A K-map for a function shows a checkerboard of 1s with no groupable pairs. What does that suggest?
A: The function is probably an XOR (or XNOR) of the inputs.
Extra: XOR is 1 for an odd number of 1s, so no two adjacent cells are both 1.

---

Q: [Ch02 / Half & Full Adders] What self-check holds in all 8 rows of a full adder's truth table?
A: $2\cdot C_{out} + S = A + B + C_{in}$.
Extra: It says the two output bits together encode the count of 1s among the inputs as a binary number.

---

Q: [Ch02 / Half & Full Adders] In plain terms, when is a full adder's $S$ equal to 1, and when is $C_{out}$ equal to 1?
A: $S = 1$ when an odd number of inputs are 1; $C_{out} = 1$ when two or more inputs are 1.
Extra: Three input bits sum to at most 3, which fits in two output bits.

---

Q: [Ch02 / Half & Full Adders] Why does using OR instead of XOR for $S$ give the wrong answer?
A: On rows where two inputs are 1, OR gives $S=1$ but the correct sum bit is 0.
Extra: In that case $1+1 = 10_2$: the sum bit is 0 and the carry goes left.

---

Q: [Ch02 / Ripple-Carry & Delay] Why does a ripple-carry adder's worst-case delay grow with the number of columns?
A: Each column's carry-in depends on the carry-out of the column below it, so the carry chain gets longer with each added column.
Extra: In the standard full-adder design, each extra column adds $2d$ (an AND then an OR) to the critical path.

---

Q: [Ch02 / Ripple-Carry & Delay] Going from a 4-bit to an 8-bit ripple-carry adder (standard design, equal gate delay $d$), how much does the worst-case delay increase?
A: By $8d$, from $9d$ to $17d$.
Extra: Using $(2n+1)d$, four extra columns at $2d$ each give $8d$.

---

Q: [Ch02 / Ripple-Carry & Delay] What assumptions does the $(2n+1)d$ worst-case delay formula rely on?
A: This full-adder design, equal gate delays, instant wires, and simultaneous inputs.
Extra: Change any of these and the bound changes, and specific inputs may settle sooner than the worst case.

---

Q: [Ch02 / Ripple-Carry & Delay] You speed up a gate that is not on the critical path. Does the adder's worst-case delay improve?
A: No. Only shortening the critical path reduces the worst case.
Extra: A gate's latest output time is its latest input time plus its own delay, so off-path gates don't set the final settle time.

---

Q: [Ch02 / Two's Complement] A 4-bit pattern `1011` is read as signed. What is its value, and what is the common wrong answer?
A: $-8 + 3 = -5$. The wrong answer is $-3$.
Extra: The top bit carries weight $-8$, not a "minus sign" applied to the remaining bits' magnitude.

---

Q: [Ch02 / Two's Complement] Why does "invert every bit, then add 1" produce $-x$?
A: A pattern plus its inverse is all ones, which is $-1$ when signed, so inverting gives $-x-1$, and adding 1 gives $-x$.
Extra: The invert-and-add-1 rule works because all-ones is $-1$ in every width.

---

Q: [Ch02 / Two's Complement] In 4-bit two's complement, what does negating $-8$ give, and why?
A: It gives $-8$ again, because $+8$ does not fit in 4 signed bits.
Extra: `1000` inverts to `0111`, and adding 1 returns `1000`; the range is $-8$ to $+7$.

---

Q: [Ch02 / Two's Complement] Compare $(-2)+(-3)$ and $5+4$ in 4 bits. Which produces a carry-out, and which is wrong as a signed result?
A: $(-2)+(-3)$ carries out and is correct ($-5$); $5+4$ has no carry-out and overflows ($1001 = -7$).
Extra: For signed arithmetic, carry-out is not the error signal; compare the top bits' signs instead.

---

Q: [Ch02 / Two's Complement] Why can adding two signed numbers with different top bits never overflow?
A: The result's magnitude lands between the two operands, so it always fits in range.
Extra: Overflow needs two same-sign operands whose sum falls outside the range.

---

Q: [Ch02 / ALU] How does an ALU turn its adder into a subtractor?
A: XOR $B$ with $sub$ to flip it, and feed $sub$ into $c_0$.
Extra: $A + \bar{B} + 1 = A - B$, using the invert-and-add-1 rule for $-B$.

---

Q: [Ch02 / ALU] A subtract flips $B$ but forgets the $c_0 = 1$. What goes wrong?
A: The result is one too small: it computes $A + \bar{B} = A - B - 1$.
Extra: Inverting alone gives $-B-1$; the $+1$ completes the negation.

---

Q: [Ch02 / ALU] Which signed overflow flag expression does the ALU use, and why does it mean overflow?
A: $V = S_1(c_3 \oplus c_4)$. Overflow occurs when the carry into the top bit differs from the carry out of it.
Extra: $S_1$ gates the flag to 0 during logic operations, so adder carries are never reported for AND or OR.

---

Q: [Ch02 / ALU] Transfer: a 4-bit ALU computes $7 - (-1)$ (`0111` minus `1111`). Should you judge overflow from $B$'s sign or from the flipped $b'$?
A: From $b'$. $b' = 0000$ has the same top bit as $A$, so overflow is possible, and indeed $V=1$ ($1000 = -8$).
Extra: Judging from $B$'s sign (1, "different from A") would wrongly rule overflow out.

---

Q: [Ch02 / ALU] Why does the ALU compute every operation's result at once and then select, rather than activating only the chosen operation?
A: A mux can only pick among values that already exist, so all candidate results must be ready at its data inputs.
Extra: The select code chooses the output; it does not stop the unpicked circuits from computing.

---

Q: [Ch02 / ALU] Where does the zero flag $Z$ come from?
A: From the final result $R$ (all bits 0), not from the adder's internal signals.
Extra: $Z$ must reflect whatever operation was selected, including AND and OR.

---

Q: [Ch02 / ALU → Ch03] What limitation of this ALU leads into the next chapter?
A: It forgets its answer as soon as its inputs change.
Extra: It is purely combinational, so keeping a result requires circuits that can remember a bit.
