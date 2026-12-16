## Chapter 3 Synthesis: Sequential Logic: Memory, Clocks, and State Machines

This chapter answers one question in layers: **how can a circuit remember, and how do we control when its memory changes?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    FB["Feedback loop"] --> SR["SR latch: set, reset, hold"]
    SR -->|"add D and clock gating"| DL["D latch: open while CLK = 1"]
    DL -->|"two in series, opposite clocks"| FF["D flip-flop: samples at rising edge"]
    FF -->|"add mux for write enable"| REG["Register"]
    REG -->|"add decoder and read muxes"| RF["Register file"]
    FF -->|"D must be steady around the edge"| TIM["Setup and hold"]
    TIM --> TMIN["Minimum period, maximum frequency"]
    FF -->|"stores state bits"| FSM["Finite state machine"]
    SPEC["Behavior in words"] -->|"states and transitions"| FSM
    FF -->|"two in a row"| SYNC["Input synchronizer"]
    SYNC --> FSM
    FSM --> SYN["Truth tables, K-maps, D equations"]
    SYN --> VER["Verify circuit, intent, and timing"]
    TMIN -.->|"limits clock speed"| RF
    TMIN -.->|"checked in"| VER
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **D latch** vs **D flip-flop** | Latch: output may follow D for the whole time CLK = 1 | Flip-flop: capture once per rising edge | A latch in a feedback path can change many times in one clock pulse |
| **Hold** (S = R = 0) vs **forbidden** (S = R = 1) | Hold: keep the stored bit | Forbidden: both outputs are forced to 0 | Releasing S and R together starts a race |
| **Clock** vs **write enable** | Clock: says *when* storage may change | Write enable: says *whether* a new value is taken | Expecting WE = 1 alone to write without an edge |
| **Read port** vs **write port** | Read: the output follows the select after a delay | Write: the chosen register changes at the edge | Waiting for an edge to read, or expecting an instant write |
| **Setup** vs **hold** | Setup: data arrives early enough *before* the next edge | Hold: data stays long enough *after* the current edge | Slowing the clock to fix a hold violation, which does nothing |
| **Moore** vs **Mealy** | Moore: you want output that depends only on state | Mealy: you want to respond in the current cycle | Reading outputs in the wrong cycle, or passing input glitches to the output |
| **Present state Q** vs **next state D** | Q: what is stored now | D: what will be stored at the edge | Tracing a whole chain of changes within one cycle |
| **Check circuit against table** vs **check table against intent** | Circuit check: did you build what you wrote? | Intent check: did you write what was wanted? | A perfectly built circuit that does the wrong job |

### Interleaved Practice Set

Try each problem on paper before opening its answer.

> [!question] Problem 1: The toggle that would not sit still  
> A student wants one stored bit to flip once per clock cycle, so she connects $D = \overline{Q}$. She uses a **D latch** instead of a flip-flop.
>
> 1. What happens while CLK = 1?
> 2. What changes if she uses a rising-edge D flip-flop?
> 3. The D latch contains an SR latch. Why does its gating never ask for S = R = 1 in steady operation?

> [!check]- Answer & Why
>
> 1. The latch is open, so the new Q passes back through the inverter to D, which flips Q again. **Q keeps toggling** for as long as CLK stays high and the pulse is long compared with the loop delay. The value left when CLK falls depends on exact delays and pulse width, so you can't rely on it.
> 2. The flip-flop samples $\overline{Q}$ **once** at each rising edge. Q changes once per cycle, so Q has half the clock's frequency. Add a reset if the starting value matters.
> 3. $S = D \cdot CLK$ and $R = \overline{D} \cdot CLK$. D and $\overline{D}$ are not both 1 in steady operation, so S and R are not both 1.
>
> **Why it matters:** feedback gives memory, but feedback through an *open* path gives repeated change.

> [!question] Problem 2: Add and store  
> A register file has four 8-bit registers: R0 = 5, R1 = 9, R2 = 12, R3 = 7. It has two read ports and one write port. An adder takes both read outputs and drives WD.
>
> The controls are set well before the edge and held: read A = R1, read B = R2, WS = 1, WE = 1.
>
> Delays: $t_{cq}$ = 2 ns, read mux = 3 ns, adder = 6 ns, write-enable mux = 1 ns, $t_{su}$ = 1 ns.
>
> 1. What is R1 after one edge, and after two edges?
> 2. What does the adder show shortly after the first edge?
> 3. What is the maximum clock frequency set by this data path?

> [!check]- Answer & Why
>
> 1. After edge 1, R1 = 9 + 12 = **21**. After edge 2, R1 = 21 + 12 = **33**.
> 2. After the new R1 passes through the read mux and adder, it shows **33**. That value is *not stored* until the next edge.
> 3. The path runs from register output, through read mux, adder, and write mux, to D:
>
> $$
> T_{min} = 2 + 3 + 6 + 1 + 1 = 13 \text{ ns}
> $$
>
>
>
> $$
> f_{max} = \frac{1}{13 \text{ ns}} \approx 76.9 \text{ MHz}
> $$
>
> **Why it works:** before each edge the adder uses the old R1. The edge stores the result, and only then does the next calculation begin.

