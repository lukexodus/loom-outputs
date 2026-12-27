## Adjusted Profits and Recurring One-Offs

**[Inference] This label covers the whole unit.** The companies are invented and their figures are made up for teaching. Verdicts on whether a cost is real or likely to recur are judgments drawn from those figures. Outside rules are cited.

### Advance Organizer

You have seen that profit involves judgment. Here the judgment moves outside the financial statements, to the headline number that management chooses to promote.

You need three earlier ideas:

- **Rising profit, flat cash:** profit and cash can separate because of timing and judgment.
- **Profit to cash:** the cash flow statement starts with net profit, reverses non-cash items and moves asset-sale gains to investing.
- **The delivery van:** cash leaves when a van is bought, and depreciation spreads that cost over the years the van is used.

**The problem:** a company reports a small profit but announces a large "adjusted" one. You need to work out what was removed, and whether you agree.

An **add-back** is an amount added back to profit, as if that cost had not happened.

> [!question] Entry Prediction  
> Harbor Lane, a coffee chain, reports **net profit of 10** (all amounts in millions of dollars). Its announcement leads with **"adjusted profit" of 98**, which leaves out interest, tax, depreciation, stock-based pay, store-closure costs and new-store opening costs.
>
> Predict: will cash from operations be close to 98 or far below it? Why?

> [!check]- Answer & Why  
> It is far below, at **40**. Several excluded costs, such as closing and opening stores, were paid in cash. Leaving a cost out of a headline does not bring the money back. After buying equipment, the company is **12 short**.

### Concrete-to-Abstract Model

#### Start small

A bakery earns 1,000 dollars this month. The owner says, "Really it was 1,600, because the 600 oven repair was a one-off."

If this is the oven's first failure in many years, she has a point. If something breaks every few months, repairs are part of running a bakery, and 1,600 overstates what the business can repeat.

#### The same move in three statements

**Harbor Lane income statement, Year 3**

