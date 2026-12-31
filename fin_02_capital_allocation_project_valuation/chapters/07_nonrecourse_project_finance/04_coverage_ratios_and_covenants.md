## Coverage Ratios and Covenants

### Advance Organizer

**Goal:** Given a lender-financed project, compute two cash-cushion ratios and name the **first year** a bad scenario breaks a promise made to the lenders.

**What you already have:**

- **The cash waterfall:** the project company pays its cash out in a fixed priority order, so lenders are served before the owners (the sponsors).
- **Valuing a stream of cash:** discount each year's cash to today, then add the results.

**When to use this:** A separate project company has borrowed on a non-recourse basis, meaning lenders can look to the project's own cash and assets for repayment, within the limits of the loan contract. You want to know whether that cash is enough, **year by year**.

**Four new terms:**

| Term | Plain meaning |
| --- | --- |
| **Cash flow available for debt service (CFADS)** | The cash a year produces that can be used to pay lenders |
| **Debt service coverage ratio (DSCR)** | One year's CFADS compared with that year's loan payment |
| **Loan life coverage ratio (LLCR)** | Today's value of all CFADS up to final repayment, compared with the debt still owed |
| **Covenant trigger level** | A ratio value written into the loan agreement that, if not met, sets off a consequence |

Two supporting words: **debt service** is the interest plus the repayment of borrowed money (**principal**) due in a period. A **covenant** is a promise written into a loan agreement. Failing it is a **breach**.

> [!question] Entry Prediction  
> A toll bridge model reports, for a downside scenario:
>
> - Average DSCR over the four-year loan: **1.26**
> - LLCR: **1.25**
> - Lenders' warning level: **1.20**
>
> Both figures clear 1.20. Can you conclude that the bridge's cash covers the loan payment in every year? Decide before opening.

> [!check]- Answer & Why  
> **No.** In this exact case, year 3 produces only 90 cents of cash for every dollar due.
>
> Both headline figures are kinds of average. A strong year 4 lifts them, but cash that arrives in year 4 cannot pay a bill due in year 3. Printing the average to more decimal places would make it look more precise without making it answer the question.

---

### Conceptual Why + Worked Example

#### Step 1: Build the pot the lenders are paid from (CFADS)

$$
\text{CFADS} = \text{revenue} - \text{cash operating costs} - \text{tax paid} - \text{capital spending} - \text{increase in working capital}
$$

A *decrease* in working capital is added instead.

| Choice | Why |
| --- | --- |
| Use cash, not accounting profit | Lenders are paid with money, not with profit |
| Leave out depreciation | No cash leaves the company when it is recorded |
| Subtract capital spending | Money spent on resurfacing cannot also repay a loan |
| Do **not** subtract interest or repayment | CFADS is the pot those are paid *from*. They go in the bottom of the ratio |

#### Step 2: Test each year (DSCR)

$$
\text{DSCR}_t = \frac{\text{CFADS}_t}{\text{debt service}_t}
$$

Here $t$ is the year. A DSCR of 1.30 means $1.30 of cash for each $1 due. Below 1.00, that year's cash does not cover that year's payment.

#### Step 3: Compare with the triggers

```mermaid
flowchart TD
    A["Forecast one year's CFADS"] --> B["Divide by that year's debt service"]
    B --> C{"DSCR below default level?"}
    C -->|Yes| D["Default breach: a broken loan contract"]
    C -->|No| E{"DSCR below lock-up level?"}
    E -->|Yes| F["Lock-up: owners receive no cash"]
    E -->|No| G["Pass: surplus may go to owners after other waterfall items"]
    D --> H["Record the year, then test the next one"]
    F --> H
    G --> H
```

Lenders set the lock-up level **above** 1.00 so that it acts before the money runs out: spare cash is held in the company while there still is some.

The levels used here, **lock-up below 1.20** and **default below 1.05**, are illustrative. Each loan agreement negotiates its own. A ratio exactly equal to the level passes in this unit.

These limits are part of what comes with borrowing. Debt may carry a lower required return than equity, but it brings fixed payment dates and tripwires, so a low interest rate alone does not make it the cheaper choice.

