## Chapter 4 Synthesis: Appropriations Politics: How Budgets Get Made

This chapter asks four questions about any budget: **who wants it, who pays, who can block it, and what gets left off the page?**

In the formulas below, $b$ is the benefit to one district, $B$ is the total benefit, $C$ is the project's cost, $N$ is the number of districts sharing the bill equally, and $m$ is the full cost of raising each unit of money ($m = 1$ means raising it costs nothing extra).

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Shared national bill"] --> B["Each district counts only its slice"]
    C["Concentrated benefits, diffuse costs"] --> D["Gainers push, payers barely resist"]
    B --> E["Project passes district test but may fail national test"]
    D --> E
    R["Local cost share"] -.->|"moves local test toward national"| B
    E --> F["Logrolling builds a majority"]
    V["Veto points and fallback rule"] --> F
    F --> G["Authorisation: permission"]
    G --> H["Appropriation: legal power to spend"]
    V --> H
    H --> J["Spending can exceed its total value"]
    K["Benefits now, costs later"] --> L["Deficit bias"]
    J -->|"if not fully paid for"| L
    L --> M["Fiscal rule limits a measured number"]
    M --> N["Exits: off-budget moves, relabelling, delay"]
    W["Watchdog"] -.->|"makes dodging costlier"| N
    N --> P["Commitments larger than the headline deficit shows"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| District test vs national test | Will this district want it? ($b > mC/N$) | Is it worth doing? ($B > mC$) | Treating local support as proof of value |
| Authorisation vs appropriation | Is the programme permitted? | Is there legal power to spend? | Announcing a programme as funded when it isn't |
| Common-pool problem vs deficit bias | Are costs pushed onto **other payers**? | Are costs pushed into **later years**? | Fixing one and assuming the other is solved |
| Overall balance vs primary balance | How big is the gap including interest? | How big is it before interest? | Subtracting interest when finding the primary balance |
| Cash grant vs tax break | What is paid out? | What is left uncollected? | Thinking a tax break costs nothing |
| Legal payer vs true bearer | Who hands over the money? | Who ends up worse off? | Believing "employers pay" settles it |
| Lapse vs carry-over fallback | Does spending stop without agreement? | Does last year's budget continue? | Calling carry-over harmless when inflation is eroding it |
| Real saving vs accounting move | Did spending fall or revenue rise? | Did only the label, timing or location change? | Counting a better headline as a better position |
| Fiscal rule vs watchdog | What limit applies? | Who checks and exposes dodges? | Assuming a written limit enforces itself |

### Interleaved Practice Set

> [!question] Problem 1: Three halls, five districts  
> A legislature has 5 districts that share costs equally, with $m = 1.2$. Districts A, B and C each want a hall costing 100 that is worth 90, all of it to the host district.
>
> 1. Does each hall pass the district test? The national test?
> 2. A, B and C bundle all three. What does each gain or lose, and what is the total?
> 3. The bundle passes as an authorising law. Can contracts be signed?
> 4. Would a district still want its own hall, taken alone, if it paid 80% of the cost itself and shared the other 20% equally among all five?

> [!check]- Answer & Why
>
> 1. District: $90 > 1.2 \times 100 / 5 = 24$, so it passes. National: $90 < 120$, so it fails.
> 2. Each member pays a fifth of all three halls: $3 \times 120 / 5 = 72$. Net gain is $90 - 72 = +18$. Districts D and E each lose 72. Total: $3(18) - 2(72) = -90$.
> 3. Not on that law alone. Authorisation is permission; an appropriation is still needed, which is another point where the bundle can be stopped.
> 4. No. It pays $1.2 \times (80 + 20/5) = 100.8$, which is more than 90.
>
> **Why:** logrolling turns three losing projects into a winning coalition. Nobody has to be corrupt. A higher local share makes the district face more of the true cost.

> [!question] Problem 2: Meeting the rule  
> Revenue is 500. Total spending is 560, of which 40 is interest. GDP is 2,000. A rule caps the overall deficit at 2.5% of GDP. The finance minister proposes:
>
> - (a) cutting waste worth 4
> - (b) replacing a cash subsidy of 15 with a tax break of 15 to the same firms
> - (c) moving 12 of road spending to a state company that will borrow with a government guarantee
>
> Find the overall and primary balances. Does the plan meet the rule, and how much has really improved?

> [!check]- Answer & Why  
> **Start:** overall balance $= 500 - 560 = -60$. Primary balance $= 500 - (560 - 40) = -20$. The cap is 50, so the deficit is 10 too high.
>
> - (a) is a real saving of 4, but that is less than half of the 10 needed.
> - (b) changes nothing in the balance: revenue and spending both fall by 15.
> - (c) removes 12 from the measured deficit, but the roads are still built and the government still stands behind the debt.
>
> **Reported deficit:** $60 - 4 - 12 = 44$, which passes. **With the road borrowing counted:** 56, which fails. The only real improvement is 4. A watchdog should report the guarantee next to the headline figure.

> [!question] Problem 3: No budget by the deadline  
> One chamber wants school meals raised from 200 to 230. The other wants them cut in real terms. Inflation is 6%. A new flood programme worth 50 has been authorised. If there is no agreement, last year's appropriations carry over. Pensions are paid under a permanent law: they are now 100, growing 8% a year, while revenue is 500, growing 4% a year.
>
> 1. With no agreement, what happens to meals, floods and pensions?
> 2. Who can better afford to wait on meals?
> 3. What share of revenue do pensions take in 10 years?

> [!check]- Answer & Why
>
> 1. Meals stay at 200, worth $200/1.06 \approx 188.7$ in last year's prices, a real cut of about 5.7%. The flood programme gets nothing, since it was not in last year's appropriations. Pensions continue and keep growing under their law.
> 2. The chamber wanting a real cut, because the fallback delivers one without its doing anything.
> 3. Pensions: $100 \times 1.08^{10} \approx 216$. Revenue: $500 \times 1.04^{10} \approx 740$. The share rises from 20% to about **29%**.
>
> **Why:** find who can block, then what happens if they do. Changing pensions needs a change to the permanent law, not just the yearly budget.

> [!question] Problem 4: The "temporary" tax holiday  
> A bill gives employers in one industrial zone a five-year payroll tax holiday, estimated at 30 a year. The summary says employers will benefit and that savings phased in over 15 years will cover it.
>
> Rewrite the break as spending, say who may gain, and identify what you would not yet count as true.

> [!check]- Answer & Why
>
> - **As spending:** a cheque of 30 a year, about 150 over five years, to employers in the zone.
> - **Who gains:** possibly owners through profits, workers through wages or jobs, landowners through rents, or customers through prices. The name on the break does not settle it.
> - **Politics:** the gains are concentrated and the cost is spread thinly, so expect strong pressure to renew.
> - **Not yet true:** that the holiday will end in year five, that the later savings will happen, or that repeal would raise exactly 30. Behaviour changes, and both promises must survive the moment when keeping them hurts.
>
> **Why:** record the savings as a promise to test, not as money already held.

### Novel Transfer Challenge

> [!question] The cooperative ice plants  
> Ten fishing cooperatives fill a shared fund with equal levies totalling 100 a year. Any 6 can approve a budget. A rule says yearly spending cannot exceed that year's levies.
>
> Six cooperatives each want an ice plant. Bought outright, a plant costs 50. Each is worth 55 in total, all to its host. Buying six at once would break the rule, so they propose leasing each at 10 a year for 7 years, recorded as "rent". Take $m = 1$ and ignore interest and timing.
>
> 1. Will the six vote for the package?
> 2. Is it good for the federation?
> 3. What does the rule catch, and what does it miss?
> 4. What happens if the other four object in year 3?
> 5. Suggest a repair that keeps worthwhile plants possible.

> [!check]- Answer & Why
>
> 1. Yes. Each leased plant costs $10 \times 7 = 70$. Each member pays $6 \times 70 / 10 = 42$ for a plant worth 55, a gain of 13.
> 2. No. Total benefit is $6 \times 55 = 330$ and total cost is $6 \times 70 = 420$, a net loss of 90. The four outsiders each lose 42. Bought outright, each plant would pass the national test ($55 > 50$).
> 3. It catches the 300 upfront purchase. It sees only 60 a year under the lease and misses the 420 commitment. It has pushed a worthwhile project into a costly form.
> 4. Changing next year's budget does not by itself cancel a signed lease. The 60 is locked in, leaving only 40 of each year's levies for everything else.
> 5. Count the full lease at signing, have hosts pay a large share, and either buy plants one at a time or permit openly recorded borrowing for them. At an 80% host share, a member of this package would reject leasing (it pays $56 + 8.4 = 64.4$) but still accept outright purchase ($40 + 6 = 46$).
>
> **Why:** this joins the common-pool problem, a majority coalition, a rule dodge and a hidden commitment. In a real appraisal you would also discount the later payments, which would narrow the gap between leasing and buying.
