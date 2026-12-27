## Booked, Not Banked: Revenue Before Cash

### Advance Organizer

**Where you are:** Chapter 2 of 9, Earned Is Not Paid. You can already read an income statement and a balance sheet. This unit shows how one sale moves through them, and through cash, at *different times*.

**The puzzle.** Northside Cleaning cleans shop windows. All companies and figures in this unit are invented for teaching. We also assume no taxes or interest.

| Statement | Line | March |
| --- | --- | --- |
| Income statement | Revenue | $50,000 |
|  | Cleaners' wages | ($30,000) |
|  | **Net profit** | **$20,000** |
| Cash-flow statement | Cash received from customers | $24,000 |
|  | Wages paid in cash | ($30,000) |
|  | **Operating cash flow** | **($6,000)** |

| Balance sheet | March 1 | March 31 |
| --- | --- | --- |
| Cash | $10,000 | $4,000 |
| Owed by customers | $14,000 | $40,000 |
| **Total assets** | **$24,000** | **$44,000** |
| Liabilities | $0 | $0 |
| Equity | $24,000 | $44,000 |

The business made $20,000 of profit, yet its cash *fell* by $6,000. This is one way a profitable business, like the wholesaler from Chapter 1, can run short of cash.

**We need three ideas first, because this unit connects them:**

- The **income statement** reports revenue earned and costs used up over a period.
- The **balance sheet** shows assets, liabilities and equity at one instant.
- **Operating cash flow** is the cash that running the business brought in, minus the cash it paid out.

> [!question] Prerequisite Check  
> A shop owner borrows $1,000 from a lender. Does the shop's profit rise?

> [!check]- Answer & Why  
> No. Cash rises by $1,000 and a liability rises by $1,000. Nothing was earned, because the money must be paid back. Cash coming in and profit are different things.

> [!question] Entry Prediction  
> Northside cleans a shop's windows on **March 20** for $800. The shop promises to pay on **April 20**.
>
> 1. Which month shows the $800 as revenue?
> 2. Which month shows the $800 as cash received?
> 3. On March 31, does Northside own anything because of this job?
>
> Write down your three answers before reading on.

> [!check]- Answer & Why
>
> 1. **March.** The work was done in March, so it was earned in March.
> 2. **April.** That is when the money arrives.
> 3. **Yes.** It owns the right to collect $800, which is an asset.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One job, concretely

Think of a tab at a café: you have had the coffee, the café has not had your money, and the café writes down what you owe.

Two terms name this:

- **Revenue recognition** is the rule for *when* a sale counts as revenue. Here the rule is: **when you deliver what you promised**.
- **Accounts receivable** (often just "receivables") is the money customers owe you for things you have already delivered. It is an asset.

#### Worked Example 1: the $800 job

Northside's owner also runs a small side crew. On March 1 that crew has $2,000 in cash, no receivables and $2,000 of equity. It does the $800 job and pays its cleaner $500 in cash the same day. Nothing else happens in March or April.

**March**

| Step | Question | Answer | Why |
| --- | --- | --- | --- |
| 1 | Was the work delivered? | Revenue $800 | Delivery earns it |
| 2 | What was used up? | Wage expense $500 | The cleaner's work was used on this job |
| 3 | So what is profit? | $300 | $800 − $500 |
| 4 | What cash moved? | ($500) | The cleaner was paid and the customer has not paid |
| 5 | What is still owed to us? | Receivable $800 | We hold the customer's promise |

On March 31, cash is $1,500 and receivables are $800, so assets are $2,300. Equity is also $2,300: the original $2,000 plus $300 of profit that now belongs to the owner's leftover claim.

**April:** the customer pays.

| Item | Change | Why |
| --- | --- | --- |
| Revenue and profit | $0 | No new work was delivered |
| Cash | +$800 | Money arrived |
| Receivables | −$800 | The promise has been kept |
| Total assets and equity | No change | One asset (a promise) turned into another (cash) |

#### Step 2: The same job as a picture

```mermaid
flowchart TD
    A["March 20: work delivered"] --> B["Income statement: revenue +800"]
    A --> C["Balance sheet: receivable +800"]
    C --> D["April 20: customer pays"]
    D --> E["Balance sheet: receivable -800, cash +800"]
    D --> F["Cash-flow statement: operating inflow +800"]
    D --> G["Income statement: no change"]
```

The receivable is the **bridge** between earning and being paid.

