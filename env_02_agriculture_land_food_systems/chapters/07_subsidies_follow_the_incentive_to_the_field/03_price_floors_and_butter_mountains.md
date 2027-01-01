## Price floors and butter mountains

### Advance Organizer

**Where you are:** Chapter 7, unit 3. You have seen how a subsidy on an *input* (free pumping power in Punjab) changes what happens in the field. This unit looks at support for the *price of the output*.

**What you need from before:**

- **Grain stocks** (↺ ch06.it01): food kept from one period to cover use in a later one.
- **Price jumps** (ch06.it02): when buyers can't cut back much, a small shortfall moves the price a lot.
- **Plant now, sell later** (↺ ch06.it03): farmers decide what to grow using the price they *expect*.

**Problem this solves:** A government wants to protect farmers from low prices. How does that one promise end up filling warehouses, changing fields and reaching farmers in other countries?

> [!question] Entry Prediction  
> Butter would normally sell for $3 per kg. A government promises: "We will buy any butter you cannot sell for $4 per kg." Predict what happens to (a) the amount produced, (b) the amount shoppers buy, and (c) the leftover after three years.

> [!check]- Answer & Why  
> (a) Production **rises**, because each kg is now sure to earn more, so extra cows and feed become worth paying for.  
> (b) Shoppers buy **somewhat less**, because butter costs them more.  
> (c) The leftover **piles up**. The gap between made and bought appears every year, and stored butter accumulates until something removes it.

### Concrete-to-Abstract Model

#### 1. The case: a butter mountain

