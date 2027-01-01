## Chapter 6 Synthesis: Commodity Markets: Why Food Prices Jump

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph SHOCKS["Supply channels"]
        H["Harvest: grain not grown"]
        T["Transport: grain cannot move"]
        P["Policy: grain may not be sold abroad"]
        I["Input: costly fertilizer"]
    end

    H -->|"smaller harvest"| A["Grain available to buyers"]
    T -->|"stranded stock"| A
    P -->|"smaller world offer"| A
    I -.->|"possibly smaller later harvest"| H

    S["Carryover stock and stocks-to-use ratio"] -->|"buffers shortfalls"| A
    A -->|"shortfall beyond spare stock"| R["Price rises to ration use"]
    A -->|"store covers the gap"| L["Thinner buffer next year"]
    L -->|"less protection"| S

    M["Blending mandate"] -->|"demand barely responds to price"| R
    O["Dearer oil"] -->|"fuel plants can pay more"| R
    O -->|"raises fertilizer cost"| I

    R -->|"harder to cut back, bigger rise"| B["Burden falls most on those least able to pay"]
    R --> F["Fear of shortage"]
    F -->|"export restrictions"| P
    F -->|"panic buying and hoarding"| A
    C["Credible promise of supply"] -->|"weakens"| F

    R -->|"price seen now"| D["Later planting decisions"]
    D -->|"after the growing lag"| H

    U["Higher futures price"] -->|"more reason to store"| A
    K["Speculation"] -.->|"added effect must be shown and sized"| U
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when | Think of the second when | Failure mode if you swap them |
| --- | --- | --- | --- |
| **Harvest size** vs **carryover stock** | Asking how much grain was newly grown | Asking what was left over before this harvest | Predicting a crisis from a poor harvest while ignoring a full store |
| **Stock quantity** vs **stocks-to-use ratio** | Tracking the physical store | Judging how much cover it gives against current use | Calling an unchanged store "just as safe" after use has grown |
| **Harvest channel** vs **transport channel** | Grain was never grown | Grain exists but cannot reach buyers | Telling farmers to grow more when the block is a closed route |
| **Export restriction** vs **panic buying and hoarding** | A government keeps grain at home | Buyers pull purchases forward or hold supplies back | Lifting a ban and expecting hoarding to stop without restoring confidence |
| **Blending mandate** vs **price-responsive fuel demand** | Fuel makers must buy even when the crop is dear | Fuel makers buy less when the crop gets expensive | Expecting high prices to shrink fuel use of grain when the law blocks that |
| **Gross grain to fuel** vs **net gap** | Counting what enters fuel plants | Subtracting the feed that actually returns | Overstating the loss, or assuming by-products cancel all of it |
| **Old price** vs **new price** | Explaining what was planted for this harvest | Explaining what this harvest sells for and what may guide later planting | Letting today's price change crops already in the ground |
| **Hedging** vs **speculation** | The contract offsets a risk already held | The contract takes on price risk for hoped profit | Treating a hedge larger than the harvest as fully protective |

### Interleaved Practice Set

> [!question] Problem 1: Twin islands  
> North Isle and South Isle each use 100 tonnes of grain a year, spread evenly, with one harvest and no trade. North Isle holds 30 tonnes of carryover and South Isle holds 6. Both expect a harvest of 100 tonnes, but both get 90.
>
> 1. What were each island's weeks of cover before the harvest?
> 2. Where does price jump more, and why?
> 3. A headline says, "Harvest down 10%, so prices will rise 10%." What is wrong with it?

> [!check]- Answer & Why
>
> 1. **North:** $30/100 = 0.30$, or $0.30 \times 52 = 15.6$ weeks. **South:** $0.06 \times 52 \approx 3.1$ weeks.
> 2. **South Isle.** North can keep use at 100 by drawing 10 from store, ending with 20. South has only $90 + 6 = 96$ available, so use must fall by at least 4 tonnes even if the store is emptied. Price has to rise until use fits, and it rises further if buyers cannot easily cut back.
> 3. The price move depends on spare stock and on how hard cutting back is, not only on the size of the harvest loss. North is not unaffected either: its ratio falls to 0.20 (10.4 weeks), leaving less protection next year.

> [!question] Problem 2: The mid-season announcement  
> After planting has finished, a government orders fuel makers to use 20 million tonnes of grain this season, none of which they would otherwise have bought. Processing returns 6 million tonnes as animal feed. Stocks are low. An official says, "High prices will make farmers fix this within weeks."
>
> 1. What is the net gap?
> 2. Evaluate the official's claim.
> 3. By which routes can the market adjust, now and later?

> [!check]- Answer & Why
>
> 1. $20 - 6 = 14$ million tonnes.
> 2. The claim fails on timing. This season's planted area was decided on an earlier price, and a high price cannot add grain that has not grown. A new planting decision produces something to sell only after the growing lag.
> 3. **Now:** stock drawdown and reduced use, driven by a higher price. Low stocks and a mandate that does not bend make the jump larger. Harvesting and storage are fixed or limited in how much they can add. **Later:** more land, higher yields, or a mix with less use. Little new land at home does not mean little effect, so also check eaters and land abroad.

