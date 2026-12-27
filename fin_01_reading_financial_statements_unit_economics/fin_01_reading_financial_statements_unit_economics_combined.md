# Fin 01 - Reading Financial Statements & Unit Economics

## Syllabus

### Ground Floor: Trade, Claims, Time, and Percentages
- Trades, Promises, and Who Funds a Business
- Owned, Owed, and Left Over
- Snapshots and Spans
- Running Tallies and Negative Numbers
- Percentages, Ratios, and Growth

### Record Profit, Missed Payroll: Why There Are Three Statements
- The Anomaly: A Profitable Wholesaler Runs Out of Cash
- Income Statement: The Period's Scorecard
- Balance Sheet: Who Has a Claim on What
- Cash-Flow Statement: Where Money Actually Moved

### Earned Is Not Paid: Accrual Accounting
- Booked, Not Banked: Revenue Before Cash
- Paid Up Front: Cash Before Revenue
- Inventory: A Cost Waiting for Its Sale
- Bills Not Yet Paid and Money Paid Early
- Capitalize or Expense? The Life of a Delivery Van
- The Judgments Inside the Numbers

### Three Statements, One Machine
- One Event, Every Footprint
- The Two Bridges Between Balance Sheets
- Profit to Cash I: Strip Out What Was Not Operating Cash
- Profit to Cash II: Working-Capital Swings
- Investing, Financing, and Free Cash Flow
- Build All Three, Then Solve the Payroll Puzzle

### Working-Capital Traps: Where Cash Gets Stuck
- Sales Up, Collections Stalled: Receivable Days
- Full Warehouse, Empty Account: Inventory Days
- Borrowing From Suppliers: Payable Days
- The Cash Conversion Cycle
- The Growth Trap
- Anomaly Drill: Which Trap Is This?

### Cost Structure, Operating Leverage, and Survival
- Sales Down 10%, Profit Down 60%: Fixed vs. Variable
- Contribution Margin and Break-Even
- Reverse-Engineering Cost Behavior From Published Statements
- Operating Leverage
- Business-Model Fingerprints: Grocer, Software, Airline
- Debt: The Second Lever
- Liquidity, Cash Burn, and Runway

### Unit Economics: Retail and Subscription Breakdowns
- Revenue Tripled, Losses Tripled: Choosing the Unit
- Retail Breakdown: One Online Order
- Store Economics and Same-Store Sales
- Subscriptions and the Leaky Bucket
- Acquisition Cost and Payback
- Lifetime Value and Its Fragile Assumptions
- Cohorts: The Growth Mirage

### Forensic Red Flags: Compliant Is Not the Same as Honest
- Rising Profit, Flat Cash: Where Judgment Lives
- Revenue Pulled Forward
- Expenses Dressed as Assets
- Cookie Jars and Big Baths
- Flattering the Cash Line
- Adjusted Profits and Recurring One-Offs
- Following the Trail Into the Footnotes

### Blind Diagnosis: A Company You Have Never Seen
- A Diagnostic Order of Questions
- Benign or Dangerous? Testing Rival Explanations
- Blind Case: The Expanding Retailer
- Blind Case: The Hypergrowth Subscription Company
- Transfer Case: An Unfamiliar Business Model

---

# Ground Floor: Trade, Claims, Time, and Percentages

## Trades, Promises, and Who Funds a Business

## Trades, Promises, and Who Funds a Business

### Advance Organizer

A new bakery can have thousands of dollars arrive in its first week while having sold only a few hundred dollars of bread. Nothing illegal or mistaken has to happen for this. To see why, you need to separate **what has happened** from **what has only been promised**, and to ask **who each dollar came from**.

This is the ground floor of the course.

| Stage | What you will be able to do |
| --- | --- |
| **This unit** | Sort events into trades, promises, and sources of money |
| Next unit | Sort out what a business owns, what it owes, and what is left over |
| Later | Read a company's financial reports and see how they connect |
| Goal | Diagnose whether a business is healthy, and spot warning signs |

> [!question] Entry Prediction  
> A bike repair shop has this opening day:
>
> - A bank lends it $900.
> - It fixes a courier's bike for $60. The courier will pay on Friday.
> - A neighbor pays $40 today for a repair to be done next week.
>
> How much **money came in** today? How much has the shop **earned by actually doing work**? Write down both numbers before reading on.

> [!check]- Answer & Why  
> **Money in: $940**, which is $900 + $40. **Earned by doing work: $60.**
>
> The courier's repair is finished, so the shop has done its part, even though no money has arrived. The $900 must be repaid, and the $40 is for work not yet done. If your two numbers were equal, this unit is aimed at exactly that idea.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One loaf of bread

You hand a baker $3. The baker hands you a loaf. This is an **exchange of value**: each side gives something the other side wants. "Value" here can be money, goods (things), or a service (work done for someone).

```mermaid
flowchart LR
    C["Customer"] -- "gives $3" --> B["Bakery"]
    B -- "gives a loaf" --> C
```

Every trade has **two sides**. The two sides do not have to happen on the same day.

#### Step 2: Move one side into the future

Suppose you take the loaf today and say, "I'll pay Friday." The baker now holds your **promise** instead of your money. This is **credit**: one side delivers now, and the other side promises to deliver later.

Either side can be the one that waits, which gives four combinations.

|  | **Money handed over now** | **Money promised for later** |
| --- | --- | --- |
| **Goods handed over now** | Pay at the counter | Customer buys on credit: *customer owes money* |
| **Goods promised for later** | Customer pays in advance: *shop owes goods* | Only an order: *both sides have promised* |

To **owe** means you still have to deliver your side of a promise. A shop can owe money, and it can also owe bread, a cake, or a year of service.

#### Step 3: Who hands a business money?

Money can reach a shop from three kinds of people.

- **Customers** give money in exchange for goods or services.
- **Lenders** give money that must be paid back, usually with **interest**, an extra amount paid for using their money. Borrow $1,000, repay $1,050, and the interest is $50.
- **Owners** put in money for a share in the business. There is no set repayment. They **keep what is left** after everyone who is owed has been paid. A **shareholder** is an owner of a company who holds one or more shares, which are slices of ownership.

#### Step 4: The rule you can carry anywhere

For any event, ask three questions.

```mermaid
flowchart TD
    E["An event happens"] --> Q1["1. What changed hands NOW?"]
    Q1 --> Q2["2. What is only PROMISED, and who owes it?"]
    Q2 --> Q3{"3. Did money come in to the business?"}
    Q3 -- "No" --> N["No money source to name"]
    Q3 -- "Yes" --> Q4{"What does the giver get in return?"}
    Q4 -- "Goods or services" --> CU["CUSTOMER money"]
    Q4 -- "Agreed repayment" --> LE["LENDER money"]
    Q4 -- "A share of what is left" --> OW["OWNER money"]
    Q4 -- "Nothing at all" --> GI["A gift, which is not a trade"]
```

---

### Worked Example: Mara's Bakery, Week One

| Day | Event | Changed hands now | Only promised | Money in from |
| --- | --- | --- | --- | --- |
| Mon | Mara puts in $500 of her savings | $500 to shop | No set repayment; Mara keeps what is left | **Owner** |
| Tue | Bank lends $1,000 | $1,000 to shop | Shop owes bank $1,050 | **Lender** |
| Tue | Shop buys an oven for $800 | $800 out, oven in | Nothing | No money in |
| Wed | Supplier delivers $200 of flour, to be paid later | Flour to shop | Shop owes supplier $200 | No money in |
| Thu | Walk-in shoppers buy $300 of bread | Bread out, $300 in | Nothing | **Customers** |
| Fri | A café takes $150 of bread, to pay next week | Bread out | Café owes shop $150 | No money in |
| Sat | A family pays $400 now for a wedding cake due next month | $400 to shop | Shop owes family a cake | **Customers** |

**Why each step is sorted this way**

- **Monday and Tuesday's loan** both put money in the shop. They differ in the promise attached: the bank is owed a fixed $1,050, while Mara is owed no fixed amount.
- **The oven** is a trade in which the shop is the buyer. Money left, so there is no source to name.
- **The flour** is credit running the other way: the shop received goods and made the promise.
- **The cake money** came from a customer, but the shop has not yet done its part.

Now add up only the money that came **in**.

| Source | Amount |
| --- | --- |
| Owner | $500 |
| Lender | $1,000 |
| Customers, $300 + $400 | $700 |
| **Total money in** | **$2,200** |

The bread actually handed to customers was worth $300 + $150 = **$450**. So $2,200 arrived, $450 of bread was sold, and only $300 of the arriving money paid for bread already delivered.

---

### First-Principles Mechanism & Misconceptions

#### Why trades, credit, and two kinds of funding exist

A voluntary trade happens because each side expects to prefer what it gets over what it gives. You would rather have the loaf than the $3, and the baker would rather have the $3.

Credit exists because needs and money do not always show up on the same day. The café needs bread on Friday and can pay next week. The baker agrees to wait in order to make the sale. A lender agrees to wait in order to receive interest. The cost of waiting is **risk**: a promise can be broken.

Lenders and owners accept different bargains. A lender takes a limited, agreed amount and stands **ahead** of the owner in line. An owner stands last, so the owner loses first when things go badly and gains the most when they go well.

Suppose the bakery closes, all other bills are paid, and some money remains to split between the bank and Mara.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 215" role="img" aria-label="Three endings showing the lender paid first up to 1,050 dollars and the owner receiving the rest" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>Lender is paid first, owner takes the rest (svg_diagram)</title>  
 <text x="0" y="16" fill="currentColor" font-weight="bold">Lender first, owner takes the rest (svg_diagram)</text>  
 <text x="0" y="55" fill="currentColor">$3,000 to split</text>  
 <rect x="120" y="37" width="131" height="28" fill="`#3d6294`" />  
 <rect x="251" y="37" width="244" height="28" fill="`#e8ad45`" />  
 <text x="185" y="56" fill="`#ffffff`" text-anchor="middle">Lender $1,050</text>  
 <text x="373" y="56" fill="`#111111`" text-anchor="middle">Owner $1,950</text>  
 <text x="0" y="105" fill="currentColor">$1,200 to split</text>  
 <rect x="120" y="87" width="131" height="28" fill="`#3d6294`" />  
 <rect x="251" y="87" width="19" height="28" fill="`#e8ad45`" />  
 <text x="185" y="106" fill="`#ffffff`" text-anchor="middle">Lender $1,050</text>  
 <text x="278" y="106" fill="currentColor">Owner $150</text>  
 <text x="0" y="155" fill="currentColor">$800 to split</text>  
 <rect x="120" y="137" width="100" height="28" fill="`#3d6294`" />  
 <rect x="220" y="137" width="31" height="28" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="170" y="156" fill="`#ffffff`" text-anchor="middle">Lender $800</text>  
 <text x="260" y="156" fill="currentColor">Lender short $250, owner gets $0</text>  
 <line x1="251" y1="28" x2="251" y2="180" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2 3" />  
 <text x="251" y="197" fill="currentColor" text-anchor="middle">Promised to lender: $1,050</text>  
</svg>

The lender's amount stops growing at $1,050. The owner's amount has no such ceiling, but it can fall to nothing. In a company with shareholders, the owners usually do not have to cover the lender's shortfall from their own pockets. In some other kinds of business, or if an owner personally guaranteed the loan, they may have to.

#### Misconception 1: "A sale is not real until money changes hands"

> [!question] Predict  
> On Friday the café took $150 of bread and paid nothing. Did the bakery make a sale on Friday?

> [!check]- Answer & Why  
> **Yes.**
>
> **Refute:** If no sale happened, the bakery simply gave bread away and the café owes nothing. That is plainly not the deal. The bread is gone and the café is bound to pay $150.
>
> **Repair:** A sale can happen before the money arrives. Most companies count a sale when they hand over the goods or do the work. Some very small businesses keep simpler records that only note money as it arrives, but those records can hide what customers still owe.
>
> The risk remains real. If the café never pays, the bread is still gone and the bakery never gets the $150.

#### Misconception 2: "All money coming in was earned by the business"

> [!question] Predict  
> $2,200 arrived in week one. A friend says, "Mara's bakery made $2,200 this week!" Which dollars break that claim?

> [!check]- Answer & Why  
> **$1,900 of them.**
>
> **Refute:** If borrowed money counted as earned, any shop could "earn" a million dollars by borrowing it. But the shop would also owe it back.
>
> - $1,000 is the bank's loan and comes with a promise to repay.
> - $500 is Mara's own money put into the business. No customer bought anything.
> - $400 is for a cake not yet delivered. If it is never baked, the shop would normally have to refund it, depending on the agreement.
>
> **Repair:** Ask what the giver gets in return. Customer money is **earned** only once the shop has delivered what that customer paid for.

#### Where the simple sort needs care

- **Sort by the promise, not the person.** If Mara *lends* her shop money to be repaid in June, she is acting as a lender for that money, even though she is also the owner.
- **A loan with no interest is still a loan.** The repayment promise is what matters.
- **Three sources do not cover everything.** Gifts, government grants, and selling old equipment can also bring in money. Do not force them into "earned from regular customers."

---

### Faded Example: Week Two

Fill in the missing parts. The first row is done for you.

| Event | Changed hands now | Only promised | Money in from |
| --- | --- | --- | --- |
| A. Café pays the $150 it owed | $150 to shop | Nothing; the promise is settled | Customer |
| B. Shop pays the flour supplier $200 | $200 out | ? | ? |
| C. Shop delivers the wedding cake | ? | ? | ? |
| D. Mara's cousin pays $600 for a share of the bakery | ? | ? | ? |
| E. An office takes $90 of pastries, to pay next month | ? | ? | ? |

> [!question] Complete rows B to E. Then find the total money in, and the value of goods handed to customers in week two.

> [!check]- Answer & Why
>
| Event | Changed hands now | Only promised | Money in from |
| --- | --- | --- | --- |
| B | $200 out | Nothing; shop's promise is settled | No money in |
| C | Cake to family | Nothing; shop's promise is settled | No money in today |
| D | $600 to shop | No set repayment; cousin shares in what is left | Owner |
| E | Pastries to office | Office owes $90 | No money in |
>
> **Money in:** $150 + $600 = **$750**.  
> **Goods handed to customers:** $400 cake + $90 pastries = **$490**.
>
> The café's $150 is not a new sale. That bread was counted when it left in week one, and counting it again would count one loaf order twice. The cake brings no new money, yet this is the week the shop earns the $400.

---

### Contrasting Cases

| Case | Now | Promised | What it is |
| --- | --- | --- | --- |
| A software company receives $120 for a year of service starting today | Money | A year of service, owed by the company | Customer money, mostly not yet earned on day one |
| A furniture store delivers a $700 sofa, to be paid next month | Sofa | $700, owed by the customer | A sale with no money yet |
| An investor pays $10,000 for shares | Money | A share of what is left | Owner money, not a sale |
| **Non-example:** an aunt gives the shop owner $50 as a birthday present | Money | Nothing | A gift: no exchange, no loan, no ownership |

Now compare two software companies. Each says, "$50,000 arrived this month."

| Source of the $50,000 | Company North | Company South |
| --- | --- | --- |
| Bank loan | $45,000 | $0 |
| Customers, for service already provided | $5,000 | $38,000 |
| Customers, in advance | $0 | $12,000 |

The headline is identical. North mostly added a promise to repay. South mostly received money for work it has done, and still owes service for $12,000. This does not by itself prove South is healthy, since we know nothing about what it spent. It does show that "money arrived" is not enough to judge a business.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> A lender and an owner each put $1,000 into a shop. What is each one promised? Who is paid first if the shop closes?

> [!check]- Answer & Why  
> The **lender** is promised an agreed repayment, usually with interest. The **owner** is promised no set amount and keeps what is left.
>
> The **lender is paid first**, because "what is left" only exists after amounts owed have been paid. This is why the owner carries more of the risk and also gets the extra if the shop does very well.

> [!question] 2. Discrimination  
> For each, name the money source, or say that no money came in.
>
> - (a) A founder lends her own company $2,000, to be repaid next year.
> - (b) A gym member pays $300 for the coming year.
> - (c) A phone shop hands over a $250 phone, to be paid next month.

> [!check]- Answer & Why
>
> - **(a) Lender.** The repayment promise decides it, even though she is also an owner.
> - **(b) Customer, not yet earned.** The gym still owes a year of access.
> - **(c) No money in.** It is still a sale: the phone is gone and the customer owes $250.

> [!question] 3. Novel transfer  
> A software founder announces, "We pulled in $24,800 this month!" The facts:
>
> - 40 customers each paid $120 in advance for a year of service that starts next month.
> - A bank lent $20,000.
> - The team did a $1,500 setup job for a client this month. The client will pay next month.
>
> Check the $24,800. Then say how much the company earned by delivering something this month.

> [!check]- Answer & Why  
> **Money in:** 40 × $120 = $4,800, and $4,800 + $20,000 = **$24,800**. The number is correct.
>
> **Earned by delivering this month: $1,500.**
>
> None of the money that arrived has been earned yet. The $20,000 must be repaid, and the $4,800 is for service that has not started. The only earned amount has not arrived. A true statement about money received can still give a false impression of how much business was done.

> [!question] 4. Link to your arithmetic  
> In one week, $9,000 came into a shop. Owners put in $2,500, a lender provided $4,000, and customers provided the rest. Of the customers' money, $900 was paid in advance and the remainder was for goods handed over that week. The shop also handed over $700 of goods on credit. What value of goods did it hand over that week?

> [!check]- Answer & Why  
> Let $x$ be the customers' money:
>
> $$
> 2500 + 4000 + x = 9000 \quad\Rightarrow\quad x = 2500
> $$
>
> Goods paid for and handed over: $2500 - 900 = 1600$. Add the credit sales: $1600 + 700 = 2300$.
>
> The answer is **$2,300**. The advance is left out because those goods are still owed. The credit sales are included because those goods have left, even with no money received.

---

### Retention Anchors

**Primitives**

- **Exchange of value:** each side of a trade gives something.
- **Credit:** one side delivers now, the other promises to deliver later.
- **Lender:** provides money for an agreed repayment, usually with interest.
- **Owner or shareholder:** provides money for a share and keeps what is left.

**Causal edges**

- Goods handed over before payment → the customer owes money.
- Payment before goods are handed over → the business owes goods or service.
- Borrowed money arrives → a repayment promise arrives with it.
- Lender is paid ahead of owner → owner takes more risk and gets the remainder.

**Refuted**

- ✗ "No money, no sale." A sale can happen on a promise.
- ✗ "Money in means money earned." It may be borrowed, put in by owners, or paid in advance.

**The three questions:** What changed hands now? What is only promised? If money came in, who gave it and what do they get back?

## Owned, Owed, and Left Over

## Owned, Owed, and Left Over

### Advance Organizer

In the first unit you saw who puts money into a business: **lenders**, who are promised their money back plus interest, and **owners**, who keep what is left.

This unit answers the next question: **how much is left?**

You will make two lists for a food cart, what it holds and what it owes, and work out the owner's share from them. Later work in this course, including spotting numbers that look suspicious, depends on reading these two lists correctly.

> [!question] Entry Prediction  
> Maya runs a food cart. She took a bank loan to help start it. Today she takes $1,000 from her cash box and pays back $1,000 of that loan.
>
> Does her own share of the business **go up, go down, or stay the same**? Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **It stays the same.** The cart has $1,000 less money, but it also owes $1,000 less. The two changes cancel. If you said "down", you probably followed the money leaving the box and not the debt disappearing with it. Worked Example 1 shows this line by line.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete cart

Maya has a wheeled cart, a cooler, a stock of ingredients, and some money in a cash box. She also has two unpaid promises: a bank loan, and a bill from her ingredient supplier, who let her take goods on credit.

#### Step 2: Two labeled lists

Each item is listed at a dollar amount. For the things she bought, we use what they cost.

| What the cart **holds** | Amount | What the cart **owes** | Amount |
| --- | --- | --- | --- |
| Cart | $5,000 | Bank loan | $3,000 |
| Cooler | $1,500 | Unpaid supplier bill | $500 |
| Ingredients | $400 |  |  |
| Money in cash box | $1,600 |  |  |
| **Total held** | **$8,500** | **Total owed** | **$3,500** |

If the cart's things covered exactly these amounts, $3,500 of the $8,500 would be spoken for by the bank and the supplier. The rest is Maya's:

$$
\$8{,}500 - \$3{,}500 = \$5{,}000
$$

#### Step 3: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 225" width="100%" role="img" aria-label="Maya's cart: things held, and claims on them (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Maya's cart: things held, and claims on them (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor" font-size="14" font-weight="bold">Things the cart holds: $8,500</text>  
<rect x="20" y="28" width="329.4" height="40" fill="`#2f6f8f`" />  
<rect x="349.4" y="28" width="98.8" height="40" fill="`#3d7f99`" />  
<rect x="448.2" y="28" width="26.4" height="40" fill="`#62a6c0`" />  
<rect x="474.6" y="28" width="105.4" height="40" fill="`#1f5169`" />  
<text x="184.7" y="53" fill="`#ffffff`" text-anchor="middle">Cart $5,000</text>  
<text x="398.8" y="53" fill="`#ffffff`" text-anchor="middle">Cooler $1,500</text>  
<text x="527.3" y="53" fill="`#ffffff`" text-anchor="middle">Cash $1,600</text>  
<line x1="461.4" y1="68" x2="461.4" y2="77" stroke="currentColor" />  
<text x="461.4" y="90" fill="currentColor" text-anchor="middle">Ingredients $400</text>  
<text x="20" y="120" fill="currentColor" font-size="14" font-weight="bold">Who has a claim on that $8,500</text>  
<rect x="20" y="130" width="197.6" height="40" fill="`#9a4d3a`" />  
<rect x="217.6" y="130" width="32.9" height="40" fill="`#b8694f`" />  
<rect x="250.5" y="130" width="329.5" height="40" fill="`#3f7d4e`" />  
<text x="118.8" y="155" fill="`#ffffff`" text-anchor="middle">Bank loan $3,000</text>  
<text x="415.2" y="155" fill="`#ffffff`" text-anchor="middle">Left over for Maya $5,000</text>  
<line x1="234" y1="170" x2="234" y2="181" stroke="currentColor" />  
<text x="234" y="195" fill="currentColor" text-anchor="middle">Supplier $500</text>  
<text x="20" y="216" fill="currentColor">Red parts are owed. The green part is the remainder.</text>  
</svg>

Notice that the green part does not line up with any one item. It is not "the cash" or "the cart".

#### Step 4: The abstract rule

Now name the three pieces.

- An **asset** is something of value that the business holds or is owed, and expects to use or turn into money. The cart, the cooler, and a customer's written promise to pay are assets.
- A **liability** is something the business owes to someone else: money, goods, or work it is bound to hand over. The bank loan and the supplier bill are liabilities.
- **Equity** is the owner's leftover claim: what remains after liabilities are subtracted from assets.

$$
\text{equity} = \text{assets} - \text{liabilities}
$$

A **claim** here means a right to value. A liability is someone else's claim. Equity is the owner's.

---

### First-Principles Mechanism & Misconceptions

#### Why the owner gets the remainder

The lender's claim is **set by a promise**. If Maya owes $3,000, a broken cooler does not turn that into $2,000, and a good month does not turn it into $4,000. Interest is extra, at whatever was agreed.

The owner was promised no fixed amount. So when the value of the assets changes and the promises do not, the whole change lands on equity.

That gives a three-step method for any event:

```mermaid
flowchart TD
    E["An event happens"] --> H["Step 1: How did total assets change?"]
    E --> O["Step 2: How did total liabilities change?"]
    H --> D["Step 3: Asset change minus liability change"]
    O --> D
    D --> Z["Result is zero: equity is unchanged"]
    D --> N["Result is negative: equity falls"]
    D --> P["Result is positive: equity rises"]
```

#### Worked Example 1: Repaying $1,000 of the loan

| Item | Before | Change | After |
| --- | --- | --- | --- |
| Money in cash box | $1,600 | −$1,000 | $600 |
| Total assets | $8,500 | −$1,000 | $7,500 |
| Bank loan | $3,000 | −$1,000 | $2,000 |
| Total liabilities | $3,500 | −$1,000 | $2,500 |
| **Equity** | **$5,000** | **$0** | **$5,000** |

1. **Assets fall by $1,000** because the money is no longer in the box.
2. **Liabilities fall by $1,000** because that part of the promise has been kept.
3. **Equity is unchanged** because $7,500 − $2,500 is still $5,000.

#### Worked Example 2: The cooler is ruined

Start again from Maya's original lists. The cooler is destroyed, it cannot be repaired or sold, and nobody will pay her for it.

| Item | Before | Change | After |
| --- | --- | --- | --- |
| Cooler | $1,500 | −$1,500 | $0 |
| Total assets | $8,500 | −$1,500 | $7,000 |
| Total liabilities | $3,500 | $0 | $3,500 |
| **Equity** | **$5,000** | **−$1,500** | **$3,500** |

1. **Assets fall by $1,500** because the cooler no longer has value to the business.
2. **Liabilities do not change** because no promise was cancelled. Even if the bank loan paid for that cooler, the loan is still owed.
3. **Equity falls by $1,500**, so the owner absorbs the whole loss.

#### Your turn: faded examples

> [!question] Faded Example 1  
> From the original lists, Maya borrows $2,000 more and puts it in the cash box.
>
> Total assets become $10,500. Total liabilities become ____. Equity becomes ____.

> [!check]- Answer & Why  
> Liabilities become **$5,500** and equity stays **$5,000**. The new money is matched by a new promise to return it. Borrowing makes the cart hold more without making Maya's share any bigger.

> [!question] Faded Example 2  
> From the original lists, Maya pays the bank $60 of **interest**, the fee for borrowing. It comes out of the cash box and was not already listed as owed. The loan itself stays at $3,000.
>
> Find total assets, total liabilities, and equity.

> [!check]- Answer & Why  
> Assets are **$8,440**, liabilities are **$3,500**, equity is **$4,940**. Money left, but no listed debt got smaller. Compare this with Worked Example 1: repaying the **borrowed amount** leaves equity alone, while paying the **fee for borrowing** reduces it.

#### Misconception 1: "Equity is a pot of cash set aside for the owner"

**Predict.** Maya's equity is $5,000. Can she open the cash box and take out $5,000?

**Refute.** No. The box holds $1,600. No other box holds the rest.

**Repair.** Equity is a **result of subtraction**, not an object. It is a claim on the collection as a whole, and that value may be sitting in a cart or a cooler. A business can have large equity and very little money available to spend.

#### Misconception 2: "Repaying a loan makes the owner poorer"

**Predict.** After handing $1,000 to the bank, is Maya $1,000 worse off?

**Refute.** Worked Example 1 shows equity at $5,000 both before and after.

**Repair.** She gave up $1,000 of money and got rid of $1,000 of debt. She does have less money for buying ingredients, which can matter a great deal. But having less money in the box and having a smaller share are different things.

#### Where the rule needs care

- **The remainder can be negative.** If assets are $3,000 and liabilities are $3,500, equity is −$500: the cart's assets fall $500 short of its debts. Whether the owner must cover that personally depends on how the business is legally set up.
- **Equity is not a sale price.** The cart is listed at $5,000, but a buyer might offer more or less for it, or for the whole business.
- **Not everything useful is listed.** Maya's cooking skill may bring customers back, but it does not appear as an item on her list of assets.

---

### Contrasting Cases

#### Three carts

| Cart | Assets | Liabilities | Equity | Equity after losing $1,500 of assets |
| --- | --- | --- | --- | --- |
| Maya | $8,500 | $3,500 | $5,000 | $3,500 |
| Ben | $12,000 | $10,500 | $1,500 | $0 |
| Lia | $4,000 | $0 | $4,000 | $2,500 |

Ben's cart holds the **most**, yet his equity is the **smallest**. A large collection of equipment says little about the owner's share until you see what is owed. The same $1,500 loss that Maya and Lia survive with room to spare wipes out Ben's entire share.

#### Same $500, different effects

Each row is a separate event.

| Event | Assets | Liabilities | Equity |
| --- | --- | --- | --- |
| Borrow $500 from a bank | +$500 | +$500 | no change |
| Maya adds $500 of her own savings | +$500 | no change | +$500 |
| Buy a $500 grill with cash box money | no change | no change | no change |
| Buy a $500 grill, pay the seller later | +$500 | +$500 | no change |
| $500 is stolen and not recovered | −$500 | no change | −$500 |

In row 3, one asset (money) is swapped for another (a grill), so the total does not move.

#### Non-example

A bank **offers** to lend Maya $5,000, and she has not accepted. This is neither an asset nor a liability. She holds no new money and owes nothing. An offer changes none of the totals.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a ruined cooler lower the owner's equity but leave the bank loan unchanged?

> [!check]- Answer & Why  
> The loan is a promise to return a set amount, and damaging an item does not change that promise. The owner's claim is only what remains after debts. Assets fell and liabilities did not, so the remainder fell by the full amount.

> [!question] 2. Discrimination  
> Label each as **asset**, **liability**, **equity**, or **none**:  
> (a) a caterer's customer still owes the cart $200  
> (b) the cart still owes its gas seller $200  
> (c) a cousin says he might buy $200 of food someday  
> (d) what remains for the owner after debts are subtracted

> [!check]- Answer & Why  
> (a) **Asset**: the cart is owed money. (b) **Liability**: the cart owes money. (c) **None**: a "might" creates no item held and no promise to pay. (d) **Equity**: the leftover claim. The test for (a) and (b) is the direction of the promise.

> [!question] 3. Novel transfer  
> A laundry shop holds washers ($6,000), soap ($200), money ($900), and a hotel's promise to pay $100. It owes a $4,000 loan and a $300 electricity bill.
>
> First find equity. Then the shop pays the electricity bill. After that, a washer listed at $2,000 burns out and is worthless. Find equity after each event.

> [!check]- Answer & Why  
> **Start:** assets $7,200 − liabilities $4,300 = **$2,900**.  
> **Bill paid:** assets $6,900 − liabilities $4,000 = **$2,900**. Money and debt fell together.  
> **Washer lost:** assets $4,900 − liabilities $4,000 = **$900**. An asset fell and no debt did.

> [!question] 4. Spiral link: lenders and owners  
> Continue from question 3. The shop then loses another $1,500 of assets. What is equity now, and what does this mean for the lender who was promised $4,000?

> [!check]- Answer & Why  
> Assets are $3,400 and liabilities are still $4,000, so equity is **−$600**. The owner's share absorbed losses first, which follows from the owner keeping only what is left. Once that share is used up, the lender is at risk: the promise is still $4,000, but the shop's listed assets cover only $3,400. This is why a lender cares how large the owner's share is.

---

### Retention Anchors

**Primitives**

- **Asset:** value the business holds or is owed.
- **Liability:** what the business owes others.
- **Equity:** assets minus liabilities, the owner's leftover claim.

**Causal edges**

- Borrow money → assets up, liabilities up → equity unchanged.
- Repay the borrowed amount → assets down, liabilities down → equity unchanged.
- Pay interest not already listed as owed → assets down → equity down.
- Lose or ruin an asset → assets down, liabilities unchanged → equity down.
- Owner adds own money → assets up, liabilities unchanged → equity up.

**Refuted misconceptions**

- ✗ Equity is a pot of cash. ✓ It is a remainder, possibly tied up in equipment.
- ✗ Repaying a loan makes the owner poorer. ✓ Money and debt fall by the same amount.
- ✗ More assets means a bigger owner's share. ✓ Subtract liabilities first.

## Snapshots and Spans

## Snapshots and Spans

**Refresher:** an *asset* is something owned that has value, a *liability* is something owed, and *equity* is the owner's leftover claim after what is owed has been covered.

### Advance Organizer

You can already sort things into owned, owed and left over. The next question is **when** a figure is true.

Some figures in a business report describe one moment. Others add up what happened over a stretch of time. They can look identical, such as two amounts in dollars on the same page, but they answer different questions.

Judging whether a business is healthy, or whether its report is painting too rosy a picture, starts with this sorting. Label each figure first, then compare.

> [!question] Entry Prediction  
> A shop's report says: **"Cash, 31 December 2026: $50,000."**  
> How much money did the shop bring in during 2026?  
> A. Exactly $50,000  
> B. At least $50,000  
> C. The figure does not say
>
> Pick one and give your reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The figure says what the shop had on one date. The shop might have started the year with $60,000 and brought in very little. It might also have brought in $900,000 and paid most of it out. B is tempting, but some or all of the $50,000 may have been there before 2026 began.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a coffee shop's cash box

Suppose a coffee shop keeps all its money in one box.

- At closing time on 31 December 2025, you count **$500** in it.
- All through 2026, customers pay money in, **$95,000** altogether.
- All through 2026, money is paid out for beans, rent and wages, **$94,700** altogether.
- At closing time on 31 December 2026, you count **$800**.

To get the $500 or the $800, you look **once**. To get the $95,000, you have to keep watching all year and add up every payment.

#### Representational: the same facts on a timeline

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Timeline of two snapshots and two spans (svg_diagram)">  
<title>Timeline of two snapshots and two spans (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="260" rx="8" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Snapshots are points. Spans have length. (svg_diagram)</text>  
<line x1="100" y1="110" x2="540" y2="110" stroke="`#333333`" stroke-width="3" />  
<circle cx="100" cy="110" r="9" fill="`#1d4ed8`" />  
<circle cx="540" cy="110" r="9" fill="`#1d4ed8`" />  
<text x="100" y="62" text-anchor="middle" font-size="13" fill="`#1d4ed8`">SNAPSHOT</text>  
<text x="100" y="80" text-anchor="middle" font-size="13" fill="`#111111`">box holds 500</text>  
<text x="100" y="135" text-anchor="middle" font-size="12" fill="`#111111`">31 Dec 2025</text>  
<text x="540" y="62" text-anchor="middle" font-size="13" fill="`#1d4ed8`">SNAPSHOT</text>  
<text x="540" y="80" text-anchor="middle" font-size="13" fill="`#111111`">box holds 800</text>  
<text x="540" y="135" text-anchor="middle" font-size="12" fill="`#111111`">31 Dec 2026</text>  
<path d="M100 150 L100 165 L540 165 L540 150" fill="none" stroke="`#b45309`" stroke-width="3" />  
<text x="320" y="185" text-anchor="middle" font-size="13" fill="`#b45309`">SPAN: 95,000 paid in during 2026</text>  
<path d="M100 195 L100 210 L540 210 L540 195" fill="none" stroke="`#b45309`" stroke-width="3" />  
<text x="320" y="230" text-anchor="middle" font-size="13" fill="`#b45309`">SPAN: 94,700 paid out during 2026</text>  
<text x="320" y="250" text-anchor="middle" font-size="12" fill="`#111111`">All amounts are in dollars</text>  
</svg>

#### Abstract: three terms and one rule

- A **balance at an instant**, also called a **stock**, is how much there is at one moment. We will call it a **snapshot**. Here "stock" does not mean shares in a company or goods on a shelf.
- **Activity over a period**, also called a **flow**, is the total of what happened between a start and an end. We will call it a **span**.
- A **reporting period** is the stretch of time a report covers, such as 1 January to 31 December 2026. It might also be one month or three months.

**The rule:** a snapshot needs **one date**. A span needs **a start and an end**.

A report may write "for the year ended 31 December 2026." That shows only one date, but the words "for the year" tell you the start: it is a span.

```mermaid
flowchart TD
    A["A figure and its label"] --> B{"Could you measure it at one frozen instant?"}
    B -- Yes --> C["SNAPSHOT: ask 'on what date?'"]
    B -- No --> D{"Is it a total of what happened between a start and an end?"}
    D -- Yes --> E["SPAN: ask 'from when to when?'"]
    D -- No --> F["Neither, or unclear: read the label again"]
```

#### Worked Example: a subscription software business

This company rents out software for a regular fee. A customer who is signed up is a *subscriber*.

| Line in the report | Figure | Label | Why |
| --- | --- | --- | --- |
| Money in the bank, 31 Dec 2026 | $70,000 | Snapshot | It can be checked at that one moment. |
| Money paid in by customers, 2026 | $500,000 | Span | Payments must be added up across the year. |
| Subscribers, 31 Dec 2026 | 1,200 | Snapshot | It is a head count on one date. |
| New sign-ups, 2026 | 900 | Span | Each sign-up is an event during the year. |
| Owed to a lender, 31 Dec 2026 | $100,000 | Snapshot | It is the debt still there on that date. |
| Interest paid to the lender, 2026 | $8,000 | Span | It totals the payments made during the year. |

Now suppose there were **1,000 subscribers on 31 December 2025**, and work through a comparison.

1. **Match the kinds.** The counts of 1,000 and 1,200 are both snapshots of the same thing, so they can be compared.
2. **State only what they show.** There were 200 more subscribers at the end of 2026 than at the end of 2025.
3. **Check the headline.** "900 new sign-ups!" is a span. It is not the same as the difference of 200.
4. **Ask what explains the gap.** If 900 joined and the count is only 200 higher, many subscribers must also have left. The two snapshots alone would never have shown that.

A large number of new sign-ups can therefore sit beside a much smaller rise in subscribers. Both figures are correct, and each answers a different question.

#### Faded Example: a bicycle shop

| Line | Figure |
| --- | --- |
| Bicycles in the storeroom, 31 Dec 2025 | 25 |
| Bicycles delivered to the shop, 1 Jan to 30 Jun 2026 | 150 |
| Bicycles in the storeroom, 30 Jun 2026 | 40 |
| Owed to the bicycle supplier, 30 Jun 2026 | $12,000 |
| Paid to the bicycle supplier, 1 Jan to 30 Jun 2026 | $66,000 |

> [!question] Step 1: label the lines  
> The first line is a snapshot, because it is a count on one date. Label the other four, and name the reporting period for the spans.

> [!check]- Answer & Why
>
> - 150 delivered: **span**, since deliveries are events added up over time.
> - 40 in the storeroom: **snapshot**, a count on one date.
> - $12,000 owed: **snapshot**, the debt still there on 30 June.
> - $66,000 paid: **span**, a total of payments.
>
> The reporting period is **1 January to 30 June 2026**, which is six months. A period does not have to be a year.

> [!question] Step 2: compare  
> A manager says, "The storeroom shows that only 15 bicycles were delivered." What is right, and what is wrong?

> [!check]- Answer & Why  
> It is right that the storeroom held **15 more** bicycles on 30 June than on 31 December. It is wrong that only 15 were delivered: the delivery figure is 150. The difference between two snapshots does not record the total activity between them, because bicycles can arrive and leave many times in six months.

### First-Principles Mechanism & Misconceptions

#### Why the two kinds behave differently

At a single instant, nothing has time to *happen*. You can only see what is *there*. Activity needs a stretch of time.

A balance also keeps no diary. Receiving $1,000 and then paying out $1,000 leaves the balance where it began. So does doing nothing at all.

This affects what you may add:

- **Spans of the same kind, from periods that do not overlap, can be added.** Money paid in from January to March plus money paid in from April to June gives the amount for January to June.
- **Snapshots from different dates should not be added.** If you have $800 on Monday and the same $800 on Tuesday, you do not have $1,600.

#### Misconception: "Lots of cash at year-end means lots of cash brought in that year"

**Predict.** Three shops each report $50,000 in the bank on 31 December 2026. Did they have similar years?

**Refute.** Look behind the snapshot.

|  | Shop A | Shop B | Shop C |
| --- | --- | --- | --- |
| In the bank, 31 Dec 2025 | $60,000 | $5,000 | $10,000 |
| Paid in by customers, 2026 | $400,000 | $90,000 | $120,000 |
| Borrowed, 2026 | $0 | $0 | $45,000 |
| Paid out, 2026 | $410,000 | $45,000 | $125,000 |
| **In the bank, 31 Dec 2026** | **$50,000** | **$50,000** | **$50,000** |

The final line matches, but the years do not:

- **Shop A** handled far more customer money than the others, yet ended with less in the bank than it started with.
- **Shop B** received much less than A, yet ended $45,000 higher than it started.
- **Shop C** borrowed its $45,000 on 29 December and repaid it on 4 January 2027. Had the loan arrived on 4 January instead, with everything else unchanged, the year-end figure would have been $5,000.

**Repair.** Say "the shop **had** $50,000 on 31 December." Do not say it "**brought in** $50,000 during 2026." To learn what came in, find a span figure, and check where the money came from, since borrowed money must be paid back.

#### A warning sign: activity clustered around the date

A snapshot can be accurate for its date and still give a poor picture of ordinary days, as with Shop C. Large borrowing just before the date and repayment just after it is worth questioning.

This has happened on a huge scale. The US bank Lehman Brothers, which failed in 2008, had temporarily moved about $50 billion of assets off its records around a reporting date and taken them back days later. It treated this as allowed under accounting rules. A court-appointed examiner reported in 2010 that the practice gave a misleading picture. Following a rulebook does not by itself guarantee that a snapshot is representative.

#### Boundary cases

- **"Year-end cash"** contains the word *year* but is a snapshot. It means cash at the instant the year ends.
- **"Highest bank balance during 2026"** is a balance at one instant, picked out by searching the whole year. Keep both facts in the label.
- **A brand-new business** that started with nothing still cannot treat its ending balance as the amount brought in, because it may have paid money out along the way.

### Contrasting Cases

| Setting | Snapshot | Span | Neither |
| --- | --- | --- | --- |
| Retail shop | Coats on the rack on 1 March | Coats delivered during March | Target for coat deliveries next March |
| Software subscriptions | Subscribers on 30 June | Cancellations from April to June | Average subscriber count from April to June |
| Borrowing | Amount owed on 31 December | Amount borrowed during the year | The date the loan must be repaid |

A target is a hope, not a record. An average summarizes many snapshots, so it is neither one balance nor a total of activity. A repayment date is a date, not an amount.

| Comparison | It can say | It cannot say by itself |
| --- | --- | --- |
| Snapshot with snapshot, same item | How much higher or lower the later one is | What happened in between |
| Span with span, same activity, equal lengths | Which period had more of that activity | How much was on hand on any date |
| Snapshot with span | How the two sizes look side by side | That one equals, contains or proves the other |

For example, a business may have $20,000 in the bank on 31 December and have paid $240,000 in wages during the year. You can say the balance is much smaller than the year's wage bill. You cannot say the wages went unpaid, since money also came in during the year.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can't a year-end balance tell you how much money came in during the year?

> [!check]- Answer & Why  
> A balance records only what is there at one instant. It does not record the starting amount or the activity that led there. Very different years, with different amounts received, paid out and borrowed, can finish at the same balance.

> [!question] 2. Discrimination  
> A shop received $300,000 from customers during 2026 and $90,000 from 1 January to 31 March 2027. Someone says, "Money from customers has collapsed." Is that comparison fair?

> [!check]- Answer & Why  
> No. Both figures are spans of the same activity, but one covers twelve months and the other three. A longer period has more time to collect payments. A better comparison is with January to March 2026.

> [!question] 3. Novel transfer  
> A gym announces: "We have $2,000,000 in the bank on 31 December 2026, proof that members paid us $2,000,000 this year." You learn that it had $1,900,000 a year earlier and borrowed $1,500,000 on 28 December 2026. What can you conclude, and what would you ask for?

> [!check]- Answer & Why  
> The $2,000,000 is a **snapshot**, so it does not show what members paid during 2026. It is $100,000 higher than the year-earlier snapshot. The late loan also had a large effect on the figure.
>
> Ask for the **span** figures: money paid in by members and money paid out during 2026. Also ask when the loan must be repaid. A late loan is a reason to look closer, not proof of dishonesty.

> [!question] 4. Spiral link: owned, owed and left over  
> On 31 December a business owns things worth $90,000 and owes $35,000. During the year it paid $3,000 in interest. What is the owner's leftover claim, and which of these figures are snapshots?

> [!check]- Answer & Why  
> The leftover claim is $90,000 − $35,000 = **$55,000** on 31 December. What is owned, what is owed and what is left over are all **snapshots**, because each describes where things stand on that date. The $3,000 of interest is a **span**, because it totals payments made during the year.

### Retention Anchors

**Primitives**

- **Snapshot (stock):** how much there is at one instant.
- **Span (flow):** the total activity between a start and an end.
- **Reporting period:** the stretch of time a report covers.

**Causal links**

- A balance keeps no diary → a snapshot cannot reveal the activity behind it.
- A longer period allows more activity → compare spans of equal length.
- A snapshot depends on its date → activity just before or after the date deserves a look.

**Refuted misconception**

- ~~A large year-end cash balance means that much cash was brought in during the year.~~ It shows only what was there at year-end, which may include money from earlier years or from a loan.

**One habit:** before using any figure, ask, **"On what date, or from when to when?"**

## Running Tallies and Negative Numbers

## Running Tallies and Negative Numbers

### Advance Organizer

**Goal.** Given any three terms of a running tally, you will find the fourth. You will also read figures in parentheses, such as (400), correctly.

**Refresher.** A balance is a snapshot at one instant (a stock), activity builds up over a span of time (a flow), and you can add and subtract both as ordinary numbers.

**When this applies.** Use it when one quantity is carried from the start of a period to its end and changes along the way. Examples are subscribers, stores open, bikes owned or the amount owed on a loan.

**Why it matters.** A company report may show you where a balance started and ended. Those two numbers can hide most of what happened in between.

> [!question] Entry Prediction
>
> 1. A software company has 50,000 subscribers on 1 January and 50,200 on 31 December. A manager says, "Quiet year. Very little happened." How many people joined during the year?
> 2. A column in a report reads: 900, then (250), then 100, then (50). What is its total?

> [!check]- Answer & Why
>
> 1. **You cannot tell.** At least 200 joined. It could be 200 joiners and nobody leaving, or 18,000 joiners and 17,800 leaving. The two snapshots show only the difference.
> 2. **700.** Parentheses mark amounts to take away: $900 - 250 + 100 - 50 = 700$. If you got 1,300, you added every figure and ignored the parentheses.

### Conceptual Why: A Balance Is a Water Level

A balance changes only when something adds to it or takes from it. Picture a bathtub with the tap running and the drain open.

<!-- tapestry-visual:start id=ch00.it04.v1 -->
![Bathtub with a strong stream from the tap and a strong stream out the drain, while the opening and closing water levels are almost identical.](Attachments/ch00_it04_v1.jpg)
*Nearly the same level, yet plenty of water passed through.*
<!-- tapestry-visual:end id=ch00.it04.v1 -->

The **opening level** and **closing level** are snapshots. The **tap** (increases) and **drain** (decreases) are flows. Similar levels tell you the two flows were nearly equal. They do not tell you the flows were small.

The analogy has limits. A tub cannot go below empty, but some balances can go below zero. A report may also list several kinds of increases and decreases, not just one tap and one drain.

### The Roll-Forward

A **roll-forward** is a running tally that carries a balance from the start of a period to its end:

$$
\text{opening} + \text{increases} - \text{decreases} = \text{closing}
$$

```mermaid
flowchart LR
  O["Opening balance<br/>snapshot at start"] --> C["Closing balance<br/>snapshot at end"]
  I["Increases<br/>flow during period"] -->|add| C
  D["Decreases<br/>flow during period"] -->|subtract| C
  C -.->|becomes| N["Next period's<br/>opening balance"]
```

The last arrow matters. The end of 31 December and the start of 1 January are the same instant for practical purposes, so one period's closing balance is the next period's opening balance.

### Reading Parentheses

In financial tables, **parentheses around a number usually mean it is negative**. In a column you are totaling, subtract it.

Here is the "quiet year", next to a second company with the same start and end.

| Subscribers, Year 1 | Company A | Company B |
| --- | --- | --- |
| Opening, 1 January | 50,000 | 50,000 |
| Joined | 18,000 | 500 |
| Cancelled | (17,800) | (300) |
| **Closing, 31 December** | **50,200** | **50,200** |

Check Company A: $50{,}000 + 18{,}000 - 17{,}800 = 50{,}200$.

Two measures describe the year, and they answer different questions:

| Measure | How to find it | Company A | Company B |
| --- | --- | --- | --- |
| **Net change** (where you ended up) | closing − opening | 200 | 200 |
| **Total activity** (how much happened) | increases + decreases | 35,800 | 800 |

Company A recorded 35,800 joinings and cancellations to end up only 200 higher. It had to win 18,000 sign-ups largely to replace the people walking out. **A balance that barely changed can have had enormous activity.**

### Worked Example: Finding a Missing Term

A retail chain reports on its loan for one year. Repayments are not shown.

| Loan owed (dollars) | Amount |
| --- | --- |
| Opening, 1 January | 800,000 |
| New borrowing | 450,000 |
| Repayments | ? |
| Closing, 31 December | 830,000 |

**Step 1: Name the balance and the period.** It is the amount owed (a liability), over one year. *Why:* all four terms must describe the same thing over the same span.

**Step 2: Sort each line.** Borrowing raises what is owed. Repaying lowers it. *Why:* the direction comes from the effect on *this* balance, not from whether the event sounds good or bad.

**Step 3: Write the tally with a letter for the unknown.**

$$
800{,}000 + 450{,}000 - R = 830{,}000
$$

*Why:* one equation with one unknown can be solved.

**Step 4: Solve.**

$$
1{,}250{,}000 - R = 830{,}000 \quad\Rightarrow\quad R = 420{,}000
$$

**Step 5: Check.** $800{,}000 + 450{,}000 - 420{,}000 = 830{,}000$. A repayment size should also not come out negative. *Why:* a negative size means a line was sorted or copied wrongly, or something is missing.

**Step 6: Report in the table's style.** Repayments appear as **(420,000)**. The loan rose by only 30,000, while 870,000 of borrowing and repaying took place.

The same equation rearranges to find any one term:

| Missing term | Rearranged tally |
| --- | --- |
| Closing | opening + increases − decreases |
| Opening | closing − increases + decreases |
| Increases | closing − opening + decreases |
| Decreases | opening + increases − closing |

### Faded Example

Company A reports its second year.

| Subscribers, Year 2 | Company A |
| --- | --- |
| Opening, 1 January | ? |
| Joined | ? |
| Cancelled | (21,000) |
| Closing, 31 December | 49,900 |

> [!question] Fill the Gaps
>
> 1. Opening = ______ (Where does it come from?)
> 2. Tally: ______ + $J$ − ______ = ______
> 3. $J$ = ______
> 4. Net change = ______, written in table style as ______
> 5. Total activity = ______

> [!check]- Answer & Why
>
> 1. **50,200.** Year 1's closing snapshot is Year 2's opening snapshot.
> 2. $50{,}200 + J - 21{,}000 = 49{,}900$. The cancellation enters as one subtraction of 21,000.
> 3. $J = 49{,}900 - 50{,}200 + 21{,}000 = \mathbf{20{,}700}$. Check: $50{,}200 + 20{,}700 - 21{,}000 = 49{,}900$.
> 4. $49{,}900 - 50{,}200 = -300$, written **(300)**. The balance fell.
> 5. $20{,}700 + 21{,}000 = \mathbf{41{,}700}$. More people joined than in Year 1, yet the company ended lower because cancellations rose by even more.

### Boundary Conditions & Failure Modes

**1. Subtracting twice.** The formula already has a minus sign before "decreases". Choose one method:

- Use the formula with the size of the decrease: $900 - 250$.
- Add the signed figures as printed: $900 + (-250)$.

Writing $900 - (-250)$ turns a decrease into an increase and gives 1,150 instead of 650.

**2. Not every parenthesis is a negative number.** "(note 4)" points to an explanation. "(dollars in thousands)" means each money figure stands for 1,000 times what is printed. In a math expression, parentheses group steps. Also, some tables print decreases as plain numbers under a label such as "Repayments", so read the labels.

**3. Two unknowns.** If increases and decreases are both missing, you can find only their difference. Total activity stays hidden.

**4. A missing line.** A retail chain shows 120 stores at the start, 15 opened, (9) closed and 131 at the end. The tally gives 126, leaving 5 unexplained. Perhaps stores were taken over from another chain, or a figure is wrong. Do not quietly force it to fit. Record the gap and look for its cause.

**5. Mismatched terms.** Do not combine a full year's opening balance with three months of activity, or a count of loans with dollars owed.

**6. Balancing is not proof.** A tally can add up even when its figures are wrong, for example if two errors cancel. Arithmetic shows that the numbers agree with each other, not that the events happened.

**Below zero.** An owner's leftover claim shown as (5,000) is negative: what the business owes exceeds what it owns by 5,000. A negative count of stores or subscribers, however, signals an error.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A furniture chain reports the following.
>
| Loan owed (dollars in thousands) | Amount |
| --- | --- |
| Opening | ? |
| New borrowing | 2,400 |
| Repayments | (3,100) |
| Closing | 5,300 |
>
> Find the opening balance, the net change in table style and the total activity in full dollars.

> [!check]- Answer & Why
>
> - **Opening:** $O + 2{,}400 - 3{,}100 = 5{,}300$, so $O = 6{,}000$, meaning $6,000,000.
> - **Net change:** $5{,}300 - 6{,}000 = -700$, written **(700)**. The amount owed fell by $700,000.
> - **Total activity:** $2{,}400 + 3{,}100 = 5{,}500$, meaning **$5,500,000**.
>
> **Why:** To undo a year, remove what was added and restore what was taken away. The heading "in thousands" applies to every money figure.

> [!question] Transfer: The Bike-Share Fleet  
> A bike-share company says, "Our fleet barely changed in March, so we lost very few bikes."
>
| Bikes | March | April |
| --- | --- | --- |
| Opening | 2,000 | 2,050 |
| Bought | 600 | 100 |
| Scrapped | ? | (80) |
| Closing | 2,050 | 2,010 |
>
> 1. Test the March claim.
> 2. Check April. What can you conclude, and what can you not?

> [!check]- Answer & Why
>
> 1. **The claim is false.** $2{,}000 + 600 - S = 2{,}050$, so $S = 550$. The fleet rose by only 50 because most of the 600 purchases replaced scrapped bikes. This assumes the table lists every kind of change.
> 2. The tally predicts $2{,}050 + 100 - 80 = 2{,}070$, but the report shows 2,010. **60 bikes are unexplained.** You can conclude that the listed lines do not account for the closing figure. You cannot conclude why. Theft, an omitted line, a counting error or deliberate misreporting are possibilities to investigate, not findings.

### Retention Anchors

**Decision triggers**

- You see a start and an end: ask, "What went in and what went out?"
- You see one blank in a tally: rearrange and solve.
- You see (number): check the heading and label, then treat an amount as negative.

**Invariants**

- Opening + increases − decreases = closing.
- This period's closing is the next period's opening.
- All terms share one unit and fit one period.

**Error traps**

- "The balance barely moved, so little happened."
- Subtracting a parenthesized figure twice.
- Forcing an unexplained gap into a known line.
- Treating a tally that adds up as proof that it is true.

## Percentages, Ratios, and Growth

## Percentages, Ratios, and Growth

### Advance Organizer

**Goal.** By the end of this unit you can name the **base** behind any percentage, turn totals into amounts per single unit, work a growth rate forwards and backwards, and explain why a 50% fall followed by a 50% rise does not get you back to the start.

**What you need.** You need basic arithmetic with whole numbers and decimals, and the ability to rearrange an equation to find one unknown.

**When this applies.** Use it whenever a company reports a claim such as "up 40%", "costs are 20% of the total", or "$9 per box".

Three ideas do the work:

| Idea | Question it answers | Example |
| --- | --- | --- |
| **Percent of a base** | How big is this part compared with that whole? | 30 of 200 customers is 15% |
| **Per-unit ratio** | How much is there for each one? | $600 over 50 boxes is $12 per box |
| **Percentage change** | How far did it move from where it started? | 80 to 100 is a 25% rise |

A **ratio** is one number divided by another. The **base** is the number you compare against, which usually goes on the bottom of the division.

> [!question] Entry Prediction  
> Write down both answers before opening the key.
>
> 1. A shop has 800 orders in January. Orders fall 50% in February, then rise 50% in March. How many orders are there in March?
> 2. Another shop says, "Orders are up 25%, to 2,500." Were last year's orders 1,875?

> [!check]- Answer & Why
>
> 1. **600, not 800.** The fall is 50% of 800, which removes 400 and leaves 400. The rise is 50% of **400**, which adds only 200. The same percentage was applied to two different bases.
> 2. **No, they were 2,000.** The 25% was measured on last year's number, not on 2,500. Check it: 25% of 2,000 is 500, and 2,000 + 500 = 2,500. Taking 25% off 2,500 uses the wrong base.

### Conceptual Why + Worked Example

#### Why the base comes first

**Percent** means "per hundred". It rescales any base to 100 so that different sizes can be compared.

$$
\text{percent} = \frac{\text{part}}{\text{base}} \times 100\%
$$

The same equation can be rearranged to find whichever piece is missing. Suppose a lender charges 6% interest per year on an $8,000 loan, with the balance unchanged all year.

- **Find the part:** $0.06 \times 8{,}000 = 480$, so the interest is $480.
- **Find the rate:** $480 \div 8{,}000 = 0.06$, which is 6%.
- **Find the base:** $480 \div 0.06 = 8{,}000$, so the loan is $8,000.

A **per-unit ratio** divides a total by a count: $480 over 12 months is $40 **per month**. Always keep the "per what" label, because a number without it cannot be interpreted.

#### Why growth multiplies

**Percentage change** always uses the **old** value as its base:

$$
\text{change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\%
$$

Call the change $g$, written as a decimal. The new value is the old value plus $g$ times the old value:

$$
\text{new} = \text{old} \times (1 + g)
$$

- **Forwards:** multiply. A 10% rise on 7,000 is $7{,}000 \times 1.10 = 7{,}700$.
- **Backwards:** divide. If 7,700 is the result of a 10% rise, the start was $7{,}700 \div 1.10 = 7{,}000$.
- **A fall:** $g$ is negative. A 10% fall multiplies by $0.90$. Reports may show it in parentheses, as (10%).

```mermaid
flowchart TD
    A["Name the base: percent OF what, or change FROM what?"] --> B{"What is asked?"}
    B -->|"Share of a whole"| C["part ÷ base"]
    B -->|"Amount for each one"| D["total ÷ count, keep the unit label"]
    B -->|"Size of a change"| E["(new − old) ÷ old"]
    B -->|"Value after a change"| F["old × (1 + g)"]
    B -->|"Value before a change"| G["new ÷ (1 + g)"]
    B -->|"Gap between two percents"| H["subtract: percentage points"]
```

#### Worked example: a fast-growing meal-kit company

Harbor Kits sells meal boxes by **subscription**, meaning customers sign up to receive boxes repeatedly. Each column below is one **quarter**, a three-month reporting period. "Order value" is the total price of all boxes delivered in the quarter.

| Harbor Kits | Quarter 1 | Quarter 2 |
| --- | --- | --- |
| Subscribers at start | 4,000 | 5,000 |
| Subscribers who joined | 2,000 | 3,500 |
| Subscribers who left | (1,000) | (1,500) |
| Subscribers at end | 5,000 | 7,000 |
| Boxes delivered | 30,000 | 42,000 |
| Order value | $1,500,000 | $1,890,000 |
| Delivery cost | $240,000 | $378,000 |

The headline says **"Subscribers up 40%!"** Test what that does and does not show.

**Step 1: Check the roll-forward.** $5{,}000 + 3{,}500 - 1{,}500 = 7{,}000$.  
*Why:* if opening, increases, decreases and closing do not agree, every ratio built on them is suspect.

**Step 2: Compute the change in each total, with Quarter 1 as the base.**

- Subscribers at end: $(7{,}000 - 5{,}000) \div 5{,}000 = 40\%$
- Boxes: $(42{,}000 - 30{,}000) \div 30{,}000 = 40\%$
- Order value: $(1{,}890{,}000 - 1{,}500{,}000) \div 1{,}500{,}000 = 26\%$

*Why:* boxes rose 40% but their value rose only 26%, so something changed for each box.

**Step 3: Convert totals to amounts per box.**

| Per box | Quarter 1 | Quarter 2 | Change |
| --- | --- | --- | --- |
| Order value | $50 | $45 | (10%) |
| Delivery cost | $8 | $9 | 12.5% |

*Why:* a total can rise just because there are more boxes. Dividing by the box count removes that effect of size.

**Step 4: Compute shares within each quarter.**

- Delivery cost as a share of order value: $240{,}000 \div 1{,}500{,}000 = 16\%$, then $378{,}000 \div 1{,}890{,}000 = 20\%$.
- Leavers as a share of starting subscribers: $1{,}000 \div 4{,}000 = 25\%$, then $1{,}500 \div 5{,}000 = 30\%$.

*Why:* each share uses its own quarter's base. The second one divides a flow (leaving, over the quarter) by a stock (subscribers at the starting instant).

**Step 5: Say how the shares moved, using the right words.**

Delivery cost went from 16% to 20% of order value. That is:

- a rise of **4 percentage points** ($20 - 16$), the plain gap between two percentages;
- a rise of **25 percent** ($4 \div 16$), the change measured against the starting 16%.

Both are correct, and they are **not interchangeable**. "Delivery cost share rose 4%" would wrongly suggest that 16% became about 16.6%.

**Verdict.** The 40% growth is real. Over the same period, each box was worth 10% less, cost 12.5% more to deliver, and a larger share of starting subscribers left. **A growing total does not show that each unit is getting better.** These figures alone do not settle the company's overall health, but they tell you the headline is not enough.

#### Why a fall and a rise do not cancel

(svg_diagram) The rise is measured on a smaller base than the fall.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" width="100%" role="img" aria-label="Bars showing 100 falling to 50, then rising to 75, still 25 below the start">  
 <title>(svg_diagram) A 50% fall then a 50% rise</title>  
 <line x1="20" y1="200" x2="500" y2="200" stroke="currentColor" stroke-width="1" />  
 <line x1="130" y1="40" x2="490" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="6 5" />  
 <rect x="40" y="40" width="90" height="160" fill="`#4f7fd9`" />  
 <rect x="215" y="120" width="90" height="80" fill="`#d9823b`" />  
 <rect x="390" y="80" width="90" height="120" fill="`#3f9b6d`" />  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="85" y="220">Start: 100</text>  
 <text x="260" y="220">After fall: 50</text>  
 <text x="435" y="220">After rise: 75</text>  
 <text x="172" y="102">−50% of 100</text>  
 <text x="347" y="102">+50% of 50</text>  
 <text x="435" y="64">25 short</text>  
 <text x="260" y="30">starting level</text>  
 </g>  
</svg>

Multiply the two growth factors:

$$
100 \times 0.50 \times 1.50 = 75
$$

The combined change is a **25% fall**. To find the rise $r$ that really restores the start after a 50% fall, solve for the one unknown:

$$
0.50 \times (1 + r) = 1 \quad\Rightarrow\quad 1 + r = 2 \quad\Rightarrow\quad r = 100\%
$$

The order does not matter either: rising 50% and then falling 50% also gives $1.50 \times 0.50 = 0.75$.

### Faded Example

> [!question] Fill in the missing steps  
> A company rents out software for a monthly fee. A customer who pays is called an **account**.
>
|  | Month 1 | Month 2 |
| --- | --- | --- |
| Accounts at start | 220 | 250 |
| Joined | 60 | 90 |
| Left | (30) | (40) |
| Accounts at end | 250 | ? |
| Total fees for the month | $20,000 | $21,000 |
| Support cost | $3,000 | $4,200 |
>
> For "per account", divide by accounts at the **end** of the month.
>
> 1. **Roll-forward (done for you in part):** $250 + 90 - 40 = $ ____
> 2. Change in accounts at end: (____ − 250) ÷ ____ = ____
> 3. Change in total fees: ____
> 4. Fees per account: Month 1 = $20,000 ÷ 250 = $80. Month 2 = ____. Change = ____
> 5. Support cost as a share of fees: Month 1 = ____. Month 2 = ____
> 6. The share moved by ____ percentage points, which is a ____ percent rise.

> [!check]- Answer & Why
>
> 1. **300.** Opening plus increases minus decreases gives closing.
> 2. $(300 - 250) \div 250 = $ **20%**. The base is Month 1's ending count.
> 3. $1{,}000 \div 20{,}000 = $ **5%**. Fees grew much more slowly than accounts.
> 4. $21{,}000 \div 300 = $ **$70**, a change of $(70 - 80) \div 80 = $ **(12.5%)**. Each account now brings in less.
> 5. **15%** and **20%**. Each uses its own month's fee total as the base.
> 6. **5 percentage points**, which is a **33.3% rise** ($5 \div 15$). Points measure the gap, while percent measures the gap against where it started.

### Boundary Conditions & Failure Modes

The arithmetic can be correct while the conclusion is wrong. Check these cases.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Old value is zero | Dividing by zero is impossible, so there is no percentage change | Report the amounts |
| Old value is negative | The sign misleads (see below) | Report the change in amount |
| Tiny base | 2 customers to 6 is "200% growth" but only 4 people | Show the counts beside the percent |
| Growth over two periods | +10% then +20% is not +30% | Multiply: $1.10 \times 1.20 = 1.32$, or +32% |
| Periods of different length | A month's flow looks small beside a quarter's | Compare equal periods |
| Stock divided into a flow | Start, end or average count gives different answers | State your choice and keep it the same |

**Negative base.** Equity, the owner's leftover claim, is negative when a company owes more than it has. If equity moves from ($200) to $100, the formula gives:

$$
\frac{100 - (-200)}{-200} = -150\%
$$

The position **improved** by $300, yet the formula shows a negative percentage.

**Averaging percentages.** Store A loses 10% of 100 accounts, which is 10. Store B loses 50% of 900 accounts, which is 450. The combined loss is $460 \div 1{,}000 = 46\%$, not the simple average of 30%. Add the parts and the bases first, then divide.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: an online shop
>
> - Year 2 had 15,000 orders, which was 25% more than Year 1.
> - Total order value was $600,000 in Year 1 and $675,000 in Year 2.
> - The share of orders returned was 4% in Year 1 and 6% in Year 2.
>
> Find:
>
> 1. Year 1's order count.
> 2. The change in order value per order.
> 3. The change in the return share, stated two ways.
> 4. The percentage change in the **number** of returned orders.
> 5. If orders fall 20% in Year 3, the rise needed in Year 4 to get back to 15,000.

> [!check]- Answer & Why
>
> 1. $15{,}000 \div 1.25 = $ **12,000**. Divide, because the 25% was based on Year 1.
> 2. $50 falls to $45, a **10% fall**. Total value rose 12.5% only because there were more orders.
> 3. **Up 2 percentage points**, or **up 50 percent** ($2 \div 4$).
> 4. Returns were $0.04 \times 12{,}000 = 480$ and $0.06 \times 15{,}000 = 900$. The change is $420 \div 480 = $ **87.5%**. It exceeds 50% because both the share and the order count rose: $1.50 \times 1.25 = 1.875$.
> 5. Year 3 is $15{,}000 \times 0.80 = 12{,}000$. Then $3{,}000 \div 12{,}000 = $ **25%**. The recovery is larger than the fall in percentage terms because its base is smaller.

> [!question] Transfer: the owner's thin slice  
> A business has assets of $500,000 and liabilities (amounts owed) of $400,000. The owner's equity is the leftover, $100,000. The assets then lose 10% of their value, and the amount owed stays the same.
>
> 1. By what percentage does equity change?
> 2. What percentage rise in assets would restore the starting position?
> 3. Why are the percentage changes in assets and equity so different?

> [!check]- Answer & Why
>
> 1. Assets become $450,000, so equity is $50,000. Equity **falls 50%**.
> 2. Assets must regain $50,000 on a base of $450,000, which is about **11.1%**. Equity would need to rise **100%**.
> 3. The same $50,000 is divided by different bases. It is 10% of assets but 50% of equity. The amount owed did not shrink, so the owner's leftover absorbed the whole loss. A small change in a large number can be a large change in a small leftover.

### Retention Anchors

**Decision triggers**

- You see a percent: ask **"of what?"**
- You see growth: ask **"from what, over which period?"**
- You see a rising total: ask **"what happened per unit?"**
- You need the earlier value: **divide** by $(1 + g)$.
- You compare two percentages: decide between **points** (subtract) and **percent** (subtract, then divide by the old one).

**Invariants**

- $\text{new} = \text{old} \times (1 + g)$
- Changes over successive periods **multiply**.
- After a fall of $f$ (a decimal below 1), restoring the start takes a rise of $f \div (1 - f)$.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Down 50%, then up 50%, so we're even." | You are at 75% of the start. |
| "The share rose from 16% to 20%, so it rose 4%." | It rose 4 points, or 25 percent. |
| "Up 25% to 2,500, so it was 1,875." | It was $2{,}500 \div 1.25 = 2{,}000$. |
| "Customers are up 40%, so each sale is doing well." | Check the per-unit amounts and the shares. |

## Chapter 0 Synthesis: Ground Floor: Trade, Claims, Time, and Percentages

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Trade: something delivered or paid"] --> P{"Is one side still only promised?"}
    P -->|"Delivered, not yet paid"| R["Customer owes money: an asset"]
    P -->|"Paid, not yet delivered"| D["Business owes goods or service: a liability"]

    F["Who funds the business?"] --> L["Lender: agreed repayment"]
    F --> O["Owner: keeps what is left"]
    L --> C["Cash comes in: an asset"]
    L --> B["Repayment promise: a liability"]
    O --> C
    D --> C

    R --> A["Assets"]
    C --> A
    B --> Li["Liabilities"]
    D --> Li
    A --> E["Equity = Assets - Liabilities"]
    Li --> E

    E --> S["Snapshot: position on one date"]
    S --> Y["Span: what moved between two dates"]
    Y --> K["Tally: opening + increases - decreases = closing"]
    K --> S2["Next snapshot: closing becomes next opening"]

    S --> M["Compare with percentages and ratios"]
    Y --> M
    M --> Q["Ask: of what, over which period, per which unit?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Money received **B:** Money earned | You are tracking what came in, from any source | You have delivered the goods or service, paid or not | A loan or an advance payment looks like success |
| **A:** Customer owes the business **B:** Business owes the customer | Delivery came first | Payment came first | An obligation gets counted as something owned |
| **A:** Lender **B:** Owner | The provider is due an agreed repayment | The provider gets what remains | You misjudge who absorbs a loss first |
| **A:** Equity **B:** Cash | You want the owner's leftover claim | You want the money on hand | You assume the owner can withdraw value tied up in equipment |
| **A:** Repaying borrowed money **B:** Paying interest not yet listed as owed | Cash and debt both fall, equity is unchanged | Cash falls with no matching debt, equity falls | Every payment to a lender looks like a loss |
| **A:** Snapshot **B:** Span | The question is "how much on this date?" | The question is "how much from start to end?" | A closing balance is read as the period's activity |
| **A:** Net change **B:** Total movements | You want closing minus opening | You want everything that went in and out | A steady balance hides heavy activity |
| **A:** Percentage points **B:** Percent change | You subtract one percentage from another | You measure that gap against the old percentage | A move from 16% to 20% is reported as "up 4%" |
| **A:** Total growth **B:** Per-unit growth | You want the size of the whole | You want what happened for each customer or item | More customers hide less money from each one |

### Interleaved Practice Set

> [!question] Problem 1: The busy month  
> On 1 May a repair shop has cash of 4,000, tools worth 10,000 and a loan of 5,000. During May:
>
> 1. It borrows 6,000.
> 2. A customer pays 2,000 in advance for work to be done in June.
> 3. It finishes a repair for 1,500, to be paid in June.
> 4. It repays 3,000 of the borrowed amount.
> 5. It pays 500 of interest that was not already listed as owed.
>
> Assume nothing else changes and the repair used no materials. Find cash, assets, liabilities and equity on 31 May. Why did cash and equity change by different amounts?

> [!check]- Answer & Why  
> **Cash:** $4{,}000 + 6{,}000 + 2{,}000 - 3{,}000 - 500 = 8{,}500$
>
> **Assets:** cash 8,500 + tools 10,000 + owed by customer 1,500 = **20,000**
>
> **Liabilities:** loan $(5{,}000 + 6{,}000 - 3{,}000) = 8{,}000$, plus 2,000 of work owed = **10,000**
>
> **Equity:** $20{,}000 - 10{,}000 = 10{,}000$
>
> Cash rose by 4,500, but equity rose by only 1,000 (from 9,000). Borrowing, repaying and the advance move assets and liabilities together. Only the finished repair (+1,500) and the interest (−500) change equity here.

> [!question] Problem 2: The missing line  
> A shop's cash tally for January to June reads:
>
| Line | Amount |
| --- | --- |
| Opening cash | 12,000 |
| Received from customers | 45,000 |
| Paid to suppliers | (30,000) |
| New loan | ? |
| Paid for equipment | (18,000) |
| Closing cash | 19,000 |
>
> (a) Find the loan. (b) By what percent did cash change? (c) What would that percent be without the loan, with everything else the same? (d) Customer receipts for July to December are 54,000. What was the growth over the first half?

> [!check]- Answer & Why  
> **(a)** $12{,}000 + 45{,}000 - 30{,}000 + \text{loan} - 18{,}000 = 19{,}000$, so the loan is **10,000**.
>
> **(b)** $(19{,}000 - 12{,}000) \div 12{,}000 \approx$ **58.3% rise**.
>
> **(c)** Cash would close at 9,000, a **25% fall**. The loan reverses the direction of the story.
>
> **(d)** $(54{,}000 - 45{,}000) \div 45{,}000 =$ **20%**. Both spans are six months, so the comparison is like for like. It describes money received, which is not necessarily money earned.

> [!question] Problem 3: The growing gym  
> A gym received 120,000 from members in Year 1 and had 400 members. In Year 2 it received 150,000 and had 600 members. Of the Year 2 money, 30,000 is payment in advance for Year 3. No other advance payments or unpaid fees exist.
>
> The manager says, "We grew 25%." What would you add?

> [!check]- Answer & Why  
> The 25% is correct for **money received**: $30{,}000 \div 120{,}000$.
>
> But only $150{,}000 - 30{,}000 = 120{,}000$ relates to Year 2 service, the **same as Year 1**.
>
> Per member, the amount for that year's service fell from $120{,}000 \div 400 = 300$ to $120{,}000 \div 600 = 200$. That is a fall of **33.3%**, while membership rose 50%.
>
> The other 30,000 is real cash, but on 31 December of Year 2 it comes with a liability to provide service.

> [!question] Problem 4: The flooded storeroom  
> A business has assets of 80,000 and liabilities of 48,000. A flood destroys assets equal to 10% of the total. Nothing is insured.
>
> (a) By what percent does equity fall? (b) How do liabilities as a share of assets change, in points and in percent? (c) What percent rise in equity would restore it?

> [!check]- Answer & Why  
> **(a)** Assets become 72,000. Equity goes from 32,000 to 24,000, a **25% fall**. The 10% loss is measured against all assets, but the owner absorbs it against a smaller base.
>
> **(b)** The share goes from $48 \div 80 = 60\%$ to $48 \div 72 \approx 66.7\%$. That is about **6.7 points**, or about **11.1%**. The debt itself did not change.
>
> **(c)** $0.25 \div (1 - 0.25) \approx$ **33.3%**, which is $8{,}000 \div 24{,}000$.

### Novel Transfer Challenge

> [!question] The boat tour pitch  
> A boat tour operator asks you to put in money as a part-owner: "Cash is up 50% and we carried more passengers. We are thriving."
>
> **On 31 December, Year 1:** cash 40,000, boat 100,000, loan 50,000, no advance payments.
>
> **Year 2 cash tally:**
>
| Line | Amount |
| --- | --- |
| Opening cash | 40,000 |
| Received from customers | 96,000 |
| New loan | 30,000 |
| Running costs | ? |
| Loan repaid | (10,000) |
| Interest paid | (8,000) |
| Closing cash | 60,000 |
>
> **Other facts:**
>
> - Of the 96,000, 24,000 is for Year 3 trips.
> - The boat was damaged and is worth 75,000 on 31 December, Year 2.
> - Year 1 receipts were 80,000, all for Year 1 trips.
> - Passengers carried rose from 1,000 to 1,200.
> - Interest was not listed as owed beforehand, and there are no other unpaid amounts.
>
> Test the claim. What happened to the owner's share, and what would you ask before investing?

> [!check]- Answer & Why  
> **1. Fill the blank.**  
> $40{,}000 + 96{,}000 + 30{,}000 - \text{costs} - 10{,}000 - 8{,}000 = 60{,}000$, so running costs are **88,000**.
>
> **2. Explain the cash.** The 50% rise is real. However, net new borrowing supplied 20,000 and advance payments supplied 24,000. Without both, and with everything else the same, cash would have closed at 16,000.
>
> **3. Compare the snapshots.**
>
| 31 December | Year 1 | Year 2 |
| --- | --- | --- |
| Assets | 140,000 | 135,000 |
| Liabilities | 50,000 | 94,000 |
| **Equity** | **90,000** | **41,000** |
>
> Equity fell 49,000, or about **54.4%**.
>
> **4. Check the bridge.** Money for Year 2 trips (72,000) − running costs (88,000) − interest (8,000) − boat damage (25,000) = **−49,000**. This matches the snapshots.
>
> **5. Look per unit.** Money for that year's trips fell from 80 to 60 per passenger, down **25%**, even though passengers rose 20%.
>
> **6. Judge the claim.** "More passengers" is true and "cash is up" is true, but "thriving" is not supported. Even before the boat damage, Year 2 trips brought in less than running costs and interest.
>
> **Questions to ask:** Why did the amount per passenger fall? When is the 70,000 loan due? What will the Year 3 trips cost to run? Is the boat damage repairable, and at what price? What share would your money buy, remembering that lenders are paid ahead of owners?


# Record Profit, Missed Payroll: Why There Are Three Statements

## The Anomaly: A Profitable Wholesaler Runs Out of Cash

## The Anomaly: A Profitable Wholesaler Runs Out of Cash

Northgate Wholesale, an invented but realistic business, sells cartons of canned goods to small shops. It buys each carton for $60 and sells it for $100.

March was its best month yet, with a **$6,000 profit**, up from $4,000 in February and $2,000 in January. On 31 March, its $2,000 payroll (wages and rent) was refused because the bank held only $1,000.

Nobody stole anything, and nobody added wrongly.

### Advance Organizer

You already have three tools:

- **Trades and promises:** value can change hands now while payment is only promised (credit), and both lenders and owners can fund a business.
- **Snapshots and spans:** a balance describes one instant, while activity describes a period.
- **Running tallies:** closing = opening + increases − decreases, and parentheses such as (500) mean a negative amount.

This unit keeps **two tallies** over the same three months: how much value the business *gained*, and how much money *moved*. Keeping them apart is the reason companies publish more than one financial report. The next unit introduces the first formal one, the income statement.

> [!question] Entry Prediction  
> Northgate's owner and a lender put in $31,000 at the start of January. Profit over the next three months totalled $12,000. Which best explains the failed payroll?
>
> (a) The profit figure must be false.  
> (b) Profit counted value that had not yet arrived as money.  
> (c) Money had been turned into something other than money.  
> (d) Both (b) and (c).

> [!check]- Answer & Why  
> **(d).** Some customers had received cartons but had not paid, so profit counted a gain the bank had not seen. Northgate had also paid for cartons still sitting on its shelves, so money had left without reducing profit. The rest of the unit measures both.

### Intuition to Formalism (Concreteness Fading)

#### Three new terms

- **Profit:** value earned minus value used up during a period. You earn value when you hand goods to a customer. You use up value when those goods leave you, or when you consume a month of work or shop space. A negative profit is called a **loss**.
- **Cash movement:** money actually entering or leaving the business (here, its bank account).
- **Timing gap:** the delay between the date profit counts something and the date the matching money moves.

#### Concrete: follow one carton

```mermaid
flowchart LR
    A["5 Jan: pay supplier 60<br/>Profit: no change<br/>Bank: down 60"] --> B["20 Jan: hand over carton, customer signs a slip for 100<br/>Profit: up 40<br/>Bank: no change"]
    B --> C["20 Mar: customer pays 100<br/>Profit: no change<br/>Bank: up 100"]
    C --> D["Trade finished<br/>Total profit: 40<br/>Total bank change: 40"]
```

A **slip** here is the customer's signed promise to pay later.

- On 5 January nothing is used up. Northgate swapped $60 of money for $60 of goods.
- On 20 January it earns $100 and uses up a $60 carton, so profit is $40. No money moves.
- On 20 March money arrives, but the gain was already counted.

The two tallies **agree at the end and disagree in the middle**. From 20 January until 20 March, profit says you are $40 ahead while your bank says you are $60 behind.

#### Worked example: all three months

Customers pay two months after receiving cartons. Suppliers, wages and rent are paid at once. The lender is repaid, with interest, after the period shown.

Ask two separate questions about every event:

1. **Was value earned or used up?** If so, record it in profit.
2. **Did money move?** If so, record it in the bank tally.

All table amounts are dollars.

| When | Event | Profit | Bank movement | Bank balance |
| --- | --- | --- | --- | --- |
| 1 Jan | Owner puts in money | none | +21,000 | 21,000 |
| 1 Jan | Lender lends money | none | +10,000 | 31,000 |
| Jan | Buy 150 cartons | none | (9,000) | 22,000 |
| Jan | Hand over 100 on slips | +4,000 | none | 22,000 |
| 31 Jan | Pay wages and rent | (2,000) | (2,000) | 20,000 |
| Feb | Buy 200 cartons | none | (12,000) | 8,000 |
| Feb | Hand over 150 on slips | +6,000 | none | 8,000 |
| 28 Feb | Pay wages and rent | (2,000) | (2,000) | 6,000 |
| Mar | January slips are paid | none | +10,000 | 16,000 |
| Mar | Buy 250 cartons | none | (15,000) | 1,000 |
| Mar | Hand over 200 on slips | +8,000 | none | 1,000 |
| 31 Mar | Wages and rent fall due | (2,000) | **refused** | **1,000** |

Why the key rows behave this way:

- **Owner and lender money** raises the bank but earns nothing. The business has traded nothing for a gain.
- **Buying cartons** lowers the bank but uses nothing up.
- **Handing over cartons** records the gain per carton, $40, whether or not anyone has paid.
- **March wages** count against profit even though unpaid, because the work and space were used.

Monthly profit is therefore $2,000, then $4,000, then $6,000.

#### Representational: where did the profit go?

| Step from profit to bank | Amount | Why |
| --- | --- | --- |
| Three-month profit | 12,000 | value gained |
| Less unpaid slips (February and March) | (35,000) | counted, not received |
| Less 150 unsold cartons × 60 | (9,000) | paid for, not used up |
| Plus wages and rent still owed | 2,000 | used up, not paid |
| **Bank change apart from owner and lender money** | **(30,000)** |  |

Starting with $31,000 and subtracting $30,000 leaves **$1,000**, exactly the bank balance. That is too little for a $2,000 payroll.

#### Abstract: the invariant rule

$$
\text{Profit} = \text{value earned} - \text{value used up}
$$

$$
\text{Closing bank} = \text{opening bank} + \text{money in} - \text{money out}
$$

The two answer different questions. To get from one to the other, start with profit and then:

- **subtract** any *rise* in unpaid customer slips and unsold goods;
- **add** any *rise* in bills you have not yet paid;
- **add** money from owners and lenders, and **subtract** money returned to them.

If one of those amounts falls instead, reverse its sign.

> [!question] Faded Example: finish the tallies  
> Bayview Paper starts May with $8,000 in the bank, no unsold goods, and one old customer slip for $3,000. Complete rows 2 to 4, then find May's profit and closing bank balance.
>
| Event | Profit | Bank |
| --- | --- | --- |
| 1. Buy 80 boxes at 50, paid now | none | (4,000) |
| 2. Hand over 60 boxes at 90, on slips | ? | ? |
| 3. Customer pays the old 3,000 slip | ? | ? |
| 4. Pay May wages of 1,500 | ? | ? |

> [!check]- Answer & Why
>
> - **Row 2:** profit +2,400 (60 × 40), bank none. The gain is earned at handover, but only promises were received.
> - **Row 3:** profit none, bank +3,000. This gain was counted in an earlier month.
> - **Row 4:** profit (1,500), bank (1,500). Use and payment fall in the same month, so there is no gap.
>
> **Profit** = 2,400 − 1,500 = **$900**. **Closing bank** = 8,000 − 4,000 + 3,000 − 1,500 = **$5,500**.
>
> **Check:** unpaid slips rose from 3,000 to 5,400 (up 2,400), and unsold boxes rose by 20 × 50 = 1,000. So 900 − 2,400 − 1,000 = (2,500), which matches the fall from 8,000 to 5,500.

### First-Principles Mechanism & Misconceptions

#### Why growth squeezed Northgate

Each extra carton costs $60 **today** and brings back $100 **two months later**. When every month's order is bigger than the last, today's large payment has to be covered by money from an earlier, smaller batch.

#### Misconception 1: "Profit is the money the business made, so it should be in the bank"

**Predict:** $31,000 put in plus $12,000 profit should leave $43,000.

**Refute:** the bank holds $1,000.

**Repair:** the other $42,000 is accounted for. It sits in $35,000 of slips and $9,000 of cartons, less the $2,000 still owed for wages and rent. Profit measures gain, whatever form that gain currently takes.

#### Misconception 2: "A profitable company cannot run out of money"

**Predict:** every carton gains $40, so selling more each month must make Northgate safer.

**Refute:** suppose it had instead bought and handed over just 100 cartons every month, with the same prices and payment terms.

| After three months | Growing Northgate | Steady Northgate |
| --- | --- | --- |
| Total profit | 12,000 | 6,000 |
| Bank before March wages | 1,000 | 19,000 |
| Can pay 2,000 wages? | **No** | **Yes** |

**Repair:** bills are paid with money, on the date they are due. The growing version earned twice the profit but tied up far more money while waiting. More sales, taken alone, do not show that a business is healthy.

#### Boundary conditions

- **A gap can close.** April brings in February's $15,000 of slips, but that is too late for a 31 March payroll unless someone agrees to wait or provides money.
- **Steady trading narrows the difference.** In the steady version, from March onward each month's $2,000 profit matches a $2,000 rise in the bank.
- **A slip is only a promise.** This unit assumes every customer pays. If one never does, part of the recorded gain never becomes money.

### Contrasting Cases

Compare two wholesalers over one month. Each starts with $10,000 and hands over 100 cartons at $100 that cost $60 each, with $2,000 of wages and rent.

- **Wholesaler A** is paid immediately and buys only the 100 cartons it hands over.
- **Wholesaler B** accepts slips and buys 150 cartons.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Side-by-side storerooms. Both shipped the same cartons. Wholesaler A has a full cash box and clear shelves. Wholesaler B has a nearly empty cash box, a drawer of unpaid customer slips and shelves of unsold cartons.](Attachments/ch01_it01_v1.jpg)
*Same sales and same profit, but B's value is held in slips and unsold goods instead of money.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

Both earn $2,000. A's **full cash box** holds that gain as money. B's **nearly empty cash box** sits beside **unpaid customer slips** and **unsold goods**.

Now add two more cases. C and D are paid immediately and buy only what they hand over, but their wages and rent are $5,000. C also borrows $8,000.

| One month | A: paid now | B: waiting | C: losing, borrowed | D: plain loss |
| --- | --- | --- | --- | --- |
| Opening bank | 10,000 | 10,000 | 10,000 | 10,000 |
| Customer money | 10,000 | 0 | 10,000 | 10,000 |
| Cartons bought | (6,000) | (9,000) | (6,000) | (6,000) |
| Wages and rent | (2,000) | (2,000) | (5,000) | (5,000) |
| Loan | 0 | 0 | 8,000 | 0 |
| **Closing bank** | **12,000** | **(1,000)** | **17,000** | **9,000** |
| **Profit** | **2,000** | **2,000** | **(1,000)** | **(1,000)** |
| **Bank change** | **+2,000** | **(11,000)** | **+7,000** | **(1,000)** |

B's negative closing figure means it cannot actually pay all its wages.

- **A against B:** equal profit, opposite bank movement.
- **B against C:** the profitable business is short of money, while the losing one looks comfortable.
- **D is the non-example.** Its bank falls, but there is **no timing gap**: it simply used up more than it earned. A shrinking bank alone does not tell you which problem you have.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In your own words, define profit and cash movement. Then name one event that lowers the bank without lowering profit, and one that raises profit without raising the bank.

> [!check]- Answer & Why  
> Profit is value earned minus value used up. Cash movement is money actually entering or leaving. Buying goods that remain unsold lowers the bank only, because nothing has been used up. Handing goods over on a slip for more than they cost raises profit only, because the value is earned but the money has not arrived.

> [!question] 2. Discrimination  
> For each event, does it change this month's profit, the bank, both or neither?  
> (a) A lender lends $5,000.  
> (b) You pay this month's wages this month.  
> (c) You pay a supplier for goods you received and handed on last month.  
> (d) A supplier delivers goods today, to be paid next month, and they stay unsold.

> [!check]- Answer & Why
>
> - **(a) Bank only.** Borrowed money comes with a promise to repay, so nothing has been earned.
> - **(b) Both.** Work is used and paid for in the same period.
> - **(c) Bank only.** The goods counted against profit last month, when they left you.
> - **(d) Neither.** No money has moved and nothing has been used up. You have more goods and also owe more.

> [!question] 3. Novel transfer  
> Cedar Tile starts April with $12,000 and no slips, unsold goods or unpaid bills.
>
> - It buys 300 boxes at $20 and pays now.
> - It receives another 100 boxes at $20, to be paid in May.
> - It hands over 100 boxes at $35 for immediate payment.
> - It hands over 150 boxes at $35 on slips.
> - It pays $2,500 of wages and rent.
>
> Find April's profit and closing bank balance, and explain the difference between profit and the bank change.

> [!check]- Answer & Why  
> **Profit:** 250 boxes × (35 − 20) − 2,500 = **$1,250**.
>
> **Bank:** 12,000 − 6,000 + 3,500 − 2,500 = **$7,000**, a change of (5,000).
>
> **Bridge:** profit 1,250, less unpaid slips 5,250, less unsold boxes 150 × 20 = 3,000, plus 2,000 owed to the supplier, gives (5,000). The business gained value while its money fell, mainly because of the slips and the tiles still on hand.

> [!question] 4. Reverse the trap (spiral link: who funds a business)  
> A bakery's bank balance rose by $9,000 in June, and the owner calls it a great month. During June the owner put in $12,000. Everything else was earned, used and paid within June. What was June's profit, and why is the $12,000 left out?

> [!check]- Answer & Why  
> Using bank change = profit + owner money: 9,000 = profit + 12,000, so profit = **(3,000)**, a loss. The owner's money is funding, not value earned from customers. It increases the owner's stake in the business without showing that the baking pays.

> [!question] 5. Running tally (spiral link: negative numbers)  
> A business opens with $4,000, receives $7,000 and must pay $12,500. Write the roll-forward and interpret the result. Can you tell from this whether it made a profit?

> [!check]- Answer & Why  
> 4,000 + 7,000 − 12,500 = **(1,500)**. It is $1,500 short of what it must pay. You **cannot** tell the profit, because these figures do not say what value was earned or used up. The payments might include goods still unsold, or the business might be losing money.

### Retention Anchors

**Primitives**

- **Profit:** earned minus used up, over a period.
- **Cash movement:** money in and money out, over a period.
- **Timing gap:** the two tallies record parts of one trade on different dates.

**Causal edges**

- Handover on a slip → profit moves now, bank moves later.
- Buying unsold goods → bank falls now, profit is unaffected until they leave.
- Unpaid bills → value may be used before money leaves.
- Owner or lender money → bank rises, profit is unaffected.
- Faster growth with slow-paying customers → more money tied up.

**Refuted**

- ~~Profit equals the money generated.~~
- ~~A profitable business cannot run out of money.~~
- ~~A rising bank balance proves the business is earning.~~

**One question to carry forward:** *if the gain is not in the bank, where is it?*

## Income Statement: The Period's Scorecard

## Income Statement: The Period's Scorecard

### Advance Organizer

**Where this fits.** The last unit showed a wholesaler that reported a profit and still ran out of cash. This unit opens up the statement that reported the profit. The balance sheet comes next.

**What you already have:**

- **Flow:** a flow measures activity *over a period*, unlike a balance, which is measured *at an instant*.
- **Percent of a base:** divide the part by the base, then multiply by 100.
- **Profit:** value earned minus value used up, which can differ from cash movement because of timing gaps.

**The problem solved.** "We sold $100,000" does not tell you whether the business made money. The **income statement** is a period's scorecard. It starts with what was earned and subtracts what was used up, in stages, so you can see *where* the money was made or lost.

> [!question] Entry Prediction  
> Lumen Lamps sold 2,000 lamps at $50 each this quarter and ended with $6,000 of profit after all costs. Suppose it had charged 10% less, sold the same number of lamps and had the same costs. Would the profit:
>
> **A.** fall by about 10%, **B.** fall by about half, or **C.** turn into a loss?
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **C.** The price cut removes $10,000 of sales value ($5 × 2,000 lamps). No cost falls with it, because Lumen still supplies 2,000 lamps and still pays its rent and staff. A $10,000 hole is bigger than a $6,000 profit. Once tax is worked through, the result is a $2,000 loss.

---

### Concrete-to-Abstract Model

#### The case: one quarter at Lumen Lamps

1. Sold 2,000 lamps at $50 each. Customers have paid $65,000 so far and promise to pay the other $35,000 later.
2. Those 2,000 lamps cost $30 each to buy from the supplier.
3. Shop rent for the quarter was $12,000.
4. Staff wages were $14,000.
5. Advertising was $4,000.
6. Interest on a bank loan was $2,000.
7. Tax is 25% of the profit left after interest (a made-up rate for this example).
8. The company borrowed another $20,000.
9. The owner took $3,000 out for personal use.

#### Sort each event

Three new terms do the sorting:

- **Revenue** (also called *sales*) is the value earned by supplying goods or services to customers during the period. A sale on credit counts, even before the cash arrives.
- **Cost of goods sold (COGS)** is what the items *that were sold* cost the business.
- **Operating expenses** are the other costs of running the business, such as rent, office or shop wages, and advertising.

| Event | Where it goes | Why |
| --- | --- | --- |
| 1. Lamp sales | Revenue: 2,000 × $50 = $100,000 | All of it was earned, including the unpaid $35,000 |
| 2. Cost of those lamps | COGS: 2,000 × $30 = $60,000 | This value left with the customers |
| 3, 4, 5. Rent, wages, advertising | Operating expenses: $30,000 | Used up in running the business |
| 6. Interest | Its own line: $2,000 | The price of using a lender's money |
| 7. Tax | Its own line, calculated last | The government's share of profit |
| 8. New loan | **Not on this statement** | It creates a liability; nothing was earned |
| 9. Owner's withdrawal | **Not on this statement** | It hands the owner part of their claim; it is not a cost of making sales |

#### Assemble the statement

Subtract in order. Each stopping point answers a different question.

| Lumen Lamps, one quarter | Amount | Margin | Question answered |
| --- | --- | --- | --- |
| Revenue | $100,000 | 100% | How much did we sell? |
| Cost of goods sold | ($60,000) |  |  |
| **Gross profit** | **$40,000** | **40%** | Does selling the product itself make money? |
| Operating expenses | ($30,000) |  |  |
| **Operating profit** | **$10,000** | **10%** | Does the business as run make money, before loan costs and tax? |
| Interest | ($2,000) |  |  |
| Profit before tax | $8,000 | 8% |  |
| Tax (25% × $8,000) | ($2,000) |  |  |
| **Net profit** | **$6,000** | **6%** | What is left for the owners? |

A **margin** is a profit layer as a percent of revenue. A 40% gross margin means each sales dollar leaves 40 cents after paying for the goods.

#### The structure

```mermaid
flowchart TD
    R["Revenue 100,000"] --> G["Gross profit 40,000"]
    C["Cost of goods sold 60,000"] -->|subtract| G
    G --> O["Operating profit 10,000"]
    E["Operating expenses 30,000"] -->|subtract| O
    O --> P["Profit before tax 8,000"]
    I["Interest 2,000"] -->|subtract| P
    P --> N["Net profit 6,000"]
    T["Tax 2,000"] -->|subtract| N
```

**Invariant:** every sales dollar ends up in exactly one place.

$$
\text{Revenue} = \text{COGS} + \text{Operating expenses} + \text{Interest} + \text{Tax} + \text{Net profit}
$$

For Lumen: $60{,}000 + 30{,}000 + 2{,}000 + 2{,}000 + 6{,}000 = 100{,}000$.

As a span, this statement needs a time label. "$6,000 net profit" means little until you know whether it took a week, a quarter or ten years.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: where does each shock land?

**Rule:** find the line the change enters. Layers above it stay the same. The first profit layer below it moves, and so does every layer after that.

Take three separate shocks to Lumen, one at a time:

1. **Price cut of 10%**, with the same number of lamps sold. It enters at revenue, so gross profit is hit first.
2. **Rent rises $3,000.** It enters at operating expenses, so operating profit is hit first.
3. **The loan gets $2,000 costlier.** It enters at interest, so operating profit is untouched and profit before tax is hit first.

| Line | Original | Price cut | Rent rise | Costlier loan |
| --- | --- | --- | --- | --- |
| Revenue | $100,000 | **$90,000** | $100,000 | $100,000 |
| COGS | ($60,000) | ($60,000) | ($60,000) | ($60,000) |
| Gross profit | $40,000 | **$30,000** | $40,000 | $40,000 |
| Operating expenses | ($30,000) | ($30,000) | **($33,000)** | ($30,000) |
| Operating profit | $10,000 | **$0** | **$7,000** | $10,000 |
| Interest | ($2,000) | ($2,000) | ($2,000) | **($4,000)** |
| Profit before tax | $8,000 | **($2,000)** | **$5,000** | **$6,000** |
| Tax | ($2,000) | **$0** | **($1,250)** | **($1,500)** |
| Net profit | $6,000 | **($2,000)** | **$3,750** | **$4,500** |

The parentheses on the bottom line mean a **loss**. These examples assume a loss brings no tax and no refund; real tax rules are more involved.

Notice the size of the price cut's effect. Revenue fell 10%, gross profit fell 25%, and operating profit fell 100%. The same $10,000 is a larger share of each smaller layer.

#### Faded practice: Cedar Cycles

In one quarter Cedar sold 400 bikes at $300 each. Each bike cost Cedar $210. Showroom rent was $9,000, wages $15,000 and interest $4,000. Tax is 25\% of profit before tax. Cedar also borrowed $30,000.

The first two lines are done: revenue is $120,000 and COGS is $84,000.

> [!question] Finish the statement
>
> 1. Find gross, operating and net profit, with each margin.
> 2. Where does the $30,000 loan go?
> 3. If interest had been $7,000, which layer would change first, and what would net profit be?

> [!check]- Answer & Why
>
> 1. Gross profit: $120{,}000 - 84{,}000 = 36{,}000$, a 30% margin. Operating profit: $36{,}000 - (9{,}000 + 15{,}000) = 12{,}000$, a 10% margin. Profit before tax: $12{,}000 - 4{,}000 = 8{,}000$. Tax is $2,000, so net profit is **$6,000**, a 5% margin.
> 2. Nowhere on this statement. Borrowed money must be repaid, so it is a liability and not revenue.
> 3. Profit before tax changes first, falling to $5,000. Tax is then $1,250 and net profit **$3,750**. Gross and operating profit stay the same, because a loan's price changes nothing about buying, selling or running the shop.

#### Misconception 1: "Revenue is profit, so growing sales means a healthier business"

Revenue is the *top* of the statement, before anything has been subtracted. Suppose Lumen cuts its price to $45 and sales rise to 2,400 lamps, with operating expenses and interest unchanged.

| Line | Before | After |
| --- | --- | --- |
| Revenue | $100,000 | $108,000 |
| COGS | ($60,000) | ($72,000) |
| Gross profit | $40,000 | $36,000 |
| Net profit | $6,000 | $3,000 |

Revenue rose 8% while net profit fell 50%. Each lamp now leaves only $15 to cover the other costs instead of $20, and the extra 400 lamps do not make up the difference. Growth helps only if what it adds to gross profit exceeds what it costs to get and serve the extra sales.

#### Misconception 2: "Gross, operating and net profit all say the same thing"

They test different things. A business can have a healthy gross profit and an operating loss (the product earns, but running the business costs too much). It can also have an operating profit and a net loss (the business earns, but not enough to pay its interest).

**A warning sign to watch.** The line between COGS and operating expenses can take judgment, and companies draw it differently. For example, one may put delivery costs in COGS and another in operating expenses. Moving a cost from COGS to operating expenses *raises gross profit* while leaving operating and net profit exactly the same. So when gross margin improves but operating margin does not, ask what moved.

#### Misconception 3: "Net profit is the cash the business made"

Lumen's net profit is $6,000. Now assume it paid its supplier, running costs, interest and tax in full this quarter:

- Cash received from customers: $65,000
- Cash paid out: $60{,}000 + 30{,}000 + 2{,}000 + 2{,}000 = 94{,}000$
- Cash change from this trading: **($29,000)**

The statement counts the full $100,000 of sales, but $35,000 is still only a promise. That timing gap is how a profitable business can miss payroll (its staff's pay).

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why does a rent rise change operating margin but not gross margin, while a costlier loan changes neither?

> [!check]- Answer & Why  
> Each margin only reflects the costs subtracted *at or above* its layer. Rent is an operating expense: it comes after gross profit and before operating profit, so only operating profit and the layers below it move. Interest comes after operating profit, so it cannot reach either of those margins. It lowers profit before tax and net profit.

> [!question] Diagnose a new company  
> A manager at Brightway Coffee says: "Sales grew 30% and gross margin improved, so we are much healthier." Tax is 25% of profit before tax.
>
| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | $200,000 | $260,000 |
| COGS | ($120,000) | ($143,000) |
| Operating expenses | ($60,000) | ($100,000) |
| Interest | ($5,000) | ($9,000) |
>
> 1. Calculate the three profits and their margins for both years.
> 2. Judge the manager's claim.
> 3. Name one thing you would ask to see.

> [!check]- Answer & Why  
> **1. The layers**
>
| Layer | Year 1 | Year 2 |
| --- | --- | --- |
| Gross profit | $80,000 (40\%) | $117,000 (45%) |
| Operating profit | $20,000 (10\%) | $17,000 (about 6.5%) |
| Net profit | $11,250 (about 5.6\%) | $6,000 (about 2.3%) |
>
> **2. The claim does not hold.** Sales and gross profit grew, but operating profit fell 15% and net profit fell about 47%. Operating expenses rose by $40,000, which is more than the $37,000 gain in gross profit. Higher interest then cut into what was left.
>
> **3. Ask for a breakdown of COGS and operating expenses for both years**, to see whether any cost changed sides. If $13,000 had moved out of COGS, the whole gross margin "improvement" from 40% to 45% would be a relabeling. The numbers alone do not show that this happened; they give you a reason to check. Asking why operating expenses and interest rose would also be a good answer.

---

### Retention Anchors

**Core primitives**

- **Revenue:** value earned from customers in the period.
- **Gross profit:** revenue − COGS.
- **Operating profit:** gross profit − operating expenses.
- **Net profit:** operating profit − interest − tax.
- **Margin:** a profit layer ÷ revenue × 100.

**Causal edges**

- Price cut → revenue falls → every profit layer can fall.
- Rent rise → operating profit and everything below it fall.
- Costlier loan → profit before tax and net profit fall.
- A cost moved from COGS to operating expenses → gross profit rises, operating and net profit do not.

**Boundary conditions**

- "Same number sold" is an assumption. If a price change also changes how many are sold, recalculate both revenue and COGS.
- The statement covers a period, so always read its time label.
- Borrowing and owners' withdrawals are not revenue or expenses.
- Net profit is not the change in cash.

## Balance Sheet: Who Has a Claim on What

## Balance Sheet: Who Has a Claim on What

### Advance Organizer

A bakery reports a profit for December. On 2 January its owner must pay the flour supplier and the bank. Can she?

The profit figure cannot answer that. It describes a span of time and leaves out what the business **holds** and **owes** on a particular day. The statement that shows this is the **balance sheet**, a dated list of what a business has and who has a claim on it.

| Statement | Question it answers | Time shape |
| --- | --- | --- |
| Income statement | Did we earn more than we used up? | Over a period (flow) |
| **Balance sheet (this unit)** | What do we have, and who has a claim on it? | At one instant (stock) |
| Cash-flow statement (next) | Where did money move? | Over a period (flow) |

Quick refreshers:

- **Owned, owed, left over (ch00.it02):** an asset is something useful the business owns or controls, a liability is something it owes, and equity is the owner's leftover claim.
- **Snapshots and spans (ch00.it03):** a stock is a balance at an instant, and a flow is activity over a period.
- **The anomaly (ch01.it01):** a profitable wholesaler can still run out of cash because of timing gaps.
- **Labeled tables:** read each amount against both its row label and its column heading.

> [!question] Entry Prediction  
> A bakery has $60,000 of assets and owes $35,000. Its cash is $8,000. Within the next year it must pay $11,000.
>
> 1. What is the owner's claim?
> 2. Can the owner's claim be used to pay the bills?

> [!check]- Answer & Why
>
> 1. The claim is $60,000 − $35,000 = **$25,000**.
> 2. **No.** Equity is a claim on the assets as a whole. It is not a pile of money. Bills are paid with cash, and $8,000 is less than $11,000. The bakery needs more cash to arrive before the due dates, for example from customers paying what they owe.

---

### Intuition to Formalism

#### Concrete: walk through the bakery

It is closing time on **31 December**. Dana owns Crumb & Co. Here is what you find.

- Ovens and mixers that the bakery bought for $45,000.
- Flour, sugar and butter on the shelf, costing $4,000.
- $8,000 of cash, in the drawer and the bakery's bank account.
- A café's signed **IOU** (a promise to pay later) for $3,000 of bread already delivered, due in 30 days.
- A $5,000 bill from the flour supplier, due in three weeks.
- A $30,000 bank loan. $6,000 must be repaid within 12 months and $24,000 after that.
- Dana put in $18,000 of her own money. A further $7,000 of profit has stayed in the shop, and she has taken nothing out.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A bakery cutaway labels ovens, flour, cash and a customer IOU as assets. A separate board labels a supplier bill, bank loan and owner's stake as claims, bracketed to the whole room.](Attachments/ch01_it03_v1.jpg)
*One room, two views: what the bakery has, and who has a claim on it.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

Look at the **asset** labels: ovens, flour, cash and customer IOU. These answer "what does the bakery have?" The IOU counts because the café's promise is useful to the bakery, even though it is not yet money.

The **claim** labels (supplier bill, bank loan, owner's stake) answer "who funded all this, and who is owed?" No claim tag points at one object. The bank does not own "the left-hand oven" on this sheet. The supplier's $5,000 also need not match the $4,000 of flour still on the shelf, since some flour has already been baked.

#### Representational: the same facts in two columns

| What the bakery has | Amount | Who has a claim on it | Amount |
| --- | --- | --- | --- |
| **Current assets** |  | **Current liabilities** |  |
| Cash | $8,000 | Owed to flour supplier | $5,000 |
| Customer IOUs | $3,000 | Loan due within 12 months | $6,000 |
| Flour, sugar, butter | $4,000 | *Subtotal* | *$11,000* |
| *Subtotal* | *$15,000* | **Long-term liabilities** |  |
| **Long-term assets** |  | Loan due after 12 months | $24,000 |
| Ovens and mixers | $45,000 | **Owner's equity** | $25,000 |
| **Total assets** | **$60,000** | **Total liabilities + equity** | **$60,000** |

```mermaid
flowchart LR
  subgraph F["Who has a claim"]
    S["Flour supplier: 5,000"]
    B["Bank: 30,000"]
    D["Dana, owner: 25,000"]
  end
  P(("One pool: 60,000"))
  subgraph R["What form it takes"]
    C["Cash: 8,000"]
    I["Customer IOUs: 3,000"]
    FL["Food supplies: 4,000"]
    O["Ovens and mixers: 45,000"]
  end
  S --> P
  B --> P
  D --> P
  P --> C
  P --> I
  P --> FL
  P --> O
```

#### Abstract: the invariant rule

The **accounting identity** is an equation that holds on every balance sheet because of how its parts are defined:

$$
\text{Assets} = \text{Liabilities} + \text{Equity}
$$

You already know equity as the leftover: $\text{Equity} = \text{Assets} - \text{Liabilities}$. Add liabilities to both sides and you get the identity.

The second idea is **current versus long-term**, which sorts items by timing. The usual line is 12 months from the balance sheet date.

- A **current asset** is expected to become cash or be used up within that time.
- A **current liability** falls due within that time.
- Everything else is **long-term**.

One boundary case: if a business's normal cycle from buying materials to collecting cash is longer than a year (ageing whisky, say), it uses that longer cycle.

---

### Worked Example: building the sheet

**Step 1. Fix the date: 31 December.**  
*Why:* every line is a stock. Mixing Monday's cash with Friday's debts would describe a moment that never existed.

**Step 2. List the assets.**  
Cash $8,000, IOUs $3,000, food supplies $4,000, ovens and mixers $45,000, for a total of $60,000.  
*Why:* each is useful to the business and owned or controlled by it. Dana's skilled head baker is valuable, but the business does not own people, so the baker is not listed.

**Step 3. Sort them by timing.**  
Cash, IOUs and food supplies are current ($15,000). Ovens are long-term ($45,000).  
*Why:* the ovens are there to be used for years, not turned into cash this year.

**Step 4. List what is owed to outsiders, splitting by due date.**  
Supplier $5,000 and loan $6,000 are current ($11,000). The other $24,000 of the loan is long-term.  
*Why:* one loan can occupy two lines, because the sheet asks **when** each part must be paid.

**Step 5. Compute equity.**  
$60,000 − ($11,000 + $24,000) = **$25,000**.  
*Why:* lenders and suppliers are owed set amounts, and the owner keeps what is left.

**Step 6. Cross-check against the funding story.**  
$18,000 put in + $7,000 profit kept = $25,000. ✓  
*Why:* this uses different information from Step 5. A mismatch would mean that something was omitted or recorded wrongly.

### Faded Example: your turn

Pier Street Bagels, at close on 31 March: cash $4,000; café IOUs due in two weeks $2,000; flour and toppings $1,000; ovens $23,000; supplier bill due next month $3,000; bank loan $15,000, of which $5,000 is due within 12 months. The owner put in $10,000 and has taken nothing out.

Step 1 is done for you: the date is 31 March. Step 2 is too: total assets are $30,000.

> [!question] Complete steps 3 to 6  
> Find current assets, current liabilities, long-term liabilities and equity. Then work out how much profit has stayed in the business.

> [!check]- Answer & Why
>
> - **Current assets:** $4,000 + $2,000 + $1,000 = $7,000. The ovens ($23,000) are long-term.
> - **Current liabilities:** $3,000 + $5,000 = $8,000, because both fall due within a year.
> - **Long-term liabilities:** $15,000 − $5,000 = $10,000.
> - **Equity:** $30,000 − $18,000 = $12,000.
> - **Profit kept:** $12,000 − $10,000 = $2,000. With nothing taken out, the owner's claim above what she put in came from profit left in the business.
>
> **Flag:** $8,000 falls due within the year against $7,000 of current assets. This calls for a closer look at when money will arrive. It does not prove that the shop will fail.

---

### First-Principles Mechanism & Misconceptions

**Why the two sides match.** Equity is whatever remains after liabilities. The two sides therefore cannot differ when the sheet is put together consistently. In funding terms, every dollar of resources is matched by someone's claim: a supplier who let you pay later, a lender, or the owner (through money put in or profit left in).

**What matching cannot catch.** Suppose Dana's food supplies are really worth $3,000 but are listed at $4,000. Assets are overstated by $1,000, so the leftover equity is overstated by $1,000, and the sheet **still balances**. Keep this in mind when you later hunt for accounting red flags.

**Boundary case: negative equity.** If liabilities exceed assets, equity is below zero. The identity still holds.

#### Misconception 1: "It balances, so the company is healthy"

> [!question] Predict  
> Shop X has $20,000 of assets and owes $26,000. Can its balance sheet balance? Is the shop in good shape?

> [!check]- Answer & Why  
> **It balances.** Equity is $20,000 − $26,000 = ($6,000), and $26,000 + ($6,000) = $20,000.
>
> **Refute:** outsiders' claims exceed everything listed, yet the arithmetic is perfect.
>
> **Repair:** balancing tells you the sheet is arithmetically consistent. To judge health, ask what falls due, when, and what can turn into cash by then. Negative equity alone does not mean the shop closes tomorrow, but it is a serious thing to explain.

#### Misconception 2: "Equity is what the business could be sold for"

> [!question] Predict  
> Dana's equity is $25,000. If she sells or closes the bakery, will she receive $25,000?

> [!check]- Answer & Why  
> **The sheet cannot tell you.**
>
> - A buyer might pay her **more**, say $40,000 for her stake, because of loyal regulars and a good location. Neither appears as an asset on this sheet.
> - In a rushed closure she might get **nothing**. Assume the ovens fetch only $20,000, the food supplies $1,000, and the IOUs are paid in full. That gives $8,000 + $3,000 + $1,000 + $20,000 = $32,000, which is less than the $35,000 owed.
>
> **Repair:** equity is the leftover **according to the recorded amounts**. The oven line comes from the past purchase price, not from a buyer's offer today. A sale price is whatever a buyer and seller agree on.

---

### Contrasting Cases

#### Same totals, different pressure

Both bakeries have $60,000 of assets, $35,000 of liabilities and $25,000 of equity.

| At 31 December | Crumb & Co. | Oat & Rye |
| --- | --- | --- |
| Cash | $8,000 | $1,000 |
| Customer IOUs | $3,000 | $2,000 |
| Food supplies | $4,000 | $2,000 |
| Ovens and mixers | $45,000 | $55,000 |
| Due within 12 months | $11,000 | $20,000 |
| Due later | $24,000 | $15,000 |

> [!question] Which needs urgent attention, and would a higher December net profit at Oat & Rye settle the worry?

> [!check]- Answer & Why  
> **Oat & Rye.** It has $5,000 of current assets against $20,000 due within the year, a gap of $15,000. Crumb has $15,000 against $11,000.
>
> **A higher profit would not settle it.** Net profit is not the same as cash available on a due date. Customers may not have paid yet, or the money may already have been spent. Oat & Rye could still cover the gap with cash from future sales or new funding, so ask for the due dates and the expected cash arrivals.

#### Non-example: a list that is not a balance sheet

| Balance sheet lines | Not balance sheet lines |
| --- | --- |
| Cash on 31 December: $8,000 | Bread sales during December |
| Loan still owed on 31 December: $30,000 | Interest cost for December |
| Food supplies held on 31 December: $4,000 | Dana's family car, used privately |

The first two items on the right are flows, so they cover a span. The car belongs to Dana personally and not to the bakery.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without using the word "balance", explain to a friend why assets must equal liabilities plus equity.

> [!check]- Answer & Why  
> Equity is defined as what is left of the assets after subtracting what is owed. Adding the amounts owed back to that leftover must return the total assets. Put another way, every resource is covered by someone's claim, either an outsider's or the owner's. The reason is definitional, so it says nothing about whether the business is doing well.

> [!question] 2. Discrimination  
> Classify each as current asset, long-term asset, current liability, long-term liability, or not on the balance sheet.  
> a) Loan payment due in 8 months  
> b) Loan payment due in 3 years  
> c) Money a café owes you, due in 2 weeks  
> d) An oven you own and will use for years  
> e) Total sales for December

> [!check]- Answer & Why  
> a) **Current liability:** you owe it, and it is due within 12 months.  
> b) **Long-term liability:** you owe it, but it is due later.  
> c) **Current asset:** it is owed **to** you and should become cash soon.  
> d) **Long-term asset:** you use it over several years.  
> e) **Not on the balance sheet:** it is a flow over a period.

> [!question] 3. Novel transfer  
> A bike repair shop on 30 June has: cash $2,500; spare parts $6,500; tools and stands $14,000; $1,000 owed to it by a courier firm, due in 15 days. It owes a parts wholesaler $7,000, due in 30 days. It owes the owner's aunt $9,000, with $3,000 due in six months and $6,000 in three years. The shop has a 4.9-star rating.
>
> Build the totals. A friend says, "Current assets equal current debts, so it is safe." Evaluate that.

> [!check]- Answer & Why
>
| Assets | Amount | Claims | Amount |
| --- | --- | --- | --- |
| Current (cash, parts, courier) | $10,000 | Current ($7,000 + $3,000) | $10,000 |
| Long-term (tools and stands) | $14,000 | Long-term (aunt) | $6,000 |
|  |  | Equity | $8,000 |
| **Total** | **$24,000** | **Total** | **$24,000** |
>
> The rating is not listed as an asset.
>
> **The friend is too confident.** Most of the current assets are spare parts, which cannot pay a bill until they are used in paid work or sold. Cash plus the courier's money is only $3,500, while $7,000 is due in 30 days. "Within a year" also hides the order of dates. The shop may manage through new repair income, but the sheet does not show that it will.

> [!question] 4. Spiral link: spans into snapshots  
> Crumb had $6,000 of cash on 1 December. During December, $14,000 came in and $12,000 went out. December net profit was $3,000. Which figure goes in the 31 December cash line? Why is it not profit?

> [!check]- Answer & Why  
> Use the roll-forward: $6,000 + $14,000 − $12,000 = **$8,000**.
>
> The $14,000 and $12,000 are flows, and $8,000 is the stock left at the end. Cash rose by $2,000 while profit was $3,000. Profit measures value earned minus value used up, and cash records money moving. Their timing can differ.

---

### Retention Anchors

**Primitives**

- **Balance sheet:** a dated snapshot of resources and the claims on them.
- **Identity:** $\text{Assets} = \text{Liabilities} + \text{Equity}$.
- **Current:** turns into cash, gets used up, or falls due within 12 months (or a longer normal business cycle).

**Causal edges**

- Equity is the leftover → the two sides must match.
- Current debts exceed available resources → investigate the due dates and incoming cash.
- An asset is overstated → equity is overstated, and the sheet still balances.
- Flows during a period → change the stocks shown at its end.

**Refuted misconceptions**

- ✗ "It balances, so it is healthy." → Balancing shows consistency. Health depends on amounts and timing.
- ✗ "Equity is the sale price." → Equity comes from recorded amounts. A price comes from an agreement.
- ✗ "It made a profit, so it can pay." → Bills need cash on the due date.

**Next:** the cash-flow statement traces how the cash line got from its opening figure to its closing one.

## Cash-Flow Statement: Where Money Actually Moved

## Cash-Flow Statement: Where Money Actually Moved

### Advance Organizer

You now have two views of a business:

| Statement | Question it answers | Type |
| --- | --- | --- |
| Income statement | Did the business make a profit? | Activity over a period (flow) |
| Balance sheet | What does it have, and who has a claim on it? | Balance at an instant (stock) |
| **Cash-flow statement** | **Where did cash come from, and where did it go?** | **Activity over a period (flow)** |

**Cash** means money in hand or in the bank. A **cash flow** is cash moving in (positive) or out (negative). As in your running tallies, parentheses mark a negative amount, so (500) means 500 went out.

In the opening anomaly, a wholesaler made a profit and still ran out of cash because of timing gaps. The cash-flow statement is where such a problem becomes visible. It also connects to the balance sheet, because it explains why the cash asset changed between one instant and the next.

> [!question] Entry Prediction  
> Two cafés each started the year with $10,000 in the bank.
>
> - Café Amber ended the year with **$40,000**.
> - Café Birch ended the year with **$14,000**.
>
> Which café had the healthier year? Commit to an answer (Amber, Birch, or "can't tell"), and name one thing you would want to know.

> [!check]- Answer & Why  
> **Can't tell.** A bank balance shows how much cash is there, not how it got there. Amber's money might have come from customers, from a loan, or from selling its equipment. You need the source of each change. Both cafés are opened up later in this unit, so keep your answer in mind.

### Intuition to Formalism

#### Concrete: one month at Rosa's bike shop

Rosa starts March with $8,000. Here is everything that happened:

1. Customers paid $12,000 for bikes and repairs.
2. She paid her bike supplier $7,000.
3. She paid $3,000 in wages.
4. She paid $1,500 in rent.
5. She bought a repair lift for $4,000, which she will use for years.
6. She sold her old delivery van for $2,500.
7. She received a new $6,000 bank loan.
8. She paid $200 of interest on an earlier loan.
9. She repaid $800 of the amount borrowed on that earlier loan.
10. She sold a $900 bike on credit. The customer has not paid yet.

A running tally of items 1 to 9 ends at $12,000. Cash is up $4,000, or 50%. That sounds like a great month. Now sort the events by **what kind of activity** moved the money.

#### Representational: three buckets

- **Operating cash flow** is cash from day-to-day trade: collecting from customers and paying to run the business.
- **Investing cash flow** is cash from buying or selling long-term things, such as equipment, vehicles and buildings.
- **Financing cash flow** is cash from or to the people who fund the business: lenders and owners.

**Worked example, step by step**

| Event | Bucket | Amount ($) | Why it goes there |
| --- | --- | --- | --- |
| Customers paid | Operating | 12,000 | Selling and repairing bikes is the daily trade. |
| Paid supplier | Operating | (7,000) | These bikes are bought to be resold, as part of that trade. |
| Wages | Operating | (3,000) | A cost of running the shop. |
| Rent | Operating | (1,500) | A cost of running the shop. |
| Bought repair lift | Investing | (4,000) | A long-term item kept to use, not to resell. |
| Sold old van | Investing | 2,500 | Selling a long-term item. |
| New bank loan | Financing | 6,000 | A lender supplied money that must be paid back. |
| Interest | Operating | (200) | The convention used in this course (see the boundary rules below). |
| Loan repayment | Financing | (800) | Returning the borrowed money to the lender. |
| Credit sale | **None** | 0 | No cash has moved. |

Add up each bucket and you have the statement:

| Rosa's Bike Shop: cash-flow statement, March | $ |
| --- | --- |
| Cash from customers | 12,000 |
| Paid to supplier | (7,000) |
| Wages | (3,000) |
| Rent | (1,500) |
| Interest paid | (200) |
| **Operating cash flow** | **300** |
| Repair lift bought | (4,000) |
| Van sold | 2,500 |
| **Investing cash flow** | **(1,500)** |
| New loan | 6,000 |
| Loan repayment | (800) |
| **Financing cash flow** | **5,200** |
| **Net change in cash** | **4,000** |
| Opening cash | 8,000 |
| **Closing cash** | **12,000** |

**Diagnosis:** the daily trade produced only $300. Most of the increase came from borrowing. Without the new loan, Rosa would have ended March with $6,000, which is *less* than she started with.

#### How it links to the balance sheet

```mermaid
flowchart LR
    B0["Balance sheet, end of February<br/>Cash 8,000"] --> T["Add the net change<br/>+4,000"]
    O["Operating<br/>+300"] --> T
    I["Investing<br/>(1,500)"] --> T
    F["Financing<br/>+5,200"] --> T
    T --> B1["Balance sheet, end of March<br/>Cash 12,000"]
```

#### Abstract: the invariant rule

This is your roll-forward applied to cash:

$$
\text{Closing cash} = \text{Opening cash} + \text{Operating} + \text{Investing} + \text{Financing}
$$

Each of the last three terms can be positive or negative. If the result does not match the cash on the closing balance sheet, something is missing, double-counted or given the wrong sign.

#### Your turn: Rosa's April

> [!question] Faded Example  
> April opens with $12,000. Events: customers paid $9,000; supplier paid $6,500; wages $3,000; rent $1,500; interest $150; loan repayment $850; a spare set of long-term workshop tools sold for $1,000.
>
> Fill in the blanks:
>
> - Operating = 9,000 − 6,500 − 3,000 − ____ − ____ = ____
> - Investing = ____
> - Financing = ____
> - Closing cash = ____
>
> Then say in one sentence what happened.

> [!check]- Answer & Why
>
> - Operating = 9,000 − 6,500 − 3,000 − 1,500 − 150 = **(2,150)**. Rent and interest belong here.
> - Investing = **1,000**. Tools kept for years are long-term items, so selling them is not daily trade.
> - Financing = **(850)**. Only the repayment involves returning money to a lender in this bucket.
> - Closing cash = 12,000 − 2,150 + 1,000 − 850 = **10,000**.
>
> The daily trade used up cash in April, and selling tools covered part of the gap. Rosa still has $10,000, but that balance alone would hide the problem.

### First-Principles Mechanism & Misconceptions

#### Why three buckets?

The same $1,000 can have very different futures, depending on where it came from.

| Source | Can it happen again? | What limits it |
| --- | --- | --- |
| Operating | Yes, if customers keep buying and paying | The strength of the trade itself |
| Investing (selling things) | Only while there are things left to sell | A van can be sold once |
| Financing (loans, owner money) | Only if lenders or owners agree again | Loans must be repaid, usually with interest |

A business is **self-funding** in a period when operating cash flow is positive and large enough to pay for its long-term purchases and loan repayments. If it is not, the gap must come from savings, new loans, owner money or asset sales.

#### Sorting test

```mermaid
flowchart TD
    A{"Did cash move?"} -->|No| N["No line on the statement"]
    A -->|Yes| B{"Borrowed money, repayment,<br/>or owners putting in or taking out?"}
    B -->|Yes| F["Financing"]
    B -->|No| C{"Buying or selling<br/>a long-term item?"}
    C -->|Yes| I["Investing"]
    C -->|No| O["Operating"]
```

#### Boundary rules

- **Purpose matters.** A bike bought to resell is operating. A van bought to use for years is investing.
- **Split loan payments.** The borrowed amount itself (the *principal*) is financing. Interest is the price of borrowing, and this course counts it as operating. Some companies show interest paid under financing, so read the line labels before comparing two companies.
- **A minus sign is not a verdict.** Negative investing may mean the business is buying equipment to grow. Negative financing may mean it is paying off debt.
- **One period is not a trend.** A seasonal business can have negative operating cash flow while preparing for its busy months. Check several periods.
- **Layouts differ.** Many published statements start the operating section from net profit and then adjust it. The total answers the same question. Later chapters give you the tools to read those adjustments.

#### Misconception 1: "A rising bank balance proves the business is doing well"

**Predict:** return to your café answer. **Refute** it, or confirm it, with the buckets:

| $ | Café Amber | Café Birch |
| --- | --- | --- |
| Opening cash | 10,000 | 10,000 |
| Operating | (20,000) | 25,000 |
| Investing | 0 | (18,000) |
| Financing | 50,000 | (3,000) |
| **Closing cash** | **40,000** | **14,000** |

Amber's daily trade lost $20,000 of cash, and $50,000 of financing covered it. Birch's trade generated $25,000, enough to buy equipment and pay down a loan with money left over.

**Repair:** replace "Did cash go up?" with "**Which bucket** moved it?"

#### Misconception 2: "Net profit is the cash the business generated"

> [!question] Predict first  
> A wholesaler reports revenue $50,000, cost of goods sold $30,000 and operating expenses $12,000, with no interest or tax. Customers have paid only $35,000 so far; the rest was sold on credit. The wholesaler has paid its supplier $30,000 and all $12,000 of expenses. What are net profit and operating cash flow?

> [!check]- Answer & Why
>
> - Net profit = 50,000 − 30,000 − 12,000 = **8,000**
> - Operating cash flow = 35,000 − 30,000 − 12,000 = **(7,000)**
>
> **Refuted:** the business is profitable and its trade still drained cash. The $15,000 difference between the two results is the money customers have not yet paid.
>
> **Repair:** profit measures value earned minus value used up. Operating cash flow measures money that actually arrived and left. Read both.

### Contrasting Cases

Three businesses, one year each. All figures are cash in dollars.

|  | A: Kitchenware shop | B: Meal-box seller | C: Print shop |
| --- | --- | --- | --- |
| Operating | 40,000 | (30,000) | (12,000) |
| Investing | (25,000) | (10,000) | 90,000 (sold building) |
| Financing | (10,000) | 80,000 (from owners) | (20,000) |
| **Net change** | **5,000** | **40,000** | **58,000** |
| Reading | Self-funding | Living on owner money | Living on an asset sale |

The shop with the **smallest** cash increase is in the strongest position of the three.

#### Look inside B: growth that costs money

The meal-box seller doubled its sales from 5,000 boxes to 10,000, taking revenue from $100,000 to $200,000. But each box brings in $20 and uses $23 of cash, with all operating costs included.

$$
10{,}000 \times (\$20 - \$23) = -\$30{,}000
$$

At 5,000 boxes the drain was $15,000. Doubling sales **doubled the drain**. Revenue growth does not show that each sale is worth making. Check what one unit brings in against what it uses up.

#### Non-example: an event that belongs in no bucket

A supplier delivers $4,000 of goods today, with payment due next month. This is real business activity, but no cash has moved, so today it appears in none of the three buckets. When the payment is made, it will be an operating cash outflow.

#### Red flags you can now spot

A **red flag** is a warning sign that calls for a closer look. It is not proof of wrongdoing.

- Net profit is positive while operating cash flow is negative, especially period after period.
- Cash rises mainly because of financing.
- Asset sales are covering a shortfall in the daily trade.

### Exit Check (Unassisted Production)

Answer from memory before opening any answer.

> [!question] 1. Mechanism recall  
> Name the three buckets, write the equation linking them to the bank balance, and explain why operating cash is judged differently from the other two.

> [!check]- Answer & Why  
> Operating, investing and financing. Closing cash = opening cash + operating + investing + financing.
>
> Operating cash comes from the trade itself, so it can recur as long as customers buy and pay. Asset sales run out when the assets do. Loans and owner money depend on someone agreeing to provide them, and loans must be repaid.

> [!question] 2. Discrimination  
> Sort each event into operating, investing, financing or none.
>
> - (a) Paid the electricity bill
> - (b) Repaid $5,000 of loan principal
> - (c) Bought a delivery truck for cash
> - (d) Owner put in $10,000
> - (e) Made a sale on credit, not yet paid
> - (f) Paid interest on a loan

> [!check]- Answer & Why
>
> - (a) **Operating**: a cost of daily running.
> - (b) **Financing**: borrowed money going back to the lender.
> - (c) **Investing**: a long-term item kept for use.
> - (d) **Financing**: money from an owner, who funds the business.
> - (e) **None**: no cash moved.
> - (f) **Operating** under this course's convention. It differs from (b) because interest is the price of the loan, not the loan itself.

> [!question] 3. Novel transfer  
> Harbor Gym reports net profit of $30,000. Its cash was $20,000 at the start of the year and $52,000 at the end. Operating cash flow was (18,000). Investing cash flow was 45,000, from selling a building.
>
> - (a) Find financing cash flow.
> - (b) The manager says, "Profitable, and cash up 160%. Best year ever." Evaluate this.
> - (c) If operating cash flow stays at (18,000) a year and no other cash moves, how many full years can the gym cover?

> [!check]- Answer & Why
>
> - (a) Financing = 52,000 − 20,000 − (−18,000) − 45,000 = **5,000**. Subtracting a negative operating figure adds 18,000.
> - (b) The 160% is arithmetically right (32,000 ÷ 20,000), but the conclusion is not supported. The daily trade **used** $18,000 despite the reported profit. The increase came from selling a building (45,000) and new financing (5,000), neither of which is dependable income. This is a red flag: find out why profit and operating cash differ.
> - (c) 52,000 ÷ 18,000 is about 2.9, so **two full years**. Cash runs short during the third.

> [!question] 4. Spiral link: back to the missed payroll  
> The wholesaler from Misconception 2 starts the year with $3,000. Operating cash flow is (7,000), with no investing or financing. Run the tally. What does the result mean for wages, and what would have to change?

> [!check]- Answer & Why  
> 3,000 − 7,000 = **(4,000)**. With no overdraft (permission to take the bank account below zero), the business cannot actually pay out money it lacks. Some payments, possibly wages, would be missed despite the $8,000 profit.
>
> It needs at least $4,000 more: by collecting from customers sooner (operating), selling a long-term item (investing), or getting a loan or owner money (financing). Only better operating cash flow addresses a gap that comes from the trade itself.

### Retention Anchors

**Primitives**

- **Operating:** cash from the daily trade.
- **Investing:** cash from buying or selling long-term items.
- **Financing:** cash from or to lenders and owners.
- **Check:** opening cash plus the three buckets equals closing cash.

**Causal edges**

- Credit sale, unpaid → profit can rise while cash does not.
- Weak operating cash → the gap must be filled by savings, assets sold, loans or owner money.
- Each unit losing cash + more units → a bigger drain.

**Refuted misconceptions**

- "More cash in the bank means a good year." Check which bucket supplied it.
- "Net profit is cash generated." Check operating cash flow.
- "Fast revenue growth means the business works." Check the cash per unit.

**Next:** why the income statement can count a sale before the money arrives.

## Chapter 1 Synthesis: Record Profit, Missed Payroll: Why There Are Three Statements

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EV["Business events"] --> VALUE["Value earned and used up"]
    EV --> MONEY["Money in and out"]

    VALUE --> IS["Income statement, over a period<br/>Revenue minus expenses = Net profit"]
    MONEY --> CF["Cash-flow statement, over a period<br/>Operating + Investing + Financing"]

    IS -->|"profit raises equity, loss lowers it"| BS["Balance sheet, on one date<br/>Assets = Liabilities + Equity"]
    CF -->|"closing cash is the cash line"| BS

    EV -->|"earning and paying on different dates"| GAP["Timing gap"]
    GAP --> OWED["Money owed by customers: asset"]
    GAP --> GOODS["Unsold goods: asset"]
    GAP --> BILLS["Unpaid bills: liability"]
    OWED --> BS
    GOODS --> BS
    BILLS --> BS

    FUND["Loans and owner money"] -->|"financing cash, not revenue"| CF
    FUND -->|"changes liabilities or equity"| BS
```

The income statement says whether the trade **earned**. The cash-flow statement says where money **moved**. The balance sheet shows what is **left over and still unsettled**.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you swap them |
| --- | --- | --- | --- |
| **Net profit** vs **operating cash flow** | Did we earn more than we used up? | Did daily trade bring in more money than it paid out? | A profitable firm is assumed able to pay wages |
| **Revenue** vs **cash from customers** | How much value did we earn this period? | How much did customers actually pay this period? | Unpaid sales are treated as money in hand |
| **Cost of goods sold (COGS)** vs **money paid for goods** | What did the goods we *sold* cost? | What did we pay suppliers this period? | Unsold stock is wrongly deducted from profit |
| **Gross** vs **operating** vs **net profit** | Gross: does the selling price cover the goods? | Operating: does it also cover running costs? Net: what remains after interest and tax? | A good gross margin hides heavy running costs or loan costs |
| **Income statement** vs **balance sheet** | What happened *during* a period? | What exists and is owed *on a date*? | A period's total is read as something the firm still has |
| **Operating** vs **financing** cash | Did the trade supply the money? | Did lenders or owners supply it? | Borrowed money is mistaken for success |
| **Equity** vs **cash** | What is left for owners after debts? | How much money can be spent? | Owners' claim is mistaken for a pile of money |

### Interleaved Practice Set

All amounts are in thousands.

> [!question] Problem 1: Where did the gain go?  
> On 1 March a shop has cash of 40, owner's equity of 40 and nothing else. During March:
>
> - It buys goods for 60, paying 45 now and owing 15.
> - It sells goods that cost 40 for a price of 70. Customers pay 30 now and owe 40, due 30 April.
> - It pays 20 in rent and wages.
>
> There is no interest or tax. (a) Find net profit and the change in cash. (b) Build the 31 March balance sheet. (c) Wages of 20 are due on 5 April. What do you conclude?

> [!check]- Answer & Why  
> **(a)** Net profit is 70 − 40 − 20 = **10**. The cash change is 30 − 45 − 20 = **−35**, leaving 5.
>
> **(b)**
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 5 | Owed to supplier | 15 |
| Owed by customers | 40 | Equity (40 + 10) | 50 |
| Unsold goods | 20 |  |  |
| **Total** | **65** | **Total** | **65** |
>
> The 45 difference between profit (+10) and cash (−35) is money owed by customers (40), plus unsold goods (20), less the unpaid supplier bill (15).
>
> **(c)** Cash of 5 cannot cover wages of 20. Unless customers pay early or other money arrives, the shop is **15 short**, even though March was profitable.

> [!question] Problem 2: Sort the month  
> A business (a) receives a bank loan of 100, (b) buys a delivery van for 80 in cash, (c) collects 25 owed from a sale recorded last month, and (d) pays 10 to its owner as a withdrawal.
>
> What is the total effect on this month's profit and on cash, by bucket? Ignore loan interest and later wear on the van.

> [!check]- Answer & Why
>
| Event | Profit | Cash bucket | Balance sheet |
| --- | --- | --- | --- |
| Loan | 0 | Financing +100 | Cash up, loan debt up |
| Van | 0 | Investing −80 | Cash down, van up |
| Collection | 0 | Operating +25 | Cash up, money owed by customers down |
| Withdrawal | 0 | Financing −10 | Cash down, equity down |
>
> Operating is +25, investing −80 and financing +90, so cash rises by **35**. Profit changes by **0**.
>
> The sale behind (c) already counted as revenue last month. Counting it again would record the same sale twice.

> [!question] Problem 3: Same rise, different story  
> Two firms each increased cash by 50 this year.
>
|  | Firm A | Firm B |
| --- | --- | --- |
| Operating | +70 | −40 |
| Investing | −20 | +30 (sold equipment) |
| Financing | 0 | +60 (new loan) |
>
> Firm B also reports a net profit of 25. Which gives more reason for concern, and what would you check next?

> [!check]- Answer & Why  
> **Firm B.** Its daily trade used cash, and the rise came from selling equipment and borrowing. Those sources are limited: equipment can be sold only once, and loans must be repaid.
>
> Firm B's profit is 65 higher than its operating cash flow. Check its balance sheet for growth in money owed by customers or unsold goods, or a fall in unpaid bills. Also check when the loan is due.
>
> One year does not prove failure. A firm building up stock before a busy season could look like this for a while.

> [!question] Problem 4: The repaired margin  
> A firm has revenue of 500, COGS of 300, operating expenses of 150, interest of 20 and tax of 10.
>
> (a) It cuts prices by 10% and sells the same number of items. Tax is zero if there is a loss. Find the new gross margin, operating profit and net profit.  
> (b) A manager then moves 30 of costs from COGS to operating expenses. What improves?  
> (c) The firm has cash of 30, customers owe it 120 due in 60 days, and it owes 90 due in two weeks. Can it pay?

> [!check]- Answer & Why  
> **(a)** Revenue is 450. Gross profit is 150, so gross margin falls from 40% to **33.3%**. Operating profit falls from 50 to **0**. Net profit falls from 20 to **−20**.
>
> **(b)** Gross profit becomes 180 and gross margin returns to **40%**. Operating profit stays 0 and net profit stays −20. The relabelling changed the appearance, not the result. Ask why those costs moved.
>
> **(c)** **Not from these resources in time.** Current assets of 150 exceed current debts of 90, but only 30 is cash now. The firm is **60 short** in two weeks unless it finds other money or agrees new dates.

### Novel Transfer Challenge

> [!question] The studio that is rich in January  
> A fitness studio starts on 1 January with cash of 50 and equity of 50. That day it sells 100 one-year memberships at 12 each, **all paid up front**. Serving each member costs 1.1 per month, paid monthly. There are no other costs, interest or tax.
>
> (a) For January, find revenue, net profit and the change in cash.  
> (b) Build the 31 January balance sheet.  
> (c) If nobody else joins, what happens by December?  
> (d) The owner says, "Operating cash is huge, so let's sell twice as many." Respond.
>
> *Hint: if the money is in the bank but has not been earned, what does the studio still owe?*

> [!check]- Answer & Why  
> **(a)** Revenue is only the value delivered in January: 100 members × 1 = **100**. Expenses are 110, so there is a **loss of 10**. Cash changes by 1,200 − 110 = **+1,090**, all of it operating.
>
> **(b)**
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 1,140 | Service still owed to members | 1,100 |
|  |  | Equity (50 − 10) | 40 |
| **Total** | **1,140** | **Total** | **1,140** |
>
> Most of the cash is matched by a duty to provide 11 more months of service.
>
> **(c)** The year's costs are 100 × 1.1 × 12 = 1,320. The money available is 50 + 1,200 = 1,250. The studio is **70 short** and cannot pay December's costs in full. The year's loss is 120.
>
> **(d)** Each membership brings in 12 and costs 13.2 to serve, a **loss of 1.2 each**. With 200 members, January cash looks even larger (2,230), but the year ends **190 short** instead of 70.
>
> This is the wholesaler's timing gap in reverse. The wholesaler earned before collecting. The studio collects before earning. Strong operating cash in one period does not show that each unit makes money. Read it with the income statement and the balance sheet.


# Earned Is Not Paid: Accrual Accounting

## Booked, Not Banked: Revenue Before Cash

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

## Paid Up Front: Cash Before Revenue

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

## Inventory: A Cost Waiting for Its Sale

## Inventory: A Cost Waiting for Its Sale

### Advance Organizer

**Where you are:** Chapter 2, *Earned Is Not Paid*. You have seen that revenue counts when goods are delivered, even if the cash arrives earlier or later. This unit applies the same timing idea to **costs**.

**What you already have:**

- The **income statement** is the scorecard for a period.
- The **balance sheet** lists what a company has, and who has a claim on it, at one instant.
- A **running tally** follows: opening + increases − decreases = closing.

**The problem solved:** A shop pays for goods in one month and sells them over several. Which month should carry the cost?

**Two terms first:**

- A **retailer** buys finished goods and resells them.
- **Inventory** is goods bought for sale that have not yet been sold. Shop workers often call it "stock". Here that means goods on a shelf, not the "balance at an instant" meaning of *stock*.

> [!question] Entry Prediction  
> A shop starts the month with 10 backpacks that cost $20 each. It buys 100 more at $20 each and sells 30 at $35 each. It also pays $250 for rent and wages. All buying, selling and paying is done in cash during the month, apart from the 10 bags bought earlier.
>
> Commit to one answer:
>
> - **A.** Loss of $1,200, and cash falls by $1,200.
> - **B.** Profit of $200, and cash falls by $1,200.
> - **C.** Profit of $200, and cash rises by $200.

> [!check]- Answer & Why  
> **B.** Profit counts the cost of only the **30 bags sold**. Cash counts payment for all **100 bags bought**. A treats buying as using up. C assumes profit and cash always move together.

### Concrete-to-Abstract Model

#### Follow one bag

| Moment | Cash | Inventory | Income statement |
| --- | --- | --- | --- |
| Shop buys the bag | ($20) | up $20 | nothing |
| Bag sits on the shelf | no change | stays $20 | nothing |
| Shop sells it for $35 | up $35 | down $20 | revenue $35, cost $20, gross profit $15 |

When the shop buys the bag, it swaps $20 of cash for a $20 bag. Both are **assets**. Nothing has been used up, so there is no expense yet.

The cost is **stored** in inventory. When the bag leaves with a customer, the stored $20 moves to the income statement as **cost of goods sold (COGS)**.

This is **matching costs to sales**: the cost of a sold item is counted in the same period as the revenue from selling it.

#### The whole month as a picture

```mermaid
flowchart LR
    O["Opening inventory<br/>10 bags: $200"] --> A
    P["Purchases<br/>100 bags: $2,000"] --> A
    A["Goods the shop could sell<br/>110 bags: $2,200"]
    A -->|"30 sold"| C["Cost of goods sold: $600<br/>(income statement)"]
    A -->|"80 unsold"| E["Closing inventory: $1,600<br/>(balance sheet asset)"]
    R["Revenue: $1,050"] -->|"add"| G["Gross profit: $450"]
    C -->|"subtract"| G
```

Every dollar of the $2,200 goes to one of two places: **used up** (COGS) or **still on hand** (closing inventory).

#### The invariant

The running tally for inventory is:

$$
\text{Closing} = \text{Opening} + \text{Purchases} - \text{COGS}
$$

Rearrange it to find the unknown:

$$
\text{COGS} = \text{Opening} + \text{Purchases} - \text{Closing}
$$

For the backpacks: $200 + 2{,}000 - 1{,}600 = 600$. As a check, 30 bags × $20 = $600.

In this unit, every bag costs the same $20 and each purchase is paid for in cash when it arrives. Changing prices and later payment would need extra steps.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one month, three statements

**Step 1. Find COGS.** $200 + 2{,}000 - 1{,}600 = 600$.  
*Why:* only goods that left the shelf count against this month's sales.

**Step 2. Build the income statement.**

| Income statement (month) | Amount |
| --- | --- |
| Revenue (30 × $35) | $1,050 |
| Cost of goods sold | ($600) |
| Gross profit | $450 |
| Operating expenses (rent, wages) | ($250) |
| Operating profit and net profit* | **$200** |

*This example has no interest or tax.

*Why:* rent and wages paid for this month's running of the shop, so they count now.

**Step 3. Track the cash.**

| Cash-flow statement (month) | Amount |
| --- | --- |
| Cash from customers | $1,050 |
| Cash paid for inventory | ($2,000) |
| Cash paid for rent and wages | ($250) |
| Operating cash flow | **($1,200)** |

*Why:* cash leaves when the shop pays, whether or not the bags have sold. Investing and financing cash flows are zero here.

**Step 4. Link the three statements.**

| Statement | What it shows |
| --- | --- |
| Income statement | $600 of bag cost used up |
| Balance sheet | inventory up from $200 to $1,600; cash $1,200 lower than at the start |
| Cash-flow statement | $2,000 paid for bags |

Profit is $200 and operating cash flow is ($1,200). The $1,400 gap is exactly the **growth in inventory**: $1{,}600 - 200 = 1{,}400$. So **net profit is not the same as cash generated**.

#### Faded practice: the shelf shrinks

A phone-case shop, with all amounts in cash:

| Item | Amount |
| --- | --- |
| Opening inventory | $500 |
| Purchases | $900 |
| Closing inventory | $200 |
| Revenue | $1,800 |
| Operating expenses | $300 |

> [!question] Your turn  
> Step 1 is set up: COGS = 500 + 900 − ___. Finish it. Then find operating profit and operating cash flow, and explain the gap.

> [!check]- Answer & Why
>
> - COGS = 500 + 900 − 200 = **$1,200**
> - Operating profit = 1,800 − 1,200 − 300 = **$300**
> - Operating cash flow = 1,800 − 900 − 300 = **$600**
>
> Cash beats profit by $300 because inventory fell by $300. The shop sold some goods it had paid for earlier. Their cost counts against profit now, but no cash leaves for them now.

#### Misconception repair: "Buying stock is an expense on the day it is paid for"

Test that rule on the backpacks. Suppose next month the shop buys nothing, sells all 80 remaining bags at $35 and pays $250 in operating expenses.

| Profit under each rule | Month 1 | Month 2 |
| --- | --- | --- |
| Wrong: expense when paid | ($1,200) | $2,550 |
| Right: expense when sold | $200 | $950 |

The wrong rule shows a disastrous month followed by a brilliant one. It charges Month 1 for bags that Month 2 sells, so Month 2's sales appear to cost nothing. Yet each bag earned the same $15 of gross profit in both months.

**Repair:** paying changes cash. **Selling** turns the stored cost into an expense.

#### Statement anomaly: growth that deserves questions

| Retailer | Quarter 1 | Quarter 2 |
| --- | --- | --- |
| Revenue | $10,000 | $15,000 |
| COGS | $6,000 | $9,000 |
| Operating expenses | $3,000 | $3,500 |
| Net profit (no interest or tax) | $1,000 | $2,500 |
| Closing inventory (Quarter 1 opened at $4,000) | $4,000 | $12,000 |
| Operating cash flow (all in cash) | $1,000 | ($5,500) |

Revenue rose 50% and profit rose 150%, but inventory tripled and cash drained. For Quarter 2, purchases were $9{,}000 + 12{,}000 - 4{,}000 = 17{,}000$.

This is a **red flag**, meaning a reason to investigate, not proof of trouble. The shop may be stocking up for a busy season. Ask:

1. Are the extra goods likely to sell, and at what price?
2. Was the closing inventory actually counted and priced correctly?

**Why the count matters:** the formula trusts the closing figure. Record it $1,000 too high and COGS comes out $1,000 too low, so profit comes out $1,000 too high. Cash does not change. Neat, professional-looking statements can still flatter profit.

**Why growth is not enough:** also check **unit economics**, meaning what one unit brings in compared with what it costs. A bag bought for $20 and sold for $18 loses $2. Selling more of them raises revenue and deepens the loss.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why did paying for 100 backpacks not lower Month 1's profit by $2,000?

> [!check]- Answer & Why  
> Payment exchanged one asset (cash) for another (inventory). Only the 30 bags sold were used up in earning the month's revenue, so only their $600 cost counted. The unsold cost stays on the balance sheet until those bags leave.

> [!question] 2. Transfer to a new company  
> A headphone store reports the following, with all sales and payments in cash and no interest or tax:
>
| Item | Amount |
| --- | --- |
| Opening inventory | $3,000 |
| Purchases | $8,000 |
| Closing inventory | $6,000 |
| Revenue | $7,500 |
| Operating expenses | $1,500 |
>
> (a) Find COGS, net profit and operating cash flow.  
> (b) A recount shows closing inventory is really $5,200. What changes?  
> (c) What would you investigate?

> [!check]- Answer & Why  
> **(a)** COGS = 3,000 + 8,000 − 6,000 = **$5,000**. Net profit = 7,500 − 5,000 − 1,500 = **$1,000**. Operating cash flow = 7,500 − 8,000 − 1,500 = **($2,000)**.
>
> **(b)** COGS becomes **$5,800** and net profit falls to **$200**. Operating cash flow stays ($2,000), because a recount moves no money. The $800 of goods is no longer on hand, so the formula counts it among the goods that left.
>
> **(c)** Ask where the $800 of goods went (miscounted, broken, stolen or sold without being recorded), why the first count was higher, and why inventory grew so much compared with sales.

### Retention Anchors

**Core primitives**

- **Inventory:** a cost stored as an asset.
- **COGS:** opening inventory + purchases − closing inventory.
- **Matching:** the cost of an item counts when its sale counts.

**Causal edges**

- Buy and pay → cash down, inventory up, profit unchanged.
- Sell → inventory down, COGS up, revenue recorded.
- Inventory grows → cash trails profit, *when all else is paid and collected in cash*.
- Inventory shrinks → cash runs ahead of profit, under the same condition.
- Closing inventory overstated → COGS understated → profit overstated.

**Boundary conditions**

- "Goods that left" may include stolen or broken items, so the formula's result can contain more than sales.
- If customers pay later or in advance, that creates a second gap between profit and cash.
- Rising inventory can be sensible preparation or a warning. The numbers tell you to ask, not which answer is true.

## Bills Not Yet Paid and Money Paid Early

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

## Capitalize or Expense? The Life of a Delivery Van

## Capitalize or Expense? The Life of a Delivery Van

### Advance Organizer

**Where you are:** Chapter 2, Unit 5. So far, profit and cash have split apart over timing gaps of weeks or months. Here one purchase creates a gap lasting **years**.

**Two refreshers:**

- **Bills unpaid and money paid early:** an accrued expense counts against profit before the cash leaves, while a prepaid expense is cash paid before it counts against profit.
- **Cash-flow statement:** it sorts cash movements into operating (running the business), investing (buying and selling long-lived things), and financing (money from and to lenders and owners).

**The problem solved:** A courier pays for a van once but uses it for years. Which year's profit should carry the cost? A wrong answer can make a healthy business look sick, or a weak one look healthy.

> [!question] Entry Prediction  
> On the first day of Year 1, a courier pays **$40,000 cash** for a van. It will use the van for 5 years, then sell it for **$5,000**.
>
> Each year, deliveries bring in $60,000 and running costs (driver, fuel, repairs) take $40,000, all in cash. Ignore tax and loans.
>
> Write down: (a) Year 1 profit, (b) Year 1 change in cash, (c) Year 2 profit and change in cash.

> [!check]- Answer & Why  
> (a) Profit is **$13,000**. (b) Cash changes by **($20,000)**, a fall. (c) Year 2 profit is **$13,000** and cash **rises $20,000**.
>
> **Why:** Cash records the van when it is paid for. Profit records the van as it is used up. The van loses $35,000 of cost over 5 years, so each year's profit carries $7,000.
>
> If you answered ($20,000) for Year 1 profit, you charged the whole van to one year. That is the main trap in this unit.

---

### Concrete-to-Abstract Model

#### Concrete: two kinds of spending

The courier buys diesel on Monday and burns it by Friday. It buys a van on Monday and still has it four years later.

| Spending | Benefit lasts beyond this year? | Treatment | Where profit feels it |
| --- | --- | --- | --- |
| Diesel, oil change, flat-tire repair | No | **Expense** it | All in this year |
| The van | Yes | **Capitalize** it | Spread over the years of use |
| Adding a refrigeration unit to the van | Yes, it adds new ability | **Capitalize** it | Spread over the years of use |

**Capital expenditure** (often shortened to *capex*) is money spent to get, or substantially improve, a long-lived asset. To **capitalize** a cost means to record it as an asset first instead of as an expense right away. Very cheap items, such as a $15 stapler, are usually just expensed even if they last.

#### Representational: one van, five slices

**Depreciation** is the spreading of a long-lived physical asset's cost over the years it is used. Three inputs drive it:

- **Cost:** what was paid ($40,000).
- **Useful life:** how long the business expects to use it (5 years).
- **Salvage value:** what the business expects to sell it for at the end ($5,000).

**Straight-line** depreciation, used here, charges the same amount every year. In the picture below, the full price leaves the bank on day one, five slices are charged to Years 1 through 5, and the salvage value is the part never charged.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A delivery van split into five equal slices labeled Year 1 to Year 5 and a smaller section labeled salvage value, with a bracket over the whole van showing it was paid in full on day one.](Attachments/ch02_it05_v1.jpg)
*One payment, five yearly slices of cost, and a remainder expected back at sale.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

The picture slices the **cost**, not the metal. The van does not physically lose a fifth of itself each year, and the shaded section is not a particular part of the vehicle.

#### Structural: where each piece lands

```mermaid
flowchart TD
    P["Day 1: pay 40,000 for van"]
    P --> CF["Cash-flow statement:<br/>investing outflow 40,000"]
    P --> BS["Balance sheet:<br/>van asset 40,000"]
    BS -->|"each year, 7,000 is used up"| IS["Income statement:<br/>depreciation expense 7,000"]
    BS -->|"after 5 years"| S["Recorded value left: 5,000"]
    S -->|"sold for 5,000"| IN["Cash-flow statement:<br/>investing inflow 5,000"]
```

The yearly arrow moves **no cash**. That makes depreciation a **non-cash expense**: it lowers this period's profit, but no payment goes with it in this period. The cash left earlier, when the van was bought.

The same spreading applied to a bought asset you cannot touch is called **amortization**. A software company that pays $60,000 for a patent it will use for 5 years, with nothing left at the end, records $12,000 of amortization each year.

#### Abstract: the invariant

$$
\text{Yearly depreciation} = \frac{\text{Cost} - \text{Salvage value}}{\text{Useful life in years}}
$$

Over the whole life, if the asset sells for exactly its salvage value:

$$
\text{Total depreciation} = \text{Cost} - \text{Salvage value} = \text{Net cash spent on the asset}
$$

**Same total, different timing.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the van's whole life

**Step 1. Find the amount to spread.**

$$
40{,}000 - 5{,}000 = 35{,}000
$$

*Why:* The business expects to get $5,000 back, so only $35,000 is used up.

**Step 2. Divide by the useful life.**

$$
35{,}000 \div 5 = 7{,}000 \text{ per year}
$$

*Why:* The van helps earn revenue in all five years, so matching costs to sales puts part of its cost in each.

**Step 3. Roll the van's recorded value forward** (opening - decrease = closing). This remaining recorded amount is often called **book value**.

| Year | Opening | Depreciation | Closing |
| --- | --- | --- | --- |
| 1 | $40,000 | ($7,000) | $33,000 |
| 2 | $33,000 | ($7,000) | $26,000 |
| 3 | $26,000 | ($7,000) | $19,000 |
| 4 | $19,000 | ($7,000) | $12,000 |
| 5 | $12,000 | ($7,000) | $5,000, then sold |

*Why:* The balance sheet shows the cost not yet charged to profit. It is **not** a market price. The van might fetch more or less than $33,000 after Year 1.

**Step 4. Trace profit.** Each year: $60{,}000 - 40{,}000 - 7{,}000 = 13{,}000$.

**Step 5. Trace cash, and keep running tallies.** Parentheses mean negative.

| Year | Operating cash | Investing cash | Cash change | Cash tally | Profit | Profit tally |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | $20,000 | ($40,000) | ($20,000) | ($20,000) | $13,000 | $13,000 |
| 2 | $20,000 | $0 | $20,000 | $0 | $13,000 | $26,000 |
| 3 | $20,000 | $0 | $20,000 | $20,000 | $13,000 | $39,000 |
| 4 | $20,000 | $0 | $20,000 | $40,000 | $13,000 | $52,000 |
| 5 | $20,000 | $5,000 | $25,000 | $65,000 | $13,000 | $65,000 |

*Why it matters:* No single year's profit equals its cash change, yet both tallies end at $65,000.

#### Faded step: your turn

> [!question] The bakery oven  
> A bakery pays $26,000 cash for an oven on the first day of Year 1. It expects to use it for 4 years and sell it for $2,000, which it later does. Each year, baking brings in $9,000 more cash than its running costs.
>
> Find: (1) yearly depreciation, (2) Year 1 profit, (3) Year 1 cash change, (4) book value after Year 2, (5) Year 4 cash change, (6) four-year totals of profit and cash.

> [!check]- Answer & Why
>
> 1. $(26{,}000 - 2{,}000) \div 4 = 6{,}000$. Only the used-up cost is spread.
> 2. $9{,}000 - 6{,}000 = 3{,}000$. Profit carries one slice.
> 3. $9{,}000 - 26{,}000 = (17{,}000)$. Cash carries the whole purchase.
> 4. $26{,}000 - 2 \times 6{,}000 = 14{,}000$. This is the cost not yet charged.
> 5. $9{,}000 + 2{,}000 = 11{,}000$. The sale brings cash in under investing.
> 6. Profit: $4 \times 3{,}000 = 12{,}000$. Cash: $-17{,}000 + 9{,}000 + 9{,}000 + 11{,}000 = 12{,}000$. The timing differs, but the totals agree.

#### Misconception repair

**"Depreciation is money set aside to replace the van."**

It is not. Recording $7,000 of depreciation opens no savings account and moves no dollar. The courier could spend all its cash on a second shop and still record $7,000 every year. In Year 5 it would have charged $35,000 in total and might have nothing saved for a new van. Depreciation looks **back** at a cost already incurred. Replacement needs actual cash, and the new van may cost more.

**"The van's full price is an expense in the year it is bought."**

Charging it all at once would show a Year 1 **loss** of $20,000, then profits of $20,000 in Years 2 through 4, although the business did the same work each year. The cash did leave in Year 1, but cash leaving is not the same as value being used up.

**"Net profit tells me how much cash the business made."**

Year 1 shows $13,000 of profit while cash falls $20,000. In Year 2 profit is still $13,000 while cash rises $20,000.

> [!question] Quick check  
> "Depreciation moves no cash, so it is not a real cost." True or false?

> [!check]- Answer & Why  
> **False.** The cost is real: $40,000 was paid and the van is wearing out. "Non-cash" describes only the **timing**. No payment happens in the year the slice is charged.

#### Unit economics: is each delivery worth making?

**Unit economics** here simply means the money made or lost on one unit, in this case one delivery. The courier makes 5,000 deliveries a year at $12 each, with $8 of running costs each.

| Per delivery | 5,000 deliveries | 2,500 deliveries |
| --- | --- | --- |
| Revenue | $12.00 | $12.00 |
| Running costs | ($8.00) | ($8.00) |
| Van depreciation | ($1.40) | ($2.80) |
| **Profit** | **$2.60** | **$1.20** |

The $7,000 van charge stays the same however many deliveries are made. This is a **fixed cost**. Running costs here rise and fall with deliveries. When volume halves, each delivery must carry twice as much of the van.

#### Red flag: the repair that became an "asset"

Suppose $10,000 of the courier's Year 1 running costs are routine repairs. A manager capitalizes them and spreads them over 5 years, at $2,000 a year.

| Year 1 | Repairs expensed (correct) | Repairs capitalized (wrong) |
| --- | --- | --- |
| **Income statement** |  |  |
| Revenue | $60,000 | $60,000 |
| Running costs | ($40,000) | ($30,000) |
| Depreciation | ($7,000) | ($9,000) |
| **Profit** | **$13,000** | **$21,000** |
| **Cash-flow statement** |  |  |
| Operating cash | $20,000 | $30,000 |
| Investing cash | ($40,000) | ($50,000) |
| **Cash change** | **($20,000)** | **($20,000)** |
| **Balance sheet, year end** |  |  |
| Van | $33,000 | $33,000 |
| "Capitalized repairs" | $0 | $8,000 |

The bank balance is identical, yet profit is $8,000 higher and operating cash is $10,000 higher. Strong operating cash flow alone therefore does not clear a company.

A large real case: in 2002 the US telecom company WorldCom disclosed that it had recorded about $3.8 billion of ordinary network fees, paid to other phone companies, as capital expenditure.

**What to look for** (a warning sign to investigate, not proof):

- Capex jumps while the business is not visibly expanding.
- Running costs fall sharply as a percent of revenue with no operating reason. Here they drop from about 67% to 50%.
- New or vaguely named assets appear on the balance sheet.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "Depreciation costs no cash, so profit before depreciation is what a delivery company really earns." Explain the error to them in two or three sentences.

> [!check]- Answer & Why  
> A strong answer: "The vans were paid for in cash, just in an earlier period than the one being charged. They also wear out. Leaving out depreciation treats the vans as free, even though the business must pay real cash to get them."
>
> **Why it works:** It separates *when* cash moves from *whether* a cost exists.

> [!question] 2. Transfer: the fast-growing grocer  
> QuickBasket delivers groceries. Each van costs $30,000, lasts 4 years, and sells for $6,000. Each van makes 2,000 deliveries a year, earning $10 and costing $8 in cash running costs per delivery. There are no other costs.
>
> It has 10 new vans in Year 1. On the first day of Year 2 it buys 20 more, for 30 in total. Its pitch says: "Revenue tripled and operating cash flow is positive."
>
> For both years, find revenue, operating cash flow, and profit. Is growth helping?

> [!check]- Answer & Why  
> Depreciation per van: $(30{,}000 - 6{,}000) \div 4 = 6{,}000$.
>
|  | Year 1 (10 vans) | Year 2 (30 vans) |
| --- | --- | --- |
| Revenue | $200,000 | $600,000 |
| Running costs | ($160,000) | ($480,000) |
| **Operating cash flow** | **$40,000** | **$120,000** |
| Depreciation | ($60,000) | ($180,000) |
| **Profit** | **($20,000)** | **($60,000)** |
| Van purchases (investing) | ($300,000) | ($600,000) |
>
> **Growth is making things worse.** Each delivery earns $2 before the van and carries $3 of van cost, so it loses $1. Tripling deliveries triples the loss.
>
> **Why the pitch misleads:** Both of its claims are true. But van payments sit under investing, so operating cash flow never shows them. Over 4 years, one van brings in $4 \times 4{,}000 + 6{,}000 = 22{,}000$ against a $30,000 price, an $8,000 loss.

---

### Retention Anchors

**Core primitives**

- **Capital expenditure:** spending on a long-lived asset, recorded as an asset first.
- **Depreciation / amortization:** that cost spread over use (physical / non-physical assets).
- **Non-cash expense:** lowers this period's profit with no matching payment this period.
- **Straight-line charge:** (cost - salvage value) ÷ useful life.

**Causal edges**

- Buy asset → investing cash falls now, and an asset appears on the balance sheet.
- Use asset → book value falls, expense rises, cash does not move.
- Capitalize an ordinary cost → this year's profit **and** operating cash flow look better, with no extra cash in the bank.

**Boundary conditions**

- Routine repairs are expensed. Substantial improvements are capitalized.
- Land is generally not depreciated, because it does not get used up in the same way.
- Book value is unused cost, not resale price.
- Straight-line is one pattern of spreading cost; others exist.
- Totals match here because the van sold for exactly its salvage value.

**Carry forward:** Someone chose "5 years" and "$5,000" before knowing what would happen. The next unit, *The Judgments Inside the Numbers*, asks what changes when those choices change.

## The Judgments Inside the Numbers

## The Judgments Inside the Numbers

### Advance Organizer

You have seen that revenue can be booked before cash arrives (ch02.it01: record it when it is earned, on delivery). You have also seen that a delivery van is recorded as an asset and turned into expense over several years (ch02.it05: **capitalize** it, then **depreciate** it).

Both leave open questions. Will every customer actually pay? How many years will the van really last? Nobody knows yet, but the statements must be prepared now. This unit shows where those guesses sit, how far they move profit and assets, and why they do not move cash.

Companies follow rulebooks called **accounting standards**. The two you will meet most often are:

- **GAAP** (Generally Accepted Accounting Principles), usually meaning the United States version.
- **IFRS** (International Financial Reporting Standards), used in many other countries.

These rules say how to record events. In many places they require a reasonable judgment rather than dictate one exact number. Such a judged amount is an **accounting estimate**.

Throughout this unit, amounts are in dollars, and we ignore interest and taxes, so operating profit and net profit are the same.

> [!question] Entry Prediction  
> Harbor Home Goods ends its first year with customers owing it 50,000. Manager Ana expects 4% of that never to be paid. Manager Ben expects 10%. Their sales and payments are identical.
>
> Who reports the higher profit? Who has more cash?

> [!check]- Answer & Why  
> Ana reports more profit, because she records a smaller expected loss. Neither has more cash. A forecast about who will pay does not make anyone pay, or stop anyone from paying.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one year at Harbor

Owners put in 60,000. Then, during the year:

- Harbor sells goods for 200,000 on credit and collects 150,000 of it. Customers still owe 50,000.
- The goods sold cost 120,000, paid in cash. No inventory is left.
- Other operating expenses are 40,000, paid in cash.
- A van costs 30,000 in cash. It is expected to last 5 years, with no resale value.

The 50,000 still owed is **accounts receivable**. Harbor expects 4% of it, or 2,000, never to arrive. This expected loss is held in a **bad-debt allowance**, an amount subtracted from receivables. The matching charge against profit is **bad-debt expense**.

The van's depreciation is 30,000 ÷ 5 = 6,000 a year.

**Income statement, year 1**

| Line | Amount | Judgment involved? |
| --- | --- | --- |
| Revenue | 200,000 | Little in this simple case |
| Cost of goods sold | (120,000) | Little in this simple case |
| Gross profit | 80,000 |  |
| Other operating expenses | (40,000) | Little in this simple case |
| Depreciation | (6,000) | **Useful life** |
| Bad-debt expense | (2,000) | **Bad-debt rate** |
| Net profit | **32,000** |  |

**Cash-flow statement, year 1**

| Line | Amount |
| --- | --- |
| Collected from customers | 150,000 |
| Paid for goods | (120,000) |
| Paid for other operating expenses | (40,000) |
| Operating cash flow | **(10,000)** |
| Investing cash flow: bought van | (30,000) |
| Financing cash flow: owners put money in | 60,000 |
| Cash at year end (the company began with none) | **20,000** |

**Balance sheet, end of year 1**

| Item | Amount |
| --- | --- |
| Cash | 20,000 |
| Receivables 50,000, less allowance (2,000) | 48,000 |
| Van 30,000, less depreciation so far (6,000) | 24,000 |
| Total assets | **92,000** |
| Liabilities | 0 |
| Owners' equity (60,000 put in + 32,000 profit) | **92,000** |

Harbor reports a 32,000 profit while its operations **used** 10,000 of cash. Net profit is not cash generation.

#### Representational: change one judgment at a time

|  | Original (4%, 5 years) | Higher loss rate (10%, 5 years) | Longer life (4%, 10 years) |
| --- | --- | --- | --- |
| Bad-debt expense | 2,000 | 5,000 | 2,000 |
| Depreciation | 6,000 | 6,000 | 3,000 |
| **Net profit** | 32,000 | 29,000 | 35,000 |
| Net receivables | 48,000 | 45,000 | 48,000 |
| Van, net | 24,000 | 24,000 | 27,000 |
| **Total assets** | 92,000 | 89,000 | 95,000 |
| Owners' equity | 92,000 | 89,000 | 95,000 |
| **Operating cash flow** | (10,000) | (10,000) | (10,000) |
| **Cash** | 20,000 | 20,000 | 20,000 |

In each column, assets still equal liabilities plus equity.

```mermaid
flowchart LR
    E["Events: sales, payments, purchases"] --> C["Cash movements"]
    E --> R["Recorded amounts: receivables, van cost"]
    J["Judgments: loss rate, useful life"] --> X["Expenses: bad debt, depreciation"]
    R --> X
    R --> A["Net asset values"]
    X --> A
    X --> P["Profit"]
    A --> Q["Owners' equity"]
```

Notice that no arrow runs from **Judgments** to **Cash movements**.

#### Abstract: the rules

For a company that sets its allowance as a percentage of year-end receivables:

$$
\text{Closing allowance} = \text{loss rate} \times \text{receivables}
$$

$$
\text{Net receivables} = \text{receivables} - \text{closing allowance}
$$

For a van or machine with no resale value, depreciated evenly:

$$
\text{Yearly depreciation} = \frac{\text{cost}}{\text{useful life in years}}
$$

**Invariant:** changing one of these estimates changes expense, and therefore profit, assets and equity. It does not change cash.

#### Faded example: a software company

CloudDesk sells software by subscription. In its first year, customers owe 80,000 at year end. It bought servers (computers that run the software) for 120,000 at the start of the year. With a 5% loss rate and a 4-year server life, profit would be 10,000. Management instead chooses **1%** and **6 years**.

**Step 1 (done for you).** The allowance falls from 5% × 80,000 = 4,000 to 1% × 80,000 = 800. Expense is 3,200 lower, because less loss is expected.

> [!question] Steps 2 to 4 (your turn)  
> 2. How much does yearly depreciation change?  
> 3. What is the new profit?  
> 4. What happens to total assets and to cash?

> [!check]- Answer & Why  
> 2. It falls from 120,000 ÷ 4 = 30,000 to 120,000 ÷ 6 = 20,000, which is 10,000 lower. The same cost is spread over more years.  
> 3. 10,000 + 3,200 + 10,000 = **23,200**, an increase of 132%.  
> 4. Total assets are 13,200 higher. Cash is unchanged, because no customer paid differently and the servers cost 120,000 either way.
>
> Profit more than doubled without one new customer.

### First-Principles Mechanism & Misconceptions

#### Why estimate at all?

The sale happened this year, so the likely cost of non-payment belongs with this year's revenue. This is the matching idea you already know. Waiting until each customer fails would show full profit now and the loss later.

Cash behaves differently because it records only payments that have happened. An estimate is a statement about payments that have not.

#### Using up the allowance

> [!question] Predict  
> In year 2, a customer who owes Harbor 1,500 goes bankrupt. Harbor **writes off** the debt, meaning it removes that specific amount from its books. What happens to year-2 profit?

> [!check]- Answer & Why  
> **Nothing.** The tempting answer is "it falls by 1,500." But the expected loss was already charged against year-1 profit. The write-off only identifies which customer it was.
>
|  | Before | Write-off | After |
| --- | --- | --- | --- |
| Receivables | 50,000 | (1,500) | 48,500 |
| Allowance | 2,000 | (1,500) | 500 |
| Net receivables | 48,000 | 0 | **48,000** |
>
> Profit, total assets and cash are all unchanged.

The allowance rolls forward like other balances you have seen:

$$
\text{Closing allowance} = \text{opening} + \text{bad-debt expense} - \text{write-offs}
$$

**When the estimate is wrong.** Suppose losses on year-1 sales finally total 3,500, not 2,000. The extra 1,500 becomes expense when Harbor learns of it and tops up the allowance. Total expense still equals the total actually lost. The estimate affected **which year** showed it.

The van works similarly. A 5-year or 10-year life still charges 30,000 in total if the van is kept and fully used.

**Revising mid-life.** After two years at 6,000, Harbor's van has 18,000 left on the books. If Harbor now expects 8 years in total, 6 remain, so depreciation becomes 18,000 ÷ 6 = 3,000. Earlier years are not rewritten. GAAP and IFRS both apply a change in estimate from the change onward.

#### Misconception: "Following GAAP or IFRS means profit can't be manipulated"

> [!question] Predict  
> Two companies have identical events. Both say they follow the rules. Must their profits match?

> [!check]- Answer & Why  
> **No.** At Harbor, a 10% loss rate with a 5-year life gives 29,000. A 1% rate with a 10-year life gives 80,000 − 40,000 − 3,000 − 500 = **36,500**.
>
> This does not mean any number is allowed. An estimate needs evidence behind it. But more than one figure may be defensible, and managers can lean toward the flattering one. Some also use unsupportable estimates, which breaks the rules but may not be caught at once.
>
> **Repair:** read "complies with the standards" as a limit on judgment, not the removal of it.

#### Misconception: "Fast revenue growth proves each sale is worthwhile"

**Unit economics** means what one unit, such as one order, earns after the costs it causes. BrightCart sells every order on credit and pays its costs in cash.

| Per order | Year 1 | Year 2, reported | Year 2, using the likely loss |
| --- | --- | --- | --- |
| Price | 100 | 100 | 100 |
| Cost of goods | (70) | (70) | (70) |
| Delivery and handling | (22) | (22) | (22) |
| Expected non-payment | (3) | (3) | (12) |
| Profit per order | 5 | 5 | **(4)** |
| Orders | 1,000 | 3,000 | 3,000 |
| Revenue | 100,000 | 300,000 | 300,000 |
| Total profit | 5,000 | 15,000 | **(12,000)** |

In year 2, BrightCart offered credit to almost anyone. Suppose the evidence points to a 12% loss rate, but management keeps using 3%. Revenue and reported profit both triple, while each new-style order is likely to lose money. Growth then multiplies the loss.

### Contrasting Cases

| Situation | What kind of thing is it? | Profit now | Cash now |
| --- | --- | --- | --- |
| Loss rate cut from 6% to 4% after payment records clearly improve | Supported change in estimate | Rises | No change |
| Loss rate cut from 6% to 2% while selling to riskier buyers | Poorly supported estimate: **warning sign** | Rises | No change |
| Van life raised from 5 to 8 years | Estimate that needs evidence, such as maintenance records | Higher than before | No change |
| Write-off already covered by the allowance | Using up an earlier estimate | No change | No change |
| Customer pays 1,500 already owed | **Non-example:** a payment, not an estimate | No change | Rises 1,500 |

#### Reading for warning signs

| Nimbus Software | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500,000 | 650,000 |
| Net profit | 60,000 | 75,000 |
| Operating cash flow | 55,000 | (5,000) |
| Receivables at year end | 100,000 | 200,000 |
| Allowance at year end | 5,000 (5%) | 4,000 (2%) |

Year-2 write-offs were 3,000. So bad-debt expense was 4,000 − 5,000 + 3,000 = **2,000**.

At the old 5% rate, the closing allowance would be 10,000. Expense would be 10,000 − 5,000 + 3,000 = **8,000**, and profit would be **69,000**, not 75,000. So 6,000 of the reported 15,000 profit increase comes from changing the rate.

Three observations deserve questions:

1. Receivables rose 100% while revenue rose 30%. Are customers paying more slowly, or were many sales made near year end?
2. The loss rate fell while more money was waiting to be collected. What evidence supports that?
3. Profit rose while operating cash flow turned negative. Which payments have not arrived?

These are **red flags**, not proof of wrongdoing. Look for explanations in the **notes**, the written details attached to the statements.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why raising a loss rate lowers profit, but writing off an already-covered debt does not.

> [!check]- Answer & Why  
> Raising the rate records **additional expected loss**, so expense rises and profit falls. A covered write-off removes equal amounts from receivables and the allowance. That loss was already charged, so net receivables and profit stay put. Neither involves a payment, so cash does not move.

> [!question] 2. Discrimination  
> Which of these change profit at the moment they are recorded? Which change cash?  
> A. A covered debt of 900 is written off.  
> B. The loss rate is raised, increasing the required allowance.  
> C. A customer pays 900 already owed.  
> D. A machine's expected life is extended.

> [!check]- Answer & Why  
> **B** lowers profit. **D** raises it compared with the old life, through lower depreciation from then on. **A** changes neither profit nor cash. **C** changes cash only, because the revenue was booked when it was earned.

> [!question] 3. Transfer to a new company  
> A print shop bought a press for 90,000, with a 6-year life and no resale value. After 3 years, it revises the total life to 8 years. In year 4, receivables are 40,000, the opening allowance is 2,000, there are no write-offs, and the loss rate rises from 5% to 8%.
>
> Compared with keeping both old estimates, find the change in year-4 profit, year-end assets and cash.

> [!check]- Answer & Why  
> **Press:** Old depreciation is 15,000. After 3 years, 45,000 remains on the books. With 5 years left, depreciation is 9,000. This raises profit by 6,000.
>
> **Receivables:** At 5%, the closing allowance is 2,000, so expense is 0. At 8%, it is 3,200, so expense is 1,200. This lowers profit by 1,200.
>
> **Combined:** Profit is **4,800 higher**, assets are **4,800 higher** (press +6,000, net receivables −1,200), and cash is **unchanged**. Two judgments can partly offset each other, so check each one separately.

> [!question] 4. Spiral link  
> In December, a firm delivers goods for 10,000 on credit. The goods cost 6,000, paid in cash in an earlier month. It expects 5% not to be collected.
>
> What are the effects on December profit and cash? Then explain how choosing a useful life differs from deciding whether to capitalize a purchase.

> [!check]- Answer & Why  
> Profit is 10,000 − 6,000 − 500 = **3,500**. December cash from these events is **zero**: the customer has not paid, and the goods were paid for earlier.
>
> Deciding to capitalize determines **whether** a purchase starts as an asset. Choosing its useful life determines **how quickly** that asset becomes expense.

### Retention Anchors

**Primitives**

- **Accounting standards:** the rulebooks for reporting, such as GAAP and IFRS.
- **Accounting estimate:** an amount judged because the outcome is not yet known.
- **Bad-debt allowance:** expected uncollectible receivables, subtracted from the total owed.
- **Write-off:** removal of a specific debt given up on.

**Causal edges**

- Higher loss rate → larger required allowance → more expense → lower profit, assets and equity.
- Longer useful life → less yearly depreciation → higher profit, assets and equity for now.
- Covered write-off → receivables and allowance both fall → net receivables unchanged.
- Change of estimate alone → cash unchanged.

**Refuted misconceptions**

- "Reported figures are pure measurements." Some contain judgments about the future.
- "A write-off hits profit a second time." A covered write-off uses the allowance already charged.
- "Net profit equals cash generated." Harbor earned 32,000 while operations used 10,000.
- "Revenue growth validates unit economics." Growth can multiply a loss on each order.
- "Following the standards prevents manipulation." Standards limit judgment but do not remove it.

## Chapter 2 Synthesis: Earned Is Not Paid: Accrual Accounting

The chapter rests on one idea: **profit follows what was earned and used up, while cash follows what was received and paid.** When those happen at different times, the balance sheet holds the difference.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    E["Business activity"] --> T{"Do cash and earning or using happen together?"}

    T -->|"Delivered, not yet collected"| AR["Accounts receivable<br/>asset"]
    T -->|"Collected, not yet delivered"| DR["Deferred revenue<br/>liability"]
    T -->|"Used, not yet paid"| AP["Payables and accrued expenses<br/>liabilities"]
    T -->|"Paid, not yet used or sold"| AS["Inventory, prepaids,<br/>long-lived assets"]

    AR -->|"recorded on delivery"| REV["Revenue"]
    DR -->|"released as delivered"| REV
    AP -->|"recorded as cost is incurred"| EXP["Expenses"]
    AS -->|"COGS, use, depreciation"| EXP

    J["Judgments: loss rate,<br/>useful life, salvage value"] -->|"change the size of"| EXP
    J -->|"change asset values"| AR
    J -->|"change asset values"| AS

    REV --> P["Profit"]
    EXP --> P
    T -->|"actual receipts and payments"| C["Cash"]

    P --> G{"Why do profit and cash differ?"}
    C --> G
    G --> U["Then ask: does each sale earn<br/>more than it costs, and can cash<br/>last until it arrives?"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | If you mix them up |
| --- | --- | --- | --- |
| **Accounts receivable** vs **deferred revenue** | You delivered first and the customer owes you | The customer paid first and you owe delivery | You treat an obligation as something you own, or the reverse |
| **Accounts payable** vs **accrued expense** | The supplier has billed you and you haven't paid | The cost has built up but no bill has arrived | You may leave out a cost because there is no bill, which overstates profit |
| **Prepaid expense** vs **inventory** | You paid ahead for something you will use, such as insurance | You hold goods, or materials for them, that will be sold | You expense by the calendar when the sale should set the timing, or the reverse |
| **Capitalize** vs **expense** | The spending buys or substantially improves a long-lived asset | The spending is routine or used up this period | Capitalizing routine costs flatters this year's profit and operating cash flow |
| **Bad-debt allowance** vs **write-off** | You estimate losses before knowing which debts will fail | You give up on a specific debt | You charge the same loss to profit twice |
| **Depreciation** vs **paying for the asset** | You are recording the asset's use | Cash is leaving to buy it or repay what was borrowed for it | You think depreciation drains cash each year |
| **Profit** vs **cash flow** | You ask what was earned after the costs of earning it | You ask what money moved | A profitable business runs short, or a cash-rich one looks healthier than it is |

### Interleaved Practice Set

All amounts are in dollars. Ignore taxes. Try each problem before opening the answer.

> [!question] Problem 1: One month at a print shop  
> The shop starts March with no balances other than cash. During March it:
>
> - delivers orders worth 9,000 on credit and collects 5,000 of that
> - receives 3,000 in advance for an April job
> - buys paper for 4,000 cash and has 1,500 of it left at month end (the rest went into the delivered orders)
> - pays 2,400 for six months of insurance starting 1 March
> - owes staff 2,000 for March work, to be paid in April
>
> What are March's profit and change in cash?

> [!check]- Answer & Why  
> **Profit is 4,100.**
>
> - Revenue: 9,000 (delivered, whether or not collected)
> - Paper used: 4,000 − 1,500 = 2,500
> - Insurance used: 2,400 ÷ 6 = 400
> - Wages: 2,000
> - Profit: 9,000 − 2,500 − 400 − 2,000 = 4,100
>
> **Cash rises by 1,600:** 5,000 + 3,000 − 4,000 − 2,400 = 1,600.
>
> **Why they differ:** start with profit of 4,100. Subtract receivables (4,000), inventory (1,500) and prepaid insurance (2,000). Add deferred revenue (3,000) and wages owed (2,000). The result is 1,600.

> [!question] Problem 2: Same payment, four stories  
> A café pays 6,000 cash on 1 January. How much reduces January profit in each separate case?
>
> - **A.** Coffee beans bought for resale, with one third sold in January
> - **B.** Rent for January through December
> - **C.** A new oven, used from 1 January, with a 5-year life and no salvage value (straight-line)
> - **D.** Routine servicing of equipment, all done in January

> [!check]- Answer & Why
>
| Case | January expense | Reason |
| --- | --- | --- |
| A | 2,000 | Only the cost of beans sold counts (6,000 ÷ 3) |
| B | 500 | One of twelve months is used (6,000 ÷ 12) |
| C | 100 | 6,000 ÷ 5 = 1,200 a year, or 100 a month |
| D | 6,000 | Routine work is used up now |
>
> Cash falls by 6,000 in every case. **The size of a payment does not tell you the size of the expense.**

> [!question] Problem 3: Two honest-looking forecasts  
> A delivery firm has 20,000 of profit **before** bad debts and van depreciation. It has 50,000 of receivables and no earlier allowance. Its van cost 40,000, has a salvage value of 5,000 and was in use all year.
>
> Manager A expects 4% of receivables to go uncollected and a 7-year van life. Manager B expects 10% and a 5-year life. Find each profit. Who has more cash?

> [!check]- Answer & Why
>
|  | Manager A | Manager B |
| --- | --- | --- |
| Bad-debt expense | 2,000 | 5,000 |
| Depreciation | 35,000 ÷ 7 = 5,000 | 35,000 ÷ 5 = 7,000 |
| Profit | 13,000 | 8,000 |
>
> **Neither has more cash.** Changing the estimates moves profit and asset values but no money. A higher profit is not automatically the better estimate. Ask what evidence supports the loss rate and the van's life.

> [!question] Problem 4: Clean up the draft  
> A shop's draft December profit is 12,000. You find that:
>
> 1. closing inventory was recorded at 8,000 but is really 6,500
> 2. a 4,000 customer advance was recorded as revenue, though nothing has been delivered or spent on it
> 3. December electricity of 700 was left out because the bill arrives in January
>
> What is the corrected profit, and what happens to cash?

> [!check]- Answer & Why  
> **Corrected profit is 5,800:** 12,000 − 1,500 − 4,000 − 700.
>
> - Overstated inventory understated COGS by 1,500.
> - The advance is deferred revenue of 4,000, a liability.
> - The electricity is an accrued expense of 700, also a liability.
>
> **Cash does not change.** The corrections fix the records, not the money that moved.

### Novel Transfer Challenge

> [!question] The drone cleaning plans  
> A new business cleans windows by drone.
>
> - On 1 January it buys a drone for 12,000 cash, with a 4-year life and no salvage value (straight-line).
> - On 1 July it sells 40 twelve-month cleaning plans at 1,200 each, all paid up front.
> - Delivering one plan costs 125 a month in labour and supplies, paid as the work is done.
>
> By 31 December the owner says: "Cash went up, so the plans work. Let's sell 100 more."
>
> 1. What are the year's profit and change in cash?
> 2. What is still owed to customers in the accounts?
> 3. Is the owner right?
> 4. Would a 6-year drone life solve the problem?
>
> Assume there are no other transactions, and ignore any rules about recording expected future losses early.

> [!check]- Answer & Why  
> **1. A loss of 9,000, while cash rises by 6,000.**
>
> - Revenue: 40 × 1,200 × 6/12 = 24,000
> - Delivery cost: 40 × 125 × 6 = 30,000
> - Depreciation: 12,000 ÷ 4 = 3,000
> - Profit: 24,000 − 30,000 − 3,000 = a loss of 9,000
> - Cash: 48,000 − 12,000 − 30,000 = up 6,000
>
> **2. Deferred revenue of 24,000.** This is six months of service still to be delivered.
>
> **3. No.** Each plan brings in 1,200 but costs 1,500 to deliver (125 × 12), so it loses 300 **before** counting the drone. Selling 100 more on the same terms adds 30,000 of losses over the life of those plans, even though cash jumps by 120,000 at the moment of sale.
>
> The existing plans also need another 30,000 of delivery spending (40 × 125 × 6). Cash on hand is only 6,000, leaving a **shortfall of 24,000** unless money comes from somewhere else.
>
> **4. No.** Depreciation would fall from 3,000 to 2,000 and the loss from 9,000 to 8,000. Cash would be the same, and each plan would still lose 300. The fix has to come from a higher price or a lower delivery cost.
>
> **The lesson to carry forward:** check the timing (cash against earning), then the judgments (estimates), then the economics (what each sale earns against what it costs).


# Three Statements, One Machine

## One Event, Every Footprint

## One Event, Every Footprint

### Advance Organizer

**Goal.** Take any business event, trace it through the balance sheet, income statement and cash-flow statement, and check that the result still balances. You will not need debits or credits, the bookkeeper's two-column notation.

**What you are building on**

- **Balance sheet:** at one instant, assets (what the business has) equal liabilities (what it owes) plus equity (the owner's leftover claim).
- **Booked, not banked:** revenue is recorded when the business delivers, even if the customer pays later (accounts receivable).
- **Cash-flow statement:** it records only cash that moved, sorted into operating (running the business), investing (long-term assets) and financing (lenders and owners).
- **Paid up front:** cash received before delivery is deferred revenue, a liability.
- **Bills and prepayments:** an unpaid cost is an accrued expense (a liability), and a cost paid early is a prepaid expense (an asset).
- **Capitalize or expense:** a long-lived purchase becomes an asset, and depreciation later charges its cost as an expense.

**When to use this.** Use it whenever someone describes a transaction, or when the three statements seem to tell different stories.

The companies here are invented. Taxes are ignored, and cash-flow placement follows US accounting standards (US GAAP).

> [!question] Entry Prediction  
> A shop has a month with two events. It borrows $40,000 from a bank. It also delivers goods that cost $6,000 to a customer for $10,000, to be paid next month.
>
> The owner says, "Our best month ever. We are $50,000 richer."
>
> Predict the month's **profit**, **change in cash** and **change in equity**.

> [!check]- Answer & Why
>
> - **Profit is $4,000:** revenue of 10,000 minus cost of goods sold of 6,000.
> - **Cash rose $40,000:** all of it is borrowed. The sale has brought in no cash yet.
> - **Equity rose $4,000:** the loan added an asset (cash) and an equal liability (the debt), so the owner's leftover claim did not change.
>
> The $50,000 adds borrowed money to sales, and neither figure is profit.

### Conceptual Why + Worked Example

#### Why one event leaves several footprints

The identity "assets = liabilities + equity" must hold before and after every event. So one amount cannot change alone. This is the **two-sided effect of every event**: at least two balance-sheet amounts move, in a way that keeps the identity true.

"Two-sided" does not mean one change on each side of the equals sign. Buying equipment with cash raises one asset and lowers another.

The other two statements answer separate questions.

|  | **Cash moved now** | **No cash moved now** |
| --- | --- | --- |
| **Profit changes now** | Cash sale | Credit sale, depreciation |
| **Profit unchanged now** | Loan, equipment purchase, customer advance | Buying inventory on credit |

#### The procedure

```mermaid
flowchart TD
    A["Business event"] --> B["1. Balance sheet: change at least two amounts"]
    B --> C{"2. Value earned or used up now?"}
    C -- Yes --> D["Income statement line, and equity moves with it"]
    C -- No --> E["No income statement line"]
    D --> F{"3. Did cash move?"}
    E --> F
    F -- Yes --> G["Cash-flow line: operating, investing or financing"]
    F -- No --> H["No cash-flow line"]
    G --> I{"4. Do the changes balance?"}
    H --> I
    I -- No --> J["Find the missing or wrong entry"]
    I -- Yes --> K["Arithmetic agrees; truth still needs checking"]
```

Step 4 is the **balance check as an error detector**. The symbol $\Delta$ means "change in":

$$
\Delta\text{Assets} = \Delta\text{Liabilities} + \Delta\text{Equity}
$$

#### Worked example: Cedar Office Supply

Cedar starts the month with these balances.

| Assets | $ | Liabilities and equity | $ |
| --- | --- | --- | --- |
| Cash | 20,000 | Accounts payable | 10,000 |
| Accounts receivable | 0 | Deferred revenue | 0 |
| Inventory | 30,000 | Loan | 20,000 |
| Equipment | 50,000 | Equity | 70,000 |
| **Total** | **100,000** | **Total** | **100,000** |

**Event A, credit sale.** Cedar delivers goods costing $7,000 for $12,000, payable later.

- *Balance sheet:* receivables +12,000, because the customer now owes Cedar. Inventory (7,000), because the goods have left. Parentheses mean a decrease.
- *Income statement:* revenue 12,000 and cost of goods sold 7,000, because delivery happened. Equity +5,000.
- *Cash flow:* none, because nobody has paid.
- *Check:* $+5{,}000 = 0 + 5{,}000$ ✓

**Event B, loan draw.** Cedar borrows $25,000.

- *Balance sheet:* cash +25,000 and loan +25,000, because the money comes with a duty to repay.
- *Income statement:* nothing, because Cedar earned no value.
- *Cash flow:* financing +25,000, because the cash came from a lender.
- *Check:* $+25{,}000 = +25{,}000 + 0$ ✓

**Event C, equipment purchase.** Cedar pays $18,000 cash for shelving it will use for years.

- *Balance sheet:* cash (18,000) and equipment +18,000, because one asset was swapped for another.
- *Income statement:* nothing yet. Depreciation will charge the cost over the years of use.
- *Cash flow:* investing (18,000), because it bought a long-term asset.
- *Check:* $0 = 0 + 0$ ✓

**Event D, customer advance.** A customer pays $6,000 now for desks Cedar will deliver next month.

- *Balance sheet:* cash +6,000 and deferred revenue +6,000, because Cedar owes the customer desks.
- *Income statement:* nothing, because nothing has been delivered.
- *Cash flow:* operating +6,000, because it is cash from a customer.
- *Check:* $+6{,}000 = +6{,}000 + 0$ ✓

#### All footprints together

| Balance-sheet item | Start | A | B | C | D | End |
| --- | --- | --- | --- | --- | --- | --- |
| Cash | 20,000 |  | +25,000 | (18,000) | +6,000 | 33,000 |
| Receivables | 0 | +12,000 |  |  |  | 12,000 |
| Inventory | 30,000 | (7,000) |  |  |  | 23,000 |
| Equipment | 50,000 |  |  | +18,000 |  | 68,000 |
| **Total assets** | **100,000** | **+5,000** | **+25,000** | **0** | **+6,000** | **136,000** |
| Accounts payable | 10,000 |  |  |  |  | 10,000 |
| Deferred revenue | 0 |  |  |  | +6,000 | 6,000 |
| Loan | 20,000 |  | +25,000 |  |  | 45,000 |
| Equity | 70,000 | +5,000 |  |  |  | 75,000 |
| **Total liabilities and equity** | **100,000** | **+5,000** | **+25,000** | **0** | **+6,000** | **136,000** |

| Income statement | $ | Cash-flow statement | $ |
| --- | --- | --- | --- |
| Revenue | 12,000 | Operating (D) | +6,000 |
| Cost of goods sold | (7,000) | Investing (C) | (18,000) |
|  |  | Financing (B) | +25,000 |
| **Profit** | **5,000** | **Change in cash** | **+13,000** |

**Read the result.** Profit was $5,000 and cash rose $13,000, yet the profitable sale supplied none of that cash. Without the loan, cash would have *fallen* by $12,000. **Net profit is not the same as cash generated.**

### Faded Example

Continue from Cedar's ending balances.

> [!question] Fill the missing footprints
>
> - **E:** A customer pays $4,000 of the amount owed from Event A.
> - **F:** Cedar delivers half of the desk order from Event D. Those desks cost Cedar $1,800.
> - **G:** Cedar repays $5,000 of the amount borrowed and also pays $500 of interest, the lender's charge.
>
| Event | Balance-sheet changes | Income statement | Cash flow | Balances? |
| --- | --- | --- | --- | --- |
| E | Cash +4,000; receivables (4,000) | ? | ? | ? |
| F | ? | Revenue 3,000; cost of goods sold (1,800) | ? | ? |
| G | ? | ? | ? | ? |
>
> After filling the table, find ending total assets.

> [!check]- Answer & Why
>
| Event | Balance-sheet changes | Income statement | Cash flow | Check |
| --- | --- | --- | --- | --- |
| E | Cash +4,000; receivables (4,000) | None | Operating +4,000 | 0 = 0 + 0 |
| F | Deferred revenue (3,000); inventory (1,800); equity +1,200 | Revenue 3,000; cost (1,800) | None | (1,800) = (3,000) + 1,200 |
| G | Cash (5,500); loan (5,000); equity (500) | Interest expense (500) | Financing (5,000); operating (500) | (5,500) = (5,000) + (500) |
>
> - **E is not new revenue.** The sale was counted in Event A. Counting it again would record one sale twice.
> - **F earns revenue without cash.** The cash arrived in Event D, and delivery now reduces what Cedar owes the customer.
> - **G has two different parts.** Repaying borrowed money settles a liability and is not an expense. Interest is an expense. US GAAP places interest paid in operating cash flow; international standards (IFRS) can place it differently.
>
> **Ending total assets:** cash 31,500 + receivables 8,000 + inventory 21,200 + equipment 68,000 = **$128,700**. Liabilities of 53,000 plus equity of 75,700 give the same total.

### Boundary Conditions & Failure Modes

#### Not every happening is recorded

A customer signing an order, with no payment and no delivery, generally creates no entry. Start the procedure only when something has been exchanged, earned, used up or otherwise must be recorded.

#### Equity can change without profit

If an owner puts $10,000 into the business, cash and equity both rise. It is a financing cash flow, not revenue.

#### A balanced result can still be wrong

| Error | Does it balance? | Why |
| --- | --- | --- |
| Only one side of a loan is entered | No | An asset rose with no matching claim |
| A loan is recorded as revenue | **Yes** | Cash and equity both rise, so profit is falsely inflated |
| Equipment is recorded as an expense | **Yes** | Cash and equity both fall, so profit is understated |
| A sale is invented | **Yes** | Fake receivables match fake equity |

The check tests arithmetic agreement. To test truth, ask for evidence: a loan agreement, proof of delivery, or a supplier invoice.

#### Following the rules still leaves judgment

Suppose customers owe $100,000. A bad-debt allowance of 5\% lowers profit and receivables by $5,000 when first recorded. An estimate of 2% lowers them by only $2,000.

Both versions balance, and the second shows $3,000 more profit. Accounting standards require a supportable estimate, but there can be room within that requirement. A company can use that room to flatter profit, so compliance alone does not rule out manipulation. An unsupported or deliberately false estimate breaks the rules.

#### Growth does not repair a losing sale

A retailer buys each item for $10 and sells it for $8. Selling 1,000 items gives $8,000 of revenue and a $2,000 loss. Selling 3,000 gives $24,000 of revenue and a $6,000 loss.

Every sale can be traced and balanced correctly. Revenue has tripled, and so has the loss.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace a month  
> Northgate Retail has four events:
>
> 1. It buys a $30,000 van, paying the dealer $10,000 cash and promising the dealer the remaining $20,000 later.
> 2. It sells goods for $8,000 cash. The goods cost $5,000.
> 3. It receives a $700 electricity bill for this month, payable next month.
> 4. It pays $2,400 rent for future months.
>
> Find profit, cash flow by section, and the changes in assets, liabilities and equity.

> [!check]- Answer & Why
>
| Event | Assets | Liabilities | Equity | Cash flow |
| --- | --- | --- | --- | --- |
| 1 | Equipment +30,000; cash (10,000) | Owed to dealer +20,000 | 0 | Investing (10,000) |
| 2 | Cash +8,000; inventory (5,000) | 0 | +3,000 | Operating +8,000 |
| 3 | 0 | Accrued expense +700 | (700) | None |
| 4 | Cash (2,400); prepaid rent +2,400 | 0 | 0 | Operating (2,400) |
>
> - **Profit:** 8,000 − 5,000 − 700 = **$2,300**.
> - **Cash flow:** operating +5,600, investing (10,000), financing 0, for a change of **(4,400)**.
> - **Balance:** assets +23,000 = liabilities +20,700 + equity +2,300.
>
> The dealer's $20,000 never passed through Northgate's cash, so it is not a cash-flow line. The electricity was used now, while the rent covers later months.

> [!question] Problem 2: Find the error  
> A business borrowed $12,000, collected $5,000 already owed by a customer, and made a $9,000 credit sale of goods costing $6,000.
>
> A clerk reports these changes: cash +17,000, receivables +14,000, inventory (6,000), loan +12,000, equity +3,000.
>
> Use the balance check to find the mistake.

> [!check]- Answer & Why  
> Assets changed by +25,000, but liabilities plus equity changed by +15,000. The gap is 10,000.
>
> A gap equal to **twice** an amount suggests that amount was entered in the wrong direction. Half of 10,000 is 5,000, the collection. The clerk added it to receivables instead of subtracting it.
>
> Receivables should change by +9,000 − 5,000 = +4,000. Assets then change by +15,000, which balances. The "twice" pattern is a clue, so confirm it against the events.

> [!question] Transfer: The subscription company  
> Orbit sells scheduling software by subscription. On the first day of the month, customers pay $24,000 for 12 equal months of service. Orbit delivers the first month and pays $1,500 to run its computer servers for that month.
>
> A draft report shows $24,000 of revenue and $22,500 of profit. It balances.
>
> Is it right? What would the correct three footprints be at month-end?

> [!check]- Answer & Why  
> It is wrong. Orbit has earned only one month: 24,000 ÷ 12 = $2,000.
>
| Statement | Correct month-end result |
| --- | --- |
| Income statement | Revenue 2,000 − server cost 1,500 = profit 500 |
| Balance-sheet changes | Cash +22,500 = deferred revenue +22,000 + equity +500 |
| Cash-flow statement | Operating +22,500 |
>
> The draft treats 22,000 of undelivered service as profit instead of a liability. It still balances because the same 22,000 was moved from liabilities into equity.
>
> Operating cash is +22,500 in both versions, so cash will not expose the error. Compare the revenue with what was actually delivered. Recording the full year's payment as revenue now breaks revenue recognition rules.

### Retention Anchors

**Decision triggers.** For every event, ask in order:

1. What balance-sheet amounts changed?
2. Was value earned or used up now?
3. Did cash move, and for what kind of activity?
4. Do the changes balance?

**Invariants**

- Every recorded event changes at least two amounts.
- $\Delta\text{Assets} = \Delta\text{Liabilities} + \Delta\text{Equity}$.
- The cash change on the balance sheet matches the event's total cash-flow lines.
- An event need not appear on all three statements.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "We borrowed, so we made money." | Cash and debt rose; borrowing itself creates no profit. |
| "Profit rose, so cash rose." | Profit and cash answer different questions. |
| "Each transaction goes on one statement." | One event can leave footprints on all three. |
| "It balances, so it is right." | Balanced entries can use the wrong amount, category or period. |
| "Sales are growing, so the business works." | Check what each sale earns after its costs. |

## The Two Bridges Between Balance Sheets

## The Two Bridges Between Balance Sheets

### Advance Organizer

**Where you are:** Chapter 3, *Three Statements, One Machine*. In ch03.it01 you traced one event into every statement it touched. Now you zoom out to a whole year of events.

**The problem:** a balance sheet shows one instant. Two balance sheets show that things changed, but not how. Two lines can be **bridged** (explained from opening value to closing value):

- **Retained earnings**, an equity line, is bridged using the income statement.
- **Cash**, an asset line, is bridged using the cash-flow statement.

If a bridge fails, something is missing from your picture, and you need to find it.

**Refreshers**

- *ch03.it01:* every event has at least two effects, and assets must still equal liabilities plus equity afterward.
- *ch00.it04:* a running tally is opening + increases − decreases = closing, and it can go below zero.

All amounts are in thousands of dollars unless stated. Parentheses mean negative.

> [!question] Entry Prediction  
> A bike shop starts the year with **retained earnings of 40** and ends with **52**. It reports **net profit of 30**. Its cash goes from **50 to 45**.
>
> 1. Is there 52 of cash set aside somewhere in the shop?
> 2. The profit was 30, but retained earnings rose only 12. What is your best explanation for the other 18?

> [!check]- Answer & Why
>
> 1. **No.** The shop has only 45 of cash in total. Retained earnings is a record of how much of the owners' claim came from profit that was kept. It is not a pile of money.
> 2. The most likely explanation is that **18 was awarded to the owners**. This is called a dividend. You should still confirm that nothing else was recorded directly in retained earnings.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete shop

Harbor Street Bikes is a small retailer. Here are its three statements.

**Balance sheets (two instants)**

| Line | Start of year | End of year |
| --- | --- | --- |
| Cash | 50 | 45 |
| Accounts receivable | 20 | 35 |
| Inventory | 60 | 85 |
| Equipment, net of depreciation | 70 | 80 |
| **Total assets** | **200** | **245** |
| Accounts payable | 40 | 53 |
| Bank loan | 50 | 70 |
| Owners' paid-in capital (money owners put in) | 70 | 70 |
| Retained earnings | 40 | 52 |
| **Total liabilities + equity** | **200** | **245** |

**Income statement (the year's span)**

| Line | Amount |
| --- | --- |
| Revenue | 400 |
| Cost of goods sold | (240) |
| **Gross profit** | **160** |
| Operating expenses | (124) |
| **Operating profit** | **36** |
| Interest expense | (6) |
| **Net profit** (taxes ignored for simplicity) | **30** |

**Cash-flow statement (the same span)**

| Line | Amount |
| --- | --- |
| **Operating cash flow** | **18** |
| Equipment bought (investing) | (25) |
| Bank loan received (financing) | 20 |
| Dividends paid (financing) | (18) |
| **Net change in cash** | **(5)** |

Notice three different numbers: profit **30**, operating cash flow **18**, and change in cash **(5)**. Each answers a different question.

#### Stage 2: The picture

Think of each balance sheet as a still photograph. The income statement and cash-flow statement are film of what happened between the photos.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A start-of-year and an end-of-year photograph of a bike shop, linked by one film strip about kept earnings and another about cash moving.](Attachments/ch03_it02_v1.jpg)
*Photos show instants. Film shows the span between them.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**How the picture maps:** photos are balances at an instant, and film strips are flows over a period. The upper strip explains retained earnings, and the lower strip explains cash.

**Where it breaks:** real film shows every moment in order, but statements show only yearly totals. The strips also look independent, yet a paid dividend appears in both. And they explain only two lines, not receivables, inventory or the rest.

The diagram below shows the exact arithmetic and the shared link.

```mermaid
flowchart LR
    subgraph RB["Bridge 1: retained earnings"]
        R0["Opening 40"] -->|"plus 30 net profit"| R1["70"]
        R1 -->|"minus 18 dividends declared"| R2["Closing 52"]
    end
    subgraph CB["Bridge 2: cash"]
        C0["Opening 50"] -->|"plus 18 operating"| C1["68"]
        C1 -->|"minus 25 investing"| C2["43"]
        C2 -->|"plus 2 financing"| C3["Closing 45"]
    end
    D["Dividend of 18"]
    D -.->|"declaring it lowers"| R2
    D -.->|"paying it sits in financing"| C3
```

#### Stage 3: The invariant rules

**Retained earnings** is the running total of all profit the company has earned, minus all dividends it has declared, since it began. Its **roll-forward** is:

$$
\text{Closing RE} = \text{Opening RE} + \text{Net profit} - \text{Dividends declared}
$$

A **dividend** is a distribution to owners. It is **declared** when the company's directors formally commit to it, and **paid** when cash leaves.

The **cash roll-forward** is:

$$
\text{Closing cash} = \text{Opening cash} + \text{Operating} + \text{Investing} + \text{Financing}
$$

Each of the three cash flows keeps its own sign.

#### Worked example: recover the dividend, then tie the cash

Suppose the dividend lines were hidden from you.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Ask what retained earnings would be with no dividend | $40 + 30 = 70$ | All profit raises the owners' claim. |
| 2. Compare with the reported closing figure | $70 - 52 = 18$ | Something removed 18 from that claim. |
| 3. Name it, conditionally | Dividends declared = 18 | This holds only if nothing else hit retained earnings. |
| 4. Check whether it was paid | No "dividends payable" (promised but unpaid) appears | So the cash paid should also be 18. |
| 5. Total financing | $20 - 18 = 2$ | Loan cash came in and dividend cash went out. |
| 6. Add the three flows | $18 - 25 + 2 = -5$ | This is the net change in cash. |
| 7. Tie to the balance sheet | $50 - 5 = 45$ ✔ | It matches the closing cash line. |

#### Faded example: your turn

> [!question] Lumen Coffee  
> Retained earnings: opening **24**, closing **31**. Net profit: **19**. No dividends are unpaid at either date.  
> Cash: opening **33**. Operating **26**, investing **(14)**. Dividends are the only financing item.
>
> 1. Step 1 is done for you: with no dividend, retained earnings would be $24 + 19 = 43$. What was the dividend?
> 2. What is closing cash?
> 3. The shop earned 19. Does your closing cash show 19 more money?

> [!check]- Answer & Why
>
> 1. $43 - 31 = 12$. The gap between "all profit kept" and what was actually kept is the dividend.
> 2. $33 + 26 - 14 - 12 = 33$. With nothing unpaid, the 12 declared is also the 12 paid.
> 3. **No.** Cash did not change at all. Operating activity brought in 26, and investment and the dividend used all 26. Profit is not a count of extra cash.

---

### First-Principles Mechanism & Misconceptions

#### Why the first bridge works

Equity is the owners' leftover claim. Running the business at a profit enlarges that claim. Giving value to owners shrinks it. Retained earnings records exactly those two things.

A dividend has two separate moments:

| Event | Cash | Dividends payable (liability) | Retained earnings | Net profit |
| --- | --- | --- | --- | --- |
| Declare 18 | 0 | +18 | −18 | 0 |
| Pay 18 | −18 | −18 | 0 | 0 |

Both rows keep the accounting identity in balance. So the **retained earnings bridge uses dividends declared**, while the **cash bridge uses dividends paid**.

This unit's cash-flow statements follow US GAAP (the US accounting rulebook), where dividends paid are financing. IFRS, the international rulebook, has allowed operating or financing. Its newer standard, IFRS 18, moves most companies to financing for periods beginning on or after 1 January 2027.

#### Misconception 1: "Retained earnings is a stash of cash"

> [!question] Predict  
> A company reports retained earnings of 500 and cash of 8. Is this impossible?

> [!check]- Answer & Why  
> **Refute:** it is entirely possible. Past profit may have been spent on inventory or equipment, used to repay lenders, or may still be owed by customers.
>
> **Repair:** retained earnings says *where part of the equity claim came from*. The cash line says *how much cash exists now*. No particular asset "belongs" to retained earnings.

#### Misconception 2: "Dividends are an expense"

> [!question] Predict  
> Harbor Street declares and pays 18. Is its net profit 30 or 12?

> [!check]- Answer & Why  
> **Refute:** it is **30**. An expense is value used up to run the business and earn revenue, such as rent or the cost of a bike sold. A dividend earns nothing. It hands owners part of their own claim.
>
> **Repair:** the dividend comes *after* profit. It lowers retained earnings directly and never passes through the income statement. Treating it as an expense would make a generous company look less profitable than an identical stingy one.

#### When a bridge ties but should not reassure you

A tie shows that the totals agree. It does not show that the numbers are good.

- **Estimates still matter.** Suppose management records a smaller bad-debt allowance than the evidence supports. Profit and retained earnings are both higher, cash is unchanged, and both bridges still tie. An optimistic choice within a defensible range can even comply with GAAP while flattering profit.
- **Sorting still matters.** If cash is placed in the wrong section, such as loan money shown as operating, the net change still ties.

#### When the simple bridge does not tie

| Possible reason | What to inspect |
| --- | --- |
| Past figures were **restated** (revised after the fact) | Opening retained earnings and the notes |
| Other entries were recorded directly in equity, including some share repurchases or rule changes | The statement of changes in equity (a schedule of every equity movement) |
| The cash-flow total includes **restricted cash** (cash set aside and not free to use) | The note matching it to balance sheet cash lines |
| Exchange rates changed the value of foreign cash | A separate exchange-rate line on the cash-flow statement |

An unexplained gap is a question to investigate. It is not by itself proof of wrongdoing.

---

### Contrasting Cases

#### Case A: the retailer (Harbor Street Bikes)

Profit was positive, retained earnings rose, and **cash fell**.

#### Case B: the subscription software company

Ledgerly sells software by subscription (often called SaaS). Customers often pay a year in advance. It pays no dividends.

| Measure | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 300 | 600 |
| Net profit | (60) | (120) |
| Average subscribers (actual count) | 1,000 | 2,000 |
| Loss per subscriber (actual dollars) | $60 | $60 |

| Bridge for Year 2 | Opening | Movement | Closing |
| --- | --- | --- | --- |
| Retained earnings | (80) | (120) loss | (200) |
| Cash | 100 | +40 operating, (10) investing | 130 |

Negative retained earnings is often called an **accumulated deficit**.

**Cash rose by 30 while the company lost 120.** Advance payments brought in cash before the service was delivered, so part of that money is still deferred revenue, a promise Ledgerly has to keep.

**Revenue doubled, but the unit economics (profit or loss per customer) did not improve.** Each subscriber still lost $60, so twice as many subscribers meant twice the loss. Neither growth nor rising cash shows that the business model works.

#### Case C: the grocer with an unpaid dividend

| Item | Amount |
| --- | --- |
| Retained earnings: $200 + 50 - 30$ declared | 220 |
| Dividends paid during the year | 20 |
| Still payable at year end | 10 |
| Cash: $80 + 60$ operating $- 35$ investing $- 20$ financing | 85 |

The two bridges correctly use **different dividend amounts**: 30 declared and 20 paid.

#### Non-example: the anomaly the simple bridge cannot explain

| Source | Retained earnings |
| --- | --- |
| Last year's report, closing | 150 |
| This year's report, opening (restated) | 110 |
| Plus this year's net profit | 40 |
| This year's report, closing | 150 |

No dividends were declared or paid.

If you compare the two *originally reported* closing figures, retained earnings did not move despite a profit of 40. You might infer a dividend of 40, but that would be **wrong**. The opening balance was cut by 40, meaning earlier reports had overstated accumulated profit (or a rule change was applied backward).

**Red flag:** this year's opening figure differs from last year's closing figure. Ask which years changed, which accounts were affected and why. It could be an honest correction or something more serious.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Write both roll-forwards. For each, name the statement that supplies the movements. Which uses dividends declared, and which uses dividends paid?

> [!check]- Answer & Why
>
> - Closing retained earnings = opening + net profit − dividends **declared**. Net profit comes from the income statement. Dividends appear in the statement of changes in equity or the notes.
> - Closing cash = opening + operating + investing + financing. These come from the cash-flow statement, which includes dividends **paid**.
>
> Declaring changes the owners' claim. Paying changes cash.

> [!question] 2. Discrimination  
> Which of these change retained earnings, directly or through net profit?  
> (a) Paying a supplier for goods already received  
> (b) Recording this month's rent expense  
> (c) Declaring a dividend  
> (d) Paying a previously declared dividend  
> (e) Buying equipment with cash  
> (f) Receiving a year's subscription in advance

> [!check]- Answer & Why  
> **Only (b) and (c).**
>
> - (b) lowers net profit, which lowers retained earnings.
> - (c) lowers retained earnings directly.
> - (a) and (d) settle liabilities using cash.
> - (e) swaps one asset for another at the moment of purchase. Depreciation expense comes later.
> - (f) raises cash and deferred revenue. Nothing has been earned yet.

> [!question] 3. Novel transfer  
> **Pinecrest Outdoor**
>
| Line | Start | End |
| --- | --- | --- |
| Cash | 90 | 64 |
| Dividends payable | 0 | 8 |
| Retained earnings | 300 | 290 |
>
> Net profit is **25**. Operating cash flow is **31**, investing is **(30)**, and dividends are the only financing item. Nothing else touched retained earnings.
>
> Find the dividends declared and paid, tie out cash, and state what you would tell an owner.

> [!check]- Answer & Why
>
> - **Declared:** $300 + 25 - 290 = 35$.
> - **Paid:** $35 - 8 = 27$, because 8 is still owed.
> - **Cash:** $90 + 31 - 30 - 27 = 64$ ✔
>
> **Diagnosis:** the company was profitable, yet retained earnings fell because it declared more (35) than it earned this year (25). Earlier kept profits make that possible in accounting terms. Cash also fell by 26. This is not automatically a problem, but ask whether a dividend of this size can continue.

> [!question] 4. Spiral link: snapshots, spans and negative tallies
>
> 1. Label each as an instant or a span: retained earnings, net profit, cash, operating cash flow, dividends declared.
> 2. Opening retained earnings is (15). The year's loss is 20, with no dividends. What is closing retained earnings, and how much cash does the company have?

> [!check]- Answer & Why
>
> 1. **Instants:** retained earnings and cash. **Spans:** net profit, operating cash flow and dividends declared.
> 2. $-15 - 20 = -35$. **Cash cannot be determined** from this information. A negative tally means accumulated losses and distributions exceed accumulated profits. It does not mean cash is negative or zero.

---

### Retention Anchors

**Primitives**

- **Retained earnings:** profit kept in the owners' claim, as a running tally.
- **Dividend:** a distribution to owners, not an expense.
- **Cash roll-forward:** opening cash plus the three signed flows equals closing cash.

**Causal edges**

- Net profit → raises retained earnings (a loss lowers it).
- Dividend declared → lowers retained earnings and creates a liability.
- Dividend paid → lowers cash and clears that liability.
- Missing dividend = opening RE + net profit − closing RE, **only if nothing else moved retained earnings**.

**Refuted**

- "Retained earnings is cash." It is part of a claim, not an asset.
- "Dividends reduce profit." They reduce retained earnings after profit.
- "Profit is the cash generated." Harbor Street: 30 profit, 18 operating cash flow, 5 less cash.
- "Growth proves the model." Ledgerly doubled revenue and doubled its loss.
- "GAAP compliance or a clean tie proves good earnings." Estimates can flatter profit while every bridge ties.

**Next:** ch03.it03 takes up why net profit and operating cash flow differ, starting by removing what was not operating cash.

## Profit to Cash I: Strip Out What Was Not Operating Cash

## Profit to Cash I: Strip Out What Was Not Operating Cash

### Advance Organizer

**Goal.** Start with a company's net profit and remove the items that do not belong in operating cash flow. Then explain why removing them creates no money.

**What you already have**

- **The two bridges:** net profit rolls into retained earnings, and the cash-flow statement explains how cash changed.
- **The delivery van:** a capitalized purchase is recorded as an asset, and its cost then reaches profit gradually as depreciation.
- **Accounting judgments:** some expenses depend on estimates, such as how long an asset will last.

**The new idea.** The **indirect method** is a way of presenting operating cash flow that *starts with profit and corrects it*, instead of listing every cash receipt and payment.

**When it applies.** Use it when profit contains either of these:

- A charge that used no cash in this period.
- A gain or loss from selling a long-term asset, whose cash belongs under investing.

This unit covers only those two corrections. Every example assumes that customers paid and bills were settled within the year, and that inventory did not change. The next unit handles the cases where those timing gaps appear. All amounts are in thousands of dollars, and taxes and interest are ignored.

> [!question] Entry Prediction  
> Harbor Home Goods reports net profit of 70. Inside that figure are depreciation of 40, stock-based pay (employees paid in ownership instead of cash) of 20, and a gain of 70 from selling a building.
>
> A classmate says, "Add back the non-cash charges: 70 + 40 + 20 = 130 of operating cash." Do you agree? Write down your number before reading on.

> [!check]- Answer & Why  
> Operating cash flow is **60**, not 130. The classmate left the 70 gain inside operating cash. That gain is part of the building's sale price, which is reported under investing. Counting it in both places counts the same money twice.

### Conceptual Why + Worked Example

#### The statements

Harbor is a retailer. It sold one of its buildings this year and kept trading.

| Income statement | Amount |
| --- | --- |
| Revenue | 900 |
| Cost of goods sold | (540) |
| **Gross profit** | **360** |
| Wages, rent, utilities (paid in cash) | (300) |
| Depreciation | (40) |
| Stock-based pay | (20) |
| Gain on sale of building | 70 |
| **Net profit** | **70** |

The building had cost 200, and 80 of depreciation had been recorded on it. Its **book value** (cost minus depreciation recorded so far) was therefore 120. Harbor sold it for 190.

$$
\text{Gain} = \text{sale price} - \text{book value} = 190 - 120 = 70
$$

Notice the anomaly: without the gain, Harbor's profit would be **zero**.

#### The procedure

```mermaid
flowchart TD
    A["Start with net profit"] --> B{"What kind of item is inside it?"}
    B -->|"Charge that used no cash"| C["Add it back"]
    B -->|"Gain on a long-term asset sale"| D["Subtract the gain"]
    B -->|"Loss on a long-term asset sale"| E["Add the loss back"]
    B -->|"Ordinary cash sale or cost"| F["Leave it alone"]
    D --> G["Report the full sale price under investing"]
    E --> G
```

**Step 1: Start with net profit, 70.** It already includes all the ordinary cash sales and cash costs, so you only need to correct the exceptions.

**Step 2: Add back depreciation, +40.** Depreciation lowered profit, but nobody was paid 40 this year. The cash left when the assets were bought, and it was reported under investing at that time. Subtracting it again from operating cash would count the purchase twice.

**Step 3: Add back stock-based pay, +20.** Employees did real work, so there is a real expense. Harbor paid with **shares** (equal slices of ownership) instead of cash, so no cash left.

**Step 4: Subtract the gain, (70).** The buyer's 190 is one payment, and all of it goes under investing. The 70 gain is already inside that 190.

| Operating cash flow | Amount |
| --- | --- |
| Net profit | 70 |
| Add back: depreciation | 40 |
| Add back: stock-based pay | 20 |
| Remove: gain on sale | (70) |
| **Operating cash flow** | **60** |
| *Investing: proceeds from building sale* | *190* |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" role="img" aria-label="Waterfall from net profit 70, up 40 for depreciation, up 20 for stock pay, down 70 for the gain, ending at operating cash 60">  
 <title>Profit to operating cash (svg_diagram)</title>  
 <rect x="0" y="0" width="560" height="310" fill="`#ffffff`" />  
 <text x="280" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Harbor: profit to operating cash (svg_diagram)</text>  
 <line x1="20" y1="260" x2="540" y2="260" stroke="`#555555`" />  
 <rect x="40" y="148" width="70" height="112" fill="`#4a6fa5`" />  
 <rect x="140" y="84" width="70" height="64" fill="`#3f8f5f`" />  
 <rect x="240" y="52" width="70" height="32" fill="`#3f8f5f`" />  
 <rect x="340" y="52" width="70" height="112" fill="`#c0564b`" />  
 <rect x="440" y="164" width="70" height="96" fill="`#4a6fa5`" />  
 <path d="M110 148H140 M210 84H240 M310 52H340 M410 164H440" stroke="`#555555`" stroke-dasharray="4 3" fill="none" />  
 <g font-size="13" fill="`#111111`" text-anchor="middle">  
 <text x="75" y="141">70</text>  
 <text x="175" y="77">+40</text>  
 <text x="275" y="45">+20</text>  
 <text x="375" y="45">(70)</text>  
 <text x="475" y="157">60</text>  
 <text x="75" y="278">Net profit</text>  
 <text x="175" y="278">Depreciation</text>  
 <text x="275" y="278">Stock pay</text>  
 <text x="375" y="278">Remove gain</text>  
 <text x="475" y="278">Operating cash</text>  
 </g>  
</svg>

**Check it by counting cash.** Customers paid 900. Harbor paid 540 for goods and 300 for wages, rent and utilities.

$$
900 - 540 - 300 = 60
$$

#### Check the link to the balance sheet

| Change during the year | Amount |
| --- | --- |
| Cash (60 operating + 190 investing) | +250 |
| Buildings and equipment (40 depreciation + 120 book value removed) | (160) |
| **Change in total assets** | **+90** |
| Liabilities | 0 |
| Retained earnings (net profit, no dividends) | +70 |
| Paid-in capital (equity recorded for shares given to staff) | +20 |
| **Change in liabilities + equity** | **+90** |

Both sides change by 90, so the statements connect.

#### Why an add-back creates no money

Take a simpler shop with revenue of 500 and cash costs of 420. Change only its depreciation charge.

| Depreciation charged | Net profit | Add-back | Operating cash |
| --- | --- | --- | --- |
| 0 | 80 | 0 | **80** |
| 30 | 50 | 30 | **80** |
| 70 | 10 | 70 | **80** |

A bigger charge lowers profit by exactly as much as it raises the add-back. **Depreciation is not a source of cash.** Cash came from customers. The add-back only cancels a subtraction that never involved a payment.

#### "No cash left, so stock-based pay is free"

It is not free. Suppose the owners' claim on a business is worth 1,100 and is split into 100 shares, or 11 per share. Employees receive 10 new shares as pay. To isolate the effect, assume the total claim stays at 1,100.

$$
\frac{1{,}100}{110} = 10 \text{ per share}
$$

The original 100 shares are now worth 1,000 instead of 1,100. The owners paid the staff with 100 of their own claim. This shrinking of each slice is called **dilution**.

### Faded Example

Ledgerly sells software by subscription (often called SaaS, "software as a service"). Its revenue grew from 300 last year to 420 this year, a 40% rise. Customers pay each month for that month.

| Income statement, this year | Amount |
| --- | --- |
| Revenue | 420 |
| Cash costs | (400) |
| Depreciation and amortization | (15) |
| Stock-based pay | (55) |
| Loss on sale of old servers (sold for 15, book value 25) | (10) |
| **Net profit (loss)** | **(60)** |

> [!question] Fill the blanks
>
| Operating cash flow | Amount |
| --- | --- |
| Net profit (loss) | (60) |
| Depreciation and amortization | ___ |
| Stock-based pay | ___ |
| Loss on server sale | ___ |
| **Operating cash flow** | ___ |
| *Investing: proceeds from server sale* | ___ |
>
> Then answer: what would operating cash flow be if staff had required 55 in cash instead of shares?

> [!check]- Answer & Why
>
| Operating cash flow | Amount | Why |
| --- | --- | --- |
| Net profit (loss) | (60) | Starting point |
| Depreciation and amortization | +15 | No cash paid this year |
| Stock-based pay | +55 | Paid in shares |
| Loss on server sale | +10 | The loss is not a payment |
| **Operating cash flow** | **20** | Matches 420 − 400 |
| *Investing: proceeds* | *15* | The full sale price, not the loss |
>
> With cash pay, operating cash flow would be 20 − 55 = **(35)**.
>
> The positive 20 depends on staff accepting shares. A 40% rise in revenue does **not** show that the subscriptions earn more than it costs to run the business.

### Boundary Conditions & Failure Modes

**The starting line may differ.** Under IFRS, the international accounting standards, many companies have started from profit or loss. For periods beginning on or after 1 January 2027, the new standard IFRS 18 requires operating profit to be the starting point, and companies may apply it early. US GAAP statements still start from net income. Read the first line before adjusting, and reverse only what that starting figure actually contains. [iasplus](https://www.iasplus.com/standard/ias07.htm)[ifrs](https://www.ifrs.org/news-and-events/news/2024/04/new-ifrs-accounting-standard-will-aid-investor-analysis-of-companies-financial-performance/)

**Selling assets may be the business.** A gain on an occasional building sale is different from a company that routinely rents out equipment and then sells it. Under IFRS, those routine sale proceeds are operating cash. Check the company's accounting policy note.

**Depreciation can affect tax.** Where tax rules allow a depreciation deduction, it can lower the tax paid. The saving comes from paying less tax, not from the add-back. Tax depreciation often follows different rules from the figure in the financial statements.

**Following the rules does not make profit reliable.** Two choices can raise reported profit while staying within GAAP or IFRS:

- Management chooses *when* to sell an asset, so a gain can land in a weak year.
- A longer estimated asset life lowers depreciation. The estimate needs support and disclosure, but it involves judgment.

**The add-back list is not a quality score.** A large add-back is not good news by itself. Heavy depreciation often points to assets that will need cash to replace. Heavy stock-based pay points to dilution.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Northside Outfitters reports net profit of 85. It includes:
>
> - Revenue of 800 and cash costs of 670
> - Depreciation of 30 and amortization of 5
> - Stock-based pay of 12
> - A delivery van sold for 28 (cost 50, depreciation to date 30)
> - Shop fittings sold for 3 (book value 9)
>
> Prepare operating cash flow by the indirect method, state the investing inflow from the sales, and check your operating figure another way.

> [!check]- Answer & Why  
> The van's book value is 50 − 30 = 20, so the gain is 28 − 20 = 8. The fittings produce a loss of 9 − 3 = 6.
>
| Item | Amount |
| --- | --- |
| Net profit | 85 |
| Depreciation | 30 |
| Amortization | 5 |
| Stock-based pay | 12 |
| Gain on van | (8) |
| Loss on fittings | 6 |
| **Operating cash flow** | **130** |
>
> **Investing inflow:** 28 + 3 = **31**.
>
> **Check:** 800 − 670 = 130. The gain is subtracted because it sits inside the 28 reported under investing. The loss is added back because no one paid out 6. The company received 3.

> [!question] Transfer: the good-news press release  
> A hotel company announces, "Net profit up 50%, prepared under GAAP."
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 40 | 60 |
| Depreciation | 30 | 12 |
| Gain on property sale (price 100) | 0 | 15 |
>
> There is no stock-based pay and there are no timing gaps. The notes say management lengthened the estimated life of its buildings. What happened to operating cash, and what would you investigate?

> [!check]- Answer & Why
>
> - **Year 1:** 40 + 30 = 70
> - **Year 2:** 60 + 12 − 15 = 57
>
> Operating cash fell by 13, about 18.6%, while profit rose by 50%. The 20 rise in profit breaks down like this:
>
| Source | Effect on profit |
| --- | --- |
| Weaker operating cash | (13) |
| Lower depreciation | +18 |
| Sale gain | +15 |
| **Total** | **+20** |
>
> Ask how much of the lower depreciation comes from the longer estimated life and how much from no longer owning the sold property. Also ask why the property was sold this year. These are **red flags**, meaning reasons to dig further. They are not proof of wrongdoing, and a GAAP label does not settle the question.

### Retention Anchors

**Decision triggers**

- See depreciation or amortization: add it back.
- See stock-based pay: add it back, then count the dilution.
- See a sale gain: subtract it. See a sale loss: add it back. Find the full price under investing.
- See profit rising while operating cash falls: check gains and estimate changes.

**Invariants**

- An add-back cancels a non-cash subtraction. It brings in no money.
- A sale price appears once, under investing (unless selling those assets is part of routine operations).

**Error traps**

- "Net profit is the cash the business generated."
- "More depreciation means more cash."
- "Stock-based pay costs owners nothing."
- Adding the gain because it sounds like good news.
- Putting only the gain or loss under investing instead of the whole sale price.

**Next:** customers who have not paid yet, unsold inventory and unpaid bills can also separate profit from cash. Those are the timing gaps in Profit to Cash II.

## Profit to Cash II: Working-Capital Swings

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

## Investing, Financing, and Free Cash Flow

## Investing, Financing, and Free Cash Flow

### Advance Organizer

**Where you are:** Chapter 3, *Three Statements, One Machine*, Unit 20 of 53.

**What you already have:**

- **Profit to Cash II:** changes in working capital, such as more inventory or more unpaid customer bills, make operating cash differ from profit.
- **The cash-flow statement:** every cash movement is sorted into operating, investing, or financing.
- **The delivery van:** a capitalized purchase takes cash now but reaches the income statement gradually, as depreciation.

**The problem this unit solves:** a company can report a profit *and* a bigger bank balance while its business uses more cash than it produces. You will learn to spot this and name who supplied the difference.

> [!question] Entry Prediction  
> Harbor Roasters, a coffee company, reports these figures for one year ($ thousands):
>
| Item | Amount |
| --- | --- |
| Net profit | 40 |
| Opening cash | 50 |
| Closing cash | 80 |
| Operating cash flow | 30 |
| Equipment and vans bought | (100) |
| New bank loan | 120 |
| Dividends paid | (20) |
>
> Profit is positive and cash rose by 30. **Did the business itself produce spare cash this year?** Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Operations brought in 30, but equipment and vans took 100, leaving the business 70 short.
>
> The bank supplied 120. That covered the 70 shortfall and the 20 dividend, and the remaining 30 raised the cash balance. The higher balance came from a lender, not from selling coffee.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

Harbor's vans and machines are **capital expenditure** (capital spending on long-lasting items). The full 100 leaves the bank now, under investing. The income statement charges only a slice each year as depreciation. That is one reason a profit of 40 can sit beside a large cash drain.

So ask: *after running the business and buying its equipment, what cash is left?* That amount is **free cash flow (FCF)**:

$$
\text{FCF} = \text{Operating cash flow} - \text{Capital spending}
$$

For Harbor, $30 - 100 = -70$.

"Free" means available for lenders, owners, or the cash pile. It does **not** mean every dollar is free of existing promises.

#### Step 2: Money from and to funders

**Debt and share funding flows** are cash movements between the company and its lenders or owners. Two terms first: **principal** is the amount borrowed, and a **buyback** is the company paying cash to take back its own shares (ownership slices).

| Event | Cash | Cash-flow section | Balance sheet | Income statement at that moment |
| --- | --- | --- | --- | --- |
| Borrow | In | Financing | Liability up | Nothing |
| Repay principal | Out | Financing | Liability down | Nothing |
| Sell new shares | In | Financing | Equity up | Nothing |
| Buy back shares | Out | Financing | Equity down | Nothing |
| Pay dividend | Out | Financing | Retained earnings down | Nothing |
| Buy equipment | Out | Investing | Long-term asset up | Nothing yet |

Interest is different from principal. It is an expense, and under US GAAP paying it is an operating cash flow. IFRS has allowed a choice. A newer standard, IFRS 18, required for reporting periods starting from January 2027, puts interest paid in financing for most ordinary companies. Check where interest sits before comparing two companies' FCF.

#### Step 3: The structure

The **self-funding test** asks whether FCF also covers debt repayments, dividends, and buybacks. If it does not, someone or something else must.

```mermaid
flowchart TD
    A["Operating cash flow"] --> C["Free cash flow"]
    B["Capital spending"] -->|subtract| C
    C --> D{"Covers repayments, dividends and buybacks?"}
    D -->|Yes| E["Passes: self-funded, any surplus is spare"]
    D -->|No| F["Fails: there is a shortfall"]
    G["Lenders: new borrowing"] --> F
    H["Owners: new shares"] --> F
    I["Buyers: asset sales"] --> F
    J["Past cash: balance falls"] --> F
```

#### Step 4: The invariant

$$
\text{Self-funding result} = \text{FCF} - (\text{Debt repaid} + \text{Dividends} + \text{Buybacks})
$$

Zero or more passes. Below zero fails. This is a working test for diagnosis, not a measure defined by accounting standards.

The cash roll-forward then forces this to balance, assuming there are no other investing or financing lines:

$$
\text{New borrowing} + \text{New shares} + \text{Asset sales} - \text{Increase in cash} = -\,\text{Self-funding result}
$$

A fall in cash counts as a negative increase, so subtracting it adds a source. For Harbor, the result is $-70 - 20 = -90$, and the sources are $120 - 30 = 90$. It balances.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a fast-growing software company

CloudDesk sells software by subscription (often called SaaS, "software as a service"). Customers pay recurring fees. Figures are in $ millions.

Revenue rose from 100 to 150. Opening cash was 30 and closing cash was 50.

| Cash-flow line | Amount |
| --- | --- |
| Net loss | (20) |
| Add back depreciation | 5 |
| Add back stock-based pay | 12 |
| Increase in accounts receivable | (15) |
| Increase in deferred revenue | 8 |
| **Operating cash flow** | **(10)** |
| Capital spending | (15) |
| New borrowing | 10 |
| Debt repaid | (5) |
| New shares sold | 40 |
| **Change in cash** | **20** |

**1. Read operating cash: $-10$.** *Why:* this shows whether running the business produces cash. Customers paying early (deferred revenue) helped by 8, while unpaid customer bills absorbed 15.

**2. Subtract capital spending: $-10 - 15 = -25$.** *Why:* the company needs its equipment and systems as well as its daily operations.

**3. Run the self-funding test: $-25 - 5 = -30$.** *Why:* the loan repayment also has to be paid. CloudDesk fails.

**4. Name the funders: $10 + 40 - 20 = 30$.** *Why:* lenders and share buyers supplied 50. Of that, 30 covered the shortfall and 20 raised the cash balance. Most of the money came from share buyers.

**5. Diagnose.** Revenue grew $50 / 100 = 50\%$, but each revenue dollar used up about 17 cents of free cash flow ($-25 / 150$). Without the new loan and shares, and with everything else unchanged, closing cash would have been **zero** ($30 - 10 - 15 - 5$).

**6. Look behind the add-back.** Paying staff 12 in shares saved cash, but it shrinks each existing owner's slice. Had the same pay been in cash, FCF would have been about $-37$, ignoring tax effects.

#### Faded practice: a retailer opening stores

Northgate Outfitters reports the following ($ millions). Opening cash was 45 and closing cash was 40.

| Cash-flow line | Amount |
| --- | --- |
| Net profit | 30 |
| Add back depreciation | 20 |
| Increase in inventory | (25) |
| Increase in accounts payable | 10 |
| **Operating cash flow** | **35** |
| Capital spending on new stores | (75) |
| New borrowing | 50 |
| Debt repaid | (5) |
| Dividends | (10) |

> [!question] Your turn  
> Step 1 is done: operating cash flow is 35.
>
> 2. What is free cash flow?
> 3. What is the self-funding result?
> 4. Who or what supplied the shortfall?

> [!check]- Answer & Why  
> **2.** $35 - 75 = -40$. New stores cost more than operations produced.
>
> **3.** $-40 - 5 - 10 = -55$. The repayment and dividend add to what must be paid.
>
> **4.** The lender supplied 50 and the company's earlier cash supplied 5 (the balance fell from 45 to 40). Together that is 55.
>
> **Reading it:** profit is 30 and operating cash is positive, yet the expansion depends on borrowing. So does part of the payout, since FCF cannot cover any of the dividend.

#### Misconception repair

**"Borrowing brought in cash, so the business is strong."** A loan raises cash and a liability by the same amount. It creates no revenue and no profit, and it leaves equity unchanged at that moment. It shows that a lender agreed to lend, on a promise of repayment. That is not cash earned from customers.

**"Negative FCF means the business is failing."** The same FCF can come from very different businesses:

|  | Northgate | Rustline (another retailer) |
| --- | --- | --- |
| Operating cash flow | 35 | (30) |
| Capital spending | 75 | 10 |
| **Free cash flow** | **(40)** | **(40)** |

Northgate's operations produce cash, and it is spending heavily on new stores. Rustline's operations drain cash before it buys anything. Northgate may be investing sensibly, but that depends on whether the new stores later produce enough cash. Rustline needs evidence that its operations can turn around.

**"Net profit is the cash the business generated."** Northgate earned a profit of 30 and had FCF of $-40$. Profit, operating cash, and FCF answer three different questions.

**"Fast growth proves the economics work."** CloudDesk grew 50% while failing the self-funding test. Growth shows that sales are rising. It does not show that those sales will ever leave spare cash.

**"The accounts follow GAAP, so they cannot be steered."** Accounting standards leave room for judgment, and FCF itself is not a GAAP or IFRS measure, so companies may define it differently. Watch for these:

| Move | What flatters the picture | What to check |
| --- | --- | --- |
| Treating a cost as a long-term asset | Profit and operating cash look higher now | FCF, and why capital spending jumped |
| Postponing equipment purchases | This year's FCF rises | Capital spending over several years |
| Publishing an "adjusted" FCF | Chosen cash costs may be left out | Rebuild it from the statement |

The first move has an instructive limit. Spending 10 recorded as an expense gives operating cash of $-10$ and FCF of $-10$. Recorded as an asset, it gives operating cash of 0, capital spending of 10, and FCF of $-10$ again (ignoring tax effects). FCF sees through the label.

The line between judgment and rule-breaking matters. In 2002, WorldCom disclosed that about $3.8 billion of fees for using other firms' networks had been wrongly recorded as capital spending. That violated GAAP. It shows why operating cash should never be read without the investing section.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a new loan is left out of free cash flow even though it puts real cash in the bank.

> [!check]- Answer & Why  
> FCF measures the cash left after operations and capital spending. A loan comes from a funder and creates a duty to repay, so it is a way of *covering* a shortfall. Counting it inside FCF would hide the very shortfall you are trying to find.

> [!question] Apply it to a new company  
> Vista Fitness, a gym chain, says: "Profitable, paying dividends, and cash is up." Opening cash was 10 and closing cash was 14 ($ millions).
>
| Cash-flow line | Amount |
| --- | --- |
| Net profit | 25 |
| Remove gain on sale of a building | (12) |
| Add back depreciation | 6 |
| Increase in accounts receivable | (4) |
| **Operating cash flow** | **15** |
| Capital spending | (35) |
| Cash from selling the building | 30 |
| New borrowing | 20 |
| Debt repaid | (8) |
| Dividends | (18) |
>
> Find FCF and the self-funding result, name the funders, and judge the company's claim. State one thing you would investigate next.

> [!check]- Answer & Why  
> **FCF:** $15 - 35 = -20$.
>
> **Self-funding result:** $-20 - 8 - 18 = -46$. It fails.
>
> **Funders:** the building buyer supplied 30 and the lender 20. Of that 50, 46 covered the shortfall and 4 raised cash.
>
> **Judgment:** each part of the claim is true, but together they mislead. Profit includes a 12 gain from the building. The dividend was not covered by FCF. The same building cannot be sold again, and without that 30 the company would have needed another 16 just to avoid running out of cash ($14 - 30 = -16$), other things unchanged.
>
> **Investigate next:** whether the 35 of capital spending replaces worn equipment or opens new gyms, and when the debt falls due. Replacement spending is likely to recur just to stay in business. Spending on new gyms is worth it only if they later produce cash.

### Retention Anchors

**Core primitives**

- **Free cash flow** = operating cash flow − capital spending.
- **Funding flows** = borrowing, repayment, share sales, buybacks, and dividends.
- **Self-funding test:** does FCF cover repayments, dividends, and buybacks?

**Causal edges**

- Capital purchase → cash leaves now → expense arrives gradually as depreciation.
- New loan → cash and liability rise → no revenue or profit.
- Shortfall → new debt, new shares, asset sales, or a lower cash balance.

**Boundary conditions**

- Negative FCF is a question, not a verdict. Check operating cash, what the spending bought, and whether funding can continue.
- Positive FCF does not prove health. Postponed equipment purchases can produce it.
- One year can mislead, so compare several.
- Check how FCF was defined, where interest was classified, and how much pay was given in shares.

## Build All Three, Then Solve the Payroll Puzzle

## Build All Three, Then Solve the Payroll Puzzle

### Advance Organizer

**Goal.** Turn a list of business events into an income statement, a balance sheet and a cash-flow statement. Then explain, line by line, why profit and cash moved differently.

**Prerequisite refresher.** Operating cash flow comes from running the business, investing cash flow from buying and selling long-term items, financing cash flow from lenders and owners, and free cash flow is operating cash flow minus spending on long-term assets.

**When to use this.** Use it when you have opening balances and a list of events, or when a company's success story needs testing against its records.

**What connects here.** In Chapter 1, a profitable wholesaler ran out of cash. You have since traced single events through the statements and seen how unpaid sales, stock and unpaid bills move cash. Now you assemble the whole machine.

**Two new ideas**

- **Three-statement construction:** building all three statements from one set of records.
- **Profit-to-cash reconciliation:** a line-by-line bridge from profit to the change in cash.

The statements follow **accrual accounting**, which records revenue when it is earned and expenses when they are matched to sales or used up, whether or not cash has moved. This unit does not ask how costs would change if sales changed.

### The Case

Harbor Supply is a wholesaler that sells goods by the case. These figures are a fresh example. It starts the quarter with:

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 75 | Accounts payable (owed to suppliers) | 25 |
| Accounts receivable (owed by customers) | 40 | Bank loan | 55 |
| Inventory | 30 | Owners' paid-in capital (money put in for shares) | 90 |
| Equipment, after depreciation | 60 | Retained earnings (profit kept in the business) | 35 |
| **Total** | **205** | **Total** | **205** |

*All table amounts are in thousands of dollars. Parentheses mean a reduction or an outflow. The examples ignore income tax and assume every customer will eventually pay.*

During the quarter:

1. Sold 2,000 cases at $100 each, all on credit.
2. Those cases had cost $70 each.
3. Bought 2,300 more cases at $70 each, on credit.
4. Collected $150,000 from customers.
5. Paid suppliers $150,000.
6. Staff earned $28,000 in wages, of which $26,000 was paid.
7. Paid $12,000 rent for two quarters. One quarter has been used.
8. Bought a truck for $20,000 cash.
9. Recorded $5,000 of depreciation.
10. Paid $1,000 interest and repaid $5,000 of the loan.
11. Paid owners a $4,000 dividend.

Next week, **$10,000 of payroll** falls due.

> [!question] Entry Prediction  
> Harbor's net profit for the quarter turns out to be $20,000. It started with $75,000 of cash. Will it end with about $95,000, about $75,000, or less than $10,000? Write down your choice and one reason.

> [!check]- Answer & Why  
> It ends with **$7,000**, which is $3,000 short of payroll. Adding profit to opening cash fails because some revenue has not been collected, some cash bought things that are not yet expenses, and some payments (loan repayment, dividend) never count as expenses.

### Conceptual Why + Worked Example

#### Why three statements fit together

The three statements are three views of the same events.

- The **balance sheet** shows what exists at one instant.
- The **income statement** shows the profit earned over the period.
- The **cash-flow statement** shows why cash changed over the period.

Every event has at least two effects that keep assets equal to liabilities plus equity. Rearranging that identity gives:

$$
\text{Change in cash}=\text{change in liabilities}+\text{change in equity}-\text{change in non-cash assets}
$$

So the change in cash can always be explained by the other balance-sheet lines. Profit is only one part of the change in equity.

```mermaid
flowchart TD
    A["Opening balance sheet"] --> B["Record each event's effects"]
    B --> C["Income statement"]
    B --> D["Closing balance sheet"]
    C -->|"net profit raises retained earnings"| D
    C -->|"net profit starts the bridge"| E["Cash-flow statement"]
    A --> F["Change in each balance-sheet line"]
    D --> F
    F -->|"explains profit versus cash"| E
    E -->|"ending cash must match"| D
```

#### Step 1: Record every event's effects

**Why:** if each row keeps the identity balanced, the finished statements will connect. RE means retained earnings. O, I and F mean operating, investing and financing cash.

| Event | Asset effects | Liability and equity effects | Profit | Cash |
| --- | --- | --- | --- | --- |
| 1. Credit sales | Receivable +200 | RE +200 | +200 | 0 |
| 2. Cost of cases sold | Inventory (140) | RE (140) | (140) | 0 |
| 3. Stock bought on credit | Inventory +161 | Payable +161 | 0 | 0 |
| 4. Collections | Cash +150, receivable (150) | None | 0 | +150 O |
| 5. Supplier payments | Cash (150) | Payable (150) | 0 | (150) O |
| 6. Wages | Cash (26) | Accrued wages +2, RE (28) | (28) | (26) O |
| 7. Rent | Cash (12), prepaid rent +6 | RE (6) | (6) | (12) O |
| 8. Truck | Cash (20), equipment +20 | None | 0 | (20) I |
| 9. Depreciation | Equipment (5) | RE (5) | (5) | 0 |
| 10. Interest and repayment | Cash (6) | Loan (5), RE (1) | (1) | (1) O, (5) F |
| 11. Dividend | Cash (4) | RE (4) | 0 | (4) F |
| **Total** |  |  | **20** | **(68)** |

A dividend lowers retained earnings but is not an expense. It hands profit to owners and is not a cost of earning it.

#### Step 2: Build the income statement

**Why:** only the Profit column belongs here.

| Income statement for the quarter | Amount |
| --- | --- |
| Revenue | 200 |
| Cost of goods sold | (140) |
| **Gross profit** | **60** |
| Wages, rent and depreciation (28 + 6 + 5) | (39) |
| **Operating profit** | **21** |
| Interest | (1) |
| **Net profit** | **20** |

#### Step 3: Roll every balance forward

**Why:** each closing balance is its opening balance plus increases minus decreases. Retained earnings is $35+20-4=51$.

| Balance-sheet line | Opening | Change | Closing |
| --- | --- | --- | --- |
| Cash | 75 | (68) | 7 |
| Accounts receivable | 40 | 50 | 90 |
| Inventory | 30 | 21 | 51 |
| Prepaid rent | 0 | 6 | 6 |
| Equipment | 60 | 15 | 75 |
| **Total assets** | **205** | **24** | **229** |
| Accounts payable | 25 | 11 | 36 |
| Accrued wages | 0 | 2 | 2 |
| Bank loan | 55 | (5) | 50 |
| Paid-in capital | 90 | 0 | 90 |
| Retained earnings | 35 | 16 | 51 |
| **Total liabilities and equity** | **205** | **24** | **229** |

#### Step 4: Build the cash-flow statement and bridge

**Why:** the indirect method starts with profit, then removes the differences between profit and cash.

| Line | Amount | Why profit and cash differ | Running total |
| --- | --- | --- | --- |
| Net profit | 20 | Starting point | 20 |
| Add depreciation | 5 | Expense with no cash paid now | 25 |
| Receivables rose | (50) | Sales exceeded collections | (25) |
| Inventory rose | (21) | Purchases exceeded the cost of cases sold | (46) |
| Prepaid rent rose | (6) | Paid before use | (52) |
| Payables rose | 11 | Purchases exceeded supplier payments | (41) |
| Accrued wages rose | 2 | Earned by staff but not yet paid | **(39)** |
| **Operating cash flow** | **(39)** |  |  |
| Truck (investing cash flow) | (20) | Long-term asset paid for now | (59) |
| Loan repayment (financing) | (5) | Returns borrowed money | (64) |
| Dividend (financing) | (4) | Pays owners | (68) |
| **Change in cash** | **(68)** |  |  |

Opening cash of 75 less 68 gives **7**, matching the balance sheet.

#### Step 5: Write the diagnosis

> Harbor earned $20,000 of profit but its cash fell by $68,000. Customers still owe $50,000 more than at the start. Additional stock and prepaid rent absorbed $27,000. Higher unpaid supplier bills and wages, plus the depreciation add-back, offset $18,000. Operations therefore used $39,000. The truck, loan repayment and dividend used another $29,000. Harbor has $7,000 for a $10,000 payroll.

Free cash flow is $-39-20=-59$ thousand, so Harbor did not fund itself from operations this quarter. One quarter does not show whether this will continue.

#### Step 6: Check the unit figures

| Per case sold | Calculation | Result |
| --- | --- | --- |
| Gross profit | $60,000 ÷ 2,000 | $30.00 |
| Operating profit | $21,000 ÷ 2,000 | $10.50 |
| Operating cash flow | ($39,000) ÷ 2,000 | ($19.50) |

A positive profit per case can sit beside negative cash per case. A revenue-growth headline reports none of these three figures. The cash figure includes the timing of this quarter's purchases and collections, so it is not a permanent loss on each case.

### Faded Example

Corner Cycle, a bike shop, opens with cash 40, receivables 5, inventory 60, equipment 25, payables 30, paid-in capital 80 and retained earnings 20.

This quarter it:

- sold 400 bikes at $300 each, receiving $110,000 immediately and leaving $10,000 on credit;
- recorded their cost at $200 each;
- bought $100,000 of stock on credit and paid suppliers $95,000;
- collected $8,000 from credit customers;
- paid $25,000 of operating expenses;
- recorded $3,000 of depreciation;
- bought $35,000 of fixtures with cash.

> [!question] Fill the missing steps  
> Amounts are in thousands.
>
> 1. Net profit = 120 − ___ − 25 − 3 = ___
> 2. Closing receivables = 5 + 10 − ___ = ___
> 3. Closing inventory = 60 + ___ − ___ = ___
> 4. Closing payables = ___
> 5. Operating cash flow = profit ___ + depreciation 3 − receivable rise ___ − inventory rise ___ + payable rise ___ = ___
> 6. Closing cash = 40 + operating cash flow ___ − fixtures 35 = ___
> 7. Check the balance sheet, then explain in two sentences why profit and cash differ.

> [!check]- Answer & Why
>
> 1. $120-80-25-3=12$. Only the cost of bikes **sold** is cost of goods sold.
> 2. $5+10-8=7$.
> 3. $60+100-80=80$.
> 4. $30+100-95=35$.
> 5. $12+3-2-20+5=-2$. Extra receivables and stock absorb cash, while extra unpaid bills conserve it.
> 6. $40-2-35=3$.
> 7. Assets are $3+7+80+57=147$. Liabilities plus equity are $35+80+(20+12)=147$.
>
> Corner Cycle earned $12,000, but operations used $2,000, mainly because stock rose by $20,000. It then spent $35,000 on fixtures, so cash fell by $37,000.

### Boundary Conditions & Failure Modes

#### A balanced sheet can still be wrong

**Balancing catches one-sided errors. It cannot confirm that an event happened or was recorded correctly.**

Suppose Harbor also records a $30,000 sale of goods, costing $21,000, that it has not delivered. Revenue has not yet been earned.

| Measure | Correct | With the early sale |
| --- | --- | --- |
| Net profit | 20 | 29 |
| Receivables | 90 | 120 |
| Inventory | 51 | 30 |
| Total assets | 229 | 238 |
| Liabilities plus equity | 229 | 238 |
| Operating cash flow | (39) | (39) |

Reported profit rises 45%, the sheet balances, and no extra cash exists. Leaving a real bill completely unrecorded can also leave a sheet balanced.

#### Following accounting standards still involves judgment

GAAP and IFRS are sets of accounting rules. They require some amounts to be estimated, including the allowance for customers who may not pay.

Suppose $2,000 and $9,000 are being considered as Harbor's allowance. The first gives profit of $18,000 and the second $11,000. Cash is identical. Ask what evidence supports the estimate and whether the method changed. Choosing a figure just to hit a profit target is biased reporting, yet it can be hard to detect from the totals. A statement that a company follows GAAP is therefore no guarantee against earnings manipulation.

#### Operating cash flow can also be distorted

Suppose $8,000 recorded as part of the truck was really a routine repair. A repair should be an expense, but here it sits in equipment.

| Ignoring any related depreciation | As recorded | Corrected |
| --- | --- | --- |
| Net profit | 20 | 12 |
| Operating cash flow | (39) | (47) |
| Spending on long-term assets | (20) | (12) |
| Free cash flow | (59) | (59) |

The error flatters both profit and operating cash flow. Free cash flow exposes the full spending.

#### Other places the shortcut fails

- **Exchanges without cash:** equipment financed directly by a loan changes two balances but creates no cash flow.
- **Asset sales:** remove the gain from operating cash flow and show the full sale proceeds under investing.
- **Different rules:** this unit puts interest paid in operating cash flow, as US GAAP does. Under IFRS 18, for reporting periods beginning on or after 1 January 2027, most non-financial companies show it in financing and begin the indirect method with operating profit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the software company  
> TaskNest sells software subscriptions. It opens with cash $100,000, receivables $10,000, equipment $30,000, deferred revenue $20,000 (paid by customers for service still owed), paid-in capital $200,000 and retained earnings of ($80,000).
>
> This quarter it:
>
> - collects the $10,000 receivable;
> - collects $240,000 in advance for new annual subscriptions and delivers $60,000 of that service;
> - delivers all the $20,000 of service owed at the start;
> - pays $30,000 of hosting and support costs, which are its cost of goods sold;
> - incurs $90,000 of sales and marketing expense and pays $75,000;
> - pays $40,000 of salaries and also gives $10,000 of stock-based pay;
> - records $5,000 of depreciation;
> - buys $8,000 of equipment with cash.
>
> It served 250 customers. Revenue last quarter was $50,000.
>
> Build all three statements and reconcile profit to operating cash flow. Then assess the chief executive's claim: "Revenue grew 60% and cash nearly tripled what we earned, so our customers are clearly profitable."

> [!check]- Answer & Why  
> Amounts are in thousands.
>
| Income statement | Amount |
| --- | --- |
| Revenue (60 + 20) | 80 |
| Cost of goods sold | (30) |
| Gross profit | 50 |
| Sales, salaries, stock pay, depreciation (90 + 40 + 10 + 5) | (145) |
| Operating loss and net loss | (95) |
>
| Cash-flow statement | Amount |
| --- | --- |
| Net loss | (95) |
| Depreciation and stock-based pay | 15 |
| Receivables fell | 10 |
| Deferred revenue rose | 160 |
| Accrued sales expense rose | 15 |
| **Operating cash flow** | **105** |
| Investing cash flow | (8) |
| Financing cash flow | 0 |
| **Change in cash** | **97** |
| Opening cash | 100 |
| **Closing cash** | **197** |
>
| Closing balance sheet | Amount |
| --- | --- |
| Cash 197 + receivables 0 + equipment 33 | **230** |
| Deferred revenue | 180 |
| Accrued expense | 15 |
| Paid-in capital | 210 |
| Retained earnings | (175) |
| **Liabilities plus equity** | **230** |
>
> **Diagnosis.** There are no "earnings" here: TaskNest lost $95,000. Cash rose mainly because customers paid before receiving service. TaskNest still owes $180,000 of service, which will cost money to deliver.
>
> Per customer served, revenue is $320, gross profit $200 and operating loss $380. Revenue did grow 60%, but growth and cash received do not show that customers are profitable. This quarter also does not prove they can never be profitable, since some selling expense may win business lasting beyond it.

> [!question] Transfer: the furniture chain  
> A chain reports net profit of $90,000 and a balanced balance sheet. You learn:
>
> - depreciation was $10,000;
> - profit includes a $40,000 gain from selling a building for $100,000;
> - receivables rose $35,000, inventory rose $5,000 and payables rose $8,000;
> - revenue includes a $25,000 sale of sofas costing $15,000. They remain in the warehouse, and the buyer has not yet accepted them;
> - new equipment costing $50,000 was financed directly by the lender.
>
> Find operating cash flow. What is profit after correcting the sofa sale and setting aside the building gain? How do the building and equipment transactions appear in cash flows?

> [!check]- Answer & Why  
> **Operating cash flow** is $90+10-40-35-5+8=28$, or $28,000.
>
> **Sofas:** they have not been delivered or accepted, so remove the $25,000 revenue and $15,000 cost. Profit falls by $10,000 to $80,000. Receivables fall and inventory rises in the correction, leaving operating cash flow at $28,000.
>
> **Building:** setting aside the one-off gain leaves **$40,000** of profit, compared with the $90,000 headline. The full $100,000 received is an investing inflow.
>
> **Equipment:** the lender-financed purchase adds equipment and debt without moving the company's cash. It is disclosed as a non-cash transaction, not as investing outflow plus financing inflow.
>
> The original balance sheet could balance despite the premature sale because both sides included its effect.

### Retention Anchors

**Decision triggers**

- Profit is up but cash is not: inspect changes in balance-sheet lines.
- Cash is up despite a loss: check advance payments, unpaid expenses, borrowing and asset sales.
- Profit and operating cash both look strong: check what was recorded as a long-term asset.
- Revenue is growing: check profit and cash per unit separately.

**Invariants**

- Assets = liabilities + equity.
- Closing retained earnings = opening + net profit − dividends.
- Operating + investing + financing cash flow = change in cash.
- Cash-flow ending cash = balance-sheet cash.

**Error traps**

- Net profit is not cash generated.
- A balanced sheet does not prove the entries are true.
- An increase in a non-cash asset is subtracted only when the change reflects a cash-versus-profit difference; separate investing and non-cash exchanges.
- A dividend or loan repayment uses cash without being an operating expense.

Next, you will look more closely at what happens when sales rise but customers are slow to pay.

## Chapter 3 Synthesis: Three Statements, One Machine

**[Unverified] This label covers the whole sheet.** I built it from your retention anchors and introductory accounting principles, without checking an outside source. All companies and figures in the problems are invented for practice.

### Cross-Unit Mental Model Map

Each layer needs the one before it:

1. **Record events**, because every statement is built from them.
2. **Link balance sheets** through retained earnings (accumulated profit kept in the business) and cash.
3. **Explain why profit differs from cash**, using non-cash items and then timing gaps.
4. **Judge funding**, using free cash flow (FCF): operating cash flow minus capital spending.

"Working capital" below means day-to-day balances such as receivables (owed by customers), inventory and payables (owed to suppliers).

```mermaid
flowchart TD
    E["Business event"] --> BS["Balance sheet<br/>Assets = Liabilities + Equity"]
    E --> Q1{"Value earned or used up now?"}
    E --> Q2{"Cash moved?"}
    U["Revenue and cost per unit"] --> NP
    Q1 -->|Yes| NP["Net profit or loss"]
    NP -->|Profit raises, loss lowers| RE["Retained earnings"]
    DIV["Dividend declared"] -->|Lowers| RE
    DIV -->|Creates| PAY["Dividend payable"]
    RE --> BS
    PAY --> BS
    NP -->|Starting point| ADJ["Remove non-cash items<br/>and sale gains or losses"]
    ADJ --> WC["Adjust for working-capital changes"]
    WC --> OCF["Operating cash flow"]
    Q2 -->|Investing| ICF["Investing cash flow"]
    Q2 -->|Financing| FIN["Financing cash flow"]
    Q2 -->|Operating| OCF
    PAY -->|When paid| FIN
    OCF --> CASH["Opening cash + three flows<br/>= closing cash"]
    ICF --> CASH
    FIN --> CASH
    CASH --> BS
    OCF --> FCF["Free cash flow"]
    ICF -->|Subtract capital spending only| FCF
    FCF --> TEST{"Covers repayments,<br/>dividends and buybacks?"}
```

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when asking | Use B when asking | Failure mode |
| --- | --- | --- | --- |
| Net profit / Operating cash flow | What was earned after expenses? | What cash did operations produce or use? | Treating profit as money in the bank |
| Revenue / Borrowing | Was value earned from a customer? | Was money received that must be repaid? | Counting a loan as income |
| Expense / Dividend | What was used up to run the business? | What was distributed to owners? | Subtracting dividends to get profit |
| Dividend declared / Dividend paid | Has the company created the obligation? | Has the cash left? | Reducing retained earnings twice |
| Non-cash add-back / Working-capital change | Did an item affect profit without using cash? | Did an operating asset or liability change? | Thinking depreciation brings in cash |
| Gain on sale / Sale proceeds | How much above book value (the recorded amount) was the price? | How much cash arrived? | Counting the gain twice |
| Operating expense / Capital purchase | Is the benefit used up now? | Will the benefit last into later periods? | Flattering profit by recording an expense as an asset |
| Operating cash flow / FCF | What did operations generate? | What remains after capital spending? | Ignoring the cost of equipment |
| Retained earnings / Cash | How much accumulated profit was kept? | How much money is held? | Trying to "spend" retained earnings |
| Balanced / Correct | Do the totals tie? | Are the amounts, categories and periods right? | Treating a tie as proof |
| Growth / Unit economics | Is total activity rising? | Does each sale earn more than it costs? | Scaling a loss |

### Interleaved Practice Set

Try each one before opening the answer. Assume no taxes or interest.

> [!question] 1. Four events, three statements  
> Kestrel Bikes has these events during a year:
>
> - Borrows 500
> - Buys equipment for 300 cash
> - Sells goods for 200 on credit (customers have not paid). The goods came from existing inventory and cost 120
> - Records 30 of depreciation
>
> Find net profit, the three cash flows and FCF. Then show that the balance-sheet changes balance.

> [!check]- Answer & Why  
> **Net profit:** 200 − 120 − 30 = **50**
>
> **Operating cash flow:** 50 + 30 (depreciation) − 200 (receivables rose) + 120 (inventory fell) = **0**
>
> **Investing:** **−300**. **Financing:** **+500**. **Cash change:** **+200**.
>
> **FCF:** 0 − 300 = **−300**
>
> **Balance check:**
>
> - Assets: cash +200, receivables +200, inventory −120, equipment +270, for a total of **+550**
> - Claims: debt +500 and retained earnings +50, for a total of **+550**
>
> **Why:** There was profit of 50, but no cash came from customers. The higher cash balance came from borrowing.
>
> **If you missed it:** Take one event at a time and ask the four questions from "One Event, Every Footprint."

> [!question] 2. A loss with more cash  
> A snack-box company starts with zero cash. Customers prepay 40,000 for 2,000 boxes at 20 each. By year-end it has delivered 1,200 boxes. Each box costs 23 in cash to supply, paid at delivery. There are no other costs.
>
> Find profit and operating cash flow. Can the remaining cash cover the boxes still owed?

> [!check]- Answer & Why  
> Money received before delivery is a liability called **unearned revenue**: the company still owes the goods.
>
> - **Revenue:** 1,200 × 20 = 24,000
> - **Costs:** 1,200 × 23 = 27,600
> - **Net loss:** **−3,600**
> - **Unearned revenue:** 800 × 20 = 16,000
> - **Operating cash flow:** −3,600 + 16,000 = **+12,400**
>
> The remaining 800 boxes will cost 800 × 23 = **18,400**. With only 12,400 on hand, the company is **6,000 short**, assuming costs stay the same and no other money comes in.
>
> **Why:** Advance payments lifted cash, but each box loses 3. More orders on the same terms would add cash at first and a larger loss later.

> [!question] 3. Same spending, different picture  
> Two companies each collect 500 in cash revenue, pay 200 of ordinary costs, and pay another 200 to build software. Suppose they judge the software spending differently:
>
> - **A** records all 200 as an expense.
> - **B** records it as a long-term asset and writes off 40 this year (amortization).
>
> Compare profit, operating cash flow, investing cash flow and FCF. Which company generated more total cash?

> [!check]- Answer & Why
>
| Measure | A | B |
| --- | --- | --- |
| Net profit | 100 | 260 |
| Operating cash flow | 100 | 300 |
| Investing cash flow | 0 | −200 |
| FCF | 100 | 100 |
| Total cash change | +100 | +100 |
>
> **Neither generated more cash.** B looks stronger on profit and operating cash flow because of how the spending was classified.
>
> FCF matches **only if** its definition counts the software spending as capital spending. If a company's definition leaves it out, B would report FCF of 300.
>
> **Why it matters:** The treatment must be supported by the facts and the accounting rules. It is not a free choice.

> [!question] 4. Steady cash, but how?  
> Marlow Print reports:
>
> - Net profit 150, including a gain from selling equipment with a book value of 50 for 90
> - Depreciation 60
> - Receivables up 45, inventory down 10, payables down 15
> - Equipment purchases of 100
> - Loan repayment of 30, with no new loans or share sales
> - Retained earnings of 400 at the start and 470 at the end
>
> Dividends were paid in full this year and nothing else moved retained earnings. Find the dividend, the three cash flows and FCF. Did Marlow fund itself from FCF?

> [!check]- Answer & Why  
> **Dividend:** 400 + 150 − 470 = **80**
>
> **Operating cash flow:** 150 + 60 − 40 (gain) − 45 + 10 − 15 = **120**
>
> **Investing:** −100 + 90 = **−10**
>
> **Financing:** −30 − 80 = **−110**
>
> **Cash change:** 120 − 10 − 110 = **0**
>
> **FCF:** 120 − 100 = **20**
>
> **No.** Repayment and dividends needed 110, but FCF supplied 20. The **90** shortfall was covered by the equipment sale.
>
> **Why:** An unchanged cash balance can hide a funding gap. Ask whether the company can keep selling assets without hurting its operations.

### Novel Transfer Challenge

> [!question] The battery-swap turnaround  
> Tidewater rents charged batteries to delivery riders. Its founder says: "We are profitable, operations generate cash and our cash went up. We have turned the corner."
>
> **Opening balance sheet**
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 100 | Payables | 60 |
| Receivables | 40 | Loan | 300 |
| Batteries | 500 | Share capital | 200 |
|  |  | Retained earnings | 80 |
| **Total** | **640** | **Total** | **640** |
>
> **This year**
>
> - Revenue 600; ending receivables 80
> - Operating costs 520, excluding the items below; ending payables 150
> - Staff paid with shares: 50
> - Depreciation 40. It was 100 last year, and management now assumes batteries last longer
> - Batteries with a book value of 30 sold for 90
> - New batteries bought for 150 cash
> - Loan repayment of 20; no dividends
>
> **Tasks**
>
> 1. Build profit, the three cash flows and the closing balance sheet.
> 2. Test the founder's claim.
> 3. Name the information you would ask for next.

> [!check]- Answer & Why  
> **1. Build the statements**
>
> **Net profit:** 600 − 520 − 50 − 40 + 60 (gain) = **50**
>
> **Operating cash flow:** 50 + 50 (share pay) + 40 (depreciation) − 60 (gain) − 40 (receivables) + 90 (payables) = **130**
>
> **Investing:** 90 − 150 = **−60**. **Financing:** **−20**.
>
> **Cash:** 100 + 130 − 60 − 20 = **150**
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 150 | Payables | 150 |
| Receivables | 80 | Loan | 280 |
| Batteries | 580 | Share capital | 250 |
|  |  | Retained earnings | 130 |
| **Total** | **810** | **Total** | **810** |
>
> **2. Test the claim**
>
> The three statements tie, but the evidence does not yet show a turnaround.
>
> - **Sale gain:** 60 of the profit came from selling batteries.
> - **Estimate change:** Had depreciation stayed at 100, profit would be 60 lower. Without both this effect and the gain, the result is a **loss of 70**. This is a what-if comparison, not proof that the new estimate is wrong.
> - **Slower payments to suppliers:** Payables rose by 90. Had they stayed flat, operating cash flow would be **40** instead of 130.
> - **FCF:** 130 − 150 = **−20**.
> - **Share pay:** It used no cash, but it can dilute existing owners (shrink their share of the company).
>
> **3. Ask for**
>
> - Evidence on actual battery life
> - Revenue and full cost per battery swap, including battery wear
> - The age of unpaid supplier bills and customer balances
> - How much of the 150 purchase replaced old batteries and how much added capacity
> - Several years of results
>
> **Ready to move on?** Explain, without looking, why profit, operating cash flow and the cash balance can each rise while the business model remains unproven. If one of the three is hard to explain, revisit its bridge in the map first.


# Working-Capital Traps: Where Cash Gets Stuck

## Sales Up, Collections Stalled: Receivable Days

## Sales Up, Collections Stalled: Receivable Days

### Advance Organizer

**Where you are:** Chapter 4 is about **working capital**, the money tied up in running day-to-day business. This unit covers the first place cash gets stuck: customers who have not paid yet.

**What you bring:**

- **Revenue before cash:** revenue is recorded when the work is delivered, even if payment comes later.
- **Working-capital swings:** a rise in accounts receivable is subtracted from profit to get operating cash flow.
- **Judgments:** the bad-debt allowance is an estimate of how much customers will never pay.

**The problem solved:** "Receivables rose by $420,000" tells you little on its own. You will turn that balance into a number of days, find what caused the change, and work out how much cash it trapped.

> [!question] Entry Prediction  
> A company sells $1,000 of services every day on **credit**. It sends an **invoice** (a bill stating what is owed) the same day, and every customer pays exactly 30 days later.
>
> 1. Once this routine is well established, how much is unpaid on any given day?
> 2. Customers then start taking 45 days, and sales do not change. What happens to revenue, profit, and cash?

> [!check]- Answer & Why
>
> 1. **$30,000.** The last 30 days of invoices are still waiting. Each day one new day of sales joins the unpaid pile and the oldest day is paid off.
> 2. **Revenue and profit stay the same**, assuming everyone still pays in the end, because the same work is delivered. The unpaid pile grows to **$45,000**, so **cash is $15,000 lower** than it would have been.
>
> The extra 15 days of waiting holds back 15 days of sales.

### Concrete-to-Abstract Model

#### The anomaly

Larkspur Systems sells software services to businesses. It bills after delivering the work, and its **payment terms** (the deadline printed on the invoice) are 30 days.

| Statement line | Year 1 | Year 2 |
| --- | --- | --- |
| Income statement: revenue (all on credit) | $3,650,000 | $4,380,000 |
| Income statement: net profit | $365,000 | $500,000 |
| Balance sheet: accounts receivable at year-end, before any bad-debt allowance | $300,000 | $720,000 |
| Cash-flow statement: operating cash flow | $440,000 | $160,000 |

Revenue rose 20% and profit rose about 37%, yet operating cash flow fell about 64%. Net profit is not the same as cash generated.

The Year 2 cash-flow statement shows the link (other working-capital lines did not change):

| Operating cash flow, Year 2 | Amount |
| --- | --- |
| Net profit | $500,000 |
| Add back depreciation (non-cash) | 80,000 |
| Subtract increase in receivables | (420,000) |
| **Operating cash flow** | **$160,000** |

#### How one sale moves through the statements

```mermaid
flowchart LR
    A["Work delivered and invoiced"] --> B["Income statement: revenue"]
    A --> C["Balance sheet: receivable rises"]
    B --> D["Net profit"]
    C -->|"customer pays"| E["Balance sheet: cash rises, receivable falls"]
    C -->|"balance grew over the period"| F["Cash-flow statement: subtract the increase"]
    D --> F
    F --> G["Operating cash flow"]
```

Think of receivables as a waiting line. Invoices join when work is delivered and leave when customers pay. The longer each one waits, the more are in the line.

#### From the line to a rule

First, find how much joins the line on a typical day. **Average daily sales** is the period's sales spread evenly over its days:

$$
\text{average daily sales} = \frac{\text{credit sales in the period}}{\text{days in the period}}
$$

If $1,000 joins daily and $30,000 is waiting, the line holds 30 days of sales. That count is **days sales outstanding (DSO)**, also called receivable days:

$$
\text{DSO} = \frac{\text{accounts receivable}}{\text{average daily sales}}
$$

Rearranged, it gives the rule that lets you predict cash:

$$
\text{accounts receivable} = \text{average daily sales} \times \text{DSO}
$$

This unit uses the **closing** (period-end) balance. Some analysts average the opening and closing balances, so use one method for every period you compare.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Larkspur

**Step 1: Find sales per day.** This puts both years on the same daily footing.

- Year 1: $3,650,000 ÷ 365 = $10,000
- Year 2: $4,380,000 ÷ 365 = $12,000

**Step 2: Convert each balance into days.** This shows how long the money is waiting.

- Year 1: $300,000 ÷ $10,000 = **30 days**, which matches the terms.
- Year 2: $720,000 ÷ $12,000 = **60 days**, twice the terms.

**Step 3: Split the $420,000 increase.** More sales and slower payment both lengthen the line, so measure them separately.

| Cause | Calculation | Cash tied up |
| --- | --- | --- |
| More sales, at the old 30 days | ($12,000 − $10,000) × 30 | $60,000 |
| Slower collection, at the new daily sales | (60 − 30) × $12,000 | $360,000 |
| **Total increase** |  | **$420,000** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 330" role="img" aria-label="Receivables drawn as area. The Year 1 rectangle is 30 days wide and 10 thousand dollars per day tall. A thin strip on top adds 60 thousand from higher sales. A large block to the right adds 360 thousand from 30 extra days of waiting." style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Receivables as area: days unpaid times sales per day</title>  
<text x="10" y="24" font-size="15" font-weight="bold" fill="currentColor">(svg_diagram) Receivables = days unpaid × sales per day</text>  
<rect x="90" y="110" width="210" height="160" fill="`#5b84d6`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="90" y="78" width="210" height="32" fill="`#3da872`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="300" y="78" width="210" height="192" fill="`#e08a2e`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="90" y1="270" x2="540" y2="270" stroke="currentColor" />  
<line x1="90" y1="270" x2="90" y2="60" stroke="currentColor" />  
<text x="195" y="186" font-size="14" text-anchor="middle" fill="currentColor">Year 1 balance</text>  
<text x="195" y="206" font-size="14" text-anchor="middle" fill="currentColor">$300k</text>  
<text x="195" y="99" font-size="13" text-anchor="middle" fill="currentColor">more sales: +$60k</text>  
<text x="405" y="170" font-size="14" text-anchor="middle" fill="currentColor">slower collection</text>  
<text x="405" y="190" font-size="14" text-anchor="middle" fill="currentColor">+$360k</text>  
<text x="82" y="83" font-size="12" text-anchor="end" fill="currentColor">$12k</text>  
<text x="82" y="115" font-size="12" text-anchor="end" fill="currentColor">$10k</text>  
<text x="82" y="62" font-size="12" text-anchor="end" fill="currentColor">per day</text>  
<text x="90" y="288" font-size="12" text-anchor="middle" fill="currentColor">0</text>  
<text x="300" y="288" font-size="12" text-anchor="middle" fill="currentColor">30</text>  
<text x="510" y="288" font-size="12" text-anchor="middle" fill="currentColor">60</text>  
<text x="300" y="312" font-size="13" text-anchor="middle" fill="currentColor">days of sales still unpaid</text>  
</svg>

**Misconception repair: "A bigger receivables balance just means more sales."** Here, growth explains only $60,000 of the $420,000. The other $360,000 exists because collection slowed. Revenue growth alone does not show that the business earns its cash back well.

#### What could have caused the slowdown?

DSO shows **that** collection changed, not **why**. Possible explanations include:

- Longer terms offered to win customers
- A large customer struggling or disputing its bill
- Billing mistakes or weak follow-up
- Revenue recorded before the work was really delivered

The last one is a serious accounting warning sign. A rise in DSO is a reason to investigate, not proof of wrongdoing.

#### Are all those receivables collectible?

A **receivable aging** sorts unpaid invoices by how long ago they were issued. DSO gives one average; aging shows what is inside it.

| Age of invoice | Year 1 | Year 2 | Illustrative share never collected | Year 2 expected loss |
| --- | --- | --- | --- | --- |
| 0–30 days | $270,000 | $360,000 | 1% | $3,600 |
| 31–60 days | 24,000 | 180,000 | 5% | 9,000 |
| 61–90 days | 6,000 | 80,000 | 20% | 16,000 |
| Over 90 days | 0 | 100,000 | 50% | 50,000 |
| **Total** | **$300,000** | **$720,000** |  | **$78,600** |

With 30-day terms, the share past due went from 10% to 50%.

**Misconception repair: "Every receivable is as good as cash."** A receivable is a promise. It cannot pay wages today, and part of it may never arrive.

Suppose Larkspur's allowance is only 1% of the total, or $7,200. If the rates above are realistic, it needs $78,600. Recording the extra $71,400 expense would cut profit from $500,000 to $428,600 (ignoring tax). Operating cash flow stays at $160,000, because no cash moves.

Accounting standards (GAAP and IFRS) require an estimate but leave judgment about its inputs. Statements prepared under those rules can still rest on optimistic assumptions, and the rules do not stop someone from misusing that judgment.

#### Faded practice: Tidewater Software

Tidewater bills all its sales on credit.

|  | Last year | This year |
| --- | --- | --- |
| Credit sales | $7,300,000 | $8,030,000 |
| Closing receivables | $1,100,000 | $880,000 |

**Step 1 (done for you):** average daily sales are $20,000 last year and $22,000 this year.

> [!question] Your turn  
> **Step 2:** Find DSO for both years.  
> **Step 3:** Split the change in receivables into a sales part and a speed part. Was cash trapped or released?

> [!check]- Answer & Why  
> **Step 2:** $1,100,000 ÷ $20,000 = **55 days**. $880,000 ÷ $22,000 = **40 days**.
>
> **Step 3:**
>
> - Sales part: ($22,000 − $20,000) × 55 = **+$110,000**
> - Speed part: (40 − 55) × $22,000 = **−$330,000**
> - Net change: **−$220,000**
>
> **$220,000 of cash was released.** A falling receivable is added to profit in the cash-flow statement. Sales grew while the balance shrank, because faster collection more than offset the growth.
>
> This is a one-time release from shortening the line. Staying at 40 days does not release the same amount again.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A. Explain:** Why can slower collection reduce cash while leaving revenue unchanged?
>
> **B. Apply:** Copper Kettle is a kitchen-supply retailer. Some shoppers pay immediately at the till, and restaurants buy on 30-day credit. The quarter has 90 days.
>
| This quarter | Amount |
| --- | --- |
| Till sales (paid immediately) | $1,800,000 |
| Credit sales (same as last quarter) | $900,000 |
| Opening receivables | $350,000 |
| Closing receivables, before allowance | $600,000 |
| Net profit | $200,000 |
| Depreciation | $30,000 |
| Bad-debt allowance | $9,000 |
| Closing receivables older than 90 days | $90,000 |
>
> A manager says: "Receivables are only 20 days of sales, comfortably within our 30-day terms."
>
> 1. Test the manager's claim.
> 2. Find the change in DSO, the cash effect, and operating cash flow. Other working-capital lines did not change.
> 3. Is the allowance believable if about half of invoices older than 90 days are never paid?

> [!check]- Answer & Why  
> **A.** Revenue is recorded when goods or services are delivered. Cash arrives when the customer pays. Waiting longer changes only the second event, so more of the recorded revenue sits in receivables instead of cash. Profit can still fall if some of the money looks uncollectible.
>
> **B1. The claim is wrong.** The manager divided by all sales: $600,000 ÷ $30,000 = 20 days. Till sales never create a receivable, so they hide the delay. Credit sales per day are $900,000 ÷ 90 = $10,000, giving **60 days**, twice the terms.
>
> **B2.** Opening DSO was $350,000 ÷ $10,000 = 35 days, so collection slowed by 25 days. That **trapped $250,000** (25 × $10,000). Operating cash flow is $200,000 + $30,000 − $250,000 = **−$20,000**. The business reported a profit while its operations used cash.
>
> **B3. No.** The over-90 group alone implies about $45,000 of losses, against an allowance of $9,000. Profit before tax effects is overstated by at least $36,000. Ask for the full aging, the largest overdue customers, any disputes or changed terms, and how much has been collected since quarter-end.

### Retention Anchors

**Core primitives**

- **Average daily sales:** credit sales ÷ days in the period.
- **DSO:** receivables ÷ average daily sales, or how many days of sales remain unpaid.
- **Receivable aging:** unpaid invoices sorted by age.

**Causal edges**

- With sales unchanged, DSO up by one day → one more day of sales trapped.
- With sales unchanged, DSO down by one day → one day of sales released.
- With DSO unchanged, higher daily sales → a larger receivables balance.
- Older unpaid invoices → more doubt about collection → possibly a larger allowance and lower profit.

**Boundary conditions**

- Use **credit sales** where you can. Including till sales can hide slow payers.
- Match the days to the sales period (365 for a year, about 90 for a quarter).
- DSO is an average. A reasonable-looking figure can still contain very old invoices.
- Compare DSO with the payment terms and with the company's own history.
- Longer terms may be a deliberate choice, but they still tie up cash.

## Full Warehouse, Empty Account: Inventory Days

## Full Warehouse, Empty Account: Inventory Days

### Advance Organizer

**Where you are:** Chapter 4 is about places where cash gets stuck. The last unit covered cash stuck with customers who haven't paid. This one covers cash stuck on the shelf.

**What you bring:**

- *Receivable days* measure how many days of average sales are still uncollected.
- *Inventory* is a cost stored as an asset until the goods are sold, when it becomes *cost of goods sold* (COGS).

**The problem solved:** A company can report rising sales and rising profit while its bank balance shrinks. You will learn to measure how long stock sits, and to tell stock bought for coming demand from stock that has stopped selling.

> [!question] Entry Prediction  
> A kitchen retailer's sales rose 50% this year. Net profit rose from $60,000 to $105,000. Stock in the warehouse tripled, from $120,000 to $360,000.  
> Did its day-to-day operations **add** cash or **use** cash? Commit to an answer and one reason.

> [!check]- Answer & Why  
> Operations **used** $70,000. Profit counts the cost of goods only when they are *sold*. Cash leaves when they are *bought and paid for*. The extra goods on the shelf absorbed more cash than the profit brought in.

### Concrete-to-Abstract Model

#### Start with one shelf

You hold 100 blenders that cost $40 each, and you sell 2 a day. The shelf would last $100 / 2 = 50$ days.

In dollars, that is $4,000 of stock divided by $80 of cost leaving per day, again **50 days**.

This is **days inventory outstanding (DIO)**, or "inventory days": how many days the current stock would last at the year's average rate of selling, measured at cost.

$$
\text{DIO} = \frac{\text{closing inventory}}{\text{COGS for the year} / 365}
$$

The bottom uses COGS, not revenue, because inventory is recorded at **cost**. Revenue includes your markup, so dividing by it would make stock seem to move faster than it does.

This unit uses the year-end (closing) balance. Some analysts average the opening and closing balances, so compare companies only on the same basis.

#### The case: Copperpot Kitchen (fictional)

All figures are in $ thousands. Parentheses mean negative amounts.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,200 | 1,800 |
| Cost of goods sold | (730) | (1,095) |
| **Gross profit** | **470** | **705** |
| Operating expenses (including depreciation) | (380) | (555) |
| **Operating profit** | **90** | **150** |
| Interest and tax | (30) | (45) |
| **Net profit** | **60** | **105** |

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 100 | 60 |
| Accounts receivable | 40 | 50 |
| Inventory | 120 | 360 |
| Equipment, net | 200 | 220 |
| **Total assets** | **460** | **690** |
| Accounts payable | 90 | 135 |
| Loan | 100 | 180 |
| Equity | 270 | 375 |
| **Liabilities + equity** | **460** | **690** |

| Cash flow statement | Year 2 |
| --- | --- |
| Net profit | 105 |
| Add back depreciation (non-cash) | 30 |
| Increase in inventory | (240) |
| Increase in receivables | (10) |
| Increase in payables | 45 |
| **Operating cash flow** | **(70)** |
| Equipment bought (investing) | (50) |
| New borrowing (financing) | 80 |
| **Change in cash** | **(40)** |

Without the $80,000 loan, the $100,000 opening cash could not have covered the $120,000 used by operations and equipment. Free cash flow was $-70 - 50 = -120$.

#### Derive the days

| Step | Year 1 | Year 2 | Why |
| --- | --- | --- | --- |
| Daily COGS | 730 / 365 = 2 | 1,095 / 365 = 3 | Cost leaving the shelf per day |
| DIO | 120 / 2 = **60 days** | 360 / 3 = **120 days** | Stock divided by daily outflow |

Now split the $240,000 rise. At the old 60 days, Year 2's faster selling would need $60 \times 3 = 180$ of stock.

- **$60,000** of the rise (120 to 180) matches the higher sales pace.
- **$180,000** (180 to 360) comes from goods staying longer.

#### The structure

```mermaid
flowchart LR
    C["Cash"] -->|"pay supplier"| I["Inventory (asset)"]
    I -->|"sold"| G["COGS (expense)"]
    G --> P["Profit"]
    I -->|"loses value"| W["Write-down (expense, no new cash)"]
    W --> P
    I -->|"just sits"| S["Cash stays stuck, profit untouched"]
```

**Invariant:**

$$
\text{Closing stock} = \text{opening} + \text{purchases} - \text{cost of goods sold} - \text{write-downs}
$$

Here COGS means the cost of the goods actually sold. Copperpot bought $360 - 120 + 1{,}095 = 1{,}335$ of goods and sold only 1,095 of them.

The "just sits" arrow is the trap. Unsold stock creates **no expense by itself**, so the income statement can look healthy while cash is tied up.

### Worked → Faded Practice + Misconception Repair

#### Worked example: where are the extra days?

A company-wide DIO is a blend. Break it into product lines.

| Product line | Stock | COGS for year | Daily COGS | DIO |
| --- | --- | --- | --- | --- |
| Blenders and kettles | 168 | 1,022 | 2.8 | **60 days** |
| Soda makers | 192 | 73 | 0.2 | **960 days** |
| **Total** | **360** | **1,095** | **3.0** | **120 days** |

**Step 1: Locate.** The core line still turns in 60 days. The problem is soda makers.

**Step 2: Test whether it is still selling.** Of the soda makers' $73,000 in annual COGS, only $3,000 fell in the last quarter. Demand has nearly stopped, so even 960 days is too hopeful.

**Step 3: Check the units.** Each soda maker cost $40 and lists at $64, an apparent $24 gross profit. There are 4,800 on the shelf, and the last quarter sold just 75. At that pace they would last 16 years.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Cutaway water tank with clear water flowing out above a trapped layer of sludge, with a bracket showing that both count toward the total level.](Attachments/ch04_it02_v1.jpg)
*The total level counts both what flows and what is stuck.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

In the picture, the water level is the inventory balance, the outflow is COGS, and the sludge is stock that no longer sells. The analogy breaks in two places. Stock is made of distinct items, so you can identify the stuck ones by product and age. Stuck goods can also often be cleared at a lower price.

#### Write-downs: when the recorded cost is no longer true

**Obsolescence** means stock loses value because it is outdated, replaced, out of fashion or expired.

A **write-down** lowers the recorded amount of stock when it can no longer bring in what it cost. The general rule is to carry inventory at the lower of its cost and its **net realizable value**: expected selling price minus the costs of finishing and selling it. (Some US methods use a somewhat different test.)

**Step 4: Value the soda makers.** A clearance price of $28, less $3 selling cost, gives $25 per unit against a $40 cost.

$$
(40 - 25) \times 4{,}800 = \$72{,}000 \text{ write-down}
$$

**Step 5: Trace all three statements.** Here the write-down is included in the COGS line, and tax is held unchanged to keep the example simple.

| Year 2 item ($ thousands) | Before | After | Linkage |
| --- | --- | --- | --- |
| Gross profit | 705 | 633 | Expense rises by 72 |
| Net profit | 105 | 33 | Falls by 72 |
| Inventory | 360 | 288 | Asset falls by 72 |
| Equity | 375 | 303 | Less retained profit |
| Add-back for write-down | 0 | 72 | Non-cash expense |
| Operating cash flow | (70) | (70) | **Unchanged** |

Cash check: $33 + 30 + 72 - 240 - 10 + 45 = -70$. The balance sheet also still balances at 618 on each side.

The cash was spent when the goods were paid for. The write-down **admits** that part of it will not come back.

#### Why this is a forensic issue

Gross margin (gross profit as a percent of revenue) was about 39% in both years, so the unit economics *looked* steady. After the write-down, Year 2's margin is about 35%.

Accounting standards (GAAP and IFRS) require write-downs, but the expected selling price is an **estimate**. An optimistic estimate delays the expense. Following the required format does not prove the judgment is right, and knowingly ignoring evidence of lost value breaks the rules.

| Red flag | What it may mean | What to check |
| --- | --- | --- |
| DIO climbs while margin holds steady | Old stock not yet written down | Stock by age and product line |
| Profit positive, operating cash negative | Cash absorbed by the balance sheet | Which cash-flow line absorbed it |
| Inventory allowance (the set-aside for lost value) shrinks as stock ages | Estimate has become more optimistic | The notes to the statements |
| Huge write-down, then unusually rich margins | Estimate may have been too harsh, shifting profit to later | Sale prices of written-down goods |

A related difference: IFRS requires a write-down to be reversed if value recovers, up to original cost. US GAAP does not allow that reversal.

#### Faded example: your turn

> [!question] Trailhead Outfitters  
> Figures are in $ thousands.
>
| Line | Stock | Annual COGS | Daily COGS |
| --- | --- | --- | --- |
| Hiking gear | 175 | 1,277.5 | 3.5 |
| Smart tents | 185 | 182.5 | 0.5 |
>
> Company DIO is $360 / 4 = 90$ days, up from 50. Hiking gear is at $175 / 3.5 = 50$ days. Smart tents have almost stopped selling. They can fetch 150 in total, with 15 of selling costs.
>
> Find (a) smart-tent DIO, (b) the write-down, and (c) its effect on net profit, inventory and cash, ignoring tax.

> [!check]- Answer & Why  
> **(a)** $185 / 0.5 = 370$ days. The whole company's rise from 50 days traces to this line.
>
> **(b)** Net realizable value is $150 - 15 = 135$, so the write-down is $185 - 135 = 50$.
>
> **(c)** Net profit falls by 50 and inventory falls by 50. Cash does not change, because the write-down records lost value and pays nobody.

#### Misconception repair

**"More inventory is strength, because it is an asset."**

An asset is expected to bring future value, and its recorded amount is not a promise. Copperpot's extra stock used cash, needed a loan, takes up space, and included goods worth less than they cost. More stock helps only if customers will buy it, at a price above cost, soon enough.

Three related traps appear in the same case:

| Claim | What Copperpot shows |
| --- | --- |
| "Net profit means cash came in." | Profit was 105, but operations used 70. |
| "50% sales growth proves the unit economics work." | A $24 profit per unit is earned only if the unit sells near list price. |
| "GAAP compliance rules out a flattering picture." | The size and timing of a write-down depend on estimates. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a write-down cut net profit sharply while leaving operating cash flow unchanged?

> [!check]- Answer & Why  
> It is an expense with no cash payment at that moment. It reduces profit and inventory together. On the cash-flow statement it is added back, because the cash left earlier, when the goods were paid for.

> [!question] 2. Transfer to new companies  
> Companies A and B each have annual COGS of 730 ($ thousands). Each saw inventory rise from 100 to 180.
>
> - **A** holds the extra 80 for a signed customer order shipping next month. Its other items sell as before.
> - **B** holds an extra 80 of an old e-bike battery with no sales in six months. It can sell the lot for 55, with 5 of selling costs. No write-down is recorded.
>
> Compute DIO before and after. Which stock is a warning, and what should B record?

> [!check]- Answer & Why  
> Daily COGS is $730 / 365 = 2$, so **both** went from 50 to 90 days. The ratio alone cannot separate them.
>
> **A** is stocking up for identified demand. Cash is still tied up, so check that the order is firm, profitable and likely to be paid.
>
> **B** holds stock that has stopped selling. Net realizable value is $55 - 5 = 50$, so it should record a write-down of $80 - 50 = 30$. Profit (ignoring tax) and inventory each fall by 30, and cash is unchanged. DIO becomes $150 / 2 = 75$ days on the old COGS, or about 72 if the 30 is included in COGS. That "improvement" happens without selling anything.

### Retention Anchors

**Core primitives**

- DIO = closing inventory ÷ (annual COGS ÷ 365).
- Obsolescence is lost usefulness or demand. A write-down records the lost value.

**Causal edges**

- Stock bought and paid for → cash leaves before any expense appears.
- Stock stays longer → DIO rises → more cash is tied up.
- Value drops below cost → write-down → profit, inventory and equity fall, with no new cash movement.

**Boundary conditions**

- Rising DIO is a question, not a verdict. Look for orders, recent sales and stock age.
- No single number of days is good for every business. Compare a company with its own history and with similar sellers.
- Very low DIO can also mean empty shelves and missed sales.
- A company average can hide one dead product line.
- A pure software subscription business may hold no inventory, so this measure may not apply.

## Borrowing From Suppliers: Payable Days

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

## The Cash Conversion Cycle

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

## The Growth Trap

## The Growth Trap

### Advance Organizer

In **The Cash Conversion Cycle** (ch04.it04), you measured how long cash is tied up: days inventory outstanding (DIO) + days sales outstanding (DSO) − days payable outstanding (DPO). In **Build All Three** (ch03.it06), you linked the income statement, balance sheet and cash-flow statement.

This unit puts the two together to answer a forward-looking question: **if sales grow, how much more cash gets stuck, and who supplies it?** It returns to the profitable wholesaler that ran out of cash (ch01.it01).

All companies here are invented. A year has 365 days, and interest and taxes are ignored.

### Entry Prediction

> [!question] Before reading on, commit to an answer  
> Harbor Supply is a wholesaler. It has $200,000 in cash and earns $182,500 of net profit. Next year its sales **and** its profit will double. Customers, stock and suppliers will keep the same timing. Without a loan or new owner money, will its year-end cash be (a) about double, (b) higher by about the $365,000 profit, or (c) below zero?

> [!check]- Answer & Why  
> **(c).** Cash would end at **negative $350,000**, which means Harbor cannot pay all its bills as planned. Doubling sales ties up an extra $915,000 in customer IOUs and stock, net of what suppliers are still waiting to be paid. The $365,000 profit and the $200,000 already on hand do not cover it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Follow one order

Harbor buys goods for $700 and sells them for $1,000. It spends another $250 running the business, so it earns $50.

| Day | Event | Income statement | Cash |
| --- | --- | --- | --- |
| 0 | Goods arrive | nothing yet | nothing yet |
| 30 | Harbor pays the supplier | nothing yet | $700 goes **out** |
| 75 | Harbor delivers to the customer | $1,000 revenue, $700 cost of goods sold | nothing from the customer yet |
| 135 | The customer pays | nothing new | $1,000 comes **in** |

The $250 of running costs is paid along the way. Harbor's money for the goods is gone for **105 days** (day 30 to day 135). Profit appears on day 75, but the customer's cash arrives 60 days later.

#### Step 2: Many orders at once

Harbor starts new orders every day, so many are always in progress. Picture cash as water in a pipe that runs from **supplier paid** to **customer collects**.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Three water pipes from supplier payment to customer collection: a base pipe, a wider pipe and a longer pipe. The wider and longer pipes hold more water than the base pipe.](Attachments/ch04_it05_v1.jpg)
*A wider pipe (more daily business) or a longer pipe (more days) holds more cash.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

**How the picture maps:** the width of the pipe is daily business, its length is days of waiting, and the water inside is cash you cannot spend.

**Where it breaks:** receivables are recorded at *selling price*, while inventory and payables are recorded at *cost*, so one pipe cannot give the exact figure. Water also always comes out the far end, but a customer may never pay and stock may never sell.

The exact figure comes from the balance sheet. Here, **operating working capital** means receivables + inventory − payables. It leaves out cash and loans. Below, "working capital" means this.

| Harbor today | Calculation | Amount |
| --- | --- | --- |
| Receivables | 60 days (DSO) × $10,000 daily sales | $600,000 |
| Inventory | 75 days (DIO) × $7,000 daily cost of goods sold | $525,000 |
| Payables | 30 days (DPO) × $7,000 daily cost of goods sold | ($210,000) |
| **Working capital** |  | **$915,000** |

#### Step 3: Worked example, Harbor doubles

**1. Project the income statement.** This tells you the size of next year's business and its profit.

|  | This year | Next year |
| --- | --- | --- |
| Revenue | $3,650,000 | $7,300,000 |
| Cost of goods sold | ($2,555,000) | ($5,110,000) |
| Gross profit | $1,095,000 | $2,190,000 |
| Operating expenses (includes $40,000 depreciation) | ($912,500) | ($1,825,000) |
| **Net profit** | **$182,500** | **$365,000** |

**2. Rebuild working capital at the new size.** Balances depend on daily activity, so apply the same days to the doubled daily figures.

$$
\text{New WC} = (60 \times 20{,}000) + (75 \times 14{,}000) - (30 \times 14{,}000) = 1{,}830{,}000
$$

**3. Take the change.** Only the *increase* needs new cash, because the first $915,000 is already tied up.

$$
1{,}830{,}000 - 915{,}000 = 915{,}000
$$

This is **incremental working capital**: the extra working capital needed to move from the old level of business to the new one.

**4. Find the cash Harbor can supply itself.** Depreciation used no cash, so add it back. Equipment spending of $40,000 does use cash.

$$
365{,}000 + 40{,}000 - 40{,}000 = 365{,}000
$$

Harbor also wants to keep at least $100,000 in the bank, so only $100,000 of its $200,000 is spare.

**5. Compare.**

$$
915{,}000 - 365{,}000 - 100{,}000 = 450{,}000
$$

The **funding gap** is $450,000: cash the plan needs that the business cannot supply. A lender or an owner must provide it, or the plan must change.

#### Step 4: Check it through all three statements

Suppose Harbor borrows the $450,000.

| Cash-flow statement | Amount |
| --- | --- |
| Net profit | $365,000 |
| Add back depreciation | $40,000 |
| Increase in receivables | ($600,000) |
| Increase in inventory | ($525,000) |
| Increase in payables | $210,000 |
| **Operating cash flow** | **($510,000)** |
| Investing: equipment | ($40,000) |
| Financing: new loan | $450,000 |
| **Change in cash** | **($100,000)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash | $200,000 | $100,000 |
| Receivables | $600,000 | $1,200,000 |
| Inventory | $525,000 | $1,050,000 |
| Equipment | $400,000 | $400,000 |
| **Total assets** | **$1,725,000** | **$2,750,000** |
| Payables | $210,000 | $420,000 |
| Loan | $0 | $450,000 |
| Equity (includes retained profit) | $1,515,000 | $1,880,000 |
| **Total liabilities + equity** | **$1,725,000** | **$2,750,000** |

Profit is positive and the balance sheet balances, yet operations *used* $510,000 of cash.

#### Faded example: your turn

> [!question] Northline Parts: the first step is done for you  
> Daily sales rise from $8,000 to $10,000, and daily cost of goods sold rises from $5,000 to $6,250. DSO is 45, DIO is 60 and DPO is 30, all unchanged. Next year's net profit is $100,000. Depreciation equals equipment spending, there are no dividends, and spare cash is $10,000.
>
> **Step 1 (done):** old working capital = 360,000 + 300,000 − 150,000 = $510,000.
>
> Find (2) new working capital, (3) incremental working capital and (4) the funding gap.

> [!check]- Answer & Why  
> **2.** 450,000 + 375,000 − 187,500 = **$637,500**, because each balance follows the new daily activity.
>
> **3.** 637,500 − 510,000 = **$127,500**, because only the increase needs new cash.
>
> **4.** 127,500 − 100,000 − 10,000 = **$17,500 gap**. Depreciation and equipment spending cancel, so profit is the internal cash.

#### The abstract rule

$$
\text{Incremental WC} = \text{New WC} - \text{Old WC}
$$

$$
\text{Internal cash} = \text{Net profit} + \text{Non-cash expenses} - \text{Equipment spending} - \text{Dividends}
$$

$$
\text{Funding gap} = \text{Incremental WC} - \text{Internal cash} - \text{Spare cash}
$$

A positive result means outside money or a changed plan. Zero or negative means this growth is **self-funded** over the period.

Shortcut: if all the days stay the same and cost of goods sold stays the same percentage of sales, working capital grows by the same percentage as sales.

### First-Principles Mechanism & Misconceptions

#### Why growth takes cash first

Today's payments to suppliers support **tomorrow's, larger** sales. Today's collections come from **earlier, smaller** sales. While the business keeps growing, the money going out is sized for a bigger company than the money coming in.

```mermaid
graph TD
    G["Sales grow"] --> R["Receivables rise"]
    G --> I["Inventory rises"]
    G --> P["Payables rise"]
    R -- "adds" --> W["Incremental working capital"]
    I -- "adds" --> W
    P -- "subtracts" --> W
    G --> N["Internal cash from profit"]
    W --> C{"Is the extra need larger than internal plus spare cash?"}
    N --> C
    C -- "Yes" --> F["Funding gap"]
    C -- "No" --> S["Self-funded"]
```

#### Boundary conditions

- **Negative working capital** reverses the effect: growth *releases* cash.
- **Changing days** change the answer. Slower collection widens the gap, and faster collection narrows it.
- **Timing within the year** matters. A yearly total can show enough cash even though stock must be bought months before the profit is collected.
- **When growth stops** and the days hold, working capital stops rising. Profit is no longer absorbed by further increases.

#### Misconception 1: "High revenue growth proves the business is working"

> [!question] Predict  
> A company's revenue doubles. What else must you know before calling this good news?

> [!check]- Answer & Why  
> **Refute:** revenue records what was delivered. It does not show whether each sale earns a profit, whether customers have paid, or what cash was needed to make the sale.
>
> **Repair:** look at profit per sale, then cash tied up per sale. Harbor earns **5 cents** of profit on each sales dollar. Its working capital is about **25 cents** for each dollar of yearly sales (915,000 ÷ 3,650,000). So each *added* sales dollar ties up about 25 cents once, while earning 5 cents in the year. These two numbers are a basic view of its **unit economics**: what one unit of business earns and requires.

#### Misconception 2: "Growing faster will fix a cash shortage"

> [!question] Predict  
> Harbor cannot fund 100% growth. Would 200% growth bring in enough extra profit to solve it?

> [!check]- Answer & Why  
> **Refute:** no. With the same days and a 5% net profit, the gap gets much larger.
>
| Sales growth | Net profit | Incremental WC | Funding gap |
| --- | --- | --- | --- |
| 0% | $182,500 | $0 | none ($282,500 to spare) |
| 50% | $273,750 | $457,500 | $83,750 |
| 100% | $365,000 | $915,000 | $450,000 |
| 200% | $547,500 | $1,830,000 | $1,182,500 |
>
> **Repair:** grow more slowly, raise money, or change the economics. To find Harbor's self-funded limit, let $g$ be the growth rate and set the gap to zero:
>
> $$
> 915{,}000g = 182{,}500(1+g) + 100{,}000
> $$
>
>
>
> $$
> g \approx 38.6\%
> $$
>
> Or keep 100% growth and collect 15 days faster (saves $300,000) while holding 15 fewer days of stock (saves $210,000). The $510,000 saved exceeds the $450,000 gap, *if* customers and operations allow those changes.

#### Misconception 3: "The accounts follow the rules, so the profit is real cash"

> [!question] Predict  
> Harbor's statements follow accounting standards (GAAP or IFRS). Does that guarantee its $365,000 profit can be spent?

> [!check]- Answer & Why  
> **Refute:** no. The standards record revenue when it is earned, which can be well before it is collected. They also rely on estimates, such as the bad-debt allowance. An estimate that is too hopeful, by mistake or on purpose, makes profit look better.
>
> **Repair:** read profit beside operating cash flow. When selling to many new customers, ask whether credit terms were loosened and whether the bad-debt allowance reflects the added risk. A difference between profit and cash is a reason to investigate. It is not proof of manipulation.

### Contrasting Cases

In each of the first two cases, business doubles and timing stays the same.

|  | Wholesaler (Harbor) | Grocery retailer | Software sold by annual subscription |
| --- | --- | --- | --- |
| Who pays first? | Harbor pays its supplier first | Shoppers pay before suppliers are paid | Customers pay a year ahead |
| Working capital today | $915,000 | ($1,675,000) | ($550,000) |
| Working capital after doubling | $1,830,000 | ($3,350,000) | ($1,100,000) |
| Effect of growth on cash | ties up $915,000 | releases $1,675,000 | releases $550,000 |

**Where the retailer's figure comes from:** receivables of $200,000 + inventory of $1,500,000 − payables of $3,375,000. The released cash is still owed to suppliers. A fall in sales can reverse the effect.

**Where the software figure comes from:** receivables of $100,000 − deferred revenue of $600,000 − payables of $50,000. Deferred revenue is included here because it is part of running the business: cash received for service still owed.

Now suppose the software company **loses $400,000** next year, with no depreciation. Operating cash flow is −400,000 + 550,000 = **+$150,000**. Cash rises even though the business is losing money, so rising cash does not prove the unit economics work either.

**Non-example:** a company with flat sales buys a $500,000 warehouse and runs short of cash. That may require funding, but it is capital spending, not incremental working capital. It is not the growth trap.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without formulas, explain why a profitable, growing company can run short of cash.

> [!check]- Answer & Why  
> It pays for stock and waits for customers on a growing volume of business. The extra cash tied up, after allowing for supplier credit, can exceed the cash that profit supplies. Spare cash and then outside money must cover the difference.

> [!question] 2. Discrimination  
> Two firms will each grow sales 40% with unchanged days and costs as a percentage of sales. Neither has spare cash. Firm P has $150,000 of working capital and will generate $100,000 of internal cash. Firm Q has $900,000 of working capital and will generate $200,000. Which needs outside money?

> [!check]- Answer & Why  
> **Q.** P needs 40% × 150,000 = $60,000 and has $40,000 left over. Q needs 40% × 900,000 = $360,000, leaving a **$160,000 gap**. Q generates twice as much internal cash but ties up six times as much working capital.

> [!question] 3. Novel transfer  
> A furniture maker has daily sales of $4,000, daily cost of goods sold of $2,500, DSO of 40, DIO of 90 and DPO of 35. Next year both daily figures rise 60%, and DSO rises to 50. Net profit will be $120,000, depreciation $30,000, equipment spending $70,000 and dividends $20,000. It has $90,000 in cash and must keep $50,000. Find the funding gap.

> [!check]- Answer & Why
>
> - **Old WC:** 160,000 + 225,000 − 87,500 = $297,500.
> - **New WC:** daily sales are $6,400 and daily cost is $4,000, so 320,000 + 360,000 − 140,000 = $540,000.
> - **Incremental WC:** $242,500.
> - **Internal cash:** 120,000 + 30,000 − 70,000 − 20,000 = $60,000.
> - **Spare cash:** $40,000.
> - **Funding gap:** 242,500 − 60,000 − 40,000 = **$142,500**.
>
> The slower collection alone accounts for $64,000 of the added working capital (10 days × $6,400). Applying 60% to the old working capital would miss it.

> [!question] 4. Spiral link  
> Harbor's sales and profit both rise 100%. Why doesn't an equal percentage rise in profit keep its cash safe?

> [!check]- Answer & Why  
> Equal percentages apply to different bases. Working capital rises 100% from $915,000, adding **$915,000** of cash need. Profit rises 100% from $182,500 to only **$365,000**. Compare money amounts, not just growth rates. This is how the wholesaler can report higher profit and still run out of cash.

### Retention Anchors

**Primitives**

- **Incremental working capital:** new working capital minus old working capital.
- **Funding gap:** the cash need left after internal and spare cash are used.

**Causal edges**

- More daily business → larger balances → cash tied up or released.
- Longer collection or stock days → more cash tied up.
- Longer supplier payment days → less cash tied up.
- Extra need greater than available cash → outside money or a changed plan.

**Refuted misconceptions**

- Revenue growth does **not** by itself prove the business works.
- Faster growth does **not** fix a shortage when each added sale ties up more cash than the business can supply.
- Rule-following profit is **not** the same as cash in the bank.

## Anomaly Drill: Which Trap Is This?

## Anomaly Drill: Which Trap Is This?

### Advance Organizer

**Goal.** Given several years of statements, you will name the working-capital trap (collections, stock, or supplier terms), estimate the cash at stake, and test whether the year-end snapshot can be trusted.

**Prerequisite refresher.** In *The Growth Trap*, a growing company could be profitable and still run short of cash, because it had to fund stock and customer credit before the cash came back.

**When this applies.** Use this procedure when profit and operating cash flow tell different stories, or when a balance moves in a way that sales do not explain.

| Trap | Balance | Compare it with | Days measure | Warning sign |
| --- | --- | --- | --- | --- |
| Collections (*Sales Up, Collections Stalled*) | Accounts receivable | Sales | Days sales outstanding (DSO) | DSO rises |
| Stock (*Full Warehouse, Empty Account*) | Inventory | Cost of goods sold (COGS) | Days inventory outstanding (DIO) | DIO rises |
| Supplier terms (*Borrowing From Suppliers*) | Accounts payable | COGS | Days payable outstanding (DPO) | DPO falls (cash leaves) or jumps (cash flow is flattered) |

Two ideas are new:

- **Balances outgrowing sales:** a balance changes by a clearly different percentage from the activity that creates it. Receivables come from sales. Inventory and payables are measured against COGS, which is sales counted at cost.
- **Seasonal period-end distortion:** the balance sheet shows one day, and that day may sit unusually high or low in the company's yearly cycle.

All amounts below are in $ thousands. All retailers are invented. A year has 365 days, days use year-end balances unless an average is stated, and the earliest year shown is the comparison baseline.

> [!question] Entry Prediction  
> Alder is a retailer. Over two years its sales rose 40% and its net profit rose 50%, from 200 to 300. In the latest year, will operating cash flow be about 300, well above it, or far below it? What single check would a hurried reader skip?

> [!check]- Answer & Why  
> It is **far below: 6**. Profit counts a sale when the goods are delivered, even if the customer has not paid. A hurried reader sees rising sales and profit and skips comparing each balance with the activity behind it.

### Conceptual Why + Worked Example

#### Why days reveal the trap

A balance can rise for two reasons: the business got bigger, or each dollar now stays stuck longer. Converting a balance to days separates them.

$$
\text{Days} = \frac{\text{Balance}}{\text{Annual activity} / 365}
$$

Let $D$ be days and $f$ be daily activity (sales or COGS). Then:

$$
\Delta\text{Balance} = \underbrace{D_{old}(f_{new}-f_{old})}_{\text{growth}} + \underbrace{(D_{new}-D_{old})f_{new}}_{\text{change in days}}
$$

The $\Delta$ sign means "change in." To measure the **cash at stake** against a baseline:

$$
\text{Cash at stake} = (D_{now} - D_{base}) \times f_{now}
$$

For receivables and inventory, a positive answer is extra cash stuck. For payables, a fall in days means extra cash has gone to suppliers.

#### Worked example: Alder

**Income statement**

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 3,650 | 4,380 | 5,110 |
| COGS | 2,190 | 2,628 | 3,066 |
| Gross profit | 1,460 | 1,752 | 2,044 |
| Operating expenses (excluding depreciation) | 1,120 | 1,330 | 1,540 |
| Depreciation | 80 | 90 | 100 |
| Operating profit | 260 | 332 | 404 |
| Interest and tax | 60 | 82 | 104 |
| Net profit | 200 | 250 | 300 |

**Balance sheet at year-end**

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Cash | 250 | 226 | 202 |
| Accounts receivable (after allowance) | 300 | 540 | 910 |
| Inventory | 360 | 432 | 504 |
| Equipment, net of depreciation | 600 | 660 | 720 |
| **Total assets** | **1,510** | **1,858** | **2,336** |
| Accounts payable | 240 | 288 | 336 |
| Debt | 300 | 400 | 580 |
| Equity | 970 | 1,170 | 1,420 |
| **Total liabilities and equity** | **1,510** | **1,858** | **2,336** |

**Cash-flow statement** (indirect method)

|  | Year 2 | Year 3 |
| --- | --- | --- |
| Net profit | 250 | 300 |
| Add back depreciation | 90 | 100 |
| Increase in receivables | (240) | (370) |
| Increase in inventory | (72) | (72) |
| Increase in payables | 48 | 48 |
| **Operating cash flow** | **76** | **6** |
| Capital expenditure | (150) | (160) |
| New borrowing | 100 | 180 |
| Dividends | (50) | (50) |
| **Change in cash** | **(24)** | **(24)** |

**Step 1: Check the links.** Year 3 cash is $226 - 24 = 202$, which matches the balance sheet. Equity is $1{,}170 + 300 - 50 = 1{,}420$. *Why:* this confirms you are reading one connected set of statements.

**Step 2: Compare profit with cash.** Profit was 300, but operating cash flow was 6. Free cash flow was $6 - 160 = -154$. Borrowing covered much of the hole. *Why:* net profit is not cash generation.

**Step 3: Compare growth rates, Year 1 to Year 3.**

| Balance | Balance growth | Matching activity growth | Verdict |
| --- | --- | --- | --- |
| Receivables | +203% | Sales +40% | **Outgrowing** |
| Inventory | +40% | COGS +40% | In step |
| Payables | +40% | COGS +40% | In step |

*Why:* this locates the balance that broke pace. Revenue growth alone says nothing about whether the sales turn into cash.

**Step 4: Convert to days.** DSO went from 30 to 45 to **65**. DIO stayed at 60 and DPO at 40. The trap is **collections**.

**Step 5: Price it.** Daily sales in Year 3 are 14.

$$
(65 - 30) \times 14 = 490
$$

About 490 more is tied up than at the baseline collection speed. The Year 3 increase of 370 splits into growth, $45 \times 2 = 90$, and slower collection, $20 \times 14 = 280$. *Why:* most of the latest cash drain comes from slower collection, not from growth.

#### Step 6: Test the snapshot

A year-end balance can be unusual in either direction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 200" role="img" aria-label="A balance over four quarter-ends. It peaks in the third quarter and drops at year-end, well below the four-quarter average." style="max-width:100%;height:auto" fill="currentColor">  
<title>Year-end snapshot versus typical balance (svg_diagram)</title>  
<line x1="50" y1="170" x2="470" y2="170" stroke="currentColor" stroke-width="1" />  
<polyline points="80,100 180,80 280,40 380,140" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="90" x2="420" y2="90" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<circle cx="80" cy="100" r="4" />  
<circle cx="180" cy="80" r="4" />  
<circle cx="280" cy="40" r="5" />  
<circle cx="380" cy="140" r="5" />  
<text x="280" y="25" text-anchor="middle" font-size="13">Seasonal peak</text>  
<text x="395" y="145" font-size="13">Year-end</text>  
<text x="428" y="94" font-size="13">Average</text>  
<text x="80" y="190" text-anchor="middle" font-size="12">Q1</text>  
<text x="180" y="190" text-anchor="middle" font-size="12">Q2</text>  
<text x="280" y="190" text-anchor="middle" font-size="12">Q3</text>  
<text x="380" y="190" text-anchor="middle" font-size="12">Q4</text>  
</svg>

**Seasonal snapshot (svg_diagram):** the Q4 dot is the only one an annual balance sheet shows.

| Alder receivables | Q1 | Q2 | Q3 | Q4 (year-end) | Average |
| --- | --- | --- | --- | --- | --- |
| Year 1 | 290 | 300 | 310 | 300 | 300 |
| Year 3 | 850 | 880 | 920 | 910 | 890 |

Average-based DSO went from 30 to $890 / 14 \approx 63.6$, giving about $890 - (30 \times 14) = 470$ at stake. This is close to 490, so the year-end figure is representative here. *Why:* compare average with average and year-end with year-end.

#### Step 7: Check the estimate

|  | Year 1 | Year 3 |
| --- | --- | --- |
| Receivables before allowance | 315 | 928 |
| Bad-debt allowance | 15 | 18 |
| Allowance as share of receivables | 4.8% | 1.9% |
| Receivables more than 90 days old | 5% | 22% |

Older debts usually carry more risk, yet the allowance share fell. At the Year 1 rate, the Year 3 allowance would be about 44, not 18. Receivables and cumulative pre-tax profit would then be about 26 lower.

This is a **forensic red flag**: a pattern that demands an explanation. It does not prove wrongdoing. Accounting standards (GAAP or IFRS) require judgment in estimates, so a company's claim of compliance does not settle whether the judgment was sound.

```mermaid
flowchart TD
    A["Compare net profit with operating cash flow"] --> B["Compare balance growth with sales or COGS growth"]
    B --> C{"Which balance broke pace?"}
    C -->|"Receivables"| D["Collections: check DSO"]
    C -->|"Inventory"| E["Stock: check DIO"]
    C -->|"Payables"| F["Supplier terms: check DPO"]
    D --> G["Price the change in days"]
    E --> G
    F --> G
    G --> H["Compare year-end with quarterly average"]
    H --> I["Question estimates and timing"]
```

Run all three branches, because a company can have more than one trap, or none.

### Faded Example

Birch is another retailer. Fill each blank.

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 3,650 | 4,015 | 4,380 |
| COGS | 2,190 | 2,409 | 2,628 |
| Net profit | 180 | 200 | 220 |
| Depreciation | 60 | 60 | 60 |
| Receivables | 100 | 110 | 120 |
| Inventory | 540 | 726 | 1,080 |
| Payables | 270 | 297 | 324 |

| Inventory by quarter-end | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| Year 1 | 600 | 660 | 780 | 540 |
| Year 3 | 1,300 | 1,450 | 1,890 | 1,080 |

The expense for writing down old stock was 22 in Year 1 and 5 in Year 3. Over the same period, stock more than a year old increased.

> [!question] Complete the diagnosis
>
> 1. From Year 1 to Year 3, sales and COGS grew 20%. Inventory grew ____%, and payables grew ____%.
> 2. DIO was 90 days in Year 1. In Year 3 it was ____ days.
> 3. Year-end cash at stake is ____.
> 4. Year 3 operating cash flow is $220 + 60 -$ ____ (receivables) $-$ ____ (inventory) $+$ ____ (payables) $=$ ____.
> 5. Using quarterly averages, Year 1 DIO is ____, Year 3 DIO is ____, and cash at stake is ____.
> 6. What should you ask about the write-down?

> [!check]- Answer & Why
>
> 1. Inventory grew **100%** and payables **20%**. Only inventory broke pace.
> 2. Daily COGS is $2{,}628 / 365 = 7.2$, so DIO is $1{,}080 / 7.2 =$ **150 days**. The trap is **stock**.
> 3. $(150 - 90) \times 7.2 =$ **432**.
> 4. $220 + 60 - 10 - 354 + 27 =$ **−57**. These are the changes from Year 2 to Year 3. The company reports a profit while operations consume cash.
> 5. Year 1 average stock is 645, giving **107.5 days**. Year 3 average stock is 1,430, giving about **199 days**. Cash at stake is $1{,}430 - (107.5 \times 7.2) =$ **656**. The year-end snapshot understates the typical tie-up. Peak stock reaches 1,890.
> 6. Ask why the write-down fell while old stock rose. Request stock ages and recent selling prices. If stock is worth less than its recorded cost, both inventory and profit may be overstated. The pattern alone does not prove it.

### Boundary Conditions & Failure Modes

| Situation | How the shortcut can mislead | What to do |
| --- | --- | --- |
| The baseline year was unusual | The cash estimate is too high or too low | Compare several years and explain the choice |
| The business adds store credit or changes what it sells | Days may change for a deliberate reason | Ask whether the new pattern earns enough and collects as promised |
| It buys another business late in the year | Balances include the new business, but sales include only a few weeks of it | Separate the acquired amounts |
| Sales are shrinking | Falling balances can lift operating cash flow for a while | Check days as well as cash |
| The cycle peaks between quarter-ends | A quarterly average still misses the peak | Request monthly balances |
| Subscription software bills once a year | Cash and deferred revenue jump in the billing month | Compare the same month across years and follow revenue as it is earned |

The cash-at-stake figure is an estimate of the difference from a baseline. It does not promise that the money can be recovered. This drill covers cash stuck in balances; how profit responds when sales change belongs to the next unit.

**Three beliefs to drop**

| Belief | Counterexample |
| --- | --- |
| "Net profit is cash generated." | Alder earned 300 and generated 6 from operations. |
| "Fast sales growth proves each sale is good business." | Alder grew 40% while collecting much more slowly. Growth does not show that sales pay back in cash. |
| "GAAP compliance rules out manipulation." | Estimates and payment timing leave room to shape what a reader sees, even when entries are recorded under the rules. |

### Exit Check (Unassisted Problem & Transfer)

#### Problem: Cedar

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 7,300 | 8,760 | 10,220 |
| COGS | 5,110 | 6,132 | 7,154 |
| Net profit | 240 | 290 | 330 |
| Depreciation | 100 | 120 | 140 |
| Receivables | 100 | 120 | 140 |
| Inventory | 700 | 840 | 980 |
| Payables | 840 | 840 | 588 |
| Operating cash flow | not shown | 250 | 58 |

| Payables by quarter-end | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| Year 1 | 830 | 850 | 840 | 840 |
| Year 3 | 600 | 610 | 590 | 588 |

> [!question] Unassisted diagnosis  
> Name the trap. Estimate the cash at stake, explain the gap between Year 3 profit and operating cash flow, and decide whether the year-end figure is representative. What can the statements not tell you?

> [!check]- Answer & Why  
> **Trap: supplier terms.** COGS rose 40% from Year 1 to Year 3, but payables fell 30%. Receivables stay at 5 days and inventory at 50 days, so their growth is in step with the business. DPO fell from 60 to 50 to **30 days**.
>
> **Cash at stake:** $(60 - 30) \times 19.6 =$ **588**.
>
> **Year 3 bridge:** $330 + 140 - 20 - 140 - 252 = 58$. The terms belong on the cash-flow statement through the fall in payables.
>
> **Snapshot:** Year 3 average payables are 597, or about 30.5 days, so year-end is representative. The average-based estimate is about $(60 \times 19.6) - 597 = 579$.
>
> **Unknown:** the statements do not say why DPO fell. Suppliers may have tightened credit, or Cedar may have chosen to pay early for a discount. Check supplier terms and the discounts received.

#### Transfer: the sudden cash improvement

Elm, a garden-supply retailer, reports net profit of 200 and depreciation of 30 in both years. Operating cash flow jumped from 230 to 600. Receivables and inventory did not change. Annual COGS is 3,650. Last year-end payables were 420. This year's quarter-end payables were 410, 400, 420, and **790**. Management says the accounts comply with GAAP and that cash generation has transformed.

> [!question] Is the improvement real?  
> Explain the jump, estimate the unusual cash amount, and name the evidence you would request.

> [!check]- Answer & Why  
> Payables rose by $790 - 420 = 370$, which equals the jump from 230 to 600. Daily COGS is 10, so year-end DPO is **79 days**. The first three quarters average 410, or **41 days**.
>
> About **370** of cash appears to be held by paying suppliers later at year-end. This may reverse next quarter, so it should not be treated as a lasting improvement.
>
> Request next quarter's payments, supplier agreements, purchase dates, and due dates. A late seasonal purchase or newly negotiated terms could explain the spike. Recording an unpaid bill correctly can comply with GAAP while the year-end cash picture still misleads.

### Retention Anchors

**Decision triggers**

- Profit rises while operating cash flow stalls: compare each balance with its activity.
- Cash flow jumps without a matching profit change: check payables first, then the other balances.
- A seasonal company reports one comfortable year-end balance: request the quarterly or monthly path.

**Invariants**

- Receivables pair with sales. Inventory and payables pair with COGS.
- Compare year-end with year-end, and average with average.
- A higher asset balance uses cash in the indirect method. A higher payable balance holds cash.

**Common error traps**

- Calling every large increase a problem before adjusting for growth.
- Stopping after finding the first trap.
- Treating a high DPO as automatically healthy.
- Treating a red flag as proof.

**Next Steps:** You can now locate cash stuck in balances. The next unit asks why profit can fall much faster than sales.

## Chapter 4 Synthesis: Working-Capital Traps: Where Cash Gets Stuck

[Unverified] This label covers the entire response. The businesses and figures are invented for practice, and the causal links are simplified from your unit anchors. I have not checked them against an outside source.

**Prerequisites.** We need these first, because every problem below depends on them:

- A **balance** is an amount at one moment, such as unpaid bills today. An **activity** is an amount over a period, such as sales for a year.
- **COGS** (cost of goods sold) is what the sold goods cost you. It is not what you sold them for.
- **Days = balance ÷ daily activity.** If customers owe 300 and you sell 10 a day on credit, that is 30 days of sales.

**Checkpoint:** explain why inventory is divided by daily COGS rather than daily sales. If you can't yet, revisit Inventory Days.

### Cross-Unit Mental Model Map

Start with a shop. It buys stock, the stock sits, it sells on credit, then it waits to be paid. Paying the supplier later shortens the time its own cash is stuck.

```mermaid
flowchart TD
    G["Business grows or shrinks"] --> S["Daily credit sales"]
    G --> C["Daily COGS"]
    S --> AR["Receivables"]
    DSO["DSO: days to collect"] --> AR
    C --> INV["Inventory"]
    DIO["DIO: days in stock"] --> INV
    C --> AP["Payables"]
    DPO["DPO: days to pay"] --> AP
    AR -->|"adds"| WC["AR + Inventory − AP"]
    INV -->|"adds"| WC
    AP -->|"subtracts"| WC
    DSO -->|"adds"| CCC["Cash conversion cycle in days"]
    DIO -->|"adds"| CCC
    DPO -->|"subtracts"| CCC
    WC -->|"rises"| USE["Cash used"]
    WC -->|"falls"| REL["Cash released"]
    USE --> GAP{"More than available cash?"}
    GAP -->|"yes"| FUND["Funding gap: raise money or change plan"]
    AR --> OLD["Old invoices"]
    OLD --> ALW["Larger allowance"]
    INV --> STALE["Stale stock"]
    STALE --> WD["Write-down"]
    ALW --> LOSS["Lower profit, no new cash movement"]
    WD --> LOSS
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| **Balance** vs **days** | How much money is tied up? | How long is it tied up compared with activity? | Calling a bigger balance slower when the business simply grew |
| **DSO** vs **DIO** | How long do customers take to pay? (use credit sales) | How long does stock sit? (use COGS) | Dividing inventory by sales |
| **DIO** vs **DPO** | How long do we hold goods? | How long do we take to pay suppliers? | Forgetting that DPO is subtracted |
| **CCC** vs **AR + Inventory − AP** | What is the timing gap in days? | What is the net amount in money? | Assuming a flat CCC means flat cash needs |
| **Write-down** vs **buying stock** | Has value been lost? (lowers profit) | Has cash been paid for goods? (lowers cash) | Counting the same cash leaving twice |
| **Stretching payments** vs **holding a new pace** | Did DPO rise this period? (extra cash kept) | Is DPO now steady? (no further boost if daily cost is steady) | Expecting a one-time boost every year |
| **Profit** vs **operating cash flow** | What was earned under accounting rules? | What cash did operations bring in or use? | Treating either one alone as proof of health |

### Interleaved Practice Set

Use 365-day years and closing balances. Try each one before opening the answer.

> [!question] Problem 1: "Nothing changed"  
> A wholesaler reports the following. All sales are on credit.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 3,650,000 | 4,380,000 |
| COGS | 2,190,000 | 2,628,000 |
| Receivables | 400,000 | 600,000 |
| Inventory | 300,000 | 360,000 |
| Payables | 240,000 | 360,000 |
>
> The owner says, "Our cash cycle is the same, so nothing changed." Is that right?

> [!check]- Answer & Why
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| DSO | 40 | 50 |
| DIO | 50 | 50 |
| DPO | 40 | 50 |
| CCC | 50 | 50 |
| AR + Inventory − AP | 460,000 | 600,000 |
>
> No. Customers are paying 10 days slower, and the company is paying suppliers 10 days slower. The two cancel in **days**.
>
> In **money**, an extra 140,000 is tied up:
>
> - Growth at the old days accounts for 92,000.
> - The changes in DSO and DPO account for 48,000. Slower collection uses 120,000, and slower payment holds back 72,000.
>
> Next, ask why collections slowed and whether suppliers agreed to wait.

> [!question] Problem 2: The "improvement"  
> A phone accessory seller has inventory of 500,000 and annual COGS of 1,825,000. Some cases that cost 80,000 fit a discontinued phone. They are now expected to bring in only 30,000 after selling costs.
>
> Assume the write-down is shown outside COGS, and ignore tax. What happens to profit, cash and DIO? Did the business improve?

> [!check]- Answer & Why
>
> - **Write-down:** 80,000 − 30,000 = 50,000.
> - **Profit:** falls by 50,000, and so does equity.
> - **Cash:** no new movement. In the indirect cash flow method, the lower profit is offset by the fall in inventory.
> - **DIO:** falls from 100 days (500,000 ÷ 5,000) to 90 days (450,000 ÷ 5,000).
>
> The business did not improve. DIO fell without a single extra sale. A larger allowance on old invoices can flatter DSO in the same way, if DSO uses receivables after the allowance.

> [!question] Problem 3: The cash surge  
> Last year, profit and operating cash flow were both 250,000. This year, profit is still 250,000, but operating cash flow is 520,000. Daily COGS stayed at 6,000. DPO went from 30 to 75 days.
>
> How much of the jump came from payables? What happens next year if DPO stays at 75? What if it returns to 30? Assume other items have no effect.

> [!check]- Answer & Why  
> Payables rose from 180,000 to 450,000. That 270,000 explains the whole jump.
>
> - **Stays at 75:** payables stay flat, so operating cash flow is about 250,000.
> - **Returns to 30:** payables fall by 270,000, so operating cash flow is about **−20,000**.
>
> The surge came from waiting to pay, not from earning more. Check for supplier agreement, lost discounts and late fees.

> [!question] Problem 4: Shrinking with a negative cycle  
> A grocer has DSO of 2, DIO of 20 and DPO of 52 days. Daily sales are 10,000 (all treated as credit sales for DSO), and daily COGS is 8,000.
>
> Sales and COGS then fall by 25%, and the days stay the same. Is cash released or used?

> [!check]- Answer & Why  
> CCC = 20 + 2 − 52 = **−30 days**.
>
|  | Before | After |
| --- | --- | --- |
| Receivables | 20,000 | 15,000 |
| Inventory | 160,000 | 120,000 |
| Payables | 416,000 | 312,000 |
| AR + Inventory − AP | −236,000 | −177,000 |
>
> The balance **rises** by 59,000, so cash is **used**. The grocer had been holding suppliers' money, and a smaller business holds less of it.

### Novel Transfer Challenge

One idea to secure first: a **customer deposit** is money received before you deliver. You still owe the goods, and the deposit sits outside the CCC formula.

> [!question] The furniture workshop's big break  
> A workshop builds furniture for households, which pay deposits. It is offered hotel contracts that would **replace** its household work. Daily sales (10,000) and daily COGS (6,000) would stay the same.
>
|  | Households now | Hotels proposed |
| --- | --- | --- |
| DSO | 0 | 60 |
| DIO | 30 | 45 |
| DPO | 30 | 30 |
| Customer deposits held | 200,000 | 0 |
>
> It has 200,000 in spare cash and expects 90,000 of internal cash during the changeover. The owner says, "Sales aren't growing, so we won't need more money."
>
> 1. Find the CCC before and after.
> 2. How much extra cash does the switch tie up?
> 3. What is the funding gap?
> 4. What would negotiating DSO down to 30 days do?

> [!check]- Answer & Why  
> **1. CCC** goes from 30 + 0 − 30 = **0 days** to 45 + 60 − 30 = **75 days**.
>
> **2. Extra cash tied up** must include the deposits:
>
|  | Now | Proposed |
| --- | --- | --- |
| Receivables | 0 | 600,000 |
| Inventory | 180,000 | 270,000 |
| Less payables | 180,000 | 180,000 |
| Less deposits | 200,000 | 0 |
| Net cash tied up | **−200,000** | **690,000** |
>
> The change is **890,000**. A CCC of zero hid the fact that customers were funding the business by 200,000.
>
> **3. Funding gap:** 890,000 − 200,000 − 90,000 = **600,000**.
>
> **4. DSO of 30** makes receivables 300,000, which cuts the gap to **300,000**. It does not close it.
>
> The owner is wrong. Cash needs depend on **timing and terms** as well as sales growth. Before signing, the workshop could ask for deposits or faster payment, arrange financing, or take on the contracts in stages. This simplified answer also doesn't show how quickly the gap would build, so a month-by-month cash forecast is the next check.

**Ready to advance?** You should be able to explain aloud why a flat CCC, a falling DIO or a cash surge can each mislead, then apply that to a business not shown here.


# Cost Structure, Operating Leverage, and Survival

## Sales Down 10%, Profit Down 60%: Fixed vs. Variable

## Sales Down 10%, Profit Down 60%: Fixed vs. Variable

### Advance Organizer

So far, financial statements have told you **what happened** in a period and where the cash went. This chapter asks **what would happen if the business sold more or less**.

The income statement is the period's scorecard: revenue, minus costs, leaves profit. It reports what each cost **was**, not how that cost would **respond** to different sales. To predict that, you sort costs by their behavior as **volume** (the number of units sold) changes.

> [!question] Entry Prediction  
> A coffee chain sells each cup for $5. Here is one month.
>
| Line | Amount |
| --- | --- |
| Revenue (120,000 cups) | $600,000 |
| Beans and milk | (144,000) |
| Cups, lids, napkins | (36,000) |
| Shop rent | (150,000) |
| Staff on scheduled shifts | (160,000) |
| Equipment depreciation | (40,000) |
| **Operating profit** | **$70,000** |
>
> Next month it sells 10% fewer cups at the same price, and the shift schedule is already set.
>
> 1. Which cost lines will shrink?
> 2. Will the average cost of one cup go down, stay the same, or go up?

> [!check]- Answer & Why
>
> 1. Only **beans and milk** and **cups, lids, napkins** shrink, because each cup not sold is a cup not made. The rent, the scheduled shifts, and the depreciation charge stay the same.
> 2. Average cost per cup **goes up**, from about $4.42 to $4.74. The costs that did not shrink are now shared among fewer cups.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: ask one question of every line

**"If we sold more or fewer cups this month, would this total change?"**

- **Variable cost:** the total moves in proportion to volume. Sell 10% fewer cups and you use 10% less milk.
- **Fixed cost:** the total does not move with volume, within a given period and range of sales. An empty shop still owes its rent.

#### Worked Example: predict next month

**Step 1. Sort the lines.**

| Variable | Per cup | Fixed | Per month |
| --- | --- | --- | --- |
| Beans and milk | $1.20 | Rent | $150,000 |
| Cups, lids, napkins | $0.30 | Scheduled staff | $160,000 |
|  |  | Depreciation | $40,000 |
| **Total** | **$1.50** | **Total** | **$350,000** |

*Why:* a recipe ties the first group to each cup. A lease, a shift schedule, and a depreciation schedule set the second group before any cup is sold.

**Step 2. Flex only what moves.** Volume falls to 108,000 cups.

- Revenue: $108{,}000 \times \$5 = \$540{,}000$
- Variable cost: $108{,}000 \times \$1.50 = \$162{,}000$
- Fixed cost: still $\$350{,}000$

**Step 3. Find profit.**

$$
\$540{,}000 - \$162{,}000 - \$350{,}000 = \$28{,}000
$$

**Step 4. Compare.** Profit fell from $70,000 to $28,000, a drop of $42,000, or **60\%**. Revenue fell by $60,000, but costs fell by only $18,000 to cushion it.

```mermaid
flowchart LR
    Q["Cups sold down 12,000"] --> R["Revenue down 60,000"]
    Q --> V["Variable cost down 18,000"]
    Q -. "no effect" .-> F["Fixed cost stays 350,000"]
    R -- "lowers profit" --> P["Operating profit down 42,000"]
    V -- "cushions the fall" --> P
```

#### Faded Example: your turn

> [!question] Fill the blanks for 126,000 cups
>
> - Revenue: $126{,}000 \times $5 =$ ____
> - Variable cost: ____
> - Fixed cost: ____
> - Operating profit: ____
> - Average total cost per cup: ____

> [!check]- Answer & Why
>
> - Revenue: $630,000
> - Variable cost: $126{,}000 \times \$1.50 = \$189{,}000$, since it follows cups
> - Fixed cost: $350,000, since this volume is still in the range the current setup can handle
> - Operating profit: $\$630{,}000 - \$189{,}000 - \$350{,}000 = \$91{,}000$
> - Average cost: $\$539{,}000 / 126{,}000 \approx \$4.28$
>
> Sales rose 5% and profit rose 30%. Fixed cost magnifies the change in both directions.

#### Representational: the same business at three volumes

| Cups sold | Variable total | Fixed total | Variable per cup | Fixed per cup | Total per cup |
| --- | --- | --- | --- | --- | --- |
| 90,000 | $135,000 | $350,000 | $1.50 | $3.89 | $5.39 |
| 108,000 | $162,000 | $350,000 | $1.50 | $3.24 | $4.74 |
| 120,000 | $180,000 | $350,000 | $1.50 | $2.92 | $4.42 |

Read down the columns. The **totals** and the **per-cup** figures behave in opposite ways. At 90,000 cups, a cup costs more than its $5 price.

#### Abstract: the invariant rule

Let $Q$ be units sold, $v$ the variable cost per unit, and $F$ the total fixed cost.

$$
\text{Total cost} = F + vQ \qquad\qquad \text{Average cost per unit} = v + \frac{F}{Q}
$$

This holds only while $v$ and $F$ stay put: same supplier prices, same lease, and a volume the current setup can serve.

#### Step cost: fixed, until it jumps

Suppose the current shift schedule can serve **up to 130,000 cups**. Beyond that, the chain must add a crew costing $30,000 a month, even for one extra cup.

A **step cost within a volume range** is flat inside each band of volume and jumps when you cross into the next one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" width="100%" role="img" aria-label="Total cost against cups sold for variable, fixed, and step costs (svg_diagram)">  
 <title>Three cost behaviors: total cost against cups sold (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M40 50 V190 H210" />  
 <path d="M280 50 V190 H450" />  
 <path d="M520 50 V190 H690" />  
 </g>  
 <g stroke="currentColor" stroke-width="3.5" fill="none">  
 <path d="M40 190 L200 70" />  
 <path d="M280 110 H440" />  
 <path d="M520 130 H610" />  
 <path d="M610 90 H685" />  
 <path d="M610 130 V90" stroke-dasharray="4 4" stroke-width="2" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="125" y="28" font-weight="bold">Variable (svg_diagram)</text>  
 <text x="365" y="28" font-weight="bold">Fixed</text>  
 <text x="605" y="28" font-weight="bold">Step</text>  
 <text x="125" y="210">cups sold →</text>  
 <text x="365" y="210">cups sold →</text>  
 <text x="605" y="210">cups sold →</text>  
 <text x="125" y="235">per cup: constant</text>  
 <text x="365" y="235">per cup: falls</text>  
 <text x="605" y="235">per cup: falls, then jumps</text>  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="12">  
 <text x="44" y="48">total cost</text>  
 <text x="284" y="48">total cost</text>  
 <text x="524" y="48">total cost</text>  
 <text x="616" y="145">130,000</text>  
 </g>  
</svg>

> [!question] Does more volume always mean more profit?  
> Compare profit at 130,000 cups with profit at 132,000 cups.

> [!check]- Answer & Why
>
| Cups | Revenue | Variable | Fixed, including crews | Profit |
| --- | --- | --- | --- | --- |
| 130,000 | $650,000 | $195,000 | $350,000 | $105,000 |
| 132,000 | $660,000 | $198,000 | $380,000 | $82,000 |
>
> Selling 2,000 **more** cups **cuts** profit by $23,000, because those cups trigger a whole new crew. Revenue growth on its own does not show that the growth pays.

### First-Principles Mechanism & Misconceptions

**Why the two behaviors exist.** A variable cost is used up **by each unit**: no latte, no milk used. A fixed cost buys **capacity** (the ability to serve customers) for a stretch of time: the month's rent buys the space whether one person walks in or thousands do. A step cost is capacity bought in chunks, since you cannot schedule a sliver of a crew for one extra cup.

#### Misconception 1: "Fixed cost per cup stays constant"

> [!question] Predict  
> A manager says, "A cup costs us $4.42, so 108,000 cups will cost about $477,000." Is that right?

> [!check]- Answer & Why  
> **Refute:** actual cost is $\$162{,}000 + \$350{,}000 = \$512{,}000$. The manager is $35,000 too low.
>
> **Repair:** the $4.42 contains about $2.92 of fixed cost, which is true **only at 120,000 cups**. Losing 12,000 cups does not remove any rent. Forecast with **total** fixed cost plus per-unit variable cost, never with an average that has fixed cost baked in.

#### Misconception 2: "Fixed costs can never change"

> [!question] Predict  
> The lease renews and rent rises from $150,000 to $165,000. Has rent become a variable cost?

> [!check]- Answer & Why  
> **Refute:** no. Rent changed because a **contract** changed, not because cup sales did.
>
> **Repair:** "fixed" means **not driven by volume**, within a stated period and range. Fixed costs can rise, be renegotiated, or be removed by closing a shop. Over one month a lease is locked; over several years it is a choice.

#### Boundary: fixed does not mean paid in cash

Depreciation behaves as a fixed cost here, but no cash leaves for it this month; the cash left when the equipment was bought. So the $28,000 profit at 108,000 cups is **not** the month's cash generation.

#### Forensic flag: lowering cost per unit by making too much

Under both US GAAP and IFRS, the cost of **making** inventory includes a share of fixed production cost. That share waits on the balance sheet until the goods are sold.

The chain's roasting arm sells 4,000 bags at $10, all for cash. Variable cost is $4 a bag and fixed roasting cost is $12,000 a month. It starts with no inventory, and both output levels below are within normal capacity.

|  | Make 4,000 | Make 6,000 |
| --- | --- | --- |
| Cost per bag made | $4 + $3 = $7 | $4 + $2 = $6 |
| Revenue | $40,000 | $40,000 |
| Cost of goods sold (4,000 bags) | (28,000) | (24,000) |
| **Gross profit** | **$12,000** | **$16,000** |
| Ending inventory | $0 | $12,000 |
| Cash paid to roast | $28,000 | $36,000 |
| **Cash left from the month** | **$12,000** | **$4,000** |

Same sales, yet profit is $4,000 higher and cash is $8,000 lower. The $4,000 "gain" is fixed cost parked in unsold bags.

Following the accounting rules therefore does not guarantee that higher profit reflects better business. **Warning sign:** days inventory outstanding climbs while profit margins improve. It is a reason to investigate, not proof of manipulation, since stocking up before a busy season can be sound.

### Contrasting Cases

#### Case A vs. Case B: same scorecard, different behavior

The coffee chain and a snack wholesaler each report $600,000 revenue and $70,000 profit. Sales volume then falls 10% at unchanged prices.

|  | Coffee chain | Snack wholesaler |
| --- | --- | --- |
| Variable cost before | $180,000 | $500,000 |
| Fixed cost | $350,000 | $30,000 |
| Profit before | $70,000 | $70,000 |
| Revenue after | $540,000 | $540,000 |
| Variable cost after | $162,000 | $450,000 |
| **Profit after** | **$28,000** | **$60,000** |
| **Profit change** | **−60%** | **about −14%** |

The wholesaler's costs shrink along with its sales. The coffee chain's mostly stay. Identical revenue and profit hid this difference.

#### Across industries

| Cost | Behavior | Why |
| --- | --- | --- |
| Coffee: milk | Variable | Used up cup by cup |
| Software subscription firm: cloud fees billed per active user | Variable | Each added user adds a charge |
| Software firm: salaries of the core engineering team | Fixed | Same team whether users rise or fall a little |
| Software firm: one support agent per 2,000 users | Step | Added in chunks |
| Retail: commission paid per item sold | Variable | No sale, no commission |

#### Non-example: it changed, but it is not variable

The shop's heating bill is $4,000 in July and $9,000 in January. The total moved a lot, but **weather** moved it, not cups sold. A cost that differs between months is not automatically variable. Ask what **caused** the change.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without numbers, explain why average cost per unit rises when volume falls, even though no price or contract changed.

> [!check]- Answer & Why  
> Total fixed cost stays the same while the number of units sharing it shrinks, so each unit carries a larger share. Variable cost per unit is unchanged. The whole rise comes from $F/Q$.

> [!question] 2. Discrimination  
> A bakery sells loaves. Classify each cost by how it responds to loaves sold in a month:  
> (a) flour; (b) an insurance premium that rose 8% at renewal; (c) one supervisor for every 5,000 loaves or part of that; (d) a paper bag for each loaf.

> [!check]- Answer & Why  
> (a) **Variable:** each loaf uses flour.  
> (b) **Fixed:** the renewal changed it, not the number of loaves.  
> (c) **Step:** flat within each 5,000-loaf band, then it jumps.  
> (d) **Variable:** one more loaf means one more bag.

> [!question] 3. Novel transfer  
> A gym has 2,000 members paying $50 a month. Variable cost is $8 per member. Fixed cost is $70,000 and covers up to 2,200 members. Above that, another $12,000 is needed.  
> (a) Find profit at 2,000 and at 1,800 members.  
> (b) The owner says, "Growing to 2,300 members is 15% more revenue, so it is clearly worth it." Evaluate.

> [!check]- Answer & Why  
> (a) At 2,000: $\$100{,}000 - \$16{,}000 - \$70{,}000 = \$14{,}000$.  
> At 1,800: $\$90{,}000 - \$14{,}400 - \$70{,}000 = \$5{,}600$.  
> Members fell 10% and profit fell 60%, because $70,000 did not move.
>
> (b) At 2,300: $\$115{,}000 - \$18{,}400 - \$82{,}000 = \$14{,}600$. Revenue rises 15%, but profit rises only $600, about 4%, because the growth crosses a step. The revenue figure alone does not justify the plan.

> [!question] 4. Spiral link: the income statement  
> You receive one month's income statement for an unfamiliar company. It shows revenue, several cost lines, and operating profit. Why can't the totals alone tell you next month's profit if sales fall 10%? What else do you need?

> [!check]- Answer & Why  
> The statement records one period's results. It does not show which costs would move with volume. You need to know what **drives** each line (recipe, contract, schedule, or per-sale fee), the volume range over which fixed costs hold, and whether selling prices stay the same. Cutting every line by 10% would assume that every cost is variable.

### Retention Anchors

**Primitives**

- **Variable cost:** total moves with volume; per unit stays constant.
- **Fixed cost:** total stays constant within a period and range; per unit falls as volume rises.
- **Step cost:** flat within a band, jumps at its edge.

**Causal edges**

- Volume falls → revenue and variable cost fall, fixed cost stays → profit can fall by a much larger percentage than sales.
- More fixed cost in the mix → bigger profit swings for the same sales change.
- Volume crosses a step → cost jumps → profit can fall even as sales rise.
- Production exceeds sales → some fixed production cost waits in inventory → profit rises without matching cash.

**Refuted**

- ✗ "Fixed cost per unit is constant." The **total** is constant; the per-unit share changes.
- ✗ "Fixed costs never change." They can change, but volume within the range is not what changes them.
- ✗ "More revenue proves the economics work." Check what costs the growth brings with it.

## Contribution Margin and Break-Even

## Contribution Margin and Break-Even

### Advance Organizer

**Goal.** Find how many units a business must sell to stop losing money, and how many *extra* units a price cut demands. A **unit** is one thing sold, such as one bottle or one month of one subscription. **Volume** means the number of units sold.

**Refresher.** A **variable cost** rises with each unit sold, while a **fixed cost** stays the same across a range of volume, so a small drop in sales can cause a large drop in profit.

**When this procedure applies.** Use it when you can estimate three things:

- the price of one unit
- the variable cost of one unit
- the total fixed cost for the period

In this unit, "profit" means **operating profit**: what is left after cost of goods sold and operating expenses, before interest and tax.

> [!question] Entry Prediction  
> Tidewell, an illustrative bottle seller, sells 5,000 bottles a month at $20. Each bottle carries $8 of variable cost, and fixed costs are $48,000 a month. Profit is $12,000.
>
> A manager proposes: "Cut the price 10% to $18. We only need 10% more bottles to make it up."
>
> If volume does rise 10%, does profit rise, stay the same, or fall?

> [!check]- Answer & Why  
> **It falls, from $12,000 to $7,000.** At 5,500 bottles, each leaves $18 - 8 = 10$ dollars, so profit is $5{,}500 \times 10 - 48{,}000 = 7{,}000$.
>
> The price fell 10%, but the amount each bottle *leaves behind* fell from $12 to $10, which is about 17%. The variable cost did not shrink with the price.

### Conceptual Why + Worked Example

#### Start with one bottle

A customer pays $20. Making and selling that bottle uses up $6 of materials and $2 of sales commission. That leaves $12.

That $12 is not yet profit. It first has to help pay the fixed costs. It *contributes* toward them, and after they are fully paid, it contributes to profit.

- **Contribution margin** is revenue minus *all* variable costs. Per bottle it is $20 - 8 = 12$ dollars.
- **Contribution margin ratio** is contribution margin as a share of revenue: $12 / 20 = 60\%$. Of each sales dollar, 60 cents is available for fixed costs and then profit.
- **Break-even volume** is the number of units at which profit is exactly zero.

#### Tidewell's statement, re-sorted

| Cost line (5,000 bottles) | Amount | Where the statement puts it | Behavior |
| --- | --- | --- | --- |
| Materials, $6 per bottle | $30,000 | Cost of goods sold | Variable |
| Workshop rent and supervisor | $18,000 | Cost of goods sold | Fixed |
| Sales commission, $2 per bottle | $10,000 | Operating expenses | Variable |
| Salaries, software, shop rent | $30,000 | Operating expenses | Fixed |

```mermaid
flowchart TD
    R["Revenue 100,000"]
    R --> A["Income statement layout"]
    R --> B["Break-even layout"]
    A --> A1["Subtract cost of goods sold 48,000"]
    A1 --> A2["Gross profit 52,000"]
    A2 --> A3["Subtract operating expenses 40,000"]
    A3 --> P["Operating profit 12,000"]
    B --> B1["Subtract all variable costs 40,000"]
    B1 --> B2["Contribution margin 60,000"]
    B2 --> B3["Subtract all fixed costs 48,000"]
    B3 --> P
```

Both routes reach the same profit, but their middle numbers answer different questions.

#### Gross margin is not contribution margin

**Gross margin** is gross profit as a share of revenue. It subtracts cost of goods sold, which here includes fixed workshop costs and leaves out the variable commission.

| Bottles sold | Gross margin | Contribution margin ratio |
| --- | --- | --- |
| 4,000 | 47.5% | 60% |
| 5,000 | 52% | 60% |
| 6,000 | 55% | 60% |

Gross margin moves with volume because the $18,000 of fixed workshop cost is spread over more or fewer bottles. The contribution margin ratio holds still as long as price and variable cost per bottle hold still.

Suppose you take the shortcut "operating expenses ÷ gross margin" and get $40{,}000 / 0.52 \approx 76{,}923$ dollars of break-even sales. At that level Tidewell actually **loses** about $1,846.

#### Deriving break-even

Let $p$ be price, $v$ variable cost per unit, $F$ total fixed cost, and $Q$ the number of units.

$$
\text{Profit} = pQ - vQ - F = (p - v)Q - F
$$

Break-even means profit is zero, so set it to zero and solve for $Q$:

$$
0 = (p - v)Q - F
$$

$$
F = (p - v)Q
$$

$$
Q_{\text{break-even}} = \frac{F}{p - v}
$$

In words: **how many $12 contributions does it take to cover $48,000?**

To get break-even *sales dollars*, multiply units by price. This is the same as dividing fixed cost by the ratio:

$$
\text{Break-even sales} = \frac{F}{(p-v)/p}
$$

#### Worked example: Tidewell

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Sort costs | $v = 6 + 2 = 8$ and $F = 18{,}000 + 30{,}000 = 48{,}000$ | Behavior decides, whichever statement line the cost sits on |
| 2. Contribution per unit | $20 - 8 = 12$ | This is what one more sale adds toward fixed costs |
| 3. Ratio | $12 / 20 = 0.60$ | Needed to answer in dollars of sales |
| 4. Break-even units | $48{,}000 / 12 = 4{,}000$ | Count the contributions needed |
| 5. Break-even sales | $48{,}000 / 0.60 = 80{,}000$ | Same point, measured in dollars |
| 6. Check | $4{,}000 \times 12 - 48{,}000 = 0$ | Catches a mis-sorted cost only if the arithmetic used it inconsistently, so also re-read step 1 |

If the division gives a fraction, round **up**. With $F = 50{,}000$, the result is 4,166.7, and 4,166 bottles would still leave a small loss. You need 4,167.

**Break-even chart (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 350" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Tidewell break-even chart (svg_diagram): revenue crosses total cost at 4,000 bottles and 80,000 dollars</title>  
<polygon points="70,300 70,196 390,126.7" fill="`#d9534f`" opacity="0.18" />  
<polygon points="390,126.7 550,40 550,92" fill="`#3a9d5d`" opacity="0.22" />  
<line x1="70" y1="300" x2="560" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="30" stroke="currentColor" />  
<line x1="70" y1="196" x2="550" y2="196" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="70" y1="196" x2="550" y2="92" stroke="`#d9822b`" stroke-width="3" />  
<line x1="70" y1="300" x2="550" y2="40" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="390" y1="126.7" x2="390" y2="300" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="390" cy="126.7" r="5" fill="currentColor" />  
<line x1="470" y1="83.3" x2="470" y2="109.3" stroke="`#3a9d5d`" stroke-width="3" />  
<g fill="currentColor">  
<text x="70" y="318" text-anchor="middle">0</text>  
<text x="230" y="318" text-anchor="middle">2,000</text>  
<text x="390" y="318" text-anchor="middle">4,000</text>  
<text x="550" y="318" text-anchor="middle">6,000</text>  
<text x="310" y="340" text-anchor="middle">Bottles sold per month</text>  
<text x="62" y="304" text-anchor="end">0</text>  
<text x="62" y="217" text-anchor="end">40</text>  
<text x="62" y="131" text-anchor="end">80</text>  
<text x="62" y="44" text-anchor="end">120</text>  
<text x="70" y="18">Dollars (thousands)</text>  
<text x="556" y="40">Revenue</text>  
<text x="556" y="90">Total cost</text>  
<text x="556" y="200">Fixed</text>  
<text x="380" y="112" text-anchor="end">Break-even</text>  
<text x="130" y="232">Loss</text>  
<text x="478" y="126">Profit 12</text>  
</g>  
</svg>

Left of the crossing, the red gap is loss. Right of it, the green gap is profit.

#### The price cut

To keep the old profit, require profit to equal a target $T$ instead of zero. The same rearrangement gives:

$$
Q = \frac{F + T}{p - v}
$$

At the new $18 price:

$$
Q = \frac{48{,}000 + 12{,}000}{18 - 8} = 6{,}000
$$

| Scenario | Bottles | Revenue | Contribution margin | Profit |
| --- | --- | --- | --- | --- |
| Today, $20 | 5,000 | $100,000 | $60,000 | $12,000 |
| $18, 10\% more bottles | 5,500 | $99,000 | $55,000 | $7,000 |
| $18, 20\% more bottles | 6,000 | $108,000 | $60,000 | $12,000 |

Volume must rise **20%** just to stand still. In the last row, revenue grows 8% and profit grows 0%, so revenue growth alone says nothing about whether each sale got better.

The percentage trap is about the base. The same $2 is 10\% of the $20 price but about 16.7% of the $12 contribution. The required volume is old contribution over new contribution: $12 / 10 = 1.20$.

### Faded Example

Ledgerlite, an illustrative software company, charges $50 per subscriber per month and has 1,800 subscribers. Profit is $12,000.

| Cost line (monthly) | Where the statement puts it | Behavior |
| --- | --- | --- |
| Hosting, $6 per subscriber | Cost of goods sold | Variable |
| Platform upkeep salaries, $14,000 | Cost of goods sold | Fixed |
| Support tool licenses, $4 per subscriber | Operating expenses | Variable |
| Other salaries and office, $46,000 | Operating expenses | Fixed |

> [!question] Fill the missing steps
>
> 1. Variable cost per subscriber $= 6 + 4 = 10$. *(done)*
> 2. Total fixed cost $= 14{,}000 + 46{,}000 = 60{,}000$. *(done)*
> 3. Contribution margin per subscriber $=$ ______
> 4. Contribution margin ratio $=$ ______
> 5. Break-even subscribers $=$ ______ and break-even monthly sales $=$ ______
> 6. Price falls 20% to $40. Subscribers needed to keep $12,000 of profit $=$ ______, an increase of ______ %.

> [!check]- Answer & Why  
> 3. $50 - 10 = 40$. Only costs that rise with a subscriber come out here.  
> 4. $40 / 50 = 80\%$. The gross margin is lower, about 72.4%, because it also subtracts the fixed platform salaries (and skips the license cost).  
> 5. $60{,}000 / 40 = 1{,}500$ subscribers, and $60{,}000 / 0.80 = 75{,}000$ dollars.  
> 6. The new contribution is $40 - 10 = 30$. Then $(60{,}000 + 12{,}000) / 30 = 2{,}400$, an increase of **33.3%** over 1,800.
>
> A 20% price cut removed 25% of each subscriber's contribution ($10 of $40). Revenue would rise from $90,000 to $96,000 while profit stays flat.

### Boundary Conditions & Failure Modes

#### 1. Contribution margin is zero or negative

If $p \le v$, no break-even volume exists. With a negative contribution, each extra sale deepens the loss. The formula returns a negative number, which is a warning and not a target.

#### 2. A fixed cost steps up

Say Tidewell's workshop can make at most 5,500 bottles, and a second shift adds $8,000 of fixed cost, raising capacity to 9,000. The 6,000-bottle answer is now impossible at $48,000 of fixed cost. Recalculate:

$$
Q = \frac{56{,}000 + 12{,}000}{10} = 6{,}800
$$

The price cut now needs **36%** more volume. Always check that your answer lies inside the volume range where your fixed cost holds.

#### 3. Variable cost changes with price, or the product mix shifts

If commission were 10% of price instead of a flat $2, it would fall to $1.80 at the new price. Contribution would be $10.20, and the target would be 5,883 bottles.

With several products that have different ratios, a single break-even sales figure holds only while each product keeps the same share of sales.

#### 4. Break-even profit is not break-even cash

Suppose Tidewell breaks even in a month. Fixed costs include $5,000 of depreciation, customer balances rise $6,000, inventory rises $9,000, and nothing else changes. By the indirect method:

$$
0 + 5{,}000 - 6{,}000 - 9{,}000 = -10{,}000
$$

Profit is zero, yet operations used $10,000 of cash. Equipment purchases and loan repayments could take still more.

#### 5. Building unsold stock raises reported profit

GAAP and IFRS count fixed production costs, such as workshop rent, as part of the cost of inventory. The model above assumes Tidewell makes what it sells.

Now let it make 5,400 bottles and sell 4,500 at $20:

- The break-even layout gives $4{,}500 \times 12 - 48{,}000 = 6{,}000$ of profit.
- Each bottle made carries $18{,}000 / 5{,}400$ of workshop cost.
- The 900 unsold bottles hold $3,000 of that cost on the balance sheet.
- Reported profit is therefore **$9,000**, with no extra sale.

Cash is worse off, because materials for 900 extra bottles cost $5,400. This can be innocent, such as stocking up before a busy season. It can also be used to flatter profit while following the accounting rules. **Red flag:** profit improves while inventory grows faster than sales and operating cash flow weakens.

Published statements also do not normally label costs as variable or fixed. When you analyze an outside company, your split is an estimate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An illustrative phone-case retailer reports this month, having sold 8,000 cases at $25. It bought and sold the same number of cases.
>
| Line | Amount |
| --- | --- |
| Revenue | $200,000 |
| Cost of goods sold: cases at $9 each | $72,000 |
| Cost of goods sold: warehouse rent | $20,000 |
| Operating expenses: commission at $1 per case | $8,000 |
| Operating expenses: salaries, software, shop rent | $70,000 |
| Operating profit | $30,000 |
>
> 1. Find the contribution margin per case and the ratio.
> 2. Find break-even cases and sales.
> 3. The price drops 20%. How many cases keep profit at $30,000, and what percentage increase is that?

> [!check]- Answer & Why
>
> 1. Variable cost is $9 + 1 = 10$, so contribution is $25 - 10 = 15$ and the ratio is **60%**. The gross margin of 54% is a different number because it includes rent and omits commission.
> 2. Fixed cost is $20{,}000 + 70{,}000 = 90{,}000$. Break-even is $90{,}000 / 15 = 6{,}000$ cases, or $90{,}000 / 0.60 = 150{,}000$ dollars.
> 3. The new price is $20 and contribution is $10. Cases needed are $(90{,}000 + 30{,}000) / 10 = 12{,}000$, an increase of **50%**.
>
> A 20% price cut removed one third of each case's contribution ($5 of $15). Keeping two thirds means selling $3/2$ as many.

> [!question] Transfer: the growth story  
> A software firm charges a flat $30 per user per month. Each user costs $34 a month in computing fees. Fixed costs are $50,000. Users doubled from 2,000 to 4,000, and the founder says, "Revenue doubled. Scale will get us to break-even."
>
> Test the claim. Then find break-even users if computing fees can be cut to $20.

> [!check]- Answer & Why  
> Contribution is $30 - 34 = -4$ per user.
>
| Users | Revenue | Profit |
| --- | --- | --- |
| 2,000 | $60,000 | -$58,000 |
| 4,000 | $120,000 | -$66,000 |
>
> The claim is false. Revenue doubled and the loss **grew**, because every user costs more than they pay. More volume cannot fix this. The price, the variable cost, or both must change.
>
> At $20 of fees, contribution is $10 and break-even is $50{,}000 / 10 = 5{,}000$ users. That assumes the $50,000 still holds at that size and the lower fee is actually achieved.

### Retention Anchors

**Decision triggers**

- "How many must we sell?" means $F / (p - v)$.
- "How much in sales?" means $F$ divided by the contribution margin ratio.
- "Should we cut the price?" means recompute contribution per unit **first**, then $(F + T) / (p_{\text{new}} - v)$.

**Invariants**

- Break-even is the point where total contribution margin equals total fixed cost.
- Sort costs by whether they move with volume, wherever they appear on the statement.
- Required volume multiple for the same profit is old contribution per unit divided by new, provided fixed cost and the target profit are unchanged.

**Error traps**

- Using gross margin in place of the contribution margin ratio.
- Matching a 10% price cut with 10% more volume.
- Ignoring a fixed-cost step that your answer crosses.
- Reading break-even profit as break-even cash.
- Treating revenue growth as proof that each sale makes money.
- Treating rule-following accounts as proof that profit was not flattered.

## Reverse-Engineering Cost Behavior From Published Statements

## Reverse-Engineering Cost Behavior From Published Statements

### Advance Organizer

**Goal.** From two years of a company's reports, estimate how much of each revenue dollar goes to costs that rise with sales, how much cost stays put, and what could make that estimate wrong.

**Refreshers**

- **Contribution margin and break-even:** contribution margin is revenue minus variable cost, and break-even is where it exactly covers fixed cost.
- **Capitalize or expense:** a cost can be expensed now, or recorded as an asset (capitalized) and expensed later, as with a delivery van.

**Where this connects.** The income statement is the period's scorecard. In "Sales Down 10%, Profit Down 60%," you *knew* which costs were fixed and predicted profit. Now you work backward from how profit moved to estimate the split.

**When it applies.** Use it when you have at least two comparable periods of **published statements** (the reports a company releases to outsiders) and no internal cost records.

> [!question] Entry Prediction  
> Larkfield makes furniture and sells it in its own shops ($ thousands).
>
| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,000 | 1,200 |
| Cost of goods sold (COGS) | 600 | 670 |
| Gross profit | 400 | 530 |
| Operating expenses | 300 | 330 |
| Operating profit | 100 | 200 |
>
> A classmate says, "COGS is variable and operating expenses are fixed." Using Year 1, predict both cost lines for Year 2. Where does the rule fail?

> [!check]- Answer & Why  
> The rule says COGS is 60 cents per revenue dollar and operating expenses stay at 300. It predicts COGS of $0.60 \times 1{,}200 = 720$ and expenses of 300.
>
> Reported COGS is 670 and reported expenses are 330. **Both labels fail.** COGS rose less than sales, so something in it may be holding still. Operating expenses rose, so something in them may be moving with sales. The statement never claimed either line was purely one kind.

### Conceptual Why + Worked Example

#### Function labels are not behavior labels

A label **by function** says what a cost was *for*: making the goods, or selling and running the business. A label **by behavior** says what the cost *does when sales volume changes*: moves with it (variable), holds still (fixed), or jumps at a threshold (step). Income statements generally do not label costs by behavior.

| Line on statement | Could contain variable cost | Could contain fixed or step cost |
| --- | --- | --- |
| COGS | Wood, fabric, hourly assembly pay | Factory rent, equipment depreciation, supervisor salaries |
| Operating expenses | Sales commissions, packaging | Shop rent, head-office salaries |

Some companies reporting under IFRS list costs by type instead, such as "employee costs" or "materials." That still does not tell you behavior: employee costs can mix hourly and salaried pay.

#### Why comparing two years works

Start concretely. Larkfield's total operating cost (COGS plus operating expenses) went from 900 to 1,000 while revenue went from 1,000 to 1,200. So **200 more revenue came with 100 more cost**, or 50 cents per extra dollar.

In general, suppose each year follows the same rule, where $v$ is the variable-cost share of revenue and $F$ is fixed cost:

$$
\text{Cost} = F + v \times \text{Revenue}
$$

Subtract Year 1 from Year 2. $F$ appears in both, so it cancels, leaving only the part that moved. This is the **two-period change estimate** ($\Delta$ means "change in"):

$$
v = \frac{\Delta \text{Cost}}{\Delta \text{Revenue}} \qquad F = \text{Cost} - v \times \text{Revenue}
$$

The catch is the phrase *same rule*. The method assumes that $F$, selling prices, the blend of products sold (**mix**) and the cost of each unit all stayed put.

#### The procedure

```mermaid
flowchart TD
    A["Step 1: Line up revenue and total operating cost for both years"] --> B["Step 2: Estimate v, then F"]
    B --> C["Step 3: Translate into contribution margin and break-even"]
    C --> D["Step 4: Check the balance sheet, cash flow and notes"]
    D --> E{"Did anything break the same-rule assumption?"}
    E -- Yes --> F["Step 5: Restate to like-for-like and estimate again"]
    E -- No --> G["Step 6: Report the estimate and what could mislead"]
    F --> G
```

#### Worked example: first pass

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Total cost | Year 1: $600+300=900$. Year 2: $670+330=1{,}000$ | Combining lines avoids trusting function labels |
| 2. Variable share | $v = 100/200 = 0.50$ | Only the change can reveal what moves |
| 2. Fixed cost | $F = 900 - 0.50\times1{,}000 = 400$ | Whatever the variable part does not explain |
| 3. Contribution margin ratio | $1 - 0.50 = 50\%$ | Share of each dollar left to cover $F$ |
| 3. Break-even revenue | $400 / 0.50 = 800$ | Contribution equals fixed cost here |

Plugging in Year 2 gives $400+0.50\times1{,}200=1{,}000$. This checks your arithmetic **only**. A straight line always passes through two points, so a perfect fit is no evidence that the estimate is right.

#### Step 4: open the other statements

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Accounts receivable | 80 | 95 |
| Inventory | 150 | 440 |
| Accounts payable | 70 | 130 |

| Year 2 operating cash flow (indirect method) | Amount |
| --- | --- |
| Net profit (no interest or tax, to keep it simple) | 200 |
| Add back depreciation | 60 |
| Receivables increase | (15) |
| Inventory increase | (290) |
| Payables increase | 60 |
| **Operating cash flow** | **15** |

Profit doubled to 200, yet operations produced only 15 of cash. **Net profit is not cash generation.** Inventory nearly tripled while revenue rose 20%.

The notes (explanations attached to the statements) say:

- Selling prices and mix were unchanged, and no locations were added.
- Factory fixed costs were 100 in each year.
- In Year 1, the factory made what it sold. In Year 2, it made more, and **30 of that year's factory fixed cost is still in inventory**.

#### Step 5: restate and estimate again

Why does inventory affect a *cost* estimate? Factory costs, including fixed ones, attach to the goods made. They reach COGS only when those goods are sold. Building extra stock therefore parks part of the factory rent and depreciation on the balance sheet.

To compare like with like, add the 30 back: Year 2 cost becomes 1,030.

| Measure | As reported | Restated |
| --- | --- | --- |
| $v$ | 0.50 | $130/200=$ **0.65** |
| $F$ | 400 | $900-650=$ **250** |
| Contribution margin ratio | 50% | **35%** |
| Break-even revenue | 800 | $250/0.35\approx$ **714** |
| Year 2 operating profit | 200 | **170** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="Two cost lines through the Year 1 point. The reported line starts at fixed cost 400 with a gentle slope. The restated line starts at 250 with a steeper slope." font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="320" y="20" text-anchor="middle" font-weight="bold">A small change in Year 2 tilts the whole line (svg_diagram)</text>  
<rect x="455.7" y="40" width="77.2" height="300" fill="currentColor" opacity="0.08" />  
<line x1="70" y1="340" x2="620" y2="340" stroke="currentColor" />  
<line x1="70" y1="340" x2="70" y2="40" stroke="currentColor" />  
<line x1="70" y1="240" x2="610" y2="65" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="455.7" y1="115" x2="532.9" y2="90" stroke="currentColor" stroke-width="3" />  
<line x1="70" y1="277.5" x2="610" y2="50" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="455.7" y1="115" x2="532.9" y2="82.5" stroke="`#d9730d`" stroke-width="3" />  
<circle cx="455.7" cy="115" r="5" />  
<circle cx="532.9" cy="90" r="4" />  
<circle cx="532.9" cy="82.5" r="4" fill="`#d9730d`" />  
<text x="78" y="230">Reported: F = 400, v = 0.50</text>  
<text x="78" y="300" fill="`#d9730d`">Restated: F = 250, v = 0.65</text>  
<text x="448" y="108" text-anchor="end">Year 1</text>  
<text x="542" y="100">Year 2</text>  
<text x="494" y="332" text-anchor="middle">observed</text>  
<text x="455.7" y="357" text-anchor="middle">1,000</text>  
<text x="532.9" y="357" text-anchor="middle">1,200</text>  
<text x="70" y="357" text-anchor="middle">0</text>  
<text x="345" y="380" text-anchor="middle">Revenue (thousands)</text>  
<text x="20" y="190" text-anchor="middle" transform="rotate(-90 20 190)">Total operating cost</text>  
</svg>

The shaded band is all you observed. Dashed parts, including the fixed-cost starting points, are projections.

The restated COGS line alone rose 100 on 200 of revenue, implying $600-0.5\times1{,}000=100$ of fixed cost. That matches the factory note, which is independent support.

#### Step 6: the verdict

"Roughly 65 cents of each revenue dollar is variable and fixed cost is about 250, assuming stable price, mix and capacity. Reported profit was helped by building inventory."

This treatment of factory cost is **permitted** under accounting standards, which also set limits on it. So **compliance does not rule out flattering profit**. The pattern is a red flag to investigate, not proof of intent: Larkfield might be stocking up for an expected rush. In real filings, you will rarely be handed the 30, so you may only be able to say which direction the distortion runs.

### Faded Example

Copperfield is an outdoor-goods retailer ($ thousands).

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 2,000 | 2,500 |
| COGS | 1,200 | 1,450 |
| Operating expenses | 650 | 750 |
| Year-end inventory | 300 | 375 |

Note: a second stockroom, leased from the start of Year 2, added 50 of rent. Prices and mix were unchanged.

> [!question] Fill in the missing steps
>
> 1. Total cost: Year 1 = 1,850. Year 2 = ____
> 2. The stockroom rent is a ____ cost, so like-for-like Year 2 cost = ____
> 3. $v$ = ____ / 500 = ____
> 4. Old fixed cost = ____. Fixed cost going forward = ____
> 5. Break-even revenue going forward = ____
> 6. Days inventory outstanding (inventory / COGS × 365): Year 1 ≈ 91. Year 2 ≈ ____. Is there a red flag?

> [!check]- Answer & Why
>
> 1. **2,200.**
> 2. A **step** cost. Like-for-like cost is **2,150**. Left in, the jump would be mistaken for cost that rises with every sale.
> 3. $300/500=$ **0.60**.
> 4. Old: $1{,}850-0.60\times2{,}000=$ **650**. Going forward: **700**, because the rent is still being paid. Remove the step to *measure* $v$, then add it back to *forecast*.
> 5. $700/0.40=$ **1,750**.
> 6. $375/1{,}450\times365\approx$ **94**. Inventory grew about in line with sales, so there is no strong flag. An inventory increase alone is not evidence of a problem.
>
> Skipping the step adjustment gives $v=0.70$, $F=450$ and break-even of 1,500, which understates the real hurdle by 250.

### Boundary Conditions & Failure Modes

| What changed | How it misleads | What to do |
| --- | --- | --- |
| Selling price | Revenue moves without matching volume or cost | Restate Year 2 units at the Year 1 price |
| Mix | A shift between products changes average $v$ | Look for product-line detail in the notes |
| Step in capacity | A jump looks variable, or a removal looks like savings | Remove it to estimate, then restore it to forecast |
| Input cost or efficiency | Cost per unit is no longer the same | Adjust if disclosed; otherwise widen your range |
| One-off item | A non-repeating charge or gain distorts $\Delta$Cost | Remove it |
| Inventory build or run-down | Fixed factory cost moves into or out of inventory | Check inventory against sales |
| Accounting choice or estimate | Capitalizing, longer asset lives or a smaller bad-debt allowance lowers expense | Read the notes and restate both years the same way |

**A price trap in miniature.** A shop sells 100 items at $10, with cost of $900. Next year it sells the same 100 items at $11, and cost is still $900. The formula gives $v=0/100=0$. The cost of an item did not vanish; revenue changed for a reason the method cannot see.

**Warning signs**

- **$v$ below 0, $v$ above 1, or $F$ below 0:** suspect a broken assumption. A plausible-looking answer can still be wrong.
- **Tiny revenue change:** if revenue moves by only 10, an unrelated cost wobble of 5 shifts $v$ by 0.50.
- **Far from the observed range:** fixed costs that hold at today's volume may not hold at half or double.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem
>
| $ thousands | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 800 | 1,000 |
| COGS | 480 | 590 |
| Operating expenses | 220 | 280 |
>
> Year 2 expenses include a one-time legal settlement of 30. Prices, mix, capacity and inventory were unchanged. Estimate $v$, $F$ and break-even revenue.

> [!check]- Answer & Why  
> Like-for-like Year 2 cost is $590+280-30=840$, against 700 in Year 1.
>
> $v=140/200=0.70$. $F=700-0.70\times800=140$. Break-even revenue is $140/0.30\approx467$.
>
> Leaving in the settlement gives $v=0.85$ and $F=20$. It would treat a single legal bill as a cost that recurs with every sale.

> [!question] B. Transfer: a software company  
> Tallyleaf sells yearly software subscriptions ($ thousands unless noted).
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Average paid accounts (count) | 1,000 | 1,800 |
| Yearly price per account ($) | 1,200 | 1,000 |
| Revenue | 1,200 | 1,800 |
| Total operating cost | 1,300 | 1,580 |
| Operating profit | (100) | 220 |
>
> - In Year 2, Tallyleaf began capitalizing 200 of development work of a kind it had expensed before. The software is not yet in use, so there is no amortization.
> - Year 2 operating cash flow is 510, including a 260 rise in deferred revenue. Investing cash flow is (200).
>
> The CEO says, "Revenue is up 50% and we are profitable. The model is proven."
>
> 1. Make the cost comparison like-for-like and remove the price change. Find $v$ and $F$.
> 2. Find $v$ and break-even revenue at the *new* price.
> 3. What do you tell the CEO about profit and cash?

> [!check]- Answer & Why  
> **1.** Add back the capitalized work: Year 2 cost is $1{,}580+200=1{,}780$. Value Year 2 accounts at the old price: $1{,}800\times\$1{,}200=2{,}160$ thousand.
>
> $v=(1{,}780-1{,}300)/(2{,}160-1{,}200)=480/960=0.50$, and $F=1{,}300-0.50\times1{,}200=700$.
>
> **2.** Variable cost per account is $0.50\times\$1{,}200=\$600$. At $1,000, $v=600/1{,}000=0.60$. Break-even revenue is $700/0.40=1{,}750$.
>
> **3.** On the old accounting basis, profit is $1{,}800-1{,}780=20$, not 220. Revenue is barely above break-even, and each account now contributes $400 instead of $600. **Fast growth did not show that each sale became more profitable.**
>
> Cash minus the development spending is $510-200=310$. Of that, 260 came from customers paying ahead for service Tallyleaf still has to provide. It is real cash, but it is not yet earned and it carries a future cost. Without that increase, only 50 remains.
>
> Using reported figures would give $v\approx0.47$ and break-even of about 1,390, far too optimistic.

### Retention Anchors

**Decision triggers**

- "Which costs are fixed?" and only published reports: compare changes across periods.
- Profit up sharply while operating cash falls: inspect working capital, especially inventory.
- A new footnote on capitalizing, estimates or capacity: restate before estimating.

**Invariants**

- $v=\Delta\text{Cost}/\Delta\text{Revenue}$, then $F=\text{Cost}-vR$.
- The result is an **estimate** that holds only if the same cost rule applied in both years.
- Always state what would mislead: **price, mix, steps**, then one-offs, inventory and accounting choices.

**Error traps**

- Reading COGS as entirely variable, or operating expenses as entirely fixed.
- Treating a perfect two-point fit as proof.
- Equating profit with cash, growth with healthy economics, or compliance with a clean picture.

## Operating Leverage

## Operating Leverage

### Advance Organizer

You can already split costs into **variable** (rise with each unit sold) and **fixed** (stay put within a volume range). **Contribution margin** is sales minus variable costs, and **break-even** is the sales level where contribution only just covers fixed costs. You can also estimate these from two periods of published statements.

This unit answers the next question: **if sales move by some percentage, how far will profit move?** That explains the earlier puzzle of sales down 10% and profit down 60%. It also gives you a test for reported profit that "should not" look as good as it does. The next unit applies this to different kinds of business.

Throughout, amounts are in thousands of dollars unless marked per unit, taxes are ignored, and "profit" means **operating profit**.

> [!question] Entry Prediction  
> Two companies each have sales of $1,000 and operating profit of $100 today.
>
> - **Kestrel Software** has variable costs of 20% of sales and fixed costs of $700.
> - **Harbor Goods**, a shop, has variable costs of 70% of sales and fixed costs of $200.
>
> Each sells 10% more units at the same prices. By what percentage does each profit rise? What if each sells 10% fewer?

> [!check]- Answer & Why  
> Kestrel's profit moves **80%** up or down. Harbor's moves **30%**. Equal profit today does not mean equal sensitivity, because the two profits are built from different amounts of contribution and fixed cost. If you answered 10% for both, you assumed profit moves in proportion to sales. The worked example below shows why it does not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what one sale does

| Per unit | Kestrel (one software licence) | Harbor (one kitchen item) |
| --- | --- | --- |
| Price | $100 | $20 |
| Variable cost | $20 (server use, support) | $14 (wholesale cost) |
| Contribution | $80 | $6 |
| Units sold | 10,000 | 50,000 |
| Fixed costs per period | $700,000 (developers, office) | $200,000 (rent, core staff) |

Each extra Kestrel sales dollar leaves 80 cents after variable cost. Each extra Harbor sales dollar leaves only 30 cents.

#### Worked example: rebuild the profit at each sales level

1. **Change sales.** More or fewer units are sold at the same price.
2. **Change variable costs by the same percentage.** Each unit carries its own cost.
3. **Subtract to get contribution.** It therefore moves by that same percentage.
4. **Subtract the unchanged fixed costs.** This is the step that breaks proportionality.
5. **Compare the new profit with the old profit of 100.**

| Kestrel | Sales −20% | Sales −10% | Today | Sales +10% |
| --- | --- | --- | --- | --- |
| Sales | 800 | 900 | 1,000 | 1,100 |
| Variable costs | 160 | 180 | 200 | 220 |
| Contribution | 640 | 720 | 800 | 880 |
| Fixed costs | 700 | 700 | 700 | 700 |
| **Operating profit** | **(60)** | **20** | **100** | **180** |
| Profit change | −160% | −80% | — | +80% |

| Harbor | Sales −20% | Sales −10% | Today | Sales +10% |
| --- | --- | --- | --- | --- |
| Sales | 800 | 900 | 1,000 | 1,100 |
| Variable costs | 560 | 630 | 700 | 770 |
| Contribution | 240 | 270 | 300 | 330 |
| Fixed costs | 200 | 200 | 200 | 200 |
| **Operating profit** | **40** | **70** | **100** | **130** |
| Profit change | −60% | −30% | — | +30% |

This magnifying effect of fixed operating costs is called **operating leverage**. A lever is a rigid bar that turns on a fixed point, and it can turn a small movement into a large one.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Two levers hinged on the left. Equal small hand movements produce a modest swing at the tip of the low fixed cost lever and a much larger swing, up and down, at the tip of the high fixed cost lever.](Attachments/ch05_it04_v1.jpg)
*Same sales push, different profit swing: a hinge closer to the hand magnifies both rises and falls.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

**How the picture maps:** the hand's **sales push** is the percentage change in sales. The tip's **profit swing** is the percentage change in profit. Higher fixed costs, with today's sales and profit held equal, act like a **hinge** closer to the hand.

**Where it breaks:** a real lever magnifies by the same amount wherever it sits. A company's magnification changes as soon as its sales level changes. A lever also has no break-even point where profit turns into loss.

#### Representational: the exact profit lines

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" role="img" aria-label="Operating profit against sales for Kestrel and Harbor">  
 <title>Profit versus sales for two firms (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="440" fill="`#ffffff`" />  
 <text x="320" y="22" font-size="14" text-anchor="middle" fill="`#111111`">Operating profit vs. sales, thousands (svg_diagram)</text>  
 <line x1="80" y1="40" x2="80" y2="350" stroke="`#555555`" />  
 <line x1="80" y1="209.1" x2="600" y2="209.1" stroke="`#555555`" />  
 <text x="72" y="100" font-size="11" text-anchor="end" fill="`#111111`">200</text>  
 <text x="72" y="157" font-size="11" text-anchor="end" fill="`#111111`">100</text>  
 <text x="72" y="213" font-size="11" text-anchor="end" fill="`#111111`">0</text>  
 <text x="72" y="326" font-size="11" text-anchor="end" fill="`#111111`">(200)</text>  
 <line x1="80" y1="333.1" x2="600" y2="62.5" stroke="`#1f5fbf`" stroke-width="3" />  
 <line x1="80" y1="220.4" x2="600" y2="118.9" stroke="`#b35900`" stroke-width="3" stroke-dasharray="8 5" />  
 <circle cx="426.7" cy="152.7" r="5" fill="`#111111`" />  
 <text x="420" y="138" font-size="12" text-anchor="end" fill="`#111111`">Today: sales 1,000, profit 100</text>  
 <text x="595" y="54" font-size="12" text-anchor="end" fill="`#1f5fbf`">Kestrel (steep)</text>  
 <text x="595" y="108" font-size="12" text-anchor="end" fill="`#b35900`">Harbor (flat, dashed)</text>  
 <circle cx="318.3" cy="209.1" r="4" fill="`#1f5fbf`" />  
 <circle cx="137.8" cy="209.1" r="4" fill="`#b35900`" />  
 <line x1="318.3" y1="209.1" x2="318.3" y2="385" stroke="`#1f5fbf`" stroke-dasharray="3 4" />  
 <line x1="137.8" y1="209.1" x2="137.8" y2="415" stroke="`#b35900`" stroke-dasharray="3 4" />  
 <line x1="426.7" y1="152.7" x2="426.7" y2="415" stroke="`#777777`" stroke-dasharray="3 4" />  
 <text x="80" y="364" font-size="11" text-anchor="middle" fill="`#111111`">600</text>  
 <text x="253" y="364" font-size="11" text-anchor="middle" fill="`#111111`">800</text>  
 <text x="427" y="364" font-size="11" text-anchor="middle" fill="`#111111`">1,000</text>  
 <text x="600" y="364" font-size="11" text-anchor="middle" fill="`#111111`">1,200</text>  
 <line x1="318.3" y1="385" x2="426.7" y2="385" stroke="`#1f5fbf`" stroke-width="3" />  
 <text x="434" y="389" font-size="11" fill="`#1f5fbf`">Kestrel room to fall: 125</text>  
 <line x1="137.8" y1="415" x2="426.7" y2="415" stroke="`#b35900`" stroke-width="3" />  
 <text x="434" y="419" font-size="11" fill="`#b35900`">Harbor room to fall: 333</text>  
</svg>

Kestrel's steeper line gains more to the right of today and loses more to the left. It also reaches zero sooner: at sales of 875, against about 667 for Harbor.

#### Abstract: the invariant rule

Let $S$ be sales, $m$ the contribution margin ratio, $F$ fixed costs, and $g$ the change in unit sales written as a decimal.

$$
\text{Old profit: } P = mS - F
$$

$$
\text{New profit: } P_{new} = mS(1+g) - F
$$

Subtract the old from the new. $F$ cancels, leaving a money change of $mSg$. Divide by the old profit:

$$
\frac{\Delta P}{P} = g \times \frac{mS}{P}
$$

The multiplier is the **degree of operating leverage (DOL)**:

$$
\text{DOL} = \frac{\text{Contribution}}{\text{Operating profit}}
$$

So **% change in profit = DOL × % change in sales**. Kestrel's DOL is $800/100 = 8$, and Harbor's is $300/100 = 3$.

#### The second gauge: room before loss

**Margin of safety** is how far sales can fall from today before operating profit reaches zero. It is usually stated as a share of today's sales:

$$
\text{Margin of safety} = \frac{S - S_{\text{break-even}}}{S}
$$

Since $S_{\text{break-even}} = F/m$, this becomes $(mS - F)/mS$, which is profit over contribution. When profit is positive:

$$
\text{Margin of safety} = \frac{1}{\text{DOL}}
$$

Kestrel's margin is $1/8 = 12.5\%$. Harbor's is $1/3 = 33.3\%$.

#### Faded example: start from published figures

A company publishes these two years. Assume only unit volume changed; prices, unit costs and fixed costs held steady.

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 2,000 | 2,200 |
| Total operating costs | 1,800 | 1,880 |
| Operating profit | 200 | 320 |

- **Step 1, done for you.** Costs rose 80 while sales rose 200. Only variable costs moved, so they are 40% of sales and $m = 0.60$.
- **Step 2, done for you.** Year 1 fixed costs are $1{,}800 - 0.40 \times 2{,}000 = 1{,}000$.

> [!question] Your steps  
> For Year 1, find (3) DOL, (4) the margin of safety, and (5) the profit if sales had instead fallen 10%.

> [!check]- Answer & Why  
> 3. Contribution is $0.60 \times 2{,}000 = 1{,}200$, so DOL $= 1{,}200/200 = 6$.  
> 4. Margin of safety $= 1/6 \approx 16.7\%$. Break-even sales are about 1,667.  
> 5. Profit changes by $6 \times (-10\%) = -60\%$, giving **80**. Direct check: $0.60 \times 1{,}800 - 1{,}000 = 80$.
>
> This is "sales down 10%, profit down 60%". The fall does not require any new mistake by management. An unchanged fixed cost base is enough to produce it.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart LR
  A["Kestrel unit volume rises 10%"] --> B["Sales rise 10%"]
  A --> C["Variable costs rise 10%"]
  B --> D["Contribution rises 10%: 800 to 880"]
  C --> D
  D --> E["All of the extra 80 reaches profit"]
  F["Fixed costs stay at 700"] --> E
  E --> G["80 on a base of 100: profit up 80%"]
```

The whole mechanism is **an undiluted money change measured against a smaller base**. Contribution of 800 gains 80, which is 10%. Profit gains the same 80, but its base is only 100.

#### Misconception 1: "Profit grows in proportion to revenue"

- **Predict:** sales up 10% means profit up 10%.
- **Refute:** Kestrel's profit rose 80% and Harbor's 30%.
- **Repair:** under our assumptions, *contribution* moves in proportion to sales. *Profit* does so only when fixed costs are zero, where DOL equals 1.

#### Misconception 2: "High operating leverage is always an advantage"

- **Predict:** Kestrel is the better business because its profit grows faster.
- **Refute:** with sales down 20%, Kestrel loses 60 while Harbor still earns 40.
- **Repair:** leverage is a multiplier with no preferred direction. Judge it together with how likely sales are to fall and how much margin of safety exists.

#### Where the rule stops working

| Condition that changes | What goes wrong |
| --- | --- |
| **Sales level moves** | DOL must be recalculated. Kestrel's is 36 at sales of 900, 8 at 1,000 and about 4.9 at 1,100. |
| **A step cost is triggered** | If Kestrel grows 30% and must add a support team costing 100, profit is 240, not the predicted 340. |
| **Price changes instead of volume** | Variable costs do not rise with price. A 10% price rise takes *both* firms from 100 to 200, if unit sales hold. |
| **Profit is zero or negative** | DOL is undefined or misleading. Work with money amounts instead. |

Published statements do not label costs as fixed or variable. Cost of goods sold is a label for function, not behavior, so any DOL you calculate from outside is an **estimate**.

#### Profit swing is not cash swing

Suppose Harbor's receivables plus inventory, minus payables, stay at 25% of sales. When sales rise by 100, another 25 of cash gets tied up. Profit rises by 30, but operating cash flow rises only from 100 to 105, assuming no other changes. A 30% profit gain becomes a 5% cash gain.

#### Forensic red flag: the leverage that went missing

A year later, Kestrel's unit sales have fallen 10% from today's level. You expect profit of 20. It reports **70**, in statements prepared under GAAP. Kestrel's fixed 700 consists of 600 of cash costs and 100 of depreciation.

|  | Today | Expected after fall | Reported |
| --- | --- | --- | --- |
| Sales | 900 + 100 = 1,000 | 900 | 900 |
| Variable costs | 200 | 180 | 180 |
| Cash fixed costs | 600 | 600 | 600 |
| Depreciation | 100 | 100 | **50** |
| Operating profit | 100 | 20 | **70** |
| Depreciation added back | 100 | 100 | 50 |
| **Operating cash flow before working capital** | **200** | **120** | **120** |

The notes reveal that management lengthened the equipment's estimated useful life. Follow the three statements:

- **Income statement:** less depreciation raises profit by 50.
- **Balance sheet:** equipment carries a value 50 higher than it otherwise would, and retained earnings are 50 higher.
- **Cash-flow statement:** profit is 50 higher and the add-back is 50 lower, so cash is unchanged.

The belief that **following GAAP rules out earnings manipulation** fails here. Useful life is an estimate, so a change can be permitted and still make a weak year look much stronger. The gap does not prove bad intent: the equipment may really last longer. It tells you what to investigate and to remove the 50 when comparing years.

### Contrasting Cases

| Case | Sales | Contribution | Fixed | Profit | DOL | Margin of safety | What it teaches |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kestrel today | 1,000 | 800 | 700 | 100 | 8 | 12.5% | High fixed costs, close to break-even |
| Harbor today | 1,000 | 300 | 200 | 100 | 3 | 33% | Less magnification |
| Harbor with higher rent | 1,000 | 300 | 270 | 30 | 10 | 10% | Modest fixed costs can still give high DOL |
| Kestrel at triple volume | 3,000 | 2,400 | 700 | 1,700 | 1.4 | 71% | Large fixed costs can give low DOL |

DOL is not a permanent trait of an industry or a measure of fixed cost alone. It depends on **how large fixed costs are relative to contribution right now**.

**Non-example: growth with negative contribution.** A firm sells a unit for $10 that carries $12 of variable cost, with fixed costs of $100.

|  | Before | After doubling |
| --- | --- | --- |
| Units | 100 | 200 |
| Sales | $1,000 | $2,000 |
| Variable costs | $1,200 | $2,400 |
| Fixed costs | $100 | $100 |
| Operating profit | ($300) | ($500) |

Revenue doubles and the loss grows. No volume reaches break-even while each sale loses $2. High revenue growth does **not** by itself show that unit economics work: price or variable cost has to change.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using a formula, explain why profit can move by a larger percentage than sales.

> [!check]- Answer & Why  
> Variable costs move with units, so contribution moves in step with sales. Fixed costs do not move, so the entire money change in contribution reaches profit. Profit is smaller than contribution when fixed costs exist, so the same money change is a larger percentage of profit.

> [!question] 2. Discrimination  
> Firm P has contribution of 900 and profit of 450. Firm Q has contribution of 200 and profit of 20. Sales volume falls 10% at both. Which loses more money, and which loses a larger share of its profit?

> [!check]- Answer & Why  
> **P loses more money:** 90, against 20 for Q. **Q loses a larger share:** its DOL is 10, so its profit falls 100%, while P's DOL is 2 and its profit falls 20%. P also has the larger fixed costs (450 against 180), yet the lower DOL. Fixed cost size alone does not settle sensitivity.

> [!question] 3. Novel transfer  
> A cinema chain has sales of 800, variable costs of 480 and fixed costs of 240, including 60 of depreciation.
>
> (a) Find DOL, margin of safety and expected profit after a 15% fall in ticket and snack volume.
>
> (b) Volume does fall 15%, but reported profit is 62. Depreciation is still 60. You find that 30 of routine repairs was recorded as new equipment. Ignore any depreciation on it. What happened to profit and to the cash-flow statement?

> [!check]- Answer & Why  
> (a) Contribution is 320 and profit is 80, so **DOL = 4** and **margin of safety = 25%**. Profit should fall $4 \times 15\% = 60\%$, to **32**.
>
> (b) Recording the repairs as equipment (capital expenditure) removes 30 of expense, lifting profit from 32 to 62. On the cash-flow statement, the 30 payment moves from operating to investing. Operating cash flow looks 30 better, investing cash flow shows 30 more outflow, and total cash is unchanged. Routine repairs normally belong in expense, so this is a serious red flag. Rising operating cash flow would not clear the profit of suspicion.

> [!question] 4. Spiral link: percentage bases  
> Kestrel's sales volume falls 10% from today, then rises 10% from that lower level. Does profit return to 100?

> [!check]- Answer & Why  
> **No.** Sales go from 1,000 to 900, then to 990, not 1,000, because the second 10% applies to a smaller base. Profit goes from 100 to 20, then to **92**. At sales of 900, DOL is $720/20 = 36$, so the 10% recovery lifts profit by 360%. A very large percentage gain from a tiny base can still leave you below where you started.

### Retention Anchors

**Primitives**

- **Operating leverage:** fixed operating costs make profit move by a larger percentage than sales.
- **DOL** = contribution ÷ operating profit, measured at one sales level.
- **Margin of safety** = percentage sales can fall before break-even = 1 ÷ DOL, when profit is positive.

**Causal edges**

- Volume changes → contribution changes proportionally → fixed costs stay → the whole money change reaches profit.
- Closer to break-even → smaller profit base → higher DOL and less margin of safety.
- Reported profit far from the leverage prediction → check price, cost behavior, estimates and what was recorded as an asset.

**Refuted beliefs**

- Profit does not generally grow in proportion to revenue.
- High operating leverage magnifies losses as well as gains.
- Revenue growth cannot repair negative contribution by volume alone.
- A profit change is not the same as a cash change.
- GAAP compliance does not remove management judgment from profit.

## Business-Model Fingerprints: Grocer, Software, Airline

## Business-Model Fingerprints: Grocer, Software, Airline

### Advance Organizer

**Where you are:** Chapter 5 of 9, Cost Structure, Operating Leverage, and Survival (unit 32 of 53).

**Prerequisite refreshers:**

- **Operating leverage:** when some costs are fixed, operating profit changes by a larger percentage than revenue does.
- **Income statement:** the period's scorecard, running from revenue, through costs, down to profit.

**Connections backward:** you will reuse *percent of a base* and *percentage change*, and the method of estimating cost behavior from two periods of published statements.

**Problem solved:** companies differ in size, so their dollar amounts are hard to compare. This unit turns each statement into a shape, then uses that shape, the balance sheet, and the cash flows to work out what kind of business produced it.

> [!question] Entry Prediction  
> **Gross margin** is gross profit as a share of revenue. Company X keeps 80 cents of gross profit from each sales dollar. Company Y keeps 25 cents.
>
> 1. Which keeps more **operating** profit from each sales dollar?
> 2. Is Company Y a bad business?
>
> Write down your answers and the reason for each.

> [!check]- Answer & Why  
> Neither question can be answered from gross margin alone.
>
> 1. Operating profit is what remains after operating expenses too. A company with 80 cents of gross profit and 90 cents of operating expenses per sales dollar loses money.
> 2. A small share of each sale can still work if sales are large, little money is tied up, and cash arrives before bills are due. A thin margin does leave less room for error.

### Concrete-to-Abstract Model

#### Grounded case: same profit, different businesses

All amounts are in millions of dollars. Both companies are fictional.

| Line | Company X | Company Y |
| --- | --- | --- |
| Revenue | 1,460 | 7,300 |
| Cost of revenue (cost of goods sold) | 292 | 5,475 |
| Gross profit | 1,168 | 1,825 |
| Operating expenses | 949 | 1,606 |
| **Operating profit** | **219** | **219** |

The operating profits are identical. Now divide every line by that company's own revenue.

| Line | Company X | Company Y |
| --- | --- | --- |
| Revenue | 100% | 100% |
| Cost of revenue | 20% | 75% |
| Gross profit | 80% | 25% |
| Operating expenses | 65% | 22% |
| **Operating profit (operating margin)** | **15%** | **3%** |

X keeps 15 cents of each sales dollar as operating profit. Y keeps 3 cents and needs five times the revenue to earn the same amount.

#### The first new tool: the common-size income statement

A **common-size income statement** restates every line as a percentage of revenue for the same period.

$$
\text{line share}=\frac{\text{line amount}}{\text{revenue}}\times 100\%
$$

**Invariant:** revenue is always 100%, and the subtotals still subtract correctly. For Y, $100-75-22=3$.

**Boundary:** the common-size statement shows where each sales dollar went. It does **not** show which costs are fixed. Statement lines are labeled by function (what the cost was for), so you must infer behavior (what the cost does when sales change).

#### Structural model

```mermaid
flowchart TD
    A["What the business does"] --> B["What drives each cost"]
    A --> C["When customers pay and suppliers are paid"]
    A --> D["How much equipment is needed"]
    B --> E["Common-size shape"]
    B --> F["Profit kept from added revenue"]
    C --> G["Balance sheet traces"]
    D --> H["Depreciation and capital expenditure"]
    E --> I["Matched business model"]
    F --> I
    G --> I
    H --> I
```

No single clue identifies a business. A match is convincing when the four clues agree.

#### The second new tool: incremental margin

**Incremental margin** is the share of *added* revenue that became *added* operating profit.

$$
\text{incremental margin}=\frac{\text{change in operating profit}}{\text{change in revenue}}
$$

Suppose revenue rises by 100 and operating profit rises by 40. The incremental margin is 40%, whatever the old operating margin was.

- **Operating margin** describes the average sales dollar.
- **Incremental margin** describes the change between two periods.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: match three anonymized companies

The three companies are a grocer, a software company, and an airline. The software company sells access to its program for a period, often paid in advance.

##### Step 1: Put all three on a common size

Company Z lists its expenses by type and shows no gross profit line, so here is its statement in full.

| Company Z line | $ millions | Share of revenue |
| --- | --- | --- |
| Revenue | 3,650 | 100% |
| Wages | 1,095 | 30% |
| Fuel | 876 | 24% |
| Equipment rent and maintenance | 438 | 12% |
| Depreciation | 365 | 10% |
| Other operating expenses | 584 | 16% |
| **Operating profit** | **292** | **8%** |

Company X's operating expenses split into research and development (20%), sales and marketing (35%), and general administration (10%). Company Y's split into wages, rent, and other running costs (20%) and depreciation (2%).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 225" role="img" aria-label="Common-size bars for companies X, Y and Z (svg_diagram)" style="width:100%;max-width:740px;font-family:sans-serif">  
<title>Common-size bars for companies X, Y and Z (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="225" fill="`#ffffff`" />  
<text x="20" y="22" font-size="14" font-weight="bold" fill="`#111111`">Where each sales dollar goes (svg_diagram)</text>  
<g font-size="13" fill="`#111111`">  
<text x="20" y="60">Company X</text>  
<rect x="110" y="40" width="116" height="30" fill="`#9ecae1`" />  
<rect x="226" y="40" width="377" height="30" fill="`#fdd0a2`" />  
<rect x="603" y="40" width="87" height="30" fill="`#74c476`" />  
<text x="168" y="60" text-anchor="middle">20%</text>  
<text x="414" y="60" text-anchor="middle">65%</text>  
<text x="646" y="60" text-anchor="middle">15%</text>  
<text x="20" y="105">Company Y</text>  
<rect x="110" y="85" width="435" height="30" fill="`#9ecae1`" />  
<rect x="545" y="85" width="116" height="30" fill="`#fdd0a2`" />  
<rect x="661" y="85" width="11.6" height="30" fill="`#bcbddc`" />  
<rect x="672.6" y="85" width="17.4" height="30" fill="`#74c476`" />  
<text x="327" y="105" text-anchor="middle">75%</text>  
<text x="603" y="105" text-anchor="middle">20%</text>  
<text x="696" y="105">3%</text>  
<text x="20" y="150">Company Z</text>  
<rect x="110" y="130" width="475.6" height="30" fill="`#fdd0a2`" />  
<rect x="585.6" y="130" width="58" height="30" fill="`#bcbddc`" />  
<rect x="643.6" y="130" width="46.4" height="30" fill="`#74c476`" />  
<text x="348" y="150" text-anchor="middle">82%</text>  
<text x="615" y="150" text-anchor="middle">10%</text>  
<text x="667" y="150" text-anchor="middle">8%</text>  
<rect x="110" y="190" width="14" height="14" fill="`#9ecae1`" />  
<text x="130" y="202">Cost of revenue</text>  
<rect x="265" y="190" width="14" height="14" fill="`#fdd0a2`" />  
<text x="285" y="202">Running costs</text>  
<rect x="405" y="190" width="14" height="14" fill="`#bcbddc`" />  
<text x="425" y="202">Depreciation shown</text>  
<rect x="575" y="190" width="14" height="14" fill="`#74c476`" />  
<text x="595" y="202">Operating profit</text>  
</g>  
</svg>

##### Step 2: Read the balance sheet traces

These are year-end balances in millions of dollars. Deferred revenue is money collected for service not yet provided.

| Balance | X | Y | Z |
| --- | --- | --- | --- |
| Accounts receivable | 240 | 60 | 100 |
| Inventory | 0 | 450 | 73 |
| Accounts payable | 40 | 675 | 220 |
| Deferred revenue | 584 | 0 | 730 |
| Property and equipment, after depreciation | 146 | 1,825 | 4,380 |

Company Y collects in 3 days (days sales outstanding), holds goods for 30 days (days inventory outstanding), and pays suppliers in 45 days (days payable outstanding).

$$
\text{cash conversion cycle}=3+30-45=-12\text{ days}
$$

*Why it matters:* Y receives customers' cash about 12 days **before** it pays for the goods.

##### Step 3: Match, and justify from cost behavior

| Company | Match | Cost behavior | Supporting traces | What would weaken the match |
| --- | --- | --- | --- | --- |
| Y | **Grocer** | Goods cost is mostly variable: each extra sale requires buying the item. Rent and much of staffing are fixed or step costs. | 75% goods cost, fast collection, stocked shelves | Long collection times or no inventory |
| X | **Software** | One more user adds little cost. Development spending does not rise automatically with each sale. | 20% cost of revenue, no inventory, large advance payments | Heavy inventory or high goods cost |
| Z | **Airline** | Once flights are scheduled, aircraft, crew, and most fuel are spent whether seats are full or empty. | Equipment is 120% of revenue; tickets are paid before travel | Little equipment or no advance payments |

A subtle point about Z: fuel **varies with flights flown**, but it changes very little when one more passenger boards a scheduled flight. "Fixed" or "variable" depends on what is changing.

##### Step 4: Test the match with a second year

|  | X: Software | Y: Grocer | Z: Airline |
| --- | --- | --- | --- |
| Revenue, year 1 → 2 | 1,460 → 1,752 | 7,300 → 8,030 | 3,650 → 4,015 |
| Operating profit, year 1 → 2 | 219 → 365 | 219 → 292 | 292 → 511 |
| Added revenue | 292 | 730 | 365 |
| Added operating profit | 146 | 73 | 219 |
| **Incremental margin** | **50%** | **10%** | **60%** |

The reasons behind each result:

- **Airline:** added passengers filled capacity that was largely already paid for, so 60 cents of each added dollar became operating profit.
- **Grocer:** each added dollar first had to buy more goods. Some running costs also stepped up.
- **Software:** 50% is below the 80% gross margin, so operating expenses grew along with sales.

##### Step 5: Connect to operating leverage

For a two-year comparison, degree of operating leverage (DOL) can be rewritten as:

$$
\text{DOL}=\frac{\text{incremental margin}}{\text{starting operating margin}}
$$

|  | Software | Grocer | Airline |
| --- | --- | --- | --- |
| DOL | $50/15=3.3$ | $10/3=3.3$ | $60/8=7.5$ |

The grocer and the software company have the same DOL for different reasons. The grocer has a small profit base; the software company keeps more of each added dollar.

Now run the airline backward. Assume costs behave the same way on the way down, and revenue falls 15% from year 1, which is 547.5.

$$
\text{operating profit}=292-0.60\times547.5=-36.5
$$

A 15% fall in sales turns an 8% margin into a loss.

##### Step 6: Follow profit into cash

Year 2 figures, in millions of dollars, using the indirect method. Parentheses mean cash used.

|  | Software | Grocer | Airline |
| --- | --- | --- | --- |
| Net profit | 292 | 234 | 409 |
| Add depreciation | 40 | 160 | 365 |
| Receivables increase | (48) | (6) | (10) |
| Inventory increase | 0 | (45) | (7) |
| Payables increase | 8 | 68 | 22 |
| Deferred revenue increase | 117 | 0 | 73 |
| **Operating cash flow** | **409** | **411** | **852** |
| Capital expenditure | (70) | (220) | (720) |
| **Free cash flow** | **339** | **191** | **132** |

The airline reports the most profit and the least free cash flow, because it spends heavily on equipment. The three-statement chain is:

- Net profit starts the cash flow statement and also increases retained earnings.
- Changes in balance sheet accounts explain why cash differs from profit.
- Capital expenditure raises equipment on the balance sheet; depreciation later lowers it and appears as an expense.

#### Faded practice: the fast grower

Company W says its 75% gross margin and rapid growth prove that its economics work.

| Line, $ millions | Year 1 | Year 1 share | Year 2 | Year 2 share |
| --- | --- | --- | --- | --- |
| Revenue | 800 | 100% | 1,280 | 100% |
| Cost of revenue | 200 | 25% | 320 | ? |
| Gross profit | 600 | 75% | 960 | ? |
| Operating expenses | 760 | 95% | 1,280 | ? |
| Operating profit | (160) | (20%) | (320) | ? |

> [!question] Complete the diagnosis  
> Fill in the year 2 shares, calculate the incremental margin, and judge the company's claim.

> [!check]- Answer & Why  
> Year 2 shares are 25%, 75%, 100%, and (25%).
>
> $$
> \text{incremental margin}=\frac{-320-(-160)}{1280-800}=\frac{-160}{480}\approx-33\%
> $$
>
> Each added sales dollar came with about 33 cents **more** operating loss. Revenue grew 60%, but operating expenses grew about 68%.
>
> The gross margin held steady, yet operating expenses consumed all of revenue. Growth so far has not shown that the economics work. It could improve if some spending is temporary and stops rising, but that needs evidence from later periods.
>
> DOL is not useful here because the starting operating profit is negative.

#### Misconception repair

##### "A thin margin means a bad business."

The grocer's 3% margin comes with a negative cash conversion cycle. It also earns $219/1825=12\%$ in operating profit per dollar of property and equipment, against $292/4380\approx6.7\%$ for the airline.

The risk is real, though. If goods cost rose from 75% to 76% of revenue with nothing else changing, the grocer would lose 73 of its 219 operating profit, one third of the total. Judge a thin margin together with sales volume, money tied up, cash timing, and stability.

##### "A high gross margin guarantees operating profit."

Company W keeps 75 cents of gross profit and still loses money. Gross profit must cover operating expenses before any operating profit exists.

##### "Net profit is the cash the business generated."

Step 6 shows otherwise. Customer prepayments, unpaid supplier bills, inventory, depreciation, and capital expenditure all separate profit from cash.

##### "Following accounting standards means profit cannot be shaped."

GAAP and IFRS require estimates, and estimates involve judgment.

Suppose the airline's aircraft cost 7,300, were expected to last 20 years with no value at the end, and are 8 years old. Annual depreciation is 365, and 4,380 of cost remains undepreciated. Management now says 15 years remain instead of 12.

|  | Before | After |
| --- | --- | --- |
| Annual depreciation | $4380/12=365$ | $4380/15=292$ |
| Operating profit | 292 | 365 |
| Operating margin | 8% | 10% |

Operating profit rises 25%, while no extra ticket is sold and this change moves no cash.

The change can be fully legitimate if evidence shows the aircraft will last longer. It is a **red flag** worth investigating if it arrives just in time to meet a profit target, lacks an operating reason, or is out of line with similar companies. Read the notes to the statements for changes in estimates.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> An airline has an 8% operating margin but a 60% incremental margin. Explain how both can be true, and why this is dangerous when demand falls.

> [!check]- Answer & Why  
> The operating margin spreads all costs over all revenue. The incremental margin looks only at what changed.
>
> Flights already scheduled carry large costs that change little with one more passenger, so much of an added ticket becomes profit. The same structure works in reverse: a lost ticket removes revenue but removes little cost. Profit therefore falls quickly from a small base.

> [!question] Transfer: diagnose an unseen company  
> Company T describes itself as a software business that has "doubled its operating margin." All amounts are in millions of dollars.
>
| Item | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,460 | 1,825 |
| Cost of revenue | 292 | 365 |
| Research and development expense | 365 | 310 |
| Other operating expenses | 657 | 785 |
| Operating profit | 146 | 365 |
| Year-end accounts receivable | 240 | 550 |
| Year-end deferred revenue | 584 | 456 |
>
> In year 2, net profit is 292, depreciation is 60, equipment purchases are 73, and there are no other balance sheet changes apart from the item below. The company also paid 146 for development work and recorded it as an asset (**capitalized** it) instead of an expense. This is shown under investing cash flow, and none of it has been amortized yet. It did not do this in year 1.
>
> Diagnose the reported improvement, using common-size figures, incremental margin, and cash flow.

> [!check]- Answer & Why  
> **Reported picture**
>
| Share of revenue | Year 1 | Year 2 |
| --- | --- | --- |
| Cost of revenue | 20% | 20% |
| Research and development | 25% | 17% |
| Other operating expenses | 45% | 43% |
| Operating margin | 10% | 20% |
>
> Reported incremental margin is $(365-146)/365=60\%$.
>
> **Accounting effect:** total development spending is $310+146=456$, which is still 25% of revenue. Spending did not become leaner; part of it moved to the balance sheet. Treating it as an expense gives operating profit of $365-146=219$, a 12% margin, and an incremental margin of only $(219-146)/365=20\%$.
>
> **Receivables:** average daily sales went from 4 to 5, but days sales outstanding rose from 60 to 110. Revenue is being recorded much faster than cash is collected.
>
> **Deferred revenue:** it fell from 40% to 25% of revenue. Customers are paying less in advance.
>
> **Cash:**
>
> - Operating cash flow: $292+60-310-128=-86$
> - Free cash flow: $-86-73-146=-305$
>
> The company reports 292 of net profit while free cash flow is negative 305.
>
> **Verdict:** the improvement is poorly supported. Capitalizing development can be allowed under accounting standards when conditions are met, so this alone does not show wrongdoing. Combined with slower collection and fewer advance payments, it calls for checking the capitalization policy, the age of receivables, the bad-debt allowance, and the terms offered to customers.
>
> **Why free cash flow helps:** expensing or capitalizing the 146 changes operating cash flow, but free cash flow stays at negative 305 either way.

### Retention Anchors

**Core primitives**

- Common-size line = line amount ÷ revenue.
- Incremental margin = change in operating profit ÷ change in revenue.
- DOL (two-period) = incremental margin ÷ starting operating margin.

**Causal edges**

- What the business does → cost behavior → common-size shape and incremental margin.
- Payment timing → receivables, payables, deferred revenue → cash that differs from profit.
- Equipment needs → capital expenditure now, depreciation later.
- Large fixed costs + falling sales → profit drops faster than revenue.

**Typical fingerprints** [Inference: rough rules of thumb for illustration; real companies overlap]

| Model | Income statement | Balance sheet |
| --- | --- | --- |
| Grocer | High goods cost, thin operating margin | Inventory, large payables, few receivables |
| Software | Low cost of revenue, large development and selling expenses | No inventory to speak of, deferred revenue |
| Airline | Wages, fuel, depreciation | Heavy equipment, advance ticket money |

**Boundary conditions**

- Incremental margin mixes changes in volume, prices, sales mix, and costs. It is not a pure contribution margin ratio.
- It can mislead when revenue barely changes, when a step cost jumps, or when one-time items appear.
- Companies may place similar costs on different lines, which affects gross margin comparisons.
- A fingerprint identifies a likely model. It does not prove that the company is healthy or that its accounting is sound.

## Debt: The Second Lever

## Debt: The Second Lever

### Advance Organizer

**Where you are.** You have seen the first lever: fixed operating costs make operating profit swing harder than sales. Borrowed money adds a second lever below operating profit.

**What you bring:**

- **Operating leverage:** with fixed costs in place, a percentage change in sales causes a larger percentage change in operating profit.
- **Balance sheet claims:** lenders are owed set amounts, and owners keep what is left.
- **Financing and free cash flow:** repaying a loan is a financing outflow, and free cash flow is operating cash flow minus capital expenditure.

**The problem.** Harbor Home Goods, an invented retailer, reports a profit. Can it pay what it owes? All figures are in $ millions.

| Income statement, expected year |  |
| --- | --- |
| Sales | 100 |
| Variable costs (60% of sales) | (60) |
| Contribution margin | 40 |
| Fixed operating costs (includes depreciation of 3) | (32) |
| **Operating profit** | **8** |
| Interest | (4) |
| Tax at 25% | (1) |
| **Net profit** | **3** |

| Balance sheet today |  |  |  |
| --- | --- | --- | --- |
| Cash | 6 | Accounts payable | 12 |
| Inventory | 30 | Debt due within one year | 20 |
| Store equipment, net | 44 | Debt due in four years | 30 |
|  |  | Equity | 18 |
| **Total assets** | **80** | **Total liabilities and equity** | **80** |

The expected cash flow statement shows operating cash flow of 6 (net profit 3 plus depreciation 3) and capital expenditure of 2.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. If sales fall 10%, will operating profit still be larger than interest?
> 2. If sales do **not** fall, can Harbor repay the 20 from its own cash?

> [!check]- Answer & Why
>
> 1. **Only just equal.** Contribution margin falls to 36 and fixed costs stay at 32, so operating profit is 4. Interest is still 4.
> 2. **No.** Opening cash 6, plus operating cash flow 6, minus capital expenditure 2, gives 10. The repayment is 20. A profit of 3 does not produce the missing 10.

### Concrete-to-Abstract Model

#### 1. One loan, three statements

The **principal** is the borrowed amount still owed. **Interest** is the price paid for using it. They travel through the statements differently.

| Event | Income statement | Cash flow statement | Balance sheet |
| --- | --- | --- | --- |
| Borrow 50 | Nothing | Financing +50 | Cash +50, debt +50 |
| Incur and pay interest of 4 (before tax effects) | Expense of 4 | Outflow of 4 | Cash −4, equity −4 |
| Repay 20 | **Nothing** | Financing −20 | Cash −20, debt −20 |

Under US accounting standards (US GAAP), interest paid sits in operating cash flow. International standards (IFRS) have allowed a choice, and the newer IFRS 18, effective for periods starting in 2027, generally puts it in financing for non-financial companies. Check where a company shows it before comparing cash flows. This unit uses operating.

#### 2. Interest as a fixed charge

**Interest is a fixed charge:** it does not shrink when sales shrink. It depends on the amount borrowed and the rate. Harbor owes 50 at 8%, so it pays 4 in a good year or a bad one.

("Fixed" here means fixed with respect to sales. If a loan's rate resets with market rates, the charge can still change.)

| Sales | Contribution margin | Fixed operating costs | Operating profit | Interest | Profit before tax | Interest coverage |
| --- | --- | --- | --- | --- | --- | --- |
| 100 | 40 | 32 | 8 | 4 | 4 | 2.0 |
| 95 | 38 | 32 | 6 | 4 | 2 | 1.5 |
| 90 | 36 | 32 | 4 | 4 | 0 | 1.0 |
| 85 | 34 | 32 | 2 | 4 | (2) | 0.5 |

**Interest coverage** is the number of times operating profit could pay the interest:

$$
\text{Interest coverage}=\frac{\text{Operating profit}}{\text{Interest expense}}
$$

Watch the two levers multiply. A 5% sales fall cuts operating profit by 25% (from 8 to 6). It cuts profit before tax by 50% (from 4 to 2). Operating leverage did the first step, and interest did the second.

**Figure (svg_diagram): where operating profit stops covering interest**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Operating profit versus interest (svg_diagram)</title>  
<rect x="166.7" y="40" width="173.3" height="260" fill="`#d97706`" opacity="0.15" />  
<line x1="80" y1="300" x2="600" y2="300" stroke="currentColor" />  
<line x1="80" y1="40" x2="80" y2="300" stroke="currentColor" />  
<line x1="80" y1="256.7" x2="600" y2="256.7" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="80" y1="170" x2="600" y2="170" stroke="`#dc2626`" stroke-width="2.5" />  
<line x1="80" y1="300" x2="600" y2="40" stroke="`#2563eb`" stroke-width="3" />  
<circle cx="513.3" cy="83.3" r="5" fill="`#2563eb`" />  
<circle cx="340" cy="170" r="5" fill="`#dc2626`" />  
<circle cx="166.7" cy="256.7" r="5" fill="`#2563eb`" />  
<g fill="currentColor">  
<text x="80" y="28">Operating profit (blue), millions</text>  
<text x="596" y="162" text-anchor="end">Interest = 4 (red)</text>  
<text x="502" y="76" text-anchor="end">Today: sales 100, profit 8</text>  
<text x="352" y="192">Coverage 1.0 at sales 90</text>  
<text x="178" y="276">Operating break-even: 80</text>  
<text x="253" y="58" text-anchor="middle">Profit, but below interest</text>  
<text x="70" y="261" text-anchor="end">0</text>  
<text x="70" y="175" text-anchor="end">4</text>  
<text x="70" y="88" text-anchor="end">8</text>  
<text x="80" y="318" text-anchor="middle">75</text>  
<text x="166.7" y="318" text-anchor="middle">80</text>  
<text x="340" y="318" text-anchor="middle">90</text>  
<text x="513.3" y="318" text-anchor="middle">100</text>  
<text x="340" y="340" text-anchor="middle">Sales, millions</text>  
</g>  
</svg>

**The rule behind the picture.** For this test, add interest to fixed costs:

$$
\text{Sales at coverage }1.0=\frac{\text{Fixed operating costs}+\text{Interest}}{\text{Contribution margin ratio}}=\frac{32+4}{0.40}=90
$$

Without debt, Harbor's sales could fall 20% before operating profit reached zero. With debt, they can fall only 10% before profit before tax reaches zero.

#### 3. Debt maturity

**Debt maturity** is when the principal must be repaid. One company can have several dates. Harbor owes 20 within a year and 30 in four years.

Coverage cannot see these dates, because repayment is not an expense. You need a second test, run for each period in which debt falls due:

$$
\text{Opening cash}+\text{Free cash flow}\ \ge\ \text{Repayment due}
$$

This assumes no new borrowing, share sales, asset sales or dividends. Interest is already inside free cash flow here, so do not subtract it again.

```mermaid
flowchart TD
    A["Sales fall"] --> B["Operating profit falls faster"]
    B --> C{"Operating profit covers interest?"}
    I["Interest stays put"] --> C
    C -- "No" --> D["Gate 1 fails: interest must come from cash or new money"]
    B --> E["Free cash flow usually weakens"]
    E --> F{"Opening cash + free cash flow covers repayment?"}
    M["Maturity date arrives"] --> F
    F -- "No" --> G["Gate 2 fails: find new money or miss the payment"]
```

The gates can fail separately. Missing a promised payment is called **default**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor with a 10% sales fall

Assume the cost behaviour holds, and unsold goods raise inventory by 2.

**Step 1: Rebuild operating profit.** Sales are 90 and variable costs are 54, leaving 36. Subtract fixed costs of 32 to get 4.  
*Why:* only variable costs fall with sales.

**Step 2: Test coverage.** $4/4=1.0$. Profit before tax and net profit are both 0.  
*Why:* all operating profit now goes to the lender.

**Step 3: Move from profit to cash.**

| Cash line | Amount |
| --- | --- |
| Net profit | 0 |
| Add back depreciation | 3 |
| Inventory increase | (2) |
| **Operating cash flow** | **1** |
| Capital expenditure | (2) |
| **Free cash flow** | **(1)** |

*Why:* depreciation used no cash this year, while buying extra inventory did.

**Step 4: Test the maturity.** Cash available is $6+(-1)=5$. The repayment is 20, so the gap is **15**.  
*Why:* repayment uses cash and never appeared in net profit.

**Step 5: Check the balance sheet just before repayment.**

- Assets are cash 5, inventory 32 and equipment 43, for a total of 80.
- Liabilities of 62 plus equity of 18 also total 80.

Paying 20 out of 5 is impossible. Harbor must **refinance** (replace the old loan with a new one), raise money from owners, sell assets, or default. A lender looking at coverage of 1.0 has good reason to refuse or to charge more, which would raise the fixed charge again.

#### Faded practice: Pier Outfitters

Pier has sales of 200, variable costs of 70%, fixed operating costs of 44 (including depreciation of 5) and interest of 6. It has opening cash of 4 and owes 12 this year.

Sales then fall 10%. Accounts payable **rises** by 6, capital expenditure is 3, tax is 25%, and other working capital is unchanged.

**Given:** sales are 180, contribution margin is $180\times0.30=54$, and operating profit is $54-44=10$.

> [!question] Complete the diagnosis
>
> 1. Find interest coverage and net profit.
> 2. Find free cash flow and the cash left after repayment.
> 3. Remove the payables increase. Does your verdict change, and why should you check this?

> [!check]- Answer & Why
>
> 1. Coverage is $10/6\approx1.67$. Profit before tax is 4, tax is 1, and net profit is 3.
> 2. Operating cash flow is $3+5+6=14$. Free cash flow is $14-3=11$. Cash after repayment is $4+11-12=3$.
> 3. **Yes.** Without the 6, cash available is $4+5=9$, which is 3 short of the repayment. Lower sales would normally mean fewer purchases and lower payables. A rise suggests Pier may be paying suppliers late to repay the lender. Better negotiated terms could also explain it, so read the notes and check days payable outstanding.

#### Repairing two misconceptions

**"A profitable firm can always service its debt."** To *service* debt is to pay its interest and principal on time. Harbor expects net profit of 3 yet is 10 short of its repayment. Profit measures value earned minus value used up. It does not say that enough cash will exist on a given date.

**"Covering the interest means the debt is safe."** Harbor's expected coverage is 2.0. That ratio says nothing about the 20 falling due, and a 10% sales fall would take it to 1.0. No single coverage number is safe for every business.

#### Red flags the ratio can hide

| What you see | Why it matters | What to check |
| --- | --- | --- |
| Debt due soon exceeds cash plus likely free cash flow | Repayment depends on outside money or asset sales | Balance sheet and debt maturity notes |
| Payables rise while sales fall | Operating cash flow may be temporarily flattered | Days payable outstanding |
| Coverage improves but cash does not | An estimate may have raised operating profit | Changes in useful lives and allowances |
| Sales grow and coverage falls | Borrowed growth is not paying its way well | New interest against new operating profit |
| Year-end cash looks unusually high | A seasonal peak may hide a low point when payment is due | Balances at other dates |

Two examples show why the middle rows matter:

- **Following accounting rules does not rule out flattering choices.** If Harbor lengthens its equipment's useful life and depreciation falls from 3 to 2, operating profit becomes 9. Coverage rises from 2.0 to 2.25, but the change brings in no cash. Standards permit justified changes in estimates, so judge whether this one is justified.
- **Revenue growth does not prove the economics work.** Suppose borrowed money funds new stores, lifting sales from 100 to 120, operating profit from 8 to 9 and interest from 4 to 7. Sales grow 20%, while coverage falls to about 1.29.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> Borrowing changes none of Harbor's operating costs. Why does it still shrink the sales fall Harbor can absorb before losing money before tax?

> [!check]- Answer & Why  
> Interest is an extra charge that does not fall with sales. The contribution margin must now cover fixed operating costs **and** interest. That uses up part of the cushion, raising the sales needed from 80 to 90. Operating profit at any sales level is unchanged, but less of it, if any, is left for owners.

> [!question] 2. Stress a new company  
> Lumen Furniture has these figures:
>
> - Sales of 60, variable costs of 50%, and fixed operating costs of 24 (including depreciation of 2)
> - Interest of 2 a year, tax of 25%, and capital expenditure of 1 a year
> - Opening cash of 5, with no repayment in year 1 and 25 due at the end of year 2
> - No working capital changes
>
> Year 1 sales are 60. Year 2 sales fall to 54. A manager says, "We cover interest 3 times and owe nothing this year, so the debt is safe."
>
> Find year 2 coverage, the sales level at coverage 1.0, and any cash gap at maturity. Then judge the claim.

> [!check]- Answer & Why  
> **Year 1:** operating profit is $30-24=6$, so coverage is 3.0. Net profit is 3, free cash flow is $3+2-1=4$, and closing cash is 9.
>
> **Year 2:** operating profit is $27-24=3$, so coverage is 1.5. Net profit is 0.75 and free cash flow is $0.75+2-1=1.75$.
>
> **Coverage 1.0:** sales are $(24+2)/0.50=52$, about 13% below 60.
>
> **Maturity:** cash available is $9+1.75=10.75$. Against 25 due, the gap is **14.25**.
>
> **Verdict:** the claim is wrong. Gate 1 passes in both years, but Gate 2 fails in year 2. "Nothing due this year" only delays the test. Even with sales held at 60, cash available would be only $9+4=13$.

### Retention Anchors

**Core primitives**

- **Interest as a fixed charge:** it does not fall when sales fall.
- **Interest coverage:** operating profit divided by interest expense.
- **Debt maturity:** the date principal must be repaid.

**Causal edges**

- Sales fall → operating profit falls faster → coverage falls.
- Interest → profit before tax swings even harder than operating profit.
- Repayment → cash and debt both fall, with no expense recorded.
- Weak coverage → new borrowing may become harder or costlier.

**Boundary conditions**

- Coverage below 1.0 is a serious warning, but cash on hand may still pay the interest for a while.
- Coverage above 1.0 does not show that principal can be repaid.
- The sales formula holds only while the variable cost percentage, fixed costs and interest stay as assumed.
- Annual totals can hide a cash shortfall on a particular date within the year.

**The two questions to carry forward:** Does operating profit cover interest? Will there be cash when the principal falls due?

## Liquidity, Cash Burn, and Runway

## Liquidity, Cash Burn, and Runway

### Advance Organizer

**Goal:** work out how many months a company can keep paying its bills, then check how much of that answer depends on money that is already promised to someone else.

**Use this procedure when** a company is using up cash, has large payments due within a year, or holds money that customers paid in advance. All companies and figures here are invented for teaching.

**We need four earlier ideas first**, because runway is built from them:

| Earlier idea | One-sentence refresher |
| --- | --- |
| Free cash flow | Operating cash flow minus capital expenditure (spending on long-lived assets), with borrowing and share sales listed separately. |
| Debt | A loan brings interest and dated repayments that are owed whether business is good or bad. |
| Paid up front | Cash received before delivery is **deferred revenue**, a liability, until the company delivers. |
| Working capital swings | Rising receivables or inventory use cash, while rising payables or deferred revenue add cash. |

> [!question] Prerequisite check
>
> 1. Operating cash flow is (1.0) and capital expenditure is 0.5. What is free cash flow?
> 2. A customer pays $1,200 for 12 months of service. How much deferred revenue remains after 3 months?

> [!check]- Answer & Why
>
> 1. $-1.0 - 0.5 = -1.5$. Buying equipment uses cash on top of what operations used.
> 2. $900. Three months of service ($300) has been earned, and the other nine months are still owed.
>
> If either one was hard, revisit free cash flow or deferred revenue before going on.

#### Start with a person

You have $6,000 in your account. Each month you spend $1,500 more than you earn. It looks like you can last 4 months.

But $2,000 of that money belongs to friends, for a trip you are organizing. You also owe a $1,000 deposit next week. The money that is truly yours and free is $3,000, which lasts **2 months**.

| Term | Meaning | In the story |
| --- | --- | --- |
| **Liquid assets** | Cash, and things that become cash quickly with little loss of value | The $6,000 |
| **Near-term obligations** | What must be paid or delivered within 12 months | The deposit and the trip |
| **Cash burn** | Net cash used up per period, before new borrowing or share sales | $1,500 a month |
| **Runway** | How long the cash lasts if the stated assumptions hold | 4 months naive, 2 months adjusted |

For a company, liquid assets include cash, **cash equivalents** (very short-term, very safe investments that convert to a known amount of cash), other investments that can be sold quickly, and, less certainly, receivables. Inventory must first be sold and collected, so it is left out. Prepaid expenses will not normally turn back into cash.

The story stops working in one place: a company's burn can change when its sales change. We return to that under Boundary Conditions.

> [!question] Entry Prediction  
> Larkspur Software sells annual subscriptions, often paid in advance. This year its cash **rose** from 10.8 to 12.0 ($ millions), and its net loss was 2.4, or 0.2 a month.
>
> A colleague says: "Cash went up. Even without that, 12.0 ÷ 0.2 gives 60 months of runway."
>
> Predict whether the real figure is longer or shorter than 60 months, and name two things the colleague has not checked.

> [!check]- Answer & Why  
> It is much shorter.
>
> - **A loss is not burn.** The loss includes non-cash costs, and it leaves out working capital swings and capital expenditure.
> - **A rising balance can be borrowed.** You need to see *why* cash rose.
> - **Some cash may be customers' advance payments**, and some may be needed soon for loan repayments.

### Conceptual Why + Worked Example

#### The five steps and why each exists

```mermaid
flowchart TD
    A["1. Snapshot: liquid assets vs. obligations within 12 months"] --> B["2. Usable cash: remove cash that cannot be spent"]
    B --> C["3. Monthly burn from free cash flow"]
    C --> D{"Did a temporary or growing source hold burn down?"}
    D -- "Yes" --> E["Restate without that help"]
    D -- "No" --> F["4. Walk the months and subtract repayments when due"]
    E --> F
    F --> G["Base runway"]
    G --> H["5. Stress floor: also remove customer advances"]
```

1. **Snapshot.** This asks whether today's resources cover today's promises.
2. **Usable cash.** Cash locked up as a guarantee (**restricted cash**) cannot pay wages.
3. **Burn.** Use cash flows, because bills are paid with cash and not with profit.
4. **Timeline.** A repayment has a date, and you can run out on that date.
5. **Stress floor.** This shows how much of your answer rests on customers' money.

#### Larkspur's three statements ($ millions, Year 2)

| Income statement | Amount |
| --- | --- |
| Revenue (last year: 14.6) | 14.0 |
| Cost of goods sold | (4.0) |
| Operating expenses (includes depreciation 0.6 and stock-based pay 0.9) | (12.1) |
| **Operating loss** | **(2.1)** |
| Interest | (0.3) |
| **Net loss** | **(2.4)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash (none restricted) | 10.8 | 12.0 |
| Accounts receivable | 2.0 | 3.5 |
| Equipment, net | 2.0 | 1.8 |
| **Total assets** | **14.8** | **17.3** |
| Accounts payable | 0.8 | 0.8 |
| Accrued expenses | 0.5 | 0.5 |
| Deferred revenue | 7.5 | 5.5 |
| Loan | 0.0 | 6.0 |
| Equity | 6.0 | 4.5 |
| **Liabilities + equity** | **14.8** | **17.3** |

| Cash flow statement | Amount |
| --- | --- |
| Net loss | (2.4) |
| Add back depreciation and stock-based pay | 1.5 |
| Receivables increase | (1.5) |
| Deferred revenue decrease | (2.0) |
| **Operating cash flow** | **(4.4)** |
| Capital expenditure | (0.4) |
| New loan | 6.0 |
| **Change in cash** | **1.2** |

The statements link up. Cash moves from 10.8 to 12.0, and equity moves from 6.0 by the loss (2.4) and stock-based pay (+0.9) to 4.5.

Of the loan, 4.0 is due in month 6 of next year and 2.0 is due in three years.

#### Step 1: Snapshot

- Liquid assets: $12.0 + 3.5 = 15.5$
- Due in cash within 12 months: $0.8 + 0.5 + 4.0 = 5.3$
- Also owed as service (deferred revenue, assumed due within the year): $5.5$

Liquid assets are about 2.9 times the cash obligations, and still exceed them after adding the service owed (10.8 in total). **The snapshot looks safe.** It says nothing yet about how fast cash is leaving.

#### Steps 2 and 3: Usable cash and burn

Usable cash is 12.0, since none is restricted.

$$
\text{monthly burn} = \frac{-(\text{operating cash flow} - \text{capital expenditure})}{12} = \frac{-(-4.4-0.4)}{12} = 0.4
$$

The loss is 0.2 a month, but **burn is 0.4**. Here is the bridge for the year:

| From loss to burn | Amount |
| --- | --- |
| Accounting loss | 2.4 |
| Less non-cash costs | (1.5) |
| Plus cash not yet collected | 1.5 |
| Plus service delivered for money received earlier | 2.0 |
| Plus equipment bought | 0.4 |
| **Cash burn** | **4.8** |

Deferred revenue *fell*, which made burn worse. This unit's cautious rule is to keep that effect in the burn unless there is evidence the fall has stopped.

The naive runway is $12.0 / 0.4 = 30$ months.

#### Step 4: Walk the timeline

| Point in time | Calculation | Cash |
| --- | --- | --- |
| Today |  | 12.0 |
| Month 6, before repayment | $12.0 - 6 \times 0.4$ | 9.6 |
| Month 6, after repayment | $9.6 - 4.0$ | 5.6 |
| Cash reaches zero | $5.6 / 0.4 = 14$ more months | **month 20** |

**Base runway is 20 months.** The other 2.0 of the loan would still be owed after the money is gone.

#### Step 5: Stress floor

Of the 12.0 in the bank, 5.5 matches service customers have paid for and not yet received. Remove it: $12.0 - 5.5 = 6.5$. After 6 months of burn and the 4.0 repayment, 0.1 remains, so the floor is $6 + 0.1/0.4 = 6.25$ months.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 170" role="img" aria-label="Larkspur cash split (svg_diagram): 4.0 for loan repayment, 5.5 matching customer advances, 2.5 remaining">  
<title>Larkspur cash split (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="170" fill="`#ffffff`" />  
<text x="20" y="28" font-family="sans-serif" font-size="15" font-weight="bold" fill="`#111111`">Larkspur's 12.0M of cash (svg_diagram)</text>  
<rect x="20" y="48" width="187" height="54" fill="`#9b2c2c`" />  
<rect x="207" y="48" width="256" height="54" fill="`#8a5a00`" />  
<rect x="463" y="48" width="117" height="54" fill="`#1f6f43`" />  
<text x="113" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">4.0</text>  
<text x="335" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">5.5</text>  
<text x="521" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">2.5</text>  
<text x="113" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Loan due in month 6</text>  
<text x="335" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Matches customer advances</text>  
<text x="521" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Remaining</text>  
<text x="20" y="153" font-family="sans-serif" font-size="12" fill="`#111111`">The remaining 2.5 covers 6.25 months of burn at 0.4 a month.</text>  
</svg>

The floor is deliberately harsh. Delivering a service may cost much less than the price collected, and some delivery cost is already inside the burn. The floor is a test of dependence on advances, not a forecast.

**Diagnosis:** 60 months (colleague), then 30 (cash-based), then 20 (with debt), with a floor near 6. The cash increase came from the loan.

Two more warning signs deserve investigation. Receivables went from about 50 days of sales to about 91 while revenue fell. Operating profit is negative, so none is available to cover interest.

### Faded Example

Harbor & Pine sells kitchenware. Revenue grew from 18.0 to 30.0 (up about 67%), and it reports a **profit** of 0.6. Figures are in $ millions.

| Cash flow statement | Amount |
| --- | --- |
| Net profit | 0.6 |
| Depreciation | 0.8 |
| Inventory increase | (4.2) |
| Accounts payable increase | 2.4 |
| Gift card balance increase (customer advances) | 0.4 |
| **Operating cash flow** | **0.0** |
| Capital expenditure | (3.0) |
| New loan | 3.5 |
| **Change in cash (4.0 to 4.5)** | **0.5** |

| At year end | Amount |
| --- | --- |
| Cash (none restricted) | 4.5 |
| Inventory | 6.9 |
| Accounts payable | 4.2 |
| Gift card balance | 1.2 |
| Loan (1.5 due next month, the rest after the period analyzed) | 3.5 |

Supplier payment time rose from 60 to 84 days. At this year's purchasing pace (using cost of goods sold of 0.05 a day), 60 days would mean payables of 3.0.

> [!question] Fill the missing steps  
> **Step 1 (done for you):** liquid assets are 4.5. Cash obligations are $4.2 + 1.5 = 5.7$, plus 1.2 of goods owed to gift card holders. The snapshot does **not** cover them.
>
> **Steps 2–3:** monthly burn = ______ and naive runway = ______
>
> **Restate without the extra supplier delay:** cash = ______ and monthly burn = ______
>
> **Step 4:** base runway = ______
>
> **Step 5:** stress floor = ______

> [!check]- Answer & Why
>
> - **Burn:** $3.0 / 12 = 0.25$. **Naive runway:** $4.5 / 0.25 = 18$ months.
> - **Restated cash:** $4.5 - (4.2 - 3.0) = 3.3$. That extra 1.2 is in the bank only because suppliers have not been paid on the old schedule.
> - **Restated burn:** $(3.0 + 1.2) / 12 = 0.35$. Without the delay, the year would have used 1.2 more.
> - **Base runway:** month 1 leaves $3.3 - 0.35 - 1.5 = 1.45$. Then $1 + 1.45/0.35 \approx 5.1$ months.
> - **Stress floor:** starting cash is $3.3 - 1.2 = 2.1$. Month 1 leaves 0.25, so the floor is about 1.7 months.
>
> **What this shows:** a profitable, fast-growing company can have a short runway. Profit was 0.6 while free cash flow was (3.0). Inventory also went from 90 to 138 days, so ask whether some of it will be hard to sell.
>
> **About accounting rules:** following GAAP or IFRS does not stop a company from timing real payments to make year-end cash look larger. The payable can be recorded correctly while the balance still flatters. The statements show the delay, but they do not show why it happened.

### Boundary Conditions & Failure Modes

| When this happens | Why the simple formula fails | What to do |
| --- | --- | --- |
| Sales are seasonal or bills are lumpy | An average hides the low point | List cash month by month |
| Sales volume is changing | Burn changes too | Rebuild burn from contribution margin and fixed cash costs |
| Free cash flow is positive | There is no burn to divide by | Still test each dated payment |
| A credit line is agreed but unused | It may have conditions | Show runway with and without it |
| A loan "will surely be renewed" | Renewal is not cash yet | Assume repayment until renewal is signed |
| Interest paid appears under financing (possible under IFRS) | Free cash flow leaves it out | Add it to burn |
| The past year no longer resembles today | Old burn misleads | Use recent months, allowing for season |

**Growth does not prove the sales make money.** Suppose a snack-box company has monthly fixed cash costs of $300,000, with no other cash needs.

| Contribution margin per box | Burn at 50,000 boxes | Burn at 100,000 boxes |
| --- | --- | --- |
| ($2) | $400,000 | $500,000 |
| $2 | $200,000 | $100,000 |

With a negative margin, more sales bring the end closer. With a positive margin, growth can reduce burn, provided fixed costs stay put and working capital does not absorb the gain.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

Tallis Analytics sells software subscriptions paid in advance ($ millions).

| Income statement | Amount |
| --- | --- |
| Revenue | 10.0 |
| Cost of goods sold | (3.0) |
| Operating expenses (includes depreciation 0.4 and stock-based pay 1.0) | (12.8) |
| Interest | (0.2) |
| **Net loss** | **(6.0)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash (end figure includes 1.0 restricted; none at start) | 10.8 | 9.0 |
| Accounts receivable | 1.0 | 1.2 |
| Equipment, net | 1.0 | 0.8 |
| Accounts payable | 0.6 | 0.8 |
| Deferred revenue | 2.0 | 5.0 |
| Loan (all due next month) | 2.0 | 2.0 |
| Equity | 8.2 | 3.2 |

| Cash flow statement | Amount |
| --- | --- |
| Net loss | (6.0) |
| Depreciation and stock-based pay | 1.4 |
| Receivables increase | (0.2) |
| Payables increase | 0.2 |
| Deferred revenue increase | 3.0 |
| **Operating cash flow** | **(1.6)** |
| Capital expenditure | (0.2) |

> [!question] Diagnose Tallis  
> Find usable cash, the monthly loss, the monthly burn, the naive runway, the base runway if advances stop growing, and the stress floor. Then state a verdict in one sentence.

> [!check]- Answer & Why
>
> - **Usable cash:** $9.0 - 1.0 = 8.0$.
> - **Monthly loss:** 0.5. **Reported monthly burn:** $1.8/12 = 0.15$.
> - **Naive runway:** $8.0/0.15 \approx 53$ months.
> - **Burn with advances held flat:** $(1.8 + 3.0)/12 = 0.4$. The increase in prepayments was holding burn down.
> - **Base runway:** month 1 leaves $8.0 - 0.4 - 2.0 = 5.6$, so runway is $1 + 5.6/0.4 = 15$ months.
> - **Stress floor:** starting cash is $8.0 - 5.0 = 3.0$. Month 1 leaves 0.6, so the floor is $1 + 0.6/0.4 = 2.5$ months.
>
> **Verdict:** Tallis depends heavily on customers continuing to pay early, and 53 months badly overstates its safety.
>
> Here burn was *smaller* than the loss, while at Larkspur it was larger. A loss can miss in either direction.

#### Transfer: a new kind of business

A festival organizer has $7.0 million in cash on December 31, of which $6.0 million matches advance ticket sales. Last year it made a profit and had positive free cash flow. Its plan for next year:

- Fixed cash costs of $0.2 million each month
- Artist deposits of $2.0 million in April
- Remaining event costs of $4.0 million in July
- No further ticket money before the event, and no other cash flows

> [!question] Is it safe?  
> Find when cash runs short. Then decide whether full ticket refunds could be paid from cash if the event were cancelled at the end of April, with deposits not returned.

> [!check]- Answer & Why
>
| End of | Cash ($ millions) |
| --- | --- |
| March | $7.0 - 0.6 = 6.4$ |
| April | $6.4 - 0.2 - 2.0 = 4.2$ |
| June | $4.2 - 0.4 = 3.8$ |
| July | $3.8 - 0.2 - 4.0 = -0.4$ |
>
> The company is **short 0.4 in July**, despite a profitable year and a large December balance. That balance was measured just after customers paid and before the major costs.
>
> At the end of April it holds 4.2 against 6.0 of tickets, so it could not refund them all from cash. Whether refunds are legally owed depends on the ticket terms and applicable law.

### Retention Anchors

**Decision triggers**

- When you see a large cash balance, ask whose it is and when it must leave.
- When cash rises during a loss, look at financing and working capital.
- When customer advances or payable days change sharply, restate burn.

**Invariants**

- Runway is a conditional calculation, so state its assumptions with the number.
- Burn comes from cash flows, not from net profit or loss.
- Dated repayments belong on the timeline.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Plenty of cash, so no liquidity risk" | Check burn, due dates and advances. |
| "The accounting loss is the burn" | Bridge from loss to cash. |
| "We are profitable, so runway does not matter" | Growth and capital spending can still use up cash. |
| "Revenue is soaring, so the sales work" | Check contribution margin and the cash tied up by growth. |
| "The statements follow the rules, so cash is not flattered" | Check the timing of payments and collections. |

## Chapter 5 Synthesis: Cost Structure, Operating Leverage, and Survival

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    BM["Business model"] --> CB["Cost behavior: variable, fixed, step"]
    PS["Published statements"] -.->|"estimate from changes"| CB
    PV["Price and volume"] --> CM["Contribution margin"]
    CB -->|"variable cost"| CM
    CB -->|"fixed and step costs"| FC["Fixed operating costs"]
    CM --> OP["Operating profit"]
    FC --> OP
    CM --> BE["Break-even and target volume"]
    FC --> BE
    FC -->|"magnify swings"| OL["Operating leverage"]
    OL --> OP
    OP --> COV["Interest coverage"]
    INT["Interest: a fixed charge"] --> COV
    OP --> PBT["Profit before tax"]
    INT --> PBT
    INV["Production above sales"] -->|"holds fixed cost in inventory"| OP
    PBT -.->|"adjust for non-cash items"| CF["Cash flow"]
    WC["Inventory, receivables, payables, advances"] --> CF
    CAP["Capital spending and principal repayment"] --> CF
    CF --> RW["Runway and survival"]
    DUE["Due dates within the year"] --> RW
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Contribution margin ratio **B:** Gross margin | Predicting how profit responds to volume | Describing revenue left after cost of revenue | Gross margin can contain fixed costs and omit variable selling costs |
| **A:** Fixed cost **B:** Step cost | Volume stays inside the current range | Volume may cross a capacity limit | Break-even answer assumes capacity you do not have |
| **A:** Contribution margin ratio **B:** Incremental margin | You know how costs behave | You only have two periods of results | Reading price, mix, steps or one-offs as pure cost behavior |
| **A:** Operating leverage **B:** Debt (financial leverage) | Explaining swings in operating profit | Explaining further swings in profit before tax | Judging risk from operations while ignoring interest |
| **A:** Interest coverage **B:** Runway | Asking whether operating profit covers interest | Asking whether cash is there on each due date | "Coverage is above 1, so we can repay the loan" |
| **A:** Accounting loss **B:** Cash burn | Measuring performance under accrual accounting | Measuring how fast cash is leaving | Dividing cash by the accounting loss |
| **A:** Break-even profit **B:** Break-even cash | Revenue must cover expenses | Receipts must cover payments | Missing inventory, capital spending and principal |

### Interleaved Practice Set

> [!question] Problem 1: The price cut  
> A meal-kit company sells 8,000 kits a month at a price of 20. Variable cost is 12 per kit and fixed cost is 40,000.
>
> A manager proposes cutting the price by 10%. Above 10,000 kits, the company must lease more space for an extra 9,000 a month, and the lease stays for the year once signed.
>
> How many kits keep monthly profit unchanged? What happens to the margin of safety?

> [!check]- Answer & Why  
> **Today:** contribution per kit is 8, so profit is 8 × 8,000 − 40,000 = 24,000.
>
> **After the cut:** contribution per kit is 18 − 12 = 6.
>
> - Ignoring the step: (40,000 + 24,000) / 6 = 10,667 kits. This crosses 10,000, so the answer is not valid.
> - Including the step: (49,000 + 24,000) / 6 = **12,167 kits**, about 52% more volume.
>
> **Margin of safety** (1 ÷ DOL):
>
> - Today: DOL = 64,000 / 24,000 = 2.67, so the margin is 37.5%.
> - After: DOL = 73,002 / 24,002 = 3.04, so the margin is about 32.9%.
>
> The company must work much harder for the same profit and can absorb a smaller percentage fall in sales.

> [!question] Problem 2: Two annual reports and a loan  
> Amounts are in thousands.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 600 |
| Operating costs | 440 | 500 |
| Interest expense | 40 | 40 |
>
> Estimate the cost structure. Then find interest coverage if sales fall 20% from Year 2.

> [!check]- Answer & Why  
> **Cost behavior:** v = 60 / 100 = 0.60 and F = 440 − 0.60 × 500 = 140.
>
> **At sales of 480:** operating profit = 0.40 × 480 − 140 = 52. Coverage falls from 100 / 40 = 2.5 to 52 / 40 = **1.3**.
>
> **The two levers:**
>
> - Sales fall 20%.
> - Operating profit falls 48% (DOL of 2.4 × 20%).
> - Profit before tax falls from 60 to 12, or 80%.
>
> Coverage reaches 1.0 at sales of 450, which is 25% below Year 2.
>
> **What could mislead:** this two-point estimate assumes the same cost rule in both years. Price, mix, steps, one-offs, inventory or accounting changes could break it.

> [!question] Problem 3: Same sales, double the profit  
> A factory sells 8,000 units at 50 in each of two years. Variable production cost is 30 per unit and fixed production overhead is 120,000 a year. It produces 8,000 units in Year 1 and 12,000 in Year 2. Both levels are within normal capacity.
>
> Assume no opening inventory, no other costs, and all sales and production costs settled in cash. Compare profit and cash.

> [!check]- Answer & Why
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400,000 | 400,000 |
| Cost of goods sold | 360,000 (8,000 × 45) | 320,000 (8,000 × 40) |
| **Profit** | **40,000** | **80,000** |
| Production cash paid | 360,000 | 480,000 |
| **Cash flow** | **+40,000** | **−80,000** |
>
> In Year 2, 4,000 unsold units carry 10 of fixed overhead each. That puts **40,000** in inventory instead of expense, which explains the whole profit increase. Sales and cost behavior did not improve.
>
> The accounts can follow the rules and still show a profit rise that says little about demand.

> [!question] Problem 4: "We have 18 months"  
> A software company has 900,000 in cash. Last quarter it burned an average of 50,000 a month, but that figure was helped by payables rising 60,000 over the quarter. A loan of 280,000 is due in month 8.
>
> Of the cash, 300,000 came from customers who prepaid for service not yet delivered. Estimate the runway.

> [!check]- Answer & Why  
> **Restate burn:** 50,000 + 60,000 / 3 = **70,000 a month**.
>
> **Put the loan on the timeline:**
>
> - After month 7: 900,000 − 490,000 = 410,000.
> - After month 8: 410,000 − 70,000 − 280,000 = 60,000.
> - Month 9: cash runs out.
>
> So runway is a little under **9 months**, not 18.
>
> **The advances:** do not automatically subtract them, because the cost of delivering the service may already be in burn. If customers can demand refunds, test that case. Holding back 300,000 leaves too little to repay the loan in month 8.
>
> **Assumptions:** burn stays at 70,000, the stretched payables need no catch-up, and no new financing arrives.

### Novel Transfer Challenge

> [!question] The island ferry's second boat  
> Amounts are annual and in thousands. A ferry operator has revenue of 1,000, variable costs of 30% of revenue, fixed operating costs of 550 (including depreciation of 150) and interest of 60.
>
> A second boat, fully loan-financed, would add 200 of fixed operating cost (including depreciation of 50), 40 of interest and 100 of principal repayment a year. The owner expects revenue of 1,400.
>
> Opening cash is 120. The forecast cash flows with the boat, after interest and principal, are:
>
| Q1 (off-season) | Q2 | Q3 (peak) | Q4 |
| --- | --- | --- | --- |
| −180 | +60 | +390 | −40 |
>
> The owner says: "Profit rises and we add 230 of cash in the year. Buy it." Do you agree?

> [!check]- Answer & Why  
> **Not on this plan.**
>
|  | Today | With boat, sales 1,400 | With boat, sales 1,100 |
| --- | --- | --- | --- |
| Operating profit | 150 | 230 | 20 |
| Interest | 60 | 100 | 100 |
| Profit before tax | 90 | 130 | −80 |
| Interest coverage | 2.5 | 2.3 | 0.2 |
>
> 1. **The upside is real but modest.** Incremental margin is 80 / 400 = 20%, far below the 70% contribution ratio, because the boat brings a step in fixed cost.
> 2. **The downside is severe.** Operating break-even rises from about 786 to 1,071, which is above today's entire revenue. Covering interest needs sales of about 1,214.
> 3. **The annual total hides a failure.** Cash after Q1 is 120 − 180 = **−60**. The company cannot reach its peak season without more cash, even if the full-year forecast is right.
>
> **What to require before buying:**
>
> - A committed source of off-season funding with room to spare, or a repayment schedule matched to the peak season.
> - Evidence for the 40% sales increase.
> - A check on whether season-pass money is already in the forecast, so it is not counted twice.
> - Alternatives such as chartering a boat only in peak season, which may avoid a year-round fixed cost.


# Unit Economics: Retail and Subscription Breakdowns

## Revenue Tripled, Losses Tripled: Choosing the Unit

## Revenue Tripled, Losses Tripled: Choosing the Unit

### Advance Organizer

You can already split costs into variable and fixed. **Contribution margin** is what is left from a sale after its variable costs, and it goes toward covering fixed costs.

This unit asks a prior question: **contribution from *what*?** A company-wide income statement blends thousands of transactions together. **Unit economics** means pulling out one repeating piece of the business and checking whether that piece makes or loses money.

This comes before any judgment about growth. Revenue growth tells you the company is doing more of something, but not whether that something pays.

> [!question] Entry Prediction  
> PatchPoint (a fictional company) repairs phone screens at walk-in counters. Each repair sells for $80. There is no interest, tax, or depreciation, so operating loss equals net loss.
>
| Income statement ($ thousands) | Year 1 | Year 2 |
| --- | --- | --- |
| Repair orders (count) | 10,000 | 30,000 |
| Revenue | 800 | 2,400 |
| Cost of goods sold (parts) | (500) | (1,500) |
| **Gross profit** | **300** | **900** |
| Technician pay (a set amount per repair) | (280) | (840) |
| Diagnostic software (a fee per repair) | (40) | (120) |
| Customer support (rises with repairs) | (30) | (90) |
| Head office and central systems | (100) | (300) |
| **Operating loss** | **(150)** | **(450)** |
>
> The founder says: "Gross margin held at 37.5%. Double to 60,000 repairs, freeze head office, and the loss will shrink."
>
> **Commit now:** will the loss shrink, stay at $450,000, or grow?

> [!check]- Answer & Why  
> **It grows to $600,000**, if price and per-repair costs stay as they are. Each repair brings in $80 and triggers $85 of cost. Doubling the repairs doubles that $5 shortfall from $150,000 to $300,000, on top of $300,000 of head office cost.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow one repair

A customer walks in and pays $80. Because of that one repair:

- A replacement screen is used: $50.
- A technician earns the per-repair rate: $28.
- The diagnostic software charges its fee: $4.
- Support spends time on it, averaging $3 per repair.

That is $85 out for $80 in. The head office would have cost the same whether or not this customer had walked in.

#### Representational: choose the unit, then sort the costs

The **unit of analysis** is the repeating thing you measure money against. Pick the one that drives the business, meaning that more of it is how the business grows and earns.

| Unit | Fits when revenue mainly grows by... | Example |
| --- | --- | --- |
| Order | completing more separate sales | repair counter |
| Store | opening more locations | coffee chain |
| Customer (often per month) | serving more paying people | monthly app subscription |

PatchPoint earns by the repair, so its unit is **one repair order**.

Next, sort every cost into one of two groups:

- A **unit-attributable cost** exists because of that unit. Test: *if this unit had never happened, would the cost have been avoided?*
- **Shared overhead** supports many units at once, and no single unit causes it.

```mermaid
flowchart TD
    A[Each reported cost] --> B{Avoided if one repair<br/>never happened?}
    B -->|Yes| C[Unit-attributable per repair<br/>parts 50, technician 28<br/>software 4, support 3]
    B -->|No| D[Shared overhead<br/>head office 300,000]
    P[Price 80] --> E[Unit contribution<br/>80 - 85 = -5]
    C --> E
    E --> F[Times 30,000 repairs<br/>-150,000]
    F --> G[Operating result<br/>-450,000]
    D -->|subtract| G
```

**Unit contribution** is the contribution margin of one unit: its revenue minus its attributable costs.

The answer to the test depends on which unit you chose:

| Cost | Unit = one order | Unit = one store |
| --- | --- | --- |
| Screen used in a repair | attributable | attributable (through that store's orders) |
| One store's rent | shared overhead | attributable |
| Head office accountant | shared overhead | shared overhead |

So "variable vs. fixed" and "attributable vs. shared" are different questions. Store rent does not change with each order, yet it clearly belongs to its store.

#### Abstract: the invariant

Let $N$ be the number of units, $c$ the unit contribution, and $F$ the shared overhead.

$$
\text{Operating result} = N \times c - F
$$

Always rebuild the reported result from your unit figures. If they do not match, a cost is missing, counted twice, or wrongly estimated.

| Check | $N \times c - F$ | Matches statement? |
| --- | --- | --- |
| Year 1 | $10{,}000 \times (-5) - 100{,}000 = -150{,}000$ | Yes |
| Year 2 | $30{,}000 \times (-5) - 300{,}000 = -450{,}000$ | Yes |

#### Worked example: the method in four steps

| Step | Action | Why |
| --- | --- | --- |
| 1. Choose the unit | One repair order | Revenue and most costs arrive repair by repair |
| 2. Assign costs | $85 attributable; head office shared | Apply the "never happened" test to each line |
| 3. Compute $c$ | $80 - 85 = -5$ | The sign tells you which way volume pushes profit |
| 4. Scale it | $60{,}000 \times (-5) - 300{,}000 = -600{,}000$ | Change $N$ while stating that $c$ and $F$ are held still |

#### Faded example: your turn

> [!question] Complete steps 3 and 4  
> A walk-in laundry counter charges $30 per order. Each order uses $6 of supplies, pays a worker $18, and triggers an $8 ordering-software fee. Shared overhead is $40,000 a year. The unit is one order.
>
> Find $c$, then the operating result at 5,000 orders and at 10,000 orders.

> [!check]- Answer & Why  
> $c = 30 - 6 - 18 - 8 = -2$.
>
> At 5,000 orders: $5{,}000 \times (-2) - 40{,}000 = -50{,}000$.
>
> At 10,000 orders: $10{,}000 \times (-2) - 40{,}000 = -60{,}000$.
>
> All three per-order costs count, including the two that are not supplies. Since $c$ is negative, the added 5,000 orders add $10,000 of loss.

### First-Principles Mechanism & Misconceptions

#### Why volume cannot rescue a negative unit

Volume does one helpful thing: it spreads overhead across more units. Divide the invariant by $N$:

$$
\text{Average result per unit} = c - \frac{F}{N}
$$

As $N$ grows, $F/N$ gets smaller, so the average gets closer to $c$. It never gets above $c$. Here is PatchPoint with overhead frozen at $300,000:

| Repairs | Average result per repair | Total result |
| --- | --- | --- |
| 10,000 | ($35) | ($350,000) |
| 30,000 | ($15) | ($450,000) |
| 60,000 | ($10) | ($600,000) |
| 300,000 | ($6) | ($1,800,000) |

The average "improves" while the total gets worse. A company can truthfully report a shrinking loss per order as it loses more money.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="Operating result against repair volume (svg_diagram)" width="100%">  
<title>Operating result against repair volume (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="80" y1="40" x2="80" y2="330" />  
<line x1="80" y1="330" x2="560" y2="330" />  
<line x1="80" y1="106" x2="560" y2="106" stroke-dasharray="2 4" />  
</g>  
<line x1="80" y1="190" x2="560" y2="64" stroke="`#2a9d8f`" stroke-width="3" />  
<line x1="80" y1="190" x2="560" y2="316" stroke="`#e76f51`" stroke-width="3" stroke-dasharray="9 5" />  
<circle cx="400" cy="106" r="5" fill="`#2a9d8f`" />  
<circle cx="240" cy="232" r="5" fill="`#e76f51`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="80" y="26">Operating result (USD thousands)</text>  
<text x="72" y="68" text-anchor="end">150</text>  
<text x="72" y="110" text-anchor="end">0</text>  
<text x="72" y="194" text-anchor="end">-300</text>  
<text x="72" y="320" text-anchor="end">-750</text>  
<text x="80" y="348" text-anchor="middle">0</text>  
<text x="240" y="348" text-anchor="middle">30,000</text>  
<text x="400" y="348" text-anchor="middle">60,000</text>  
<text x="560" y="348" text-anchor="middle">90,000</text>  
<text x="320" y="374" text-anchor="middle">Repair orders per year</text>  
<text x="412" y="126">break-even at 60,000</text>  
<text x="470" y="60" text-anchor="end">if c were +5</text>  
<text x="470" y="318" text-anchor="end">actual c = -5</text>  
<text x="248" y="222">Year 2: -450</text>  
</g>  
</svg>

*Both lines assume overhead fixed at $300,000. The sign of $c$ sets whether the line climbs toward break-even or falls away from it.*

In the break-even formula, $N = F / c$ gives $300{,}000 / (-5) = -60{,}000$ orders. A negative count is impossible, so **no break-even volume exists**.

#### Misconception 1: "Scale eventually fixes any loss per unit"

- **Predict:** PatchPoint reaches a million repairs. Is it profitable?
- **Refute:** $1{,}000{,}000 \times (-5) - 300{,}000 = -5{,}300{,}000$.
- **Repair:** Scale spreads $F$. It helps only when $c$ is positive. Scale could *change* $c$, for instance if a supplier charged less per screen at high volume. The part cost would have to fall from $50 to below $45. Treat that as a claim needing evidence, such as a supplier contract.

#### Misconception 2: "A positive gross margin means every order makes money"

- **Predict:** Gross profit is $30 per repair. Does a repair make money?
- **Refute:** $30 - 28 - 4 - 3 = -5$.
- **Repair:** Gross margin subtracts only what the company labels cost of goods sold. That label describes a cost's *function*. Per-order costs can sit under operating expenses, so read every line.

One boundary: if technicians earned fixed salaries, one extra repair would not add $28. Their pay would then not be attributable to the order. It would be a shared cost that rises in steps as more technicians are hired. Check how a cost is actually incurred before assigning it.

#### Three statements: losses tripled, yet cash doubled

| Balance sheet ($ thousands) | End Year 1 | End Year 2 |
| --- | --- | --- |
| Cash | 200 | 400 |
| Accounts receivable | 10 | 30 |
| Inventory | 40 | 100 |
| **Total assets** | **250** | **530** |
| Accounts payable | 80 | 510 |
| Equity | 170 | 20 |
| **Liabilities + equity** | **250** | **530** |

| Year 2 cash flow ($ thousands) | Amount |
| --- | --- |
| Net loss | (450) |
| Increase in receivables | (20) |
| Increase in inventory | (60) |
| Increase in payables | 430 |
| **Operating cash flow** | **(100)** |
| Investing cash flow | 0 |
| Shares sold to owners | 300 |
| **Change in cash** | **200** |

Cash rose because PatchPoint owed suppliers much more and sold new shares. Neither shows that a repair pays. Equity rolls forward as $170 + 300 - 450 = 20$, leaving owners with a very thin claim.

**Red flags:** negative unit contribution, rapid volume growth, payables rising far faster than cost of goods sold, and equity nearly used up.

### Contrasting Cases

A language app sells a $12 monthly subscription. Its unit is one subscriber for one month. Each costs $2 of computing and $1 of support. Shared overhead is $90,000 a month.

|  | PatchPoint | Language app |
| --- | --- | --- |
| Unit | one repair | one subscriber-month |
| Unit contribution | ($5) | $9 |
| Currently losing money? | Yes | Yes, at 8,000 subscribers: ($18,000) a month |
| Effect of doubling units, same overhead | loss grows | at 16,000: $54,000 monthly profit |
| Break-even volume | none | 10,000 subscribers |

Both companies can report a loss today, but growth moves them in opposite directions.

**Non-example:** "Each repair loses $15, so unit contribution is $-15$." This divides *all* costs, including head office, by orders: $450{,}000 / 30{,}000 = 15$. That average changes whenever volume changes. Unit contribution is $-5$ and excludes shared overhead.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can spreading overhead never make a business with negative unit contribution profitable?

> [!check]- Answer & Why  
> The average result per unit is $c - F/N$. More volume shrinks $F/N$ toward zero, leaving $c$, which is still negative. Meanwhile each extra unit adds $|c|$ (the size of the loss, ignoring its minus sign) to the total. A profit would require a change in price or attributable cost.

> [!question] 2. Discrimination  
> Two sellers both charge $50 per order.
>
> - A: cost of goods sold $20; per-order operating expenses $34.
> - B: cost of goods sold $45; per-order operating expenses $1.
>
> Which improves with more orders, assuming overhead stays fixed?

> [!check]- Answer & Why  
> **B.** A has a 60% gross margin but $c = 50 - 20 - 34 = -4$. B has only a 10% gross margin but $c = 50 - 45 - 1 = 4$. The higher gross margin belongs to the business that loses money on every order.

> [!question] 3. Novel transfer  
> A custom picture-framing company charges $60 per order and completes 10,000 orders a year.
>
| Cost | Reported under | Amount |
| --- | --- | --- |
| Frame materials | cost of goods sold | $22 per order |
| Workshop lease (enough for 20,000 orders) | cost of goods sold | $200,000 a year |
| Framer pay, set rate per order | operating expenses | $15 per order |
| Design software fee | operating expenses | $3 per order |
| Head office | operating expenses | $100,000 a year |
>
> Choose the unit, find its contribution, rebuild the operating result, and predict the result at 20,000 orders.

> [!check]- Answer & Why  
> **Unit:** one framing order. **Attributable:** $22 + 15 + 3 = 40$, so $c = 20$.
>
> **Shared overhead:** the lease plus head office, $300,000. The lease sits in cost of goods sold, but one fewer order would not reduce it.
>
> **Now:** $10{,}000 \times 20 - 300{,}000 = -100{,}000$.
>
> **At 20,000 orders:** $20{,}000 \times 20 - 300{,}000 = 100{,}000$.
>
> Here growth does repair the loss, because $c$ is positive and the workshop can handle the volume. Beyond 20,000 orders, a second workshop could add a step cost.

> [!question] 4. Spiral link: cash and payables  
> PatchPoint's payables were 16% of cost of goods sold in Year 1. If they had stayed at 16% in Year 2, what would operating cash flow and ending cash have been? Assume nothing else changed.

> [!check]- Answer & Why  
> Ending payables would be $0.16 \times 1{,}500 = 240$, which is $270 thousand lower than 510. Operating cash flow becomes $-100 - 270 = -370$, and ending cash becomes $400 - 270 = 130$ (all in $ thousands).
>
> Using closing balances, days payable outstanding rose from about 58 to about 124. Slower supplier payments hid much of the cash cost of the losses, and those bills are still owed.

### Retention Anchors

**Primitives**

- **Unit of analysis:** the repeating order, store, or customer that drives the business.
- **Unit-attributable cost:** avoided if that unit had not happened.
- **Shared overhead:** supports many units and is caused by no single one.

**Causal edges**

- Choice of unit → which costs are attributable.
- Operating result $= N \times c - F$.
- $c > 0$ → more units move toward profit, while $c$ and $F$ hold.
- $c < 0$ → more units deepen the loss.
- Stretched payables or new share money → cash can rise while each unit loses.

**Refuted**

- "Scale fixes any loss." It spreads overhead but does not change the sign of $c$ by itself.
- "Positive gross margin means each order pays." Per-order costs can sit below gross profit.
- "Revenue growth proves the model." It can be growth in losing units.
- "Rising cash means profit." Check where the cash came from.

## Retail Breakdown: One Online Order

## Retail Breakdown: One Online Order

### Advance Organizer

**Goal:** rebuild what one online order really adds or removes, starting from a messy list of costs, and then find a change that makes it positive.

**You already have:**

- From *Revenue Tripled, Losses Tripled*: pick a **unit** (here, one order) and separate the costs that unit causes from **shared overhead**.
- From *Booked, Not Banked*: revenue is recorded when it is earned on delivery, and cash may move at a different time.
- From *Contribution Margin and Break-Even*: price minus variable cost is what each unit puts toward fixed costs. Here you correct both the price and the variable cost.

**Use this when** a company sells physical goods one order at a time and its income statement looks healthier at the top than at the bottom.

Here is the case. Trailhead Packs, a made-up online backpack shop, reports this month on 5,000 orders:

| Income statement line | Amount |
| --- | --- |
| Net revenue | $157,500 |
| Cost of goods sold | (91,200) |
| **Gross profit (42% of net revenue)** | **66,300** |
| Fulfillment expense | (23,000) |
| Marketing: "free delivery and returns" | (57,000) |
| General and administrative | (22,550) |
| **Operating loss** | **(36,250)** |

A 42% gross margin looks comfortable. The loss says something below that line is large.

> [!question] Entry Prediction  
> Trailhead plans to triple its orders to 15,000. Shared costs stay flat. Will fixed-cost spreading (operating leverage) shrink the loss?

> [!check]- Answer & Why  
> **No. The loss grows from $36,250 to $80,150.** Spreading fixed costs only helps if each extra order contributes something positive. Here each average order loses money once every cost it causes is counted, so more orders mean more loss. Net revenue would triple to $472,500, so fast revenue growth would sit right beside a much bigger loss. You will rebuild the per-order number below.

---

### Conceptual Why + Worked Example

#### Three ideas to add

**Discounts and returns.** The **list price** is the price on the tag. A **discount** is a reduction given at the sale. A **return** is when the customer sends the item back for a refund. What is left after discounts and refunds is **net revenue**. Accounting standards (GAAP and IFRS) reduce revenue for discounts and *expected* returns. The list price is never the revenue of a discounted order.

**Fulfillment, delivery and payment costs.** **Fulfillment** is the work of taking an item off the shelf and sealing it into a parcel. **Delivery** is paying a courier to carry it. A **payment cost** is the fee a card processor keeps for moving the customer's money.

**Fully loaded order contribution.** This is the average net revenue per order minus *every* cost that orders cause, including each order's share of returns. Shared overhead is not yet subtracted.

#### One parcel

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A parcel with a backpack and receipt, with labels for discount, item, picking labor, box, courier, card fee and return label.](Attachments/ch06_it02_v1.jpg)
*Each deduction has a cause you can point to on one order.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

Look at the **discount on the receipt**, then the **item**, **picking labor**, **box**, **courier**, **card fee** and **return label**. None of the costs would exist without an order. That gives you the test:

> **If there were one more average order, would this amount go up?** If yes, it belongs to the order, whatever the income statement calls it.

#### The messy cost dump

- Backpack list price $60. Every order used a 25% promo code.
- Supplier charges $24 per backpack.
- Warehouse partner charges $3 per order to pick and pack.
- Box and filler cost $1 per order.
- Courier charges $9 per parcel (filed under *marketing*).
- Card processor keeps 3% of the charge plus $0.30, and does not give it back on refunds.
- 30 of every 100 orders are returned for a full refund.
- Each return needs an $8 prepaid label (filed under *marketing*) and $2 of inspection.
- 80% of returned packs can be resold as new. The rest are thrown out.
- Monthly: warehouse lease $6,000, salaried staff $7,500, website platform $800.

#### Step 1: Start from the price actually charged

$\$60 - 25\% \times \$60 = \$45$

*Why:* the other $15 was never owed by the customer.

#### Step 2: Sort every cost

| Caused by orders | Shared overhead |
| --- | --- |
| Item, pick and pack, box, courier, card fee, return label, inspection | Lease, salaries, website ($14,300 a month) |

*Why:* free shipping is free **to the customer**. Trailhead still pays $9 each time. Calling it marketing moves the line on the statement and leaves the cause unchanged.

#### Step 3: Follow 100 orders, including the ones that come back

```mermaid
flowchart TD
    A["100 orders, each charged 45"] --> B["70 kept: revenue stays"]
    A --> C["30 returned: revenue refunded"]
    C --> D["24 resold: item cost recovered"]
    C --> E["6 thrown out: item cost lost"]
    A --> F["All 100 cause pick, box, courier, card fee"]
    C --> G["All 30 cause label and inspection"]
```

*Why 100 orders:* a single order is either kept or returned. An average across 100 lets every order carry its fair share of returns.

#### Step 4: Subtract, then divide by 100

| Line (100 orders) | Calculation | Amount |
| --- | --- | --- |
| Charged | 100 × $45 | $4,500 |
| Refunds | 30 × $45 | (1,350) |
| **Net revenue** |  | **3,150** |
| Item cost, net of resold packs | (100 − 24) × $24 | (1,824) |
| Pick and pack | 100 × $3 | (300) |
| Box | 100 × $1 | (100) |
| Courier | 100 × $9 | (900) |
| Card fees | 100 × $1.65 | (165) |
| Return labels | 30 × $8 | (240) |
| Inspection | 30 × $2 | (60) |
| **Total contribution** |  | **(439)** |

**Fully loaded contribution = −$4.39 per order.**

Compare the shortcut: list price minus item cost says each order makes $36. The full rebuild says it loses $4.39.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 400" role="img" aria-label="Waterfall from 60 list price down to minus 4.39 contribution per order">  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#808080`">One average order, in dollars (svg_diagram)</text>  
<line x1="30" y1="320" x2="712" y2="320" stroke="`#808080`" stroke-width="1" />  
<rect x="40" y="50" width="46" height="270" fill="`#4a78b5`" />  
<rect x="102" y="50" width="46" height="67.5" fill="`#c0504d`" />  
<rect x="164" y="117.5" width="46" height="60.75" fill="`#c0504d`" />  
<rect x="226" y="178.25" width="46" height="82.08" fill="`#c0504d`" />  
<rect x="288" y="260.33" width="46" height="13.5" fill="`#c0504d`" />  
<rect x="350" y="273.83" width="46" height="4.5" fill="`#c0504d`" />  
<rect x="412" y="278.33" width="46" height="40.5" fill="`#c0504d`" />  
<rect x="474" y="318.83" width="46" height="7.43" fill="`#c0504d`" />  
<rect x="536" y="326.26" width="46" height="10.8" fill="`#c0504d`" />  
<rect x="598" y="337.06" width="46" height="2.7" fill="`#c0504d`" />  
<rect x="660" y="320" width="46" height="19.76" fill="`#7b4fa0`" />  
<g font-size="12" text-anchor="middle" fill="`#808080`">  
<text x="63" y="44">60.00</text>  
<text x="125" y="44">−15.00</text>  
<text x="187" y="111">−13.50</text>  
<text x="249" y="172">−18.24</text>  
<text x="311" y="254">−3.00</text>  
<text x="373" y="268">−1.00</text>  
<text x="435" y="272">−9.00</text>  
<text x="497" y="312">−1.65</text>  
<text x="559" y="312">−2.40</text>  
<text x="621" y="312">−0.60</text>  
<text x="683" y="357">−4.39</text>  
<text x="63" y="380">List</text>  
<text x="125" y="380">Discount</text>  
<text x="187" y="380">Refunds</text>  
<text x="249" y="380">Item</text>  
<text x="311" y="380">Pick</text>  
<text x="373" y="380">Box</text>  
<text x="435" y="380">Courier</text>  
<text x="497" y="380">Card</text>  
<text x="559" y="380">Label</text>  
<text x="621" y="380">Inspect</text>  
<text x="683" y="380">Result</text>  
</g>  
</svg>

The same steps as one equation, with price charged $P$, return rate $r$, resellable share $s$, item cost $K$, pick $F$, box $B$, courier $D$, card fee $f$, label $L$ and inspection $I$:

$$
C = (1-r)P - \big[(1-rs)K + F + B + D + f + r(L+I)\big]
$$

#### Step 5: Find the change that closes the $4.39 gap

Change **one thing at a time** and recompute every line it touches.

| Single change | New contribution | Why |
| --- | --- | --- |
| Discount 25% → 10% | +$1.64 | More revenue per kept order, slightly higher card fee |
| Return rate 30% → 15% | +$0.98 | Fewer refunds, labels and lost packs |
| Charge $6 delivery, non-refundable | +$1.43 | Recovers most of the courier cost |
| Courier $9 → $4.50 | +$0.11 | Barely works, even after halving the rate |

Each result assumes customers keep ordering and returning as before. A smaller discount or a delivery charge could reduce orders, so test that before rollout.

With the $6 charge, break-even volume is $14{,}300 / 1.43 = 10{,}000$ orders a month. At −$4.39, **no volume** breaks even.

---

### Faded Example

A sneaker shop, per order:

- List price $80 with a 10% discount.
- Item $40, pick and pack $4, box $2, courier $10.
- Card fee 3% of the charge, not returned on refunds.
- 25% of orders are returned. Each return costs a $10 label and $4 inspection.
- 60% of returned pairs can be resold.

> [!question] Fill the missing steps
>
> 1. Price charged = $72 *(done)*
> 2. All costs listed above are caused by orders *(done)*
> 3. Net revenue on 100 orders = ______
> 4. Net item cost = ______ ; all costs = ______ ; contribution per order = ______
> 5. What is the smallest **return fee**, deducted from each refund, that breaks even?

> [!check]- Answer & Why  
> **3.** $7{,}200 - 25 \times 72 = \$5{,}400$. Refunds remove revenue you had already counted.
>
> **4.** Resold pairs = 25 × 60% = 15, so net item cost = (100 − 15) × $40 = **$3,400**.  
> All costs = 3,400 + 400 + 200 + 1,000 + 216 + 250 + 100 = **$5,566**.  
> Contribution = (5,400 − 5,566) / 100 = **−$1.66**.
>
> **5.** A fee is collected on 25% of orders, so $0.25 \times fee = 1.66$, giving **fee = $6.64**. Dividing by the return rate matters because a $1.66 fee would only be collected from one order in four. This assumes the return rate and order count stay the same.

---

### Boundary Conditions & Failure Modes

**One average can hide a loser.** A 30% company-wide return rate might be 10% on one product and 55% on another. Rebuild each separately when the data allows.

**The order is the unit, not the item.** Two backpacks in one parcel share a box and possibly a courier charge. Do not charge $9 twice unless the courier does.

**Returns are not always the same.** An exchange sends a second parcel without a full refund. A used item may resell at a lower price, which calls for a write-down instead of full recovery.

**Positive contribution is not profit.** It still has to cover shared overhead, which can step up if order volume outgrows the warehouse.

**Cash can look better than the order.** Follow one average Trailhead sale across the statements:

| Moment | Income statement | Balance sheet | Cash flow |
| --- | --- | --- | --- |
| Sale delivered | Revenue $31.50 (net of expected refunds) | $13.50 owed back to customers | Processor pays in $43.35 |
| Refunds paid later | No second revenue reduction if the estimate was right | Amount owed is cleared | Average $13.50 goes out |

While sales grow, cash from new orders can cover refunds on older, smaller batches. A healthy-looking bank balance does not show that orders make money.

**Red flag to check:** the expected-return estimate falls as a share of sales while actual returns do not. Too low an estimate makes current revenue and profit too high. Using an accepted accounting standard does not guarantee the estimate inside it is right.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: the earbud shop  
> List price $50, discount 20\%. Item $20, pick $2.50, packing $0.50, courier $7. Card fee 2.5\% of the charge plus $0.50, not returned on refunds. 20% of orders are returned. Each return costs a $6 label and $1.50 to inspect and dispose of. No returned earbuds can be resold.
>
> (a) Find the fully loaded contribution per order.  
> (b) A manager proposes refunding customers **without asking for the earbuds back**. Does this work, and what must stay true?

> [!check]- Answer & Why  
> **(a)** Charged $40. Net revenue = 0.8 × 40 = $32. Costs = 20 + 2.50 + 0.50 + 7 + 1.50 (card) + 0.2 × 7.50 = $33. **Contribution = −$1.00.** The full item cost stays in because nothing is resold.
>
> **(b)** Dropping the label and disposal saves $1.50 per average order, giving **+$0.50**. The returned item had no resale value, so paying to get it back recovered nothing.
>
> The condition is that the return rate must not rise much. Without return handling, $C = 40(1-r) - 31.5$, which is zero at $r = 21.25\%$. Refunds with nothing to send back invite more claims, so this margin is very thin.

> [!question] Transfer: laundry pickup  
> A laundry service lists a load at $20 and every customer uses a 10\% code. Washing supplies and labor cost $8. The rider's round trip costs $7. The e-wallet fee is 2\% of the charge. 20\% of loads need a free re-wash, which costs another $8 of washing and $7 of riding.
>
> The founder says: "Pickup is marketing, so we make $10 on every $18. Orders are doubling."
>
> Find the true contribution and the highest re-wash rate that still breaks even.

> [!check]- Answer & Why  
> Price charged = $18. Contribution = 18 − 8 − 7 − 0.36 − (0.2 × 15) = **−$0.36**.
>
> Break-even: $18 - 8 - 7 - 0.36 = 2.64 = 15r$, so $r = 17.6\%$.
>
> The rider is caused by each order, so calling pickup "marketing" changes nothing. A re-wash works like a return: it adds cost without adding revenue. With a negative contribution, doubling orders doubles the total contribution loss.

---

### Retention Anchors

**Decision triggers**

- "Free shipping" or "free returns": find who pays, and put that cost in the order.
- A healthy gross margin with an operating loss: check the expense lines for order-caused costs.
- A promo code: start from the price charged.
- A return rate: average refunds, handling and lost stock across **all** orders.

**Invariants**

- The cause of a cost decides where it belongs in your rebuild. Its label does not.
- Negative contribution per order cannot be fixed by volume at the same price and costs.
- Cash received at the sale is not all yours if some will be refunded.

**Error traps**

- Treating list price as revenue.
- Deducting refunds but forgetting the card fee, label and inspection.
- Deducting the full item cost on returns that can be resold, or recovering it on ones that cannot.
- Testing a fix without recomputing the lines that move with it, such as the card fee.

## Store Economics and Same-Store Sales

## Store Economics and Same-Store Sales

### Advance Organizer

**Position.** "Choosing the Unit" (ch06.it01) set the unit of analysis. For a retail or restaurant chain, a key unit is **one store**.

**Prerequisite refresher.**

- ch06.it01: judge one unit using the costs attributable to it, and keep shared overhead separate.
- ch05.it04: operating leverage means fixed costs make profit change by a larger percentage than sales.

**Problem solved.** A chain can report fast sales growth while its older stores weaken and its new stores fail to earn back their cost. This unit answers three questions:

1. How much growth came from new stores, and how much from existing ones?
2. How long does one store take to repay the cash spent opening it?
3. What happens to sales, profit and cash when openings stop?

All money figures are in thousands. Companies are fictional. Interest and tax are ignored, so operating profit equals net profit.

> [!question] Entry Prediction  
> A chain had 10 stores last year and 15 this year. Total sales rose 30%.
>
> 1. Did the original 10 stores sell more, sell less, or is it impossible to tell?
> 2. A store reports a profit every year. Must it repay its opening cost quickly?

> [!check]- Answer & Why
>
> 1. **Impossible to tell.** Total sales mix two causes: a change at old stores and the addition of new ones. Five new stores can cover a fall at the other ten.
> 2. **No.** Yearly profit says the store's revenue exceeds that year's expenses. Repayment depends on how large the yearly cash return is compared with the cash spent up front.

---

### Concrete-to-Abstract Model

#### 1. The headline and the split

**Harbor Noodle** reports sales up 30%.

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Original 10 stores | 10,000 | 9,500 |
| 5 stores opened at the start of Year 2 | 0 | 3,500 |
| **Total sales** | **10,000** | **13,000** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%" role="img" aria-label="Sales bridge from 10,000 in Year 1, minus 500 at existing stores, plus 3,500 from new stores, to 13,000 in Year 2" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Harbor Noodle sales bridge</title>  
<text x="280" y="18" text-anchor="middle" fill="currentColor" font-weight="bold">(svg_diagram) Sales bridge, Year 1 to Year 2</text>  
<line x1="30" y1="260" x2="530" y2="260" stroke="currentColor" />  
<rect x="55" y="100" width="80" height="160" fill="currentColor" fill-opacity="0.35" />  
<rect x="185" y="100" width="80" height="8" fill="`#c0392b`" />  
<rect x="315" y="52" width="80" height="56" fill="`#2e7d32`" />  
<rect x="445" y="52" width="80" height="208" fill="currentColor" fill-opacity="0.55" />  
<line x1="135" y1="100" x2="185" y2="100" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="265" y1="108" x2="315" y2="108" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="395" y1="52" x2="445" y2="52" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="95" y="92" text-anchor="middle" fill="currentColor">10,000</text>  
<text x="225" y="92" text-anchor="middle" fill="currentColor">−500</text>  
<text x="355" y="44" text-anchor="middle" fill="currentColor">+3,500</text>  
<text x="485" y="44" text-anchor="middle" fill="currentColor">13,000</text>  
<text x="95" y="280" text-anchor="middle" fill="currentColor">Year 1</text>  
<text x="225" y="280" text-anchor="middle" fill="currentColor">Existing stores</text>  
<text x="355" y="280" text-anchor="middle" fill="currentColor">New stores</text>  
<text x="485" y="280" text-anchor="middle" fill="currentColor">Year 2</text>  
</svg>

**Same-store sales** (also "comparable sales" or "comps") is the percentage change in sales at only those stores that count in both periods. That group is called the **comparable base**.

$$
\text{Same-store sales change}=\frac{\text{base sales now}-\text{same stores' sales before}}{\text{same stores' sales before}}
$$

Harbor: $(9{,}500-10{,}000)/10{,}000=-5\%$.

**Invariant:**

$$
\text{Total change}=\text{change at base stores}+\text{change from stores outside the base}
$$

In percentage points of last year's total: $+30=-5+35$.

Accounting standards do not define same-store sales. Each company chooses how long a store must be open to enter the base, so read the definition before trusting or comparing the figure.

#### 2. Inside one store

**Store-level contribution**, or **four-wall contribution**, is what one store earns from costs and sales "inside its four walls": store sales minus every cost that exists because that store operates. This unit measures it before depreciation and before head office (the shared management team and systems).

| One mature Harbor store | Behavior | Amount |
| --- | --- | --- |
| Sales |  | 1,000 |
| Food (35% of sales) | variable | (350) |
| Card and delivery fees (3%) | variable | (30) |
| **Contribution margin** |  | **620** |
| Store staff | fixed in this range | (250) |
| Rent | fixed | (150) |
| Utilities and other store costs | fixed in this range | (70) |
| **Four-wall contribution** |  | **150** |
| Depreciation of the store fit-out | non-cash | (80) |
| **Store operating profit** |  | **70** |

Contribution margin subtracts only variable costs. Four-wall contribution also subtracts the store's own fixed costs. Neither one includes head office.

#### 3. The cost of opening, across three statements

The **build-out** is the spending that turns an empty unit into a working store: kitchen, counters, fittings. Like the delivery van in ch02.it05, it is capitalized (recorded as an asset) and then depreciated. **Pre-opening costs**, such as staff training before the doors open, are expensed immediately.

Per Harbor store: build-out 800, pre-opening costs 60, and opening inventory net of supplier credit 40.

```mermaid
flowchart TD
    O["Open one store: 900 cash committed"]
    O --> B["Build-out 800"]
    O --> P["Pre-opening 60"]
    O --> W["Net inventory 40"]
    B --> BS["Balance sheet: store asset +800"]
    B --> ICF["Investing cash flow: -800"]
    BS -->|"80 per year"| DEP["Income statement: depreciation"]
    DEP --> ADD["Operating cash flow: add back 80"]
    P --> EXP["Income statement: expense now"]
    W --> OCF["Operating cash flow: -40"]
    O --> R["Store trades: four-wall contribution"]
    R --> PB["Payback: cumulative contribution reaches 900"]
```

**New-store payback** is the time until a store's cumulative cash contribution equals the cash spent to open it. When the yearly contribution is constant:

$$
\text{Payback in years}=\frac{\text{total opening cash}}{\text{annual four-wall contribution}}
$$

When contribution changes from year to year, add it up year by year. New stores usually need a **ramp-up**, a stretch of lower sales while local customers discover them.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: diagnosing Harbor Noodle

**Step 1. Split the growth.** Same-store sales are −5% and new stores add 35 points.  
*Why:* this separates buying growth (more stores) from earning it (better stores).

**Step 2. Rebuild four-wall contribution.** The contribution margin ratio is 62%, and store fixed costs are 470.

| Store type | Sales | 62% margin | Less fixed | Four-wall |
| --- | --- | --- | --- | --- |
| Mature, Year 1 | 1,000 | 620 | 470 | 150 |
| Mature, Year 2 | 950 | 589 | 470 | 119 |
| New, first year | 700 | 434 | 470 | (36) |

A 5% sales fall cut mature-store contribution by 20.7%.  
*Why:* store-level operating leverage is $620/150\approx4.13$, and $4.13\times5\%\approx20.7\%$.

Chain four-wall contribution went from $10\times150=1{,}500$ to $10\times119+5\times(-36)=1{,}010$. **Sales rose 30% while store contribution fell by about 33%.**

**Step 3. Link the statements.**

| Year 2 income statement |  |
| --- | --- |
| Four-wall contribution | 1,010 |
| Head office | (600) |
| Pre-opening costs, 5 × 60 | (300) |
| Depreciation, 15 × 80 | (1,200) |
| **Net loss** | **(1,090)** |

| Year 2 cash-flow statement |  |
| --- | --- |
| Net loss | (1,090) |
| Add back depreciation | 1,200 |
| Increase in net inventory, 5 × 40 | (200) |
| **Operating cash flow** | **(90)** |
| Build-outs, 5 × 800 (investing) | (4,000) |
| **Free cash flow** | **(4,090)** |
| Borrowing (financing) | 4,200 |
| **Change in cash** | **+110** |

| Year 2 balance sheet changes |  |
| --- | --- |
| Cash | +110 |
| Store assets, 4,000 − 1,200 | +2,800 |
| Net inventory | +200 |
| **Total assets** | **+3,110** |
| Debt | +4,200 |
| Retained earnings | (1,090) |
| **Liabilities + equity** | **+3,110** |

*Why:* the cash balance rose only because of borrowing. It says nothing about the stores generating cash.

**Step 4. Compute payback for a new store.** Assume the plan works: contribution is −36 in year one, 88 in year two (sales of 900), then 150.

| End of year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cumulative cash | (900) | (936) | (848) | (698) | (548) | (398) | (248) | (98) | 52 |

Payback is $7+98/150\approx7.7$ years. The shortcut $900/150=6$ is too fast because it skips the ramp-up.

Now let mature sales keep falling 5% a year after year three. Yearly contribution runs 150, 119, 90, 62, 35, 10, then turns negative. The cumulative position never gets better than about −383. **The store has positive four-wall contribution for years and never repays.**

**Step 5. Stop the openings.** In Year 3, the original stores fall another 5% to 902.5 each, and the five newer stores ramp to 900 each. No build-outs occur. Assume no replacement spending on old equipment, which flatters cash.

|  | Year 2 | Year 3 |
| --- | --- | --- |
| Total sales | 13,000 | 13,525 |
| Total sales growth | +30% | +4.0% |
| Net profit (loss) | (1,090) | (464) |
| Free cash flow | (4,090) | +736 |

*Why:* growth slows because no new stores are added. Cash improves because build-outs stop. A loss remains because depreciation continues. Profit and cash are different measurements.

If all 15 stores then fall 5% in Year 4, total sales fall 5%.

**The definition trap.** Year 3 same-store sales depend on the entry rule:

| A store enters the base after | Base stores | Same-store sales |
| --- | --- | --- |
| 1 full year | all 15 | **+4.0%** |
| 2 full years | original 10 | **−5.0%** |

The first rule lets the ramp-up of young stores cover the decline of mature ones.

**Link to business fingerprints (ch05.it05).** A grocer-like chain may collect from customers before paying suppliers. Each opening then *supplies* working-capital cash instead of using 40. When openings stop, that extra source stops too, and it reverses if the store count shrinks.

#### Faded practice: Crumb & Co. bakery

| Sales | Year 1 | Year 2 |
| --- | --- | --- |
| Original 8 stores | 4,800 | 4,704 |
| 4 new stores | 0 | 1,536 |

One mature store: sales 600; ingredients 180; staff 180; rent 90; other store costs 30; depreciation 40; allocated head office 50.

Opening cash per store: build-out 400, pre-opening 60, net inventory 20. New-store contribution is 30 in year one, 90 in year two, then the mature amount.

> [!question] Complete the diagnosis
>
> 1. Total growth = 1,440 / 4,800 = 30%.
> 2. Same-store sales = ______
> 3. Points from new stores = ______
> 4. Mature four-wall contribution = ______
> 5. New-store payback = ______

> [!check]- Answer & Why  
> 2. $(4{,}704-4{,}800)/4{,}800=-2\%$. Only the original eight stores existed in both years.  
> 3. $1{,}536/4{,}800=32$ points. Check: $-2+32=30$.  
> 4. $600-180-180-90-30=120$. Depreciation is excluded because this measure tracks the store's cash-style return. Head office is shared, so it does not belong to one store.  
> 5. Opening cash is 480. Cumulative position: −450, −360, −240, −120, 0. Payback is **5 years**. The shortcut $480/120=4$ omits the ramp-up.

#### Misconception repair

| Misconception | Counterexample | Correct rule |
| --- | --- | --- |
| Rising total sales show existing stores are healthy. | Harbor: total +30%, same-store −5%. | Split growth before judging it. |
| A profitable store repays its build-out quickly. | Harbor's mature store earns 70 after depreciation, yet payback takes years and may never happen. | Compare cumulative cash contribution with all opening cash. |
| Net profit equals cash generated. | Year 3: loss of 464, free cash flow of +736. | Reconcile profit to cash and include investing. |
| Correct accounts make every headline metric reliable. | +4.0% and −5.0% come from the same store sales. | Check the metric's definition separately from the statements. |

#### Red flags to investigate

Each is a reason to look closer, not proof of wrongdoing.

- Total sales growth far above same-store sales.
- Store count rising while total four-wall contribution is flat or falling.
- A changed same-store definition between reports.
- Payback quoted from mature stores only, or without pre-opening costs and inventory.
- Build-outs repeatedly exceeding operating cash flow, with borrowing filling the gap.

---

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> Explain how a chain can grow total sales for years while each mature store weakens, and what becomes visible when openings stop.

> [!check]- Answer & Why  
> New stores add sales that did not exist in the prior period. If those additions exceed the losses at older stores, the total rises. Same-store sales remove the additions and expose the change in the base.
>
> When openings stop, that source of added sales disappears. Only the ramp-up of recent stores and the change at existing stores remain. Spending on build-outs also falls, so free cash flow can improve even as sales growth collapses. That improvement does not show that the stores got healthier.

> [!question] B. Novel application: Lumen Optical  
> Management reports "revenue up 42.5%, same-store sales up 3%, new stores pay back in 3 years."
>
| Sales | Year 1 | Year 2 |
| --- | --- | --- |
| 18 original stores still open | 15,000 | 15,450 |
| 2 original stores closed during Year 2 | 1,000 | 150 |
| 12 new stores | 0 | 7,200 |
| **Total** | **16,000** | **22,800** |
>
> Year 2: net profit 400, operating cash flow 1,900, investing cash flow (6,000), borrowing 4,000.
>
> Each new store needs 600 of opening cash. Its contribution is 40 in year one, 120 in year two, then 200.
>
> 1. Test the same-store claim.
> 2. Test the payback claim.
> 3. Can the company fund its expansion from operations?
> 4. Predict Year 3 with no openings, if the 18 surviving stores are flat and each new store sells 720.

> [!check]- Answer & Why
>
> 1. The +3% is $(15{,}450-15{,}000)/15{,}000$, which covers survivors only. Including all 20 original stores gives $(15{,}600-16{,}000)/16{,}000=-2.5\%$. Removing closed stores from the base leaves out the weakest performers. The reported figure answers "how did survivors do?", not "how did last year's estate do?"
> 2. Cumulative position: (600), (560), (440), (240), (40), +160. Payback is $4+40/200=4.2$ years, not 3. The claim of 3 equals $600/200$, which assumes mature performance from the first day.
> 3. No. Free cash flow is $1{,}900-6{,}000=-4{,}100$. Borrowing of 4,000 covers most of it and cash falls by 100. The 400 profit does not measure cash available for expansion.
> 4. Sales are $15{,}450+12\times720=24{,}090$, growth of about **5.7%** compared with 42.5%. Investing outflow should drop sharply, leaving only spending on existing stores. If operating cash flow holds near 1,900, free cash flow turns positive. That assumption needs checking against store contribution and working capital.

---

### Retention Anchors

**Core primitives**

- **Same-store sales:** sales change across a defined base present in both periods.
- **Four-wall contribution:** store sales minus the store's own variable and fixed operating costs, before depreciation and head office in this unit.
- **New-store payback:** time for cumulative contribution to recover all opening cash.

**Causal edges**

- More openings → higher total sales, whether or not old stores improve.
- Falling store sales + fixed store costs → a larger percentage fall in contribution.
- Opening stores → cash out now → depreciation expense over later years.
- Openings stop → slower sales growth and less build-out spending.

**Boundary conditions**

- Definitions vary. Check entry age and the treatment of closed, renovated, relocated and online sales.
- A new store can take customers from a nearby old one. Its sales are then not entirely new to the chain.
- Simple payback ignores what happens after recovery and treats later money as equal to money today. Compare it with the lease term and the time until the fit-out needs replacing.
- Under IFRS 16, many store rents appear as depreciation and interest instead of a rent expense. Deduct the cash rent when rebuilding four-wall contribution.
- Four-wall contribution is not chain profit. The stores together must still cover head office, replacement spending, interest and tax.

## Subscriptions and the Leaky Bucket

## Subscriptions and the Leaky Bucket

### Advance Organizer

You have already chosen a **unit of analysis** (the thing you measure one of: an order, a store, a customer). Cash received before delivery is a liability called **deferred revenue**, and a **percentage** means nothing until you name its base.

This unit takes **one subscriber** as the unit and asks what happens to a whole crowd of them over time. A **subscription** is a charge that repeats until the customer cancels. That raises three questions a single income statement does not answer:

1. How many subscribers will this business have later?
2. How long does each one stay?
3. Is the large "annual" number in the company's announcement actually money?

> [!question] Entry Prediction  
> PitchPipe, a music-practice app, has 2,000 subscribers. Every month it gains 200 new ones and loses 5% of those it had at the start of the month. Neither figure ever changes.
>
> After several years, will the subscriber count (a) rise by about 100 every month indefinitely, (b) rise without limit but more slowly, or (c) stop near some level? If (c), what level?

> [!check]- Answer & Why  
> **(c), near 4,000.** Sign-ups stay at 200, but cancellations are a *share* of the crowd, so they rise as the crowd grows. At 4,000 subscribers, 5% is 200 leaving, exactly as many as arrive. Option (a) takes the first month's gain of 100 and wrongly holds it constant.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bucket with holes

Picture PitchPipe as a bucket. A tap pours in new sign-ups at a steady rate. Holes up the side let subscribers out, and a fuller bucket loses more.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Two buckets under identical taps. The half-filled bucket leaks less than the tap pours, so it rises. The fuller bucket leaks as much as the tap pours, so it holds steady.](Attachments/ch06_it04_v1.jpg)
*Same tap, fuller bucket, bigger leak: the level stops rising when outflow equals inflow.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

**What maps:** the tap is monthly sign-ups, the water is active subscribers, the leaks are cancellations, and the steady water line is the **ceiling**.

**Where the picture breaks:** real water pressure does not make leaks exactly proportional to the water level, while our model takes exactly the same share each month. People are also not identical drops, and some are likelier to leave than others.

#### Representational: run it month by month

The share of starting subscribers who cancel during a period is the **churn rate**:

$$
\text{monthly churn rate} = \frac{\text{cancellations during the month}}{\text{subscribers at the start of the month}}
$$

**Worked Example 1: PitchPipe** (churn 5%, sign-ups 200; table rounded to whole subscribers because these are model averages)

| Month | Opening | + Sign-ups | − Cancellations (5% of opening) | Closing | Net change |
| --- | --- | --- | --- | --- | --- |
| 1 | 2,000 | 200 | 100 | 2,100 | 100 |
| 2 | 2,100 | 200 | 105 | 2,195 | 95 |
| 3 | 2,195 | 200 | 110 | 2,285 | 90 |
| 4 | 2,285 | 200 | 114 | 2,371 | 86 |

Why each step works:

1. **Start with the opening count.** Only people already subscribed are counted as able to cancel this month.
2. **Take 5% of that count.** The leak depends on how full the bucket is.
3. **Roll forward:** opening + increases − decreases = closing. This is a running tally.
4. **Carry the closing count into the next month.** A bigger opening count means a bigger leak, so the net gain shrinks.

Run it for longer:

| After month | Subscribers | Growth over the previous 12 months |
| --- | --- | --- |
| 0 | 2,000 | (start) |
| 12 | 2,919 | 46% |
| 24 | 3,416 | 17% |
| 36 | 3,684 | 8% |
| 48 | 3,829 | 4% |

Sales effort never weakened, yet growth stalled. The **gap to 4,000** shrinks by 5% of itself each month, which halves it roughly every 14 months.

```mermaid
flowchart LR
    O["Opening subscribers"] --> N["Closing subscribers"]
    J["Sign-ups: fixed 200"] -->|add| N
    O -->|"5% of pool"| L["Cancellations: grow with pool"]
    L -->|subtract| N
    N -.->|"next month's opening"| O
```

#### Abstract: the invariant rules

Let $S$ be subscribers, $A$ monthly sign-ups and $c$ monthly churn written as a decimal.

$$
S_{\text{closing}} = S_{\text{opening}} + A - c \times S_{\text{opening}}
$$

The crowd stops changing when arrivals equal departures, $A = c \times S$. Rearranged:

$$
\text{ceiling} = \frac{A}{c} = \frac{200}{0.05} = 4{,}000
$$

**Average customer lifetime** is the mean number of months a subscriber stays. To see why it is about $1/c$, think of a hotel: if 10 guests arrive daily and each stays 3 nights, 30 are in the building. Likewise, a settled subscriber crowd equals arrivals per month × months each stays:

$$
\frac{A}{c} = A \times \text{lifetime} \quad\Rightarrow\quad \text{lifetime} \approx \frac{1}{c} = \frac{1}{0.05} = 20 \text{ months}
$$

**Faded Example**

> [!question] Complete the run  
> A recipe app has 1,000 subscribers, 90 sign-ups per month and 3% monthly churn. Find the closing count for months 1 and 2, the ceiling, and the average lifetime.

> [!check]- Answer & Why
>
> - **Month 1:** 1,000 + 90 − 30 = **1,060**.
> - **Month 2:** 1,060 + 90 − 31.8 = 1,118.2, about **1,118**. The leak uses the *new* opening count.
> - **Ceiling:** 90 / 0.03 = **3,000**, where 90 leave and 90 arrive.
> - **Lifetime:** 1 / 0.03 ≈ **33 months**.

---

### First-Principles Mechanism & Misconceptions

#### Why the ceiling exists

Inflow is a **fixed number**. Outflow is a **fixed share** of a changing number. Below the ceiling, outflow is smaller than inflow and the crowd grows. Above it, outflow is larger and the crowd shrinks. In one line:

$$
\text{net change} = c \times (\text{ceiling} - S_{\text{opening}})
$$

**Boundary conditions:**

- The ceiling holds only while sign-ups and churn stay constant. Change either and the ceiling moves.
- With zero churn there is no ceiling.
- Lifetime is an average, not a promise. At 5% churn, half of a starting group has left by about month 14, although the average stay is 20 months.
- Annual-plan subscribers usually cannot leave until renewal, so their churn must be measured when they can actually decide.

#### Misconception 1: "5% monthly churn is negligible"

> [!question] Predict  
> You start with 1,000 subscribers and add none. At 5% monthly churn, roughly what percentage is gone after 12 months: 5%, 46% or 60%?

> [!check]- Answer & Why  
> **About 46%.** Each month keeps 95% of what remains: $0.95^{12} \approx 0.54$. Multiplying 5% by 12 gives 60%, which is wrong because the base gets smaller each month.

**Repair:** always translate monthly churn into a yearly loss, a lifetime and a ceiling.

| Monthly churn | Lost in 12 months | Average lifetime | Ceiling at 200 sign-ups |
| --- | --- | --- | --- |
| 1% | 11% | 100 months | 20,000 |
| 2% | 22% | 50 months | 10,000 |
| 5% | 46% | 20 months | 4,000 |
| 10% | 72% | 10 months | 2,000 |

#### What the subscribers are "worth": MRR and ARR

**Recurring revenue** is revenue expected to repeat because subscriptions continue.

- **MRR** (monthly recurring revenue) is the monthly-equivalent subscription price of everyone active **on one date**.
- **ARR** (annual recurring revenue) is $12 \times \text{MRR}$.

Both are **snapshots projected forward**. Neither is a line on the income statement, the balance sheet or the cash-flow statement.

**Worked Example 2: one quarter, three statements**

Cadenza starts on 1 October with no cash or other balances. That day it sells 1,000 annual plans at $240, paid up front. All quarter it also holds 500 monthly subscribers at $25. It pays $120,000 of costs in cash. Assume no taxes, equipment or dividends.

| Measure at 31 December | Calculation | Amount |
| --- | --- | --- |
| MRR | 1,000 × $20 + 500 × $25 | $32,500 |
| ARR | 12 × $32,500 | $390,000 |

| Income statement (quarter) | Amount |
| --- | --- |
| Revenue: annual plans, 3 of 12 months | $60,000 |
| Revenue: monthly plans, 500 × $25 × 3 | $37,500 |
| Costs | ($120,000) |
| **Net loss** | **($22,500)** |

| Cash-flow statement, indirect method | Amount |
| --- | --- |
| Net loss | ($22,500) |
| Increase in deferred revenue (9 months still owed) | $180,000 |
| **Operating cash flow** | **$157,500** |

| Balance sheet, 31 December | Amount |
| --- | --- |
| Cash (asset) | $157,500 |
| Deferred revenue (liability) | $180,000 |
| Retained earnings (equity) | ($22,500) |

**Check:** assets $157,500 = liabilities $180,000 + equity ($22,500).

The links run like this: the net loss flows into retained earnings; the advance payments not yet earned sit in deferred revenue; and the change in deferred revenue reconciles the loss to the cash.

#### Misconception 2: "ARR is revenue or cash" and "profit is cash"

> [!question] Predict the next quarter  
> From January to March, Cadenza sells no new annual plans. The 500 monthly subscribers and $120,000 of costs are unchanged. What are ARR, net profit and operating cash flow?

> [!check]- Answer & Why
>
> - **ARR: still $390,000.** The same subscribers are active at the same prices.
> - **Net profit: still ($22,500).** Revenue is again $97,500 against $120,000 of costs.
> - **Operating cash flow: ($82,500).** Only the monthly plans pay, so $37,500 − $120,000. Equivalently, the loss of $22,500 plus a $60,000 *fall* in deferred revenue.
>
> **Refuted:** ARR and profit stayed the same while operating cash flow swung by $240,000. **Repair:** ARR is a run rate, revenue is what was delivered, and cash is what was collected.

#### Misconception 3: "Fast revenue growth proves the economics work"

Return to PitchPipe. Each subscriber pays $20 a month and causes $5 of variable cost (hosting, payment fees, support). **Contribution margin** is therefore $15. Fixed costs are $75,000 a month, taken here to include the spending that produces the 200 sign-ups.

> [!question] Predict  
> MRR starts at $40,000 and heads toward $80,000. Will PitchPipe ever make a monthly operating profit if nothing else changes?

> [!check]- Answer & Why  
> **No.** Break-even is $75,000 / $15 = **5,000 subscribers**, but the ceiling is **4,000**. Even at the ceiling it loses 4,000 × $15 − $75,000 = **$15,000 a month**.
>
> Revenue can nearly double, and operating leverage shrinks the loss as it does, but the crowd never gets large enough to cover fixed costs.

**Repair:** compare the **ceiling** with **break-even volume**. A ceiling below break-even means that time alone will not rescue the business.

#### Red flags, including in GAAP-compliant statements

**GAAP** and **IFRS** govern the financial statements. They do not define ARR or churn. Statements can follow the rules while a headline beside them still misleads.

Suppose a company starts a month with 8,000 annual subscribers, none due for renewal, and 2,000 monthly subscribers. During the month, 100 monthly subscribers cancel.

- Churn over everyone: 100 / 10,000 = **1%**
- Churn over those who could leave: 100 / 2,000 = **5%**

The first figure is correct arithmetic, but it does not tell you how subscribers behave when free to choose.

| What you see | Why it matters | What to check |
| --- | --- | --- |
| ARR far above recorded revenue | ARR is a projection from one date | Its definition; whether one-off fees are included |
| Profit is a loss but operating cash flow is positive | Advance payments may be funding operations | The change in deferred revenue; renewal dates |
| Deferred revenue falls while revenue holds | Old advance payments are being used up faster than new ones arrive | New annual sales and renewals |
| Very low churn with many annual plans | Most subscribers may have had no chance to leave | Churn among those due to decide |
| Churn divided by closing subscribers that include new sign-ups | A larger base can make churn look smaller | Recalculate on opening subscribers |

A red flag is a reason to investigate, not proof of wrongdoing. A December offer on annual plans can raise that quarter's operating cash flow quite legitimately, without raising that quarter's revenue by the same amount.

---

### Contrasting Cases

|  | A: Practice app | B: Meal-kit box | C: Business software | Non-example: furniture shop |
| --- | --- | --- | --- | --- |
| Monthly sign-ups | 200 | 600 | 10 | 200 one-time buyers |
| Monthly churn | 5% | 12% | 1% | No subscription to cancel |
| Ceiling | 4,000 | 5,000 | 1,000 | No subscriber pool |
| Average lifetime | 20 months | about 8 months | 100 months | Not defined this way |
| Recurring revenue? | Yes | Yes, while boxes keep renewing | Yes | No: a busy month is not a commitment |

- **A vs. B:** B signs up three times as many people, but its ceiling is only 25% higher. A large tap can be largely offset by large leaks.
- **B vs. C:** C looks slow, yet each subscriber stays about 12 times as long.
- **Non-example:** multiplying the furniture shop's best month by 12 does not create ARR. Nobody has agreed to keep paying.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why constant sign-ups and constant churn produce a ceiling, and why average lifetime is about $1/c$.

> [!check]- Answer & Why  
> Cancellations are $c \times S$, so they grow with the crowd until they equal sign-ups $A$. That happens at $S = A/c$. A settled crowd also equals arrivals × average stay, so $A \times L = A/c$, which gives $L = 1/c$.

> [!question] 2. Discrimination  
> A gym has 400 members paying $50 a month and 100 members who each prepaid $480 for a year. This month it also collected $3,000 in one-time joining fees. Find MRR and ARR. Does ARR tell you this year's cash?

> [!check]- Answer & Why  
> **MRR** = 400 × $50 + 100 × ($480 / 12) = $20,000 + $4,000 = **$24,000**. **ARR = $288,000.** Joining fees are excluded because they do not repeat. ARR does not give the year's cash: members may cancel or join, and prepayments arrive in lumps.

> [!question] 3. Novel transfer  
> A company has 4,500 subscribers, 150 sign-ups a month and 4% monthly churn. The price is $30, variable cost $12 and monthly fixed cost $72,000. It is profitable today. Diagnose its future, and find the highest churn that would let the ceiling reach break-even.

> [!check]- Answer & Why
>
> - **Today:** 4,500 × $18 − $72,000 = **$9,000 profit**.
> - **Ceiling:** 150 / 0.04 = **3,750**. The company is above it, so it will shrink. Month 1 is 150 − 180 = **−30**.
> - **Break-even:** $72,000 / $18 = **4,000**.
> - **At the ceiling:** 3,750 × $18 − $72,000 = **−$4,500** a month.
> - **Required churn:** 150 / c = 4,000, so c = **3.75%**, approached gradually at exactly break-even.
>
> Current profit comes from a crowd larger than present sign-ups and churn can sustain.

> [!question] 4. Spiral link  
> On 1 March a customer prepays $360 for 12 months of service, and nothing has been delivered before then. At 30 June, what are revenue to date, deferred revenue, the MRR from this customer, and the running cash effect of the payment?

> [!check]- Answer & Why  
> Four months have been delivered. **Revenue = $120**, **deferred revenue = $240**, **MRR = $30**, and cash is **up $360**. Check: the $360 asset equals the $240 liability plus $120 added to equity, before costs.

---

### Retention Anchors

**Primitives**

- **Churn rate:** cancellations divided by opening subscribers, for a stated period.
- **Average lifetime:** about $1/c$ periods.
- **Ceiling:** sign-ups per period divided by churn per period.
- **MRR / ARR:** a snapshot run rate and that rate × 12.

**Causal edges**

- More subscribers → more cancellations → smaller net gain → stall at $A/c$.
- Lower churn → longer lifetime **and** higher ceiling.
- Annual prepayment → cash now, deferred revenue now, revenue over time.
- Ceiling below break-even → no profit unless sign-ups, churn or costs and prices change.

**Refuted**

- "5% a month is small." It removes about 46% in a year.
- "ARR is money earned or received." It is neither.
- "Profit equals cash." Deferred revenue can drive them apart.
- "Growth proves the model." Check ceiling against break-even.
- "Compliant statements settle it." Check how the headline metrics are defined.

**Next Steps:** ch06.it05 asks what it costs to keep the sign-up tap running and how long a new subscriber takes to repay that spending.

## Acquisition Cost and Payback

## Acquisition Cost and Payback

### Advance Organizer

**Goal.** Work out what a company pays to win a customer, how many months that money takes to come back, and how much cash disappears in the meantime.

**Three refreshers:**

- **Subscriptions and the Leaky Bucket:** the churn rate is the share of customers lost per period, and average customer lifetime is about 1 ÷ churn rate.
- **Contribution Margin and Break-Even:** contribution is price minus variable cost, the amount a sale leaves toward fixed costs and profit.
- **Investing, Financing, and Free Cash Flow:** free cash flow is operating cash flow minus capital expenditure.

**When this applies.** Use it when a company spends money to win customers who then pay repeatedly, such as subscriptions, delivery apps, or online shops with repeat buyers.

**The puzzle to solve.** A company's revenue and customer count are both rising, yet its cash is falling. You need to tell whether the cash will come back.

> [!question] Entry Prediction  
> Brewline sells a $30 monthly coffee box. Each box costs $18 to buy, pack, ship, and charge to a card. Brewline spends $60 on sales and marketing for each new subscriber.
>
> 1. How many months until the $60 is back?
> 2. If Brewline signs up twice as many people each month, what happens to its cash in the first months?

> [!check]- Answer & Why
>
> 1. **5 months, not 2.** A box returns only $30 - 18 = 12$ dollars. The other $18 is used up delivering it.
> 2. **Cash falls faster.** Each sign-up costs $60 early and returns it $12 at a time, so more sign-ups mean more money waiting to come back.

### Conceptual Why + Worked Example

#### The three ideas

**Customer acquisition cost (CAC)** is the sales and marketing spend needed to win one new customer. *Sales and marketing* means the cost of finding and persuading buyers.

**Blended vs. paid acquisition.** Some customers arrive through paid efforts such as ads. Others are **organic**: they come through referrals, unpaid search, or word of mouth.

- **Blended CAC** divides spend by *all* new customers.
- **Paid CAC** divides spend by only the customers that paid efforts brought in.

**Acquisition payback period** is the number of months of contribution needed to recover CAC.

$$
\text{CAC} = \frac{\text{acquisition spend}}{\text{new customers}} \qquad \text{Payback months} = \frac{\text{CAC}}{\text{monthly contribution per customer}}
$$

#### Brewline's quarter (3 months)

| Item | Amount |
| --- | --- |
| Paid ads | $120,000 |
| Marketing team salaries | $45,000 |
| Marketing software and agency fees | $15,000 |
| **Total sales and marketing** | **$180,000** |
| Subscribers at start | 7,300 |
| New from paid ads | 1,500 |
| New organic | 1,500 |
| Subscribers lost | (1,200) |
| **Subscribers at end** | **9,100** |
| Price per month | $30 |
| Variable cost per box | $18 |
| Average customer lifetime | 20 months |

#### Steps 1 to 3: compute CAC

**Step 1: gather all the acquisition spend: $180,000.** *Why:* ads do not run themselves. Leaving out salaries and tools makes each customer look cheaper than it was.

**Step 2: count gross new customers: 3,000.** *Why:* the spend bought every new sign-up, including those that only replaced lost ones. Using the net increase ($9{,}100 - 7{,}300 = 1{,}800$) would mix churn into CAC.

**Step 3: divide both ways.**

$$
\text{Blended CAC} = \frac{180{,}000}{3{,}000} = \$60 \qquad \text{Paid CAC} = \frac{180{,}000}{1{,}500} = \$120
$$

*Why charge everything to paid customers:* this unit assumes the team and tools exist to run paid campaigns. If a company splits the cost differently, ask for the rule.

#### Steps 4 to 6: compute payback

**Step 4: find monthly contribution:** $30 - 18 = \$12$. *Why:* only contribution is free to repay CAC.

**Step 5: divide.**

| Basis | CAC | Payback |
| --- | --- | --- |
| Blended | $60 | $60 / 12 = 5$ months |
| Paid | $120 | $120 / 12 = 10$ months |

**The revenue trap.** $60 / 30 = 2$ months is wrong. After 2 months Brewline has collected $60 of revenue but spent $36 on boxes. Only $24 has come back, and $36 is still missing.

**Step 6: compare with customer lifetime.** Paid payback of 10 months is inside the 20-month average lifetime. The simple formula assumes the customer stays, so departures make real recovery slower than 10 months.

#### Step 7: trace it through the three statements

```mermaid
flowchart LR
    S["Acquisition spend"] --> IS["Income statement: expense up, profit down"]
    S --> CF["Cash-flow statement: operating cash flow down"]
    IS --> RE["Balance sheet: retained earnings down"]
    CF --> CASH["Balance sheet: cash down"]
    S --> NEW["New customers join"]
    NEW --> M["Contribution arrives month by month"]
    M -->|slowly refills| CASH
```

Advertising and salaries are generally expensed as they are incurred. Management may call them an "investment", but the cash leaves through **operating** cash flow, so free cash flow takes the full hit now.

#### Step 8: see the cash dip

Suppose Brewline signs 500 paid customers every month at $120 each. Assume the first $12 arrives at the end of the joining month, nobody leaves, and other fixed costs are ignored.

Each month, the spend is $500 \times 120 = \$60{,}000$. Contribution grows by $6,000 a month as customers accumulate.

| Month | Contribution | Spend | Monthly cash | Running total |
| --- | --- | --- | --- | --- |
| 1 | $6,000 | $60,000 | ($54,000) | ($54,000) |
| 3 | $18,000 | $60,000 | ($42,000) | ($144,000) |
| 6 | $36,000 | $60,000 | ($24,000) | ($234,000) |
| 10 | $60,000 | $60,000 | $0 | ($270,000) |
| 14 | $84,000 | $60,000 | $24,000 | ($210,000) |
| 19 | $114,000 | $60,000 | $54,000 | $0 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img">  
<title>Cumulative cash dip at two acquisition speeds (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="80" y1="70" x2="600" y2="70" stroke-width="1" />  
<line x1="80" y1="15" x2="80" y2="300" stroke-width="1" />  
<line x1="340" y1="70" x2="340" y2="300" stroke-width="1" stroke-dasharray="2 4" />  
<polyline stroke-width="3" points="80,70 132,110.8 184,142 236,163.6 288,175.6 314,178 340,178 392,170.8 444,154 496,127.6 548,91.6 574,70 600,46" />  
<polyline stroke-width="3" stroke-dasharray="9 5" points="80,70 132,151.6 184,214 236,257.2 288,281.2 314,286 340,286 392,271.6 444,238 496,185.2 548,113.2 574,70 600,22" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="72" y="74" text-anchor="end">0</text>  
<text x="72" y="182" text-anchor="end">-270k</text>  
<text x="72" y="290" text-anchor="end">-540k</text>  
<text x="80" y="318" text-anchor="middle">Month 0</text>  
<text x="340" y="318" text-anchor="middle">Month 10</text>  
<text x="574" y="318" text-anchor="middle">Month 19</text>  
<text x="340" y="168" text-anchor="middle">500 per month (solid)</text>  
<text x="340" y="304" text-anchor="middle">1,000 per month (dashed)</text>  
</g>  
</svg>

At 1,000 sign-ups a month, the dip doubles to $540,000. The turning points stay at months 10 and 19. This is **The Growth Trap** again: healthy-looking units can still run a company out of cash.

With a whole-number payback of $P$ months, $N$ new paid customers a month, and monthly contribution $c$:

$$
\text{Deepest dip} = N \times c \times \frac{P(P-1)}{2}
$$

For Brewline: $500 \times 12 \times 45 = \$270{,}000$. A longer payback deepens the dip much faster than in proportion.

#### Step 9: price the *extra* customers

Next quarter, Brewline doubles its spend.

| Measure | This quarter | Next quarter |
| --- | --- | --- |
| Sales and marketing | $180,000 | $360,000 |
| New paid | 1,500 | 2,400 |
| New organic | 1,500 | 1,500 |
| Blended CAC | $60 | $92.31 |
| Paid CAC | $120 | $150 |

The extra $180,000 bought only 900 extra customers:

$$
\frac{360{,}000 - 180{,}000}{3{,}900 - 3{,}000} = \$200 \text{ each, a payback of } 16.7 \text{ months}
$$

**A low blended CAC does not show that more growth will be cheap.** Organic sign-ups stayed flat, and the extra ad money bought costlier customers. The old $60 average hid a $200 price for growth.

### Faded Example

TaskHarbor sells a software subscription.

| Quarterly item | Amount |
| --- | --- |
| Sales and marketing | $480,000 |
| Customers at start | 2,000 |
| Customers lost | 100 |
| Customers at end | 2,700 |
| New customers who were organic | 300 |
| Price per month | $100 |
| Variable cost per customer per month | $20 |
| Average customer lifetime | 60 months |

> [!question] Fill the missing steps
>
> 1. New customers = end − start + lost = ______
> 2. Blended CAC = ______ and paid CAC = ______
> 3. Monthly contribution = ______
> 4. Blended payback = ______ and paid payback = ______
> 5. TaskHarbor plans to sign 200 paid customers a month at the same paid CAC. Deepest dip = ______
> 6. Which payback should guide that plan, and why?

> [!check]- Answer & Why
>
> 1. $2{,}700 - 2{,}000 + 100 = 800$. The roll-forward recovers gross sign-ups. The net increase of 700 would overstate CAC.
> 2. Blended: $480{,}000 / 800 = \$600$. Paid: $480{,}000 / 500 = \$960$.
> 3. $100 - 20 = \$80$.
> 4. Blended: $600 / 80 = 7.5$ months. Paid: $960 / 80 = 12$ months.
> 5. $200 \times 80 \times \frac{12 \times 11}{2} = \$1{,}056{,}000$, reached around months 11 and 12.
> 6. **Paid, at least.** The plan adds paid customers, and spending more does not automatically add organic ones. Extra customers may cost more than $960, so test that too. Payback is well inside 60 months, but the company still needs cash to survive the dip.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Contribution is zero or negative | There is no payback | Fix the unit before adding volume |
| Customers leave | Simple payback is too optimistic | Compare with lifetime; if payback is as long or longer, the spend is not recovered on average |
| Annual plan paid upfront | Cash returns before revenue is earned | Show cash timing separately; the unearned part is deferred revenue |
| Customers pay late | Cash returns after contribution is earned | Add the collection delay |
| Spend this period wins customers next period | CAC distorts when spend jumps or drops | Match spend to the sign-ups it produced |
| Free first boxes sit outside marketing | CAC is understated | Add them to CAC once, without counting them twice |
| Marketing also targets existing customers | CAC is overstated | Remove that spend if it is disclosed |
| Some sales commissions are recorded as an asset | The period's expense differs from its spend | Use the commissions actually incurred |

#### Statement red flags

- **Accounting compliance does not certify CAC.** Neither GAAP nor IFRS defines it. Compliant statements can sit beside a company-made CAC that leaves out salaries, so recompute it.
- **A profit jump after marketing is cut** does not prove growth was economic. The cost stops at once while existing customers keep contributing.
- **Sales and marketing rising faster than new customers** means CAC is climbing, even if revenue looks strong.

### Exit Check (Unassisted Problem & Transfer)

PetPantry sells pet food by subscription. Amounts in this table and the next are in **thousands of dollars**.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 6,000 | 10,800 |
| Cost of goods sold | 3,000 | 5,400 |
| Fulfillment and payment costs (variable) | 1,200 | 2,160 |
| Sales and marketing | 900 | 3,600 |
| General and administrative | 800 | 1,000 |
| **Operating profit** | **100** | **(1,360)** |

| Year 2 cash flow (no interest, tax, or financing) | Amount |
| --- | --- |
| Net loss | (1,360) |
| Depreciation | 100 |
| Increase in deferred revenue | 500 |
| Increase in accounts payable | 300 |
| Increase in inventory | (240) |
| **Operating cash flow** | **(700)** |
| Capital expenditure | (200) |
| **Free cash flow** | **(900)** |
| Cash: opening 2,000, closing | 1,100 |

| Unit metrics | Year 1 | Year 2 |
| --- | --- | --- |
| New paid customers | 9,000 | 24,000 |
| New organic customers | 6,000 | 6,000 |
| Monthly revenue per customer | $50 | $50 |
| Monthly churn rate | 9% | 9% |

> [!question] Unassisted problem
>
> 1. For Year 2, find blended CAC, paid CAC, and the cost of each *extra* customer compared with Year 1. Find the payback for each.
> 2. The chief executive says: "Revenue is up 80%. CAC pays back in 8 months and customers stay about 11. Double the spend." Judge this.
> 3. Why is the free cash outflow smaller than the operating loss? Does that improve acquisition payback?
> 4. A separate new program would add 1,000 paid customers a month at $180 each. Ignoring churn for the dip calculation, can current cash carry it?

> [!check]- Answer & Why  
> **1.** Contribution margin is $(10{,}800 - 5{,}400 - 2{,}160)/10{,}800 = 30\%$, so each customer contributes $15 a month.
>
| Basis | CAC | Payback |
| --- | --- | --- |
| Blended | $3{,}600{,}000/30{,}000 = \$120$ | 8 months |
| Paid | $3{,}600{,}000/24{,}000 = \$150$ | 10 months |
| Extra | $2{,}700{,}000/15{,}000 = \$180$ | 12 months |
>
> **2.** Reject it. Average lifetime is $1/0.09 \approx 11.1$ months. The extra customers need 12 months, so on average they leave before repaying their cost. The 8-month figure leans on organic customers. Revenue rose 80% while operating profit swung from $100,000 to a $1,360,000 loss.
>
> **3.** Depreciation is non-cash, customers prepaid, and PetPantry had not yet paid some bills. Inventory and capital expenditure partly offset these. None of it changes what a customer costs or contributes. Prepaid orders still have to be filled.
>
> **4.** No. With $P = 12$, the program's dip is $1{,}000 \times 15 \times 66 = \$990{,}000$. If the current outflow of $75,000 a month also continues, 11 months uses another $825,000. The total, $1,815,000, exceeds $1,100,000 in cash. Churn would make it worse, and this program may never recover its spend.

> [!question] Transfer: an online grocer  
> A grocer's revenue has tripled. It spent $90,000 to win 2,000 shoppers. An average order is $40. Per order, goods cost $28, picking and delivery $7, payment fees $1, and discounts $1. Shoppers order twice a month, and 15% leave each month.
>
> Does the growth show that the units work?

> [!check]- Answer & Why  
> **No.**
>
> - CAC is $90{,}000/2{,}000 = \$45$.
> - Contribution per order is $40 - 28 - 7 - 1 - 1 = \$3$, or $6 a month.
> - Payback is $45/6 = 7.5$ months.
> - Average lifetime is $1/0.15 \approx 6.7$ months.
>
> The average shopper leaves before repaying the acquisition cost. Using revenue would give $45/80 \approx 0.6$ months, which looks excellent and is badly wrong. Higher contribution per order, cheaper acquisition, or longer retention would have to come before faster growth.

### Retention Anchors

**Decision triggers**

- "We are growing fast" → ask for CAC, contribution, and payback.
- "Our CAC is low" → ask whether it is blended, and what the extra customers cost.
- "It pays back quickly" → check that the figure uses contribution, then compare it with lifetime.
- "We will spend more" → compare the cash dip with cash on hand and existing cash burn.

**Invariants**

- Payback divides by **contribution**, never revenue.
- Faster acquisition at the same CAC and contribution deepens the dip.
- Profit, cash, and unit economics answer different questions. Read all three.

**Common traps**

- Counting net customer growth as new customers.
- Leaving salaries or sign-up giveaways out of CAC.
- Treating prepaid cash as if it were already earned.
- Treating a short payback as proof the company can afford the wait.

## Lifetime Value and Its Fragile Assumptions

## Lifetime Value and Its Fragile Assumptions

### Advance Organizer

**Goal.** Estimate what one subscriber is worth, compare that with the cost of winning them, and test how far the answer moves when an assumption changes.

**What you already have:**

- **Leaky bucket:** subscribers leave at a monthly **churn rate**, and average customer lifetime in months is $1 \div \text{churn}$.
- **Acquisition cost and payback:** **customer acquisition cost (CAC)** is what you spend to win one customer, and payback is CAC divided by monthly contribution per customer.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Undiscounted lifetime value (LTV)** | Total contribution expected from one customer over their whole stay. "Undiscounted" means a dollar arriving years from now counts the same as a dollar today. Adjusting for that waiting time is left to Fin 02. |
| **LTV-to-CAC ratio** | LTV ÷ CAC: dollars of lifetime contribution per dollar spent winning a customer. |
| **Assumption sensitivity** | How much an answer moves when you change one input and hold the others still. |

**When to use this:** a business with repeat payments, where monthly contribution and churn are reasonably steady.

> [!question] Entry Prediction  
> BrewPost, an invented coffee subscription, charges $50 a month. Its founder says: "We made a $10,000 net profit in November. Each subscriber is worth $1,250 and costs $200 to win, so our ratio is 6.25. We should buy more ads."
>
> Predict: (a) Did cash rise or fall in November? (b) What looks suspicious about $1,250?

> [!check]- Answer & Why  
> **(a)** Profit alone cannot tell you. Here cash **fell by $75,000**, because money went into coffee stock and equipment.
>
> **(b)** $1,250 equals $\$50 \div 0.04$. It uses **revenue**, as if coffee and delivery were free. It also assumes 4% churn, which you have not yet checked against the records.

### Conceptual Why + Worked Example

#### Why the formula works

Each month a subscriber stays, the business keeps the **contribution**: price minus the variable costs of serving that subscriber. A subscriber stays $1 \div \text{churn}$ months on average. Multiply the two:

$$
\text{LTV} = \text{monthly contribution} \times \frac{1}{\text{monthly churn}} = \frac{\text{monthly contribution}}{\text{monthly churn}}
$$

Use contribution, not revenue. Money paid out for beans and postage cannot repay advertising.

#### The evidence: November 2026

**Income statement** (no interest or tax this month)

| Line | Amount | Cost behavior |
| --- | --- | --- |
| Revenue (10,000 × $50) | $500,000 |  |
| Coffee, cost of goods sold ($18 each) | (180,000) | Variable |
| **Gross profit** | **320,000** |  |
| Packing and delivery ($9 each) | (90,000) | Variable |
| Payment fees and support ($3 each) | (30,000) | Variable |
| Advertising | (160,000) | Spent to acquire |
| Salaries, rent, software | (25,000) | Fixed |
| Depreciation | (5,000) | Fixed, non-cash |
| **Net profit** | **10,000** |  |

**Cash-flow statement**

| Line | Amount |
| --- | --- |
| Net profit | $10,000 |
| Add back depreciation | 5,000 |
| Inventory increased | (60,000) |
| Accounts payable increased | 10,000 |
| **Operating cash flow** | **(35,000)** |
| Equipment bought (investing) | (40,000) |
| Financing | 0 |
| **Change in cash** | **(75,000)** |

**Balance sheet**

| Item | Oct 31 | Nov 30 |
| --- | --- | --- |
| Cash | $300,000 | $225,000 |
| Inventory | 120,000 | 180,000 |
| Equipment, net | 200,000 | 235,000 |
| **Total assets** | **620,000** | **640,000** |
| Accounts payable | 100,000 | 110,000 |
| Equity | 520,000 | 530,000 |
| **Liabilities + equity** | **620,000** | **640,000** |

**Links to check:** profit of $10,000 raises equity from $520,000 to $530,000. The cash-flow statement takes cash from $300,000 to $225,000. Both sides of the balance sheet agree.

**Unit metrics:** 10,000 subscribers billed at the start of November; 500 cancelled; 800 joined (500 through ads, 300 by word of mouth), with first bills in December.

#### Step 1: Find monthly contribution

$$
\$50 - \$18 - \$9 - \$3 = \$20
$$

*Why:* these three costs rise with each subscriber served. Fixed costs do not, and advertising belongs in CAC.

#### Step 2: Measure churn

$$
500 \div 10{,}000 = 5\% \text{ per month}
$$

*Why:* use what the records show, not the 4% on the founder's slide.

#### Step 3: Compute lifetime value

$$
\text{LTV} = \$20 \div 0.05 = \$400
$$

*Why:* the average stay is 20 months, at $20 a month.

Picture 100 subscribers leaking out at 5% a month:

| Month | Still paying (average) | Contribution that month |
| --- | --- | --- |
| 1 | 100 | $2,000 |
| 2 | 95 | $1,900 |
| 3 | 90.25 | $1,805 |
| Every month, continuing without end | Shrinks by 5% each time | **Total approaches $40,000** |

That is $400 per starting subscriber. It arrives slowly: repeating the 5\% shrinkage shows only about $184 of the $400 arrives in the first 12 months.

#### Step 4: Choose the acquisition cost that fits the decision

- **Blended CAC** (all new customers): $\$160{,}000 \div 800 = \$200$
- **Paid CAC** (ad-won customers only): $\$160{,}000 \div 500 = \$320$

*Why paid:* the decision is whether to buy **more ads**. Word-of-mouth customers make the average look cheap, but extra ad money does not necessarily bring more of them. We assume all advertising spend went to winning the 500.

#### Step 5: Form the ratio

$$
\frac{\text{LTV}}{\text{CAC}} = \frac{\$400}{\$320} = 1.25
$$

**Cross-check:** payback is $\$320 \div \$20 = 16$ months, and lifetime is 20 months. So $20 \div 16 = 1.25$.

Here is how the founder's 6.25 shrinks as each input is repaired:

| Version | Monthly amount | Churn | CAC | LTV | Ratio |
| --- | --- | --- | --- | --- | --- |
| Founder's slide | $50 revenue | 4\% | $200 | $1,250 | 6.25 |
| Use contribution | $20 | 4\% | $200 | $500 | 2.50 |
| Use measured churn | $20 | 5\% | $200 | $400 | 2.00 |
| Use paid CAC | $20 | 5\% | $320 | $400 | **1.25** |

```mermaid
flowchart LR
    P["Price $50"] --> M["Monthly contribution $20"]
    V["Variable costs $30"] --> M
    M --> L["Lifetime value $400"]
    C["Monthly churn 5%"] --> L
    L --> R["Ratio 1.25"]
    A["Paid CAC $320"] --> R
    X["Fixed costs, equipment, stock"] -. "left out of ratio" .-> R
    X --> K["Cash balance"]
```

#### Step 6: Shake the churn assumption

Hold contribution at $20 and paid CAC at $320.

| Monthly churn | Lifetime (months) | LTV | Ratio |
| --- | --- | --- | --- |
| 3% | 33.3 | $667 | 2.08 |
| 4% | 25.0 | $500 | 1.56 |
| **5%** | **20.0** | **$400** | **1.25** |
| 6% | 16.7 | $333 | 1.04 |
| 7% | 14.3 | $286 | 0.89 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Curve showing the ratio falling steeply, then more gently, as monthly churn rises from 2 to 10 percent">  
<title>BrewPost ratio against monthly churn (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="70" y="14">LTV ÷ paid CAC against monthly churn (svg_diagram)</text>  
<path d="M70 25 V300 H610" fill="none" stroke="currentColor" />  
<text x="58" y="304" text-anchor="end">0</text>  
<text x="58" y="224" text-anchor="end">1</text>  
<text x="58" y="144" text-anchor="end">2</text>  
<text x="58" y="64" text-anchor="end">3</text>  
<text x="70" y="319" text-anchor="middle">2%</text>  
<text x="205" y="319" text-anchor="middle">4%</text>  
<text x="340" y="319" text-anchor="middle">6%</text>  
<text x="475" y="319" text-anchor="middle">8%</text>  
<text x="610" y="319" text-anchor="middle">10%</text>  
<text x="340" y="345" text-anchor="middle">monthly churn</text>  
<line x1="70" y1="220" x2="610" y2="220" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="610" y="212" text-anchor="end">ratio = 1</text>  
<polyline points="70,50 103.75,100 137.5,133.3 171.25,157.1 205,175 272.5,200 340,216.7 407.5,228.6 475,237.5 542.5,244.4 610,250" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="70" cy="50" r="4" />  
<text x="80" y="50">2%: 3.13</text>  
<circle cx="205" cy="175" r="4" />  
<text x="212" y="167">4%: 1.56</text>  
<circle cx="272.5" cy="200" r="5" />  
<text x="280" y="191">today, 5%: 1.25</text>  
<circle cx="356.9" cy="220" r="4" />  
<line x1="356.9" y1="224" x2="356.9" y2="260" stroke="currentColor" />  
<text x="356.9" y="275" text-anchor="middle">6.25%: 1.00</text>  
</g>  
</svg>

*Why the curve bends:* churn is in the **denominator**. Doubling churn halves LTV. One percentage point matters most when churn is low: moving from 2% to 3% cuts LTV by a third, while moving from 9% to 10% cuts it by a tenth.

The ratio equals 1 when $\text{churn} = \$20 \div \$320 = 6.25\%$. Just 1.25 points above today's churn, lifetime contribution only repays the ads and leaves nothing for fixed costs.

#### Step 7: Return to the three statements

- **Profit is not cash.** A $10,000 profit came with a $75,000 fall in cash.
- **Time runs short.** If November repeated, $225,000 ÷ $75,000 gives **3 months of runway**, against a 16-month payback.
- **Growth does not rescue the case.** Subscribers rose 3%, to 10,300, but a larger count does not show that each ad-won customer earns enough.

**Diagnosis:** contribution is positive, but the margin over paid CAC is thin and cash is tight. "Buy more ads" is not supported.

LTV is also not a line on any of these statements. GAAP and IFRS set rules for financial statements, but they set no LTV formula. Statements can follow those rules while a founder's slide uses revenue, a hopeful churn figure, and the cheapest CAC.

### Faded Example

FitLoop, a fitness app, reports for one month:

| Item | Value |
| --- | --- |
| Subscribers billed at start | 4,000 |
| Cancellations | 240 |
| Revenue | $120,000 |
| Total variable costs | $48,000 |
| Advertising | $45,000 |
| New subscribers from ads | 250 |
| New subscribers from referrals | 50 |

> [!question] Complete steps 3 to 5
>
> 1. Contribution: $(\$120{,}000 - \$48{,}000) \div 4{,}000 = \$18$
> 2. Churn: $240 \div 4{,}000 = 6\%$
> 3. LTV = ______
> 4. Paid CAC = ______ and ratio = ______
> 5. Ratio at 4% churn = ______ and at 8% churn = ______

> [!check]- Answer & Why  
> 3. $\$18 \div 0.06 = \$300$. Contribution is collected over an average of about 16.7 months.  
> 4. $\$45{,}000 \div 250 = \$180$, so the ratio is $\$300 \div \$180 = 1.67$. Referrals are excluded because the question is what ad money buys. Including them would give CAC of $150 and a ratio of 2.00.  
> 5. At 4%: $\$450 \div \$180 = 2.50$. At 8%: $\$225 \div \$180 = 1.25$. The same business looks twice as good at one end of this range as at the other.

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to do |
| --- | --- | --- |
| Churn differs between early and later months of a subscription | One churn figure no longer describes the average stay | Do not trust a single $m \div c$ figure |
| Company has a short history | A long lifetime is a projection nobody has yet observed | Show the ratio at several churn rates |
| Churn is near zero | LTV becomes enormous; at 1% it assumes a 100-month average stay | Question the horizon |
| Contribution is zero or negative | More customers cannot repay CAC, and losses can grow with revenue | Fix price or variable cost first |
| Price or cost changes | BrewPost cutting price 10%, to $45, lowers contribution to $15 and LTV by **25%** (costs held fixed) | Test contribution as well as churn |
| Time units are mixed | Annual contribution divided by monthly churn inflates LTV twelvefold | Use monthly with monthly |
| Money arrives far in the future | Undiscounted LTV treats late dollars like today's | Read it as generous; see Fin 02 |

**A high ratio does not prove health.** It leaves out fixed costs, equipment, money tied up in inventory, debt payments, and how soon cash runs out. You may hear that 3 is a "good" ratio. Treat that as a rule of thumb, not a pass mark.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> LedgerLite sells bookkeeping software. In one month:
>
| Item | Value |
| --- | --- |
| Subscribers billed at start | 2,000 |
| Cancellations | 60 |
| New subscribers (90 of them from ads) | 150 |
| Revenue | $160,000 |
| Variable costs | (40,000) |
| Advertising | (72,000) |
| Fixed salaries and rent | (110,000) |
>
> Cash at month-end is $310,000, and cash fell by the same amount as this month's loss.
>
> Find LTV, paid CAC, the ratio, and the ratio at 5% churn. Should the company increase ad spending?

> [!check]- Answer & Why
>
> - Contribution: $(\$160{,}000 - \$40{,}000) \div 2{,}000 = \$60$
> - Churn: $60 \div 2{,}000 = 3\%$
> - LTV: $\$60 \div 0.03 = \$2{,}000$
> - Paid CAC: $\$72{,}000 \div 90 = \$800$
> - Ratio: $2.5$. At 5% churn, LTV is $1,200 and the ratio is $1.5$.
>
> **Judgment:** do not increase spending on this evidence. The loss is $\$160{,}000 - \$40{,}000 - \$72{,}000 - \$110{,}000 = -\$62{,}000$. Runway is $\$310{,}000 \div \$62{,}000 = 5$ months, while payback is $\$800 \div \$60 \approx 13.3$ months. Each customer may repay their CAC eventually, but the company may run out of cash first.

> [!question] Transfer: a new setting  
> HomeWatch is a 9-month-old home-camera service. Each new customer gets a free camera costing $60 and takes $100 of ads to win. Monthly contribution is $8 and monthly churn is 2%.
>
> Its slide says: "Annual contribution of $96 ÷ 2\% = $4,800. Divided by $100, our ratio is 48."
>
> Correct the ratio, test it at 4% churn, and name what remains uncertain.

> [!check]- Answer & Why
>
> - **Time units:** use monthly contribution with monthly churn: $\$8 \div 0.02 = \$400$.
> - **Full acquisition cost:** the camera is spent only to win the customer, so CAC is $\$100 + \$60 = \$160$.
> - **Ratio:** $\$400 \div \$160 = 2.5$. At 4% churn it is $\$200 \div \$160 = 1.25$.
> - **Uncertainty:** 2% churn implies a 50-month average stay from a company only 9 months old. Payback is $\$160 \div \$8 = 20$ months, also longer than the company has existed. The ratio is a projection, not a demonstrated result.

### Retention Anchors

**Decision triggers**

- "Each customer is worth..." → Ask: revenue or contribution?
- "Our churn is..." → Ask: measured over what period, and what if it is higher?
- "Our acquisition cost is..." → Ask: blended or paid, and what is missing from it?
- "The ratio is high, so spend more" → Check payback, runway, and all three statements.

**Invariants**

- $\text{LTV} = \text{monthly contribution} \div \text{monthly churn}$
- $\text{LTV} \div \text{CAC} = \text{average lifetime} \div \text{payback period}$, using the same contribution and CAC
- Doubling churn halves LTV.

**Error traps**

- Revenue in place of contribution
- A target churn in place of measured churn
- Blended CAC used to justify more ads
- A high ratio read as proof of cash or business health

## Cohorts: The Growth Mirage

## Cohorts: The Growth Mirage

### Advance Organizer

**Where you are:** Chapter 6 of 9, unit 41 of 53. You can already analyze one order, one store and one subscriber. Now you follow *groups* of customers through time.

**What you bring:**

- **Lifetime value:** the total contribution (revenue minus variable costs) expected from a customer rests on fragile assumptions, especially how long they stay.
- **Same-store sales:** comparing only stores open in both periods stops new openings from hiding weakness in old ones.
- **The growth trap:** growth can consume cash because spending comes before the money it brings back.
- **The leaky bucket:** subscribers pour in at the top while cancellations (churn) drain out the bottom.

**The problem this unit solves:** A company's revenue more than doubled. Is the business healthy, or is it pouring water faster into a leaking bucket?

> [!question] Entry Prediction  
> Kettle Box sells meal kits by subscription. All figures are in thousands of dollars.
>
|  | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 500 | 1,050 | 2,125 |
| Customer acquisition spending | 200 | 400 | 800 | 1,600 |
>
> Variable costs are 60% of revenue, and fixed overhead is 300 a year. In 2027, management **stops all acquisition spending**. Which happens?
>
> - **A.** Revenue keeps rising, and losses continue.
> - **B.** Revenue stays about flat, and losses disappear.
> - **C.** Revenue falls sharply, and the loss turns into a profit.
> - **D.** Revenue falls sharply, and the loss gets bigger.
>
> Write down your choice and one sentence of reasoning.

> [!check]- Answer & Why  
> **C**, given the customer behavior revealed below. Revenue halves to 1,062.5, and a loss of 1,050 becomes a profit of 125.
>
> **Why:** The big acquisition cost vanishes at once, while existing customers leave gradually enough to still provide revenue in 2027. The profit does not show that the business became healthy. The total revenue line cannot tell you any of this, so you need to split it apart.

---

### Concrete-to-Abstract Model

#### Step 1: What the income statement shows

| Kettle Box ($ thousands) | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 500 | 1,050 | 2,125 |
| Variable costs (60%) | (120) | (300) | (630) | (1,275) |
| **Contribution margin** | **80** | **200** | **420** | **850** |
| Acquisition spending | (200) | (400) | (800) | (1,600) |
| Fixed overhead | (300) | (300) | (300) | (300) |
| **Operating profit (loss)** | **(420)** | **(500)** | **(680)** | **(1,050)** |

A hopeful reader says: "Revenue is up more than tenfold. The loss was 210% of revenue in 2023 and only about 49% in 2026. Keep growing and profit will come."

Both facts are correct. The conclusion does not follow from them.

#### Step 2: Split revenue by when customers arrived

A **customer cohort** is a group of customers who first bought in the same period. You follow that group over time and **never add newcomers to it**.

To keep the arithmetic clean, assume each cohort joins at the start of its year.

| Cohort (year joined) | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| 2023 | 200 | 100 | 50 | 25 |
| 2024 |  | 400 | 200 | 100 |
| 2025 |  |  | 800 | 400 |
| 2026 |  |  |  | 1,600 |
| **Total revenue** | **200** | **500** | **1,050** | **2,125** |

Read the table in two directions:

- **Down a column:** all cohorts add up to that year's revenue.
- **Across a row:** you see the life of one group. Every group here loses half its revenue each year.

To compare cohorts fairly, compare them **at the same age**: first year with first year, second year with second year.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Stacked bars of revenue by cohort (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Revenue by cohort (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="20" y="22" fill="`#111111`" font-weight="bold">Revenue by cohort, thousands (svg_diagram)</text>  
<rect x="24" y="44" width="14" height="14" fill="`#1b4965`" /><text x="45" y="56" fill="`#111111`">2023 cohort</text>  
<rect x="24" y="66" width="14" height="14" fill="`#2a9d8f`" /><text x="45" y="78" fill="`#111111`">2024 cohort</text>  
<rect x="24" y="88" width="14" height="14" fill="`#e9c46a`" /><text x="45" y="100" fill="`#111111`">2025 cohort</text>  
<rect x="24" y="110" width="14" height="14" fill="`#e76f51`" /><text x="45" y="122" fill="`#111111`">2026 cohort</text>  
<line x1="60" y1="290" x2="600" y2="290" stroke="`#333333`" />  
<rect x="90" y="266" width="80" height="24" fill="`#1b4965`" />  
<rect x="220" y="278" width="80" height="12" fill="`#1b4965`" /><rect x="220" y="230" width="80" height="48" fill="`#2a9d8f`" />  
<rect x="350" y="284" width="80" height="6" fill="`#1b4965`" /><rect x="350" y="260" width="80" height="24" fill="`#2a9d8f`" /><rect x="350" y="164" width="80" height="96" fill="`#e9c46a`" />  
<rect x="480" y="287" width="80" height="3" fill="`#1b4965`" /><rect x="480" y="275" width="80" height="12" fill="`#2a9d8f`" /><rect x="480" y="227" width="80" height="48" fill="`#e9c46a`" /><rect x="480" y="35" width="80" height="192" fill="`#e76f51`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="130" y="259">200</text><text x="260" y="223">500</text><text x="390" y="157">1,050</text><text x="520" y="29">2,125</text>  
<text x="130" y="310">2023</text><text x="260" y="310">2024</text><text x="390" y="310">2025</text><text x="520" y="310">2026</text>  
</g>  
</svg>

Each color **shrinks** from left to right. The bar grows only because each new color on top is twice the size of the last.

#### Step 3: Measure what existing customers do

**Net revenue retention (NRR)** asks: of the revenue that last year's customers produced, how much do *those same customers* produce this year?

$$
\text{NRR} = \frac{\text{this year's revenue from customers you had last year}}{\text{last year's revenue from those customers}}
$$

It includes cancellations, smaller orders, and expansion (existing customers buying more). It **excludes new customers**.

For Kettle Box in 2026:

$$
\text{NRR} = \frac{25 + 100 + 400}{50 + 200 + 800} = \frac{525}{1{,}050} = 50\%
$$

Revenue grew about 102% while existing-customer revenue fell by 50%. NRR can exceed 100%, which means expansion more than replaces what was lost.

#### Step 4: See the mask

**New sales masking decay** means that revenue from newcomers is large enough to hide the shrinking revenue of existing customers.

```mermaid
flowchart LR
    A["2025 revenue: 1,050"] -->|"NRR 50%"| B["Kept in 2026: 525"]
    A -->|"decay"| L["Lost: 525"]
    S["Acquisition spending: 1,600"] -->|"buys"| N["2026 cohort: 1,600"]
    B --> C["2026 revenue: 2,125"]
    N --> C
    C -->|"NRR 50% again"| H["2027 loses 1,062.5 before any new sales"]
```

This is a roll-forward, like the ones you built for retained earnings and cash:

$$
\text{Revenue this year} = (\text{Revenue last year} \times \text{NRR}) + \text{New-cohort revenue}
$$

**What always holds under these definitions:** revenue grows only if new-cohort revenue exceeds the revenue lost from existing customers. A bigger company with the same NRR has a **bigger hole to refill** every year.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: Does a cohort ever pay back?

**Step 1: Turn the cohort's revenue into contribution.**  
The 2023 cohort cost 200 to acquire. Contribution is 40% of its revenue.

| 2023 cohort | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 100 | 50 | 25 |
| Contribution (40%) | 80 | 40 | 20 | 10 |
| Running total | 80 | 120 | 140 | **150** |

*Why contribution?* Revenue spent on food and delivery is not available to repay acquisition spending.

**Step 2: Look past the table.**  
Assume revenue keeps halving. The sum 1 + 0.5 + 0.25 + 0.125 + … gets ever closer to 2 but never passes it. Lifetime revenue therefore approaches 400, and lifetime contribution approaches 160.

*Why this matters:* 160 is less than the 200 spent. This cohort **never pays back**, even before any fixed overhead. Its lifetime value to acquisition cost ratio is $160 / 200 = 0.8$.

**Step 3: Scale it up.**  
The 2026 cohort cost 1,600 and on the same pattern returns at most 1,280.

*Why this matters:* Each acquisition dollar returns 80 cents. Faster growth destroys more money.

**Step 4: Test the fragile assumption.**  
Let $r$ be the share of revenue kept each year. Lifetime revenue is the first-year amount divided by $(1-r)$. Contribution just equals spending when:

$$
\frac{0.40}{1-r} = 1 \quad\Rightarrow\quad r = 60\%
$$

*Why this matters:* The verdict depends on retention. Above 60% the cohort eventually pays back, and below 60% it does not.

**Step 5: Stop acquisition in 2027.**

| ($ thousands) | 2026 | 2027 | 2028 |
| --- | --- | --- | --- |
| Revenue | 2,125 | 1,062.5 | 531.25 |
| Contribution (40%) | 850 | 425 | 212.5 |
| Acquisition spending | (1,600) | 0 | 0 |
| Fixed overhead | (300) | (300) | (300) |
| **Operating profit (loss)** | **(1,050)** | **125** | **(87.5)** |

*Why profit appears, then vanishes:* Stopping acquisition removes a cost immediately. The cohorts then keep decaying, and soon their contribution cannot cover fixed overhead.

#### Profit is still not cash

The case above assumes customers pay on delivery. Now suppose some pay in advance, creating **deferred revenue** (a liability for kits still owed). Say that balance falls from 200 to 100 during 2027.

Ignoring other balance changes, interest and taxes:

$$
\text{Operating cash flow} = 125 + (100 - 200) = 25
$$

The income statement shows a profit of 125, but operations bring in only 25 of cash. Customers had paid earlier for some of 2027's revenue.

#### Faded Practice

> [!question] Hold spending flat instead  
> Kettle Box spends 1,600 on acquisition in both 2027 and 2028. Each new cohort brings 1,600 in its first year, and every cohort keeps 50% thereafter.
>
> 1. *(Done for you)* Revenue kept in 2027 = 2,125 × 50% = 1,062.5.
> 2. Find 2027 total revenue and its percentage growth.
> 3. Find 2027 operating profit or loss.
> 4. Repeat steps 1 to 3 for 2028.
> 5. At what revenue level would growth stop?

> [!check]- Answer & Why
>
|  | 2027 | 2028 |
| --- | --- | --- |
| Kept revenue | 1,062.5 | 1,331.25 |
| New cohort | 1,600 | 1,600 |
| Total revenue | 2,662.5 | 2,931.25 |
| Growth | 25.3% | 10.1% |
| Contribution (40%) | 1,065 | 1,172.5 |
| Operating loss (after 1,600 and 300) | (835) | (727.5) |
>
> Growth stops when the revenue lost equals the new revenue: $50\% \times R = 1{,}600$, so $R = 3{,}200$.
>
> **Why:** Spending held flat does not mean growth held steady. The hole gets larger while the refill stays the same size. Even at 3,200, the loss is 1,280 − 1,600 − 300 = (620).

#### Misconception Repair

**Misconception 1: "High revenue growth validates unit economics."**

Kettle Box grew fast *and* recovered at most 80 cents per acquisition dollar. Growth shows that revenue is being added. It does not show what that revenue cost or how long it lasts. Every income statement line can be correctly recorded while this remains true.

**Misconception 2: "A company-wide average describes every cohort."**

Ledgerly sells bookkeeping software by subscription.

| Group | Last year | Same group, this year | NRR |
| --- | --- | --- | --- |
| Older cohort | 600 | 660 | **110%** |
| Newer cohort | 400 | 240 | **60%** |
| Company | 1,000 | 900 | **90%** |

No group behaves like the 90% company figure. One is expanding and the other is collapsing.

The average also depends on the mix. If last year's revenue had been 200 older and 800 newer, the same two rates would give (220 + 480) / 1,000 = **70%**. Always ask which cohorts are inside an average, and how large each one is.

---

### Exit Check (Production & Transfer)

> [!question] A new company: TidyDesk  
> TidyDesk sells office software by subscription. Contribution margin is 70%. Customers prepay for a year. Figures are in thousands of dollars.
>
| Cohort | Acquisition cost | 2024 revenue | 2025 revenue | 2026 revenue |
| --- | --- | --- | --- | --- |
| 2024 | 300 | 300 | 270 | 243 |
| 2025 | 900 |  | 600 | 300 |
| 2026 | 2,000 |  |  | 1,200 |
| **Total** |  | **300** | **870** | **1,743** |
>
> The chief executive says: "Revenue doubled, so our customer economics are proven."
>
> 1. Calculate 2026 revenue growth and NRR.
> 2. Does each of the 2024 and 2025 cohorts pay back? Assume each keeps its observed retention rate.
> 3. Acquisition stops in 2027. Predict revenue, assuming the 2026 cohort behaves like the 2025 cohort.
> 4. Would you expect operating cash flow in 2027 to be above or below operating profit? Explain.
> 5. In two or three sentences, explain to the chief executive why the claim fails.

> [!check]- Answer & Why  
> **1. Growth and NRR**  
> Growth = (1,743 − 870) / 870 ≈ **100%**.  
> NRR = (243 + 300) / (270 + 600) = 543 / 870 ≈ **62%**.  
> *Why:* NRR excludes the 2026 cohort and weights the other cohorts by their dollars. A simple average of 90% and 50% would wrongly give 70%.
>
> **2. Payback**  
> The **2024 cohort pays back** in its second year: contribution of 210 + 189 = 399, which exceeds 300.  
> The **2025 cohort never does** at 50% retention: lifetime revenue approaches 600 × 2 = 1,200, and 70% of that is 840, which is below 900.  
> *Why:* The newer cohort cost more relative to its first-year revenue *and* decays faster.
>
> **3. 2027 revenue**  
> (243 × 90%) + (300 × 50%) + (1,200 × 50%) = 218.7 + 150 + 600 = **968.7**, a fall of about **44%**.  
> *Why:* No new cohort arrives to cover the decay. The 2026 retention rate is an assumption, since that cohort has no second year yet.
>
> **4. Cash versus profit**  
> Expect operating cash flow **below** operating profit, other things equal. With no new customers and shrinking renewals, advance payments received are smaller than the prepaid revenue being earned, so deferred revenue falls.
>
> **5. The explanation**  
> "Our revenue doubled because we bought a much larger new cohort, while existing customers' revenue fell 38%. The 2024 cohort pays back, but the 2025 cohort does not on its current path, and we do not yet know how 2026 will behave."

---

### Retention Anchors

**Core primitives**

- **Customer cohort:** customers who started in the same period, followed with no newcomers added.
- **Net revenue retention:** this year's revenue from last year's customers, divided by their revenue last year.
- **New sales masking decay:** total revenue rises even though existing cohorts shrink.

**Causal edges**

- More acquisition spending → larger new cohorts → higher total revenue, **even if each cohort loses money**.
- NRR below 100% → a hole that must be refilled before any growth.
- Spending slows → less new revenue to cover decay → growth slows or reverses.
- Spending stops → profit may improve briefly while the revenue base shrinks.
- Deferred revenue shrinks → operating cash flow is pulled below profit.

**Boundary conditions**

- Decay alone does not prove bad economics. A shrinking cohort can still repay its cost.
- Judge payback with **contribution**, not revenue, and remember that overhead still has to be covered afterward.
- Young cohorts have short histories, so their lifetime value is an assumption.
- A cohort that joins partway through a year has a partial first year, which can distort comparisons.
- Ask four questions of any growth story: **What did each cohort cost? What does it keep? Does it pay back? What happens when spending slows?**

## Chapter 6 Synthesis: Unit Economics: Retail and Subscription Breakdowns

The whole chapter asks one question: **does one more unit earn back what it costs, soon enough, and are there enough units to cover everything else?** The unit might be an order, a store, a subscriber or a cohort.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Choose the unit: order, store, customer, cohort"] --> A["Assign costs by what causes them"]
    A --> C["Contribution per unit"]
    C --> S{"Contribution above zero?"}
    S -->|"No"| L["More volume deepens the loss"]
    S -->|"Yes"| N["Number of units x contribution"]
    N --> P["Operating result after shared costs and acquisition spending"]

    O["Opening or acquisition cost"] --> PB["Payback"]
    C --> PB
    CH["Churn or revenue decay"] --> LT["Lifetime"]
    LT --> LTV["Lifetime value"]
    C --> LTV
    PB --> V{"Recovered within the unit's life?"}
    LT --> V

    CH --> CE["Subscriber ceiling: sign-ups / churn"]
    CE --> N
    CH --> CO["Older cohorts shrink"]
    NEW["New stores or new cohorts"] --> G["Headline growth"]
    CO --> G
    G -.->|"can hide"| W["Weak existing units"]

    O --> CASH["Cash timing"]
    PRE["Prepayments, stretched payables, new shares"] --> CASH
    CASH -.->|"differs from"| P
```

### Side-by-Side Discrimination Table

In this chapter's notes, the letter $c$ stands for contribution in one unit and for churn in another. Below, both are written as words.

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Gross margin **B:** Contribution | Judging price against cost of goods | Asking whether one more order or customer pays | Ignoring shipping, returns and card fees |
| **A:** Total sales growth **B:** Same-store sales | Measuring how big the chain has become | Asking whether existing stores are improving | Openings hide decline |
| **A:** Four-wall contribution **B:** Chain profit | Judging one store | Judging the whole company | Forgetting head office, replacement spending, interest and tax |
| **A:** Subscriber churn **B:** Net revenue retention | Counting who leaves | Tracking what last year's customers now spend | Upgrades can hide lost customers |
| **A:** ARR **B:** Revenue (and **cash**) | A snapshot run rate | What has been earned (cash is what has been received) | Treating ARR or prepayments as earnings |
| **A:** Blended CAC **B:** Paid CAC | Describing the average across all new customers | Deciding whether to buy more customers with ads | Free sign-ups make ads look cheap |
| **A:** Payback **B:** LTV ÷ CAC | Asking how long cash is tied up | Asking how much comes back over a lifetime | A good ratio can still mean a long, unaffordable wait |
| **A:** Profit **B:** Cash flow | Asking what was earned after costs | Asking whether bills can be paid | Rising cash read as profit |

### Interleaved Practice Set

> [!question] Problem 1: The coffee box  
> A monthly coffee box lists at $40, but a standing promo cuts the charge to $30. Per box, coffee costs $14, packing and shipping $6, the card fee is 3% of the charge, and support costs $0.10.
>
> Monthly churn is 10%, the company gets 500 sign-ups a month, CAC is $45, and fixed costs are $50,000 a month (not counting acquisition spending).
>
> A manager says: "Margin is $16, so LTV is $160 and LTV/CAC is over 3. Keep growing." Do you agree?

> [!check]- Answer & Why  
> **No.**
>
> - Contribution = 30 − 14 − 6 − 0.90 − 0.10 = **$9**, not $16.
> - Lifetime ≈ 1 / 0.10 = 10 months, so LTV = **$90** and LTV/CAC = **2.0**.
> - Simple payback = 45 / 9 = **5 months**. Allowing for customers who cancel along the way, the average sign-up takes about 7 months to repay.
> - Ceiling = 500 / 0.10 = **5,000 subscribers**.
> - At the ceiling: (5,000 × 9) − 50,000 − (500 × 45) = **−$27,500 a month**.
> - Break-even needs about 8,056 subscribers, well above the ceiling.
>
> **Why:** A positive contribution and LTV above CAC do not guarantee a profitable company. If churn fell to 5%, with everything else unchanged, the ceiling would be 10,000 and the monthly result there would be **+$17,500**.

> [!question] Problem 2: The expanding chain  
> Last year, 20 stores each sold $1.0m. This year those stores each sold $0.95m, and 6 new stores each sold $0.8m over a full year. Variable costs are 60\% of sales, and fixed store costs are $0.3m per store. Each new store cost $0.4m to open and has a 10-year lease.
>
> The headline reads "Sales up 19%." What is underneath it? Assume new-store results stay flat.

> [!check]- Answer & Why
>
> - Same-store sales: **−5%**.
> - Contribution per old store: $0.10m → $0.08m, a **20% fall**.
> - Total store contribution: $2.0m → $1.72m, **down 14%** while sales rose 19%.
> - New-store contribution = 0.8 × 40% − 0.3 = $0.02m.
> - Payback = 0.4 / 0.02 = **20 years**, twice the lease term.
>
> **Why:** Openings lift total sales even when the old stores weaken and the new ones never repay. Also check whether the new stores are taking customers from the old ones.

> [!question] Problem 3: The shrinking cohort  
> In Year 1, a software firm earned $1,000k, all from that year's new customers. In Year 2, those customers paid $700k and new customers paid $600k. The Year 2 cohort cost $900k to acquire, and contribution margin is 60%.
>
> (a) What is net revenue retention? (b) If sales stop in Year 3 and every cohort keeps 70% each year, what is revenue? (c) Is the Year 2 cohort a bad investment?

> [!check]- Answer & Why  
> **(a)** NRR = 700 / 1,000 = **70%**. Total revenue still rose 30%, to $1,300k.
>
> **(b)** 700 × 0.7 + 600 × 0.7 = **$910k**, a 30% fall.
>
> **(c) Not necessarily.** The cohort's yearly contribution is about $360k, $252k, $176k and $123k. The running total passes $900k in its **4th year**.
>
> **Why:** Decay and payback are separate tests. This assumes retention holds at 70% with only a short history behind it. It also ignores overhead and the lower value of later money.

> [!question] Problem 4: The very good quarter  
> On 1 October an app sells 1,000 annual plans at $120, paid up front. It spends $50 per customer on advertising then, and $4 per customer per month on service. There are no refunds, tax or other costs.
>
> At 31 December the founder says: "We made $58,000, and we have $120,000 of annual recurring earnings." Correct this.

> [!check]- Answer & Why
>
> - **Cash:** 120,000 − 50,000 − 12,000 = **+$58,000**.
> - **Revenue:** 1,000 × 10 × 3 months = **$30,000**.
> - **Profit:** 30,000 − 12,000 − 50,000 = **−$32,000**.
> - **Deferred revenue:** **$90,000**, which is service still owed.
> - **ARR:** $120,000, a run rate and not earnings.
> - **Payback:** 50 / (10 − 4) ≈ **8.3 months** of contribution.
>
> **Why:** The $90,000 gap between cash and profit is the deferred revenue. About $36,000 of the cash on hand must still go to serving these customers over the next nine months.

### Novel Transfer Challenge

> [!question] The scooter fleet  
> A shared e-scooter firm reports revenue **up 80%**. Its fleet grew from 1,000 to 2,250 scooters.
>
| Per scooter or ride | Last year | This year |
| --- | --- | --- |
| Rides per scooter per month | 100 | 80 |
| Charge per ride, after promos | $2.00 | $2.00 |
| Cost caused by each ride | $1.20 | $1.20 |
| Permit and insurance per scooter per month | $24 | $24 |
>
> A scooter costs $480 and lasts 10 months on average. Head office costs $100,000 a month. Ride figures for zones open in both years show the same fall from 100 to 80.
>
> The CEO proposes (i) adding more scooters and (ii) selling a $30 prepaid monthly pass with unlimited rides. Pass holders are expected to ride 40 times a month. Assess both.

> [!check]- Answer & Why  
> **Choose the unit.** Each ride contributes $0.80, but the money is invested in a **scooter**, so follow one scooter over its life.
>
> - Monthly contribution per scooter: last year 80 − 24 = $56; this year 64 − 24 = **$40**.
> - Payback: last year about 8.6 months; this year **12 months**.
> - Life is 10 months, so a scooter returns $400 of its $480 cost, **losing $80** before head office.
> - Recovering the cost within 10 months needs $48 a month, or **90 rides**.
>
> **Look under the growth.** Revenue rose from $200,000 to $360,000 a month, but rides per scooter in the same zones fell 20%.
>
> **Whole company, holding the fleet at 2,250:**
>
> - Scooter contribution: 2,250 × 40 = $90,000.
> - Replacements: 225 × 480 = $108,000.
> - Head office: $100,000.
> - Monthly cash result: **−$118,000**.
>
> **(i) More scooters:** Reject on these figures. Each one fails to repay itself, and extra scooters may reduce rides on the others.
>
> **(ii) The pass:** 30 − (40 × 1.20) = **−$18 per pass per month**, before any scooter costs. Cash arrives early, but each expected pass holder loses money. Compared with paying per ride, the loss could be even larger if holders were already frequent riders.
>
> **What to test instead:** Price, cost per ride, scooter life and rides per scooter. A smaller fleet might raise rides on each scooter, but that needs evidence, and head office costs would still have to be covered.


# Forensic Red Flags: Compliant Is Not the Same as Honest

## Rising Profit, Flat Cash: Where Judgment Lives

## Rising Profit, Flat Cash: Where Judgment Lives

### Advance Organizer

You can already build an income statement, a balance sheet and a cash-flow statement, and you can trace why profit and cash differ. This chapter asks a harder question: **when every rule was followed, can the profit figure still mislead you?**

Two earlier ideas carry this unit:

- **The Judgments Inside the Numbers:** some figures, such as expected unpaid customer bills, are estimates rather than counts.
- **Build All Three, Then Solve the Payroll Puzzle:** the three statements interlock, and a profitable company can still run short of cash.

Here you will join them. You will take one year of business, produce two different profit figures from it, and learn to judge the choices that separate them.

> [!question] Entry Prediction  
> Harbor & Pine is an invented home-goods seller whose customers buy on credit. This year its revenue rose 20%, its profit rose from 60 to 100, and its cash stayed at 80. Amounts are in thousands of dollars. No sale is fake.
>
> Could a second accountant, using the same sales, goods and customers and also following the rules, report **no profit growth at all**? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes.** The second figure can be 60, the same as last year. Some costs depend on what will happen later, such as which customers will pay. The rules require a supportable estimate, and evidence often supports more than one. Management also controls *when* some spending happens.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Read the reported statements

To keep the arithmetic visible, there are no taxes or interest.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,000 | 1,200 |
| Cost of goods sold | (600) | (720) |
| **Gross profit** | **400** | **480** |
| Salaries, rent, other fixed costs | (270) | (316) |
| Depreciation | (20) | (20) |
| Advertising | (40) | (30) |
| Bad-debt expense (expected unpaid bills) | (5) | (8) |
| Inventory write-down (lost value of stock) | (5) | (6) |
| **Net profit** | **60** | **100** |

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 80 | 80 |
| Receivables, after bad-debt allowance | 95 | 192 |
| Inventory, after write-downs | 150 | 264 |
| Equipment, after depreciation | 200 | 200 |
| **Total assets** | **525** | **736** |
| Accounts payable | 90 | 121 |
| Loan | 0 | 80 |
| Equity | 435 | 535 |
| **Liabilities + equity** | **525** | **736** |

| Cash-flow statement, Year 2 | Amount |
| --- | --- |
| Net profit | 100 |
| Add back depreciation | 20 |
| Increase in receivables | (97) |
| Increase in inventory | (114) |
| Increase in payables | 31 |
| **Operating cash flow** | **(60)** |
| Equipment bought (investing) | (20) |
| Loan received on 31 December (financing) | 80 |
| **Change in cash** | **0** |

Cash looks flat only because a loan filled the hole. Operations *used* 60 while reporting a profit of 100.

#### Step 2: Worked example, the unpaid-bills estimate

The rulebooks, called GAAP and IFRS, do not say what percentage of customer bills will go unpaid. That room for judgment is called **latitude within accounting rules**: places where two different numbers can both be honestly defended.

1. **Fact:** customers owe 200 at year-end. *Why it matters:* the sales are recorded, but the cash has not arrived.
2. **Evidence:** suppose past losses and current conditions support an unpaid share anywhere from 4% to 10%. *Why a range:* nobody yet knows which customers will fail to pay.
3. **Two allowances:** $4\% \times 200 = 8$ and $10\% \times 200 = 20$.
4. **Expense:** last year's allowance of 5 was fully used by 5 of bills written off this year.

$$
\text{closing allowance} = \text{opening} + \text{expense} - \text{write-offs}
$$

Since $5 - 5 = 0$, this year's expense equals the closing allowance: 8 or 20.

5. **Effect:** the cautious choice lowers profit by 12 and receivables by 12. Cash does not move. *Why:* choosing a percentage pays nobody and collects from nobody.

#### Step 3: Faded example, the old-stock estimate

> [!question] Your turn  
> Year-end stock cost 270. It includes last season's patio furniture, which cost 60. Evidence supports recovering between 36 and 54 from it, after selling costs. Harbor & Pine chose 54.
>
> Find both possible write-downs, the profit difference and the cash difference.

> [!check]- Answer & Why
>
> - Favorable: $60 - 54 = 6$.
> - Cautious: $60 - 36 = 24$.
> - Profit difference: **18**.
> - Cash difference: **0**.
>
> *Why:* a write-down records lost value in goods already bought. The purchase already happened, and estimating a future selling price moves no money today.

#### Step 4: The timing choice

Management planned a 10 advertising campaign for December, then moved it to January. No accounting rule says when a company must advertise.

This differs from the two estimates. An estimate changes how you **measure** what happened. Timing changes **what happens**, so it moves cash too. It may also hurt the business, for example if December shoppers never see the ad.

#### Step 5: Put the two reports side by side

| Year 2 | Cautious report | Harbor's report |
| --- | --- | --- |
| Gross profit | 480 | 480 |
| Fixed costs, including depreciation | (336) | (336) |
| Advertising | (40) | (30) |
| Bad-debt expense | (20) | (8) |
| Inventory write-down | (24) | (6) |
| **Net profit** | **60** | **100** |
| Operating cash flow | (70) | (60) |
| Year-end cash | 70 | 80 |
| Total assets | 696 | 736 |
| Equity | 495 | 535 |

Both balance sheets balance: each has 201 of payables and loan, plus its equity. A balance check catches recording errors, **not optimistic judgment**.

Now separate business performance from choices. Cost of goods sold is the variable cost here, at 60% of revenue, so the contribution margin ratio is 40%.

- The extra 200 of sales adds $200 \times 40\% = 80$.
- Higher fixed costs take away 46.
- Before the choices, profit would be $60 + 80 - 46 = 94$.
- Harbor's report: estimated losses rise by 4 and advertising falls by 10, giving **100**.
- Cautious report: estimated losses rise by 34 and advertising is unchanged, giving **60**.

#### Step 6: See the mechanism

```mermaid
flowchart TD
    E["Same sales, goods and customer bills"] --> J{"Estimate chosen"}
    J --> P["Income statement: profit"]
    J --> A["Balance sheet: asset values"]
    P --> Q["Balance sheet: retained earnings"]
    P --> CF["Cash flow: start with profit"]
    A --> CF2["Cash flow: adjust for asset changes"]
    CF --> Z["Estimate effects cancel: cash unchanged"]
    CF2 --> Z
    T["Timing of real spending"] --> P
    T --> C["Cash paid this year"]
```

The invariant rules:

1. **Reported profit reflects events, estimates and timing.**
2. **An estimate moves profit and asset values together, not cash** (ignoring taxes).
3. **These choices usually shift costs between periods. They do not make the underlying loss disappear.**

> [!question] Test rule 3  
> In Year 3, customers fail to pay 20 of the year-end bills, and the old furniture brings in 36. Harbor runs its postponed campaign. Compared with the cautious report, how much extra cost lands in Harbor's Year 3? Assume all else is equal and the campaign works the same either way.

> [!check]- Answer & Why  
> **40:** unpaid bills $20 - 8 = 12$, old stock $54 - 36 = 18$, and advertising 10.
>
> Harbor reported 40 more profit in Year 2 and will report 40 less in Year 3. The two-year totals match. The favorable choices borrowed profit from the next year.

### First-Principles Mechanism & Misconceptions

#### Why judgment exists

A reporting period ends before all its consequences are known. Waiting for every bill to be paid and every item sold would make statements arrive too late to use. A single required percentage would not fit both a café supplier and a software seller. So the rules allow estimates, but they require evidence.

Latitude has **boundaries**. If a customer owing 30 has shut down with nothing left to pay, you cannot call that money collectible. Choosing a number you know the evidence does not support is not judgment.

#### Management versus fraud

**Earnings** means profit.

- **Earnings management** is deliberately using choices to steer reported profit toward a desired result. It can stay within the rules, strain them or cross into fraud.
- **Fraud** is deliberately deceiving people who rely on the statements, by misstating or hiding facts that matter to them.

Sort practices this way:

| Label | Test |
| --- | --- |
| **Conservative** | Supportable, and leans toward lower profit or asset values now |
| **Aggressive** | Arguably supportable or permitted, but leans toward higher profit now |
| **Fraudulent** | Knowingly deceives: invents, hides or misstates facts |

Conservative does not automatically mean correct. Deliberately exaggerating losses also distorts profit. The line between aggressive and fraudulent can depend on what management knew, which statements alone may not reveal.

#### Earnings quality

**Earnings quality** is how well reported profit reflects repeatable business performance, rests on well-supported estimates and eventually turns into cash. Low quality does not by itself mean fraud.

Harbor's statements raise **red flags**, meaning reasons to investigate:

| Signal | Year 1 → Year 2 | Question to ask |
| --- | --- | --- |
| Revenue vs. receivables before allowance | +20% vs. +100% | Are customers paying? |
| Days sales outstanding | about 37 → 61 days | Why is collection slower? |
| Allowance rate | 5% → 4% | Why expect *fewer* losses now? |
| Days inventory outstanding | about 91 → 134 days | Is stock losing value? |
| Profit vs. operating cash flow | 100 vs. (60) | What has not become cash? |
| Advertising while sales grew | 40 → 30 | Was spending only postponed? |

#### Misconception 1: "Net profit equals cash generated"

> [!question] Predict  
> A colleague says, "Profit was 100 and cash held steady, so operations paid their own way." Is this right?

> [!check]- Answer & Why  
> **Refute:** operating cash flow was (60), and a loan of 80 kept cash level.
>
> **Repair:** profit records value earned minus value used up. Cash records money moving. Money tied up in receivables and stock separates them. Read the cash-flow statement to see which activity supplied the cash.

#### Misconception 2: "Fast revenue growth proves the unit economics work"

> [!question] Predict  
> An invented software company's recurring revenue grew 80%. Each customer pays $50 a month and costs $10 a month to serve. Monthly churn (the share of customers leaving) is 5%, and acquiring a paying customer costs $1,000. Does adding more customers help?

> [!check]- Answer & Why  
> **Refute:** monthly contribution is $50 - 10 = 40$ dollars. Average lifetime is $1 / 0.05 = 20$ months. Undiscounted lifetime value is $40 \times 20 = 800$ dollars, below the $1,000 acquisition cost.
>
> **Repair:** each average customer loses $200, even before shared overhead. More such customers means faster growth *and* bigger losses. Test the single customer or order before trusting the total.

#### Misconception 3: "Following GAAP rules out manipulation"

> [!question] Predict  
> If auditors agreed that every Harbor estimate was within a defensible range, would that show 100 is the only honest profit?

> [!check]- Answer & Why  
> **Refute:** the cautious report showed 60 from the same sales, goods and customer bills, with one difference in campaign timing. Even without that difference, the estimates alone separate the figures by 30.
>
> **Repair:** compliance limits the choices. It does not remove them, and leaning every choice the same way can flatter profit.

#### Misconception 4: "Manipulation means inventing fake transactions"

> [!question] Predict  
> Every sale is real. Can the statements still be fraudulent?

> [!check]- Answer & Why  
> **Refute:** yes. Management could know a major customer has collapsed and still report its bill as collectible.
>
> **Repair:** deception can sit in the *value* given to a real item. Earnings can also be managed with real actions, such as postponing spending, which may be permitted yet lower earnings quality.

### Contrasting Cases

| Case | What happens | Classification | Deciding feature |
| --- | --- | --- | --- |
| Retail cautious estimate | Evidence supports 4–10% unpaid; company picks 10% | Conservative | Supportable, lowers profit now |
| Retail favorable estimate | Same evidence; company picks 4% as collection slows | Aggressive | Arguable, but leans against warning signs |
| Software timing | Delays staff training to January to hit a profit target | Aggressive earnings management | Real action, permitted but flatters this year |
| Hidden collapse | Knows a debtor cannot pay; records no loss | Fraudulent | Knowingly misstates a real asset |
| Invented sale | Records an order that never existed | Fraudulent | Invents an event |
| **Non-example:** honest miss | Uses the best evidence; a customer unexpectedly fails long after publication | Neither management nor fraud | Wrong outcome, no steering or deception |

A later surprise does not prove the earlier estimate was dishonest. Judge it by what was known or reasonably available **when it was made**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Trace an extra 18 inventory write-down through all three statements. Ignore taxes.

> [!check]- Answer & Why
>
> - **Income statement:** profit falls 18.
> - **Balance sheet:** inventory and retained earnings each fall 18, so it still balances.
> - **Cash flow:** starting profit is 18 lower, but the inventory increase deducted is also 18 smaller. Operating cash flow is unchanged.
>
> *Why:* the write-down changes what existing goods are judged to be worth. No money moves.

> [!question] 2. Discrimination  
> Classify each:  
> (a) A retailer delays a store repaint to raise this year's profit.  
> (b) A software firm knows a customer disputes a bill because the service was never delivered, but reports it as earned and collectible.  
> (c) A company's well-supported estimate turns out too low after an unforeseeable flood hits customers.

> [!check]- Answer & Why  
> (a) **Aggressive earnings management:** a permitted real action used to steer profit.  
> (b) **Fraudulent:** management knowingly reports revenue it has not earned.  
> (c) **Honest miss:** the outcome differed, but nothing was steered or hidden.

> [!question] 3. Novel transfer  
> A software company reports profit of 90. Customers owe 400, and evidence supports 3–8% going unpaid. It used 3%. Opening allowance equals this year's write-offs. It also postponed 15 of training that would have been paid in cash this year.
>
> Find profit using 8% and no postponement. How does operating cash flow compare? Then describe the earnings-quality concern.

> [!check]- Answer & Why
>
> - Reported expense: $3\% \times 400 = 12$. Cautious expense: $8\% \times 400 = 32$.
> - Cautious profit: $90 - (32 - 12) - 15 = 55$.
> - Operating cash flow would be **15 lower**, due only to training.
>
> *Why:* 35 of the reported 90 depends on a favorable estimate and postponed spending. That weakens earnings quality. It does not by itself establish fraud.

> [!question] 4. Spiral link: the payroll puzzle  
> Harbor's lender will not lend again. Next year operations use another 60, and equipment purchases are again 20. Starting cash is 80. Can reported profit of 100 cover payroll with certainty?

> [!check]- Answer & Why  
> **No.** Year-end cash would be $80 - 60 - 20 = 0$. Cash could run short earlier, depending on when receipts and payments fall. Payroll is paid with cash, not profit, and another estimate would not add a dollar.

### Retention Anchors

**Primitives**

- **Latitude:** room for supportable judgment within the rules.
- **Earnings management:** steering reported profit on purpose.
- **Fraud:** knowing deception about facts that matter.
- **Earnings quality:** profit that is repeatable, well supported and cash-backed over time.

**Causal edges**

- Lower estimated loss → higher profit and asset value → cash unchanged.
- Postponed spending → higher profit and cash now → cost later.
- Sales growth + slower collection and stock buildup → profit can rise while cash drains.

**Refuted misconceptions**

- Profit is not cash.
- Revenue growth does not prove each customer or order earns money.
- Following the rules does not remove judgment.
- Manipulation does not require fake transactions.

## Revenue Pulled Forward

## Revenue Pulled Forward

### Advance Organizer

**Where you are.** The last unit showed that accounting judgment can make profit rise while cash stays flat. This unit applies that idea to the top line, **revenue**, and asks whether this quarter's sales really belong to this quarter.

**What you bring:**

- **Judgment (ch07.it01):** the accounting rules leave room for estimates, and estimates move profit.
- **Receivable days (ch04.it01):** the number of days of sales that customers still owe.
- **Cash before revenue (ch02.it02):** cash and revenue can arrive in different periods. Revenue can also come first (ch02.it01, *booked, not banked*).

**The problem this solves.** A company reports a great quarter. You need to tell whether customers wanted more, or whether the company moved later sales into now.

All companies below are invented. Tax and interest are left out, and each quarter has 90 days.

> [!question] Entry Prediction  
> A manufacturer usually ships 50,000 units a quarter to a **distributor** (a middle company that buys goods and resells them to stores). In the last week of the year it ships 20,000 extra units and gives extra time to pay. Shoppers buy no more than usual.
>
> Compared with a normal quarter, what happens to (a) operating cash flow this quarter, (b) receivable days, and (c) sales next quarter?

> [!check]- Answer & Why  
> **(a) Cash is about unchanged** if the company shipped from existing stock. The extra units have been billed but not paid for.
>
> **(b) Receivable days rise**, because the extra sales are all still unpaid at quarter end.
>
> **(c) Sales fall below normal.** The distributor already holds goods it has not sold, so it orders less. If you predicted "next quarter is normal," you treated the extra shipment as new demand.

### Concrete-to-Abstract Model

#### The grounded case: Brightbrew

Brightbrew makes coffee makers. It sells each one to a distributor for $50, and each costs $30 to make. That $30 is a **variable cost** (it rises with each unit). Other operating expenses are **fixed** at $600,000 a quarter.

| Units | Q3 | Q4 | Next Q1 |
| --- | --- | --- | --- |
| Brightbrew ships (and reports as sales) | 50,000 | **70,000** | **30,000** |
| Shoppers buy | 50,000 | 50,000 | 50,000 |
| Change in unsold stock at distributor | 0 | +20,000 | −20,000 |

This is **channel stuffing**: pushing more goods into a reseller than it can sell in the usual time, often near the end of a period. The inducements are typically longer payment time, discounts, or permission to send goods back. Here, the extra units get 120 days to pay instead of 45.

In the picture, **the seller books both** shipments. One **sale reaches shoppers**. The other **stalls at the distributor**, where **unsold boxes pile up**.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Side-by-side comparison: on the left, boxes flow from a factory through a distributor to shoppers; on the right, the same boxes accumulate unsold in the distributor's warehouse.](Attachments/ch07_it02_v1.jpg)
*The shipments look the same when they leave the seller. The difference is whether shoppers ever pull them through.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

#### The structure

```mermaid
flowchart TD
    A["Q4 push: 20,000 extra units on long payment terms"]
    A --> B["Q4 revenue and profit rise"]
    A --> C["Q4 receivables rise, cash does not"]
    A --> D["Distributor holds unsold units"]
    D --> E["Q1 orders fall"]
    E --> F["Q1 revenue and profit drop"]
    C --> G["Q1 old balance still unpaid, receivable days jump"]
    E --> G
```

#### The invariant

Cash collected from customers is tied to revenue through the balance sheet:

$$
\text{Cash from customers} = \text{Revenue} - \text{increase in receivables} + \text{increase in deferred revenue}
$$

Recording a sale raises revenue. If nobody has paid, receivables rise by the same amount and **cash does not move**. And if shoppers' demand is unchanged, pulling a sale forward **moves** revenue between quarters without creating any.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Brightbrew through three statements

**Step 1: Income statement.** *Why start here? This is where the good news appears.*

| ($ thousands) | Normal quarter | Q4 with push | Q1 after |
| --- | --- | --- | --- |
| Revenue | 2,500 | 3,500 | 1,500 |
| Cost of goods sold | 1,500 | 2,100 | 900 |
| Gross profit | 1,000 | 1,400 | 600 |
| Fixed operating expenses | 600 | 600 | 600 |
| **Operating profit** (here also net profit) | **400** | **800** | **0** |

Revenue rose 40%, but profit rose 100%. This is **operating leverage**: fixed costs stayed put, so every extra $20 of contribution per unit went straight to profit. The degree of operating leverage is $1{,}000 / 400 = 2.5$, and $2.5 \times 40\% = 100\%$.

It works in reverse too. Break-even is $600{,}000 / 20 = 30{,}000$ units, exactly what Brightbrew ships in Q1.

**Step 2: Balance sheet.** *Why? A sale with no cash must be sitting somewhere.*

| ($ thousands) | Start of Q4 | End Q4, normal | End Q4, with push | End Q1 |
| --- | --- | --- | --- | --- |
| Cash | 700 | 1,100 | 1,100 | 1,000 |
| Receivables | 1,250 | 1,250 | **2,250** | **1,750** |
| Inventory | 900 | 900 | 300 | 900 |
| **Total assets** | **2,850** | **3,250** | **3,650** | **3,650** |
| Accounts payable | 500 | 500 | 500 | 500 |
| Equity | 2,350 | 2,750 | 3,150 | 3,150 |
| **Liabilities + equity** | **2,850** | **3,250** | **3,650** | **3,650** |

The push shipped from stock, so inventory fell. In Q1, Brightbrew spends cash rebuilding it. The extra $1,000,000, shipped late in Q4 on 120 days, is still not due at the end of Q1.

**Step 3: Operating cash flow (indirect method).** *Why? It strips out profit that has not turned into cash.*

| ($ thousands) | Q4, normal | Q4, with push | Q1 |
| --- | --- | --- | --- |
| Net profit | 400 | 800 | 0 |
| (Increase) or decrease in receivables | 0 | (1,000) | 500 |
| (Increase) or decrease in inventory | 0 | 600 | (600) |
| **Operating cash flow** | **400** | **400** | **(100)** |

Profit doubled and cash did not change. **Net profit is not cash generation.**

**Step 4: Receivable days.** *Why? It scales the balance to the sales behind it.*

| Quarter end | Calculation | Days |
| --- | --- | --- |
| Normal | $1{,}250 \div (2{,}500 \div 90)$ | 45 |
| Q4 | $2{,}250 \div (3{,}500 \div 90)$ | about 58 |
| Q1 | $1{,}750 \div (1{,}500 \div 90)$ | 105 |

**The two-quarter verdict.** An honest Q4 and Q1 would give revenue of $5,000,000 and profit of $800,000. The pushed version gives exactly the same totals. Its cash flow so far is $300,000 instead of $800,000, because $500,000 more is still waiting to be collected. If the distributor sends goods back instead of paying, some of that profit disappears too.

#### Misconception repair: "A shipment is a real, final sale"

A shipment is a truck moving. A sale, under **GAAP** and **IFRS**, requires **control** of the goods to pass to the customer: the customer can now use or resell them and generally carries the rewards and risks of having them.

- If the distributor may **return** goods, the seller must estimate the returns and leave them out of revenue. That estimate is a judgment call.
- If a side promise says "pay only when you resell," there may be **no sale at all** yet.

**GAAP compliance does not rule out manipulation.** A push can follow the recognition rules, if control truly passed and returns were fairly estimated, and still mislead readers about demand. Hiding return rights or side promises to record revenue crosses into breaking the rules.

#### Second route: bill-and-hold

In a **bill-and-hold sale**, the seller bills the customer and records revenue while the goods **stay in the seller's own warehouse**. This can be legitimate. Control must have passed, and all four conditions below must hold.

| Condition | Plain test |
| --- | --- |
| Real reason for waiting | For example, the customer asked because its new store is not ready |
| Goods set apart | They are identified as this customer's |
| Ready to go | They could be transferred now |
| No redirecting | The seller cannot use them or send them to someone else |

On the statements it resembles stuffing: receivables up, recorded inventory down, no cash. The physical pile is inside the seller's own building.

#### Third route: unbilled revenue estimates

Some work is **earned over time** and recorded before any invoice is sent. The amount rests on an estimate of progress. It sits on the balance sheet as an asset, often labeled **unbilled receivables** or **contract assets**.

**Worked case: Ledgerline**, a software company, charges a fixed $1,000,000 for a setup project. Assume the contract qualifies for over-time recognition, with progress measured as:

$$
\text{Progress} = \frac{\text{cost spent so far}}{\text{expected total cost}}
$$

By the end of Q4 it has spent $240,000 in cash and billed nothing.

| ($ thousands) | Honest estimate | Optimistic estimate |
| --- | --- | --- |
| Expected total cost | 800 | 600 |
| Progress | 30% | 40% |
| Q4 revenue (= unbilled asset) | 300 | 400 |
| Q4 cost | 240 | 240 |
| Q4 gross profit | 60 | 160 |
| Q4 operating cash flow | (240) | (240) |

Changing one estimate added $100,000 of profit and **zero cash**.

It also flatters **unit economics** (what one customer or project earns). The project appears to keep 40% of its price rather than 20%. Suppose winning this client cost $250,000. The optimistic view shows $400,000 − $250,000 = +$150,000. The honest one shows $200,000 − $250,000 = −$50,000. Signing more such clients grows revenue and grows the losses. **High revenue growth does not validate unit economics.**

> [!question] Faded step: Ledgerline in Q1  
> In Q1 it becomes clear that total cost will be $800,000. Ledgerline spends another $320,000 (total spent: $560,000) and still bills nothing. It booked $400,000 of revenue in Q4.
>
> 1. Cumulative progress = 560 ÷ 800 = ?
> 2. Q1 revenue = revenue earned to date − revenue already booked = ?
> 3. Q1 gross profit = ?
> 4. Ending unbilled balance and Q1 operating cash flow = ?

> [!check]- Answer & Why
>
> 1. **70%**, so revenue earned to date is $700,000.
> 2. $700,000 − $400,000 = **$300,000**.
> 3. $300,000 − $320,000 = **a $20,000 loss**. Q1 absorbs the revenue that Q4 took early.
> 4. The unbilled balance is **$700,000**. Operating cash flow is **−$320,000**, which checks as −20 profit − 300 increase in the unbilled asset.
>
> Profit over both quarters is 160 − 20 = 140, the same as the honest path (60 + 80). The estimate changed **when** profit appeared, not how much the work had earned.

**Where to look:** billed receivables can seem normal while the unbilled balance swells. Add the two together before computing days.

#### Misconception repair: "Receivables outgrowing sales is just growth"

Test it with arithmetic. If Brightbrew's sales had grown 40%, spread evenly and on the same 45-day terms:

$$
\text{Expected receivables} = \frac{3{,}500}{90} \times 45 = 1{,}750
$$

Receivables would grow 40% and days would **stay at 45**. The actual balance was 2,250, up 80%. Growth explains the first $500,000 of the increase, but not the other $500,000.

Rising days is a **question, not a verdict**. Honestly longer terms, or ordinary sales bunched near the period end, can also raise it. "We grew" alone does not explain it.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In your own words: why can a quarter-end push raise profit sharply, leave operating cash flow unchanged, and then hurt the next quarter?

> [!check]- Answer & Why  
> **Profit rises** because revenue is recorded when control is judged to pass, and fixed costs do not rise with the extra units. **Cash is unchanged** because the extra sales are sitting in receivables. **The next quarter suffers** because the customer already holds the goods while end demand is the same, so it orders less. A complete answer links all three: income statement, balance sheet, and later demand.

> [!question] Apply it to a new company  
> Kestrel Home sells security cameras.
>
| ($ thousands) | Q2 | Q3 |
| --- | --- | --- |
| Revenue | 1,800 | 2,340 |
| Cost of goods sold | 1,080 | 1,404 |
| Fixed operating expenses | 450 | 450 |
| Net profit | 270 | 486 |
| Receivables, end | 900 | 1,440 |
| Inventory, end | 600 | 276 |
| Accounts payable, end | 300 | 300 |
>
> Q3 revenue includes $540,000 billed for cameras still in Kestrel's warehouse. Kestrel proposed the delay, and it may ship those cameras to other buyers.
>
> 1. Compare receivable days and compute Q3 operating cash flow.
> 2. Should the $540,000 be Q3 revenue? Restate Q3 profit.
> 3. Suppose the customer takes these cameras in Q4, orders that much less, and its usual need is $1,800,000 a quarter. Predict Kestrel's Q4 profit.

> [!check]- Answer & Why  
> **1.** Days go from $900 \div (1{,}800 \div 90) = 45$ to $1{,}440 \div (2{,}340 \div 90) \approx 55$. Revenue grew 30% and receivables 60%. Q3 operating cash flow is 486 − 540 + 324 = **$270,000**, no higher than Q2's profit level despite 80\% more profit. (With steady balances in Q2, its cash flow was also $270,000.)
>
> **2. No.** Kestrel can redirect the goods, which fails a required condition. Its having proposed the delay also casts doubt on the reason for waiting. Remove revenue of 540 and cost of 324: Q3 revenue is 1,800 and profit **270**. Receivables return to 900 and inventory to 600. Cash does not change, because none was ever received for these goods. The whole apparent improvement came from the held cameras.
>
> **3.** Q4 revenue is 1,800 − 540 = 1,260. Gross profit at 40% is 504, less fixed costs of 450, giving **$54,000**. A 30% drop in revenue from the usual level cuts profit by 80% because of operating leverage.

### Retention Anchors

**Core primitives**

| Pattern | What happens | Signature to trace |
| --- | --- | --- |
| Channel stuffing | Excess goods pushed to a reseller | Receivables and days up, weaker later orders |
| Bill-and-hold | Billed goods stay with the seller | Receivables up, recorded inventory down, goods still on site |
| Unbilled revenue estimate | Progress is recorded before invoicing | Unbilled asset up, later revenue and margin squeezed |

**Causal edges**

- Revenue recorded without payment → receivables or unbilled assets rise → profit runs ahead of cash.
- Fixed costs unchanged → extra recorded sales raise profit by a larger percentage.
- Same end demand → revenue taken now is missing later.
- More optimistic progress estimate → more profit now, no extra cash.

**Boundary conditions**

- Shipping does not by itself make a sale. Control, return rights and side promises matter.
- Bill-and-hold and unbilled revenue can both be fully legitimate.
- Rising receivable days calls for an explanation; it does not prove fraud.
- Following GAAP or IFRS does not guarantee that a quarter shows lasting demand.

## Expenses Dressed as Assets

## Expenses Dressed as Assets

### Advance Organizer

You are learning to spot results that follow the accounting form but mislead about economic health. This unit covers one mechanism: a company records a cost as something it *owns* instead of something it *used up*.

Three earlier ideas carry the load:

- **Rising profit with flat cash** (ch07.it01): profit depends on judgments, so a gap between profit and cash deserves a closer look.
- **Capitalize or expense** (ch02.it05): an *expensed* cost hits profit now, while a *capitalized* cost becomes an asset and reaches profit gradually.
- **Cash flow sections** (ch03.it05): *operating* cash flow covers running the business, *investing* cash flow covers long-term assets, and *free cash flow* is operating cash flow minus capital spending.

The two new terms are:

- **Aggressive capitalization:** recording as an asset a cost that has little or doubtful future benefit.
- **Useful-life stretching:** assuming an asset will serve longer than is realistic, so each year's depreciation is smaller.

To test either one, you will **recast** the statements, which means rebuilding them under the stricter treatment and measuring what changes.

> [!question] Entry Prediction  
> A company pays its programmers $40,000 in cash to fix bugs. Instead of expensing it, the company records an asset and spreads the cost over 4 years, starting this year. Compared with expensing, is each of these higher, lower, or the same this year?
>
> 1. Operating profit
> 2. Operating cash flow
> 3. Cash in the bank

> [!check]- Answer & Why
>
> 1. **Profit is $30,000 higher.** Only $10,000 is charged this year instead of $40,000.
> 2. **Operating cash flow is $40,000 higher.** The whole payment is reported under investing instead.
> 3. **Cash is the same.** The programmers were paid $40,000 either way. The record changed, but the payment did not.

### Concrete-to-Abstract Model

#### A company that seems to be taking off

Ledgerline sells software for a recurring fee. All figures are in $ thousands, and taxes and interest are ignored.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,000 | 1,300 |
| Cost of revenue (hosting, support) | (200) | (260) |
| Gross profit | 800 | 1,040 |
| Developer pay that was expensed | (220) | (200) |
| Amortization of capitalized software | (20) | (70) |
| Sales, marketing, and admin | (520) | (660) |
| **Operating profit = net profit** | **40** | **110** |

| Cash flow statement | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 40 | 110 |
| Add back amortization | 20 | 70 |
| Increase in accounts receivable | (20) | (30) |
| **Operating cash flow** | **40** | **150** |
| Investing: capitalized software | (80) | (200) |
| **Change in cash** | **(40)** | **(50)** |

| Balance sheet at year end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 260 | 210 |
| Accounts receivable | 100 | 130 |
| Capitalized software | 60 | 190 |
| **Total assets** | **420** | **530** |
| Accounts payable | 80 | 80 |
| Equity | 340 | 450 |
| **Liabilities + equity** | **420** | **530** |

The headline is strong: revenue up 30%, profit up 175%, and operating cash flow nearly four times larger. Yet cash fell.

Now add one fact. Total developer pay rose from 300 to 400, but the **expensed** part *fell* from 220 to 200. The rest went to the balance sheet: 80 in Year 1 and 200 in Year 2. Ledgerline's own task log shows that this capitalized work was mostly bug fixing and keeping the existing product running.

#### Where the same payment can go

```mermaid
flowchart TD
    C["Year 2: 200 cash paid to developers"] --> Q{"How is it recorded?"}
    Q -->|Expensed| E["Profit: 200 cost now"]
    E --> O["Operating cash flow: 200 outflow"]
    Q -->|Capitalized| A["Balance sheet: 200 asset"]
    A --> I["Investing cash flow: 200 outflow"]
    A --> P["Profit: 50 cost per year for 4 years"]
    P --> B["Amortization added back in operating cash flow"]
```

On the capitalized path, the payment never passes through operating cash flow. Its later amortization is added back because no cash moves then.

#### The invariant

Let $C$ be the suspect cost capitalized this period, $A$ the amortization of suspect costs charged this period, and $U$ the suspect cost still sitting on the balance sheet at period end. To recast:

$$
\text{Recast profit} = \text{Reported profit} - C + A
$$

$$
\text{Recast operating cash flow} = \text{Reported operating cash flow} - C
$$

$$
\text{Recast investing cash flow} = \text{Reported investing cash flow} + C
$$

Assets and equity both fall by $U$. **Total cash does not change.** Free cash flow does not change either, provided it subtracts the capitalized spending along with other capital spending.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: recast Ledgerline's Year 2

Here $C = 200$ and $A = 70$. The amortization is 20 from Year 1's spending plus 50 from Year 2's.

**Step 1: Profit.** Charge the full 200 and remove the 70 already charged, so that nothing is counted twice.

$$
110 - 200 + 70 = -20
$$

**Step 2: Operating cash flow.** Rebuild it from the new profit. There is no amortization left to add back.

$$
-20 - 30 = -50
$$

**Step 3: Investing cash flow.** Remove the 200, because it is now an operating payment.

**Step 4: Balance sheet.** Remove the 190 asset. Equity falls by the same amount, since those costs have now reduced retained earnings.

| Year 2 | Reported | Recast |
| --- | --- | --- |
| Net profit | 110 | (20) |
| Operating cash flow | 150 | (50) |
| Investing cash flow | (200) | 0 |
| Change in cash | (50) | (50) |
| Free cash flow | (50) | (50) |
| Total assets | 530 | 340 |
| Liabilities + equity (80 + equity) | 530 | 340 |

Both versions balance. The balance check catches one-sided errors, but it cannot tell you whether an asset deserves to exist.

**Step 5: Check the growth story.** Recast Year 1 the same way: $40 - 80 + 20 = -20$. The loss was 20 in Year 1 and still 20 in Year 2. An extra 300 of revenue added **no** profit, so the incremental margin was 0%, not the reported 23%.

**Step 6: Check the cost structure.** Treat cost of revenue as variable, which gives an 80% contribution margin ratio. Treat the other costs as fixed within this range.

| Year 2 | Reported | Recast |
| --- | --- | --- |
| Fixed costs | 930 | 1,060 |
| Break-even revenue (fixed ÷ 0.80) | 1,162.5 | 1,325 |
| Position against revenue of 1,300 | 10.6% margin of safety | 25 short of break-even |

Capitalizing made the fixed-cost base look smaller, which made Ledgerline appear to have passed break-even.

**What should have caught your eye:** capitalized software grew about 217% while revenue grew 30%, and operating cash flow jumped while free cash flow stayed negative. These are red flags. Proof came from what the developers actually did. If some of the work had built valuable new features, that part could properly stay an asset.

#### Worked example B: stretching a van's life

Harbor Delivery buys vans for 400 cash at the start of the year. It replaces vans after about 5 years, but depreciates them over 8, in equal yearly amounts with no resale value. Profit before van depreciation is 100, all of it collected in cash.

**Step 1:** Reported depreciation is $400 / 8 = 50$. Realistic depreciation is $400 / 5 = 80$.

**Step 2:** Compare the two versions.

| This year | 8-year life | 5-year life |
| --- | --- | --- |
| Operating profit | 50 | 20 |
| Operating cash flow | 100 | 100 |
| Investing cash flow | (400) | (400) |
| Van asset at year end | 350 | 320 |

**Step 3:** Interpret it. Stretching raises profit, assets, and equity by 30. It **does not** raise operating cash flow, because depreciation is added back under either life.

A quick screen is **implied life = original cost of the assets ÷ yearly depreciation**. Here that is $400 / 50 = 8$ years, against vans that last about 5. With assets of mixed ages and types, treat this as a rough estimate.

#### Faded example: your turn

Corner & Co. runs four stores. It capitalized 120 of repainting, bulb replacement, and freezer repairs as "store refresh," and charged 20 of depreciation on it this year, the first year of this practice. All of that 20 was charged to the stores.

| Reported | Amount |
| --- | --- |
| Store-level contribution, all four stores | 180 |
| Shared overhead | (90) |
| Operating profit | 90 |
| Operating cash flow | 160 |
| Investing cash flow | (200) |
| Financing cash flow | 30 |
| Change in cash | (10) |

> [!question] Complete the recast  
> Step 1 is done: $C = 120$, $A = 20$, and $U = 100$. Now find:
>
> 1. Contribution **per store**
> 2. Operating profit
> 3. Operating and investing cash flow
> 4. Change in cash and free cash flow

> [!check]- Answer & Why
>
> 1. $(180 - 120 + 20) / 4 = 20$ per store, down from a reported 45. Routine upkeep is a cost of running a store, so it belongs in store-level contribution.
> 2. $90 - 120 + 20 = -10$. A reported profit becomes a loss.
> 3. Operating: $160 - 120 = 40$. Investing: $-200 + 120 = -80$. The repair payments move back to operating activity.
> 4. Change in cash: $40 - 80 + 30 = -10$, unchanged. Free cash flow: $40 - 80 = -40$, also unchanged. A recast relabels payments without creating or destroying cash.

#### Misconception repair

**"Operating cash flow cannot be manipulated."** Cash in the bank is hard to argue with, but the *section* a payment appears in depends on how it is recorded. Ledgerline showed operating cash flow of 150 where the recast shows (50).

**"Anything listed as an asset has future value."** An asset line may simply be a cost that has not yet been expensed. A fixed bug or a repainted wall may offer little lasting benefit. If Harbor gets rid of its vans after 5 years for nothing, 150 is still on its books ($400 - 5 \times 50$) for vehicles it no longer has. That amount must then hit profit.

**"Profit means the business is generating cash."** Ledgerline reported profit of 110 while cash fell by 50.

**"Fast revenue growth proves the economics work."** Ledgerline grew 30% and its recast loss did not shrink.

**"Following GAAP or IFRS rules out manipulation."** These standards allow or require some development and improvement costs to be capitalized. Judgment decides which costs qualify and how long assets last, so a permitted method can still be applied generously. Knowingly booking ordinary costs as assets crosses into fraud. In 2002, WorldCom disclosed that it had improperly recorded about $3.8 billion of expenses as capital spending. The same year, the SEC alleged fraud at Waste Management that included stretching the useful lives of garbage trucks.

### Exit Check (Production & Transfer)

> [!question] Explain the mechanism  
> Why does expensing a capitalized cost lower operating cash flow by the full amount $C$, but lower profit by only $C - A$?

> [!check]- Answer & Why  
> Profit falls because you charge $C$ but stop charging $A$, a net drop of $C - A$. Operating cash flow starts from that lower profit and also **loses the add-back** of $A$:
>
> $$
> -(C - A) - A = -C
> $$
>
> This makes sense in cash terms: the whole payment $C$ moves into operating activity, and amortization itself never involves cash.

> [!question] Apply it to a new company  
> PulseFit, a gym chain, reports operating profit of 60, operating cash flow of 140, and investing cash flow of (390).
>
> - It capitalized 90 of staff wages for new-member welcome sessions and amortized 30 of it this year, the first year of this practice. You judge that the sessions create no dependable future benefit.
> - It bought treadmills for 300 at the start of the year and depreciates them over 10 years, though it replaces them every 5. Assume equal yearly amounts and no resale value.
>
> Recast profit, operating cash flow, investing cash flow, and free cash flow. How much do assets fall? Which problem affects operating cash flow?

> [!check]- Answer & Why
>
> - **Welcome sessions:** profit changes by $-90 + 30 = -60$. Operating cash flow changes by $-90$, and investing cash flow by $+90$.
> - **Treadmills:** depreciation should be $300 / 5 = 60$, not 30, so profit falls another 30. Cash flows do not change.
> - **Profit:** $60 - 60 - 30 = -30$.
> - **Operating cash flow:** $140 - 90 = 50$.
> - **Investing cash flow:** $-390 + 90 = -300$.
> - **Free cash flow:** $50 - 300 = -250$, the same as the reported $140 - 390$.
> - **Assets:** they fall by $60 + 30 = 90$, matching the drop in equity.
>
> Only the capitalized wages flatter operating cash flow. Stretching the treadmill life changes the timing of an expense, not the classification of a payment.

### Retention Anchors

**Core primitives**

- **Aggressive capitalization:** a doubtful cost is parked on the balance sheet.
- **Useful-life stretching:** a long-term asset's cost is spread too thinly.
- **Recast:** apply the stricter treatment to all three statements and compare.

**Causal edges**

- Capitalize more than you amortize → profit and equity look higher.
- Capitalize a running cost → operating cash flow looks higher and investing cash flow looks lower by the same amount.
- Stretch an asset's life → depreciation falls, so profit and assets look higher, with cash flows unchanged (taxes ignored).
- Smaller reported fixed costs → break-even looks lower and margin of safety looks larger.

**Boundary conditions**

- Capitalizing is appropriate when spending buys a real future benefit. A recast is a test of how much the result depends on that judgment.
- Profit is flattered only while $C > A$. If later amortization exceeds new capitalization, reported profit is lower than recast profit.
- Operating cash flow is flattered in every period in which running costs are capitalized, even when the profit effect has faded.
- A warning sign, such as a capitalized balance outgrowing sales, is a reason to investigate. It is not proof by itself.

## Cookie Jars and Big Baths

## Cookie Jars and Big Baths

### Advance Organizer

In *Rising Profit, Flat Cash*, you saw that judgment lives in the gap between profit and cash. In *The Judgments Inside the Numbers*, you saw that many expenses are estimates. This unit asks what happens when someone **chooses those estimates to control which year the profit appears in**.

You will use one company to connect its cost structure, its three statements and one small balance-sheet account that can reshape its profit trend.

All amounts are in **$ millions**, and taxes are ignored.

> [!question] Entry Prediction  
> Kestrel sells kitchen appliances. In each year, 40% of revenue is left after variable costs (its contribution margin ratio), and fixed costs are 30. Neither changes.
>
|  | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- |
| Revenue | 110 | 130 | 100 | 110 |
| Reported operating profit | 12 | 14 | 16 | 18 |
>
> 1. Does this look like a low-risk business?
> 2. What operating profit would the cost structure produce in Year 3?

> [!check]- Answer & Why  
> Year 3 should show $0.40 \times 100 - 30 = 10$, not 16.
>
> Revenue fell 23% from Year 2. With large fixed costs, profit should have fallen much harder. Instead it **rose**. The smooth line does not fit the business underneath it, so something else supplied 6 of profit.

### Intuition to Formalism

#### The concrete scene: a jar of future repair costs

Kestrel gives a warranty (a promise to repair faulty products). When it sells a blender, it does not yet know the repair cost. Matching says to estimate that cost and record it as an expense in the year of the sale.

The estimated amount sits on the balance sheet as a **reserve**: a liability for a cost already recorded but not yet paid. (A similar idea, the bad-debt allowance, reduces receivables instead. IFRS statements often call a warranty reserve a *provision*.)

A reserve is a running tally with three movements:

- **Added:** a new expense puts money-to-be-spent into the tally. Profit falls.
- **Used:** real repairs are paid. The tally falls, with no new expense.
- **Released:** management says part of the reserve is no longer needed and reverses it. Profit **rises**. This is a **reserve release**.

The "jar" holds no cash. It is only a recorded obligation.

```mermaid
flowchart LR
    A["Added<br/>expense: profit down<br/>no cash moves"] --> R["Warranty reserve<br/>liability on balance sheet"]
    R --> U["Used<br/>repairs paid: cash down<br/>profit unchanged"]
    R --> L["Released<br/>profit up<br/>no cash moves"]
```

#### The representation: Kestrel's roll-forward

Repairs have run at 5% of revenue. The 40% contribution margin ratio already allows for that normal cost.

| Warranty reserve | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- |
| Opening | 4.0 | 6.0 | 14.0 | 8.0 |
| + Added | 7.5 | 14.5 | 5.0 | 5.5 |
| − Used | (5.5) | (6.5) | (5.0) | (5.5) |
| − Released | 0 | 0 | (6.0) | (4.0) |
| **Closing** | **6.0** | **14.0** | **8.0** | **4.0** |
| Added as % of revenue | 6.8% | **11.2%** | 5.0% | 5.0% |
| Used as % of revenue | 5.0% | 5.0% | 5.0% | 5.0% |

Repairs stayed at 5% of revenue. The charge did not. It swelled in the strongest year, and releases appeared afterward.

#### Worked example: rebuild the profit

The goal is to ask what profit would have been if Kestrel had charged the normal 5% and released nothing.

**Year 2 (filling the jar)**

1. The normal charge is $5\% \times 130 = 6.5$.
2. The actual charge was 14.5, so 8.0 of extra expense pushed profit down.
3. Add it back: $14 + 8 = 22$.
4. Check against the cost structure: $0.40 \times 130 - 30 = 22$ ✓

**Year 3 (emptying the jar)**

1. The normal charge is $5\% \times 100 = 5.0$, which matches the actual charge.
2. The release of 6.0 pushed profit up without any new sale or cost saving.
3. Remove it: $16 - 6 = 10$.
4. Check: $0.40 \times 100 - 30 = 10$ ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="Reported versus underlying operating profit (svg_diagram)">  
<title>Reported versus underlying operating profit (svg_diagram)</title>  
<line x1="50" y1="220" x2="480" y2="220" stroke="currentColor" stroke-width="1" />  
<polyline points="80,108 200,44 320,140 440,108" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<polyline points="80,124 200,108 320,92 440,76" fill="none" stroke="`#2f81f7`" stroke-width="3" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<circle cx="80" cy="108" r="4" /><circle cx="200" cy="44" r="4" /><circle cx="320" cy="140" r="4" /><circle cx="440" cy="108" r="4" />  
<text x="80" y="98">14</text><text x="200" y="34">22</text><text x="320" y="160">10</text><text x="440" y="128">14</text>  
<text x="80" y="238">Year 1</text><text x="200" y="238">Year 2</text><text x="320" y="238">Year 3</text><text x="440" y="238">Year 4</text>  
</g>  
<g fill="`#2f81f7`" font-size="13" text-anchor="middle">  
<circle cx="80" cy="124" r="4" /><circle cx="200" cy="108" r="4" /><circle cx="320" cy="92" r="4" /><circle cx="440" cy="76" r="4" />  
<text x="80" y="144">12</text><text x="200" y="128">14</text><text x="320" y="80">16</text><text x="440" y="64">18</text>  
</g>  
<line x1="90" y1="258" x2="120" y2="258" stroke="`#2f81f7`" stroke-width="3" />  
<text x="128" y="262" fill="currentColor" font-size="13">Reported</text>  
<line x1="260" y1="258" x2="290" y2="258" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<text x="298" y="262" fill="currentColor" font-size="13">Underlying business</text>  
</svg>

Both lines total **60** over four years. The reserve moved profit between years but created none.

Using reserves or other judgments to make reported profit swing less than the business does is **profit smoothing**. A reserve filled in good years and drawn on in weak ones is nicknamed a **cookie jar**.

> [!question] Faded Example: Year 5  
> Revenue falls to 90. Reported operating profit is 9. The reserve opens at 4.0, adds 4.5, uses 4.5 and closes at 1.0.
>
> Find (a) the release, (b) profit without it, and (c) why reported profit can no longer stay smooth.

> [!check]- Answer & Why  
> **(a)** $4.0 + 4.5 - 4.5 - R = 1.0$, so $R = 3.0$.
>
> **(b)** $9 - 3 = 6$, which agrees with $0.40 \times 90 - 30 = 6$.
>
> **(c)** Only 1.0 remains. A release is limited by what is in the reserve, and even this remainder may be needed for real repairs. Reported profit has already dropped from 18 to 9.

#### The abstract rule

$$
\text{Closing} = \text{Opening} + \text{Added} - \text{Used} - \text{Released}
$$

$$
\text{Profit at a steady rate} = \text{Reported} + \text{Added} - \text{Normal charge} - \text{Released}
$$

Here, **normal charge** means revenue times a rate supported by the company's actual claims history.

### First-Principles Mechanism & Misconceptions

#### How a release travels through three statements

Take Kestrel's Year 3 release of 6:

| Statement | Effect |
| --- | --- |
| Income statement | Expense is 6 lower, so profit is 6 higher |
| Balance sheet | Reserve liability falls 6; retained earnings (inside equity) rise 6 |
| Cash flow statement | Starts with profit that includes +6, then subtracts the 6 fall in the reserve |
| **Cash** | **No change** |

The balance sheet still balances, because one claim on the assets simply moved from liabilities to equity.

If warranty is the only gap between profit and cash, operating cash flow is 14, 22, 10 and 14. Reported profit is 12, 14, 16 and 18. **Net profit and cash generation are different measures**, and here the cash line follows the business more closely.

#### Misconception 1: smooth profit means low risk

**Predict:** Is a company reporting 12, 14, 16, 18 safer than one reporting 14, 22, 10, 14?

**Refute:** These are the same Kestrel. In Year 2, contribution is 52 and operating profit is 22, so operating leverage is $52 / 22 \approx 2.36$. A 23% revenue fall therefore cuts profit by about 55%.

**Repair:** Smoothness describes the reported line. Risk comes from the business: how demand moves and how much cost is fixed.

#### The big bath

Now reverse the timing. In a year that already looks bad, management records a far larger loss than needed. This is a **big-bath write-off**. The reasoning is that one terrible year may be forgiven, and later years will look like a recovery.

Harbor Home holds inventory costing 20 that it will sell next year for 30. Suppose an honest write-down is 3, but management writes down 12.

|  | Honest | Big bath |
| --- | --- | --- |
| This year: write-down expense | (3) | (12) |
| Inventory left on balance sheet | 17 | 8 |
| Next year: revenue | 30 | 30 |
| Next year: cost of goods sold | (17) | (8) |
| Next year: gross profit | **13** | **22** |
| Next year: gross margin | 43% | 73% |
| Two-year total | **10** | **10** |

Neither write-down moves cash. Customers pay 30 in both versions.

#### Misconception 2: a one-time write-off stays in one year

**Predict:** The write-off happens once. Can next year's profit be clean?

**Refute:** Harbor's next-year profit is 9 higher solely because the inventory carries a lower cost.

**Repair:** Follow the written-down asset forward. For inventory, the benefit arrives when it is sold. For equipment, it arrives as smaller depreciation expense in later years.

#### Misconception 3: GAAP statements cannot be managed

**Predict:** The company follows accounting standards. Does that settle whether the trend is honest?

**Refute:** A reserve is an estimate, often with a range of defensible values. Choosing the high end in good years and the low end in weak years can shape a trend while each number looks reasonable alone.

**Repair:** Read the pattern across years. Deliberately padding reserves to release later is **not** permitted by GAAP or IFRS, but intent can be hard to prove.

In a real case, the US Securities and Exchange Commission alleged in 2001 that Sunbeam had built improper reserves in 1996 and reversed them into 1997 profit.

**Boundary:** A release alone does not prove manipulation. An honest estimate can turn out too high and should then be corrected. The roll-forward shows **what moved**, not **why someone moved it**.

### Contrasting Cases

#### Case A: growth covering a weaker business

Northbeam, a software company, reports strong revenue growth. Its allowance covers customer bills it expects never to collect.

|  | Last year | This year |
| --- | --- | --- |
| Revenue | 20.0 | 28.0 |
| Reported operating profit | 1.0 | 2.0 |
| Year-end receivables, before allowance | 10.0 | 14.0 |
| Allowance: opening | 1.4 | 1.5 |
| + Added | 1.0 | 1.0 |
| − Written off (used) | (0.9) | (0.9) |
| − Released | 0 | (0.9) |
| Allowance: closing | 1.5 | 0.7 |
| Allowance as % of receivables | 15% | 5% |

At last year's charge rate of 5% of revenue, this year's charge would be 1.4:

$$
2.0 + 1.0 - 1.4 - 0.9 = 0.7
$$

Revenue grew 40%, but steady-rate profit **fell** from 1.0 to 0.7. **Revenue growth does not validate unit economics**: each revenue dollar now leaves 2.5 cents of operating profit instead of 5.

#### Non-example B: a reserve that grows with sales

| Tarn Tools warranty | Last year | This year |
| --- | --- | --- |
| Revenue | 50 | 65 |
| Opening | 1.8 | 2.0 |
| + Added | 2.0 | 2.6 |
| − Used | (1.8) | (2.2) |
| Closing | 2.0 | 2.4 |
| Added as % of revenue | 4% | 4% |

The reserve rises in a strong year, but the charge rate is unchanged and nothing is released. More products under warranty call for a larger reserve. **A bigger balance alone is not a cookie jar.**

#### Side by side

| Pattern | What you see | Effect on later profit |
| --- | --- | --- |
| Cookie jar | Charge rate high in good years, releases in weak ones | Weak years are lifted |
| Big bath | Oversized write-down in a bad year | Later costs are lower |
| Ordinary growth | Charges and claims move roughly with sales | No evident shift |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a reserve release raises profit but not cash. Trace all three statements.

> [!check]- Answer & Why  
> The release reduces an expense, so profit rises. On the balance sheet, the reserve liability falls and retained earnings rise. In the indirect method, the higher profit is offset by subtracting the fall in the reserve. Cash is unchanged because nobody paid or received anything.

> [!question] 2. Discrimination  
> Classify each as cookie-jar filling, big bath, or not enough evidence of either.
>
> - **X:** In a record year, the charge jumps from 3% to 8% of sales while claims stay unchanged.
> - **Y:** In a loss year, new managers write inventory far below what expected selling prices justify.
> - **Z:** After a redesign, claims fall from 5% to 2% of sales and part of the reserve is released.

> [!check]- Answer & Why  
> **X: cookie-jar filling pattern.** The expense rises without a matching change in claims.
>
> **Y: big bath.** The excess write-down will lower cost of goods sold when the items are sold.
>
> **Z: not enough evidence of either.** The release matches an observed change in claims. It still adds to current profit, so separate it when judging the trend.

> [!question] 3. Transfer: a company you have not seen  
> Marlow Furniture has a contribution margin ratio of 30% and fixed costs of 40 in both years. Its reserve covers expected product returns.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 200 | 170 |
| Reported operating profit | 20 | 21 |
| Returns reserve: opening | 16 | 16 |
| + Added | 8 | 6.8 |
| − Used | (8) | (6.8) |
| − Released | 0 | (10) |
| Closing | 16 | 6 |
>
> Diagnose Year 2. Give underlying profit, expected operating cash flow if this reserve is the only profit-to-cash gap, and whether the release can be repeated.

> [!check]- Answer & Why  
> **Underlying profit:** $21 - 10 = 11$, matching $0.30 \times 170 - 40 = 11$. Profit really fell from 20 to 11, or 45%, on a 15% revenue fall. This is operating leverage.
>
> **Operating cash flow:** $21 - 10 = 11$. The release is profit without cash.
>
> **Repeatability:** A release of 10 cannot recur from a balance of 6. The reported 5% profit rise is a poor guide to next year.
>
> The pattern is consistent with smoothing but does not establish intent.

> [!question] 4. Transfer: depreciation after a bath  
> In a loss year, a company writes equipment down from 40 to 28. It has four years of life left, no resale value at the end, and equal depreciation each year. What changes in those four years?

> [!check]- Answer & Why  
> Annual depreciation falls from $40/4 = 10$ to $28/4 = 7$. Operating profit is 3 higher each year, or 12 in total, which equals the earlier write-down. Cash does not improve, because depreciation is non-cash. If the 12 was excessive, later "recovery" includes a benefit manufactured by the bath.

> [!question] 5. Spiral link: the running tally  
> A reserve opens at 5, adds 3, uses 4 and closes at 1. How much was released? Why might two accountants estimate different charges for the same year?

> [!check]- Answer & Why  
> $5 + 3 - 4 - R = 1$, so $R = 3$. The closing balance alone would not tell you this: you need to separate **used** from **released**.
>
> The two accountants are estimating costs that have not happened yet. Reasonable judgment can differ. Choosing estimates to hit a desired profit is a different act from estimating the cost.

### Retention Anchors

**Primitives**

- **Reserve release:** reversing part of a reserve into profit.
- **Big-bath write-off:** an oversized loss now that lowers later expense.
- **Profit smoothing:** shifting reported profit so it swings less than the business.

**Causal edges**

- Extra charge in a good year → larger reserve → possible release later.
- Release → profit up, liability down, **no cash**.
- Excess write-down → lower asset value → higher later profit.
- Fixed costs plus falling revenue → sharper profit fall. If reported profit rises instead, find out why.

**Refuted**

- Smooth profit does not prove low risk.
- A one-time write-off can affect later years.
- Net profit is not cash generation.
- Revenue growth does not prove healthy unit economics.
- Following accounting standards on the surface does not prove an honest trend.

**Reading move:** Roll the reserve forward, compare added with used, isolate releases, then rebuild profit at a steady rate.

## Flattering the Cash Line

## Flattering the Cash Line

### Advance Organizer

**Where you are.** This is Chapter 7, on forensic red flags, meaning warning signs that a set of statements looks healthier than the business is.

**What you bring**

- **Rising profit, flat cash:** judgment calls in accounting can lift profit without lifting cash.
- **Payable days:** paying suppliers later leaves cash in your account for longer.
- **Free cash flow:** this is operating cash flow minus capital spending, and financing cash flow shows money raised from or returned to lenders and owners.

**The problem solved.** Many readers distrust profit and trust cash. But the operating cash flow line can be flattered too. You will learn to separate cash the business can produce again from cash that was borrowed or pulled forward.

> [!question] Entry Prediction  
> A furniture retailer reports net profit up from $18m to $24m, and operating cash flow up from $30m to $94m. Sales rose 25%, yet customers owe it *less* than a year ago. It owes suppliers $100m, up from $40m.
>
> How much of the $94m can the business produce again: nearly all, about half, or very little? Commit, and name the reason.

> [!check]- Answer & Why  
> **Very little, about $14m in this case.** The clues are that receivables fell while sales grew, and payables grew far faster than sales. Both raise cash. Neither shows that the stores got better at earning it. You will prove the $14m below.

### Concrete-to-Abstract Model

#### Three moves on a $100 bill

**1. Selling receivables (factoring).** A customer owes you $100 in 60 days. A finance firm (the *factor*) buys that invoice today for $98. You get cash now, but nothing arrives in 60 days, because the customer's payment belongs to the factor. The $2 is the price of getting paid early.

**2. Supplier finance program** (also called *reverse factoring*). You owe a supplier $100 in 60 days. You arrange for a bank to pay the supplier early, minus a fee, and you pay the bank the $100 on day 150. The supplier is happy, and you keep your cash for 90 extra days.

**3. Period-end cash window dressing.** A $100 bill is due December 29. You pay it on January 3. The December 31 balance sheet shows $100 more cash, and it is gone days later.

#### The supplier finance structure

```mermaid
flowchart LR
    S["Supplier"] -->|"1. delivers goods"| C["Company"]
    B["Bank"] -->|"2. pays supplier early, less a fee"| S
    C -->|"3. pays bank much later"| B
    B -.->|"if bank withdraws the program"| R["Company must pay sooner: cash drains"]
```

Ordinary trade credit has two parties: you and your supplier. Here a lender has stepped into the middle. The extra 90 days exist because a bank is willing to fund them, and the bank can stop, often just when the company looks weak.

The amount usually still sits in accounts payable, and payments still run through operating cash flow. (Some arrangements are classed as debt, depending on their terms.) US GAAP, from 2023, and IFRS, from 2024, require companies to report the size of these programs in the notes, the explanatory pages attached to the statements.

#### The picture to hold

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![A tank filled by a spring and a borrowed bucket, read by an inspector, with a pipe that later drains the borrowed water.](Attachments/ch07_it05_v1.jpg)
*The gauge reads one instant. It cannot tell spring water from borrowed water.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The **spring** is cash from normal operations. The **bucket** is a boost. The **level** is cash, a balance at an instant.

The analogy has limits. A factored invoice is not literally returned: the reversal is that the customer's payment never reaches you. And a program that keeps its size can stay in place for years.

#### The invariant

A boost raises this year's operating cash only to the extent that it **grew** during the year. Apply the roll-forward idea to each of the three balances:

$$
\text{Repeatable operating cash} = \text{Reported} - \Delta F - \Delta S - \Delta H
$$

Here $\Delta$ means closing amount minus opening amount.

| Symbol | Balance to track | Warning signs |
| --- | --- | --- |
| $F$ | Invoices sold that customers have not yet paid | Days sales outstanding (DSO) falls while sales grow; notes mention sold receivables |
| $S$ | Amount owed under supplier finance | Days payable outstanding (DPO) jumps; notes mention supplier finance |
| $H$ | Payments deliberately held past period end | Cash and payables spike at year-end, then fall early next period |

If a balance **shrank**, $\Delta$ is negative and you add cash back, because this year carried the cost of an earlier boost.

"Repeatable" here means cleared of these three boosts. It does not certify that everything left will recur.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Marlow & Pine

Marlow & Pine sells furniture through its own stores and in bulk to hotels on credit. All figures are in $m.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400 | 500 |
| Cost of goods sold | (240) | (300) |
| **Gross profit** | 160 | 200 |
| Operating expenses, including depreciation | (132) | (160) |
| **Operating profit** | 28 | 40 |
| Interest and fees | (4) | (8) |
| Tax | (6) | (8) |
| **Net profit** | 18 | 24 |

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 20 | 40 |
| Accounts receivable | 40 | 30 |
| Inventory | 60 | 80 |
| Property and equipment, net | 180 | 205 |
| **Total assets** | **300** | **355** |
| Accounts payable | 40 | 100 |
| Bank debt | 80 | 59 |
| Equity | 180 | 196 |
| **Total liabilities + equity** | **300** | **355** |

The statements link together: equity rises by profit less dividends ($180 + 24 - 8 = 196$), and the change in cash comes from the cash-flow statement in Step 4.

#### Step 1: Test the balances against sales

| Measure | Year 1 | Year 2 |
| --- | --- | --- |
| DSO | 37 days | 22 days |
| Days inventory outstanding | 91 days | 97 days |
| DPO | 61 days | 122 days |

**Why:** balances normally grow with activity. Receivables shrinking while sales rise, and payable days doubling, each need a cause.

#### Step 2: Find and size each boost

All three were zero at the end of Year 1. At the end of Year 2:

- **$F = 30$.** The notes show hotel invoices sold outright to a factor, so the factor bears the loss if a hotel never pays. Under the rules, that sale removes the receivable and the cash counts as operating. (If Marlow had kept the main risk, it would generally be recorded as borrowing.)
- **$S = 40$.** The notes show this much of accounts payable sits in a supplier finance program.
- **$H = 10$.** This is your estimate from the first-quarter report: bills due in late December were paid in January. Companies rarely state this outright.

**Why:** the warning signs tell you where to look. The amounts tell you how much to remove.

#### Step 3: Restate operating cash

$$
94 - 30 - 40 - 10 = 14
$$

**Why:** reported operating cash flow *more than tripled* from $30m. Repeatable operating cash *fell by more than half*.

#### Step 4: Carry it through the cash-flow statement

| Cash-flow statement | Year 1 | Year 2 reported | Year 2 restated |
| --- | --- | --- | --- |
| Net profit | 18 | 24 | 24 |
| Add back depreciation | 18 | 20 | 20 |
| Receivables change | (4) | 10 | (20) |
| Inventory change | (6) | (20) | (20) |
| Payables change | 4 | 60 | 10 |
| **Operating cash flow** | **30** | **94** | **14** |
| Capital spending | (25) | (45) | (45) |
| **Free cash flow** | **5** | **49** | **(31)** |
| Dividends | (6) | (8) | (8) |
| Bank debt change | 3 | (21) | (21) |
| Factoring and supplier finance funding | 0 | 0 | 70 |
| **Change in cash** | **2** | **20** | **10** |

**Why:** the factor's and bank's $70m is funding, so it belongs in financing. The held $10m is not funding at all. In the restated view it has simply been paid.

#### Step 5: Check the restated balance sheet

| Year 2 year-end | Reported | Restated |
| --- | --- | --- |
| Cash | 40 | 30 |
| Receivables | 30 | 60 |
| Inventory + property and equipment | 285 | 285 |
| **Total assets** | **355** | **375** |
| Accounts payable | 100 | 50 |
| Debt and debt-like funding | 59 | 129 |
| Equity | 196 | 196 |
| **Total liabilities + equity** | **355** | **375** |

It balances. Marlow appeared to double its cash *and* repay debt. Restated, debt-like funding rose from $80m to $129m. Underlying DSO is 44 days (hotels are paying more slowly), and underlying DPO is unchanged at 61 days.

#### Step 6: Ask whether the growth pays

Of the $100m sales growth, $60m came from hotels and $40m from 10 new stores. Here is one store per year, in $m:

| One store | Mature | New, first year |
| --- | --- | --- |
| Sales | 8.0 | 4.0 |
| Cost of goods sold (60%, variable) | (4.8) | (2.4) |
| Delivery and payment costs (5%, variable) | (0.4) | (0.2) |
| Rent, staff, utilities (fixed) | (1.9) | (1.9) |
| **Store-level contribution** | **0.9** | **(0.5)** |

Each sales dollar leaves 35 cents after variable costs. A store therefore breaks even at $1.9 / 0.35 \approx 5.4$, or $5.4m of sales. New stores are below that. Each costs $4.5m to open and would repay it in 5 years *only if* it reaches mature performance. Growth has added fixed costs before it has proved it can cover them.

#### Misconception repair

| Tempting belief | What Marlow shows | Better rule |
| --- | --- | --- |
| Rising operating cash flow proves earnings are real | Cash flow tripled while repeatable cash fell | Test where the cash came from |
| Supplier finance is ordinary trade credit | A bank funds $40m and can withdraw | Treat it as debt-like |
| Net profit equals cash generated | Profit 24, reported cash 94, repeatable cash 14 | Reconcile all three |
| Fast sales growth proves the unit economics | New stores lose $0.5m each in year one | Test contribution per unit |
| Following GAAP or IFRS rules out flattery | These moves can all be reported within the rules | Compliance limits the latitude; it does not remove it |

None of this proves fraud. Factoring and supplier finance are legitimate tools. The error is reading their cash as if operations had earned it.

#### Faded practice: Tallyfox

Tallyfox sells software subscriptions. It factors annual invoices and runs a supplier finance program for its cloud hosting bills. Reported operating cash flow is $18m and capital spending is $6m.

| Balance, $m | Opening | Closing |
| --- | --- | --- |
| Sold invoices still unpaid by customers | 6 | 15 |
| Supplier finance owed | 5 | 2 |
| Payments held past year-end | 2 | 7 |

Step 1 is done for you: $\Delta F = 15 - 6 = 9$, so subtract **9**, not 15. The first $6m of the program already existed at the start of the year.

> [!question] Finish the restatement  
> Find $\Delta S$ and $\Delta H$, then repeatable operating cash flow and restated free cash flow.

> [!check]- Answer & Why
>
> - $\Delta S = 2 - 5 = -3$. The program shrank, so Tallyfox used $3m of this year's cash to unwind an earlier boost. Subtracting a negative adds it back.
> - $\Delta H = 7 - 2 = 5$. Holding $7m helped this year, but paying last year's held $2m hurt it. The net boost is $5m.
> - Repeatable operating cash: $18 - 9 - (-3) - 5 = 7$, or $7m.
> - Free cash flow: reported $18 - 6 = 12$; restated $7 - 6 = 1$.
>
> Most of the apparent spare cash was not produced by repeatable operations.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why starting a supplier finance program raises operating cash flow without improving the business. Then say what happens if the bank ends it.

> [!check]- Answer & Why  
> The bank pays the supplier, so the company's own payment moves later. Less cash leaves during the period, and payables rise, which the cash-flow statement counts as a source of operating cash. Sales, costs and margins need not change at all.
>
> Economically, the company has borrowed from a bank to pay a supplier. If the bank withdraws, and suppliers will not wait as long on their own, the company must pay sooner. Payables shrink and cash drains, possibly when it is least able to raise more.

> [!question] 2. Transfer to a new case  
> Quillstack, a software company, grew revenue 40% and reports a net loss of $6m. Operating cash flow went from negative $4m last year (no boosts) to **positive $8m**.
>
> - In December it offered a large discount for paying three years upfront. It collected $9m that relates to years two and three, recorded as deferred revenue.
> - Sold invoices still unpaid by customers rose from zero to $4m.
> - A typical customer pays $500 a month at a 70\% gross margin, 4\% of customers leave each month, and winning one costs $9,000.
>
> (a) Restate operating cash flow. (b) Does the growth show a healthy business?

> [!check]- Answer & Why  
> **(a)** $8 - 9 - 4 = -5$, or **negative $5m**, slightly worse than last year.
>
> The $4m is factoring. The $9m is not debt, and it properly counts as operating cash under the rules. But it is a **pulled-forward boost**: those customers will not pay again in years two and three, while Quillstack must still serve them. The normal first-year prepayment is not removed.
>
> **(b)** No. Monthly gross profit per customer is $500 \times 0.70 = 350$, or $350. Average lifetime is $1 / 0.04 = 25$ months. Undiscounted lifetime value is $350 \times 25 = 8{,}750$, or $8,750, **below** the $9,000 cost of winning the customer. Payback takes about 26 months, longer than the average customer stays.
>
> On these figures, faster growth loses more money. The discount would lower lifetime value further for those who took it. The positive cash line hid both problems.

### Retention Anchors

**Core primitives**

- **Factoring:** selling what customers owe you, to get cash early for a fee.
- **Supplier finance:** a bank pays your supplier, and you pay the bank later.
- **Window dressing:** timing payments or collections to flatter cash on the reporting date.

**Causal edges**

- Sold receivables grow → receivables fall → operating cash rises.
- Supplier finance grows → payables rise → operating cash rises, along with debt-like risk.
- Payments held past year-end → cash and payables both rise → both reverse soon after.
- Boost shrinks → operating cash is depressed.

**Boundary conditions**

- Adjust cash flow by the **change** in a boost, not its total.
- Adjust the balance sheet by the **level** still outstanding.
- A steady program adds no change to this year's cash flow, but its withdrawal risk remains.
- A warning sign is a reason to look, not proof of wrongdoing.
- Cleaner cash flow still needs sound unit economics behind it.

## Adjusted Profits and Recurring One-Offs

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

## Following the Trail Into the Footnotes

## Following the Trail Into the Footnotes

### Advance Organizer

**Where you are.** You can now spot movements that look wrong. This unit is about finding the company's own written explanation for them.

**What you already have.** Five quick refreshers:

- **Revenue pulled forward:** sales are recorded sooner than the economics justify.
- **Expenses dressed as assets:** costs are parked on the balance sheet, so today's profit looks higher.
- **Cookie jars and big baths:** reserves and write-offs shift profit between periods.
- **Flattering the cash line:** timing or financing moves lift operating cash flow.
- **Adjusted profits:** management leaves costs out of its preferred measure, including "one-time" costs that keep returning.

**The problem solved here.** A suspicious number raises a question but does not answer it. The answer is often in the **footnotes** (also called *notes*): the numbered explanations that follow the three statements and form part of them. A **disclosure** is any fact the company reports there or elsewhere to explain its numbers.

In *The Judgments Inside the Numbers*, you saw that figures such as depreciation depend on estimates. Now you will find where those judgments are written down.

> [!question] Entry Prediction  
> A store chain reports the following, in $ millions. It pays no interest or tax, and its working capital did not change.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 520 |
| Cost of goods sold | (300) | (312) |
| Cash operating expenses | (150) | (156) |
| Depreciation | (30) | (20) |
| **Operating profit = net profit** | **20** | **32** |
| Operating cash flow | 50 | 52 |
>
> Revenue rose 4% and profit rose 60%. What do you think happened, and what sentence would you look for in the footnotes?

> [!check]- Answer & Why  
> Gross margin stayed at 40% and cash operating expenses stayed at 30% of revenue. The unusual movement is **depreciation**, which fell by 10.
>
> Look for a sentence saying equipment is now expected to last **longer**. The same cost spread over more years gives a smaller yearly expense. You would also look for large disposals or write-downs of equipment, which can lower later depreciation.
>
> Cash flow supports the suspicion about where to look: depreciation is non-cash, so changing it moves profit without bringing in a dollar.

### Concrete-to-Abstract Model

#### The concrete case

The equipment note says:

> "At the start of Year 2, we revised the estimated useful life of store equipment from 5 years to 8 years. This reduced depreciation expense by $10 million for the year."

Now rebuild Year 2 on the old assumption:

|  | Year 1 | Year 2 reported | Year 2, old useful life |
| --- | --- | --- | --- |
| Operating profit | 20 | 32 | $32 - 10 = 22$ |
| Growth from Year 1 |  | 60% | **10%** |

Of the 12 increase in profit, **10 came from a new assumption** and 2 from trading. Operating cash flow rose by that same 2.

#### Three kinds of disclosure

**1. Accounting policy disclosures** state the *rules* the company follows: when it records revenue, which costs it records as assets, how it values inventory. Look for a note titled something like "Significant Accounting Policies."

**2. Changes in estimates** are revisions to the *assumptions* fed into those rules: useful life, expected bad debts, expected returns. They usually appear in the note for the affected account. A revised estimate changes the current and future periods. Past years are **not** redone, so Year 1 above still uses 5 years while Year 2 uses 8.

A change of *policy* is different: earlier years are usually restated to match.

**3. Off-balance-sheet commitments** are promises that will require cash, or might, but do not yet appear as liabilities. Examples:

- A signed order that the company cannot cancel, for goods not yet delivered.
- A **lease** (a contract to pay for the use of property) that is signed but has not started. Most leases go on the balance sheet once they start.
- A **guarantee**: a promise to pay someone else's debt if they do not.

#### The structure

```mermaid
flowchart TD
    A["Suspicious movement in the statements"] --> B{"What could produce it?"}
    B -->|"A recording rule"| C["Accounting policy note"]
    B -->|"A revised assumption"| D["Note for the affected account"]
    B -->|"A promise not yet recorded"| E["Commitment, lease and guarantee notes"]
    C --> F["Find: what, when, how much, which direction"]
    D --> F
    E --> F
    F --> G{"What does the wording show?"}
    G -->|"The suspected cause is there"| H["Confirmed: measure its effect"]
    G -->|"The suspected cause is ruled out"| I["Cleared"]
    G -->|"Silent or vague"| J["Still open"]
```

**The invariant:** the statements show the *results*. The notes show the *rules*, the *assumptions* and many of the *promises* behind or outside those results.

#### From movement to wording

| Movement you see | Where to look | Wording that would matter | Wording that would help clear it |
| --- | --- | --- | --- |
| Receivables grow much faster than revenue | Revenue policy and receivables notes | "bill-and-hold," "extended payment terms," "unbilled" | Revenue recorded on delivery, payment terms unchanged |
| Profit up, depreciation down | Property and equipment note | "revised useful life" | Lives unchanged |
| Capitalized assets swell, expenses shrink | Capitalized-cost policy | "we now capitalize" | Same rule, with similar kinds of cost included |
| Bad-debt allowance falls while receivables rise | Allowance roll-forward | "reversal," "reduced our estimate" | The fall is from write-offs of accounts already provided for |
| Receivables drop, cash jumps | Receivable sale or transfer note | "sold," "with recourse" (seller still bears unpaid amounts) | No sales of receivables |
| Payables jump, cash jumps | Supplier finance note | "participating suppliers," "confirmed amounts" | No program, or program balance unchanged |

"Adjusted profit" is reconciled mostly in earnings announcements or management's commentary. Those reconciliations usually sit outside the audited notes.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the cash surge

Northgate Outfitters reports, in $ millions, with no interest, tax, borrowing or dividends:

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,200 | 1,200 |
| Cost of goods sold | (730) | (730) |
| Cash operating expenses | (410) | (410) |
| Depreciation | (20) | (20) |
| **Net profit** | **40** | **40** |

| Balance sheet, year end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 150 |
| Inventory | 146 | 146 |
| Equipment, net | 200 | 200 |
| **Total assets** | **376** | **496** |
| Accounts payable | 120 | 200 |
| Equity | 256 | 296 |
| **Liabilities + equity** | **376** | **496** |

| Cash flow | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 40 | 40 |
| Add depreciation | 20 | 20 |
| Increase in payables | 0 | 80 |
| **Operating cash flow** | **60** | **140** |
| Equipment purchases | (20) | (20) |
| **Free cash flow** | **40** | **120** |

**Step 1: Name the movement.** Operating cash flow rose by 80 while profit was flat.  
*Why:* a precise movement tells you which note to open.

**Step 2: Trace the link.** The whole 80 is the rise in payables. Days payable went from $120/730 \times 365 = 60$ to $200/730 \times 365 = 100$.  
*Why:* the same 80 appears on the balance sheet and the cash-flow statement. Northgate is holding cash longer, not earning more.

**Step 3: Open the note.** It reads:

> "Under our supplier finance program, a bank pays participating suppliers early and we pay the bank later. Confirmed amounts outstanding, included in accounts payable, were $80 million at the end of Year 2 and nil at the end of Year 1."

**Step 4: Read the operative words.**

- **"Bank pays… we pay the bank later":** a lender now stands between Northgate and its suppliers.
- **"Included in accounts payable":** the benefit shows up in operating cash flow, not financing.
- **"$80 million… nil":** the program accounts for the full increase.

**Step 5: Give a verdict and adjust.** Confirmed. Treating the 80 as borrowing gives operating cash flow of $140 - 80 = 60$, the same as Year 1.  
*Why it matters:* the lift does not repeat unless the program keeps growing. If the bank withdraws it and terms return to 60 days, about 80 of extra cash must go out.

This treatment can comply with the accounting rules and be openly disclosed. A headline claiming "cash generation more than doubled" would still mislead.

#### Your turn: the debt-free coffee chain

Cedar Coffee has $90 million in cash, **no debt**, and $20 million of yearly free cash flow. Management says new stores pay back in 5 years. Its lease note reads:

> "We have signed non-cancellable 10-year leases for 100 stores that have not yet commenced. Total future payments are $240 million."

*Non-cancellable* means Cedar cannot simply walk away. *Commenced* means the period of use has begun.

The planned economics of **one** new store, per year in $ thousands:

|  | Plan |
| --- | --- |
| Sales | 1,000 |
| Variable costs (60%) | (600) |
| Contribution margin | 400 |
| Rent (fixed) | (240) |
| Other fixed costs | (100) |
| **Store-level contribution** | **60** |

Each store costs $300 thousand to fit out, so planned payback is $300/60 = 5$ years.

Steps 1 and 2 are done for you. The **movement** is a large store expansion that today's balance sheet does not show as debt. The **link** is that signed rent becomes a fixed cost once the stores open.

> [!question] Faded Step: finish Steps 3 to 5
>
> 1. How much yearly rent has Cedar committed to?
> 2. If sales come in 10% below plan, what are one store's contribution and payback?
> 3. Which words in the note matter, and what different wording would ease the concern?

> [!check]- Answer & Why
>
> 1. $240/10 = 24$, so about **$24 million a year**, assuming level payments. This exceeds current free cash flow of $20 million. The new stores should add cash of their own, so this does not show that Cedar cannot pay. It shows how much depends on those stores performing.
> 2. Sales are 900, variable costs 540 and contribution margin 360. Subtract 340 of fixed costs to get **20**. A 10% sales miss cuts store-level contribution by 67%. Payback becomes $300/20 = 15$ years, **longer than the 10-year lease**. That is operating leverage: rent does not fall when sales do.
> 3. The key words are **"non-cancellable," "10-year," "not yet commenced"** and **"$240 million."** The concern would ease if Cedar could cancel without penalty, or if rent rose and fell with store sales.
>
> "No debt" is accurate, but it does not mean "no large fixed obligations."

#### Misconception repair

| Tempting belief | Why it fails |
| --- | --- |
| "Everything important is on the face of the statements." | Cedar's $240 million promise was not a liability on its balance sheet. The store chain's income statement showed lower depreciation but not why. |
| "Footnotes are only boilerplate." | Some wording is standard. Company-specific amounts, dates and terms such as "revised," "non-cancellable" or "with recourse" can change your reading. |
| "It follows the rules, so it cannot flatter." | A permitted and disclosed estimate change produced most of a 60% profit rise. |
| "Profit is up, so cash must be up." | The store chain's profit rose by 12 and its operating cash flow by only 2. |

A silent note does not automatically clear a company. Routine estimate revisions are not always spelled out.

### Exit Check (Production & Transfer)

> [!question] A fast-growing software company  
> Lumen Desk sells subscription software. Figures are in $ millions, with no interest, tax or working-capital changes.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 100 | 150 |
| Cost of revenue | (25) | (45) |
| Sales and marketing | (55) | (80) |
| Development expense, including amortization | (30) | (20) |
| **Operating profit** | **(10)** | **5** |
| Operating cash flow | (10) | 10 |
| Capitalized software development (investing) | 0 | (25) |
| **Free cash flow** | **(10)** | **(15)** |
>
> The note reads: "Beginning in Year 2, we capitalize qualifying software development costs. We capitalized $25 million and recorded $5 million of amortization."
>
> 1. Explain why operating cash flow improved while free cash flow got worse.
> 2. Calculate Year 2 operating profit if all development spending had been expensed.
> 3. Does 50% revenue growth show that the economics improved?
> 4. What further wording in the note would you want, and why?

> [!check]- Answer & Why
>
> 1. The $25 million was still paid in cash, but it now appears under **investing** activities. Operating cash flow no longer carries it. The $5 million amortization is non-cash, so it is added back: $5 + 5 = 10$. Free cash flow subtracts the investment: $10 - 25 = -15$.
> 2. Total development spending was $20 - 5 + 25 = 40$. Operating profit would be $150 - 45 - 80 - 40 =$ **(15)**. Equivalently, $5 - 25 + 5 = -15$.
> 3. **No.** On the expensed basis, the loss widened from 10 to 15. Gross margin also fell from 75% to 70%. Growth brought more revenue, but these figures do not show a healthier business.
> 4. Look for **which costs qualify, when capitalization starts, why none were capitalized before, and how long amortization runs**. A real change in the kind of development work could justify new treatment. A looser threshold or a long amortization period would make the profit improvement more suspect. The note confirms the accounting effect, but it does not by itself establish an intent to mislead.

### Retention Anchors

**Core primitives**

- **Policy disclosure:** the rule used to record something.
- **Change in estimate:** a revised assumption, applied now and going forward.
- **Off-balance-sheet commitment:** a promise of possible or future payment that is not yet recorded as a liability.

**Causal edges**

- Longer useful life → lower depreciation → higher profit, with no direct cash gain.
- New supplier finance → higher payables → higher operating cash flow, which may reverse.
- More capitalization → higher current profit and operating cash flow, with the spending shown under investing.
- Signed fixed payments → higher fixed costs later → profit more sensitive to sales.

**Boundary conditions**

- A disclosed, permitted choice can still flatter results.
- Confirming an accounting effect does not prove fraud.
- A vague or silent note leaves the question open.
- A commitment spread over years is not all due today.

**The reading habit:** name the movement, choose the note, then find **what changed, when, by how much and in which direction**.

## Chapter 7 Synthesis: Forensic Red Flags: Compliant Is Not the Same as Honest

This chapter comes down to one question: **how much of this result would survive a stricter but reasonable view?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pressure to show a good result"] --> J["Room for judgment or timing"]

    J --> R["Pull revenue forward"]
    J --> E["Capitalize costs or stretch asset life"]
    J --> C["Build and release reserves, or take a big bath"]
    J --> F["Factor, use supplier finance, delay payments"]
    J --> A["Adjust the headline measure"]

    R --> R1["Profit up, receivables or unbilled assets up"]
    E --> E1["Profit and assets up, operating cash up only if costs are capitalized"]
    C --> C1["Profit moves between years, no cash effect"]
    F --> F1["Operating cash up for a while"]
    A --> A1["Headline up, statements unchanged"]

    R1 --> N["Read the footnotes: what changed, when, how much, which way"]
    E1 --> N
    C1 --> N
    F1 --> N
    A1 --> N

    N --> X["Recast on a stricter basis"]
    X --> U["Test unit economics and earnings quality"]
    U --> V{"Is the gap explained and supported?"}
    V -->|"Yes"| OK["Judgment looks reasonable"]
    V -->|"No or unclear"| Q["Investigate further; this alone does not prove fraud"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First one is... | Second one is... | How to tell them apart | Common mistake |
| --- | --- | --- | --- | --- |
| Aggressive judgment vs fraud | A favorable but arguable choice | Knowing deception about facts that matter | Look for evidence of knowledge and deceit, such as hidden side letters | Calling every red flag fraud |
| Channel stuffing vs bill-and-hold | Extra goods pushed to a reseller | Billed goods still held by the seller | Ask where the goods are and who controls them | Treating shipment, or non-shipment, as the whole answer |
| Capitalizing costs vs stretching asset life | Moves a cost onto the balance sheet | Spreads an existing asset's cost over more years | Capitalizing running costs raises operating cash flow; a longer life does not change cash (ignoring tax) | Saying both flatter cash |
| Reserve release vs big bath | Profit goes up now | Profit goes down now, helping later years | Roll the reserve or asset value forward | Ignoring a "one-time" charge after its year |
| Factoring vs supplier finance | Collects from customers early | Pays the bank for supplier bills later | Watch receivables sold for the first, financed payables for the second | Missing the debt-like risk |
| Change in boost vs level of boost | Adjusts this year's cash flow | Adjusts the year-end balance sheet | Ask "flow during the year" or "amount still outstanding" | Subtracting the whole balance from cash flow |
| Accounting choice vs adjusted measure | Changes the reported statements | Changes what the headline counts | Reconcile the headline back to reported profit | Assuming a reconciliation proves the add-backs are fair |

### Interleaved Practice Set

For all problems, ignore taxes and financing fees.

> [!question] Problem 1: Strong year?  
> A software firm reports operating profit of 200 and operating cash flow of 260. The notes show:
>
> - It capitalized 90 of routine maintenance staff cost this year, and amortized 30 of such costs.
> - Sold receivables still unpaid by customers were 40 last year-end and 100 this year-end. These were treated as sales.
>
> On a stricter view, what are operating profit and operating cash flow? What changes on the balance sheet for the sold receivables?

> [!check]- Answer & Why  
> **Profit:** 200 − 90 + 30 = **140**. Expense the running cost, and remove the amortization that would no longer exist.
>
> **Operating cash flow:** 260 − 90 − 60 = **110**. The 90 moves from investing to operating outflow. Only the 60 *increase* in sold receivables comes out. Amortization is non-cash, so the 30 does not affect cash flow.
>
> **Balance sheet:** add back **100** of receivables and **100** of debt-like financing, using the full level outstanding. The capitalized asset would also be removed.

> [!question] Problem 2: A 20% profit rise  
> Profit rose from 100 to 120. This year includes:
>
> - A warranty reserve release of 25.
> - A December shipment to a distributor: revenue 60, cost of goods 36. A side letter says the distributor pays only if it resells, and may return the rest. Treat this as not yet a sale.
>
> Last year had no similar items. What happened to underlying profit, and what did these two items do to cash?

> [!check]- Answer & Why  
> **Underlying profit:** 120 − 25 − (60 − 36) = **71**, down **29%** from 100.
>
> Remove only the shipment's *profit* of 24, not its revenue of 60, because its cost goes back into inventory too.
>
> **Cash:** neither item brought in any cash this year. The release is a bookkeeping reversal, and the distributor has not paid.

> [!question] Problem 3: Two headlines  
> Equipment cost 400, with no resale value, and was being depreciated evenly over 5 years. After 2 years, the firm raises the **total** life to 8 years. This year's net profit is 150.
>
> The firm also adds back restructuring costs of 32 and reports "adjusted profit" of 182. It has had restructuring costs of 30, 35 and 28 in the three earlier years.
>
> What is this year's profit on a like-for-like basis? Does the life change affect cash or EBITDA?

> [!check]- Answer & Why  
> **Old depreciation:** 400 ÷ 5 = 80 a year. After 2 years, 240 remains.
>
> **New depreciation:** 240 ÷ 6 remaining years = 40 a year. Profit is therefore **40 higher** than under the old assumption.
>
> **Like-for-like profit:** 150 − 40 = **110**. Do not add back the 32, because restructuring has appeared four years running. The headline of 182 is 72 higher than this view.
>
> **Cash and EBITDA:** the life change affects **neither**. EBITDA already excludes depreciation.
>
> The longer life may be justified. The note should explain why.

> [!question] Problem 4: The new chief executive  
> In Year 1, a new chief executive wrote good inventory down from 100 to 20. In Year 2, it sold for 150. Also, a supplier bill of 45 normally paid on 31 December of Year 2 was paid on 3 January. Reported Year 2 operating cash flow was 90.
>
> Compare reported and stricter gross margin on this stock. What is Year 2 cash flow with normal payment timing?

> [!check]- Answer & Why  
> **Reported margin:** (150 − 20) ÷ 150 = **87%**.
>
> **Without the excess write-down:** (150 − 100) ÷ 150 = **33%**.
>
> Across both years, total profit on this stock is still 50 (−80, then +130). The write-down moved profit between years and made the "turnaround" look dramatic.
>
> **Cash flow:** 90 − 45 = **45**. Year 3 will carry the delayed payment, so its cash flow will be depressed by it.

### Novel Transfer Challenge

> [!question] The scooter fleet  
> An e-scooter rental company is raising money to triple its fleet. Each scooter costs 600. Per scooter per month, it earns 80, spends 35 on charging and collection, and needs 15 of routine repairs.
>
> Its investor slide shows **20 profit per scooter per month**: 80 − 35 − 25 depreciation, assuming a 24-month life. Repairs are capitalized and left off the slide. Service records suggest scooters last about **12 months**.
>
> Company-wide this year:
>
> - Reported operating cash flow is 6m.
> - Capitalized repairs are 3m.
> - Supplier-financed running bills rose from 2m to 9m.
> - "One-time" vandalism losses are excluded from adjusted profit for the third year in a row.
>
> Would you expect tripling the fleet to help? What is stricter operating cash flow? What would you check next?

> [!check]- Answer & Why  
> **Unit economics:** 80 − 35 − 15 − (600 ÷ 12) = **−20 per scooter per month**.
>
> Over 12 months, each scooter produces (80 − 35 − 15) × 12 = 360 before its purchase cost of 600. That is a **loss of 240 per scooter**, even before vandalism.
>
> Even if the 24-month life were right, including repairs cuts monthly profit from 20 to **5**.
>
> **Growth:** on these figures, tripling the fleet would multiply the losses. It could only help if price, usage, costs or scooter life improved enough.
>
> **Operating cash flow:** 6m − 3m − (9m − 2m) = **−4m**. The reported inflow becomes an outflow.
>
> **Check next:**
>
> - Asset life: the depreciation policy, any change to it, and actual retirement records.
> - Capitalization: what the repair spending buys, and whether it creates a lasting benefit.
> - Supplier finance: payment terms, amounts due soon, and what happens if the bank withdraws.
> - Adjusted profit: the vandalism history and the walk back to reported profit.
>
> **Conclusion:** the business case is unsupported on this evidence. That is a serious reason not to rely on the slide, but it does not by itself prove fraud. Intent and knowledge are separate questions.


# Blind Diagnosis: A Company You Have Never Seen

## A Diagnostic Order of Questions

## A Diagnostic Order of Questions

### Advance Organizer

**Goal.** You receive a company you have never seen: an income statement, a balance sheet, a cash-flow statement, some unit metrics and a few footnotes. You will judge its economic health without help.

**When this applies.** Use this procedure on a company that sells goods or services, when nobody has told you what is wrong with it.

**What you bring** (one line each):

- **Anomaly drill:** an odd pattern in the statements can point to a specific trap.
- **Liquidity and runway:** compare liquid assets with near-term bills, and see how many months the cash lasts.
- **Cohorts:** new sales can hide decay among older customers.
- **Footnotes:** the notes reveal the judgments behind the numbers.

**The procedure in one line:** ask five questions in a fixed order, and answer each against a comparison.

All companies and peer figures in this unit are invented for teaching.

> [!question] Entry Prediction  
> Alder & Pine, a home-goods retailer, reports these results for Year 2:
>
> - Revenue up 30%
> - Net profit up 60%
> - Current ratio (current assets ÷ current liabilities) of 1.45, against 1.5 for similar retailers
> - Interest coverage (operating profit ÷ interest) of 5 times
>
> Is it healthier than last year? Which single line would you check before answering?

> [!check]- Answer & Why  
> You cannot tell yet, and the company turns out to be much weaker. Check **operating cash flow** and the **cash balance**. Operating cash flow is −$19 million, and cash fell from $30 million to $8 million.
>
> All four figures above are correct. None of them answers whether the company can pay its bills. Profit records value earned minus value used up, while cash records money that actually moved.

---

### Conceptual Why + Worked Example

#### Why a list of ratios is not a diagnosis

You could compute thirty ratios for Alder. Some would look good and some bad, and you would still have no conclusion. A **diagnosis** answers questions about the business, and a ratio is useful only as evidence for one of them.

The **diagnostic question order** is:

```mermaid
flowchart TD
    Q0["Start: do the three statements tie together?"] --> Q1["1. Can it survive?<br/>cash, runway, debt due"]
    Q1 --> Q2["2. Is the cash real?<br/>profit vs operating cash, working capital"]
    Q2 --> Q3["3. What drives profit?<br/>fixed and variable costs, leverage"]
    Q3 --> Q4["4. Does each unit pay?<br/>store, order or customer economics"]
    Q4 --> Q5["5. Can the numbers be trusted?<br/>footnotes, estimates, red flags"]
    Q5 -. "revise earlier answers" .-> Q1
```

| Order | Why it sits here |
| --- | --- |
| 1. Survive | A company that runs out of cash never collects its future profits. |
| 2. Cash real | Profit can rise while cash drains away. |
| 3. Drivers | Once you know what profit is worth in cash, ask what would move it. |
| 4. Unit | Growth helps only if each added store, order or customer pays back. |
| 5. Trust | By now you know which numbers your answers lean on, so you know which to test. |

#### The comparison rule

A ratio has **no universal good or bad value**. Judge it with two comparisons:

- **Own history:** the same company and measure in earlier periods. This shows *change*.
- **Peers:** companies with a similar business model in the same period. This shows whether the *level* is unusual.

|  | Close to peers | Far from peers |
| --- | --- | --- |
| **Stable vs. own history** | Nothing flagged (still not proof of health) | A lasting difference in model or policy to understand |
| **Moved vs. own history** | A change to explain, possibly industry-wide | Start investigating here |

Business-model fingerprints tell you who counts as a peer. A grocer turns inventory fast and often collects from shoppers before paying suppliers. A software firm has little inventory and a high gross margin. An airline carries heavy assets and large fixed costs. Comparing across these types misleads.

#### The case: Alder & Pine

**Income statement** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 200 | 260 |
| Cost of goods sold | 120 | 156 |
| Gross profit | 80 | 104 |
| Cash operating expenses | 60 | 78 |
| Depreciation | 8 | 6 |
| Operating profit | 12 | 20 |
| Interest | 2 | 4 |
| Tax | 2.5 | 4 |
| **Net profit** | **7.5** | **12** |

**Balance sheet at year-end** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 8 |
| Accounts receivable (customers owe Alder) | 10 | 32 |
| Inventory | 30 | 57 |
| Equipment, net of depreciation | 60 | 84 |
| **Total assets** | **130** | **181** |
| Accounts payable (Alder owes suppliers) | 20 | 32 |
| Debt (portion due within 12 months) | 30 (5) | 57 (35) |
| Equity | 80 | 92 |
| **Liabilities + equity** | **130** | **181** |

**Cash-flow statement** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Operating cash flow | 14 | −19 |
| Investing (equipment bought) | −10 | −30 |
| Financing (net borrowing) | 0 | 27 |
| Change in cash | 4 | −22 |

**Unit metrics and footnotes, Year 2**

- Stores went from 20 to 28. Same-store sales (sales at stores already open a year earlier) fell 2%.
- Revenue came from old stores (196), new stores (32) and a new program selling to businesses on credit (32).
- Each new store cost $3 million in equipment plus $1.5 million in opening inventory.
- Four-wall contribution (what a store earns before head-office costs) is $1.8 million a year at older stores and $0.6 million at new ones.
- Variable selling costs are 10% of revenue in both years. Other cash operating costs are fixed.
- Note A: equipment is now assumed to last longer. This cut Year 2 depreciation by $5 million.
- Note B: revenue includes $9 million of **bill-and-hold** sales (billed to the customer, but the goods are still in Alder's warehouse).

#### Step 0: Tie the statements together

*Why:* if the statements do not connect, every later step rests on an error or a missing item.

```mermaid
flowchart LR
    NP["Income statement<br/>net profit 12"] --> EQ["Equity<br/>80 + 12 = 92"]
    NP --> CF["Cash-flow statement<br/>starts from profit 12"]
    CH["Balance-sheet changes<br/>receivables, inventory,<br/>payables, equipment, debt"] --> CF
    CF --> CASH["Cash<br/>30 - 22 = 8"]
    CASH --> BAL["Assets 181 =<br/>liabilities 89 + equity 92"]
    EQ --> BAL
```

No dividends were paid, so equity rose by exactly the net profit. All links hold. This shows the statements are consistent, **not** that they are truthful.

#### Question 1: Can it survive?

*Why first:* this sets how urgent everything else is.

- Liquid assets are cash 8 + receivables 32 = **40**.
- Near-term obligations are payables 32 + debt due 35 = **67**.
- **Free cash flow** (operating cash flow minus equipment purchases) is −19 − 30 = **−49**, about 4.1 a month.
- **Runway** is $8 / 4.1 \approx 2$ months without new funding. Stopping all equipment purchases stretches it to about 5 months.

**Comparison:** the current ratio fell from 2.8 to 1.45. It sits near the peer figure of 1.5, yet Alder depends on new borrowing or refinancing. Interest coverage of 5 times also looks comfortable, but it says nothing about repaying the 35 that falls due.

**Answer:** survival is at risk.

#### Question 2: Is the cash real?

*Why:* walk from profit to cash and find where the money went.

| Profit-to-cash step | $ millions |
| --- | --- |
| Net profit | 12 |
| Add back depreciation (no cash left this year) | +6 |
| Receivables rose by 22 (sales not collected) | −22 |
| Inventory rose by 27 (cash turned into goods) | −27 |
| Payables rose by 12 (suppliers not yet paid) | +12 |
| **Operating cash flow** | **−19** |

Now convert the balances into days: balance ÷ annual revenue (or cost of goods sold) × 365.

| Measure | Year 1 | Year 2 | Peers |
| --- | --- | --- | --- |
| Days sales outstanding (days to collect) | 18 | 45 | 8 |
| Days inventory outstanding (days goods sit) | 91 | 133 | 95 |
| Days payable outstanding (days to pay suppliers) | 61 | 75 | 60 |
| Cash conversion cycle (collect + hold − pay) | 48 | 103 | 43 |

Receivables grew 220% and inventory 90%, while revenue grew 30%. Paying suppliers more slowly also flattered the result. At 61 days, payables would have been about 26, and operating cash flow about −25.

**Answer:** reported profit is not turning into cash.

#### Question 3: What drives profit?

*Why:* sort costs by **behavior**. Variable costs move with sales, and fixed costs do not. **Contribution margin** is revenue minus variable costs.

| Reported figures | Year 1 | Year 2 |
| --- | --- | --- |
| Contribution margin (30% of revenue) | 60 | 78 |
| Fixed costs, including depreciation | 48 | 58 |
| Operating profit | 12 | 20 |
| Degree of operating leverage (contribution ÷ operating profit) | 5.0 | 3.9 |
| Break-even revenue (fixed costs ÷ 30%) | 160 | 193 |
| Margin of safety (how far sales can fall before a loss) | 20% | 26% |

A leverage of 3.9 means a 10% fall in sales would cut operating profit by about 39%, if the cost structure holds. The **incremental margin** (added profit ÷ added revenue) is $8/60 = 13\%$. That is well under 30% because new stores added fixed costs.

**Provisional answer:** the cushion *appears* to have improved. Question 5 will test that.

#### Question 4: Does each unit pay?

*Why:* 30% revenue growth does not show that the growth is worth buying.

- A new store needs 4.5 up front and earns 0.6 a year, so payback is **7.5 years**.
- The same outlay at an older store's 1.8 a year pays back in **2.5 years**.
- Old-store sales are shrinking, down 2% against +1% at peers.
- The business program added 32 of revenue, while total receivables rose by 22. Much of that revenue may still be uncollected.

New stores often earn more as they mature, so track whether these climb. **On current figures, the growth does not pay.**

#### Question 5: Can the numbers be trusted?

*Why last:* you can now measure how much your earlier answers depend on judgment calls.

- **Note A:** equipment rose from 60 to 84, yet depreciation *fell* from 8 to 6.
- **Note B:** bill-and-hold revenue of 9 carries a contribution of $9 \times 30\% = 2.7$.

| Operating profit test | $ millions |
| --- | --- |
| Reported | 20 |
| Remove the benefit of the longer equipment life | −5 |
| Remove the bill-and-hold contribution | −2.7 |
| **Without both** | **12.3** (Year 1: 12) |

Accounting standards (GAAP and IFRS) require estimates and permit bill-and-hold revenue when strict conditions are met. **Following the rules does not rule out flattering choices.** The test proves no wrongdoing. It shows that almost all the profit growth rests on these two items.

Now go back to Question 3. Without both items, break-even is $63/0.3 = 210$ on revenue of 251, so the margin of safety is about **16%**. The apparent improvement from 20% to 26% becomes a decline.

#### The diagnosis

Alder is **weaker than last year**. It has about two months of cash and large debt falling due. Profit is stuck in receivables and inventory, new stores pay back slowly, and reported profit growth leans on two accounting judgments.

---

### Faded Example

**Brightcart** sells kitchenware online. It has no debt, and it paid no tax or interest in these years.

| $ millions | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 80 | 140 |
| Cost of goods sold | 44 | 77 |
| Fulfillment, delivery and payment costs | 12 | 28 |
| Marketing (all paid advertising) | 12 | 28 |
| Other operating costs | 11 | 6 |
| Operating profit = net profit | 1 | 1 |

| Balance sheet, $ millions | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 25 | 11 |
| Receivables | 2 | 3 |
| Inventory | 8 | 18 |
| Equipment | 4 | 5 |
| Capitalized software (development cost recorded as an asset) | 3 | 12 |
| Accounts payable | 7 | 13 |
| Equity | 35 | 36 |

| Year 2 cash flow | $ millions |
| --- | --- |
| Operating cash flow | −2 |
| Equipment bought | −2 |
| Software development capitalized | −10 |

**Metrics and note:**

- Orders: 1.6 million, then 2.8 million, at $50 each.
- New customers in Year 2: 1.0 million, of whom 0.5 million came from paid ads.
- Older customer groups place 3 orders in total before they stop buying.
- Capitalized development was $1 million in Year 1 and $10 million in Year 2. Year 2 software amortization (the yearly expensing of that asset) was $1 million.

**Questions 1 and 2, done for you**

1. **Survive:** free cash flow is −2 − 12 = −14, so runway is $11 / (14/12) \approx 9$ months. There is no debt.
2. **Cash real:** profit is +1 but operating cash flow is −2, mainly because inventory rose by 10.

> [!question] Your turn: Questions 3, 4 and 5  
> 3. What was contribution per order, before marketing, in each year? Why did profit stay flat while revenue rose 75%?  
> 4. What is the Year 2 customer acquisition cost, blended (all new customers) and paid-only? Does a paid customer pay back?  
> 5. What would Year 2 operating profit be with no development capitalized? Which of your earlier cash figures changes?

> [!check]- Answer & Why  
> **3.** Year 1: 50 − 27.50 − 7.50 = **$15.00**. Year 2: 50 − 27.50 − 10.00 = **$12.50**. Gross margin held at 45%, but fulfillment cost per order rose. Extra contribution was absorbed by more marketing. Profit stayed at 1 only because reported other costs fell from 11 to 6.
>
> **4.** Blended: 28 ÷ 1.0 million = **$28**. Paid: 28 ÷ 0.5 million = **$56**. Lifetime contribution is 3 × 12.50 = $37.50, before any discounting for time. A paid customer therefore **loses $18.50**. The blended figure mixes in customers the ads did not bring, which hides the loss.
>
> **5.** Expense the 10 and remove the 1 of amortization: $1 - 10 + 1 = -8$, a loss of $8 million. Operating cash flow would be −12 instead of −2. **Free cash flow stays −14**, because capitalizing only moves the outflow from operating to investing.
>
> **Diagnosis:** growth is losing money on paid customers, the reported profit depends on capitalization, and about 9 months of cash remain.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Young company | Little or no history | Lean on peers, unit economics and runway |
| No close peer | Level comparisons mislead | Lean on own history |
| Whole industry under strain | "Same as peers" sounds safe | Still test survival in cash terms |
| Business model changed (Alder's credit sales) | Old history is not like-for-like | Separate the new activity |
| Seasonal business | Year-end balances may be unusual | Compare the same date each year |
| Banks and insurers | Working capital and cash flow mean something different | Do not use this evidence list |

**Procedure traps**

- **Stopping early.** A failed survival question does not end the work. The other four show whether new money would fix anything.
- **Skipping the loop back.** Question 5 can reverse an earlier answer, as it did for Alder.
- **Calling every flag fraud.** Earnings management can stay within the rules. Fraud involves intentional deception that breaks them. A red flag alone establishes neither.

**Three beliefs the cases disprove**

| Belief | Counterexample |
| --- | --- |
| Net profit equals cash generated | Alder: profit 12, operating cash flow −19 |
| Fast growth shows the unit economics work | Brightcart: revenue +75%, loss on each paid customer |
| Following accounting standards rules out manipulation | Permitted judgments can still carry most of the profit growth |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Recall first  
> Without scrolling up, write the five questions in order and one piece of evidence for each.

> [!check]- Answer & Why
>
> 1. **Can it survive?** Cash, runway, debt due soon.
> 2. **Is the cash real?** Profit-to-cash walk, working-capital days.
> 3. **What drives profit?** Fixed and variable costs, operating leverage, margin of safety.
> 4. **Does each unit pay?** Store, order or customer contribution against what it costs to get.
> 5. **Can the numbers be trusted?** Footnotes, changed estimates, unusual sales or cash moves.
>
> Compare against own history and peers at every step.

> [!question] Unassisted problem: Summit Tools  
> Diagnose Summit using all five questions.
>
| $ millions | Year 1 | Year 2 | Peers, Year 2 |
| --- | --- | --- | --- |
| Revenue | 120 | 132 |  |
| Cost of goods sold (all variable) | 72 | 79.2 |  |
| Operating expenses (fixed, including depreciation of 4) | 36 | 40 |  |
| "One-time" restructuring charge (treat as fixed) | 3 | 4 |  |
| Operating profit | 9 | 8.8 |  |
| Interest | 1 | 0.8 |  |
| Tax | 2 | 2 |  |
| Net profit | 6 | 6 |  |
| Cash | 10 | 14 |  |
| Receivables | 24 | 18 |  |
| Inventory | 20 | 28 |  |
| Equipment, net | 40 | 40 |  |
| Accounts payable | 12 | 12 |  |
| Debt (2 due within a year) | 22 | 22 |  |
| Equity | 60 | 66 |  |
| Operating cash flow | 9 | 8 |  |
| Equipment bought | −4 | −4 |  |
| Days sales outstanding | 73 | ? | 70 |
| Days inventory outstanding | 101 | ? | 100 |
>
> Units sold were 1.2 million in both years. Price rose from $100 to $110, and variable cost per unit from $60 to $66.
>
> Footnote: in December of Year 2, Summit sold $14 million of receivables to a finance company for cash.

> [!check]- Answer & Why  
> **1. Survive:** yes for the near term. Cash of 14 covers payables of 12 plus debt due of 2. Interest coverage is 11 times.
>
> **2. Cash real:** no, not as reported. Days sales outstanding shows $18 \times 365/132 \approx 50$, an apparent big improvement. Add back the sold receivables and it is $32 \times 365/132 \approx 88$, *worse* than Year 1 and peers. Operating cash flow without the sale is 8 − 14 = **−6**. Selling receivables brings cash forward, and it does not show that customers paid faster.
>
> **3. Drivers:** all revenue growth came from price. Contribution per unit rose from $40 to $44, but higher fixed costs left operating profit slightly down. Break-even is $44/0.40 = 110$, giving a margin of safety of about 17%, down from about 19%.
>
> **4. Unit:** each unit still contributes before fixed costs, but volume is not growing. There is no customer data, so you cannot say whether the same buyers are staying.
>
> **5. Trust:** the receivable sale flatters cash. A restructuring charge in both years looks recurring, so do not add it back as unusual. Inventory is up 40% on flat volume (days: 129), so check for stale goods needing a write-down.
>
> **Diagnosis:** not in immediate danger, but weaker than the reported cash flow and collection days suggest.

> [!question] Transfer: a different fingerprint  
> FreshLane is a grocer. One classmate says, "Its current ratio is below 1, so it is failing." Another says, "Grocers always run below 1, so it is fine." Who is right?
>
| Measure | Year 1 | Year 2 | Grocer peers |
| --- | --- | --- | --- |
| Current ratio | 0.7 | 0.6 | 0.7 |
| Cash conversion cycle (days) | −18 | −4 | −20 |
| Days payable outstanding | 45 | 33 | 46 |
| Same-store sales change | +1% | −3% | +2% |
| Cash ($ millions) | 30 | 14 |  |
| Operating cash flow ($ millions) | 20 | 7 |  |
>
> Year 2 cost of goods sold was $372 million, equipment purchases $12 million and debt repayment $11 million.

> [!check]- Answer & Why  
> **Neither.** Both judge one ratio against a fixed rule.
>
> A current ratio below 1 and a negative cash conversion cycle can be normal for a grocer, because shoppers pay before suppliers are due. The warning is the **movement** away from FreshLane's own history and from peers. Paying 12 days sooner used about $372 \times 12/365 \approx 12$ million of cash. That is close to the 13 million fall in operating cash flow.
>
> Survival now needs a runway and debt-due check. Free cash flow was 7 − 12 = −5, and cash also went to repaying debt. Then find out why payment terms changed (supplier notes), test how falling same-store sales interact with fixed costs, and check what each store earns. The data given cannot complete Questions 3 to 5.

---

### Retention Anchors

**The sequence:** Survive → Cash → Drivers → Unit → Trust, then loop back.

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Profit up, operating cash down | Walk from profit to cash, line by line |
| Receivables or inventory growing faster than sales | Convert to days and compare |
| Depreciation falling while equipment grows | Read the estimate footnote |
| Fast growth | Test the payback on the newest units |
| Sudden improvement in collections | Look for receivable sales |

**Invariants**

- A ratio is evidence for a question, never the answer by itself.
- Every level and change needs a comparison: own history, peers or both.
- Tied statements can still rest on flattering judgments.

**Error traps**

- "Profitable, so solvent."
- "Growing, so the model works."
- "Within the rules, so nothing to check."
- "Below 1 is always bad."

## Benign or Dangerous? Testing Rival Explanations

## Benign or Dangerous? Testing Rival Explanations

### Advance Organizer

In *A Diagnostic Order of Questions*, you learned to work through an unfamiliar company in a set sequence. This unit covers what to do when one of those questions turns up something odd.

A number that looks wrong is an **anomaly**: something that moved differently from what the rest of the business would lead you to expect. An anomaly tells you where to look, but not what happened. Stock piling up can mean a company is preparing to grow, or that its goods are not selling.

You will learn to do four things:

1. Write an innocent and a troubling explanation.
2. Find evidence that separates them.
3. Check how much of the anomaly each one accounts for.
4. Judge whether the size changes your verdict.

Next comes a blind case about an expanding retailer, where you will do this unaided.

> [!question] Entry Prediction  
> A retailer's revenue rose 20% this year. Its inventory (unsold goods) rose 80%. Management says, "We opened new stores."
>
> Pick one: (a) this is fraud, (b) this is healthy expansion, (c) you cannot tell yet. If (c), name **one** thing you would ask for.

> [!check]- Answer & Why  
> **(c).** New stores need stock, so the story is possible. Unsellable goods would produce the same 80% jump. Useful requests are the age of the stock, or how much stock the new stores actually hold. "Total revenue" is not useful, because you already have it and both stories can live with it.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Marigold Home

Marigold Home is an illustrative homeware retailer. All amounts are in millions of dollars.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 600 |
| Cost of goods sold | (300) | (360) |
| **Gross profit** | 200 | 240 |
| Variable operating expenses | (50) | (60) |
| Fixed operating expenses, including depreciation | (110) | (120) |
| **Operating profit** | 40 | 60 |
| Interest | (8) | (12) |
| Tax | (8) | (12) |
| **Net profit** | 24 | 36 |

| Balance sheet (year-end) | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 29 |
| Accounts receivable | 10 | 12 |
| Inventory | 60 | 108 |
| Buildings and equipment, after depreciation | 200 | 220 |
| **Total assets** | **300** | **369** |
| Accounts payable | 45 | 54 |
| Debt | 100 | 130 |
| Equity | 155 | 185 |
| **Total liabilities + equity** | **300** | **369** |

| Cash-flow statement | Year 2 |
| --- | --- |
| Net profit | 36 |
| Add back depreciation | 20 |
| Increase in receivables | (2) |
| Increase in inventory | (48) |
| Increase in payables | 9 |
| **Operating cash flow** | **15** |
| Capital expenditure | (40) |
| New borrowing | 30 |
| Dividends | (6) |
| **Change in cash** | **(1)** |

The income statement looks excellent. Sales rose 20% and operating profit rose 50%. That is operating leverage: variable costs took 70 cents of each sales dollar in both years, leaving a 30% contribution margin, while fixed costs rose only from 110 to 120.

#### Where the three views disagree

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Three overlapping circles labeled income statement, balance sheet and cash flows. Their pairwise overlaps are marked stock outgrows sales, profit outruns cash, and cash sunk in stock.](Attachments/ch08_it02_v1.jpg)
*Each overlap is a place where two views should agree. A mismatch there is a question to test.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

In the picture, **stock outgrows sales** is inventory up 80% against revenue up 20%. **Profit outruns cash** is net profit of 36 against operating cash flow of 15. **Cash sunk in stock** is the 48 that went into inventory. The sizes of the circles and overlaps mean nothing, and a marker is not a finding of wrongdoing.

The statements are also linked, so one event leaves marks in all three:

```mermaid
flowchart LR
    NP["Income statement<br/>Net profit 36"] -->|"starting point"| OCF["Cash flows<br/>Operating cash 15"]
    NP -->|"less dividends 6"| EQ["Balance sheet<br/>Equity 155 to 185"]
    INV["Balance sheet<br/>Inventory 60 to 108"] -->|"absorbs 48 of cash"| OCF
    OCF -->|"with investing -40<br/>and financing +24"| CASH["Balance sheet<br/>Cash 30 to 29"]
```

#### Worked example: the inventory anomaly

**Step 1: Measure the anomaly against what you would expect.** Use inventory days, from *Full Warehouse, Empty Account* (year-end balances here):

$$
\text{Inventory days} = \frac{\text{Inventory}}{\text{Cost of goods sold}} \times 365
$$

Year 1 is $60/300 \times 365 = 73$ days. Year 2 is $108/360 \times 365 \approx 110$ days.

*Why:* a bigger business should hold more stock. Days tells you whether stock grew faster than the selling that uses it up.

**Step 2: Write two rival explanations.** *Rival explanations* are different causes that could each produce the same anomaly. Write both before looking further, so the first story you hear does not steer your search.

|  | Innocent: "new stores need stock" | Troubling: "goods are not selling" |
| --- | --- | --- |
| Stock per store | About the same as before | Well above before |
| Stock older than 180 days | Stays near its old share | Rises sharply |
| Older goods sold after year-end | Sell at a profit | Need deep discounts |

**Step 3: Collect discriminating evidence.** *Discriminating evidence* is a fact that one explanation predicts and the other does not. Marigold's notes show:

- Stores went from 40 to 48. Year 1 stock was $60/40 = 1.5$ per store.
- Stock older than 180 days went from 6 (10% of inventory) to 33 (31%).
- Older goods sold in early Year 3 went for 40% below cost.

*Why the store count matters:* if new stores were the whole story, inventory would be about $48 \times 1.5 = 72$. It is 108. The new stores account for 12 of the 48 increase, leaving 36 unexplained. Both explanations are partly true, but the innocent one is far too small.

**Step 4: Judge materiality.** A difference is **material** when it is large enough to change the decision or verdict of someone relying on the statements.

The old stock above its normal level is $33 - 6 = 27$. If it has lost 40% of its cost, the write-down (lowering its recorded value and charging the loss to profit) is about $27 \times 40\% \approx 11$.

|  | As reported | After estimated write-down |
| --- | --- | --- |
| Operating profit, Year 2 | 60 | 49 |
| Growth from Year 1's 40 | 50% | about 23% |

*Why it matters:* "profit is growing far faster than sales" becomes "profit is growing only slightly faster than sales". The verdict changes, so the amount is material.

The 40% rate is an estimate. At 20%, growth is about 37%. At 60%, it is about 10%. The reported 50% is too generous across that range.

#### Representational to abstract

| Stage | Marigold | General rule |
| --- | --- | --- |
| Anomaly | Days went from 73 to 110 | A line breaks from what the business should produce |
| Rivals | New stores, or stale goods | At least one innocent and one troubling cause |
| Separator | Stock per store, age, clearance price | Evidence where their predictions differ |
| Share explained | New stores cover 12 of 48 | Size each explanation |
| Verdict | Profit growth is overstated | Ask whether the amount changes the decision |

**The invariant:** *an anomaly earns a verdict only after rival explanations have been tested against evidence that can tell them apart, and the unexplained or misstated amount has been sized.*

#### Faded example: Kestrel Systems

Kestrel sells software installation projects that run for several months. Revenue rose from 200 to 240, while accounts receivable rose from 40 to 90. Operating profit rose from 35 to 42. Management says, "We signed large contracts late in the year."

- **Step 1 (done):** receivable days went from 73 to about 137. Receivables grew by 50, more than the 40 that revenue grew.
- **Step 2 (done):** innocent means the work was delivered and payment is not yet due. Troubling means revenue was recorded before the work was done.

The notes add that 45 of the receivables is *unbilled* (recorded as revenue, but no invoice sent yet). Revenue was booked as if these projects were half done. Delivery records show they are one quarter done.

> [!question] Your turn: Steps 3 and 4  
> Which fact discriminates? Assume all 45 comes from these projects and their costs are recorded correctly. What happens to operating profit, and is the amount material?

> [!check]- Answer & Why  
> **Step 3:** the delivery records discriminate. Late signing does not justify booking half of a project that is one quarter done. The unbilled label alone would not be enough, because work can be properly earned before it is invoiced.
>
> **Step 4:** only half of the 45 has been earned, so revenue is overstated by 22.5. Operating profit becomes $42 - 22.5 = 19.5$. A reported 20% rise from 35 becomes a fall of about 44%. That reverses the verdict, so it is clearly material.

---

### First-Principles Mechanism & Misconceptions

#### Why the statements cannot settle it alone

A line on a financial statement is a total. It records *how much*, and many different events can add up to the same amount. Marigold's 108 could be fresh goods or dusty ones.

To choose between causes, you need detail underneath the total: ages, counts, later cash, delivery records. A fact helps only if it would look **different** depending on which explanation were true. Marigold's steady 40% gross margin fails this test. Healthy stock would give a steady margin, and so would stale stock that had not yet been written down.

Three boundaries apply:

- **Explanations can both be true.** Ask how much each accounts for.
- **Evidence may fit both.** Then the verdict stays open.
- **Small can still matter.** Percent of profit is a useful first check, but a small amount matters if it turns a loss into a profit or keeps a company just above a lender's required minimum.

#### "One red flag proves fraud"

> [!question] Predict  
> Marigold's inventory days jumped by half. Has fraud been shown?

> [!check]- Answer & Why  
> **Refute:** no. Fraud means deliberate deception. The evidence supports overstated inventory, which could come from fraud, from a hopeful estimate, or from a late review.
>
> **Repair:** a red flag opens a question. Evidence about the amount is separate from evidence about intent.

#### "A plausible explanation settles the question"

> [!question] Predict  
> Marigold really did open eight stores. Does that close the inventory question?

> [!check]- Answer & Why  
> **Refute:** no. A true fact can be too small to explain the anomaly. It covers 12 of the 48 increase. It also cannot explain the rise in days, because stocking 48 stores at the old level still gives $72/360 \times 365 = 73$ days.
>
> **Repair:** check that an explanation fits the direction, the size, the timing and its other predictions.

#### "Net profit is the cash the business generated"

> [!question] Predict  
> Marigold earned 36. How much was left after running the business and buying equipment?

> [!check]- Answer & Why  
> **Refute:** less than nothing. Operating cash flow was 15, and after capital expenditure of 40, free cash flow was $15 - 40 = -25$. Borrowing of 30 paid for that gap and the dividend, with 1 taken from cash.
>
> **Repair:** profit records value earned minus value used up. Cash records money moving. Inventory bought but not sold uses cash without yet reducing profit. A later write-down would reduce profit without spending that cash a second time.

#### "Fast revenue growth shows each store makes good money"

Look below the company total, at one store:

| Per store, Year 2 | Established (40) | New (8) |
| --- | --- | --- |
| Revenue | 13.0 | 10.0 |
| Contribution after variable costs (30%) | 3.9 | 3.0 |
| Store fixed cash costs | (1.9) | (2.2) |
| **Store-level contribution** | **2.0** | **0.8** |

The stores contribute $40 \times 2.0 + 8 \times 0.8 = 86.4$. Shared overhead, including depreciation, is 26.4, which leaves the operating profit of 60.

> [!question] Predict  
> Opening a store costs 5.5 (4 of fit-out and 1.5 of stock). Using pre-tax contribution, how long does a new store take to earn it back? What rival explanations fit its weak result?

> [!check]- Answer & Why  
> **Refute:** at 0.8 a year, payback is $5.5/0.8 \approx 6.9$ years. A store earning 2.0 would take 2.75 years. Company revenue can grow while each added store earns much less.
>
> **Repair:** test the rivals. "New stores are still building up customers" predicts that earlier openings started just as low and then improved. "The new sites are worse" predicts that they started higher, or that these sites are not improving month by month.

#### "If it follows GAAP or IFRS, profit cannot be managed"

> [!question] Predict  
> Both standards broadly require a write-down when goods can no longer be sold for what they cost. Does that rule fix Marigold's write-down at one number?

> [!check]- Answer & Why  
> **Refute:** no. Someone must estimate future selling prices. A hopeful estimate and a cautious one can give quite different profits, and both may be defended under the rules.
>
> **Repair:** standards limit judgment without removing it. Check the policy, changes in the estimate, and what the goods later sold for.

---

### Contrasting Cases

**Juniper Outdoor** has *exactly the same three statements as Marigold*. Its notes differ:

- It also went from 40 to 48 stores.
- The 36 above the expected 72 is spring stock, delivered and paid for a few months before year-end.
- Stock older than 180 days stayed near 10%.
- In the first two months of Year 3, 28 of the 36 sold at the usual 40% gross margin.

| Case | Anomaly | What separates the rivals | Verdict |
| --- | --- | --- | --- |
| **Marigold** | Inventory up 80% | Old stock jumped and clears below cost | Troubling: profit overstated |
| **Juniper** | Inventory up 80% | Stock is fresh and selling at normal margin | Largely innocent: early buying |
| **Kestrel** | Receivables up 125% | Work is less complete than revenue assumes | Troubling: revenue recorded early |

"Innocent" does not mean "free". Juniper still had free cash flow of $-25$ and borrowed to cover it. Its profit is better supported, but the cash strain is real.

**Non-example:** "Inventory rose. It could be good or bad. Management says demand is strong, and revenue did rise 20%." This names no specific causes, offers no fact that separates them, and sizes nothing.

**Not material:** prepaid expenses rise 80%, from 1.0 to 1.8, at a company with operating profit of 60. The percentage is dramatic, but even if the whole 0.8 should have been an expense, profit moves by little more than 1%. Unless that crosses an important threshold, it does not change the verdict.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why can a balance sheet alone not tell you why inventory rose? What makes a piece of evidence discriminating?

> [!check]- Answer & Why  
> The balance is a total, and different causes can produce the same total. Evidence discriminates when the rival explanations predict different results for it. If both predict the same thing, it cannot help you choose, even if it is accurate.

> [!question] 2. Discrimination  
> A company's receivable days rose from 30 to 60. Management says it deliberately gave customers longer to pay. The rival is that customers are struggling to pay. Which best separates them: (a) revenue growth, (b) this year's net profit, (c) a repeat of management's statement, (d) the new contract terms, with a receivable aging and later cash collections?

> [!check]- Answer & Why  
> **(d).** Longer terms predict written new terms and payment by the new due dates. Struggling customers predict overdue balances and weak collections. The other three can look the same under either cause.

> [!question] 3. Novel transfer  
> Bellweather Foods had cost of goods sold of 730 in both years. Accounts payable rose from 90 to 160, and operating cash flow rose from 50 to 120. Write both explanations, name evidence that separates them, and judge materiality.

> [!check]- Answer & Why  
> **Anomaly:** payable days went from 45 to 80.
>
> **Innocent:** suppliers agreed to longer terms. **Troubling:** Bellweather is paying late because it is short of cash. Another concern is a supplier finance program, where a finance company pays suppliers and Bellweather pays it later, which can work much like borrowing.
>
> **Evidence:** written supplier terms, overdue invoices, late fees or halted deliveries, and notes disclosing any finance program.
>
> **Materiality:** the extra 70 of payables is the whole increase in operating cash flow. Without it, cash flow stayed at 50 instead of more than doubling. That is material. Even genuine new terms give a boost that will not repeat unless terms lengthen again.

> [!question] 4. Spiral link: inventory days and judgment  
> Suppose Marigold's auditors accept no write-down, and the statements comply with GAAP. Using *Rising Profit, Flat Cash*, explain why you would still watch Year 3.

> [!check]- Answer & Why  
> The write-down depends on an estimate, and acceptance does not make the estimate come true. If the old goods sell below cost, the loss shows up in Year 3 gross profit instead of Year 2. Watch inventory days, the age of the stock, clearance margins and later write-downs. The cash was spent when the goods were paid for, even if the profit effect arrives later.

---

### Retention Anchors

**Primitives**

- **Rival explanations:** different causes that could produce the same anomaly.
- **Discriminating evidence:** a fact on which those causes make different predictions.
- **Materiality:** whether the amount is enough to change a decision or verdict.

**Causal edges**

- Unsold purchases → cash tied up → operating cash flow falls behind profit.
- Stale stock not written down → inventory and profit look higher than they should.
- Revenue booked before it is earned → receivables and profit rise without the work to support them.
- Fixed costs growing slower than contribution → operating profit grows faster than sales.

**Refuted**

- One red flag does not prove fraud.
- A plausible or even true explanation may be too small.
- Net profit is not cash generated.
- Revenue growth does not prove each store earns enough.
- Following GAAP or IFRS still leaves room for judgment.

**The routine:** measure the anomaly, write the rivals, find what separates them, size the effect, then decide.

## Blind Case: The Expanding Retailer

## Blind Case: The Expanding Retailer

### Advance Organizer

**Goal.** You will take a retail chain you have never seen and, from its three statements and store metrics, decide how healthy it really is.

**Refresher (ch08.it02).** For each odd number, name an innocent and a dangerous explanation, then find the evidence that would differ between them.

**When to use this.** Use it when you have at least two periods of statements and some store data, and nobody has told you what is wrong.

Two new tools organize the answer:

- **Severity-ranked findings** are your conclusions ordered by how badly and how soon each could hurt the business, not by the order you found them.
- A **diagnostic memo** is a short written diagnosis: the verdict first, then the ranked findings, each with computed evidence, a rival explanation and a test.

This unit builds on ch04.it06 (which trap is this?), ch05.it06 (debt as a second lever) and ch06.it03 (store economics and same-store sales).

> [!question] Entry Prediction  
> Larkfield Home, a fictional home-goods chain, reports that stores grew from 40 to 60, revenue rose 40%, and net profit rose 50%. An auditor signed the statements as compliant with accounting standards (GAAP).
>
> Predict: did its cash rise or fall? Is its underlying business earning more or less?

> [!check]- Answer & Why  
> Cash **fell** from 30 to 14, and profit from the underlying business fell by about 69%.
>
> None of the headline facts rules this out. Profit is not cash, because goods can be bought, stored or sold on credit on a different timeline from the money. Revenue can grow just by adding stores while each older store weakens. Accounting standards allow judgment, so compliant statements can still flatter results.

### Conceptual Why + Worked Example

#### Why the order of questions matters

Headlines pull your attention to growth and profit, which are easy to flatter. A fixed order makes you test the foundations first.

```mermaid
flowchart TD
    A["1. Do the statements tie?"] --> B["2. Does profit become cash?"]
    B --> C["3. Is the profit repeatable?"]
    C --> D["4. Does each store earn its keep?"]
    D --> E["5. Can it pay what is coming due?"]
    E --> F["Rank findings by severity"]
    F --> G["Write the diagnostic memo"]
```

All amounts below are in $ millions. Parentheses mean negative. These teaching statements are simplified and treat store rent as an operating cost.

#### The raw material

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400 | 560 |
| Cost of goods sold | (240) | (336) |
| **Gross profit** | 160 | 224 |
| Store operating costs | (100) | (157) |
| Head-office overhead | (30) | (35) |
| Depreciation | (10) | (12) |
| Gain on building sale | 0 | 14 |
| **Operating profit** | 20 | 34 |
| Interest | (4) | (10) |
| Tax | (4) | (6) |
| **Net profit** | 12 | 18 |

| Balance sheet (year end) | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 14 |
| Accounts receivable | 8 | 26 |
| Inventory | 60 | 126 |
| Property and equipment, net | 90 | 120 |
| **Total assets** | 188 | 286 |
| Accounts payable | 40 | 86 |
| Accrued expenses | 10 | 12 |
| Debt | 50 | 88 |
| Share capital | 40 | 40 |
| Retained earnings | 48 | 60 |
| **Total liabilities + equity** | 188 | 286 |

| Cash-flow statement | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 12 | 18 |
| Add back depreciation | 10 | 12 |
| Remove gain on sale | 0 | (14) |
| Change in receivables | (1) | (18) |
| Change in inventory | (6) | (66) |
| Change in payables | 6 | 46 |
| Change in accrued expenses | 1 | 2 |
| **Operating cash flow** | 22 | (20) |
| Capital expenditure | (16) | (58) |
| Building sale proceeds | 0 | 30 |
| New borrowing | 0 | 38 |
| Dividends | (4) | (6) |
| **Change in cash** | 2 | (16) |

**Store data and notes (Year 2):**

- The 20 new stores opened in the first week of the year and cost 2.4 each to build.
- Sales at the 40 older stores (same-store sales) fell 6%, from 400 to 376.
- New stores sold 166. Store operating costs were 101 for older stores and 56 for new ones.
- Revenue includes a December bulk sale of 18 to one distributor, payable in 180 days.
- Equipment's assumed useful life rose from 8 to 12 years, which cut depreciation by 5.
- Debt of 30 is due within 12 months. Management plans 25 more stores next year.

#### Step 1: Do the statements tie?

- Year 2 assets of 286 equal liabilities plus equity of 286.
- Retained earnings: $48 + 18 - 6 = 60$.
- Cash: $30 - 16 = 14$.

*Why:* a break here means you are analyzing a transcription error or something worse. Passing shows internal consistency only. It does not show that the judgments inside are sound.

#### Step 2: Does profit become cash?

Net profit was 18, but operating cash flow was (20), a gap of 38. **Free cash flow**, operating cash minus capital expenditure, was $-20 - 58 = -78$.

Convert the balances into days so that growth alone cannot explain them:

| Measure | Calculation (Year 2) | Year 1 | Year 2 |
| --- | --- | --- | --- |
| Days inventory outstanding | 126 / 336 × 365 | 91 | 137 |
| Days sales outstanding | 26 / 560 × 365 | 7 | 17 |
| Days payable outstanding | 86 / 336 × 365 | 61 | 93 |
| Cash conversion cycle | inventory + sales − payable days | 38 | 60 |

*Why:* inventory is absorbing cash, and slower payment to suppliers is hiding part of the damage. At Year 1's payment speed, payables would be about 56, not 86. Operating cash flow would then have been about (50).

#### Step 3: Is the profit repeatable?

Strip out what came from a one-off event or a changed estimate.

| Operating profit bridge | Amount |
| --- | --- |
| Reported | 34 |
| Less building gain (will not recur) | (14) |
| Less benefit of longer useful lives | (5) |
| **Comparable operating profit** | 15 |

After interest of 10 and 25% tax, comparable net profit is $(15 - 10) \times 0.75 = 3.75$. Against 12 last year, that is **down about 69%**, while reported profit is up 50%.

The bulk sale needs its own test. At a 40% gross margin it contributes 7.2. Without it, comparable profit before tax becomes a loss of 2.2.

*Why:* both the gain and the life change can be fully GAAP-compliant. Compliance means the rules were followed, not that this year's profit will happen again.

#### Step 4: Does each store earn its keep?

**Four-wall contribution** is a store's sales minus its goods and operating costs, before head office. The gross margin here is 40%.

| Per store | 40 stores, Year 1 | Same 40, Year 2 | 20 new, Year 2 |
| --- | --- | --- | --- |
| Revenue | 10.0 | 9.4 | 8.3 |
| Gross profit | 4.0 | 3.76 | 3.32 |
| Operating cost | 2.5 | 2.53 | 2.80 |
| Four-wall contribution | 1.5 | 1.24 | 0.52 |

- **Operating leverage:** older-store sales fell 6%, but contribution fell about 18%. Costs that stay put magnify a sales decline roughly threefold here.
- **Margin of safety:** treating store costs as fixed, a new store breaks even at $2.80 / 0.40 = 7.0$ of sales. It sells 8.3, only about 16% above that.
- **Payback:** a new store takes $2.4 / 0.52 \approx 4.6$ years to recover its build cost, before inventory, interest or head office.

*Why:* the revenue change of +160 is made of (24) from older stores, +166 from new stores and +18 from the bulk sale. **A growing store count does not mean a healthy chain.** It can cover up shrinking stores.

#### Step 5: Can it pay what is coming due?

Cash of 14 faces debt of 30 due within a year, plus payables of 86 and accruals of 12. Interest coverage (operating profit ÷ interest) fell from 5.0 to 3.4 reported, or 1.5 comparable.

At Year 2's free cash burn of 6.5 a month, cash of 14 is about **two months of runway** without new money. The 25 planned stores would need another 60 just to build.

*Why:* borrowing magnifies trouble. Interest is owed whether or not stores perform.

#### Testing the rival explanations

| Signal | Benign story | Dangerous story | Discriminating evidence |
| --- | --- | --- | --- |
| Inventory up 66 | Stocking new stores | Goods not selling | 20 stores at the old 1.5 each explain only 30. Check stock age. |
| Payable days 61 → 93 | Better negotiated terms | Late payment | Supplier contracts, overdue balances, halted shipments |
| Bulk sale | A real new channel | Sales pulled forward or returnable | Shipment dates, return rights, cash later received |
| Longer useful lives | Equipment really lasts longer | Profit propped up | Actual replacement history |

#### The diagnostic memo

> **Verdict:** Larkfield is in serious danger of running out of cash. Its reported profit growth hides a weaker business.
>
> 1. **Critical, liquidity:** free cash flow (78), cash 14, debt of 30 due within a year.
> 2. **High, working-capital trap:** inventory days 91 → 137; stretched payables flatter operating cash by about 30.
> 3. **High, store economics:** same-store sales −6%, contribution at those stores −18%, new-store payback about 4.6 years.
> 4. **High, earnings quality:** reported profit +50%, comparable profit −69%, with the bulk sale still to be verified.
>
> **Sound:** gross margin held at 40%, and new stores cover their own operating costs.
>
> **Action:** pause openings, secure funding for the debt, and run the inventory and bulk-sale tests.

### Faded Example

Tidewater Outfitters has also expanded, from 30 to 36 stores. Complete the diagnosis. Amounts are in $ millions.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 300 | 345 |
| Cost of goods sold | (180) | (207) |
| Store operating costs | (74) | (82) |
| Head office | (20) | (21) |
| Depreciation | (8) | (9) |
| **Operating profit** | 18 | 26 |
| Interest | (2) | (2) |
| Tax (25%) | (4) | (6) |
| **Net profit** | 12 | 18 |

| Balance sheet | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 25 | 19.5 |
| Inventory | 45 | 52 |
| Property and equipment, net | 60 | 71 |
| Capitalized store costs | 0 | 10 |
| **Total assets** | 130 | 152.5 |
| Accounts payable | 30 | 34.5 |
| Debt (due in 3 years) | 30 | 30 |
| Share capital + retained earnings | 70 | 88 |
| **Total liabilities + equity** | 130 | 152.5 |

| Cash flow | Year 1 | Year 2 |
| --- | --- | --- |
| Operating cash flow | 20 | 24.5 |
| Capital expenditure | (12) | (30) |

**Notes:** In Year 2, 10 of routine store repair and staff training was recorded as an asset (capitalized). The same kind of spending was expensed in Year 1. None has been amortized (expensed gradually) yet.

**Done for you:** the balance sheet ties. Inventory days hold near 91 and payable days near 61, so working capital is keeping pace with sales.

> [!question] Missing Step 1  
> Restate Year 2 net profit, operating cash flow, capital expenditure and free cash flow as if the 10 had been expensed. Assume cash tax is unchanged.

> [!check]- Answer & Why
>
> - Operating profit is $26 - 10 = 16$. Pretax profit is 14, and at 25% tax, net profit is **10.5**, down 12.5% rather than up 50%.
> - Operating cash flow is $24.5 - 10 = 14.5$.
> - Capital expenditure is $30 - 10 = 20$.
> - Free cash flow is $14.5 - 20 = -5.5$, the same as reported.
>
> Capitalizing moved a cash payment from the operating section to the investing section. It changed where the cash appears, not how much left.

**Store data:** the 30 older stores sold 303. The 6 new stores sold 42 and each cost 2.5 to build. With the 10 put back, operating costs were 77 for older stores and 15 for new ones. An earlier group of stores sold 7 each in year one and 10 by year three.

> [!question] Missing Step 2  
> Compute new-store payback from first-year results, then from mature sales of 10, holding store costs steady. Gross margin is 40%.

> [!check]- Answer & Why
>
> - First year: $7 \times 0.40 - 2.5 = 0.3$ per store, so payback is $2.5 / 0.3 \approx 8.3$ years.
> - Mature: $10 \times 0.40 - 2.5 = 1.5$, so payback is about 1.7 years.
>
> The earlier group's history supports a normal ramp-up rather than weak new stores. It does not guarantee it, so track the second-year sales.

> [!question] Missing Step 3  
> Give the one-line verdict and rank the two most serious findings.

> [!check]- Answer & Why  
> **Verdict:** a basically solvent chain whose reported profit is overstated.
>
> 1. **Earnings quality (high):** capitalizing 10 turns a profit decline into apparent growth. This is large relative to reported pretax profit of 24.
> 2. **Negative free cash flow (moderate):** 5.5 a year against cash of 19.5 is about 3.5 years of runway, and interest coverage is 8 even after restating.
>
> The same expansion headline as Larkfield leads to a much less urgent diagnosis.

### Boundary Conditions & Failure Modes

| Where the procedure can mislead | What to do |
| --- | --- |
| Year-end balances in a seasonal business | Compare the same date each year, or average several balances. |
| New stores still ramping up | Compare them with earlier groups at the same age. |
| Only two periods | A difference is not yet a trend. Get more history and peers. |
| Negative working capital | It can be a normal strength, but it can unwind when sales fall. |
| Store leases | Under current IFRS and US GAAP, most are on the balance sheet. |
| IFRS lease presentation | Lease principal payments appear in financing, so subtract them when judging store cash. |
| Fixed-cost assumption | Store costs can step up or down outside the current volume range. |

A red flag is **not proof of fraud**. It may reflect honest judgment, aggressive earnings management or deliberate deception. The numbers tell you where to investigate.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted case: Copperbell Pharmacy

Amounts are in $ millions. Management's headline reads: "Adjusted EBITDA up 20% and operating cash flow up." EBITDA is profit before interest, tax, depreciation and amortization. "Adjusted" means management also removed items it chose.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 600 |
| Cost of goods sold | (350) | (420) |
| Store operating costs | (105) | (134) |
| Head office | (20) | (22) |
| Depreciation | (10) | (13) |
| "One-time" charges | (5) | (7) |
| **Operating profit** | 10 | 4 |
| Interest | (4) | (8) |
| Tax (expense) / credit | (1.5) | 1 |
| **Net profit** | 4.5 | (3) |
| Management's adjusted EBITDA | 25 | 30 |

| Balance sheet | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 20 | 16 |
| Receivables | 10 | 12 |
| Inventory | 70 | 105 |
| Property and equipment, net | 80 | 112 |
| **Total assets** | 180 | 245 |
| Accounts payable | 70 | 120 |
| Debt | 60 | 78 |
| Equity | 50 | 47 |
| **Total liabilities + equity** | 180 | 245 |

| Cash flow, Year 2 | Amount |
| --- | --- |
| Net profit | (3) |
| Depreciation | 13 |
| Change in receivables | (2) |
| Change in inventory | (35) |
| Change in payables | 50 |
| **Operating cash flow** (Year 1 was 16) | 23 |
| Capital expenditure | (45) |
| New borrowing | 18 |
| **Change in cash** | (4) |

**Store data and notes:**

- 15 stores opened at the start of Year 2, taking the count from 50 to 65. Each cost 2.5 to build.
- The older 50 sold 480. The new 15 sold 120.
- Store costs were 105 for older stores and 29 for new ones. The 29 includes 6 of launch costs, which management removes from adjusted EBITDA.
- A new supplier finance program has a bank pay suppliers, with Copperbell repaying the bank later. Payables include 30 owed to the bank.
- Debt of 55 is due in nine months.
- "One-time" charges have appeared in each of the last four years.

> [!question] Unassisted Problem  
> Write a diagnostic memo: a verdict and severity-ranked findings, each with computed evidence. For your top two, give a rival explanation and a test.

> [!check]- Answer & Why  
> **Verdict:** Copperbell faces an urgent refinancing and cash problem that its headline measures hide.
>
> 1. **Critical, debt and liquidity:** cash plus receivables of 28 is well short of the 55 debt due, before 30 owed to the bank and 90 to suppliers. Coverage fell from 2.5 to 0.5.
>    - *Rival:* the lender will simply renew.
>    - *Test:* a signed renewal or committed credit line.
> 2. **Critical, cash flow flattered:** treating the 30 as borrowing, operating cash flow is (7), not 23, and free cash flow is (52), not (22). Debt becomes 108.
>    - *Rival:* the program mainly helps suppliers get paid early, on unchanged terms.
>    - *Test:* compare payment terms before and after, and check the program disclosure.
> 3. **High, older stores:** sales are down 4%, while four-wall contribution falls from 45 to 39 (13%), showing operating leverage.
> 4. **High, inventory:** days rose from 73 to 91, and stock per store from 1.4 to about 1.6. Check ageing and write-downs.
> 5. **Medium, presentation:** adjusted EBITDA adds back launch costs and recurring charges. Before charges, but keeping launch costs, EBITDA went from 25 to 24.
>
> **Sound:** gross margin held at 30%. New stores contribute 13 before launch costs, about 0.87 each. Payback is about 2.9 years, or 3.3 including launch costs.

#### Transfer case: the grocer's "permanent" advantage

A grocery chain has cash of 25. Its annual cost of goods sold is 730, inventory lasts 30 days, and it pays suppliers in 60 days. Management says this negative working capital permanently funds its growth.

> [!question] Transfer  
> Sales volume and cost of goods sold fall 10%. What happens to cash from inventory and payables if the days stay unchanged? What if suppliers also cut terms to 45 days?

> [!check]- Answer & Why  
> Daily cost of goods sold starts at 2, so inventory is 60 and payables are 120. After the decline it is 1.8.
>
> - **Same days:** inventory falls to 54, releasing 6. Payables fall to 108, using 12. The net cash **outflow is 6**.
> - **45-day terms:** payables fall to 81, using 39. Against the 6 released by inventory, the outflow is **33**, more than the cash on hand.
>
> Negative working capital is supplier funding that depends on sales volume and supplier terms. These outflows come on top of any lost profit.

### Retention Anchors

**Decision triggers**

- Profit up while operating cash is down: reconcile them line by line.
- Inventory or receivables outgrowing sales: convert to days and test why.
- Payable days jumping: ask who is really financing the company.
- Revenue up with more stores: separate older stores from new ones.
- A gain, changed estimate, capitalized cost or "adjusted" figure: rebuild comparable profit.
- Cash low and debt due soon: move liquidity to the top.

**Invariants**

- Assets = liabilities + equity.
- Profit and cash differ through timing, non-cash items and classification.
- Reclassifying a payment between cash-flow sections does not create cash.

**Error traps**

- "Net profit is cash." Larkfield earned 18 and used 20 in operations.
- "Revenue growth proves the stores work." Its older stores shrank.
- "More stores means health." Each new store had a thin cushion.
- "GAAP compliance rules out manipulation." Permitted judgment can still flatter profit.
- "Every red flag is equally serious." Rank by survival, then lasting earning power, then presentation.

## Blind Case: The Hypergrowth Subscription Company

## Blind Case: The Hypergrowth Subscription Company

[Inference] **This label covers the whole unit.** All companies and figures are invented for practice. Calculations can be checked from the tables, but explanations of *why* numbers moved, and all verdicts, are judgments that go beyond the data.

### Advance Organizer

**Goal.** Given a software company you have never seen, decide whether it is **compounding** (each round of customers pays back its cost and leaves more to reinvest) or **burning** (using up cash without a proven way to earn it back).

**When this applies.** Use it when customers pay repeatedly for continuing access, which is called a *subscription*.

**Where you are.** In *Blind Case: The Expanding Retailer* you practiced unaided diagnosis on a retailer. This case is a software seller, so look closely at advance payments, customer retention, and software costs.

**Prerequisite check.** Make sure each line below makes sense before going on.

| Term | Plain meaning |
| --- | --- |
| Deferred revenue | Money received or invoiced for service not yet delivered. It is a liability. |
| Free cash flow | Operating cash flow minus spending on long-term assets |
| Runway | Cash divided by the rate at which it is being used up |
| ARR (annual recurring revenue) | One year's worth of subscription revenue at today's rate |
| NRR (net revenue retention) | What last year's customers pay now, divided by what they paid then |
| Cohort | Customers who joined in the same period |
| CAC (customer acquisition cost) | Sales and marketing spent to win customers |
| Payback period | Time for gross profit from new customers to repay CAC |
| Lifetime value | Total gross profit expected from a customer before leaving |
| Capitalize | Record a payment as an asset and expense it gradually |
| Stock-based pay | Paying staff in ownership shares, a real expense with no cash paid out |
| Adjusted EBITDA | Profit before interest, tax, depreciation and amortization, with further items the company chooses to remove |

> [!question] Entry Prediction  
> A company's slide says: "Revenue up 80%. Operating cash flow positive. Adjusted EBITDA positive. Lifetime value is 8 times CAC." Its income statement shows a net loss of 30 million.
>
> Is it compounding or burning? Which single fact settles it?

> [!check]- Answer & Why  
> No single fact settles it.
>
> - The net loss does not prove bad unit economics. Acquisition cost is expensed now, while the customer may pay for years.
> - Revenue growth does not prove good economics. New sales can hide customers leaving.
> - Positive operating cash flow can come from customers paying early.
> - Adjusted figures and lifetime value depend on choices the company makes.

---

### Conceptual Why + Worked Example

#### Start concrete: one subscription

A customer pays $120 on 1 January for twelve months of software.

| Date | Cash received so far | Revenue earned so far | Deferred revenue left |
| --- | --- | --- | --- |
| 1 January | 120 | 0 | 120 |
| 31 January | 120 | 10 | 110 |
| 31 December | 120 | 120 | 0 |

Cash arrives first and revenue follows. The company looks cash-rich before it has done the work.

> [!question] Checkpoint 1  
> A customer pays $1,200 on 1 January for one year. What are cash received, revenue, and deferred revenue on 31 March?

> [!check]- Answer & Why  
> Cash is 1,200, revenue is 300, and deferred revenue is 900. Three of twelve months have been delivered, so three twelfths is earned. The rest is still owed as service.

#### The principle: the subscription engine

```mermaid
flowchart LR
    S[Acquisition spending: cash out first] --> C[Customer pays in advance]
    C --> K[Cash rises]
    C --> D[Deferred revenue rises]
    D -->|service delivered| R[Revenue recorded]
    R --> Q{Customer renews?}
    Q -->|Yes| C
    Q -->|No| L[Replacement customer needed]
    L --> S
```

**Subscription-model diagnosis** tests each link in that loop, in this order:

| Step | Question | Why it comes here |
| --- | --- | --- |
| 1. Tie | Do the three statements connect? | Later work relies on them |
| 2. Cash | How much of the cash is early payment? | Profit and cash can diverge |
| 3. Survival | How long can it last? | A good model can still run out of money |
| 4. Retention | Do customers stay? | This decides what acquisition is worth |
| 5. Payback | Does acquisition spending return? | This tests the unit, one group of new customers |
| 6. Presentation | What do choices and adjustments flatter? | Allowed choices can change the picture |
| 7. Verdict | What do you conclude, and how surely? | Judgment comes after evidence |

#### Stated confidence and missing evidence

Suppose receivables double. You can be sure they doubled. You cannot be sure why.

So each finding gets a confidence level and the **missing evidence** that could change your mind.

| Confidence | Meaning | Tag |
| --- | --- | --- |
| High | Follows by arithmetic from the given figures | None needed |
| Medium | Best explanation, but a rival remains possible | [Inference] |
| Low | Possible story with little to separate it from rivals | [Speculation] |

A company claim you have not checked is tagged [Unverified].

---

#### Worked case: Tallyloop (all amounts in millions of dollars)

**Income statement**

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 50 | 90 |
| Cost of revenue | (15) | (27) |
| **Gross profit** | 35 | 63 |
| Sales and marketing | (30) | (60) |
| Research and development | (12) | (16) |
| General and administrative | (10) | (13) |
| "One-time" restructuring (reorganizing costs) | (2) | (3) |
| **Operating loss** | (19) | (29) |
| Interest | (1) | (1) |
| **Net loss** (no tax) | (20) | (30) |

**Balance sheet**

|  | End Year 1 | End Year 2 |
| --- | --- | --- |
| Cash | 36 | 27 |
| Accounts receivable | 8 | 21 |
| Equipment, net | 5 | 6 |
| Capitalized software, net | 6 | 14 |
| **Total assets** | 55 | 68 |
| Payables and accrued expenses | 7 | 11 |
| Deferred revenue, within 12 months | 20 | 28 |
| Deferred revenue, beyond 12 months | 0 | 10 |
| Debt | 10 | 10 |
| Paid-in capital (owners' contributions, including share pay) | 70 | 91 |
| Accumulated deficit (all losses to date) | (52) | (82) |
| **Total liabilities and equity** | 55 | 68 |

**Cash-flow statement, Year 2**

| Line | Amount |
| --- | --- |
| Net loss | (30) |
| Depreciation and amortization | 6 |
| Stock-based pay | 21 |
| Increase in receivables | (13) |
| Increase in payables and accrued | 4 |
| Increase in deferred revenue | 18 |
| **Operating cash flow** | **6** |
| Equipment purchases | (3) |
| Capitalized software development | (12) |
| **Investing cash flow** | **(15)** |
| Financing cash flow | 0 |
| **Change in cash** | **(9)** |

**Notes to the accounts**

- This year the company began offering a 20% discount for paying two years ahead.
- Capitalized development was 4 in Year 1 and 12 in Year 2. Its amortization sits in cost of revenue.
- The debt is due 14 months after the end of Year 2.
- The auditor gave a clean opinion, meaning the statements were judged fairly presented under the accounting rules.

**Subscription data**

| ARR movement | Year 1 | Year 2 |
| --- | --- | --- |
| Opening ARR | 32 | 70 |
| New customers | 40 | 56 |
| Added by existing customers | 2 | 4 |
| Lost or reduced | (4) | (18) |
| **Closing ARR** | 70 | 112 |

| Cohort: share of starting ARR kept | Start | After 12 months | After 24 months |
| --- | --- | --- | --- |
| Joined Year 0 | 100% | 92% | 86% |
| Joined Year 1 | 100% | 70% | not yet known |

#### Step 1: Tie the statements

- Cash: $36 + 6 - 15 + 0 = 27$, matching the balance sheet.
- Deficit: $-52 - 30 = -82$.
- Paid-in capital: $70 + 21 = 91$, because share pay adds to owners' capital.
- Software: $6 + 12 - 4 = 14$. Equipment: $5 + 3 - 2 = 6$.

*Why:* matching totals show the statements are consistent with one another. They do not show that the estimates inside them are sound.

#### Step 2: Separate profit from cash

Net loss is 30, yet operating cash flow is +6. The bridge is mostly share pay (21) and advance payments (18).

$$
\text{Free cash flow} = 6 - 15 = -9
$$

> [!question] Checkpoint 2  
> How much cash did customers actually pay in Year 2? Use revenue, receivables, and deferred revenue.

> [!check]- Answer & Why  
> $90 - 13 + 18 = 95$. Rising receivables mean some amounts were not collected. Rising deferred revenue means some amounts arrived or were invoiced before being earned.

Of the 18 increase in deferred revenue, 10 covers service more than a year away. Without that 10, free cash flow would be about $-19$. With no growth in deferred revenue at all, it would be $-27$. These scenarios hold everything else equal.

#### Step 3: Test survival (revisiting runway)

| Scenario | Yearly burn | Runway on 27 of cash |
| --- | --- | --- |
| As reported | 9 | 3.0 years |
| Without two-year prepayments | 19 | about 1.4 years |
| Deferred revenue stays flat | 27 | 1.0 year |

The debt matters too. Setting aside 10 to repay it leaves 17, which is under one year at a burn of 19.

Operating profit is negative, so it does not cover the interest at all.

#### Step 4: Test retention (revisiting cohorts)

$$
\text{NRR} = \frac{70 + 4 - 18}{70} = 80\%
$$

In Year 1 it was $(32+2-4)/32 \approx 94\%$. The newer cohort kept 70% after a year, against 92% for the older one.

Without new customers, ARR would have fallen from 70 to 56. Instead it rose 60% to 112. This is **new sales masking decay**, and it refutes the idea that strong growth outweighs weak retention.

#### Step 5: Test payback

Gross margin is $63/90 = 70\%$. Treat all sales and marketing as acquisition cost, a simplification.

$$
\text{Payback} = \frac{60}{56 \times 0.70} \times 12 \approx 18 \text{ months}
$$

In Year 1 it was $30 / (40 \times 0.70) \times 12 \approx 13$ months.

The simple formula assumes nobody leaves. If 30% leave at the first renewal, year one returns 39.2 and leaves 20.8 to recover. Year two then returns about 27.4 per year, so payback is about **21 months**.

Now test the "8 times" claim. A shortcut for undiscounted lifetime value is yearly gross profit divided by the yearly loss rate.

| Loss rate used | Lifetime value | Ratio to CAC of 60 |
| --- | --- | --- |
| 8% (older cohort, first year) | 490 | 8.2 |
| 26% (whole base, Year 2) | about 153 | 2.5 |
| 30% (newest cohort) | about 131 | 2.2 |

[Inference] The company's figure rests on an old cohort that does not resemble the newest one.

#### Step 6: Test cost structure and presentation

| Share of revenue | Year 1 | Year 2 |
| --- | --- | --- |
| Sales and marketing | 60.0% | 66.7% |
| Research and development | 24.0% | 17.8% |
| General and administrative | 20.0% | 14.4% |

Revenue rose 40 while the operating loss grew 10, so the **incremental operating margin** is $-25\%$.

For a rough break-even, assume cost of revenue varies with sales and other operating costs are fixed for the year:

$$
\text{Break-even revenue} \approx \frac{60+16+13+3}{0.70} \approx 131
$$

[Inference] This is only a guide, because sales spending is a management choice and cost of revenue includes some fixed amortization.

**The research line.** Total development spending was $16 + 12 = 28$ in Year 2. The capitalized share rose from $4/16 = 25\%$ to $12/28 \approx 43\%$.

At last year's 25%, expense would be 5 higher:

| Measure | Reported | At 25% capitalized |
| --- | --- | --- |
| Research expense as share of revenue | 17.8% | 23.3% |
| Operating cash flow | 6 | 1 |
| Free cash flow | (9) | (9) |

Most of the apparent research efficiency comes from the change in capitalized share. Free cash flow is unaffected because the same cash was paid either way.

**Adjusted EBITDA** (revisiting adjusted profits):

$$
-29 + 6 + 21 + 3 = +1
$$

It removes 21 of share pay and a "one-time" charge that appeared in both years. At the 25% capitalized share, it would be about $-4$.

**GAAP** and **IFRS** are the two main sets of accounting rules. Following them does not rule out earnings management, because they leave room for judgment. Adjusted EBITDA and lifetime value are also outside the standard statements.

**Receivable days** rose from $8/50 \times 365 \approx 58$ to $21/90 \times 365 \approx 85$.

#### Step 7: State the verdict

[Inference] **Tallyloop is burning and has not shown that its newest customers compound.** The reason is weakening retention combined with dependence on advance payments, not the net loss by itself.

| Finding, most severe first | Confidence | Missing evidence that could change it |
| --- | --- | --- |
| Newer customers are retained far worse | High for the gap; [Speculation] that product fit is the cause | Losses by customer type and reason; later cohort results |
| Cash depends on prepayments | High for the arithmetic; [Inference] that runway is shorter than reported burn suggests | Renewal dates, prepayment demand, cash forecast |
| Headline metrics flatter | High for the effect of the adjustments | Company's full metric definitions |
| Capitalized share jumped | High for the jump; [Speculation] that it is unjustified | Project records; which costs met the capitalizing conditions |
| Receivable days rose | High for the rise; [Speculation] about the cause | Invoice dates, unpaid amounts by age, later collections |

A rival explanation for receivables is that large advance invoices were sent near year-end. That raises receivables and deferred revenue together, without any customer paying late.

> [!question] Checkpoint 3  
> A classmate says, "Tallyloop's management is manipulating earnings." Rate this claim.

> [!check]- Answer & Why  
> Low confidence: [Speculation]. The capitalization jump and flattering adjustments are red flags, but a new product could legitimately raise capitalized costs. A red flag tells you where to look. It does not establish intent or fraud.

---

### Faded Example

Harborline also reports a loss. Complete the blanks. Amounts are in millions.

**Income statement, this year:** revenue 40 (last year 30), cost of revenue 8, sales and marketing 18, research 14, administration 8. Operating loss and net loss are both 8. Last year's operating loss was 9.

| Balance sheet | Opening | Closing |
| --- | --- | --- |
| Cash | 50 | 48 |
| Receivables | 4 | 5 |
| Equipment, net | 3 | 3 |
| Payables and accrued | 3 | 4 |
| Deferred revenue | 10 | 13 |
| Paid-in capital | 80 | 83 |
| Accumulated deficit | (36) | (44) |

**Other data:** depreciation 1, share pay 3, equipment purchases 1, no debt. ARR opened at 30, gained 17 from new customers and 5 from existing ones, and lost 2.

> [!question] Fill in the steps
>
> 1. **Tie (done):** assets are 56, liabilities 17, equity 39.
> 2. **Operating cash flow:** $-8 + 1 + 3 - \_\_ + \_\_ + \_\_ = \_\_$
> 3. **Free cash flow and runway:** __
> 4. **NRR:** __
> 5. **Payback in months:** __
> 6. **Incremental operating margin (done):** $(-8 - (-9))/10 = +10\%$
> 7. **Verdict, confidence, and one missing piece of evidence:** __

> [!check]- Answer & Why  
> 2. $-8+1+3-1+1+3 = -1$. The receivables increase holds back cash; the other two increases add it.  
> 3. Free cash flow is $-1 - 1 = -2$. Reported runway is $48/2 = 24$ years. With flat deferred revenue, burn is 5 and runway about 10 years.  
> 4. $(30+5-2)/30 = 110\%$. Last year's customers now pay more in total, even after losses.  
> 5. Gross margin is $32/40 = 80\%$. Payback is $18/(17 \times 0.8) \times 12 \approx 16$ months.  
> 6. Each extra revenue dollar improved operating results by 10 cents.  
> 7. [Inference] Compounding, with medium confidence, despite the net loss. Missing: cohort results over several years, to check that 110% is not a temporary price increase or a few large customers.
>
> Even counting just five flat years of gross profit, value is $13.6 \times 5 = 68$, or about 3.8 times CAC. This rough test avoids assuming a very long customer life.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Operating loss | Interest coverage and degree of operating leverage are hard to interpret | Use cash, runway, and incremental margin |
| Very low loss rate | Lifetime value becomes enormous | Cap the years and show several assumptions |
| Young cohorts | Long-term retention is unknown | State that it is missing |
| Multi-year contracts | Customers cannot yet leave, so retention can look stable | Check what is up for renewal |
| Billing terms change | Deferred revenue and cash swing | Separate timing from customer behavior |
| Sales take months to close | This year's spending may win next year's customers | Compare several periods |
| Clean audit opinion | It does not show each judgment was cautious | Still read policies and estimate changes |

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. For each finding, give a confidence level and missing evidence.

> [!question] Problem A: Pinegate  
> Pinegate says: "We are profitable, growing 50%, and our audit opinion is clean." Diagnose it. Amounts are in millions.
>
> **Income statement:** revenue 60 (last year 40), cost of revenue 18, sales and marketing 27, research 5 (last year 8), administration 6, net profit 4. No interest or tax.
>
| Balance sheet | Opening | Closing |
| --- | --- | --- |
| Cash | 30 | 15 |
| Billed receivables | 6 | 9 |
| Unbilled revenue (earned by estimate, not yet invoiced) | 1 | 9 |
| Equipment, net | 2 | 2 |
| Capitalized software, net | 3 | 12 |
| Payables and accrued | 5 | 6 |
| Deferred revenue | 16 | 14 |
| Paid-in capital | 50 | 52 |
| Accumulated deficit | (29) | (25) |
>
> **Cash flow:** net profit 4, depreciation and amortization 3, share pay 2, billed receivables (3), unbilled revenue (8), payables 1, deferred revenue (2). Equipment purchases (1), capitalized development (11) (last year 2). No financing.
>
> **ARR:** opening 48, new 36, added by existing 1, lost 13, closing 72.

> [!check]- Answer & Why  
> **Cash:** operating cash flow is $-3$ and free cash flow is $-15$. Cash collected is $60-3-8-2=47$. Runway is $15/15 = 1$ year. A net profit is not cash generation.
>
> **Retention:** NRR is $(48+1-13)/48 = 75\%$. Growth depends on replacing heavy losses.
>
> **Payback:** $27/(36 \times 0.7) \times 12 \approx 13$ months. The shortcut lifetime value is $25.2/(13/48) \approx 93$, about 3.4 times CAC. [Inference] Acquisition looks less alarming than cash and retention, but these estimates rest on a short history.
>
> **Accounting:** the capitalized share rose from $2/10 = 20\%$ to $11/16 \approx 69\%$. At 20%, the 4 profit would become a loss of about 3.8. Unbilled revenue also rose by 8, which is 40% of the 20 revenue increase.
>
> **Verdict:** [Inference] Burning, and the reported profit is weak evidence of health.
>
> **Confidence:** high for the calculations. [Speculation] The estimates or capitalization may be too aggressive.
>
> **Missing evidence:** later invoicing and collection of the unbilled 9, how project completion was estimated, development project records, and cohort results. A clean audit opinion does not remove these questions.

> [!question] Problem B: Transfer to a new situation  
> Cedarpoint, a software company, moved from annual advance billing to monthly billing this year. Amounts are in millions.
>
|  | Last year | This year |
| --- | --- | --- |
| Revenue | 50 | 60 |
| Net loss | 3 | 3 |
| Operating cash flow | 8 | (6) |
| Change in deferred revenue | +4 | (15) |
| NRR | 108% | 108% |
| Payback | 14 months | 14 months |
>
> Cash is 40, with no debt and negligible long-term asset purchases. An analyst says the business is collapsing. Do you agree?

> [!check]- Answer & Why  
> Not on this evidence. Operating cash flow excluding the deferred revenue change was $8-4=4$ last year and $-6+15=9$ this year. The reported fall comes from billing timing. Runway is about $40/6 \approx 6.7$ years.
>
> [Inference] This is mainly a billing transition, with medium confidence.
>
> **Missing evidence:** retention of customers after they move to monthly billing, since they can leave sooner; collection failures; and how much of the remaining deferred revenue will still unwind. An unchanged NRR may not yet reflect customers who have only recently switched.

**Ready to move on?** You should be able to explain in your own words why Harborline's loss and Pinegate's profit lead to opposite verdicts from what the bottom line suggests. If not, return to the single subscription table and follow the cash again.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Deferred revenue rising fast | Recalculate cash without the unusual part |
| Fast growth | Remove new sales and check what remains |
| A lifetime value claim | Find the loss rate behind it |
| A capitalized share jumping | Restate at the old share |
| "Adjusted profit" | Add back the costs and check which recur |
| Any causal story | State confidence, a rival, and missing evidence |

**Invariants**

- Assets equal liabilities plus equity.
- Opening cash plus the three cash flows equals closing cash.
- Moving a payment between expense and capitalized asset changes profit and operating cash flow, but not free cash flow as defined here (before tax effects).

**Error traps**

- A net loss alone does not prove bad unit economics.
- A net profit alone does not prove cash generation.
- Revenue growth does not cancel weak retention.
- Accounting compliance does not guarantee high-quality earnings.
- A red flag is a reason to investigate, not proof of fraud.

## Transfer Case: An Unfamiliar Business Model

## Transfer Case: An Unfamiliar Business Model

### Advance Organizer

**Goal.** You will diagnose a company that sells a device together with a long service contract. You will choose what to measure, pick the tools that fit, and defend a verdict that says what would overturn it.

**Prerequisite refresher (ch08.it04).** In the hypergrowth subscription case, you ranked findings by severity, weighed rival explanations, and stated your confidence and missing evidence.

**When this procedure applies.** Use it when no familiar template fits: the company mixes a product and a service, cash arrives on a different schedule from the work, or contracts run for years.

This unit adds two skills:

- **Adapting the unit to a new model:** deciding what "one piece of this business" is before calculating anything.
- **Answering the strongest counter-reading:** building the best case *against* your verdict, then naming the evidence that would settle it.

All companies here are invented teaching cases, and money is in US dollars.

---

### The anomaly

ColdLink installs temperature sensors in pharmacy and restaurant fridges and monitors them. Each customer signs a 48-month contract that cannot be cancelled, pays nothing up front, and pays $100 a month. Its headline results look excellent:

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Revenue | 1,680 | 5,280 |
| Operating profit | (210) | 720 |

Operating profit covers 2026 interest of 100 more than seven times. Revenue is recorded for the sensor kit as soon as it is installed.

> [!question] Entry Prediction
>
> 1. Was cash from operations in 2026 positive or negative?
> 2. Name one tool from the subscription case that could mislead you here.

> [!check]- Answer & Why
>
> 1. **Negative: (1,960).** ColdLink books a large part of each contract on day one but collects it over 48 months. Profit records what was earned; cash records what arrived.
> 2. **Monthly recurring revenue.** Part of the $100 is an installment for a box already delivered. Treating all of it as repeating service income overstates the service business.
>
> If you predicted positive cash because profit was positive, that is the trap the Profitable Wholesaler (ch01.it01) fell into.

---

### Conceptual Why + Worked Example

```mermaid
flowchart TD
    A["1. Map what is delivered and paid, and when"] --> B["2. Choose the unit"]
    B --> C["3. Trace one unit: profit and cash"]
    C --> D["4. Choose tools: keep, change or drop"]
    D --> E["5. Link the three statements"]
    E --> F["6. Test cost behavior and accounting choices"]
    F --> G["7. Verdict and strongest counter-reading"]
    G --> H["State what would overturn it"]
```

#### Step 1: Map the promises and the payments

*Why first:* every later choice depends on the gap between delivering and collecting.

| Promise | When delivered | When paid | When booked as revenue |
| --- | --- | --- | --- |
| Sensor kit | Day one | Over 48 months | Day one: $2,880 |
| Monitoring | Over 48 months | Over 48 months | $40 each month |

ColdLink has split the $4,800 contract into $2,880 for the kit and $1,920 for monitoring. So of each $100 received, $40 pays for this month's service and $60 repays the kit.

(Simplification: actual accounting standards would also trim the up-front figure to reflect the years of waiting, and record the difference later as interest income. This case leaves that out.)

#### Step 2: Choose the unit

| Candidate unit | Verdict | Why |
| --- | --- | --- |
| One kit sale | Reject | Ignores service cost and late payment |
| One subscriber-month | Reject | Hides the large spending at the start |
| The whole company | Use later | Mixes old and new customers |
| **One 48-month contract** | **Choose** | Holds the full promise, cost and payment pattern |

As in "Revenue Tripled, Losses Tripled" (ch06.it01), the unit must show whether *one more* of the thing the company sells helps or hurts.

#### Step 3: Trace one contract

| Item | Amount |
| --- | --- |
| Kit, paid at signing | (1,800) |
| Installation, paid at signing | (200) |
| Customer acquisition cost (advertising and sales pay) | (400) |
| Monthly payment less $15 running cost | +85 a month |

- **Acquisition payback** (months until cash spent is recovered): $2{,}400 \div 85 = 28.2$, so during month 29.
- **48-month cash:** $85 \times 48 - 2{,}400 = 1{,}680$, ignoring shared overhead.
- **Lifetime value to acquisition cost:** value before acquisition cost is $4{,}080 - 2{,}000 = 2{,}080$, and $2{,}080 \div 400 = 5.2$.

A ratio of 5.2 looks strong. It does not show that $2,400 goes out first. These totals also count a dollar in month 48 the same as a dollar today, which flatters long contracts.

Booked profit starts differently. On day one it is $2{,}880 - 2{,}000 - 400 = +480$, then rises by $40 - 15 = 25$ a month.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>(svg_diagram) One contract: booked profit versus cash over 48 months</title>  
 <rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
 <line x1="60" y1="150" x2="600" y2="150" stroke="`#888888`" stroke-width="1" />  
 <line x1="60" y1="30" x2="60" y2="300" stroke="`#888888`" stroke-width="1" />  
 <line x1="60" y1="121" x2="588" y2="49" stroke="`#1f5fbf`" stroke-width="3" />  
 <line x1="60" y1="294" x2="588" y2="49" stroke="`#c2410c`" stroke-width="3" stroke-dasharray="8 4" />  
 <line x1="68" y1="123" x2="68" y2="288" stroke="`#444444`" stroke-width="1.5" stroke-dasharray="3 3" />  
 <circle cx="371" cy="150" r="5" fill="`#c2410c`" />  
 <text x="80" y="102" font-size="14" fill="`#1f5fbf`">Booked profit (starts +480)</text>  
 <text x="96" y="300" font-size="14" fill="`#c2410c`">Cash (starts -2,400)</text>  
 <text x="78" y="210" font-size="13" fill="`#222222`">Day-one gap: 2,880 owed</text>  
 <text x="380" y="170" font-size="13" fill="`#222222`">Month 29: cash recovered</text>  
 <text x="500" y="35" font-size="13" fill="`#222222`">Both end 1,680</text>  
 <text x="14" y="154" font-size="13" fill="`#222222`">0</text>  
 <text x="54" y="322" font-size="13" fill="`#222222`">Month 0</text>  
 <text x="560" y="322" font-size="13" fill="`#222222`">Month 48</text>  
</svg>

**Invariant:** in this case, total profit and total cash for a finished contract are equal. Accounting changes the *timing*. The vertical gap is the **unbilled receivable**: money booked as earned but not yet billed to the customer.

#### Step 4: Choose the tools

| Tool | Decision | What it shows here |
| --- | --- | --- |
| Gross margin | **Change:** split it | Kit: 30.6%. Service: 62.5%. The blended 36.4% hides two businesses |
| Days sales outstanding | **Change meaning** | $3{,}960 \div 5{,}280 \times 365 \approx 274$ days. This reflects contract design, not necessarily late payers |
| Receivable aging | **Limited** | Amounts not yet billed cannot be overdue. Track what share of each cohort (customers who started together) still pays |
| Recurring revenue | **Change** | Billing is 2,400 a year, but earned service revenue is only 960 |
| Churn (share of customers lost) | **Do not rely on "non-cancellable"** | Customers may still stop paying |
| Days inventory outstanding | Keep | 36.5 days in both years: no sign of a kit pile-up |
| Days payable outstanding | Keep | Up from about 55 to 69 days: suppliers are waiting longer |
| Interest coverage | **Not enough** | 7.2 times uses profit, but debts are paid with cash |
| Same-store sales | Drop | There are no stores |

There is no single checklist for every industry. You keep the questions (does a unit pay back, and can the company survive until it does?) and change the measurements.

#### Step 5: Link the three statements

**Income statement**

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Kit revenue | 1,440 | 4,320 |
| Service revenue | 240 | 960 |
| **Total revenue** | **1,680** | **5,280** |
| Kits and installation | (1,000) | (3,000) |
| Service running cost | (90) | (360) |
| **Gross profit** | **590** | **1,920** |
| Sales and marketing | (200) | (600) |
| Overhead, including depreciation | (600) | (600) |
| **Operating profit** | **(210)** | **720** |
| Interest | (40) | (100) |
| **Net profit** (tax ignored) | **(250)** | **620** |

The case assumes 500 customers signed on 1 January 2025 and 1,500 more on 1 January 2026.

**Balance sheet, 31 December**

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Cash | 1,200 | 590 |
| Unbilled receivable, due within 12 months | 360 | 1,440 |
| Unbilled receivable, due later | 720 | 2,520 |
| Inventory | 100 | 300 |
| Equipment, net of depreciation | 250 | 300 |
| **Total assets** | **2,630** | **5,150** |
| Accounts payable | 150 | 550 |
| Loan, due 31 December 2027 | 500 | 2,000 |
| Equity | 1,980 | 2,600 |
| **Liabilities + equity** | **2,630** | **5,150** |

**Cash-flow statement, 2026**

| ($ thousands) | Amount | Why |
| --- | --- | --- |
| Net profit | 620 | Starting point |
| Depreciation | 100 | Expense with no cash paid now |
| Unbilled receivable rose | (2,880) | Booked, not collected |
| Inventory rose | (200) | Cash tied up in kits |
| Payables rose | 400 | Payment delayed |
| **Operating cash flow** | **(1,960)** |  |
| Equipment bought | (150) | Investing |
| Borrowing | 1,500 | Financing |
| **Change in cash** | **(610)** | 1,200 falls to 590 |

```mermaid
flowchart LR
    IS["Income statement: net profit 620"] -->|"adds to"| EQ["Balance sheet: equity 1,980 to 2,600"]
    IS -->|"starts"| CF["Cash flow: operating (1,960)"]
    BS["Balance sheet changes"] -->|"adjust profit"| CF
    CF -->|"with investing and financing"| CASH["Balance sheet: cash 1,200 to 590"]
```

Net profit of 620 did **not** produce 620 of cash. Free cash flow (operating cash flow less equipment bought) was $-1{,}960 - 150 = -2{,}110$. ColdLink failed the self-funding test and borrowed to cover part of the gap.

#### Step 6: Test cost behavior and accounting choices

**Fixed and variable.** Kits, installation and acquisition rise with each *new* customer. Running cost rises with each *active* customer. Overhead (600) is fixed within this range, and interest (100) is a fixed charge.

Each active contract earns $25 \times 12 = 300$ a year in service margin. Covering 700 thousand of overhead and interest from service alone takes **2,334 contracts**. ColdLink has 2,000, so its 2026 profit depends on booking new kit sales. Operating profit also rose sharply: of the extra 3,600 of revenue, 930 (25.8%) became extra operating profit. That is the incremental margin, and here it depends on continued kit sales.

**The split.** A note says ColdLink also sells the kit alone for $2,400 and monitoring alone for $50 a month. Over 48 months both are worth $2,400, which points to a 50/50 split instead of 60/40.

| 2026 ($ thousands) | Reported, 60% kit | Restated, 50% kit |
| --- | --- | --- |
| Revenue | 5,280 | 4,800 |
| Operating profit | 720 | 240 |
| Operating cash flow | (1,960) | (1,960) |

Two-thirds of operating profit rests on this one choice. This is revenue pulled forward (ch07.it02).

Following accounting standards does not rule this out. Standards such as GAAP and IFRS require estimates, and estimates leave room for favorable choices. A choice can also break the rules: if kits are regularly sold alone at $2,400, 60% would be hard to defend.

**Missing allowance.** ColdLink records no bad-debt allowance. If 10% of the 3,960 receivable is never collected, the loss is 396, more than half of reported operating profit. A contract that stops at month 24 leaves cash at $-2{,}400 + 85 \times 24 = -360$.

#### Step 7: Verdict and strongest counter-reading

To answer a counter-reading: **state** it at full strength, **concede** what is true, **find** the assumption it rests on, and **name** the deciding evidence.

**State it:** "Each contract makes $1,680. The cash shortfall is only growth spending. Stop selling and cash pours in."

**Concede:** this is largely right. With no new sales in 2027, ColdLink would collect 2,400 while its profit statement showed a loss of 100.

**Test it** (assuming everyone pays and no new kits are bought):

| 2027 cash ($ thousands) | Amount |
| --- | --- |
| Opening cash | 590 |
| Collections | 2,400 |
| Service cost, cash overhead, interest | (960) |
| Supplier bills | (550) |
| **Available for the loan** | **1,480** |
| Loan due | (2,000) |
| **Shortfall** | **(520)** |

Even the friendly scenario cannot repay the loan.

**Severity-ranked verdict**

1. **Critical:** ColdLink needs new funding or a loan extension before December 2027.
2. **High:** faster growth consumes more cash, because each contract takes 29 months to recover.
3. **High:** reported profit depends on a doubtful revenue split.
4. **Open:** there is no evidence yet that customers pay through month 29 and beyond.
5. **Watch:** suppliers are being paid more slowly.

**Conclusion:** the contract can make money if customers keep paying, but the company cannot currently fund itself, and reported profit looks flattered. These facts do not establish fraud.

**Confidence:** high on the funding gap, moderate on the split, low on long-run contract returns.

**What would overturn it:** committed funding that covers the shortfall would remove finding 1. Proof that kits are rarely sold alone, with support for 60%, would weaken finding 3. Heavy payment stoppages in the 2025 cohort would make the verdict worse.

---

### Faded Example: PureTap

PureTap rents water purifiers to offices for $50 a month on 36-month contracts. **PureTap keeps ownership of each machine.** It depreciates each one evenly over 60 months.

**Step 1 (done): unit** = one machine on one 36-month contract.

**Step 2 (done): cash.** At signing: machine 900, installation 100, acquisition 150. Each month: 50 received less 12 servicing = +38.

> [!question] Faded Step A  
> Find the payback month and the total cash over 36 months, assuming the machine is worthless afterwards. What if the office stops paying after month 24?

> [!check]- Answer & Why  
> Payback: $1{,}150 \div 38 \approx 30.3$, so month 31. Over 36 months: $38 \times 36 - 1{,}150 = 218$. Stopping after month 24 gives $38 \times 24 - 1{,}150 = -238$. The margin for error is thin: only about five months after payback.

**Step 3 (done): income statement.** There were 1,000 machines from last year, and 2,000 more were installed on 1 January.

| ($ thousands) | This year |
| --- | --- |
| Revenue | 1,800 |
| Servicing | (432) |
| Depreciation | (540) |
| Installation and acquisition of new contracts | (500) |
| Cash overhead | (200) |
| **Operating profit** (no interest or tax) | **128** |

New machines cost 1,800. Working capital did not change.

> [!question] Faded Step B  
> Find operating cash flow and free cash flow. Why could stopping at operating cash flow mislead you?

> [!check]- Answer & Why  
> Operating cash flow: $128 + 540 = 668$. Free cash flow: $668 - 1{,}800 = -1{,}132$. The machines are capital expenditure, so their purchase appears under investing. Operating cash flow looks healthy while the business consumes cash.

> [!question] Faded Step C  
> Restate operating profit using a 36-month life.

> [!check]- Answer & Why  
> Monthly depreciation becomes $900 \div 36 = 25$. For 3,000 machines for a year, that is 900. Operating profit is $128 - (900 - 540) = -232$. The assumed life turns profit into loss. A life longer than the contract needs evidence.

> [!question] Faded Step D  
> Which ColdLink concern drops out, and what replaces it? Then state PureTap's best defense and the evidence that would decide it.

> [!check]- Answer & Why  
> **Drops out:** the unbilled receivable, because revenue and billing move together. **Replaces it:** how long a machine keeps earning, shown by useful life and reuse.
>
> **Best defense:** "Returned machines go to new customers, so they really last 60 months." That could be true, and it would also improve the unit economics beyond 218.
>
> **Deciding evidence:** the share of returned machines actually reinstalled, their repair cost, and how long they keep running. If few are reused, depreciation is too low.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure can break | What to do |
| --- | --- | --- |
| Several unlike businesses reported together | One "average unit" describes none of them | Diagnose each segment separately |
| No cohort or contract data | You cannot test whether customers keep paying | Give a conditional verdict with low confidence |
| Contracts that are easy to cancel | The stated term overstates customer lifetime | Use observed churn and reassess up-front revenue |
| Company sells its receivables (factoring) | Operating cash flow can look stronger | Read the notes and remove the one-time pull of cash |
| Banks and insurers | Debt, interest and cash play different operating roles | Use tools designed for those businesses |
| Very long contracts | Simple lifetime totals ignore the cost of waiting | Say so, and do not rely on lifetime value alone |

---

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem: BrightCell

BrightCell installs home batteries. Each customer pays $10,000 at signing for a battery and 10 years of monitoring and maintenance.

- Revenue: $6,000 on installation, then $400 a year.
- Costs per contract: $6,500 battery and installation, $1,000 acquisition, $300 servicing each year.
- Customers: 1,000 signed on 1 January last year and 3,000 on 1 January this year.

| This year ($ thousands) | Amount |
| --- | --- |
| Battery revenue | 18,000 |
| Service revenue | 1,600 |
| Battery and installation cost | (19,500) |
| Servicing | (1,200) |
| Acquisition | (3,000) |
| Overhead | (2,000) |
| **Operating loss** | **(6,100)** |

| Balance sheet ($ thousands) | Start of year | End of year |
| --- | --- | --- |
| Cash | 1,000 | 5,300 |
| Inventory | 4,000 | 4,000 |
| Deferred revenue (paid for, not yet earned) | 3,600 | 14,000 |
| Equity | 1,400 | (4,700) |

There was no investing or financing cash flow, interest or tax.

> [!question] Exit Problem
>
> 1. Choose the unit. Find its cash at signing and its 10-year total.
> 2. Reconcile the operating loss to the change in cash.
> 3. If sales stop next year, how long would the cash last?
> 4. Name one tool that needs changing.
> 5. Give a verdict, answer management's claim that "customers finance our growth," and say what would overturn you.

> [!check]- Answer & Why
>
> 1. **Unit:** one 10-year contract. At signing: $10{,}000 - 6{,}500 - 1{,}000 = +2{,}500$. Lifetime: $2{,}500 - 10 \times 300 = -500$. It brings cash early and loses money overall, before overhead.
> 2. Deferred revenue rose $14{,}000 - 3{,}600 = 10{,}400$. So operating cash flow is $-6{,}100 + 10{,}400 = 4{,}300$, which matches cash rising from 1,000 to 5,300.
> 3. There are no new collections. Cash paid out is $1{,}200 + 2{,}000 = 3{,}200$ a year, so 5,300 lasts about **1.7 years (20 months)**. This assumes overhead stays.
> 4. **Lifetime value to acquisition cost:** value before acquisition is only 500 against a cost of 1,000, so 0.5. Payback from cash looks instant and hides the loss. You must count the remaining obligation. (Cash burn and runway with no new sales is also a valid answer.)
> 5. **Verdict:** serious distress risk hidden by prepayments. Remaining servicing is about 10,500 ($1{,}000 \times 8 \times 300 + 3{,}000 \times 9 \times 300$), against 5,300 of cash. **Concede:** prepayment does provide real funding. **But** that money is already owed as service, and each sale adds a lifetime loss. Revenue growth here does not validate the unit.  
>    **Overturn:** verified cost cuts that make the contract clearly profitable and also cover overhead. To merely break even before overhead, battery plus installation must fall to 6,000, *or* servicing to 250 a year.
>
> Compare with ColdLink: it showed profit while losing cash. BrightCell shows losses while gaining cash. The sign of either one alone does not give the diagnosis.

#### Transfer: a model you have not seen

A company places an $8,000 blood analyzer in a clinic free of charge. The clinic agrees to buy at least 100 test cartridges a month for 60 months. The company keeps $4 per cartridge after cartridge cost. Clinics actually **use** 70 a month on average, and the minimum has never been enforced. In December, shipments to distributors rose 60% above the monthly average, with payment terms stretched from 30 to 180 days.

> [!question] Novel Case  
> What is the unit? Compare promised with actual payback. Identify the red flag, then state a verdict and what would overturn it.

> [!check]- Answer & Why  
> **Unit:** one placed analyzer and its stream of cartridges over 60 months.
>
> **Promised:** $100 \times 4 = 400$ a month, so payback in 20 months. **Actual:** $70 \times 4 = 280$, so $8{,}000 \div 280 \approx 28.6$, during month 29. If usage holds, the 60-month total is $280 \times 60 - 8{,}000 = 8{,}800$, before servicing and overhead.
>
> **Why the tool changes:** actual use per placed analyzer matters more than the contract minimum, because an unenforced promise does not produce cash.
>
> **Red flag:** possible **channel stuffing** (pushing distributors to take goods early). A shipment spike with longer terms can pull sales forward.
>
> **Verdict:** the placed analyzer appears profitable at current use, but December sales are not yet trustworthy.
>
> **Overturn:** usage averaging below about 33 cartridges a month ($8{,}000 \div 60 \div 4$) would fail to recover the analyzer. On December, evidence of matching clinic demand, normal returns and on-time collection would weaken the concern.

---

### Retention Anchors

**Decision triggers**

- Product and service sold together: map delivery, payment and booking separately.
- Profit and operating cash point in different directions: inspect receivables and deferred revenue first.
- Company owns the deployed equipment: check free cash flow and useful life.
- Customers pay in advance: compare cash with the cost of the service still owed.

**Invariants**

- Choose the unit before choosing ratios.
- Profit and cash answer different questions.
- Growth helps only if the unit pays off *and* the company can fund the wait.
- A verdict needs a confidence level and a fact that could change it.

**Error traps**

- "Net profit is positive, so cash is fine." ColdLink: profit 620, operating cash (1,960).
- "Revenue tripled, so the model works." BrightCell's added contracts each lose money.
- "It follows accounting standards, so the number cannot be managed." Estimates can move profit sharply.
- "One checklist fits everyone." ColdLink, PureTap and BrightCell each hide their risk in a different place.

## Chapter 8 Synthesis: Blind Diagnosis: A Company You Have Never Seen

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Unfamiliar company: map what is sold, delivered and paid"] --> B["1 Survive: cash vs near-term obligations"]
    B --> C["2 Cash: walk from profit to cash"]
    C --> D["3 Drivers: what changed, and against what comparison"]
    D --> E["4 Unit: does one more store, customer or asset pay off"]
    E --> F["5 Trust: which judgments flatter the numbers"]
    F -->|"new doubt, loop back"| B

    S["Unsold stock or slow collection"] -->|"ties up cash"| C
    P["Stretched payables, sold receivables, prepayments"] -->|"can lift cash for now"| C
    J["Estimates, capitalized costs, early revenue"] -->|"can lift profit"| F
    E -->|"weak unit plus growth"| G["Larger funding need"]
    G --> B

    D --> H["Anomaly: measure it"]
    F --> H
    H --> I["Write rival explanations"]
    I --> K["Find evidence that separates them"]
    K --> L["Size the effect"]
    L --> M["Verdict, confidence, and what would change it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode |
| --- | --- | --- | --- |
| **A: Profit** vs **B: Operating cash flow** | Did the period's activity earn more than it cost? | Did operations bring in or use cash? | Treating profit as money in the bank |
| **A: Operating cash flow** vs **B: Free cash flow** | What did day-to-day operations generate? | What is left after capital spending? | Missing heavy asset purchases or capitalized costs |
| **A: Real working capital improvement** vs **B: Financed improvement** | Are customers paying sooner or stock selling faster? | Were receivables sold or suppliers paid later? | Projecting a temporary boost into future years |
| **A: Total growth** vs **B: Older-unit performance** | Is the whole business getting bigger? | Are existing stores or customers holding up? | New units hiding decline in old ones |
| **A: Payback** vs **B: Lifetime contribution** | How long until the money comes back? | How much does the unit return before it is gone? | A payback longer than the unit's life, or a lifetime value built on a weak loss rate |
| **A: Expensing** vs **B: Capitalizing** | Is the benefit used up now? | Does the cost create an asset with future benefit that meets the accounting rules? | Profit and operating cash look better, but free cash flow does not change (before tax) |
| **A: Survival problem** vs **B: Earnings quality problem** | Can it pay what falls due? | Do the reported numbers reflect lasting earning power? | Debating a footnote while cash runs out |
| **A: Red flag** vs **B: Verdict** | What needs investigating? | What do the evidence and its size support? | Calling one odd ratio proof of fraud |

### Interleaved Practice Set

Work each one before opening the answer. Ignore tax throughout.

> [!question] Problem 1: A record year at a kitchen supplier  
> Marlin Supply reports profit of 200 in Year 2, including depreciation of 50. It has 150 in cash, and a loan of 300 is due in six months.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 3,650 | 4,380 |
| Cost of goods sold | 2,190 | 2,628 |
| Inventory (year-end) | 360 | 648 |
| Receivables (year-end) | 300 | 540 |
| Payables (year-end) | 270 | 324 |
>
> Use year-end balances and a 365-day year. What is operating cash flow, what is your first concern, and what would you investigate?

> [!check]- Answer & Why  
> **Operating cash flow** = 200 + 50 − 288 (inventory) − 240 (receivables) + 54 (payables) = **−224**.
>
| Days | Year 1 | Year 2 |
| --- | --- | --- |
| Inventory | 60 | 90 |
| Receivables | 30 | 45 |
| Payables | 45 | 45 |
>
> **First concern: survival.** Cash of 150 cannot repay 300, and operations are currently using cash. Unless that turns around quickly, Marlin needs new financing or an extension.
>
> **Materiality:** at last year's days, inventory would be 432 and receivables 360. That is 396 less cash tied up, so operating cash flow would have been about **+172**.
>
> **Rivals for the inventory build:**
>
> - Stocking up for confirmed new orders. Look for signed orders and sales of that stock after year-end.
> - Stock that is not selling. Look for an ageing report, discounting and missing write-downs.
>
> For receivables, check whether credit terms were loosened and how much has been collected since year-end.

> [!question] Problem 2: The fast-growing kiosk chain  
> A drinks chain reports revenue up 35% from opening kiosks. Each kiosk costs 240 to equip and sits on a five-year lease. Older kiosks produce 80 a year in cash contribution. The newest produce 40.
>
> This year the company changed the equipment's assumed useful life from 5 to 10 years. Assume straight-line depreciation, no resale value, and the new life applied to a new kiosk from opening.
>
> Does growth help? What happened to reported profit per new kiosk?

> [!check]- Answer & Why  
> **Payback:** older kiosks take 240 ÷ 80 = **3 years**. The newest take 240 ÷ 40 = **6 years**, which is longer than the lease. Over five years a new kiosk returns 200, or **40 less than it cost**, before central costs and financing.
>
> **Reported profit per new kiosk**, before central costs:
>
> - 5-year life: 40 − 48 = **−8**
> - 10-year life: 40 − 24 = **+16**
>
> The estimate change turns a loss into a profit without bringing in any more cash.
>
> **Rivals that could soften the verdict:**
>
> - New kiosks are still ramping up. Compare older kiosks **at the same age**.
> - Equipment really can be moved and reused after the lease. Look for a record of redeployment and the cost of moving it.
>
> **Provisional verdict:** on current figures, more growth destroys value. Confidence is moderate until you see results by opening year.

> [!question] Problem 3: "Our best cash year yet"  
> A distributor has sales of 3,650 and cost of goods sold of 2,190. It reports operating cash flow of +250. Over the year, receivables fell from 600 to 300 and payables rose from 240 to 420.
>
> A footnote says it sold 300 of receivables to a finance company in the final week. How much of the cash result would you treat as repeatable?

> [!check]- Answer & Why  
> Reported receivable days fell from **60 to 30**, and payable days rose from **40 to 70**.
>
> - Without the sale, receivables would still be about 600, or 60 days. Collection did not improve.
> - At 40 days, payables would still be 240. The delay added 180 of cash.
>
> **Adjusted operating cash flow** = 250 − 300 − 180 = **−230**.
>
> **Why:** the sale brought next period's collections forward, and the payables increase postponed payments. Either could be repeated, but repeating them is not the same as operations generating cash.
>
> **Discriminating evidence for payables:** newly agreed supplier terms point to a lasting change. Overdue invoices, late fees or suppliers cutting off credit point to cash stress. Also check whether the finance company can demand money back if customers do not pay.

> [!question] Problem 4: The profitable subscription firm  
> A tutoring software company reports:
>
> - Net profit: 10
> - Operating cash flow: 150
> - Capital spending: 100 (80 of capitalized development and 20 of equipment)
>
> Development spending was 100. The company capitalized 80% this year against 25% before. Deferred revenue rose 130, compared with a usual rise of 40, after it launched a three-year prepaid plan.
>
> Restate profit, operating cash flow and free cash flow (operating cash flow minus capital spending). Ignore any change in amortization.

> [!check]- Answer & Why  
> At the old 25% share, only 25 would be capitalized, so **55 more** would be expensed.
>
|  | Reported | Old capitalized share | Also without unusual prepayments (90) |
| --- | --- | --- | --- |
| Net profit | 10 | **−45** | −45 |
| Operating cash flow | 150 | **95** | **5** |
| Capital spending | 100 | 45 | 45 |
| Free cash flow | 50 | **50** | **−40** |
>
> - Capitalization moved 55 between cash-flow sections but **created no cash**.
> - Removing the unusual prepayments does not change profit, because that cash had not yet been earned as revenue.
> - The prepayment cash is real, but the company still owes the service and may not collect this much again.
>
> **Rival for the capitalization jump:** a major product may have newly met the rules for capitalizing. Check project milestones, the launch plan and the policy footnote.

### Novel Transfer Challenge

> [!question] CrateLoop: a business you have not met  
> CrateLoop rents reusable delivery crates to grocers and collects a refundable deposit on each.
>
> **One crate**
>
> - Costs 30
> - Makes 10 trips a year
> - Earns a 2.00 fee per trip, with 1.20 of washing and transport cost per trip
>
> **The company** (totals in thousands)
>
> - Average fleet: 40,000 crates, costing 1,200
> - Depreciation: 200, based on a six-year life with no resale value
> - Net profit: 90
> - Increase in customer deposits: 150
> - Crate purchases: 600
> - Cash: 100
> - Loan due in nine months: 250
> - Deposits owed to customers: 500
>
> A note shows that **25% of crates are lost or broken each year**. No separate charge is booked for them, and the company has never kept a deposit for a lost crate. The contract terms on this are not disclosed. Assume no other working capital changes.
>
> Choose the unit, test whether it pays off, examine profit and cash, and give a verdict.

> [!check]- Answer & Why  
> **Unit:** one crate over its working life.
>
> **Survive.** Cash of 100 is below the 250 loan, and deposits of 500 may have to be refunded. This is the most urgent issue.
>
> **Cash.** Operating cash flow = 90 + 200 + 150 = **440**. Free cash flow = 440 − 600 = **−160**.
>
> **Drivers.** A 25% loss rate means replacing about 10,000 crates a year, costing **300**. The other 300 of purchases is growth. Without the increase in deposits, operating cash flow is 290, which **does not quite cover replacement (−10)**.
>
> **Unit.** Each crate contributes 10 × (2.00 − 1.20) = **8 a year**. At a steady 25% loss rate, average life is about **4 years**. Lifetime contribution is about 32 against a cost of 30. That leaves only 2 to cover central costs and financing.
>
> **Trust.** Depreciation over four years would be 1,200 ÷ 4 = 300, not 200. Profit moves from 90 to **−10**, so the estimate is clearly material.
>
> **Rivals and discriminating evidence:**
>
| Explanation of the losses | Evidence to look for |
| --- | --- |
| One-off event | Loss rates over several years and the cause of this year's losses |
| Ongoing loss or breakage | Similar rates across years and customers |
| Losses are recoverable from customers | Contract terms allowing deposits to be kept |
>
> **Verdict:** fragile, and growth should not be assumed to help. Confidence is **moderate**: the funding gap is visible now, but the unit's economics depend on the loss rate and contract.
>
> **What could change it:** the average deposit is 500,000 ÷ 40,000 = 12.50 per crate. If CrateLoop can keep it on 10,000 lost crates, that is up to **125 of income a year**, enough to change the unit verdict materially. Keeping a deposit brings no new cash at that moment, because the money arrived earlier. Cash benefits only if a fresh deposit is collected on the replacement crate. It also would not by itself show how the 250 loan will be repaid.

