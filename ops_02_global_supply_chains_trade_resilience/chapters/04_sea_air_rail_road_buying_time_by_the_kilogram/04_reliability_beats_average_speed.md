## Reliability Beats Average Speed

### Advance Organizer

You can already price a lane by its freight, duty and carrying cost, and you can ask when faster transit is worth paying for. (A **lane** is one route from a named origin to a named destination by a given transport service.) Those comparisons used a single transit time, but real shipments on one lane do not all take the same number of days.

This unit answers one question: **if two lanes take the same time on average, can one still cost much more to live with?**

> [!question] Entry Prediction  
> A chip-packaging plant can buy **lead frames** (the small metal skeletons that chips are mounted on) over either of two sea lanes.
>
> Both average **30 days**. Lane B is *faster* than the usual 30 days on **14 of every 20** shipments.
>
> Which lane forces the plant to hold more spare stock: A, B, or neither? Write down your choice and one reason.

> [!check]- Answer & Why  
> It depends on how late the late shipments are, and the average does not tell you. In the record below, **Lane B needs far more spare stock**. It is usually quicker, but when it is late, it is very late. If you chose "neither, because the averages match", keep that reason in mind and test it against the table.

### Intuition to Formalism

#### Concrete: a box stuck behind a canal

In March 2021 the container ship *Ever Given* blocked the Suez Canal for six days. A box of lead frames waiting in that queue did not care about the lane's yearly average. The plant needed it on a particular day.

Ships could wait, or reroute around Africa. Either way, some cargo arrived well after plan, and the delay spread to ports as bunched-up ships arrived together.

#### Representational: count the arrivals

Here are the last 20 shipments on each lane.

