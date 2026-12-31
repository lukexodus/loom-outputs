## Own-Source Revenue and Dependency

### Advance Organizer

**Goal.** Read a simple local income statement, work out how much that local government leans on the National Tax Allotment (NTA), and predict who is hurt most if national tax collections fall.

**Refresher.** In *Slicing the Pool*, the NTA pool was split among provinces, cities, municipalities and barangays, then divided within provinces, cities and municipalities by population, land area and equal shares.

**When to use this.** Use it for any bill, budget fight or political claim about "more funds for LGUs" (local government units).

> [!question] Entry Prediction  
> A rural town receives ₱160 million in NTA. A city receives ₱560 million. National tax collections fall by 10%, so both allotments later fall by 10%. Which government is hurt more? What number are you missing?

> [!check]- Answer & Why  
> You cannot tell from the allotments alone. The city loses more pesos (₱56 million against ₱16 million), but harm depends on how big each loss is **compared with that government's total income**. You need each one's total income. A large loss can be small for a large, self-funded budget.

### Conceptual Why + Worked Example

#### Start with a lot and a shop

Picture a piece of land and a small store. Local government can collect money from both:

- **Real property tax** is a yearly tax on land, buildings and machinery. It is charged on the **assessed value**, which is a set fraction of market value. For land worth ₱1,000,000 assessed at 20%, the taxable amount is ₱200,000. A 2% city rate gives ₱4,000.
- **Local business tax** is a tax on businesses, commonly based on **gross receipts** (total sales before expenses).

Money a local government raises itself through such taxes, fees and its own operations (such as a public market) is **own-source revenue**.

The Constitution (Art. X, Sec. 5) gives each LGU power to create its own revenue sources, **subject to guidelines and limits set by Congress**. Those limits are in the 1991 Local Government Code, and they are not the same for every level.

| Level | Basic real property tax | General business tax |
| --- | --- | --- |
| Province | Levies it, up to 1% | None, only a narrow list of taxes |
| City | Levies it, up to 2% | Yes, with higher ceilings than towns for most taxes |
| Municipality outside Metro Manila | Does not levy it; receives a share of the province's | Yes |
| Barangay | Receives a share | Very limited |

