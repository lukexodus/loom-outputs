## Chapter 4 Synthesis: Central-Bank Decisions and Transmission

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Mandate: goals set by law"] --> D["Decision: Shock, Stance, Channels, Trade-off, Flip"]
    S["Demand or supply shock"] --> PI["Inflation"]
    S --> Y["Output and jobs"]
    PI --> D
    Y --> D

    D --> W["Window rates move the corridor"]
    D --> O["Open market operations change reserves"]
    W --> ON["Overnight interbank rate"]
    O --> ON

    ON --> RR["Real rate compared with neutral"]
    E["Expected inflation"] --> RR
    D --> E

    RR --> B["Borrowing-cost channel"]
    RR --> A["Asset-price channel"]
    RR --> C["Bank-credit channel"]

    D --> Q["QE or QT"]
    Q --> A

    B --> AD["Demand"]
    A --> AD
    C --> AD
    E --> AD

    AD -->|"with long lags"| Y
    Y --> PI
    E --> WP["Wage and price setting"]
    WP --> PI
    PI --> E
```

**The chapter in one line:** a decision moves financial conditions, conditions move demand after a delay, and expectations affect both how tight policy is and how costly disinflation becomes.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Nominal rate vs real rate** | Stating what was announced or what a contract charges | Judging pressure on demand | Calling an unchanged nominal rate "unchanged policy" |
| **Stance (level) vs move (change)** | Comparing the real rate with neutral | Comparing policy now with before | Assuming every cut is stimulative |
| **Window rates vs open market operations** | Moving the corridor's bounds | Changing reserve quantity and pressure within the corridor | Expecting reserve changes to matter equally in every setup |
| **Policy rate change vs QE/QT** | Changing the overnight rate | Changing the central bank's asset holdings, with QE used mainly near the lower bound | Treating QE as a cash gift |
| **QE vs other balance-sheet growth** | Purchases aim to lower yields and support demand | Purchases serve another purpose, such as keeping reserves ample | Reading every balance-sheet rise as stimulus |
| **Disinflation vs deflation** | Inflation is falling but stays positive | The general price level is falling | Expecting prices to return to old levels |
| **Demand shock vs supply shock** | Inflation and output usually move the same way | They usually move in opposite ways | Assuming one rate move can fix both problems |
| **Asset-price vs bank-credit channel** | Borrowers' or owners' wealth and collateral change | Banks' willingness to lend changes | Missing that falling asset prices can feed tighter lending |
| **Expectations channel vs promise** | Guidance changes what people believe and do now | A commitment truly binds future action | Treating forward guidance as guaranteed |

### Interleaved Practice Set

All numbers below are invented for practice.

> [!question] Problem 1: The meeting where "nothing happened"  
> A central bank holds its policy rate at 6.5%. Since the last meeting, expected inflation has fallen from 5% to 3%. The neutral real rate is estimated at 1% to 2.5%.
>
> Did the stance change? Name two ways demand could be affected, and say why next month's data cannot settle whether holding was right.

> [!check]- Answer & Why  
> **Stance:** using $r \approx i - \pi^e$, the real rate rose from about 1.5% to about 3.5%.
>
> - Before, 1.5% was inside the neutral range, so the verdict was uncertain.
> - After, 3.5% is above the whole range, so policy is restrictive.
> - Policy tightened although the announced rate did not move.
>
> **Channels:** borrowing is more expensive and saving more rewarding in purchasing-power terms. [Inference] Higher real rates can also lower asset prices, weakening collateral and lending.
>
> **Timing:** effects on spending, jobs and prices arrive with a lag, so next month's data mostly reflect earlier conditions.

> [!question] Problem 2: A cut that still restrains  
> The deposit floor is 4%, the lending ceiling 6% and the overnight rate 5.2%. The central bank lowers both window rates by 1 percentage point. Expected inflation stays at 2% and neutral is about 1%.
>
> A commentator says: "The bank is now printing money to stimulate the economy." Evaluate this. Also, which fixed-payment bond would usually rise more in price if its yield fell by the same amount: a 2-year or a 10-year bond?

> [!check]- Answer & Why
>
> - **Overnight rate:** [Inference] if it keeps the same position in the corridor, it falls to about 4.2%. No change in banknotes is needed.
> - **Real rate:** it falls from about 3.2% to about 2.2%.
> - **Verdict:** policy **loosened** but remains **restrictive**, because 2.2% is above neutral. The commentator confuses the move with the stance.
> - **Bonds:** the 10-year bond usually rises more, because its payments are further away.
>
> In real markets, a cut that was already expected may move bond prices little on the day.

> [!question] Problem 3: Energy prices jump  
> Energy costs surge. Inflation rises from 3% to 7% and output weakens. The policy rate is 4%, expected inflation has risen from 3% to 5%, and neutral is 1%. An official says, "The shock is temporary, so holding is the neutral choice."
>
> Test the claim and give the trade-off.

> [!check]- Answer & Why  
> **Shock:** mainly supply, because inflation rose while output weakened.
>
> **Stance:** the real rate fell from about 1% to about $-1\%$. Holding now **stimulates** demand, so it is not neutral.
>
> **Test of "temporary":** check whether price rises are spreading to wages, other prices and expectations. Expectations have already risen.
>
> **Trade-off:** a policy rate near 6% would restore a roughly neutral real rate, and a higher one would restrain demand. [Inference] Raising it limits persistent inflation at the cost of more lost output and jobs. Volcker's disinflation shows that this cost can be large, but not what it will be here.
>
> **Flip:** holding becomes easier to defend if expected inflation returns to about 3% and wage growth stays contained.
>
> The size and speed of any increase remain a judgment call.

> [!question] Problem 4: At the floor  
> The policy rate is at its effective lower bound of 0.25% and demand is weak. The central bank buys 100 billion pesos of government bonds: 60 billion from pension funds and 40 billion from banks for the banks' own holdings.
>
> What happens directly to reserves and deposits? Will lending rise by a fixed multiple? What if expected inflation then falls from 0.5% to $-1\%$?

> [!check]- Answer & Why
>
> - **Reserves:** up 100 billion.
> - **Deposits:** up 60 billion directly, from the non-bank sales only.
> - **Lending:** there is no fixed multiple. It depends on borrowers' demand and banks' willingness to lend. The sellers swapped bonds for money-like assets, so this was not a gift.
> - **Intended channel:** bond prices up, yields down, and spending **may** rise.
> - **Real rate:** it rises from about $-0.25\%$ to about $1.25\%$. Falling expectations tighten policy, working against QE, and the policy rate has little or no room to offset this.

### Novel Transfer Challenge

> [!question] The island with two policies at once  
> The fictional Republic of Talim has 22% inflation and 20% expected inflation. Its neutral real rate is estimated at 2% to 4%.
>
> The central bank raises its announced policy rate from 18% to 24%, with a corridor of 22% to 26%. The same week, it starts large government bond purchases to help fund the budget. The extra reserves push the overnight rate to 22%.
>
> Few households borrow from banks, and most existing mortgages have fixed rates.
>
> Assess the package using Shock, Stance, Channels, Trade-off and Flip.

> [!check]- Answer & Why  
> **Shock:** the source of inflation is not given. Output, spending, wage and cost data are needed to separate demand from supply.
>
> **Stance:** rates are high, so use the division formula:
>
> $$
> r = \frac{1+i}{1+\pi^e} - 1
> $$
>
| Rate used | Real rate | Against neutral of 2% to 4% |
| --- | --- | --- |
| Old 18% | about $-1.7\%$ | Stimulative |
| Announced 24% | about $3.3\%$ | Unclear, inside the range |
| Actual overnight 22% | about $1.7\%$ | Mildly stimulative, just below the range |
>
> Policy tightened compared with 18%, but much less than announced. The overnight rate that markets face matters more here than the headline.
>
> **Why the purchases conflict:** they add reserves and pull the overnight rate toward the floor. Their purpose is budget funding, not QE to support demand at a lower bound, but they can still loosen conditions.
>
> **Channels:** [Inference] the borrowing-cost effect on households is likely weak or slow, because few borrow and many mortgages are fixed. Saving, asset prices, business credit and expectations can still transmit. Expectations are at risk if people conclude that budget needs come before inflation control.
>
> **Trade-off:** bringing the overnight rate clearly above neutral would restrain inflation more, but raises the likely output cost and the government's borrowing cost. [Inference] Credible, consistent action could reduce that cost if expectations fall faster.
>
> **Flip:** if expected inflation fell to 14% with the overnight rate still 22%, the real rate would be about 7%. The case would then shift from tightening further toward considering cuts.
>
> **Defensible call:** stop or offset the purchases' effect on reserves and keep the overnight rate at or above 24%. With expectations at 20%, exceeding the top of the neutral range takes a rate above about 24.8%. How far above depends on the data and on the output loss the mandate allows policymakers to accept.
