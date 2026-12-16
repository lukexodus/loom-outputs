---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Feedback] Why can a cross-coupled NOR SR latch give different outputs for the same inputs, S = R = 0?

A: Its outputs feed back into its gates, so the previous state decides which value is held.

Extra: This history dependence is what separates sequential logic from combinational logic.

---

Q: [Ch3 / SR Latch] In a NOR SR latch, why does Q stay at 1 after a set pulse on S ends?

A: The pulse drove $\overline{Q}$ to 0, which lets Q become 1, and Q = 1 now keeps $\overline{Q}$ at 0.

Extra: The pulse must last long enough for the change to travel around the loop.

---

Q: [Ch3 / SR Latch] In a NOR SR latch, what makes releasing S = R = 1 *together* worse than releasing one input first?

A: Releasing together starts a race with an unpredictable final state. Releasing one first lets the still-active input decide.

Extra: While both inputs are 1, both outputs are 0, so Q and $\overline{Q}$ are no longer complements.

---

Q: [Ch3 / D Latch] How does building a D latch from an SR latch prevent the forbidden S = R = 1 input?

A: S is driven from D and R from NOT D, both gated by CLK, so they cannot both be 1 once the signals settle.

Extra: With CLK = 0, both AND gates output 0 and the latch holds.

---

Q: [Ch3 / Latch vs Flip-Flop] While CLK is high, D goes 0 → 1 → 0. How do a D latch and a rising-edge D flip-flop differ?

A: The latch output follows both changes. The flip-flop keeps the value it sampled at the rising edge.

Extra: A latch is level-sensitive (a window), while a flip-flop is edge-triggered (a shutter).

---

Q: [Ch3 / D Flip-Flop] Why can't D flow straight through to Q in a flip-flop made of two D latches?

A: The latches use opposite clock levels, so one of them is always closed.

Extra: For rising-edge behavior, the first latch is open at CLK = 0 and the second at CLK = 1.

---

Q: [Ch3 / Flip-Flop Chain] Three rising-edge D flip-flops in series start at 000, and the input stays at 1. What is $Q_1Q_2Q_3$ after two edges?

A: 110.

Extra: Each flip-flop samples its neighbor's old value, so data moves one stage per edge when hold time is met.

---

Q: [Ch3 / Register Write] With WE = 0, how does a mux-enabled register keep its value even though the clock still ticks?

A: Each mux feeds the flip-flop's own Q back to D, so every edge recaptures the stored value.

Extra: Write enable chooses *what* is captured, and the clock sets *when*.

---

Q: [Ch3 / Register Write] Why control writes with a mux on D instead of simply ANDing WE with the clock?

A: Gating the clock can create unwanted edges or make the clock arrive later at some flip-flops.

Extra: Real chips do gate clocks to save power, using dedicated glitch-safe cells.

---

Q: [Ch3 / Write Port] In a register file, what stops a write from changing more than the selected register?

A: The decoder activates only the line named by WS, and that line is ANDed with WE to form the load signal.

Extra: WD can reach every register's input mux, but only a loaded register takes it.

---

Q: [Ch3 / Read vs Write] RS changes between clock edges. Does the register file's read output wait for the next edge?

A: No. The read mux passes the newly selected register after its propagation delay.

Extra: In this design reads are combinational and writes are clocked.

---

Q: [Ch3 / Ports] An instruction needs two source values at once and stores one result per edge. What port arrangement does this require?

A: Two read ports and one write port.

Extra: Simultaneous reads are limited by read ports, and writes per edge by write ports.

---

Q: [Ch3 / Read During Write] Before tracing a cycle that reads and writes the same register, what must you specify?

A: Whether the read returns the old value or the new value before the edge.

Extra: Returning the new value early needs an extra bypass path from WD to the read output.

---

Q: [Ch3 / Setup vs Hold] A flip-flop's D changes just *after* the capturing edge, before the required window ends. Which constraint is violated?

A: Hold time.

Extra: Setup protects the interval before the edge, and hold protects the interval after it.

---

Q: [Ch3 / Clock Period] With $t_{cq}$ = 2 ns, longest logic delay = 7 ns and $t_{su}$ = 1 ns, what is $f_{max}$?

A: 100 MHz, since $T_{min}$ = 10 ns.

Extra: This assumes no clock skew.

---

Q: [Ch3 / Hold Violation] Why does slowing the clock fail to fix a hold violation?

A: The new data races the hold window of the *same* edge, so the clock period never enters the check.

Extra: With no skew, hold requires $t_{cq,min} + t_{logic,min} \ge t_h$.

---

