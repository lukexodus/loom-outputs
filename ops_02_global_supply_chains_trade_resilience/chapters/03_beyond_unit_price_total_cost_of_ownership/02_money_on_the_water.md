## Money on the Water

Attacks on shipping in the Red Sea, starting in late 2023, sent most container carriers from Asia to Europe around Africa instead of through the Suez Canal. That detour added roughly 7 to 14 days to a voyage. Since September 2026, major carriers have moved part of their services back to Suez, but the return is partial, and a threat made on 19 December put a new detour back on the table. [zedthree](https://zedthree.io/guides/cape-of-good-hope-rerouting)[ifstransit](https://www.ifstransit.com/en/blog/mer-rouge-detours)

Picture a buyer with a shipment of chips on one of those ships. The goods are paid for, but nobody can use them yet. **What does each extra day on the water cost that buyer?**

*All companies, prices and rates in the practice problems below are invented for teaching.*

### Advance Organizer

**Goal.** You will put a yearly or temporary price on goods that are travelling or waiting, and predict what extra sailing days cost.

**What you already have:**

- **Time and tied-up money:** money locked in goods cannot earn or do anything else (opportunity cost), and an annual rate can be scaled to a number of days.
- **Nokia and Ericsson:** after the same ten-minute supplier fire, the speed of detection and response made a large difference to the outcome.
- **Landed cost:** the cost per unit of getting goods to your door, including the price, freight and import duty.

**When to use this procedure.** Use it when goods you have money in spend time on a ship, truck or plane, or sit in reserve.

**The learning path.** First comes the *rate*, because nothing can be priced without it. Next are goods *in motion*. Last is the *reserve*, because a longer journey is one reason to enlarge it.

> [!question] Entry Prediction  
> A buyer pays $140,000 for control modules on the day they are loaded in Asia. The voyage takes 30 days. The buyer's money could otherwise earn 12% a year. The buyer's warehouse charges rent, but the goods are not there yet.
>
> What does holding these goods cost during the voyage?  
> **A.** Nothing, until they reach the warehouse.  
> **B.** Nothing, because no rent is charged at sea.  
> **C.** More than nothing. Estimate how much.

> [!check]- Answer & Why  
> **C.** The money cost alone is
>
> $$
> \$140{,}000 \times 0.12 \times \frac{30}{365} = \$1{,}380.82
> $$
>
> **A fails** because your money left on loading day, not on arrival day. **B fails** because rent is only one cost of holding goods. The money is tied up whether the box is on a shelf or on a ship.

### Conceptual Why + Worked Example

#### Idea 1: The carrying cost rate

Suppose you hold $1,000 worth of chips for one year. Several things eat at you, not just the shelf they sit on.

| What it costs you | In your warehouse | On the water |
| --- | --- | --- |
| Money tied up (could have been used elsewhere) | 12% = $120 | 12\% = $120 |
| Aging and loss (goods become outdated, damaged or missing) | 6% = $60 | 6\% = $60 |
| Storage rent | 5% = $50 | none |
| Insurance on stored stock | 1% = $10 | counted elsewhere* |
| **Total** | **24% = $240** | **18\% = $180** |

*In these examples, voyage insurance is already inside landed cost, so counting it again would charge it twice.

The **carrying cost rate** is the cost of holding goods for one year, written as a percentage of their value. The percentages above are made-up teaching values. A real company has to set its own.

$$
\text{carrying cost} = \text{value} \times \text{annual rate} \times \frac{\text{days}}{365}
$$

- **Value** is the money you have tied up in the goods.
- **Annual rate** is what each dollar costs you over a year.
- **Days ÷ 365** is the share of the year you hold them.

> [!question] Checkpoint 1  
> A colleague says, "Our warehouse is half empty, so extra stock costs us nothing to carry." What is wrong?

> [!check]- Answer & Why  
> Empty space may make the *extra rent* zero. The money tied up and the risk of goods aging or going missing are still there. Carrying cost is not just storage rent.

#### Idea 2: In-transit (pipeline) stock

Say a supplier loads 500 modules **every day**, and each load sails for 30 days.

On day 1, one load is at sea. On day 2, two are. By day 30 there are 30 loads at sea. From then on, one arrives each day as one departs, so **30 loads are always afloat**: 15,000 modules.

Goods that have left the seller but not yet reached you are **in-transit stock**, also called **pipeline stock**. The ships change, but the pipe stays full.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A long see-through pipe full of boxes containing banknotes stretches from a factory across an ocean to a buyer. A much shorter pipe of equal width holds far fewer boxes. A small reserve tank sits beside the buyer.](Attachments/ch03_it02_v1.jpg)
*Same flow, longer pipe: more goods and more cash are inside it at any moment.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**How the picture maps:** pipe length is days in transit, the flow is what you use each day, and the contents are your money in goods form. The buffer tank is the subject of Idea 3.

**Where it breaks:** real cargo moves in ship-sized lumps, not a smooth stream, so the amount afloat steps up and down. The picture also shows nothing about freight prices, so it cannot tell you which route is cheaper overall.

