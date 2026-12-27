## Borrowing From Suppliers: Payable Days

### Advance Organizer

**Where you are.** This chapter is about where cash gets stuck. Money owed by customers ties up cash, and so do goods on the shelf. This unit covers the other side: money **you** owe suppliers, which keeps cash in your account for longer.

**What you bring.**

- **Bills not yet paid:** *accounts payable* is a liability for goods or services received but not yet paid for.
- **Inventory days:** inventory divided by one day's cost of goods sold (COGS) tells you roughly how many days goods sit before they are sold.

**The problem this solves.** A company reports a big jump in operating cash flow. You need to tell whether the business improved or whether it simply paid its suppliers later.

> [!question] Entry Prediction  
> A retailer has identical revenue, costs and net profit in Year 1 and Year 2. In Year 1 its payables do not change. In Year 2 its unpaid supplier bills rise from $60m to $100m.
>
> Commit to two answers:
>
> 1. What happens to Year 2 operating cash flow compared with Year 1?
> 2. If payables stay at $100m through Year 3, what happens to operating cash flow then?

> [!check]- Answer & Why
>
> 1. It is **$40m higher**. The goods were received and their cost was recorded, but $40m more of the bills has not been paid, so that cash is still in the company.
> 2. It **falls back** to the Year 1 level. The cash-flow statement records the *change* in payables, and a balance that stays at $100m has a change of zero.

---

### Concrete-to-Abstract Model

#### The case: same profit, twice the cash

Harbor & Pine sells home goods. All figures are in $ millions.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,095 | 1,095 |
| Cost of goods sold | (730) | (730) |
| Gross profit | 365 | 365 |
| Operating expenses (includes 20 depreciation) | (340) | (340) |
| Interest and tax | (10) | (10) |
| **Net profit** | **15** | **15** |

| Cash-flow statement | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 15 | 15 |
| Add back depreciation | 20 | 20 |
| Change in receivables and inventory | 0 | 0 |
| Increase in accounts payable | 0 | **40** |
| **Operating cash flow** | **35** | **75** |
| Capital expenditure | (25) | (25) |
| **Free cash flow** | **10** | **50** |

| Balance sheet at year end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 80 |
| Receivables | 20 | 20 |
| Inventory | 120 | 120 |
| Equipment | 200 | 205 |
| **Total assets** | **370** | **425** |
| Accounts payable | 60 | 100 |
| Debt | 100 | 100 |
| Equity | 210 | 225 |
| **Total liabilities + equity** | **370** | **425** |

Net profit is flat, yet operating cash flow more than doubled. Profit and cash are different measurements, and the whole $40m gap between the two years sits in one line: payables.

#### Turning a balance into days

A $100m balance means little on its own. Is that a lot of unpaid bills for this company? Compare it with one day's worth of cost:

$$
\text{Daily COGS} = \frac{730}{365} = 2 \text{ per day}
$$

**Days payable outstanding (DPO)**, or *payable days*, is the number of days of cost that is still unpaid:

$$
\text{DPO} = \frac{\text{Accounts payable}}{\text{COGS}/365}
$$

- Year 1: $60 / 2 = 30$ days
- Year 2: $100 / 2 = 50$ days

Harbor & Pine now takes about 20 days longer to pay. Taking longer to pay suppliers than before is called **payment stretching**. It can be agreed (the supplier grants longer *payment terms*, meaning more days before a bill is due) or imposed (the company just pays late).

This unit uses year-end payables and a 365-day year. Some analysts average the opening and closing balances, so compare only figures calculated the same way.

#### Why 20 extra days equals $40m

Picture one $2m bill arriving every day.

- **At 30 days:** each day you pay the bill from 30 days ago.
- **Switching to 50 days, including bills already waiting:** for the next 20 days, nothing falls due. You skip $20 \times 2 = 40$ of payments.
- **After those 20 days:** you pay one $2m bill a day again, each one now 50 days old.

The pause happens once. Think of raising the wall of a small dam: water stops flowing over until the level reaches the new height, and then outflow matches inflow again.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Two dam cross-sections. A raised wall holds a deeper pool of unpaid bills; a lowered wall releases the extra water.](Attachments/ch04_it03_v1.jpg)
*A higher wall traps extra water once; lowering it lets that water go.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

