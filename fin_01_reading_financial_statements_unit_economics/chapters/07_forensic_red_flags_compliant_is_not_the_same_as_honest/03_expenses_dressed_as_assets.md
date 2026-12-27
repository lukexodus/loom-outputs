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
