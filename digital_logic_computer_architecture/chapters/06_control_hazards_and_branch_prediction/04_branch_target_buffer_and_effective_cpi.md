## Branch Target Buffer and Effective CPI

### Advance Organizer

**Where you are.** Chapter 6 (Control Hazards and Branch Prediction), unit 38 of 55. You can already predict whether a branch will be taken. This unit asks what else the front of the pipeline needs, and how to total up all the stall cycles into one honest performance number.

**Two refreshers.**

- From *Dynamic Prediction with 1-Bit and 2-Bit Counters*: a table of small counters remembers each branch's recent outcomes and guesses *taken* or *not taken*.
- From *Clock Period, CPI, and the Cost of One Long Cycle*: run time = instructions × CPI × clock period.

**The problem.** "Taken" is only half of an answer. A taken branch jumps to a *target*, the address where execution continues. Fetch must name the next address before the current cycle ends, so it needs a direction and a target at the same moment.

**Three ideas, defined as they arrive.**

| New term | Plain meaning |
| --- | --- |
| Branch target buffer (BTB) | A small table, looked up during fetch, that remembers "the branch at address A jumped to address B last time" |
| Misprediction rate | Mispredicted branches ÷ total branches |
| CPI with stall sources | CPI = 1 + (extra stall cycles per instruction), summed over each cause of stalls |

**Defaults for this unit** (stated so nothing is hidden): a classic 5-stage in-order pipeline (IF, ID, EX, MEM, WB) with forwarding. Branches resolve in EX, so a mispredicted branch flushes the 2 wrong-path instructions behind it, a penalty of 2 cycles. A load-use hazard costs 1 bubble. Stall sources never overlap.

---

> [!question] Entry Prediction  
> A branch sits at address `0x100`. Its target is `0x180`. Suppose the direction predictor is *perfect*: it always says "taken" for this branch, and it is always right. The pipeline has no other help. Does fetch still waste any cycles on this branch? Commit to yes or no, and name the thing fetch does not yet know.

> [!check]- Answer & Why  
> **Yes, 1 wasted cycle.** During the fetch cycle, fetch holds only the *address* `0x100`. The jump distance is a field inside the instruction's bits, and those bits are only decoded in the next stage (ID), where an adder computes the target. Until then, fetch cannot say where "taken" leads. Fetch has already started fetching the next sequential instruction, `0x104`, which will be thrown away.
>
> A perfect direction predictor fixes *whether* to jump, but not *where*.

---

### Concrete-to-Abstract Model

**Concrete case: no BTB.** The branch at `0x100` is taken to `0x180`, and the direction is predicted correctly.

| Cycle | IF (fetch) | ID (decode) | EX |
| --- | --- | --- | --- |
| 1 | `beq` at `0x100` | — | — |
| 2 | `0x104` (guess: next in line) | `beq`: offset decoded, target `0x180` computed | — |
| 3 | `0x180` (correct; `0x104` squashed) | bubble | `beq` |

Fetch spent cycle 2 on `0x104`, which is the wrong path. That slot is the bubble. **Every taken branch pays 1 cycle**, even when predicted perfectly.

**Concrete case: with a BTB.** The BTB is a small table that fetch consults *using the current PC*. Each row pairs a branch's address with its last-known target:

| Branch address | Target address |
| --- | --- |
| `0x100` | `0x180` |
| `0x2A4` | `0x240` |

In cycle 1, fetch looks up `0x100`. Finding a row does two jobs:

1. It tells fetch "an instruction here has jumped before."
2. It supplies the target `0x180` immediately.

If the direction predictor also says *taken*, the next PC is `0x180` and cycle 2 fetches the right instruction. No bubble.

**Structural picture.**

```mermaid
flowchart LR
  PC["PC (current address)"] --> BTB["BTB: branch address to target address"]
  PC --> BHT["Direction predictor: taken or not taken"]
  PC --> P4["PC + 4 (next in line)"]
  BTB -->|"row found, target"| SEL{"Row found AND predicted taken?"}
  BHT -->|"taken?"| SEL
  P4 --> SEL
  SEL -->|"yes: use stored target"| NPC["Next PC"]
  SEL -->|"no: use PC + 4"| NPC
  NPC --> PC
```

**Invariant.** Fetch needs two answers within one cycle: *which way* (direction predictor) and *where to* (BTB). If either is missing, fetch falls back to PC + 4. The first time a taken branch ever runs, no row exists. Fetch guesses PC + 4 and is wrong, so the full penalty is paid once. When the branch resolves, its address and target are written into the BTB.

---

**Now the cost model: CPI with stall sources.** Ideal CPI is 1: one instruction finishes per cycle once the pipeline is full. Each stall adds cycles on top.

**Anchor:** 100 instructions, 20 of them branches, 4 of those mispredicted, plus 15 load-use bubbles.

