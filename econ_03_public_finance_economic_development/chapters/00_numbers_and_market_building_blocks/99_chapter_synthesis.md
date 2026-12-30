## Chapter 0 Synthesis: Numbers and Market Building Blocks

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Percentages, points, shares<br/>Ask: of what?"]
    B["Formulas<br/>Label each quantity and year"]
    C["Growth, interest, present value<br/>Compare money across dates"]
    D["GDP, prices, currencies<br/>Put money on comparable terms"]
    E["Stocks, flows, government books<br/>Track deficit and debt"]
    F["Buyers, sellers, price<br/>Willing counts set the pressure"]
    G["Compared to what?<br/>Baseline and opportunity cost"]
    H["Next chapter: who really pays a tax?"]

    A -->|a rate needs a base| B
    B -->|repeat a rate over time| C
    C -->|interest adds to spending| E
    D -->|exchange rates move foreign debt| E
    A -->|debt compared with GDP is a ratio| E
    D -->|GDP is the base of that ratio| E
    B -->|write limits and counts clearly| F
    F -->|a price change needs a baseline| G
    E -->|a debt change needs a baseline| G
    C -->|a later payoff has an alternative use of money| G
    G --> H
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Percentage points vs percent** | Subtracting one rate or share from another | Measuring that change against the starting rate | Calling 10% → 12% a "2% increase" |
| **Amount vs share** | Asking how many pesos | Asking how big it is relative to a total | Thinking a bigger share must mean more pesos |
| **Deficit vs debt** | Measuring the gap over a period (flow) | Measuring what is owed on a date (stock) | Saying a smaller deficit means smaller debt |
| **Nominal vs real** | You want money at the prices of the time | You want to compare quantities with prices held fixed | Counting inflation as extra goods |
| **Compounding vs present value** | Moving money from today to later | Moving a later payment back to today | Multiplying when you should divide |
| **Willingness to pay or cost vs price** | Describing a person's own limit | Describing what is actually charged | Assuming every buyer pays their highest limit |
| **Before-and-after vs counterfactual** | Describing what changed | Estimating what the choice caused | Giving the policy credit for everything |
| **Sunk cost vs opportunity cost** | The money is gone whatever you choose | A valuable alternative is still open | Continuing a project because of past spending |

### Interleaved Practice Set

All places and numbers below are made up for practice. Try each one before opening the answer.

> [!question] Problem 1: The minister's good news  
> Last year, a country's debt was ₱600 billion and its nominal GDP was ₱1,000 billion. This year it ran a deficit of ₱50 billion, all borrowed, with no other changes to debt. Prices rose 5% and real GDP grew 4%.
>
> A minister says, "Debt fell compared with GDP, so we paid some of it off." Check both parts of the claim.

> [!check]- Answer & Why  
> **Debt:** 600 + 50 = ₱650 billion. It rose by 50 / 600 = **8.3%**. Nothing was paid off on net.
>
> **Nominal GDP:** 1,000 × 1.05 × 1.04 = ₱1,092 billion.
>
> **Debt compared with GDP:**
>
> - Last year: 600 / 1,000 = 60%
> - This year: 650 / 1,092 ≈ 59.5%
>
> The ratio fell by about **0.5 points**, or about 0.8%. The first part of the claim is true and the second is false.
>
> **Why:** the debt grew, but its base, GDP, grew faster. Without the price rise, GDP would be ₱1,040 billion and the ratio would have *risen* to 62.5% (taking debt as unchanged at ₱650 billion).

> [!question] Problem 2: Who raised the price?  
> Five buyers will pay at most ₱50, ₱45, ₱40, ₱35, and ₱30 for a basket of fish. Five sellers have costs of ₱20, ₱25, ₱35, ₱45, and ₱55. Each trades at most one basket, at one common price.
>
> 1. The price is ₱38. Does the market clear?
> 2. Fuel then raises every seller's cost by ₱10. In the same week, a new stall rule begins. The price becomes ₱42. A councillor says, "The rule pushed up the price." Do you agree?

> [!check]- Answer & Why  
> **1.** At ₱38, the buyers at ₱50, ₱45, and ₱40 are willing, and so are the sellers at ₱20, ₱25, and ₱35. It is 3 and 3, so **yes, it clears**.
>
> **2.** The new costs are ₱30, ₱35, ₱45, ₱55, and ₱65. At ₱42 there are 3 willing buyers and 2 willing sellers... check carefully: buyers willing to pay at least ₱42 are only ₱50 and ₱45, so there are **2 buyers** and **2 sellers**. The market clears with 2 trades.
>
> The councillor has not shown that the rule did anything. Without the rule, fuel costs would still have risen, and ₱38 would no longer clear: there would be 3 buyers but only 2 sellers, pushing the price up. Any price above ₱40 and below ₱45 clears the new market, including ₱42.
>
> **Why:** the right baseline is "higher fuel cost, no rule", not "last week". Notice too that costs rose ₱10 while the price here rose only ₱4.