#### Step 3: The general rule

| Moment | Income statement | Balance sheet | Cash |
| --- | --- | --- | --- |
| Deliver on credit | Revenue up | Receivables up | No change |
| Collect later | No change | Receivables down, cash up | Operating inflow |

This table covers the sale itself. Costs, such as the wage, have their own effects.

Receivables follow a roll-forward you already know:

$$
\text{Closing receivables} = \text{Opening receivables} + \text{Credit sales} - \text{Collections}
$$

Recording revenue when it is earned, even if cash comes later, is part of what is called **accrual accounting**.

#### Worked Example 2: solving the Northside puzzle

1. **Start:** customers owed $14,000 on March 1.
2. **Add March's credit sales:** all $50,000 of work was sold on credit, so $14,000 + $50,000 = $64,000.
3. **Subtract collections:** customers paid $24,000, so $64,000 − $24,000 = **$40,000** still owed.
4. **Compare with cash:** the $24,000 collected could not cover $30,000 of wages, so operating cash flow was ($6,000).

The profit and the cash shortfall are both real. They answer different questions.

#### Faded Example: your turn

> [!question] Fill the blanks  
> The side crew starts May with $2,300 cash, no receivables and $2,300 equity. In May it delivers a $1,500 job on credit and pays $900 in wages. In June the customer pays. Nothing else happens.
>
> Step 1 is done for you.
>
| Item | May | June |
| --- | --- | --- |
| Revenue | $1,500 | ? |
| Profit | ? | ? |
| Operating cash flow | ? | ? |
| Closing cash | ? | ? |
| Closing receivables | ? | ? |
| Closing equity | ? | ? |

> [!check]- Answer & Why
>
| Item | May | June |
| --- | --- | --- |
| Revenue | $1,500 | $0 |
| Profit | $600 | $0 |
| Operating cash flow | ($900) | $1,500 |
| Closing cash | $1,400 | $2,900 |
| Closing receivables | $1,500 | $0 |
| Closing equity | $2,900 | $2,900 |
>
> May has the delivery, so it has all the revenue. June only swaps a receivable for cash. Across both months, profit ($600) equals operating cash flow (−$900 + $1,500 = $600). Here the gap was one of **timing**.

---

### First-Principles Mechanism & Misconceptions

**Why not wait for the cash?** The income statement asks, "What did the business earn and use up in this period?" If the $800 job waited for payment, March would show a $500 loss and April an $800 profit, even though all the work happened in March.

**Why is a promise an asset?** It gives the business a right to receive cash later.

**Where this rule applies:**

- **Cash sale:** delivery and payment happen together, so no receivable appears.
- **Signed order, work not started:** no revenue yet.
- **Bill sent before the work:** sending a bill does not earn anything by itself.
- **Assumptions here:** each job is delivered all at once, and the customer is able and expected to pay in full.

#### Misconception 1: "Revenue is recorded when the customer pays"

> [!question] Predict  
> Work worth $5,000 is delivered on December 28. Payment arrives January 30. Accounts close December 31. What is December revenue from this job?

> [!check]- Answer & Why  
> **Refute:** it is $5,000, not $0. The delivery happened in December.  
> **Repair:** ask "When was it delivered?" for revenue. Ask "When did money move?" for cash.

#### Misconception 2: "Collecting a receivable creates new revenue"

> [!question] Predict  
> On January 30 that $5,000 arrives. What is January revenue from this job?

> [!check]- Answer & Why  
> **Refute:** it is $0. Counting it again would report $10,000 of revenue for $5,000 of work.  
> **Repair:** collection changes *what you hold* (a promise becomes cash). It does not change *what you earned*.

#### A related trap: "Profit means cash came in"

Northside's March disproves this: $20,000 profit alongside ($6,000) operating cash flow.

---

### Contrasting Cases

#### Which events create revenue?

| Event | Revenue now? | Receivables | Cash |
| --- | --- | --- | --- |
| Deliver, paid on the spot | Yes | No change | Up |
| Deliver, paid later | Yes | Up | No change |
| Collect for earlier work | No | Down | Up |
| **Non-example:** order signed, nothing delivered | No | No change | No change |
| **Non-example:** owner puts in money | No | No change | Up (financing) |

#### Does fast growth prove a good business?

Both firms below grow from 100 jobs in March to 160 jobs in April. Firm G is Northside. Firm H is a rival paid in cash on the spot.