| Lane A: transit days | Shipments | Lane B: transit days | Shipments |
| --- | --- | --- | --- |
| 29 | 5 | 27 | 14 |
| 30 | 10 | 30 | 2 |
| 31 | 5 | 39 | 2 |
|  |  | 42 | 2 |
| **Average: 30** | **20** | **Average: 30** | **20** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 340" role="img" aria-label="Count of shipments by transit days for two lanes with the same average but different late arrivals (svg_diagram)">  
<title>Same average, different late tail (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="340" fill="`#ffffff`" />  
<text x="20" y="20" font-family="sans-serif" font-size="14" font-weight="bold" fill="`#111111`">Same average, different late tail (svg_diagram)</text>  
<line x1="208" y1="36" x2="208" y2="290" stroke="`#666666`" stroke-width="1.5" stroke-dasharray="3 3" />  
<text x="202" y="36" text-anchor="end" font-family="sans-serif" font-size="11" fill="`#444444`">average: day 30</text>  
<line x1="256" y1="55" x2="256" y2="130" stroke="`#b45309`" stroke-width="2.5" />  
<text x="264" y="72" font-family="sans-serif" font-size="12" fill="`#b45309`">covers 18 of 20 by day 31</text>  
<line x1="512" y1="190" x2="512" y2="290" stroke="`#b45309`" stroke-width="2.5" />  
<text x="504" y="205" text-anchor="end" font-family="sans-serif" font-size="12" fill="`#b45309`">covers 18 of 20 by day 39</text>  
<line x1="80" y1="130" x2="624" y2="130" stroke="`#111111`" />  
<line x1="80" y1="290" x2="624" y2="290" stroke="`#111111`" />  
<g fill="`#2563eb`">  
<rect x="165" y="90" width="22" height="40" />  
<rect x="197" y="50" width="22" height="80" />  
<rect x="229" y="90" width="22" height="40" />  
<rect x="101" y="178" width="22" height="112" />  
<rect x="197" y="274" width="22" height="16" />  
<rect x="485" y="274" width="22" height="16" />  
<rect x="581" y="274" width="22" height="16" />  
</g>  
<g font-family="sans-serif" font-size="11" fill="`#111111`" text-anchor="middle">  
<text x="176" y="85">5</text><text x="208" y="46">10</text><text x="240" y="85">5</text>  
<text x="112" y="173">14</text><text x="208" y="269">2</text><text x="496" y="269">2</text><text x="592" y="269">2</text>  
<text x="112" y="306">27</text><text x="176" y="306">29</text><text x="208" y="306">30</text><text x="240" y="306">31</text><text x="368" y="306">35</text><text x="496" y="306">39</text><text x="592" y="306">42</text>  
<text x="352" y="328">transit time (days)</text>  
</g>  
<g font-family="sans-serif" font-size="13" font-weight="bold" fill="`#111111`">  
<text x="500" y="110">Lane A</text>  
<text x="300" y="260">Lane B</text>  
</g>  
</svg>

**Transit-time variability** is how widely the actual transit times on one lane spread from shipment to shipment. The part that hurts is the **late tail**: the few shipments far out on the late side. Lane A's spread is narrow. Lane B has a long late tail.

#### Worked Example 1: how much buffer?

Assume the plant uses lead frames at a steady rate, only transit time varies, and it wants stock to last through **9 in 10** shipments (18 of 20). The 9 in 10 is a business choice, not a law of nature.

| Step | Lane A | Lane B | Why this step |
| --- | --- | --- | --- |
| 1. Line up the 20 transit times from fastest to slowest and take the 18th | 31 days | 39 days | This many days covers 18 of 20 shipments |
| 2. Subtract the average | 31 − 30 = **1 day** | 39 − 30 = **9 days** | These are the extra days of cover you must hold |
| 3. Count shipments later than step 1 | **0 of 20** | **2 of 20** | These still arrive too late and need a rescue |

The rescue is **emergency freight**: paying extra to rush replacement goods, usually by air, because the normal shipment will not arrive in time.

Notice something odd. If you had planned on 30 days, Lane A would have been late 5 times and Lane B only 4. But A's late boxes miss by 1 day, while B's miss by 9 or 12. You need both **how often** and **how late**.

#### Abstract: the invariant rule

**Planning for the late case, not the average,** means timing your orders around the number of days that covers your chosen share of shipments. Call that the **planning days**.

$$
\text{buffer days} = \text{planning days} - \text{average transit days}
$$

Shipments slower than the planning days become rescues or shortages.

If you pay for goods when they leave and order "planning days" ahead, then:

$$
\underbrace{\text{average transit days}}_{\text{in-transit stock}} + \underbrace{\text{buffer days}}_{\text{spare stock}} = \text{planning days}
$$

So the money you tie up follows the late case.

#### Worked Example 2: put it in the TCO ledger

The plant uses $10,000 of lead frames a day and receives 20 shipments a year. Its carrying cost rate is 25\% a year. Lane B's freight is **$600 cheaper per shipment**. Each rescue costs $6,000 extra.

| Yearly ledger line | Lane A | Lane B | Reasoning |
| --- | --- | --- | --- |
| Freight premium over B | $12,000 | $0 | 20 × $600 |
| Carrying in-transit stock | $75,000 | $75,000 | 30 days × $10,000 × 25%, equal because averages match |
| Carrying buffer | $2,500 | $22,500 | 1 or 9 days × $10,000 × 25% |
| Expected rescue freight | $0 | $12,000 | B: 2 per year × $6,000 |
| **Total of these lines** | **$89,500** | **$109,500** |  |

The lane with the **higher** freight price is cheaper overall by $20,000. For B to break even, its saving would have to be $1,600 per shipment, not $600.

Lane A's $0 means no rescues in this record. It does not guarantee there will never be one.

#### Faded Example: you finish it

> [!question] Complete the comparison  
> A plant buys chip **substrates** (the thin boards that connect a chip to a circuit) over one of two lanes. Ten past transit times each, in days:
>
> - Lane C: 20, 20, 21, 21, 21, 22, 22, 23, 29, 31
> - Lane D: 22, 22, 22, 23, 23, 23, 23, 24, 24, 24
>
> Both average 23. The plant covers 9 in 10, uses $20,000 of substrates a day, carries stock at 20\% a year, and receives 30 shipments a year. A rescue costs $4,000.
>
> 1. Planning days for C and D?
> 2. Buffer days for each?
> 3. Yearly buffer carrying cost plus expected rescue cost for each?
> 4. How much cheaper per shipment must C's freight be to break even?

> [!check]- Answer & Why
>
> 1. Take the 9th value in order: **C = 29, D = 24**.
> 2. Subtract the average: **C = 6 days, D = 1 day**.
> 3. C's buffer costs 6 × $20,000 × 20\% = $24,000. One shipment in 10 exceeds 29 days, so expect 3 rescues in 30, or $12,000. **C totals $36,000.** D's buffer costs $4,000 and it has no shipment beyond 24. **D totals $4,000.**
> 4. ($36,000 − $4,000) ÷ 30 = **about $1,067 per shipment**.
>
> In-transit stock drops out because the averages match. The whole gap comes from C's late tail.

### Schedule Reliability: Reading the Carrier's Record

**Schedule reliability** is the share of vessel arrivals that happen on time against the published timetable. Read it together with a second number: how many days late the late ones are.

The research firm Sea-Intelligence reported that global reliability was 48.2% in November 2026. For October, when reliability was 46.6%, late vessels averaged 6.34 days of delay. So in those months, fewer than half of arrivals were on time. These are global figures, and your lane may be much better or worse. [shippingtelegraph](https://shippingtelegraph.com/container-news/schedule-reliability-of-global-shipping-lines-improves-marginally-in-nov/)[container-news](https://container-news.com/sea-intelligence-global-schedule-reliability-drops-3-7-pp-m-m-in-october-2026/)

Three limits apply before you use such a number:

- **It describes ships, not your box.** Kuehne+Nagel, a freight forwarder that publishes its own measure, notes that vessel reliability does not represent overall container lead-time reliability. A missed connection between ships, a port queue or a customs hold can add days. [mykn.kuehne-nagel.com](https://mykn.kuehne-nagel.com/news/article/seaexplorer-schedule-reliability-report-aug26)
- **An average delay is still an average.** Some late ships are much later than it.
- **Measures differ.** Compare two lanes only when "on time" is defined the same way.

> [!question] Quick check  
> Carrier P is on time 60% of the time, and its late ships are all about 1 day late. Carrier Q is on time 85% of the time, and its late ships are all about 12 days late. To cover 19 in 20 arrivals, which needs more buffer?

> [!check]- Answer & Why  
> **Q, by a wide margin.** Q is late 15% of the time. Covering 19 in 20 allows only 5% to miss, so you must plan for some of those 12-day delays, which takes about 12 days of buffer. P is late far more often, but 1 day of buffer covers it. The higher on-time score belongs to the more expensive carrier here.

### First-Principles Mechanism & Misconceptions

#### Why the average fails

The costs of being early and late are lopsided. An early box costs some storage and carrying money. A late box can leave a production line with nothing to assemble. A box that arrives three days early next month cannot feed the line today.

An average adds early and late days together so they cancel on paper. They cancel in the warehouse only if you **already hold stock** to bridge the gap.

```mermaid
flowchart TD
    A["Disruptions and queues on a lane"] --> B["Longer late tail"]
    B --> C["More planning days for the same coverage"]
    C --> D["More buffer stock"]
    D --> E["Higher carrying cost"]
    B --> F["Shipments beyond planning days"]
    F --> G["Emergency freight or shortage"]
    E --> H["Higher total cost of ownership"]
    G --> H
```

#### Misconception 1: "The average transit time is enough to plan supply"

> [!question] Predict  
> A planner orders lead frames on Lane B exactly 30 days before they are needed, with no spare stock. "30 is the average, so it evens out." How often does the line run short?

> [!check]- Refute and Repair  
> **4 times in 20**, by 9 to 12 days each. The 14 early arrivals do not remove any of those shortages unless earlier stock was kept to cover them.
>
> **Repair:** ask for the spread of transit times. Choose a coverage level, then plan from the matching number of days.

#### Misconception 2: "The mode that is faster on average is the safer one"

> [!question] Predict  
> A rail-plus-sea route averages 22 days, 8 days faster than Lane A. Its 20 shipments: 14 took 18 days, 2 took 22, 2 took 34, and 2 took 38. To cover 18 in 20, do you order earlier or later than on Lane A?

> [!check]- Refute and Repair  
> **Earlier.** You need 34 planning days, against 31 for Lane A. The buffer is 34 − 22 = 12 days, against 1 day. Two shipments still miss.
>
> **Repair:** speed describes the middle of the record. Safety against late arrival depends on the late side. A faster mode can be safer, but you have to check.

#### A contract dispute: who pays for the late tail?

The plant bought **CIF Rotterdam**. A canal blockage holds the ship, the plant flies in replacement frames, and it sends the seller the bill.

> [!question] Who is likely to bear the cost?  
> Use what you know about CIF and cargo insurance.

> [!check]- Answer & Why  
> **Usually the buyer**, unless the sales contract says more. Under CIF, risk passes when the goods are on board at origin. The seller pays carriage to Rotterdam, but paying for the journey is not promising an arrival date. Standard cargo insurance clauses also generally exclude loss caused by delay.
>
> A contract can add a delivery date and a penalty. Without such protection, the buyer's buffer is what absorbs the late tail.

#### Where the rule stops

- **Short records miss rare, severe events.** Twenty quiet shipments do not show that a canal closure or port strike cannot happen.
- **Old records can mislead.** A new season, route or carrier can change the spread.
- **Cheap, small parts change the answer.** A large buffer of them may cost little, so a cheaper erratic lane can still win. Run the ledger.

### Contrasting Cases

Each case below covers 18 in 20.

| Case | Average | Planning days | Buffer | What it shows |
| --- | --- | --- | --- | --- |
| Steady sea (Lane A) | 30 | 31 | 1 | Slow but dependable |
| Rail plus sea | 22 | 34 | 12 | Faster on average, worse late case |
| A dependable air service | 5 | 6 | 1 | Faster **and** as dependable |
| **Non-example:** a slow sailing taking 45 days every time | 45 | 45 | 0 | Long is not the same as variable |

The air case matters: the lesson is not "slow is safe". The non-example ties up a lot of money in transit and may need buffer for other reasons, such as having to forecast further ahead. It needs none for transit variability.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why two lanes with equal averages can need different buffers.

> [!check]- Answer & Why  
> Buffer protects against arrivals later than planned. The average lets early and late days cancel, so it hides how far the late shipments stretch. A longer late tail raises the planning days needed for the same coverage, and more shipments or bigger gaps may call for rescue freight. A full answer links **late tail → planning days → buffer and rescues → cost**.

> [!question] 2. Discrimination  
> At the same coverage level: Lane X averages 12 days with 13 planning days. Lane Y averages 10 with 19. Lane Z takes exactly 25 every time.
>
> Which needs the most buffer? Which ties up the most money in goods, if you pay at dispatch?

> [!check]- Answer & Why  
> **Y needs the most buffer:** 9 days, against 1 for X and 0 for Z. **Z ties up the most money:** 25 days of goods, against 19 for Y and 13 for X. Z's cost comes from a long average, not from unreliability. The two problems need different fixes.

> [!question] 3. Novel transfer: a reshoring proposal  
> A manager proposes **reshoring** (moving supply back to the home country). The current overseas lane averages 30 days with 33 planning days. For the domestic supplier, 16 of 20 orders arrived in 4 days and 4 took 24 days, because it waited on an imported resin.
>
> The proposal says: "It averages 8 days, so plan on 8 and drop the buffer." Evaluate this at 18 in 20 coverage.

> [!check]- Answer & Why  
> The average is correct: (16 × 4 + 4 × 24) ÷ 20 = 8. The plan is not. Planning on 8 days leaves **4 orders in 20 late by 16 days**.
>
> Covering 18 in 20 takes **24 planning days**, so the buffer is **16 days**, compared with 3 days overseas. Total committed days still fall from 33 to 24, so reshoring may still help. It has not removed the late tail, which now sits one tier further back, at the resin supplier's import. A fair evaluation also compares unit price, freight and the rest of the TCO ledger.

> [!question] 4. Spiral link: counting and the Suez  
> You buy the same chip material from two suppliers. Each was late in 2 of the last 20 weeks, and it was the **same 2 weeks**, because both ship through one canal. In how many of those late weeks could the second supplier's shipment have covered the first? What should you check before calling dual sourcing safe?

> [!check]- Answer & Why  
> **In none of them.** Counting the weeks shows that both were late together. Two supplier names did not give two independent routes, and one chokepoint supplied both late tails. Check whether they share routes, ports or lower-tier suppliers. As with the Suez blockage, also check for delays that continue after the passage reopens. And 2 in 20 is only a short record, not a fixed true chance.

### Retention Anchors

**Primitives**

- **Transit-time variability:** the spread of actual transit times on one lane.
- **Planning for the late case:** plan from the days that cover your chosen share of shipments.
- **Schedule reliability:** the share of vessel arrivals on time. Pair it with how late the late ones are.

**Causal edges**

- Longer late tail → more planning days → more buffer → higher carrying cost.
- Arrivals beyond planning days → rescue freight or shortage.
- A shared chokepoint → suppliers late at the same time.

**Refuted**

- "The average is enough." Early days on paper do not fill an empty shelf.
- "Faster on average means safer." Check the late side.
- "Cheapest freight means lowest TCO." Add buffer and rescue costs.
- "Two suppliers, or a domestic one, remove the risk." Trace what they depend on.

**One-line test for any lane:** *How late can it plausibly be, how often, and what will that cost me?*