The European Community (the forerunner of the EU) guaranteed minimum prices for dairy products. Public agencies bought what could not be sold at those prices. Butter held in these public stores reached 1,323,000 tonnes in August 1986. It was down to about 146,000 tonnes by December 1988, which the UK government credited to limits on milk production and a programme to get rid of stocks. [api.parliament.uk](https://api.parliament.uk/historic-hansard/lords/1988/dec/12/milk-quotas-and-butter-mountains)

Three terms describe the machinery:

| Term | Plain meaning |
| --- | --- |
| **Guaranteed minimum price** (a "price floor") | A price the government promises producers will not have to sell below |
| **Government purchase and storage** | The action that makes the promise real: a public agency buys the unsold amount and keeps it |
| **Surplus disposal** | Getting rid of the stored amount: sell, give away, convert, export or destroy |

#### 2. Put numbers on it

These numbers are **invented for teaching**. They are not the European figures. We also assume that cheaper butter from abroad is kept out; how a border does that is the next unit.

| Price per kg | Farmers make per year | Shoppers buy per year |
| --- | --- | --- |
| $3 (no floor) | 100,000 t | 100,000 t |
| $4 (floor) | 120,000 t | 95,000 t |

**Step 1: find the gap.** $120{,}000 - 95{,}000 = 25{,}000$ t. *Why:* the government must take what shoppers don't, or the price would fall below $4.

**Step 2: cost of buying it.** 25,000 t is 25,000,000 kg, and $25{,}000{,}000 \times 4 = 100{,}000{,}000$, so **$100 million**.

**Step 3: follow the stock.** A stock changes by inflow minus outflow. With no outflow, it grows by 25,000 t a year, reaching **75,000 t after three years**.

**Step 4: add storage.** At $0.30 per kg per year, holding 75,000 t costs **$22.5 million a year**, on top of new purchases. Old butter also loses quality. In late 1986, about 280,000 tonnes of Europe's stored butter was at least two years old. [api.parliament.uk](https://api.parliament.uk/historic-hansard/written-answers/1986/dec/03/intervention-stores)

#### 3. The structure

```mermaid
flowchart TD
    A["Guaranteed price above market price"] --> B["Farmers expect more per tonne"]
    A --> F["Shoppers pay more, buy less"]
    B --> C["More land or animals"]
    B --> D["More fertilizer, feed, water per unit of land"]
    C --> E["More output"]
    D --> E
    D --> N["More nitrogen surplus and pumping"]
    E --> G["Gap: made minus bought"]
    F --> G
    G --> H["Government buys: public stock grows"]
    H --> I["Surplus disposal"]
    H -. "release in a shortage" .-> S["Softens a price spike"]
    I --> J["Keep storing: cost, ageing"]
    I --> K["Cheap, free or animal feed at home"]
    I --> L["Sell abroad below the floor price"]
    L --> M["Lower prices for farmers elsewhere"]
```

**Invariant (what stays true):**

$$
\text{change in public stock} = \text{amount bought} - \text{amount disposed of}
$$

While the floor stays above the price at which buyers would take everything, the gap keeps coming. A one-off clearance empties the warehouse but leaves the cause in place.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: the floor reaches the field

A wheat farmer chooses a nitrogen fertilizer rate. Nitrogen costs $1.50 per kg, so each extra 50 kg per hectare costs **$75**. The figures are illustrative.

| Nitrogen rate (kg/ha) | Yield (t/ha) | Extra yield from last 50 kg | Value at $150/t | Value at $300/t floor |
| --- | --- | --- | --- | --- |
| 50 | 4.8 | 1.8 t | $270 | $540 |
| 100 | 6.0 | 1.2 t | $180 | $360 |
| 150 | 6.7 | 0.7 t | $105 | $210 |
| 200 | 7.0 | 0.3 t | **$45** | **$90** |

1. **At $150:** stop at 150 kg. The next step earns $45 but costs $75.
2. **At $300:** go to 200 kg. The same 0.3 t is now worth $90, more than $75. *The crop's physics did not change; the value of the extra grain did.*
3. **Nitrogen check:** assume each tonne of grain carries off 20 kg of nitrogen. The extra 0.3 t removes only 6 kg of the extra 50 kg. The other **44 kg is added surplus**, open to leaching, runoff or gas loss.

**Planted area moves too.** Take a poor field yielding 3 t/ha that costs $600/ha to farm. At $150 it earns $450 and loses money. At $300 it earns $900 and gets ploughed, possibly replacing pasture or habitat. Since production = yield × area, the floor can raise both.

#### Worked example B: the surplus goes abroad

The government sells its 25,000 t overseas at $2 per kg. It paid $4, so it receives $50 million and **loses $50 million**, before storage. Selling abroad below the home price or below cost is often called **dumping**.

Some of that butter lands in Country B:

| Country B | Before | After cheap butter arrives |
| --- | --- | --- |
| Price per kg | $3.00 | $2.20 |
| Local farmers make | 10,000 t | 6,000 t |
| Buyers buy | 10,000 t | 12,000 t |
| Local farmers' sales money | $30 million | $13.2 million |

*Why:* local butter must now compete with the cheap import. Town buyers gain. Dairy households lose sales and may sell cows. If the cheap supply later stops, herds take years to rebuild, leaving buyers exposed to a thin world market.

This happened outside our toy model too. In 1993 the UK Parliament heard concerns that subsidised European beef sent to West Africa was disrupting local cattle production. The World Trade Organization's members agreed in 2015 to end export subsidies. [api.parliament.uk](https://api.parliament.uk/historic-hansard/written-answers/1993/may/27/west-africa-ec-beef-exports)[eu.boell.org](https://eu.boell.org/en/node/6443)

#### Misconception repair: "Price support costs only the government budget"

**Why it tempts:** the budget is the one cost that gets printed as a single number.

**Why it is wrong:** follow the butter.

| Who or what bears it | What happens | In the government budget? |
| --- | --- | --- |
| Taxpayers | Buy at $100m, resell for $50m, plus up to $7.5m for a year's storage | Yes: up to $57.5m |
| Home shoppers | Pay $1 more on each of 95 million kg, and buy 5,000 t less | **No**: $95m extra |
| Farmers in Country B | Sales money falls by $16.8m | **No** |
| Land and water | More inputs, more land, more nitrogen surplus | **No** |

Here the shoppers' extra bill alone is larger than the budget cost.

**The other side of the ledger:** home farmers gain a higher and steadier price, which reduces the boom-and-bust risk of planting blind. A public stock released in a bad year can soften a price spike. Whether that is worth the costs depends on the numbers and on what would happen otherwise.

#### Faded practice: your turn

A country would produce and buy 10 million t of grain at $200/t. It sets a floor of $260/t. Farmers now grow 11.5 million t and buyers take 9.6 million t.

> [!question] Complete steps 2 to 4  
> **Step 1 (done):** gap $= 11.5 - 9.6 = 1.9$ million t.  
> **Step 2:** What does the government pay for the gap?  
> **Step 3:** How much extra do home buyers pay for the grain they still buy?  
> **Step 4:** The government exports the gap at $170/t. What is its loss before storage, and who else is affected?

> [!check]- Answer & Why  
> **Step 2:** $1.9 \text{ million} \times 260 = 494$ million dollars. The agency pays the floor price for every unsold tonne.  
> **Step 3:** $(260 - 200) \times 9.6 \text{ million} = 576$ million dollars. The floor raises the price of *all* grain sold at home, not only the surplus.  
> **Step 4:** It gets back $1.9 \text{ million} \times 170 = 323$ million, so it loses **171 million dollars**. Farmers in importing or competing countries face more supply and a likely lower price, while buyers there may gain. Home fields also carry the extra input use.  
> **Check the misconception:** buyers' extra 576 million is more than three times the 171 million net budget loss.

#### A current case: India

India announces a **minimum support price (MSP)** for certain crops and buys large amounts of rice and wheat. On 1 July 2026, its central public stock was about 92.6 million tonnes of wheat and rice, against a required level of about 41.1 million. [businesstoday](https://www.businesstoday.in/latest/economy/story/global-food-security-faces-fresh-risks-but-indias-grain-buffer-offers-a-cushion-560357-2026-10-08)

Read this carefully:

- The required level is a deliberate buffer, and public grain also supplies food programmes. Not every stored tonne is waste.
- An announced price is not automatically a floor. In May 2026, officials reported that many winter-season crops were selling wholesale below their MSP. A promise holds only where someone actually buys. [dailypioneer](https://www.dailypioneer.com/news/government-foodgrain-nearly-three-times-of-buffer-requirement)
- `[Inference]` Where assured rice buying meets free pumping power (ch07.it01), both would push towards more rice and more pumping.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> In your own words, explain how a guaranteed price in one country can reduce the number of dairy cows kept in another. Name each causal link.

> [!check]- Answer & Why  
> Guaranteed price above the market level → farmers expect more per unit → production rises while home buying falls → a gap appears → government buys it and stocks grow → storing is costly, so surplus is exported below the home price → supply rises abroad and prices fall → farmers there earn less and keep fewer cows.  
> **Key link:** the floor does not force exports. Accumulating stock creates pressure to dispose of it, and exporting is one choice.

> [!question] 2. New case: sugar  
> A minister says: "Our sugar price guarantee cost the treasury nothing this year. The floor was $400/t and the market price stayed at $450/t. Next year we expect a $320/t market price, and the only cost will be whatever the treasury spends." Evaluate both sentences.

> [!check]- Answer & Why  
> **This year:** "nothing spent on purchases" is plausible. A floor below the market price does not bind, so there is no surplus to buy. It may still make planting feel safer, so "no effect at all" would need evidence.  
> **Next year:** the floor now binds. Expect more planting or inputs, lower home buying than at $320, government purchases and growing stocks. Buyers pay about $80/t more than the market would have charged, which is not a treasury cost. Disposal abroad could hurt growers elsewhere, and extra input use adds field pressure.  
> **Missing evidence:** how much output and buying respond, whether the agency can really buy it all, whether imports are kept out, and the disposal plan.

> [!question] 3. Transfer: remove the floor  
> A campaigner says: "Scrap the floor. Farmers here will use less fertilizer, so the world's environmental footprint must fall." Is that established?

> [!check]- Answer & Why  
> **Only partly.** Fertilizer use and surplus here would be expected to fall, especially on fields near the profitable limit. The *world* total depends on what replaces the lost output. If buying stays high and production moves to places with lower yields or newly cleared land, some or all of the gain is displaced (leakage). If the old surplus was mostly unwanted, less needs replacing. You need a comparison baseline and a system boundary before giving a verdict.

### Retention Anchors

**Core primitives**

- **Guaranteed minimum price:** a promised lowest price for producers.
- **Government purchase and storage:** what makes the promise hold.
- **Surplus disposal:** where the bought amount finally goes.

**Causal edges**

- Floor above market → more produced, less bought → gap.
- Gap bought → public stock grows.
- Higher output value → more area and a higher profitable input rate → more pressure on land, water and nitrogen.
- Surplus sold abroad cheaply → lower prices for producers there.

**Boundary conditions**

- A floor below the market price buys little or nothing.
- A floor needs money, storage and actual buyers.
- Cheap imports must be kept out, or the agency ends up absorbing them too.
- A cap on the supported amount can slow the pile, as Europe's milk limits did.
- A buffer has rules for releasing stock; a mountain grows because buying continues without matching release.
- A large stock does not show that hungry people can get the food.

**One question to carry:** *Who buys the gap, where does it go, and who pays outside the budget?*

Sources:

- [UK Lords: milk quotas and butter mountains, 1988](https://api.parliament.uk/historic-hansard/lords/1988/dec/12/milk-quotas-and-butter-mountains)
- [UK Commons: age of intervention stores, 1986](https://api.parliament.uk/historic-hansard/written-answers/1986/dec/03/intervention-stores)
- [UK Lords: West Africa beef exports, 1993](https://api.parliament.uk/historic-hansard/written-answers/1993/may/27/west-africa-ec-beef-exports)
- [Heinrich Böll Stiftung: Europe's agrifood trade](https://eu.boell.org/en/node/6443)
- [Business Today: India's grain stocks, October 2026](https://www.businesstoday.in/latest/economy/story/global-food-security-faces-fresh-risks-but-indias-grain-buffer-offers-a-cushion-560357-2026-10-08)
- [Daily Pioneer: India's stocks and market prices, 2026](https://www.dailypioneer.com/news/government-foodgrain-nearly-three-times-of-buffer-requirement)
