## Chapter 3 Synthesis: Public Goods, Spillovers, and Subsidies

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Ask two questions: Can non-payers be kept out? Does use leave less for others?"]

    Q -->|"No, No"| PG["Public good"]
    Q -->|"Yes, No"| CL["Club good"]
    Q -->|"No, Yes"| CP["Common-pool resource"]

    PG --> FR["Free-riding"]
    FR --> UF["Worthwhile good goes unfunded"]
    UF --> FIX["Find a way to make beneficiaries pay"]

    CL -->|"uncrowded, but priced"| LT["Useful trips or uses are lost"]
    CL -->|"crowded"| CH["A charge can ration use"]

    CP --> OU["Private gain plus shared damage leads to overuse"]
    OU --> CG["Rules, monitoring, rising penalties"]

    SP["Spillover on outsiders"] --> EC["External cost: too much activity"]
    SP --> EB["External benefit: too little activity"]
    OU -.->|"is a form of"| EC
    EC --> TAX["Corrective tax"]
    EB --> SUB["Corrective subsidy"]

    SUB --> INC["Incidence: less elastic side gets more"]
    INC --> CAP["Lasting gain plus scarce asset: asset price rises"]
    SUB --> ADD["Additionality: how many units are new?"]

    FIX --> AUD["Audit: Name, Count, Trace, Weigh, Stress, Rule"]
    TAX --> AUD
    CAP --> AUD
    ADD --> AUD
    COST["Real cost of raising public money"] --> AUD
