## Volume, variety and changeovers

### Advance Organizer

**Where you are.** This is Chapter 7, on automation on the floor. You have found bottlenecks. Now you decide **what kind of equipment** should do a task.

**Two refreshers.**

- **Break-even (ch00.it08):** an option with a higher one-time cost and a lower per-unit cost wins only above a certain volume.
- **Bottlenecks (ch07.it02):** the slowest busy step limits the whole line, and work queues in front of it.

**Problem solved.** A vendor says, "Our machine handles each chip for a fraction of the cost." You will be able to ask: at what **volume**, across how many **designs**, and with how much time lost in **switching**?

> [!question] Entry Prediction  
> A factory must put metal lids (heat spreaders) onto 1.5 million packaged chips. It can use people at benches, a reprogrammable robot, or a machine built for one chip design.
>
> The order changes from **one** design to **four**, with the same total number of chips. Which switching point moves more: people versus robot, or robot versus special-built machine? Write down your reason.

> [!check]- Answer & Why  
> **Robot versus special-built machine** moves far more. The special-built machine needs expensive new parts for every design. It recovers that cost only through a small saving on each chip, so it needs many more chips to pay for each extra design. People and robots need much cheaper preparation per design, so the gap between them changes less.

### Concrete-to-Abstract Model

#### A real reversal, then a small case

In 2018, while Tesla was struggling to raise Model 3 output, Elon Musk wrote publicly that excessive automation there had been a mistake, and that "humans are underrated." This was one car plant during one ramp-up. It does not show that automation is bad. It shows that equipment can be a poor **fit** for a task that is still changing.

Now take the lid-attaching job. All numbers here are invented for teaching.

===TAPESTRY_VISUAL placeholder===

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Side-by-side view of a manual bench, a robot cell and a special-built machine, with increasingly large parts highlighted as needing replacement for a new design.](Attachments/ch07_it04_v1.webp)
*The more the equipment is shaped around one design, the more must be rebuilt for the next.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

#### Three new ideas

- **Manual, flexible and dedicated automation fit.** *Manual* means people with simple tools. *Flexible* means equipment that switches designs through a new program and small swapped parts. *Dedicated* means equipment built around one design. **Fit** means matching the option to the job.
- **Changeover time** is the time from the last good unit of one design to the first good unit of the next. It includes swapping parts, loading settings, adjusting and making trial pieces.
- **Product mix** is which designs you make, how many of each, and how often you switch between them.

| Option | One-time equipment cost | One-time cost per design | Per-unit cost | Time per unit | Changeover time |
| --- | --- | --- | --- | --- | --- |
| Manual | $20,000 | $5,000 | $2.00 | 40 s per worker | 5 min |
| Flexible robot | $300,000 | $25,000 | $0.50 | 10 s | 20 min |
| Dedicated machine | $400,000 | $225,000 | $0.20 | 2 s | 8 h |

The "per design" cost pays for **tooling** (holders, grippers and shaped parts made for that design), programs and work instructions.

#### From table to equation

Pick a **planning window**, such as the period the equipment will be used. Let $V$ be the total good units needed in that window, across all designs, and $N$ the number of designs.

$$
\text{Total cost} = F + N \times T + c \times V
$$

Here $F$ is the one-time equipment cost, $T$ the one-time cost per design and $c$ the per-unit cost.

A **crossover volume** is a break-even between two options. Let A have the lower one-time costs and B the lower per-unit cost. Setting their totals equal gives:

$$
V^* = \frac{(F_B - F_A) + N(T_B - T_A)}{c_A - c_B}
$$

For our three options:

| Designs $N$ | Manual to flexible, $V_1$ | Flexible to dedicated, $V_2$ |
| --- | --- | --- |
| 1 | 200,000 | 1,000,000 |
| 4 | 240,000 | 3,000,000 |

Below $V_1$, manual is cheapest. Between $V_1$ and $V_2$, flexible is cheapest. Above $V_2$, dedicated is cheapest.

