## Time, Clock Rates, and Weighted Averages

### Advance Organizer

**Where you are.** This is the last pre-training unit before you start building circuits. You can already trace which addresses a loop visits. Now you will learn to say **how long** things take.

**What you bring:**

- **Arithmetic:** you can divide, find a remainder, and turn a percentage into a decimal (90% = 0.9).
- **Linear equations:** you can rearrange something like $4 + 100f = 9$ to find $f$.

**The problem this solves.** To compare two hardware designs, you need to answer three questions:

1. How long is one hardware time step?
2. How many of those steps does a given delay use up?
3. What does an operation cost *typically*, when it is sometimes fast and sometimes slow?

> [!question] Entry Prediction  
> A program reads memory 1,000 times. **950 reads take 2 ns** each and **50 reads take 100 ns** each. (An "ns" is a very short unit of time, defined below.)
>
> Which is closest to the average time per read? Commit to one before opening the answer.
>
> (a) 2 ns (b) 7 ns (c) 51 ns

> [!check]- Answer & Why  
> **(b).** The total time is $950 \times 2 + 50 \times 100 = 6900$ ns. Shared over 1,000 reads, that is **6.9 ns**.
>
> - **51 ns** is the halfway point between 2 and 100. It treats the two kinds of read as equally common, but fast reads happen 19 times as often.
> - **2 ns** ignores the slow reads. They are rare, but they contribute 5,000 of the 6,900 ns.

---

### Concrete-to-Abstract Model

#### 1. A trip you can count

Your trip takes **20 minutes on nine days out of ten** and **70 minutes on the tenth**.

| Kind of day | How many days | Minutes each | Minutes in total |
| --- | --- | --- | --- |
| Normal | 9 | 20 | 180 |
| Bad | 1 | 70 | 70 |
| **All** | **10** |  | **250** |

The average is the total shared equally over all the days: $250 \div 10 = 25$ minutes.

You can get the same result using **fractions**. Normal days are $9/10 = 0.9$ of all days, and bad days are $0.1$:

$$
0.9 \times 20 + 0.1 \times 70 = 18 + 7 = 25
$$

