## Firms Don't Bear Taxes, People Do

### Advance Organizer

In ch01.it01 you saw that the law can name one payer while the market picks another. In ch01.it05 you saw that the split can change between the short run and the long run, and that an expected future tax can lower an asset's price today. This unit opens up the payer that sounds most like a dead end: **"the company."**

A company can send money to the government, but the loss has to land on people. There are three main groups behind a firm:

| Group | What they get from the firm | How a tax can reach them |
| --- | --- | --- |
| **Owners** (including shareholders) | Profit, meaning sales minus costs | Lower profit, lower share price |
| **Workers** | Wages and benefits | Lower pay, slower raises, fewer jobs |
| **Customers** | Goods and services | Higher prices |

This unit covers two business taxes:

- A **corporate income tax** is charged on a company's profit.
- A **payroll tax** is charged on wages. The law may bill the employer, the worker, or both.

**Tax shifting** means the bill moves from whoever sends the money to someone else, through a changed price or wage.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. German towns set their own tax on business profits. When a town raises it, how much of each €100 of burden lands on workers at the taxed firms: about €0, €10, €50 or €100?
> 2. Chile sharply cut the payroll taxes that firms paid. Did the gain go mainly to owners or to workers?

> [!check]- Answer & Why
>
> 1. About €50, according to the best-known study of this tax.
> 2. To workers, through higher wages.
>
> If you guessed that owners take nearly everything in both cases, you followed the legal bill. The market can move it. The rest of the unit shows how, and why this result does not carry over to every place.

---

### Intuition to Formalism

#### Concrete: a bread company and a profit tax

A bakery company has these yearly figures, in thousands of pesos. There is no tax at first. Then a 20% tax on profit arrives, and the firm adjusts. To keep things simple, it bakes the same number of loaves, uses the same hours of work and pays the same for flour and rent.

| Line | Before tax | After tax and adjustment |
| --- | --- | --- |
| Sales | 1,000 | 1,004 |
| Wages | 600 | 594 |
| Flour, rent, other costs | 300 | 300 |
| Profit before tax | 100 | 110 |
| Tax at 20% | 0 | 22 |
| Profit kept | 100 | 88 |

Work through it in order:

1. **Find the tax collected:** $0.20 \times 110 = 22$. Use the new profit, because that is what gets taxed.
2. **Customers:** they pay $1{,}004 - 1{,}000 = 4$ more for the same bread.
3. **Workers:** they receive $600 - 594 = 6$ less for the same work.
4. **Owners:** they keep $100 - 88 = 12$ less.
5. **Check:** $4 + 6 + 12 = 22$. Every peso of tax has come out of a person's pocket.

The owners' share is $12 / 22 \approx 55\%$, not 100%.

#### Representational: three ways out

```mermaid
flowchart TD
    T["Tax bill sent to the firm"] --> F{"Who cannot easily get away?"}
    F -->|"Buyers have few substitutes"| C["Customers: higher prices"]
    F -->|"Workers have few other jobs"| W["Workers: lower pay or fewer jobs"]
    F -->|"Money is stuck in the business"| O["Owners: lower profit and share value"]
    C --> S["The shares add up to the tax collected"]
    W --> S
    O --> S
```

#### Abstract: the rule

With quantities and other costs held fixed, and measured against the same firm without the tax:

