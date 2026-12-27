## Cookie Jars and Big Baths

### Advance Organizer

In *Rising Profit, Flat Cash*, you saw that judgment lives in the gap between profit and cash. In *The Judgments Inside the Numbers*, you saw that many expenses are estimates. This unit asks what happens when someone **chooses those estimates to control which year the profit appears in**.

You will use one company to connect its cost structure, its three statements and one small balance-sheet account that can reshape its profit trend.

All amounts are in **$ millions**, and taxes are ignored.

> [!question] Entry Prediction  
> Kestrel sells kitchen appliances. In each year, 40% of revenue is left after variable costs (its contribution margin ratio), and fixed costs are 30. Neither changes.
>
|  | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- |
| Revenue | 110 | 130 | 100 | 110 |
| Reported operating profit | 12 | 14 | 16 | 18 |
>
> 1. Does this look like a low-risk business?
> 2. What operating profit would the cost structure produce in Year 3?

> [!check]- Answer & Why  
> Year 3 should show $0.40 \times 100 - 30 = 10$, not 16.
>
> Revenue fell 23% from Year 2. With large fixed costs, profit should have fallen much harder. Instead it **rose**. The smooth line does not fit the business underneath it, so something else supplied 6 of profit.

### Intuition to Formalism

#### The concrete scene: a jar of future repair costs

Kestrel gives a warranty (a promise to repair faulty products). When it sells a blender, it does not yet know the repair cost. Matching says to estimate that cost and record it as an expense in the year of the sale.

The estimated amount sits on the balance sheet as a **reserve**: a liability for a cost already recorded but not yet paid. (A similar idea, the bad-debt allowance, reduces receivables instead. IFRS statements often call a warranty reserve a *provision*.)

A reserve is a running tally with three movements:

- **Added:** a new expense puts money-to-be-spent into the tally. Profit falls.
- **Used:** real repairs are paid. The tally falls, with no new expense.
- **Released:** management says part of the reserve is no longer needed and reverses it. Profit **rises**. This is a **reserve release**.

The "jar" holds no cash. It is only a recorded obligation.

```mermaid
flowchart LR
    A["Added<br/>expense: profit down<br/>no cash moves"] --> R["Warranty reserve<br/>liability on balance sheet"]
    R --> U["Used<br/>repairs paid: cash down<br/>profit unchanged"]
    R --> L["Released<br/>profit up<br/>no cash moves"]
```

#### The representation: Kestrel's roll-forward

Repairs have run at 5% of revenue. The 40% contribution margin ratio already allows for that normal cost.

| Warranty reserve | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- |
| Opening | 4.0 | 6.0 | 14.0 | 8.0 |
| + Added | 7.5 | 14.5 | 5.0 | 5.5 |
| − Used | (5.5) | (6.5) | (5.0) | (5.5) |
| − Released | 0 | 0 | (6.0) | (4.0) |
| **Closing** | **6.0** | **14.0** | **8.0** | **4.0** |
| Added as % of revenue | 6.8% | **11.2%** | 5.0% | 5.0% |
| Used as % of revenue | 5.0% | 5.0% | 5.0% | 5.0% |

Repairs stayed at 5% of revenue. The charge did not. It swelled in the strongest year, and releases appeared afterward.

#### Worked example: rebuild the profit

The goal is to ask what profit would have been if Kestrel had charged the normal 5% and released nothing.

**Year 2 (filling the jar)**

1. The normal charge is $5\% \times 130 = 6.5$.
2. The actual charge was 14.5, so 8.0 of extra expense pushed profit down.
3. Add it back: $14 + 8 = 22$.
4. Check against the cost structure: $0.40 \times 130 - 30 = 22$ ✓

**Year 3 (emptying the jar)**

