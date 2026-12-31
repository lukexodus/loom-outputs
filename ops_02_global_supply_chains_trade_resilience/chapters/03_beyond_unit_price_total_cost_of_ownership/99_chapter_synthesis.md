## Chapter 3 Synthesis: Beyond Unit Price: Total Cost of Ownership

The chapter comes down to one question: **what will it cost to get good units, when you need them, from each supplier?** The quoted price is only the first line of that answer.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Supplier quote"] --> T["Trade term and named place"]
    T --> L["Landed cost: every buyer-paid line once"]
    V["Customs value, rate, classification"] --> L
    FX["Exchange rate moves before conversion"] --> P["Home-currency amount paid"]
    C["Price-adjustment clause triggers"] --> P
    P --> L

    PT["Payment timing"] --> D["Days that cash is tied up"]
    TR["Transit days"] --> D
    B["Buffer stock days"] --> D
    D --> H["Carrying cost"]

    DEF["Defect rate"] --> PQ["Cost of poor quality"]
    DEL["Delays beyond free time"] --> F["Demurrage and detention"]
    VOL["Volume"] --> S["Setup cost per unit"]

    L --> TCO["Total cost of ownership"]
    H --> TCO
    PQ --> TCO
    F --> TCO
    S --> TCO

    TCO --> BE["Break-even: what flips the ranking?"]
    U["Shared parts, routes, or sites"] --> W["Bad-year exposure"]
    BE --> DEC["Supplier decision"]
    W --> DEC
===END_MERMAID_DIAGRAM===
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Landed cost** vs **TCO** | You need the cost of getting goods to a named destination | You are choosing a supplier and must include holding, quality, delays and setup | A low delivered price hides expensive problems |
| **Cash tied up** vs **carrying cost** | You ask how much money is stuck | You ask what it costs to have it stuck | The whole stock value gets counted as an expense |
| **One shipment** vs **steady pipeline** | value × rate × days ÷ 365 | daily value × transit days × rate gives yearly cost | Days get divided by 365 twice, or a one-off is treated as yearly |
| **Cost transfer** vs **risk transfer** | You ask who pays a bill | You ask who bears loss or damage at that point | You assume the freight payer is also carrying the risk |
| **Demurrage** vs **detention** | Free time is exceeded in the terminal | Free time is typically exceeded outside the terminal | You fix the wrong bottleneck |
| **Exchange-rate exposure** vs **price-adjustment clause** | A rate can change your cost before conversion | An agreed number can change the billed price | "Priced in my currency" is read as "price cannot change" |
| **Expected cost** vs **bad-year cost** | You compare average outcomes over many orders | You ask whether you can survive one failure | A rare, large loss looks harmless |
| **Sunk cost** vs **one-time future cost** | Money is spent and unrecoverable: leave it out | Money is still to be spent: include it | The past drives the choice, or setup cost is forgotten |

### Interleaved Practice Set

> [!question] 1. The quote that wins too early  
> You need 1,000 units. Customs here values duty on goods plus freight plus insurance.
>
> - **Supplier A:** FOB origin port, $10.00 per unit. You also pay freight $1,200, insurance $100, duty at 5\%, and clearance plus inland delivery $600. You pay for the goods at shipment.
> - **Supplier B:** DDP your warehouse, $12.60 per unit. You pay $100 to unload. You pay for the goods 30 days after arrival.
>
> Transit is 43 days and money costs 18% a year. A's quote already includes unloading in the $600. Ignore timing differences for the smaller bills. Which supplier costs less?

> [!check]- Answer & Why  
> **A's landed cost**
>
> - Goods: $10,000
> - Customs value: $10,000 + $1,200 + $100 = $11,300
> - Duty: $11,300 × 5\% = $565
> - Total: $10,000 + $1,200 + $100 + $565 + $600 = **$12,465**
>
> **B's landed cost:** $12,600 + $100 = **$12,700**. Duty is already in the DDP price.
>
> **Timing:** A takes your $10,000 earlier by 43 + 30 = 73 days.  
> $10,000 × 0.18 × 73 ÷ 365 = **$360**
>
> A costs $12,465 + $360 = **$12,825**, so **B is cheaper by $125**.
>
> **Why:** A wins on landed cost but loses once payment timing is added. Risk also differs: under FOB it passes to you once the goods are on board at origin, while under DDP the seller carries it to the named destination.

> [!question] 2. The voyage gets longer  
> A route change permanently adds 10 sailing days. You buy $5,000 of goods per day, pay at departure, and money costs 20% a year. You also decide to hold 4 more days of buffer stock.
>
> 1. What is the added yearly cost of money?
> 2. A colleague says, "Switch to the local assembler and the problem disappears." What do you check?

> [!check]- Answer & Why  
> **1. Added cost**
>
> - Pipeline: $5,000 × 10 = $50,000 more tied up, costing $50,000 × 0.20 = $10,000 a year
> - Buffer: $5,000 × 4 = $20,000 more tied up, costing $20,000 × 0.20 = $4,000 a year
> - Total: **$14,000 a year**
>
> This covers money only. Storage, aging, loss and insurance could add more.
>
> **2. What to check:** Where do the assembler's parts come from, and by which route? If they cross the same water, the delay has only moved one step upstream. Then compare the assembler's full cost with the $14,000 and the other current costs.
>
> **Why:** Do not apply days ÷ 365 again. The pipeline value already contains the days, and the 20% rate is already yearly.

