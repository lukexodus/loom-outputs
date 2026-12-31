## Chapter 8 Synthesis: PPPs: Where the Risk Really Lands

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["PPP contract: private finance, building and operation"] --> B{"Does company cash vary with usage?"}
    B -->|Yes| C["Company carries demand risk"]
    B -->|No| D["Public carries most demand risk; company still carries performance risk"]
    A --> E["Risk register: trigger, chance, cost, influence"]
    E --> F{"Is E_public - E_partner above C, and can the partner pay?"}
    F -->|Yes| G["Transfer the risk"]
    F -->|No| H["Keep or share the risk"]
    C --> I["Stress test: CFADS and DSCR"]
    D --> I
    G --> I
    I --> J["Loss falls on sponsors first, then lenders"]
    A --> K["Guarantees and termination clauses"]
    J -->|"essential service in trouble"| L["Renegotiation or rescue"]
    K --> M["Public exposure"]
    L --> M
    H --> M
    D --> M
    M --> N["Price it: contract rule per scenario, weight, discount, show bad case"]
    N --> O["Compare with public sector comparator on equal terms"]
    O --> P["Value for money verdict"]
    N --> Q["Affordability: a separate test"]
    R["Balance-sheet classification"] -.->|"is not evidence for"| P
    K -.->|"stronger protection weakens lender oversight"| I
