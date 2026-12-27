## Bills Not Yet Paid and Money Paid Early

### Advance Organizer

Here is a puzzle. A shop reports **$8,000 of profit** for June. Its cash-flow statement shows **$21,000 of operating cash flow** for the same month. The sales are real and all customers paid. Why is the cash so much bigger than the profit, and is that good news?

You already have the revenue half of the answer:

- **Booked, Not Banked:** revenue is recorded on delivery, so a customer who pays later creates accounts receivable.
- **Inventory:** the cost of goods bought waits on the balance sheet and becomes cost of goods sold only when the goods are sold.

This unit covers the **cost** half, where the company is the one paying late or paying early.

> [!question] Entry Prediction  
> Harbor Street Homeware has three events involving March:
>
> 1. It used $400 of electricity in March. The bill arrived on 31 March and will be paid in April.
> 2. Staff earned $1,200 in the last week of March. Payday is 5 April.
> 3. On 1 March it paid $6,000 rent covering March, April and May.
>
> How much **expense** belongs to March, and how much **cash** left in March?

> [!check]- Answer & Why  
> **March expense: $3,600. March cash paid: $6,000.**
>
> March used the electricity ($400), the staff's work ($1,200) and one month of the building ($2,000). Cash shows something else: only the rent was paid, and it was paid for three months at once.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

On 31 March, Harbor Street has three loose ends.

- **The electricity company has sent a bill that is not yet paid.** This is **accounts payable**: money owed to a supplier who has billed you. A bill is also called an *invoice*.
- **The staff have worked but not been paid, and no bill will arrive.** This is an **accrued expense**: a cost that has built up and is owed, with no bill yet.
- **The landlord has been paid for April and May, which have not happened.** This is a **prepaid expense**: money paid for a benefit you have yet to use.

The first two are **liabilities**, because Harbor Street owes someone. The third is an **asset**, because Harbor Street is owed two months' use of a building. Despite its name, a prepaid expense is **not yet an expense**.

#### The same story as a picture in numbers

This table follows only the items above. April's and May's own wages and electricity are left out.

| Dollars | March | April | May | Total |
| --- | --- | --- | --- | --- |
| Expense: electricity | 400 | 0 | 0 | 400 |
| Expense: wages | 1,200 | 0 | 0 | 1,200 |
| Expense: rent | 2,000 | 2,000 | 2,000 | 6,000 |
| **Total expense** | **3,600** | **2,000** | **2,000** | **7,600** |
| Cash paid: electricity | 0 | 400 | 0 | 400 |
| Cash paid: wages | 0 | 1,200 | 0 | 1,200 |
| Cash paid: rent | 6,000 | 0 | 0 | 6,000 |
| **Total cash paid** | **6,000** | **1,600** | **0** | **7,600** |

Both totals are $7,600. The **timing** differs, and the amount does not.

Each item touches the statements like this at 31 March:

| Item | Income statement, March | Balance sheet, 31 March | Cash paid in March (operating) |
| --- | --- | --- | --- |
| Electricity | Expense 400 | Accounts payable 400 (liability) | 0 |
| Wages | Expense 1,200 | Accrued wages 1,200 (liability) | 0 |
| Rent | Expense 2,000 | Prepaid rent 4,000 (asset) | 6,000 |

#### The abstract rule

**An expense belongs to the period that uses up the thing, whenever the cash moves.** The balance sheet holds the gap until use and cash catch up.

Each of the three items follows the roll-forward you know:

$$
\text{Closing payable} = \text{Opening} + \text{Bills received} - \text{Bills paid}
$$

$$
\text{Closing accrued} = \text{Opening} + \text{Cost built up, unbilled} - \text{Amounts paid}
$$

$$
\text{Closing prepaid} = \text{Opening} + \text{Paid in advance} - \text{Amount used up}
$$

For Harbor Street's prepaid rent: $0 + 6{,}000 - 2{,}000 = 4{,}000$.

### First-Principles Mechanism & Misconceptions

Profit measures **value earned minus value used up**. Using something up is an economic fact about the period. Paying for it is a separate event that can happen before, during or after.

```mermaid
flowchart TD
    S{"Has cash been paid?"}
    S -- "No" --> R{"Has the company received<br/>the goods or service?"}
    R -- "No" --> N["Record nothing yet"]
    R -- "Yes, bill arrived" --> AP["Liability:<br/>accounts payable"]
    R -- "Yes, no bill yet" --> AC["Liability:<br/>accrued expense"]
    S -- "Yes" --> U{"Is it all used up?"}
    U -- "No" --> PP["Asset: unused part is<br/>prepaid, or inventory<br/>for goods held for sale"]
    U -- "Yes" --> E["Nothing left over<br/>on the balance sheet"]
    AP --> W{"When is it an expense?"}
    AC --> W
    PP --> W
    E --> W
    W -- "Service or time" --> T["In the period<br/>that uses it"]
    W -- "Goods for resale" --> G["In the period<br/>that sells them"]
```

