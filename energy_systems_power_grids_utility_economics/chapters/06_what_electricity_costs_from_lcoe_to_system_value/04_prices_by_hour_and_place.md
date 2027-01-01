## Prices by Hour and Place

### Advance Organizer

The last unit stacked plants from cheapest to most expensive to find which one sets the price. This unit runs that stack **at different hours and in different places**.

It answers a puzzle: how can one megawatt-hour (MWh) cost $150 in the evening, less than nothing at noon, and two different amounts in two towns at the same moment?

Three refreshers:

- **Merit order:** plants are used cheapest first, and the last one needed sets the price.
- **Curtailment:** available output, even with zero fuel cost, is sometimes deliberately not used.
- **Congestion:** a full power line can stop cheap power from reaching the people who want it.

Two new terms:

- The **wholesale price** is what large sellers and buyers pay for power. It is usually not the rate printed on a household bill.
- An **offer** is what a plant tells the market: "run me if the price is at least this much."

All MW and dollar figures below are made-up teaching numbers.

> [!question] Entry Prediction  
> It is a mild, sunny noon. Solar panels could supply most of the town. A coal plant is running at its lowest stable output, and switching it off and on again is expensive.
>
> 1. Can the wholesale price go below $0?
> 2. At that same moment, could another town on the same grid have a high price?
>
> Commit to yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Yes to both.** A plant may prefer paying to keep running over paying more to stop and restart. And if the line between two towns is full, cheap power from one cannot serve the next unit of demand in the other, so their prices separate.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one town, four hours

The town's supply stack looks like this:

| Block | Size | Offer per MWh | Why this offer |
| --- | --- | --- | --- |
| Coal, minimum stable output | 300 MW | −$30 | Stopping and restarting is costly |
| Solar | varies by hour | −$20 | Gets a $20 government payment per MWh delivered |
| Coal, above minimum | 400 MW | $35 | Fuel and variable cost |
| Gas | 400 MW | $70 | Fuel and variable cost |
| Old backup plant | 200 MW | $150 | Expensive to run |

**Why would solar offer −$20?** For each MWh delivered, it receives the market price plus $20. It comes out ahead as long as the price is above −$20.

**Worked example A: noon.** Demand is 700 MW and solar could make 600 MW.

1. **Take the most negative offer first.** The coal minimum supplies 300 MW, because it is the most reluctant to turn down.
2. **Find what is left.** 700 − 300 = 400 MW.
3. **Use the next block.** Solar supplies those 400 MW.
4. **Count the curtailment.** 600 − 400 = 200 MW of solar goes unused.
5. **Set the price.** Solar is the last block needed, so the price is **−$20**. One more MWh of demand would be met by curtailing one MWh less solar.

At −$20, a generator *pays* $20 for each MWh it delivers, and a wholesale buyer *is paid* $20 for each MWh it takes.

#### Representational: the same rule across the day

**Net load** is demand minus available solar. It is the part that other plants must cover.

| Hour | Demand (MW) | Solar available (MW) | Net load (MW) | Block that sets price | Price per MWh |
| --- | --- | --- | --- | --- | --- |
| 03:00 | 600 | 0 | 600 | Coal above minimum | $35 |
| 12:00 | 700 | 600 | 100 | Solar | −$20 |
| 18:00 | 1,100 | 100 | 1,000 | Gas | $70 |
| 20:00 | 1,150 | 0 | 1,150 | Old backup plant | $150 |

