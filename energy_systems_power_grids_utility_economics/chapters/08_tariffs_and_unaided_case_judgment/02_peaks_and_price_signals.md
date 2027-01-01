## Peaks and Price Signals

### Advance Organizer

On 14 and 15 August 2020, California's grid operator ordered rotating blackouts in the early evening. A regional heat wave kept demand high while solar output was fading. The blackouts had several contributing conditions, but the timing carries the lesson for this unit: **the hour of use mattered, not just the amount**.

You already have three pieces:

- **Net load** (demand minus solar and wind output) can climb steeply in the evening.
- **Wholesale prices**, paid in the market where generators sell power to suppliers, change by hour and place.
- A utility's **revenue requirement** is turned into bills through fixed, per-kWh and demand charges.

This unit connects them. If some hours drive the need for equipment, what happens when the price a customer sees follows those hours? You will be able to predict who pays more, which use moves, and where the prediction breaks.

> [!question] Entry Prediction  
> Two homes on the same kind of street each use **1,050 kWh a month**. At a single price of $0.20 per kWh, each pays $210.
>
> Home A runs its air conditioner, oven and car charger together around 6 p.m. Home B runs the same appliances for the same durations, spread across the day and night.
>
> 1. Do the two homes cause the same cost on the grid?
> 2. If power costs $0.30 from 4 to 9 p.m. and $0.10 otherwise, what happens to each bill?
>
> Commit to an answer before reading on.

> [!check]- Answer & Why
>
> 1. **No.** Home A draws far more power when the shared street equipment is already busy.
> 2. **A rises to $258 and B falls to $150.** The energy is unchanged, but A has much more of it inside the expensive window. The worked example below shows each step.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one busy transformer

Suppose a utility's rate-case filing (invented for this unit) says: *"Replace street transformers that overload on summer evenings."*

One such transformer can safely carry about **40 kW**. At 6 p.m. the other homes on it already draw **30 kW**. Now add either Home A or Home B.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two dusk scenes. In the first, a home runs oven, air conditioner and car charger together and the street transformer overheats. In the second, an identical home has only lights on and the transformer is calm.](Attachments/ch08_it02_v1.jpg)
*Same monthly energy, different draw at dusk: only Home A pushes the busy transformer past its limit.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

In the picture, both homes have the **same monthly energy**. The difference is what each adds while the **neighbors are already drawing** power.

#### Representational: the same area in a different place

| Appliance | Power | Daily run time | Daily energy | Home A runs it | Home B runs it |
| --- | --- | --- | --- | --- | --- |
| Always-on items | 0.5 kW | 24 h | 12 kWh | all day | all day |
| Air conditioner | 2 kW | 3 h | 6 kWh | 6–9 p.m. | 2–5 p.m. |
| Oven | 3 kW | 1 h | 3 kWh | 6–7 p.m. | 5–6 p.m. |
| Car charger | 7 kW | 2 h | 14 kWh | 6–8 p.m. | 12–2 a.m. |
| **Total** |  |  | **35 kWh** |  |  |

