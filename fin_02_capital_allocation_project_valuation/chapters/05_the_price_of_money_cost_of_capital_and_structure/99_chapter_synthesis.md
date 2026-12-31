## Chapter 5 Synthesis: The Price of Money: Cost of Capital and Structure

The chapter asks one question: **what return must this investment earn, given its risk and how it is paid for?** Keep two checks side by side. **Value** asks whether it earns enough. **Survival** asks whether it can pay on time in a bad year.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    ACT["What the project does"] --> MKT["Market-wide risk"]
    ACT --> SPEC["Project-specific hazard"]
    MKT --> BB["Business beta"]
    SPEC --> SCEN["Scenarios"]
    MKT --> SCEN
    SCEN --> CASH["Expected free cash flow"]

    DEBT["More borrowing"] --> FIXED["Higher fixed debt service"]
    DEBT --> SWING["Owners' returns swing more"]
    DEBT --> LEND["Lenders take more risk"]
    DEBT --> SHIELD["Tax shield, if usable"]

    BB --> EB["Equity beta (relevered)"]
    SWING --> EB
    EB --> RE["Cost of equity"]
    LEND --> RD["Cost of debt today"]

    RE --> WACC["WACC at market weights"]
    RD --> WACC
    SHIELD --> WACC

    CASH --> VALUE["Value and NPV"]
    WACC --> VALUE

    FIXED --> CUSH["Smaller cushion"]
    CASH --> CUSH
    CUSH --> DIST["Distress more likely"]
    DIST --> LOSS["Cuts and lost future cash"]
    LOSS --> CASH

    VALUE --> DEC["Decision: a sensible debt range"]
    CUSH --> DEC