```

### Side-by-Side Discrimination Table

Two terms used throughout: **CFADS** is the cash available to pay lenders. **DSCR** is CFADS divided by the debt payment due, so a value below 1.0 means the year's cash does not cover it.

| Confusable pair | Use the first when… | Use the second when… | Failure mode |
| --- | --- | --- | --- |
| **User-pays** vs **availability payment** | Company cash rises and falls with usage | Company cash depends on meeting a standard | Judging by *who* pays. A government fee per user still leaves demand risk with the company. |
| **Revenue guarantee** vs **debt guarantee** | The promise tops up revenue below a floor | The promise covers a share of what lenders are not paid | Assuming a revenue floor is high enough to cover debt payments. |
| **Termination compensation** vs **rescue or renegotiation** | The contract ends early and a clause sets the payment | The deal continues on changed terms or with new support | Counting the payment without netting the asset received, or ignoring rescues because no clause promises one. |
| **Transferred on paper** vs **actually borne** | The contract names the partner | The partner can *and will* pay the loss | Forgetting liability caps, thin equity and insolvency. |
| **Best-manager allocation** vs **maximum transfer** | Comparing risk by risk | Never a sound goal by itself | Paying a premium for risks the partner cannot influence or absorb cheaply. |
| **Expected cost** vs **bad-case cost** | Comparing the average cost of options | Testing whether the budget can survive | Reporting only one. You need both. |
| **Rule then average** vs **average then rule** | Valuing any floor, cap or trigger (correct) | Never for these (wrong) | An average above the floor hides the scenarios below it. |
| **Value for money** vs **affordability** | Asking which route is better on equal terms | Asking whether the budget can meet the payments | Treating a "yes" to one as a "yes" to the other. |
| **Classification** vs **exposure** | Asking how the deal is recorded | Asking what the public pays or may pay | Reading "off balance sheet" as "no cost." |

### Interleaved Practice Set

Work each one before opening the answer. All figures are in millions, and all cases are invented for practice.

> [!question] 1. The ring road  
> A company collects tolls on a new road. Each year, revenue is 160 (50% chance), 120 (30%) or 80 (20%). Operating cost is 30 and the debt payment is 100. For two years, government tops up any revenue below 120. Use a 6% discount rate, with payments at the end of each year.
>
> An adviser says: "Expected revenue is 132, above the floor, so the guarantee costs nothing."
>
> a) What is the guarantee's expected present value, and its cost if revenue is low in both years?  
> b) Does the floor keep lenders whole?

> [!check]- Answer & Why  
> **a)** Apply the floor in each scenario first. Top-ups are 0, 0 and 40, so the expected payment is $0.2 \times 40 = 8$ a year.
>
> $$
> PV = \frac{8}{1.06} + \frac{8}{1.06^2} \approx 14.7
> $$
>
> If revenue is low in both years:
>
> $$
> PV = \frac{40}{1.06} + \frac{40}{1.06^2} \approx 73.3
> $$
>
> The adviser averaged before applying the rule. Good years do not refund the bad ones.
>
> **b)** No.
>
| Revenue before top-up | CFADS after top-up | DSCR |
| --- | --- | --- |
| 160 | 130 | 1.30 |
| 120 | 90 | 0.90 |
| 80 | 90 | 0.90 |
>
> The floor is too low to cover the debt payment. Half the time there is a gap of 10, which must come from reserves or sponsor support, or else lenders go short. "Guaranteed" does not mean "safe."

> [!question] 2. The hospital  
> A company will build and maintain a hospital. Government is testing which risks to hand over.
>
| Risk | Expected cost if public keeps it | Partner's expected cost | Carrying charge |
| --- | --- | --- | --- |
| Construction overrun | 50 | 30 | 8 |
| Redesign after a health policy change | 20 | 25 | 6 |
| Patient numbers | 40 | 40 | 15 |
>
> a) Which risks should be transferred, and what kind of payment fits?  
> b) A severe overrun could reach 120. The contractor's liability is capped at 40. The company has 30 of equity and no other support. What happens to the rest?

> [!check]- Answer & Why  
> **a)** Transfer only construction, since $50 - 30 = 20 > 8$. Keep the policy risk ($-5 < 6$) and patient numbers ($0 < 15$). An **availability payment** fits, because it does not vary with patient numbers. The company still loses money through deductions if, say, the lifts fail.
>
| Choice | Expected cost to public |
| --- | --- |
| Choose row by row | $38 + 20 + 40 = 98$ |
| Keep everything | $50 + 20 + 40 = 110$ |
| Transfer everything | $38 + 31 + 55 = 124$ |
>
> **b)** The contractor and equity absorb at most 70. The remaining 50 falls on lenders, unless they refuse to fund completion and the government steps in to get its hospital. The transfer is partly on paper, so the 98 understates public exposure if a rescue is likely.

> [!question] 3. The school buildings  
> A memo compares two routes for the same service:
>
> - **Public:** a risk-adjusted cost of 100, all paid today (a simplification).
> - **PPP:** fees of 30 at the end of each of the next four years.
>
> Using a 10% rate, it says: "The PPP saves about 4.9 and stays off the balance sheet." You discover that the public body must also spend 2 a year monitoring the PPP. Is the memo right? What happens at 3%?

> [!check]- Answer & Why  
> The memo omits a retained cost. The PPP's true annual cost to the public is 32.
>
| Rate | PPP, fees only | PPP with monitoring | Public | Verdict on cost |
| --- | --- | --- | --- | --- |
| 10% | 95.1 | 101.4 | 100 | PPP costs 1.4 more |
| 3% | 111.5 | 118.9 | 100 | PPP costs 18.9 more |
>
> The higher rate shrinks the later PPP payments, which tilts the comparison toward the PPP. Even so, adding the missing cost reverses the memo's result.
>
> The balance-sheet point is not evidence either way. The PPP could still be worth it if it delivers better quality or risk handling **not already counted**, but the memo must show that. Affordability needs a separate check.

> [!question] 4. The failed rail link  
> A link cost 500, funded by 400 of debt and 100 of equity. The company fails early, with all 400 still owed. The asset is now worth 300 to government. The contract says government takes the asset and pays 90% of outstanding debt.
>
> a) Who loses what?  
> b) What changes if the clause repays 100%?

> [!check]- Answer & Why  
> **a)** Government pays 360 and receives 300, a net cost of 60.
>
| Party | Loss |
| --- | --- |
| Sponsors | 100 |
| Lenders | 40 |
| Government | 60 |
| **Total** | **200** (the 500 spent minus the 300 of value) |
>
> **b)** Government pays 400, so its net cost rises to 100 and lenders lose nothing. The total loss is still 200, but lenders now have much less reason to question a weak forecast before lending.
>
> If the service is essential, also expect the company to seek better terms before any termination. Government's difficulty in walking away gives the company bargaining power.

### Novel Transfer Challenge

> [!question] The desalination plant  
> A company builds and runs a plant that turns seawater into drinking water. A state water utility pays it a **capacity charge** of 90 a year whenever the plant *can* supply, whether or not water is taken. The company's operating cost is 15 and its debt payment is 60.
>
> Each 1% shortfall in plant availability cuts the charge by 2%.
>
> The utility pays the charge out of water sales. In a normal year (70% chance) it has 100 available for this. In a wet year (30%) it has only 60. The government **guarantees** the utility's payments.
>
> A minister says: "A private company carries the risk and the utility pays the bill, so government has no cost."
>
> Looking at three years, a 5% rate and end-of-year payments:
>
> 1. Who bears the risk of a wet year?
> 2. How large an availability shortfall takes the company's DSCR down to 1.0?
> 3. What is the government's exposure?
> 4. Write a short committee verdict.

> [!check]- Answer & Why  
> **1. Demand risk.** A wet year does not change the company's charge. The utility loses first, and the guarantee passes its 30 shortfall to government. The unfamiliar label "capacity charge" works like an availability payment.
>
> **2. Performance trigger.** With full availability, CFADS is $90 - 15 = 75$ and DSCR is $75/60 = 1.25$. DSCR reaches 1.0 when the charge falls to 75. That is a deduction of 15, or 16.7% of the charge, caused by an availability shortfall of about **8.3%**. This assumes operating cost stays at 15.
>
> **3. Public exposure**, assuming full availability and the same odds each year:
>
> - Expected payment: $0.3 \times 30 = 9$ a year, with a present value of about **24.5**.
> - Three wet years: 30 a year, with a present value of about **81.7**.
>
> The minister is wrong. The guarantee is a contingent liability from the day it is signed.
>
> **4. Committee verdict:** *Not yet approved.*
>
> - **What must be true:** the plant stays reliably available, the utility and government can pay even through several wet years, and the plant is actually needed.
> - **Who pays if not:** the company, then its lenders, for poor availability. The utility, then government, for low water sales.
> - **Evidence needed:** rainfall and demand records, the builder's and operator's track record, liability caps, termination terms and a public sector comparator.
> - **What would change the verdict:** a fair comparator showing value for money, plus a budget that can carry the bad case. A much higher chance of wet years, or a weak comparison with simpler water sources, would count against it.
>
> You cannot judge value for money from these figures alone, because there is nothing to compare the deal with.

**Carry this forward:** *What must be true for this to work, who pays if it is not, and what evidence would tell me?*
