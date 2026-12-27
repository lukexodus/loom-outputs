## Profit to Cash II: Working-Capital Swings

### Advance Organizer

**Goal.** Take two balance sheets and an income statement, compute **operating cash flow** (cash from running the business), and explain why it differs from profit.

**What you already have**

- **Stripping out non-operating items:** start at net profit, add back non-cash expenses, and move asset-sale gains to investing.
- **Accounts receivable:** revenue earned but not yet collected.
- **Deferred revenue:** cash collected for something not yet delivered.
- **Inventory:** a cost held on the balance sheet until the goods are sold.
- **Accounts payable and accrued expenses:** amounts owed but not yet paid. **Prepaid expenses:** amounts paid before they are used.
- **Rearranging an equation:** moving terms across the equals sign to isolate the one you want.

**When to use this procedure.** Use it whenever customer collections, supplier payments, or stock purchases happen at different times from the revenue and costs they belong to.

> [!question] Entry Prediction  
> A shop reports net profit of 50 this month. Accounts receivable rose by 70 and accounts payable rose by 30. Nothing else changed apart from cash.
>
> A colleague says: "Receivables are assets, so add 70. Payables are costs, so subtract 30. Cash rose by 90."
>
> What do you think cash did, and where does the reasoning fail?

> [!check]- Answer & Why  
> Cash rose by only **10**: $50 - 70 + 30 = 10$.
>
> - The 70 of receivables is revenue already counted in profit but **not collected**, so subtract it.
> - The 30 of payables is money the shop **has not paid yet**, so that cash is still in the bank. Add it.
>
> A payable is not itself a cost. It is a promise to pay later.

---

### Conceptual Why + Worked Example

#### Start with one tent

A shop buys a tent for $60 cash and sells it for $100 on credit.

| Event | Cash | Receivables | Inventory | Profit |
| --- | --- | --- | --- | --- |
| Buy the tent | (60) | 0 | +60 | 0 |
| Sell it on credit | 0 | +100 | (60) | +40 |
| **Total** | **(60)** | **+100** | **0** | **+40** |

The shop is $40 more profitable and $60 poorer in cash. **Net profit is not cash generation.**

Now change one thing: the supplier lets the shop pay later. Cash does not move at all, and accounts payable rises by 60. The profit is still $40. The supplier's credit is why the $60 has not left yet.

#### Why the signs work

**Working capital** is current assets minus current liabilities. For cash-flow work, we use **operating working capital**, which leaves out cash and loans:

$$
\text{Operating working capital} = \text{operating current assets} - \text{operating current liabilities}
$$

Here that means receivables, inventory, and prepaid expenses, minus payables, accrued expenses, and deferred revenue.

Now return to the balance sheet's claim on every asset, and separate cash from the other assets:

$$
\text{Cash} + \text{Other assets} = \text{Liabilities} + \text{Equity}
$$

$$
\text{Cash} = \text{Liabilities} + \text{Equity} - \text{Other assets}
$$

This holds on both dates. Subtract the opening sheet from the closing sheet, writing $\Delta$ for "change in" (closing minus opening):

$$
\Delta\text{Cash} = \Delta\text{Liabilities} + \Delta\text{Equity} - \Delta\text{Other assets}
$$

The minus sign gives the **cash-flow sign rule**. It describes the effect of each line with the other terms held unchanged.

```mermaid
flowchart TD
    A["Assets = Liabilities + Equity"] --> B["Cash = Liabilities + Equity - Other assets"]
    B --> C["Operating asset rises: SUBTRACT"]
    B --> D["Operating asset falls: ADD"]
    B --> E["Operating liability rises: ADD"]
    B --> F["Operating liability falls: SUBTRACT"]
```

In short, **asset changes flip their sign and liability changes keep theirs.** A rising asset does not "help cash" just because assets are valuable.

#### Worked example: a growing retailer

Harbor Outdoor is an invented tent retailer. Amounts are in thousands of dollars. Interest and tax are zero to keep the numbers small, and there are no loans or new money from owners.

**Income statement, Year 2**

| Line | Amount |
| --- | --- |
| Revenue (Year 1 was 800) | 1,000 |
| Cost of goods sold | (600) |
| **Gross profit** | **400** |
| Operating expenses, including depreciation of 50 | (280) |
| **Net profit** | **120** |

Harbor also spent 90 on new equipment (capital expenditure) and paid 20 in dividends.

**Balance sheets at each year-end**

| Line | Year 1 | Year 2 | Change |
| --- | --- | --- | --- |
| Cash | 200 | 70 | (130) |
| Accounts receivable | 80 | 200 | +120 |
| Inventory | 150 | 260 | +110 |
| Prepaid rent | 20 | 30 | +10 |
| Equipment, after depreciation | 300 | 340 | +40 |
| **Total assets** | **750** | **900** |  |
| Accounts payable | 110 | 160 | +50 |
| Accrued wages | 30 | 40 | +10 |
| Deferred revenue (gift cards) | 40 | 30 | (10) |
| Owners' contributed money | 400 | 400 | 0 |
| Retained earnings | 170 | 270 | +100 |
| **Total liabilities and equity** | **750** | **900** |  |

