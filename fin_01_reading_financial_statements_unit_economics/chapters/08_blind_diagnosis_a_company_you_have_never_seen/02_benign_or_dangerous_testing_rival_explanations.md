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
