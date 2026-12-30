## Chapter 5 Synthesis: Debt Crises and Debt Dynamics

**The chapter in one line:** find out *where the debt ratio is heading*, then whether the government *can get the cash on time*.

The main equation, with all values written as shares of GDP:

$$
d_t = \frac{1+r}{1+g}\,d_{t-1} - pb_t + j_t
$$

- $d$ is the debt ratio (debt ÷ GDP).
- $r$ is the average interest rate and $g$ is GDP growth, **both nominal or both real**.
- $pb$ is the primary balance, which is the budget balance before interest. A surplus is positive and a deficit is negative.
- $j$ is a debt jump outside the ordinary budget forecast, such as a called guarantee or a currency move.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Average interest rate r"] --> D["Debt ratio path"]
    G["Growth g"] --> D
    PB["Primary balance pb"] --> D
    J["Jumps j: guarantees, currency moves"] --> D

    E["Residents and firms leave"] --> B["Tax base shrinks"]
    B --> G
    B --> PB

    D --> F["Lender doubt"]
    F --> Y["Higher market yield"]
    Y -->|"as debt rolls over"| R

    M["Debt due soon"] --> N["Rollover need"]
    R --> N
    PB --> N
    C["Spare cash"] --> N

    N --> T{"Can it be financed?"}
    F --> T
    K["Currency of debt and creditor base"] --> F
    K --> T

    T -->|"yes"| O["Payments made, time gained"]
    T -->|"no"| X["Rescue, missed payment or default"]
