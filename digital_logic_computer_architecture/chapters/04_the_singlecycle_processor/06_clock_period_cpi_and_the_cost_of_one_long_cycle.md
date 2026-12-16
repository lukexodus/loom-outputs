## Clock Period, CPI, and the Cost of One Long Cycle

### Advance Organizer

**Where you are.** Chapter 4 gave you a complete single-cycle processor: a program counter (PC), instruction memory, a register file, an ALU, data memory, and a control table. Each instruction runs entirely between one clock edge and the next. The diagram so far has no numbers on it.

**Two refreshers.**

- *ch04.it05:* the control unit is a truth table that turns the opcode into control signals, and those signals decide which datapath parts a given instruction uses.
- *ch03.it04:* the clock period must be at least the clock-to-output delay, plus the longest logic delay, plus the setup time. A shorter period makes registers capture values that have not finished settling.

**The problem this unit solves.** Once the parts have delays, two practical questions arise:

1. How short can the clock period be?
2. How long will a whole program take to run?

**Three new ideas** (all defined when first used):

- **Per-instruction critical path:** the longest chain of parts, each feeding the next, that one particular instruction must wait for.
- **Cycles per instruction (CPI):** the average number of clock cycles an instruction takes.
- **Run-time equation:** time = instructions × CPI × period.

> [!question] Entry Prediction  
> A machine has one clock for every instruction. After all signals settle, an `add` needs 530 ps from the starting clock edge. A `load` needs 730 ps. Predict two things:
>
> 1. What is the smallest safe clock period for this machine?
> 2. A program contains only `add` instructions. How long does each `add` occupy on the clock timeline, and what happens to the extra time?
>
> Commit to numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **730 ps.** The period must be safe for every instruction the machine can ever decode, and the slowest one is the load. A shorter period breaks the setup-time rule from ch03.it04 whenever a load runs.
> 2. **730 ps, not 530 ps.** The `add` result is stable after 530 ps, but nothing can use it earlier. The PC and the registers change only at a clock edge, and the next edge comes 730 ps after the last one. The extra 200 ps is idle waiting. The clock is one fixed signal and is not told which instruction is running.

### Concrete-to-Abstract Model

#### Step 1: Put delays on the parts

These numbers are **illustrative**, not from a real chip. Wire and multiplexer (mux) delays are ignored. The control table, the PC + 4 adder, and the sign-extender run in parallel with slower parts (the control table beside the register read, the PC + 4 adder beside the instruction fetch). They finish early, so they add nothing.

| Part | Job | Delay (ps) |
| --- | --- | --- |
| Register overhead | PC clock-to-output (30) + setup at the last register captured (20) | 50 |
| Instruction memory read | fetch the instruction at the PC | 200 |
| Register file read | read the source registers | 100 |
| ALU | add, compare, or compute effective address = base + offset | 120 |
| Data memory access | read or write one word | 200 |
| Register file write logic | route the result into the destination register | 60 |

#### Step 2: Mark which parts each instruction uses

| Instruction | Overhead | Instr. mem | Reg. read | ALU | Data mem | Reg. write |
| --- | --- | --- | --- | --- | --- | --- |
| `add` | ✓ | ✓ | ✓ | ✓ | – | ✓ |
| `load` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `store` | ✓ | ✓ | ✓ | ✓ | ✓ | – |
| `beq` (branch if equal) | ✓ | ✓ | ✓ | ✓ | – | – |

#### Step 3: Trace two instructions

Each used part waits for the output of the one before it, so their delays **add**:

- `add`: $50 + 200 + 100 + 120 + 60 = 530$ ps
- `load`: $50 + 200 + 100 + 120 + 200 + 60 = 730$ ps

The load is longer because its ALU computes an address, then data memory is read, and only then can the register be written. Those steps cannot run side by side. Each instruction's total is its **per-instruction critical path**.

#### Step 4: See the structure

```mermaid
flowchart LR
  PC["PC register<br/>50 ps overhead"] --> IM["Instruction memory<br/>200 ps"]
  IM --> RR["Register read<br/>100 ps"]
  RR --> ALU["ALU<br/>120 ps"]
  ALU -->|"load, store"| DM["Data memory<br/>200 ps"]
  DM -->|"load: data to register"| RW["Register write<br/>60 ps"]
  ALU -->|"add: skips data memory"| RW
  ALU -->|"beq: zero flag picks next PC"| NP["Next PC chosen"]
```

#### Step 5: State the invariant

In a single-cycle machine one period $T$ serves all instructions, so

$$
T \ge \max_{\text{instruction types}} (\text{path time}).
$$