```

The tax shield and distress costs pull in opposite directions. That is why more debt does not keep lowering WACC.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if mixed up |
| --- | --- | --- | --- |
| **ROIC** vs **ROE** | Judging what the business earns on all the money in it | Judging what owners earn after interest | Borrowing looks like better operations |
| **Diversifiable** vs **market-wide risk** | The surprise belongs to one firm or project: put it in expected cash | The surprise hits most firms together: it also affects beta | Every danger gets added to the discount rate |
| **Business beta** vs **equity beta** | Comparing activities with borrowing removed | Pricing owners' money at a given debt level | A peer's borrowing is copied into your project |
| **Cost of debt** vs **WACC** | Pricing the lenders' claim | Discounting cash that belongs to all funders | A cheap loan rate makes a weak project look good |
| **Company WACC** vs **project WACC** | Business risk and financing match the company's | Either one differs | Risky projects look too good, safe ones too poor |
| **Today's market values** vs **accounting figures** | Setting WACC weights and rates | Recording what happened in the past | Old prices drive a new decision |
| **Scenarios** vs **a padded rate** | A specific event could cut cash | Never use padding as a substitute for scenarios | Distant cash is punished by an arbitrary amount |
| **NPV** vs **cash cushion** | Asking whether it creates value | Asking whether payments can be met each period | A valuable project fails before its value arrives |

### Interleaved Practice Set

> [!question] 1. The 13% promise  
> A business needs 100 million. Operating profit is 16 million in a good year and 4 million in a bad year, equally likely. Cash available for debt service is the same as operating profit. Ignore tax.
>
> - **Plan A:** owners provide all 100 million and require 10%.
> - **Plan B:** borrow 60 million at 8% and owners provide 40 million. In year one, 6 million of the loan must also be repaid. The cash reserve is 5 million.
>
> A manager says, "Plan B lifts average ROE from 10% to 13%, so owners are better off."
>
> (a) Find Plan B's ROE in each year.  
> (b) Does Plan B survive a bad first year?  
> (c) If borrowing changes nothing about the total pie, what must owners now require?

> [!check]- Answer & Why  
> **(a)** Interest is 8% × 60 = 4.8.
>
| Year | Plan A ROE | Plan B ROE |
| --- | --- | --- |
| Good | 16% | (16 − 4.8) / 40 = **28%** |
| Bad | 4% | (4 − 4.8) / 40 = **−2%** |
| Average | 10% | **13%** |
>
> The gap between good and bad grows from 12 points to 30 points. That is 2.5 times, matching 100 / 40.
>
> **(b)** No, not from its own resources. Debt service is 4.8 + 6 = 10.8. Cash of 4 leaves a shortfall of 6.8, and the reserve of 5 still leaves **1.8 unpaid**. The ROE figure hides this because repaying principal is not an expense in profit.
>
> **(c)** With no tax or distress damage, the blended rate stays at 10%:
>
> $$
> 0.4\, r_E + 0.6 \times 8\% = 10\% \;\Rightarrow\; r_E = 13\%
> $$
>
> The higher average ROE is exactly the pay for the extra risk. Since (b) shows that distress is possible, any damage from it makes Plan B worse than this no-damage case.

> [!question] 2. The supermarket's cold-storage venture  
> A supermarket chain with an 8% WACC wants to build cold storage rented to exporters. It costs 100 million. Free cash flow is 12 million a year forever, except that each year has a 10% chance of a flood cutting it to 2 million. Floods are unrelated to the economy.
>
> A traded firm that only does cold storage has an equity beta of 1.4 and D/E of 0.5. The project will use D/E of 0.25. The safe rate is 5%, the market risk premium is 5%, new debt costs 7.5%, and tax is 20% (usable).
>
> Should it go ahead?

> [!check]- Answer & Why  
> **Rate, from the project's own risk:**
>
> - Unlever: 1.4 / (1 + 0.8 × 0.5) = **1.0**
> - Relever: 1.0 × (1 + 0.8 × 0.25) = **1.2**
> - Cost of equity: 5% + 1.2 × 5% = **11%**
> - Weights: D/E of 0.25 means 20% debt and 80% equity.
> - WACC: 0.8 × 11% + 0.2 × 7.5% × 0.8 = **10%**
>
> **Cash, with the hazard included:** 0.9 × 12 + 0.1 × 2 = **11 million**.
>
> **Value:** 11 / 0.10 = 110, so **NPV = +10 million**.
>
| Shortcut | NPV | What went wrong |
| --- | --- | --- |
| 12 at the company's 8% | +50 | Wrong business risk, and flood ignored |
| 12 at 13% (3 points added for floods) | about −8 | Arbitrary padding replaces a scenario |
>
> **How firm is the verdict?** NPV reaches zero at a rate of 11%, only one point above the estimate. Lean towards yes, but test the beta, the premium and the flood odds. Also check that the business can get through a flood year.

> [!question] 3. Pick a debt level  
> A firm is worth 200 million with no debt. Its bad-year cash is 12 million.
>
| Debt | Value of tax shields | Expected distress costs | Yearly debt service |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 40 | 10 | 1 | 5 |
| 80 | 20 | 6 | 10 |
| 120 | 30 | 22 | 16 |
>
> The finance chief wants 120 because "debt is cheaper than equity." What do you recommend?

> [!check]- Answer & Why
>
| Debt | Firm value | Bad-year cushion |
| --- | --- | --- |
| 0 | 200 | 12 |
| 40 | 209 | 7 |
| 80 | **214** | 2 |
| 120 | 208 | **−4** |
>
> Reject 120. It has lower value than 40 or 80 and cannot cover its payments from bad-year cash.
>
> The table peaks at 80, but if distress costs there were 12 instead of 6, value would be 208, below the 209 at 40. A sensible answer is a **range of about 40 to 80**. Lean towards the lower end if the cash forecast is shaky or there is little reserve.

> [!question] 4. Where does each item go?  
> A toll road company is reviewing four statements. For each, say whether it affects business beta, expected cash flow, equity beta, or none of these.
>
> 1. Traffic drops when the economy slows.
> 2. A landslide might close the road for a month.
> 3. The company will borrow much more to fund the same road.
> 4. "Let's buy an unrelated bakery so our shareholders face less risk."

> [!check]- Answer & Why
>
> 1. **Business beta and expected cash.** The exposure is market-wide, and recession years also belong in the scenarios.
> 2. **Expected cash.** It is specific to this road. It can matter a great deal for survival even without raising beta.
> 3. **Equity beta.** Business beta is unchanged because the road is unchanged. Also recheck the cushion, the cost of debt and expected distress costs.
> 4. **No benefit from risk reduction alone.** Diversified shareholders can hold bakery shares themselves without paying a takeover premium.

### Novel Transfer Challenge

> [!question] The desalination bid  
> A city wants a private company to build and run a 100 million seawater desalination plant. The bidder puts in **10 million** and borrows **90 million** at 6%. The city pays a fixed fee when the plant works, however much water people use.
>
> - Cash available for debt service: 10 million in a normal year, 5 million in a year with equipment failures.
> - Debt service: 8 million a year. Reserve: 4 million.
> - A traded water company has equity beta 0.7 and D/E of 1.0. Tax is 25% (usable), the safe rate is 5% and the market risk premium is 5%.
>
> The bidder says: "Our owners require 8.5%, using the water company's beta. All risk moves off the city's books."
>
> 1. Can the project survive two failure years in a row?
> 2. What is wrong with the 8.5%?
> 3. If a failure required a one-off 40 million repair, has the risk really moved?
> 4. What should the city ask for before signing?

> [!check]- Answer & Why  
> **1. No, not without new money.** A normal year leaves a cushion of 2. A failure year is short by 3, so the first one reduces the reserve from 4 to 1. The second leaves a **gap of 2**. This assumes no normal year in between to rebuild the reserve.
>
> **2. It copies the peer's borrowing.** The peer has D/E of 1, while this bid has D/E of 9.
>
> - Business beta: 0.7 / (1 + 0.75 × 1) = 0.4
> - Relevered beta: 0.4 × (1 + 0.75 × 9) = 3.1
> - Cost of equity: 5% + 3.1 × 5% = **20.5%**
> - WACC: 0.1 × 20.5% + 0.9 × 6% × 0.75 = **about 6.1%**, compared with 4.9% using 8.5%
>
> Treat these as rough. The formula is unreliable with borrowing this heavy, because lenders now carry real market risk. A water company with variable sales may also be a poor match for a plant paid a fixed fee.
>
> **3. Only partly, at most.** The owners have 10 at stake and can walk away with no further loss if they gave no other guarantee. The other 30 must come from someone: new investors, lenders or the city. If residents cannot go without the water, taxpayers are likely to face much of it.
>
> **4. Reasonable requests:**
>
> - More owners' money, so the bidder carries more of the loss and payments are smaller.
> - A larger reserve, or a binding promise from a financially strong parent to add funds.
> - Failure scenarios with cash shown year by year.
> - A clear statement of who pays for major repairs and what happens if the company fails.
> - A comparison with public delivery that counts the risk taxpayers carry. The city's lower borrowing rate alone does not show that public delivery is cheaper.
>
> **The chapter in one line:** price the risk of the activity, adjust for the actual borrowing, put specific dangers into the cash flows, and then check who pays when cash runs short.
