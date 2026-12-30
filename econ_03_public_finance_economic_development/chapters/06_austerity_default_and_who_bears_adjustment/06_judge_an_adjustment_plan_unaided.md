## Judge an Adjustment Plan, Unaided

### Advance Organizer

An **adjustment plan** is a government's promise to close a gap between spending and revenue by raising taxes, cutting spending, or both. By the end of this unit you should be able to take a plan you have never seen and answer three questions:

1. Does the debt ratio still fall if growth is worse than the plan hopes?
2. Who actually pays?
3. What breaks first?

The **debt ratio** is government debt divided by GDP, the economy's total yearly output and income.

**What you bring with you**

- **When cutting raises the ratio:** cuts can shrink GDP so much that debt divided by GDP goes up.
- **Designing an adjustment:** timing, the tax and spending mix, and protecting public investment change the outcome.
- **Who pays when government does not:** restructuring (changing the repayment terms) and inflation also place losses on people.
- **Stress-testing a sovereign budget:** you project debt year by year under less friendly assumptions.
- **Making an incidence call:** the person legally billed for a tax need not be the person who ends up poorer.

This unit adds two tools. A **plan stress test** reruns the plan's own debt path with less favourable assumptions. A **burden-and-risk verdict** is a short judgment naming the ratio result, the people who pay, and the first failure.

Use them whenever a plan says "debt will fall" or "only *they* will pay."

