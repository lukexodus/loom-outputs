## Working Capital: Cash Parked in Operations

### Advance Organizer

**Goal.** By the end you can take a business case, compute the cash that growth traps in goods and unpaid invoices, and say when that cash comes back.

**Refresher.** From the previous unit, free cash flow (the cash a project really adds or uses in a year) starts from after-tax operating profit (NOPAT), adds back depreciation and subtracts capital expenditure.

**What is still missing.** You saw in *Why Profit Is Not Cash* that profit records a sale when it is made, even if the money arrives later. This unit puts that gap into the cash-flow line.

**When it applies.** Use it whenever a project sells on credit, holds goods, or buys from suppliers on credit.

Throughout, balances are measured at each year end, amounts are in US dollars, and tax is paid in the year the profit is earned.

> [!question] Entry Prediction  
> A wholesaler's business case spends $330,000 on racking and trucks. Sales are then $600,000, $900,000 and $900,000 over three years. The model reports a net present value (NPV) of **+$33,204** at 10%.
>
> The model assumes every sale and purchase is settled in cash at once. In fact, customers pay late and goods sit in a warehouse. Even after supplier credit, 40 cents is tied up for every dollar of annual sales. **All of it comes back** by the end of Year 3.
>
> Does the NPV stay the same, fall but stay positive, or turn negative?

> [!check]- Answer & Why  
> It turns negative, to about **−$13,700**. The money does come back, but it leaves in Years 1 and 2 and returns in Year 3. A dollar returned later is worth less than the dollar you gave up. The model's answer was quoted to the dollar and still had the wrong sign.

### Conceptual Why + Worked Example

#### Three balances at the wholesaler's counter

