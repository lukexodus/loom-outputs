## Modes, Door to Door

### Advance Organizer

You already have two pieces of this:

- **Boxes and Movers:** cargo is measured in kilograms, cubic metres (cbm) and containers (TEU/FEU), and a carrier moves it while a forwarder arranges the movement.
- **Six Days in the Suez:** one blocked chokepoint caused delays that spread well beyond the canal and pushed some ships to reroute.

This unit zooms out from one canal to the **whole journey**. Every journey alternates between two things:

| Building block | What it is | Example |
| --- | --- | --- |
| **Leg** | Goods are moving | A ship crossing the ocean |
| **Handoff** (node) | Goods stop, change hands or change vehicle | A crane lifting a box off the ship |

Time, cost and damage risk can pile up in both.

> [!question] Entry Prediction  
> Goods are ready at a factory near Shenzhen on day 0. The ocean voyage to Rotterdam takes 32 days. On what day do you expect them at an inland warehouse in Europe? List what fills any extra days.

> [!check]- Answer & Why  
> In the worked example below, **day 42**. The ship is only one leg. Trucks at both ends, customs clearance, waiting for a departure and waiting for pickup add 10 days. If you answered 32, you priced the voyage and missed the journey.

---

### Chunked Structure & Dual Coding

### Group A: One box, door to door

#### 1. Worked example: follow the box

You ship one 40-foot container (1 FEU). All days and prices are illustrative.

```mermaid
flowchart LR
    A["Factory door<br/>goods packed into box"] -->|"Truck: 1 day"| B["Origin port: 4 days<br/>export clearance, wait, lift on"]
    B -->|"Ship: 32 days"| C["Destination port: 4 days<br/>lift off, import clearance, wait"]
    C -->|"Truck: 1 day"| D["Warehouse door<br/>goods unpacked"]
```

| Step | Days | Freight and handling | What can go wrong |
| --- | --- | --- | --- |
| Truck to port | 1 | $300 | Misses the **cut-off** (latest arrival time for a sailing) and waits for the next ship |
| Origin port | 4 | $350 | Customs hold; box damaged during a lift |
| Ocean leg | 32 | $1,800 | Rough seas; chokepoint blocked |
| Destination port | 4 | $550 | Customs hold; demurrage if the box overstays its free time |
| Truck to warehouse | 1 | $600 | No truck available; detention if the box is returned late |
| **Total** | **42** | **$3,600** |  |

Read it step by step:

1. **Add legs and handoffs.** $1+4+32+4+1 = 42$ days.
2. **Find time outside the ship.** $42-32 = 10$ days, about 24% of the journey.
3. **Find cost outside the ocean freight.** $3{,}600-1{,}800 = 1{,}800$ dollars, or 50%.
4. **Ask why handoffs matter.** Each one needs a document, a machine, a person and often a next departure. A problem with any of these stops the box.

The general rule:

$$
\text{Door-to-door time} = \text{time on all legs} + \text{time at all handoffs}
$$

When the same container moves across two or more modes without the goods being repacked, the journey is **intermodal**. A short truck move to or from a port is called **drayage**.

This $3,600 is not the total cost of ownership. It leaves out duty, stock in transit, damage and the other lines of your TCO ledger.

#### 2. The dispute: a box dropped in the yard

A yard crane drops your supplier's sealed container at the Shenzhen port terminal, two days before loading. The carrier that you, the buyer, booked had already accepted it.

> [!question] Who bears the loss?  
> Decide under (a) FOB Shenzhen and (b) FCA Shenzhen terminal.

> [!check]- Answer & Why  
> **(a) The seller.** Under FOB, risk passes only when the goods are on board, and they were not.
>
> **(b) The buyer.** Under FCA, risk passed when the goods were handed to the buyer's carrier.
>
> The accident is the same but the payer differs. This is why FCA suits containers better: FOB leaves the seller carrying risk for a box it no longer controls. Bearing the risk also does not guarantee full recovery, since liability limits and insurance terms still apply.

### Group B: Choosing the mover

#### 3. Four modes, four dials

A **tonne-kilometre** is 1,000 kg moved 1 km. **CO2e** (carbon dioxide equivalent) expresses greenhouse gases as the amount of CO2 with the same warming effect.

