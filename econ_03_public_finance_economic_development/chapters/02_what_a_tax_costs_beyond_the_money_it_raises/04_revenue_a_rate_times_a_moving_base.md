## Revenue: A Rate Times a Moving Base

### Advance Organizer

**Where you are.** You have seen that a tax changes what people do and destroys some valuable trades. This unit asks what that response does to the **money collected**.

**Refreshers**

- Doubling a tax roughly quadruples the value destroyed (exactly, when demand is a straight line).
- The marginal rate applies to the next unit, while the average rate is total tax divided by the total amount taxed.

**The problem solved.** A proposal says, "Raise the rate and collect this much more." You will be able to check that claim.

**Three words to hold**

- **Base:** the thing the tax is counted on, such as packs sold, wages earned or shares traded.
- **Rate:** how much tax is charged on each unit of the base.
- **Revenue:** the money collected.

$$
\text{Revenue} = \text{Rate} \times \text{Base}
$$

The catch is that the base can change when the rate changes.

> [!question] Entry Prediction  
> A town charges $3 tax on each pack of cigarettes and sells 625 packs a week, collecting $1,875. A town with no such tax is ten minutes away. The council doubles the tax to $6 and expects $3,750.
>
> Will revenue be (a) $3,750, (b) between $1,875 and $3,750, or (c) below $1,875? Write one sentence saying why.

> [!check]- Answer & Why  
> In the town modelled below, sales fall to 250 packs and revenue is **$1,500**, so the answer is (c).
>
> (a) is right only if nobody changes anything. If any sales disappear, revenue must be below $3,750. Whether it lands in (b) or (c) depends on **how many** disappear.

### Concrete-to-Abstract Model

#### A real case: trading that moved away