#### Worked example: Harbour Bridge, stressed

A project company owes **400** (all figures in $ millions) at **10%** interest, repaying 100 of principal each year. The stress scenario combines weaker traffic, some higher costs and a major resurfacing in year 3.

**A. Build CFADS.** Working capital does not change in this case.

| Year | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Revenue | 270 | 255 | 270 | 290 |
| Operating costs | 75 | 85 | 80 | 82 |
| Tax paid | 8 | 10 | 12 | 11 |
| Capital spending | 5 | 10 | **70** | 10 |
| **CFADS** | **182** | **150** | **108** | **187** |

**B. Line up debt service.** Interest is 10% of the balance at the start of each year, so it falls as the loan is repaid.

| Year | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Interest | 40 | 30 | 20 | 10 |
| Principal | 100 | 100 | 100 | 100 |
| **Debt service** | **140** | **130** | **120** | **110** |

**C. Divide, then walk forward in time.**

| Year | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| DSCR | 1.30 | 1.15 | 0.90 | 1.70 |
| Cash left after debt service | +42 | +20 | **−12** | +77 |
| Result | Pass | **Lock-up** | **Default** | Pass on the ratio* |

*A ratio that passes in year 4 does not by itself undo the year 3 default. The loan agreement says what happens after a breach.

- **First breach of any trigger: year 2** (1.15 is below 1.20).
- **First default breach: year 3** (0.90 is below 1.05).

**D. What happens to the money in year 3?** The 20 held back in year 2, or the debt service reserve account, may cover the 12 shortfall, depending on the agreement. The lender can therefore be paid on time while the year 3 DSCR is still 0.90. Under the definition used here, **paying from savings does not repair the ratio**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 360" role="img" style="max-width:100%;height:auto">  
<title>Harbour Bridge DSCR by year against triggers (svg_diagram)</title>  
<text x="60" y="20" font-size="14" fill="currentColor">Stressed DSCR by year (svg_diagram)</text>  
<rect x="90" y="112" width="60" height="208" fill="`#2f6fab`" />  
<rect x="190" y="135" width="60" height="185" fill="`#a86b00`" />  
<rect x="290" y="176" width="60" height="144" fill="`#b23b3b`" />  
<rect x="390" y="48" width="60" height="272" fill="`#2f6fab`" />  
<line x1="60" y1="320" x2="480" y2="320" stroke="currentColor" />  
<line x1="60" y1="118" x2="480" y2="118" stroke="currentColor" stroke-dasharray="2 4" />  
<line x1="60" y1="128" x2="480" y2="128" stroke="currentColor" stroke-dasharray="8 4" />  
<line x1="60" y1="152" x2="480" y2="152" stroke="currentColor" stroke-width="2" />  
<text x="488" y="114" font-size="13" fill="currentColor">average 1.26</text>  
<text x="488" y="133" font-size="13" fill="currentColor">lock-up 1.20</text>  
<text x="488" y="156" font-size="13" fill="currentColor">default 1.05</text>  
<text x="120" y="300" font-size="14" fill="#fff" text-anchor="middle">1.30</text>  
<text x="220" y="300" font-size="14" fill="#fff" text-anchor="middle">1.15</text>  
<text x="320" y="300" font-size="14" fill="#fff" text-anchor="middle">0.90</text>  
<text x="420" y="300" font-size="14" fill="#fff" text-anchor="middle">1.70</text>  
<text x="120" y="340" font-size="13" fill="currentColor" text-anchor="middle">Year 1</text>  
<text x="220" y="340" font-size="13" fill="currentColor" text-anchor="middle">Year 2</text>  
<text x="320" y="340" font-size="13" fill="currentColor" text-anchor="middle">Year 3</text>  
<text x="420" y="340" font-size="13" fill="currentColor" text-anchor="middle">Year 4</text>  
</svg>

The average line sits above both triggers, while two of the four bars fall below at least one of them.

#### Step 4: Look across the whole loan (LLCR)

$$
\text{LLCR} = \frac{\text{present value of CFADS through the final repayment year}}{\text{debt owed today}}
$$

