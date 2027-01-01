## Chapter 7 Synthesis: The Regulated Utility: Rate Base and Incentives

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    NM["Natural monopoly:<br/>one set of wires is cheapest"] --> RC["Regulatory compact:<br/>commission approves prices"]
    RC --> CASE["Rate case:<br/>the filing is tested with evidence"]

    CAP["Capital spending"] --> TEST["Prudent?<br/>Used and useful?"]
    CASE --> TEST
    TEST -->|qualifies| RB["Rate base B"]
    DEP["Depreciation D"] -->|lowers over time| RB

    CASE --> R["Allowed return r"]
    RB --> RET["Return dollars r × B"]
    R --> RET

    RET --> RR["Revenue requirement<br/>E + D + T + r × B"]
    EXP["Expenses E and taxes T"] --> RR
    DEP --> RR

    RR --> PRICE["Approved price,<br/>held until the next case"]
    PRICE --> LAG["Profit moves with<br/>actual sales and costs"]
    LAG --> THRU["Throughput incentive:<br/>sell more, earn more"]
    LAG --> SAVE["Cost savings pay<br/>until prices reset"]

    R -->|above cost of capital| BIAS["Capital bias:<br/>building is favored"]
    BIAS --> CAP

    DEC["Revenue decoupling"] -.->|weakens| THRU
    TOT["Totex treatment"] -.->|weakens| BIAS
    IX["Cap with I − X"] -.->|sets path between cases| SAVE
    PIM["Performance incentive metric"] -.->|rewards a measured result| NEW["Ask: what is now the<br/>easiest way to get paid?"]
    DEC -.-> NEW
    TOT -.-> NEW
    IX -.-> NEW
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Rate base** vs **B: Revenue requirement** | You mean unrecovered investment that earns a return | You mean the total the utility may collect in the test year | Treating the whole rate base as this year's bill |
| **A: Capital spending** vs **B: Operating expense** | It builds a qualifying asset (enters $B$, recovered through $D$) | It is a running cost such as fuel or upkeep (repaid in $E$) | Applying the return to fuel |
| **A: Depreciation** vs **B: Return** | Money *originally invested* is being paid back | Investors are being paid *for the use* of money still tied up | Calling depreciation profit |
| **A: Return on equity** vs **B: Overall return** | You are pricing the owners' share only | You are applying a rate to the whole rate base | Multiplying all of $B$ by the equity rate |
| **A: Allowed return** vs **B: Earned return** | You mean what rates were set to aim for | You mean what actually happened | Treating allowed profit as guaranteed |
| **A: Prudence** vs **B: Used and useful** | You ask if the decision was reasonable on what was knowable then | You ask if the asset is serving customers | Judging an old decision with hindsight |
| **A: Disallowance** vs **B: Return cut** | The evidence attacks a specific cost or asset | The evidence attacks the cost of capital | Bringing asset evidence to argue for a lower $r$ |
| **A: Decoupling** vs **B: Cap with $I - X$** | The problem is profit depending on sales volume | The problem is weak reward for controlling costs between cases | Expecting either one to guarantee good service |
| **A: Totex treatment** vs **B: Performance metric** | The problem is favoring building over buying services | The problem is an outcome that needs its own reward | Assuming the unmeasured outcomes will take care of themselves |

### Interleaved Practice Set

> [!question] **Problem 1: Two ways to cut a filing**  
> A utility files these figures: fuel and O&M $40M, depreciation $12M, rate base $300M. Funding is 50% debt at 5% and 50% equity at 10%. Income tax is 20% and applies to the owners' return.
>
> An intervenor offers two alternative cuts:
>
> - **Cut A:** disallow a $20M asset in rate base that carries $1M of yearly depreciation.
> - **Cut B:** lower the allowed return on equity to 9.5%.
>
> (a) What is the filed revenue requirement? (b) Which cut removes more? (c) What evidence does each need?

