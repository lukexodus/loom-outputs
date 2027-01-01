## Unaided: Value a Proposal as a System Would

### Advance Organizer

**Position.** This unit closes Chapter 6. You get a power-generation bid you have not seen, compute its cost, and judge what it is worth to the grid it wants to join.

**Prerequisite refreshers.**

- **Physical audit (ch02.it08):** check that the claimed power and energy are physically possible before pricing them.
- **System costs (ch06.it07):** a plant can cause backup, balancing, wires and spilled-output costs that are not on its own bill.
- **Paying for availability (ch06.it08):** being there in the tight hours has a value separate from the energy sold over a year.

**Problem solved.** The levelized cost of electricity, LCOE (ch06.it02), answers "what does each MWh from *this plant* cost to make?" It does not answer "is the *system* better off with it?" Two plants with the same LCOE can have different worth (ch06.it05).

**Two tools introduced here.**

- **Missing-cost checklist:** four questions about what LCOE leaves out: **timing, place, reliability, wires**.
- **System-value memo:** a short written verdict containing the recomputed LCOE, the checklist answers, a yearly money ledger, and what would change the verdict.

**Scope.** The memo judges a proposal's worth to the system, not who profits from building it. How utilities are paid for what they build belongs to Chapter 7.

> [!question] Entry Prediction  
> A grid already has plenty of midday solar, and its tight hours are 6–9 pm. A new solar bid has an LCOE of $41/MWh. A new gas plant bid has an LCOE of $76/MWh. Which adds more value: solar, gas, or can you not tell yet? Name the one extra fact you would ask for first.

> [!check]- Answer & Why  
> **You cannot tell from LCOE.** It divides yearly cost by yearly MWh, so a noon MWh and a 7 pm MWh count the same. A strong first request is "what are the MWh worth in the hours each plant produces them?" You also need availability in the tight hours and any new lines. The worked example shows the $76 bid coming out ahead for this system.

### Concrete-to-Abstract Model

#### The grounded case: one day on the grid

All figures in this unit are invented for teaching. They are not market data.

**Net load** is demand minus solar output. It is what the other plants must supply. Here those plants cannot drop below 350 MW without shutting units down.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 345" role="img" aria-label="Daily demand and net load with a midday dip near the minimum plant output and a tight evening window" style="max-width:100%;font-family:sans-serif;font-size:12px">  
<title>Demand versus net load over one day (svg_diagram)</title>  
<text x="60" y="18" fill="currentColor" font-weight="bold">One day: demand vs net load, MW (svg_diagram)</text>  
<rect x="465" y="30" width="67.5" height="260" fill="`#f59e0b`" opacity="0.2" />  
<text x="498" y="45" fill="currentColor" text-anchor="middle">tight hours</text>  
<line x1="60" y1="290" x2="600" y2="290" stroke="currentColor" />  
<line x1="60" y1="30" x2="60" y2="290" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end">  
<text x="52" y="294">0</text>  
<text x="52" y="207">400</text>  
<text x="52" y="121">800</text>  
<text x="52" y="34">1200</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="307">00:00</text>  
<text x="195" y="307">06:00</text>  
<text x="330" y="307">12:00</text>  
<text x="465" y="307">18:00</text>  
<text x="600" y="307">24:00</text>  
</g>  
<line x1="60" y1="214" x2="600" y2="214" stroke="`#dc2626`" stroke-width="1.5" stroke-dasharray="3 4" />  
<text x="70" y="230" fill="currentColor">minimum plant output: 350</text>  
<polyline points="60,160 195,149 262.5,117 330,106 397.5,106 465,73 487.5,63 532.5,95 600,149" fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="7 5" />  
<polyline points="60,160 195,149 262.5,182 330,203 397.5,182 465,73 487.5,63 532.5,95 600,149" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<text x="330" y="96" fill="currentColor" text-anchor="middle">demand (dashed)</text>  
<text x="330" y="190" fill="currentColor" text-anchor="middle">net load (solid)</text>  
<text x="330" y="335" fill="currentColor" text-anchor="middle">Gap between the two curves = existing solar output</text>  
</svg>