Revenue grew 25% and the company is profitable. Yet cash fell from 200 to 70.

#### The procedure, with reasons

| Step | Cash effect | Why |
| --- | --- | --- |
| 1. Start with net profit | 120 | It is the period's earned result. |
| 2. Add back depreciation | +50 | It reduced profit without using cash this year. |
| 3. Receivables rose 120 | (120) | That much more is waiting to be collected. |
| 4. Inventory rose 110 | (110) | More cost is sitting in unsold goods. |
| 5. Prepaid rent rose 10 | (10) | More was paid ahead of use. |
| 6. Payables rose 50 | +50 | More bills remain unpaid. |
| 7. Accrued wages rose 10 | +10 | More wages are earned by staff but unpaid. |
| 8. Deferred revenue fell 10 | (10) | Goods delivered against old gift cards exceeded new gift-card cash. |
| **Operating cash flow** | **(20)** | Add steps 1 to 8. |

**Shortcut check.** Operating working capital went from $250 - 180 = 70$ to $490 - 230 = 260$, a rise of 190.

$$
\text{Operating cash flow} = \text{Net profit} + \text{Depreciation} - \Delta\text{Operating working capital}
$$

$$
120 + 50 - 190 = -20
$$

This shortcut covers these items only. Other non-cash expenses or gains need the adjustments you learned earlier.

#### Close the three-statement loop

| Link | Calculation |
| --- | --- |
| Profit to retained earnings | $170 + 120 - 20 = 270$ |
| Equipment roll-forward | $300 + 90 - 50 = 340$ |
| Cash roll-forward: opening, operating, investing, financing | $200 - 20 - 90 - 20 = 70$ |

The 70 matches the closing balance sheet. Equipment is excluded from working capital because buying it is an investing activity.

#### Unit economics: what did growth prove?

Harbor sold 10,000 tents at $100 each, up from 8,000.

| Per tent sold | Amount |
| --- | --- |
| Revenue | $100 |
| Cost of goods sold | $60 |
| Net profit | $12 |
| Operating cash flow | ($2) |

**High revenue growth does not, by itself, validate unit economics.** Each tent averaged $12 of profit, while operations used $2 of cash per tent this year. This does not prove the business is bad. It shows that you still need to ask whether receivables will be collected and inventory will sell.

---

### Faded Example

Tidewater Software, also invented, sells software by subscription. Some customers pay in advance and others are billed and pay later. Amounts are in thousands.

**Income statement facts:** net **loss** of 30, including depreciation of 20.

**Other facts:** equipment purchases were 25. There were no dividends, loans, or new money from owners.

| Balance | Opening | Closing |
| --- | --- | --- |
| Cash | 150 | ? |
| Accounts receivable | 260 | 300 |
| Prepaid hosting | 30 | 25 |
| Equipment, after depreciation | 60 | 65 |
| Accounts payable | 25 | 20 |
| Accrued commissions | 40 | 55 |
| Deferred revenue | 150 | 240 |
| Total equity | 285 | 255 |

> [!question] Complete the missing steps
>
| Step | Cash effect |
| --- | --- |
| Net loss | (30) |
| Add back depreciation | +20 |
| Accounts receivable | ? |
| Prepaid hosting | ? |
| Accounts payable | ? |
| Accrued commissions | ? |
| Deferred revenue | ? |
| **Operating cash flow** | **?** |
>
> Then find closing cash and check that the balance sheet balances. With 1,000 subscribers, what are the profit and operating cash flow per subscriber? Does the cash result show that the service is profitable?

> [!check]- Answer & Why
>
| Step | Cash effect | Why |
| --- | --- | --- |
| Accounts receivable | (40) | More billed revenue is uncollected. |
| Prepaid hosting | +5 | Some expense used cash paid earlier. |
| Accounts payable | (5) | The unpaid bill balance shrank. |
| Accrued commissions | +15 | More commission expense is unpaid. |
| Deferred revenue | +90 | Advance cash exceeded the revenue released as service was delivered. |
| **Operating cash flow** | **55** | $-30 + 20 - 40 + 5 - 5 + 15 + 90$ |
>
> **Closing cash:** $150 + 55 - 25 = 180$.
>
> **Balance check:** assets are $180 + 300 + 25 + 65 = 570$. Liabilities and equity are $20 + 55 + 240 + 255 = 570$.
>
> **Per subscriber:** a loss of $30 alongside operating cash flow of +$55.
>
> The cash result does **not** show that the service is profitable. Much of the cash is for service Tidewater still owes, and delivering it may cost money.

---

### Boundary Conditions & Failure Modes

#### When a balance change is not an operating cash effect

| Situation | Why the simple rule can mislead | What to do |
| --- | --- | --- |
| Equipment is bought or sold | It is not working capital. | Put the cash in investing. |
| A bill for new equipment is unpaid | The liability relates to investing. | Leave it out of operating working capital. |
| Another business is acquired | Its receivables and inventory arrive all at once. | Separate the acquired balances from operating changes. |
| Loans or unpaid dividends change | They relate to lenders or owners. | Leave them out of operating working capital. |
| An item is reclassified (moved to another line) | A balance changes without any cash moving. | Read the notes to the statements. |
| A customer's bill is written off against an existing allowance | Receivables after the allowance do not change. | Use that after-allowance balance, and record no new cash effect. |