The rate ceilings are 1% of assessed value for provinces and 2% for cities and Metro Manila municipalities. The money is also shared. A province passes 25% of its collections to the barangay where the property sits, gives 40% to the municipality, and keeps 35%. [assessorsoffice.quezoncity.gov.ph](https://assessorsoffice.quezoncity.gov.ph/LevyRPT.php)[dbm](https://www.dbm.gov.ph/wp-content/uploads/2012/03/BB-2.pdf)

So before any mayor or governor makes a single decision, **the rules already give cities more ways to raise money**.

#### See the flow

```mermaid
flowchart TD
    A["National tax collections, three years earlier"] -->|"40 percent share"| B["NTA pool"]
    B -->|"level split and formula"| C["This LGU's NTA"]
    D["Property and businesses located here"] --> E["Own-source revenue"]
    F["Tax powers and ceilings set by Congress"] --> E
    G["Local ordinances and collection"] --> E
    C --> H["Total local income"]
    E --> H
    I["Other national shares and grants"] --> H
```

#### Turn it into one number

The **dependency ratio** is the share of total local income that comes from the NTA:

$$
d = \frac{\text{NTA}}{\text{total local income}} \times 100
$$

This is the part ÷ whole calculation from *Shares, Ratios, and Per-Person Figures*. Total income includes own-source revenue, the NTA and other outside income. It **excludes borrowing**, which must be repaid.

#### Worked example: a town and a city

Both are invented. Figures are in millions of pesos.

| Line on the statement | Municipality M | City C |
| --- | --- | --- |
| Real property tax (local portion) | 8 | 420 |
| Business taxes | 14 | 780 |
| Fees, charges, local enterprises | 10 | 200 |
| NTA | 160 | 560 |
| Other national shares and grants | 8 | 40 |
| Loan received | 30 | 0 |

**Step 1: Sort each line.** The first three lines are own-source. The NTA and grants come from outside. The loan is not income. *Why:* the question is who controls the flow of money, and a loan would make M look less dependent simply because it owes more.

**Step 2: Add total income.** M: $32 + 160 + 8 = 200$. C: $1400 + 560 + 40 = 2000$.

**Step 3: Divide.** M: $160 ÷ 200 = 80\%$. C: $560 ÷ 2000 = 28\%$.

**Step 4: Apply a 10% fall in national collections.** Each LGU's NTA is 40% × national taxes × its slice. If the 40% and the slice stay fixed, a 10% fall in taxes means a 10% fall in NTA. If other income stays the same:

$$
\text{fall in total income} = d \times \text{fall in NTA}
$$

M: $80\% × 10\% = 8\%$ (₱16 million). C: $28\% × 10\% = 2.8\%$ (₱56 million).

**Step 5: Compare the hole with own-source revenue.** M must raise its own collections by $16 ÷ 32 = 50\%$ to fill it. C needs only $56 ÷ 1400 = 4\%$. *Why:* this shows whether the government can realistically repair the damage itself.

**Verdict.** The city loses more pesos, but the town is hurt far more.

A per-person check agrees. If M has 40,000 residents and C has 200,000, own-source revenue is ₱800 per person in M and ₱7,000 in C.

#### Not all LGUs depend equally

Actual Bureau of Local Government Finance figures for 2021 put allotment dependence at 78% for provinces, 75% for municipalities, and 45% for cities. These are group totals, so individual LGUs can sit far above or below them. A Metro Manila city's budget tells you little about a rural town's. [blgf](https://blgf.gov.ph/lgus-post-positive-local-collection-growth-in-fy2021-q1-fy2022/)

This also tests the "bad officials" explanation. Replace a governor with an honest, energetic one. Collection may improve, but the province still has no general business tax. Much of the gap is **structural**.

#### A bigger allotment is not the same as more autonomy

**Fiscal autonomy**, as used here, means being able to raise and direct enough of your own money. **Transfer dependence** means relying on money whose size is largely set elsewhere.

Suppose M's NTA rises from 160 to 220, with everything else unchanged. Total income becomes 260.

|  | Before | After |
| --- | --- | --- |
| Total income | 200 | 260 |
| Dependency ratio | 80% | about 85% |
| Loss from a 10% NTA fall | 16 | 22 |

M has **more to spend**, and much of the NTA can be directed by local choice. But it has **not gained control over how much arrives**, and its exposure is larger.

This mattered with the Mandanas-Garcia ruling. Projections made before 2022 expected dependence to rise from 81 to 87 percent for provinces, 81 to 85 for municipalities, and 43 to 49 for cities. [galingpook](https://galingpook.org/mandanas-ruling/mandanas-ruling-frequently-asked-questions/)

### Faded Example

Province P is invented. Figures are in millions of pesos.

| Line | Amount |
| --- | --- |
| Real property tax (province's portion) | 90 |
| Other provincial taxes | 30 |
| Hospital and other fees | 60 |
| NTA | 1,360 |
| Other national shares and grants | 60 |
| Loan received | 200 |

National collections fall by 12%.

> [!question] Fill in the missing steps
>
> 1. Own-source revenue = 90 + 30 + 60 = **180**
> 2. Total income = ______
> 3. Dependency ratio = ______
> 4. Fall in total income, in percent and pesos = ______
> 5. Required rise in own-source revenue to fill the hole = ______

> [!check]- Answer & Why  
> 2. $180 + 1360 + 60 = 1600$. The loan is left out because it is borrowing.  
> 3. $1360 ÷ 1600 = 85\%$.  
> 4. $85\% × 12\% = 10.2\%$, or ₱163.2 million.  
> 5. $163.2 ÷ 180 ≈ 91\%$. Province P would have to nearly **double** its own revenue. That is very hard to do quickly with a narrow set of taxes and legal rate ceilings.

### Boundary Conditions & Failure Modes

#### The fall arrives late

The NTA uses collections from the third preceding year. When 2020 pandemic collections dropped, the pool fell in 2023, to P820.27 billion from P959 billion, about 14%. [philstar](https://www.philstar.com/business/2022/06/17/2188864/lgu-budget-declining-14-p820-billion-2023)

The lag also gives warning. The 2027 shares, finalized this month, rest on actual 2024 collections. A drop in collections today would show up about three years from now. [businessmirror](https://businessmirror.com.ph/2026/12/30/dbm-finalizes-lgus-27-nta-shares/)

#### Own-source revenue can fall too

The shortcut $d × \text{fall in NTA}$ assumes other income stays put. When both move, use:

$$
\text{change in income} \approx d \times \text{NTA change} + (1-d) \times \text{own-source change}
$$

This version assumes there is no other outside income.

> [!question] Can the less dependent government suffer more?  
> A tourism city has $d = 30\%$. A farm town has $d = 85\%$. In one year the NTA **rises** 10%. The city's own revenue falls 40%, while the town's falls 10%. Who is worse off?

> [!check]- Answer & Why  
> **The city.** City: $0.30 × 10 + 0.70 × (-40) = -25\%$. Town: $0.85 × 10 + 0.15 × (-10) = +7\%$. A low dependency ratio protects against **NTA shocks**, not against every shock. Because of the lag, the NTA can rise while the local economy is collapsing.

#### Other ways the number misleads

- **One-time money**, such as proceeds from selling land, enlarges total income and makes dependence look lower for that year only.
- **Changes in slicing**, such as a city conversion or updated population data, can move one LGU's NTA differently from the national pool.
- **A ratio is not an amount.** A low ratio does not show that residents are well served, and a high ratio does not show that officials are dishonest or lazy.
- **Group figures hide individuals.** Always compute the specific LGU when its statement is available.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: who is hurt most?  
> City X has own-source revenue of ₱900 million, NTA of ₱1,100 million, and a new ₱500 million loan. Town Y has own-source revenue of ₱12 million and NTA of ₱108 million. Neither has other income. National collections fall 20%. Find each dependency ratio, the percentage fall in income, and the rise in own-source revenue needed to fill the hole.

> [!check]- Answer & Why
>
|  | City X | Town Y |
| --- | --- | --- |
| Total income (loan excluded) | 2,000 | 120 |
| Dependency ratio | 55% | 90% |
| Peso loss | 220 | 21.6 |
| Fall in income | 11% | 18% |
| Own-source rise needed | about 24% | 180% |
>
> **Town Y is hurt most.** City X loses about ten times as many pesos, but it has a much larger base of its own. Town Y would need to nearly triple its own collections.

> [!question] Transfer: diagnose a bill  
> A hypothetical House bill raises the local share of national taxes from 40% to 45%. Its sponsor says, "This will finally make our towns fiscally autonomous." A town now has own-source revenue of ₱20 million and NTA of ₱80 million. Test the claim, then name one kind of change that would address dependence more directly.

> [!check]- Answer & Why  
> With the same tax base and slice, NTA becomes $80 × 45/40 = 90$. Total income rises from 100 to 110, and dependence **rises** from 80% to about 82%. A 10% fall in collections now costs ₱9 million instead of ₱8 million.
>
> The bill gives the town **more money**, which may be valuable, but the claim of self-reliance does not follow. A more direct change would widen local tax powers or raise what existing local taxes actually bring in, within Art. X, Sec. 5 and limits set by Congress. Even that helps unevenly: a new tax power yields little where there is little property or business to tax. Also ask who pays the new local tax and whether the sanggunian would pass it.

### Retention Anchors

**Decision triggers**

- "LGUs will get more money" → ask whether own-source revenue also grows.
- "National collections are falling" → compute $d$, then look three years ahead.
- "This LGU loses the most pesos" → divide by its total income before judging.

**Invariants**

- Dependency ratio = NTA ÷ total local income, with borrowing excluded.
- With other income unchanged, the percentage hit equals $d$ times the percentage fall in NTA.
- Taxing powers differ by level.

**Error traps**

- Counting a loan as income.
- Assuming all LGUs depend on the NTA to a similar degree.
- Treating a bigger allotment as greater autonomy.
- Treating high dependence as proof of personal failure.
