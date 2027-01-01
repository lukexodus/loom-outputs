## Unaided: An Unseen Generation Proposal

### Advance Organizer

You are near the end of the course. Until now you mostly practised one tool at a time. Here you get a proposal you have never seen and must decide what to make of it.

Two refreshers:

- **Reserves in layers:** a grid keeps backup that responds in seconds, then minutes, then hours, sized to survive the loss of its largest unit.
- **System value:** a proposal is worth what it changes on the whole grid, hour by hour, not what it produces on its own.

This unit adds two tools:

- **Integrated proposal verdict:** one decision resting on five findings: **density** (how much land, weight or volume it needs), **losses**, **system value**, **stability services** (what it does to keep the grid steady), and **who bears the cost**.
- **Statement of missing evidence:** the data you still need, which finding each item affects, and which result would change your decision.

> [!question] Entry Prediction  
> A utility on an island grid files this pitch. It wants to build and own a 200 MW solar farm with a battery rated 50 MW and 200 MWh.
>
> 1. "It powers 150,000 homes."
> 2. "It costs $55 per MWh, against $90 for gas."
> 3. "The battery stores the sunshine, so our 100 MW gas unit can retire."
> 4. "Customers will save money."
>
> Which claim do you expect to fail most seriously? Will the real cost per usable MWh be closer to $55, $70 or $110?

> [!check]- Answer & Why  
> Claim 3 is the most dangerous, because failing it can cut power to customers. The cost lands near **$110**, because $55 leaves out the battery and counts solar energy that the grid cannot use. Claims 1 and 4 also fail. The work below shows each step.

### Concrete-to-Abstract Model

#### The case file (all figures are hypothetical)

