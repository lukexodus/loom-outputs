## Unaided: An Unseen Storage Claim

### Advance Organizer

**Where you are:** Chapter 9 asks you to judge new cases on your own. This unit takes one case type, a claim about storing electricity.

**What you already have:**

- **Testing a storage claim:** check its power, energy, duration and losses.
- **The round-trip spread test:** storage must earn enough between buying low and selling high to cover what it loses and what it costs.

**The problem this solves:** A sales pitch, a news story or a utility filing says "this battery will do X." You need to say whether it *can*, whether it *pays*, and *what would have to be true* for it to pay.

| Term | Plain meaning |
| --- | --- |
| **Power** (MW, megawatts) | How fast energy flows right now |
| **Energy** (MWh, megawatt-hours) | How much energy in total |
| **Duration** | Energy ÷ power: hours it can run at full power |
| **Round-trip efficiency** | Energy you get back ÷ energy you put in |

> [!question] Entry Prediction  
> A vendor shows that its battery really can supply 80,000 homes from 5 to 9 p.m., using solar energy that would otherwise be thrown away. Does this show that building it pays? Commit to yes or no, and give one reason.

> [!check]- Answer & Why  
> **No.** It shows the battery *can do the job*. Paying is a separate question: do the yearly earnings cover the yearly cost of buying, running and charging it? Unused solar may make charging cheap, but it does not make the battery cheap.

### Concrete-to-Abstract Model

#### Concrete: one sunny day on a grid

All figures in this unit are invented for practice.

**Net load** is demand minus solar and wind output. It is what the other power plants must supply. On this grid, those plants cannot easily run below 450 MW or above 800 MW.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="(svg_diagram) One day of net load with midday surplus of 750 MWh and evening gap of 400 MWh">  
<title>(svg_diagram) One day of net load</title>  
<text x="60" y="14" font-size="13" fill="currentColor">Net load, MW (svg_diagram)</text>  
<rect x="313" y="152" width="115" height="36" fill="`#2e9e5b`" fill-opacity="0.35" />  
<rect x="451" y="44" width="92" height="24" fill="`#d9534f`" fill-opacity="0.4" />  
<line x1="60" y1="260" x2="612" y2="260" stroke="currentColor" />  
<line x1="60" y1="20" x2="60" y2="260" stroke="currentColor" />  
<line x1="60" y1="152" x2="612" y2="152" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="68" x2="612" y2="68" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M60 116 H313 V188 H428 V80 H451 V44 H543 V116 H612" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="68" y="146" font-size="12" fill="currentColor">lowest plant output: 450</text>  
<text x="68" y="62" font-size="12" fill="currentColor">highest plant output: 800</text>  
<text x="68" y="110" font-size="12" fill="currentColor">600</text>  
<text x="318" y="204" font-size="12" fill="currentColor">surplus: 750 MWh</text>  
<text x="456" y="36" font-size="12" fill="currentColor">gap: 400 MWh</text>  
<text x="55" y="276" font-size="11" fill="currentColor">0:00</text>  
<text x="298" y="276" font-size="11" fill="currentColor">11:00</text>  
<text x="411" y="276" font-size="11" fill="currentColor">16:00</text>  
<text x="450" y="292" font-size="11" fill="currentColor">17:00</text>  
<text x="528" y="276" font-size="11" fill="currentColor">21:00</text>  
<text x="590" y="276" font-size="11" fill="currentColor">24:00</text>  
</svg>

- **Midday:** net load is 150 MW below the floor for 5 hours. That is 750 MWh of solar that gets **curtailed** (deliberately not used).
- **Evening:** net load is 100 MW above the ceiling for 4 hours. That is a 400 MWh gap.

A battery could move energy from the green block to the red one. It cannot hold "electricity" the way a tank holds fuel. It **converts** electricity into another form (here, chemical energy) and converts it back, losing some each time. Its converter limits the MW, and its storage material limits the MWh.

#### Structure: two tests, in order

```mermaid
flowchart TD
    A["State the claim in one sentence"] --> B{"Physical test: charging energy, power, hours, recharge time"}
    B -->|any one fails| X["Fails as stated: say what change would fix it"]
    B -->|all pass| C{"Economic test: yearly revenue covers yearly cost?"}
    C -->|no| Y["Possible but does not pay: solve for break-even"]
    C -->|yes| D{"Better than the next best option?"}
    D -->|no| Z["Pays, but a better choice exists"]
    D -->|yes| E["Holds, under stated conditions"]
```

This is the **physical-then-economic claim test**. Physics goes first, because there is no point pricing a machine that cannot do the job.

