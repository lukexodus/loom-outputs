## The Cash Conversion Cycle

### Advance Organizer

**Goal.** Work out how many days a company's cash is tied up in one round of buying, selling and collecting, and predict what happens to that cash when sales fall.

**Prerequisite refreshers.**

- **Days sales outstanding (DSO):** accounts receivable ÷ average daily sales, or how long customers take to pay.
- **Days inventory outstanding (DIO):** inventory ÷ average daily cost of goods sold (COGS), or how long goods sit before sale.
- **Days payable outstanding (DPO):** accounts payable ÷ average daily COGS, or how long you take to pay suppliers.

**When this applies.** Use it for businesses that buy or make goods, sell them, and settle with customers and suppliers at different times. All amounts are in $ thousands, a year is 365 days, and day counts use the ending balance.

> [!question] Entry Prediction  
> Two companies each report a $300 profit. Both expect sales to **fall** by 20%, with customers, stock and suppliers moving at the same speed as before.
>
| Line | Oakline Furniture | Cornerstone Grocers |
| --- | --- | --- |
| Revenue (year) | 7,300 | 14,600 |
| COGS (year) | 4,380 | 10,950 |
| Net profit (year) | 300 | 300 |
| Accounts receivable | 900 | 80 |
| Inventory | 1,080 | 600 |
| Accounts payable | 360 | 1,050 |
>
> As their balances adjust to the lower sales, which company gets cash out of them, and which has to put cash in? Write your guess and one reason.

> [!check]- Answer & Why  
> **Oakline gets cash out. Cornerstone has to put cash in.** Oakline has more money tied up in receivables and inventory than its suppliers are lending it, so shrinking frees some of its own money. Cornerstone is running partly on suppliers' money, so shrinking means giving some back. The identical profit figures tell you nothing about this.

### Conceptual Why + Worked Example

#### Follow one purchase

Oakline buys wood **on credit** on day 0. Four things then happen:

1. It pays the supplier on day DPO.
2. It sells the finished furniture on day DIO.
3. The customer pays DSO days after the sale, on day DIO + DSO.
4. Between paying and collecting, Oakline's own cash (or borrowed cash) is stuck in that purchase.

The stuck stretch starts when you pay and ends when you collect. Its length is the **cash conversion cycle (CCC)**:

$$
\text{CCC} = \text{DIO} + \text{DSO} - \text{DPO}
$$

You add DIO and DSO because they push collection later. You subtract DPO because each day the supplier waits is a day you don't have to fund.

#### Step 1: turn balances into days

First find the daily amounts. Receivables are recorded at selling price, so compare them with daily **revenue**. Inventory and payables are recorded at cost, so compare them with daily **COGS**.

| Measure | Oakline | Cornerstone |
| --- | --- | --- |
| Daily revenue | 7,300 ÷ 365 = 20 | 14,600 ÷ 365 = 40 |
| Daily COGS | 4,380 ÷ 365 = 12 | 10,950 ÷ 365 = 30 |
| DSO | 900 ÷ 20 = 45 | 80 ÷ 40 = 2 |
| DIO | 1,080 ÷ 12 = 90 | 600 ÷ 30 = 20 |
| DPO | 360 ÷ 12 = 30 | 1,050 ÷ 30 = 35 |
| **CCC** | 90 + 45 − 30 = **105** | 20 + 2 − 35 = **−13** |

