## Chapter 3 Synthesis: Decision Rules, Uncertainty and Optimism

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Cash flows with vs. without the project<br/>(including end-of-life costs)"] --> B["Discount at the project's required return"]
    OV["Outside view:<br/>record of similar projects"] -->|adjusts forecasts and weights| A
    B --> C["NPV: value created"]

    A --> PB["Payback / discounted payback:<br/>time to recover"]
    C -->|rate where NPV = 0| IRR["IRR: compare with required return"]

    C --> CH{"What kind of choice?"}
    CH -->|one project| ACC["Accept if NPV > 0"]
    CH -->|either A or B| NPVW["Highest NPV<br/>(check the extra step)"]
    CH -->|repeating job, unequal lives| EYV["Equal yearly value"]
    CH -->|fixed budget| SET["Feasible set with<br/>highest total NPV"]

    C --> SEN["Sensitivity:<br/>which input matters?"]
    SEN --> BE["Break-even:<br/>how far can it move?"]
    BE --> SC["Scenarios:<br/>what moves together?"]
    OV -->|how often was break-even cleared?| BE

    SC --> FL{"Can new information<br/>change a later action?"}
    FL -->|yes| RO["Real option:<br/>value the decision tree"]
    FL -->|no| NO["No option value to add"]

    ACC --> V["Verdict: decision, value, driver,<br/>what must be true, next action"]
    NPVW --> V
    EYV --> V
    SET --> V
    RO --> V
    NO --> V
    PB -.->|supporting check only| V
    IRR -.->|supporting check only| V
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode |
| --- | --- | --- | --- |
| **NPV** vs. **payback** | You need to know the value created | You need to know how fast the cash comes back | A fast project with a large late cost looks safe |
| **Simple** vs. **discounted payback** | You want a rough count of cash recovery | Recovery must include the required return | Adding raw cash and calling it discounted |
| **NPV** vs. **IRR** | You are choosing between projects | You want the break-even discount rate | A small project with a high rate beats a more valuable one |
| **NPV** vs. **equal yearly value** | The choice happens once | The job repeats and lives differ | Comparing one short purchase with one long one |
| **Profitability index** vs. **set comparison** | You want a first guess under one budget limit | Projects are lumpy or linked | Leaving a gap in the budget that costs value |
| **Sensitivity** vs. **scenario** | You want one input's effect | Several inputs share a cause | Calling the worst single row the worst case |
| **Break-even** vs. **outside view** | You want to know how much error is tolerable | You want to know how common that error is | Calling a margin "comfortable" without any track record |
| **Scenarios** vs. **real option** | Outcomes differ but your actions stay fixed | You can act after learning the outcome | Keeping bad branches you could refuse, or claiming a choice you don't have |

### Interleaved Practice Set

> [!question] Problem 1: The fast favourite  
> A firm has ₱100m to spend and requires 10%. Each project can be bought only once and cannot be split. All figures are in ₱ millions.
>
| Project | Cost now | Yearly inflow | Years | Approx. IRR | NPV at 10% |
| --- | --- | --- | --- | --- | --- |
| A | 60 | 32 | 3 | 28% | 19.6 |
| B | 50 | 18 | 5 | 23% | 18.2 |
| C | 50 | 17 | 5 | 21% | 14.4 |
>
> A manager says, "Fund A. It has the highest IRR and the fastest payback."
>
> 1. What should be funded?
> 2. You then learn that B needs a ₱10m removal payment at the end of year 5. What happens to B's payback, B's NPV and your choice?

> [!check]- Answer & Why  
> **1. Fund B and C.** Nothing else fits alongside A, so compare A alone (NPV 19.6) with B + C (cost 100, NPV 32.7). A's higher rate and quicker payback (about 1.9 years) do not make up the lost value.
>
> **2. Payback stays at about 2.8 years**, because the new cost arrives after that date. B's present value of removal is 10 ÷ 1.1⁵ = 6.2, so its NPV falls to **12.0** and its IRR falls too. B + C is now worth **26.5**, which still beats A.
>
> **Blends:** rationing, IRR ranking, payback's blind spot.

> [!question] Problem 2: A comfortable margin?  
> A project costs ₱200m now and is forecast to bring in ₱60m a year for 5 years. The required return is 10% (sum of the discount factors = 3.791).
>
> In 20 similar past projects, the typical actual cash flow was 85% of forecast. Only 8 of the 20 reached at least 88%.
>
> 1. Find the base NPV and the break-even yearly cash flow.
> 2. Apply the outside view. What changes?
> 3. The team says, "Discounted payback is within 5 years, so we're fine." Respond.

> [!check]- Answer & Why  
> **1.** NPV = 60 × 3.791 − 200 = **+27.5**. Break-even cash flow = 200 ÷ 3.791 = **52.8**, which is about 88% of forecast.
>
> **2.** Adjusted cash flow = 60 × 0.85 = 51. NPV = 51 × 3.791 − 200 = **−6.7**. The decision flips. Only 8 of 20 similar projects (40%) cleared roughly the level needed.
>
> **3.** The claim uses the unadjusted forecast, where discounted payback is about 4.3 years. At 51 a year, the project **never reaches discounted payback** within its 5 years.
>
> **Blends:** break-even, optimism bias, discounted payback. A 12% margin sounds roomy until you compare it with the record.

