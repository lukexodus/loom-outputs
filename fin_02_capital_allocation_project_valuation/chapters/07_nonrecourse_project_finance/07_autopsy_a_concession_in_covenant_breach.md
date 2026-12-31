## Autopsy: A Concession in Covenant Breach

### Advance Organizer

**Position:** Chapter 7 of 9 (Non-Recourse Project Finance), unit 55 of 62.

**Problem solved:** A project loan has failed. You need to say which number broke first, what happened next, and who lost how much.

**Prerequisite refreshers**

- **The contract web:** A special purpose vehicle (SPV, a company created only to own one project) uses contracts to pass particular risks to other parties, and any risk not passed on stays inside it.
- **High leverage:** Heavy borrowing raises the owner's percentage return when cash arrives as forecast and magnifies the damage when it does not.
- **Outside view:** Check a project's own forecast against what actually happened on similar past projects.

**Spiral links:** This replays the failure pattern of *Wreck 3: The Toll Road That Came Back* and applies *What Must Be True?* to it. All figures are illustrative, constructed for this replay.

| Working term | Meaning |
| --- | --- |
| Sponsor | The owner who created the SPV and put in its equity |
| Senior lenders | Lenders first in line to be paid |
| CFADS | Cash flow available for debt service: cash left after operating costs and tax |
| Debt service | One year's interest plus loan repayment |
| DSCR | Debt service coverage ratio: CFADS ÷ debt service |
| Reserve (DSRA) | Debt service reserve account: cash set aside to cover a gap |
| Lock-up | Below a set DSCR, the owner receives no cash |
| Covenant breach | A broken promise in the loan agreement, possible even when every payment is made |

| New concept | Meaning |
| --- | --- |
| **Ramp-up shortfall** | The gap between forecast and actual cash in the early years, while drivers are still adopting the road |
| **Lender step-in and restructuring** | Lenders take control of the troubled company, then rewrite the debt to fit the cash that exists |
| **Loss allocation** | The split of lost value between owners and lenders |

#### Case file ($ millions unless stated)

- A toll road costs $1,000m, funded by **$775m of senior debt at 6%** and **$225m of sponsor equity**. The cost includes a $35m reserve.
- The government grants a concession (the right to collect tolls) for **30 operating years**. The loan runs for 20.
- The loan is non-recourse: lenders can claim the SPV's assets and cash, not the sponsor's other property.
- The road opens on time and on budget.
- Each 1,000 vehicles per day produces $1.4m of annual revenue. Operating costs and tax are held at $28m a year for simplicity.
- Lock-up applies below a DSCR of **1.20**. Covenant breach applies below **1.05**.

> [!question] Entry Prediction  
> Forecast traffic in year 1 is 70,000 vehicles a day. Actual traffic is 45,000. Year 1 debt service is $50m.
>
> Commit to two answers. In which year is a loan payment first actually missed: 1, 2, 3 or never? Can the senior lenders lose money?

> [!check]- Answer & Why  
> **Year 3, and yes.** Year 1 cash covers only 70% of debt service, but the reserve fills the gap in years 1 and 2. A reserve buys time without creating traffic. Lenders are first in line for the project's cash, but that cash can be worth less than what they are owed.

---

### Concrete-to-Abstract Model

#### 1. Concrete: the forecast meets the road

| Year | Vehicles per day, forecast / actual | CFADS, forecast / actual | Debt service | DSCR, forecast / actual |
| --- | --- | --- | --- | --- |
| 1 | 70,000 / 45,000 | 70 / 35 | 50 | 1.40 / **0.70** |
| 2 | 80,000 / 50,000 | 84 / 42 | 60 | 1.40 / **0.70** |
| 3 | 90,000 / 55,000 | 98 / 49 | 70 | 1.40 / **0.70** |
| 4 onward | 90,000 / 60,000 | 98 / 56 | 70 (years 4–20) | 1.40 / **0.80** |

The loan uses **sculpted repayment**: payments were shaped to the forecast so that DSCR equals 1.40 every year. The figure of 1.40 was precise, but it was only as accurate as the traffic forecast behind it.

Year 1 traffic was 36% below forecast, while CFADS was **50%** below. Costs did not fall with traffic, so the whole revenue loss came out of the smaller cash figure.

