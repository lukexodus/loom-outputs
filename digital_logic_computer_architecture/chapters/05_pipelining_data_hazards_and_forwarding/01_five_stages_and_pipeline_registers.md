## Five Stages and Pipeline Registers

### Advance Organizer

You have built a **single-cycle** processor: each instruction does all its work in one clock period. From ch04.it06, the period must fit the slowest instruction's whole path, so time = instructions × 1 CPI × period.

The problem is that most of the hardware sits idle most of the time. While data memory is working, the instruction memory finished long ago and is waiting.

**Pipelining** cuts the work into steps and lets different instructions occupy different steps at the same moment. This unit covers the steps, what separates them, and what they cost.

> [!question] Entry Prediction  
> These are illustrative logic delays for the slowest instruction, a load (`lw`), which reads a value from memory into a register.
>
| Work | Delay |
| --- | --- |
| Fetch the instruction | 200 ps |
| Decode and read registers | 100 ps |
| ALU | 200 ps |
| Data memory | 200 ps |
| Write the register | 100 ps |
| **Total** | **800 ps** |
>
> You cut this into 5 steps and put a register between neighbouring steps.
>
> 1. Does **one** instruction now finish sooner, later, or at the same time?
> 2. For a very long program, is the machine exactly 5 times faster, more, or less?
>
> Write down both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Later.** It still has to do all the work, and it now also waits for the slowest step's time slot at every step.
> 2. **Less than 5 times.** The steps take unequal times, and each added register costs delay. With the numbers used below, the result is about 3.4 times.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A laundry line

You have a washer (30 min), a dryer (40 min) and a folding table (20 min).

- **One load at a time:** each load takes 30 + 40 + 20 = 90 min. Four loads take 360 min.
- **As a line:** when the dryer starts on load A, the washer starts on load B.

To keep the line orderly, everything moves forward **together**, once every 40 minutes. It cannot move faster, because the dryer needs 40.

| Load | Finishes at |
| --- | --- |
| A | 120 min (three turns of 40) |
| B | 160 min |
| C | 200 min |
| D | 240 min |

Notice three things:

- Load A took 120 minutes, which is **longer** than 90.
- After A, a load finishes every 40 minutes.
- Four loads took 240 minutes instead of 360. That is 1.5 times faster, even though there are 3 stations.

Two words name what you just saw:

- **Latency** is the time for *one* item to get from start to finish (120 min here).
- **Throughput** is how many items finish per unit of time (in the steady line, one per 40 min).

A line can make latency worse while making throughput better.

#### Step 2: The processor's five stations

Each station in the processor is called a **stage**. A processor organised as a line of stages is a **pipeline**.

| Stage | Name | Work done |
| --- | --- | --- |
| **IF** | Instruction Fetch | Read the instruction at the program counter (PC); compute PC + 4 |
| **ID** | Instruction Decode | Work out the control signals; read registers; sign-extend the immediate |
| **EX** | Execute | The ALU computes a result or an address |
| **MEM** | Memory access | Read or write data memory |
| **WB** | Write Back | Write a result into the register file |