1. The normal charge is $5\% \times 100 = 5.0$, which matches the actual charge.
2. The release of 6.0 pushed profit up without any new sale or cost saving.
3. Remove it: $16 - 6 = 10$.
4. Check: $0.40 \times 100 - 30 = 10$ ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="Reported versus underlying operating profit (svg_diagram)">  
<title>Reported versus underlying operating profit (svg_diagram)</title>  
<line x1="50" y1="220" x2="480" y2="220" stroke="currentColor" stroke-width="1" />  
<polyline points="80,108 200,44 320,140 440,108" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<polyline points="80,124 200,108 320,92 440,76" fill="none" stroke="`#2f81f7`" stroke-width="3" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<circle cx="80" cy="108" r="4" /><circle cx="200" cy="44" r="4" /><circle cx="320" cy="140" r="4" /><circle cx="440" cy="108" r="4" />  
<text x="80" y="98">14</text><text x="200" y="34">22</text><text x="320" y="160">10</text><text x="440" y="128">14</text>  
<text x="80" y="238">Year 1</text><text x="200" y="238">Year 2</text><text x="320" y="238">Year 3</text><text x="440" y="238">Year 4</text>  
</g>  
<g fill="`#2f81f7`" font-size="13" text-anchor="middle">  
<circle cx="80" cy="124" r="4" /><circle cx="200" cy="108" r="4" /><circle cx="320" cy="92" r="4" /><circle cx="440" cy="76" r="4" />  
<text x="80" y="144">12</text><text x="200" y="128">14</text><text x="320" y="80">16</text><text x="440" y="64">18</text>  
</g>  
<line x1="90" y1="258" x2="120" y2="258" stroke="`#2f81f7`" stroke-width="3" />  
<text x="128" y="262" fill="currentColor" font-size="13">Reported</text>  
<line x1="260" y1="258" x2="290" y2="258" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<text x="298" y="262" fill="currentColor" font-size="13">Underlying business</text>  
</svg>

Both lines total **60** over four years. The reserve moved profit between years but created none.

Using reserves or other judgments to make reported profit swing less than the business does is **profit smoothing**. A reserve filled in good years and drawn on in weak ones is nicknamed a **cookie jar**.

> [!question] Faded Example: Year 5  
> Revenue falls to 90. Reported operating profit is 9. The reserve opens at 4.0, adds 4.5, uses 4.5 and closes at 1.0.
>
> Find (a) the release, (b) profit without it, and (c) why reported profit can no longer stay smooth.

> [!check]- Answer & Why  
> **(a)** $4.0 + 4.5 - 4.5 - R = 1.0$, so $R = 3.0$.
>
> **(b)** $9 - 3 = 6$, which agrees with $0.40 \times 90 - 30 = 6$.
>
> **(c)** Only 1.0 remains. A release is limited by what is in the reserve, and even this remainder may be needed for real repairs. Reported profit has already dropped from 18 to 9.

#### The abstract rule

$$
\text{Closing} = \text{Opening} + \text{Added} - \text{Used} - \text{Released}
$$

$$
\text{Profit at a steady rate} = \text{Reported} + \text{Added} - \text{Normal charge} - \text{Released}
$$

Here, **normal charge** means revenue times a rate supported by the company's actual claims history.

### First-Principles Mechanism & Misconceptions

#### How a release travels through three statements

Take Kestrel's Year 3 release of 6:

| Statement | Effect |
| --- | --- |
| Income statement | Expense is 6 lower, so profit is 6 higher |
| Balance sheet | Reserve liability falls 6; retained earnings (inside equity) rise 6 |
| Cash flow statement | Starts with profit that includes +6, then subtracts the 6 fall in the reserve |
| **Cash** | **No change** |

The balance sheet still balances, because one claim on the assets simply moved from liabilities to equity.

If warranty is the only gap between profit and cash, operating cash flow is 14, 22, 10 and 14. Reported profit is 12, 14, 16 and 18. **Net profit and cash generation are different measures**, and here the cash line follows the business more closely.

#### Misconception 1: smooth profit means low risk

**Predict:** Is a company reporting 12, 14, 16, 18 safer than one reporting 14, 22, 10, 14?

**Refute:** These are the same Kestrel. In Year 2, contribution is 52 and operating profit is 22, so operating leverage is $52 / 22 \approx 2.36$. A 23% revenue fall therefore cuts profit by about 55%.