We assume cooling early takes the same energy as cooling at dusk. In a real house it would usually take somewhat more, because a cooled house slowly gains heat. That is a standing loss.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Daily load graphs for Home A and Home B (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="390" fill="`#ffffff`" />  
<rect x="420" y="35" width="112.5" height="135" fill="`#fde7b0`" />  
<rect x="420" y="215" width="112.5" height="135" fill="`#fde7b0`" />  
<path d="M60,170 V165 H465 V45 H487.5 V75 H510 V145 H532.5 V165 H600 V170 Z" fill="`#d9674e`" stroke="`#8c2f1b`" />  
<path d="M60,350 V275 H105 V345 H375 V325 H442.5 V315 H465 V345 H600 V350 Z" fill="`#4f8fc0`" stroke="`#1d4f78`" />  
<line x1="60" y1="170" x2="600" y2="170" stroke="#222" />  
<line x1="60" y1="350" x2="600" y2="350" stroke="#222" />  
<g font-size="13" fill="#222">  
<text x="60" y="22" font-weight="bold">Home A: stacked at dusk (35 kWh per day)</text>  
<text x="60" y="203" font-weight="bold">Home B: spread out (35 kWh per day)</text>  
<text x="476" y="39" text-anchor="middle">12.5 kW</text>  
<text x="82" y="268" text-anchor="middle">7.5 kW</text>  
<text x="448" y="307" text-anchor="middle">3.5 kW</text>  
<text x="476" y="232" text-anchor="middle">4–9 p.m.</text>  
<text x="60" y="186" text-anchor="middle">12 a.m.</text>  
<text x="195" y="186" text-anchor="middle">6 a.m.</text>  
<text x="330" y="186" text-anchor="middle">noon</text>  
<text x="465" y="186" text-anchor="middle">6 p.m.</text>  
<text x="600" y="186" text-anchor="middle">12 a.m.</text>  
<text x="60" y="368" text-anchor="middle">12 a.m.</text>  
<text x="195" y="368" text-anchor="middle">6 a.m.</text>  
<text x="330" y="368" text-anchor="middle">noon</text>  
<text x="465" y="368" text-anchor="middle">6 p.m.</text>  
<text x="600" y="368" text-anchor="middle">12 a.m.</text>  
</g>  
</svg>

Energy is the area under each power line, and the two areas are equal. The heights and their positions on the clock are not.

#### Worked Example: who strains, who pays

**Step 1. Check the energy.** Each home uses $35 \times 30 = 1{,}050$ kWh a month.  
*Why:* This confirms that any difference comes from timing, not quantity.

**Step 2. Check the busy hour (6–7 p.m.).**

- Home A draws $0.5 + 2 + 3 + 7 = 12.5$ kW. The transformer carries $30 + 12.5 = 42.5$ kW, which is **over** 40.
- Home B draws $0.5$ kW. The transformer carries $30.5$ kW, which is **under** 40.

*Why:* A transformer must cope with the power flowing through it at that moment. A monthly total cannot tell you that. Brief overloads may be tolerated, but repeated overheating shortens its life and can force a replacement.

**Step 3. Price every hour the same.** Each bill is $1{,}050 \times 0.20 =$ $210.  
*Why it matters:* The bills are identical, so neither home is told anything about the overload.

**Step 4. Count energy inside 4–9 p.m.**

- Home A: $2.5 + 6 + 3 + 14 = 25.5$ kWh inside, leaving $9.5$ outside.
- Home B: $2.5 + 2 + 3 = 7.5$ kWh inside, leaving $27.5$ outside.

*Why:* A price that differs by time block needs the energy split by the same blocks.

**Step 5. Price the blocks.**

- Home A: $30 \times (25.5 \times 0.30 + 9.5 \times 0.10) =$ $258
- Home B: $30 \times (7.5 \times 0.30 + 27.5 \times 0.10) =$ $150

*Why:* The bill now rises with use during the hours that strain equipment.

> [!question] Faded Example: Home C changes one thing  
> Home C behaves like Home A, except that its car charges from midnight to 2 a.m. Fill in the blanks.
>
> 1. Energy inside 4–9 p.m.: $25.5 - __ = __$ kWh per day
> 2. Monthly bill at $0.30 and $0.10: __
> 3. Transformer load at 6–7 p.m.: $30 + __ = __$ kW
> 4. In one sentence, why did moving one appliance matter so much?

> [!check]- Answer & Why
>
> 1. $25.5 - 14 = 11.5$ kWh, so $23.5$ kWh falls outside.
> 2. $30 \times (11.5 \times 0.30 + 23.5 \times 0.10) =$ **$174**, which is $84 less than A.
> 3. $30 + 5.5 = 35.5$ kW, so the transformer is now **within** its limit.
> 4. The charger is large (7 kW) and flexible: the driver mainly cares that the car is full by morning, not when it fills.

#### Abstract: three ideas

**1. Cost causation** is the principle that a customer's charges should follow what their use causes the system to spend.

$$
\text{cost caused} \approx \underbrace{\text{energy, priced by the hour}}_{\text{fuel and running cost}} + \underbrace{\text{draw in the tight hours}}_{\text{need for equipment}} + \underbrace{\text{being connected}}_{\text{meter, billing, service line}}
$$

A **tight hour** is one when a piece of equipment, or the supply as a whole, is close to its limit. The expression is a guide to what drives cost, not a billing formula.

**2. Time-of-use and dynamic rates** are tariffs (approved price lists) whose price depends on when you use power.

| Rate type | When is the price known? | Example |
| --- | --- | --- |
| **Time-of-use** | Set well ahead, by clock blocks | Higher price every day from 4 to 9 p.m. |
| **Dynamic: critical-peak** | Announced shortly before an event day | Very high price for a few hours during a heat wave |
| **Dynamic: real-time** | Changes through the day with conditions | Hourly price follows the wholesale market |

Time-of-use is easier to plan around. Dynamic rates can track the actual tight hours more closely, but expose customers to more surprise.

**3. Demand response** is customers deliberately reducing or moving their use because of a price or an agreed request. A household may react to a time-of-use price. A factory may be paid to pause a process when the operator calls. A utility may, with permission, briefly switch off water heaters.

### First-Principles Mechanism & Misconceptions

#### Why the hour drives cost

The grid must balance supply and demand at every instant. Power plants, wires and transformers therefore have to be large enough for the hours that press hardest on them. Unused room at 3 a.m. cannot be saved up for 6 p.m.

A time-varying price can close a **balancing loop**:

```mermaid
flowchart LR
    A["Draw in tight hours rises"] --> B["More equipment needed"]
    B --> C["Cost of supply rises"]
    C -->|"tariff reflects the hour, after a delay"| D["Price in tight hours rises"]
    D -->|"customers shift or reduce use"| E["Flexible use moves away"]
    E -->|"lowers"| A
    F["Same price every hour"] -.->|"removes the hourly signal"| D
```

The loop works only if the customer **sees** the signal, **can** move the use, and finds it **worth** doing. A medical device that must run at 6 p.m. will not move, however high the price. Automatic timers make shifting much easier.

#### Misconception: "Same monthly kWh means same cost to the grid"

**Predict.** Homes A and B bought identical energy, so a fair bill looks identical.

**Refute.** Adding A takes the transformer to 42.5 kW. Adding B leaves it at 30.5 kW. Only one addition creates an overload.

**Repair.** Ask two questions: **how much energy**, and **how much power during the tight hours**. Monthly kWh answers only the first.

Do not overcorrect into "the highest personal peak costs the most." Home B reaches 7.5 kW at midnight, when the transformer has plenty of room. A peak matters for a piece of equipment when it lands on that equipment's tight hours.

#### Boundary: tight hours can move

Different parts of the system can be tight at different times.

| Part of the system | What to look at | Possible tight time |
| --- | --- | --- |
| Street transformer | Load on that street | Evening cooking and cooling |
| System-wide supply in a solar-heavy region | Net load | Evening, as solar fades |
| The same region at midday | Solar surplus and curtailment (the duck-curve belly) | Usually plentiful supply, though local wires may still be congested |

Now suppose five neighbors also set 7 kW chargers to start at midnight, on top of the 8 kW the other homes already draw then. With Home B added:

$$
8 + 5 \times 7 + 7.5 = 50.5 \text{ kW}
$$

That exceeds 40 kW. A shared clock signal has created a **new peak**. Staggered start times or managed charging (a form of demand response) can fix it.

#### Who has a reason to send the signal?

Suppose a utility can meet growing evening load in either of two ways:

- **Build:** spend $2,000,000 on bigger transformers. Repaid over 20 years at 7\%, that is about $189,000 a year.
- **Manage:** run a demand response program costing $90,000 a year.

If the program reliably delivers the same relief, it looks much cheaper for customers. Yet under ordinary rate-of-return regulation, the transformers enter the **rate base** and earn a return, while program spending is often passed through with no return. The utility has a reason to prefer building.

So rate-of-return regulation **does not by itself reward using capital efficiently**. A commission may need to require a comparison with non-wires alternatives, or change what the utility earns money on.

#### The same timing lesson elsewhere

| Tempting claim | What is missing | Repair |
| --- | --- | --- |
| "The lowest levelized cost (LCOE) means the cheapest system." | LCOE is cost per MWh and does not by itself show value in tight hours or added network and backup needs. | Add capture price, capacity value and system costs. |
| "Electricity can be stocked up like fuel." | The grid balances instant by instant. Storing means converting to another form, with limits and losses. | Check power, energy, duration and round-trip efficiency. |
| "A regulated utility profits by spending capital wisely." | A larger rate base can mean larger earnings. | Trace what the utility earns under each option. |

### Contrasting Cases

| Case | Price or request | Does it follow tight hours? | What it is |
| --- | --- | --- | --- |
| Higher price every day, 4–9 p.m. | Price, set ahead | Roughly, if the window is well chosen | Time-of-use rate that invites demand response |
| Very high price announced for tomorrow's heat wave | Price, event-based | More closely | Dynamic rate that invites demand response |
| Paid, pre-agreed pause of factory equipment | Request with payment | Yes, when called well | Demand response |
| **Non-example:** operator cuts a neighborhood's power | No choice offered | It acts in an emergency | Load shedding, not demand response |
| **Non-example:** higher flat price per kWh | Price, same all day | No | May reduce use, but gives no reason to move it |

A **demand charge** (a charge per kW of highest draw) needs a close look. At an illustrative $8 per kW:

| Demand charge measured on | Home A | Home B |
| --- | --- | --- |
| Own highest draw at **any time** | $12.5 \times 8 =$ $100 | $7.5 \times 8 =$ $60 |
| Own highest draw **within 4–9 p.m.** | $12.5 \times 8 =$ $100 | $3.5 \times 8 =$ $28 |

The first version charges B for a midnight peak that did not strain this transformer. The second follows the tight hours more closely.

One practical limit applies to paid demand response. Payment usually rests on an estimate of what the customer **would have used** otherwise. If that estimate is too high, the program pays for reductions that never happened.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences why two customers with equal monthly energy can cause different costs.

> [!check]- Answer & Why  
> Equipment must be sized for the power drawn during its tight hours, because supply and demand balance at each instant. A customer who concentrates use in those hours adds more to the need for equipment than one who uses the same energy at other times. A complete answer names both **timing** and **power (kW)**.

> [!question] 2. Discrimination  
> Classify each as time-of-use, dynamic rate, dispatched demand response or load shedding.
>
> a. A cheaper price every night from 11 p.m. to 6 a.m.  
> b. A cold-storage firm is paid to switch off compressors for 30 minutes when called.  
> c. An hourly price that follows the wholesale market.  
> d. The operator disconnects feeders because reserves have run out.

> [!check]- Answer & Why  
> a. **Time-of-use:** the clock blocks are known well ahead.  
> b. **Dispatched demand response:** the reduction was agreed in advance and is triggered by a call.  
> c. **Dynamic rate:** the price moves with conditions. Any reaction by the customer is demand response.  
> d. **Load shedding:** customers did not choose to reduce. It is a controlled outage that protects the wider grid.

> [!question] 3. Novel transfer: judge a tariff proposal  
> A region has abundant solar. Midday curtailment is common, and net load peaks from 6 to 9 p.m. A utility proposes a high price from **noon to 5 p.m.**, because "that is when air conditioning demand used to strain the system."
>
> Predict how use will move, and state what you would change.

> [!check]- Answer & Why  
> The price would push flexible use **away from hours with surplus solar**. Some could land in the evening, **raising** the tight-hour net load, and curtailment could increase.
>
> A better starting design puts the high price around 6–9 p.m. and encourages midday use. The window should be checked against current net-load data and local transformer loads, and watched for new peaks as customers respond. Total demand alone is the wrong guide here, since solar changes which hours are tight.

> [!question] 4. Spiral link: load graphs and hourly prices  
> A car needs 14 kWh. The wholesale price is $250 per MWh at 7 p.m. and $20 per MWh at noon. Find the difference in wholesale energy cost. What changes on the load graph, and what stays the same?

> [!check]- Answer & Why  
> $14$ kWh is $0.014$ MWh.
>
> - At 7 p.m.: $0.014 \times 250 =$ $3.50
> - At noon: $0.014 \times 20 =$ $0.28
>
> The difference is **$3.22 per charge**. The area under the charging block stays at 14 kWh, but the block moves to a different hour. A household gets this price difference only if its tariff passes it through, and its retail bill also includes other charges.

### Retention Anchors

**Primitives**

- **Cost causation:** charges should follow what makes the system spend.
- **Time-of-use rate:** prices for clock blocks, set ahead.
- **Dynamic rate:** prices that respond to actual conditions.
- **Demand response:** deliberate, agreed or price-led changes in use.
- **Two measures:** energy is in kWh; draw at a given moment is in kW.

**Causal edges**

- More draw in tight hours → more equipment needed → higher cost.
- Higher tight-hour price → some flexible use moves → lower peak.
- Same price every hour → no price reason to move use.
- Everyone moving to the same cheap hour → possible new peak.
- Return earned on rate base → possible preference for building over managing demand.

**Refuted**

- ~~Equal monthly kWh means equal grid cost.~~ Timing matters.
- ~~The biggest personal peak always costs the most.~~ It matters whether the peak lands in a tight hour.
- ~~Demand response is a polite name for blackouts.~~ It is price-led or agreed beforehand.

Next, this hour-by-hour reasoning is applied to homes with rooftop solar.
