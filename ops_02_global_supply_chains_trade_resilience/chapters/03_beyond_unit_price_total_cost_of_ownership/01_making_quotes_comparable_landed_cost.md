## Making Quotes Comparable: Landed Cost

### Advance Organizer

A fire stops the usual heat-sink supplier to a chip-test plant. The plant needs 10,000 units, and three replacement quotes arrive (a **quote** is a seller's offered price and conditions):

| Quote | Term and named place | Price per unit |
| --- | --- | --- |
| A | EXW, supplier's factory | $4.25 |
| B | FOB, Kaohsiung port | $4.30 |
| C | DDP, buyer's plant | $5.15 |

**Goal:** turn quotes on different terms into one comparable number, the delivered cost of each unit.

**Refreshers**

- A percentage means nothing until you name its base, and money tied up in goods has an opportunity cost that grows with time.
- DDP is an arrival rule: the seller carries cost and risk to the named place, handles import clearance and pays duty, leaving unloading to the buyer.

**When to use this:** the quotes cover the same goods and quantity, and you can bring each to the same physical destination.

> [!question] Entry Prediction  
> Which quote is cheapest once the heat sinks are unloaded at the plant? For quote B, what amount do you expect import duty to be charged on?

> [!check]- Answer & Why  
> The three prices alone cannot rank the quotes, because each pays for a different stretch of the journey. With the cost lines in the worked example, the order comes out **C, B, A**, the exact reverse of the price order.
>
> Duty on B depends on the importing country's law. In the worked example it is charged on the goods **plus** ocean freight and insurance, although the supplier's invoice shows neither.

### Conceptual Why + Worked Example

#### Three ideas

**Landed cost per unit** is everything spent to get the goods to your chosen destination, cleared for use, divided by the number of units:

$$
\text{Landed cost per unit}=\frac{(\text{quoted price}\times Q)+\text{lines the term leaves to you}}{Q}
$$

$Q$ is the quantity. **Cost lines the term leaves to the buyer** are the charges not already inside the quoted price. Add each once. Skipping one flatters that quote; adding one the seller already paid penalizes it.

**Customs value** is the amount the importing country's law applies the duty rate to. The **customs value basis** is the rule for what goes into it:

$$
\text{Duty}=\text{duty rate}\times\text{customs value}
$$

It usually starts from the price actually paid for the goods, then adds or removes specified costs. It is not automatically the invoice total.

#### Where each price stops

```mermaid
flowchart TD
    A["Goods ready at factory<br/>EXW price stops here"] --> B["Load truck, haul to port,<br/>clear export, load vessel"]
    B --> C["On board at origin port<br/>FOB price stops here"]
    C --> D["Ocean freight and insurance"]
    D --> E["Port of entry<br/>CIF-type customs value closes here"]
    E --> F["Terminal handling, import clearance,<br/>duty, truck to plant"]
    F --> G["At plant, ready to unload<br/>DDP price stops here"]
    G --> H["Unloading<br/>buyer adds this on all three"]
```

This diagram tracks **cost only**. Risk and title are separate handoffs.

#### Setup

The plant is in **Country K**, an invented importer with an invented 10% duty. K uses a full **CIF-type basis** (cost, insurance, freight): customs value is the goods plus every cost of getting them to K's port of entry, including insurance. Charges incurred after arrival are excluded. All amounts are US dollars per shipment.

| Cost line | $ | A: EXW | B: FOB | C: DDP |
| --- | --- | --- | --- | --- |
| Load truck at factory | 200 | add | in price | in price |
| Truck to origin port | 900 | add | in price | in price |
| Export clearance | 150 | add | in price | in price |
| Port handling, load vessel | 350 | add | in price | in price |
| Ocean freight | 2,800 | add | add | in price |
| Cargo insurance | 200 | add | add | seller's risk |
| Destination terminal handling | 450 | add | add | in price |
| Customs broker (files the import entry) | 300 | add | add | in price |
| Import duty | computed | add | add | in price |
| Truck to plant | 700 | add | add | in price |
| Unload at plant | 200 | add | add | add |

Insurance is not compulsory for the buyer under EXW or FOB. It is included because the buyer carries transit risk there, while the DDP seller carries it. Assume the $200 policy covers the whole journey that the buyer is at risk for.

#### Solve

| Step | A: EXW | B: FOB | Why |
| --- | --- | --- | --- |
| 1. Goods: price × 10,000 | 42,500 | 43,000 | Put prices and fees on a shipment basis |
| 2. Origin lines | 1,600 | 0 | FOB already includes them |
| 3. Freight + insurance | 3,000 | 3,000 | Neither price includes them |
| 4. Customs value (1+2+3) | 47,100 | 46,000 | K counts everything up to entry |
| 5. Duty: 10% of step 4 | 4,710 | 4,600 | Apply the rate to the legal base |
| 6. Other destination lines | 1,650 | 1,650 | 450 + 300 + 700 + 200 |
| 7. Landed total (4+5+6) | 53,460 | 52,250 | All buyer spending |
| 8. **Per unit** | **$5.346** | **$5.225** | Divide by 10,000 |

**C: DDP** is $51,500 + $200 unloading = $51,700, or **$5.170 per unit**. Do not add duty again.

**Ranking: C, then B, then A.** The lowest unit price produced the highest delivered cost.

#### Why the DDP total is not the duty base

The DDP price of $51,500 already contains duty and post-arrival services. Suppose the invoice separately identifies $1,450 of these services (terminal 450, broker 300, truck 700). With $V$ as customs value:

$$
51{,}500 = V + 0.10V + 1{,}450 \quad\Rightarrow\quad V=\frac{50{,}050}{1.10}=45{,}500
$$

Duty is $4,550, not 10\% of $51,500 ($5,150). Philippine valuation rules, for example, exclude post-importation transport and Philippine duties and taxes from dutiable value, provided they are shown apart from the price. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/50030)[elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/38377)

