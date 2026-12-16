## Average Access Time and Multi-Level Caches

### Advance Organizer

**Where you are:** Chapter 7, unit 47 of 55. You can already decide whether one access hits or misses. This unit turns those outcomes into a **cost**, so you can compare two designs with numbers.

**Refreshers:**

- A miss can be **compulsory** (first touch of a block), **capacity** (the working set does not fit), or **conflict** (blocks collide in one set).
- A **write-back** cache marks a changed line as **dirty** and writes it to memory only when the line is evicted.
- From the branch target buffer unit, **effective CPI** is the base CPI plus the average stall cycles added per instruction.

**Terms for this unit:**

- **L1** is the small, fast cache closest to the processor. **L2** is a larger, slower cache that is checked only when L1 misses.
- **Hit time** is the time to look in a cache and get the data when it is there.
- **Miss rate** is misses divided by accesses. A 5% miss rate means a 95% hit rate.

> [!question] Entry Prediction  
> A cache hit takes 1 cycle. 95% of accesses hit. A miss costs 100 cycles **on top of** that 1 cycle. Is the average cost per access closest to 1.05, 5, 6, or 95 cycles? Write down your choice and your reason.

> [!check]- Answer & Why  
> **6 cycles.** All accesses pay the 1-cycle lookup. In addition, 5 out of every 100 pay 100 more cycles, which spreads to 5 extra cycles per access. The total is $1 + 5 = 6$. Misses are rare, but each one is so expensive that they account for most of the time.

### Concrete-to-Abstract Model

#### Grounded case: count 1000 accesses

| What happens | How many accesses | Cycles each | Total cycles |
| --- | --- | --- | --- |
| Look in the cache | 1000 | 1 | 1000 |
| Miss, so also go to main memory | 50 | 100 | 5000 |
| **All** |  |  | **6000** |

The average is $6000 / 1000 = 6$ cycles.

The **miss penalty** is the *extra* time a miss costs beyond the hit time, here 100 cycles. The **average memory access time (AMAT)** is the weighted average you just computed:

$$
\text{AMAT} = \text{hit time} + \text{miss rate} \times \text{miss penalty}
$$

$$
\text{AMAT} = 1 + 0.05 \times 100 = 6 \text{ cycles}
$$

The hit time is not multiplied by 95%, because misses also had to look in the cache before discovering they missed.

#### Now add an L2

Keep the same L1. Add an L2 that takes 10 cycles to check. Of the accesses that **reach L2**, half miss there and continue to main memory for another 100 cycles.

```mermaid
flowchart LR
    CPU["Processor: 1000 accesses"] --> L1["L1 lookup: 1 cycle<br/>paid by all 1000"]
    L1 -->|"950 hit"| D1["Done: 1 cycle total"]
    L1 -->|"50 miss"| L2["L2 lookup: +10 cycles<br/>paid by 50"]
    L2 -->|"25 hit"| D2["Done: 11 cycles total"]
    L2 -->|"25 miss"| MEM["Main memory: +100 cycles<br/>paid by 25"]
    MEM --> D3["Done: 111 cycles total"]
```

Total cycles are $1000 \times 1 + 50 \times 10 + 25 \times 100 = 4000$, so AMAT is **4 cycles** instead of 6.

L2 has two different miss rates, depending on what you divide by:

| Name | Question it answers | Here |
| --- | --- | --- |
| **Local** miss rate | Of the accesses that reached L2, what fraction missed? | $25/50 = 50\%$ |
| **Global** miss rate | Of all accesses from the processor, what fraction missed L2 too? | $25/1000 = 2.5\%$ |

The global rate is the product of the miss rates along the path: $0.05 \times 0.50 = 0.025$.

#### The general rule

The L1 miss penalty is now itself an average access time, this time for L2 and everything behind it:

$$
\text{AMAT} = t_{L1} + m_{L1} \times (t_{L2} + m_{L2,\text{local}} \times t_{mem})
$$

Here $t$ means time and $m$ means miss rate. With the numbers above, $1 + 0.05 \times (10 + 0.5 \times 100) = 4$.

**Invariant:** every access that reaches a level pays that level's time, and only the misses travel farther.

#### From access time to CPI

A pipeline's base CPI already includes the 1-cycle hits in IF and MEM. Only the **miss penalties** add stalls:

