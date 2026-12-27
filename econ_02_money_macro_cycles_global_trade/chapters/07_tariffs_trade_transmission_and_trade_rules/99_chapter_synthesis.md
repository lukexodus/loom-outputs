## Chapter 7 Synthesis: Tariffs, Trade Transmission, and Trade Rules

**[Inference] This label covers the whole sheet.** I built it from your unit anchors, which I have not re-verified line by line, and I invented all the practice countries and numbers. Your source list also cuts off at its last entry.

### Cross-Unit Mental Model Map

**Check these first.** If any is shaky, revisit it before going on.

- **Price level vs. inflation:** how high prices are, versus how fast they keep rising.
- **Saving and investment ($S$, $I$):** national saving is what households, firms and government don't use up on current consumption. Investment is spending on new equipment, buildings and inventories.
- **Appreciation:** your currency buys more foreign currency than before.
- **Reserves:** foreign money and similar assets held by the central bank.
- **Multiplier:** one person's lost income cuts their spending, which cuts someone else's income.

**One concrete story:** a country taxes imported steel. Steelmakers may gain, carmakers pay more, and a partner may hit back at soybeans. The map shows these links in general form.

```mermaid
flowchart TD
    CA["Comparative advantage: gains from trade, with winners and losers"] --> T["Tariff raises the cost of trading"]
    R["WTO promises: binding, MFN, conditional exceptions"] -->|"test legality of"| T
    T --> PT["Pass-through: who bears the tax at each stage"]
    PT --> D["Dearer covered imports"]
    D --> H["Home rivals can expand or raise prices"]
    D --> IN["Taxed inputs raise costs: less output, fewer jobs"]
    D --> TD["Trade diversion to other suppliers"]
    D --> PL["Higher price level: temporary extra inflation"]
    D --> FX["Under a float, currency may appreciate"]
    FX -->|"partly offsets"| D
    FX --> X["Exporters lose sales or income"]
    IN --> X
    T --> RT["Partner retaliates"]
    RT --> X
    X --> M["Lower incomes, then multiplier effects"]
    TD --> BB["Bilateral balance changes"]
    T -->|"only if it shifts"| SI["Saving minus investment"]
    SI --> OB["Overall balance changes"]
    R --> E["Ruling, then compliance, compensation or retaliation"]
```

### Side-by-Side Discrimination Table

| Don't confuse | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Who pays** vs. **who bears** | Who sends Customs the money? | Whose price or income changed? | "The importer pays, so foreigners bear none" (or all) |
| **Input** vs. **finished-good tariff** | Do home firms *use* the good? | Do home firms *compete* with it? | Counting protected jobs but not squeezed users |
| **Higher price level** vs. **ongoing inflation** | Did prices step up once? | Do they keep rising faster? | Treating one step as an endless climb |
| **Bilateral** vs. **overall balance** | What happened with one partner? | What happened with all partners? | Calling diversion a smaller total deficit |
| **Trade diversion** vs. **more home output** | Did the supplier change? | Did home production rise? | Assuming lost imports become home jobs |
| **Currency offset** vs. **retaliation** | Did a market price (the exchange rate) move? | Did a partner government respond? | Blaming all export losses on one of them |
| **Devaluation** vs. **surcharge** | Do import *and* export incentives change? | Are only covered imports taxed? | Expecting a surcharge to boost exports directly |
| **Spending switching** vs. **reducing** | Did *what* people buy change? | Did *how much* they spend change? | Assuming a switch automatically cuts total spending |
| **Applied rate** vs. **binding** | What is charged today? | What ceiling was promised? | Calling every tariff increase a breach |
| **Trade deficit** vs. **reserve problem** | Do imports exceed exports? | Are reserves seriously falling, threatened or inadequate? | Using a deficit alone as a legal defense |

A real-world boundary: as of August 2026, India's appeal of a panel report on its tariffs on information and communications technology goods remained pending because the Appellate Body was not functioning. I cannot verify its status today. [etvbharat](https://www.etvbharat.com/en/bharat/currently-nine-trade-disputes-pending-against-india-under-wto-rules-says-govt-enn26080403616)

### Interleaved Practice Set

Write your answer and your causal chain before opening each one.

> [!question] Problem 1: The washer switch  
> Aland buys washers from Borduria at $500. Cordia offers them at $550, and Aland's own firms at $590. Aland puts a 20% tariff on Borduria only. Pre-tariff prices and the number of washers bought stay the same, and Cordia can supply them all.  
> What happens to the buyer's price, tariff revenue, the balance with Borduria and total import spending?

> [!check]- Answer & Why
>
> - Borduria's washer now costs $500 × 1.20 = **$600**, so buyers switch to Cordia at **$550**.
> - Buyers pay $50 more per washer.
> - Washer tariff revenue is **zero**, because nobody buys the taxed washer.
> - Imports from Borduria stop, so that bilateral washer deficit disappears.
> - Total washer import spending **rises 10%**, from $500 to $550 per washer.
> - Home firms, at $590, gain no sales.
>
> **Why:** this is trade diversion. A smaller bilateral gap says nothing by itself about the total gap or home jobs.