Read two things from the chart:

- **Noon:** net load is 400 MW, only 50 MW above the floor. Much new solar output here would be **curtailed** (thrown away).
- **6–9 pm:** net load peaks and solar is gone. Supply available now is scarce and valuable.

#### The structure: from bid to verdict

```mermaid
flowchart TD
    A["Bid claim"] --> B["Recompute yearly cost and LCOE"]
    B --> C{"Missing-cost checklist"}
    C --> T["Timing: which hours?"]
    C --> P["Place: price and spill at this location?"]
    C --> R["Reliability: there when tight? forecast error?"]
    C --> W["Wires: what new lines, paid by whom?"]
    T --> EV["Energy value"]
    P --> EV
    R --> AV["Availability value"]
    R --> BC["Balancing cost"]
    W --> WC["Wires cost"]
    B -->|add| N["Net cost per year"]
    WC -->|add| N
    BC -->|add| N
    EV -->|subtract| N
    AV -->|subtract| N
    N --> M["System-value memo"]
```

#### The invariant

$$
\text{Net cost per year} = \text{Own cost} + \text{Wires} + \text{Balancing} - \text{Energy value} - \text{Availability value}
$$

Lower is better. A negative number means the value exceeds the cost.

| Term | How to compute it |
| --- | --- |
| Own cost | capital × annual payment factor + fixed yearly cost + (fuel and variable cost per MWh × MWh) |
| LCOE | own cost ÷ MWh in the bid |
| Energy value | MWh actually delivered × capture price (average price earned at its location, in its hours) |
| Availability value | nameplate MW × share counted on in tight hours × value per MW-year |
| Wires | new line capital the bid leaves out × annual payment factor |
| Balancing | cost per delivered MWh of covering forecast errors and ramps × delivered MWh |

The **annual payment factor** turns an up-front sum into a level yearly payment: $r / (1-(1+r)^{-n})$. At 8% interest it is **0.0937** over 25 years and **0.1168** over 15 years.

**Count each effect once.** A capture price taken at the plant's location and hours already reflects timing and place. Delivered MWh already removes spill. Availability value already reflects what the plant fails to provide in tight hours, so do not also charge it a separate backup cost for the same gap.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: solar bid A against gas bid B

Both are 100 MW (100,000 kW), 25-year life, 8% interest.

| Input | A: solar | B: gas |
| --- | --- | --- |
| Capital | $800/kW | $1,000/kW |
| Fixed yearly cost | $15/kW | $20/kW |
| Fuel and variable | $0/MWh | $50/MWh |
| Capacity factor | 25% | 50% |
| Curtailed share | 10% | 0% |
| Capture price | $30/MWh | $72/MWh |
| Counted on in tight hours | 5% | 90% |
| New line, not in bid | $20 million | $5 million |
| Balancing | $3/MWh | $0/MWh |

One MW counted on in tight hours is worth $80,000 per year. The curtailment and price figures already assume the new lines are built.

**Step 1: MWh in the bid.** Why: LCOE needs a yearly quantity.

- A: $100 \times 8{,}760 \times 0.25 = 219{,}000$ MWh
- B: $100 \times 8{,}760 \times 0.50 = 438{,}000$ MWh

**Step 2: own cost and LCOE.** Why: this checks the bidder's headline number.

- A: $100{,}000 \times (800 \times 0.0937 + 15)$ = $9.00 M per year, so LCOE = **$41/MWh**
- B: $100{,}000 \times (1{,}000 \times 0.0937 + 20) + 438{,}000 \times 50$ = $33.27 M per year, so LCOE = **$76/MWh**

**Step 3: run the checklist and fill the ledger.** Why: each question becomes a money line, so it cannot stay a vague worry.

