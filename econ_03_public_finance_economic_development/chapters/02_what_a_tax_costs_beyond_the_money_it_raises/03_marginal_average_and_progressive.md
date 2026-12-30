## Marginal, Average, and Progressive

### Advance Organizer

A shop adds a 10% sales tax and sends the money to the government. Suppose your incidence audit shows the whole tax reaches shoppers through higher prices. Every shopper faces the same 10%. Does the tax weigh the same on a poor household and a rich one?

**Goal.** Given any tax schedule, you will be able to:

1. Compute the tax owed when different slices of income have different rates.
2. Find income ranges where losing a government payment takes much of each extra dollar earned.
3. Classify a tax by the share of income it takes.

**Refreshers**

- **Percentages, points, and shares:** a share is part ÷ whole, and a move from 10% to 30% is a rise of 20 *percentage points* but a 200% *increase*.
- **Legal versus market payer:** the law names who hands over the money, but prices and wages can shift the burden to someone else.

**When to use this.** Use it whenever a proposal quotes "a rate". Ask: *rate on which dollar, as a share of what, and what else is lost when income rises?*

All examples use invented schedules, with yearly amounts in dollars, unless a real country is named.

---

> [!question] Entry Prediction  
> A tax has three **brackets** (slices of income, each with its own rate):
>
| Slice of income | Rate |
| --- | --- |
| 0 to 10,000 | 0% |
| 10,000 to 40,000 | 10% |
| Above 40,000 | 30% |
>
> Ana earns 40,000 and is offered a raise to 41,000. A friend says: "Refuse it. You'll enter the 30% bracket and take home less." Predict her take-home pay before and after.

> [!check]- Answer & Why  
> **Before:** tax is 10% of 30,000 = 3,000, so she keeps 37,000.
>
> **After:** tax is 3,000 plus 30% of the **new 1,000 only** = 3,300, so she keeps 37,700.
>
> The raise leaves her 700 better off. The friend applied 30% to all 41,000, giving a tax of 12,300. A higher bracket changes the rate only on the dollars **inside** that bracket. It never reaches back to the dollars below.

---

### Conceptual Why + Worked Example

#### Part 1: Income fills the brackets from the bottom

Think of the brackets as layers stacked on each other. The first dollars you earn fill the lowest layer. Only when it is full do dollars spill into the next one. A **threshold** is the income where one layer ends and the next begins.

This gives two different rates:

- The **marginal tax rate** is the share of the *next* dollar that goes in tax.
- The **average tax rate** is total tax ÷ total income.

**Worked example: income of 60,000**

| Step | Calculation | Why |
| --- | --- | --- |
| 1. First layer | 10,000 × 0% = 0 | Only the first 10,000 sits here |
| 2. Second layer | 30,000 × 10% = 3,000 | The layer's width is 40,000 − 10,000 |
| 3. Top layer | 20,000 × 30% = 6,000 | Only income above 40,000 |
| 4. Total tax | 0 + 3,000 + 6,000 = 9,000 | Add the layers |
| 5. Average rate | 9,000 ÷ 60,000 = 15% | The tax's weight on all her income |
| 6. Marginal rate | 30% | The next dollar lands in the top layer |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 390" width="100%" style="max-width:500px" role="img">  
<title>Tax on an income of 60,000, layer by layer (svg_diagram)</title>  
<text x="10" y="20" font-size="14" font-weight="bold" fill="currentColor">Bracket layers (svg_diagram)</text>  
<rect x="90" y="40" width="130" height="100" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="90" y="140" width="130" height="150" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="90" y="290" width="130" height="50" fill="currentColor" fill-opacity="0.05" stroke="currentColor" />  
<text x="80" y="45" font-size="13" text-anchor="end" fill="currentColor">60,000</text>  
<text x="80" y="145" font-size="13" text-anchor="end" fill="currentColor">40,000</text>  
<text x="80" y="295" font-size="13" text-anchor="end" fill="currentColor">10,000</text>  
<text x="80" y="345" font-size="13" text-anchor="end" fill="currentColor">0</text>  
<text x="235" y="95" font-size="13" fill="currentColor">20,000 × 30% = 6,000</text>  
<text x="235" y="220" font-size="13" fill="currentColor">30,000 × 10% = 3,000</text>  
<text x="235" y="320" font-size="13" fill="currentColor">10,000 × 0% = 0</text>  
<text x="10" y="375" font-size="13" fill="currentColor">Total 9,000. Average 15%. Next dollar 30%.</text>  
</svg>

