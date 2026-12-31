## Enterprise Value Versus Equity Value

### Advance Organizer

**Goal.** Walk from what a company's *operations* are worth to what *one share* is worth, counting every claim and every spare asset exactly once.

**Two refreshers.** Lenders hold a fixed promised claim and are paid first, while owners get what is left. A stream of future cash is valued by discounting it back to today.

**When to use this.** Use it whenever a valuation ends in a price per share, or a deal quotes a price for a company's shares.

| Term | Plain meaning |
| --- | --- |
| Operations | The activity that earns the cash: ovens, shops, trucks, customers |
| Share count | How many equal slices the ownership is cut into |
| Market value of equity | Share price × share count |
| Spare cash | Cash the business does not need for daily running |
| Prior claim | Money owed to someone who is paid before ordinary shareholders |
| Pension shortfall | Retirement pay already promised to staff but not yet funded |
| Preferred shares | Shares paid ahead of ordinary shares, usually a set amount |
| Lease | A rental contract that commits the company to future payments |
| Subsidiary | A company controlled by another company |

> [!question] Entry Prediction  
> An analyst writes: "Our discounted cash flow (DCF) model values Harbor Lane Bakeries' operations at $900 million. There are 100 million shares, so each is worth $9.00. They trade at $6.00. Buy."
>
> The company also has $400 million of bank loans, a $60 million pension shortfall and some spare cash of $50 million.
>
> Is $9.00 too high or too low? Does "Buy" survive?

> [!check]- Answer & Why  
> **Far too high, and "Buy" does not survive.** The $900 million has to cover lenders and pensioners as well as shareholders. The analyst gave shareholders money that is owed to other people. The corrected figure, worked out below, is under the $6.00 share price.

### Conceptual Why + Worked Example

#### Start with a house

A house is worth $500,000. It carries a $300,000 mortgage, and a cash box holds $20,000 of spare money. The owner's stake is $500 + 20 - 300 = 220$ thousand.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Cutaway house split into a lower zone claimed by the bank and an upper zone owned by the owner, with a separate cash box beside it feeding into the owner's share.](Attachments/ch06_it01_v1.jpg)
*The bank's claim sits inside the value of the house; spare cash sits outside it and adds to what the owner has.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

The **whole house** stands for the company's operations. The **bank's mortgage** is debt. The **spare cash box** is money not needed to run things. The **owner's stake** is equity.

**Where the picture breaks:**

- A company usually has several prior claims, not one mortgage.
- Shareholders normally cannot be made to pay a shortfall out of their own pockets. A home borrower sometimes can.
- A house price comes from selling the whole house. A company's operating value usually has to be estimated or assembled.

#### The three ideas

- **Enterprise value (EV)** is the value of the operations, shared by everyone who financed or has a claim on the business.
- **Equity value** is the part that belongs to ordinary shareholders.
- **The bridge** is the walk from one to the other.

$$
\text{Equity value} = \text{EV} + \text{spare cash and other spare assets} - \text{debt} - \text{other prior claims}
$$

Debt minus spare cash is called **net debt**.

#### Why share price × share count is not the price of the business

Take two identical bakery chains, each with operations worth $900 million. Set aside tax savings from borrowing and the costs of distress.

|  | No-Loan Bakery | Loan Bakery |
| --- | --- | --- |
| Operations (EV) | $900m | $900m |
| Debt | $0 | $400m |
| Value of all shares | $900m | $500m |

Paying $500 million for Loan Bakery's shares does not buy a $900 million business for $500 million. The $400 million loan comes with it. Share price × share count prices only the **owners' slice**.

#### Worked example: repairing the Harbor Lane model

**Step 1: Value the operations.** Next year's free cash flow is $54 million, growing 3% a year forever. The weighted average cost of capital (WACC) is 9%.

$$
\text{EV} = \frac{54}{0.09 - 0.03} = 900
$$

*Why:* this cash flow is measured before any payment to lenders, and WACC blends the returns lenders and owners require. So the result belongs to both groups.

**Step 2: Sort every item.** Ask: "Is this already inside the cash flow forecast?"

