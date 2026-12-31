## Chapter 7 Synthesis: Non-Recourse Project Finance

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["SPV holds one project"] --> B["Non-recourse or limited-recourse debt"]
    B --> C["Lenders depend mainly on project cash"]
    C --> D["Contract web: revenue, construction, operating"]
    D --> E["Risk left inside = loss minus actual recovery"]
    D --> F["CFADS forecast"]
    E --> F
    F --> G["Sizing: target DSCR, loan rate, tenor, cap"]
    G --> H["Sculpted debt service"]
    H --> I["Cash waterfall each period"]
    F --> I
    I --> J["Costs and tax, senior debt, reserve, lock-up test, owners"]
    F --> K["Coverage tests: DSCR by year, LLCR over loan life"]
    H --> K
    G --> L["Leverage raises equity IRR and owners' risk"]
    J --> L
    H --> M["Balloon or replacement loan: refinancing gain or risk"]
    K -->|"trigger breached"| N["Lock-up or covenant default"]
    N --> O["Reserve drains if cash stays short"]
    O --> P["Payment default"]
    N --> Q["Step-in or restructuring"]
    P --> Q
    Q --> R["Loss: owner's cushion first, then lenders"]
    B --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | Failure if confused |
| --- | --- | --- |
| **Non-recourse** vs **limited recourse** | Non-recourse reaches only the SPV and pledged collateral. Limited recourse adds named routes to the sponsor. | Assuming the parent will cover everything, or missing a guarantee it did give. |
| **Contract penalty** vs **actual recovery** | A penalty is limited by its rate, its cap and the payer's ability to pay. | Calling a risk "transferred" while much of it stays in the SPV. |
| **Profit** vs **CFADS** | Profit is an accounting result. CFADS is the cash available to pay interest and principal. | Sizing or testing debt on money that is not there. |
| **DSCR** vs **LLCR** | DSCR tests one period. LLCR compares the value of loan-life cash with the debt. | A healthy LLCR hides a year that cannot pay. |
| **Sizing** vs **sculpting** | Sizing sets how much to borrow. Sculpting sets when to repay it. | Thinking a neat repayment profile proves the loan is safe. |
| **Reserve** vs **sponsor guarantee** | A reserve is a limited pot inside the project. A guarantee brings in outside money, up to its terms. | Counting on the parent when only the pot exists. |
| **Lock-up** vs **covenant breach** vs **payment default** | Lock-up holds back owners' cash. A breach breaks a promised condition. A payment default means a due amount was not paid. | Treating every warning as a lender loss, or ignoring it because the debt was paid. |
| **Project IRR** vs **equity IRR** | Project IRR uses all project cash and total cost. Equity IRR uses owners' cash after debt. | Reading a leverage boost as a better project. |
| **Refinancing gain** vs **refinancing risk** | A gain comes from better replacement terms. The risk is a replacement that is too dear or too small. | Booking a hoped-for gain while a balloon (large final payment) is exposed. |
| **Step-in** vs **restructuring** | Step-in changes who controls. Restructuring changes the debt's terms and claims. | Expecting a new manager to repair value that demand cannot support. |

### Interleaved Practice Set

> [!question] 1. The average looks fine  
> Debt service is 40 each year. The reserve starts full at its target of 20. Owners are paid only if the year's DSCR is at least 1.20, the debt is paid and the reserve is full. A covenant default occurs if DSCR is below 1.05. Surplus cash refills the reserve first. Any remaining cash that fails the owners' test is held.
>
> CFADS for Years 1 to 4 is **52, 30, 46, 52**.
>
> Trace the waterfall. Is there a covenant default, a payment default, or both? What does the average DSCR hide?

> [!check]- Answer & Why
>
| Year | DSCR | Debt paid | Reserve at end | Owners |
| --- | --- | --- | --- | --- |
| 1 | 1.30 | 40 | 20 | 12 |
| 2 | 0.75 | 40 (10 from reserve) | 10 | 0 |
| 3 | 1.15 | 40 | 16 | 0 |
| 4 | 1.30 | 40 | 20 | 8 |
>
> - Year 2 is a **covenant default** but **not a payment default**, because the reserve fills the gap.
> - In Year 3 cash has recovered enough to pay the debt, but all 6 of surplus goes to refill the reserve.
> - In Year 4, 4 completes the refill and 8 reaches owners.
> - The average DSCR is 45 ÷ 40 = **1.125**. It hides a year in which operations covered only three quarters of the bill.
> - Check: CFADS of 180 = debt service of 160 + owner payments of 20, with the reserve ending where it began.

> [!question] 2. "The contractor carries the delay"  
> Construction finishes 6 months late. The SPV loses 5 of revenue and pays 1 of extra costs per month. The delay penalty is 4 per month, capped at 18. The contractor can pay only 15. The sponsor has guaranteed delay shortfalls up to 10. The loan is otherwise non-recourse.
>
> How much is left after each layer? Can lenders demand the rest from the sponsor?

> [!check]- Answer & Why
>
> - Loss: 6 × (5 + 1) = **36**.
> - Penalty due: the smaller of 6 × 4 = 24 and the cap of 18, so **18**.
> - Actually collected: **15**.
> - Left after the contractor: 36 − 15 = **21**.
> - Sponsor guarantee pays **10**, leaving **11** inside the SPV.
>
> The 21 has three causes: a low penalty rate (12), the cap (6) and the contractor's inability to pay (3).
>
> The lenders **cannot demand the remaining 11** from the sponsor under these terms. The SPV must find it from contingency cash, permitted reserves or new money. The sponsor may choose to add money, but is not obliged to. This is limited recourse: the wall has one opening, with a fixed size.