> [!question] 3. How many defects can the cheaper supplier have?  
> You need 10,000 units this year. Each defect costs $30 extra.
>
| Line | Supplier X | Supplier Y |
| --- | --- | --- |
| Landed cost per unit | $20.00 | $21.50 |
| New setup cost | $8,000 | $0 |
| Expected delay fees | $2,000 | $1,000 |
| Defect rate | unknown, $x$ | 1% |
>
> You also spent $5,000 last year on a trial with X, which cannot be recovered. Other costs are equal.
>
> 1. At what defect rate do X and Y tie?
> 2. What happens if you need only 5,000 units and the setup cost and delay fees stay the same?

> [!check]- Answer & Why  
> **1. At 10,000 units**
>
> - X: $200,000 + $8,000 + $2,000 + (10,000 × $x$ × $30) = $210,000 + $300,000$x$
> - Y: $215,000 + $1,000 + (100 × $30) = $219,000
> - Tie: $x$ = **3%**
>
> X is cheaper below 3% defects.
>
> **2. At 5,000 units**
>
> - X: $100,000 + $8,000 + $2,000 + $150,000$x$ = $110,000 + $150,000$x$
> - Y: $107,500 + $1,000 + $1,500 = $110,000
> - Tie: $x$ = **0%**
>
> X can only tie if it is perfect. Any defects make Y cheaper.
>
> **Why:** The $5,000 trial is sunk. The new $8,000 is not, and it weighs more heavily when spread over fewer units.

> [!question] 4. Which price is really fixed?  
> Two suppliers offer equal goods on the same delivery term.
>
> - **E:** €50,000, with 30% paid now and 70% paid in 73 days. Today €1 = $1.10.
> - **F:** $56,000, paid in full in 73 days. If a steel index rises more than 5% above its base of 200, the price rises by 40% of the index's full percentage rise.
>
> Money costs you 12% a year. In 73 days, the euro will be $1.18 and the index 220. Which is cheaper? What changes if the index stays at 200?

> [!check]- Answer & Why  
> **E**
>
> - Deposit: €15,000 × 1.10 = $16,500
> - Balance: €35,000 × 1.18 = $41,300
> - Cost of paying the deposit early: $16,500 × 0.12 × 73 ÷ 365 = $396
> - Total: **$58,196**
>
> **F with the index at 220:** the index rose 10%, which passes the 5% trigger. The price rises 40% × 10% = 4%, giving **$58,240**. E is cheaper by $44.
>
> **F with the index at 200:** **$56,000**. F is cheaper by $2,196.
>
> **Why:** F is billed in dollars, but its price can still move. A $44 gap is too small to call E safely better, because a tiny rate change could reverse it. These are "what if" values, since you would not know them when choosing.

### Novel Transfer Challenge

> [!question] Medals for race day  
> You organize a charity run and need 4,000 finisher medals by a fixed date.
>
> **Supplier M (overseas)**
>
> - $3.00 per medal, delivered to your local port, duty unpaid
> - Duty is 10%, on a customs value of $12,000
> - Clearance and trucking cost $500
> - A new mold costs $800
> - Medals and mold are paid in full 146 days before you would pay a local supplier
>
> **Supplier N (local)**
>
> - $4.20 per medal, delivered to your door, paid on delivery
>
> Money costs 15% a year. You estimate a 10% chance that M arrives late. Lateness would cost an extra $9,000 for stand-in medals, later mailing and related fees. Treat N as on time for the first calculation. N then mentions that it buys its blank medals from M's factory.
>
> 1. Which is cheaper on average?
> 2. What does M cost if it is late?
> 3. What late probability makes them tie?
> 4. What would you ask before deciding?

> [!check]- Answer & Why  
> **M before any lateness**
>
| Line | Cost |
| --- | --- |
| Medals | $12,000 |
| Duty | $1,200 |
| Clearance and trucking | $500 |
| Mold | $800 |
| Early payment: $12,800 × 0.15 × 146 ÷ 365 | $768 |
| **Total** | **$15,268** |
>
> **N:** 4,000 × $4.20 = **$16,800**
>
> 1. **Average:** M costs $15,268 + (10\% × $9,000) = **$16,168**, which is $632 less than N.
> 2. **If late:** M costs **$24,268**, which is $7,468 more than N.
> 3. **Tie:** $15,268 + $9,000p = $16,800, so p is about **17%**.
> 4. **Ask:**
>    - When will N's blanks arrive? Are they already in local stock? If not, N may share M's delay, and the "on time" assumption fails.
>    - What is the 10% estimate based on?
>    - Can the event absorb a $24,268 outcome?
>    - Would ordering earlier lower the late risk enough to justify the extra cost of holding money and medals?
>
> **Why:** M has the lower average cost under these assumptions, but this is a single event with a fixed date. If N has the blanks in hand, paying $632 more than M's average cost could be a sensible price for avoiding the bad outcome. If N does not, you have two quotes and possibly only one real source.