At $40 paid per module, the daily flow is worth $500 \times \$40 = \$20{,}000$. So:

$$
\text{pipeline value} = \text{daily value} \times \text{transit days} = \$20{,}000 \times 30 = \$600{,}000
$$

At 18%, keeping that pipe full costs $\$600{,}000 \times 0.18 = \$108{,}000$ **per year**.

You can check this load by load. One load costs $\$20{,}000 \times 0.18 \times 30/365 = \$295.89$. There are 365 loads a year, giving $108,000. Both routes agree.

#### Idea 3: The extra buffer that long lead times demand

We needed the pipeline first, because now we ask what a *longer* pipe does to your protection.

A **buffer** is reserve stock, measured here in days of cover. Suppose demand suddenly jumps and you order more. The longer the **lead time** (the wait from ordering to receiving), the longer you live on what you already have before the fix arrives. There is also more time for another surprise. Keeping the same protection therefore generally takes a bigger buffer.

In this unit, **the buffer size is given to you**. Do not assume that doubling the lead time doubles the buffer.

A buffer is refilled as it is used, so its level is held all year. Days ÷ 365 equals 1, and yearly cost is simply value × rate. Value it at **landed cost**, since freight and duty have been paid by the time it sits in your warehouse.

#### Worked example: the Cape detour

A European pump maker buys motor-control modules from Asia. Its ships are sent around Africa.

| Given | Suez route | Cape route |
| --- | --- | --- |
| Daily use | 500 modules | 500 modules |
| Days at sea | 30 | 42 |
| Buffer (days of cover) | 20 | 26 |
| Price paid at loading | $40 | $40 |
| Landed cost | $46 | $46 |

The rates are 18% on the water and 24% in the warehouse. We hold prices constant to isolate the effect of time.

**Step 1: Find the daily value afloat.** $500 \times \$40 = \$20{,}000$.  
*Why:* this is what one day of sailing holds.

**Step 2: Find the extra pipeline.** $\$20{,}000 \times 12 = \$240{,}000$.  
*Why:* only the 12 added days change. The first 30 were there already.

**Step 3: Price it for a year.** $\$240{,}000 \times 0.18 = \$43{,}200$.  
*Why:* the pipe stays longer all year. The days are already used in building the $240,000, so do not multiply by days ÷ 365 again.

**Step 4: Find the extra buffer.** $6 \text{ days} \times 500 = 3{,}000$ modules, worth $3{,}000 \times \$46 = \$138{,}000$.  
*Why:* only the added cover is new.

**Step 5: Price the buffer for a year.** $\$138{,}000 \times 0.24 = \$33{,}120$.  
*Why:* this stock is in the warehouse, so it takes the warehouse rate.

**Step 6: Add.** $\$43{,}200 + \$33{,}120 = \$76{,}320$ extra per year.

Keep two numbers apart:

- **Extra cash tied up:** $240,000 + $138,000 = **$378,000**. This is money you must find and leave inside the goods.
- **Extra yearly cost:** **$76,320**. This is the price of leaving it there.

This result excludes any change in the freight bill, which would be a separate line.

```mermaid
flowchart LR
    A["Extra sailing days"] --> B["More goods afloat<br/>(follows from the longer voyage)"]
    A --> C["Longer lead time"]
    C --> D["Bigger buffer<br/>(a choice the buyer makes)"]
    B --> E["Extra cash tied up"]
    D --> E
    E --> F["Apply each annual rate<br/>to get extra cost per year"]
```

### Faded Example

A buyer uses 100 power boards a day (36,500 a year). One supplier is far away and cheaper per board. The other is nearby.

| Given | Far supplier | Near supplier |
| --- | --- | --- |
| Price paid at loading | $20.00 | $24.50 |
| Landed cost | $24.00 | $25.00 |
| Days in transit | 40 | 5 |
| Buffer (days of cover) | 60 | 10 |
| Yearly landed spend | $876,000 | $912,500 |

Use 18% in transit and 24% in the warehouse.

> [!question] Fill in the missing steps  
> **A (done for you).** Far, in transit: $100 \times \$20 \times 40 = \$80{,}000$ afloat, and $\times 0.18 = \$14{,}400$ a year.  
> **B.** Far, buffer cost per year = ?  
> **C.** Near, in-transit cost per year = ?  
> **D.** Near, buffer cost per year = ?  
> **E.** Add each supplier's carrying cost to its landed spend. Which costs less, and by how much?

> [!check]- Answer & Why  
> **B.** $60 \times 100 = 6{,}000$ boards. $6{,}000 \times \$24 = \$144{,}000$. $\times 0.24 = \$34{,}560$.  
> **C.** $100 \times \$24.50 \times 5 = \$12{,}250$. $\times 0.18 = \$2{,}205$.  
> **D.** $10 \times 100 \times \$25 = \$25{,}000$. $\times 0.24 = \$6{,}000$.  
> **E.**
>
> - Far: $876,000 + $14,400 + $34,560 = **$924,960**
> - Near: $912,500 + $2,205 + $6,000 = **$920,705**
>
> **Near costs $4,255 less a year**, although its landed spend is $36,500 higher. The lowest price per unit did not give the lowest cost. This is not a rule that nearby always wins: it is the result of these figures, and it counts only price, delivery and carrying costs.