#### See the crossover move

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" role="img" aria-label="(svg_diagram) Total cost against volume for one design and four designs" style="max-width:100%;height:auto">   
<title>(svg_diagram) Total cost against volume for one design and four designs</title>   
<g stroke="currentColor" stroke-width="1.5" fill="none">   
<path d="M70 30 V330 H650" />   
<path d="M230 330 v5 M390 330 v5 M550 330 v5 M65 210 h5 M65 90 h5" />   
</g>   
<g fill="none" stroke-width="2.5">   
<path d="M70 327 L268 30" stroke="`#d97706`" />   
<path d="M70 291 L630 81" stroke="`#3b82f6`" />   
<path d="M70 255 L630 171" stroke="`#16a34a`" />   
<path d="M70 282 L630 72" stroke="`#3b82f6`" stroke-dasharray="7 5" />   
<path d="M70 174 L630 90" stroke="`#16a34a`" stroke-dasharray="7 5" />   
</g>   
<g stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" fill="none">   
<path d="M230 231 V330 M550 102 V330" />   
</g>   
<g fill="currentColor">   
<circle cx="230" cy="231" r="4.5" />   
<circle cx="550" cy="102" r="4.5" />   
</g>   
<path d="M238 310 H540 M531 305 L540 310 L531 315" stroke="currentColor" stroke-width="1.5" fill="none" />   
<g fill="currentColor" font-family="sans-serif" font-size="13">   
<text x="390" y="303" text-anchor="middle">V₂ moves: 1M → 3M units</text>   
<text x="70" y="347" text-anchor="middle">0</text>   
<text x="230" y="347" text-anchor="middle">1M</text>   
<text x="390" y="347" text-anchor="middle">2M</text>   
<text x="550" y="347" text-anchor="middle">3M</text>   
<text x="60" y="214" text-anchor="end">1M</text>   
<text x="60" y="94" text-anchor="end">2M</text>   
<text x="360" y="376" text-anchor="middle">Total units V in the planning window</text>   
<text x="22" y="180" text-anchor="middle" transform="rotate(-90 22 180)">Total cost (dollars)</text>   
<text x="330" y="42">Manual (1 design)</text>   
<text x="330" y="61">Flexible</text>   
<text x="330" y="80">Dedicated</text>   
<text x="330" y="99">Solid: 1 design. Dashed: 4</text>   
</g>   
<g stroke-width="3">   
<path d="M298 38 H322" stroke="`#d97706`" />   
<path d="M298 57 H322" stroke="`#3b82f6`" />   
<path d="M298 76 H322" stroke="`#16a34a`" />   
</g>   
</svg>

#### Cheapest is not enough: check the rate

Changeovers eat station time. A **batch** is the number of units made between changeovers. With run time $t$, changeover time $C$ and batch size $B$:

$$
\text{average time per unit} = t + \frac{C}{B}
$$

Notice that $N$ and the number of changeovers are different. $N$ drives **tooling money**. Switching back and forth among those designs drives **lost time**.

If this station is the bottleneck, lost time is lost line output. Bigger batches spread a changeover over more units, but they also build up work in progress and make other designs wait.

**Invariant:** choose the option with the lowest total cost **for your volume and mix**, among those that can do the task to the required quality and rate.

#### Count sellable chips, not attempts (link to ch01.it04)

A damaged unit loses the value already built into it. Add the expected loss to $c$:

$$
\text{added cost per unit} \approx \text{chance of damage} \times \text{value at risk}
$$

Suppose a multi-chiplet package is worth $400 at this step. The robot damages 2 in 10,000, and the dedicated machine 10 in 10,000.

- Robot: $0.50 + 0.08 = 0.58$ dollars per unit.
- Dedicated: $0.20 + 0.40 = 0.60$ dollars per unit.

The dedicated machine now costs more one-time **and** more per unit. No volume makes it win on cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task.** Attach lids to 1,500,000 packages. The station has 6,000 working hours, and customers force batches of 600. Ignore damage and breakdowns for now.

**Step 1: Find the required pace.** Why first? An option that cannot deliver is not a real option.

$$
\frac{6{,}000 \times 3{,}600\text{ s}}{1{,}500{,}000} = 14.4\text{ s per unit}
$$

**Step 2: Cost each option.** Why both mixes? To see whether the answer depends on the number of designs.

| Option | 1 design | 4 designs |
| --- | --- | --- |
| Manual | $3,025,000 | $3,040,000 |
| Flexible | $1,075,000 | **$1,150,000** |
| Dedicated | **$925,000** | $1,600,000 |

With one design, dedicated saves $150,000. With four, flexible saves $450,000.

**Step 3: Check pace with changeovers.** Why? The advertised speed leaves them out.

- Flexible: $10 + 1{,}200/600 = 12$ s. It passes.
- Dedicated: $2 + 28{,}800/600 = 50$ s. It fails.
- Manual: $40 + 300/600 = 40.5$ s per worker. It needs 3 workers side by side.

For one design run continuously, the batch-of-600 rule would not apply, and dedicated would easily meet the pace.

**Step 4: Conclude with conditions.** For four designs in batches of 600, choose flexible. The machine that is fastest while running is the slowest here once switching is counted.

#### Faded practice

> [!question] Your turn  
> Keep 1,500,000 units and the 14.4 s requirement. There are now **2 designs**, run in batches of **2,000**.
>
> 1. Compute $V_2$.
> 2. Compute the total cost of flexible and dedicated.
> 3. Check the average time per unit for both.
> 4. Choose, and say how secure the choice is.

> [!check]- Answer & Why
>
> 1. $V_2 = (100{,}000 + 2 \times 200{,}000)/0.30 \approx 1{,}666{,}667$ units. Your volume is below it, so flexible should be cheaper.
> 2. Flexible: $350{,}000 + 750{,}000 = \$1{,}100{,}000$. Dedicated: $850{,}000 + 300{,}000 = \$1{,}150{,}000$.
> 3. Flexible: $10 + 1{,}200/2{,}000 = 10.6$ s, which passes. Dedicated: $2 + 28{,}800/2{,}000 = 16.4$ s, which fails.
> 4. **Flexible.** The cost lead is only $50,000, so a somewhat higher volume could reverse the cost result. Dedicated would still need larger batches or shorter changeovers to meet the pace.

