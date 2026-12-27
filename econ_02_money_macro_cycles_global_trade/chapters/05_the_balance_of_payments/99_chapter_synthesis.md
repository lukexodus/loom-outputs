## Chapter 5 Synthesis: The Balance of Payments

**The chapter in one line:** find out what was exchanged, how it was paid for, what it left behind, and whether payments can still be met if new money stops.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SI["Private saving, investment, government balance"] -. "same number: S - I" .- CA["Current account"]
    TR["Trade, income and transfers"] -- "add up to" --> CA
    CA -- "deficit" --> FIN["Financial account: borrow or sell assets"]
    FIN -- "new net liabilities" --> NIIP["NIIP falls"]
    VAL["Exchange rate and asset price changes"] -- "revalue existing claims" --> NIIP
    FIN --> USE["Use of funds"]
    USE -- "earnings compared with cost" --> REP["Ability to repay"]
    FIN --> TERMS["Currency, due dates, interest rate"]
    TERMS --> REP
    TERMS -- "debt falling due" --> DRAIN["Pressure on usable reserves"]
    CA -- "deficit needs foreign money" --> DRAIN
    STOP["Sudden stop: new financing halts"] --> DRAIN
    DRAIN -- "buffer exhausted" --> ADJ["Spend less abroad, find finance, or miss payments"]
    ADJ -- "import cuts raise the balance" --> TR