**The boundary to watch:** accounts payable does not always mean there is an expense yet. If the unpaid bill is for goods still on the shelf, you have inventory (asset) and accounts payable (liability), with **no expense** until the goods are sold.

Company labels vary, and many combine the two liabilities into one line such as "accounts payable and accrued liabilities."

#### Misconception 1: "No cash has left, so there is no expense"

> [!question] Predict  
> Harbor Street leaves the $1,200 of March wages out of March because payday is in April. What happens to March profit and to the 31 March balance sheet?

> [!check]- Answer & Why  
> **Refute:** March profit is $1,200 too high, and the balance sheet hides a $1,200 debt. April then carries the cost of work that helped make March's sales.
>
> **Repair:** the staff did the work in March, so March bears the expense. The unpaid amount is an accrued liability.

#### Misconception 2: "Whatever we paid this month is this month's expense"

> [!question] Predict  
> Suppose all $6,000 of rent is counted as a March expense. What would April's and May's profits appear to show?

> [!check]- Answer & Why  
> **Refute:** March would look $4,000 worse, while April and May would each show no rent at all. Profit would jump in April although nothing about the shop had changed.
>
> **Repair:** each month uses one month of the building, so each month bears $2,000. The unused part stays as prepaid rent.

#### Worked Example: the $8,000 and $21,000 puzzle

Tidewater Supply sells 2,000 units in June at $25 each, and every customer pays in June. Tax and interest are ignored.

| June income statement | Total | Per unit |
| --- | --- | --- |
| Revenue | 50,000 | 25.00 |
| Cost of goods sold | 30,000 | 15.00 |
| Wages | 8,000 | 4.00 |
| Rent (paid monthly) | 3,000 | 1.50 |
| Utilities | 1,000 | 0.50 |
| **Net profit** | **8,000** | **4.00** |

| Balance sheet line | 1 June | 30 June |
| --- | --- | --- |
| Inventory | 15,000 | 15,000 |
| Accounts payable | 10,000 | 23,000 |
| Accrued wages | 1,000 | 1,000 |

**Step 1: find what suppliers billed.** Inventory did not change, so Tidewater bought exactly what it sold: $30,000. Add the $1,000 utility bill, for $31,000. *Why: these are the increases to accounts payable.*

**Step 2: find what suppliers were paid.** Rearrange the roll-forward:

$$
10{,}000 + 31{,}000 - \text{Paid} = 23{,}000 \quad\Rightarrow\quad \text{Paid} = 18{,}000
$$

*Why: the balance sheet shows what is still owed, so the rest was paid.*

**Step 3: add the other payments.** Accrued wages started and ended at $1,000, so wages paid equal the $8,000 expense. Rent paid is $3,000. Total cash paid is $18{,}000 + 8{,}000 + 3{,}000 = 29{,}000$.

**Step 4: compare.** Operating cash flow is $50{,}000 - 29{,}000 = 21{,}000$, or $10.50 per unit against $4.00 of profit per unit.

**Diagnosis:** the whole $13,000 gap matches the rise in unpaid supplier bills, from $10,000 to $23,000. Had Tidewater paid enough to hold that balance at $10,000, operating cash flow would have been $8,000. The extra cash is money **still owed to suppliers**.

This is a **warning sign to investigate**. There may be an ordinary reason, such as suppliers agreeing to give more time. It could also mean Tidewater cannot pay, or is delaying payments to make June's cash look strong. Either way, net profit and cash generation are different measurements.

#### Faded Example: a subscription software company

Tallyfox has 1,000 subscribers, each paying $30 for January, all collected in January.

- On 1 January it paid $12,000 for 12 months of security monitoring.
- Its January computer-hosting bill of $5,000 has arrived and is unpaid.
- Staff earned $18,000 in January. It paid $14,000, and $4,000 is due in February.

**Step 1 (done for you):** monitoring expense is $12{,}000 \div 12 = 1{,}000$. Prepaid expense at 31 January is $11,000, and cash paid is $12,000.

> [!question] Finish Steps 2 to 4  
> 2. Name the balance-sheet items for hosting and unpaid wages.  
> 3. Find January net profit and operating cash flow (ignore tax and interest).  
> 4. Find expense per subscriber and cash paid per subscriber.

> [!check]- Answer & Why  
> 2. Hosting is **accounts payable $5,000**, because a bill arrived. Wages are **accrued wages $4,000**, because the work is done and no bill is involved.  
> 3. Expense is $1{,}000 + 5{,}000 + 18{,}000 = 24{,}000$, so profit is **$6,000**. Cash paid is $12{,}000 + 0 + 14{,}000 = 26{,}000$, so operating cash flow is **$4,000**.  
> 4. Expense per subscriber is **$24** and cash paid is **$26**. The $24 better describes what serving a subscriber used up in January. The $26 includes monitoring for later months and leaves out costs still owed.