#### Misconception repair

**"Automation pays off equally at any volume and variety."**

It does not. At 100,000 units of one design, the totals are $225,000 manual, $375,000 flexible and $645,000 dedicated. At 1,500,000 units, dedicated wins with one design and flexible wins with four. Each of the three can be the right answer.

Full automation therefore does not automatically beat a person's flexibility. The reverse is not automatic either. Some tasks need precision or cleanliness that hands cannot provide, and then manual work is not a candidate at any volume.

**"A worker is just a slow robot."**

If that were true, only speed and per-unit cost would differ. But the options also differ in how they take on **change**. Given a new design or a bent lid, a trained person can often notice the problem and adjust with brief instructions. A robot handles the variation and exceptions that its sensors and program were built to handle. People also vary from unit to unit and here cost the most per unit, so this flexibility has a price.

**Two related traps.**

- **A new node name** does not mean a chip is proportionally cheaper or faster. If moving to it changes the package size or layout, this station may also need new tooling.
- **A digital twin** that leaves out changeovers will report 2 s per unit for the dedicated machine, not 50 s. That is a missing-mechanism error. Live data can reveal the gap, but tuning the run time to hide it will not make the model valid for another batch size. The model needs the changeover mechanism.

### Exit Check (Production & Transfer)

> [!question] Evaluate this pitch  
> A vendor says: "Our dedicated chiplet-placing line cuts cost per package from $0.90 to $0.30. It is clearly the better buy."
>
> You learn the following:
>
|  | Flexible | Dedicated |
| --- | --- | --- |
| One-time equipment | $500,000 | $800,000 |
| One-time per design | $40,000 | $340,000 |
| Run time | 12 s | 3 s |
| Changeover | 30 min | 6 h |
>
> The window needs 3,000,000 packages, in batches of 1,000, at an average of no more than 15 s per unit. The pitch assumes one design, but the chip roadmap shows **six**.
>
> 1. Which is cheaper with one design, and with six?
> 2. At how many designs does the cost choice flip?
> 3. Which option meets the pace?
> 4. Explain causally why design changes hurt the dedicated case, and name what the pitch left out.

> [!check]- Answer & Why  
> **1.** With one design, flexible costs $3,240,000 and dedicated $2,040,000, so dedicated is $1,200,000 cheaper. With six, flexible costs $3,440,000 and dedicated $3,740,000, so flexible is $300,000 cheaper.
>
> **2.** Set $V_2 = 3{,}000{,}000$:
>
> $$
> 3{,}000{,}000 = \frac{300{,}000 + 300{,}000N}{0.60}
> $$
>
> This gives $N = 5$. The two cost the same at five designs.
>
> **3.** Flexible: $12 + 1{,}800/1{,}000 = 13.8$ s, which passes. Dedicated: $3 + 21{,}600/1{,}000 = 24.6$ s, which fails. It would need batches of at least 1,800.
>
> **4.** Each new design adds $300,000 more tooling cost to dedicated than to flexible. The $0.60 saving per package must recover it, so each design raises the crossover by 500,000 units. Separately, long changeovers consume station time.
>
> The pitch left out the number of designs, one-time costs, volume, batch size, changeover time and damage rates. A useful follow-up is whether chiplet products can share one package outline and holder, which could lower the tooling cost per design.

### Retention Anchors

**Core primitives**

- **Manual:** lowest one-time cost here, highest per-unit cost.
- **Flexible:** pays more once so that switching designs stays fairly cheap and quick.
- **Dedicated:** pays heavily for design-specific equipment to get a low per-unit cost.
- **Changeover time:** last good unit of one design to first good unit of the next.
- **Product mix:** which designs, how much of each, and how often you switch.

**Causal edges**

- More designs → more tooling cost → higher crossover volume when the low-per-unit option also has the higher cost per design.
- More changeovers → less production time → a cheaper option may miss the required pace.
- Bigger batches → less changeover time per unit → more work in progress and waiting.
- More damage on valuable packages → higher real per-unit cost → the winner can change.

**Boundary conditions**

- The formula assumes a fixed $F$, the same $T$ for each design and a constant $c$.
- A crossover exists as described only if the higher one-time option also has a lower per-unit cost.
- A middle option has a winning range only if $V_1 < V_2$.
- Capacity, quality and precision can rule out the cheapest option.
- A roadmap's number of designs is a forecast, so test the choice against more than one value.

**Next Steps:** ch07.it05, People in the loop.

<!-- Repairs: visual kind set to "comparison"; stray backticks removed from SVG stroke colors; Exit Check table moved inside its callout. -->