```

The dotted line is an accounting identity. It shows two views of one number, not which one caused the other.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure mode |
| --- | --- | --- | --- |
| **Trade balance** vs **current account** | Do exports cover imports? | What is the balance after income and transfers too? | Treating a trade deficit as the whole borrowing need |
| **Current account** vs **financial account** | What was earned and spent? | How did ownership and debts change? | Counting foreign investment as export earnings |
| **Current account deficit** vs **government deficit** | Is the whole nation investing more than it saves? | Is the government spending more than its revenue? | Assuming one always causes the other |
| **Current account** vs **NIIP** | What flowed during the year? | What is the net position on a given date? | Assuming a balanced year leaves NIIP unchanged |
| **NIIP** vs **external debt** | What are all foreign assets minus all liabilities? | What debt is owed to non-residents? | Ignoring equity, assets, or who holds them |
| **Transaction** vs **valuation effect** | Was something exchanged? | Did an existing claim change in value? | Inventing a flow to explain every NIIP change |
| **Running out of cash** vs **insolvency** | Can payment be made now? | Can obligations be met over time? | Treating a missed payment as proof of insolvency |
| **Identity** vs **causal claim** | Do the accounts add up? | What changed, and what else responded? | Reading $CA = S - I$ as proof that low saving caused a deficit |

### Interleaved Practice Set

Try each one before opening the answer. Use this chapter's sign convention and ignore the capital account and measurement errors.

> [!question] 1. The missing saver  
> In one year, Tala has exports of 80, imports of 110, net income from abroad of −10 and net transfers of +15. Investment is 60 and the government balance $(T - G)$ is −15.
>
> a) A commentator says, "Tala must obtain 30 in net foreign financing." Is that right?  
> b) Find national saving and private saving.

> [!check]- Answer & Why  
> **a) No, it is 25.** The trade balance is $80 - 110 = -30$. The current account is $-30 - 10 + 15 = -25$, so the financial account is +25.
>
> **b)** National saving is $S = I + CA = 60 - 25 = 35$. Since $S = S_p + (T - G)$, private saving is $35 - (-15) = 50$.
>
> Private saving falls short of investment by 10, and the government balance adds a further shortfall of 15. This shows where the gap sits in the accounts, but does not by itself show what caused it.

> [!question] 2. The quiet year  
> A country holds USD 20 bn of foreign assets and owes USD 50 bn to foreigners, all in dollars. During the year its current account is zero and there are no other changes to these amounts. Its currency moves from 10 to 15 crowns per dollar.
>
> What happens to NIIP, measured in crowns? Is anyone necessarily in more trouble?

> [!check]- Answer & Why  
> NIIP goes from $(20 - 50) \times 10 = -300$ bn crowns to $(20 - 50) \times 15 = -450$ bn crowns. It falls by **150 bn crowns** with no new borrowing. In dollars it stays at −30 bn.
>
> Trouble depends on who holds what. A firm that earns crowns and owes dollars now has a heavier burden. An exporter that earns dollars may be largely protected. Assets held by one party do not automatically pay another party's debts.

> [!question] 3. The reserve headline  
> A central bank reports reserves of USD 9 bn, but only USD 6 bn is usable. Monthly imports are USD 1.5 bn. Next year the current account deficit is expected to be USD 4 bn (interest included) and principal due is USD 5 bn. Normally USD 8 bn of new financing arrives. Assume any shortfall is met from reserves.
>
> a) What is usable import cover?  
> b) What happens with normal financing, and with none?  
> c) Would printing local currency solve the second case?

> [!check]- Answer & Why  
> **a)** $6 / 1.5 = 4$ months. The headline figure would wrongly suggest 6.
>
> **b)** With normal financing, reserves drain by $4 + 5 - 8 = 1$, leaving USD 5 bn usable. With none, the need is USD 9 bn against USD 6 bn, a **gap of USD 3 bn**. Something must change: less spending abroad, other financing or missed payments.
>
> **c)** No. It creates local money, not dollars.
>
> Note that principal is a financial account payment. It is not part of the current account deficit, but it still needs foreign currency.

> [!question] 4. The "improved" economy  
> Two countries each have a current account deficit of 5% of GDP. **North** receives mostly foreign equity investment that builds export capacity. **South's** government borrows short-term in foreign currency to pay salaries.
>
> A year later, lending to South stops and its deficit shrinks to 1% because imports collapse. A minister says South is now stronger than North. Assess this.

> [!check]- Answer & Why  
> The smaller deficit alone does not show strength. South may have been **forced** to spend less abroad, with shortages and lower output. Its old debts also remain.
>
> North's position looks less exposed because equity has no fixed repayment date and the investment may raise future earnings. It is not automatically safe: the projects could fail, and foreign owners will claim part of the profits.
>
> Compare the four questions: how big, paid for how, used for what, and repaid from what.

### Novel Transfer Challenge

> [!question] The island gas boom  
> An island has GDP of USD 10 bn and starts with balanced external accounts. In one year:
>
> - A foreign company makes a USD 2 bn equity investment in a gas plant, all spent on imported equipment.
> - The government takes a one-year USD 1 bn foreign loan at 8% and pays it out as salaries, which are all spent on extra imports.
>
> The government says, "Gas exports of USD 1.5 bn a year will start in three years, so repayment is no concern."
>
> a) Find the change in the current account, the financial account and NIIP, assuming no valuation changes.  
> b) Which part of the financing is more dangerous?  
> c) What is wrong with the government's claim?  
> d) When the loan falls due, usable reserves are USD 0.6 bn. Lenders refuse to renew it and other external flows are balanced. What is the gap?

> [!check]- Answer & Why  
> **a)** The current account moves to **−3 bn**, or 30% of GDP. The financial account is **+3 bn**, and NIIP falls by 3 bn.
>
> **b)** The **government loan**. It is due in one year, is in foreign currency and funds spending that creates no evident new earnings. The equity investment carries no fixed repayment, although the island could still suffer if construction stops.
>
> **c)** It has at least three problems:
>
> - **Timing:** the loan is due in one year, while exports start in three.
> - **Ownership:** export revenue is not government revenue. Some goes to costs and to the foreign owner.
> - **Uncertainty:** delays or lower gas prices could shrink the earnings.
>
> **d)** Principal plus interest is $1 + 0.08 = 1.08$ bn. The gap is $1.08 - 0.6 = 0.48$, or **USD 0.48 bn**. The island needs other financing or must cut other foreign spending, or it will miss part of the payment. A promising future project does not by itself provide dollars today.