> [!question] Problem 3: Two detectors, one stream  
> You want Z = 1 when the last two sampled inputs were both 1, with overlaps allowed. Input X is already synchronized. The values of X in cycles 1 to 5 are **0, 1, 1, 1, 0**. Both machines start in reset.
>
> 1. A Mealy design uses one flip-flop with $D = X$ and $Z = Q \cdot X$. In which cycles is Z = 1?
> 2. A Moore design uses states "no 1s", "one 1", and "two or more 1s". In which cycles is Z = 1?
> 3. How many flip-flops does the Moore design need, using binary codes?
> 4. If X glitches between edges, which output can show it directly?

> [!check]- Answer & Why
>
| Cycle | X | Mealy Q | Mealy Z | Moore state | Moore Z |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | no 1s | 0 |
| 2 | 1 | 0 | 0 | no 1s | 0 |
| 3 | 1 | 1 | **1** | one 1 | 0 |
| 4 | 1 | 1 | **1** | two or more | **1** |
| 5 | 0 | 1 | 0 | two or more | **1** |
>
> 1. Cycles **3 and 4**.
> 2. Cycles **4 and 5**, one cycle later.
> 3. **Two**, because $2^2 = 4 \ge 3$. The unused fourth code still needs a safe recovery.
> 4. The **Mealy** output, when Q = 1, because X feeds Z through combinational logic.

> [!question] Problem 4: "Just slow it down"  
> A circuit has these timing values, with no clock skew:
>
> - $t_{cq}$: fastest 1 ns, slowest 3 ns
> - $t_{su}$ = 2 ns and $t_h$ = 2 ns
> - Longest logic path: slowest delay 10 ns
> - Shortest path: a direct wire from one flip-flop to the next (0 ns)
> - Clock period: 14 ns
>
> Find every violation. Your teammate says a 20 ns clock will fix everything. Is that right?

> [!check]- Answer & Why  
> **Setup:** $3 + 10 + 2 = 15$ ns, which is more than 14 ns. This is a **violation**.
>
> **Hold:** the new data can arrive after $1 + 0 = 1$ ns, but the old data must stay for 2 ns. This is also a **violation**.
>
> The teammate is **half right**. A 20 ns period fixes setup. It does not fix hold, because hold compares events following the *same* edge, and the period does not appear in that check.
>
> **Fix:** add at least 1 ns of *fastest-case* delay to the short path, such as with a buffer. Then recheck setup on that path.

### Novel Transfer Challenge

> [!question] The one-press temperature logger  
> A lab logger has a 4-bit temperature reading T and a push button B. **Each press must store exactly one reading**, even if the button is held for seconds. Readings go into R0, R1, R2, R3, then wrap back to R0.
>
> Assume that T comes from a circuit using the same clock, and that the button produces a clean signal with no mechanical bouncing.
>
> 1. What goes wrong if B is wired straight to WE?
> 2. Design the circuit: what do you store, and what drives WE and WS?
> 3. Show that a long press writes only once.
> 4. With $t_{cq}$ = 2 ns, press-detect logic = 2 ns, decoder plus AND = 3 ns, write-enable mux = 1 ns, and $t_{su}$ = 1 ns, what is the minimum period for the path that writes a reading?

> [!check]- Answer & Why  
> **1. Two problems.** A held button keeps WE = 1, so a new write happens at *every* edge. The button can also change too close to an edge, violating setup or hold.
>
> **2. The design has four parts.**
>
> - **Synchronizer:** B goes into flip-flop M, and M goes into flip-flop S.
> - **Memory of the previous value:** flip-flop P, with $D_P = S$.
> - **Press detector:** $pulse = S \cdot \overline{P}$, which means "1 now, but 0 last cycle."
> - **Slot pointer:** a 2-bit register $N_1N_0$ with write enable = pulse, $D_{N0} = \overline{N_0}$, and $D_{N1} = N_1 \oplus N_0$. The symbol $\oplus$ means XOR: the result is 1 when the two bits differ.
>
> Connect **WE = pulse**, **WS = $N_1N_0$**, and **WD = T**. Reset M, S, P, and the pointer to 0.
>
> **3. Trace a press.** B is sampled as 1 at edges 1 to 4, then as 0.
>
| After edge | M | S | P | pulse |
| --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | **1** |
| 3 | 1 | 1 | 1 | 0 |
| 4 | 1 | 1 | 1 | 0 |
| 5 | 0 | 1 | 1 | 0 |
| 6 | 0 | 0 | 1 | 0 |
| 7 | 0 | 0 | 0 | 0 |
>
> Only **edge 3** sees pulse = 1 just before it arrives. At that edge, the selected register takes T and the pointer advances. Both use the *old* pointer value, so the reading goes into the intended slot.
>
> **4. Minimum period:**
>
> $$
> T_{min} = 2 + 2 + 3 + 1 + 1 = 9 \text{ ns}
> $$
>
> **Boundaries to state in a real design:**
>
> - The stored reading is T just before edge 3, slightly after the finger pressed.
> - A press shorter than one clock period can be missed.
> - A button held while reset is released will cause one write.
> - A synchronizer lowers the risk from badly timed inputs but cannot remove it completely.
> - A real mechanical button usually bounces, so it needs debouncing, or one press may store several readings.
