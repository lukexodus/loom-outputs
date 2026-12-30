## Chapter 8 Synthesis: Industrial Policy and the Full Audit

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Named failure: spillover or coordination"] -->|"can justify"| T["Tool: tariff, import limit, licence, subsidy, credit, export target, guarantee"]

    T --> S["Shield from rivals or special support"]
    T --> I["Incidence: who really pays"]
    T --> B["Budget cost or contingent liability"]

    S --> LP["Weaker pressure to improve"]
    ED["Export discipline: buyer verdict plus home consequence"] --> PR["Pressure to perform"]
    LP -->|"offsets"| PR
    PR --> C["Capability gain: more likely, not certain"]
    AR["Ability to respond"] --> C

    I --> DI["Dearer downstream inputs"]
    T -->|"tariffs can provoke"| RT["Retaliation: lost exports"]

    C -->|"against a counterfactual, in present value"| N["Net national gain or loss"]
    DI --> N
    RT --> N
    B -->|"resources used"| N

    S --> R["Rent"]
    R --> RS["Rent-seeking: strongest when stakes are concentrated"]
    RS --> CAP["Policy capture"]
    CAP --> X["Exit loses credibility"]
    CE["Guarantees and dependent jobs raise cost of ending"] --> X
    X --> SB["Soft budget constraint: rescue expected"]
    SB --> LP
    SB --> B

    B --> D["Debt path: primary balance, r, g"]
    N --> CALL["Call, confidence, what would change it"]
    D --> CALL
    X --> CALL
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Private learning **B:** Learning spillover | The firm that pays to learn captures the gain | Other firms' costs fall without their paying | Subsidising ordinary investment |
| **A:** Spillover **B:** Coordination failure | One firm's action benefits others, so it does too little | Each side gains only if the others also move | Using a per-unit subsidy when the missing piece is joint commitment |
| **A:** Tariff **B:** Production subsidy | The aim or effect is to raise the cost of imports | The aim is to support output without directly raising buyer prices | Calling the tariff free, or forgetting the subsidy's budget cost |
| **A:** Legal remitter **B:** Economic bearer | Asking who sends the money to government | Asking whose price or income changes | "The importer pays, so consumers are safe" (or "foreigners pay it all") |
| **A:** Export growth **B:** Competitiveness | Reporting how much was sold abroad | Testing whether buyers choose it without special support | Reading subsidised exports as proof |
| **A:** Total change **B:** Causal effect | Describing before and after | Comparing with what would have happened otherwise | Crediting policy for a global boom |
| **A:** Target success **B:** Net national gain | Judging the supported industry | Counting effects on everyone, including timing and resources | "Output rose, so it paid" |
| **A:** Transfer **B:** Real loss | Money or value moves between residents | Resources are wasted or valuable trade disappears | Counting every payment as a national loss, or ignoring who was hurt |
| **A:** Rent **B:** Rent-seeking | Naming the extra income | Naming the effort to win or keep it | Missing the resources spent on lobbying |
| **A:** Capture **B:** Soft budget constraint | The decider serves the beneficiary | The firm expects rescue and limits bend | Assuming every bailout proves capture |
| **A:** Sunset date **B:** Credible exit | Reading the written end date | Judging whether all support will actually stop | Missing extensions and replacement tools |
| **A:** Design quality **B:** Measured result | Judging the choice using what was knowable | Judging what actually happened | Letting a lucky outcome excuse a weak design |

### Interleaved Practice Set

> [!question] Problem 1: The steel dividend  
> Imported steel costs 500 per tonne, and domestic steel sells at the same price. A tariff of 100 per tonne is imposed. Foreign exporters cut their pre-tariff price to 470, and domestic steelmakers raise their price to 560. After the tariff, local manufacturers buy 4 million imported tonnes and 6 million domestic tonnes.
>
> A minister says: "Foreigners pay, the Treasury gains, and steelmakers prosper. The country must be better off."
>
> Audit the claim.

> [!check]- Answer & Why  
> **Per imported tonne:** the buyer pays 470 + 100 = 570. Buyers bear 70 and foreign exporters bear 30.
>
| Flow | Amount |
| --- | --- |
| Tariff revenue | 100 × 4m = 400m |
| Part borne by foreign exporters | 30 × 4m = 120m |
| Extra paid by users on imports | 70 × 4m = 280m |
| Extra paid by users on domestic steel | 60 × 6m = 360m |
| Total extra paid by users on tonnes still bought | 640m |
>
> - The 360m raises **no government revenue**. It goes to domestic steel producers, partly as profit and partly to cover any higher costs.
> - Much of the 640m is a transfer. It does not all count as national loss.
> - The 120m borne by foreigners is a possible national gain.
> - Against it, count lost purchases, costlier domestic production, downstream job and output losses, and retaliation.
>
> **Call:** the claim is not established. The net result needs those missing effects. A higher price for steelmakers shows who benefits, not that the country gains.

> [!question] Problem 2: The battery pact  
> A lithium refinery and a battery plant are each unprofitable unless the other is built. The government offers a 4 billion loan guarantee, calls it "free", and sets a five-year sunset. The two projects would employ 8,000 people in one politically important district.
>
> Is there a case for support? What is wrong with the description and the exit plan?