In the picture, incoming water is new bills, the pool is accounts payable, the wall height is payable days, and water going over the wall is payments. The analogy breaks in two places. Held cash is not set aside in a pool: the company may already have spent it. Water also cannot object, while suppliers can.

#### The structure and the invariant

```mermaid
flowchart LR
    A["Payable days rise<br/>30 to 50"] --> B["Balance sheet: payables<br/>60 to 100"]
    B --> C["Cash-flow statement:<br/>+40 this year"]
    C --> D["Balance sheet: cash<br/>40 higher than otherwise"]
    B --> E{"Next year"}
    E -->|"stay at 50 days"| F["Change in payables: 0<br/>no new boost"]
    E -->|"return to 30 days"| G["Payables 100 to 60<br/>cash-flow line: (40)"]
```

**Invariant:** the cash effect of payables in a period is closing payables minus opening payables. If daily COGS is unchanged:

$$
\text{Cash effect} = (\text{DPO}_{new} - \text{DPO}_{old}) \times \text{Daily COGS}
$$

A positive result adds cash. A negative result uses cash.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Meridian Market

Meridian reports free cash flow of $60m and says it funds itself. COGS was $1,460m in both years. All figures are in $ millions.

| Item | Last year | This year |
| --- | --- | --- |
| Accounts payable at year end | 160 | 240 |
| Operating cash flow |  | 130 |
| Capital expenditure |  | (70) |

**Step 1: Find one day of cost.** $1{,}460 / 365 = 4$.  
*Why:* this converts a money balance into a length of time.

**Step 2: Compute payable days.** $160/4 = 40$ days, then $240/4 = 60$ days.  
*Why:* it shows the company's payment behaviour changed.

**Step 3: Size the boost.** $(60 - 40) \times 4 = 80$.  
*Why:* 20 more days of unpaid bills, at $4m a day. It matches $240 - 160$.

**Step 4: Remove it.** Operating cash flow becomes $130 - 80 = 50$. Free cash flow becomes $50 - 70 = (20)$.  
*Why:* a one-time source of cash should not be treated as repeatable. Without it, Meridian **fails** the self-funding test.

**Step 5: Predict next year.** Assume everything else repeats.

| Next year's payment behaviour | Operating cash flow | Free cash flow |
| --- | --- | --- |
| Stays at 60 days | 50 | (20) |
| Suppliers force a return to 40 days | $50 - 80 = (30)$ | (100) |

*Why:* holding the new level gives no further boost. Returning to the old level means paying the $80m back out, on top of normal bills.

#### Faded practice: Ledgerly, a software subscription company

Ledgerly announces "40% revenue growth and positive operating cash flow." Its COGS is mainly fees to the company that hosts its software. All figures are in $ millions.

| Item | Last year | This year |
| --- | --- | --- |
| Revenue | 50 | 70 |
| COGS | 29.2 | 36.5 |
| Accounts payable at year end | 2.4 | 9.0 |

| This year's operating cash flow |  |
| --- | --- |
| Net loss | (4.0) |
| Non-cash add-backs | 3.0 |
| Increase in receivables | (4.1) |
| Increase in accounts payable | 6.6 |
| **Operating cash flow** | **1.5** |

**Step 1 (done):** daily COGS was $29.2/365 = 0.08$ and is now $36.5/365 = 0.10$.  
**Step 2 (done):** DPO was $2.4/0.08 = 30$ days and is now $9.0/0.10 = 90$ days.

> [!question] Your steps  
> 3. How much of the cash came from paying **later**, measured at this year's daily cost?  
> 4. What is operating cash flow without it?  
> 5. What happens to cash if the host insists on 30 days again, with daily cost unchanged?

> [!check]- Answer & Why  
> **Step 3:** $(90 - 30) \times 0.10 = 6.0$. These are 60 extra days of unpaid bills.
>
> The payables line shows 6.6, not 6.0. The other 0.6 exists because daily cost grew: $30 \times (0.10 - 0.08) = 0.6$. That part would have appeared without any stretching.
>
> **Step 4:** $1.5 - 6.0 = (4.5)$. The "positive operating cash flow" turns negative.
>
> **Step 5:** payables fall from 9.0 to $30 \times 0.10 = 3.0$, so the payables line is (6.0).
>
> **What this says about growth:** revenue rose 40%, but growth alone does not show that each customer brings in more cash than it costs to serve. If Ledgerly has 10,000 customers, the adjusted figure is about $450 of operating cash going *out* per customer this year.