### Contrasting Cases

Each case is viewed at 31 May.

| Case | Balance-sheet item | May expense |
| --- | --- | --- |
| A. Bill for $700 of May advertising, unpaid | Accounts payable 700 | 700 |
| B. May loan interest of $300, collected in June, no bill | Accrued interest 300 | 300 |
| C. Paid $2,400 on 1 May for 12 months of insurance | Prepaid insurance 2,200 | 200 |
| D. Bill for $5,000 of goods, unpaid and unsold | Accounts payable 5,000, with inventory 5,000 | 0 |
| E. **Non-example:** paid May's rent in May | None | The month's rent |
| F. **Non-example:** booked a cleaner for June, nothing paid | None | 0 |

Compare the pairs:

- **A and B** are both owed. A has a bill, and B has built up without one.
- **A and D** both create accounts payable. Only A has used something up.
- **C and E** are both payments. Only C buys benefit that is left over.
- **F** is a plan. Nothing has been received or paid.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> A company reports $9,000 of December profit. It left out $3,500 of December wages that it will pay in January. What is the corrected profit, what is missing from the balance sheet, and why?

> [!check]- Answer & Why  
> Corrected profit is **$5,500**. An **accrued wages liability of $3,500** is missing. December used the work, so December bears the cost even though the cash leaves in January. Unrecorded costs are a way profit can be made to look better than it is.

> [!question] 2. Discrimination  
> For each, name the balance-sheet item at 31 August and the August expense.  
> (a) An August phone bill of $900, unpaid.  
> (b) August sales commissions of $2,500, payable in September, with no bill.  
> (c) $3,600 paid on 1 August for six months of website support.  
> (d) $7,000 of goods bought on credit, none sold.

> [!check]- Answer & Why  
> (a) **Accounts payable $900**; expense $900. A bill has arrived for a service already used.  
> (b) **Accrued commissions $2,500**; expense $2,500. It is earned and owed with no bill.  
> (c) **Prepaid support $3,000**; expense $600. Five of the six months remain.  
> (d) **Accounts payable $7,000** and inventory $7,000; expense $0. The goods have not been sold.

> [!question] 3. Novel Transfer  
> A clinic-software firm shows these figures for one quarter:
>
| Item | Expense | Opening balance | Closing balance |
| --- | --- | --- | --- |
| Wages (accrued) | 90,000 | 8,000 | 23,000 |
| Support contracts (prepaid) | 6,000 | 2,000 | 20,000 |
>
> Find the cash paid for each. A manager says, "We paid less in wages than our income statement shows, so our true wage cost is lower." Evaluate that claim.

> [!check]- Answer & Why  
> Wages: $8{,}000 + 90{,}000 - \text{Paid} = 23{,}000$, so **Paid = $75,000**.
>
> Support: $2{,}000 + \text{Paid} - 6{,}000 = 20{,}000$, so **Paid = $24,000**.
>
> The claim is wrong. The wage cost is $90,000 because that much work was used. The amount owed rose by $15,000, or 187.5%, which is worth asking about. Total cash paid ($99,000) is close to total expense ($96,000), but that hides two large gaps running in opposite directions.

> [!question] 4. Spiral Link  
> At 31 December, classify each as asset or liability and name it.  
> (a) You did work for a customer who has not paid.  
> (b) A customer paid you for next year's service.  
> (c) A supplier billed you for repairs already done, unpaid.  
> (d) You paid for next year's insurance.

> [!check]- Answer & Why  
> (a) **Asset: accounts receivable.** Cash is owed to you.  
> (b) **Liability: deferred revenue.** You owe the customer service.  
> (c) **Liability: accounts payable.** You owe the supplier cash.  
> (d) **Asset: prepaid expense.** You are owed coverage.
>
|  | Cash moves later | Cash moved first |
| --- | --- | --- |
| **Your revenue** | Accounts receivable (asset) | Deferred revenue (liability) |
| **Your cost** | Payable or accrued (liability) | Prepaid (asset) |

### Retention Anchors

**Primitives**

- **Accounts payable:** billed by a supplier and not yet paid.
- **Accrued expense:** cost built up and owed, with no bill yet.
- **Prepaid expense:** paid for and not yet used; an asset.

**Causal edges**

- Used before paid → liability now, expense in the period of use.
- Paid before used → asset now, expense as it is used up.
- Goods for resale → expense when sold, whenever you pay.
- A swelling unpaid balance → cash can look stronger than the business is.

**Refuted**

- "No cash out means no expense."
- "Paid this period means expensed this period."
- "Net profit equals the cash generated."

**Next:** what happens when the thing you pay for lasts for years, such as a delivery van.
