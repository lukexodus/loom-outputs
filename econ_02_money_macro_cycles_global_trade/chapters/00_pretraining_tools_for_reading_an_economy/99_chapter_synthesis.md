## Chapter 0 Synthesis: Pretraining: Tools for Reading an Economy

This chapter gives you one routine for reading economic news: **check the number, find what changed, then trace who now has, owes or must pay more.**

### Cross-Unit Mental Model Map

```mermaid
graph TD
    EV["Something changes"] -->|"shifts"| SD["Supply or demand"]
    SD -->|"moves"| PR["Market price"]
    LIM["Legal price limit"] -->|"can block adjustment"| GAP["Lasting shortage or surplus"]
    SD --> GAP

    PR -->|"many prices together"| IDX["Price index"]
    IDX -->|"converts nominal to"| REAL["Real value"]

    FL["Flows: income, spending, borrowing"] -->|"accumulate into"| ST["Stocks: cash, goods, debt"]
    ST -->|"recorded on"| BS["Balance sheet: A = L + NW"]
    PR -->|"revalues items on"| BS

    RATE["Going interest rate"] -->|"higher rate lowers"| IOU["Price of old fixed IOU"]
    IOU -->|"revalues"| BS
    RATE -->|"sets cost of"| ROLL["Rollover"]
    ROLL -->|"interest adds to"| FL
    ROLL -->|"if no money and no lender"| DEF["Default"]
    DOUBT["Doubt about repayment"] -->|"raises rate demanded"| RATE

    READ["Reading tools: unit, start value, base, graph axes"] -->|"check every number in"| REAL
    READ --> ST
    READ --> PR
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Percentage points** vs **percent change** | You want the gap between two percentages | You want the change relative to the starting value | Calling a move from 4% to 6% "up 2%" |
| **Level** vs **rate of change** | You ask how high something is | You ask how fast it is moving | Reading lower inflation as lower prices |
| **Nominal** vs **real** | You need the actual money amount, such as a fixed payment due | You compare buying power across years | Treating record pay as record living standards |
| **Shift** vs **movement along** a curve | Something other than the good's own price changed plans | The good's own price changed | Saying a higher price "reduced demand" |
| **Stock** vs **flow** | The amount is measured at a moment | The amount is measured over a period | Expecting a smaller deficit to shrink the debt |
| **Swap** vs **change in net worth** | Items of equal value trade places, as in repaying principal | A value changes with nothing equal to offset it | Thinking borrowed cash makes you richer |
| **Promised payment** vs **today's price** of an IOU | You ask what is owed on the due date | You ask what the claim is worth now | Saying higher rates cut the payment on a fixed IOU |
| **Moving together** vs **causing** | You are only describing a pattern | You have checked direction, third factors and shared trends | Drawing a causal story from two rising lines |

### Interleaved Practice Set

> [!question] Problem 1: The record debt  
> A headline says, "Town debt hits record high." Debt rose from 200 million to 210 million over a year. Residents' total yearly income rose from 400 million to 500 million. The price index went from 125 to 140. The debt changed only through new borrowing and repayment.
>
> 1. What was the town's deficit for the year?
> 2. What happened to real debt?
> 3. What happened to debt as a share of income, in points and in percent?

> [!check]- Answer & Why
>
> 1. **The deficit was 10 million.** It is a flow, and it equals the rise in the stock of debt here.
> 2. **Real debt fell.** It went from 200 ÷ 125 × 100 = **160** to 210 ÷ 140 × 100 = **150**, a fall of 6.25%.
> 3. **The share fell from 50% to 42%.** That is **8 percentage points**, or **16%**.
>
> **Why:** The headline is true in nominal terms. It leaves out that prices and income both grew faster than the debt.

> [!question] Problem 2: The raise that looked big enough  
> A chart shows yearly inflation of 10%, then 6%, then 3%. Over the same three years, Mia's yearly pay rose from 30,000 to 36,000. Her friend says, "Prices came down, and your 20% raise beat the 19% inflation."
>
> Find both mistakes. Can Mia buy more than before?

> [!check]- Answer & Why  
> **Mistake 1:** Prices did not come down. Inflation stayed positive, so the price level rose every year, only more slowly.
>
> **Mistake 2:** The yearly rates should not be added. Multiply the growth factors: 1.10 × 1.06 × 1.03 = **1.20098**, a rise of about 20.1%.
>
> Mia's real pay in starting-year prices is 36,000 ÷ 1.20098 ≈ **29,975**. She can buy very slightly **less** than before.
>
> **Why:** A small compounding gap reverses the conclusion.

> [!question] Problem 3: One rate, two balance sheets  
> Eli owes Dana 1,050, due in one year. When the going rate was 5%, this IOU was worth 1,000. Dana also has 200 in cash and owes a bank 700. The going rate for loans of the same safety and length now jumps to 12%.
>
> 1. What happens to Dana's net worth?
> 2. Does Eli now owe less?
> 3. If Eli must borrow the whole 1,050 for another year at 12% to repay Dana, what interest will he owe?

> [!check]- Answer & Why
>
> 1. The IOU is now worth 1,050 ÷ 1.12 = **937.50**.
>
| Dana | Before | After |
| --- | --- | --- |
| Cash | 200 | 200 |
| IOU from Eli | 1,000 | 937.50 |
| Bank debt | 700 | 700 |
| **Net worth** | **500** | **437.50** |
>
> The IOU fell 6.25%, but Dana's net worth fell **12.5%**, because her bank debt did not shrink.
>
> 2. **No.** He still owes 1,050 on the due date. If both sheets use today's price, his liability is recorded at 937.50, but the promised payment is unchanged.
> 3. **126** in interest (12% of 1,050). His first loan cost 50.
>
> **Why:** A higher rate lowers the value of an old fixed promise and raises the cost of a new one.

> [!question] Problem 4: The calm-looking price line  
> A poor harvest hits a rice market. The government caps the price at 50 per sack, and a chart shows a flat line at 50. Each month, buyers want 1,000 sacks and farmers offer 700. The government releases 300 sacks a month from a reserve of 900 sacks and imports 200 a month to refill it.
>
> 1. Does the flat line show that nothing changed?
> 2. How long does the reserve last?
> 3. What happens then?

> [!check]- Answer & Why
>
> 1. **No.** The harvest shifted supply to the left. The cap stopped the price from rising, so the pressure appears as a gap of 300 sacks between planned buying and farmers' planned selling.
> 2. The reserve loses 300 − 200 = 100 sacks a month, so it lasts **9 months**, other things equal.
> 3. Only the 200 imported sacks can be added to the harvest each month. That leaves a **shortage of 100 sacks a month**.
>
> **Why:** A flat price level can hide a falling stock.

### Novel Transfer Challenge

> [!question] The bakery with a foreign loan  
> A bakery in a country that uses crowns borrows 1,000 dollars for one year at 10% interest. At the time, 1 dollar costs 20 crowns. It spends the 20,000 crowns on an oven and also holds 5,000 crowns in cash.
>
> A year later:
>
> - 1 dollar costs 24 crowns.
> - Yearly sales have risen from 30,000 to a "record" 33,000 crowns.
> - The price index has risen from 100 to 112.
> - Cash is 6,000 crowns, and the oven is still valued at 20,000.
> - The loan and interest are due today.
>
> 1. Did real sales rise?
> 2. How many crowns are now due? How much of the increase over the original 20,000 comes from interest, and how much from the exchange price?
> 3. Compare net worth at the start and now.
> 4. The bakery pays all its cash and asks to roll over the rest, in dollars, at 15%. How much is rolled over, and what is next year's interest? What if the lender refuses?

> [!check]- Answer & Why  
> **1. No.** 33,000 ÷ 112 × 100 ≈ **29,464**, a real fall of about 1.8%.
>
> **2. 26,400 crowns** are due (1,100 dollars × 24). The increase is 6,400 crowns, or 32%:
>
> - **2,000** is interest, measured at the old exchange price.
> - **4,400** is the exchange price change applied to all 1,100 dollars (1,100 × 4).
>
> **3.** Net worth turned negative.
>
| Bakery | Start | One year later |
| --- | --- | --- |
| Cash | 5,000 | 6,000 |
| Oven | 20,000 | 20,000 |
| Dollar debt, in crowns | 20,000 | 26,400 |
| **Net worth** | **5,000** | **−400** |
>
> **4.** After paying 6,000, the bakery still owes 20,400 crowns, which is **850 dollars**. Interest at 15% is **127.50 dollars**, or 3,060 crowns if the exchange price stays at 24.
>
> If the lender refuses and no one else will lend, the bakery **defaults**. It owns an oven, but an oven is not money on hand.
>
> **Why:** "Record sales" and more cash both look like good news. Real sales fell, and the debt grew in crowns without any new borrowing. Negative net worth may also raise the lender's doubts, which would push up the rate demanded or end the lending.
