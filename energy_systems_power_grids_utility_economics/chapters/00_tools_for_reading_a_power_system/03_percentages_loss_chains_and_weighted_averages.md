## Percentages, Loss Chains and Weighted Averages

### Advance Organizer

**Goal.** Work out how much energy survives several losses in a row, and combine two rates according to how big each share is.

**Prerequisite refreshers**

- **Calculator arithmetic:** you only need to add, subtract, multiply and divide.
- **Rearranging one equation:** if $\text{out} = 0.8 \times \text{in}$ and you know the output, then $\text{in} = \text{out} / 0.8$.

**When this applies.** Use it when a proposal, outage report, storage claim or utility price filing gives you percentages. All case figures below are invented for teaching.

> [!question] Entry Prediction  
> A blackout report says a grid was supplying 2,000 MW of customer demand. A first fault cut off **40%** of it. A second fault then cut off **25% of what was still connected**. A news summary says "65% of demand was lost."
>
> Is the summary right? Write down your number before opening the answer.

> [!check]- Answer & Why  
> **No. The loss was 55%.**
>
> The first fault removes $0.40 \times 2000 = 800$ MW, leaving 1,200 MW. The second removes a quarter of **1,200**, which is 300 MW. The total lost is 1,100 MW, and $1100/2000 = 55\%$.
>
> Adding 40% and 25% assumes the second fault also cut a quarter of the original 2,000 MW. It could not, because 800 MW of that was already gone.

### Conceptual Why + Worked Example

#### Step 1: A percentage is a ratio with a base

**Percent** means "per hundred", so $40\% = 40/100 = 0.40$. A percentage is always a percentage *of something*. That something is the **base**.

$$
\text{percentage} = \frac{\text{part}}{\text{base}} \times 100\%
$$

**Worked case.** A power line receives 500 MWh, and 475 MWh comes out the far end.

| Quantity | Working | Why |
| --- | --- | --- |
| Energy lost | $500 - 475 = 25$ MWh | What went in but did not come out |
| Loss fraction | $25/500 = 0.05 = 5\%$ | The base is what **entered** the line |
| Survival fraction | $475/500 = 0.95 = 95\%$ | What you still have |

For one stage, survival = $1 - \text{loss}$. When energy is converted from one form to another, the survival percentage is usually called the **efficiency**: useful energy out divided by energy in.

#### Step 2: Along a chain, multiply the survival fractions

A **chain** is a set of stages that the same energy passes through one after another. In this case:

1. A power plant turns fuel into electricity at 50% efficiency.
2. Long-distance (**transmission**) lines lose 4%.
3. Local (**distribution**) lines lose 10%.

The plant starts with 1,000 MWh of fuel energy.

```mermaid
flowchart TD
    A["Fuel: 1,000 MWh"] -->|"keep 0.50"| B["Leaves plant: 500 MWh"]
    A -.-> L1["Lost at plant: 500 MWh"]
    B -->|"keep 0.96"| C["After long lines: 480 MWh"]
    B -.-> L2["Lost in long lines: 20 MWh"]
    C -->|"keep 0.90"| D["Reaches customers: 432 MWh"]
    C -.-> L3["Lost in local lines: 48 MWh"]
```

$$
1000 \times 0.50 \times 0.96 \times 0.90 = 432 \text{ MWh}
$$

**Why multiply?** Each stage can only take a share of what actually reaches it. The 4% is 4% of 500 MWh, not of the original 1,000 MWh.

- **Overall survival:** $0.50 \times 0.96 \times 0.90 = 0.432 = 43.2\%$
- **Overall loss:** $1 - 0.432 = 56.8\%$
- **Naive adding:** $50 + 4 + 10 = 64\%$ lost, which predicts only 360 MWh. It misses 72 MWh.

**Running it backwards.** To deliver 216 MWh through the same chain, solve $216 = \text{fuel} \times 0.432$. The answer is $\text{fuel} = 216/0.432 = 500$ MWh.

#### Step 3: Combine two rates using their shares

A utility buys 1,000 MWh. It gets 800 MWh at $40 per MWh, and 200 MWh of emergency supply at $200 per MWh. What is the price per MWh overall?

| Block | Energy | Price | Money paid |
| --- | --- | --- | --- |
| Normal | 800 MWh | $40/MWh | $32,000 |
| Emergency | 200 MWh | $200/MWh | $40,000 |
| **Total** | **1,000 MWh** | **$72/MWh** | **$72,000** |

The overall price has to be total money divided by total energy: $72{,}000 / 1{,}000 = 72$. The shortcut gives the same result:

$$
\text{weighted average} = (\text{share}_1 \times \text{rate}_1) + (\text{share}_2 \times \text{rate}_2)
$$