| Ledger line ($ million per year) | A: solar | B: gas |
| --- | --- | --- |
| Own cost | 9.00 | 33.27 |
| + Wires | 1.87 | 0.47 |
| + Balancing | 0.59 | 0.00 |
| − Energy value | 5.91 (197,100 MWh × $30) | 31.54 (438,000 MWh × $72) |
| − Availability value | 0.40 (5 MW) | 7.20 (90 MW) |
| **Net cost** | **+5.15** | **−5.00** |

**Step 4: write the memo.** Why: the reader needs a verdict and its limits, not only arithmetic.

> **System-value memo**  
> **Bids:** A's LCOE is $41/MWh and B's is $76/MWh; both recompute from the stated inputs.  
> **Timing:** A produces when this grid has surplus. B can produce in the evening.  
> **Place:** A needs the larger line and loses 10% of its output to curtailment.  
> **Reliability:** A is counted on for 5 MW in tight hours, B for 90 MW.  
> **Wires:** $20 M for A and $5 M for B, neither included in the bids.  
> **Verdict:** B is better for this system by about $10.1 M per year, despite the higher LCOE.  
> **Limits:** the ledger does not price pollution, fuel-price risk or policy targets. These must be stated beside it and could change the decision.  
> **What would change the numbers:** in a system with little solar, where A captured $60/MWh with no curtailment and other inputs held, A's net cost would be −$2.01 M.

The same solar farm moves from a $5.15 M yearly shortfall to a $2.01 M surplus because the **existing mix** changed. Its LCOE did not move.

#### Faded practice: add a battery to A

Bid C is solar farm A plus a 50 MW, 200 MWh battery (4 hours at full power).

- Battery capital $1,200/kW, fixed cost $1.25 M per year, 15-year life.
- 330 cycles per year, 200 MWh charged per cycle, 85% round-trip efficiency.
- Charging first uses all 21,900 MWh that would have been curtailed, then solar that would have sold at $30.
- Evening sales earn $90/MWh.
- Counted on in tight hours: solar 5 MW plus 90% of the battery's 50 MW.
- Balancing falls to $1 per delivered MWh. The line is still $20 M.

> [!question] Faded Step  
> Given: own cost = 9.00 + (60 × 0.1168 + 1.25) = $17.25 M per year.  
> Complete: (1) MWh charged, (2) MWh sold directly and in the evening, (3) energy value, (4) availability value, (5) net cost. Does the battery improve on A?

> [!check]- Answer & Why
>
> 1. Charged: $200 \times 330 = 66{,}000$ MWh.
> 2. Taken from saleable solar: $66{,}000 - 21{,}900 = 44{,}100$. Direct sales: $197{,}100 - 44{,}100 = 153{,}000$ MWh. Evening sales: $66{,}000 \times 0.85 = 56{,}100$ MWh.
> 3. Energy value: $153{,}000 \times 30 + 56{,}100 \times 90$ = $4.59 M + $5.05 M = **$9.64 M**.
> 4. Availability: $(5 + 45) \times 80{,}000$ = **$4.00 M**.
> 5. Net: $17.25 + 1.87 + 0.21 - 9.64 - 4.00$ = **+$5.69 M** ($5.70 M without intermediate rounding).
>
> **No, not at these prices.** The battery adds about $8.26 M of yearly cost and about $7.71 M of benefit. It rescues spilled energy and moves output into the evening, but that does not quite pay for it. Cheaper batteries or a wider price gap could reverse this.

#### Misconception repair

**"The lowest-LCOE bid is automatically the least-cost choice."** False. LCOE is a cost per MWh that treats every MWh as identical. The system pays for a *service*: energy in particular hours, at a particular place, dependably. A was cheaper per MWh by $35 and worse for the system by about $10 M a year. The reverse error is also false: a high LCOE does not prove high value. Only the ledger for that system settles it.

**"With a battery, electricity is stored like fuel."** False. Bid C holds 200 MWh, which runs the battery for four hours at full power. It loses 15% on each round trip, and it must be recharged before it can help again. It can cover an evening. It cannot by itself cover several cloudy days.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three sentences or fewer, explain why adding more of a low-LCOE solar plant can reduce the value of each further solar MWh.