Q: [Ch3 / Hold Repair] With no clock skew, a short path delivers new data 1 ns after the edge, but $t_h$ = 2 ns. What change to the path fixes this?

A: Add at least 1 ns of minimum delay to it.

Extra: Recheck setup afterward, because the added delay must not make the path too slow.

---

Q: [Ch3 / Timing Analysis] Why do setup and hold checks use opposite delay extremes?

A: Setup fails when data arrives too late, so use the slowest delays. Hold fails when it changes too soon, so use the fastest.

Extra: Speeding up the logic helps setup but can endanger hold.

---

Q: [Ch3 / FSM State] What is the difference between an FSM's input and its state?

A: The input is what arrives now, and the state is what the machine remembers about the past.

Extra: The same input can therefore produce different results in different states.

---

Q: [Ch3 / FSM Limits] Why can't a fixed FSM check, for streams of any length, that the number of 1s equals the number of 0s?

A: The difference between the counts can grow without limit, but the machine has only finitely many states.

Extra: A maximum stream length or difference would make the task possible.

---

Q: [Ch3 / Moore vs Mealy] A detector must flag a match during the cycle in which the final bit is present. Should it be Moore or Mealy?

A: Mealy, because its output reads the current input as well as the state.

Extra: A Moore machine flags the match only after the edge moves it into a matching state.

---

Q: [Ch3 / Moore vs Mealy] Why is a Mealy output more exposed to input glitches than a Moore output?

A: The input reaches the output through combinational logic, without first being stored.

Extra: A Moore output depends only on $Q$, though its own decoding logic can still have delay.

---

Q: [Ch3 / State Tables] A state diagram draws no transition for one input in some state. Why is this a design defect?

A: The next state is left undecided, so the circuit may raise false alarms or miss detections.

Extra: "Stay here" is a transition too and must be specified.

---

Q: [Ch3 / Overlap] After detecting 101 with overlaps allowed, why shouldn't the machine forget everything?

A: The final 1 can also be the first bit of the next 101.

Extra: With overlap, the stream 10101 contains two matches.

---

Q: [Ch3 / State Encoding] How many flip-flops does a 5-state machine need with binary encoding, and how many codes go unused?

A: Three flip-flops, with three unused codes.

Extra: One-hot encoding would use five flip-flops instead.

---

Q: [Ch3 / D vs Q] The next-state logic already shows a new value on $D$. Why has the machine not changed state yet?

A: $D$ is only a proposal, and $Q$ takes that value at the next active clock edge.

Extra: Tracing $D$ as if it were stored shifts the behavior one cycle early.

---

Q: [Ch3 / Asynchronous Inputs] Why synchronize a push-button signal before feeding it to FSM logic?

A: It can change near a clock edge, violating setup or hold and leaving flip-flops inconsistent or metastable.

Extra: A two-flip-flop synchronizer lowers the failure risk but does not remove it, and it does not debounce.

---

Q: [Ch3 / Reset] All four codes of a 2-bit FSM are legal states. Why is reset still needed?

A: Power-up can land in a legal state that is the wrong starting state.

Extra: A valid code says nothing about whether the stored history is true.

---

Q: [Ch3 / Don't-Cares] After using don't-cares in K-maps, how do you find what an unused state code really does?

A: Substitute that code and each input value into the final next-state and output equations.

Extra: The chosen K-map groups have already fixed the hardware's behavior in those cells.

---

Q: [Ch3 / Recovery] An unused code returns to a legal state after one edge. What else must be checked before calling it safe?

A: That no harmful output is produced while the machine is in that code.

Extra: With Mealy outputs, check every input value in that code.

---

Q: [Ch3 / Specification] The requirement says "toggle the lamp when the button is pressed." What behavior must you pin down for a button held for many cycles?

A: Whether it toggles once per press or once per clock cycle.

Extra: Once per press requires remembering that the button has not yet been released.

---

Q: [Ch3 / Verification] A circuit matches its state table on every row, yet misbehaves in use. Which check is still missing?

A: Whether the state table matches the intended behavior.

Extra: Circuit-versus-table and table-versus-intent are separate checks.

---

Q: [Ch3 / Verification] Why write the design's promised behaviors *before* running traces?

A: It gives an independent standard, so you don't accept whatever the circuit happens to do as correct.

Extra: Include abnormal cases such as early release, repeats and "impossible" inputs.

---

Q: [Ch3 / Test Coverage] Your expected input sequence produces the right outputs. Why doesn't this verify the FSM?

A: It exercises only the transitions on that one path.

Extra: Confirm every state and input row, including recovery from unused codes.
