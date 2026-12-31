## From Operating Profit to Free Cash Flow

### Advance Organizer

**Goal.** Starting from a blank spreadsheet, turn a project's operating profit into the cash you will discount, and know why loan payments stay out.

**What you already have:**

- **With or without:** count only the cash that changes because the project goes ahead.
- **Profit is not cash:** depreciation reduces profit without any money leaving, while buying equipment takes money out.
- **Spreadsheet formulas:** keep inputs apart from calculations, and lock a shared input with a reference such as `$B$1`.

**When to use this.** Use it whenever a business case, acquisition or concession bid hands you profit figures and you need a present value.

**The term you are building toward.** **Free cash flow** is the cash a project produces after tax and after spending on long-lived assets, but *before* any payment to lenders or owners.

**Simplification for this unit.** Sales are collected, costs are paid and tax is settled in the same year they arise. All cash moves at year end, except the initial purchase, which happens today (year 0). The next unit relaxes the timing of sales and costs.

> [!question] Entry Prediction  
> A project costs 1,000 today and returns 1,100 in one year. A loan at 10% pays the whole cost, and 10% is also the required return used for discounting. Ignore tax.
>
> An analyst subtracts the 100 of interest and then discounts the remaining 1,000 at 10%. What net present value (value minus price) does the model show, and what should it show?

> [!check]- Answer & Why  
> The model shows $1{,}000 / 1.10 - 1{,}000 = -90.9$. The correct figure is $1{,}100 / 1.10 - 1{,}000 = 0$.
>
> The project produces exactly the 1,100 the lender requires, so it breaks even. Dividing by 1.10 **already charges** the 10% cost of the money. Subtracting interest as well charges it a second time.

### Conceptual Why + Worked Example

#### The idea: two separate jobs

A discounted cash flow (**DCF**) model does two jobs:

1. The **cash flow line** says what the project itself produces.
2. The **discount rate** says what the providers of money require for waiting and bearing risk.

Interest and loan repayments are how that cash gets **shared out** to a lender. They belong to the second job.

```mermaid
flowchart TD
    A["Revenue minus operating costs"] --> B["Subtract depreciation: operating profit"]
    B --> C["Subtract tax on operating profit: NOPAT"]
    C --> D["Add back depreciation: no money left the business"]
    D --> E["Subtract capital expenditure: money did leave"]
    E --> F["Free cash flow"]
    F --> G["Lenders: interest and repayments"]
    F --> H["Owners: what remains"]
    R["Discount rate: return required by lenders and owners"] -. "charges for financing" .-> F
```

#### The three moves

**1. Tax the operating profit.** The result is **net operating profit after tax (NOPAT)**: the profit left from operations, taxed as if there were no debt.

$$
\text{NOPAT} = \text{Operating profit} \times (1 - \text{tax rate})
$$

**2. Add back depreciation.** Operating profit had depreciation subtracted from it, but no money was paid out for that charge. Adding it back undoes the subtraction.

**3. Subtract capital expenditure.** **Capital expenditure (capex)** is money spent on long-lived assets. It counts in full in the year it is paid.

$$
\text{Free cash flow} = \text{NOPAT} + \text{Depreciation} - \text{Capex}
$$

Moves 2 and 3 together replace the accountant's *spread-out* cost of equipment with the *actual dated payment*.

#### Worked example: a cold-storage line

A food company is weighing a new line. All figures are in thousands and are **incremental** (with the line minus without it).

- The line costs 900 today, plus a 60 upgrade at the end of year 2.
- Tax is 25%.
- Lenders and owners together require 10%.
- A 600 loan at 8% would help fund it, repaid at 200 a year.

**Build the grid.** Inputs go on top and calculations below. The tax rate sits in `B1`.

| Row | A: Line | B: Yr 0 | C: Yr 1 | D: Yr 2 | E: Yr 3 |
| --- | --- | --- | --- | --- | --- |
| 4 | Revenue | 0 | 900 | 900 | 900 |
| 5 | Operating costs excluding depreciation | 0 | 400 | 400 | 400 |
| 6 | Depreciation | 0 | 300 | 300 | 360 |
| 7 | Capex | 900 | 0 | 60 | 0 |

Now type these in column B and copy them across:

| Row | Line | Formula | Why |
| --- | --- | --- | --- |
| 9 | Operating profit | `=B4-B5-B6` | Depreciation is a cost for profit and tax |
| 10 | NOPAT | `=B9*(1-$B$1)` | `$B$1` keeps every year on the same tax rate |
| 11 | Add back depreciation | `=B6` | No money left |
| 12 | Less capex | `=-B7` | Money did leave |
| 13 | Free cash flow | `=SUM(B10:B12)` | Cash available to lenders and owners |

There is deliberately **no row for interest and no row for repayment**. The loan details are real, but they do not enter this calculation.

| Result | Yr 0 | Yr 1 | Yr 2 | Yr 3 |
| --- | --- | --- | --- | --- |
| Operating profit | 0 | 200 | 200 | 140 |
| NOPAT | 0 | 150 | 150 | 105 |
| Depreciation added back | 0 | 300 | 300 | 360 |
| Capex subtracted | −900 | 0 | −60 | 0 |
| **Free cash flow** | **−900** | **450** | **390** | **465** |

$$
\text{NPV} = -900 + \frac{450}{1.10} + \frac{390}{1.10^2} + \frac{465}{1.10^3} \approx +180.8
$$

#### The broken version

The project team also subtracted interest (48, 32, 16) and repayments (200 each year). Their flows were 202, 158 and 249, and their NPV was about **−398.7**. A project worth doing now looks disastrous.

The error is a double charge. The 900 purchase is already counted in year 0, so subtracting 600 of repayments counts that part of the purchase again. Subtracting interest then duplicates the work of the discount rate.

**Why discount at 10% and not the loan's 8%?** The lender accepts 8% partly because it is paid ahead of the owners. The owners stand behind it, carry more risk and require more. The 10% covers both groups, so a cheap-looking loan rate is not the whole project's cost of money.

#### Test the add-back

"Depreciation is added back, so it brings in cash." Test this with revenue minus other costs of 500, no capex and a 0% tax rate:

| Depreciation | Operating profit (= NOPAT) | Add back | Free cash flow |
| --- | --- | --- | --- |
| 100 | 400 | 100 | **500** |
| 300 | 200 | 300 | **500** |

Tripling depreciation produces no extra cash. The add-back only cancels an earlier subtraction. When tax is above zero, the depreciation figure can change the tax bill, which a later unit examines. The add-back itself is never a source of money.

### Faded Example

A hospital considers a new laundry plant. Tax is 20% and the required return of lenders and owners is 10%. A 400 loan at 9% is repaid at 200 a year.

| Line | Yr 0 | Yr 1 | Yr 2 |
| --- | --- | --- | --- |
| Revenue | 0 | 700 | 700 |
| Operating costs excluding depreciation | 0 | 350 | 350 |
| Depreciation | 0 | 250 | 290 |
| Capex | 500 | 40 | 0 |
| Interest | 0 | 36 | 18 |
| Operating profit | 0 | **100** | ? |
| NOPAT | 0 | ? | ? |
| Free cash flow | **−500** | ? | ? |

> [!question] Fill the gaps
>
> 1. Complete every cell marked "?".
> 2. Write the free cash flow formula in words.
> 3. Compute the NPV.
> 4. Name the rows you deliberately did not use.

> [!check]- Answer & Why  
> **Year 1:** NOPAT is $100 \times 0.80 = 80$. Free cash flow is $80 + 250 - 40 = 290$.
>
> **Year 2:** Operating profit is $700 - 350 - 290 = 60$. NOPAT is 48. Free cash flow is $48 + 290 - 0 = 338$.
>
> **Formula:** NOPAT plus depreciation minus capex.
>
> **NPV:** $-500 + 290/1.10 + 338/1.21 \approx +43.0$.
>
> **Unused:** interest and the loan repayments. They describe how the cash is paid to the lender, and the 10% already charges for that money. Deducting them would turn a positive NPV sharply negative.

### Boundary Conditions & Failure Modes

| Situation | What can go wrong | What to do |
| --- | --- | --- |
| Operating profit is negative | The formula gives a tax *reduction* automatically | Accept it only if the company has other taxable profit that the loss can reduce, or tax rules allow it to be used later |
| Cash arrives in a different year from the sale | The three-line formula misstates the timing | Flag it; the next unit adds the adjustment |
| The company's actual tax bill is lower because interest is deductible | Mixing that benefit into this line blurs operations with financing | Keep tax here as if there were no debt; financing effects are handled separately later |
| A model shows only the owners' cash, common in project finance | It deducts loan payments but gets discounted at the 10% meant for everyone | Recognise it as a different calculation: it must also show loan money coming in and use the owners' required return |
| Capex stays near zero while old equipment wears out | Cash flow looks rich because replacement is missing | Ask what spending keeps the operation running |
| NPV is reported to one decimal place | Neat formulas can sit on weak forecasts | Test the load-bearing assumptions |