**Repair:** Smoothness describes the reported line. Risk comes from the business: how demand moves and how much cost is fixed.

#### The big bath

Now reverse the timing. In a year that already looks bad, management records a far larger loss than needed. This is a **big-bath write-off**. The reasoning is that one terrible year may be forgiven, and later years will look like a recovery.

Harbor Home holds inventory costing 20 that it will sell next year for 30. Suppose an honest write-down is 3, but management writes down 12.

|  | Honest | Big bath |
| --- | --- | --- |
| This year: write-down expense | (3) | (12) |
| Inventory left on balance sheet | 17 | 8 |
| Next year: revenue | 30 | 30 |
| Next year: cost of goods sold | (17) | (8) |
| Next year: gross profit | **13** | **22** |
| Next year: gross margin | 43% | 73% |
| Two-year total | **10** | **10** |

Neither write-down moves cash. Customers pay 30 in both versions.

#### Misconception 2: a one-time write-off stays in one year

**Predict:** The write-off happens once. Can next year's profit be clean?

**Refute:** Harbor's next-year profit is 9 higher solely because the inventory carries a lower cost.

**Repair:** Follow the written-down asset forward. For inventory, the benefit arrives when it is sold. For equipment, it arrives as smaller depreciation expense in later years.

#### Misconception 3: GAAP statements cannot be managed

**Predict:** The company follows accounting standards. Does that settle whether the trend is honest?

**Refute:** A reserve is an estimate, often with a range of defensible values. Choosing the high end in good years and the low end in weak years can shape a trend while each number looks reasonable alone.

**Repair:** Read the pattern across years. Deliberately padding reserves to release later is **not** permitted by GAAP or IFRS, but intent can be hard to prove.

In a real case, the US Securities and Exchange Commission alleged in 2001 that Sunbeam had built improper reserves in 1996 and reversed them into 1997 profit.

**Boundary:** A release alone does not prove manipulation. An honest estimate can turn out too high and should then be corrected. The roll-forward shows **what moved**, not **why someone moved it**.

### Contrasting Cases

#### Case A: growth covering a weaker business

Northbeam, a software company, reports strong revenue growth. Its allowance covers customer bills it expects never to collect.

|  | Last year | This year |
| --- | --- | --- |
| Revenue | 20.0 | 28.0 |
| Reported operating profit | 1.0 | 2.0 |
| Year-end receivables, before allowance | 10.0 | 14.0 |
| Allowance: opening | 1.4 | 1.5 |
| + Added | 1.0 | 1.0 |
| − Written off (used) | (0.9) | (0.9) |
| − Released | 0 | (0.9) |
| Allowance: closing | 1.5 | 0.7 |
| Allowance as % of receivables | 15% | 5% |

At last year's charge rate of 5% of revenue, this year's charge would be 1.4:

$$
2.0 + 1.0 - 1.4 - 0.9 = 0.7
$$

Revenue grew 40%, but steady-rate profit **fell** from 1.0 to 0.7. **Revenue growth does not validate unit economics**: each revenue dollar now leaves 2.5 cents of operating profit instead of 5.

#### Non-example B: a reserve that grows with sales

| Tarn Tools warranty | Last year | This year |
| --- | --- | --- |
| Revenue | 50 | 65 |
| Opening | 1.8 | 2.0 |
| + Added | 2.0 | 2.6 |
| − Used | (1.8) | (2.2) |
| Closing | 2.0 | 2.4 |
| Added as % of revenue | 4% | 4% |

The reserve rises in a strong year, but the charge rate is unchanged and nothing is released. More products under warranty call for a larger reserve. **A bigger balance alone is not a cookie jar.**

#### Side by side

| Pattern | What you see | Effect on later profit |
| --- | --- | --- |
| Cookie jar | Charge rate high in good years, releases in weak ones | Weak years are lifted |
| Big bath | Oversized write-down in a bad year | Later costs are lower |
| Ordinary growth | Charges and claims move roughly with sales | No evident shift |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a reserve release raises profit but not cash. Trace all three statements.

