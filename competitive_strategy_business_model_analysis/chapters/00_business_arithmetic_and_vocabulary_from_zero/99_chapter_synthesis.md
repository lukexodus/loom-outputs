## Chapter 0 Synthesis: Business Arithmetic and Vocabulary from Zero

The chapter follows one chain of questions. What limits the price? How much do you sell, and what do you keep? Do customers stay? Is the profit enough for the money tied up?

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    WTP["Buyer WTP: upper limit"] --> P["Price"]
    WTS["Supplier and worker WTS: lower limit"] --> P
    RIV["Substitutes, commodity pressure"] --> P
    RIV --> Q["Quantity sold"]
    COMP["Complement prices"] --> Q
    P --> Q
    BM["Chain position, channel, revenue model"] --> REC["Money received per sale"]
    P --> REC
    REC --> REV["Revenue"]
    Q --> REV
    REC --> CM["Contribution per sale: received minus variable cost"]
    VC["Variable cost"] --> CM
    CM --> PR["Profit"]
    Q --> PR
    FC["Fixed cost"] --> PR
    PR --> MAR["Margin: profit / revenue"]
    REV --> MAR
    Q --> SH["Market share"]
    MKT["Whole market sales"] --> SH
    CH["Churn"] --> LIFE["Customer lifetime"]
    LIFE --> LTV["Lifetime value"]
    CM --> LTV
    LTV --> CHECK["Is LTV above CAC?"]
    CAC["Cost to win a customer"] --> CHECK
    CAC --> PR
    PR --> ROC["Return on capital"]
    CAP["Invested capital"] --> ROC
    ROC --> BAR["Compare with cost of capital"]
    RISK["Risk and next-best use"] --> BAR
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode |
| --- | --- | --- | --- |
| **Profit margin** vs **contribution per sale** | "How much of all revenue was left after all costs?" | "What does one more sale add?" | Using margin to predict the gain from an extra sale |
| **Profit** vs **return on capital** | "Was money left over?" | "Was it enough for the money tied up?" | Calling a large profit good without seeing the investment |
| **Share by money** vs **share by units** | "What part of the spending do we get?" | "What part of the items sold are ours?" | Comparing one firm's money share with another's unit share |
| **Price** vs **WTP** | "What is the buyer charged?" | "What is the most the buyer would pay?" | Treating price as the buyer's full value |
| **Substitute** vs **complement** | "What could replace us?" | "What is used together with us?" | Getting the direction of a price change backwards |
| **Break-even quantity** vs **months to recover CAC** | "How many sales cover the business's fixed cost?" | "How long until one customer repays the cost of winning them?" | Treating one good customer as proof the company profits |
| **LTV > CAC** vs **company profit** | "Is winning this kind of customer worthwhile?" | "Does the whole business cover all its costs?" | Forgetting fixed costs |
| **Channel** vs **revenue model** | "By what route does it reach the user?" | "Who pays, for what, and when?" | Assuming selling direct means selling by subscription |
| **Platform spending** vs **platform revenue** | "How much do customers spend through it?" | "How much does the platform keep?" | Counting other people's money as the platform's |

### Interleaved Practice Set

> [!question] 1. The busier juice stall  
> A stall sells 500 cups a month at $5. Each cup costs $2 in variable cost, and fixed costs are $900 a month. A nearby shop starts selling cheap iced tea, so the owner cuts the price to $4 and sells 700 cups. All juice and tea sold nearby rises from 2,000 to 2,200 cups.
>
> What improved, what got worse, and how many cups at $4 would restore the old profit?

> [!check]- Answer & Why
>
|  | Before | After |
| --- | --- | --- |
| Revenue | $2,500 | $2,800 |
| Profit | $600 | $500 |
| Margin | 24% | about 17.9% |
| Share of cups | 25% | about 31.8% |
>
> Revenue and share rose, while profit and margin fell. Contribution dropped from $3 to $2 a cup.
>
> To earn $600 again: (900 + 600) ÷ 2 = **750 cups**. This assumes fixed costs do not jump at that volume.
>
> The result does not prove the cut was wrong. Keeping the price at $5 might have sold far fewer than 500 cups once the substitute arrived.

> [!question] 2. Which route for the candles?  
> A candle maker can choose only one route.
>
|  | Direct online | Through shops |
| --- | --- | --- |
| Price the maker receives | $20 | $10 |
| Variable cost per candle | $12 (making, shipping, payment fees) | $8 (making) |
| Candles per month | 500 | 1,500 |
| Fixed cost per month | $2,000 | $500 |
| Invested capital | $40,000 | $250,000 |
>
> The cost of capital is estimated at 15% a year for both. Which route brings more revenue, more profit, and a good enough return?

