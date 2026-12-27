## Paid Up Front: Cash Before Revenue

### Advance Organizer

In **Booked, Not Banked**, a business delivered first and collected later. It had earned revenue but had no cash yet, so it recorded **accounts receivable**. This unit flips the order: the customer pays first, and the business delivers later.

| Timing gap | What happens first | What waits | Balance sheet item |
| --- | --- | --- | --- |
| Revenue before cash | Delivery | Payment | Accounts receivable (asset) |
| **Cash before revenue** | **Payment** | **Delivery** | **This unit** |

The problem it solves: a gym, a software company or a shop with gift cards can be full of cash while having earned very little of it. If you read that cash as success, you can badly misjudge the business.

> [!question] Entry Prediction  
> On 1 January a gym sells 500 annual memberships at $1,200 each, and everyone pays that day. During January it pays $40,000 in running costs for that month.
>
> Is January's profit (a) $560,000, (b) $10,000 or (c) a $40,000 loss? Commit to one and say why.

> [!check]- Answer & Why  
> **(b) $10,000.** The gym collected $600,000 but delivered only one of twelve months. It earned $50,000, used up $40,000, and kept $10,000 as profit.
>
> If you chose (a), you counted cash as revenue. If you chose (c), you counted none of the membership money, although January's service really was delivered.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the counter and the calendar

Picture the gym's front counter in January. The **cash received today** is real and sits with the gym. On the wall behind it, a **twelve-month calendar** shows the **classes still owed**. Only the first month is **being delivered** now.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![A gym counter piled with membership payments beside a twelve-month wall calendar, with the first month highlighted as in progress and the other eleven marked as still owed.](Attachments/ch02_it02_v1.jpg)
*The money has arrived; most of the work has not yet been done.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

Follow **one** membership. The member pays $1,200 for twelve equal months of access. Each month the gym provides one month, so each month it earns:

$$
\frac{\$1{,}200}{12} = \$100
$$

This is **revenue earned over time**: when a service is delivered gradually, revenue is recorded gradually, as each part is delivered.

The money not yet earned is called **deferred revenue** (also **unearned revenue**). It is cash received from customers for something not yet delivered. It is a **liability**, because the gym still owes the service.

#### Representational: where one membership goes

```mermaid
flowchart LR
    P["1 January: member pays 1,200"] --> C["Balance sheet asset: cash rises 1,200"]
    P --> O["Cash-flow statement: operating inflow 1,200"]
    P --> D["Balance sheet liability: deferred revenue 1,200"]
    D -->|"each month delivered, 100 leaves the liability"| R["Income statement: revenue of 100"]
```

Cash moves **once**. Revenue appears **twelve times**.

#### Worked Example: the whole gym in January

**Setup (simplified):** On 1 January, before selling anything, the gym has $100,000 in cash that the owner put in earlier. It rents its space and equipment. There are no other sales, refunds, taxes or loans. Each month it pays $40,000 of running costs for that month.

**Step 1: Cash.** 500 × $1,200 = $600,000 arrives. *Why it counts now:* cash movement is recorded when money actually moves.

**Step 2: Revenue.** 500 × $100 = $50,000. *Why only this much:* one month of service has been delivered.

**Step 3: Still owed.** $600,000 − $50,000 = $550,000. *Why it is a liability:* members have paid for eleven more months.

**Step 4: Profit.** $50,000 − $40,000 = $10,000. *Why:* profit is value earned minus value used up.

**Step 5: Owner's claim.** Cash is $100,000 + $600,000 − $40,000 = $660,000. Equity is what is left after liabilities: $660,000 − $550,000 = $110,000.

| Income statement, January | $ |
| --- | --- |
| Revenue | 50,000 |
| Operating expenses | (40,000) |
| **Net profit** | **10,000** |

| Cash-flow statement, January | $ |
| --- | --- |
| Cash collected from members | 600,000 |
| Cash paid for running costs | (40,000) |
| **Operating cash flow** | **560,000** |
| Investing cash flow | 0 |
| Financing cash flow | 0 |

| Balance sheet, 31 January | $ |
| --- | --- |
| Cash (asset) | 660,000 |
| Deferred revenue (current liability) | 550,000 |
| Equity | 110,000 |

Cash rose by $560,000, but the owner's claim rose by only $10,000.

> [!question] Faded Example: now do February  
> No new memberships are sold. Running costs are $40,000. Find February's revenue, net profit and operating cash flow, then cash, deferred revenue and equity on 28 February.