- Misprediction rate = $4 \div 20 = 0.20$, or 20% of *branches*. (Per instruction it is $4 \div 100 = 4\%$. Keep the two denominators apart.)

| Stall source | Events | Cycles each | Stall cycles |
| --- | --- | --- | --- |
| Load-use bubble | 15 | 1 | 15 |
| Mispredicted branch | 4 | 2 | 8 |
| **Total** |  |  | **23** |

$$
\text{CPI} = \frac{100 + 23}{100} = 1.23
$$

**The general form,** with $f_{lu}$ the load-use bubbles per instruction, $f_{br}$ the branch fraction, $r$ the misprediction rate, and $P$ the penalty in cycles:

$$
\text{CPI} = 1 + f_{lu}\cdot 1 + f_{br}\cdot r\cdot P = 1 + 0.15 + (0.20)(0.20)(2) = 1.23
$$

**Spiral link: a weighted average (ch00.it06).** The same CPI comes from counting instruction classes:

| Class | Count | Cycles each | Cycles |
| --- | --- | --- | --- |
| Plain | 81 | 1 | 81 |
| Followed by a load-use bubble | 15 | 2 | 30 |
| Mispredicted branch | 4 | 3 | 12 |
| **Total** | **100** |  | **123** |

$123 \div 100 = 1.23$. ✔

**Spiral link: time (ch04.it06).** With a 0.5 ns clock period (2 GHz):

$$
\text{time} = 100 \times 1.23 \times 0.5\ \text{ns} = 61.5\ \text{ns}
$$

An ideal run would take 50 ns. The stalls cost 11.5 ns, a 23% slowdown.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: what does the BTB buy?

Same program as the anchor. Of the 16 correctly predicted branches, 10 are taken. The clock is 0.5 ns.

1. **Stalls from loads and mispredictions:** $15 + 4\times 2 = 23$ cycles. *Why:* these are unchanged by the BTB, since a wrong guess still flushes 2 instructions.
2. **Without a BTB:** each of the 10 correct taken branches pays 1 bubble waiting for decode to produce the target, so $10$ extra cycles. *Why:* this is the cycle table above, repeated 10 times.
3. **CPI without BTB:** $(100 + 23 + 10) \div 100 = 1.33$.
4. **CPI with BTB:** those 10 bubbles vanish because the target arrives during fetch, so $1.23$.
5. **Time per 100 instructions:** $133 \times 0.5 = 66.5$ ns versus $123 \times 0.5 = 61.5$ ns. Speedup $= 1.33 \div 1.23 \approx 1.08$, about 8% faster.

*Why this matters:* the BTB does not make predictions more accurate. It removes a cost that accuracy alone cannot remove.

#### Faded example

> [!question]  
> A program has 200 instructions: 40 load-use bubbles (1 cycle each) and 30 branches. A BTB is present. The misprediction rate is 10%. The pipeline resolves branches late enough that the penalty is **3 cycles**.
>
> **Step 1 (given):** mispredictions $= 30 \times 0.10 = 3$.  
> **Step 2:** How many stall cycles come from mispredictions?  
> **Step 3:** How many stall cycles in total?  
> **Step 4:** What is the CPI?

> [!check]- Answer & Why  
> **Step 2:** $3 \times 3 = 9$ cycles. Each misprediction flushes 3 wrong-path instructions.  
> **Step 3:** $40 + 9 = 49$ cycles. The sources are added because we assumed they never overlap.  
> **Step 4:** $\text{CPI} = (200 + 49) \div 200 = 1.245 \approx 1.25$.
>
> Check by formula: $1 + 40/200 + (30/200)(0.10)(3) = 1 + 0.20 + 0.045 = 1.245$. ✔ Notice that loads here cost more than branches. Always tally *every* source before deciding which one to optimize.

#### Misconception repair

> [!question]  
> **Spot the flaw (1).** A classmate says: "Fetch already knows the branch target, since it's written in the instruction. So a good direction predictor is all the front end needs." Find the error.

> [!check]- Answer & Why  
> The target is written in the instruction's bits, but at the moment fetch must choose the next address, it holds only the **PC**. The instruction is still arriving, and it is decoded a stage later. Fetch cannot even tell *that* the instruction is a branch. The BTB solves both problems: finding a row for this PC means "branch," and the row stores the target. Without it, every taken branch costs a bubble (10 bubbles, or +0.10 CPI, in the worked example).

> [!question]  
> **Spot the flaw (2).** "Our predictor is 95% accurate, so branches cost almost nothing, whatever the pipeline looks like." Test the claim with $f_{br} = 0.20$ and penalties of 2, 5, and 20 cycles.

