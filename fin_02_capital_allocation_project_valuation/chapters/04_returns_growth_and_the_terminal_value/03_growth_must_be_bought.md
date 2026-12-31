## Growth Must Be Bought

### Advance Organizer

**Where you are.** You can build free cash flow from operating profit, and you can measure what new capital earns. This unit joins the two.

**Refresher from ch04.it02.** *Average* return on invested capital (ROIC) is all operating profit divided by all capital tied up in the business. *Incremental* return is the **extra** profit divided by the **extra** capital that produced it.

**Terms you need.**

- **NOPAT:** operating profit after tax.
- **Capex:** spending on long-lived assets such as machines and buildings.
- **Working capital:** money tied up in unpaid customer bills and unsold stock, minus what you still owe suppliers.
- **DCF (discounted cash flow):** valuing something by forecasting its cash and converting it to today's money.

**Problem solved.** A forecast has a growth line and an investment line, often typed in separately. Nothing in a spreadsheet forces them to agree. You will learn the check that does.

> [!question] Entry Prediction  
> A company has NOPAT of $100 million. Its forecast said profit would grow **4%** a year while it reinvested **40%** of NOPAT. To support a higher price, an analyst changes growth to **8%** and reinvestment to **20%**. New capital earns **10%** a year.
>
> What growth does a 20% reinvestment actually support: 8%, 4% or 2%? Commit to a number and a reason.

> [!check]- Answer & Why  
> **2%.** Reinvesting 20% of $100 million puts $20 million of new capital to work. At 10%, it earns $2 million of extra profit a year, which is 2\% of $100 million.
>
> The 4% answer keeps the old growth after halving the investment that produced it. The 8% answer lets a typed number stand in for an investment.

### Concrete-to-Abstract Model

#### The broken model

All figures are in $ millions, with inflation removed. Here are the forecast's first three years.

| Version | Growth | Share reinvested | Year 1 cash | Year 2 cash | Year 3 cash |
| --- | --- | --- | --- | --- | --- |
| Original | 4% | 40% | 60.00 | 62.40 | 64.90 |
| Analyst's "upgrade" | 8% | 20% | 80.00 | 86.40 | 93.31 |

The upgrade produces more cash immediately **and** faster growth. The formulas calculate correctly, and every result can be shown to the cent. The business being described still does not hang together.

#### Two years, one step at a time

A company has $500 million of invested capital and earns NOPAT of $100 million. Its next projects earn 10%.

| Step | Calculation | Result |
| --- | --- | --- |
| Year 1 profit | given | 100 |
| Put back into the business | 40% × 100 | 40 |
| Cash left for lenders and owners | 100 − 40 | **60** |
| Extra yearly profit from the new 40 | 10% × 40 | 4 |
| Year 2 profit | 100 + 4 | **104** |
| Growth | 4 ÷ 100 | **4%** |

Three conditions make this work:

1. The old business keeps earning its $100 million.
2. Money invested in year 1 starts earning in year 2.
3. The 10% belongs to the **new** money.

The third matters. The average ROIC here is 100 ÷ 500 = 20%. Using it would give 40% × 20% = 8% growth, double what the new projects deliver.

#### A picture to hold: the harvest

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![A harvest divided into food carried home and seed set aside. Equal seed sown into rich soil grows a thick crop, and into poor soil a thin one.](Attachments/ch04_it03_v1.jpg)
*What you sow you cannot eat; what you gain next season depends on how much you sow and where.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

The whole harvest is NOPAT. The seed set aside is reinvestment, and the food carried home is free cash flow. The quality of the new plot's soil is the return on new capital. Taking home more food *and* planting more new ground from one harvest is impossible.

**Where the analogy breaks:** a seed gives one season's crop, while a business investment is assumed here to keep earning year after year. The old fields also keep producing only because worn-out equipment is being replaced, which the next section accounts for.

#### The structure

```mermaid
flowchart LR
    A["Year 1 NOPAT: 100"] --> B["Reinvested: 40"]
    A --> C["Free cash flow: 60"]
    B -->|"earns 10%"| D["Extra profit: 4"]
    A -->|"old business continues"| E["Year 2 NOPAT: 104"]
    D --> E
```

#### The invariant

An **invariant** is a relationship that must hold whatever numbers you plug in, given the conditions above.

**Reinvestment** here means *net* new money. Depreciation is the accounting charge for assets wearing out, so capex up to that amount is treated as standing still.

$$
\text{Reinvestment} = \text{capex} - \text{depreciation} + \text{increase in working capital}
$$

The **reinvestment rate** is the share of NOPAT put back:

$$
\text{Reinvestment rate} = \frac{\text{Reinvestment}}{\text{NOPAT}}
$$

What is not put back is free cash flow. This is your ch02.it03 calculation, regrouped:

$$
\text{Free cash flow} = \text{NOPAT} \times (1 - \text{Reinvestment rate})
$$

Now derive growth. Call year 1 profit $P$, the reinvestment rate $b$, and the return on new capital $r$. New investment is $b \times P$, and it adds $r \times b \times P$ of profit. Divide that increase by the starting profit:

$$
g = \frac{r \times b \times P}{P} = b \times r
$$

**Growth = reinvestment rate × return on new capital.**

If $b$ and $r$ stay the same every year, profit compounds at $g$, as in ch00.it02. After 10 years of growth, $100 million at 8\% is about $215.89 million. At the 2% the investment supports, it is about $121.90 million. The broken model's decimals were precise and its profit was far too high.

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit a forecast