> [!check]- Answer & Why
>
> - Revenue is **$50,000**, because another month was delivered.
> - Net profit is $50,000 − $40,000 = **$10,000**.
> - Operating cash flow is **($40,000)**. Members paid nothing new, but costs still had to be paid.
> - Cash is $660,000 − $40,000 = **$620,000**.
> - Deferred revenue is $550,000 − $50,000 = **$500,000**.
> - Equity is $620,000 − $500,000 = **$120,000**.
>
> The gym is profitable in February while its cash falls.

#### The twelve months

| Month | Cash from members | Revenue | Costs paid | Net profit | Change in cash | Deferred revenue at month end |
| --- | --- | --- | --- | --- | --- | --- |
| Jan | 600,000 | 50,000 | 40,000 | 10,000 | 560,000 | 550,000 |
| Feb | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 500,000 |
| Mar | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 450,000 |
| Apr | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 400,000 |
| May | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 350,000 |
| Jun | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 300,000 |
| Jul | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 250,000 |
| Aug | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 200,000 |
| Sep | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 150,000 |
| Oct | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 100,000 |
| Nov | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 50,000 |
| Dec | 0 | 50,000 | 40,000 | 10,000 | (40,000) | 0 |
| **Year** | **600,000** | **600,000** | **480,000** | **120,000** | **120,000** | **0** |

Over the full year, profit and the change in cash agree at $120,000. Month by month, they are very different.

#### Abstract: the invariant rule

Deferred revenue follows the roll-forward you already know:

$$
\text{Closing} = \text{Opening} + \text{Cash received in advance} - \text{Revenue earned from it}
$$

**Cash received** fills the liability. **Delivery** empties it into revenue.

### First-Principles Mechanism & Misconceptions

#### Why the advance is not yet revenue

Revenue is earned on delivery. A payment shows that the customer has done their part; it does not show that the business has done its own. Until it delivers, the business has an obligation. If it failed to deliver, it could have to return money, depending on the contract and local law.

Boundary conditions to check:

- **Even access:** the gym makes itself available every month, so it earns one twelfth a month. A member who stays home in March still had March's access.
- **Delivery by use:** a 10-class pack is normally earned as classes are taken.
- **Current or long-term:** service due within 12 months is a current liability. Service due later is long-term.
- **Whole months:** this unit uses whole months to keep the arithmetic clean.

#### Misconception 1: "Cash received up front is profit when it arrives"

> [!question] Predict  
> Gym B is the same as our gym, except running costs are $55,000 a month. January's cash rises sharply. Is Gym B making money?

> [!check]- Answer & Why  
> **No.** It earns $50,000 a month and uses up $55,000, so it loses $5,000 every month.

**Refute** it with the statements:

| Gym B | January | Full year |
| --- | --- | --- |
| Operating cash flow | 545,000 | (60,000) |
| Revenue | 50,000 | 600,000 |
| Net profit | (5,000) | (60,000) |
| Cash at end of period | 645,000 | 40,000 |

Look at one member for one month: $100 earned against $110 of cost ($55,000 ÷ 500). If that stays true as the gym grows, selling more memberships brings more January cash **and** a bigger loss. Fast sales growth alone does not show that each sale is worth making.

**Repair:** ask two separate questions. *How much cash arrived?* *How much was earned, and what did it cost to deliver?*

#### Misconception 2: "A liability always means borrowed money"

> [!question] Predict  
> The gym owes $550,000 on 31 January. Must it repay a lender $550,000 with interest?

> [!check]- Answer & Why  
> **No.** It borrowed nothing. It owes its members eleven months of gym access.

**Refute** by comparing two liabilities:

| Question | Bank loan | Deferred revenue |
| --- | --- | --- |
| Who is owed? | A lender | A customer |
| Normally settled with | Money | Goods or service |
| Cash-flow section when received | Financing | Operating |
| Becomes revenue? | No | Yes, as delivered |

**Repair:** a liability is an **obligation**. Borrowing is one way to get one; taking payment in advance is another. Delivering the service still costs money, so deferred revenue is not "free".

#### Red flag: the advance booked as a sale

Suppose the gym records all $600,000 as January revenue.

| On 31 January | Correct | Booked too early |
| --- | --- | --- |
| January revenue | 50,000 | 600,000 |
| January net profit | 10,000 | 560,000 |
| Cash | 660,000 | 660,000 |
| Deferred revenue | 550,000 | 0 |
| Equity | 110,000 | 660,000 |

The cash is identical, so checking the bank balance will not catch this. Look for **annual contracts with little or no deferred revenue**, and revenue that spikes when contracts are signed. If the memberships were sold on 1 December, this error would put $600,000 into the current year instead of $50,000.