> [!question] Problem 2: The can maker  
> A can costs $100 to make, including $40 of aluminum. A 25% tariff raises the price of *all* aluminum the firm buys by 25%, because home suppliers match the import price. The can sold for $120, and the firm can raise that by only 4%.  
> A minister says, "This helps manufacturing." A critic says, "Inflation will now rise forever." Assess both.

> [!check]- Answer & Why
>
> - Aluminum goes from $40 to $50, so cost goes from $100 to **$110**.
> - The can's price goes from $120 to **$124.80**.
> - The margin falls from $20 to **$14.80**.
>
> **Minister:** aluminum producers can gain while can makers are squeezed. "Manufacturing" is not one group.
>
> **Critic:** a one-time tariff suggests a higher price level and temporary extra inflation. Lasting acceleration would need something more, such as second-round wage and price effects or further tariff increases.

> [!question] Problem 3: Two budgets, one tariff  
> A country has $S = 180$ and $I = 220$, with no net income or gifts from abroad. A broad tariff raises $10 in revenue and lowers private saving by $4. Investment is unchanged.  
> Find the new trade balance if government (a) saves all $10, or (b) spends all $10, with its other finances unchanged.

> [!check]- Answer & Why  
> The starting balance is $S - I = 180 - 220 = -40$.
>
> - **(a)** $S = 180 - 4 + 10 = 186$, so the balance is **−34**. The deficit shrinks.
> - **(b)** $S = 180 - 4 = 176$, so the balance is **−44**. The deficit grows.
>
> **Why:** the same tariff can go with different deficits. Ask what happens to saving and investment. A currency move is part of how trade adjusts to match them.

> [!question] Problem 4: No currency to devalue  
> Calda uses another country's money. Its reserves are falling fast, and it adds a temporary 15% surcharge on consumer imports, taking some rates above their bindings.  
> Why choose this over devaluation? Name two ways it could disappoint. Does falling reserves settle legality?

> [!check]- Answer & Why
>
> - **Why a surcharge:** Calda has no national exchange rate to devalue. A surcharge makes covered imports dearer and raises revenue.
> - **How it could disappoint** (any two): broad exemptions, weak buyer response, no direct export boost, costs on exporters if covered goods are also inputs, retaliation, or total spending staying too high.
> - **Legality:** no. Falling reserves support the case, but the measure must still meet the relevant balance-of-payments conditions and procedures, including being relaxed as conditions improve.

### Novel Transfer Challenge

> [!question] The island cannery  
> Marisol exports canned tuna and has a floating currency. It has a current-account deficit, but its reserves are ample and rising. Its bound tariff on steel sheet is 20%, and it now charges 5%. It proposes 30%, promising jobs, a smaller deficit and legal cover under the balance-of-payments exception.
>
> A can of tuna costs 100 pesos to make, including 42 pesos of steel (tariff included). It sells at a world price of 108 that Marisol cannot influence. Assume all steel, home or imported, rises in price with the full tariff. A large tuna buyer also warns of retaliation.
>
> Advise the government on **legality, the cannery, jobs, the deficit and enforcement**.

> [!check]- Answer & Why  
> **Legality.** The proposed 30% is 10 points above the 20% binding. Ample, rising reserves make a balance-of-payments defense look weak. The current-account deficit alone does not rescue it.
>
> **Cannery.** The pre-tariff steel cost is 42 / 1.05 = 40. At 30% it becomes 40 × 1.30 = 52. Total cost rises from 100 to **110**. At a price of 108, a profit of 8 becomes a **loss of 2** per can. (The steel price rises about 24%, not 25%, because 5% was already charged.)
>
> **Jobs.** Steel producers may hire. The cannery may cut output and jobs. Retaliation would weaken tuna demand further, and lost incomes could spread through the multiplier. Appreciation could add pressure by lowering what tuna sales earn in pesos. The net job effect cannot be found from these facts.
>
> **Deficit.** The total balance changes only to the extent that saving minus investment changes. Lower cannery profits and higher tariff revenue pull on saving, and investment may change too, so the direction is not settled here.
>
> **Enforcement.** A member could bring a complaint. An adopted finding plus noncompliance can lead to negotiated compensation or authorized retaliation. An appeal with no body to hear it can leave the report unadopted, unless the parties use another route such as agreed arbitration. A buyer's *threat* is not the same as WTO-authorized retaliation.
>
> **Advice:** do not adopt the 30% tariff on this case. If steel jobs are the goal, compare more targeted support, counting its budget cost and its own trade-rule limits.

**Final checkpoint:** without looking back, explain one tariff in this order: *which price changes → who gains and loses → what happens to total spending, saving and investment → which promise applies*. If a step stalls, revisit that unit before moving on.
