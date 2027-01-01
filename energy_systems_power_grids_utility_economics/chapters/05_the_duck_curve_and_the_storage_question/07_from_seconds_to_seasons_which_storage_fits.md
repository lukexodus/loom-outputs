## From Seconds to Seasons: Which Storage Fits

### Advance Organizer

You can already track how full a store is, hour by hour. This unit asks a different question: **which kind of store is worth building for which gap?**

Gaps come in very different lengths.

| Length of gap | Grid example | What the store must do |
| --- | --- | --- |
| Seconds | A large generator disconnects and frequency falls | Push out power almost at once |
| Hours | Solar output fades while evening demand stays high | Move midday surplus into the evening |
| Days | A calm, cloudy winter week | Keep supplying long after one night |
| Months | Sunny seasons have surplus, winter falls short | Hold energy from one season to another |

The longer rows bring in an idea used throughout this unit. A **multi-day or seasonal shortfall** is a stretch of days or months in which supply stays below demand, so the missing energy keeps piling up.

In February 2021, a hard freeze knocked out many Texas generators and disrupted their fuel supply. The grid operator ordered up to about 20,000 MW of demand disconnected, and the controlled outages ran for more than three days. A gap like that is far longer than one evening.

**Two refreshers**

- **ch00.it08:** a loan or investment can be repaid with a level yearly payment that covers both interest and the original capital (the money spent up front).
- **ch02.it02:** energy density is how much energy fits in each kilogram or liter, and a small uranium fuel pellet holds about as much as a tonne of coal.

> [!question] Entry Prediction  
> Two identical batteries cost the same. One is filled and emptied 300 times a year. The other is kept for one emergency a year. Compared with the busy battery, how much capital cost does each MWh from the emergency battery carry?
>
> (a) the same (b) twice as much (c) 30 times as much (d) 300 times as much
>
> > [!check]- Answer & Why  
> > **(d).** Both batteries need the same yearly repayment. The busy one spreads it over 300 fillings' worth of delivered energy, and the emergency one over a single filling.

### Intuition to Formalism

#### Concrete: one battery, two jobs

A **cycle** is one full charge and discharge. **Cycles per year** is the number of full cycles a store completes in a year:

$$
\text{cycles per year} = \frac{\text{MWh delivered in a year}}{\text{energy capacity in MWh}}
$$

Partial cycles add up, so two half discharges count as one cycle.

The numbers below are **teaching assumptions, not market quotes**:

- A battery delivers up to 100 MW and holds 400 MWh that it can deliver.
- Each MWh of energy capacity costs $200,000 to build.
- At 7% interest over 15 years, the level payment is about $0.11 a year for each $1 of capital.

**Worked Example A: the daily evening job**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Capital | 400 × $200,000 = $80 million | You pay for the size of the store, used or not |
| 2. Yearly payment | $80 million × 0.11 = $8.8 million | Turns a one-time cost into a yearly one |
| 3. Yearly delivery | 400 MWh × 300 cycles = 120,000 MWh | This is what the payment gets shared across |
| 4. Capital cost per delivered MWh | $8.8 million ÷ 120,000 = **about $73** | Each MWh carries its share of the repayment |

**Worked Example B: the once-a-year job**

Steps 1 and 2 do not change, because it is the same machine. Delivery falls to 400 MWh × 1 cycle = 400 MWh. The result is $8.8 million ÷ 400 = **$22,000 per MWh**.

The **capital cost per delivered MWh** is the yearly capital payment divided by the MWh the store actually hands to the grid that year. It leaves out the electricity used for charging and the costs of running the site.

#### Faded Example

> [!question] Your turn  
> The same battery is held back for windy-season faults and completes only 25 cycles a year. The yearly payment is still $8.8 million. Find the yearly delivery and the capital cost per delivered MWh.
>
> > [!check]- Answer & Why  
> > Delivery is 400 × 25 = 10,000 MWh. The cost is $8.8 million ÷ 10,000 = **$880 per MWh**. Cycles fell to one twelfth of 300, so the cost per MWh rose twelve times.

#### Abstract: the invariant rule

Call the capital cost per MWh of capacity $K$, the yearly payment per $1 of capital $a$, the energy capacity $E$, and the cycles per year $N$. The capital cost per delivered MWh, $c$, is:

$$
c = \frac{E \times K \times a}{E \times N} = \frac{K \times a}{N}
$$

**The size $E$ cancels.** A bigger store run the same number of cycles costs more in total, but not less per delivered MWh (assuming the same price per MWh of capacity).

Now turn the rule around. Suppose you can accept at most $100 of capital cost per delivered MWh. How cheap must the capacity be?

