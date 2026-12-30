## Chapter 1 Synthesis: Who Really Pays? Tax Incidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Law names who sends the money<br/>(statutory incidence)"] --> B["Tax creates a wedge<br/>buyer price minus seller price = tax"]
    B --> C["Buyers and sellers change behaviour"]

    T["More time"] --> O["More outside options"]
    O --> E["Higher elasticity"]
    E -->|"more elastic side bears less"| D["Price, wage or rent moves"]
    C --> D
    C --> L["Some deals disappear<br/>(loss with no tax collected)"]

    M["Complications: market power,<br/>low visibility, collection, wage floor,<br/>rises and cuts behaving differently"] -->|"can change pass-through"| D

    D --> P["Burden reaches people:<br/>customers, workers, owners,<br/>suppliers, landowners"]
    F["Fixed supply and an expected lasting tax"] --> G["Asset price falls now<br/>(capitalisation)"]
    G --> P

    L --> Q["Economic incidence:<br/>who is worse off than with no tax"]
    P --> Q
```

### Side-by-Side Discrimination Table

| Do not confuse | First idea: use it when... | Second idea: use it when... | Failure mode |
| --- | --- | --- | --- |
| **Statutory vs economic incidence** | Asking who legally owes or sends the tax | Asking who ends up poorer | Treating the name in the law as the answer |
| **Elasticity vs slope** | Comparing *percentage* responses | Describing how a line is drawn in price and quantity units | "It looks steep, so it must be inelastic" |
| **Short run vs long run** | Buildings, machines, jobs or habits cannot yet adjust | People and capital have had time to move | Carrying the first verdict forward forever |
| **Simple competitive split vs market power** | Many buyers and sellers take the market price | A seller can choose its price | Assuming pass-through can never exceed 100% |
| **Tax revenue vs total burden** | Counting money collected: tax × quantity *after* tax | Counting all losses, including deals that no longer happen | Treating revenue as the whole cost |
| **Current owner vs later buyer** | The person held the asset when the lasting tax became expected | The person bought after the price had already fallen | Counting the same tax as a fresh loss for the new buyer |
| **Before-and-after vs no-tax comparison** | Describing what happened over time | Judging what the tax caused | Blaming the tax for every price or wage change |
| **Percentage points vs percent price change** | Stating how a tax *rate* changed | Stating how the amount paid changed | "Tax fell 10 points, so price should fall 10%" |

For the simple competitive case, with elasticities taken as sizes:

$$
\text{Buyer share}=\frac{E_S}{E_S+E_D}\qquad \text{Seller share}=\frac{E_D}{E_S+E_D}
$$

### Interleaved Practice Set

> [!question] Problem 1: The lobbyist's fix  
> In a competitive market, the no-tax price is €100 and 1,000 units are sold. Demand elasticity is 0.5 and supply elasticity is 2. Both curves are straight lines, and the elasticities are measured at the no-tax point. A tax of €10 per unit is sent in by sellers.
>
> 1. Find the buyer price, seller price, quantity and revenue.
> 2. A lobbyist says that making buyers send the tax would protect sellers. Is this right?

> [!check]- Answer & Why  
> **1.** Buyer share is $2/(2+0.5)=80\%$.
>
> - Buyers pay **€108** in total.
> - Sellers keep **€98**.
> - The buyer price rises 8%, so quantity falls by $0.5\times8\%=4\%$, to **960 units**.
> - Check the seller side: $2\times2\%=4\%$.
> - Revenue is $10\times960=$ **€9,600**.
>
> **2.** No. Under the competitive-market conditions, the listed price would become €98 and buyers would add €10. They still pay €108 and sellers still keep €98.
>
> Revenue is also not the whole loss: 40 units are no longer traded, and the gains from those deals disappear.

> [!question] Problem 2: The farm that changes hands  
> Farmland earns €5,000 a year and sells for €100,000. The interest rate is 5%. A permanent tax of €500 a year, starting next year, is announced unexpectedly. The land's supply and pre-tax rent stay fixed.
>
> Ana owns the land at the announcement and then sells it to Ben. Ben will send in every future tax payment. Who bears the tax? Would you give the same answer for a tax on new tractors?

> [!check]- Answer & Why  
> The land price falls by $500/0.05=$ **€10,000**, to €90,000.
>
> **Ana bears the burden.** Ben pays less for the land, and earns €4,500 on €90,000, which is still 5%. His tax payments are offset by the lower purchase price.
>
> **Tractors need a different analysis.** More can be built, or fewer. Over time, makers can cut production or switch to other goods. That can move more of the burden to farmers through tractor prices, and perhaps onward to others. The exact split depends on both sides' options, so you cannot copy the land result.

> [!question] Problem 3: "Pay still went up"  
> A new charge equal to 5% of pay is placed on employers. A year later, specialists' pay has risen from 100 to 102. At very similar firms without the charge, it rose from 100 to 104. A minister says, "Pay went up, so workers bear nothing."
>
> The same firm also employs cleaners at a legal minimum wage that binds. What do you conclude for each group?

> [!check]- Answer & Why  
> **Specialists:** the minister used the wrong baseline. If the other firms show the no-tax path, specialists are about 2 units of pay worse off, despite their raise. The charge is $5\%\times102=5.1$, so they carry roughly **40%** of it per worker. This counts pay only and relies on the comparison being a good one.
>
> **Cleaners:** their cash wage cannot fall below the minimum. The adjustment may instead reach jobs, hours, benefits, customers or owners. An unchanged hourly wage does not prove that cleaners escape.
>
> **Over time:** if the charge lowers the return on investment, firms may invest less, which can slow later wage growth.

> [!question] Problem 4: The half-hearted price cut  
> A sales tax on haircuts falls from 20% to 10%. The price before tax is €100, so the shelf price is €120. After the cut it is €117. Assume it would otherwise have stayed at €120.
>
> An earlier rise from 10% to 20% had moved the price from €110 to €119, again with nothing else changing. What happened, and what can you not yet conclude?

> [!check]- Answer & Why  
> Full pass-through of the cut would give a price of €110, a fall of about **8.3%**, not 10%.
>
> The actual fall is €3 out of a possible €10, so pass-through is **30%**. The earlier rise had pass-through of €9 out of €10, or **90%**.
>
> This is **asymmetric price adjustment**: the rise reached customers much more than the cut did. It does not fit a simple model in which the same conditions work equally in both directions.
>
> It does **not** by itself prove market power or show what causes the gap. You would need to check whether demand or costs differed between the two episodes, how much competition salons face, and whether prices fall further later.

### Novel Transfer Challenge

> [!question] The city of 200 food carts  
> A city allows exactly 200 food carts. Each needs a permit, and permits can be bought and sold. All 200 are in use, and a permit sells for €30,000.
>
> The city unexpectedly announces a permanent fee of €600 a year per permit, starting next year. The interest rate is 6%. A councillor says, "Vendors will just add it to meal prices, so customers will pay."
>
> 1. Make your own incidence call, covering current permit holders, future buyers and customers.
> 2. State one finding that would make you revise it.
> 3. Would your answer necessarily hold for a fee charged on **each meal**?

> [!check]- Answer & Why  
> **1. Current permit holders bear the fee, under the stated setup.**
>
> - The permit price falls by $600/0.06=$ **€10,000**, to about €20,000.
> - A later buyer sends in the fee but has been compensated by the lower purchase price.
> - The yearly fee does not change the cost of selling one more meal. With all 200 carts still operating under the same conditions, meal supply and prices should not change.
>
> This assumes that the permit keeps a positive value, the fee is expected to last, and vendors were already charging the price that served them best.
>
> **2. A possible overturning test:** within one year of the first payment, meal prices rise at least 2% more than in a similar city without the fee, or some permits fall idle. The 2% line is a chosen test threshold. Either result would call for another look at the assumptions, after checking for other causes such as higher food costs.
>
> **3. No.** A per-meal fee raises the cost of each extra sale. It can change prices and the number of meals sold, so customers, vendors and suppliers may share it. If the carts are already at full capacity, the result can differ again. Ask what can adjust, and over what period.
