## Why Cheap Debt Does Not Keep Lowering WACC

*All money amounts are in millions. All cases are invented for teaching.*

**Two refreshers.** WACC is the weighted average of the returns lenders and owners require, using market-value weights and the after-tax borrowing rate. Borrowing puts a fixed claim ahead of the owners, so their return swings more and they require a higher one.

### Advance Organizer

You can now build a WACC from its pieces. This unit asks what happens to it when you **change the mix**. Three broken files show why that matters.

| Broken file | What it claimed | What it left out |
| --- | --- | --- |
| **The spreadsheet.** A valuation using discounted cash flow (DCF) has a "debt %" input. | Moving debt from 0% to 90% lifts value from 1,000 to 1,818. | Why would lenders and owners keep charging the same rates? |
| **The acquisition.** A buyer pays 1,300 for a business worth 1,000 on its own, with no synergies. | "Fund it mostly with debt. WACC drops to 8%, so it is worth 1,500." | Borrowing does not make the business sell more or spend less. |
| **The toll road.** A public-private partnership (PPP), where a private company builds and runs a public asset, borrows 85% of the cost. | "Debt is cheap, and the risk is now private." | Traffic arrives far below forecast. Who pays then? |

> [!question] Entry Prediction  
> A business is expected to produce 120 a year forever. There is **no tax**. It has no debt, and its owners require 12%, so it is worth $120 / 0.12 = 1{,}000$.
>
> Lenders offer money at 6%. The firm borrows 500 and pays it straight to the owners. Nothing about operations changes. What are lenders' and owners' claims now worth **together**?
>
> - (a) 1,333, because WACC falls to 9%
> - (b) 1,000, because WACC stays at 12%
> - (c) Somewhere in between
>
> Commit to one, with a one-sentence reason, before reading on.

> [!check]- Answer & Why  
> **(b).** The business still produces 120 a year. Borrowing changes who receives it, not how much there is. The 9% in option (a) assumes owners still accept 12% after a lender has been placed ahead of them. They will not.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, one business and two ways to split it

Suppose a good year brings 160 and a bad year 80, equally likely, so the average is 120.

|  | No debt: owners put in 1,000 | Borrow 500 at 6%: owners have 500 |
| --- | --- | --- |
| Good year: lenders / owners | 0 / 160 | 30 / 130 |
| Bad year: lenders / owners | 0 / 80 | 30 / 50 |
| Owners' return, good / bad | 16% / 8% | 26% / 10% |
| Owners' average return | 12% | 18% |
| Lenders + owners, average cash | 120 | 120 |

The lender takes a steady 30. All of the business's swing now lands on an owners' stake half as large, so the gap between good and bad years doubles from 8 points to 16. Owners therefore require 18%, and:

$$
\text{WACC} = 0.5 \times 6\% + 0.5 \times 18\% = 12\%
$$

**Why it must come out this way:** imagine you buy *all* the debt and *all* the shares. You pay interest to yourself and receive the whole 160 or 80. You own exactly the debt-free business, so it should not be worth more than 1,000.

#### Step 2: Representational, same pie, different slices

| Debt | Debt rate | Owners' rate | WACC | Firm value |
| --- | --- | --- | --- | --- |
| 0 | n/a | 12% | 12% | 1,000 |
| 200 | 6% | 13.5% | 12% | 1,000 |
| 500 | 6% | 18% | 12% | 1,000 |
| 800 | 9% | 24% | 12% | 1,000 |

Both rates rise or hold, yet the average never moves, because the **weights shift** toward the cheaper claim exactly as fast as the claims get riskier.

The picture below shows this idea and the two complications that come next. With no tax, only the **Lenders** and **Owners** slices exist, and moving the cut between them leaves the circle unchanged. Add tax and there is a **Tax collector** slice too. Heavy borrowing can also cause a bite that is **Lost to distress**.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Three equal circles. With no debt the circle is split between owners and the tax collector. With moderate debt lenders appear, the tax slice shrinks and a sliver is missing. With heavy debt the owners slice is thin, the tax slice smaller, and a large wedge is missing and labelled lost to distress.](Attachments/ch05_it06_v1.jpg)
*Borrowing moves the cuts; tax and distress change how much investors can share.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