> [!check]- Answer & Why
>
|  | Direct | Shops |
| --- | --- | --- |
| Monthly revenue | $10,000 | $15,000 |
| Monthly profit | $2,000 | $2,500 |
| Yearly profit | $24,000 | $30,000 |
| Return on capital | 60% | 12% |
>
> Shops win on revenue and profit but fall below the 15% bar. Direct clears it by a wide margin, so it is the better choice on these numbers.
>
> The bar is an estimate, and 12% is not very far below it. The stronger finding is the large gap between the two routes.

> [!question] 3. The meal box and the rival's deal  
> A meal box costs $30 a month, with $18 in variable cost. Monthly churn is 10%. The firm spent $6,000 to win 100 new customers.
>
> A rival then launches a similar box. Churn rises to 20%, and winning a customer now costs $75. Is winning customers still worthwhile?

> [!check]- Answer & Why
>
|  | Before | After |
| --- | --- | --- |
| Contribution per month | $12 | $12 |
| Lifetime | 10 months | 5 months |
| LTV | $120 | $60 |
| CAC | $60 | $75 |
| Months to recover CAC | 5 | 6.25 |
>
> Before, LTV was above CAC. After, each new customer loses $15 on average, before counting any fixed cost.
>
> The substitute hurt twice: customers left sooner and cost more to win. This uses the steady-pool shortcut, so it assumes the new churn rate has settled.

> [!question] 4. The tutoring app  
> A parent's WTP for a lesson booked through an app is $30. The tutor's WTS is $18. The price is $25, and the app keeps 20%.
>
> Without the app, the parent loses easy scheduling and refunds, so their WTP is $28. The tutor's WTS stays $18.
>
> The app has $1 of variable cost per lesson, $4,000 of monthly fixed cost, and 1,500 lessons a month.
>
> (a) Who gets what surplus? (b) Why might the two sides go direct? (c) What happens to the app's profit if 40% of lessons leave?

> [!check]- Answer & Why  
> **(a)** The app keeps $5 and the tutor receives $20. Surplus is $5 for the parent, $2 for the tutor and $5 for the app, a total of $12. The app's variable cost is not subtracted from its $5 here.
>
> **(b)** The app adds $2 of value to the parent but takes $5. At a direct price of $22, the parent gains $6 instead of $5, and the tutor gains $4 instead of $2. Both are better off.
>
> **(c)** The app's revenue is $5 a lesson, not $25, and its contribution is $4.
>
> - At 1,500 lessons: 4 × 1,500 − 4,000 = **$2,000 profit**
> - At 900 lessons: 4 × 900 − 4,000 = **$400 loss**
>
> A 40% fall in lessons turns a profit into a loss because the fixed cost stays.

### Novel Transfer Challenge

> [!question] Battery swaps for delivery riders  
> A company lets electric-bike delivery riders swap empty batteries for full ones.
>
> **Today**
>
> - 300 riders pay $40 a month each.
> - Variable cost is $15 per rider per month.
> - One station has $5,000 of monthly fixed cost and can serve up to 400 riders.
> - Invested capital is $120,000.
> - Monthly churn is 5%, and CAC is $100.
> - The cost of capital is estimated at 18% a year.
>
> **The founder's plan:** cut the price to $32, reach 600 riders and open a second station. Fixed cost becomes $10,000 a month and invested capital $240,000. Churn and CAC stay the same. "Our share will double, and every rider is worth far more than they cost to win!"
>
> Fixed costs include the usual spending to replace riders who leave. Ignore the one-time cost of winning the extra 300 riders.
>
> 1. Is the business good enough today?
> 2. Is the founder right about the plan?
> 3. What should worry you if home fast chargers become much cheaper?

> [!check]- Answer & Why  
> **1. Today**
>
> - Profit: 25 × 300 − 5,000 = $2,500 a month, or $30,000 a year
> - Return: 30,000 ÷ 120,000 = **25%**, above the 18% bar
> - LTV: 25 × 20 months = $500, well above the $100 CAC
>
> **2. The plan**
>
> - Contribution falls to $17.
> - LTV is 17 × 20 = $340, still above CAC.
> - Profit: 17 × 600 − 10,000 = $200 a month, or $2,400 a year
> - Return: 2,400 ÷ 240,000 = **1%**, far below the bar
> - Break-even: 10,000 ÷ 17, rounded up to **589 riders**, only 11 below the target
>
> The founder is right that LTV exceeds CAC, but that does not make the plan good. The price cut applies to all riders, including the 300 who already paid $40. The second station adds fixed cost and capital. Ignoring the cost of winning 300 extra riders (about $30,000) also flatters the plan.
>
> Even if market share doubles, that says nothing by itself about return. It depends on what the whole market sells, too.
>
> **3. Cheaper home chargers**  
> They are a **substitute**, even though they look nothing like a swap station. They could lower riders' WTP for swaps, raise churn and force the price down. Each of these weakens contribution or lifetime, while station costs remain.
>
> Before expanding, ask what riders would pay, how many would switch, and whether money already spent on stations could be recovered.