This variation from one hour to the next is **hourly price variation**. The plants and their offers stayed the same. Demand and solar moved, so a different block came last.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Price as a step function of net load, below zero when net load is under 300 MW">  
<title>Price steps with net load (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Price steps up with net load (svg_diagram)</text>  
<rect x="70" y="248" width="520" height="52" fill="currentColor" opacity="0.08" />  
<line x1="70" y1="40" x2="70" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="590" y2="300" stroke="currentColor" />  
<line x1="70" y1="248" x2="590" y2="248" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="62" y="252" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="62" y="278" text-anchor="end" font-size="12" fill="currentColor">-20</text>  
<text x="62" y="206" text-anchor="end" font-size="12" fill="currentColor">35</text>  
<text x="62" y="161" text-anchor="end" font-size="12" fill="currentColor">70</text>  
<text x="62" y="57" text-anchor="end" font-size="12" fill="currentColor">150</text>  
<line x1="70" y1="274" x2="190" y2="274" stroke="currentColor" stroke-width="4" />  
<line x1="190" y1="202" x2="350" y2="202" stroke="currentColor" stroke-width="4" />  
<line x1="350" y1="157" x2="510" y2="157" stroke="currentColor" stroke-width="4" />  
<line x1="510" y1="53" x2="590" y2="53" stroke="currentColor" stroke-width="4" />  
<line x1="190" y1="274" x2="190" y2="202" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="350" y1="202" x2="350" y2="157" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="510" y1="157" x2="510" y2="53" stroke="currentColor" stroke-dasharray="3 3" />  
<circle cx="110" cy="274" r="6" fill="currentColor" />  
<circle cx="310" cy="202" r="6" fill="currentColor" />  
<circle cx="470" cy="157" r="6" fill="currentColor" />  
<circle cx="530" cy="53" r="6" fill="currentColor" />  
<text x="110" y="292" text-anchor="middle" font-size="12" fill="currentColor">12:00</text>  
<text x="310" y="192" text-anchor="middle" font-size="12" fill="currentColor">03:00</text>  
<text x="470" y="147" text-anchor="middle" font-size="12" fill="currentColor">18:00</text>  
<text x="530" y="43" text-anchor="middle" font-size="12" fill="currentColor">20:00</text>  
<text x="70" y="316" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="190" y="316" text-anchor="middle" font-size="12" fill="currentColor">300</text>  
<text x="350" y="316" text-anchor="middle" font-size="12" fill="currentColor">700</text>  
<text x="510" y="316" text-anchor="middle" font-size="12" fill="currentColor">1,100</text>  
<text x="590" y="316" text-anchor="middle" font-size="12" fill="currentColor">1,300</text>  
<text x="330" y="340" text-anchor="middle" font-size="12" fill="currentColor">Net load (MW)</text>  
<text x="20" y="170" text-anchor="middle" font-size="12" fill="currentColor" transform="rotate(-90 20 170)">Price (USD per MWh)</text>  
</svg>

*The chart applies when demand is at least 300 MW. If demand fell below 300 MW, all solar would be curtailed, coal would be the last block used, and the price would be −$30.*

> [!question] Faded Example A  
> Demand is 900 MW and solar could make 650 MW. The net load is 900 − 650 = 250 MW.
>
> Which block sets the price, what is the price, and how much solar is curtailed?

> [!check]- Answer & Why  
> Coal's minimum supplies 300 MW, leaving 600 MW for solar. **Solar sets the price at −$20**, and 650 − 600 = **50 MW is curtailed**. A net load below the 300 MW minimum means not all the solar can fit.

#### Concrete: two towns, one hour

West has 600 MW of available wind, offered at $0, and 100 MW of demand. East has 400 MW of demand and local gas offered at $70. One line connects them and can carry 250 MW.

```mermaid
flowchart LR
    W["WEST<br/>Wind available: 600 MW<br/>Demand: 100 MW<br/>Price: 0"]
    E["EAST<br/>Demand: 400 MW<br/>Local gas makes: 150 MW<br/>Price: 70"]
    W -->|"Line FULL: 250 of 250 MW"| E
```

**Worked example B.**

1. **Serve West.** Wind supplies its 100 MW.
2. **Send wind East.** The line accepts only 250 MW.
3. **Fill East's gap.** Gas supplies 400 − 250 = 150 MW.
4. **Price West.** One more MWh of demand there would come from unused wind, so the price is **$0**.
5. **Price East.** One more MWh there cannot come over the full line. Gas must make it, so the price is **$70**.
6. **Count curtailment.** Wind delivers 100 + 250 = 350 MW, so 250 MW is unused.

The $70 gap is a **locational price difference**.

> [!question] Faded Example B  
> The same two towns, but a damaged line can now carry only 150 MW. Find the gas output, both prices and the curtailed wind.

> [!check]- Answer & Why  
> Gas makes 400 − 150 = **250 MW**. West stays at **$0** and East at **$70**. Wind delivers 100 + 150 = 250 MW, so **350 MW is curtailed**. The prices do not move because the same kind of plant is still last on each side. The quantities do.

#### Abstract: the invariant rule

> **The price at a given place and hour is set by the offer of whatever source would supply one more MWh of demand there, then.**

```mermaid
flowchart TD
    A["Pick one hour"] --> B{"Is the needed line full?"}
    B -->|"Yes"| C["Solve each side separately"]
    B -->|"No"| D["Solve both sides as one market"]
    C --> E["Stack the offers that can serve that place"]
    D --> E
    E --> F["Find the last block needed to meet demand"]
    F --> G{"What is that block's offer?"}
    G -->|"Above zero"| H["Positive price"]
    G -->|"Zero"| I["Zero price"]
    G -->|"Below zero"| J["Negative price"]
```

### First-Principles Mechanism & Misconceptions

#### Why hours differ

Supply and demand must balance at every instant. A pile of coal can wait until tomorrow, but the grid's wires hold no comparable pile of electricity. Storage first converts electricity into another form, and it is limited by its power rating (how fast), its energy capacity (how much) and its round-trip losses.

So a noon MWh and an evening MWh are not automatically interchangeable. Storage can narrow the difference, but only within those limits.

#### Misconception 1: "A negative price shows the market is broken"

**Predict:** A coal plant paying to produce looks irrational.

**Refute, with worked example C.** Negative prices are expected to last 4 hours. The plant can stay at 300 MW or shut down and restart.

- Energy made if it stays on: 300 MW × 4 h = 1,200 MWh.
- Fuel for that, at $25 per MWh: $30,000.
- Cost to stop and restart: $66,000.

At price $p$, staying on costs $30{,}000 - 1{,}200p$. Find the price where both choices cost the same:

$$
30{,}000 - 1{,}200p = 66{,}000 \quad\Rightarrow\quad p = -30
$$

At −$20, staying on costs $54,000, which is $12,000 less than restarting.

**Repair:** A negative price is a signal that, right here and now, **extra supply is unwanted and extra demand is helpful**. It comes from a real cost of turning down, or from a payment that is lost by turning down. It can still point to a problem worth fixing, such as too little flexibility or line capacity, but the negative number alone does not show that the market has malfunctioned.

#### Misconception 2: "Location never affects what electricity is worth"

**Predict:** A MWh is physically the same energy everywhere, so it should have one price.

**Refute:** In example B, one extra MWh costs $0 to supply in West and $70 in East.

**Repair:** You are paying for energy *delivered to a place at a time*. When lines have spare room and we ignore losses, one price covers both ends. When a needed line is full, prices can split. In real grids, line losses also create smaller differences.

#### Misconception 3: "One LCOE number tells us what the power is worth"

Levelized cost of electricity (LCOE) spreads a project's lifetime costs over its lifetime MWh. It does not say **which hours or which places** those MWh arrive in. A low LCOE describes cost, not the price received or the whole cost to the grid.

#### Boundary conditions

- **Not every market shows local prices.** The Philippines' Wholesale Electricity Spot Market and several US markets calculate prices by location. Many European markets use one price across a large zone and handle congestion through separate instructions to plants.
- **Not every utility has a public hourly price.** In a vertically integrated system, the cost of serving one more MWh still varies even if customers never see it.
- **Your bill may not move.** A household on a flat rate is generally not paid for using power during a negative wholesale hour.

### Contrasting Cases

| Case | What happens | Price result | What distinguishes it |
| --- | --- | --- | --- |
| Sunny noon, solar receives $20 per MWh | Solar is curtailed and is the last block | −$20 | Turning down loses a payment |
| Sunny noon, no payment, solar offers $0 | Solar is curtailed and is the last block | $0 | Surplus, but nothing is lost beyond the sale |
| Evening, solar fading | Net load is high, so a costlier plant is needed | $70 or $150 | Same place, different hour |
| West to East line is full | Each side has its own last block | $0 and $70 | Same hour, different place |
| **Non-example:** line carries 200 of 400 MW, losses ignored | The same next source can serve both towns | One shared price | A busy line is not necessarily a full one |

The first two rows matter: **surplus or curtailment alone does not guarantee a negative price.** The offer of the last block decides.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Give two different reasons a generator might offer a price below zero.

> [!check]- Answer & Why  
> (1) Turning off would trigger a restart cost larger than the loss from staying on. (2) It receives a payment only for delivered MWh, so it still gains while the negative price is smaller than that payment. In both cases, turning down costs something.

> [!question] 2. Discrimination  
> What can you conclude in each case? Ignore losses.
>
> - (a) Wind is curtailed, and curtailed wind with a $0 offer is the last block.
> - (b) Two towns are joined by a line carrying 90 of its 200 MW limit.
> - (c) Town A is at −$10 and Town B is at $60.

> [!check]- Answer & Why
>
> - (a) The price there is **$0**, not negative, because one more MWh costs nothing to release.
> - (b) The prices are **equal**, because the line can carry the next MWh either way.
> - (c) Something is **preventing enough cheap power from moving from A to B**, most simply a full line. The single price rule for an unconstrained, lossless link cannot produce this gap.

> [!question] 3. Novel transfer  
> North has 500 MW of available wind, offered at −$15, and 200 MW of demand. South has 600 MW of demand, with 200 MW of coal at $45 and 400 MW of gas at $80. The line limit is 180 MW.
>
> - (a) Find both prices and the curtailed wind.
> - (b) The line is upgraded to 400 MW. Find them again.

> [!check]- Answer & Why  
> **(a)** North sends 180 MW, so wind delivers 380 MW and **120 MW is curtailed**. The North price is **−$15**. South needs 420 MW locally: 200 from coal and 220 from gas. Its price is **$80**.
>
> **(b)** Only 300 MW of wind is spare after serving North, so the line carries 300 of 400 MW and **nothing is curtailed**. South needs 200 MW of coal and 100 MW of gas. **Both prices are $80.** North's price rises because one more MWh used there means one less sent South, which gas must replace.

> [!question] 4. Storage claim (spiral link: curtailment)  
> For four hours, 200 MW of solar is curtailed and the price is −$20. A developer says, "Our battery, rated 50 MW and 100 MWh, will end the negative prices." Evaluate the claim.

> [!check]- Answer & Why  
> **The claim is not supported.** The battery can absorb at most 50 MW, leaving at least 150 MW curtailed. At full power it is also full after 2 hours, ignoring losses. While solar remains the last block, the price stays at −$20. The battery reduces the surplus but does not remove it.

> [!question] 5. Spiral link: congestion and curtailment  
> In example B, someone says, "West is throwing wind away, so the whole grid has too much power." What is wrong?

> [!check]- Answer & Why  
> East is still burning gas. The surplus is **local**: the full line stops West's spare wind from reaching East. This is congestion curtailment, which differs from system-wide oversupply.

### Retention Anchors

**Primitives**

- **Hourly price variation:** the last block needed changes as demand and net load change.
- **Negative price:** the last block is willing to pay to keep producing.
- **Locational price difference:** a constraint means different sources serve the next MWh in different places.

**Causal edges**

- Demand up or solar down → net load up → costlier block needed → price rises or holds.
- Net load down → cheaper block is last → price falls or holds.
- Surplus + last block has a negative offer → price below zero.
- Full line → separate supply stacks → prices can split.

**Refuted misconceptions**

- A negative price does not by itself mean the market is broken.
- Location can change what electricity is worth.
- Electricity cannot simply be piled up like fuel.
- LCOE alone does not give the hour, the place or the whole system cost.