| Mode | Cost per kg, long haul | Speed while moving | Capacity per vehicle | Rough g CO2e per tonne-km |
| --- | --- | --- | --- | --- |
| **Sea** | Usually lowest | About 700–900 km per day | Up to about 24,000 TEU | 10–20 |
| **Rail** | Between sea and air | China–Europe: about 2–3 weeks between terminals | About 100 TEU per long China–Europe train | 20–30 |
| **Road** | Often above rail; reaches most doors | About 500–700 km per day with one driver | Usually one 40-foot box | 60–150 |
| **Air** | Highest by far | About 800–900 km per **hour** | About 100–140 tonnes on a large freighter | 500–1,000 |

Emissions figures are orders of magnitude. They change with load, fuel, vehicle and route.

**Emissions example.** Move 10 tonnes from Asia to Europe:

- Sea, 20,000 km at 15 g: $10 \times 20{,}000 \times 15 = 3{,}000{,}000$ g, or **3 tonnes CO2e**.
- Air, 10,000 km at 600 g: $10 \times 10{,}000 \times 600 = 60{,}000{,}000$ g, or **60 tonnes CO2e**.

Air flies half the distance here and still emits 20 times as much.

**Back to Suez.** A 20,000-TEU ship holds as much as about $20{,}000 / 100 = 200$ trains. Rail can rescue some urgent boxes, but it cannot absorb a queue of giant ships.

#### 4. FCL or LCL: rent the box or share it

- **FCL (full container load):** you book the whole container, even if you do not fill it.
- **LCL (less than container load):** you share a container and pay for your space. A warehouse called a **container freight station** combines shipments at origin and separates them at destination.

How often your cartons are loaded or unloaded:

|  | FCL | LCL |
| --- | --- | --- |
| Path | Factory → sealed box → warehouse | Factory → truck → station → shared box → station → truck → warehouse |
| Carton handling events | 2 (into box, out of box) | 6 (into and out of truck, box, truck) |
| Effect | Fewer chances to damage or lose cartons | More handling and extra waiting days |

**Find where the ranking flips.** Your forwarder quotes:

- LCL: $300 fixed per shipment plus $140 per cbm, with a 1 cbm minimum.
- FCL, one 20-foot box: $2,400.

$$
300 + 140v = 2{,}400 \quad\Rightarrow\quad v = 15 \text{ cbm}
$$

Below 15 cbm, LCL has the lower quote. Above it, FCL does, as long as the cargo fits in the box. These quotes do not price damage or delay, so near 15 cbm those can decide it.

#### 5. When air is the economical choice

A chip plant needs 60 kg (0.3 cbm) of **test sockets**, small fittings that hold a chip while it is tested. They go from Penang, Malaysia, to Germany.

**Worked comparison**, using the LCL quote above and an air quote of $100 fixed plus $4.50 per kg:

1. **Sea LCL.** The box is 0.3 cbm, but the minimum is 1 cbm: $300 + 140 \times 1 = \$440$.
2. **Air.** $100 + 4.50 \times 60 = \$370$.
3. **Why air wins.** On a tiny shipment, sea's fixed fee and minimum charge dominate. You pay for space you do not use.

Air is $70 cheaper on this quote **and** much faster. At 500 kg in 2 cbm, the answer reverses: sea costs $580 and air costs $2,350.

**Faded example: now finish the air journey.**

| Step | Days |
| --- | --- |
| Truck to Penang airport | 1 |
| Security screening, export clearance, wait for flight | 1 |
| Flight, including a connection | 1 |
| Unload, import clearance, release | 2 |
| Truck to plant | 1 |

> [!question] Complete the reasoning  
> The plant has 8 days of spare sockets.
>
> 1. What is the door-to-door time, and what share is the flight step?
> 2. Which saves more: a connection that is 0.25 day faster, or filing import documents early to save 1 day?
> 3. Can a 7-week sea LCL journey substitute?

> [!check]- Answer & Why
>
> 1. $1+1+1+2+1 = 6$ days. The flight step is $1/6$, about 17%.
> 2. **Early filing**, which saves four times as much. The largest delay here is at a handoff.
> 3. **No.** Seven weeks is 49 days against 8 days of cover. A cheaper quote that arrives after the stock runs out does not do the same job. So air can make sense even when it costs more than sea.

