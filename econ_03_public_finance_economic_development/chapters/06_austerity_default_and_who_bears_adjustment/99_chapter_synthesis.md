## Chapter 6 Synthesis: Austerity, Default, and Who Bears Adjustment

**The chapter in one line:** a government that must adjust can change its budget, rewrite its debts or let prices erode them. Each route has a size, a path and people who bear it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Debt pressure"] --> C["Consolidation: size, pace, mix"]
    A --> D["Restructuring"]
    A --> E["Surprise inflation"]

    C --> P["Direct gain in primary balance p"]
    C --> M["GDP falls, sized by the multiplier"]
    C --> I["Public investment cut"]
    C --> W["People: workers, owners, savers, taxpayers, service users"]

    M --> F["Lost revenue weakens p"]
    M --> G["GDP growth g"]
    I --> L["Later bills or weaker services"]
    L --> W

    X["Outside forces: exports, currency, lending conditions"] --> G
    X --> R["Interest rate r"]
    C -.-> K["Credibility"]
    K -. "may lower" .-> R

    P --> DR["Debt-to-GDP path"]
    F --> DR
    G --> DR
    R --> DR

    D --> J["Write-down, shown in j"]
    J --> DR
    D --> H["Holders lose"]
    E --> H
    E --> G
    D -. "may raise future" .-> R
    H --> W
    H --> B["Bank rescue or less lending"]
    B -->|"rescue adds debt"| DR
    B -->|"less lending"| G