**Document 1, blackout post-mortem.** Last March at 12:40, the largest unit (100 MW, coal) tripped. **Frequency** (the grid's shared heartbeat, normally 60 Hz here) fell fast, and automatic load shedding disconnected 40 MW of customers. The trip was the trigger. How fast frequency fell and how slowly reserves answered were contributing conditions.

**Document 2, a sunny-day operating table (MW).** **Net load** is demand minus solar, the part other plants must cover.

| Hour | Demand | Existing solar | New solar | Net load before | Net load after |
| --- | --- | --- | --- | --- | --- |
| 06:00 | 360 | 0 | 0 | 360 | 360 |
| 09:00 | 400 | 100 | 100 | 300 | 200 |
| 12:00 | 350 | 150 | 150 | 200 | 50 |
| 15:00 | 420 | 100 | 100 | 320 | 220 |
| 18:00 | 560 | 10 | 10 | 550 | 540 |
| 19:00 | 600 | 0 | 0 | 600 | 600 |
| 21:00 | 520 | 0 | 0 | 520 | 520 |

The other plants cannot run below **180 MW** in total.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Duck curve showing net load after new solar falling below minimum plant output at midday">  
<title>Duck curve before and after the proposal (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Net load before and after (svg_diagram)</text>  
<line x1="60" y1="300" x2="600" y2="300" stroke="currentColor" />  
<line x1="60" y1="40" x2="60" y2="300" stroke="currentColor" />  
<g font-size="11" fill="currentColor">  
<text x="52" y="304" text-anchor="end">0</text>  
<text x="52" y="224" text-anchor="end">200</text>  
<text x="52" y="144" text-anchor="end">400</text>  
<text x="52" y="64" text-anchor="end">600</text>  
<text x="14" y="36">MW</text>  
<text x="60" y="316" text-anchor="middle">06</text>  
<text x="168" y="316" text-anchor="middle">09</text>  
<text x="276" y="316" text-anchor="middle">12</text>  
<text x="384" y="316" text-anchor="middle">15</text>  
<text x="492" y="316" text-anchor="middle">18</text>  
<text x="600" y="316" text-anchor="middle">21</text>  
</g>  
<polygon points="182.4,228 276,280 358.6,228" fill="`#ef4444`" fill-opacity="0.25" />  
<line x1="60" y1="228" x2="600" y2="228" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="60,156 168,180 276,220 384,172 492,80 528,60 600,92" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<polyline points="60,156 168,220 276,280 384,212 492,84 528,60 600,92" fill="none" stroke="`#f97316`" stroke-width="2.5" />  
<g font-size="11">  
<text x="70" y="244" fill="`#ef4444`">Minimum output 180</text>  
<text x="276" y="296" text-anchor="middle" fill="currentColor">Surplus</text>  
<line x1="70" y1="340" x2="94" y2="340" stroke="`#3b82f6`" stroke-width="2.5" />  
<text x="100" y="344" fill="currentColor">Before proposal</text>  
<line x1="230" y1="340" x2="254" y2="340" stroke="`#f97316`" stroke-width="2.5" />  
<text x="260" y="344" fill="currentColor">After new solar</text>  
</g>  
</svg>

**Document 3, filing data.**

| Item | Value |
| --- | --- |
| Solar cost / battery cost | $800 per kW / $300 per kWh |
| Yearly fixed cost, solar + battery | $2.4 million + $1.2 million |
| Capacity factor: pitch / measured at the site | 22% / 20% |
| Operator's estimate of new solar curtailed (with battery) | 20% |
| Battery round-trip efficiency; full cycles | 85%; 365 per year |
| Grid delivery losses | 8% |
| Land; average sunlight, day and night | 300 hectares; 220 W/m² |
| Home use | 3.5 MWh per year |
| Allowed return (weighted cost of debt and equity) | 10% per year |
| Life; yearly capital payment factor | 20 years; 0.1175 |
| Gas unit's running cost | $75 per MWh |
| Firm capacity at evening peak; required margin | 700 MW; 100 MW |
| Residential customers; share of costs | 400,000; 40% |
| Mass: battery / diesel (for comparison) | 0.1 / 12 kWh per kg |

#### The structure of a verdict

```mermaid
flowchart TD
    P["Proposal: split into separate claims"] --> D["1 Density: land and mass"]
    P --> L["2 Losses: what survives to the customer"]
    D --> S["3 System value: hour by hour"]
    L --> S
    P --> G["4 Stability: seconds to evening peak"]
    S --> C["5 Cost bearer: rate base and bills"]
    G --> C
    C --> V["Verdict on each claim"]
    V --> M["Missing evidence: what could change it"]
    M -.->|"new data arrives"| V
```

**Invariant:** no single number settles a proposal. Each claim is judged against the findings that bear on it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the solar and battery proposal

**Finding 1: Density.** *Why first: an impossible physical number would end the analysis early.*

The average output is $200 \times 0.20 = 40$ MW, spread over 3,000,000 m²:

$$
\frac{40{,}000{,}000 \text{ W}}{3{,}000{,}000 \text{ m}^2} \approx 13 \text{ W/m}^2
$$

That is about 6% of the average sunlight, which is plausible with spacing between panels. The land still has to be available.

For storage, delivering 200 MWh takes about **2,000 tonnes** of battery (200,000 kWh ÷ 0.1). A diesel engine at 40% efficiency gets $12 \times 0.4 = 4.8$ kWh of electricity per kg, so it needs about **42 tonnes** of fuel.

**Finding 2: Losses.** *Why: customers receive what survives the whole chain.*

| Step | MWh per year |
| --- | --- |
| Solar produced: 200 × 8,760 × 0.20 | 350,400 |
| Minus 20% curtailed | −70,080 |
| Minus battery loss: (200 ÷ 0.85 − 200) × 365 | about −12,900 |
| **Sent into the grid** | **267,420** |
| Delivered after 8% losses | about 246,000 |

That serves $246{,}000 \div 3.5 \approx 70{,}000$ homes' annual energy, not 150,000. Even the pitch's own 22% with no losses gives only about 110,000. Matching annual energy also does not mean powering those homes at 7 p.m.

**Finding 3: System value.** *Why: energy at different hours is worth different amounts.*

At noon the grid can absorb only $200 - 180 = 20$ MW more. The battery takes another 50 MW. Of 150 MW of new output, **80 MW is curtailed**. The climb from 15:00 to 18:00 also steepens, from 230 MW to 320 MW if the surplus is not curtailed.

Now cost. The yearly capital payment is ($160M + $60M) × 0.1175 = $25.85M. Adding $3.6M of fixed cost gives $29.45M.

| Version of the cost | Calculation | Per MWh |
| --- | --- | --- |
| Pitch: solar only, 22%, nothing wasted | $21.2M ÷ 385,440 | $55 |
| With battery, site output, curtailment, losses in storage | $29.45M ÷ 267,420 | about $110 |

Even $110 omits any new power line and other network or balancing costs. Also, $90 is the wrong comparison for an *existing* gas unit: what you avoid by running it less is its $75 running cost.

**Finding 4: Stability services.** *Why: a grid can have enough yearly energy and still black out in seconds.*

At the evening peak, solar gives nothing. Retiring gas and adding the battery leaves:

$$
700 - 100 + 50 = 650 \text{ MW}, \qquad 650 - 600 = 50 \text{ MW of margin}
$$

The requirement is 100 MW, so the grid is **50 MW short**. The battery also lasts 4 hours at full power, while the evening peak runs about 5 (17:00 to 22:00).

In seconds, spinning machines matter. Suppose retiring the gas unit cuts stored rotating energy from 1,500 to 900 MW·s. For a 100 MW loss, the initial rate of frequency fall is (lost power × 60) ÷ (2 × stored energy):

$$
\text{before: } \frac{100 \times 60}{2 \times 1500} = 2.0 \text{ Hz/s} \qquad \text{after: } \frac{100 \times 60}{2 \times 900} \approx 3.3 \text{ Hz/s}
$$

Frequency would fall faster, leaving less time to respond. A battery connected through an **inverter** (electronics that convert its output to grid power) can answer very quickly, but only if it is set up to do so and keeps spare power and charge. The pitch says nothing about this.

**Finding 5: Who bears the cost.** *Why: "cheaper" and "lower bills" are different claims.*

The utility adds $220M to its **rate base** (investment on which it is allowed to earn). First-year additions to the revenue requirement are:

| Item | $ million |
| --- | --- |
| Return: 10% × 220 | 22.0 |
| Depreciation: 220 ÷ 20 | 11.0 |
| Fixed operating cost | 3.6 |
| Minus gas running cost avoided: 267,420 MWh × $75 | −20.1 |
| **Net increase** | **about 16.5** |

This generously assumes every usable MWh replaces gas. The residential share is 40%, or about **$16.50 more per household** in year one. Gas fixed-cost savings and any unrecovered value of the retired unit are not yet known.

#### Verdict and missing evidence

**Verdict: not approvable as filed.** Reject the retirement claim on present figures. Leave the solar and battery investment undecided. The homes, cost and savings claims are not supported.

| Missing evidence | Finding | What would move the verdict |
| --- | --- | --- |
| Hourly output, demand and curtailment for a full year, including cloudy weeks | System value | Much less curtailment would lower cost |
| Frequency and reserve simulation; battery control settings | Stability | Proof of replacement services could reopen retirement |
| Line, connection and voltage-support studies | Cost, stability | Large upgrades would worsen the case |
| Battery wear and replacement schedule | Cost | Early replacement would raise cost |
| Competing bids, including contracts to buy power | Cost bearer | A cheaper option would undercut utility ownership |
| Gas unit's fixed costs and remaining book value | Bills | Large avoidable costs would reduce the bill increase |

#### Faded practice: a "reliable and cheap" alternative

An intervenor proposes that the utility instead build a **100 MW coal unit**: $200M capital, $6M yearly fixed cost, $40 per MWh fuel, and a minimum output of 50 MW. It is claimed to cost $80 per MWh at an 85% capacity factor. The operator expects only **50%**. Use the same 20-year terms.

Two findings are done for you:

- **Density:** it needs little land beside the solar farm, but its fuel chain, ash and cooling water need checking.
- **Losses:** at 35% thermal efficiency, it rejects about 1.9 MWh of heat for each MWh of electricity.

> [!question] Faded Practice
>
> 1. Find the cost per MWh at 50%.
> 2. It stays on at noon to be ready for evening. What happens to the 180 MW floor, without the solar proposal?
> 3. Find the evening margin if nothing retires.
> 4. Find the first-year net revenue increase, assuming its output replaces gas.
> 5. Give a verdict and two pieces of missing evidence.

> [!check]- Answer & Why
>
> 1. Fixed yearly cost is 200 × 0.1175 + 6 = $29.5M. Energy is 100 × 8,760 × 0.50 = 438,000 MWh. Cost is 29.5M ÷ 438,000 + 40 = **about $107**. Fixed cost is spread over fewer MWh than claimed.
> 2. The floor rises to **230 MW**. Noon net load is 200 MW, so 30 MW of surplus appears, to be curtailed from existing solar.
> 3. 700 + 100 − 600 = **200 MW**. It adds firm capacity, although the grid already meets the 100 MW requirement.
> 4. Return 20 + depreciation 10 + fixed 6 + fuel 17.5 − avoided gas 32.9 = **about $20.7M more**.
> 5. **Not approvable on this filing.** It helps capacity and adds spinning mass, but raises the midday floor, costs far more than claimed and raises revenue requirement. Ask for a demand and retirement forecast (is more firm capacity needed?) and an hourly dispatch study (actual output and curtailment). Fuel price, pollution and water data are also valid requests.

#### Misconception repair

**"Levelized cost gives the full cost."** It spreads a project's chosen costs over its chosen MWh. Here the answer moved from $55 to $110 when those choices changed, and it still left out network costs and stability.

**"Electricity can be stored like fuel."** A battery converts electricity into chemical energy and back. It has a power limit, an energy limit and losses. It creates no new energy, and a longer cloudy spell can empty it.

**"Rate-of-return regulation rewards capital efficiency."** Suppose money truly costs the utility 8% but it is allowed 10%. On $220M, the extra 2\% is $4.4M a year. A $110M design doing the same job would earn only $2.2M extra. The incentive favours the larger investment (the **Averch–Johnson effect**). Commission review and possible disallowance work against it.

**"One headline number is enough."** The coal unit improves the capacity margin while worsening midday surplus. A single score would hide that.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A utility proposes to own a **150 MW wind farm** far from town, connected by a **90 MW line**. Capital is $225M, fixed cost $5M a year, and the capacity factor 35%. The pitch says: "$68 per MWh, and 150 MW more for the evening peak." The operator expects the line limit to curtail 15\% of annual output. Line losses are 10\%. Use a 0.1175 payment factor, 20 years, a 10\% allowed return and $75 gas running cost.
>
> **A.** Explain how $68 can be correct arithmetic and still mislead.
>
> **B.** Deliver a five-finding verdict and a statement of missing evidence.

> [!check]- Answer & Why  
> **A.** $68 divides yearly cost (225 × 0.1175 + 5 = $31.4M) by all 459,900 MWh the turbines could produce. The line prevents some of that from leaving the site, so the same cost falls on fewer MWh. Cost is about **$80 per MWh sent** (390,915) and **$89 per MWh delivered** (about 351,800).
>
> **B.**
>
> - **Density:** no land or turbine data, so this cannot yet be judged.
> - **Losses:** 15% curtailment, then 10% line losses.
> - **System value:** the 150 MW claim is impossible through a 90 MW line. At most 81 MW arrives, and only when the wind is strong. Evening wind output is unknown.
> - **Stability:** inverter-connected wind does not automatically supply inertia like a synchronous unit. Fast response or voltage support must be specified.
> - **Cost bearer:** return 22.5 + depreciation 11.25 + fixed 5 = $38.75M. Even crediting all 390,915 MWh sent against gas ($29.3M), customers pay **about $9.4M more** in year one.
>
> **Verdict:** not approvable as filed. Reject "150 MW for the evening peak".
>
> **Missing evidence:** hourly wind output matched to demand (could raise or lower system value); line-upgrade cost against curtailment saved; frequency and voltage studies; land and site data; competing contract bids; and avoidable gas fixed costs.

### Retention Anchors

**Core primitives**

- Five findings: density, losses, system value, stability services, cost bearer.
- A verdict may differ from claim to claim.
- Every missing item should name what it could change.

**Causal edges**

- Midday surplus → curtailment → fewer usable MWh → higher cost per MWh.
- Retiring firm, spinning plant → possibly less evening margin and faster frequency fall.
- Utility-owned capital → larger rate base → return and depreciation in bills.
- Line limit → capacity that cannot reach customers.

**Boundary conditions**

- Annual energy does not show that supply meets demand in a given hour.
- A battery's speed does not tell you how long it can last.
- A lower running cost does not guarantee lower bills.
- "Not approvable as filed" is different from "can never be approved".