#### Step 2: put it on a timeline

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 290" width="100%" role="img" aria-label="Timeline of one purchase. Oakline pays on day 30 and collects on day 135, so its cash is out 105 days. Cornerstone collects on day 22 and pays on day 35, so it holds cash for 13 days.">  
 <title>(svg_diagram) One purchase on a timeline</title>  
 <g fill="currentColor" font-size="13" font-family="sans-serif">  
 <text x="20" y="22" font-weight="bold">(svg_diagram) One purchase, drawn to scale</text>  
 <text x="20" y="56" font-weight="bold">Oakline: cash out for 105 days</text>  
 <text x="80" y="86" text-anchor="middle">buy d0</text>  
 <text x="200" y="86" text-anchor="middle">pay d30</text>  
 <text x="440" y="86" text-anchor="middle">sell d90</text>  
 <text x="620" y="86" text-anchor="middle">collect d135</text>  
 <text x="410" y="140" text-anchor="middle">your cash is stuck: day 30 to 135</text>  
 <text x="20" y="182" font-weight="bold">Cornerstone: collects 13 days before paying</text>  
 <text x="80" y="214" text-anchor="middle">buy d0</text>  
 <text x="220" y="214" text-anchor="middle">pay d35</text>  
 <text x="164" y="248" text-anchor="middle">sell d20, collect d22</text>  
 <text x="232" y="274">you hold the cash: day 22 to 35</text>  
 </g>  
 <g stroke="currentColor" stroke-width="2">  
 <line x1="80" y1="100" x2="620" y2="100" />  
 <line x1="80" y1="228" x2="620" y2="228" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="80" cy="100" r="4" />  
 <circle cx="200" cy="100" r="4" />  
 <circle cx="440" cy="100" r="4" />  
 <circle cx="620" cy="100" r="4" />  
 <circle cx="80" cy="228" r="4" />  
 <circle cx="160" cy="228" r="4" />  
 <circle cx="168" cy="228" r="4" />  
 <circle cx="220" cy="228" r="4" />  
 </g>  
 <rect x="200" y="108" width="420" height="14" fill="`#d9534f`" />  
 <rect x="168" y="262" width="52" height="14" fill="`#3c9d5d`" />  
</svg>

A negative CCC means the customer's money arrives **before** the supplier's bill is due.

#### Step 3: see the money, and name the negative case

**Working capital** is current assets minus current liabilities. **Negative working capital** means current liabilities are larger than current assets. In this unit we look at the part created by day-to-day trading:

$$
\text{AR} + \text{Inventory} - \text{AP}
$$

- Oakline: 900 + 1,080 − 360 = **+1,620**. This much money is tied up.
- Cornerstone: 80 + 600 − 1,050 = **−370**. Suppliers are financing all of its stock and receivables, plus 370 more.

A company's total working capital also includes cash and other current items, so check which version someone means.

Do not get these amounts by multiplying CCC by daily sales. The three day counts use different daily bases.

#### Step 4: run the sales-fall test

If day counts hold and sales fall 20%, all three balances end up 20% smaller.

| Balance change (cash effect) | Oakline | Cornerstone |
| --- | --- | --- |
| Receivables fall | +180 | +16 |
| Inventory falls | +216 | +120 |
| Payables fall | (72) | (210) |
| **Net cash from these balances** | **+324** | **(74)** |

This is the cash-flow sign rule from your earlier work on working-capital swings. A falling asset adds cash, and a falling liability uses cash. These lines appear in operating cash flow while the balances adjust.

```mermaid
flowchart TD
    A[Sales fall, day counts unchanged] --> B[AR, inventory and AP all shrink]
    B --> C{AR + inventory - AP}
    C -->|Positive| D[Shrinking releases cash]
    C -->|Negative| E[Shrinking uses cash]
```

The test isolates these three balances. Lower sales can also reduce profit, so a release of cash does not mean the company is better off.

### Faded Example

> [!question] Fill the blanks: Brightcart, an online retailer  
> Revenue 10,950. COGS 7,300. Receivables 150. Inventory 500. Payables 1,200.
>
> 1. Daily revenue = 30. Daily COGS = ____
> 2. DSO = 150 ÷ 30 = 5. DIO = ____. DPO = ____
> 3. CCC = ____
> 4. AR + Inventory − AP = ____
> 5. Sales fall 10% with day counts unchanged. The new figure from line 4 is ____, so cash is (released / used): ____
> 6. Separately, at the original sales level, the supplier now demands payment in 40 days and Brightcart complies. New payables = ____. One-time cash effect = ____

> [!check]- Answer & Why
>
> 1. 7,300 ÷ 365 = **20**.
> 2. DIO = 500 ÷ 20 = **25**. DPO = 1,200 ÷ 20 = **60**.
> 3. 25 + 5 − 60 = **−30 days**. Brightcart collects a month before it pays.
> 4. 150 + 500 − 1,200 = **−550**.
> 5. 135 + 450 − 1,080 = **−495**. The figure rose by 55, so **55 of cash is used**.
> 6. 40 × 20 = **800**. Payables drop by 400, so **400 of cash leaves**. The CCC becomes 25 + 5 − 40 = −10. It is still negative, yet the company needed 400 to get there. A negative cycle depends on terms someone else can change.