#### Misconception repair

**"Paying suppliers later is free cash with no risk."** It has possible costs:

- **Lost discounts.** Terms written "2/10, net 30" mean 2% off if paid within 10 days, otherwise the full amount is due in 30. Skipping the discount costs $2 to keep $98 for 20 extra days. That is $2/98 \approx 2.04\%$ for 20 days, or about **37% a year**.
- **Supplier reaction.** A supplier paid late may charge fees, raise prices, hold shipments or demand cash up front.
- **Reversal.** The cash is still owed. A supplier can tighten terms just when the company is short of money.

A longer term that a supplier willingly agrees to is safer than late payment, but it can still carry a higher price or be withdrawn at renewal.

**"One stretch boosts cash every year."** Follow Harbor & Pine forward, holding everything else steady:

|  | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- |
| Payable days | 50 | 50 | 50 |
| Closing payables | 100 | 100 | 100 |
| Payables line in cash flow | 40 | 0 | 0 |
| Operating cash flow | 75 | 35 | 35 |

To get another $40m from the same source, payable days would have to rise **again**, to 70. Suppliers will not wait without limit.

**"The statements follow the accounting rules, so the cash figure must be sound."** Every number above can comply fully with GAAP or IFRS. The rules record what was paid. They do not say the payment pace can last.

**Red flags to check together:**

| Signal | What it may mean |
| --- | --- |
| Operating cash flow jumps while profit does not | The cash came from somewhere other than profit |
| Payables are a large source of that jump | Suppliers supplied the cash |
| Payable days rise sharply | Payment has slowed |

These are reasons to investigate, not proof of wrongdoing. A newly negotiated contract can explain all three.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> In your own words: why does a move from 30 to 50 payable days lift operating cash flow only in the year of the move, even though the company keeps paying at 50 days afterwards?

> [!check]- Answer & Why  
> Cash flow records the **change** in the payables balance. Moving to 50 days raises the balance once, because about 20 days of payments are skipped. After that, one day's bill is added and one day's bill is paid each day, so the balance stays level and its change is zero. The company keeps the earlier benefit but gains nothing new.

> [!question] B. Apply it to two new chains  
> All figures are in $ millions.
>
> **Oakfield:** COGS rose from 365 to 547.5, and year-end payables rose from 45 to 67.5.
>
> **Brindle:** COGS was 365 in both years, and year-end payables rose from 45 to 70. This year's operating cash flow is 45 and capital expenditure is (30).
>
> 1. Which chain stretched its suppliers?
> 2. What is that chain's free cash flow without the boost?
> 3. If its payable days return to the old level next year, with everything else repeating, what is free cash flow then?

> [!check]- Answer & Why
>
> 1. **Brindle.** Oakfield's daily cost went from 1.0 to 1.5, and its DPO was 45 days in both years. Its payables grew because it was buying more, not paying later. Brindle's daily cost stayed at 1.0 while DPO rose from 45 to 70 days.
> 2. The boost is $(70 - 45) \times 1.0 = 25$. Reported free cash flow is $45 - 30 = 15$. Without the boost it is $15 - 25 = (10)$.
> 3. Operating cash flow before any payables change is $45 - 25 = 20$. The return to 45 days uses another 25, giving $(5)$. After capital expenditure, free cash flow is $(35)$.

---

### Retention Anchors

**Core primitives**

- **Accounts payable:** supplier bills still unpaid, a balance at an instant.
- **DPO:** payables divided by daily COGS.
- **Payment stretching:** taking longer to pay than before.

**Causal edges**

- Pay later → payables rise → operating cash flow rises in that period.
- Hold the new pace with steady daily cost → no further boost.
- Pay sooner → payables fall → cash goes out.
- Paying later does not by itself raise profit. Lost discounts or late fees can lower it.

**Boundary conditions**

- Payables also change when daily cost changes, even if DPO does not.
- COGS stands in for purchases. Purchases equal COGS plus the increase in inventory, so when inventory is building, DPO based on COGS can overstate the real wait.
- Payables may include bills unrelated to goods sold, which also inflates DPO. Check the notes to the statements.
- A high DPO is not automatically bad. Ask whether suppliers agreed to it, what it costs and whether it can last.