| Item | In the bridge? | Why |
| --- | --- | --- |
| Bank loans, $400m | Subtract | Interest and repayments are not in free cash flow |
| Cash of $80m, with $30m needed in shop tills | Add $50m only | The $30m is part of running the business |
| Pension shortfall, $60m after tax savings | Subtract | The forecast covers only pensions earned from now on |
| Unpaid supplier bills, $45m | Leave out | Already counted in working capital |

**Step 3: Walk the bridge.** Figures are in millions of dollars.

```mermaid
flowchart TD
    A["Enterprise value: 900"] -->|"add spare cash 50"| B["Total for all claimants: 950"]
    B -->|"subtract bank loans 400"| C["After lenders: 550"]
    C -->|"subtract pension shortfall 60"| D["Equity value: 490"]
    D -->|"divide by 100 million shares"| E["Value per share: 4.90"]
```

**Step 4: Divide by the share count.** $490 / 100 = 4.90$ dollars per share.

*Why last:* shares are slices of equity only. Dividing EV by the share count hands lenders' money to shareholders.

**Step 5: Compare, then run the bridge backwards.** At $6.00, the shares are worth $600 million in the market. To find the operating value that price assumes, reverse each sign:

$$
\text{Market-implied EV} = 600 + 400 + 60 - 50 = 1{,}010
$$

Now reverse-solve for growth, holding next year's cash flow and WACC fixed:

$$
g = 0.09 - \frac{54}{1010} \approx 3.65\%
$$

Had you treated the $600 million as the price of the whole business, you would get $0.09 - 54/600 = 0\%$. You would conclude that the market expects no growth, when the price actually assumes **more** growth than the analyst's 3%.

The verdict changes from "50% upside" to "about 18% overpriced on these assumptions." The $4.90 is only as reliable as the forecast behind it, however exact it looks.

### Faded Example

> [!question] A toll road concession  
> Ridgeway Road Company holds a concession contract to run a toll road. Figures are in millions of dollars, except the share count, which is in millions of shares.
>
> - Value of remaining toll cash flows (EV): 800
> - Bank debt: 650
> - Spare cash: 40
> - Preferred shares: 90
> - Depot lease, with payments **not** deducted in the forecast, present value: 30
> - Unpaid contractor bills, already in working capital: 25
> - Ordinary shares: 50
>
> The first line is done for you: start at $800$ and add spare cash to get $840$.
>
> 1. Which remaining items do you subtract? ______
> 2. Equity value = ______
> 3. Value per share = ______
> 4. Traffic disappoints and EV falls by 10%. What are the ordinary shares worth now, and who else loses? ______

> [!check]- Answer & Why
>
> 1. **Bank debt (650), the lease (30) and preferred shares (90).** All three are paid before ordinary shareholders and none is in the forecast. The contractor bills are already counted.
> 2. $840 - 650 - 30 - 90 = 70$
> 3. $70 / 50 = 1.40$ dollars. Dividing EV by the share count would have given 16.00 dollars.
> 4. EV becomes 720, plus 40 cash gives 760. Debt and lease take 680, leaving 80 for preferred holders who are owed 90. **Ordinary shares get nothing in this simple bridge, and preferred holders lose 10.**
>
> **Why it matters:** a 10% fall in operating value erased 100% of the ordinary equity. Fixed claims do not shrink when traffic does.

### Boundary Conditions & Failure Modes

#### The "exactly once" test

Each obligation or asset belongs either in the forecast **or** in the bridge, never both and never neither.

| Failure | Effect on equity value |
| --- | --- |
| Deduct interest in the forecast **and** subtract debt | Too low: debt counted twice |
| Deduct lease payments as rent **and** subtract the lease | Too low |
| Include interest earned on cash in the forecast **and** add the cash | Too high |
| Include all of a subsidiary's cash but ignore its outside owners | Too high |
| Forget a spare asset, such as unused land | Too low |

If a company owns 80% of a subsidiary and the forecast includes 100% of its cash, subtract the value of the other owners' 20%.

#### Where the simple bridge needs care