> [!check]- Answer & Why  
> Mispredictions per instruction are $0.20 \times 0.05 = 0.01$. The cost is that number times the penalty:
>
| Penalty $P$ | Extra CPI $= 0.01 \times P$ | CPI (branches only) | Slowdown |
| --- | --- | --- | --- |
| 2 | 0.02 | 1.02 | 2% |
| 5 | 0.05 | 1.05 | 5% |
| 20 | 0.20 | 1.20 | 20% |
>
> The claim holds only for a shallow pipeline. The penalty is the number of wrong-path instructions in flight, so it grows with pipeline depth. A 5% error rate that costs 2% at $P=2$ costs 20% at $P=20$. Accuracy and penalty must be judged *together*.

#### Boundary conditions

- **The BTB can be wrong.** A branch whose target changes between executions (for example, one that jumps through a register) leaves a stale target in its row. A wrong target costs the same flush as a wrong direction and counts as a misprediction. The table is also finite, so some branches have no row.
- **The additive formula is for simple pipelines.** Processors that issue several instructions per cycle or run them out of order *overlap* stalls: work continues around a bubble, and several penalties can hide inside one another. Adding them up then overestimates the cost, and CPI can even fall below 1. The $1 + \ldots$ model is a tool for in-order, one-instruction-per-cycle designs.
- **Load-use and branch stalls are assumed not to overlap.** In a real run, a bubble can occur on a wrong path that is flushed anyway. We ignore that here.

---

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In two or three sentences, explain why a processor with a perfect direction predictor but no BTB still loses a cycle on every taken branch. Then say what the BTB changes about *when* the target becomes known.

> [!check]- Answer & Why  
> At fetch the processor holds only the PC, and the target is an offset inside the instruction bits that decode (ID) adds to the PC. So fetch must pick the next address a cycle before the target exists, and the sequential instruction it fetches instead is flushed. The BTB stores the target from the branch's last execution, so the target is known *during fetch*, one stage earlier than decode could supply it. Direction says whether to jump, and the BTB says where. Both are needed in the same cycle.

> [!question]  
> **Novel application.** A pipeline has a BTB, a 2 GHz clock (period 0.5 ns), and a misprediction penalty of 3 cycles. A program runs 500 instructions with 100 branches, a misprediction rate of 12%, and 50 load-use bubbles (1 cycle each).
>
> (a) Compute the CPI.  
> (b) Compute the run time.  
> (c) A redesign deepens the pipeline so the penalty becomes 6 cycles (everything else equal, including the clock). What are the new CPI and run time?  
> (d) A colleague proposes using the formula from (a) on a 4-wide out-of-order processor. Why might it be unreliable there?

> [!check]- Answer & Why  
> **(a)** Mispredictions: $100 \times 0.12 = 12$. Misprediction stalls: $12 \times 3 = 36$. Total stalls: $50 + 36 = 86$. $\text{CPI} = (500 + 86) \div 500 = 1.172$.
>
> **(b)** Cycles: $586$. Time: $586 \times 0.5 = 293$ ns.
>
> **(c)** Misprediction stalls double to $12 \times 6 = 72$. Total stalls: $50 + 72 = 122$. Cycles: $622$, so $\text{CPI} = 1.244$ and time $= 622 \times 0.5 = 311$ ns. That is about 6% slower, and only the branch term changed. Doubling the penalty doubles that term, which is the point of misconception 2: a deeper pipeline makes the same accuracy more expensive.
>
> **(d)** A wide out-of-order processor keeps executing other instructions while one waits, so stalls overlap and do not simply add. The formula would typically overestimate the cost. (A rigorous treatment of such machines is beyond this unit.)

---

### Retention Anchors

**Core primitives**

- Fetch needs a **direction** (taken or not) *and* a **target** (where to jump) before the cycle ends.
- **BTB:** a small table that fetch looks up by the current PC, storing the last-known target of each branch.
- **Misprediction rate** $= \text{mispredicted branches} \div \text{branches}$. Do not confuse it with mispredictions per instruction.
- $\text{CPI} = 1 + \sum(\text{events per instruction} \times \text{cycles each})$.
- Anchor: 100 instructions, 20 branches, 4 mispredicted, 15 load-use → 23 stall cycles → CPI 1.23.

**Causal edges**

- Target lives in instruction bits → known only after decode → without a BTB every taken branch loses 1 cycle.
- BTB row found + predicted taken → next PC chosen during fetch → no bubble.
- Penalty = wrong-path instructions flushed → deeper pipeline → larger penalty → the same accuracy costs more.
- Stalls add into total cycles → total cycles ÷ instructions = CPI → time = instructions × CPI × period.

**Boundary conditions**

- A stale or absent BTB row still costs a flush.
- The additive model assumes in-order, one-at-a-time issue and non-overlapping stalls. Wide or out-of-order machines overlap stalls.

**Next:** *Integrated Trace: A Loop with Every Hazard* (ch06.it05) puts load-use bubbles, branches, and these stall costs into a single cycle-by-cycle trace.