$$
\text{stall cycles per instruction} = \text{accesses per instruction} \times \text{miss rate} \times \text{miss penalty}
$$

Every instruction makes one access to be fetched. A load or store makes a second access for its data. This has the same shape as branch cost: how often the event happens per instruction, times what it costs.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: pick a design

**Given:**

- Base CPI is 1.2, including hazard and branch stalls but assuming all cache accesses hit.
- 30% of instructions are loads or stores.
- There are separate L1 caches for instructions and data. The instruction miss rate is 1% and the data miss rate is 5%.
- Main memory costs 100 ns. The clock period is 1 ns, so that is 100 cycles.

**Step 1: cost of the current design.**

| Source | Calculation | Added CPI |
| --- | --- | --- |
| Instruction misses | $1 \times 0.01 \times 100$ | 1.0 |
| Data misses | $0.3 \times 0.05 \times 100$ | 1.5 |

CPI is $1.2 + 1.0 + 1.5 = 3.7$. *Why:* stalls from separate causes add, because this processor waits for each one in turn.

**Step 2: Design X adds an L2** (10 cycles, 50% local miss rate for both instructions and data).

The L1 miss penalty becomes $10 + 0.5 \times 100 = 60$ cycles.

CPI is $1.2 + (0.01 \times 60) + (0.3 \times 0.05 \times 60) = 1.2 + 0.6 + 0.9 = 2.7$.

*Why:* L2 leaves the number of L1 misses unchanged and makes the average L1 miss cheaper.

**Step 3: Design Y instead enlarges L1.** The miss rates fall to 0.6% (instructions) and 3% (data), but the slower L1 forces a 1.25 ns clock.

The memory penalty is now $100 / 1.25 = 80$ cycles. *Why:* memory still takes 100 ns, and each cycle is longer.

CPI is $1.2 + (0.006 \times 80) + (0.3 \times 0.03 \times 80) = 1.2 + 0.48 + 0.72 = 2.4$.

**Step 4: compare time, using time = instructions × CPI × period.** Both designs run the same instructions.

| Design | CPI | Period | Time per instruction |
| --- | --- | --- | --- |
| Current | 3.7 | 1 ns | 3.70 ns |
| **X: add L2** | 2.7 | 1 ns | **2.70 ns** |
| Y: bigger L1 | 2.4 | 1.25 ns | 3.00 ns |

**Choose X.** Y has the lower CPI but is slower, because every instruction pays for its longer clock.

#### Faded example

> [!question] Complete steps 2 to 4  
> L1 hit time is 1 cycle and its data miss rate is 8%. L2 takes 12 cycles and has a 25% local miss rate. Memory costs 200 cycles. Base CPI is 1.0, 25% of instructions are loads or stores, and instruction fetches always hit.
>
> 1. L1 miss penalty $= 12 + 0.25 \times 200 = 62$ cycles.
> 2. AMAT for data $=$ ____
> 3. L2 global miss rate $=$ ____
> 4. CPI $=$ ____

> [!check]- Answer & Why  
> 2. $1 + 0.08 \times 62 = 5.96$ cycles. Only the 8% that miss L1 pay the 62.  
> 3. $0.08 \times 0.25 = 0.02 = 2\%$. An access must miss both levels to reach memory.  
> 4. $1.0 + 0.25 \times 0.08 \times 62 = 2.24$. Multiply by 0.25 because only loads and stores access data. The 1-cycle hit is already in the base CPI, so do not add 5.96.

#### Misconception repair

**"A 95% hit rate costs only about 5% more than a perfect cache."** This compares how *often* misses happen and ignores how *much* each costs. In the anchor case, AMAT is 6 cycles against 1, which is **500% more**. Program time grows by less, since not every cycle is a memory access, but it is still large: in the worked example, CPI rose from 1.2 to 3.7, about 3.1 times as much.

**"An L2 with a 50% local miss rate is useless."** L2 only sees accesses that L1 already failed to serve, so the easiest reuse has been filtered out and a high local rate is unsurprising. What matters is whether checking L2 costs less than it saves. In the anchor case it cuts AMAT from 6 to 4.

An L2 is not automatically useful, though. It lowers AMAT only if

$$
t_{L2} + m_{L2,\text{local}} \times t_{mem} < t_{mem}
$$

With 10 and 100 cycles, the local miss rate must be below 90%. At 95%, the average L1 miss would cost $10 + 95 = 105$ cycles, which is worse than going straight to memory.

