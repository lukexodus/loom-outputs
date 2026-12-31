## Chapter 0 Synthesis: Foundations: Chains, Cargo, Money, and Chance

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Buyer's need"] --> B["Orders go upstream, tier by tier"]
    B --> C["Goods are made and move downstream"]
    B --> S["Branches may share a deeper source"]

    C --> D["Size the cargo: kg and m³"]
    D --> E["Choose boxes and movers"]
    E --> F["Leave, Carry, Enter, Collect"]
    F --> G["Customs release AND carrier release"]
    G --> H["Sale"]
    H --> P["Payment goes upstream"]

    E --> I["Freight"]
    F --> J["Duty"]
    F --> K["Days waiting"]
    K --> L["Cost of tied-up money"]
    M["Fixed and variable costs at this volume"] --> N["Total cost of each option"]
    I --> N
    J --> N
    L --> N

    S --> Q["Chance × loss = expected cost"]
    R["Protection: a certain cost"] -->|"lowers chance or loss"| Q
    R --> N
    N --> T["Compare options"]
    Q --> T
    T --> U["Check: can we survive the worst year?"]
    V["Sunk cost"] -.->|"leave out"| T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | Failure if mixed up |
| --- | --- | --- | --- |
| **A:** Tier 1 / **B:** deeper tiers | "Who sells to us directly?" | "Who do our suppliers depend on?" | You miss a shared source |
| **A:** Upstream / **B:** downstream | "Which way is raw material?" | "Which way is the final customer?" | You trace a problem the wrong way |
| **A:** Weight (kg) / **B:** room (m³) | "Is it too heavy?" | "Is it too bulky?" | You book too few boxes |
| **A:** Carrier / **B:** forwarder | "Who moves the cargo?" | "Who arranges the movement?" | You chase the wrong party |
| **A:** Customs release / **B:** carrier release | "Has the government let it through?" | "Will the carrier hand it over?" | Cargo sits although one step is done |
| **A:** Negotiable bill of lading / **B:** sea waybill | Control of the goods must pass through a document | No original needs to be surrendered | Delivery stalls, or control is given up too early |
| **A:** Quoted price / **B:** total cost | "What does the seller charge?" | "What do we bear altogether?" | The cheap quote turns out dearer |
| **A:** Fixed / **B:** variable cost | The total stays put as volume changes, within a range | Each extra unit adds to it | You reuse a unit cost at the wrong volume |
| **A:** Sunk / **B:** avoidable cost | No remaining choice can change it | A choice can still change it | Past spending steers the decision |
| **A:** Lower chance / **B:** lower loss | You want the bad event less often | You want it to hurt less | You buy protection that misses the real weakness |
| **A:** Expected cost / **B:** worst-year loss | "Which is cheaper on average over the long run?" | "Can we get through a bad year?" | You pick a cheap option that could ruin you |
| **A:** Booked / **B:** owned | Space or service is reserved | Ownership has passed to you | You assume rights you don't have |

### Interleaved Practice Set

> [!question] 1. The cheaper quote  
> A shop is choosing between two suppliers. Money costs 12% per year. Duty is 5% of the goods price. Each "days" figure counts from that payment until the sales money comes back.
>
|  | Supplier A (far) | Supplier B (near) |
| --- | --- | --- |
| Goods | $40,000, 120 days | $43,000, 30 days |
| Freight | $4,400, 90 days | $2,000, 30 days |
| Duty paid | 30 days | 30 days |
>
> (a) Which has the lower total cost?  
> (b) A colleague says, "B is nearer, so it's also safer." What would you check?

> [!check]- Answer & Why  
> **(a)** Duty is $2,000 for A and $2,150 for B. Each payment gets its own clock, using $C = V \times r \times d/365$.
>
|  | A | B |
| --- | --- | --- |
| Goods, freight, duty | $46,400.00 | $47,150.00 |
| Tied-up money on goods | $1,578.08 | $424.11 |
| Tied-up money on freight | $130.19 | $19.73 |
| Tied-up money on duty | $19.73 | $21.21 |
| **Total** | **$48,128.00** | **$47,615.05** |
>
> **B is cheaper by $512.95**, although A looks cheaper before you count time.
>
> **(b)** Trace B's upstream suppliers. A nearby supplier may rely on the same distant source as A.

> [!question] 2. Stuck at the port  
> Your cargo has cleared customs and the duty is paid. The carrier will not release it: a negotiable bill of lading was issued, and your supplier still holds the original while waiting for your final payment.
>
> You booked Trucker X and paid a $300 non-refundable deposit, with $500 still due if you use them. Trucker Y offers the same job for $450 in total. Both can come on whatever day the cargo is released.
>
> (a) Why can't you collect, and what must happen?  
> (b) Which trucker should you use?

> [!check]- Answer & Why  
> **(a)** There are two locks. Customs has opened one, but the carrier's is still closed. Settle payment with the supplier so the original is surrendered to the carrier in the proper way. Paying duty does not do this. Waiting also keeps your money tied up.
>
> **(b)** Use **Trucker Y**. The remaining choice is $500 for X against $450 for Y. The $300 is sunk under both, so the totals are $800 and $750. You save $50.