A forecast shows NOPAT 150, capex 80, depreciation 50 and a working capital increase of 15. It claims **7.5%** growth. History shows that an extra 200 of capital added 30 of yearly profit.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Net reinvestment | 80 − 50 + 15 = **45** | Only money beyond replacement buys growth here |
| 2. Reinvestment rate | 45 ÷ 150 = **30%** | Puts investment on the same scale as growth |
| 3. Free cash flow | 150 × 70% = **105** | Confirms what is left after that investment |
| 4. Return on new capital | 30 ÷ 200 = **15%** | New money is judged by incremental return |
| 5. Supported growth | 30% × 15% = **4.5%** | This is what the plan pays for |
| 6. Gap | 7.5% − 4.5% = **3 points** | This growth has no stated source |

**Reverse-solve to find the hidden assumption.** Either:

- the return on new capital is 7.5% ÷ 30% = **25%**, against 15% measured, or
- the reinvestment rate is 7.5% ÷ 15% = **50%**, so free cash flow is 75 rather than 105.

**Verdict:** revise. Keep 4.5% growth with cash of 105, or fund 7.5% growth and show cash of 75. A higher return needs its own evidence.

#### Faded practice

> [!question] Your turn  
> NOPAT is 240, capex 100, depreciation 70 and the working capital increase 18. New capital earns 12%. The forecast claims 6% growth.
>
> Steps 1 and 2 are done: net reinvestment is 100 − 70 + 18 = 48, so the reinvestment rate is 48 ÷ 240 = 20%.
>
> Find: (a) current free cash flow, (b) supported growth, (c) the reinvestment rate and cash flow needed for 6%, and (d) the return needed for 6% at a 20% rate.

> [!check]- Answer & Why  
> **(a)** 240 × 80% = **192**.
>
> **(b)** 20% × 12% = **2.4%**.
>
> **(c)** 6% ÷ 12% = **50%**, so free cash flow is 240 × 50% = **120**. Funding the claim takes 72 away from this year's cash.
>
> **(d)** 6% ÷ 20% = **30%**, which is 2.5 times the 12% given.
>
> The forecast cannot show both 192 of cash and 6% growth unless it proves the much higher return.

#### Misconception repair

**"A forecast can raise long-run growth while holding or cutting investment."**

Through new investment, $g = b \times r$ leaves only these routes:

- If $b$ is held, growth rises only if $r$ rises.
- If $b$ is cut, $r$ must rise enough to make up for the cut **and** then more.

In the broken model, 8% growth with 20% reinvestment needs a 40% return, four times the 10% given. Keeping the 10% return instead needs an 80% reinvestment rate, leaving cash of **20**, while the model reported **80**.

**What the identity does not cover.** Profit on the *existing* business can change too:

$$
\text{Growth} = b \times r + \text{growth from the existing business}
$$

Filling empty capacity, a price increase or a cost cut can raise profit with little or no new investment. These are real, so "no investment, no growth, ever" is also wrong. But a factory eventually fills, and a margin cannot widen without limit. A forecast relying on them should name the source, estimate its size and say when it ends.

The examples remove inflation. In a forecast that includes it, general price rises belong partly in that second term, and growth and returns must be measured on the same basis.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> In two or three sentences, explain why cutting reinvestment raises this year's free cash flow but lowers later growth.

> [!check]- Answer & Why  
> Free cash flow is what remains after reinvestment, so putting less back leaves more cash now. The smaller investment adds less new capital, which earns less extra profit in later years.
>
> A complete answer links both effects to the **same money**. "Cash goes up and growth goes down" states the result without the cause.

> [!question] 2. An acquisition pitch  
> A seller's adviser shows NOPAT 200, capex 90, depreciation 50 and a working capital increase of 20. New capital has earned 12%. The pitch claims **9%** yearly growth and also values the company on this year's full free cash flow continuing to rise at that rate.
>
> What would you write to the buyer?

> [!check]- Answer & Why  
> Net reinvestment is 90 − 50 + 20 = **60**, a rate of **30%**. Free cash flow is **140**. Supported growth is 30% × 12% = **3.6%**.
>
> To get 9%, either the reinvestment rate must be 9% ÷ 12% = **75%**, leaving cash of **50**, or new capital must earn 9% ÷ 30% = **30%**.
>
> **Memo:** "Do not price on this case. It combines cash of 140 with growth its investment does not support. Show 3.6% growth, fund 9% with the lower cash flow, or evidence a 30% return and any gain from the existing business."
>
> A buyer who accepts both numbers risks paying a premium for cash and growth that cannot both arrive.

> [!question] 3. A toll road  
> A company holds a concession, meaning a right to run a public road for a set number of years. Its forecast shows capex equal to depreciation, no working capital change, and **5%** yearly profit growth after inflation. Is the forecast automatically wrong?

> [!check]- Answer & Why  
> **No, but it is unproven.** Net reinvestment is zero, so growth bought with new capital is 0%. All 5% must come from the existing road: more traffic using spare space, higher real tolls or lower costs.
>
> Ask for the traffic evidence, the toll rights in the contract and the year the road reaches capacity. Growth beyond that point needs widening or another source, and widening costs money that must appear in the cash flows.
>
> Rejecting it outright misses the existing-business term. Accepting it without a limit treats a temporary source as permanent.

### Retention Anchors

**Core primitives**

- Net reinvestment = capex − depreciation + increase in working capital
- Reinvestment rate = net reinvestment ÷ NOPAT
- Free cash flow = NOPAT × (1 − reinvestment rate)
- Growth bought by investment = reinvestment rate × return on new capital

**Causal edges**

- More reinvestment → less cash now → more profit later, if new capital earns a positive return
- Higher return on new capital → less investment needed for the same growth

**Boundary conditions**

- Use the **incremental** return, not the average.
- Allow for the delay between investing and earning.
- List growth from existing capacity, prices or costs separately, with an end point.
- Exact decimals do not show that the assumptions agree.

**One question to ask of any forecast:** *What pays for this growth?*
