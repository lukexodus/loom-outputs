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
