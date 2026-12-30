## Designing an Adjustment

### Advance Organizer

**Where this fits.** You have seen that a government under strain can default, and that cutting a deficit can sometimes *raise* the debt-to-GDP ratio. This unit takes the next step. Suppose a government has decided how much to adjust. **How should it build the package?** The next unit, *Who Pays When Government Does Not*, looks at the other path.

**Three refreshers**

- **When cutting raises the ratio:** a cut slows debt growth but can also shrink GDP, and the ratio rises if the GDP effect is the stronger one.
- **Scoring a tax:** ask who really bears it, what behaviour it changes, how much it raises, and whether that is fair.
- **Auditing a subsidy:** ask who really gains, how much *new* activity it buys, and at what cost.

**Four design choices are introduced here**

| Choice | Plain meaning |
| --- | --- |
| Timing and pace | When the measures start, and how fast they build up |
| Tax vs. spending mix | *Which* taxes rise and *which* spending falls |
| Protecting public investment | Whether to spare spending on long-lasting things such as pipes, roads and school buildings |
| Market credibility | Whether lenders believe the plan will happen and will be enough |

> [!question] Entry Prediction  
> Two governments each tighten their budget by the same 20 billion. **Plan A** mostly cancels road, school and water projects. **Plan B** closes a tax break used mainly by high earners and trims administrative costs.
>
> Which is likely to be easier to pass? Must both lower the debt-to-GDP ratio by the same amount in year one? Write down your answer and one reason.

> [!check]- Answer & Why  
> Plan A is often easier to pass, because a project that never gets built has no obvious victim today. The two need not move the ratio equally, or even in the same direction. Different measures remove different amounts of spending from the economy, so GDP, the bottom of the ratio, changes by different amounts.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A town and a water main

Port Alder, an invented town, has a $5 million budget gap. It can close it by postponing replacement of an old water main, which costs $5 million. Engineers say that if it waits, an emergency rebuild will cost $12 million in four years.

At 4% interest, the present value of that later bill is

$$
\frac{12}{1.04^4} \approx 10.3 \text{ million dollars}
$$

The town "saves" 5 today by taking on a cost worth about 10.3 today. This year's budget looks better while the town is worse off.

The condition matters. If failure were only *possible*, you would weigh the 10.3 by its chance. On these numbers, delay is a bad deal when the chance is above roughly one half (5 ÷ 10.3), before counting the harm to households left without water.

#### Step 2: A country and two equal packages (worked example)

Veridia, also invented, starts with GDP of 1,000 billion and debt of 900 billion, a ratio of 90%. The interest rate and the growth of GDP (both before adjusting for inflation) are 4%. Its primary balance (the budget before interest) is a deficit of 20.

**With no action**, next year's debt is $900 \times 1.04 + 20 = 956$, and GDP is 1,040. The ratio is **91.9%**.

Now apply two packages of 20. The multipliers below (GDP lost per 1 of tightening) are **made up for this case**, not general estimates.

| Plan | Measure | Size | Multiplier | GDP lost |
| --- | --- | --- | --- | --- |
| A | Cancel public investment | 16 | 1.2 | 19.2 |
| A | Trim running costs (salaries, supplies) | 4 | 0.8 | 3.2 |
| **A total** |  | **20** |  | **22.4** |
| B | Close a high-earner tax break | 10 | 0.4 | 4.0 |
| B | Trim running costs | 10 | 0.8 | 8.0 |
| **B total** |  | **20** |  | **12.0** |

**Recession feedback:** assume each 1 of lost GDP costs the budget 0.3, through lower tax receipts and higher benefit payments.

| Step | Why this step | Plan A | Plan B |
| --- | --- | --- | --- |
| Budget gain after feedback | A shrinking economy eats part of the saving | $20 - 0.3(22.4) = 13.3$ | $20 - 0.3(12) = 16.4$ |
| Remaining primary deficit | Start from 20 and subtract the gain | 6.7 | 3.6 |
| Next year's debt | Add that to $900 \times 1.04 = 936$ | 942.7 | 939.6 |
| Next year's GDP | Remove lost output from 1,040 | 1,017.6 | 1,028 |
| **Debt-to-GDP** | Divide debt by GDP | **92.6%** | **91.4%** |