### Boundary Conditions & Failure Modes

#### A lost shipment and a disputed risk

A lot of modules bought FOB is lost mid-ocean. The buyer says, "We never received them, so the loss is the seller's." Under FOB, risk passed when the goods were on board, so **the buyer bears that loss**. Cargo insurance is what may protect the buyer.

Two lessons follow. Carrying cost does not price the loss of a particular shipment beyond whatever average loss the rate includes. Also, the point where risk transfers does not tell you **when your money left**. The money-tied-up part of the rate counts only from then.

#### Where the formula can mislead

| Failure mode | What goes wrong | What to do |
| --- | --- | --- |
| Double counting | Insurance or freight appears in both landed cost and the rate | Count each cost once |
| The switch itself | A sudden detour opens a one-time gap in arrivals | Check the buffer against the gap |
| Sudden outdating | A chip redesign makes all held units obsolete at once | Treat it as a separate rare, severe event |
| Changing values | Prices or daily use shift during the year | Recalculate each period |

For the pump maker, if ships already at sea are diverted and nothing else changes, 12 days of arrivals are delayed. Its 20-day buffer could fall to 8 days, even though the yearly arithmetic looks tidy.

#### Cost arithmetic is not a risk map

- **Two suppliers** can both depend on one tier-2 chip factory, or both ship through one chokepoint. Two names do not guarantee two independent paths.
- **Reshoring** (moving production closer to home) can shorten one journey while leaving a distant, single-source input in place.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A device maker uses 200 chips a day. It pays $75 per chip at loading, and landed cost is $80. The rates are 20% in transit and 25% in the warehouse. A detour adds 10 sailing days, and the company adds 8 days of buffer. The detour arrangement lasts 73 days.
>
> 1. How much extra cash is tied up while it lasts?
> 2. What is the extra carrying cost for the 73 days?

> [!check]- Answer & Why  
> **1. Cash**
>
> - Afloat: $200 \times \$75 \times 10 = \$150{,}000$
> - Buffer: $200 \times 8 \times \$80 = \$128{,}000$
> - Total: **$278,000**
>
> **2. Cost**
>
> - Yearly rate of cost: $\$150{,}000 \times 0.20 + \$128{,}000 \times 0.25 = \$62{,}000$
> - For 73 days: $\$62{,}000 \times 73/365 =$ **$12,400**
>
> The detour is temporary, so charging $62,000 would overstate it five times. This treats the extra stock as present for 73 days and simplifies the build-up and wind-down.

> [!question] Transfer: the reshoring slide  
> A company buys finished boards from overseas: 200 a day, $30 each at loading, 35 days at sea.
>
> It proposes assembling them at its own nearby plant. The plant would import a chip set ($18 per board) from **the same chip factory** the old supplier used, on **the same 35-day sea route**. Finished boards, valued at $32, would spend 1 day on a truck. Use 18% for all goods in transit.
>
> The slide says, "Transit drops from 35 days to 1, so money in transit nearly vanishes and supply risk goes with it." Test both claims.

> [!check]- Answer & Why  
> **Money**
>
> - Before: $200 \times \$30 \times 35 = \$210{,}000$ afloat, costing **$37,800** a year
> - After, chips: $200 \times \$18 \times 35 = \$126{,}000$
> - After, boards: $200 \times \$32 \times 1 = \$6{,}400$
> - After, total: **$132,400**, costing **$23,832** a year
>
> Tied-up cash falls by $77,600 and yearly cost by $13,968. That is a real gain, but the pipe did not nearly vanish. Much of it **moved upstream** to the chip imports.
>
> **Risk:** the dependence on one chip factory and one sea route remains. The company now also depends on its own plant.
>
> **Verdict:** this is not enough to approve or reject the plan. It leaves out the plant's fixed and variable costs, stock inside the plant, and any change in buffers.

### Retention Anchors

**Decision triggers**

- "The goods haven't arrived yet": ask when the money left.
- "The voyage is getting longer": price the pipeline, then ask whether the buffer changes.
- "This supplier is cheaper": add the cost of goods travelling and waiting.
- "We moved it closer": ask where the inputs still come from.

**Invariants**

- One shipment or one stretch of time: value × annual rate × days ÷ 365.
- A steady pipeline: daily value × transit days gives **cash tied up**. Multiply by the rate for **yearly cost**.
- Each permanent extra sailing day costs daily value × rate per year. For the pump maker, that is $20,000 × 0.18 = $3,600.

**Error traps**

| Trap | Correction |
| --- | --- |
| "At sea, holding is free." | Paid-for goods tie up money wherever they are. |
| "Carrying cost means rent." | It also includes money, aging, loss and insurance. |
| Reporting tied-up cash as the cost | Cost is that cash multiplied by the rate and time. |
| Applying days ÷ 365 twice | A pipeline value already contains the transit days. |
| "A lower unit price means a lower cost." | Compare the other costs too. |
| "Closer or dual-sourced means safe." | Trace shared suppliers and routes. |