> [!question] Problem 3: "The harvest failed"  
> World wheat production is normal. War closes a major exporter's port. A second exporter bans sales. Importers then rush to order several months early, and the price doubles. A commentator says, "Clearly the harvest failed."
>
> 1. Which channels or behaviors are actually shown?
> 2. Why can a record harvest elsewhere still leave a country unable to buy?
> 3. What single kind of announcement could weaken the panic, and what would make it work?

> [!check]- Answer & Why
>
> 1. **Transport** (closed port), **policy** (export ban) and **panic buying** (orders pulled forward). The facts give no harvest failure: production is normal. A price spike alone does not tell you whether output fell.
> 2. Grain that is grown is not the same as grain offered and deliverable. A country that depends on imports through a thin market can be cut off by blocked routes, bans and rival buyers.
> 3. A **promise of supply**, such as a large holder committing to sell. It works only if it is credible, meaning buyers believe the grain exists, can move and will be offered. A believed promise reduces the fear that drives extra buying.

> [!question] Problem 4: The short crop  
> A farmer expects 100 tonnes and sells futures on 80 tonnes at ₱20,000 per tonne. Only 50 tonnes are harvested. At delivery, both the futures and cash price are ₱26,000. Ignore fees.
>
> 1. What is the farmer's total revenue after the futures result?
> 2. Which part of the contract acted as a bet?
> 3. A neighbor says, "Someone on the other side made money, so speculators caused the price rise." Respond.

> [!check]- Answer & Why
>
> 1. Crop sale: $50 \times 26{,}000 = ₱1{,}300{,}000$. Futures loss: $80 \times (26{,}000 - 20{,}000) = ₱480{,}000$. Net: **₱820,000**.
> 2. The **30 tonnes** not covered by the crop ($80 - 50$). That part lost $30 \times 6{,}000 = ₱180{,}000$ with no grain gain to offset it.
> 3. A profit does not show cause. Ask for timing, physical holding (was grain stored away from the cash market?), a fair comparison and competing explanations. A short harvest, low stocks or trade restrictions could each raise the price.

### Novel Transfer Challenge

> [!question] The tallo nut squeeze  
> Tallo is a fictional tree nut whose oil is used for cooking. New trees take four years to bear. A world law also requires some tallo oil in transport fuel.
>
| Item (thousand tonnes of nuts per year) | Amount |
| --- | --- |
| Normal harvest | 200 |
| Food use | 150 |
| Required fuel use | 50 |
| Carryover stock | 16 |
>
> A storm cuts this year's harvest by 10%. The largest exporter then limits sales, and shops report families buying oil by the drum. A minister of an importing country says: "Speculators did this. Anyway, high prices will bring new trees, so we only need to wait until next year. Meanwhile, let's buy a huge national stockpile immediately."
>
> 1. Calculate the weeks of cover before the storm and the minimum cut in world use.
> 2. If the fuel requirement stays fixed, what happens to food use?
> 3. Assess each of the minister's three claims or proposals.
> 4. Recommend one action and state what it cannot solve.

> [!check]- Answer & Why
>
> 1. Cover: $16/200 = 0.08$, or $0.08 \times 52 \approx 4.2$ weeks. The harvest falls to 180, so availability is $180 + 16 = 196$. World use must fall by **at least 4 thousand tonnes (2%)**, even with the store emptied. The cut is larger if anyone keeps stock.
> 2. Fuel still takes 50, leaving at most 146 for food. Food use falls by at least $4/150 \approx 2.7\%$. The burden is uneven: households least able to pay cut most. An importer may face a deeper cut than the world figure because of the export limit and hoarding.
> 3. - **"Speculators did this":** not established. A smaller harvest, thin stocks, an export limit and rush buying already offer causes. Any added effect from speculation needs evidence and a size.
>    - **"New trees by next year":** wrong on timing. Trees planted in response to this price bear about four years later. Output from existing trees might recover sooner, but that depends on the storm damage and cannot be assumed. If many growers plant at once, a later glut is possible, though not certain.
>    - **"Buy a huge stockpile now":** risky. Buying in a shortage pulls grain-like supplies out of others' reach, raises price and can feed the panic loop. Build reserves when supply is ample, allowing for storage cost and spoilage.
> 4. **Temporarily relax the fuel requirement**, with coordinated action by the governments that set it. This can free tallo for food, provided fuel makers actually buy less. It does not replace the lost harvest, rebuild stocks, remove export limits or guarantee that freed supply reaches poor households. Targeted help for those households and a credible statement of available supply address part of what remains.
>
> **Why this transfers:** an unfamiliar crop still follows the same chain. Check harvest, stocks, demand that cannot bend, trade behavior and the time needed for new supply before assigning blame.