The second idea is **conditions under which a claim holds**. Instead of stopping at "true" or "false," you solve for the value of one input that makes revenue equal cost. The verdict then reads "true *if* this input is at least (or at most) this much."

**Invariant:** a claim that a storage project works and pays needs **every** physical check to pass **and** yearly revenue to be at least yearly cost.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the full test

**Claim:** "Our battery powers 80,000 homes all evening on wasted solar, and pays for itself."

| Case fact | Value |
| --- | --- |
| Power; energy delivered per full discharge | 100 MW; 400 MWh |
| Round-trip efficiency | 85% |
| Average evening use per home | 1.25 kW |
| Full cycles (charge and discharge) per year | 300 |
| Average charging price; selling price | $20/MWh; $110/MWh |
| Capacity payment (a fee for being available when supply is tight) | $4.0M per year |
| Installed cost | $120M |
| Yearly payment to repay each $1 (8\%, 15 years) | $0.117 |
| Fixed operating cost | $2M per year |

To keep the arithmetic clear, we ignore taxes, battery wear and energy that leaks while waiting. A real review would add them.

**Step 1: Physical test**

| Check | Arithmetic | Why it matters | Result |
| --- | --- | --- | --- |
| Power | 80,000 × 1.25 kW = 100 MW | Homes need a *rate* of supply | Pass |
| Hours | 400 MWh ÷ 100 MW = 4 h | 5 to 9 p.m. is 4 hours | Pass |
| Charging energy | 400 ÷ 0.85 = 471 MWh | Losses mean you put in more than you get out; 750 MWh is spare | Pass |
| Recharge time | 471 MWh ÷ 100 MW = 4.7 h | The surplus lasts 5 hours | Pass |

**Step 2: Yearly cost of owning it**

Turn the one-time price into a yearly amount so it can be compared with yearly earnings.

$$
120 \times 0.117 + 2 = 16.04 \text{ million dollars per year}
$$

**Step 3: Yearly earnings**

- Energy sold: $400 \times 300 = 120{,}000$ MWh, worth $13.20M.
- Charging bought: $120{,}000 / 0.85 = 141{,}176$ MWh, costing $2.82M.
- Sales minus charging: $10.38M.
- Add the capacity payment: **$14.38M**.

**Step 4: Verdict.** $14.38M is less than $16.04M, a shortfall of **$1.66M per year**. The battery can do the job, but it does not pay.

**Step 5: When would it pay?** Change one input at a time and hold the others fixed.

| Input | Break-even condition | How |
| --- | --- | --- |
| Selling price | at least about $124/MWh | (16.04M − 4.0M + 2.82M) ÷ 120,000 MWh |
| Installed cost | at most about $105.8M | (14.38M − 2M) ÷ 0.117 |
| Capacity payment | at least about $5.66M | 16.04M − 10.38M |
| Cycles per year | at least about 349 | 12.04M ÷ earnings of 34,588 per cycle |

**Full verdict:** "Physically possible on the day shown. It does not pay on these figures. It would pay if, for example, the evening price averaged at least $124 over the 15 years. I still need price and surplus data for the whole year."

That last sentence matters. One sunny day does not prove 300 useful cycles. And more batteries would raise midday prices and lower evening prices, shrinking the gap that all of them earn from.

#### Faded practice: you finish it

**Claim:** "This battery supplies 40,000 homes through the 4-hour evening peak and pays for itself."

Given: 50 MW; 200 MWh delivered per discharge; 80% efficiency; 1.25 kW per home; 250 cycles; charge at $30/MWh, sell at $130/MWh; $60M installed; payment factor 0.117; $1M yearly operating cost; no capacity payment. There is ample surplus for 5 hours each charging day.

The physical test is started for you: $40{,}000 \times 1.25$ kW $= 50$ MW, so power passes.

> [!question] Complete the test
>
> 1. Do hours and recharge time pass?
> 2. What are the yearly cost and the yearly sales minus charging?
> 3. What yearly capacity payment would make the claim true?

> [!check]- Answer & Why
>
> 1. Hours: $200 / 50 = 4$ h, pass. Charging needs $200 / 0.8 = 250$ MWh, which takes $250 / 50 = 5$ h, so it just passes. There is no spare time: a shorter surplus would leave the battery partly empty.
> 2. Cost: $60 \times 0.117 + 1 =$ $8.02M. Delivered energy is $200 \times 250 = 50{,}000$ MWh. Sales are $6.50M. Charging is $62{,}500 \times 30 =$ $1.875M, leaving $4.625M.
> 3. $8.02 - 4.625 =$ **$3.395M per year** (about $68 per kW of power per year). *Why solve for this:* it turns "does not pay" into a specific amount someone would have to offer for a specific service.

#### Misconception repair