This is a **weighted average**: each cost counts in proportion to how often it happens. That proportion is its **weight**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>Weighted average compared with midpoint (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle">Weighted average vs. midpoint (svg_diagram)</text>  
<line x1="60" y1="80" x2="580" y2="80" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="80" r="12" />  
<circle cx="580" cy="80" r="5" />  
<text x="60" y="55" text-anchor="middle">20 min, 9 days</text>  
<text x="580" y="55" text-anchor="middle">70 min, 1 day</text>  
<path d="M112 84 L104 102 L120 102 Z" />  
<text x="112" y="120" text-anchor="middle">average 25</text>  
<line x1="320" y1="65" x2="320" y2="102" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4" />  
<text x="320" y="120" text-anchor="middle">midpoint 45 (not the average here)</text>  
</svg>

Picture the line as a seesaw. The heavier end (nine days) pulls the balance point toward itself.

#### 2. Very short times

Hardware works in tiny fractions of a second, so we need smaller units.

| Unit | Symbol | How many fit in 1 second |
| --- | --- | --- |
| second | s | 1 |
| **nanosecond** | ns | 1,000,000,000 (one billion) |
| **picosecond** | ps | 1,000,000,000,000 (one trillion) |

The key step is **1 ns = 1,000 ps**. So $0.5$ ns is $500$ ps, and $250$ ps is $0.25$ ns.

#### 3. The clock

A computer's **clock** produces a steady, repeating tick that paces the hardware's steps.

- A **cycle** is the stretch from one tick to the next.
- The **clock period** is how long one cycle lasts.
- The **clock rate**, or **frequency**, is how many cycles happen per second. It is measured in hertz (Hz). **1 GHz** (gigahertz) means one billion cycles per second.

At 2 GHz, two billion equal cycles share one second. One second is one billion ns, so each cycle gets

$$
\frac{1{,}000{,}000{,}000 \text{ ns}}{2{,}000{,}000{,}000 \text{ cycles}} = 0.5 \text{ ns per cycle}
$$

The billions cancel, which gives a shortcut:

$$
\text{period in ns} = \frac{1}{\text{rate in GHz}}
$$

| Clock rate | Period in ns | Period in ps |
| --- | --- | --- |
| 1 GHz | 1 | 1,000 |
| 2 GHz | 0.5 | 500 |
| 4 GHz | 0.25 | 250 |

A faster clock means **more** ticks per second, so each cycle is **shorter**.

#### 4. Turning a delay into a cycle count

A **delay** is the time something takes to produce its result. In this unit we assume that the delay starts exactly on a tick, and that the result can only be used on a tick.

Take a 1,300 ps delay on a 2 GHz clock (500 ps period). Division gives **2 full periods, remainder 300 ps**. The leftover 300 ps still needs a third cycle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 160" role="img" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>A 1300 ps delay occupies three 500 ps cycles (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle">1300 ps delay on a 500 ps clock (svg_diagram)</text>  
<rect x="60" y="48" width="442" height="16" opacity="0.6" />  
<text x="281" y="40" text-anchor="middle">delay: 1300 ps</text>  
<rect x="502" y="48" width="68" height="16" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="536" y="40" text-anchor="middle">waiting</text>  
<line x1="60" y1="95" x2="570" y2="95" stroke="currentColor" stroke-width="2" />  
<path d="M60 75 V110 M230 75 V110 M400 75 V110 M570 75 V110" stroke="currentColor" stroke-width="2" />  
<text x="60" y="128" text-anchor="middle">0 ps</text>  
<text x="230" y="128" text-anchor="middle">500 ps</text>  
<text x="400" y="128" text-anchor="middle">1000 ps</text>  
<text x="570" y="128" text-anchor="middle">1500 ps</text>  
<text x="145" y="150" text-anchor="middle">cycle 1</text>  
<text x="315" y="150" text-anchor="middle">cycle 2</text>  
<text x="485" y="150" text-anchor="middle">cycle 3</text>  
</svg>

So the rule is: **divide the delay by the period, and if there is any remainder, round up.** An exact division needs no rounding: $1000 \div 500 = 2$ cycles.

#### 5. The whole chain

```mermaid
flowchart TD
    A["Clock rate in GHz"] -->|"1 ÷ rate"| B["Period in ns"]
    B --> D["Delay ÷ period, round up"]
    C["Delay of each case in ns"] --> D
    D --> E["Cycles for each case"]
    F["Count of each case"] -->|"count ÷ total"| G["Fraction of each case"]
    E --> H["Add up: fraction × cycles"]
    G --> H
    H --> I["Average cycles"]
    I -->|"× period"| J["Average time in ns"]
```

**What always holds:**

- Period (ns) × rate (GHz) = 1.
- The fractions of all the cases add to 1.
- Average = (fraction × cost) for each case, all added together.
- The average lies between the smallest and largest cost.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** a 2 GHz clock. Out of 200 memory reads, 180 take 1.5 ns and 20 take 60 ns. Find the average cost in cycles and in ns.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Period | $1 \div 2 = 0.5$ ns | Cycles can't be counted until you know how long one is. |
| 2. Fast cycles | $1.5 \div 0.5 = 3$ | Exact division, so no rounding. |
| 3. Slow cycles | $60 \div 0.5 = 120$ | Same rule, applied to the other case. |
| 4. Fractions | $180/200 = 0.9$ and $20/200 = 0.1$ | These are the weights. Check: they add to 1. |
| 5. Weighted average | $0.9 \times 3 + 0.1 \times 120 = 2.7 + 12 = 14.7$ cycles | Each cost counts as often as it happens. |
| 6. Back to time | $14.7 \times 0.5 = 7.35$ ns | Cycles × time per cycle = time. |

**Check by totals:** $(180 \times 1.5 + 20 \times 60) \div 200 = 1470 \div 200 = 7.35$ ns. ✓

An average of 14.7 cycles is fine even though no single read takes 14.7 cycles. **Round each case's delay up, but don't round the average.**

#### Faded example

> [!question] Your turn: fill in the blanks  
> **Given:** a 4 GHz clock. Out of 500 reads, 400 take 0.7 ns and 100 take 12 ns.
>
> 1. Period = $1 \div 4 = 0.25$ ns *(done for you)*
> 2. Fast cycles = ______
> 3. Slow cycles = ______
> 4. Fractions = ______ and ______
> 5. Average cycles = ______
> 6. Average time = ______ ns

> [!check]- Answer & Why  
> 2. $0.7 \div 0.25 = 2.8$, so round up to **3 cycles**. After 2 cycles only 0.5 ns has passed, and the result isn't ready.  
> 3. $12 \div 0.25 = $ **48 cycles**, an exact division.  
> 4. $400/500 = $ **0.8** and $100/500 = $ **0.2**.  
> 5. $0.8 \times 3 + 0.2 \times 48 = 2.4 + 9.6 = $ **12 cycles**.  
> 6. $12 \times 0.25 = $ **3 ns**.
>
> If you average the raw delays you get $0.8 \times 0.7 + 0.2 \times 12 = 2.96$ ns. The gap from 3 ns is the time spent waiting for the next tick on fast reads.

#### Misconception repair: "the average is halfway between fast and slow"

**This is false in general.** Test it on the trip. If the average really were 45 minutes, ten days would total $10 \times 45 = 450$ minutes. You actually travelled 250.

Keep the two costs the same and change only **how often** the bad day happens:

| Bad days out of 10 | Average (min) | Midpoint (min) |
| --- | --- | --- |
| 0 | 20 | 45 |
| 1 | 25 | 45 |
| **5** | **45** | 45 |
| 9 | 65 | 45 |
| 10 | 70 | 45 |

The midpoint is correct **only for a 50/50 mix**. It never looks at the counts, so it cannot respond when they change.

#### A second trap: rounding cycles to the nearest whole number

A delay of 2.2 periods needs **3** cycles, not 2. At the second tick, the result still isn't ready.

#### Where the model stops

- **An average hides the worst case.** The trip averages 25 minutes, but leaving only 25 minutes makes you 45 minutes late on a bad day.
- **An average belongs to the mix you measured.** A different program or a different month can have different fractions, and therefore a different average.
- **The period rule describes one clock rate.** Real processors can change their clock rate while running, for example to save power. Calculate each stretch with the rate in effect then.
- **Not every delay is fixed in nanoseconds.** Some steps are fixed in *cycles*, so their time shrinks when the clock speeds up. Check which kind you were given.

---

### Exit Check (Production & Transfer)

Answer on paper before opening any key.

> [!question] 1. Explain the cause  
> A friend says: "A fast read costs 2 cycles and a slow one costs 100, so a typical read costs 51."
>
> (a) Why is this unjustified, and when would it be right?
>
> (b) Why does a fixed 40 ns delay cost more cycles at 4 GHz than at 2 GHz?

> [!check]- Answer & Why  
> **(a)** The claim leaves out how often each kind of read happens. The average is the total cost divided by the number of reads, so the more common kind contributes more copies of its cost to the total. The value 51 is right only if half the reads are fast and half are slow.
>
> **(b)** At 4 GHz each cycle is 0.25 ns instead of 0.5 ns. The delay is still 40 ns, so more of the shorter cycles are needed to cover it: $40 \div 0.25 = 160$ cycles, compared with $40 \div 0.5 = 80$. The delay itself has not become slower in time.

> [!question] 2. Apply it to a loop  
> A loop reads 32 array elements, each 4 bytes, in order, starting at address `0x1000`. The clock is **2.5 GHz**.
>
> Assume this rule: the first read in each 16-byte block (blocks start at `0x1000`, `0x1010`, and so on) takes **40 ns**. Every other read takes **1 ns**.
>
> Find the average cycles per read, the average time per read, and the longest single read.

> [!check]- Answer & Why
>
> - **Counts:** $32 \times 4 = 128$ bytes, which is $128 \div 16 = 8$ blocks. So there are **8 slow** reads and $32 - 8 = $ **24 fast** reads. The address trace gives you the mix.
> - **Period:** $1 \div 2.5 = 0.4$ ns.
> - **Cycles:** slow is $40 \div 0.4 = 100$. Fast is $1 \div 0.4 = 2.5$, rounded up to **3**.
> - **Fractions:** $8/32 = 0.25$ and $24/32 = 0.75$.
> - **Average:** $0.25 \times 100 + 0.75 \times 3 = 25 + 2.25 = $ **27.25 cycles**, which is $27.25 \times 0.4 = $ **10.9 ns**.
> - **Longest read:** **100 cycles (40 ns)**. The average does not reveal this.

> [!question] 3. Work backwards  
> A fast read costs 4 cycles and a slow read costs 104. You need an average of **9 cycles or less**. What is the largest fraction of reads that may be slow?

> [!check]- Answer & Why  
> Let $f$ be the slow fraction. The fast fraction must then be $1 - f$, because the two add to 1.
>
> $$
> 4(1 - f) + 104f = 9
> $$
>
>
>
> $$
> 4 + 100f = 9
> $$
>
>
>
> $$
> f = 0.05
> $$
>
> At most **5%** of reads may be slow. Each slow read costs an *extra* 100 cycles, so every additional 1% of slow reads adds 1 cycle to the average. That is why a rare event can matter so much.

---

### Retention Anchors

**Core primitives**

- 1 ns = 1,000 ps, and 1 s = 1,000,000,000 ns.
- Period (ns) = 1 ÷ rate (GHz). So 2 GHz means 0.5 ns, or 500 ps.
- Cycles = delay ÷ period, rounded up (under this unit's tick assumption).
- Weighted average = the sum of fraction × cost.

**Causal edges**

- Higher clock rate → shorter period → more cycles for the same delay in ns.
- More frequent case → larger weight → average pulled toward its cost.
- Rare but very costly case → can still dominate the total.

**Boundary conditions**

- The midpoint equals the average of two costs only when they occur equally often.
- An average does not tell you the worst case.
- An average is only as representative as the mix it was measured on.

**Next:** you begin building the hardware itself, starting with switches and signals.
