## Criticality Is Not Spend

### Advance Organizer

You can now trace a supply network past your direct suppliers, measure how concentrated a purchase is, and spot two suppliers that depend on the same source. That can leave you with a long list of weak points. This unit answers the next question: **which ones matter most?**

A common shortcut is to sort suppliers by how much you pay them each year. That list shows where your money goes. It does not show what stops if a supplier disappears.

Three ideas you already have:

- **Holdup (ch05.it03):** once you depend on assets made specifically for your relationship, such as a custom mold, switching is costly and the other side gains bargaining power.
- **Mapping past tier 1 (ch06.it01):** your suppliers have suppliers, and a loss far upstream can reach you.
- **The diamond (ch06.it03):** two suppliers that buy from the same sub-supplier can fail together.

### Entry Prediction

A plant builds controller modules, which are small computer boxes that run industrial pumps. Every module needs all three inputs below. When the line is fully stopped, the plant loses $200,000 of margin per day. *Margin* is the money sales contribute after variable costs.

To *qualify* a supplier means to test and formally approve it before its parts may go into your product.

| Input | Annual spend | Other sources |
| --- | --- | --- |
| Aluminum housing | $12,000,000 | A second maker, already qualified, can supply everything. Lead time 10 days. |
| Circuit board | $5,000,000 | Several board shops, none yet qualified. Qualifying takes 60 days, then lead time 30 days. |
| Potting gel (sets around the electronics to keep water out) | $90,000 | Another chemical firm sells a similar gel. Qualifying takes 180 days, then lead time 20 days. |

> [!question] Commit before reading on  
> Each supplier is lost, one at a time, and the plant has no stock of that input. Which loss costs the most? Write your ranking and one reason.

> [!check]- Answer & Why  
> **Gel, then board, then housing.** The line stops about 200 days for the gel, 90 for the board and 10 for the housing. The gel is the smallest purchase and the largest loss, because nothing about its price determines how long it takes to replace it.

### Intuition to Formalism

#### Concrete: a cheap part, a stopped car industry

In 1997 a fire hit a plant of Aisin Seiki, a Toyota supplier. It made nearly all of Toyota's brake proportioning valves, small parts that balance braking pressure and cost only a few dollars each. Within days, most of Toyota's assembly lines in Japan had stopped. A car without that valve cannot be sold, however cheap the valve is.

Now return to the pump-controller plant. Suppose the only gel factory you have approved burns down. Another firm sells a similar gel today, but "sells" is not the same as "may go into your module." The new gel might crack in the cold, trap heat or corrode a solder joint. You have to find out, and your customer may have to approve the change.

#### Representational: where the 200 days go

```mermaid
flowchart TD
    F["Day 0: approved gel plant is lost"] --> S["Find a maker of similar gel"]
    S --> T["Test samples inside your module"]
    T --> C["Day 180: change is approved"]
    C --> O["Place the first order"]
    O -->|"20-day lead time"| D["Day 200: usable gel arrives"]
    F -.->|"No stock: line is stopped the whole time"| D
```

**Worked example.** Defaults for this unit: one loss at a time, no stock on hand, every day is a production day, qualifying and the first order happen one after the other, and lost output is never made up.

**Step 1: Ask what stops.** Every module needs all three inputs, so losing any one stops 100% of output. *Why first:* this is set by how the product uses the input, not by what the input costs.

**Step 2: Ask how long until another source is approved.** Housing 0 days, board 60, gel 180. *Why:* an unapproved source cannot supply you, even with a full warehouse.

**Step 3: Add the lead time.** Housing $0+10=10$, board $60+30=90$, gel $180+20=200$ days. *Why:* approval does not put goods on your dock.

**Step 4: Convert to lost margin.** *Why:* money puts a short total stop and a long partial stop on one scale.

| Input | Share stopped | Days stopped | Lost margin | Rank |
| --- | --- | --- | --- | --- |
| Potting gel | 100% | 200 | $200 \times \$200{,}000 = \$40{,}000{,}000$ | 1 |
| Circuit board | 100% | 90 | $90 \times \$200{,}000 = \$18{,}000{,}000$ | 2 |
| Housing | 100% | 10 | $10 \times \$200{,}000 = \$2{,}000{,}000$ | 3 |

The housing costs about 133 times as much per year as the gel. Losing the gel costs 20 times as much as losing the housing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 205" role="img" width="100%">  
<title>Annual spend compared with days stopped (svg_diagram)</title>  
<text x="0" y="16" font-size="14" font-weight="bold" fill="currentColor">Spend does not predict stoppage (svg_diagram)</text>  
<text x="100" y="44" font-size="13" fill="currentColor">Annual spend (USD)</text>  
<text x="420" y="44" font-size="13" fill="currentColor">Days the line stops</text>  
<g font-size="13" fill="currentColor">  
<text x="0" y="78">Housing</text>  
<text x="0" y="123">Board</text>  
<text x="0" y="168">Gel</text>  
<text x="286" y="78">12,000,000</text>  
<text x="181" y="123">5,000,000</text>  
<text x="108" y="168">90,000</text>  
<text x="435" y="78">10</text>  
<text x="507" y="123">90</text>  
<text x="606" y="168">200</text>  
</g>  
<g fill="`#6b7a8f`">  
<rect x="100" y="60" width="180" height="26" />  
<rect x="100" y="105" width="75" height="26" />  
<rect x="100" y="150" width="1.5" height="26" />  
</g>  
<g fill="`#d9730d`">  
<rect x="420" y="60" width="9" height="26" />  
<rect x="420" y="105" width="81" height="26" />  
<rect x="420" y="150" width="180" height="26" />  
</g>  
<text x="0" y="200" font-size="12" fill="currentColor">Bars are to scale within each panel.</text>  
</svg>

