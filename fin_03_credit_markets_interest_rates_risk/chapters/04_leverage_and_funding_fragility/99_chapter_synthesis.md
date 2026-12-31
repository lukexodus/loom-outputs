## Chapter 4 Synthesis: Leverage and Funding Fragility

This chapter follows one question: **can the firm survive both the loss in value and the demand for cash?** Leverage sets how hard a loss hits equity. Funding decides how much time the firm has.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Shock: rates rise or prices fall"] --> R["Reprice assets, debts and hedges"]
    D["Duration gap"] --> R
    R --> E["Economic equity falls"]
    R -.->|"may not show at once"| B["Book equity can look unchanged"]
    E --> L["Leverage rises"]
    L --> W["Doubt about solvency"]
    W --> F["Flighty funding leaves"]
    W --> H["Lenders raise haircuts"]
    R --> H
    F --> C["Cash demand"]
    H --> C
    C --> Q{"Liquid buffer large enough?"}
    Q -->|"Yes"| T["Firm can wait"]
    Q -->|"No"| X["Forced sales"]
    L -->|"must restore leverage limit"| X
    X --> K["Sale discount and price impact"]
    K -->|"next round"| E
    K --> O["Other holders of the same asset lose"]
    O --> X
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** asset loss $f$ vs **B:** equity loss $L \times f$ | How much did assets fall? | How much of the owners' cushion is gone? | A "small" 4% fall at $L = 20$ is read as mild, though it removes 80% of equity. |
| **A:** book equity vs **B:** economic equity | What do the accounts report? | What is left at today's values? | Hidden losses are missed. |
| **A:** solvency vs **B:** liquidity | Do assets exceed debts? | Can cash due in this window be paid? | Positive equity is taken to mean withdrawals are harmless. |
| **A:** actual leverage $A/E$ vs **B:** maximum leverage $1/h$ | How stretched is the firm now? | How stretched will the lender allow it to be? | A sale is calculated when the firm still has spare room, or missed when it has none. |
| **A:** $S = (L-1) \times \text{loss}$ vs **B:** sell fraction $1 - h_{old}/h_{new}$ | Prices fell and the leverage limit is unchanged. | The haircut rose, you started at the limit and equity is unchanged. | The wrong trigger gives the wrong sale. If both happen, apply them in steps. |
| **A:** sticky vs **B:** flighty funding | Is there a reason to stay? | Is there a reason and a means to leave quickly? | A calm history is mistaken for protection, and $D_L$ is overstated. |
| **A:** hedge vs **B:** liquid buffer | Will values move together? | Can I pay a cash call today? | A value-matched firm is still forced to sell. |

### Interleaved Practice Set

All amounts are in millions of dollars. For each problem, decide which tool applies before calculating. Duration answers are first-order estimates.

> [!question] Problem 1: The calm-looking bank  
> A bank has assets of 100 (modified duration 4), deposits of 92 (assumed duration 1) and equity of 8. Assets are carried at amortized cost. Book and market values start out equal. Rates rise by 2 percentage points.
>
> 1. What are economic equity and economic leverage now?
> 2. What does book equity show, if nothing is sold or written down?
> 3. What changes if all depositors can leave today, so deposit duration is really 0?

> [!check]- Answer & Why
>
> 1. $\Delta A = -4 \times 100 \times 0.02 = -8$ and $\Delta L = -1 \times 92 \times 0.02 = -1.84$. So $\Delta E = -6.16$ and economic equity is **1.84**. Assets are worth 92, so leverage is $92 / 1.84 = $ **50**. A further 2% asset loss, with debts fixed, would wipe it out.
> 2. Book equity still shows **8**.
> 3. $\Delta L = 0$, so $\Delta E = -8$ and economic equity is **zero**.
>
> **Why:** the same assets and the same rate move give different answers because of one assumption about how long money stays.

> [!question] Problem 2: Two blows to a repo borrower  
> A fund holds 100 of bonds, financed with 96 of repo and 4 of equity. The haircut is 4%, so it is at its maximum.
>
> 1. Bond prices fall 1%. How much must it sell?
> 2. The lender then raises the haircut to 6%. How much more must it sell?
>
> Assume sales happen at market value and no new equity arrives.

> [!check]- Answer & Why
>
> 1. Loss is 1 and equity is 3. With $L = 25$, the sale is $S = (25-1) \times 1 = $ **24**. Holdings fall from 99 to 75.
> 2. Maximum holdings are $3 / 0.06 = 50$, so it sells **25** more. The shortcut agrees: $75 \times (1 - 4/6) = 25$.
>
> **Why:** total sales are 49, about half the original position, after a 1% price fall. The price loss and the haircut rise are separate triggers, and each needs its own step.

