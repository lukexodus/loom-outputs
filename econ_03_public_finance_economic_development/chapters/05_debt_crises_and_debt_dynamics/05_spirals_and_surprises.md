## Spirals and Surprises

### Advance Organizer

You can already project debt year by year. This unit covers the two ways a calm projection breaks: the **interest rate jumps**, or the **debt itself jumps**. You need this to judge whether a budget, subsidy scheme or industrial plan is sustainable, because its biggest risk may not be in its yearly deficit.

**Two refreshers**

- **Argentina, Greece and Japan (ch05.it02):** danger depends on who lends, in what currency and when repayment falls due, as well as on how large the debt is.
- **Debt dynamics (ch05.it04):** this year's debt share comes from last year's share, the interest rate $r$, the growth rate $g$ and the primary balance $pb$ (revenue minus non-interest spending).

$$
d_t = \frac{1+r_t}{1+g_t}\,d_{t-1} - pb_t
$$

Here $d$ is debt as a share of GDP, and a positive $pb$ is a surplus.

**Four words used below**

- A **bond** is a government IOU sold to lenders.
- Its **yield** is the yearly interest rate lenders currently demand to hold it.
- A **guarantee** is a promise to pay someone else's debt if they cannot.
- A **currency peg** is a promise to hold the exchange rate fixed.

> [!question] Entry Prediction  
> A government has low debt. Overnight it guarantees bank debts nearly twice the size of the whole economy. No money changes hands.
>
> 1. What happens to recorded government debt that night?
> 2. Can this decision still wreck the budget later?
> 3. If lenders suddenly demand a much higher rate, does the interest bill on **all** existing debt rise at once?
>
> Write down three answers before opening the box.

> [!check]- Answer & Why
>
> 1. **Almost nothing is recorded as debt that night.** A promise to pay *if* something happens is not yet a loan the government owes.
> 2. **Yes.** If the banks cannot pay, private losses can become public debt.
> 3. **Usually no.** Fixed-rate debt keeps its old rate until it falls due. The new rate reaches the budget as old debt is replaced.
>
> The pattern to carry forward: a risk can be large before it appears in any total, and a rate is locked only for as long as the loan lasts.

---

### Intuition to Formalism

#### Start small: the co-signer

You co-sign a friend's $10,000 loan. Your bank balance does not change, and your list of debts looks the same. Then your friend loses their job, and $10,000 is suddenly yours.

Nothing about your monthly budget predicted the size of that jump. A government that signs a guarantee is in the same position. Such a possible future bill is a **contingent liability**: a cost that becomes real only if some event happens.

#### Case 1: Ireland, where a promise became a bill

In late September 2008, Ireland's government faced what looked like a shortage of cash at its banks. It guaranteed nearly all the liabilities of the domestic banks for two years. The central bank later put the covered amount at €352 billion, about 192% of GDP. [commission.europa.eu](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)[centralbank](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)

The problem was deeper than short cash: the banks had large losses. The state ended up putting money into them. The deficit reached about 32% of GDP in 2010, and debt rose from 24% of GDP in 2007 to 87% in 2010. About 20 points of that 2010 deficit came from bank support. [commission.europa.eu](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)[centralbank](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)

Read this carefully:

- **Not all of the rise was banks.** Ordinary deficits were large too.
- **The guarantee itself was technically never called on.** [Inference] Its cost was to tie the state to the banks, making it much harder to leave losses with the banks' lenders. [karlwhelan](https://www.karlwhelan.com/Papers/Whelan-IrelandPaper-June2013.pdf)
- **Incidence moved.** Losses that could have fallen on private lenders fell partly on taxpayers.

#### Case 2: the euro area, where fear raised its own odds