> [!check]- Answer & Why  
> **(a) As filed**
>
> - Overall return: $0.5 \times 5\% + 0.5 \times 10\% = 7.5\%$
> - Return dollars: $7.5\% \times 300 = 22.5$
> - Owners' return: $300 \times 0.5 \times 10\% = 15$
> - Tax: $15 \times \frac{0.20}{0.80} = 3.75$
> - Total: $40 + 12 + 3.75 + 22.5 =$ **$78.25M**
>
> **(b) Compare the cuts**
>
|  | Rate base | Depreciation | Tax | Return dollars | Total | Reduction |
| --- | --- | --- | --- | --- | --- | --- |
| Cut A | 280 | 11 | 3.50 | 21.00 | **$75.50M** | **$2.75M** |
| Cut B | 300 | 12 | 3.56 | 21.75 | **$77.31M** | **$0.94M** |
>
> Cut A is larger. It removes the asset's **return**, the **tax** tied to that return, and its **payback** through depreciation.
>
> **(c) Evidence**
>
> - Cut A needs proof that the spending was imprudent on what was knowable then, or that the asset is not used and useful.
> - Cut B needs cost-of-capital evidence showing investors require less than 10%.
>
> **Why it matters:** attack a term, and bring the evidence that belongs to that term. This example assumes fuel and O&M stay the same under both cuts.

> [!question] **Problem 2: The efficient year**  
> Rates were set to collect $50M of non-fuel revenue on 1,000,000 MWh, or $50 per MWh. Fuel is passed through separately, and non-fuel costs do not change with sales volume.
>
> This year, customers insulate their homes and sales fall to 950,000 MWh. The utility also cuts O&M by $1M.
>
> How does profit (before tax) change (a) without decoupling and (b) with full revenue decoupling? (c) Who gets the O&M saving later?

> [!check]- Answer & Why  
> **(a) Without decoupling:** revenue falls by $50{,}000 \times 50 = 2.5$ million dollars. The O&M cut adds $1M. Profit changes by **−$1.5M**.
>
> **(b) With decoupling:** the $2.5M shortfall is tallied and later recovered through a surcharge. The O&M cut still adds $1M. Profit changes by **+$1.0M**.
>
> **(c) Later:** at the next rate case, the lower O&M can be built into new prices, so the saving passes to customers. Until then, the utility keeps it.
>
> **Why it matters:** decoupling removes the effect of **sales** on revenue. It leaves the effect of **costs** on profit. It does not guarantee profit.

> [!question] **Problem 3: Substation or service contract?**  
> A local line is close to overloading. The utility can build a $30M substation upgrade (30-year life, straight-line depreciation) or pay $2.4M a year for a 10-year demand-reduction contract, treated as an expense.
>
> Debt is 50% at 5%. Equity is 50% with an allowed return of 10%, but investors actually require 8%. Income tax is 20%.
>
> (a) What is each option's first-year cost to customers? (b) What gain do owners get above their required return? (c) Is the contract proven better?

> [!check]- Answer & Why  
> **(a) First-year customer cost**
>
> - Upgrade depreciation: $30 / 30 = 1.0$
> - Return dollars: $30 \times 7.5\% = 2.25$
> - Tax: $(30 \times 0.5 \times 10\%) \times 0.25 = 0.375$
> - Upgrade total: **about $3.63M**
> - Contract: **$2.4M**
>
> **(b) Owner gain above cost:** $30 \times 0.5 \times (10\% - 8\%) =$ **$0.30M** in the first year for the upgrade. The expensed contract earns no return.
>
> **(c) Not yet.** The utility has a reason to favor building, but first-year cost does not settle which option is better. The upgrade's yearly cost falls as it depreciates, and it lasts 30 years against the contract's 10. You must compare equal service over the same period and show that the contract relieves the overload **at the right place and time**.
>
> **Why it matters:** customer cost and owner gain are separate calculations.