#### A second warning: growing revenue, shrinking advances

A software company collects every sale in advance:

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,000,000 | 1,100,000 |
| Closing deferred revenue | 600,000 | 300,000 |

Rearrange the roll-forward for Year 2:

$$
\text{Cash received} = 1{,}100{,}000 + 300{,}000 - 600{,}000 = 800{,}000
$$

Revenue grew 10%, yet customers paid only $800,000 while the company earned $1,100,000. Part of this year's revenue came from last year's payments. New sales may be weakening, or customers may have switched to shorter payment plans. This is a reason to investigate, not proof of a problem.

### Contrasting Cases

Each row uses a calendar year, with the status taken on 31 December.

| Case | Cash received | Revenue so far | Deferred revenue | Deciding feature |
| --- | --- | --- | --- | --- |
| Software: annual plan, $2,400 paid 1 October | 2,400 | 600 | 1,800 | 3 of 12 months delivered |
| Shop: $50 gift card, $20 spent | 50 | 20 | 30 | Earned when goods are handed over |
| Studio: $150 for 10 classes, 4 taken, rest still usable | 150 | 60 | 90 | Earned by use |
| **Non-example:** $15 day pass used that day | 15 | 15 | 0 | No delivery still owed |
| **Non-example:** $500 bank loan | 500 | 0 | 0 | Liability, but no customer and no service |
| **Non-example:** $900 repair finished, not yet paid | 0 | 900 | 0 | Accounts receivable, the reverse gap |

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> A member pays $1,200 on 1 January. Explain why it is not all January revenue, what it is instead, and what turns it into revenue.

> [!check]- Answer & Why  
> Only one month of service is delivered in January, so only $100 is earned by month end. The other $1,100 is deferred revenue, a liability for service still owed. Each later month of delivery moves $100 into revenue. No further cash movement is needed.

> [!question] 2. Discrimination  
> Which of these creates deferred revenue?
>
> - (a) A customer pays $900 today for a course starting next month.
> - (b) A firm borrows $900.
> - (c) A firm completes a $900 job and will be paid next month.
> - (d) A café sells and serves a coffee for cash.

> [!check]- Answer & Why  
> **Only (a)**, because payment comes before delivery. (b) is a loan, settled with money. (c) is revenue plus accounts receivable, because delivery comes before payment. (d) is revenue at once, because payment and delivery happen together.

> [!question] 3. Novel transfer  
> On 1 September, TutorLoop sells 300 annual software plans at $480 each, all paid that day. Running costs are $14,000 a month, paid in the month. There are no other sales.
>
> For 1 September to 31 December, find cash collected, revenue, closing deferred revenue, operating cash flow and net profit. Then judge whether the plans cover their running costs.

> [!check]- Answer & Why
>
> - Cash collected: 300 × $480 = **$144,000**.
> - Revenue: each month earns 300 × $40 = $12,000, so four months give **$48,000**.
> - Deferred revenue: $144,000 − $48,000 = **$96,000**.
> - Operating cash flow: $144,000 − $56,000 = **$88,000**.
> - Net profit: $48,000 − $56,000 = **($8,000)**.
>
> **The plans do not cover their running costs.** Each earns $40 a month against about $46.67 of cost ($14,000 ÷ 300). The positive cash flow comes from receiving a year's payments early, while eight months of service are still owed.

> [!question] 4. Spiral link  
> A balance sheet shows cash $50,000, accounts receivable $8,000, deferred revenue $30,000 and a bank loan $10,000. There is nothing else. Find equity. Then explain how the receivable and the deferred revenue differ.

> [!check]- Answer & Why  
> Assets are $58,000 and liabilities are $40,000, so equity is **$18,000**.
>
> The receivable is an asset: the business has delivered and is owed money. Deferred revenue is a liability: the business has been paid and owes delivery. The loan is also a liability, but it is owed to a lender in money.

### Retention Anchors

**Primitives**

- **Deferred (unearned) revenue:** money received for something not yet delivered; a liability.
- **Revenue earned over time:** revenue recorded in pieces as the service is delivered.

**Causal edges**

- Customer pays early → cash rises and deferred revenue rises.
- Business delivers → deferred revenue falls and revenue rises.
- Delivery costs money → profit depends on revenue earned minus value used up.

**Refuted misconceptions**

- "Cash up front is profit." It may still have to be earned, at a cost larger than the price.
- "Net profit equals cash generated." In the gym, January shows low profit with high cash flow; February shows profit with falling cash.
- "A liability means a loan." It can be a service owed to a customer.
- "More sales prove the business works." Check what each sale earns and what it costs to deliver.
