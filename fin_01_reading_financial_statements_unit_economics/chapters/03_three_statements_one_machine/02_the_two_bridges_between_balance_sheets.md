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