The reverse error happens with B: 10% of the $43,000 FOB invoice gives $4,300, which is $300 too little under K's rule.

### Faded Example

The same plant now buys **8,000 cooling fans**. Country K applies an invented 5% duty.

| Quote | Price per unit |
| --- | --- |
| A: EXW factory | $6.00 |
| B: FOB origin port | $6.20 |
| C: DDP plant | $6.85 |

| Group of lines | Shipment cost |
| --- | --- |
| Factory loading 150, truck 600, export clearance 120, vessel loading 250 | $1,120 |
| Ocean freight 2,000, insurance 240 | $2,240 |
| Terminal 400, broker 280, truck to plant 500 | $1,180 |
| Unloading at plant | $160 |

> [!question] Fill the missing steps  
> **A (done):** goods 48,000; customs value 48,000 + 1,120 + 2,240 = 51,360; duty 2,568; total 51,360 + 2,568 + 1,180 + 160 = 55,268, or **$6.909 per unit**.
>
> **B:** goods = ____; customs value = ____; duty = ____; total = ____; per unit = ____.
>
> **C:** lines to add = ____; total = ____; per unit = ____.
>
> **Ranking:** ____. Why are the origin lines absent from B?

> [!check]- Answer & Why  
> **B:** goods 49,600. Customs value 49,600 + 2,240 = 51,840. Duty 5% × 51,840 = 2,592. Total 51,840 + 2,592 + 1,340 = 55,772, or **$6.972 per unit**.
>
> **C:** add unloading only. Total 54,800 + 160 = 54,960, or **$6.870 per unit**.
>
> **Ranking: C, A, B.** The FOB price already pays the origin lines, so adding $1,120 again would count them twice. They still sit inside B's customs value because they are part of the $6.20 price.

### Boundary Conditions & Failure Modes

#### The valuation basis changes

"CIF-type" is a family resemblance, not a line-by-line rule.