> [!check]- Answer & Why  
> **Failure:** possibly coordination. First check why private contracts, a merger or imports of the missing input cannot solve it.
>
> **Tool:** a guarantee can help both sides commit. It cannot repair a project that stays unprofitable after both are built.
>
> **Not free:** it is a contingent liability. If, for illustration, default risk is 15% and the government loses 60% of the guaranteed amount on default, the expected loss is 4bn × 0.15 × 0.60 = **0.36bn**. The possible loss is larger than this average.
>
> **Exit risk:** concentrated jobs and owners make lobbying likely. A rescue may look cheaper than closure on decision day, and expected rescue weakens cost control.
>
> **Stronger design:**
>
> - Guarantee coverage falls on a published schedule and lapses automatically.
> - Lenders and owners keep part of the loss.
> - Performance tests have stated consequences.
> - Replacement credit, subsidies or tariffs require a fresh, public decision.
> - Worker transition support makes failure survivable.
>
> **Call:** conditional support could be defensible. Five years written on paper does not make the exit credible.

> [!question] Problem 3: Patience has a price  
> A solar programme uses 100 in resources at the end of each of years 1 and 2. It produces gains of 80 at the end of each of years 5, 6 and 7.
>
> 1. Does it pay at discount rate $r = 3\%$? At $10\%$?
> 2. An audit then finds that half of each year's gain would have occurred without the programme. What changes at 3%?

> [!check]- Answer & Why  
> Present value converts a later amount to today's value: $PV = X/(1+r)^t$.
>
| Discount rate | PV of gains | PV of costs | Net |
| --- | --- | --- | --- |
| 3% | 201.1 | 191.3 | **+9.7** |
| 10% | 135.9 | 173.6 | **−37.7** |
>
> Without discounting, gains of 240 exceed costs of 200. That comparison ignores timing.
>
> With half the gains occurring anyway, only the other half is caused by the programme. At 3%, the net result is about 100.5 − 191.3 = **−90.8**.
>
> **Why:** the discount rate can reverse the verdict, and so can the counterfactual. Survival or visible production would reveal neither.

> [!question] Problem 4: The champion's victory lap  
> A government gave 20 firms directed credit and export subsidies. One became world famous, six closed, and 13 still need support. Total exports from the group rose 300%. Public debt is 60% of GDP, the interest rate is 6%, nominal GDP growth is 4%, and the primary balance is zero. The primary balance is revenue minus spending before interest.
>
> The ministry says the policy succeeded and remains affordable. Evaluate both claims.

> [!check]- Answer & Why  
> **Success is unproven.**
>
> - Judge all 20 firms, including closures and dependants, not only the famous one.
> - Export subsidies blur what the sales reveal about competitiveness.
> - A 300% rise is a total change. It needs a credible comparison.
> - Unsupported local firms may be a poor comparison if directed credit drew finance away from them.
>
> **Stable debt is not delivered.** With no other debt changes:
>
> $$
> d_{next} = 0.60 \times \frac{1.06}{1.04} \approx 61.2\%
> $$
>
> The primary surplus needed to hold the ratio at 60% is about $\frac{0.06 - 0.04}{1.04} \times 0.60 \approx 1.15\%$ of GDP.
>
> **Call:** reject "proven success". The debt ratio is rising under the stated conditions, but that alone does not show a crisis or that this programme caused it. Cuts are not automatically the fix, because they can also change GDP and revenue.

### Novel Transfer Challenge

> [!question] The sovereign cloud mandate  
> Government agencies currently buy cloud services for 8 billion a year from foreign providers. A new rule requires them to buy from domestic firms, which charge 25% more for the same service.
>
> Supporters argue:
>
> - Data centres, reliable power and trained engineers will not appear without one another.
> - No tariff or subsidy is involved, so the rule costs nothing.
> - The rule expires after six years.
>
> Agencies would need expensive system changes to switch providers again. Write an audit using **Link → Pay → Path → Trap → Call**. State how sure you are and what would change your mind.

> [!check]- Answer & Why  
> **Link**
>
> - The purchase mandate is protection, like an import limit, even without a tariff.
> - Guaranteed demand could solve a coordination failure between data centres, power and training.
> - It also removes foreign competition for the protected contracts, weakening pressure to improve.
>
> **Pay**
>
> - If quantities stay the same, agencies pay an extra 8bn × 25% = **2bn a year**, or 12bn over six years before discounting.
> - Taxpayers pay through higher taxes or borrowing, or citizens lose other services.
> - The 2bn is not necessarily all national loss. Some may be profit transferred to local firms, while extra resources needed to deliver the service are a real cost.
> - Include switching costs, service quality, power demand on other users and possible retaliation.
>
> **Path**
>
> - The premium worsens the primary balance unless offset.
> - Whether the debt ratio rises also depends on existing debt, $r$, $g$, revenue and GDP effects.
> - Later capability gains must be incremental and discounted.
>
> **Trap**
>
> - Providers gain concentrated rents and have reason to lobby for renewal.
> - Switching costs raise $C_{\text{end}}$, the cost of ending support.
> - The sunset is weak if agencies are locked in.
>
> **Call:** reject the blanket mandate as described. Confidence is **moderate**: the design is weak, but the size of any spillover or coordination gain is unknown.
>
> A limited trial would be stronger:
>
> - Cover only part of government demand, with a declining price premium.
> - Require common data formats and tested ways to switch.
> - Set reliability and cost benchmarks, plus sales to buyers free to choose.
> - End preference automatically for firms that miss them.
>
> **What would change the call:** credible evidence that the mandate creates capability that would not otherwise arise, that other tools cannot create it as cheaply, and that discounted national gains exceed all costs.
