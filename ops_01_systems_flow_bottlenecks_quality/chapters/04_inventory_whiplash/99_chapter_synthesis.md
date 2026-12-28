## Chapter 4 Synthesis: Inventory Whiplash

### Cross-Unit Mental Model Map

Solid arrows show causes. Dotted arrows show where a fix or check acts.

```mermaid
flowchart TD
    A["Shopper demand changes"] --> B["Each stage sees only the orders it receives"]
    B --> C["Ordering rule reacts"]
    D["Long lead time"] --> E["More weeks of demand to cover"]
    E --> C
    D --> F["Ignored pipeline stock causes repeat orders"]
    C --> G["Order swings grow upstream: bullwhip"]
    F --> G
    H["Batched and synchronized orders"] --> G
    G --> I["Shortages"]
    G --> J["Excess stock"]
    I --> K["Rationing by order size invites padding"]
    K --> G
    J --> L["Sharp order cuts"]
    L --> G
    J --> M["Longer flow time and later bad news"]

    N["Share sales data"] -. improves signal .-> B
    O["Count goods on order"] -. prevents .-> F
    P["Shorten lead time"] -. reduces .-> D
    Q["Smaller or staggered orders"] -. smooths .-> H
    R["Allocate by past sales"] -. weakens .-> K
    S["Weekly ledger for each stage"] -. measures .-> G
```

### Side-by-Side Discrimination Table

| Confusable pair | When to use each | Failure if you mix them up |
| --- | --- | --- |
| **Shopper demand** vs **incoming orders** | Demand shows what is being bought. Orders show what your customer stage is asking for. | A pipeline refill looks like a sales boom. |
| **Shelf stock** vs **inventory position** | Shelf tells you what you can sell now. Position tells you how much to order. | You reorder goods already coming, or promise goods you don't have. |
| **Supplier owes you** vs **you owe customers** | Add the first to stock on order. Subtract the second from position. | The order is too big or too small. |
| **Lead time** vs **order interval** | Lead time is order to arrival. Interval is one order to the next. The target covers both. | A target based on lead time alone is too low. |
| **Average the demand estimate** vs **partial correction** | Averaging calms noisy demand readings. Partial correction closes a stock gap gradually. | Cutting routine replacement by $f$ keeps you below target. |
| **Stock** vs **capacity** vs **time buffer** | Stock holds goods ready. Capacity is spare ability to make or serve. Time is slack before something is due. | You pile up goods when spare capacity or time would protect better. |

| Cause of whiplash | Clue to look for | Targeted fix |
| --- | --- | --- |
| Ignored pipeline | Repeated orders for one gap, then a sharp cut | Order from inventory position |
| Order batching | Large orders separated by quiet weeks | Order smaller amounts more often, or stagger |
| Shortage gaming | Orders swell when supply is tight | Allocate by past sales |
| Private order signals | Upstream reads order changes as demand changes | Share sales data |

A clue suggests a cause. Check the ordering rule, schedule and supply conditions before deciding.

### Interleaved Practice Set

> [!question] 1. The empty shelf  
> A shop sells 10 cases a week. Lead time is 3 weeks, it orders weekly, and safety stock is 8 cases. Its shelf is empty. It owes customers 4 cases, 12 cases are on the way, and the wholesaler owes it 10 more.
>
> a) How much should it order?  
> b) Will this order fix next week's shortage?  
> c) What might the wholesaler wrongly conclude?

> [!check]- Answer & Why  
> **a)** Target $= 10 \times (3+1) + 8 = 48$.  
> Stock on order $= 12 + 10 = 22$.  
> Position $= 0 + 22 - 4 = 18$.  
> Order $= 48 - 18 = 30$ cases.
>
> **b)** No. A new order takes 3 weeks to arrive. Next week depends on goods already in the pipeline.
>
> **c)** It may think demand has tripled from 10 to 30. The order is catching up a gap, so sharing sales and stock data would help.