- **Philippines:** the statute adds transport from the port of exportation to the port of entry, related loading, unloading and handling from the exporting country, and insurance. Country K's blanket rule is a simplification. Confirm with a broker how factory-to-port trucking and terminal charges are treated. [lawphil](https://lawphil.net/statutes/repacts/ra2016/ra_10863_2016.html)[ecodalplus](https://www.ecodalplus.com/ecodals/taxation/Customs-Modernization-and-Tariff-Act)
- **United States:** the price paid for imports excludes international freight, insurance and related charges. On a true ex-factory sale, separately paid foreign inland freight is not added to the price. [cbp](https://cbp.gov/sites/default/files/assets/documents/2023-Mar/Produce%20ICP%20%2016%20Mar%202023.pdf)[law.cornell.edu](https://www.law.cornell.edu/cfr/text/19/152.103)

The duty may also be a fixed amount per unit, zero, or carry additional duties. Check the rate for the product's tariff classification and country of origin.

#### The quote does not work as written

| Failure | Consequence | Response |
| --- | --- | --- |
| Buyer cannot clear export under EXW | The goods may not be able to leave | Request an FCA quote |
| Seller cannot complete import clearance under DDP | The delivered price is not executable | Request a DAP quote and add import lines |
| Containers handed over at a terminal but quoted FOB | Risk stays with the seller until loading on board, after the seller has lost physical control | Consider FCA and re-list the lines |
| Named places differ | Some transport is missing from one total | Bring every quote to the same destination |
| Import VAT (a sales-type tax collected at entry) applies | It may or may not be a true cost to you | Exclude it if reclaimable, include it if not; check what a DDP price covers |

#### Freight moves after you calculate

A landed cost is a snapshot. The Red Sea diversions that began in late 2023 showed how quickly ocean rates can jump. If freight in the heat-sink case rises by $3,000 before it is fixed, A becomes $5.676 and B becomes $5.555, because both the freight **and the duty on it** rise. C stays at $5.170 only if the seller is still bound to that price.

#### Cost is not risk

- A cargo dispute turns on the risk-transfer point. A FOB buyer bears loss after the goods are on board, however attractive the landed figure looked.
- Two quoting suppliers may depend on the same tier-2 metal supplier, so having both does not remove that chokepoint.
- A domestic quote has fewer border lines, but that does not show it is safer.
- This figure does not price waiting time, late delivery or defects. It also does not price how long your money is tied up.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Country K buys **4,000 vacuum-valve seal kits** for chip-making equipment. Duty is an invented 8%, using K's basis above.
>
> Quotes per unit: **EXW $20.00**, **FOB $20.50**, **DDP plant $23.15**.
>
> Shipment lines: factory loading $100; truck to port $700; export clearance $200; vessel loading $400; ocean freight $2,400; insurance $200; terminal $500; broker $300; truck to plant $600; unloading $200.
>
> Rank the quotes by landed cost per unit.

> [!check]- Answer & Why
>
|  | EXW | FOB | DDP |
| --- | --- | --- | --- |
| Goods or quoted total | 80,000 | 82,000 | 92,600 |
| Origin lines added | 1,400 | 0 | 0 |
| Freight + insurance added | 2,600 | 2,600 | 0 |
| Duty added | 6,720 | 6,768 | 0 |
| Destination lines added | 1,600 | 1,600 | 200 |
| **Total** | **92,320** | **92,968** | **92,800** |
| **Per unit** | **$23.08** | **$23.24** | **$23.20** |
>
> **Ranking: EXW, DDP, FOB.** DDP is not automatically cheapest, and neither is the lowest price automatically dearest. Only the completed lines settle it.

> [!question] Transfer: import versus domestic  
> A US plant needs 6,000 brackets.
>
> - **Import:** CIF US port, $12.00 per unit. The invoice separately identifies $4,000 of international freight and insurance. Invented duty rate: 15%. Buyer's remaining lines: terminal $600, broker $400, truck $900, unloading $100.
> - **Domestic:** $14.20 per unit delivered to the plant; buyer unloads for $100.
>
> A manager claims: (1) import duty is 15% of $72,000; (2) if the cargo is damaged at sea, the seller bears it because the seller paid freight; (3) buying domestically is automatically lower risk.
>
> Compare landed costs and assess all three claims.

> [!check]- Answer & Why  
> **Import:** customs value is 72,000 − 4,000 = 68,000. Duty is 10,200. Do not add freight or insurance again, since the CIF price includes them. Total is 72,000 + 10,200 + 2,000 = 84,200, or **$14.03 per unit**.
>
> **Domestic:** 85,200 + 100 = 85,300, or **$14.22 per unit**. The import is $1,100 cheaper on this shipment.
>
> 1. **False.** The US basis removes the international freight and insurance, so duty is $10,200, not $10,800.
> 2. **False.** Under CIF, risk passes when the goods are on board at origin, although the seller pays carriage to the destination. The buyer bears the transit loss and may claim on the insurance, within its cover.
> 3. **Unsupported.** A domestic maker may rely on the same imported tier-2 material, or have a single plant. Trace the supply chain before judging risk.

### Retention Anchors

**Decision triggers**

- Quotes carry different three-letter terms or named places: calculate landed cost before ranking.
- Duty appears: ask for the importing country's valuation basis, the rate and the product classification.

**Invariants**

- Same goods, same quantity, same destination.
- Every buyer-paid line appears exactly once.
- The duty base follows the law, which may differ from the invoice total.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Lowest unit price wins" | A low price may stop early in the journey |
| "Duty is rate × invoice" | Build or back out the customs value first |
| "DDP needs duty added" | The seller's price already includes it |
| "DDP leaves nothing to add" | Unloading normally remains |
| "Seller pays freight, so seller bears risk" | Cost and risk can transfer at different points |