#### Abstract: the rule

A **node** is any point in your network: a supplier, a plant, a port or a route.

- **Substitutability** is how readily something else can do the node's job: another qualified source, a different part or another route. It is a matter of degree, covering how much of the need can be met and after what delay.
- **Time to qualify an alternative** is the time from starting on a replacement until it is approved for use.
- **Node criticality** is how much output stops, and for how long, if the node is lost.

For a full replacement by one new source:

$$
\text{days stopped} = \text{time to qualify} + \text{lead time}
$$

$$
\text{lost margin} = \text{share of output stopped} \times \text{days stopped} \times \text{daily lost margin}
$$

**Invariant:** rank nodes by the consequence of losing them, not by the money you send them.

#### Your turn: a faded example

The same plant buys two more inputs:

| Input | Annual spend | Used in | Other sources |
| --- | --- | --- | --- |
| Connector | $3,000,000 | All modules | Second qualified maker, full volume, 15-day lead time |
| Salt-water coating | $40,000 | Marine model only, 25% of output | 120 days to qualify, then 30-day lead time |

> [!question] Complete steps 2 to 4  
> Step 1 is done: the connector stops 100% of output and the coating stops 25%. Assume each model earns margin in proportion to its share of output. Find the days stopped, the lost margin for each, and which ranks higher.

> [!check]- Answer & Why
>
> - **Connector:** $0+15=15$ days, so $1.00 \times 15 \times \$200{,}000 = \$3{,}000{,}000$.
> - **Coating:** $120+30=150$ days, so $0.25 \times 150 \times \$200{,}000 = \$7{,}500{,}000$.
>
> The coating ranks higher although the connector costs 75 times as much per year. A smaller share of output stopped for ten times as long does more damage. Across all five inputs the order is gel, board, coating, connector, housing.

### First-Principles Mechanism & Misconceptions

#### Why spend and criticality come apart

Spend is price multiplied by quantity. Lost margin depends on output stopped, duration and the margin on **your** product. The input's price appears nowhere in that second calculation.

The reason is that a product needs its parts *jointly*. Having 99.9% of the purchased value on the dock does not let you ship 99.9% of a module. One missing required input holds back every unit that uses it.

#### Why a product on the market is not an available alternative

Between "someone sells it" and "we can ship with it" sits a chain of steps:

- **Proof of performance.** A 1,000-hour humidity test takes about 42 days, and paying more does not shorten the hours.
- **Specific assets.** A custom mold must be built again if the old one is lost or belongs to the old supplier.
- **Redesign.** A chip designed for one foundry (a factory that makes chips designed by others) usually needs substantial rework and retesting to move to another.
- **Outside approval.** Customers or regulators may have to accept the change.
- **Capacity.** An approved maker may be able to supply only part of your need.

#### Misconception 1

> [!question] Predict  
> A manager says, "Our top ten suppliers by spend are 80% of purchases, so reviewing those ten covers our critical suppliers." What could this miss?

> [!check]- Answer & Why  
> **Refute:** the $90,000 gel would not make such a list, yet it was the largest loss in the plant.
>
> **Repair:** start from the bill of materials, the list of everything that goes into the product. For each item ask what stops and for how long. Spend matters for price negotiation and total cost, but it cannot screen out an item from a criticality review.
>
> The same blind spot affects buying on lowest unit price: a quoted price says nothing about what losing that source would cost.

#### Misconception 2

> [!question] Predict  
> "Another firm lists an equivalent gel in its catalogue. We are not really dependent." How many days of output does that catalogue entry protect on day 1?

> [!check]- Answer & Why  
> **Refute:** none. The line still waits for 180 days of qualifying plus 20 days of lead time.
>
> **Repair:** describe an alternative with three facts: *is it approved, how much can it supply, and when would the first usable delivery arrive?*

#### Boundary conditions

- **Qualifying time is an estimate, not a law of nature.** After the Aisin fire, Toyota's supplier network improvised valve production in many other shops, and output was largely restored in about a week. Shared know-how and intense cooperation can compress the time. Do not assume they will without evidence.
- **Two approved sources may still be one node upstream.** If both gel makers buy resin from one plant, losing that plant removes both. Rank the resin plant.
- **Criticality measures consequence, not likelihood.** How often a loss happens is a separate input to expected cost.

### Contrasting Cases