A **pipeline register** is a multi-bit register placed between two neighbouring stages. At each clock edge it captures what the stage on its left just produced, and it holds that steady while the stage on its right works. It is named after the two stages it separates.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 250" role="img" aria-label="Five-stage pipeline datapath (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor" width="100%">  
 <title>Five stages and four pipeline registers (svg_diagram)</title>  
 <text x="10" y="18" font-weight="bold">Five stages, four pipeline registers (svg_diagram)</text>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <rect x="10" y="70" width="100" height="80" />  
 <rect x="160" y="70" width="110" height="80" />  
 <rect x="320" y="70" width="96" height="80" />  
 <rect x="466" y="70" width="110" height="80" />  
 <rect x="626" y="70" width="100" height="80" />  
 <path d="M110 110 H127 M142 110 H159 M270 110 H287 M302 110 H319 M416 110 H433 M448 110 H465 M576 110 H593 M608 110 H625" marker-end="url(#pl-arrow)" />  
 <path d="M110 110 H127" marker-end="url(#pl-arrow)" />  
 <path d="M270 110 H287" marker-end="url(#pl-arrow)" />  
 <path d="M416 110 H433" marker-end="url(#pl-arrow)" />  
 <path d="M576 110 H593" marker-end="url(#pl-arrow)" />  
 <path d="M142 110 H159" marker-end="url(#pl-arrow)" />  
 <path d="M302 110 H319" marker-end="url(#pl-arrow)" />  
 <path d="M448 110 H465" marker-end="url(#pl-arrow)" />  
 <path d="M676 150 V195 H215 V152" marker-end="url(#pl-arrow)" />  
 </g>  
 <g fill="`#4a90d9`">  
 <rect x="128" y="55" width="14" height="110" />  
 <rect x="288" y="55" width="14" height="110" />  
 <rect x="434" y="55" width="14" height="110" />  
 <rect x="594" y="55" width="14" height="110" />  
 </g>  
 <path d="M129 165 L135 156 L141 165 M289 165 L295 156 L301 165 M435 165 L441 156 L447 165 M595 165 L601 156 L607 165" fill="none" stroke="`#ffffff`" stroke-width="1.5" />  
 <g text-anchor="middle" font-size="12">  
 <text x="135" y="46">IF/ID</text>  
 <text x="295" y="46">ID/EX</text>  
 <text x="441" y="46">EX/MEM</text>  
 <text x="601" y="46">MEM/WB</text>  
 </g>  
 <g text-anchor="middle">  
 <text x="60" y="92" font-weight="bold">IF</text><text x="60" y="110">instruction</text><text x="60" y="126">memory</text><text x="60" y="142">PC + 4</text>  
 <text x="215" y="92" font-weight="bold">ID</text><text x="215" y="114">decode,</text><text x="215" y="132">read registers</text>  
 <text x="368" y="92" font-weight="bold">EX</text><text x="368" y="122">ALU</text>  
 <text x="521" y="92" font-weight="bold">MEM</text><text x="521" y="114">data</text><text x="521" y="132">memory</text>  
 <text x="676" y="92" font-weight="bold">WB</text><text x="676" y="114">choose</text><text x="676" y="132">write value</text>  
 <text x="445" y="214">write-back: value and destination register number, both from MEM/WB</text>  
 <text x="370" y="240" font-size="12">One shared clock edge updates the PC and all four pipeline registers together.</text>  
 </g>  
</svg>

All five stages work during the same clock period, so each needs its own hardware. That is why instruction memory and data memory are drawn separately, and why IF has its own adder for PC + 4 instead of borrowing the ALU.

#### Step 3: Worked Example, following one load

Take `lw r1, 8(r2)`, meaning r1 ← memory[r2 + 8]. It sits at address 100, with r2 = 1000, memory[1008] = 77, and r1 currently 5.

| Period | Stage | Work | Captured at the end of the period | Why it must be saved |
| --- | --- | --- | --- | --- |
| 1 | IF | Fetch from address 100; PC becomes 104 | **IF/ID:** the instruction bits | IF will fetch a different instruction next period |
| 2 | ID | Read r2 = 1000; extend the 8 | **ID/EX:** 1000, 8, destination number 1, control signals | IF/ID is about to be overwritten by the next instruction |
| 3 | EX | 1000 + 8 = 1008 | **EX/MEM:** 1008, destination 1, remaining controls | MEM needs the address; WB still needs the destination |
| 4 | MEM | Read memory[1008] = 77 | **MEM/WB:** 77, destination 1, "write a register", "use memory data" | WB happens one period later |
| 5 | WB | Write 77 into register 1 | Register file: r1 changes from 5 to **77** | The instruction is complete |

The destination number 1 is read from the instruction in period 2 but **not used until period 5**. It has to ride along through three pipeline registers.

#### Step 4: What every pipeline register carries

Now generalise to the three instructions in this unit: `lw`; `add` (add two registers into a third); and `sw` (store a register's value into memory).

| Register | Data it carries | Control signals it still carries |
| --- | --- | --- |
| IF/ID | The instruction | None yet (decoding has not happened) |
| ID/EX | Two register values, extended immediate, destination number | For EX, MEM and WB |
| EX/MEM | ALU result, value to be stored, destination number | For MEM and WB |
| MEM/WB | Memory data, ALU result, destination number | For WB |

Designs that need the PC value in a later stage carry it too. These three instructions do not.

> **Invariant rule:** everything a later stage will need about an instruction must travel with that instruction, one pipeline register per clock edge.

#### Step 5: The new clock period

From ch03.it04, a path between registers needs

$$
T \ge t_{\text{clock-to-output}} + t_{\text{logic}} + t_{\text{setup}}
$$

Use clock-to-output = 30 ps and setup = 20 ps, for **50 ps of register overhead**.

**Single-cycle:** all the logic lies on one path.

$$
T_{\text{single}} = 30 + 800 + 20 = 850 \text{ ps}
$$

**Pipelined:** there are five shorter paths, but one clock serves them all, so the **slowest stage** sets the period.

$$
T_{\text{pipe}} = \max(200, 100, 200, 200, 100) + 50 = 250 \text{ ps}
$$

ID and WB need only 100 ps of logic, yet each is given the same 250 ps period.

#### Step 6: Worked Example, time for N instructions

1. **Latency of one instruction.** It passes through 5 stages at one period each: 5 × 250 = **1250 ps**.
2. **Count the periods.** The first instruction needs 5. Each of the other N − 1 finishes one period after the one ahead of it. The total is 5 + (N − 1) = **N + 4**.
3. **Multiply by the period.** Time = (N + 4) × 250 ps.
4. **Compare.**

| N | Single-cycle: N × 850 ps | Pipelined: (N + 4) × 250 ps | Speedup (single ÷ pipelined) |
| --- | --- | --- | --- |
| 1 | 850 ps | 1,250 ps | 0.68 (slower) |
| 1,000 | 850,000 ps | 251,000 ps | 3.39 |
| Very large | N × 850 ps | about N × 250 ps | approaches 3.4 |

In throughput terms, the single-cycle machine finishes one instruction per 850 ps. A long run on the pipeline finishes one per 250 ps.

For a pipeline with $k$ stages, the time is $(N + k - 1) \times T_{\text{pipe}}$.

#### Faded Example

> [!question] Complete the calculation  
> Stage logic delays are IF 250, ID 150, EX 200, MEM 300 and WB 100 ps. Register overhead is 40 ps. N = 500.
>
> - Given: $T_{\text{single}}$ = (250 + 150 + 200 + 300 + 100) + 40 = 1040 ps
> - Given: the slowest stage is MEM, at 300 ps
> - You: $T_{\text{pipe}}$ = ____
> - You: latency of one instruction = ____
> - You: pipelined time for 500 instructions = ____
> - You: speedup = ____

> [!check]- Answer & Why
>
> - $T_{\text{pipe}}$ = 300 + 40 = **340 ps**, because the clock must fit the slowest stage plus one register's overhead.
> - Latency = 5 × 340 = **1700 ps**, because every instruction spends a full period in all five stages.
> - Time = (500 + 4) × 340 = **171,360 ps** (171.36 ns).
> - Speedup = (500 × 1040) ÷ 171,360 = 520,000 ÷ 171,360 ≈ **3.03**.

### First-Principles Mechanism & Misconceptions

#### Why the registers are necessary

A stage is combinational logic: its outputs follow its current inputs. If IF were wired straight into ID, then as soon as IF began fetching the next instruction, ID's inputs would change before it had finished with the current one. The pipeline register holds ID's inputs still for a whole period.

Here is one single clock period in a busy pipeline:

| Stage | Instruction inside it right now |
| --- | --- |
| IF | `add r11, r12, r13` |
| ID | `add r8, r9, r10` |
| EX | `sw r6, 12(r7)` |
| MEM | `add r3, r4, r5` |
| WB | `lw r1, 8(r2)` |

Five instructions are present, and each stage must act on **its own** instruction. So WB takes the destination number 1 from MEM/WB. The instruction bits in IF/ID now belong to a different instruction.

#### Who does nothing where

| Instruction | IF | ID | EX | MEM | WB |
| --- | --- | --- | --- | --- | --- |
| `lw` | fetch | read base register | address | **read** | **write register** |
| `add` | fetch | read two registers | sum | passes through | **write register** |
| `sw` | fetch | read base and value | address | **write** | passes through |

An instruction never skips a stage. It passes through with that stage's write signals off, so instructions keep moving in order, one stage per edge.

#### Misconception 1: "Pipelining makes a single instruction finish sooner"

> [!question] Predict  
> `add` does not use data memory, so its useful logic is only 200 + 100 + 200 + 100 = 600 ps. How long does one `add` take from start to finish in the 250 ps pipeline?

> [!check]- Answer & Why  
> **Refute:** it takes **1250 ps**, not 600 ps, and longer than the 850 ps of the single-cycle machine. It still spends a period in MEM, and every period is 250 ps however little work the stage does.
>
> **Repair:** pipelining raises **throughput**. It usually makes each instruction's **latency** worse. The gain comes from overlapping many instructions.

#### Misconception 2: "Five stages give exactly a 5x speedup"

> [!question] Predict  
> Suppose the registers cost 0 ps. Using the stage delays 200, 100, 200, 200, 100, is the long-run speedup now 5?

> [!check]- Answer & Why  
> **Refute:** no. $T_{\text{single}}$ = 800 and $T_{\text{pipe}}$ = 200, so the speedup is **4**. The 100 ps stages waste half of each period.
>
> **Repair:** a speedup of 5 needs all of the following.
>
| Condition | $T_{\text{pipe}}$ | Long-run speedup |
| --- | --- | --- |
| Equal stages (160 ps), free registers | 160 ps | 800 ÷ 160 = **5** |
| Unequal stages, free registers | 200 ps | 800 ÷ 200 = **4** |
| Unequal stages, 50 ps overhead | 250 ps | 850 ÷ 250 = **3.4** |
>
> A short program loses even more, because of the 4 extra periods in N + 4. At N = 10 the speedup is 8500 ÷ 3500 ≈ 2.4.

#### Boundary conditions

- **This timing model assumes** a new instruction can enter on every clock edge and none ever has to wait. Real programs can break this assumption, and later units in this chapter examine how. Until then, treat (N + 4) periods as the best case.
- **More stages give shrinking returns.** Even with perfectly equal splitting, 10 stages give 850 ÷ (80 + 50) ≈ 6.5, and 20 stages give 850 ÷ (40 + 50) ≈ 9.4. The 50 ps overhead never shrinks, so the long-run speedup here stays below 850 ÷ 50 = 17.
- **Speeding up a stage that is not the slowest** leaves the pipeline's clock unchanged. Cutting ID from 100 to 50 ps keeps $T_{\text{pipe}}$ at 250 ps.

### Contrasting Cases

All three pipelines below contain the same 800 ps of logic, with 50 ps overhead per register. Only the split differs.

| Case | Stage delays (ps) | $T_{\text{pipe}}$ | Latency | Long-run speedup |
| --- | --- | --- | --- | --- |
| A: balanced | 160, 160, 160, 160, 160 | 210 ps | 1050 ps | 4.05 |
| B: our table | 200, 100, 200, 200, 100 | 250 ps | 1250 ps | 3.4 |
| C: lopsided | 100, 100, 100, 400, 100 | 450 ps | 2250 ps | 1.89 |

All three have five stages. The slowest stage decides how much you gain.

**Non-example: five steps, no overlap.** Keep the four registers, but admit a new instruction only after the previous one has left WB. Each instruction takes 1250 ps and nothing overlaps, so 1000 instructions take 1,250,000 ps. That is **slower** than the single-cycle machine's 850,000 ps. Cutting the work into stages is not enough; the gain comes from keeping the stages filled.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the four pipeline registers in order. For `sw r6, 12(r7)`, state what each one must hold that matters to this instruction.

> [!check]- Answer & Why
>
> - **IF/ID:** the instruction bits, because decoding happens in the next period.
> - **ID/EX:** the value of r7 (base), the value of r6 (to be stored), the extended 12, and the control signals.
> - **EX/MEM:** the address r7 + 12, the value of r6, and the signal to write memory. The r6 value is not used in EX, but it must pass through to reach MEM.
> - **MEM/WB:** nothing useful beyond the control signal saying **do not write a register**. A store produces no register result.

> [!question] 2. Discrimination  
> A designer removes the destination number from ID/EX, EX/MEM and MEM/WB. Instead, the register file takes it directly from the instruction bits in IF/ID. In the five-instruction snapshot above, what goes wrong as `lw r1, 8(r2)` writes back?

> [!check]- Answer & Why  
> The loaded value is written into **r8**, not r1. IF/ID currently holds `add r8, r9, r10`, the instruction three places behind the load. Register r1 keeps its old value and r8 is corrupted. The destination number must travel with the instruction that owns it.

> [!question] 3. Novel transfer  
> An image-filter circuit (not a processor) has 4 stages with logic delays of 3, 7, 4 and 2 ns. Register overhead is 0.5 ns. It processes 100 pixels.
>
> 1. Find the pipelined period, the latency and the total time.
> 2. Find the speedup over an unpipelined version.
> 3. You can split the 7 ns stage into two stages of 3.5 ns. Find the new period, latency and total time.

> [!check]- Answer & Why
>
> 1. Period = 7 + 0.5 = **7.5 ns**. Latency = 4 × 7.5 = **30 ns**. Time = (100 + 3) × 7.5 = **772.5 ns**. With 4 stages the formula is N + 3.
> 2. Unpipelined time = 100 × (16 + 0.5) = 1650 ns, so the speedup is 1650 ÷ 772.5 ≈ **2.14**.
> 3. The slowest stage is now the **4 ns** one, so the period is **4.5 ns**, not 4.0. Latency = 5 × 4.5 = **22.5 ns**. Time = 104 × 4.5 = **468 ns**.
>
> Latency improved compared with the 4-stage pipeline because the stages are better balanced. It is still worse than the unpipelined 16.5 ns.

> [!question] 4. Spiral link (ch03.it04 and ch04.it06)  
> In the main example (clock-to-output 30 ps, setup 20 ps), a new ALU raises EX logic from 200 to 215 ps. Find both clock periods and both times for 1000 instructions.

> [!check]- Answer & Why
>
> - **Pipelined:** EX is now the slowest stage, so $T$ = 30 + 215 + 20 = **265 ps**. Time = 1004 × 265 = **266,060 ps**.
> - **Single-cycle:** the whole path grows by 15 ps, so $T$ = **865 ps**. Time = **865,000 ps**.
>
> The same 15 ps costs the pipeline 6% in clock period but the single-cycle machine under 2%, because the pipeline's period is much shorter.

### Retention Anchors

- **Stages:** IF → ID → EX → MEM → WB.
- **Pipeline registers:** IF/ID, ID/EX, EX/MEM, MEM/WB. Each carries what later stages still need: data, destination number and control signals.
- **Period:** slowest stage logic + register overhead.
- **Latency:** stages × period.
- **Time for N instructions (no waiting):** (N + stages − 1) × period.
- **Causal chain:** shorter paths → shorter clock period → higher throughput.
- **Refuted:** "one instruction finishes sooner". Its latency usually gets worse.
- **Refuted:** "5 stages means 5 times faster". Unequal stages, register overhead and the initial filling periods all reduce the gain.