| Line | Amount |
| --- | --- |
| Revenue | 500 |
| Cost of goods sold | (200) |
| **Gross profit** | **300** |
| Store wages, rent and other running costs | (210) |
| Stock-based pay | (15) |
| Depreciation and amortization | (30) |
| Store-closure ("restructuring") costs | (12) |
| New-store opening costs | (18) |
| Gain on sale of a building | 8 |
| **Operating profit** | **23** |
| Interest | (10) |
| Income tax (the government's share of profit) | (3) |
| **Net profit** | **10** |

**Cash flow statement, Year 3**

| Line | Amount |
| --- | --- |
| Net profit | 10 |
| Add back depreciation and amortization | 30 |
| Add back stock-based pay | 15 |
| Remove building gain (belongs in investing) | (8) |
| Inventory increase | (9) |
| Accounts payable increase | 2 |
| **Operating cash flow** | **40** |
| Equipment and store purchases (capital expenditure) | (52) |
| Cash from building sale | 20 |
| **Investing cash flow** | **(32)** |
| New borrowing (financing cash flow) | 6 |
| **Change in cash** | **14** |

**Balance sheet links**

| Balance | Roll-forward |
| --- | --- |
| Cash | 25 + 14 = 39 |
| Retained earnings | 80 + 10 profit = 90 |
| Buildings and equipment | 300 + 52 bought − 30 depreciation − 12 book value sold = 310 |

Cash rose by 14, yet free cash flow (operating cash flow minus capital expenditure) was 40 − 52 = **−12**. The building sale and new borrowing filled the hole.

#### Name what you just saw

A **non-GAAP measure** is a performance or cash figure that departs from the accounting standards by leaving out or putting in amounts that the closest standard figure treats differently. GAAP is the US rulebook. This unit uses "non-GAAP" for the same move anywhere. [sec](https://www.sec.gov/corpfin/non-gaap-financial-measures)

**EBITDA** means Earnings Before Interest, Taxes, Depreciation and Amortization. You start with net profit and add those four items back:

$$
\text{EBITDA} = 10 + 10 + 3 + 30 = 53
$$

**Adjusted EBITDA** goes further, removing whatever else management chooses to remove:

$$
\text{Adjusted EBITDA} = 53 + 15 + 12 + 18 = 98
$$

A **recurring "one-time" charge** is a cost presented as exceptional that keeps coming back. Harbor Lane shows the pattern:

| Item | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Store-closure costs | 10 | 14 | 12 |
| New-store opening costs | 14 | 16 | 18 |
| Stock-based pay | 11 | 13 | 15 |
| Gain on building sales | 0 | 0 | 8 |

#### The invariant

Every adjusted figure can be walked back to reported profit, one named line at a time. Test each line with two questions.

```mermaid
flowchart TD
    A["Take one add-back"] --> B{"Is something of value used up?"}
    B -- "No" --> C["Accept the add-back"]
    B -- "Yes" --> D{"Likely to happen again?"}
    D -- "Yes" --> E["Reject it: keep the cost in"]
    D -- "No" --> F["Accept it and record why"]
    G["Then look for one-off gains left in"] --> H["Remove them"]
```

"Something of value" includes cash, wear on equipment, and a slice of ownership given to employees.

> [!question] Checkpoint  
> A manager says, "Add back depreciation. No cash left the company for it this year." Is the statement true, and does it settle the question?

> [!check]- Answer & Why  
> The statement can be true and still not settle it. The cash left earlier, when the asset was bought. The van wears out and will need replacing, so the cost is real and likely to recur.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Harbor Lane

**Step 1: Start with the company's figure and undo each choice.** This shows exactly what creates the gap.

| [Inference] Walk back | Running figure | Reason |
| --- | --- | --- |
| Company's adjusted EBITDA | 98 | Starting claim |
| Reject opening costs (18) | 80 | Paid in cash, present all three years, and part of its growth plan |
| Reject closure costs (12) | 68 | Paid in cash and present all three years |
| Reject stock-based pay (15) | 53 | Payment to staff in ownership, every year |
| Reject depreciation and amortization (30) | 23 | Assets get used up and need replacing |
| Reject interest (10) | 13 | Lenders must be paid while the debt exists |
| Reject tax (3) | 10 | Owners do not keep the government's share |

You are back at reported net profit.

**Step 2: Check for gains.** The company excluded unusual-sounding costs but kept the unusual gain.

[Inference] With no building gains in Years 1 or 2, remove the 8. Ignoring any tax effect to keep this simple:

$$
\text{Reader's repeatable profit} = 10 - 8 = 2
$$

The announcement said 98. The test leaves **2**.

**Step 3: Check the cash separately.** A cleaned-up profit is still not cash. Assume the closure, opening, interest and tax amounts were all paid this year.

| Bridge | Amount |
| --- | --- |
| Adjusted EBITDA | 98 |
| Closure and opening costs paid | (30) |
| Interest and tax paid | (13) |
| More cash tied up in working capital | (7) |
| Building gain (its cash is in investing) | (8) |
| **Operating cash flow** | **40** |
| Capital expenditure | (52) |
| **Free cash flow** | **(12)** |

#### Faded example: a subscription software company

Ledgerly sells software by subscription. Revenue grew from 60 to 90, or 50%. It reports a **net loss of (20)** and announces **adjusted EBITDA of +24**.

| Company's build | Amount | History |
| --- | --- | --- |
| Net loss | (20) |  |
| Interest | 2 | Has ongoing debt |
| Tax | 0 |  |
| Depreciation and amortization | 6 | Every year |
| Stock-based pay | 25 | 18, then 21, then 25 |
| "One-time" reorganization, paid in cash | 7 | 5, then 6, then 7 |
| Lawsuit settlement | 4 | First ever; the case is closed |
| **Adjusted EBITDA** | **24** |  |

> [!question] Your turn  
> Judge each of the six adjustments. Then compute the reader's repeatable profit. There are no one-off gains.

> [!check]- Answer & Why  
> [Inference] Reject interest, depreciation, stock-based pay and reorganization. Each uses up value and is likely to return. Tax is zero, so it changes nothing.
>
> [Inference] Accept the lawsuit add-back. The cost was real, but the facts give reason to treat it as non-recurring.
>
> $$
> -20 + 4 = -16
> $$
>
> The "profit" of 24 is a repeatable **loss of 16**. The 50% growth does not change this. Growth says sales are larger, not that each customer earns back what it costs to win and serve them.

#### Repair 1: "Adjusted EBITDA is a good stand-in for cash flow"

It is not. EBITDA leaves out working-capital changes and capital expenditure. It is also calculated before interest and tax, which take cash when paid. Adjustments can remove still more cash costs. At Harbor Lane, the headline was 98, operating cash flow was 40 and free cash flow was −12.

The gap can run the other way too. Customers paying in advance can push cash above EBITDA. Read the cash flow statement itself.

The add-backs there may look similar, but they answer a different question. Cash flow add-backs ask, "Did cash move?" Adjusted-profit add-backs reflect what management asks you to set aside.

#### Repair 2: "A cost excluded from adjusted profit is not a real cost"

Exclusion changes the presentation, not the event. Stock-based pay shows this clearly. Suppose you own 10 of 100 shares, or 10%. The company gives employees 25 new shares. You now own 10 of 125, or **8%**. No cash moved, but you gave up part of your claim.

#### Compliant is not the same as honest

Accurate GAAP statements can sit beside a flattering headline. The US Securities and Exchange Commission (SEC), which regulates US securities markets, has published guidance on this:

- Leaving out normal, recurring, cash operating expenses that the business needs is an example of a measure that could mislead. The SEC staff treat expenses that recur, even irregularly, as recurring. [sec](https://www.sec.gov/corpfin/non-gaap-financial-measures)
- In filings, a company may not call an item non-recurring if it is reasonably likely to recur within two years, or a similar one appeared in the prior two. [sec](https://www.sec.gov/corpfin/non-gaap-financial-measures)
- The catch is that this limits the **description**. A company may still adjust for the item, subject to other rules. [sec](https://www.sec.gov/corpfin/non-gaap-financial-measures)
- Even detailed explanation may not stop a measure from being materially misleading, meaning misleading enough to matter to investors. [sec](https://www.sec.gov/corpfin/non-gaap-financial-measures)

So a tidy table showing every add-back helps you check the figure. It does not make you agree with it.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A.** In two or three sentences, explain why an expense can involve no cash this year and still be a real cost.
>
> **B.** QuickCrate delivers meal kits. It reports net profit of 4, with interest 3, tax 1, and depreciation and amortization 8. It announces **adjusted EBITDA of 39** after also adding back:
>
| Item | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| New-customer discounts | 10 | 11 | 12 |
| "One-time" spoiled-food write-downs | 4 | 5 | 6 |
| Cleanup after its first-ever warehouse fire | 0 | 0 | 5 |
>
> Year 3 profit also includes a gain of 3 from a fire insurance payment, which the company did not remove. Operating cash flow is 9 and capital expenditure is 14.
>
> Find the reader's repeatable profit, ignoring tax effects. Then say whether 39 describes the company's cash.

> [!check]- Answer & Why  
> **A.** The value may have been paid for earlier, as with equipment being depreciated. It may also be paid in something other than cash, as when employees receive shares and existing owners keep a smaller slice.
>
> **B.** [Inference] Reject the discounts. They reduce what each new customer actually pays, and they appear every year. Removing them would suggest the company could win the same customers at full price.
>
> [Inference] Reject the write-downs. The food was bought and lost, and this has happened three years running, whatever the label says.
>
> [Inference] Accept the fire cleanup, and also remove the related insurance gain. Treat both sides of the unusual event the same way.
>
> Reject the interest, tax, depreciation and amortization add-backs.
>
> $$
> 4 + 5 - 3 = 6
> $$
>
> The reader's figure is **6**, which is *higher* than reported profit. Testing add-backs does not mean rejecting all of them.
>
> The 39 does not describe cash. Operating cash flow is 9, and free cash flow is 9 − 14 = **−5**.

### Retention Anchors

**Core primitives**

- A non-GAAP measure changes what a standard figure counts.
- EBITDA is net profit plus interest, tax, depreciation and amortization.
- A "one-time" label is a claim to test, not evidence.

**Causal edges**

- Excluding a recurring cost raises the adjusted figure without improving the business.
- Cash spent on equipment now becomes depreciation later.
- Paying staff in new shares shrinks existing owners' percentage.
- Keeping one-off gains while removing one-off costs tilts the figure upward.

**Boundary conditions**

- Some add-backs are reasonable, especially a truly isolated event.
- EBITDA can help you look at operations before financing, tax and asset charges. It does not show what owners keep or how much cash is available.
- A reader's repeatable profit is a judgment, not a new official number and not cash flow.
- The SEC points above are US rules and staff guidance. Under international standards, IFRS 18 applies to annual periods beginning on or after 1 January 2027 and requires certain management performance measures to be reconciled to IFRS totals. A reconciliation still leaves the judging to you. [bdo](https://www.bdo.co.uk/en-gb/services/audit-assurance/ifrs/ifrs-18-presentation-and-disclosure-in-financial-statements)

**One line to keep:** walk the headline back to reported profit, then ask of every step, "Is this cost real, and will it return?"