> [!question] 2. Who caused the collapse?
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Shoppers buy | 10 | 10 | 14 | 14 | 14 | 14 |
| Shop orders | 10 | 10 | 22 | 22 | 10 | 6 |
| Wholesaler orders | 10 | 10 | 40 | 34 | 0 | 0 |
>
> The factory manager says, "Demand boomed and then vanished." Test that claim. What would you check next?

> [!check]- Answer & Why  
> The claim is wrong. Shoppers still buy 14 in weeks 5 and 6.
>
> The ranges (highest minus lowest) are **4** for shoppers, **16** for shop orders and **40** for wholesaler orders. Swings grow upstream.
>
> Next, check whether each stage counts stock on order, how often it orders, and whether supply was rationed. The ledger shows amplification, but it does not prove one cause.

> [!question] 3. Four shops, one wholesaler  
> Four shops each sell 5 crates a week. Each orders 20 crates every 4 weeks, all in the same week. Lead time is 2 weeks.
>
> a) What orders does the wholesaler see over 4 weeks?  
> b) What changes if one shop orders each week, still every 4 weeks?  
> c) If every shop instead orders weekly, what happens to its target, ignoring safety stock? What could happen during the switch?

> [!check]- Answer & Why  
> **a)** $80, 0, 0, 0$. Shopper demand is a steady 20 per week in total.
>
> **b)** $20, 20, 20, 20$. Staggering removes the combined lump, although each shop still orders in batches.
>
> **c)** Each target falls from $5 \times (2+4) = 30$ to $5 \times (2+1) = 15$. While shops run down the extra stock, their orders will dip. Warn the wholesaler, or lower targets gradually, so it does not read the dip as lost demand.

> [!question] 4. The comfortable pile  
> A capping machine feeds a packer that uses 200 bottles an hour. There are 600 bottles between them, used oldest first. Capper stoppages usually last up to 1 hour. Bad caps are noticed only at the packer. A manager wants to double the pile "for safety." What do you advise?

> [!check]- Answer & Why  
> Do not double it on this evidence.
>
> - Covering a 1-hour stoppage takes $200 \times 1 = 200$ bottles, so 600 already covers 3 hours.
> - A bottle now waits $600 / 200 = 3$ hours. With 1,200 it would wait 6 hours.
> - A capping fault could affect about twice as many bottles before anyone noticed.
>
> Check caps right after capping, and consider lowering the pile gradually toward 200 plus a margin for variation. Watch stoppages as you go.

### Novel Transfer Challenge

> [!question] The hiring whiplash  
> A call centre has 40 trained agents and now needs 50. Hiring plus training takes 8 weeks. Every 2 weeks, starting today, a manager requests new hires equal to **50 minus the number of trained agents**. Assume all requests are filled, nobody leaves, and new agents arriving in a given week are counted before that week's request.
>
> a) How many people get hired?  
> b) Write a better rule.  
> c) How can the centre cope during the first 8 weeks?  
> d) Later, several team leads compete for limited recruits, and HR shares them in proportion to request size. What would you expect, and what would you change?

> [!check]- Answer & Why  
> **a)** Requests in weeks 0, 2, 4 and 6 are 10 each, because no trainees have finished. That is **40 hires**. At week 8 the first group arrives and requests stop, but 30 more people are still in training. The centre ends with **80 agents** instead of 50.
>
> **b)** Request $= 50 - (\text{trained agents} + \text{people in training or awaiting it})$, with a minimum of zero. The first request is 10, and later requests are 0 if nothing changes. With staff leaving, the rule would also need to allow for departures over the protection time.
>
> **c)** A new hire cannot help soon enough. Use a **capacity buffer** (overtime or cross-trained staff) or a **time buffer** (offering callbacks). A live conversation cannot be made in advance and stored as stock.
>
> **d)** Team leads are likely to pad requests. Allocate using past call workload or another shared measure of need, and make the workload and trainee pipeline visible to everyone.
>
> **Why it transfers:** trainees are stock on order, training is lead time, and padded requests are a distorted demand signal.