#### Part 2: Classify by the average rate

Compare the **average** rate at low and high incomes.

| Type | As income rises, the average rate… |
| --- | --- |
| **Progressive** | rises |
| **Proportional** | stays the same |
| **Regressive** | falls |

Under the schedule above:

| Income | Tax | Average rate |
| --- | --- | --- |
| 20,000 | 1,000 | 5% |
| 60,000 | 9,000 | 15% |
| 200,000 | 51,000 | 25.5% |

The average rate rises, so the tax is **progressive**.

#### Part 3: Back to the sales tax

First settle who bears it. Here we assume shoppers bear all of it, even though the shop sends in the money. Then divide each household's tax by its **income**, not by its spending.

| Household income | Spending before tax | 10% tax | Tax ÷ income |
| --- | --- | --- | --- |
| 20,000 | 18,000 | 1,800 | 9% |
| 60,000 | 45,000 | 4,500 | 7.5% |
| 200,000 | 100,000 | 10,000 | 5% |

The richest household pays the **most dollars** and the **smallest share**. Measured against income, this flat sales tax is regressive, because higher-income households here spend a smaller part of what they earn.

If sellers had absorbed part of the tax, that part would fall on owners, workers, or suppliers. You would have to trace it to them before classifying.

#### Part 4: Lost benefits act like a tax

A **benefit** here means money the government pays to lower-income households. A **phase-out** shrinks that payment as earnings rise. Your **take-home income** is earnings − tax + benefit.

The **effective marginal tax rate** is the share of one more dollar of earnings that you do *not* keep, counting both extra tax and lost benefit:

$$
\text{Effective marginal rate} = \frac{\text{extra tax} + \text{benefit lost}}{\text{extra earnings}}
$$

**Worked example.** Keep the same tax brackets. Add a benefit of 6,000, reduced by 50 cents for each dollar earned above 15,000. Ben earns 20,000 and considers extra shifts worth 1,000.

| Step | At 20,000 | At 21,000 | Why |
| --- | --- | --- | --- |
| 1. Tax | 1,000 | 1,100 | 10% layer |
| 2. Benefit | 3,500 | 3,000 | 6,000 − half of earnings above 15,000 |
| 3. Take-home | 22,500 | 22,900 | Earnings − tax + benefit |

Ben earns 1,000 more and keeps 400. His effective marginal rate is **60%**, although his bracket says 10%.

```mermaid
flowchart LR
    E["Ben earns 1 more dollar"] --> T["Tax takes 10 cents"]
    E --> B["Benefit shrinks by 50 cents"]
    E --> K["Ben keeps 40 cents"]
    T --> M["Effective marginal rate 60%"]
    B --> M
```

**Now map the whole schedule.** The benefit runs out after 6,000 ÷ 0.5 = 12,000 of extra earnings, at an income of 27,000.

| Earnings range | Tax rate + withdrawal rate | Effective marginal rate |
| --- | --- | --- |
| 0 to 10,000 | 0 + 0 | 0% |
| 10,000 to 15,000 | 10 + 0 | 10% |
| **15,000 to 27,000** | **10 + 50** | **60%** |
| 27,000 to 40,000 | 10 + 0 | 10% |
| Above 40,000 | 30 + 0 | 30% |