$$
\text{Tax collected} = \text{Owners' loss} + \text{Workers' loss} + \text{Customers' loss}
$$

The firm is the route the money travels. The people with the weakest **outside options** (the next best thing they could do instead) tend to absorb more of it.

In real life, workers' pay often does not visibly fall. It can simply rise more slowly than it would have. That is still a loss against the **counterfactual baseline**, meaning what would have happened without the tax.

> [!question] Faded Example: finish the split  
> Before tax: sales 500, wages 300, other costs 150. A 25% profit tax arrives. Afterward: sales 504, wages 294, other costs 150, with the same quantities.  
> Find the tax collected and each group's loss.

> [!check]- Answer & Why
>
> - Old profit: $500 - 300 - 150 = 50$
> - New profit before tax: $504 - 294 - 150 = 60$
> - Tax: $0.25 \times 60 = 15$
> - Profit kept: $60 - 15 = 45$
> - Losses: customers 4, workers 6, owners $50 - 45 = 5$
> - Check: $4 + 6 + 5 = 15$
>
> Workers carry the largest piece here, although the law taxed profit.

---

#### Concrete: a payroll tax

A worker earns ₱22,000 a month with no payroll tax. A new 10% tax is billed to the **employer**, calculated on the wage. Here are three possible outcomes:

| Outcome | New wage | Tax (10%) | Employer's total cost | Worker loses | Employer pays extra |
| --- | --- | --- | --- | --- | --- |
| Fully shifted to worker | 20,000 | 2,000 | 22,000 | 2,000 | 0 |
| Partly shifted | 21,000 | 2,100 | 23,100 | 1,000 | 1,100 |
| Not shifted | 22,000 | 2,200 | 24,200 | 0 | 2,200 |

In every row, the worker's loss plus the employer's extra cost equals the tax. The gap between what the employer pays and what the worker is paid is the **tax wedge**.

"Employer pays extra" is still not a final answer. That extra cost can go on to owners through lower profit, or to customers through higher prices.

> [!question] Faded Example: the middle case  
> The wage was ₱44,000. A 10% employer payroll tax arrives and the wage settles at ₱42,000. Who bears what at this first step?

> [!check]- Answer & Why
>
> - Tax: $0.10 \times 42{,}000 = 4{,}200$
> - Worker loses: $44{,}000 - 42{,}000 = 2{,}000$
> - Employer's cost: $42{,}000 + 4{,}200 = 46{,}200$, which is 2,200 more than before
> - Check: $2{,}000 + 2{,}200 = 4{,}200$
>
> The worker bears $2{,}000 / 4{,}200 \approx 48\%$ even though the law billed only the employer. The 2,200 still has to be traced to owners or customers.

---

### First-Principles Mechanism & Misconceptions

#### Corporate income tax shifting

The key question is what each group can do to avoid a worse deal.

- **Short run:** the ovens and buildings are already in place. Owners cannot move them quickly, so they tend to absorb much of a new profit tax.
- **Long run:** a lower after-tax return leads owners to invest less here or move money elsewhere. With fewer or older machines, each worker produces less, and pay grows more slowly.
- **Prices:** if buyers can easily get the same good from an untaxed seller, the firm has little room to charge more.

German evidence puts a number on one case. Fuest, Peichl and Siegloch (2018, *American Economic Review*) used a 20-year panel of German municipalities with 6,800 tax changes in the local business tax. Towns that changed their rate could be compared with towns that did not. They estimated that about 51 percent of the burden, on average, passed to workers. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:108:y:2018:i:2:p:393-418)[blogs.lse.ac.uk](https://blogs.lse.ac.uk/businessreview/?p=19404)

Read this with two limits:

1. The other half was not all shown to fall on owners. Prices and land values are other possible landing places.
2. This is a **town** tax. A national tax gives firms and workers different escape routes, so "workers always bear half" does not follow.

#### Payroll tax shifting

In the simple market model, the split depends on **elasticity**, meaning how strongly each side responds to a change in pay:

$$
\text{Workers' share} = \frac{e_D}{e_D + e_S}
$$

Here $e_D$ is the elasticity of employers' demand for workers and $e_S$ is the elasticity of workers' supply of work, both written as positive numbers. The formula is meant for a small tax.

Suppose $e_D = 1.0$ and $e_S = 0.2$. Workers' share is $1.0 / 1.2 \approx 83\%$. Workers keep working even when pay drops a little, while employers cut back hiring more readily when costs rise. So most of the burden reaches workers.

#### Misconception 1: "Taxing corporations spares households"

> [!question] Predict  
> A politician says: "Raise the corporate tax. Companies will pay, so no family loses anything." What is wrong?

> [!check]- Answer & Why  
> **Refute:** every owner, worker and customer belongs to a household. In the German case, workers bore about half.
>
> **Repair:** say "this tax reaches households as owners, workers or customers, in shares that depend on who can get away." This does not settle whether the tax is good policy. It only tells you who pays.

#### Misconception 2: "The employer share always comes out of profits"

> [!question] Predict  
> If a payroll tax billed to employers falls sharply, will profits rise by the whole amount?

> [!check]- Answer & Why  
> **Refute:** not necessarily. In Chile, Gruber (1997) studied manufacturing firms around the privatization of social security. The average payroll tax rate in his sample fell from 30% to 5% over this six year period. He found the change went fully on wages, with no effect on employment. Workers gained, not profits.  
> [nber](https://www.nber.org/papers/w5053.bib)  
> **Repair:** the legal label "employer share" does not tell you where the money lands. The opposite slogan, "it always comes out of wages," also fails, as the Swedish case below shows.

---

### Contrasting Cases

Sweden cut the employer payroll tax rate from 31% down to 15% for workers aged 26 or younger. Saez, Schoefer and Seim (2019) found no effect on take-home wages of young workers relative to slightly older ones, and a 2–3 percentage point increase in youth employment. Firms with many young workers grew, earned more profit, and raised the wages of all their workers, young and old. [eml.berkeley.edu](https://eml.berkeley.edu/~saez/saez-schoefer-seimNBER17sweden.pdf)[aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20171937)

| Case | Tax change | What moved | Who was affected | Lesson |
| --- | --- | --- | --- | --- |
| **German towns** | Local business tax changes, mostly increases | Wages | Workers about half; others the rest | A profit tax can reach pay |
| **Chile** | Large payroll tax cut | Wages rose | Workers got essentially all the gain | An employer tax can be carried by workers |
| **Sweden** | Payroll tax cut for young workers only | Youth jobs, profits, firm-wide pay | Gain spread over several groups | The young did not simply pocket it |

Chile and Sweden both cut a payroll tax billed to employers, yet the results differed. The reforms differed in country, period and coverage. Sweden's covered one age group who often work beside older colleagues. The authors point to decisions inside firms as important. **[Inference]** Paying noticeably different wages by age may have been hard for those firms. The next unit examines where the simple model bends.

Both payroll cases are **cuts**. Using them to predict the effect of an increase is an extra assumption, not something they measured.

#### Non-example: little room to shift

A government announces a one-time, surprise tax on profits **already earned last year**, and everyone believes it will never recur.

Last year's prices and wages are already paid. The tax does not change the gain from selling one more loaf or hiring one more worker from now on. In the simple model, today's owners bear it. It is a limiting case: a company tax with essentially no shifting. If people expect it to happen again, this conclusion no longer holds.

---

### Exit Check

Answer from memory, in writing, before opening each answer.

> [!question] 1. Mechanism recall  
> Explain how a corporate profit tax could lower wages, even though no worker ever receives the tax bill.

> [!check]- Answer & Why  
> The tax lowers what owners keep from investing. Over time they invest less in the taxed place. Workers then have fewer or older tools, produce less, and get smaller raises. Workers who cannot easily move to an equally good job absorb more. The key links are **return, investment, productivity and pay**. "The firm passes it on" is too vague unless you name the price or wage that changes.

> [!question] 2. Discrimination  
> Which claim is sound?  
> A. "The employer sends the money, so the employer bears it."  
> B. "Wages did not fall in pesos, so workers bear nothing."  
> C. "Workers bear part of it if their pay ends up lower than it would have been without the tax."

> [!check]- Answer & Why  
> **C.** A confuses who remits with who bears. B compares with the past instead of the counterfactual baseline. Pay can rise from ₱22,000 to ₱22,500 and still be a loss if it would otherwise have reached ₱23,000.

> [!question] 3. Novel transfer  
> A country raises its profit tax on copper mines. The mines sell at a world price they cannot influence. The ore cannot move. Miners could find similar pay in construction. Who is likely to bear the tax now, and what could change later?

> [!check]- Answer & Why
>
> - **Customers:** very little, because the mines cannot raise the world price.
> - **Workers:** probably little, because they can leave for similar pay if mines offer less.
> - **Owners:** probably most, since the ore and equipment already there are stuck.
> - **Later:** owners may explore and build less, which can reduce demand for miners and local suppliers. Workers with fewer alternatives, such as those in a remote mining town, would then be more exposed.
>
> This is a reasoned forecast, not a measured result.

> [!question] 4. Spiral link: asset prices (ch01.it05)  
> A surprise, permanent tax increase will cut a company's after-tax profit by ₱8 million every year. Investors use an 8% interest rate. Assume nothing is shifted. What happens to the company's total share value, and who bears it?

> [!check]- Answer & Why  
> Share value falls by about $8 / 0.08 = 100$ million pesos, because ₱100 million at 8% would produce ₱8 million a year.
>
> The people who own the shares **when the news arrives** bear it. A later buyer pays a lower price, so writing the tax cheques later does not mean bearing the original loss. This is **capitalisation**: future payments are built into today's price.

---

### Retention Anchors

**Primitives**

- A firm can send a tax payment; people bear the loss.
- Behind the firm are owners, workers and customers.
- Compare each group with its no-tax baseline.
- Tax collected equals the sum of the losses when quantities and other costs are held fixed.

**Causal edges**

- Few substitutes for buyers → more room to raise prices
- Few outside options for workers → more room for lower pay
- Capital stuck in place → owners absorb more now
- Lower after-tax return → less investment → slower wage growth
- Expected permanent tax → lower share price today

**Refuted misconceptions**

- ~~Taxing corporations spares households.~~ It reaches them through profits, pay or prices.
- ~~The employer payroll share always comes out of profits.~~ Chile shows it can be carried in wages.
- ~~The split is the same everywhere.~~ Germany, Chile and Sweden show that setting matters.