**"It is physically possible, so it is economic."** Wrong. The first battery passed all four physical checks and still lost $1.66M a year. Physics asks whether energy and power are sufficient. Economics asks whether someone pays enough for them.

**"Electricity can be stored like fuel."** Wrong. Suppose the first battery saved summer solar for winter, cycling once a year. Even ignoring leakage, its $16.04M yearly cost would be spread over only 400 MWh: about **$40,100 per MWh**. At 300 cycles it is about $134. A bigger claim about *time* needs its own test.

**"A levelized cost settles it."** Levelized cost is the average lifetime cost per MWh. Here it is $134 for ownership plus $24 for charging, or about $157. That number says nothing about *which hours* the energy arrives in or what else is paid for. Two projects with the same cost can have different worth. It may also leave out grid connection and other costs to the wider system.

**"Rate-of-return regulation rewards using capital efficiently."** Wrong. Picture a utility's **rate case** (its request to a commission to set what customers pay):

> *Filing line: add the $120M battery to **rate base**, the investment on which the utility may earn a return.*

Assume half the money is borrowed at 6% and half comes from owners at an allowed 10%, a blend of 8%. First-year charge to customers:

| Part | Amount |
| --- | --- |
| Return on $120M at 8\% | $9.6M |
| Depreciation (repaying $120M over 15 years) | $8.0M |
| Operating cost | $2.0M |
| **Total before market earnings** | **$19.6M** |

If all $14.38M of earnings are credited to customers, they still pay $5.22M that year. The owners' allowed return is $6M ($60\text{M} \times 10\%$). A program paying customers to use less in the evening, billed as a simple expense, would earn the owners nothing, even if it were cheaper.

So when the allowed return exceeds what investors really require, the utility has a reason to **prefer spending capital**. The protection is the commission's review: was the spending prudent, is the asset useful, and was a cheaper option ignored?

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why can a claim pass every physical check and still be false as a money claim?

> [!check]- Answer & Why  
> Physical checks compare energy, power and time with what the job requires. They contain no prices, financing or alternatives. A battery can therefore do the job while its yearly earnings fall short of its yearly cost.

> [!question] 2. Unseen case: a blackout review  
> A grid suddenly lost a 200 MW generator. Other sources could quickly add only 120 MW. Frequency (the grid's signal of supply-demand balance) fell, and automatic controls cut off some customers. An advocate says: **"A 20 MW, 80 MWh battery would have prevented this."**
>
> Assume support is needed for 30 minutes and nothing else changes the shortfall. A correctly sized 80 MW, 40 MWh battery would cost $50M, with payment factor 0.117 and $0.8M yearly operating cost. Alternatively, large customers would agree to switch off 80 MW quickly, when needed, for $3M a year.
>
> Give your full verdict: physical, economic, conditions, and missing evidence.

> [!check]- Answer & Why  
> **Physical: fails as stated.** The shortfall is $200 - 120 = 80$ MW, but the battery supplies at most 20 MW. Its 80 MWh is plentiful, yet stored energy cannot make up for too little power.
>
> **What would fix it:** at least 80 MW and $80 \times 0.5 = 40$ MWh. It must also be charged, not already busy at full output, and respond before frequency reaches the cut-off level.
>
> **Economic:** the battery costs $50 \times 0.117 + 0.8 =$ $6.65M a year, against $3M for the customer agreement. If both work equally well, the battery is the better buy only if it earns at least **$3.65M a year** from other uses that still leave 80 MW and 40 MWh available for an emergency.
>
> **Missing evidence:** how fast each option responds, how reliably customers switch off, how often this happens, and whether another failure in the event chain would have caused the cut-off anyway.
>
> *Why this differs from the worked case:* there, the physical test passed and money failed. Here the original proposal fails before money matters, so you redesign it and then price it against an alternative.

### Retention Anchors

**Core primitives**

- **Power** answers "how much at once?" **Energy** answers "how much in total?"
- **Physical-then-economic claim test:** charging energy, power, hours, recharge time; then cost, revenue, alternative.
- **Conditions under which a claim holds:** solve for the break-even value of one input while naming what you held fixed.

**Causal edges**

- Conversion losses → more energy bought than sold.
- Fewer cycles → capital cost spread over fewer MWh → higher cost per MWh.
- More storage chasing the same price gap → smaller gap → weaker earnings.
- Capital added to rate base → owner return → possible bias toward building.

**Boundary conditions**

- A verdict applies to the stated job, hours and prices. Change them and test again.
- One good day does not describe a year.
- "Possible" does not mean "pays," and "pays" does not mean "best option."

**Verdict sentence to reuse:** "Physically ___. Economically ___. True if ___. I still need ___."