**Why discount at the loan's interest rate?** The 400 owed is exactly the present value of the scheduled loan payments at 10%. Using the same rate on the cash puts both sides on the same footing. The owners' required return answers a different question.

| Year | 1 | 2 | 3 | 4 | Total |
| --- | --- | --- | --- | --- | --- |
| CFADS | 182 | 150 | 108 | 187 |  |
| Divide by | $1.10$ | $1.10^2$ | $1.10^3$ | $1.10^4$ |  |
| Present value | 165.5 | 124.0 | 81.1 | 127.7 | **498.3** |

$$
\text{LLCR} = \frac{498.3}{400} = 1.25
$$

**What it tells you:** over the loan's whole life, the forecast cash is worth about 25% more than the debt.

**What it cannot tell you:** whether the cash arrives in time for each payment. In fact, this LLCR equals an average of the yearly DSCRs, each weighted by the present value of that year's debt service. A shortfall can disappear inside it.

#### How far can cash fall before a trigger?

This is your break-even method applied to a covenant. In the **unstressed** forecast for Harbour Bridge, year 1 has revenue 290, CFADS 196 and DSCR $196/140 = 1.40$.

- The CFADS needed to avoid lock-up is $1.20 \times 140 = 168$.
- CFADS can therefore fall by 28, or **14.3%**.
- If costs, tax and capital spending stay fixed, revenue can fall from 290 to 262, only **9.7%**.

The revenue cushion is smaller than the cash cushion because the other outflows do not shrink with traffic. Holding tax fixed is a simplification: lower tax would soften the fall somewhat.

**In a spreadsheet:** keep each trigger in its own input cell. If the lock-up level is in `B2` and a year's DSCR is in `C10`, then `=IF(C10<$B$2,"BREACH","ok")` can be copied across the years. Show `=MIN(C10:F10)` beside any average.

---

### Faded Example

A solar farm sells power under a purchase contract. Its project company owes **300** at **10%**, repaying 100 a year. In a stress case, the lock-up level is **1.15** and the default level is **1.05**.

| Year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Debt service | 130 | 120 | 110 |
| CFADS | 169 | **?** | 176 |
| DSCR | 1.30 | **?** | **?** |
| Present value of CFADS | 153.6 | **?** | 132.2 |

Year 2 details: revenue 210, operating costs 55, tax paid 9, capital spending 8, and receivables (the only working capital item) rise by 6.

> [!question] Fill the gaps
>
> 1. Find year 2 CFADS.
> 2. Find the DSCR for years 2 and 3.
> 3. Name the first year each trigger is breached, if any.
> 4. Find the LLCR. Does it reveal the problem?

> [!check]- Answer & Why
>
> 1. $210 - 55 - 9 - 8 - 6 = 132$. The rise in receivables is subtracted because those sales have not yet been collected.
> 2. Year 2: $132/120 = 1.10$. Year 3: $176/110 = 1.60$.
> 3. **Lock-up is first breached in year 2**, since 1.10 is below 1.15. **Default is never breached**, since no year is below 1.05. The 12 left after debt service in year 2 stays in the company.
> 4. Year 2 present value is $132/1.10^2 = 109.1$. The total is about 395.0, so LLCR $= 395.0/300 = 1.32$. It does **not** reveal the year 2 lock-up.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Loan agreement defines the ratios differently | Some definitions count reserve balances or earlier retained cash, which changes the result | Read the definition before calculating |
| Tests run every six months on a rolling twelve months | An annual table can hide a weak test period | Model the actual test dates |
| No debt service in a period | DSCR would divide by zero | Do not report a DSCR; check how cash needs are funded |
| CFADS is negative | The ratio is negative and nothing from that year is available to lenders | Report the cash shortfall in money as well |
| Healthy coverage is read as a good investment | Coverage measures the lenders' cushion, not value created for owners | Still compute net present value |
| Non-recourse debt is read as "no public exposure" | A failing concession for an essential service may still lead to a public rescue | Assess the public authority's exposure separately |
| Ratios are quoted to many decimals | The digits rest on forecasts of traffic, costs and timing | Show the scenario and the break-even values |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: water treatment concession  
> A project company owes **300** at **8%**, repaying 100 a year. The owners require a 14% return. Lock-up applies below **1.20** and default below **1.05**.
>
| Year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Revenue | 230 | 260 | 235 |
| Operating costs | 70 | 70 | 80 |
| Tax paid | 9 | 12 | 8 |
| Capital spending | 8 | 4 | 36 |
| Increase in working capital | 0 | 0 | 5 |
| Depreciation | 40 | 40 | 40 |
| Interest | 24 | 16 | 8 |
>
> Find each DSCR, the first breach of each trigger, the average DSCR and the LLCR. Then write a one-sentence conclusion.