> [!question] Entry Prediction  
> In May 2010, Greece began a rescue programme built on large budget cuts and tax rises. It projected debt of 149% of GDP in 2013. In 2012, part of the debt owed to private lenders was also written off.
>
> By January 2013, what was the forecast for Greece's 2013 debt ratio?
>
> (a) About 130% (b) About 150% (c) About 180%
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **(c).** The forecast was 178.5% instead of 149%. Real GDP (GDP with inflation removed), set at 100 for 2009, had been projected at 96.5 for 2013 and was now forecast at 81.0.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)  
> The same source's breakdown shows that lower money-value GDP alone added 38.4 points to the ratio, while the write-off removed 26.6 points. A smaller bottom number in "debt ÷ GDP" outweighed a large debt reduction.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)  
> Do not blame the whole miss on the cuts. Worse starting conditions in 2009 accounted for 14.3 points. An IMF review found that large budget adjustment did happen, yet confidence and growth were not restored.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)[imf](https://www.imf.org/en/Publications/CR/Issues/2016/12/31/Greece-Ex-Post-Evaluation-of-Exceptional-Access-under-the-2010-Stand-By-Arrangement-40639)  
> **The lesson:** a plan's growth forecast is an assumption to test, not a fact to accept.

### Conceptual Why + Worked Example

#### Why one calculation is not enough

The plan's measures push the debt ratio through several routes at once. Some pull it down and others push it up.

```mermaid
flowchart TD
    M["Plan: higher taxes and lower spending"] --> PB["Budget balance before interest improves"]
    M -->|"re-spending chain weakens"| G["GDP ends up lower than forecast"]
    G -->|"less tax revenue, more support spending"| PB
    G -->|"smaller bottom number"| D["Debt ratio"]
    PB -->|"less new borrowing"| D
    D -->|"lenders grow worried"| R["Interest rate"]
    R -->|"bigger interest bill"| D
    M --> W["People pay through prices, wages, services, asset values"]
```

The **primary balance** $pb$ is revenue minus spending, leaving interest out. A positive number is a surplus. The debt ratio $d$ then moves like this:

$$
d_{\text{this year}} = d_{\text{last year}} \times \frac{1+r}{1+g} - pb
$$

Here $r$ is the interest rate on the debt and $g$ is GDP growth. Both include inflation.

#### The seven-step routine

| Step | Action | Why it matters |
| --- | --- | --- |
| 1 | Pull out $d$, $r$, $g$, $pb$ and each measure | These are the claim's moving parts |
| 2 | Reproduce the plan's path | Catches arithmetic or hidden assumptions |
| 3 | Stress growth (and $r$) | The plan may ignore its own drag on GDP |
| 4 | Compare with no plan | "Debt rose" does not prove "the plan made it rise" |
| 5 | Trace each measure to who pays | Legal labels mislead |
| 6 | Find what breaks first | A good average can hide an early crisis |
| 7 | Give a verdict and what would overturn it | Keeps the judgment testable |

#### Worked example: the Republic of Lorvia (invented)

**The plan.** Debt is 100% of GDP, $r = 5\%$, and forecast growth is 4% a year. Today's primary balance is −2% of GDP. Measures worth 4% of GDP will turn it into +2%:

- a payroll tax on employers (1% of GDP)
- removal of a fuel subsidy (1.5%)
- a cut in public investment, such as roads and water pipes (1.5%)

The government says, "Debt will fall, and households pay nothing new in tax." A footnote shows the growth forecast assumes the measures do not slow the economy.

**Steps 1–2: reproduce the claim.** In year 1, $100 \times 1.05/1.04 - 2 = 98.96$. Repeating this gives 97.91, then **96.86**. The arithmetic is correct. The question is the assumption behind it.

**Step 3: stress it.** The **fiscal multiplier** $m$ is how much GDP falls for each 1 unit of budget tightening. For a plan of size $F$:

$$
g_{\text{stress}} \approx g_{\text{plan}} - m \times F
$$

$$
pb_{\text{stress}} = pb_{\text{plan}} - b \times m \times F
$$

The letter $b$ is the share of each unit of lost GDP that the budget loses, through weaker tax receipts and more support spending. Take $b = 0.4$.

Why try more than one $m$? Its size depends on conditions. It tends to be larger when there are many idle workers, the central bank cannot cut interest rates, or trading partners are cutting too.

- **Mild** ($m=0.5$): year-1 growth is $4 - 2 = 2\%$, and $pb = 2 - 0.8 = 1.2$. Assume growth of 3% afterwards.
- **Harsh** ($m=1.2$): year-1 growth is $4 - 4.8 = -0.8\%$, and $pb = 2 - 1.92 \approx 0.1$. Assume growth of 2% afterwards.

**Step 4: compare with no plan**, where $pb$ stays at −2 and growth at 4%.

| Debt ratio (% of GDP) | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Plan's claim | 99.0 | 97.9 | **96.9** |
| Mild stress | 101.7 | 102.5 | **103.3** |
| Harsh stress | 105.8 | 108.8 | **111.9** |
| No plan | 103.0 | 106.0 | **109.0** |

The mild case fails the promise but still beats no plan. The harsh case is *worse* than no plan over these three years. That does not show it stays worse later, because a recovery could let the stronger primary balance take effect.

You can also ask what growth would just hold the ratio flat:

$$
g^* = \frac{d(1+r)}{d+pb} - 1
$$

With the plan's $pb=2$, growth must be about 2.9%. With the harsh case's $pb=0.1$, it must be about 4.9%.

**Step 5: trace the burden.** **Economic incidence** means who ends up poorer after prices, wages and behaviour adjust.

| Measure | Legal or visible target | Likely bearer and reason | Evidence that would change the call |
| --- | --- | --- | --- |
| Employer payroll tax | Employers | Over time, largely workers through slower pay rises, if they have fewer ways out than employers. At first, employers or job seekers, if pay is slow to change | Pay keeps pace with that of similar untaxed workers, and hiring holds |
| Fuel subsidy removal | The government's own budget | Fuel users and buyers of transported goods. Poor households may lose a larger share of income even if rich ones lose more cash | Pump and transport prices barely move |
| Investment cut | Nobody gets a bill | Construction workers now, and later users of roads and water | The cancelled projects had benefits below their costs |

So "households pay nothing new" is false in substance. None of the three is billed to households as a new tax, yet households can bear all three.

**Step 6: what breaks first.** The earliest weak point is the growth assumption. Even mild drag turns a falling ratio into a rising one. Watch first-year GDP and tax receipts.

**Step 7: the burden-and-risk verdict.**

> Lorvia's promised fall in debt is not robust. Workers and fuel-dependent households probably carry much of the cost, with future users paying for lost investment. The growth forecast breaks first. I would revise this if output and tax receipts stayed near forecast after the measures began.

A better design might phase in the measures, protect worthwhile investment and send targeted cash to poorer households. That cash has a cost, so the plan would need to be recalculated.

### Faded Example

**The Republic of Tessa (invented).** Debt is 80% of GDP, $r=6\%$ and forecast growth is 5%. A plan moves $pb$ from −2 to +1 using:

- a higher corporate income tax (1.5% of GDP)
- a public-sector pay freeze (1.5%)

The forecast assumes no drag. A quarter of the debt must be repaid next year, and it is owed in foreign currency. Stress with $m=1$ and $b=0.4$.

The plan's year-1 ratio is $80 \times 1.06/1.05 - 1 = 79.8$.

> [!question] Fill the missing steps
>
> 1. Stressed growth = ?
> 2. Stressed primary balance = ?
> 3. Stressed year-1 ratio, and the no-plan ratio = ?
> 4. Who bears each measure?
> 5. What breaks first?
> 6. Write your verdict in three or four sentences.

> [!check]- Answer & Why
>
> 1. $5 - 1 \times 3 = 2\%$. The plan left out the drag, so subtract it.
> 2. $1 - 0.4 \times 3 = -0.2$. The expected surplus becomes a small deficit.
> 3. Stressed: $80 \times 1.06/1.02 + 0.2 = 83.3$. No plan: $80 \times 1.06/1.05 + 2 = 82.8$. In year 1, the stressed plan is slightly worse than no plan.
> 4. The corporate tax is shared among owners, workers and customers. If investment can easily move abroad, more may fall on workers over time. The pay freeze falls on public employees, whose pay buys less if prices rise.
> 5. **Refinancing** is the most dangerous early point. The country must find new loans to repay the old ones. A weaker ratio may raise $r$ or stop lenders altogether. A fall in the currency would also make the foreign debt larger in local money.
> 6. "The promised fall disappears under stress. Public workers pay directly, while the corporate tax is split among owners, workers and customers. Next year's foreign-currency repayment is the likely first break. Secured refinancing at an affordable rate would lower that concern."

### Boundary Conditions & Failure Modes

| When the routine can mislead | What to do |
| --- | --- |
| The forecast already includes some drag | Subtract only the *extra* drag: $(m_{\text{stress}} - m_{\text{plan}}) \times F$. Otherwise you count it twice |
| The multiplier is uncertain | Report a range and state where the verdict flips |
| A credible plan lowers borrowing costs, or exports boom | Run a favourable case too. A stress test should be demanding, not rigged |
| Nobody will lend without a plan | "No plan at unchanged $r$" is not a real option. Compare with restructuring, inflation or abrupt forced cuts |
| The government borrows in its own currency | A central bank may ease a cash shortage, but inflation and exchange-rate losses can follow |
| Debt is hidden outside the budget | Add guarantees and other possible bills, called **contingent liabilities** |
| The horizon is short | Separate the first-year result from the longer-run result |

A falling ratio also does not settle whether a plan is good. It can improve the debt figure while lowering people's incomes. Say both.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: judge this plan  
> A country has debt of 120% of GDP, $r=4\%$ and forecast growth of 4%. Its plan moves $pb$ from −1 to +2 by raising VAT, a sales tax collected by businesses (2% of GDP), and cutting public investment (1%). The government says, "Businesses pay the VAT."
>
> The forecast assumes no drag. Domestic banks hold most of the debt. The government has guaranteed a loan worth 15% of GDP to a state power company. The loan falls due in eight months, and the company cannot pay.
>
> Using $m=1$ and $b=0.4$, give the year-1 ratios, the growth needed to hold debt flat under stress, the burden, the first break and your verdict.

> [!check]- Answer & Why  
> **Ratios**
>
> - Plan: $120 \times 1.04/1.04 - 2 = 118$
> - Stress: growth is 1% and $pb=0.8$, so $120 \times 1.04/1.01 - 0.8 = 122.8$
> - No plan: $120 \times 1.04/1.04 + 1 = 121$
>
> **Growth needed:** $124.8/120.8 - 1 \approx 3.3\%$, well above the stressed 1%.
>
> **Burden:** much of the VAT is likely to reach shoppers through higher prices, though the share depends on demand, supply and competition. Households that spend most of their income feel it more heavily. The investment cut falls on construction workers and future users.
>
> **First break:** the guarantee. It is due soon and could lift the stressed ratio to about $122.8 + 15 = 137.8$. This debt jump never appears in the planned yearly deficit.
>
> **If it leads toward default:** losses may hit domestic banks, then potentially depositors, borrowers or taxpayers who fund a rescue.
>
> **Verdict:** the plan is not robust. A credible, funded solution for the power company, together with output holding near forecast, would change the assessment.

> [!question] Transfer: a city, not a country  
> A city raises its property tax rate by 20% and delays water-pipe maintenance. The tax now brings in $200 million. The plan assumes the taxable property base grows 3% a year and says, "Only landlords pay."
>
> The base has actually shrunk 1% a year recently. Households and firms can move to nearby suburbs. Debt payments funded by this tax will be $250 million in year 3.
>
> Judge the plan.

> [!check]- Answer & Why  
> **Stress the base.** With the higher rate, starting revenue would be $240 million if nothing else changed.
>
| Yearly change in base | Year-3 revenue | Against $250 million due |
| --- | --- | --- |
| +3% (plan) | $262 million | $12 million spare |
| −1% (recent trend) | $233 million | $17 million short |
| −3% (more people leave) | $219 million | $31 million short |
>
> **Burden:** "Only landlords" is unproven. Current owners may take a one-time fall in property value, especially on land, which cannot move. Over time, some tax on buildings may reach tenants through reduced supply and higher rents. If people can easily leave, rent increases are harder to impose. Delayed maintenance burdens residents through failures and larger repair bills later.
>
> **First break:** the tax base. Higher taxes and worse services can drive people away, which shrinks revenue and invites further tax rises. This is the shrinking tax-base spiral.
>
> **Verdict:** reject the revenue promise as stated. Stable property values, residents and businesses after the change would weaken this judgment.
>
> **Why the method transfers:** you still test the growth assumption, trace the true bearer and locate the failure. You do not need to force a national multiplier onto a city budget.

### Retention Anchors

**Decision triggers**

| When you hear | Ask |
| --- | --- |
| "Debt will fall" | At what growth and interest rate? |
| "The cuts will not hurt growth" | What happens if they do? |
| "Companies will pay" | Which owners, workers or customers? |
| "Debt rose, so the plan failed" | What would have happened without it? |
| "The average forecast is affordable" | What repayment or guarantee comes due first? |

**Invariants**

- Debt ratio and debt amount are different things.
- A legal payer is a starting clue, not an incidence result.
- Every verdict needs a comparison and evidence that could overturn it.

**Error traps**

- Taking the plan's growth forecast as given.
- Assuming budget cuts always reduce the debt ratio, or always raise it.
- Counting the multiplier drag twice.
- Forgetting that investment cuts and delayed maintenance have bearers even without a tax bill.

**The line to remember:** replay, stress, compare, trace, break, judge.