$$
K_{\max} = \frac{c \times N}{a}
$$

| Cycles per year | Highest affordable capital per MWh of capacity |
| --- | --- |
| 300 | about $273,000 |
| 25 | about $22,700 |
| 1 | about $909 |

A once-a-year store needs capacity **300 times cheaper** than a store used 300 times, for the same cost per delivered MWh.

### First-Principles Mechanism & Misconceptions

#### Why cycling decides

The repayment arrives every year whether the store moves or sits still. Each cycle is another chance to share that fixed payment. A daily store gets hundreds of chances, while a seasonal store gets about one.

A daily cycle also needs a daily **surplus**. The duck curve supplies one on sunny days, when midday solar can exceed what the grid can use and would otherwise be curtailed. The battery absorbs some of it and returns it during the evening ramp.

#### Misconception 1: the evening fleet and the windless week

> [!question] Predict  
> A region has batteries rated 1,000 MW and 4,000 MWh, enough for its four-hour evening gap. A calm winter week then leaves supply 1,000 MW short in every hour. How long do the batteries last?
>
> > [!check]- Answer & Why  
> > 4,000 MWh ÷ 1,000 MW = **4 hours**. They start full, empty on the first day, and cannot refill because there is no surplus.

**Refute.** "The batteries cover our peak gap of 1,000 MW, so they cover the week." The power rating does match the gap. The energy does not:

$$
1{,}000 \text{ MW} \times 168 \text{ h} = 168{,}000 \text{ MWh}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" role="img" aria-label="The week-long shortfall bar is 42 times as long as the evening battery fleet bar">  
<rect x="0" y="0" width="640" height="180" fill="`#ffffff`" />  
<text x="20" y="28" font-size="15" font-weight="bold" fill="`#1f2937`">Energy needed, drawn to scale (svg_diagram)</text>  
<text x="20" y="62" font-size="13" fill="`#1f2937`">Evening fleet: 4,000 MWh</text>  
<rect x="20" y="72" width="14" height="24" fill="`#2563eb`" />  
<text x="20" y="124" font-size="13" fill="`#1f2937`">Windless week shortfall: 168,000 MWh (42 fleets)</text>  
<rect x="20" y="134" width="588" height="24" fill="`#d97706`" />  
</svg>

**Repair.** Check two things separately. **Power (MW)** asks whether the store can cover the gap right now. **Energy (MWh)** asks whether it can keep covering it. For a shortfall, keep a running total of the hourly gap, subtract any real surplus that could refill the store, and compare the worst total with what the store holds.

Building 42 times as many batteries would take $33.6 billion at the assumed price, against $800 million for the evening fleet. If the extra capacity waited for one such week a year, it would cycle about once.

A season is larger still. A gap averaging only 500 MW over 90 days is 1,080,000 MWh, or 270 evening fleets.

#### Misconception 2: "Store electricity like fuel"

> [!question] Predict  
> A coal pile can wait in a yard for months. Can surplus summer electricity be put aside in the same way until winter?
>
> > [!check]- Answer & Why  
> > **Not in the same way.** It must first be converted into another form, such as chemical energy or raised water, and converted back later. Both conversions lose energy.

**Refute.** A coal pile is primary energy that nature has already packed densely. To hold more, you mostly buy more coal and find more ground. To hold more in a battery, you must build more battery. Batteries also slowly lose charge while waiting (standing losses).

**Repair.** For any storage claim, ask: *converted into what, held in what, and how much comes back?*

One long-duration route uses surplus electricity to split water into hydrogen, stores the gas in an underground cavern dug into salt, and later burns it in a turbine. With illustrative stage efficiencies:

$$
0.65 \times 0.90 \times 0.50 \approx 0.29
$$

About 3.4 MWh must go in for each MWh that comes out. A battery at 85% round-trip efficiency needs about 1.18 MWh. The hydrogen route gives up efficiency to get potentially much cheaper capacity.

#### Matching the store to the gap

```mermaid
flowchart TD
    A["Gap to cover"] --> B{"How long, and how often?"}
    B -->|"Seconds"| C["Spinning mass or fast inverter response<br/>Judge speed and power"]
    B -->|"Hours, most days"| D["Battery or pumped hydro<br/>Many cycles share the payment"]
    B -->|"Days to months, rarely"| E["Very cheap capacity needed<br/>Fuel stocks, large reservoirs, cavern hydrogen"]
    D --> F["Check: is there surplus to refill it?"]
    E --> G["Check: losses, power equipment, and site"]
```

#### Boundary conditions