> [!question] Problem 3: Two pumps  
> A water job will continue indefinitely. Assume each pump can be replaced on the same terms. The required return is 10%.
>
> - **Pump X:** costs ₱30m, saves ₱22m a year, lasts 2 years.
> - **Pump Y:** costs ₱60m, saves ₱20m a year, lasts 5 years.
>
> A memo chooses Y because its NPV is higher. Do you agree?

> [!check]- Answer & Why  
> **No. Choose X.**
>
|  | NPV of one purchase | Sum of discount factors | Equal yearly value |
| --- | --- | --- | --- |
| X | 8.2 | 1.736 | **4.7** |
| Y | 15.8 | 3.791 | **4.2** |
>
> Y's larger NPV covers 5 years of service, while X's covers only 2. On the same time basis, X adds more each year.
>
> IRR also favours X here (about 30% against 20%), but that agreement is not the reason to choose it. If the job happened only once and then ended, the repeating-job logic would no longer apply.
>
> **Blends:** unequal lives, choosing the right rule, boundary conditions.

> [!question] Problem 4: Pay to find out  
> A ₱10m pilot today reveals demand in one year. A full build would then cost ₱100m. The later cash flows, valued at year 1, are ₱160m if demand is strong and ₱70m if it is weak. The required return is 10%.
>
> The alternative is to skip the pilot and commit now to building in one year.
>
> 1. Compare the two plans if strong demand has a 50% chance.
> 2. Similar projects suggest the chance is really 30%. Compare again.

> [!check]- Answer & Why  
> With the pilot, you build only if demand is strong. Weak demand gives 0, not 70 − 100 = −30.
>
| Chance of strong demand | Pilot, then decide | Commit now |
| --- | --- | --- |
| 50% | (0.5 × 60) ÷ 1.1 − 10 = **+17.3** | (115 − 100) ÷ 1.1 = **+13.6** |
| 30% | (0.3 × 60) ÷ 1.1 − 10 = **+6.4** | (97 − 100) ÷ 1.1 = **−2.7** |
>
> The pilot is better in both cases. At 50%, its advantage is about 3.6 after paying for it. At 30%, it turns a rejected plan into a worthwhile one.
>
> Still show the outcomes separately: at today's value, strong demand gives about +44.5 and weak demand gives −10.
>
> **Blends:** staged investment, outside view, scenarios.

### Novel Transfer Challenge

> [!question] The fish-port cold store  
> A private operator proposes to build a cold store at a town's fish port for ₱100m. It will run it for 4 years, then pay ₱12m to refurbish it before handing it back. The town guarantees that the operator's yearly net cash flow will be at least ₱30m, paying any shortfall itself.
>
| Demand case | Yearly cash before guarantee | Operator's weights | Record of similar ports |
| --- | --- | --- | --- |
| High | 45 | 50% | 20% |
| Middle | 35 | 40% | 40% |
| Low | 15 | 10% | 40% |
>
> Use 10% for all values (4-year sum of discount factors = 3.170; year-4 discount factor = 0.683).
>
> The pitch says: "The high case earns an IRR of about 26%, the middle case pays back in under 3 years, and the private side takes the risk."
>
> Assess the pitch and give the town a verdict.

> [!check]- Answer & Why  
> **Rebuild the operator's value, scenario by scenario.** The refurbishment has a present value of 12 × 0.683 = 8.2.
>
| Case | Operator NPV with guarantee | Town's payment, present value |
| --- | --- | --- |
| High | +34.4 | 0 |
| Middle | +2.7 | 0 |
| Low | −13.1 | 47.5 |
>
| Weighted result | Operator's weights | Record weights |
| --- | --- | --- |
| Operator NPV | **+17.0** | **+2.7** |
| Town's expected guarantee cost | **4.8** | **19.0** |
>
> **Assess the pitch**
>
> - The 26% IRR describes only the high case, which the record puts at 20%.
> - Payback in the middle case says nothing about the low case or the value created.
> - The risk claim is wrong in an important way. In the low case, the guarantee moves 47.5 of present value from the town to the operator. Without it, the operator's record-weighted NPV would be about **−16.3**.
>
> **Verdict**
>
> - **Decision:** do not sign on these terms yet.
> - **Value:** the expected guarantee cost is about ₱19m, not ₱4.8m. In the low case it is ₱47.5m.
> - **Driver:** how likely low demand is, and where the floor is set.
> - **What must be true:** the public benefits must justify the cost, and the town must be able to afford the low-case payments.
> - **Next action:** test the demand evidence, price a lower floor, and ask whether building in stages could let the town learn demand before committing to full size.
>
> **What these numbers cannot settle:** they do not measure the public benefits, so they cannot show the cold store is a bad idea. A lower floor may also make the operator walk away. The staged design has value only if it has a clear trigger, a known cost and a real right to stop.