> [!question] Problem 3: Same run, two sale prices  
> A lender has 10 of cash and 90 of loans. It is funded by 50 of insured deposits, 42 of uninsured deposits from a few connected firms, and 8 of equity. In one week, 60% of the uninsured money and 2% of the insured money leaves. Loans are carried at 90 and must be sold to cover any shortfall.
>
> Is it solvent afterwards if the sale discount is 10%? If it is 40%?

> [!check]- Answer & Why  
> Cash demand is $25.2 + 1 = 26.2$. The shortfall is $26.2 - 10 = 16.2$.
>
| Discount | Loans given up (book value) | Sale loss | Equity after |
| --- | --- | --- | --- |
| 10% | $16.2 / 0.9 = 18$ | 1.8 | **6.2** (solvent) |
| 40% | $16.2 / 0.6 = 27$ | 10.8 | **−2.8** (insolvent) |
>
> **Why:** the withdrawal is identical in both cases. The price available under pressure decides whether a cash problem becomes a solvency problem. Dividing by $(1 - \text{discount})$ matters because you must raise 16.2 in *cash*.

> [!question] Problem 4: Crowded trade  
> Three identical funds each hold 100 of the same bond with 10 of equity, and each keeps leverage at 10. The price falls 1%. Each 1 of total sales pushes the price down a further 0.02%.
>
> 1. How large is the next price fall?
> 2. How much does each fund sell in the second round?

> [!check]- Answer & Why
>
> 1. Each loses 1 and sells $9 \times 1 = 9$. Total sales are 27, so the next fall is $27 \times 0.02\% = $ **0.54%**.
> 2. Each now holds 90 with equity of 9. The loss is $90 \times 0.54\% = 0.486$, so each sells $9 \times 0.486 \approx $ **4.37**.
>
> **Why:** a fund looking only at its own 9 of sales would expect a fall of 0.18%. The actual fall is three times as large because all three sell together.

### Novel Transfer Challenge

> [!question] The "fully hedged" pension scheme  
> A pension scheme has these items (millions of dollars):
>
| Assets |  | Obligations |  |
| --- | --- | --- | --- |
| Long government bonds (duration 20) | 60 | Promised pensions, present value (duration 15) | 80 |
| Property | 73 | Repo loan (duration about 0) | 45 |
| Cash | 2 | **Surplus (equity)** | **10** |
>
> The repo uses 50 of the bonds as collateral at a 10% haircut. The other 10 of bonds are free. The trustees say: "Our interest rate risk is hedged, so we are safe."
>
> Rates rise 1 point. The lender also raises the haircut to 20%. Cash or collateral is due tomorrow, and property takes months to sell. Assume property value is unchanged, durations stay the same and bonds sell at the new market price.
>
> 1. Did the hedge protect the surplus?
> 2. After posting all free bonds and using all cash, how large is the remaining shortfall?
> 3. How many bonds must be sold to meet the lender's terms?
> 4. After the sale, what happens if rates fall back by 1 point?
> 5. What if many schemes hold the same position?

> [!check]- Answer & Why  
> **1. Yes, for value.** Bonds fall by $20 \times 60 \times 0.01 = 12$. Pensions fall by $15 \times 80 \times 0.01 = 12$. The surplus stays at **10**.
>
> **2. Cash call.** The bonds are now worth 48. With all of them posted, the maximum loan is $48 \times 0.8 = 38.4$. The loan is 45, so 6.6 must be found. Cash covers 2, leaving **4.6**.
>
> **3. Sell 23 of bonds.** Each 1 sold repays 1 of loan but also removes 0.8 of borrowing capacity, so it closes only 0.2 of the gap. The sale is $4.6 / 0.2 = 23$. This leaves 25 of bonds supporting a loan of 20.
>
> **4. The hedge is broken.** The surplus is still 10 right after the sale ($25 + 73 - 68 - 20$). But $D_A A = 20 \times 25 = 500$, while $D_L L = 15 \times 68 = 1{,}020$. The gap is now negative. If rates fall 1 point, bonds gain 5 and pensions rise 10.2, so the surplus drops to about **4.8**.
>
> **5. A spiral.** Heavy selling lowers bond prices, which means rates rise further. That reduces collateral values again and can trigger another round of cash calls.
>
> **Why it matters:** the trustees were right about value and wrong about cash. Meeting the cash call removed much of the hedge. A sound verdict is: *solvent today, but exposed to a liquidity squeeze that can damage solvency later.* The fix to examine is a larger buffer of cash or unpledged bonds, or less repo borrowing, sized for a rate rise and a haircut rise together.

**One line to carry forward:** check value, then cash, then what the forced response does to value again.