> [!question] **Problem 4: A new rule, a new shortcut**  
> A commission replaces frequent rate cases with a three-year revenue cap. Starting revenue is $200M, $I = 3\%$ and $X = 1\%$ each year. Soon afterward, the utility postpones tree trimming.
>
> (a) What is allowed revenue in year 3? (b) Why might trimming be postponed? (c) What would you add, and what could go wrong with your addition?

> [!check]- Answer & Why  
> **(a)** $200 \times (1.02)^3 =$ **about $212.24M**
>
> **(b)** Revenue no longer follows the utility's own spending, so each dollar not spent raises profit. The saving may be real efficiency, or it may be needed work pushed into the future.
>
> **(c)** Add an outage performance metric with a target, a payment rate, a limit and independent verification. A work-completion check on trimming can help too, because outages may rise only after a delay.
>
> **What could go wrong:** the utility may focus only on what is measured, reclassify outages or benefit from mild weather.
>
> **Why it matters:** a cap changes the distortion. Always ask what is now the easiest way to get paid.

### Novel Transfer Challenge

> [!question] **The town heating company**  
> A regulated company runs both the boilers and the hot-water pipes that heat a town. Its price per unit of heat is fixed between reviews.
>
> - Rate base is $80M. Without any new proposal, it would reach $88M in five years.
> - The company proposes an extra $40M boiler plant, citing "reliability."
> - Heat demand is expected to grow about 2% a year.
> - A nearby data center offers to sell its waste heat under a yearly service contract.
> - The allowed return on equity is 10%, the required return is 8%, and equity funds 50%.
>
> As a commission analyst:
>
> 1. Which part of the business is likely a natural monopoly, and which might face competition?
> 2. Run the rate-base growth check.
> 3. Trace the incentive for the boiler compared with the heat contract.
> 4. What evidence would you request?
> 5. Would totex treatment plus decoupling solve the problem?

> [!check]- Answer & Why  
> **1. Split the system.** The pipe network is a likely natural monopoly, because a second set of pipes would duplicate a large fixed cost. Heat production *might* support competing suppliers if plants are small compared with demand and can connect at useful places. That has to be shown.
>
> **2. Growth check**
>
> - Without the proposal: $80 \to 88$, or **10%**
> - With it: $80 \to 128$, or **60%**
> - Demand: $(1.02)^5 - 1$, or **about 10%**
>
> The gap is a reason to ask questions. It is not a finding of imprudence, since an old boiler might be retiring even with slow demand growth.
>
> **3. Incentive trace**
>
> - **Boiler:** it enters rate base if it qualifies, then earns a return. The initial owner gain above cost is $40 \times 0.5 \times 2\% =$ **$0.4M a year**, declining as the asset depreciates.
> - **Heat contract:** it is booked as an expense and repaid without a return.
> - **Result:** the company has a pull toward the boiler.
>
> **4. Four evidence questions**
>
> - **Cause:** what specific reliability problem exists?
> - **Need:** how large is the shortfall on the coldest days, and after which equipment failures?
> - **Alternatives:** can waste heat, insulation, storage or a smaller boiler meet it? What happens if the data center shuts down or cuts its output?
> - **Timing:** when is the capacity needed, and can the decision be staged?
>
> Compare the options for **equal reliability over the same period**.
>
> **5. Only partly.**
>
> - **Totex treatment** can weaken the build-over-buy preference, if building and service spending truly share one recovery rule.
> - **Decoupling** can reduce the reason to resist insulation that lowers sales.
> - **Neither one** proves the need, ensures the waste heat is dependable or guarantees warm homes.
>
> The new easy routes to gain could include inflating the spending forecast and then underspending, or deferring needed work. Pair the rules with forecast scrutiny, a verified reliability metric and follow-up on promised work.
>
> **Synthesis habit:** separate the monopoly from what can compete, trace who earns what, then test the need with evidence.