| Case | What stops? | How readily substituted? | Lesson |
| --- | --- | --- | --- |
| **Paint pigment, 2011.** Japan's earthquake and tsunami shut the only plant making Xirallic, a glittering pigment. | Some color options at several carmakers | Poorly in the short term | A stop can be partial. Count the share affected. |
| **Sea route.** From late 2023 many Asia–Europe ships avoided the Suez Canal and sailed around southern Africa. | Arrivals slip by roughly one to two weeks | A known route exists, with no product qualification | A famous chokepoint can have a quicker substitute than an obscure chemical. It still costs time and money. |
| **Nearby gel maker.** You replace the distant gel maker with a local one; lead time falls from 20 days to 5. | All output | Still one approved source; 180 days to qualify another | The stop falls only from 200 to 185 days. Closer does not mean substitutable. |

#### A non-example: the risk-transfer dispute

You buy a container load of gel worth $8,000 on **FCA** terms, so risk passes to you when the seller hands it to your carrier. The container goes overboard. You argue that the seller should replace it free. The seller correctly answers that the risk was already yours.

That dispute decides **who bears the loss of the goods**. Insurance might pay $8,800 (the value plus a customary 10%). It does not decide criticality. With no stock and a 20-day lead time for replacement gel, the line loses:

$$
20 \times \$200{,}000 = \$4{,}000{,}000
$$

An ordinary cargo policy covers the goods, not this lost production. Note also the difference from the factory fire: the supplier survives, so there is nothing new to qualify.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why a $90,000 input can matter more than a $12,000,000 one. Name the quantities that set criticality.

> [!check]- Answer & Why  
> Criticality depends on the share of output that stops and on how long it stays stopped, which you can price using daily lost margin. Duration depends on substitutability, time to qualify, lead time and available capacity. Annual spend determines none of these by itself, and a required cheap input can hold back the whole product.

> [!question] 2. Discrimination  
> Two inputs each have a single supplier (HHI 10,000), and every unit needs both. **Cartons:** $1,500,000 a year, 3 days to approve another box maker, 4-day lead time. **Pressure sensor:** $400,000 a year, similar sensors are on sale, 90 days to qualify, 10-day lead time. Daily lost margin is $200,000. Which is more critical?

> [!check]- Answer & Why  
> **The sensor.** Cartons: $7 \times \$200{,}000 = \$1{,}400{,}000$. Sensor: $100 \times \$200{,}000 = \$20{,}000{,}000$. The concentration figures are identical, so HHI cannot separate them. The sensors on sale do not help until one is qualified and delivered.

> [!question] 3. Novel transfer  
> An e-bike assembler loses $50,000 of margin per fully stopped day. Its original supplier of each item below may be lost for good. Rank the three.
>
> - **Frames** ($4,000,000 a year, all bikes): a qualified second maker can cover only 50%, with a 40-day lead time. A third maker, for the other 50%, needs 90 days to qualify plus 40 days of lead time. Work on both starts on day 0.
> - **Battery-control chip** ($300,000 a year, all bikes): a distributor offers a replacement needing 100 days of testing and certification, then 20 days of lead time.
> - **Special paint** ($60,000 a year, 10% of bikes): 200 days to qualify, then 20 days of lead time.

> [!check]- Answer & Why  
> **Chip, then frames, then paint.**
>
> - **Chip:** $120 \times \$50{,}000 = \$6{,}000{,}000$.
> - **Frames:** all output stops for days 1–40, costing $2,000,000. Half stays stopped for the next 90 days, until day 130, costing $0.5 \times 90 \times \$50{,}000 = \$2{,}250{,}000$. Total $4,250,000.
> - **Paint:** $0.10 \times 220 \times \$50{,}000 = \$1{,}100{,}000$.
>
> A spend list would put frames first by a wide margin. The partial frame source shrinks that loss, while the chip has nothing approved for 100 days.

> [!question] 4. Spiral link  
> A firm outsourced a $2 custom seal, and the supplier owns the only mold. The supplier now demands a 40% price rise. How does criticality explain its leverage, and how is this like a missing chip stopping a car?

> [!check]- Answer & Why  
> A new source needs a new mold and fresh qualification, so walking away would stop output for a long time. The relevant comparison for the firm is the price rise against the cost of that stoppage, not against the $2 price. This is holdup: a relationship-specific asset raises switching cost and time. As with the missing chip, a small required part can hold back a far more valuable product. The difference is that here the supplier can use that fact in a negotiation.

### Retention Anchors

**Primitives**

- **Substitutability:** how much of a node's job something else can do, and how soon.
- **Time to qualify:** the wait before a replacement is approved. Lead time comes on top.
- **Node criticality:** what stops, and for how long, if the node is lost.

**Causal edges**

- Required input lost → the units that use it stop.
- Longer qualifying and lead time → longer stop → more lost margin.
- Custom assets or outside approval → slower switching → higher criticality and more supplier leverage.
- Shared upstream source → "two suppliers" can be lost at once.

**Refuted**

- "Biggest spend means most critical." Spend and consequence are measured by different things.
- "Someone else sells it, so we are covered." Ask whether it is approved, how much it can supply and when it arrives.
- "Two suppliers, or a nearby one, means safe." Check shared sources and time to qualify.