- **Trapped cash.** Cash that lenders require the company to hold, or that would be taxed on the way out, is not worth its full face amount to shareholders.
- **Troubled debt.** Use today's value of debt. For a healthy borrower the amount owed is usually close. For a distressed one the two can differ widely.
- **Negative result.** A share price does not fall below zero. Shares of a distressed company may trade above zero because owners still hold a chance of recovery.
- **Uncertain claims.** A pending lawsuit can be entered as a scenario-weighted amount.
- **Extra shares.** Staff share options or loans convertible into shares can add slices, lowering value per share.
- **Dates.** Take cash and debt from the same date as the valuation. A seasonal cash peak can mislead.
- **Banks and insurers.** Borrowing is part of their operations, so value their equity directly.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Northfield Cold Storage  
> Figures are in millions of dollars, except per-share amounts. The share count is in millions.
>
> - Next year's free cash flow: 40, growing 2% forever
> - WACC: 10%
> - Bank debt: 180
> - Cash: 70, of which 25 is needed for daily running
> - Unused land, saleable for 25 after tax, earning nothing in the forecast
> - Owns 80% of a subsidiary, with 100% of its cash in the forecast. The outside 20% is worth 30.
> - Warehouse rents are deducted in the forecast. The lease balance reported in the accounts is 90.
> - Unpaid supplier bills: 35
> - Shares: 40. Share price: 9.50 dollars.
>
> Find the value per share. Then find the growth rate the share price assumes, holding next year's cash flow and WACC fixed.

> [!check]- Answer & Why  
> **Operations:** $40 / (0.10 - 0.02) = 500$
>
> **Bridge:** $500 + 45 + 25 - 180 - 30 = 360$, so **9.00 dollars per share**.
>
> - Add only spare cash: $70 - 25 = 45$.
> - Add the land, since the forecast gives it no value.
> - Subtract the outside owners, since their cash is inside EV.
> - Leave out the lease (rent is already deducted) and supplier bills (working capital).
>
> **Market-implied EV:** $9.50 \times 40 + 180 + 30 - 45 - 25 = 520$
>
> **Implied growth:** $0.10 - 40/520 \approx 2.31\%$, compared with the 2% forecast.
>
> **Diagnose your slip:** 6.75 means you counted the lease twice. 9.63 means you added all the cash. 8.13 means you counted supplier bills twice. 12.50 means you skipped the bridge.

> [!question] Transfer: the one-dollar rescue  
> A toll tunnel's private operator is failing. The government announces: "We are buying the whole company for just $1, at almost no cost to taxpayers." It also agrees to repay the company's $500 million of debt in full. The company has $20 million of spare cash. The tunnel's operations are worth $350 million, and there are no other claims.
>
> Is the announcement right?

> [!check]- Answer & Why  
> **No.** The $1 buys the shares. The price of the operations is the share price plus the debt taken on, minus the spare cash received:
>
> $$
> 0 + 500 - 20 = 480 \text{ million}
> $$
>
> (The extra $1 is negligible.) The government pays about $480 million for operations worth $350 million, a loss of about $130 million.
>
> The shares really were close to worthless, since $350 + 20 - 500 = -130$. The cost lies in the promise to repay lenders in full, who would otherwise have faced a shortfall. Project risk that seemed to sit with a private company has returned to the public.

### Retention Anchors

**Decision triggers**

- "Value per share" → ask to see the bridge.
- "We bought it for X" → ask whether X is for the shares or the whole business, and what debt and cash came with it.
- "The market expects only this much growth" → check that the reverse-solve started from EV.

**Invariants**

- Operating cash flow before lender payments, discounted at WACC, gives **EV**.
- Every claim and spare asset is counted **exactly once**.
- Borrowing $100 million and keeping it as cash leaves net debt unchanged. Ignoring fees, tax effects and distress costs, it leaves EV and equity value unchanged too.

**Common traps**

- Treating share price × share count as the price of the business.
- Dividing EV by the share count.
- Adding cash the business needs to operate.
- Subtracting supplier bills or rents that the forecast already covers.