---

### Discriminative Contrast

| Confusable twins | First | Second | Test question |
| --- | --- | --- | --- |
| **Transit time** vs **door-to-door time** | One leg, such as sailing | All legs and waits | "From which door to which door?" |
| **Physical handoff** vs **risk transfer** | Goods change vehicle or custodian; there can be many | Who bears loss changes, at the point set by the Incoterms rule | "Did it move, or did responsibility move?" |
| **FCL** vs **full container** | A booking of the whole box | A box with no usable space left | "Are you renting it or filling it?" |
| **Lowest freight quote** vs **lowest TCO** | One cost line | The whole ledger | "What have we not counted?" |

The last pair applies to unit price too. A supplier that is cheaper per unit can cost more once freight, duty, pipeline stock, buffer and poor quality are added.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sketch it  
> Draw a rail journey from a factory in China to a German warehouse via Kazakhstan, Russia, Belarus and Poland. Track widths (**gauges**) differ between China and Kazakhstan, and again between Belarus and Poland. Mark where time and damage risk collect.

> [!check]- Answer & Why  
> Factory → **truck** → China rail terminal *(lift, wait for train)* → **rail** → China–Kazakhstan border *(box moved to other wagons)* → **rail** → Belarus–Poland border *(moved again, EU entry checks)* → **rail** → German terminal *(lift, release)* → **truck** → warehouse.
>
> Starred steps are handoffs, where queues and lifting damage collect. The border crossings are also chokepoints: avoiding the sea does not remove them. Track vibration and temperature can cause damage during the legs too.

> [!question] 2. Choose and defend  
> Using the quotes in chunk 4, how would you ship 14 cbm of fragile sensors?

> [!check]- Answer & Why  
> LCL costs $300 + 140 \times 14 = \$2{,}260$, which is $140 less than FCL at $2,400. **FCL is still a strong choice**: for $140 more, carton handling events fall from 6 to 2 and the station waits disappear. LCL is defensible if the cartons are well protected and the date has slack.

> [!question] 3. Settle the claim  
> Goods are sold CIF Hamburg. A forklift punctures the container while it is being moved between ships at a hub port (**transshipment**). The buyer says, "The seller paid freight to Hamburg, so this is the seller's loss." Is that right?

> [!check]- Answer & Why  
> **No.** Under CIF, risk passed to the buyer when the goods were on board at origin, although the seller pays carriage to Hamburg. The buyer can look to the insurance and the carrier. The minimum insurance CIF requires covers mainly major casualties and may well exclude this damage, and carrier liability is limited. Containerised cargo is usually better sold CIP, which also requires wider cover.

> [!question] 4. Test the proposal  
> A manager says: "We have two chip suppliers in Asia, so we are safe. Or we could reshore to a supplier 900 km away by road, which is automatically safer." Give the question you would ask about each claim.

> [!check]- Answer & Why  
> **Two suppliers:** "What do they share?" If both rely on one tier-2 material source, port, airport or canal, one event can stop both.
>
> **Reshoring:** "Where do the new supplier's inputs come from, and which single handoffs remain?" A short final road leg may sit on top of the same overseas chip source, plus one bridge or tunnel. Reshoring can lower risk, but the distance alone does not show it.

> [!question] 5. Correct the plan  
> "The flight takes one day, so order air freight one day before we run out."

> [!check]- Answer & Why  
> Flight time is not delivery time. In the Penang example the door-to-door time is 6 days, so ordering one day ahead would leave about 5 days without sockets. Order at least 6 days ahead, and earlier if booking or packing takes time.

---

### Retention Anchors

- **Journey = legs + handoffs.** Add both.
- **Sea:** bulk and low cost. **Air:** speed at a high price and high emissions.
- **Rail:** a middle option on long overland routes. **Road:** reaches the door.
- **FCL:** rent the box. **LCL:** share it, with more handling.
- **Small shipment?** Check minimums and fixed fees before rejecting air.
- **Deadline first,** then compare the options that can meet it.
- **Where it broke** and **who pays** are separate questions.
- **Two suppliers** can still share one chokepoint.