$$
0.80 \times 40 + 0.20 \times 200 = 32 + 40 = 72
$$

A **weighted average** lets each rate count in proportion to its share. The shares must add to 1. The simple midpoint, $(40+200)/2 = 120$, pretends that half the energy was emergency supply.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Blended price shown as two blocks, width for share and height for price (svg_diagram)" width="100%">  
 <title>Blended price by share (svg_diagram)</title>  
 <rect x="80" y="220" width="400" height="40" fill="`#4a90d9`" fill-opacity="0.45" stroke="currentColor" />  
 <rect x="480" y="60" width="100" height="200" fill="`#e08a3c`" fill-opacity="0.55" stroke="currentColor" />  
 <line x1="80" y1="50" x2="80" y2="260" stroke="currentColor" />  
 <line x1="80" y1="260" x2="590" y2="260" stroke="currentColor" />  
 <line x1="80" y1="188" x2="580" y2="188" stroke="currentColor" stroke-width="2.5" stroke-dasharray="8 4" />  
 <line x1="80" y1="140" x2="480" y2="140" stroke="currentColor" stroke-dasharray="2 5" />  
 <g fill="currentColor" font-size="14" font-family="sans-serif">  
 <text x="92" y="180">Weighted average: 72</text>  
 <text x="92" y="132">Simple midpoint: 120 (wrong)</text>  
 <text x="280" y="245" text-anchor="middle">40</text>  
 <text x="530" y="52" text-anchor="middle">200</text>  
 <text x="280" y="280" text-anchor="middle">80% of the MWh</text>  
 <text x="530" y="280" text-anchor="middle">20%</text>  
 <text x="72" y="264" text-anchor="end">0</text>  
 <text x="72" y="64" text-anchor="end">200</text>  
 <text x="80" y="35">Price (USD per MWh)</text>  
 </g>  
</svg>

In the picture, the tall narrow block's excess above 72 exactly fills the wide block's gap below 72.

#### Step 4: The same tool inside a utility price filing

Many monopoly utilities are under **rate-of-return regulation**. The regulator lets the utility collect its allowed costs plus a percentage return on the money it has invested. That pool of invested money is called the **rate base**. A request to set prices this way is a **rate case**.

An invented filing shows a rate base of $1,000 million:

| Source of money | Share | Yearly rate | Share × rate |
| --- | --- | --- | --- |
| Lenders | 55% | 5% | 2.75% |
| Shareholders (owners) | 45% | 10% | 4.50% |
| **Blended** | **100%** |  | **7.25%** |

The allowed yearly return is $0.0725 \times 1000 = 72.5$ million dollars. A simple average of 5% and 10% would give 7.5%, or $75 million.

Now suppose the utility solves the same problem with $1,200 million of equipment, and the regulator accepts it. The allowed return becomes $0.0725 \times 1200 = 87$ million dollars.

**The formula itself does not reward doing the job with less money.** A larger approved rate base means more allowed dollars. Regulators can review spending and refuse to include amounts they judge unreasonable, but that check is separate from the formula.

### Faded Example

#### A. A storage claim

A tank can hold fuel as fuel. A battery does not hold electricity that way: it converts it into chemical energy and later converts it back. Each conversion is a link in the chain.

A solar farm sends out 200 MWh along this route:

| Stage | Keeps | Energy after stage |
| --- | --- | --- |
| Line to battery | 95% | $200 \times 0.95 = 190$ MWh |
| Charging | 90% | $190 \times 0.90 = 171$ MWh |
| Discharging | 90% | **?** |
| Local lines | 90% | **?** |

> [!question] Fill in the gaps
>
> 1. Find the two missing energy values.
> 2. Find the overall survival percentage.
> 3. Find the **round-trip** efficiency of the battery alone (charging then discharging).
> 4. What would adding the four losses have predicted?

> [!check]- Answer & Why
>
> 1. $171 \times 0.90 = 153.9$ MWh, then $153.9 \times 0.90 = 138.51$ MWh.
> 2. $138.51 / 200 = 69.3\%$ (rounded).
> 3. $0.90 \times 0.90 = 81\%$, not 80%. The discharge loss applies only to the energy that survived charging.
> 4. $5 + 10 + 10 + 10 = 35\%$ lost, giving $200 \times 0.65 = 130$ MWh. This is 8.51 MWh too low.
>
> Putting 200 MWh into this route does not give you 200 MWh back later.

#### B. A curtailment report

**Curtailment** means deliberately turning a plant down, so energy it could have produced is never produced. A sunny grid may do this to solar farms when it cannot use or move all their output.