A correct free cash flow also does not settle **who absorbs a shortfall**. In a public-private partnership (**PPP**), where a private firm builds or runs a public service under contract, government may still end up rescuing the project. Signing the contract does not remove that exposure.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. From a blank grid  
> A clinic evaluates a scanner. Figures are in thousands.
>
> - Purchase today: 1,200. Upgrade at the end of year 2: 100.
> - Revenue in years 1 to 3: 1,000, 1,100, 1,100.
> - Operating costs excluding depreciation: 450, 500, 500.
> - Depreciation: 400, 400, 500.
> - Tax: 30%. Required return of lenders and owners: 10%.
> - A feasibility study costing 80 was paid last month.
> - An 800 loan would help fund the scanner, with year 1 interest of 56.
>
> Write the year 1 spreadsheet formulas with your own cell layout. Then find all free cash flows and the NPV.

> [!check]- Answer & Why  
> **Formulas**, with the tax rate in `B1`, revenue, costs, depreciation and capex in rows 4 to 7, and year 1 in column C:
>
> - Operating profit: `=C4-C5-C6`
> - NOPAT: `=C9*(1-$B$1)`
> - Free cash flow: `=C10+C6-C7`
>
> Your layout may differ. What matters is that the tax rate is a locked input and no interest cell is referenced.
>
|  | Yr 0 | Yr 1 | Yr 2 | Yr 3 |
| --- | --- | --- | --- | --- |
| NOPAT | 0 | 105 | 140 | 70 |
| Free cash flow | −1,200 | 505 | 440 | 570 |
>
> $\text{NPV} \approx +51.0$.
>
> The study is a **sunk cost**: it is paid whether or not you buy. The loan and its interest are financing, which the 10% already charges for.

> [!question] B. Transfer: buying a toll-road concession  
> You are offered the last 3 years of a toll-road concession for 1,000. The road then returns to government with no payment to you.
>
|  | Yr 1 | Yr 2 | Yr 3 |
| --- | --- | --- | --- |
| Operating profit | 200 | 200 | 20 |
| Depreciation | 250 | 250 | 430 |
| Required resurfacing spend | 0 | 180 | 0 |
>
> Tax is 25% and the required return is 10%. The seller's deck defines cash flow as "operating profit plus depreciation", gets 450 a year, and reports an NPV of about +119.
>
> 1. What is wrong, and what is the NPV?
> 2. Your finance director says, "Borrow 700 at 6% and the deal works." Respond.

> [!check]- Answer & Why  
> **1.** The seller left out **tax** and the **resurfacing capex**.
>
|  | Yr 1 | Yr 2 | Yr 3 |
| --- | --- | --- | --- |
| NOPAT | 150 | 150 | 15 |
| Plus depreciation | 250 | 250 | 430 |
| Less capex | 0 | −180 | 0 |
| Free cash flow | **400** | **220** | **445** |
>
> The present value is about 879.8, so the NPV is about **−120.2**. Paying 1,000 would destroy value. Adding back depreciation was correct, but stopping there was not.
>
> **2.** The loan changes who receives the cash, not what the road produces, so free cash flow is unchanged. The 6% is the lender's rate only. Borrowing also leaves the owners with a riskier leftover claim. To argue that financing changes the value, the director needs a full analysis of the required return and tax effects, not a swap of 10% for 6%.

### Retention Anchors

**Two lines to write from memory:**

$$
\text{NOPAT} = \text{Operating profit} \times (1 - t)
$$

$$
\text{FCF} = \text{NOPAT} + \text{Depreciation} - \text{Capex}
$$

Here $t$ is the tax rate and FCF is free cash flow.

| Trigger: when you see... | Do this |
| --- | --- |
| Interest or repayments inside a project's cash flow | Ask whose cash this is; if it is for lenders and owners together, remove them |
| "Depreciation generates cash" | Recall the table: the add-back only reverses a subtraction |
| "Operating profit plus depreciation" presented as cash | Look for the missing tax and capex |
| A cheap loan offered as the fix | Check that the operating cash has not changed, and do not discount at the loan rate by default |

**Invariant:** for the same operations and the same tax treatment described here, changing who lends the money leaves free cash flow unchanged.