> [!check]- Answer & Why  
> **CFADS:** 143, 174, 106. Depreciation is left out because it is not cash. Interest is left out because it belongs in debt service.
>
> **Debt service:** $100+24=124$, then 116, then 108.
>
> **DSCR:** 1.15, 1.50, 0.98.
>
> **Lock-up first breached: year 1. Default first breached: year 3**, with a cash shortfall of 2.
>
> **Average DSCR:** 1.21.
>
> **LLCR at the 8% loan rate:**
>
> $$
> \frac{143/1.08 + 174/1.08^2 + 106/1.08^3}{300} = \frac{365.7}{300} = 1.22
> $$
>
> Using 14% would give about 1.10 and mix the owners' required return into a measure of the lenders' claim.
>
> **Conclusion:** although both summary figures exceed 1.20, this case locks up cash in year 1 and fails to cover debt service from current cash in year 3.

> [!question] Problem 2 (transfer): the acquisition pitch  
> A buyer sets up a new company to acquire a cold-storage warehouse with a non-recourse loan. The pitch says: **"Comfortable coverage of 1.60 times."**
>
> Next year's forecast shows:
>
> - Operating profit before depreciation (often called EBITDA): 96
> - Interest: 60
> - Principal due: 30
> - Tax paid: 8
> - Capital spending: 18
> - Increase in working capital: 4
> - Debt service reserve account balance: 45
>
> (a) How was 1.60 probably calculated, and what is the DSCR? (b) Can the reserve carry two such years? (c) What operating profit before depreciation would give a DSCR of 1.00, holding the other items fixed?

> [!check]- Answer & Why  
> **(a)** The pitch appears to use $96/60 = 1.60$. This ignores tax, capital spending and working capital on top, and ignores principal underneath.
>
> $$
> \text{CFADS} = 96 - 8 - 18 - 4 = 66
> $$
>
>
>
> $$
> \text{DSCR} = \frac{66}{60+30} = 0.73
> $$
>
> **(b)** No. Each year is short by 24, so two years need 48 and the reserve holds 45. This assumes both years are identical and the reserve is not topped up.
>
> **(c)** CFADS must reach 90, so the figure must be $90 + 8 + 18 + 4 = 120$. That is **25% above** the forecast of 96.
>
> **Why it matters:** a ratio's name tells you little until you have checked both its top and its bottom. Ask for the year-by-year table and the loan agreement's definitions.

---

### Retention Anchors

**Decision triggers**

- You see an average DSCR: ask for the **lowest year** and the **first breach year**.
- You see one "coverage" figure: ask what is on top and what is underneath.
- You see a high LLCR: still test every year.

**The procedure**

1. Build CFADS for each period.
2. Add interest and principal for the same period.
3. Divide to get each DSCR.
4. Walk forward in time and mark the first breach of each trigger.
5. Compute LLCR at the loan rate.
6. Report the lowest DSCR, the breach years, any cash shortfall and the LLCR together.

**Invariants**

- DSCR asks: *can this period's cash pay this period's bill?*
- LLCR asks: *is the cash over the remaining loan life worth more than the debt?*
- A trigger can be breached while the lender is still being paid.

**Error traps**

- Treating a healthy average as proof that every year can pay
- Using accounting profit, or operating profit before depreciation, as CFADS
- Leaving principal out of debt service
- Subtracting interest inside CFADS and then counting it again underneath
- Discounting LLCR at the owners' required return
