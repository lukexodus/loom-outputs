## Chapter 8 Synthesis: Capital Bets: ROI, Fab Theses and Unaided Verdicts

*[Unverified] All companies and figures in the problems are invented for practice. [Inference] The links drawn between units are a synthesis of the completed anchors.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pitch: a money claim"] --> C["Dependency chain: printing, yield, packaging, sales"]
    A["Control and automation"] -->|"change yield, uptime, cost"| C
    DEM["Demand"] --> L["Tightest limit sets units sold"]
    C --> L
    L --> U["Utilization: wafers run vs capacity"]
    K["Capital spent up front"] --> DEP["Depreciation: a book charge"]
    DEP --> W["Cost per good die"]
    U --> W
    C -->|"yield"| W
    L --> CF["Yearly net cash flows"]
    W -.->|"informs margin; leave depreciation out of cash flow"| CF
    K -->|"cash when spent"| NPV["NPV at rate r"]
    CF --> PB["Payback: how soon"]
    CF --> NPV
    NPV --> S["Vary, rank, flip, link, name"]
    PB -->|"check beyond it"| S
    S --> V["Verdict: invest, stage or decline, with confidence and conditions"]
    V -.->|"new evidence"| P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Payback / **B:** NPV | You ask how soon the money returns | You ask whether it beats the alternative at rate $r$ | A fast payback hides a short life or a negative NPV |
| **A:** Depreciation / **B:** Capital spend | Working out book cost per wafer | Building cash flows for NPV | Charging the same machine twice |
| **A:** Utilization / **B:** Yield | Asking how many wafers share the fixed bill | Asking how many dies on a wafer are good | Fixing defects when the real problem is an empty line |
| **A:** Cost per wafer / **B:** Cost per good die | Comparing what it costs to run a line | Comparing what each sellable chip costs | A cheap wafer with poor yield looks like a bargain |
| **A:** Flip point / **B:** Linked scenario | Testing how far one input can move | Two or more inputs share a cause | Each risk passes alone, but together they sink the case |
| **A:** Random noise / **B:** Bias | Readings scatter around a value: averaging helps | Readings are shifted one way: recalibrate | Averaging a biased sensor and trusting the result |
| **A:** Binding limit / **B:** Non-binding limit | Improving it can raise sales | Improving it adds no sales now | Paying for capacity that sits idle |
| **A:** Stage / **B:** Decline | A first payment can answer the open question | The case fails and no affordable test could rescue it | "Staging" that only delays a bad bet |

### Interleaved Practice Set

> [!question] Problem 1: Two inspection stations  
> Both cost $300,000 today. Station A nets $150,000 a year after running costs for **2 years**, then is obsolete. Station B nets $100,000 a year for **5 years**. The rate is 10%. A manager picks A because it pays back first. Do you agree?

> [!check]- Answer & Why  
> **No. Choose B.**
>
> - Payback: A takes 2 years, B takes 3 years.
> - NPV of A: $-300 + 150/1.1 + 150/1.1^2 \approx -39.7$ thousand dollars.
> - NPV of B: $-300 + 100 \times 3.791 \approx +79.1$ thousand dollars.
>
> A returns the $300,000 and nothing more, so it earns none of the required 10%. B is slower to pay back but keeps earning afterward.

> [!question] Problem 2: The half-empty line  
> A line has a yearly fixed bill of $60 million (including depreciation), capacity of 40,000 wafers a year, per-wafer cost of $1,000 and 500 die sites per wafer. The plan assumed 80% utilization and 90% yield. Actual results are 50% and 80%.
>
> 1. Find planned and actual cost per good die.
> 2. You can restore only one: yield or utilization. Which lowers cost more?
> 3. A colleague subtracts depreciation from the NPV cash flows as well as the purchase price. What is wrong?

> [!check]- Answer & Why
>
| Case | Wafers run | Cost per wafer | Good dies | Cost per good die |
| --- | --- | --- | --- | --- |
| Plan | 32,000 | $2,875 | 450 | $6.39 |
| Actual | 20,000 | $4,000 | 400 | $10.00 |
| Restore yield only | 20,000 | $4,000 | 450 | $8.89 |
| Restore utilization only | 32,000 | $2,875 | 400 | $7.19 |
>
> **Restoring utilization helps more**, provided customers will actually buy the extra chips. Otherwise you are only building stock.
>
> The colleague counts the capital twice. In NPV, count it when it is spent. Depreciation is not a second cash payment (tax effects are left out).