- **A low result is not a profit.** Charging energy, running costs and power equipment (inverters, pumps, turbines) are left out. For hydrogen, that equipment can be a large share of the cost.
- **A high result is not an automatic "no".** A rarely used store may still be worth paying for if the outage it prevents is very costly. The formula tells you the price of that protection.
- **Cycles are limited.** A store cannot count cycles without surplus to charge it and a need to discharge it. Heavy use can also wear out a battery sooner, which raises $a$.
- **Capacity here means deliverable MWh.** If a vendor quotes energy put *into* the store, reduce it for the losses on the way out first.

### Contrasting Cases

All prices are teaching assumptions. Real figures vary widely by site and year.

| Case | Capital per MWh of capacity | Yearly payment per $1 | Cycles | Capital cost per delivered MWh |
| --- | --- | --- | --- | --- |
| Battery, evening job | $200,000 | 0.11 | 300 | about $73 |
| Pumped hydro, evening job (40-year life) | $150,000 | 0.075 | 300 | about $38 |
| Battery, seasonal job | $200,000 | 0.11 | 1 | $22,000 |
| Cavern hydrogen, seasonal job | $2,000 | 0.11 | 1 | $220 |

- **Same job, longer life:** pumped hydro's longer repayment period lowers the yearly payment. It needs suitable terrain and water.
- **Same machine, different job:** the battery's result changes 300 times with no change in hardware.
- **Same job, cheaper capacity:** cavern storage is far better suited than the battery to one cycle a year, although its conversion losses are much larger.

**Non-example: a flywheel for frequency support.** A flywheel is a heavy spinning wheel that stores energy in its motion. Its job may be to deliver a burst of power for seconds. Ranking it only by cost per delivered MWh misses that job, so check response speed, MW and how often it can repeat.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A planner says, "Make the battery twice as big and each MWh gets cheaper." Cycles per year and price per MWh of capacity stay the same. What happens, and why?
>
> > [!check]- Answer & Why  
> > Capital cost per delivered MWh **does not change**. The yearly payment doubles and so does yearly delivery. In $c = Ka/N$, size has cancelled.

> [!question] 2. Discrimination  
> Choose a suitable kind of store for each job: (i) frequency falls after a generator trips; (ii) midday solar curtailment followed by an evening ramp; (iii) summer surplus needed in January.
>
> > [!check]- Answer & Why  
> > (i) Rotating mass or fast inverter-connected storage, because speed matters. (ii) A battery or pumped hydro, because it can cycle most days. (iii) A store with very cheap capacity, such as a large reservoir or cavern hydrogen, because it cycles about once.

> [!question] 3. Novel transfer  
> A proposal says: "Our 2,000 MWh battery will carry the city through a two-day winter calm, at only $73 of capital per delivered MWh." The calm leaves a steady 500 MW gap with no surplus. Capacity costs $200,000 per MWh and $a = 0.11$. The owner expects to use the battery for 4 full cycles a year. Test both claims.
>
> > [!check]- Answer & Why  
> > **Duration fails.** The gap is 500 × 48 = 24,000 MWh. The battery lasts 2,000 ÷ 500 = 4 hours and covers about 8% of the energy needed.
> >
> > **Cost fails for this use.** $c = 200{,}000 \times 0.11 \div 4 = \$5{,}500$ per MWh. The $73 figure assumes about 300 cycles. A battery drained every evening also may not be full when the calm arrives.

> [!question] 4. Spiral link  
> Fuels are energy-dense, and pumped water is not. Why can pumped hydro still be a sensible store? Also, what does a longer repayment period do to $c$?
>
> > [!check]- Answer & Why  
> > A stationary store does not have to be carried, so low density can be acceptable where the land and height difference exist. Density still governs how large the reservoirs must be. A longer period lowers the yearly payment $a$, so $c$ falls if cycles and capital stay the same.

### Retention Anchors

**Primitives**

- **Cycles per year:** MWh delivered in a year ÷ energy capacity.
- **Capital cost per delivered MWh:** $c = K \times a \div N$.
- **Multi-day or seasonal shortfall:** a running total of missing energy over days or months.

**Causal edges**

- More cycles → the same payment is spread over more MWh → lower $c$.
- Rare use → capacity must be very cheap.
- Longer gap → more MWh needed, even if the MW gap is unchanged.

**Refuted**

- "Sized for the evening means ready for the week." Matching MW does not mean enough MWh.
- "Electricity stores like fuel." Storage converts it, loses some, and needs built capacity.
- "A cost per MWh belongs to the machine." It depends on the job, especially the cycles per year.