|  | Firm G: March | Firm G: April | Firm H: March | Firm H: April |
| --- | --- | --- | --- | --- |
| Price per job | $500 | $500 | $250 | $250 |
| Wage per job | $300 | $300 | $300 | $300 |
| Revenue | $50,000 | $80,000 | $25,000 | $40,000 |
| Profit | $20,000 | $32,000 | ($5,000) | ($8,000) |

Both show 60% revenue growth.

- **Firm H** loses $50 on every job. More jobs mean a bigger loss. Revenue growth alone says nothing about whether each job makes money.
- **Firm G** makes $200 on every job, but waits to be paid. Suppose it collects $40,000 in April and pays $48,000 in wages. It has only $4,000 of starting cash, so it is **$4,000 short**.

Firm G needs money from an owner or a lender, or faster payment from customers, or it cannot pay all its wages on time.

#### A warning sign: the early booking

Suppose a manager records a $10,000 job as revenue in December, but the work will not happen until January. Revenue and receivables both look bigger, while no cash arrives. This breaks the delivery rule. A growing receivable is a reason to **ask questions**, though it does not prove anyone did this.

---

### Exit Check (Unassisted Production)

Answer each one before opening its explanation.

> [!question] 1. Mechanism recall  
> In your own words, why does a credit sale raise profit before it raises cash, and why does the later collection not raise profit?

> [!check]- Answer & Why  
> Delivery earns the revenue, so it enters the income statement then. No money has arrived, so the business records a receivable. Payment later replaces that receivable with cash. Nothing new is earned, so profit does not change.

> [!question] 2. Discrimination  
> A repair shop has these events this month:
>
> - (a) Finishes a $900 repair, to be paid next month.
> - (b) Receives $400 for last month's repair.
> - (c) Finishes a $250 repair and is paid on the spot.
> - (d) Takes a $2,000 order for next month.
> - (e) Borrows $5,000.
>
> Find total revenue, the change in receivables, and the change in cash from these events.

> [!check]- Answer & Why
>
> - **Revenue: $1,150.** Only (a) and (c) are deliveries this month.
> - **Receivables: +$500.** (a) adds $900 and (b) removes $400.
> - **Cash: +$5,650.** (b), (c) and (e) bring money in. Of this, $650 is operating and $5,000 is financing.
> - (d) changes none of the three, because nothing has been delivered or paid.

> [!question] 3. Novel transfer  
> A software firm sells one-time data moves, each billed after delivery, all on credit.
>
|  | Last quarter | This quarter |
| --- | --- | --- |
| Revenue | $100,000 | $110,000 |
| Closing receivables | $20,000 | $38,000 |
>
> How much did it collect this quarter? Compare the percentage changes. What would you ask?

> [!check]- Answer & Why  
> **Collections:** $20,000 + $110,000 − $38,000 = **$92,000**.  
> **Changes:** revenue rose 10%, while receivables rose 90%.  
> **Ask:** Was the work actually delivered? Are customers paying more slowly? Were they given more time to pay? Did a large job finish just before the quarter ended?  
> Some of these have innocent answers. The numbers show where to look, not what happened.

> [!question] 4. Spiral link: trades, promises and funding  
> Firm G is profitable but short of cash. Who is providing credit to whom? If a lender covers the gap, is that money revenue?

> [!check]- Answer & Why  
> Firm G is giving **credit to its customers**: it has delivered and is waiting on their promise. Someone must fund that wait. A lender's money is a **liability** and a financing cash flow, not revenue. The lender earns interest, while the owner keeps what is left after obligations.

---

### Retention Anchors

**Primitives**

- **Revenue recognition:** in this unit's one-time sales, revenue counts on delivery.
- **Accounts receivable:** an asset for amounts owed on work already delivered.

**Causal edges**

- Delivery on credit → revenue up and receivables up
- Collection → receivables down and cash up, with no new revenue
- Growth with slow payment → more cash tied up in promises → possible shortage despite profit

**Refuted misconceptions**

- ✗ "Revenue waits for payment." ✓ It is recorded when earned.
- ✗ "Collecting is another sale." ✓ It turns a receivable into cash.
- ✗ "Profit is cash." ✓ Their timing can differ.
- ✗ "Growth proves each sale makes money." ✓ Check price and cost per unit.

**Next:** *Paid Up Front* reverses the order, with cash arriving before delivery.