```

### Side-by-Side Discrimination Table

| Do not confuse | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Public good** vs **government-provided good** | It passes both tests: non-excludable and non-rival | You are only describing who supplies or pays | Calling anything free from government a public good |
| **Public good** vs **common-pool resource** | One person's use leaves as much for others | Each use leaves less for others | Fixing underfunding when the real danger is overuse |
| **Public good** vs **club good** | Non-payers cannot practically be kept out | They can be kept out | Assuming voluntary funding must fail, or charging where an extra user costs almost nothing |
| **Corrective tax** vs **corrective subsidy** | Outsiders are harmed | Outsiders gain | Encouraging the harm, or discouraging the benefit |
| **Legal recipient** vs **economic beneficiary** | You ask who receives the payment | You ask whose price or income actually improved | Crediting buyers with money that sellers captured |
| **Incidence** vs **capitalisation** | You ask how today's prices split the gain | Expected future gains attach to a scarce asset | Thinking a later buyer of the asset still gets the windfall |
| **Subsidised units** vs **additional units** | You are adding up what the scheme pays out | You are judging what the scheme changed | Making an expensive scheme look cheap |
| **Transfer** vs **lost value** | Money moves from one person to another | Resources are wasted or worthwhile activity is discouraged | Counting the whole subsidy as destroyed, or treating tax money as costless to raise |

### Interleaved Practice Set

> [!question] Problem 1: Cheap power, falling water  
> Farmers pump from one shared underground water supply, and the water level is falling. The government discounts electricity for pumps "to help poor farmers." The discount costs 100 million a year.
>
| Household income fifth (whole population) | Share of discounted electricity used | Taxes paid toward the 100 million |
| --- | --- | --- |
| Bottom | 5% | 8 million |
| Top | 45% | 40 million |
>
> (a) What kind of good is the water? (b) What does the discount do to it? (c) Who comes out ahead between these two fifths?

> [!check]- Answer & Why  
> **(a)** It is a **common-pool resource**. Keeping farmers out is hard, and water one farmer pumps is not there for another.
>
> **(b)** Each farmer already ignores part of the damage that pumping does to neighbours. Cheaper power makes pumping cheaper still, so it **worsens overuse**. The price moves in the wrong direction for an external cost.
>
> **(c)** The bottom fifth gets 5 million and pays 8 million, a **net loss of 3 million**. The top fifth gets 45 million and pays 40 million, a **net gain of 5 million**. This treats the discount received as the gain, which is a first estimate.
>
> The discount may still matter a lot to a poor farmer's budget. That does not mean most of the money reaches the poor. A better design could give poor households support that does not rise with pumping, alongside locally enforced pumping limits.

> [!question] Problem 2: Sort, then choose a tool  
> Name the type of good and the main problem, if any.
>
> 1. A toll bridge that is empty at night.
> 2. The same bridge, jammed at 6 p.m.
> 3. Mosquito fogging across an open neighbourhood, where one home's protection does not reduce another's.
> 4. A flu shot given free at a government clinic.

> [!check]- Answer & Why
>
> 1. **Club good.** A toll can turn away a trip that would cost almost nothing to serve.
> 2. **The bridge is now rival.** It is still excludable, so a peak-hour charge can ration crowded space.
> 3. **Public good.** Residents can wait for others to pay, so voluntary funding may fall short. A compulsory local fee is one option. The government need not do the spraying itself.
> 4. **Not a public good.** A dose used by one person cannot be used by another, and people can be turned away. It does carry an **external benefit**, because it can reduce spread to others. That can justify a subsidy, even though free government provision does not change the good's type.

> [!question] Problem 3: Record uptake  
> A rebate of 400 is offered on electric motor scooters (all amounts in dollars).
>
|  | Before | With rebate |
| --- | --- | --- |
| Seller's price | 4,000 | 4,100 |
| Buyer's net price | 4,000 | 3,700 |
| Scooters sold per year | 1,000 | 1,075 |
>
> Assume the rebate caused these changes. Each **additional** scooter gives outsiders 1,200 in cleaner-air benefit. Raising 1 of public money costs the economy an extra 0.20. The minister says, "All 1,075 rebates were claimed. It works."
>
> Who captures the rebate, what does each new sale cost, and does the scheme pass?

> [!check]- Answer & Why  
> **Trace.** Buyers gain 300 per scooter (75%). Sellers gain 100 (25%).
>
> **Count.** Additional scooters are 1,075 − 1,000 = **75**. Spending is 1,075 × 400 = **430,000**, or about **5,733 per additional scooter**.
>
> **Weigh.**
>
| Item | Amount |
| --- | --- |
| Cleaner air: 75 × 1,200 | +90,000 |
| New buyers valued the scooter below its cost, by 200 on average (half the rebate): 75 × 200 | −15,000 |
| Cost of raising the money: 0.20 × 430,000 | −86,000 |
| **Net** | **−11,000** |
>
> The rest of the 430,000 is a transfer to buyers and sellers, so it is not counted as destroyed value.
>
> **Rule.** It narrowly fails on these numbers. The verdict would reverse if the extra cost of raising money were below about **17.4%** (75,000 ÷ 430,000), or if the rebate produced enough additional sales. Weighing gains to particular buyers more heavily could also change the judgement, but that goal should be stated openly.

> [!question] Problem 4: The rent allowance  
> Students at one campus get a monthly housing allowance of 2,000. Very few new rooms can be built nearby. Rents rise by 1,600 for **all** renters in the area. Buyers of rental buildings expect the allowance to be permanent.
>
> Who gains or loses? What happens to someone who buys a building after the policy is priced in? What evidence could overturn your reading?

> [!check]- Answer & Why
>
> - **Students with the allowance** are 400 a month better off (2,000 − 1,600).
> - **Renters without it** are 1,600 a month worse off.
> - **Current landlords** collect higher rents.
> - **Owners at the time the policy becomes expected** also gain through a higher building price.
> - **A later buyer** pays for those expected rents up front, so gets no comparable windfall. Ending the allowance could then cause that buyer a loss.
>
> **Evidence against this reading:** rents near campus move in line with rents in a similar area without the allowance, or new rooms appear quickly and bring the increase down. The simple elasticity formula should not be applied mechanically here, because only some renters are eligible.

### Novel Transfer Challenge

> [!question] The 80% antibiotic discount  
> A health ministry proposes an 80% discount on **all** antibiotics because "curing infections protects everyone." A course costs 10 (all amounts in dollars), so the government pays 8.
>
> - Courses now: 10 million a year. Forecast with the discount: 13 million.
> - Of the 3 million extra courses, 1 million treat bacterial infections that would have gone untreated. The other 2 million are for colds and other illnesses that antibiotics cannot cure.
> - Each appropriate extra course gives others a benefit of 30 through less transmission.
> - **Every** extra course imposes a cost of 6 on others by encouraging drug resistance.
> - Raising 1 of public money costs an extra 0.20.
>
> (a) What shared resource is at risk? (b) What does each additional *useful* course cost the budget? (c) Compare the net spillover with the funding loss. (d) Redesign the scheme and name one way it could be gamed.

> [!check]- Answer & Why  
> **(a)** The **effectiveness of antibiotics** behaves like a common-pool resource. It is hard to shield others from one person's effect on it, and misuse leaves less effectiveness for later patients.
>
> **(b)** Spending is 13 million × 8 = **104 million**. Only 1 million courses are both new and useful, so that is **104 per additional useful course**.
>
> **(c)**
>
> - Transmission benefit: 1 million × 30 = +30 million
> - Resistance cost: 3 million × 6 = −18 million
> - Net spillover: **+12 million**
> - Funding loss: 0.20 × 104 million = **20.8 million**
>
> The spillovers alone do not cover the funding loss. This is not yet a full account. Large health gains to patients who were too short of cash to buy treatment could change the verdict, so you would need evidence on them. Purchases for colds should not be assumed valuable just because people were willing to pay.
>
> **(d)** A sensible redesign ties support to **a test or qualified diagnosis showing a bacterial infection**, and perhaps targets patients who cannot afford treatment. It could be gamed by prescribers recording false diagnoses, so it needs random audits and penalties that rise for repeat abuse. Testing and checking cost money, which must also be counted.
>
> **Also trace the money.** If a drug seller has price-setting power, it may raise its price and capture part of the discount. Monitor the pre-discount price.
>
> **The chapter lesson:** finding a spillover does not justify subsidising every unit. Aim the price at the activity that actually helps outsiders.