Every instruction takes exactly one cycle, so $\text{CPI} = 1$. In general CPI is total clock cycles divided by instructions executed. If 70% of instructions took 1 cycle and 30% took 4, then $\text{CPI} = 0.7 \times 1 + 0.3 \times 4 = 1.9$. The run-time equation is

$$
\text{time} = N \times \text{CPI} \times T,
$$

where $N$ is the instruction count. The units check: instructions × (cycles per instruction) × (ps per cycle) = ps.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: The clock, the run time, and the waste

**Given:** the Step 1 table, and a program of $N = 1000$ instructions with this mix: 50% `add`, 25% `load`, 15% `store`, 10% `beq`.

1. **Remaining paths.**
   - `store` skips the register write: $50 + 200 + 100 + 120 + 200 = 670$ ps.
   - `beq` ends once the ALU compare picks the next PC: $50 + 200 + 100 + 120 = 470$ ps.
2. **Period.** The maximum of 530, 730, 670 and 470 is the load, so $T = 730$ ps. The frequency is $1 / 730\text{ ps} \approx 1.37$ GHz.
3. **Run time.** $1000 \times 1 \times 730 = 730{,}000$ ps $= 730$ ns.
4. **Cost of the long cycle.** Suppose a machine could give each instruction only its own path time. The weighted average would be $0.50(530) + 0.25(730) + 0.15(670) + 0.10(470) = 595$ ps. This is a thought experiment, because the single clock forbids it. It shows the waste: $730 - 595 = 135$ ps per instruction on average, about 18.5% of every cycle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Path time of each instruction inside the single shared 730 ps clock period</title>  
<text x="309" y="16" text-anchor="middle">one clock period = 730 ps (same for every instruction)</text>  
<rect x="90" y="24" width="438" height="150" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="82" y="52" text-anchor="end">add</text>  
<rect x="90" y="34" width="318" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="52">530 ps</text>  
<rect x="408" y="34" width="120" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="52">idle 200 ps</text>  
<text x="82" y="88" text-anchor="end">beq</text>  
<rect x="90" y="70" width="282" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="88">470 ps</text>  
<rect x="372" y="70" width="156" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="88">idle 260 ps</text>  
<text x="82" y="124" text-anchor="end">store</text>  
<rect x="90" y="106" width="402" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="124">670 ps</text>  
<rect x="492" y="106" width="36" height="26" fill="`#999999`" fill-opacity="0.3" />  
<text x="536" y="124">idle 60 ps</text>  
<text x="82" y="160" text-anchor="end">load</text>  
<rect x="90" y="142" width="438" height="26" fill="`#4a90d9`" fill-opacity="0.55" />  
<text x="98" y="160">730 ps (sets the period)</text>  
<text x="536" y="160">idle 0 ps</text>  
<text x="90" y="196">blue = signals still settling; gray = finished, waiting for the next clock edge</text>  
</svg>

#### Faded Step 1: Speed up one part

> [!question] Your turn  
> Data memory is redesigned and now takes **150 ps** instead of 200 ps. Everything else is unchanged. Recompute the four path times, the new period, the frequency, and the run time for the same 1000-instruction program. Then say which instructions did *not* benefit and why.

> [!check]- Answer & Why
>
> - `add` 530 (unchanged), `load` 680, `store` 620, `beq` 470 (unchanged).
> - $T = 680$ ps, frequency $1 / 680\text{ ps} \approx 1.47$ GHz, and run time $1000 \times 680 = 680$ ns. That is 50 ns (about 6.8%) faster.
> - `add` and `beq` do not use data memory, so their paths did not change. Even so, they now get a shorter cycle, because the load was setting the period for everyone. A speedup helps only because the changed part sits on the critical path. Speeding up a part that is off it changes nothing.

#### Misconception 1: "A fast add finishes early, so the next instruction starts sooner"

The *first half* is true: the `add` signals really are stable at 530 ps. The conclusion is false. The next instruction needs a new PC value. The PC is state, and state updates only at the clock edge. The edge arrives every $T = 730$ ps, so the 200 ps of slack in the figure is dead time. The hardware could not fire an edge early either. The clock is not told which instruction is running, and an edge at 530 ps would be unsafe whenever a load is in flight.

#### Worked Example 2: Frequency and CPI together

All three machines run the same program on the same instruction set, so $N = 1000$ for each. Period and frequency are linked by $T = 1 / f$.

| Machine | Period | Frequency | CPI | Time = 1000 × CPI × period |
| --- | --- | --- | --- | --- |
| A (our single-cycle design) | 730 ps | ≈ 1.37 GHz | 1.0 | 730 ns |
| B | 500 ps | 2.0 GHz | 1.8 | 1000 × 1.8 × 500 ps = 900 ns |
| C | 400 ps | 2.5 GHz | 1.2 | 1000 × 1.2 × 400 ps = 480 ns |

