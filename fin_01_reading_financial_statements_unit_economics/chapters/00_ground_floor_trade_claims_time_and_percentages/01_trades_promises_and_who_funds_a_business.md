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