```

Read it as two connected questions. The top half asks **where debt is heading**. The bottom half asks **whether today's bills can be paid**.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Liquidity** vs **solvency** | Can it pay what is due now? | Can future surpluses cover what it owes? | Calling a government safe because it is solvent on paper, while it lacks cash today |
| **Debt amount** vs **debt ratio** | How much money is owed? | How heavy is that debt compared with the economy? | "Debt rose, so the burden rose" |
| **Primary balance** vs **overall balance** | Does the budget cover non-interest spending? | Does it cover everything, interest included? | Using the overall balance in the equation and counting interest twice |
| **Market yield** vs **average rate** | What does new borrowing cost today? | What is the whole debt stock costing? | Applying today's yield to all the old fixed-rate debt at once |
| **Own-currency** vs **foreign-currency debt** | Can the home monetary system create the money owed? | Must the money be earned or borrowed from elsewhere? | Thinking own-currency debt is completely safe |
| **Deficit** vs **contingent liability** | What does the ordinary budget add to debt? | What bill could arrive if an event happens? | Ignoring guarantees until they are called |
| **Fear-driven spiral** vs **real inability to pay** | Would the government cope at normal interest rates? | Does it fail even at normal interest rates? | Calling every yield spike "panic" |
| **Falling ratio** vs **financeable year** | Where is the burden heading? | Is there enough cash for this year's payments? | Treating a good long-run path as protection from a cash gap |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The overnight jump  
> A country has debt of 60% of GDP. Half is owed in foreign money. The interest rate and growth rate are both 5% nominal, and the primary balance is zero.
>
> The price of foreign money, measured in local money, suddenly rises by 25%. Local-money GDP is unchanged at that moment.
>
> What is the new debt ratio? Did a deficit cause the change? What happens to the ratio next year if nothing else changes?

> [!check]- Answer & Why
>
> - The foreign-money debt rises from 30% to 30 × 1.25 = **37.5%** of GDP.
> - Total debt becomes 30 + 37.5 = **67.5%**.
> - **No deficit caused it.** This is a jump, $j = +7.5$ points.
> - Next year the ratio **stays at 67.5%**, because $r = g$ and $pb = 0$.
>
> **Why it matters:** a stable ratio does not undo an earlier jump. The government is now carrying a heavier burden, and its foreign-money payments are larger in local money.

> [!question] Problem 2: "We have a surplus, and we can raise taxes"  
> A city has 120 of debt due and 30 of interest this year. It expects a primary surplus of 20 and has 40 in spare cash. Lenders will provide only 50.
>
> To close the gap, the mayor wants to raise a tax rate from 10% to 12%. The tax base is now 2,000. With the higher rate, people and firms are expected to leave, and the base would fall to 1,600 this year.
>
> What is the cash gap before the tax change? Does the change help?

> [!check]- Answer & Why  
> **Before the change**
>
> - Rollover need = 120 + 30 − 20 − 40 = **90**.
> - Cash gap = 90 − 50 = **40**.
>
> **After the change**
>
> - Old revenue = 10% × 2,000 = 200.
> - New revenue = 12% × 1,600 = **192**.
> - The surplus falls from 20 to 12, so the need rises to 98 and the gap to **48**.
>
> **Why it matters:** a surplus did not remove the cash problem, and a higher rate did not bring more money. These figures show a liquidity problem. They are not enough to judge solvency, which depends on future surpluses.

> [!question] Problem 3: The promise comes due  
> A government has debt of 40% of GDP. Both $r$ and $g$ are 3%, and $pb = 0$. A bank guarantee is then called, adding debt worth 30% of GDP.
>
> Lenders now charge 7% on new borrowing. One quarter of the debt is refinanced each year.
>
> Find the debt-stabilising primary balance, $pb^*$, (a) when the average rate reflects the first quarter refinanced, and (b) when all the debt has been refinanced at 7%. Hold debt at 70% and growth at 3% for this comparison.

> [!check]- Answer & Why  
> Debt jumps from 40% to **70%**.
>
> **(a) First round**
>
> - Average $r$ = (0.75 × 3%) + (0.25 × 7%) = **4%**.
> - $pb^* = \frac{0.04-0.03}{1.03} \times 70 \approx$ **0.7% of GDP**.
>
> **(b) After full refinancing**
>
> - $pb^* = \frac{0.07-0.03}{1.03} \times 70 \approx$ **2.7% of GDP**.
>
> **Why it matters:** the guarantee raises the debt at once, while higher rates reach the budget gradually. Longer maturity buys time, but the required surplus keeps rising if the 7% rate lasts.

> [!question] Problem 4: The reassuring speech  
> A finance minister says: "Interest is 10% and real growth is only 3%, so debt is exploding. Still, any primary surplus will bring the ratio down."
>
> Debt is 80% of GDP, the 10% interest rate is nominal, inflation is 6% and the primary surplus is 0.5% of GDP. Check both claims for one year.

> [!check]- Answer & Why  
> First put growth on a nominal basis: $g = 1.03 \times 1.06 - 1 \approx$ **9.18%**.
>
> $$
> d_t = \frac{1.10}{1.0918} \times 80 - 0.5 \approx 80.1
> $$
>
> - **"Exploding" is overstated.** The ratio rises only from 80% to about 80.1% this year. Comparing 10% with 3% mixes nominal and real values.
> - **"Any surplus will bring it down" is false.** The surplus of 0.5% is smaller than the roughly 0.6% needed to hold the ratio steady.

### Novel Transfer Challenge

> [!question] The storm and the port  
> An island government uses another country's currency and cannot create it.
>
> **Today:** GDP is 1,000 and debt is 500. The government has also guaranteed 150 of a port company's debt.
>
> **Then a major storm hits.** Over the next year:
>
> - GDP falls 10%, and many workers move away.
> - Interest on the government's debt is 20.
> - The government runs a primary deficit of 30.
> - The port company fails, and the government takes on its 150 of debt. None of it is due this year.
> - The government must repay 100 of its own debt. It has 30 in spare cash.
> - Lenders will provide only 60, at 9%.
>
> 1. What is the debt ratio at the end of the year? How much of the rise comes from each cause?
> 2. Is there a cash gap?
> 3. If the average rate eventually reaches 9% and growth recovers to only 2% (both nominal), what primary balance would hold the new ratio steady?
> 4. Give a short verdict. Would a large tax rise solve the problem?

> [!check]- Answer & Why  
> **1. Debt ratio**
>
> Debt = 500 + 20 + 30 + 150 = **700**. GDP = **900**. The ratio rises from 50% to about **77.8%**.
>
| Cause | Change in ratio (percentage points) |
| --- | --- |
| Interest and the fall in GDP | +7.8 |
| Primary deficit (30 ÷ 900) | +3.3 |
| Port guarantee (150 ÷ 900) | +16.7 |
| **Total** | **+27.8** |
>
> **2. Cash gap**
>
> Rollover need = 100 + 20 − (−30) − 30 = **120**. Lenders provide 60, so the gap is **60**.
>
> **3. Stabilising balance**
>
> $$
> pb^* = \frac{0.09-0.02}{1.02} \times 77.8 \approx 5.3\%\text{ of GDP}
> $$
>
> The current balance is −30 ÷ 900 ≈ −3.3%. Closing the gap would take an improvement of about **8.6 percentage points of GDP**.
>
> **4. Verdict**
>
> - **Immediate risk:** the government cannot make all its planned payments without more money, spending cuts, new revenue or changed debt terms. It cannot create the currency it owes.
> - **Longer-run risk:** under the stress assumptions, the ratio keeps rising unless the budget improves sharply, growth is stronger or borrowing costs fall.
> - **Tax rise:** it might help, but it cannot be assumed to work. Higher rates could push more people to leave and shrink the base further.
> - **What could change the verdict:** aid, a rescue loan on easier terms, longer repayment dates or a strong recovery.
> - **Warning signs to watch:** emigration, tax receipts, new borrowing rates, cash on hand, upcoming repayment dates and other guarantees.
>
> This result depends on the assumed figures. It shows serious stress, but does not by itself prove that default will happen.

**Final recall:** *How much, in what money, to whom, by when, and what could make it jump?*