> [!check]- Answer & Why  
> The release reduces an expense, so profit rises. On the balance sheet, the reserve liability falls and retained earnings rise. In the indirect method, the higher profit is offset by subtracting the fall in the reserve. Cash is unchanged because nobody paid or received anything.

> [!question] 2. Discrimination  
> Classify each as cookie-jar filling, big bath, or not enough evidence of either.
>
> - **X:** In a record year, the charge jumps from 3% to 8% of sales while claims stay unchanged.
> - **Y:** In a loss year, new managers write inventory far below what expected selling prices justify.
> - **Z:** After a redesign, claims fall from 5% to 2% of sales and part of the reserve is released.

> [!check]- Answer & Why  
> **X: cookie-jar filling pattern.** The expense rises without a matching change in claims.
>
> **Y: big bath.** The excess write-down will lower cost of goods sold when the items are sold.
>
> **Z: not enough evidence of either.** The release matches an observed change in claims. It still adds to current profit, so separate it when judging the trend.

> [!question] 3. Transfer: a company you have not seen  
> Marlow Furniture has a contribution margin ratio of 30% and fixed costs of 40 in both years. Its reserve covers expected product returns.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 200 | 170 |
| Reported operating profit | 20 | 21 |
| Returns reserve: opening | 16 | 16 |
| + Added | 8 | 6.8 |
| − Used | (8) | (6.8) |
| − Released | 0 | (10) |
| Closing | 16 | 6 |
>
> Diagnose Year 2. Give underlying profit, expected operating cash flow if this reserve is the only profit-to-cash gap, and whether the release can be repeated.

> [!check]- Answer & Why  
> **Underlying profit:** $21 - 10 = 11$, matching $0.30 \times 170 - 40 = 11$. Profit really fell from 20 to 11, or 45%, on a 15% revenue fall. This is operating leverage.
>
> **Operating cash flow:** $21 - 10 = 11$. The release is profit without cash.
>
> **Repeatability:** A release of 10 cannot recur from a balance of 6. The reported 5% profit rise is a poor guide to next year.
>
> The pattern is consistent with smoothing but does not establish intent.

> [!question] 4. Transfer: depreciation after a bath  
> In a loss year, a company writes equipment down from 40 to 28. It has four years of life left, no resale value at the end, and equal depreciation each year. What changes in those four years?

> [!check]- Answer & Why  
> Annual depreciation falls from $40/4 = 10$ to $28/4 = 7$. Operating profit is 3 higher each year, or 12 in total, which equals the earlier write-down. Cash does not improve, because depreciation is non-cash. If the 12 was excessive, later "recovery" includes a benefit manufactured by the bath.

> [!question] 5. Spiral link: the running tally  
> A reserve opens at 5, adds 3, uses 4 and closes at 1. How much was released? Why might two accountants estimate different charges for the same year?

> [!check]- Answer & Why  
> $5 + 3 - 4 - R = 1$, so $R = 3$. The closing balance alone would not tell you this: you need to separate **used** from **released**.
>
> The two accountants are estimating costs that have not happened yet. Reasonable judgment can differ. Choosing estimates to hit a desired profit is a different act from estimating the cost.

### Retention Anchors

**Primitives**

- **Reserve release:** reversing part of a reserve into profit.
- **Big-bath write-off:** an oversized loss now that lowers later expense.
- **Profit smoothing:** shifting reported profit so it swings less than the business.

**Causal edges**

- Extra charge in a good year → larger reserve → possible release later.
- Release → profit up, liability down, **no cash**.
- Excess write-down → lower asset value → higher later profit.
- Fixed costs plus falling revenue → sharper profit fall. If reported profit rises instead, find out why.

**Refuted**

- Smooth profit does not prove low risk.
- A one-time write-off can affect later years.
- Net profit is not cash generation.
- Revenue growth does not prove healthy unit economics.
- Following accounting standards on the surface does not prove an honest trend.

**Reading move:** Roll the reserve forward, compare added with used, isolate releases, then rebuild profit at a steady rate.