The heaviest rate on an extra dollar falls on a **lower** earner, at double the top bracket rate. Yet at 20,000 Ben receives 2,500 more than he pays. His average rate, net of the benefit, is −12.5%, while his effective marginal rate is 60%.

---

### Faded Example

A new system has:

- **Tax:** 0% up to 8,000; 15% from 8,000 to 30,000; 25% above 30,000.
- **Benefit:** 4,000, reduced by 25 cents per dollar earned above 20,000.

Analyse Carla, who earns 32,000.

> [!question] Fill the blanks  
> **Step 1 (done).** Tax on the middle layer is 22,000 × 15% = 3,300. Tax on the top layer is 2,000 × 25% = 500.
>
> **Step 2.** Total tax = ____ and average tax rate = ____
>
> **Step 3.** Benefit received = ____ and take-home income = ____
>
> **Step 4.** Effective marginal rate on her next 1,000 = ____
>
> **Step 5.** The benefit reaches zero at earnings of ____. The range with the highest effective marginal rate is ____.

> [!check]- Answer & Why  
> **Step 2:** tax is 3,800, and 3,800 ÷ 32,000 ≈ 11.9%. The average is low because much of her income sits in the 0% and 15% layers.
>
> **Step 3:** the benefit is 4,000 − 0.25 × 12,000 = 1,000. Take-home is 32,000 − 3,800 + 1,000 = 29,200.
>
> **Step 4:** 25% tax + 25% withdrawal = **50%**. Check by plugging in 33,000: take-home is 29,700, so she keeps 500 of the extra 1,000.
>
> **Step 5:** the benefit ends at 20,000 + 4,000 ÷ 0.25 = 36,000. The worst range is **30,000 to 36,000**, where the top tax rate and the withdrawal overlap. From 20,000 to 30,000 the rate is 40%, and above 36,000 it falls back to 25%.

---

### Boundary Conditions & Failure Modes

#### 1. Cliffs: when a raise really can cost you money

A **cliff** is a benefit that vanishes all at once. Suppose a separate 2,000 payment goes only to people earning 25,000 or less, under the first tax schedule.

| Earnings | Tax | Payment | Take-home |
| --- | --- | --- | --- |
| 25,000 | 1,500 | 2,000 | 25,500 |
| 25,100 | 1,510 | 0 | 23,590 |

Earning 100 more costs 1,910, an effective marginal rate of 2,010%. Ordinary brackets do not cause this, but cliffs can.

#### 2. Withdrawals hidden inside the tax code

