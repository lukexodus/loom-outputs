## The Missing Chip That Stopped the Car

### Advance Organizer

**Where this fits.** In the Suez blockage, finished goods existed but could not move. In the Nokia and Ericsson fire, one plant stopped making chips. This unit covers a harder case: a shortage that continued **even after buyers started ordering again**.

**Prerequisite refreshers**

- *Firms, flows, and tiers:* a tier-1 supplier sells directly to the carmaker, a tier-2 sells to the tier-1, and so on upstream.
- *Nokia and Ericsson:* after a small chip-plant fire, Nokia noticed quickly and secured other supply, while Ericsson reacted too late.

**Five terms before we start**

| Term | Plain meaning |
| --- | --- |
| Microcontroller | A tiny, cheap computer on a chip that runs one job, such as a window motor |
| Wafer | A thin disc of silicon on which many chips are built at once |
| Foundry | A factory that makes chips for other companies |
| Assembly and test | Cutting the wafer into chips, sealing each in a case, and checking it |
| Capacity | The most a factory can produce in a given period |

> [!question] Entry Prediction  
> In spring 2020, carmakers cancelled chip orders while their plants were shut. Later that year car demand recovered and they reordered. A common order-to-delivery time for these chips had been 12–16 weeks.
>
> When would normal supply return? **(A)** Within a few weeks. **(B)** In about 12–16 weeks. **(C)** Much later than 16 weeks.
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **C.** The 12–16 weeks applied while the carmakers' place in production was still being kept. Once they cancelled, other customers took that place. The new order had to wait for room and *then* pass through every production step.

---

### Intuition to Formalism

#### Concrete: what happened