Picture the business at closing time on 31 December.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![A wholesaler's stockroom and counter with full shelves, a stack of customer IOUs, a spike of unpaid supplier invoices and a nearly empty cash drawer.](Attachments/ch02_it04_v1.jpg)
*Boxes and IOUs hold cash; unpaid supplier bills let the business hold on to some of it.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

| On the picture | Finance name | Plain meaning | Effect on your cash |
| --- | --- | --- | --- |
| Customer IOUs | **Receivables** | Sold, but not yet paid to you | Ties cash up |
| Inventory on shelves | **Inventory** | Bought or made, but not yet sold | Ties cash up |
| Unpaid supplier bills | **Payables** | Received, but not yet paid by you | Holds cash back |

The net amount parked is called **working capital**, written $W$:

$$
W = \text{Receivables} + \text{Inventory} - \text{Payables}
$$

#### Why only the *change* moves cash

Each month you sell for $100 goods that cost $70. You pay for goods at once, and customers pay one month later. In Month 3 sales double. In Month 4 you close.

| Month | Profit | Cash paid out | Cash collected | Net cash | $W$ at month end | Change in $W$ |
| --- | --- | --- | --- | --- | --- | --- |
| 1: start | 30 | 70 | 0 | **−70** | 100 | +100 |
| 2: steady | 30 | 70 | 100 | **+30** | 100 | 0 |
| 3: double | 60 | 140 | 100 | **−40** | 200 | +100 |
| 4: close | 0 | 0 | 200 | **+200** | 0 | −200 |

Read it row by row:

- **Steady month.** IOUs of $100 still exist, but old ones are paid as new ones are written. Cash equals profit.
- **Growth month.** Profit doubles while cash goes negative. Growth in sales does **not** show up immediately as cash.
- **Closing month.** You stop restocking and collect what you are owed. The parked cash comes out.

Over the four months, profit totals 120 and net cash also totals 120. Working capital changed **when** the cash arrived. So it is not a one-off cost that never returns.

Every row obeys one rule, where "change" means the end level minus the start level:

$$
\text{Cash} = \text{Profit} - \text{Change in } W
$$

In a full business case, "profit" becomes the free cash flow you already know how to build:

| Working capital | Cash-flow line |
| --- | --- |
| Rises | Subtract the rise |
| Stays level | Zero |
| Falls | Add the fall |
| Project ends | Add back what is still parked (the **release**) |

```mermaid
flowchart LR
    C["Cash"] -->|"pay supplier, possibly later"| I["Inventory"]
    I -->|"sell on credit"| R["Receivables"]
    R -->|"customer pays"| C
    P["Payables"] -.->|"delays the payment out"| C
```

A bigger business pushes more money round this loop, so more is inside it at any moment. Closing the project drains the loop back into cash.

#### Worked example: repairing the wholesaler's model

**Step 1. Rebuild the flow before working capital ($ thousands).**

*Why:* this is the part the original model had. Cash operating costs are 80% of sales, depreciation is $330k over three years, and tax is 25%.

| Line | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Sales | 0 | 600 | 900 | 900 |
| Cash operating costs | 0 | 480 | 720 | 720 |
| Depreciation | 0 | 110 | 110 | 110 |
| Operating profit | 0 | 10 | 70 | 70 |
| Tax at 25% | 0 | 2.5 | 17.5 | 17.5 |
| NOPAT | 0 | 7.5 | 52.5 | 52.5 |
| Add depreciation | 0 | 110 | 110 | 110 |
| Capital expenditure | −330 | 0 | 0 | 0 |
| **Flow before $W$** | **−330** | **117.5** | **162.5** | **162.5** |

To isolate working capital, this exercise gives the equipment no cash value when the project ends. The next unit treats the end of the asset's life.

**Step 2. Estimate the balances.**

*Why:* balances grow with the business, so tie them to sales. Here receivables are 25% of sales, inventory 25% and payables 10%, for a net 40%. These are **assumptions**, not facts the model discovered.

| Balance | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Receivables | 0 | 150 | 225 | 225 |
| Inventory | 0 | 150 | 225 | 225 |
| Payables | 0 | 60 | 90 | 90 |
| **$W$** | **0** | **240** | **360** | **360** |

**Step 3. Turn levels into cash flows.**

*Why:* a level is a stock of money sitting there. Only movement in or out of it is a flow. Year 3 is flat, so its change is zero. The project then ends, so the 360 is released.

| Line | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Flow before $W$ | −330 | 117.5 | 162.5 | 162.5 |
| Cash effect of change in $W$ | 0 | −240 | −120 | 0 |
| Release at end | 0 | 0 | 0 | +360 |
| **Free cash flow** | **−330** | **−122.5** | **42.5** | **522.5** |

*Check:* −240 − 120 + 360 = 0. Everything parked has come back.

**Step 4. Discount.**

*Why:* that zero total ignores timing. Present values do not.

|  | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Discount factor at 10% | 1 | 0.9091 | 0.8264 | 0.7513 |
| Present value | −330 | −111.4 | 35.1 | 392.6 |

The NPV is about **−13.7**, or −$13,700, against +$33,200 in the broken model. The roughly $46,900 gap is the cost of waiting for money that was fully returned.

**Step 5. Build it so it can be audited.**

*Why:* inputs stay apart from calculations, so anyone can change a share and trace the result. Columns B to E are Years 0 to 3.

```text
Inputs:  B11 = 25%   receivables share of sales
         B12 = 25%   inventory share of sales
         B13 = 10%   payables share of sales

Row 2   Sales                 typed in B2:E2
Row 3   Receivables           C3  = $B$11*C2
Row 4   Inventory             C4  = $B$12*C2
Row 5   Payables              C5  = $B$13*C2
Row 6   Working capital       C6  = C3+C4-C5
Row 7   Cash effect of change B7  = -B6      C7 = -(C6-B6)
Row 8   Release               E8  = E6
Row 9   Flow before W         typed or linked from the profit rows
Row 10  Free cash flow        B10 = B9+B7+B8
```

Copy the Column C formulas across to E, and B10 across to E. The `$` signs keep each share fixed, while `C2`, `B6` and `C6` move with the column.

### Faded Example

A garden-equipment maker spends $200k in Year 0. Its sales jump in Year 2, then drop back in Year 3, when the project ends. Amounts are in $ thousands, using the same row layout as above, with balances typed in.

| Line | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Receivables | 0 | 80 | 120 | 90 |
| Inventory | 0 | 70 | 100 | 60 |
| Payables | 0 | 40 | 60 | 40 |
| Working capital | 0 | 110 | ? | ? |
| Cash effect of change | 0 | −110 | ? | ? |
| Release | 0 | 0 | 0 | ? |
| Flow before $W$ | −200 | 90 | 130 | 110 |
| Free cash flow | −200 | −20 | ? | ? |

> [!question] Complete the model
>
> 1. Fill in every `?`.
> 2. Write the formulas for cells D7, E8 and D10.
> 3. Compute the NPV at 10%.

> [!check]- Answer & Why
>
| Line | Year 2 | Year 3 |
| --- | --- | --- |
| Working capital | 120 + 100 − 60 = **160** | 90 + 60 − 40 = **110** |
| Cash effect | −(160 − 110) = **−50** | −(110 − 160) = **+50** |
| Release | 0 | **+110** |
| Free cash flow | 130 − 50 = **80** | 110 + 50 + 110 = **270** |
>
> **Formulas:** `D7 = -(D6-C6)`, `E8 = E6`, `D10 = D9+D7+D8`.
>
> **NPV:** −200 − 20 × 0.9091 + 80 × 0.8264 + 270 × 0.7513 ≈ **50.8**, or about $50,800.
>
> **Why:** Year 3 has two separate inflows. The fall from 160 to 110 frees 50 as the business shrinks. Closing then frees the remaining 110. The four working-capital entries (−110, −50, +50, +110) total zero.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Customers pay **before** you pay suppliers, as with prepaid subscriptions | $W$ is negative: growth *releases* cash | Keep the same formula. Closing then **uses** cash |
| Some customers never pay, or leftover goods sell cheaply | Full release is too generous | Release only what you expect to recover |
| The business keeps running after the model's last year | A release books money that stays parked | Include no release |
| A new line steals sales from an old one | The new line's balances overstate the extra cash tied up | Compare total $W$ with and without the project |
| Goods pile up mid-year, for example before a holiday season | Year-end balances hide the peak | Model shorter periods and check the funding need |
| The last invoices are collected in Year 4 | Releasing in Year 3 is too early | Place the cash in the year it arrives |

Leave cash in the bank and bank loans out of this $W$. It covers only the operating balances above.

**Precision is not accuracy.** The repaired NPV of about −$13,700 rests on the 40\% share. Change that one input by 5 points of sales and NPV moves by about $5,900. At 45% it is about −$19,500, and at 35\% about −$7,800. Ask where the share came from, such as the firm's past balances or its contract payment terms.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: coffee roaster  
> Amounts are in $ thousands. The roaster spends 150 on equipment in Year 0. The project ends after Year 3, and the equipment brings in nothing in this exercise.
>
| Line | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Receivables | 0 | 40 | 55 | 55 |
| Inventory | 30 | 50 | 65 | 65 |
| Payables | 10 | 30 | 40 | 40 |
| Flow before $W$ | −150 | 70 | 100 | 100 |
>
> 1. Using the same row layout (balances in rows 3 to 5), write the formulas for C6, B7, C7, E8 and C10.
> 2. Find each year's free cash flow and the NPV at 10%.
> 3. How does the NPV change if $10k of the final receivables is never collected? Ignore any tax effect.

> [!check]- Answer & Why  
> **1.** `C6 = C3+C4-C5`, `B7 = -B6`, `C7 = -(C6-B6)`, `E8 = E6`, `C10 = C9+C7+C8`.
>
> **2.**
>
| Line | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| $W$ | 20 | 60 | 80 | 80 |
| Cash effect | −20 | −40 | −20 | 0 |
| Release | 0 | 0 | 0 | +80 |
| Free cash flow | −170 | 30 | 80 | 180 |
>
> NPV ≈ **58.6**, or about $58,600.
>
> Year 0 has a working-capital outflow because beans are bought before the first sale. Year 3 has no change, since balances are flat, but it has the release.
>
> **3.** Year 3 falls to 170. NPV falls by 10 × 0.7513 ≈ 7.5, to about **51.1** ($51,100). A release is a forecast of collection, not a guarantee.

> [!question] Transfer: a hospital PPP  
> In a public-private partnership (PPP), a private operator maintains a hospital under a long-term contract. The health ministry owes it $2.4 million a year. The bid model assumes payment one month after billing. In Year 4 the ministry starts paying six months late, and keeps doing so. The operator's reported revenue and profit do not change.
>
> 1. How much extra cash is trapped?
> 2. If it is all trapped at the end of Year 4 and recovered at the end of Year 9, what does the delay cost in Year 4 value at 10%?
> 3. What should a reviewer check in the contract?

> [!check]- Answer & Why  
> **1.** At one month, receivables are 2.4 / 12 = $0.2 million. At six months they are $1.2 million. An extra **$1.0 million** is trapped.
>
> **2.** $1.0 - 1.0/1.1^5 \approx 0.379$, so about **$379,000**, even though every dollar is eventually paid.
>
> **3.** Check who bears late payment: the payment deadline, interest on overdue amounts, and what the operator may do if the ministry keeps delaying. Check too that the operator has funding to cover the gap, since wages and suppliers cannot wait for the ministry.
>
> **Why this matters:** the profit statement looks unchanged while the operator is in effect lending to the government. The ministry still owes the money, so the obligation has not left the public side just because the service is run privately.

### Retention Anchors

**Decision triggers**

- "Customers pay later", "we need to hold stock" or "supplier terms are changing" mean you need a working-capital line.
- "Fast growth" means you should ask how much cash the growth traps.
- "The project ends" means you should ask what is released, how much and when.

**Invariants**

- A level moves no cash; a **change** does.
- A rise in $W$ is an outflow, and a fall is an inflow.
- If $W$ starts at zero and is fully recovered, the undiscounted working-capital flows total zero. Their present value usually does not.

**Common error traps**

- Subtracting the whole balance every year instead of its change.
- Treating the build-up as lost forever, so omitting the release.
- Booking the release, but for a business that never closes.
- Assuming profit from new sales is already cash.
- Trusting a precise NPV without checking the balance assumptions.