#### Forensic check: GAAP does not remove judgment

A **forensic red flag** is a pattern that calls for investigation. It is not proof of wrongdoing.

Suppose Harbor's managers lower the bad-debt allowance by 30, expecting more customers to pay.

| Measure | Before | After |
| --- | --- | --- |
| Net profit | 120 | 150 |
| Receivables after allowance | 200 | 230 |
| Operating cash flow | (20) | (20) |

Profit rises by 30, but the extra 30 of receivables is subtracted, so cash is unchanged.

**GAAP or IFRS compliance does not rule out earnings manipulation.** The standards require estimates, and estimates leave room for optimistic judgment. Deliberately biasing one breaks the rules, but statements that claim compliance can still contain that bias. Ask what collection evidence supports the change.

The sign rule also tells you **direction and size**, not quality. Rising receivables may reflect ordinary credit sales, slow collection, or revenue recorded too early.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Coppermill Furniture  
> Amounts are in thousands.
>
> Revenue is 900, cost of goods sold is 540, and operating expenses are 270, including depreciation of 30. There is no interest or tax. Equipment purchases are 40 and dividends are 15. There are no loans or new money from owners.
>
| Balance | Opening | Closing |
| --- | --- | --- |
| Cash | 100 | ? |
| Accounts receivable | 140 | 115 |
| Inventory | 220 | 250 |
| Prepaid expenses | 10 | 18 |
| Equipment, after depreciation | 200 | 210 |
| Accounts payable | 130 | 95 |
| Accrued expenses | 20 | 32 |
| Customer deposits (deferred revenue) | 60 | 85 |
| Total equity | 460 | 535 |
>
> Find net profit, operating cash flow, and closing cash. Then verify the balance sheet.

> [!check]- Answer & Why  
> **Net profit:** $900 - 540 - 270 = 90$.
>
| Item | Cash effect | Why |
| --- | --- | --- |
| Net profit | 90 | Starting point |
| Depreciation | +30 | Non-cash expense |
| Receivables fell | +25 | Collections reduced the balance. |
| Inventory rose | (30) | More cost is held in goods. |
| Prepaids rose | (8) | More was paid ahead. |
| Payables fell | (35) | The unpaid balance was paid down. |
| Accruals rose | +12 | More expense remains unpaid. |
| Deposits rose | +25 | More cash arrived ahead of delivery. |
| **Operating cash flow** | **109** |  |
>
> **Closing cash:** $100 + 109 - 40 - 15 = 154$.
>
> **Balance check:** assets are $154 + 115 + 250 + 18 + 210 = 747$. Liabilities and equity are $95 + 32 + 85 + 535 = 747$.

> [!question] Transfer: diagnose an unseen claim  
> A distributor reports net profit of 200, up from 150. Operating cash flow fell from 160 to 60.
>
> This year, depreciation was 30, receivables rose 130, and payables rose 40. Inventory is the only other item affecting operating cash.
>
> Management says: "Profit rose, and we follow GAAP, so performance clearly improved." The notes show that 40 of this year's profit came from lowering the bad-debt allowance.
>
> 1. How much did inventory change?
> 2. What would profit and operating cash flow have been without the allowance change?
> 3. What do you conclude?

> [!check]- Answer & Why  
> **1. Inventory rose by 80.** Let $x$ be the change in inventory:
>
> $$
> 60 = 200 + 30 - 130 - x + 40
> $$
>
>
>
> $$
> 60 = 140 - x \quad\Rightarrow\quad x = 80
> $$
>
> **2. Profit would have been 160, and operating cash flow would still be 60.** The receivables rise would have been 90 instead of 130:
>
> $$
> 160 + 30 - 90 - 80 + 40 = 60
> $$
>
> **3. The claim is not established.** Of the 50 increase in profit, 40 came from a changed estimate that brought in no cash. Operating cash fell by 100, while receivables and inventory absorbed cash. This justifies asking about collection history, customer credit terms, and whether the goods are selling. It does not prove manipulation.

---

### Retention Anchors

**Decision trigger.** When profit and operating cash flow disagree, compare the opening and closing balance sheets line by line.

**Invariants**

| Operating balance | Rises | Falls |
| --- | --- | --- |
| Asset | Subtract | Add |
| Liability | Add | Subtract |

- **Direction of change:** always closing minus opening.
- **Final check:** opening cash plus operating, investing, and financing cash flows must equal closing cash.

**Error traps**

- "An asset rose, so cash improved." A rising operating asset lowers cash, other things equal.
- "Payables are costs, so subtract them." A rising payable is cash not yet paid, so add the change.
- "Profit is positive, so operations made cash." Harbor earned 120 and its operations used 20.
- "Sales are growing, so each sale works." Growth alone does not show that.
- "It follows GAAP, so profit needs no checking." Examine the estimates behind it.