> [!question] Problem 3: The half-built market  
> A city has already spent ₱200 million on a market building. None of it can be recovered. Finishing costs ₱300 million today and would bring the city one payment of ₱399.3 million in 2 years. The best other use of the ₱300 million earns 10% a year. Assume nothing else differs.
>
> A critic says, "We would spend ₱500 million to get less than that. Stop now." What should the city do?

> [!check]- Answer & Why  
> **Finish it.**
>
> $$
> \text{Present value} = \frac{399.3}{(1.10)^2} = \frac{399.3}{1.21} = 330
> $$
>
> The payment is worth ₱330 million today, and getting it costs ₱300 million today. The gain is **₱30 million** in present value.
>
> The ₱200 million is **sunk**: it is gone whether the city finishes or stops. The opportunity cost of the ₱300 million is already counted through the 10% rate.
>
> **Check the boundary:** if the other use earned 20%, the present value would be 399.3 / 1.44 ≈ ₱277 million, which is less than ₱300 million. Then stopping would be better.

> [!question] Problem 4: Debt without borrowing  
> A government owes US$100 million. The exchange rate moves from ₱50 per dollar to ₱60 per dollar. There is no new borrowing and no repayment. Over the same period, nominal GDP rises from ₱20,000 million to ₱22,000 million.
>
> Write a formula for the debt in pesos. Then find how debt compared with GDP changed, in both points and percent.

> [!check]- Answer & Why  
> Let $F$ be the debt in dollars, $E$ the pesos per dollar, and $D$ the debt in pesos:
>
> $$
> D = E \times F
> $$
>
> - Before: 50 × 100 = ₱5,000 million, and 5,000 / 20,000 = **25%**
> - After: 60 × 100 = ₱6,000 million, and 6,000 / 22,000 ≈ **27.3%**
>
> The ratio rose about **2.3 points**, which is about a **9.1% increase**.
>
> **Why:** peso debt rose 20% while GDP rose only 10%. The weaker peso increased the debt even though no new dollars were borrowed.

### Novel Transfer Challenge

> [!question] The ice plant report  
> A fishing town borrowed to build an ice plant. A year later, the mayor's report makes two claims.
>
> - **Claim A:** "Fishers' total income rose from ₱50 million to ₱66 million. The plant raised their income by 32%."
> - **Claim B:** "Our deficit fell from ₱8 million last year to ₱4 million this year, so we halved our debt problem."
>
> You also learn:
>
> - Prices rose 20% over the year.
> - In a similar town with no ice plant, fishers' nominal income rose 27.2%.
> - Town debt at the start of this year was ₱40 million, and the deficit is the only thing changing it.
> - Next year, running the plant will cost the town ₱1.5 million and is expected to add ₱2.4 million to fishers' income.
>
> Judge both claims. Then decide whether the plant should keep running, and say what could change your answer.

> [!check]- Answer & Why  
> **Claim A overstates the effect.**
>
> - Real income growth in the town: 1.32 / 1.20 = 1.10, so **10%**.
> - Real growth in the similar town: 1.272 / 1.20 = 1.06, so **6%**.
> - Estimated effect of the plant: about **4 points** of real growth.
> - In this year's pesos: without the plant, income would be about 50 × 1.272 = ₱63.6 million. The estimated effect is 66 − 63.6 = **₱2.4 million**, not ₱16 million.
>
> This holds only if the other town is a fair comparison. If the plant drew fish buyers away from that town, its income would be pushed down and the plant's effect would look too large.
>
> **Claim B confuses a flow with a stock.** Debt went from ₱40 million to **₱44 million**, a 10% rise. A smaller deficit only means debt grew more slowly. Whether the debt became *heavier* also depends on the size of the town's economy or income.
>
> **Keep running, on these numbers.** The extra benefit (₱2.4 million) is larger than the extra cost (₱1.5 million). The money already spent building the plant is sunk if it cannot be recovered.
>
> **What could change the answer:**
>
> - Another use of the ₱1.5 million is worth more than ₱2.4 million.
> - The plant could be sold or rented out, which would be an alternative given up by keeping it.
> - The expected ₱2.4 million does not arrive.
> - There are other costs, such as major repairs.
>
> **A question for the next chapter:** the fishers get the benefit while the town pays the cost. Who finally bears that cost depends on how the town raises the money.