Sweden taxed share trades made through local brokers. When a doubling of the rate was announced in 1986, 60% of the trading in the 11 most actively traded Swedish share classes moved to London. Sweden later dropped its transaction taxes, which had raised disappointing revenue and caused wide side effects. [Wikipedia](https://www.wikipedia.org/wiki/Swedish_financial_transaction_tax)[publications](https://publications.gc.ca/Collection-R/LoPBdP/BP/bp419-e.htm)

The shares still existed and people still traded them. Much of the trading simply happened where the tax did not reach.

#### Two towns, same rates

These numbers are invented for teaching. Assume sellers pass the whole tax on to buyers, so we only need to track how many packs buyers still purchase at each tax. Let $t$ be the tax per pack.

- **Border town:** packs per week $= 1000 - 125t$. Buyers can easily shop elsewhere.
- **Inland town:** packs per week $= 1000 - 50t$. Leaving is harder.

| Tax per pack | Border packs | Border revenue | Inland packs | Inland revenue |
| --- | --- | --- | --- | --- |
| $0 | 1,000 | $0 | 1,000 | $0 |
| $2 | 750 | $1,500 | 900 | $1,800 |
| $4 | 500 | $2,000 | 800 | $3,200 |
| $6 | 250 | $1,500 | 700 | $4,200 |
| $8 | 0 | $0 | 600 | $4,800 |
| $10 | 0 | $0 | 500 | $5,000 |
| $12 | 0 | $0 | 400 | $4,800 |

This is "Who can walk away?" again. The better your outside options, the faster the base shrinks.

#### Two forces inside every rate change

The **mechanical effect** is the change in revenue if nobody altered their behaviour:

$$
\text{Mechanical} = (\text{new rate} - \text{old rate}) \times \text{old base}
$$

The **behavioural effect** is the change caused by people altering the base:

$$
\text{Behavioural} = \text{new rate} \times (\text{new base} - \text{old base})
$$

Added together, they give exactly the new revenue minus the old revenue. Here is a rise from $2 to $4:

| Town | Mechanical | Behavioural | Total change |
| --- | --- | --- | --- |
| Border | $2 \times 750 = +1500$ | $4 \times (-250) = -1000$ | $+500$ |
| Inland | $2 \times 900 = +1800$ | $4 \times (-100) = -400$ | $+1400$ |

```mermaid
flowchart LR
    A["Rate rises"] --> M["Mechanical: more tax on each unit of the old base (+)"]
    A --> P["People respond"]
    E["How easily the base can move"] --> P
    P --> S["Base shrinks"]
    S --> B["Behavioural: tax lost on units that left (-)"]
    M --> N["Change in revenue"]
    B --> N
```

#### Finding the revenue peak

The **revenue-maximising rate** is the rate that collects the most money. (A graph of revenue against the rate is often called the **Laffer curve**.)

Use one-more-unit reasoning. Let $k$ be the number of packs lost for each extra $1 of tax. For a very small rise:

- you **gain** tax on the packs still sold, which is $1000 - kt$ for each $1 of rise
- you **lose** the old tax on departing packs, which is $k \times t$ for each $1 of rise

Revenue climbs while the gain is larger. It peaks where the two are equal:

$$
1000 - kt = kt \quad\Rightarrow\quad t^* = \frac{1000}{2k}
$$

For the border town, $t^* = 1000/250 = 4$. For the inland town, $t^* = 1000/100 = 10$. Both match the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Revenue against tax rate: the border town peaks at a tax of 4 with revenue 2000; the inland town peaks at a tax of 10 with revenue 5000" style="max-width:100%;height:auto">  
<title>Two revenue curves (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same starting sales, different peaks (svg_diagram)</text>  
<path d="M70 40 L70 300 L620 300" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 300 Q340 -200 610 300" fill="none" stroke="`#1c7ed6`" stroke-width="3" />  
<path d="M70 300 Q178 100 286 300" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<path d="M178 200 L178 300 M340 50 L340 300" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<circle cx="178" cy="200" r="4" fill="`#e8590c`" />  
<circle cx="340" cy="50" r="4" fill="`#1c7ed6`" />  
<g font-size="12" fill="currentColor">  
<text x="178" y="190" text-anchor="middle">Border peak: 2,000</text>  
<text x="352" y="44">Inland peak: 5,000</text>  
<text x="70" y="316" text-anchor="middle">0</text>  
<text x="178" y="316" text-anchor="middle">4</text>  
<text x="286" y="316" text-anchor="middle">8</text>  
<text x="340" y="316" text-anchor="middle">10</text>  
<text x="610" y="316" text-anchor="middle">20</text>  
<text x="345" y="338" text-anchor="middle">Tax per pack (dollars)</text>  
<text x="62" y="204" text-anchor="end">2,000</text>  
<text x="62" y="54" text-anchor="end">5,000</text>  
<text x="20" y="170" text-anchor="middle" transform="rotate(-90 20 170)">Weekly revenue</text>  
</g>  
</svg>

**The invariant.** Compare the percentage rise in the **tax rate** with the percentage fall in the base, for a small step:

- Base falls by a smaller percentage: revenue rises.
- The two percentages are equal: you are at the peak.
- Base falls by a larger percentage: revenue falls.

This compares against the tax, not the shop price, so it is not the same number as price elasticity.

**The peak is not automatically the best rate.** Value destroyed here is $\tfrac{1}{2} \times \text{tax} \times \text{packs lost}$. In the border town it rises from $250 at a $2 tax to $1,000 at $4. The town collects $500 more while destroying $750 more.

#### Three ways a base moves

| Response | What happens | Cigarette example | Legal? |
| --- | --- | --- | --- |
| Doing less | The activity itself shrinks | Smoke fewer packs | Yes |
| **Avoidance** | Rearranging affairs so that less is taxed | Buy in the next town, within legal limits | Yes |
| **Evasion** | Breaking the law to not pay tax that is owed | Buy smuggled packs | No |

All three shrink the taxed base. The distinction matters for the remedy: avoidance usually calls for changing what the law covers, while evasion calls for enforcement.

### Worked → Faded Practice + Misconception Repair

#### Worked example

A city charges 10% on $200m of business receipts (the money firms take in). It proposes 12\% and forecasts a base of $180m. Of the $20m drop, $8m is less business, $9m is legally moved outside the city's reach and $3m is unlawfully hidden.

1. **Current revenue:** $10\% \times 200 = 20$ ($ millions). *Why: you need a starting point for comparison.*
2. **Mechanical:** $2\% \times 200 = +4$. *Why: this isolates the rate change with the base frozen.*
3. **Behavioural:** $12\% \times (180 - 200) = -2.4$. *Why: each vanished dollar would have paid the new rate.*
4. **Total:** $4 - 2.4 = +1.6$. Check: $12\% \times 180 = 21.6$.
5. **Split the loss:** less business 0.96, avoidance 1.08, evasion 0.36. *Why: each points to a different problem.*
6. **Judge:** the frozen-base claim of $4m is 2.5 times the forecast gain. Since revenue still rises, the peak is above 10%. It is not necessarily above 12%.

#### Your turn (faded)

> [!question] Finish the estimate  
> A rate goes from 20% to 25%. The base is $400m now and is forecast to be $300m.
>
> 1. Current revenue: $80m
> 2. Mechanical effect: +$20m
> 3. Behavioural effect: ______
> 4. Total change: ______
> 5. What does this tell you about the peak? ______

> [!check]- Answer & Why  
> 3. $25\% \times (300 - 400) = -25$, a loss of $25m.  
> 4. $20 - 25 = -5$. Revenue falls from $80m to $75m.  
> 5. Assuming the curve has a single peak, the peak is **below 25%**. These two points cannot tell you whether it is also below 20%, because revenue might rise a little after 20% and then fall.

#### Repair 1: "Doubling a rate doubles revenue"

After doubling, new revenue divided by old revenue equals $2 \times (\text{new base} / \text{old base})$.

- If the base does not move, revenue doubles.
- If the base shrinks but keeps more than half, revenue rises by less than double.
- If less than half remains, revenue **falls**.

The border town going from $3 to $6 keeps 250 of 625 packs, or 40%. Revenue is therefore 80% of what it was.

#### Repair 2: "Tax cuts generally pay for themselves"

A cut reverses both signs. Mechanically you lose money, and behaviourally you gain some back. Cut the tax from $6 to $4:

| Town | Mechanical | Behavioural | Total change |
| --- | --- | --- | --- |
| Inland | $-1400$ | $+400$ | $-1000$ |
| Border | $-500$ | $+1000$ | $+500$ |

A cut **can** pay for itself when the starting rate is far enough above the peak, as in the border town. Below the peak it cannot.

**Evidence.** For the 2017 United States tax cuts, the Congressional Budget Office's figures implied that added growth would cover about 17% of the cost through 2027. Revenue later running high is not enough to overturn this, because you must compare with what would have happened without the law. The office's 2025 review did not credit the law with the extra revenue that came from high inflation and an immigration surge. [crfb](https://www.crfb.org/blogs/has-recent-economic-boom-offset-88-cost-tax-cut)[cbo](https://www.cbo.gov/system/files/2025-09/61644-2017-Tax-Act.pdf)

The answer varies by tax and country. One economic model estimated that in the long run 32% of a US cut in taxes on work and 51% of a cut in taxes on returns to savings and investment would pay for itself. The same study placed Denmark and Sweden past the peak for the second kind of tax. These are model estimates, not direct observations. Partial payback is common in them, while full payback is a special case that has to be shown. [nber](https://www.nber.org/system/files/working_papers/w15343/revisions/w15343.rev0.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why a tax on an easily moved base reaches its revenue peak at a lower rate than a tax on a base that is stuck. Use "mechanical" and "behavioural".

> [!check]- Answer & Why  
> A rate rise gains money mechanically from the base that was there before, and loses money behaviourally on whatever leaves. When leaving is easy, each step up drives away more of the base, so the loss catches up with the gain sooner. It also leaves less base to collect the higher rate from. The peak is where the two forces just cancel.

> [!question] 2. A new case  
> A port charges $10,000 a year for each registered cargo ship and has 500 ships. A minister says cutting the fee to $8,000 will pay for itself. Owners can register their ships at another port by filing paperwork.
>
> - (a) How many ships are needed after the cut to collect the same revenue?
> - (b) If 560 register, what are the mechanical and behavioural effects?
> - (c) What evidence would you want before believing the minister?
> - (d) Classify these: one owner lawfully registers elsewhere; another uses the port unregistered, against the law.

> [!check]- Answer & Why  
> **(a)** Current revenue is $5,000,000. Solving $8000N = 5{,}000{,}000$ gives $N = 625$. A 20% fee cut needs 25% more ships, because a smaller fee must be collected from proportionally more of them.
>
> **(b)** Mechanical: $(-2000) \times 500 = -1{,}000{,}000$. Behavioural: $8000 \times 60 = +480{,}000$. The net change is a loss of $520,000.
>
> **(c)** Easy paperwork makes a large response **possible**, but does not prove it. Look at how registrations reacted to past fee changes here or at similar ports. Check whether rival ports would match the cut, which would weaken the response. Also ask how many ships would have registered anyway.
>
> **(d)** The first is avoidance, because it is a lawful rearrangement. The second is evasion, because a fee that is owed goes unpaid by breaking the law.

### Retention Anchors

**Core primitives**

- Revenue = rate × base.
- Mechanical effect: rate change × old base.
- Behavioural effect: new rate × base change.
- Revenue-maximising rate: where one more small rise adds nothing.
- Avoidance is lawful. Evasion is not.

**Causal edges**

- Higher rate → stronger reason to escape → smaller base → less revenue than the frozen-base estimate.
- Easier escape → more base lost per step → lower peak.
- More time → usually more ways to adjust → often a lower long-run peak.

**Boundary conditions**

- "Half the rate at which the base vanishes" works for the straight-line examples here, not for every tax.
- No single peak rate applies to all taxes. It depends on the base, the place, the rules and the time allowed.
- A cut pays for itself only if total revenue ends up at least as high as it would have been without the cut.
- The most revenue is not the same thing as the best policy.