### Boundary Conditions & Failure Modes

**"Negative working capital means distress."** Not necessarily. Cornerstone's comes from quick sales, quick collection and ordinary 35-day supplier terms. But the same negative figure can come from a company that cannot pay its bills. To tell them apart, compare DPO with the supplier's agreed terms (the number of days allowed for payment) and check whether it is rising.

**"Negative working capital is a permanent cushion."** It lasts only while sales and terms hold. The sales-fall test and the Brightcart terms change both take cash away.

**Day counts rarely stay still in a downturn.** Unsold goods can pile up (DIO rises) and customers can pay later (DSO rises). Oakline's predicted +324 would then shrink or turn into cash used.

**Customer prepayments are left out of the formula.** A software subscription business may be paid a year early. That sits in deferred revenue, which the CCC ignores even though it strongly affects cash.

**Accounting rules don't make the picture healthy.** Statements that follow GAAP can show strong operating cash flow simply because bills went unpaid. Inventory write-downs also rest on estimates, so a sharp DIO rise with no write-down deserves a question about unsellable stock.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Harbor Tools  
> A manager says, "Our cash conversion cycle is unchanged, and operating cash flow beat profit. Working capital is healthy." Supplier terms are 30 days.
>
| Line | Last year | This year |
| --- | --- | --- |
| Revenue | 5,475 | 5,475 |
| COGS | 3,650 | 3,650 |
| Receivables | 450 | 600 |
| Inventory | 600 | 700 |
| Payables | 300 | 500 |
>
> This year's net profit is 400 and depreciation is 100. There are no other adjustments.
>
> Compute both years' CCC and this year's operating cash flow. Then judge the manager's claim, using a number to support your verdict.

> [!check]- Answer & Why  
> Daily revenue is 15 and daily COGS is 10.
>
| Measure | Last year | This year |
| --- | --- | --- |
| DSO | 30 | 40 |
| DIO | 60 | 70 |
| DPO | 30 | 50 |
| CCC | 60 | 60 |
>
> Operating cash flow = 400 + 100 − 150 (receivables) − 100 (inventory) + 200 (payables) = **450**.
>
> **The claim fails.** Customers pay 10 days slower and goods sit 10 days longer. A 20-day stretch in supplier payments hides both. Payables are now 20 days past terms, about 200 overdue. Without that increase, operating cash flow would be 450 − 200 = **250**, well below profit. Always read the three parts, not only the total.

> [!question] Transfer: LedgerLoop, subscription software  
> Customers pay a year in advance. Revenue grew from 4,000 to 4,400 and net profit is 300. Deferred revenue fell from 2,400 to 1,800. No other balances changed.
>
> 1. What is operating cash flow?
> 2. How much cash did customers pay this year?
> 3. A colleague says, "Revenue is up 10%, so the business is getting stronger, and its negative working capital protects it." What do you say?

> [!check]- Answer & Why
>
> 1. 300 − 600 = **−300**. Deferred revenue is a liability, and a falling liability is subtracted.
> 2. 4,400 − 600 = **3,800**. Of this year's revenue, 600 more was earned from the prepaid balance than new prepayments put back into it.
> 3. Revenue records service **delivered**, some of it paid for last year. The shrinking deferred balance shows that new advance payments are not replacing what is being used up. This could mean weaker new sales or renewals, or a switch to monthly billing, so ask which. The cushion is shrinking despite 10% revenue growth, and growth alone does not show that each sale makes economic sense.

### Retention Anchors

**Invariant.** CCC = DIO + DSO − DPO: the time from paying your supplier to collecting from your customer.

**Decision triggers.**

- CCC is positive: ask what is funding the stuck days.
- CCC is negative: ask whose money you are holding and what would make them take it back.
- Sales are falling: check the sign of AR + Inventory − AP before expecting cash to be released.
- CCC is flat: still compare DSO, DIO and DPO separately.

**Error traps.**

- Dividing inventory or payables by daily revenue instead of daily COGS.
- Treating profit, or even strong operating cash flow, as proof of health.
- Calling every negative figure either distress or safety before finding its cause.
- Forgetting that prepayments sit outside the CCC formula.