Countries using the euro borrow in a currency that none of them can create alone. Italy's 10-year yield passed 7% in November and December 2011. Spain's peaked near 7.75% on 25 July 2012. [rizzofarrugia](https://rizzofarrugia.com/published-articles/weekly/mario-draghis-term-at-the-ecb/)[Forbes](https://www.forbes.com/sites/afontevecchia/2012/08/02/draghis-calculated-disappointing-of-the-market-paves-the-way-for-ecb-bond-buying/)

The next day the head of the European Central Bank (ECB) pledged to do what was needed to save the euro, and both countries' yields fell. The ECB then set up a bond-buying programme as a **backstop** (a promise to step in as buyer). It never bought a single bond under that programme. [CNN](https://www.cnn.com/2012/07/26/business/ecb-bond-buying/index.html)[howtoretireondividends](https://www.howtoretireondividends.com/post/fed-intervention-bond-yields)

[Inference] A promise that lowers rates without being used suggests that part of the spike was fear feeding on itself. How large a part is debated, since these countries also had real weaknesses.

Here is the loop. It is called a **self-fulfilling interest spiral**: the fear of non-payment raises the cost of borrowing, which makes non-payment more likely.

```mermaid
flowchart TD
    A["Lenders fear non-payment"] --> B["They demand a higher yield"]
    B --> C["Maturing debt is replaced at the higher rate"]
    C --> D["Average r rises, so r minus g widens"]
    D --> E["Surplus needed to hold debt steady rises"]
    E --> F["That surplus looks politically unlikely"]
    F --> A
    G["Credible backstop"] -. "weakens the fear" .-> A
    H["Long maturities"] -. "slow the pass-through" .-> C
    I["Low starting debt"] -. "keeps the needed surplus small" .-> E
```

#### Worked example: same country, two stories

Alta is an invented country. Debt is 100% of GDP, growth $g$ is 3%, the old debt costs 3%, and the primary surplus is 1% of GDP. Each year a quarter of the debt falls due and is replaced. (Growth and rates are both measured before removing inflation.)

**Calm story:** new loans cost 3%.

$$
d_1 = \frac{1.03}{1.03}\times 100 - 1 = 99
$$

Debt falls, so lending at 3% looks sensible.

**Fear story:** new loans cost 9%. Nothing else changes.

*Step 1: find the average rate.* Only the replaced quarter pays 9% in year 1.

$$
r_1 = 0.25\times 9\% + 0.75\times 3\% = 4.5\%
$$

*Why:* the law of motion uses the average cost of **all** debt, not today's headline yield.

*Step 2: roll forward, replacing another quarter each year.*

| Year | Share now at 9% | Average $r$ | Debt, % of GDP |
| --- | --- | --- | --- |
| Start | 0% | 3.0% | 100.0 |
| 1 | 25% | 4.5% | 100.5 |
| 2 | 50% | 6.0% | 102.4 |
| 3 | 75% | 7.5% | 105.9 |
| 4 | 100% | 9.0% | 111.0 |

*Why:* the damage starts small and speeds up, as the average rate climbs and applies to a larger debt.

*Step 3: find the surplus that would hold debt at 100% once the rate is fully 9%.*

$$
pb^* = \frac{r-g}{1+g}\,d = \frac{0.09-0.03}{1.03}\times 100 \approx 5.8
$$

Alta needed no surplus at 3% and needs about 5.8% of GDP at 9%. If voters will not accept that, the lenders' fear becomes reasonable. **Both stories can confirm themselves.**

> [!question] Faded Example A  
> Keep everything the same, but Alta starts with debt of **40%** of GDP. Find the surplus needed to hold debt steady at a 9% rate. Then explain whether fear has as much grip.

> [!check]- Answer & Why
>
> $$
> pb^* = \frac{0.06}{1.03}\times 40 \approx 2.3
> $$
>
> About 2.3% of GDP, compared with 5.8%. **Why it matters:** the same rate shock asks much less of a smaller debt, so a promise to pay is easier to believe. Low debt reduces the risk but does not remove it, as Ireland's jump from 24% shows.

#### Case 3: Argentina, where the ruler changed length

Argentina had pegged one peso to one US dollar, and 97% of its public debt was in foreign currency. It announced a default in late December 2001, and abandoned the peg in January 2002. [intereconomics](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)[frbsf](https://www.frbsf.org/wp-content/uploads/el2002-31.pdf)

Taxes are collected in pesos, so when the peso lost value, each dollar owed took far more pesos to repay. One estimate has public debt jumping from 54% of GDP in 2001 to 153% at the end of 2002, mainly because of the fall in the currency. Other measures differ in the exact figures but show a similar leap. [intereconomics](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)

> [!question] Faded Example B (invented numbers)  
> GDP is 300 billion pesos. The government owes US$120 billion plus 30 billion pesos. The rate moves from 1 peso per dollar to 3 pesos per dollar. Hold GDP fixed in pesos.
>
> Find the debt share before and after. How much of the change came from a deficit?

> [!check]- Answer & Why  
> **Before:** $120\times1 + 30 = 150$ billion pesos, so $150/300 = 50\%$.
>
> **After:** $120\times3 + 30 = 390$ billion pesos, so $390/300 = 130\%$.
>
> The jump is 80 percentage points, and **none** came from a deficit. The number of dollars owed did not change. Their price in pesos did.

#### The abstract rule

Ordinary debt dynamics need one more term:

$$
d_t = \underbrace{\frac{1+r_t}{1+g_t}\,d_{t-1}}_{\text{old debt: interest against growth}} - \underbrace{pb_t}_{\text{primary balance}} + \underbrace{s_t}_{\text{surprise jump}}
$$

The term $s_t$ stands for **debt jumps outside the deficit**: changes that your forecast of ordinary taxes and spending does not produce. Accountants often call these *stock-flow adjustments*.

One caution: official statistics may still record a rescue **inside** that year's deficit, as happened with Ireland in 2010. For planning, put it in $s_t$ because it was not ordinary tax-and-spend, and never count it twice.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A bathtub filled by a running tap, with a full bucket suspended above it that will tip into the tub if a latch is triggered.](Attachments/ch05_it05_v1.jpg)
*Deficits fill the tub steadily; a triggered guarantee arrives all at once.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

**How the picture maps:** the water is the debt stock, the tap is the yearly deficit flow, and the hanging bucket is a contingent liability. **Where it breaks:** real debt is measured against GDP, so the tub's size changes too. A currency fall can also swell the water already in the tub with nothing poured in.

---

### First-Principles Mechanism & Misconceptions

#### Why the spiral can happen

A government usually repays old bonds by issuing new ones (**rollover**). That works while lenders keep showing up. Each lender's willingness depends partly on what they expect **other** lenders to do.

- If others will lend, repayment is likely, so lending is safe.
- If others will run, the government may be unable to replace maturing debt, so running first is sensible.

The spiral has more grip when several of these hold together:

- Debt is high, so a rate rise costs a lot.
- Much of it falls due soon.
- It is in a currency no reliable backstop can supply.
- The surplus required is beyond what politics can deliver.

A backstop helps most with a **liquidity** problem (the government could pay at normal rates but cannot raise cash now). It cannot by itself cure a **solvency** problem (the government cannot pay even at normal rates).

#### Misconception 1: "Debt changes only through annual deficits"

**Predict:** A country balances its ordinary budget for five years. Must its debt share stay flat or fall?

**Refute:** No. A rescued bank, an assumed company loan or a currency fall can raise debt sharply. A change in $r-g$ moves the share too. An IMF dataset covering 1990–2014 found that a contingent liability that came due cost 6% of GDP on average, and as much as 40% for major financial-sector bailouts. [imf](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/The-Fiscal-Costs-of-Contingent-Liabilities-A-New-Dataset-43685)

**Repair:** Ask two questions of any budget: "What is the deficit?" and "What has the government promised to pay if something goes wrong?"

#### Misconception 2: "Today's low borrowing cost is locked in"

**Predict:** A government borrowed cheaply last year. Is its interest bill safe?

**Refute:** Only on fixed-rate debt that has not yet fallen due, and only in the currency it was borrowed in. In the Alta table, the average rate tripled within four years.

**Repair:** Ask how much falls due each year, how much has a floating rate (one that resets with the market), and how much is in foreign currency.

#### Misconception 3: "Every rate spike is just panic"

**Refute:** Sometimes lenders are correctly spotting that the government cannot pay. A spike alone does not show which case you are in.

**Repair:** Check whether debt would be manageable at a calm-period rate. If yes, suspect a liquidity spiral. If no, the problem is deeper than fear.

---

### Contrasting Cases

| Case | What changed | Where it enters | What to inspect in advance |
| --- | --- | --- | --- |
| Province takes over a failed water company's loans | A possible bill became real | $s_t$ | List of guarantees and the health of each borrower |
| Currency falls while debt is in dollars | The home-currency value of debt rose | $s_t$ | Foreign-currency share |
| Yields jump while much debt falls due | The average rate climbs quickly | $r_t$ | Repayment schedule |
| **Non-example:** planned borrowing for roads | A forecast deficit added debt | $pb_t$ | The budget itself |

The road borrowing may be wise or unwise, but it is not a surprise.

> [!question] Discriminate  
> Two countries each have debt of 100% of GDP, an old rate of 3% and growth of 3%. New yields jump to 9%. Country X must replace 25% of its debt this year. Country Y must replace 5%. Both pay fixed rates on the rest. Who is more exposed this year, and is the other one safe?

> [!check]- Answer & Why  
> **X:** $r = 0.25(9) + 0.75(3) = 4.5\%$.
>
> **Y:** $r = 0.05(9) + 0.95(3) = 3.3\%$.
>
> X is far more exposed this year. Y has **bought time**, not immunity. If yields stay at 9%, each new replacement pushes Y's average upward.

---

### Exit Check (Unassisted Production)

Close the material above and answer from memory.

> [!question] 1. Mechanism recall  
> Explain how a fear of non-payment can help cause non-payment. Name two conditions that make this more likely.

> [!check]- Answer & Why  
> Fear raises the yield. Maturing debt is replaced at that yield, which raises average $r$. The surplus needed to hold debt steady then rises. If it looks unachievable, the fear is reinforced.
>
> Any two of: high debt, much debt falling due soon, foreign-currency borrowing, no reliable backstop, limited political room for a surplus. **Why:** each one either makes the shock costlier, faster or harder to stop.

> [!question] 2. Discrimination  
> Classify each as $pb_t$, $r_t$, $s_t$, or "no debt change yet":
>
> (a) A government signs a guarantee for a railway's loan.  
> (b) The railway fails and the government assumes the loan.  
> (c) A tax cut is passed with no other change.  
> (d) Floating-rate bonds reset upward.

> [!check]- Answer & Why
>
> - **(a) No debt change yet.** Risk has risen, although the debt figure has not.
> - **(b) $s_t$.** The possible bill is now real.
> - **(c) $pb_t$.** Lower revenue worsens the primary balance, other things equal.
> - **(d) $r_t$.** The cost of existing debt changes without new borrowing.

> [!question] 3. Novel transfer: a power subsidy  
> A government keeps electricity cheap by having a state power company sell below cost. The company covers the gap with dollar loans that the government guarantees. Public debt is 40% of GDP. The company's loans are worth another 10% of GDP. The budget shows a small deficit.
>
> The price of a dollar in local currency then doubles, the company fails and the government takes over the loans. Hold local-currency GDP and all other debt fixed. Find the new debt share and give your judgment of the scheme.

> [!check]- Answer & Why  
> The loans are now worth $10\times2 = 20\%$ of GDP, so debt is $40 + 20 = 60\%$.
>
> **Judgment:** the scheme looked cheap because its cost sat in a company's borrowing. Electricity users gained first, while taxpayers carried a hidden risk. Two surprises stacked: a currency fall enlarged the loan, then the guarantee moved it onto the government. A sound review would list the guarantee, the losses building each year and the dollar exposure **before** failure.
>
> **What would change the call:** a company that earns enough dollars to repay, or one with no dollar exposure and a realistic path to covering its costs.

> [!question] 4. Spiral link to fiscal rules and hidden spending  
> A government faces a legal deficit limit. Why might it prefer guaranteeing a loan to paying a subsidy directly? What should an independent fiscal watchdog publish?

> [!check]- Answer & Why  
> A direct subsidy raises spending now. A guarantee may leave today's deficit unchanged, while the beneficiaries gain immediately. This rewards deficit bias and off-budget spending, because a later government may get the bill.
>
> The watchdog should publish each guarantee's size, currency, borrower health, trigger and estimated chance of being called. **Why:** a limit on the deficit alone can push risk to where the limit does not look.

---

### Retention Anchors

**Primitives**

- **Contingent liability:** a public bill that depends on a future event.
- **Self-fulfilling interest spiral:** fear raises borrowing costs and so strengthens the reason for fear.
- **Debt jump outside the deficit:** a change that the ordinary tax-and-spending forecast does not produce.

**Causal edges**

- Guarantee → event → public debt jumps.
- Higher yield → rollover → higher average $r$ → larger surplus needed.
- Currency fall → foreign-currency debt costs more at home → debt share can leap.
- Longer maturity → slower pass-through, giving time.

**Refuted**

- "Only deficits change debt." Rates, growth, currency moves and assumed liabilities do too.
- "Cheap borrowing stays cheap." It depends on maturity, rate type and currency.
- "Every spike is panic." Some reflect real inability to pay.

**Sources checked**

- [European Commission: banking inquiry written statements](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)
- [Central Bank of Ireland: special bank interventions](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)
- [Whelan: Ireland's Economic Crisis](https://www.karlwhelan.com/Papers/Whelan-IrelandPaper-June2013.pdf)
- [CNN: July 2012 yield moves](https://www.cnn.com/2012/07/26/business/ecb-bond-buying/index.html)
- [Intereconomics: Argentina's experience](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)
- [IMF: contingent liabilities dataset](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/The-Fiscal-Costs-of-Contingent-Liabilities-A-New-Dataset-43685)