> [!check]- Answer & Why  
> Solar plants at nearby sites produce in the same hours, so each addition puts more supply into midday. That pushes net load down, lowers the midday price and raises curtailment, so the capture price and delivered MWh fall. The plant's own cost per produced MWh can stay the same while the value of those MWh drops.
>
> A complete answer links **correlated output → midday surplus → lower price or spill**. "Solar is intermittent" alone does not explain the fall.

> [!question] 2. Unaided memo on an unseen bid  
> A developer says: "Our 100 MW wind farm will power 100,000 homes with the cheapest electricity on offer." A geothermal developer bids against it. Both use 25 years at 8% (factor 0.0937). One MW counted on in tight hours is worth $80,000 per year. The average home uses 3.0 MWh per year.
>
| Input | Wind | Geothermal (100 MW) |
| --- | --- | --- |
| Capital | $1,400/kW | $4,500/kW |
| Fixed yearly cost | $35/kW | $120/kW |
| Fuel and variable | $0/MWh | $5/MWh |
| Capacity factor | 35% | 85% |
| Curtailed share | 12% | 0% |
| Capture price | $38/MWh | $58/MWh |
| Counted on in tight hours | 15% | 90% |
| New line, not in bid | $40 million | $5 million |
| Balancing | $4/MWh | $0/MWh |
>
> Compute both LCOEs and net costs. Test both parts of the wind claim. Give a verdict, its limits, and one change that would reverse it.

> [!check]- Answer & Why  
> **LCOE**
>
> - Wind: $16.62 M ÷ 306,600 MWh = **$54/MWh**
> - Geothermal: $57.89 M ÷ 744,600 MWh = **$78/MWh**
>
| $ million per year | Wind | Geothermal |
| --- | --- | --- |
| Own cost | 16.62 | 57.89 |
| + Wires | 3.75 | 0.47 |
| + Balancing | 1.08 | 0.00 |
| − Energy value | 10.25 | 43.19 |
| − Availability value | 1.20 | 7.20 |
| **Net cost** | **9.99** | **7.97** |
>
> **Claim, homes:** delivered output is $306{,}600 \times 0.88 = 269{,}808$ MWh, enough for about **90,000** homes on a yearly total, not 100,000. It is not an hour-by-hour supply: those 100,000 homes average about 34 MW of demand, while the farm is counted on for 15 MW in tight hours.
>
> **Claim, cheapest:** true for LCOE, false for net system cost.
>
> **Verdict:** geothermal is better by about **$2.0 M per year**. It also has the lower net cost per delivered MWh (about $11 against $37).
>
> **Limits:** both net costs are positive, so neither covers its cost from the values listed. The memo should ask whether another option, or building neither, does better, and state any unpriced goal that justifies building.
>
> **Reversal:** if wind's line cost fell from $40 M to below about $18.4 M, wind would have the lower net cost. The required saving is $2.02 / 0.0937 \approx 21.6$ million.

### Retention Anchors

**Core primitives**

- **LCOE:** yearly cost ÷ yearly MWh for the plant alone.
- **Missing-cost checklist:** timing, place, reliability, wires.
- **Net cost:** own + wires + balancing − energy value − availability value.
- **System-value memo:** recomputed claim → checklist → ledger → verdict → limits and reversal condition.

**Causal edges**

- More output in the same hours → lower capture price and more curtailment → lower value per MWh.
- Little output counted on in tight hours → low availability value.
- Remote or congested location → new wires, lower local price or spill.
- Storage → moves energy between hours, with losses, up to its power and energy limits.

**Boundary conditions**

- A verdict holds for one system, its existing mix and the stated prices.
- A large enough addition changes the prices you used, so the values must be estimated again.
- Count each effect once.
- Unpriced matters (pollution, fuel-price risk, policy targets) are stated beside the ledger, not silently treated as zero.