```

### Side-by-Side Discrimination Table

A simple version of the debt path: **d(new) = d(old) × (1 + r)/(1 + g) − p + j**, where a write-down makes j negative.

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Debt amount** vs **debt ratio** | Asking how much is owed | Comparing debt with the size of the economy | "We borrowed less, so the ratio fell" |
| **Announced cut S** vs **actual saving S(1 − τm)** | Describing the policy | Estimating the budget gain | Counting lost revenue as if it never happened |
| **Multiplier m** vs **import share m** (same letter, different things) | Measuring how much GDP changes | Measuring how much of each spending round goes abroad | Plugging the import share into 1/(d + τ) |
| **Tax rate t** vs **budget response τ** | Working out leakage in the spending chain | Finding how much the budget loses per unit of lost GDP | Treating them as equal without checking |
| **Year-one effect** vs **multi-year path** | Judging the immediate hit | Asking whether savings build and the GDP loss fades | Calling the final verdict after one year |
| **Before and after** vs **with and without** | Describing what happened | Judging what the policy caused | "Debt rose, so the plan failed" |
| **Face-value cut** vs **haircut** | Tracking recorded debt | Measuring the present value holders lose | Missing losses from later payment or lower interest |
| **Legal payer** vs **economic bearer** | Saying who sends the money | Saying who ends up worse off | "Companies will pay" |
| **Expected** vs **surprise inflation** | It is already priced into interest rates | It was not priced in | "Any inflation wipes out debt" |

### Interleaved Practice Set

The numbers and places below are invented for practice.

> [!question] Problem 1: The minister's 10 billion  
> Isla has GDP of 500 and debt of 600 (both in billions) on its no-cut path. It cuts purchases by 10. Of those purchases, 66% would have been local production. In later rounds, the tax rate is 0.25, the saving share 0.2 and the import share 0.25. Each 1 of lost GDP costs the budget 0.25. Assume no other offsets and no change in interest costs.
>
> The minister says, "Debt falls by 10, so the ratio falls." Check both claims for year one.

> [!check]- Answer & Why  
> **Multiplier**
>
> - c = (1 − 0.25)(1 − 0.2)(1 − 0.25) = 0.45
> - m = 0.66 × 1/(1 − 0.45) = **1.2**
>
> **Budget**
>
> - GDP loss = 1.2 × 10 = 12
> - Lost revenue = 0.25 × 12 = 3
> - Actual saving = 10 − 3 = **7**
>
> **Ratio**
>
> - Without the cut: 600/500 = 120%
> - With the cut: 593/488 = **121.5%**
>
> Debt is lower by 7, not 10, and the ratio is higher. The shortcut agrees: 1/(d + τ) = 1/1.45 = 0.69, and 1.2 is above it.
>
> This does not show the cut fails over several years. Savings may build while the GDP loss fades.

> [!question] Problem 2: "Debt will fall"  
> A plan starts with debt at 100% of GDP. It assumes r = 5%, nominal growth g = 4% and a primary surplus p = 2% of GDP, with j = 0. The growth and surplus forecasts already include the effects of the cuts.
>
> 1. What is next year's ratio?
> 2. What if growth is 0% and the surplus only 1%?
> 3. An analyst subtracts the multiplier effect from the 4% forecast again. What is wrong?
> 4. A large bond falls due in three months. Why does that matter if the yearly forecast looks fine?

> [!check]- Answer & Why
>
> 1. 1.00 × 1.05/1.04 − 0.02 ≈ **99.0%**. The ratio falls slightly.
> 2. 1.00 × 1.05/1.00 − 0.01 = **104%**. The verdict reverses.
> 3. It counts the drag twice. The analyst may argue that the drag was **underestimated**, but should change only the difference and say why.
> 4. A plan can look affordable on average and still fail if the government cannot raise cash when payment is due. Ask who will lend, at what rate, and what guarantee exists.

> [!question] Problem 3: The "free" restructuring  
> A government has bonds with a face value of 100 billion, also worth 100 in present value. After an exchange, face value is 80 and present value is 50. Foreigners hold 60% of the bonds, local banks 30% and local pension funds 10%. The government then borrows 12 to rescue the banks.
>
> A minister says, "Debt fell by 50, and foreigners paid." Size it, find the holders and follow the losses.

> [!check]- Answer & Why  
> **Size**
>
> - Haircut = 1 − 50/100 = **50%**
> - Recorded face value falls by only **20**
> - After borrowing 12 for the rescue, recorded debt is down only **8**, other things equal
>
> **Holders' present-value losses**
>
> - Foreigners: 30
> - Local banks: 15
> - Local pension funds: 5
>
> **People**
>
> - Taxpayers take on the cost of the 12 rescue.
> - Bank owners or borrowers may bear losses the rescue does not cover.
> - Pensioners, contributors or taxpayers bear the pension loss, depending on who fills the gap.
>
> **What comes next:** borrowing may become dearer and harder. Do not simply add the rescue to the 50 as a second loss to the country, since it partly moves the banks' loss onto taxpayers.

> [!question] Problem 4: No new tax, no sacrifice?  
> A government freezes public wages in money terms. Inflation was expected to be 3% but turns out to be 10%. Savers hold one-year, home-currency bonds paying a fixed 5%. The government also owes dollar debt, and the local price of a dollar rises 10%.
>
> Who loses, and does inflation solve the debt problem?

> [!check]- Answer & Why
>
> - **Public workers:** their pay buys about 9.1% less (1/1.10 − 1).
> - **Bondholders:** they expected a real return of about +1.9% (1.05/1.03 − 1). They get about −4.5% (1.05/1.10 − 1).
> - **Government:** the fixed home-currency debt is easier to carry if its revenue and nominal GDP rise with prices.
> - **Dollar debt:** its local-currency value rises 10%, so inflation does not erode it in the same way.
>
> No new tax was passed, but people still paid. The overall effect on the ratio depends on the mix of debt, real growth and what lenders charge when they next lend.

### Novel Transfer Challenge

> [!question] The port city with no money press  
> Puerto Alon is a city that uses the national currency. Its local GDP is 1,000 million and its debt is 500 million. It must close a 40 million gap, and a bond payment is due in nine months.
>
> Much of its spending leaks outside the city. Its estimated multiplier for spending cuts is 0.5 to 0.9, and each 1 of lost local GDP costs the city 0.08 in revenue.
>
> - **Plan A:** delay water-pipe maintenance to save 40. Engineers estimate this adds repair costs worth 70 today.
> - **Plan B:** add a property surcharge raising 40. Many homes are rented, and few new ones can be built soon.
> - **Plan C:** delay and reduce bond payments. A local teachers' retirement fund holds 70% of the bonds.
>
> The mayor says, "A is painless, B falls on landlords and C falls on banks." Judge the three plans. What would change your answer?

> [!check]- Answer & Why  
> **Replay and stress Plan A.** Take the high multiplier, 0.9:
>
> - GDP loss = 36
> - Revenue loss = 2.9
> - Actual saving = 37.1
> - Debt ratio = 462.9/964 ≈ 48.0%, compared with 50% without the cut
>
> The threshold is 1/(0.50 + 0.08) ≈ 1.72, far above the estimated range. So the year-one ratio falls, unlike in Problem 1.
>
> **Compare.** A lower ratio does not make A a good plan. It saves 40 now and creates costs worth 70, a net loss of 30 before counting disrupted water service.
>
> **Trace.**
>
> - **A:** water users and future taxpayers bear the cost.
> - **B:** with few new homes possible soon, owners may carry much of the surcharge at first. Renters may carry more over time or if they have few alternatives.
> - **C:** the claim about banks is mostly wrong. Teachers, retirees, contributors or taxpayers may bear much of the loss.
>
> **Break the causal chain.** City tools are limited: it cannot create the national currency or set its exchange rate. Restructuring may also make the next loan dearer. National aid would change the picture.
>
> **Judge.** One defensible choice is B, with relief for low-income renters or households, while protecting essential maintenance. Arrange bridge finance if the surcharge arrives after the bond is due.
>
> **What could overturn it:**
>
> - Evidence that renters bear most of the surcharge and relief cannot reach them.
> - Collections that fall well short of 40.
> - No available bridge finance, making a negotiated payment delay necessary.
> - Better engineering evidence that some maintenance can safely wait.