#### Which term does a design change affect?

| Change | What can improve | What can get worse |
| --- | --- | --- |
| Larger L1 | Fewer capacity misses | Longer hit time |
| More ways | Fewer conflict misses | Longer hit time |
| Larger block | Fewer compulsory misses, through spatial locality | Larger miss penalty, possibly more conflict or capacity misses |
| Add L2 | Smaller L1 miss penalty | Extra lookup time on accesses that miss both, plus chip area |

#### Where the simple model breaks

- **The processor must wait on every miss.** An *out-of-order* core can keep executing later instructions that do not need the missing data, and several misses can be in progress at once. Part of the penalty is then hidden, so adding full penalties tends to overestimate CPI.
- **Write-backs can add cost.** Suppose 20% of misses evict a dirty line, and writing it back takes another 100 cycles that the processor must wait for. The average penalty is then $100 + 0.2 \times 100 = 120$ cycles.
- **Miss rates belong to a particular program and cache design.** Changing L1 changes which accesses reach L2, so you cannot assume L2's local miss rate stays the same.
- **Hits longer than the pipeline allows also stall.** If a data hit needs extra cycles, add those stalls to CPI separately.

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] Causal explanation  
> A teammate says, "Our L2 misses 60% of the time, so remove it." L2 takes 8 cycles and memory takes 120. Explain whether removing it helps, and why.

> [!check]- Answer & Why  
> Removing it would hurt. With L2, the average L1 miss costs $8 + 0.6 \times 120 = 80$ cycles. Without L2, it costs 120. The 60% is a **local** rate: the other 40% of accesses reaching L2 avoid the trip to memory, and that saving far exceeds the 8-cycle check paid by every access that reaches L2.

> [!question] Novel application  
> A processor has base CPI 1.0 and a 0.5 ns clock. Memory takes 60 ns. 35% of instructions access data, the L1 data miss rate is 4%, and instruction fetches always hit.
>
> - **Design P:** add an L2 with an 8-cycle access time and a 60% local miss rate.
> - **Design Q:** no L2. Use a better L1 with a 2% miss rate, which stretches the clock to 0.6 ns. Base CPI is unchanged.
>
> Find each design's CPI and time per instruction, and choose one. Also give P's L2 global miss rate, and name one reason a real processor's CPI might be lower than your estimate.

> [!check]- Answer & Why  
> **P:** memory is $60 / 0.5 = 120$ cycles. The L1 miss penalty is $8 + 0.6 \times 120 = 80$. CPI is $1.0 + 0.35 \times 0.04 \times 80 = 2.12$. Time is $2.12 \times 0.5 = 1.06$ ns.
>
> **Q:** memory is $60 / 0.6 = 100$ cycles. CPI is $1.0 + 0.35 \times 0.02 \times 100 = 1.70$. Time is $1.70 \times 0.6 = 1.02$ ns.
>
> **Choose Q**, which is about 4% faster. Its halved miss rate saves more than the slower clock costs. This differs from the worked example, so "add an L2" is not a rule: compute the time.
>
> **P's global L2 miss rate:** $0.04 \times 0.6 = 2.4\%$.
>
> **Why real CPI might be lower:** an out-of-order core can do independent work during a miss or overlap several misses. This could also change which design wins, so a close result like this one should be checked by simulation or measurement.

### Retention Anchors

**Core primitives**

- **AMAT** = hit time + miss rate × miss penalty.
- **Miss penalty** = the extra time beyond the hit time.
- **Local miss rate** = misses ÷ accesses reaching that level.
- **Global miss rate** = misses ÷ all processor accesses.

**Causal edges**

- A rare miss with a large penalty can dominate the average.
- L2 lowers the L1 miss penalty.
- Miss stalls per instruction add to base CPI.
- A change that lowers miss rate but lengthens the clock must be judged by **CPI × period**.

**Boundary conditions**

- Adding full penalties assumes the processor waits on every miss.
- The two-level formula assumes L2 is checked after L1 misses, and memory after L2 misses.
- Write-back waits and longer hit times must be counted if they stall the processor.

**Anchor to remember:** 1-cycle hit, 5% miss rate, 100-cycle penalty gives **6 cycles**. Add a 10-cycle L2 with a 50% local miss rate and it becomes **4 cycles**.