> [!question] Problem 3: Two small risks  
> A project costs $10 million today and runs 5 years at 10\% (the five-year discount factors add to 3.791). It sells 200,000 units a year at a $20 margin each, with $1 million of yearly fixed running cost.
>
> 1. Find the base NPV and the unit volume where it crosses zero.
> 2. A rival may add capacity, cutting your volume to 190,000 **and** your margin to $19. Test each change alone, then both.

> [!check]- Answer & Why  
> **Base:** net cash is $3 million a year, so NPV $= 3 \times 3.791 - 10 \approx +1.37$ million dollars.
>
> **Flip point:** about **181,900 units**, only 9% below the base.
>
| Scenario | NPV (million dollars) |
| --- | --- |
| Volume 190,000 only | +0.61 |
| Margin $19 only | +0.61 |
| Both together | **-0.11** |
>
> Each test passes alone, but the linked case fails. The rival is the causal reason to move both together. Rerun the model for this: adding the two separate swings gives about -0.14, which is not the correct result.

> [!question] Problem 4: The uptime upgrade  
> Packaging has two stations in series with no buffer, each rated at 1,000 units a week. Their uptimes are 90% and 80%. Fab supply is 1,000 a week and demand is 800. A controller would raise the 80% to 95%. It costs $500,000, plus $40,000 a year to run. Margin is $50 a unit over 50 weeks. Find the payback.

> [!check]- Answer & Why
>
> - Packaging now: $1000 \times 0.90 \times 0.80 = 720$ a week.
> - Packaging after: $1000 \times 0.90 \times 0.95 = 855$ a week.
> - Sales are limited by demand, so they rise from 720 to **800**, not 855.
> - Net yearly gain: $80 \times 50 \times 50 - 40{,}000 = 160{,}000$ dollars.
> - Payback: $500{,}000 / 160{,}000 \approx$ **3.1 years**.
>
> Counting all 135 extra units of capacity would suggest about 1.7 years. After the upgrade, demand is the binding limit. You still need the equipment's useful life and a discount rate before saying yes.

### Novel Transfer Challenge

> [!question] The light-sensor pitch  
> A maker of optical sensor chips asks for **$6 million today** for automated machines that attach glass fibers to chips. Attachment capacity would rise from 10,000 to 30,000 units a month.
>
> - Wafer supply: 100 wafers a month, 400 die sites each, die area 0.5 cm², claimed defect density 0.4 per cm². Assume $Y = e^{-AD}$.
> - Demand: 15,000 a month signed, 30,000 forecast.
> - Margin $15 a unit. Extra running cost $300,000 a year.
> - Life 4 years at 12% (discount factors add to 3.037). Ignore ramp time, tax, resale value and losses during attachment.
> - Alternative: a small module for $2 million, plus $100,000 a year, adding 6,000 units a month of capacity.
>
> Give your verdict, confidence, binding reason and what would change it.

> [!check]- Answer & Why  
> **1. Find the tightest limit.** Yield is $e^{-0.2} \approx 0.82$, giving about 32,750 good dies a month. Fiber attachment (10,000) binds today.
>
> **2. Value the large purchase.**
>
| Demand case | Extra units a month | NPV (million dollars) |
| --- | --- | --- |
| Signed: 15,000 | 5,000 | **-4.18** |
| Forecast: 30,000 | 20,000 | **+4.02** |
>
> The case rests on unsigned demand. It crosses zero at about **22,600 units a month** of sales.
>
> **3. Test the yield claim.** If defect density is 1.2 rather than 0.4, good dies fall to about 21,950. Even with full forecast demand, NPV becomes about -0.38 million. The flip point is about 1.14 defects per cm².
>
> **4. Value the small module.** On signed demand alone, sales rise by 5,000 a month. Net cash is $800,000 a year and NPV is about **+0.43 million**.
>
> **Verdict: stage.** Buy the small module and decline the large purchase for now.
>
> - **Confidence:** moderate. The first step is positive on signed orders, but its margin of safety is small.
> - **Binding reason:** the large purchase needs demand that is not yet signed.
> - **Before stage two:** require signed orders comfortably above 22,600 a month and measured defect density from production wafers well under 1.1. Then rerun the NPV with the new price, timing and capacity, because these gate numbers come from the all-at-once case.
> - **What would change the call:** signed demand near the forecast, with verified yield, would support expansion. Losing part of the signed 15,000 could turn even the small module negative.
>
> The module can help test production performance, but it cannot create demand. That evidence has to come from customers.