#### 2. Representational: the failure chain

```mermaid
flowchart TD
    A["Year 1 traffic: 45k against 70k forecast"] --> B["Revenue: 63 against 98"]
    B --> C["CFADS: 35 against 70"]
    C --> D["DSCR: 0.70 against 1.40"]
    D --> E["Lock-up: owner receives nothing"]
    D --> F["Covenant breach: lenders gain step-in rights"]
    C --> G["Reserve: 35 to 20 to 2 to 0"]
    G --> H["Year 3: payment default, 19 missed"]
    F --> I["Lender step-in"]
    H --> I
    I --> J["Restructuring"]
    J --> K["Loss allocated: owner first, then lenders"]
```

#### 3. Abstract: the invariant

Let $V$ be the present value of the cash the project can actually produce, and $C$ the amount lenders are owed. Assume lenders can reach all of that cash and ignore legal costs.

$$
\text{Lender loss} = \max(0,\; C - V)
$$

$$
\text{Owner's remaining value} = \max(0,\; V - C)
$$

Debt is a fixed promised claim and equity is the residual (whatever is left). A fall in $V$ therefore consumes the owner's cushion first. Lenders lose once the cushion is gone.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the full autopsy

**Step 1. Find the number that broke first.**

Traffic broke first. Revenue, CFADS, DSCR and the reserve failed as consequences. Construction was not the cause: the road opened on time and on budget.

Now ask what must be true. In a mature year, paying $70m of debt service requires $98m of revenue ($70m plus $28m of costs), or **70,000 vehicles a day**. Avoiding lock-up requires CFADS of $1.20 \times 70 = 84$, or **80,000 vehicles**. The road settled at 60,000.

*Why:* This separates the load-bearing assumption from its symptoms. An outside view would have challenged it: if comparable roads had opened at 75% of forecast (an illustrative reference class), year 1 DSCR would have been only 0.91.

**Step 2. Run the reserve and the loan balance forward.**

| Year | Owed at start | Interest at 6% | Paid from CFADS | Paid from reserve | Owed at end | Reserve left |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 775.1 | 46.5 | 35 | 15 | 771.6 | 20 |
| 2 | 771.6 | 46.3 | 42 | 18 | 757.9 | 2 |
| 3 | 757.9 | 45.5 | 49 | 2 | **752.4** | 0 |

Year 3 requires $70m and only $51m is paid, so **$19m is missed**.

*Why:* The amount owed at the end of year 3, $C \approx 752$, is the claim to be settled. The covenant was breached in year 1, but in this case the lenders wait, using neither their control rights nor any demand for early repayment until cash actually runs out.

**Step 3. Step in.**

A **direct agreement** (a contract among government, SPV and lenders) gives lenders time to take control and fix the company before the government can cancel the concession. They can replace managers or the operator, or take over the sponsor's shares.

*Why:* A road cannot be moved or sold for another use. Its value to lenders lies in collecting tolls under a live concession, so keeping it operating protects what they can recover.

**Step 4. Decide whether the problem is temporary.**

The loan life coverage ratio (LLCR) divides the present value of CFADS remaining within the loan's term by the debt outstanding. For years 4–20 at 6%:

$$
\text{LLCR} = \frac{56 \times 10.477}{752} = \frac{587}{752} = 0.78
$$

Here 10.477 is the sum of the 17 year-by-year discount factors.

*Why:* An LLCR below 1 means the cash inside the loan's term cannot repay it at its current rate. This is more than a ramp-up delay: the long-run traffic level is also too low. Waiting will not repair the loan.

**Step 5. Value what exists and allocate the loss.**

The concession has 27 years left. Because the road has proved weaker and less certain, assume the required return on its cash is now 8%. The 27 discount factors at 8% add to 10.935.

$$
V_{\text{actual}} = 56 \times 10.935 = 612
$$

$$
V_{\text{forecast}} = 98 \times 10.935 = 1{,}072
$$

The lenders' loss is $752 - 612 = 140$. Of the $459m fall in value (from unrounded figures), the owner's forecast cushion of $319m absorbs the first part and lenders absorb the remaining $140m.

**Where the lost value landed, in $ millions (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Loss allocation between owner and lenders (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<rect x="110" y="50" width="160" height="78" fill="`#b7dfb9`" stroke="`#1f5f2a`" />  
<rect x="110" y="128" width="160" height="182" fill="`#b9d3f0`" stroke="`#1d4273`" />  
<text x="190" y="93" text-anchor="middle" font-size="14" fill="`#111111`">Owner's cushion 319</text>  
<text x="190" y="224" text-anchor="middle" font-size="14" fill="`#111111`">Lender claim 752</text>  
<rect x="390" y="128" width="160" height="34" fill="`#f6c1bb`" stroke="`#8f2318`" stroke-dasharray="5 3" />  
<rect x="390" y="162" width="160" height="148" fill="`#b9d3f0`" stroke="`#1d4273`" />  
<text x="470" y="150" text-anchor="middle" font-size="14" fill="`#111111`">Lender loss 140</text>  
<text x="470" y="241" text-anchor="middle" font-size="14" fill="`#111111`">Lenders recover 612</text>  
<text x="470" y="100" text-anchor="middle" font-size="14" fill="`#111111`">Owner's value: 0</text>  
<line x1="90" y1="128" x2="570" y2="128" stroke="`#111111`" stroke-width="1.5" stroke-dasharray="7 4" />  
<text x="330" y="120" text-anchor="middle" font-size="12" fill="`#111111`">Claim line 752</text>  
<line x1="90" y1="310" x2="570" y2="310" stroke="`#111111`" stroke-width="1.5" />  
<text x="190" y="334" text-anchor="middle" font-size="14" fill="`#111111`">Forecast value 1,072</text>  
<text x="470" y="334" text-anchor="middle" font-size="14" fill="`#111111`">Actual value 612</text>  
<text x="330" y="360" text-anchor="middle" font-size="12" fill="`#111111`">Both valued at end of year 3, at 8%</text>  
</svg>

**Step 6. Restructure.**

- **New loan:** Size it on actual cash at a DSCR of 1.40, giving debt service of $56 / 1.40 = 40$. Repaid over years 4–25 at 6%, this supports **$482m**. Five concession years remain afterward as a safety tail.
- **Debt for shares:** The other $270m of the claim is cancelled, and lenders receive all the shares in exchange.

| What lenders now hold | Value |
| --- | --- |
| New loan (assumed worth its face amount at 6%) | 482 |
| Shares: $612 - 482$ | 130 |
| **Total** | **612** |

*Why:* $270m of debt was cancelled, but the loss is $140m because the shares are worth $130m. Relabelling debt as shares changes the slices, not the size of the pie.

#### Who lost what

| Party | Outcome |
| --- | --- |
| Sponsor | Invested $225m, received no distributions and lost its shares: **100% of equity lost** |
| Senior lenders | Owed $752m, hold value of $612m: **$140m lost, about 19%** |
| Builder and operator | Paid for their work in this case |
| Road users | The road remains open |

If a sponsor's affiliate had earned a construction profit, the sponsor group's net loss would be smaller than $225m. The equity investment would still be wiped out.

#### Misconception repair: "Senior lenders cannot lose money"

**Why it sounds right:** Senior lenders are paid first and have a reserve, covenants and control rights.

**Why it is false:** These protections govern *order, warning and control*. None creates traffic. Non-recourse terms also stop lenders from collecting the gap from the sponsor's other property.

**A harder version:** "Stretch the loan and every dollar still comes back." Suppose the whole $752m is rescheduled over 27 years at 5\%. The annual payment is about $51.4m, which the $56m of CFADS can cover. All principal is repaid, but at the 8% required return the payments are worth only:

$$
51.4 \times 10.935 = 562
$$

The loss is about **$190m**. It is larger than in Step 6 because the owner keeps the leftover cash and the tail. Repaying the face amount is different from repaying its value.

**Precision warning:** The $140m depends on the 8\% assumption. Discounting all 27 years of actual cash at 6\% gives a value of $740m and a loss of only about $12m. Always state the rate beside the loss.

#### Faded practice: a toll bridge

A bridge costs $600m, funded by $459m of debt and $141m of equity. Debt service is $40m a year and the reserve holds $20m. Actual CFADS is $28m, $32m and $36m in years 1–3, then stays at $36m. Year 1 is done for you: DSCR is $28 / 40 = 0.70$, the reserve pays $12m, and $8m remains.

> [!question] Complete the autopsy
>
> 1. When is a payment first missed, and by how much?
> 2. At the end of year 3, lenders are owed $423m. Cash continues for 25 more years, and the 25 discount factors at 8\% add to 10.675. Find $V$.
> 3. Allocate the loss between owner and lenders.
> 4. Forecast CFADS was $56m. How much of the fall in value did the owner's cushion absorb?

> [!check]- Answer & Why
>
> 1. **Year 3, short by $4m.** Year 2 needs $8m from the reserve, which pays in full and leaves zero. Year 3 has only $36m against $40m.
> 2. $V = 36 \times 10.675 = 384$.
> 3. The owner's remaining value is zero, so all $141m invested is lost. Lenders lose $423 - 384 = 39$. They can receive no more than the bridge's cash is worth.
> 4. Forecast value is $56 \times 10.675 = 598$. The cushion was $598 - 423 = 175$. Of the total fall of about $214m, the cushion absorbs $175m and lenders absorb $39m.

---

### Exit Check (Production & Transfer)

> [!question] Explain the chain  
> Explain why a project can be in covenant breach for two years without missing a payment, and why its lenders might then take control instead of letting the concession be cancelled.

> [!check]- Answer & Why  
> A covenant tests coverage produced by the project's cash. A payment default tests whether lenders actually received their money. A reserve can fill the gap, so DSCR stays below the covenant level while payments are still made in full. Each draw shrinks the protection.
>
> Lenders take control because the asset's value to them depends on continued toll collection. Step-in preserves that cash and creates room to restructure. It does not by itself restore lost value.

> [!question] Transfer: a cargo terminal  
> A non-recourse terminal was forecast to produce $55m of CFADS a year. It produces $40m and is expected to continue at that level for 15 years. Debt service is $39m and lenders are owed $300m. The 15 discount factors at 8% add to 8.559. Use the same lock-up and breach levels as the toll road.
>
> 1. Is there a lock-up, covenant breach or payment default?
> 2. What do lenders and owner each lose in value?
> 3. A colleague says, "Lenders can step in, so they must be losing money." Is that correct?
> 4. What annual CFADS must be true for lenders to be fully covered in value?

> [!check]- Answer & Why
>
> 1. DSCR is $40 / 39 = 1.03$. It is below 1.20 and 1.05, so there is **lock-up and covenant breach**. It is above 1.00, so there is **no payment default** in a year with these cash flows.
> 2. $V = 40 \times 8.559 = 342$, which exceeds the $300m claim. **Lender loss is zero.** Forecast value was $55 \times 8.559 = 471$, so the owner's cushion falls from $171m to $42m, a loss of about $129m on the rounded figures.
> 3. **No.** Step-in rights arise from a broken loan promise. Value loss depends on whether $V$ is below $C$.
> 4. $300 / 8.559 = 35$. About **$35m a year** for all 15 years covers the claim in value. It would not cover the $39m scheduled payment, so the timing of repayments would have to change.

---

### Retention Anchors

**Core primitives**

- **Ramp-up shortfall:** early actual cash below forecast. Test separately whether the long-run level is also lower.
- **Step-in:** a change of control. **Restructuring:** a change to the debt's terms and claims.
- **Loss allocation:** owner first, lenders once the cushion is exhausted.

**Causal edges**

- Demand below forecast → CFADS falls → coverage falls → lock-up and breach → reserve drains → payment default.
- Fixed costs → cash falls by a larger percentage than revenue.
- $V < C$ → lender loss, however the claim is relabelled or rescheduled.

**Boundary conditions**

- A covenant breach is not a payment default, and neither one measures the size of a loss.
- A temporary shortfall may need only time. A permanent one can require cancelling part of the debt.
- $\max(0, C - V)$ assumes lenders can reach all the project's cash. Legal costs, delay or loss of the concession can make recovery lower.
- "Senior" means first in line, not guaranteed to be repaid.

**Diagnostic question:** What traffic, cash flow and discount rate must be true for each claim to be worth what its holder was promised?
