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