> [!question] 3. Bring assembly home?
>
|  | Home assembly | Overseas assembly |
| --- | --- | --- |
| Fixed cost per year | $60,000 | $10,000 |
| Variable cost per unit | $14 | $19 |
| Disruption chance per year | Flood: 1 in 50 | Port closure: 1 in 10 |
| Loss if it happens | $100,000 | $30,000 |
>
> (a) At 12,000 units a year, which has the lower expected total cost?  
> (b) What about 8,000 units?  
> (c) You learn that home assembly imports its motors through **the same port**. A closure would cost the home plant $20,000. Does your answer to (a) change?

> [!check]- Answer & Why  
> **(a)** **Home**, by $11,000.
>
> - Home: 60,000 + (14 × 12,000) + (1/50 × 100,000) = **$230,000**
> - Overseas: 10,000 + (19 × 12,000) + (1/10 × 30,000) = **$241,000**
>
> **(b)** **Overseas**, by $9,000.
>
> - Home: 60,000 + 112,000 + 2,000 = **$174,000**
> - Overseas: 10,000 + 152,000 + 3,000 = **$165,000**
>
> Lower volume spreads home's larger fixed cost over fewer units.
>
> **(c)** Home's expected cost rises by 1/10 × 20,000 = $2,000, to **$232,000**. It still wins at 12,000 units, but one port closure now hurts both options. Moving assembly did not move the whole chain.

> [!question] 4. How many boxes, and which quote?  
> An order is 50 m³ and 30,000 kg. Use these planning limits.
>
| Box | Room | Weight limit | Freight each |
| --- | --- | --- | --- |
| 20-foot | 28 m³ | 21,000 kg | $1,500 |
| 40-foot | 58 m³ | 21,000 kg | $2,200 |
>
> (a) Which box size gives the cheaper freight, and how many TEU is that?  
> (b) Your forwarder says, "It's booked." Do you now own that ship space?

> [!check]- Answer & Why  
> **(a)**
>
> - **20-foot:** by room, 50/28 rounds up to 2. By weight, 30,000/21,000 rounds up to 2. You need **2 boxes, $3,000, 2 TEU**.
> - **40-foot:** by room, 1. By weight, 2. You need **2 boxes, $4,400, 4 TEU**.
>
> Choose the **20-foot boxes** and save $1,400. Weight rules out using a single 40-foot box.
>
> **(b)** No. Booked is not owned. The forwarder has arranged movement, and the carrier moves the cargo.

### Novel Transfer Challenge

> [!question] The clinic with "two suppliers"  
> A dialysis clinic buys filters from two distributors. It discovers that both get the fibre inside the filters from **one factory**. A fibre stoppage has an assumed chance of 1 in 20 per year.
>
| Plan | Yearly protection cost | Loss if stoppage happens |
| --- | --- | --- |
| Do nothing | None | $400,000 |
| Hold extra stock | $50,000 of paid-for filters (money costs 10\% per year), plus $2,000 storage | $100,000 |
| Add a different fibre source | $1.50 extra on each of 12,000 filters, plus $6,000 fixed | $40,000 |
>
> The clinic can absorb at most **$120,000** in one year, counting protection cost and loss together. It has also already paid $3,000, non-refundable, to audit its current distributors.
>
> (a) Which plan would you choose at 1 in 20?  
> (b) Test chances of 1 in 100 and 1 in 3. Does your choice change?  
> (c) What does the money calculation leave out?

> [!check]- Answer & Why  
> **Set up the costs.** The clinic has two direct suppliers but only one fibre source. Extra stock costs (50,000 × 0.10) + 2,000 = **$7,000** a year. The second source costs (1.50 × 12,000) + 6,000 = **$24,000** a year. The $3,000 audit is sunk, so leave it out.
>
> **(a) and (b)** Expected yearly cost is protection cost + (chance × loss).
>
| Plan | 1 in 100 | 1 in 20 | 1 in 3 | Bad-year total |
| --- | --- | --- | --- | --- |
| Do nothing | $4,000 | $20,000 | $133,333 | $400,000 |
| Extra stock | $8,000 | **$12,000** | $40,333 | $107,000 |
| Second source | $24,400 | $26,000 | **$37,333** | $64,000 |
>
> - **At 1 in 20:** choose extra stock. It has the lowest expected cost and stays within $120,000.
> - **At 1 in 100:** doing nothing has the lowest expected cost, but its bad year exceeds the limit. Extra stock is the cheapest plan that passes.
> - **At 1 in 3:** choose the second source. It now has the lowest expected cost.
>
> So the choice depends on whether the chance could be as high as 1 in 3. Gather evidence on that before committing. The table also assumes the stated losses still hold, for example that the stock lasts through the stoppage and the second source is truly independent further upstream.
>
> **(c)** A missed treatment can harm a patient, and a dollar figure does not capture that fully. The clinic might reasonably pay more for stronger protection, or combine stock with a second source after pricing that plan.