#### Step 3: Abstract, the invariant

With no tax and no damage from distress:

$$
\text{Firm value} = \text{Debt} + \text{Owners' claim} = \text{value of the operating cash flows}
$$

Call $r_0$ the rate the business would require with no debt (here 12%). WACC stays at $r_0$, so rearranging gives the owners' rate, where $D$ is debt, $E$ is the owners' claim and $r_D$ is the debt rate:

$$
r_E = r_0 + \frac{D}{E}\,(r_0 - r_D)
$$

Check it at 500 of debt: $12\% + 1 \times (12\% - 6\%) = 18\%$. This **same pie, different slices** result is due to Modigliani and Miller (1958).

#### Worked Example A: add tax, and meet the tax shield

Interest is usually deducted before tax is calculated. Take operating profit of 160 a year, a 25% tax rate, and depreciation that is fully spent replacing assets, with no working capital change.

| Each year | No debt | Borrow 400 at 6% |
| --- | --- | --- |
| Operating profit | 160 | 160 |
| Interest | 0 | 24 |
| Taxable profit | 160 | 136 |
| Tax at 25% | 40 | 34 |
| Left for owners | 120 | 102 |
| **Lenders + owners** | **120** | **126** |

1. **Find the saving:** $25\% \times 24 = 6$ a year. *Why:* the tax collector's slice shrank by 6, and investors received it. This saving is the **tax shield**.
2. **Value it today:** $6 / 0.06 = 100$. *Why:* we assume the debt is permanent, profits are always large enough to use the deduction, and the saving is about as risky as the debt.
3. **Add it on:** $1{,}000 + 100 = 1{,}100$.
4. **Read the WACC:** $120 / 1{,}100 = 10.91\%$. *Why:* 120 is the after-tax operating profit of the debt-free business, and WACC already counts the tax saving through the lower after-tax debt rate.

Under those assumptions the shield is worth $\text{tax rate} \times \text{debt}$. Taken alone, this says "borrow as much as possible," so something must be missing.

#### Worked Example B: subtract distress costs

**Distress costs** are value destroyed *because* a firm struggles to meet its debt payments. Customers leave, suppliers demand cash up front, good staff quit, lawyers are paid, maintenance and good projects are skipped, and assets are sold in a hurry.

Estimate them with scenario weighting: chance of distress × value destroyed if it happens (in today's money).

| Debt | Tax shield value | Chance × damage = expected distress cost | Firm value | Rate that prices 120 at this value |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1,000 | 12.00% |
| 200 | 50 | 2.5% × 200 = 5 | 1,045 | 11.48% |
| 400 | 100 | 10% × 250 = 25 | **1,075** | **11.16%** |
| 600 | 140 | 20% × 400 = 80 | 1,060 | 11.32% |
| 800 | 160 | 50% × 440 = 220 | 940 | 12.77% |

The shield grows more slowly at high debt because a struggling firm may lack the profit to use its deductions. The last column folds distress damage into one rate. If you instead reduce the cash flows for that damage, do not also raise the rate for it, or you count it twice.

This balancing is the **trade-off**:

$$
\text{Firm value} = \text{value with no debt} + \text{value of tax shields} - \text{expected distress costs}
$$

Value first rises, then falls. WACC does the reverse.

> [!question] Faded Example: your turn  
> A firm's after-tax operating profit is 90 a year forever, all of it free cash flow. With no debt it requires 10%. The tax rate is 30%, and it can borrow permanently at 5% for the first option.
>
| Debt | Tax shield value | Distress estimate | Firm value | WACC |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | ? | 10% |
| 300 | ? | 8% × 200 | ? | ? |
| 600 | 150 (given) | 35% × 500 | ? | ? |
>
> Fill the gaps. Then say which of the three is best and why more debt stops helping.

> [!check]- Answer & Why
>
> - **No debt:** $90 / 0.10 = 900$.
> - **Debt 300:** annual shield $30\% \times 15 = 4.5$, worth $4.5 / 0.05 = 90$. Distress cost is 16. Value is $900 + 90 - 16 = 974$, and WACC is $90 / 974 = 9.24\%$.
> - **Debt 600:** distress cost is 175. Value is $900 + 150 - 175 = 875$, and WACC is $90 / 875 = 10.29\%$.
>
> **300 is best of the three.** Going from 300 to 600 adds 60 of shield but 159 of expected damage. This does not show that 300 is the exact optimum, only that it beats the other two points tested.

### First-Principles Mechanism & Misconceptions

Financing creates no customers and no products. It moves value only if it changes **what leaks out** (tax) or **what gets destroyed** (distress).

```mermaid
flowchart TD
    D["More debt"] --> A["More interest to deduct"]
    A --> B["Less tax paid"]
    B -->|"adds value"| V["Firm value"]
    D --> C["Larger fixed payments"]
    C --> E["Distress more likely"]
    E -->|"destroys value"| V
    D --> F["Claims become riskier"]
    F --> G["Required rates rise"]
    G -.->|"offsets the cheaper weight"| V
```

**Boundary conditions**

- "Same pie" requires no tax, no distress damage, unchanged operating decisions, and investors who can borrow and lend on similar terms.
- The tax shield needs taxable profit. Many tax codes also cap deductible interest, and investors' own taxes can offset part of the benefit.
- The rates in these examples are what each group expects to earn on average. The quoted rate on shaky debt is a promise that may not be kept.
- The trade-off is a useful way to judge debt, not a precise prediction of what firms do.

#### Misconception 1: "Swapping 12% equity for 6% debt cuts WACC"

> [!question] Predict  
> The spreadsheet holds rates at 12% and 6% and reports 6.6% WACC at 90% debt. Which cell is wrong?

> [!check]- Answer & Why  
> **Refute:** the arithmetic $0.9 \times 6 + 0.1 \times 12 = 6.6$ is correct. The **fixed rate inputs** are wrong. A 10% owners' cushion is far riskier than a 100% one, and lenders funding 90% are no longer safe.
>
> **Repair:** every time the weights change, re-estimate both rates. Then ask what actually changed the pie: tax saved and value destroyed.

#### Misconception 2: "Debt is always cheaper than equity"

> [!question] Predict  
> A firm's debt rate is below its owners' rate. Does that make the next loan a cheap source of money?

> [!check]- Answer & Why  
> **Refute:** lenders are paid first, so on the same day debt normally carries the lower required return. But the next loan also makes the owners' claim, and often the debt itself, riskier. A distressed firm may even face a borrowing rate above the 12% its owners required when it had no debt.
>
> **Repair:** judge a loan by what it does to **total** value, not by its own price tag.

#### Misconception 3: "The optimal debt ratio can be computed precisely"

> [!question] Predict  
> The table peaks at 400. If every distress estimate were half as large, or twice as large, would the peak stay there?

> [!check]- Answer & Why  
> **Refute:** halve the estimates and the best tested point moves to 600. Double them and 200 and 400 are nearly tied (1,040 and 1,050).
>
> **Repair:** report a range, here roughly **200 to 600**, and say where in it you would sit and why.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 360" role="img" style="width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Firm value against debt under different distress estimates (svg_diagram)</title>  
<rect x="182.5" y="30" width="225" height="270" fill="`#888888`" opacity="0.12" />  
<text x="295" y="20" text-anchor="middle" fill="currentColor">Shaded: judged range (svg_diagram)</text>  
<g stroke="`#888888`" stroke-width="0.5" opacity="0.5">  
<line x1="70" y1="30" x2="520" y2="30" />  
<line x1="70" y1="84" x2="520" y2="84" />  
<line x1="70" y1="138" x2="520" y2="138" />  
<line x1="70" y1="192" x2="520" y2="192" />  
<line x1="70" y1="246" x2="520" y2="246" />  
</g>  
<line x1="70" y1="300" x2="520" y2="300" stroke="currentColor" />  
<line x1="70" y1="30" x2="70" y2="300" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end">  
<text x="62" y="34">1,200</text>  
<text x="62" y="88">1,100</text>  
<text x="62" y="142">1,000</text>  
<text x="62" y="196">900</text>  
<text x="62" y="250">800</text>  
<text x="62" y="304">700</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="318">0</text>  
<text x="182.5" y="318">200</text>  
<text x="295" y="318">400</text>  
<text x="407.5" y="318">600</text>  
<text x="520" y="318">800</text>  
<text x="295" y="342">Amount borrowed</text>  
<text x="16" y="165" transform="rotate(-90 16 165)">Firm value</text>  
</g>  
<g fill="none" stroke-width="2.5">  
<polyline points="70,138 182.5,111 295,84 407.5,62.4 520,51.6" stroke="`#888888`" stroke-dasharray="3 4" />  
<polyline points="70,138 182.5,112.4 295,90.8 407.5,84 520,111" stroke="`#059669`" stroke-dasharray="10 4" />  
<polyline points="70,138 182.5,113.7 295,97.5 407.5,105.6 520,170.4" stroke="`#2563eb`" />  
<polyline points="70,138 182.5,116.4 295,111 407.5,148.8 520,289.2" stroke="`#dc2626`" stroke-dasharray="6 3 2 3" />  
</g>  
<circle cx="407.5" cy="84" r="4" fill="`#059669`" />  
<circle cx="295" cy="97.5" r="4" fill="`#2563eb`" />  
<circle cx="295" cy="111" r="4" fill="`#dc2626`" />  
<g stroke-width="2.5">  
<line x1="535" y1="56" x2="565" y2="56" stroke="`#888888`" stroke-dasharray="3 4" />  
<line x1="535" y1="96" x2="565" y2="96" stroke="`#059669`" stroke-dasharray="10 4" />  
<line x1="535" y1="136" x2="565" y2="136" stroke="`#2563eb`" />  
<line x1="535" y1="176" x2="565" y2="176" stroke="`#dc2626`" stroke-dasharray="6 3 2 3" />  
</g>  
<g fill="currentColor">  
<text x="572" y="60">Tax saving only</text>  
<text x="572" y="100">Distress halved</text>  
<text x="572" y="140">Base estimate</text>  
<text x="572" y="180">Distress doubled</text>  
</g>  
</svg>

The range comes from two facts: the top of the curve is fairly **flat**, and the distress inputs are **judgments**. To place a firm within a range, ask:

- How much does operating cash swing, and does a bad year still cover the fixed payments?
- How much value survives trouble? A building can be sold; a team's know-how can walk out.
- Is there enough taxable profit to use the deduction?
- Will there be room to fund good projects when they appear?

#### Misconception 4: "A PPP moves all project risk off the public balance sheet"

> [!question] Predict  
> The toll road expected 100 a year and owes lenders 68. Traffic disappoints and it collects 60. The road is essential to the region. Who bears the problem?

> [!check]- Answer & Why  
> **Refute:** owners get nothing and lenders are short by 8. If the government cannot let the road close, it may raise tolls, extend the concession, add subsidy or take the debt over. Each option costs the public or road users.
>
> **Repair:** separate **accounting** from **exposure**. Rules decide whether the debt appears in government accounts. Who actually pays in the bad case decides where the risk sits. The government also gives up tax revenue through the company's tax shield, so that shield is not free value from the public's point of view.

### Contrasting Cases

|  | Regulated water utility | Young software firm | The acquisition |
| --- | --- | --- | --- |
| Cash swing | Small | Large | Same as before the purchase |
| Taxable profit | Steady | Little or uncertain | As for the target |
| Damage in distress | Smaller: pipes and customers remain | Larger: staff and customers can leave | Depends on the business, not the deal |
| Debt judgment | A higher range can be reasonable | A low range or none | Price is not justified by a borrowed-money story |

**Diagnosing the acquisition:** reverse-solve for the rate that justifies the price: $120 / 1{,}300 = 9.23\%$. Take the target to be the firm in Worked Example B. Its lowest tested rate is 11.16%, giving a value of 1,075 and a net present value of $1{,}075 - 1{,}300 = -225$. Even with 800 of debt and distress ignored, 1,160 falls short of 1,300.

**Non-example:** a debt-free firm loses sales in a recession. Its value falls, but this is **not** a financial distress cost, because no debt payment caused the damage.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without formulas, explain why borrowing leaves value unchanged in the simplest case. Then name the two forces in this unit that break that result.

> [!check]- Answer & Why  
> Someone holding all the debt and all the shares receives exactly the operating cash, so the split cannot change what the whole is worth. **Tax shields** break the result because less value goes to the tax collector. **Distress costs** break it because value is destroyed.

> [!question] 2. Discrimination  
> Label each as tax shield, distress cost, re-slicing only, or none of these.
>
> - (a) Interest cuts this year's tax bill by 6.
> - (b) Suppliers demand cash up front because they fear the firm cannot pay its debts.
> - (c) After new borrowing, owners require 18% instead of 12%.
> - (d) An industry slump lowers a debt-free firm's sales.

> [!check]- Answer & Why
>
> - (a) **Tax shield:** value moves from the tax collector to investors.
> - (b) **Distress cost:** debt worries are damaging operations.
> - (c) **Re-slicing only:** this is the price of owners' extra risk, not a change in the pie by itself.
> - (d) **None:** this is business risk. Financing did not cause it.

> [!question] 3. Novel transfer  
> A bidder for a port concession writes: "We raised debt from 60% to 90%. Holding debt at 6% and equity at 14%, WACC falls from 9.2% to 6.8%. We can offer the government a much higher fee, and it carries no risk." Name three traps and one test you would run.

> [!check]- Answer & Why
>
> 1. **Frozen rates:** both claims become riskier at 90%, so 6.8% is unsupported.
> 2. **Missing distress costs:** a 10% owners' cushion leaves little room for a traffic or cargo shortfall. The higher fee adds another demand on the same cash.
> 3. **Hidden public exposure:** if the port is essential, the government may have to rescue it.
>
> **Test:** run a downside case based on a reference class of past port projects. Check whether cash still covers the fee and debt payments, and write down who pays any gap.

> [!question] 4. Spiral link  
> A finance director's model reports an "optimal debt ratio of 43.7%." Using *Wreck 1: The Model Precise to the Cent* and *Borrowing Into Fragility*, what would you write instead?

> [!check]- Answer & Why  
> The decimal comes from the formula, not from knowledge that precise: the distress chance and damage are estimates, so **precision is not accuracy**. State a range instead, show how it moves when those estimates change, and set its upper end by asking whether a bad year can still meet the fixed payments. For example: "Target roughly 30% to 50%, toward the lower end if cash flows prove volatile." That range is illustrative; yours must come from the firm's own evidence.

### Retention Anchors

**Primitives**

- **Same pie, different slices:** without tax or distress damage, financing only divides operating cash.
- **Tax shield:** tax saved because interest is deductible.
- **Distress costs:** value destroyed because debt payments are hard to meet.
- **Trade-off:** no-debt value + tax shields − expected distress costs.

**Causal edges**

- More debt → riskier claims → higher required rates
- More deductible interest → less tax → more value
- More fixed payments → more likely distress → less value
- Flat peak + uncertain estimates → a judged range

**Refuted**

- Cheaper debt does not mechanically lower WACC.
- A lower rate on a loan does not make it cheap for the firm.
- A decimal debt ratio is not an accurate one.
- A PPP label does not show that public risk is gone.
