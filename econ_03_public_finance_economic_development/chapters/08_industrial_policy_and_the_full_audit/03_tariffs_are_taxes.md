## Tariffs Are Taxes

### Advance Organizer

**Where you are:** Chapter 8 asks whether a government should push a particular industry to grow. This unit audits the most visible tool for doing that.

A **tariff** is a tax on a good as it crosses the border into a country. The firm that brings the good in (the **importer**) is billed by customs.

**What you need from earlier units:**

- **ch08.it02:** An argument for helping an industry is only the start, because the later gains still have to repay the costs.
- **ch01.it07:** When sellers have pricing power, a price can rise by more than the tax, and it can be slow to fall.
- **ch02.it02:** Doubling a tax rate roughly quadruples the value destroyed by lost trade, in the simple model.

**The problem this solves:** "We will tax foreign steel, foreigners will pay, and factory jobs will return." You will learn to test each part of that sentence.

> [!question] Entry Prediction  
> A government puts a tariff on imported washing machines. Domestic washer makers are not taxed. Clothes dryers are not taxed either.
>
> Commit to an answer for each: (1) What happens to the price of imported washers? (2) Of domestic washers? (3) Of dryers?

> [!check]- Answer & Why  
> All three can rise. After the 2018 US washer tariffs, washer prices jumped about 12 percent, and untaxed dryers became more expensive too.  
> [aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)  
> Domestic makers faced weaker foreign competition, so they could charge more. Washers and dryers are often bought as a pair and priced alike, so sellers spread the increase across both. The bill to buyers can therefore be larger than the tax the government collects.

### Concrete-to-Abstract Model

#### Concrete: follow one item

A store sells an imported item for $100. Of that, $50 is the price at the border. The other $50 covers trucking, warehousing and the store's margin.

A 10% tariff arrives, and the foreign seller does not lower its price.

| Stage | Before | After | Change in dollars | Change in percent |
| --- | --- | --- | --- | --- |
| Cost at the border, tariff included | $50 | $55 | +$5 | +10% |
| Store price | $100 | $105 | +$5 | +5% |

The store price rose only half as much **in percent**, yet the shopper paid the **whole** $5 tax. The percent is smaller only because the store price is a bigger starting number.

#### Representational: where the pressure travels

```mermaid
flowchart TD
    T["Tariff on imported steel"] --> L["Legal payer: importer at customs"]
    L -->|"bargains price down"| E["Foreign exporter earns less per unit"]
    L -->|"passes cost forward"| B["Buyers of imported steel pay more"]
    T -->|"weaker foreign competition"| D["Domestic steelmakers raise prices"]
    B --> I["Firms that use steel face higher costs"]
    D --> I
    I --> C["Higher prices, lost orders, pressure on jobs"]
    T -->|"may provoke"| R["Foreign tariffs on your exports"]
    R --> X["Your exporters lose sales"]
```

#### Three new ideas

- **Tariff incidence** is who really bears a tariff: foreign exporters, importers, firms further along, or final consumers. It is economic incidence applied to a border tax.
- **Downstream input costs** are the higher costs for firms that *use* the protected good to make something else. "Downstream" means later in the production chain, as a carmaker is downstream of a steel mill.
- **Retaliation** is a trading partner answering your tariff with its own tariff on your exports.

**The invariant (what stays true in every case):** for each imported unit still bought,

$$
\text{tariff per unit} = \text{rise in the buyer's tariff-included cost} + \text{fall in the exporter's price}
$$

This equation covers only the tariff itself. Domestic price increases, downstream damage, retaliation and lost trade come **on top**.

#### Why buyers can end up with most of it

Recall the burden-share formula. Here $\varepsilon_S$ is how strongly foreign supply responds to price, and $\varepsilon_D$ is how strongly domestic demand responds, both written as positive numbers.