| Month | Available solar energy | Curtailed |
| --- | --- | --- |
| April | 200 GWh | 20% |
| July | 800 GWh | 5% |

> [!question] What share was curtailed over both months?  
> The first step is done: April curtailed $0.20 \times 200 = 40$ GWh. Finish the calculation.

> [!check]- Answer & Why  
> July curtailed $0.05 \times 800 = 40$ GWh. The total is $80 / 1000 = 8\%$.
>
> As weights: $0.2 \times 20\% + 0.8 \times 5\% = 8\%$. The simple average of 12.5% is wrong because July had four times as much available energy as April.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Both losses are measured against the **original** amount | Multiplying would be wrong | Add them, because they share one base |
| Energy **splits** into separate routes | One long chain would treat all energy as taking every stage | Multiply within each route, then weight by each route's share |
| All losses are very small | Adding looks almost right: 2% and 3% give 4.94% combined, not 5% | Use adding only as a rough check |
| Undoing a 20% loss | $80 \times 1.20 = 96$, not 100 | Divide: $80 / 0.80 = 100$ |
| Weights do not match the rate | A price per MWh weighted by number of contracts is meaningless | Weight it by MWh |
| Operating conditions change | A line's loss percentage can rise when the line is heavily loaded | Check the conditions under which it was measured |

**Percent versus percentage points.** If losses rise from 4% to 6% of the same input, that is a rise of 2 **percentage points**. It is also 50% more lost energy, since $2/4 = 0.50$.

#### A headline cost is not a delivered cost

Proposals often quote **LCOE** (levelised cost of electricity), a lifetime cost per MWh of generating it. Suppose the quote is $50 per MWh measured at the plant, and only 80% of that energy reaches customers. The generation cost per **delivered** MWh is:

$$
\frac{50}{0.80} = \$62.50
$$

This still leaves out the cost of the lines, any battery and any backup supply. LCOE alone therefore does not tell you the cost to the whole system.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a solar proposal  
> A farm produces 1,000 MWh, quoted at $45 per MWh at the farm.
>
> - 70% goes straight to customers through lines that keep 92%.
> - 30% goes first into a battery with an 80% round-trip efficiency, then through lines that also keep 92%.
>
> Find (a) the delivered energy, (b) the overall survival percentage, and (c) the generation cost per delivered MWh. State one cost that (c) leaves out.

> [!check]- Answer & Why  
> **(a)** Direct route: $700 \times 0.92 = 644$ MWh. Battery route: $300 \times 0.80 \times 0.92 = 220.8$ MWh. Total: **864.8 MWh**.
>
> **(b)** $864.8 / 1000 = $ **86.48%**. As a weighted average: $0.7 \times 92\% + 0.3 \times 73.6\% = 86.48\%$.
>
> **(c)** The generation bill is $1000 \times 45 = 45{,}000$ dollars. Dividing by 864.8 MWh gives about **$52.04 per delivered MWh**.
>
> It leaves out the battery (or the lines, or backup supply).
>
> **Why this method:** stages on the same route multiply. Separate routes are weighted by the share of energy entering each. Only 30% of the energy suffers the battery loss.

> [!question] Transfer: an outage post-mortem  
> A utility reports on a city with two districts:
>
| District | Customers | Restored within one hour |
| --- | --- | --- |
| North | 90,000 | 30% |
| South | 10,000 | 90% |
>
> The report says "on average, 60% of customers were restored within one hour." Later, 10% of the restored customers lost power again.
>
> What share of **all** customers was restored within the hour, and what share was restored and did not lose power again?

> [!check]- Answer & Why  
> **Restored within the hour: 36%.** $0.90 \times 30\% + 0.10 \times 90\% = 36\%$, which is 36,000 customers. The reported 60% gives the small South district the same weight as North, which has nine times as many customers.
>
> **Restored and stayed on: 32.4%.** $36\% \times 0.90 = 32.4\%$, or 32,400 customers. The second 10% applies only to restored customers, so subtracting 10 points to get 26% would be wrong.

### Retention Anchors

**Decision triggers**

- You see a percentage: ask "**of what?**"
- "Then", "after that" or "of the remainder": **multiply survival fractions**.
- Groups or routes of different sizes: **weight by share**.
- You need the input behind a known output: **divide by survival**.

**Invariants**

- Energy kept + energy lost = energy that entered.
- Along a chain of losses, survival never increases.
- A weighted average lies between the smallest and largest rate, closer to the one with the larger share.

**Error traps**

- Adding losses that have different bases.
- Averaging two rates without looking at their sizes.
- Treating stored electricity as fully recoverable.
- Reading a cost at the plant as a cost at the customer.
- Assuming a percentage return on investment rewards spending less.