The packages are the same size. In year one, B lowers the ratio compared with doing nothing (91.9%), while A **raises** it, even though A does reduce the debt itself (942.7 against 956).

This is a first-year result. If GDP recovers and the savings last, A can lower the ratio later. The longer-run question is what the cancelled projects would have added, and what bills their absence creates.

#### Step 3: Who bears it?

Judge the **economic** burden, meaning who ends up worse off, rather than who is legally named. Suppose your incidence audit gives the following result. The lower half of households earns 250 and the upper half earns 750.

| Plan | Burden on lower half | Burden on upper half | Pattern |
| --- | --- | --- | --- |
| A | 12, or 4.8% of income | 8, or 1.1% of income | Regressive |
| B | 4, or 1.6% of income | 16, or 2.1% of income | Progressive |

These splits are assumptions for the example. In a real case you have to establish them.

#### Step 4: The general picture

```mermaid
flowchart LR
    S["Chosen size"] --> P["Pace"]
    S --> M["Tax and spending mix"]
    S --> I["Public investment"]
    P --> G["Growth"]
    M --> G
    I --> G
    M --> F["Fairness"]
    I --> F
    P --> H["Staying power"]
    M --> H
    I --> H
    H --> C["Market credibility"]
    C --> B["Borrowing cost"]
    B --> D["Debt ratio path"]
    G --> D
```

**The invariant rule:** size tells you what the government *tries* to save. Design affects what it *actually* saves, who pays, whether the measures last, and what lenders charge.

For a first-year estimate:

$$
\text{GDP lost} \approx \sum (\text{size of each measure} \times \text{its multiplier})
$$

$$
\text{Budget gain} \approx \text{package size} - k \times \text{GDP lost}
$$

The symbol $\sum$ means "add up over all measures", and $k$ is the budget cost of each 1 of lost GDP (0.3 above).

---

### First-Principles Mechanism & Misconceptions

#### Timing and pace

A **front-loaded** plan does most of the work at once. A **phased** plan spreads it over several years.

| Front-loading makes more sense when | Phasing makes more sense when |
| --- | --- |
| Lenders are refusing to lend or charging sharply more | The government can still borrow on reasonable terms |
| Much debt must soon be replaced with new borrowing | Debt falls due far in the future |
| Later promises are unlikely to be kept | Later steps can be written into law now |
| The economy can absorb the cut | The economy is in a slump |

The **central bank**, which steers short-term interest rates, matters too. If it can lower rates while the budget tightens, the damage to GDP is softened. If it cannot, multipliers tend to be larger.

One IMF working paper found that fast consolidations had higher multipliers than gradual ones. It offered this as preliminary support for a steady pace where lenders and a believable plan allow it. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/fiscal-consolidations-and-growth-does-speed-matter-41045/index.md)

#### Tax vs. spending mix

"Taxes or spending?" is too coarse a question. A tax on work, a closed loophole and a sales tax land on different people and change behaviour differently. So do cuts to bridges, pensions and office budgets.

The averages are also **disputed**:

- Alesina, Favero and Giavazzi found that tax-based corrections were associated with large and long-lasting recessions, unlike spending-based ones. [imf](https://www.imf.org/external/pubs/ft/fandd/2018/03/alesina.htm)
- Other researchers argue that the central bank's differing response largely explains the gap. [imf](https://www.imf.org/external/pubs/ft/fandd/2018/03/alesina.htm)
- Perotti and Sala have argued that spending multipliers are in fact larger than tax multipliers. [ieo.imf.org](https://ieo.imf.org/-/media/IEO/Files/Seminars/perotti-presentation.ashx)

So do not memorise a winner. Examine each measure and the conditions around it.

#### Market credibility

Lenders charge a **risk premium**: extra interest for the chance of trouble with repayment. A believable plan can shrink it.

The size of the prize follows from the debt-stabilising primary balance, roughly $(r-g) \times d$, where $r$ is the interest rate, $g$ is growth and $d$ is the debt ratio. With debt at 90% of GDP, a rate 1 percentage point lower reduces the required balance by about 0.9% of GDP. The full gain arrives only as old debt is replaced at the new rate.

An announcement is weaker than a law. A study of 21 emerging economies found that the extra interest on government debt declined significantly after news that austerity measures had been approved by the legislature. [imf](https://www.imf.org/en/Publications/WP/Issues/2019/07/02/The-Rewards-of-Fiscal-Consolidation-Sovereign-Spreads-and-Confidence-Effect-46943)

Severity alone does not buy belief. A plan that crushes GDP, or provokes its own repeal, may leave lenders *more* worried.

#### Misconception 1: "Only the size of the package matters"

**Predict.** If this were true, Veridia's Plans A and B would end with the same ratio and the same burdens.

**Refute.** They end at 92.6% and 91.4%, with opposite fairness patterns.

**Repair.** Size is the first number you ask for. Then ask which measures, how fast, on whom, and whether they will last.

#### Misconception 2: "Cutting public investment is painless because few notice"

**Predict.** If this were true, postponing projects would free money with no later cost.

**Refute.** Port Alder traded 5 for a bill worth 10.3. During Latin America's fiscal adjustments of the 1980s and 1990s, stability was often bought through a drastic compression of public infrastructure spending. A World Bank study of that period concluded that major high-return projects were mistakenly cut. [sup](https://sup.org/books/politics/limits-stabilization)[lib.kyushu-u.ac.jp](https://catalog.lib.kyushu-u.ac.jp/ja/recordID/1001175846)

**Repair.** *Unnoticed* means the cost is delayed and spread thinly. It can still be large. This mirrors the bridge to nowhere: there, concentrated gains and a shared bill got a poor project **funded**. Here, thinly spread future losses can get a good project **cancelled**.

**Boundary condition.** Protecting investment does not mean protecting every item labelled "investment". A project should still pass a cost-benefit test that includes the cost of raising public funds. A bridge to nowhere fails it.

---

### Contrasting Cases

| Feature | Canada, mid-1990s | Latin American infrastructure squeeze | Non-example: sell an office and rent it back |
| --- | --- | --- | --- |
| What happened | Mainly spending cuts | Heavy compression of infrastructure | Cash arrives once, rent follows |
| Lasting improvement? | Yes, the debt ratio turned down | Weakened by lost future output | Not by itself |
| Lesson | Design and circumstances both mattered | Near-term saving can hurt long-run finances | A better cash figure is not an adjustment |

**Canada in more detail.** The 1995 plan relied far more on spending than on revenue, by a ratio of about seven to one. It also had help. Growth was led by strong export demand in late 1995, and interest rates declined significantly over the adjustment period. [canada](https://www.canada.ca/content/dam/fin/migration/pub/pdfs/update95-e.pdf)[policyoptions.irpp.org](https://policyoptions.irpp.org/?p=260220)

These are **tailwinds**, outside forces that make success easier. Canada shows that a spending-heavy plan *can* work. It does not show that one will work in a country whose customers are in recession and whose interest rates cannot fall.

**The non-example** matters because it can improve this year's reported deficit while adding rent to every future budget. It is creative accounting unless the sale itself leaves the government better off over time.

> [!question] Faded example: finish Plan Q  
> An invented country expects, with no action, debt of 420 and GDP of 520 next year (ratio 80.8%). It needs a package of 10, and $k = 0.3$. The multipliers are assumed.
>
| Step | Plan P: raise payroll tax | Plan Q: end a business subsidy that bought little new activity |
| --- | --- | --- |
| Multiplier | 1.0 | 0.4 |
| GDP lost | 10 | ? |
| Budget gain | 7 | ? |
| New debt | 413 | ? |
| New GDP | 510 | ? |
| Ratio | 81.0% | ? |
>
> Complete Plan Q. Then say what you still need to know before judging fairness.

> [!check]- Answer & Why  
> GDP lost is $10 \times 0.4 = 4$. Budget gain is $10 - 0.3(4) = 8.8$. New debt is $420 - 8.8 = 411.2$, new GDP is $520 - 4 = 516$, and the ratio is **79.7%**.
>
> The subsidy was buying little, so removing it removes little activity. Here the **spending** cut beats the tax rise, unlike Veridia's Plan B, where a tax measure was the gentlest. The specific measure matters more than its label.
>
> For fairness you need economic incidence. Who gained from the subsidy: owners, workers or customers? Who bears the payroll tax once wages adjust? The legal payer does not settle either question.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how two packages of equal size can produce different debt ratios and different borrowing costs.

> [!check]- Answer & Why  
> **Ratio:** measures have different multipliers, so they remove different amounts of GDP. More lost GDP means a bigger revenue and benefit hit, so more debt, and a smaller bottom number in the ratio.
>
> **Borrowing cost:** lenders price whether the measures will be enacted, will survive and will improve the debt path. Two packages with the same headline figure can differ on all three.

> [!question] 2. Discrimination  
> Which design choice is mainly at work in each case?  
> (a) A government keeps the same measures but introduces them over four years.  
> (b) It replaces a cut in school repairs with an equal cut in a poorly targeted subsidy.  
> (c) Parliament passes into law the later steps that were previously only promised.

> [!check]- Answer & Why  
> (a) **Timing and pace:** only the schedule changes.  
> (b) **Protecting public investment:** long-lasting assets are spared. It also changes *which spending* is cut, so the mix changes too.  
> (c) **Market credibility:** the measures and schedule are unchanged, but reversal is now harder, so lenders have more reason to believe them.

> [!question] 3. Novel transfer  
> A country is in a slump. A large share of its debt must be replaced within a year, and its risk premium is rising. It needs tightening worth 4% of GDP. Rank these, and state what would change your mind.
>
> - **X:** promise all 4% after the next election, with nothing passed now.
> - **Y:** pass 1.5% now from low-damage measures, and write the other 2.5% into law for the next two years, sparing sound investment.
> - **Z:** cut all 4% now, mostly from investment.

> [!check]- Answer & Why  
> **Y is the strongest on these facts.** It gives lenders evidence today, limits the immediate hit to a weak economy and keeps a route to the full amount.
>
> X delays the damage but offers little reason to believe it, which is risky when debt must be replaced soon. Z shows resolve but may shrink GDP sharply, create repair backlogs and provoke reversal. Ranking X against Z depends on whether lenders would still lend under X.
>
> You should change your view if lenders will not fund the gap even under Y (then more must be done at once, or outside support is needed), or if Y's later steps are likely to be repealed. A believable ranking also checks who bears each measure.

> [!question] 4. Spiral link: taxes and transfers together  
> A government needs a net 20. It raises a sales tax by 24 and pays 4 in targeted transfers to the lower half of households. The lower half bears one third of the tax. Using incomes of 250 (lower half) and 750 (upper half), is the **package** regressive or progressive?

> [!check]- Answer & Why  
> The lower half pays 8 and receives 4, a net burden of 4, or **1.6%** of income. The upper half pays 16, or **2.1%**. The package is **progressive**, although the sales tax alone takes 3.2% from the lower half and 2.1% from the upper half. Judge net fiscal incidence. This result fails if the transfers do not reach those households or are later withdrawn.

> [!question] 5. Spiral link: the shared bill  
> A ministry proposes cancelling routine bridge maintenance because "no one will complain." Using costs and political incentives, what is wrong with this reasoning?

> [!check]- Answer & Why  
> Silence measures visibility, not cost. The future losers are spread out and may not know they are losers, while groups facing immediate cuts are organised and loud. That pushes politicians toward the less visible cut even when it costs more. Compare the saving with the present value of later repairs and lost service, and keep the projects that pass the test.

---

### Retention Anchors

**Primitives**

- **Pace:** when the burden arrives.
- **Mix:** which measures carry it.
- **Public investment:** today's spending that provides later services.
- **Credibility:** lenders' belief that the plan will happen and be enough.

**Causal edges**

- Measures and conditions → multipliers → GDP → actual budget gain and debt ratio.
- Measures → economic incidence → fairness and political resistance.
- Enacted, durable, adequate plan → lower risk premium (possible, not guaranteed) → lower interest costs over time.
- Deferred sound investment → cash saved now → larger losses or bills later.

**Refuted**

- "Only size matters." Equal packages can differ in growth, fairness, staying power and borrowing cost.
- "Investment cuts are painless." Delayed costs are still costs.

**Five-question routine:** How much? How fast? Which measures? Who really pays? Will it last and be believed?