$$
\text{buyers' share} = \frac{\varepsilon_S}{\varepsilon_S + \varepsilon_D}
$$

Suppose foreign sellers can easily ship elsewhere ($\varepsilon_S = 10$), while buyers have trouble switching ($\varepsilon_D = 1$). Buyers bear $10/11$, about 91%.

These two numbers are illustrative. The formula also assumes many competing sellers, so it cannot by itself explain the washer and dryer result.

#### What the studies measured: 2018–19 and 2025

| Study and episode | What it looked at | What it found |
| --- | --- | --- |
| Fajgelbaum and co-authors, 2018 | Import prices and the whole economy | Full pass-through. Buyers of imports lost $51 billion, and the net national loss was $7.2 billion after counting tariff revenue and producer gains |
| Flaaen, Hortaçsu and Tintelnot, 2018 washers | Store prices and jobs | About 1,800 added jobs, at roughly $815,000 a year in consumer cost for each |
| Kiel Institute, 2025 | Shipment records at the border | Foreign exporters absorbed about 4%, and US importers about 96% |
| Amiti, Heise and Weinstein (New York Fed blog), 2025–26 | Border, factory and store prices | Nearly 90% passed into import prices. Consumer goods prices rose about a quarter of a percent per percentage point of average tariff after a year [The Return to Protectionism +3](https://www.nber.org/index%2Ephp/papers/w25638) |

The first row shows **transfer versus destroyed value**. Of the $51 billion buyers lost, about $44 billion moved to the government and to domestic producers. The remaining $7.2 billion was a net loss to the country.

**Do not misread the "quarter."** It does *not* mean consumers paid a quarter of the tax and foreigners paid the rest. It compares a percent change in all sampled consumer goods prices, including US-made goods, with the tariff rate on imports. Your $100 item showed how a smaller percent can still carry the whole dollar cost.

The New York Fed authors also found that about a third of the consumer price effect came through US-made goods, which respond more slowly than imports. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/)

So before comparing two pass-through numbers, ask four questions:

1. At which stage: border, factory or store?
2. Divided by what: the tax in dollars, or the tariff rate in percentage points?
3. Over how long?
4. Compared with what would have happened otherwise?

> [!question] Check  
> One report says "about 90% pass-through." Another says "about 25%." Can both be right about the same tariffs?

> [!check]- Answer & Why  
> Yes. The first can describe how much of the tariff shows up in the import price at the border. The second can describe how much consumer goods prices rise for each point of tariff. They use different prices and different denominators, so subtracting one from the other means nothing.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a steel tariff

All numbers here are invented to show the method. Quantities are held fixed so you can see where the money moves.

- Imported steel costs $1,000 per tonne before the tariff.
- The tariff is 25%.
- The foreign seller cuts its price to $980.
- Domestic steelmakers raise their price from $1,000 to $1,150.
- A shelf maker buys 400 imported tonnes and 600 domestic tonnes.

**Step 1: find the new imported cost.** The tax applies to the new, lower price.

$$
980 \times 1.25 = 1{,}225
$$

**Step 2: split the tax.** The tax is $980 \times 0.25 = \$245$ per tonne. The buyer pays $225 more, and the exporter receives $20 less. Check: $225 + 20 = 245$. Buyers bear $225/245 \approx 92\%$.

**Step 3: count the downstream input cost.** The domestic steel counts too, although no tax is collected on it.

$$
(400 \times 225) + (600 \times 150) = 90{,}000 + 90{,}000 = \$180{,}000
$$

**Step 4: see where it goes.**

| Flow | Amount | Why |
| --- | --- | --- |
| Treasury collects | $98,000 | $400 \times 245$ |
| Of that, exporters bear | $8,000 | $400 \times 20$ |
| So the shelf maker bears, through imports | $90,000 | $98{,}000 - 8{,}000$ |
| Shelf maker also pays domestic mills | $90,000 | $600 \times 150$ |

The shelf maker pays $180,000 more, far above the $90,000 of tax it bears.

**Step 5: follow the next links.** The shelf maker can raise prices, accept lower profit or cut production. Foreign shelf makers still buy cheaper steel, so unless shelves are also protected, orders can shift to them.

#### Same goal, different tool: a production subsidy

A **production subsidy** pays domestic mills for each tonne they make. To give them the same $1,150 per tonne while the market price stays at $1,000, pay $150 per tonne.

| On these 1,000 tonnes | Tariff | Subsidy |
| --- | --- | --- |
| Domestic mills receive per tonne | $1,150 | $1,150 |
| Shelf maker's added cost | $180,000 | $0 |
| Government budget | +$98,000 | −$90,000 |
| Downstream input cost problem | Yes | No direct one |

Raising $90,000 in taxes has its own cost. If each public dollar costs the economy $1.30 (an assumed figure), the cost is $117,000.

The subsidy is not automatically a good idea. Apply what you learned in ch03.it04:

- **Who ends up with the money?** It may raise owners' profits or land values more than output or wages.
- **Is it additional?** Some subsidised tonnes would have been made anyway.
- **Will partners respond?** Subsidies can also provoke foreign tariffs.
- **Will the industry become competitive?** Neither tool ensures it. Recall export discipline and the infant-industry payoff test.

The subsidy's main advantage is that it helps the target without taxing the target's customers, and its cost is visible in the budget.

#### Faded practice: your turn

> [!question] Complete the audit  
> Imported aluminium costs $2,000 per tonne. A 10\% tariff arrives, and the foreign seller cuts its price to $1,960. Domestic aluminium rises from $2,000 to $2,100. A can maker buys 200 imported and 300 domestic tonnes.
>
> Step 1 is done for you: the new imported cost is $1{,}960 \times 1.10 = \$2{,}156$.
>
> 2. Split the tax per tonne between buyer and exporter.
> 3. Find the can maker's total added cost.
> 4. Find the tariff revenue, and explain why it differs from step 3.
> 5. Find the budget cost of a subsidy giving domestic producers the same $2,100, at $1.30 per public dollar.

> [!check]- Answer & Why  
> 2. The tax is $196. The buyer pays $156 more (about 80%), and the exporter receives $40 less (about 20\%). They add to $196.  
> 3. $(200 \times 156) + (300 \times 100) = 31{,}200 + 30{,}000 = \$61{,}200$.  
> 4. Revenue is $200 \times 196 = \$39{,}200$. Exporters bear $200 \times 40 = \$8{,}000$ of it, so the can maker bears $31,200 through imports. It then pays another $30,000 to domestic producers, which never reaches the Treasury.  
> 5. The payment is $300 \times 100 = \$30{,}000$, with an economic cost of $30{,}000 \times 1.30 = \$39{,}000$.

#### Misconception repair 1: "Foreign producers simply pay it"

**What is true:** exporters *can* bear part of it by cutting prices, especially if they have few other buyers. They can also lose sales even without cutting prices.

**What is wrong:** treating the foreign seller as the automatic payer. The border studies above found that most of the cost stayed with US buyers.

The legal side shows the same split between who is billed and who bears. In February 2026 the US Supreme Court struck down the tariffs imposed under one emergency-powers law. Those duties became refundable to importers, who had paid about $129 billion by December 2025 on most of the affected imports. A refund goes to the firm that paid customs, even if that firm had already passed the cost to someone else. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

Prices need not fall back either. An early Federal Reserve staff study found no sign of producer prices falling in the five months after the ruling. Replacement tariffs, slow price adjustment or expected new tariffs could all contribute. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

#### Misconception repair 2: "Protecting an input industry raises factory jobs overall"

**What is true:** protection can add jobs in the protected industry.

**What is missing:** the firms that buy its product, and the exporters hit by retaliation.

- **2018–19:** Flaaen and Pierce found that for manufacturing industries, higher exposure to the tariffs went with lower employment on net once import protection, input costs and retaliation were combined. [cepr](https://cepr.org/index%2Ephp/voxeu/columns/non-effect-tariffs-manufacturing-employment)
- **2025:** Kamal and Braun's December 2026 draft found that tariffs on inputs raised producer prices about 3.0% and cut output 4.1% in an industry with average exposure. Protection made up more than half the lost output, with no detectable net gain or employment change. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

These results do not say the same thing. The first finds a net job decline, while the newer one finds no detectable change so far. Neither shows the promised overall gain. Both compare industries with more and less exposure, so they are not totals for the whole economy.

**Retaliation reverses the roles.** Now your exporters are the foreign sellers. In 2018, US exports targeted by retaliation fell sharply, while American sellers did not noticeably lower their pre-tariff prices. Foreign buyers paid the tax, and US exporters still lost business. The US government also spent roughly $23 billion on aid to farmers in 2018–19, a cost to set against tariff revenue. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26111/return_to_protectionism.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> In your own words, explain how a tariff meant to help steelworkers can harm workers in another factory, through two separate routes.

> [!check]- Answer & Why  
> **Input route:** the tariff raises the cost of imported steel and lets domestic mills charge more. Steel users face higher costs, raise prices or cut output, and may hire fewer people.
>
> **Retaliation route:** a partner taxes your exports. Foreign buyers purchase less, so exporting factories lose orders, even if they use no steel.
>
> A full answer then compares these losses with the gains in steel. It does not assume the sign of the total in advance.

> [!question] 2. Audit a new proposal  
> A country plans a 20% tariff on imported glass. A minister says, "Foreigners will pay, and jobs will rise." Glass makers employ 5,000 people, window makers employ 40,000, and the country sells mangoes to its main glass supplier.
>
> The import price is now $500 per unit, and you expect the seller to cut it to $475. A window retailing at $1,000 contains one unit, and you expect its price to rise by the full added glass cost.
>
> (a) Split the tax. (b) A headline later says retail prices rose "only 0.35% per point of tariff, so consumers paid 35%." Test it. (c) Name what you need before judging the jobs claim, and offer another tool.

> [!check]- Answer & Why  
> **(a)** The new cost is $475 \times 1.20 = \$570$. The tax is $95. The buyer pays $70 more (about 74\%), and the exporter bears $25 (about 26%). "Foreigners pay" is partly true and mostly false here.
>
> **(b)** The window rises from $1,000 to $1,070, or 7%, and $7\% / 20 = 0.35\%$ per point. But the $70 retail increase equals the entire $70 rise in imported glass cost. Dollar pass-through from the border to the store is 100%, so the headline's conclusion is false.
>
> **(c)** You need how much domestic glass prices and output respond, how exposed window makers are to foreign competition, whether window prices reduce sales, and whether mangoes face retaliation. The 40,000 versus 5,000 comparison shows that a lot is at risk, but headcounts alone do not prove a net loss.
>
> A per-unit subsidy for domestic glass would avoid directly raising window makers' costs. It still needs a budget source, additionality, a check on who receives the gain, and a reason to expect glass makers to become competitive.

### Retention Anchors

**Core primitives**

- **Tariff incidence:** who really bears a border tax.
- **Downstream input costs:** what users of the protected good pay, on imported *and* domestic supplies.
- **Retaliation:** foreign tariffs that hit your exporters.

**Causal edges**

- Tariff → exporter price cut and/or higher buyer cost. The two add to the tax per unit.
- Tariff → less competition → possible domestic price increases that raise no revenue.
- Dearer inputs → higher costs downstream → pressure on output and jobs.
- Retaliation → lost export sales.
- Production subsidy → support for producers without directly raising buyers' prices → a budget cost.

**Boundary conditions**

- Exporters bear more when they cannot easily sell elsewhere.
- Market power can push price increases above the tax, including on related goods.
- A border percentage and a store percentage need not measure the same thing.
- The 2025–26 evidence is still young, and tariff rules have changed repeatedly. Check the date of any rate or estimate.
- A net job result depends on gains in protected firms against losses in input users and exporters.