Plants closed and carmakers cancelled chip orders during a shutdown of roughly eight weeks. Demand for electronics that also use chips was rising. When car demand came back sooner than expected, chipmakers had already moved production to other uses. [semiengineering](https://semiengineering.com/automotive-ic-shortage-drags-on/)[mckinsey](https://www.mckinsey.com/br/en/our-insights/coping-with-the-auto-semiconductor-shortage-strategies-for-success)

This is **capacity reallocation after cancelled orders**: a factory gives the freed production time to someone else, and you do not get it back just by asking.

Think of cancelling a restaurant table on a busy night. When you call again, another party is sitting there. The analogy stops there: a table frees up in an hour, while chip production can stay booked for months.

#### Representational: the clock that restarts

A chip passes through several firms, one after another. The times below are **illustrative**.

```mermaid
flowchart LR
    Q["Wait for a foundry slot<br/>10 weeks"] --> W["Foundry makes wafer<br/>14 weeks"]
    W --> P["Assembly and test<br/>5 weeks"]
    P --> S["Ship to tier-1<br/>1 week"]
    S --> M["Tier-1 builds module<br/>2 weeks"]
    M --> C["Ship to car plant<br/>1 week"]
```

A **module** here is the boxed electronic unit that holds the chip and gets bolted into the car.

This is **lead times stacked across tiers**: when each step needs the output of the step before, their times add. Here the total is $10+14+5+1+2+1 = 33$ weeks.

The real figures were long too. Lead times for these chips rose from 12–16 weeks to more than 26. [ey](https://www.ey.com/en_ao/automotive-transportation/how-suppliers-can-build-a-robust-supply-chain-to-overcome-future-shortages)

#### Abstract: the invariant rule

Read every shortage as four links.

| Link | Question to ask | Auto chips, 2020–2022 |
| --- | --- | --- |
| **Trigger** | What broke the match between supply and need? | Cancellations, then a demand rebound |
| **Delay** | How long until a new order becomes a usable part? | Queue plus stacked production times |
| **Buffer** | How long can we run on what we hold? | Usually thin |
| **Recovery** | Can supply exceed need, and by how much? | Little spare capacity |

If nothing is already on the way and there is no other source:

$$
\text{idle weeks} = \max(0,\; W + t_1 + t_2 + \dots + t_n - B)
$$

- $W$ is the weeks waiting for a production slot.
- $t_1 \dots t_n$ are the step times that happen one after another.
- $B$ is the buffer, in weeks of cover (days of cover divided by 7).
- $\max(0, \ldots)$ means a negative result counts as zero, because spare stock cannot create negative downtime.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: Meridian Motors

Meridian is a made-up carmaker. It builds 1,000 cars a week, and each needs one $2 microcontroller. Each car sold brings in $6,000 more than its variable cost, money that goes toward fixed costs and profit. At the moment it reorders, it holds 6 weeks of chips. The step times are those in the diagram.

**Step 1. Find the delay.** $10+23 = 33$ weeks.  
*Why:* the 10 weeks of waiting and the 23 weeks of work and shipping happen in sequence.

**Step 2. Subtract the buffer.** $33 - 6 = 27$ idle weeks.  
*Why:* stock covers only the first 6 weeks of the wait.

**Step 3. Count the lost output.** $27 \times 1{,}000 = 27{,}000$ cars.  
*Why:* a car missing one required part cannot be finished and sold as designed.

**Step 4. Price the loss.** $27{,}000 \times \$6{,}000 = \$162$ million.  
*Why:* fixed costs continue while the money to cover them stops arriving. This assumes those sales are never made up later.

**Step 5. Compare with the part.** The missing chips are worth $27{,}000 \times \$2 = \$54{,}000$.  
*Why it matters:* the loss is 3,000 times the value of the missing parts.

#### Restored flow is not recovery

Suppose chips start arriving again, but only 600 a week for 20 weeks. The shortfall grows by $400 \times 20 = 8{,}000$ cars.

Even a return to 1,000 a week only stops the gap from growing. To shrink it, supply must **exceed** normal need. At 1,100 a week, and if Meridian can also build the extra cars:

$$
\text{weeks to clear} = \frac{\text{backlog}}{\text{supply} - \text{need}} = \frac{8{,}000}{1{,}100 - 1{,}000} = 80
$$

You saw the same shape at Suez: reopening the canal did not instantly clear the queue.

#### Why the real shortage lasted

- **Production is slow.** Even for established products, chip production lead times can exceed four months, and switching manufacturers takes a year or more. [mckinsey](https://www.mckinsey.com/industries/automotive-and-assembly/our-insights/coping-with-the-auto-semiconductor-shortage-strategies-for-success)
- **New shocks hit a stretched system.** A Texas ice storm, a major fire at a Japanese plant, and a drought in Taiwan disrupted chip production in 2021. COVID outbreaks also closed plants in Asia. [NBC News](https://www.nbcnews.com/business/autos/chip-shortage-could-cost-automakers-110-billion-n1267342)
- **Buyers may have over-ordered.** [Inference] Firms fearing shortage probably ordered more than they needed, lengthening queues. Analysts warned of this risk early on. [autotechinsight.spglobal.com](https://autotechinsight.spglobal.com/news/5258648/semiconductor-supply-constraints-expected-to-resolve-by-second-half-of-fiscal-year-2021)

As of September 2021, the consulting firm AlixPartners forecast that 7.7 million vehicles of production would be lost that year. [alixpartners](https://www.alixpartners.com/media-center/press-releases/press-release-shortages-related-to-semiconductors-to-cost-the-auto-industry-210-billion-in-revenues-this-year-says-new-alixpartners-forecast/?view=amp)

#### Misconception 1: "Restart the orders and supply restarts within weeks"

> [!question] Predict  
> Meridian offers to pay double and marks its order "urgent." Does the 33-week delay shrink to 3 weeks?

> [!check]- Answer & Why  
> **Refute:** No. Paying more might move Meridian forward in the queue, reducing the 10-week wait. It does little to the 14 weeks a wafer spends being made.
>
> **Repair:** Split the delay into *waiting for a slot* (sometimes negotiable) and *doing the work* (much harder to compress). An order starts the clock; it does not deliver the part.

#### Misconception 2: "A $2 part cannot stop an expensive product"

> [!question] Predict  
> A buyer switches to a supplier that saves 10 cents per chip but raises the yearly chance of one idle week by 1 in 100. Is this a saving for Meridian?

> [!check]- Answer & Why  
> **Refute:** No. The price saving is $1{,}000 \times 52 \times \$0.10 = \$5{,}200$ a year. The added expected loss is $\frac{1}{100} \times \$6{,}000{,}000 = \$60{,}000$ a year.
>
> **Repair:** A part's importance depends on **what stops without it** and **how fast it can be replaced**, not on its price. The lowest price per part need not give the lowest total cost of ownership, meaning everything the choice costs you, including disruption.

For one chip, a buffer is cheap. Meridian's extra 27 weeks is $54,000 of stock. At a 10\% yearly opportunity cost, the tied-up money costs $5,400 a year, though holding stock has other costs too.

But a car can contain as many as 1,400 chips. A firm has to know which ones are critical and slow to replace. [Yahoo News](https://news.yahoo.com/chip-shortage-could-cost-automakers-130343671.html)

#### Limited sub-tier visibility

**Limited sub-tier visibility** means a firm knows its direct suppliers but not reliably who supplies *them*. Most carmakers generally lacked insight into their suppliers' suppliers. [jalopnik](https://jalopnik.com/toyota-prepared-for-the-chip-shortage-years-ago-why-di-1846641653)

```mermaid
flowchart LR
    subgraph H["Often hidden from the carmaker"]
        F["Foundry F<br/>tier 3"]
        X["Chip firm X<br/>tier 2"]
        Y["Chip firm Y<br/>tier 2"]
    end
    F --> X
    F --> Y
    X --> A["Module maker A<br/>tier 1"]
    Y --> B["Module maker B<br/>tier 1"]
    A --> C["Carmaker"]
    B --> C
```

The carmaker sees two suppliers, A and B, and feels protected. Both depend on foundry F. Buying from two suppliers (**dual sourcing**) does not help if both fail for the same upstream reason.

#### Boundary conditions

The simple idle-weeks rule overstates the stoppage when:

- orders are already in the pipeline,
- someone upstream holds partly finished stock,
- another approved part can be substituted, or
- supply is rationed, so the line slows instead of stopping.

It understates the stoppage if new shocks lengthen the delay. When a product needs several different parts at once, the slowest one sets the restart date.

---

### Contrasting Cases

| Case | Trigger | Delay | Buffer and response | Recovery pattern |
| --- | --- | --- | --- | --- |
| **Auto chips** | Cancellations and demand swing | Long: queue plus stacked steps | Usually thin | Slow, with rationing |
| **Toyota** | Same shortage | Same kind of chips | Much larger chip stock | Hit later, not immune |
| **Nokia vs. Ericsson** | Plant fire | Plant restart time | Speed of detection differed | Early mover secured other supply |
| **Non-example: stock screws** | Order cancelled, then renewed | Days | Sellers have stock on shelves | Quick restart |

**Toyota in detail.** After Japan's 2011 earthquake, it listed about 1,500 parts to stockpile or find alternatives for. It also asked chip partners to hold two to six months of supply. This helped early in 2021, but Toyota still announced deep production cuts later that year, as stocks thinned and COVID outbreaks hit suppliers. A buffer buys time. It does not create capacity. [Bloomberg](https://brp-prod-bcc.bloomberg.com/news/articles/2021-04-07/how-toyota-s-supply-chain-helped-it-weather-the-chip-shortage)[thedrive](https://www.thedrive.com/news/39697/toyota-unhurt-by-global-chip-shortage-after-learning-from-fukushima-nuclear-disaster)

**Why the screws are a non-example.** Orders were cancelled there too, but no scarce production slot was lost and finished stock exists. Cancellation alone does not cause a long shortage.

#### Faded example: your turn

> [!question] Complete the chain  
> A washing-machine maker builds 500 machines a week. Each sale brings in $120 above variable cost. It holds 8 weeks of a control chip. After reordering:
>
| Step | Weeks |
| --- | --- |
| Wait for foundry slot | 6 |
| Wafer production | 12 |
| Assembly and test | 4 |
| Shipping, all legs combined | 2 |
| Module building | 2 |
>
> 1. What is the total delay?
> 2. How many weeks is the line idle?
> 3. What money is lost if sales are not made up?
> 4. The chip firm has stored finished, uncut wafers. How many weeks' worth would prevent any stoppage, if assembly and test can start at once?

> [!check]- Answer & Why
>
> 1. $6+12+4+2+2 = 26$ weeks, because the steps run in sequence.
> 2. $26 - 8 = 18$ idle weeks.
> 3. $18 \times 500 \times \$120 = \$1{,}080{,}000$.
> 4. **18 weeks' worth.** Stored wafers skip the queue and wafer production, so their chips arrive after $4+2+2 = 8$ weeks, just as the plant's own stock runs out. They must then last until newly made wafers deliver at week 26. Where a buffer sits matters, not only how large it is.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A colleague says, "Carmakers reordered in late 2020, so the shortage should have ended by early 2021." Explain why it did not. Use trigger, delay, buffer, and recovery.

> [!check]- Answer & Why
>
> - **Trigger:** cancellations, followed by a faster rebound than expected, after capacity had moved to other buyers.
> - **Delay:** a wait for capacity on top of production times stacked across tiers.
> - **Buffer:** most carmakers held too little to cover that delay.
> - **Recovery:** factories had little spare capacity, new shocks arrived, and clearing a gap needs supply *above* normal need.
>
> An answer that says only "chips take a long time" misses why the usual lead time no longer applied.

> [!question] 2. Discrimination  
> Which shortage is likely to last longer?
>
> - **P:** A port closure holds finished chips for 10 days.
> - **Q:** A foundry running full has given your production slot to another buyer.

> [!check]- Answer & Why  
> **Q, in most cases.** In P the goods already exist, so supply resumes when they move, plus time to clear the queue. In Q the goods have not been made: you must regain a slot and then wait through production. P could still hurt a firm with almost no buffer, but its source of delay is much shorter.

> [!question] 3. Novel transfer  
> A disease outbreak removes many egg-laying hens. A bakery holds 2 weeks of eggs. Replacement chicks have a 4-week wait at the hatchery, take 3 weeks to hatch, and need about 19 more weeks before laying.
>
> Trace the four links. Estimate the gap for this supply route, and name one reason the real stoppage could be smaller.

> [!check]- Answer & Why
>
> - **Trigger:** loss of production capacity (hens).
> - **Delay:** $4+3+19 = 26$ weeks, ignoring delivery time.
> - **Buffer:** 2 weeks.
> - **Recovery:** gradual as new flocks start laying. Closing the backlog, if buyers still want it, needs output above normal need.
>
> The gap on this route is $26-2 = 24$ weeks. The real stoppage could be smaller because unaffected farms may still supply some eggs, the bakery may change recipes, or young hens may already be growing. The calculation applies to the lost supply only when nothing replaces it.

> [!question] 4. Spot the flaw  
> After the chip shortage, a manager proposes: "Move module building to our home country. We already have two module suppliers, so we will be safe." What is wrong?

> [!check]- Answer & Why  
> Moving production home (**reshoring**) relocates only the step that is moved. If both module suppliers still depend on one foundry, the shared chokepoint remains. A new home site could also carry its own local risks. First trace each critical part upstream, then decide whether to add stock, qualify (test and approve) another source, or reserve capacity.

> [!question] 5. Spiral link  
> What would a Nokia-style response have looked like for a carmaker in mid-2020, and why would timing matter?

> [!check]- Answer & Why  
> Watch for warning signs such as rising lead times, ask suppliers where each critical chip is made, and secure capacity early with firm orders. Timing matters because the queue and the production steps cannot be recovered afterward. Early action carries a cost: a firm order may leave you with unwanted chips if demand stays low.

---

### Retention Anchors

**Primitives**

- **Stacked lead time:** times for steps done in sequence add up.
- **Capacity reallocation:** a cancelled slot can go to someone else.
- **Sub-tier visibility:** knowing who supplies your suppliers.

**Causal edges**

- Cancel → slot reassigned → reorder waits in a queue.
- Queue + stacked steps longer than buffer → line stops or slows.
- Supply equals need → the backlog stops growing but does not shrink.
- Shared upstream source → two direct suppliers can fail together.

**Refuted**

- "Reordering restarts supply quickly." The order only starts the clock.
- "Cheap parts have small consequences." Consequences depend on what stops and how quickly you can replace the part.
- "Two suppliers means two independent routes." Only if their upstream dependencies differ.

**One line to carry forward:** *Trigger, delay, buffer, recovery: find how long the gap is, then what it takes to close it.*