> [!question] 3. Perfectly sculpted, then tested  
> A project costs 160. Forecast CFADS for Years 1 to 3 is **55, 60.5, 66.55**. Target DSCR is 1.25, the loan rate is 10%, and the debt cap is 80% of cost.
>
> 1. Find the loan and the yearly payments.
> 2. Year 1 revenue was forecast at 100, with fixed cash costs of 45. Revenue turns out 15% lower. With payments held fixed and no tax effect, what is Year 1 DSCR?
> 3. If Years 2 and 3 are unchanged, what is the LLCR, measured from the start?

> [!check]- Answer & Why  
> **1. Loan**
>
> - Payments = CFADS ÷ 1.25 = **44, 48.4, 53.24**.
> - Their value today at 10% = 40 + 40 + 40 = **120**.
> - The cap is 128, so the cash sets the loan at **120**.
>
> **2. Downside**
>
> - CFADS = 85 − 45 = **40**.
> - DSCR = 40 ÷ 44 = **0.91**, a cash gap of 4.
> - A 15% revenue fall became a **27%** CFADS fall because costs stayed fixed.
> - The 20% CFADS cushion here equals only an 11% revenue cushion.
>
> **3. LLCR**
>
> - Base value of CFADS = 1.25 × 120 = 150.
> - Downside value = 150 − (15 ÷ 1.10) = 136.36.
> - LLCR = 136.36 ÷ 120 = **1.14**.
>
> LLCR stays above 1 while Year 1 cannot pay from its own cash. The value exists across the loan life, but some of it arrives **too late** for this bill.

> [!question] 4. The builder who is also the owner  
> A project costs 100 and is funded with 80 of debt at 7% and 20 of sponsor equity. Everything is repaid after one year. The sponsor is also the builder and earns a margin of 15 when the project starts.
>
> Compare a project payoff of **112** with one of **75**. Ignore taxes, discounting between the margin and the stake, and any construction liability.

> [!check]- Answer & Why  
> Lenders are owed 80 × 1.07 = **85.6**.
>
|  | Payoff 112 | Payoff 75 |
| --- | --- | --- |
| Project return | +12% | −25% |
| Owners receive | 26.4 | 0 |
| Equity IRR | +32% | −100% |
| Sponsor's net gain, including margin | 26.4 + 15 − 20 = **21.4** | 15 − 20 = **−5** |
| Lenders' shortfall against the promise | 0 | **10.6** |
>
> - Leverage turns a 12% project into a 32% equity return, and turns a 25% project loss into a total equity loss.
> - The sponsor's economic exposure is about **5**, not 20.
> - "The sponsor put in equity" therefore says less about confidence than it seems.
> - Non-recourse debt does not protect the 20 stake. It stops lenders from pursuing the sponsor for the 10.6.

### Novel Transfer Challenge

> [!question] The undersea cable  
> An SPV builds a subsea internet cable, partly funded by a five-year non-recourse loan of about 141 at 10%.
>
> - One large technology company has contracted capacity for **Years 1 to 5 only**.
> - CFADS is 30 per year during the contract.
> - Debt service is 24 per year, **plus a final balloon of 80** in Year 5.
> - The banker says, "Coverage is 1.25 every year, excluding the balloon."
> - For Years 6 to 10, CFADS is forecast at 30, but could be only 15.
> - A replacement lender would lend for five years at 10%, requiring a 1.50 DSCR on uncontracted cash.
> - The value today of 1 per year for five years at 10% is 3.791.
>
> 1. What is wrong with the banker's statement?
> 2. What is the original loan's LLCR over its five-year life?
> 3. How large is the replacement loan in each case?
> 4. In the low case, compare paying surplus to owners with holding it all until Year 5.
> 5. What would you change before lending?

> [!check]- Answer & Why  
> **1. The balloon is a real bill.** Year 5 DSCR = 30 ÷ (24 + 80) = **0.29**. The structure depends on refinancing.
>
> **2. LLCR** = (30 × 3.791) ÷ 141 = **about 0.81**. Cash within the loan life is worth less than the debt. Lenders are relying on cash after the contract ends.
>
> **3. Replacement loan**
>
| Case | Allowed payment | Loan | Gap against 80 |
| --- | --- | --- | --- |
| CFADS 30 | 30 ÷ 1.5 = 20 | 75.8 | 4.2 |
| CFADS 15 | 15 ÷ 1.5 = 10 | 37.9 | 42.1 |
>
> In the base case, Year 5's surplus of 6 can cover the 4.2 gap, provided it goes to the lender before owners. In the low case it cannot come close.
>
> **4. Low case**
>
> At Year 5, the value of the remaining CFADS is 15 × 3.791 = **56.9**, assuming 10% is the right rate for that risk and lenders can reach all of it.
>
> - **Surplus paid out in Years 1 to 4:** owners have taken 24. Year 5 surplus of 6 still goes to the lender, leaving 74 due. Value of 56.9 is less than 74, so the shortfall is about **17.1**, after the owner's future claim is wiped out.
> - **All surplus held:** 30 has accumulated (ignoring interest earned), leaving 50 due. A new lender offers only 37.9, so there is still a **12.1 funding gap**. But the future cash is worth 56.9, more than the 50 owed. An extension or restructuring could plausibly repay it.
>
> The key distinction is that **how much a new lender will advance** (37.9) differs from **what the cash is worth** (56.9). The first includes a safety cushion.
>
> **5. Possible changes**
>
> - Borrow less.
> - Require a **cash sweep**, where surplus cash repays or secures the debt instead of going to owners.
> - Extend the revenue contract beyond the loan's maturity.
> - Obtain a capped sponsor guarantee for the balloon.
>
> Also test the technology company's ability to pay. One customer means a single failure could remove the contracted revenue. The SPV wall does nothing to make that customer, or the cable's later demand, more dependable.