In the UK, the tax-free slice of income (the "personal allowance") shrinks by £1 for each £2 of income above £100,000. In England, Wales, and Northern Ireland, an extra £100 in that range is taxed £40 at the 40% rate. It also exposes £50 of formerly tax-free income, costing another £20. [gov.uk](https://www.gov.uk/income-tax-rates/tax-free-allowances-on-property-and-trading-income)

The result is an effective 60% rate between £100,000 and £125,140, higher than the 45% rate that applies above that range. This figure leaves out National Insurance, a separate charge on earnings, and Scotland uses different rates. [ifs](https://ifs.org.uk/taxlab/taxlab-taxes-explained/income-tax-explained)[gov.uk](https://www.gov.uk/income-tax-rates)

#### 3. A large step can blend two rates

A raise from 39,000 to 41,000 under the first schedule adds 100 + 300 = 400 in tax. That is 20% on average across the step, but no single dollar was taxed at 20%. Split any step at every threshold.

#### 4. A single rate is not always proportional

Tax 20% of income above 10,000 and nothing below. At 20,000 the average rate is 10%, and at 100,000 it is 18%. This "flat tax" is progressive.

#### 5. The income yardstick matters

Some households save this year and spend later, and some have an unusually bad year. A one-year snapshot can therefore make a sales tax look more regressive than it is over a lifetime. The US Congressional Budget Office notes that a value-added tax (a sales tax collected in stages) looks less regressive against lifetime income. [cbo](https://www.cbo.gov/budget-options/2016/52285)

An OECD study of 27 countries measured the same kind of tax against **spending** and found it roughly proportional or slightly progressive in most. Always state your yardstick. This unit uses annual income unless told otherwise. [oecd](https://www.oecd.org/tax/reassessing-the-regressivity-of-the-vat-b76ced82-en.htm)

#### 6. A rate is not a prediction

A 60% effective marginal rate tells you what Ben keeps. It does not tell you whether he will turn down the shifts. That depends on how responsive he is and what other options he has.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Tax:** 0% up to 15,000; 20% from 15,000 to 50,000; 40% above 50,000.  
> **Benefit:** 5,000, reduced by 40 cents per dollar earned above 25,000.
>
> a) For someone earning 30,000, find the tax, benefit, take-home income, and effective marginal rate.  
> b) For someone earning 80,000, find the average and marginal rates.  
> c) Is the tax progressive? Where is the effective marginal rate highest?

> [!check]- Answer & Why  
> **a)** Tax is 15,000 × 20% = 3,000. Benefit is 5,000 − 0.4 × 5,000 = 3,000. Take-home is 30,000. The effective marginal rate is 20 + 40 = **60%**. Tax and benefit cancel, so the net average rate is 0% even though the next dollar is heavily charged.
>
> **b)** Tax is 35,000 × 20% + 30,000 × 40% = 7,000 + 12,000 = 19,000. The average is 23.75% and the marginal rate is 40%.
>
> **c)** The tax is progressive, since the average rises from 10% at 30,000 to 23.75% at 80,000. The highest effective marginal rate is **60%, from 25,000 to 37,500**. The benefit ends at 25,000 + 5,000 ÷ 0.4 = 37,500.

> [!question] Transfer: the "shared" levy  
> A minister proposes a levy of 8% on wages up to 50,000, with nothing on wages above that. By law, employers pay half. The minister says: "It is one flat rate, and workers only carry 4%."
>
> Your incidence audit finds that workers bear the full 8% through lower pay. Lower-paid workers also receive a rent allowance that shrinks by 30 cents per extra dollar, including at a wage of 30,000. No such allowance exists at 200,000. Ignore other taxes.
>
> Classify the levy, compare the effective marginal rates at 30,000 and 200,000, and answer the minister.

> [!check]- Answer & Why
>
| Wage | Levy | Average rate | Effective marginal rate |
| --- | --- | --- | --- |
| 30,000 | 2,400 | 8% | 8 + 30 = **38%** |
| 50,000 | 4,000 | 8% | not needed here |
| 200,000 | 4,000 | 2% | **0%** |
>
> The levy is proportional up to 50,000 and **regressive** above it, so across the full range it is regressive. One rate is not enough to make a tax proportional, because the upper limit matters.
>
> "Workers only carry 4%" confuses the legal split with the economic burden. The audit says workers carry 8%. At the margin, the worker on 30,000 loses 38 cents of an extra dollar, while the worker on 200,000 loses nothing to this levy.

---

### Retention Anchors

**Decision triggers**

| When you hear… | Do this |
| --- | --- |
| "You'll move into a higher bracket" | Tax only the dollars above the threshold at the new rate |
| "Everyone pays the same rate" | Compute tax ÷ income at low, middle, and high incomes |
| "The benefit is targeted" | Find the withdrawal range and add its rate to the tax rate |
| "Employers (or shops) pay it" | Trace who bears it before classifying |

**Invariants**

- The **marginal** rate is about the next dollar. The **average** rate is about all the dollars.
- Progressive or regressive is judged by the **share of income**, not the number of dollars.
- Effective marginal rate = 1 − (change in take-home ÷ change in earnings).

**Error traps**

- Applying the top rate to all income.
- Reading the bracket table and missing a benefit phase-out or cliff.
- Calling a flat sales tax even across incomes without naming the yardstick.

**Next:** you have treated income as fixed while computing tax. The next unit asks what happens to government revenue when the thing being taxed changes along with the rate.