CPI above 1 means some instructions need more than one clock cycle. This unit does not design such machines and only uses their CPI. Reading the table:

- B has a higher frequency than A but is **slower**, because its CPI is higher.
- A has the best possible CPI, 1.0, but C **beats it** with a shorter period.
- Neither number alone predicts run time. Only the product does.

#### Faded Step 2: One more machine

> [!question] Your turn  
> Machine D has a 600 ps period and CPI = 1.25. Find its frequency and its run time for the 1000-instruction program, and compare it with machine A.

> [!check]- Answer & Why
>
> - Frequency: $1 / 600\text{ ps} \approx 1.67$ GHz, higher than A's 1.37 GHz.
> - Time: $1000 \times 1.25 \times 600 = 750{,}000$ ps $= 750$ ns.
> - **A wins by 20 ns** despite D's higher frequency. D's per-instruction time is $1.25 \times 600 = 750$ ps, while A's is $1 \times 730 = 730$ ps. Every comparison reduces to the product CPI × period.

#### Misconception 2: "Higher frequency always means a faster program"

Frequency is only one factor, as machines B and D show. A fair comparison uses time $= N \times \text{CPI} \times T$, and it requires the *same program and instruction set* so that $N$ matches.

### Exit Check (Production & Transfer)

> [!question] Question 1 (causal explanation)  
> An engineer notes that `add` needs only 530 ps and proposes running the clock at a 530 ps period "for add-heavy programs." Explain what goes wrong when a `load` arrives. Name the rule from ch03.it04 that is violated.

> [!check]- Answer & Why  
> The load needs 730 ps for its signals to travel through data memory and the register write logic. At 530 ps the clock edge arrives while those signals are still changing. The destination register then violates its **setup time** and captures a half-settled value, so the machine produces wrong results. The period must cover the slowest instruction the machine can run, not the average or the most common one.

> [!question] Question 2 (transfer)  
> A new `mul` instruction is added. It follows the `add` path but uses a multiplier of **400 ps** in place of the 120 ps ALU. In a 1000-instruction program, 2% of the instructions are `mul`. Find the new period and run time. How much slower is the program than the 730 ns baseline, and why do the 980 non-`mul` instructions suffer?

> [!check]- Answer & Why
>
> - `mul` path: $50 + 200 + 100 + 400 + 60 = 810$ ps, longer than the load's 730 ps, so $T = 810$ ps.
> - Run time: $1000 \times 1 \times 810 = 810$ ns. That is 80 ns slower, about 11%.
> - All 1000 instructions pay the longer cycle, even the 980 that never touch the multiplier. One clock serves everyone, so the slowest instruction type sets the cycle even when it is rare.

> [!question] Question 3 (spiral link to ch02.it03)  
> The ALU's 120 ps comes from its adder's slowest carry chain, the critical path you found in ripple-carry addition. A better adder design cuts the ALU to **80 ps**. Using the original memory (200 ps), find the new period and run time. Why does the ALU speedup help every instruction type?

> [!check]- Answer & Why
>
> - New paths: `add` 490, `load` 690, `store` 630, `beq` 430. So $T = 690$ ps and run time is 690 ns. That is 40 ns (about 5.5%) faster.
> - Every row in the Step 2 matrix has an ALU ✓, so all four paths shrink by exactly 40 ps. The same longest-chain reasoning now applies at two levels. The adder's critical path sets the ALU delay, and the ALU delay feeds each instruction's critical path.

### Retention Anchors

**Core primitives**

- Per-instruction critical path = sum of the delays of the parts that instruction uses in series, including the register overhead.
- CPI = total cycles ÷ instructions. It is exactly 1 in a single-cycle machine.
- Time $= N \times \text{CPI} \times T$, with $T = 1 / f$.

**Causal edges**

- State changes only at clock edges, so an instruction that settles early still occupies the whole cycle.
- One clock serves all instructions, so the longest path (here, the load) sets $T$ for everyone.
- A speedup shortens run time only if it shortens the critical path, as the memory and ALU speedups did.
- A rare slow instruction still lengthens the cycle for every instruction, as the `mul` example showed.

**Boundary conditions**

- The delays here are illustrative, with muxes and wires ignored. Real values differ, and the method of summing the series chain and taking the maximum still applies.
- CPI = 1 alone does not mean fast, and high frequency alone does not mean fast. Compare the product.
- The run-time equation compares machines fairly only for the same program and instruction set, so $N$ matches.
- Later chapters attack the waste measured here. This unit only quantifies it.
