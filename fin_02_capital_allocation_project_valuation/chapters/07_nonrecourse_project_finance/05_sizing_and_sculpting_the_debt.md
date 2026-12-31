## Sizing and Sculpting the Debt

### Advance Organizer

**Goal.** Work out the largest loan a project's cash flows can support, shape the yearly repayments to fit that cash, and spot when an optimistic forecast has made the loan bigger.

**What you need first.**

- **Coverage ratios and covenants:** the debt service coverage ratio (DSCR) is one year's cash flow available for debt service (CFADS) divided by that year's interest plus repayment. The loan life coverage ratio (LLCR) compares the value today of CFADS over the loan years with the debt outstanding.
- **Compounding:** money growing at rate $i$ for $t$ years is multiplied by $(1+i)^t$, so dividing by $(1+i)^t$ brings a future payment back to today.

We need DSCR first because sizing a loan is **DSCR run backwards**.

**When this applies.** A project company borrows on non-recourse terms, so the lender relies on the project's own cash. That cash is forecast year by year, and the concession ends on a known date.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Debt sizing from a target DSCR** | Choosing the loan so that each year's cash covers each year's payment by a required multiple |
| **Sculpted repayment** | Repayments that rise and fall with the cash, instead of being equal |
| **Tenor and tail** | Tenor is the number of years to repay the loan. The tail is the concession time left after the last repayment |

All projects, figures and lender terms in this unit are invented for teaching.

> [!question] Entry Prediction  
> A water treatment plant costs 1,000 million to build. A spreadsheet says: "Debt is 70% of cost, so borrow 700. Repay 140 a year for 5 years." The interest rate is 10%.
>
| Year | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| CFADS (million) | 150 | 175 | 200 | 200 | 225 |
>
> Total cash is 950, well above the 700 borrowed. Does the loan work? Find the DSCR in year 1 before opening the answer.

> [!check]- Answer & Why  
> **It fails in year 1.** Interest is $10\% \times 700 = 70$. Adding the repayment of 140 gives a payment of 210. Cash is only 150, so DSCR is $150/210 = 0.71$.
>
| Year | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Payment | 210 | 196 | 182 | 168 | 154 |
| DSCR | 0.71 | 0.89 | 1.10 | 1.19 | 1.46 |
>
> **Why:** total cash hides timing. Payments are highest early, when cash is lowest. The 70% figure came from the construction bill, which says nothing about what the plant can pay each year.

### Conceptual Why + Worked Example

#### Start with one year

Suppose the plant earns 150 of CFADS next year, and the lender demands a DSCR of at least 1.25.

1. **Largest payment allowed:** $150 / 1.25 = 120$. This rearranges DSCR = CFADS ÷ payment.
2. **Largest loan today:** $120 / 1.10 = 109.09$. A loan of 109.09 grows with 10% interest to exactly 120.

The lender lends the value today of the payments it can safely expect. This is the same method you used to value a stream of cash, applied to the **lender's** stream at the **loan's** interest rate.

#### Now all five years

**Step 1. Turn each year's cash into an allowed payment** (divide by 1.25). Each year must pass on its own.

**Step 2. Bring each payment back to today** (divide by $1.10^t$). The loan rate is what this lender charges, so it is the right rate for the lender's cash. The weighted average cost of capital is not, because it also includes the owners' required return.

| Year | CFADS | Allowed payment | Divide by | Value today |
| --- | --- | --- | --- | --- |
| 1 | 150 | 120 | 1.1000 | 109.09 |
| 2 | 175 | 140 | 1.2100 | 115.70 |
| 3 | 200 | 160 | 1.3310 | 120.21 |
| 4 | 200 | 160 | 1.4641 | 109.28 |
| 5 | 225 | 180 | 1.6105 | 111.77 |
| **Total** | 950 | 760 |  | **566.05** |

The largest loan is **566.05**, not 700. Owners must supply $1{,}000 - 566.05 = 433.95$. The debt share of cost, 56.6%, is a **result**.

**Step 3. Sculpt the schedule.** Each year, pay the interest first. Whatever remains of the allowed payment reduces the loan.

| Year | Opening loan | Interest (10%) | Repayment | Payment | Closing loan | DSCR |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 566.05 | 56.61 | 63.39 | 120 | 502.66 | 1.25 |
| 2 | 502.66 | 50.27 | 89.73 | 140 | 412.92 | 1.25 |
| 3 | 412.92 | 41.29 | 118.71 | 160 | 294.21 | 1.25 |
| 4 | 294.21 | 29.42 | 130.58 | 160 | 163.64 | 1.25 |
| 5 | 163.64 | 16.36 | 163.64 | 180 | 0.00 | 1.25 |

(Small differences in the last digit come from rounding.)

**Step 4. Check two things.**

- The loan ends at **zero**. This must happen, because 566.05 is exactly the value today of those five payments.
- The LLCR at the start is also **1.25**. The CFADS over the loan years is worth $1.25 \times 566.05$ today. When every year's DSCR equals the target, the LLCR equals it too.

#### The general rule

$$
\text{Loan} = \sum_{t=1}^{n} \frac{CFADS_t / \text{target DSCR}}{(1+i)^t}
$$

Here $\sum$ means "add up", $t$ is the year, $n$ is the tenor and $i$ is the loan rate. A lender may also set a cap, such as "no more than 70% of cost". Then **the smaller amount wins**:

$$
\text{Final loan} = \min(\text{cash-based loan},\ \text{cap share} \times \text{cost})
$$

For the plant, $\min(566.05, 700) = 566.05$.

> [!question] Checkpoint 1  
> In your own words, why is the year 1 repayment (63.39) so much smaller than the year 5 repayment (163.64)?

> [!check]- Answer & Why  
> Two effects work in the same direction. Year 1 has the least cash, so its allowed payment is smallest. It also has the largest loan outstanding, so interest takes more of that payment. Year 5 has the most cash and the least interest.

#### Tenor and tail

Say the plant's concession gives 7 operating years, with forecast CFADS of 225 in each of years 6 and 7. The loan lasts 5 years.

**Figure: Loan tenor and concession tail (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 150" width="100%" role="img" aria-label="Seven-year concession: the loan tenor covers years 1 to 5 and the tail covers years 6 and 7">  
<title>Loan tenor and concession tail (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="350" y="20">Concession: 7 operating years</text>  
<rect x="35" y="40" width="450" height="46" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="485" y="40" width="180" height="46" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="260" y="68">Tenor: loan is repaid (years 1–5)</text>  
<text x="575" y="68">Tail (years 6–7)</text>  
<text x="80" y="108">Yr 1</text>  
<text x="170" y="108">Yr 2</text>  
<text x="260" y="108">Yr 3</text>  
<text x="350" y="108">Yr 4</text>  
<text x="440" y="108">Yr 5</text>  
<text x="530" y="108">Yr 6</text>  
<text x="620" y="108">Yr 7</text>  
<text x="485" y="136">Planned last repayment</text>  
</g>  
<line x1="485" y1="86" x2="485" y2="120" stroke="currentColor" stroke-width="2" />  
</svg>

The tail matters because cash still exists **after** the planned last repayment. If payments slip, the lender has somewhere left to look. The loan size counts **none** of the tail cash.

Stretching the tenor to 6 years adds one more payment of $225/1.25 = 180$. Its value today is $180/1.10^6 = 101.61$. The loan rises to 667.66, and the tail shrinks from 2 years to 1. The plant is no better, but the loan is bigger and the lender's spare time is shorter.

#### How a rosier forecast enlarges the loan

Raise every CFADS figure in years 1–5 by 10% and change nothing else.

|  | Base forecast | Rosier forecast |
| --- | --- | --- |
| Loan | 566.05 | 622.66 |
| Owners' money | 433.95 | 377.34 |
| DSCR shown in the model | 1.25 | **1.25** |
| DSCR if base cash actually arrives | 1.25 | **1.14** |

The model looks equally safe in both columns. The extra optimism went into **a bigger loan**, not into a higher ratio. An owner who wants to put in less money benefits from the higher forecast.

```mermaid
flowchart TD
  F["Cash forecast for each loan year"] --> P["Allowed payment each year"]
  T["Target DSCR"] --> P
  P --> L["Cash-based loan: value today of allowed payments"]
  R["Loan interest rate"] --> L
  N["Tenor"] --> P
  L --> C{"Is it above the cap?"}
  C -- "No" --> A["Loan = cash-based amount"]
  C -- "Yes" --> B["Loan = cap"]
  A --> E["Owners fund the rest of the cost"]
  B --> E
```

Read the diagram as an assumption ledger. Every input above the loan can move it. The answer 566.05 has two decimals, but it is **only as reliable as the forecast and terms behind it**.

#### A ceiling, not a target

The calculation gives the most this lender's rule allows. It does not show that borrowing the most is best. From your work on cheap debt and the weighted average cost of capital: more debt raises the owners' risk and required return, and adds costs of financial distress. A low interest rate alone does not make a bigger loan better.

### Faded Example

A waste treatment plant costs 900. It has 6 operating years and a 4-year loan at 10%. The target DSCR is 1.40, and debt is capped at 75% of cost.

| Year | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| CFADS | 280 | 308 | 336 | 336 |

> [!question] Fill the missing steps
>
> 1. Allowed payments: year 1 is $280/1.40 = 200$. Find years 2, 3 and 4.
> 2. Value today: year 1 is $200/1.10 = 181.82$. Find the others and the total.
> 3. Which limit binds (actually sets the loan), the cash or the cap?
> 4. What DSCR results, if every year is to have the same one?
> 5. Find the year 1 interest and repayment.
> 6. How long is the tail?

> [!check]- Answer & Why
>
> 1. **220, 240, 240.** Each year's cash is divided by 1.40.
> 2. 181.82, 180.32, 163.92. With year 1, the total is **707.88**. This is the cash-based loan.
> 3. The cap is $75\% \times 900 = 675$. It is smaller than 707.88, so **the cap binds**.
> 4. CFADS is worth $707.88 \times 1.40 = 991.03$ today. Dividing by the loan gives $991.03 / 675 =$ **1.47**. Borrowing less than the cash allows leaves more cover.
> 5. Year 1 payment is $280/1.468 = 190.71$. Interest is $67.50$, so repayment is **123.21**. Keeping 200 as the payment would repay the smaller loan under the wrong schedule, at a DSCR of 1.40 instead of 1.47.
> 6. $6 - 4 =$ **2 years**.

### Boundary Conditions & Failure Modes

| Where the simple method breaks | Why | What to do |
| --- | --- | --- |
| Allowed payment is below the interest due | The repayment turns negative, so the loan **grows** | Flag it and change the terms or loan size. Do not accept it silently |
| CFADS is zero or negative in a year | A target DSCR cannot produce a sensible payment | Handle that year separately, for example through terms on the debt service reserve account |
| Tax depends on interest | Loan sets interest, interest changes tax, tax changes CFADS, CFADS sets loan | Repeat the calculation until the numbers stop changing |
| Interest rate differs by year | One power of $(1+i)$ no longer applies | Build the discount factor year by year |
| The cap binds | DSCR ends above the target | Recompute the payments for the smaller loan |
| Cash forecast is wrong | The formula cannot test its own inputs | Run downside scenarios on the **fixed** schedule |

**The last row is the most important.** When testing a downside, keep the loan and payments unchanged. If you re-size the loan for each scenario, the DSCR returns to target every time and the danger disappears from view. In real life the signed payments do not shrink because cash did.

> [!question] Checkpoint 2  
> In the water plant, year 1 CFADS is revised from 150 to 60. All other years are unchanged, and the loan is re-sized. What goes wrong?

> [!check]- Answer & Why  
> The year 1 allowed payment becomes $60/1.25 = 48$. The new loan is $566.05 - (120-48)/1.10 = 500.60$. Interest on it is 50.06, which exceeds 48. The repayment is $-2.06$, so the loan grows to 502.66. The formula still returns a number, but the lender would have to agree to unpaid interest being added to the loan.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A plant costs 800. The concession gives 5 operating years. The loan lasts 3 years at 8%, the target DSCR is 1.30, and debt is capped at 70% of cost. CFADS is 195, 221 and 247 in years 1–3, then 247 in years 4 and 5.
>
> Find (a) the loan, (b) the full repayment schedule, (c) the owners' money, and (d) the tail. Then (e) say what is wrong with a model that borrows 560 and repays it in three equal parts.

> [!check]- Answer & Why  
> **(a)** Allowed payments are 150, 170 and 190. Their values today are $138.89 + 145.75 + 150.83 = 435.47$. The cap is 560, so the cash limit binds: **435.47**. Years 4 and 5 are left out because they fall after the loan ends.
>
> **(b)**
>
| Year | Opening | Interest | Repayment | Payment | Closing |
| --- | --- | --- | --- | --- | --- |
| 1 | 435.47 | 34.84 | 115.16 | 150 | 320.30 |
| 2 | 320.30 | 25.62 | 144.38 | 170 | 175.93 |
| 3 | 175.93 | 14.07 | 175.93 | 190 | 0.00 |
>
> **(c)** $800 - 435.47 =$ **364.53**.
>
> **(d)** **2 years.**
>
> **(e)** The year 1 payment is $186.67 + 44.80 = 231.47$, against cash of 195. DSCR is **0.84**, so the plant cannot pay from that year's cash. The model sized debt from cost and ignored timing.

> [!question] Transfer: diagnose a revised business case  
> A wind farm's first model supports a loan of 600. A revised model supports 660. Construction cost, loan rate, tenor and target DSCR (1.30) are unchanged, and no cap binds. Dividends are locked up if DSCR falls below 1.20.
>
> (a) What must have changed? (b) If the first forecast proves right but the company signed the 660 loan, what happens? (c) A presenter says "cover is still 1.30, so risk is unchanged." Reply.

> [!check]- Answer & Why  
> **(a)** With rate, tenor and target fixed, only the cash forecast can have moved the loan. Its value today over the loan years must be **10% higher**, because $660/600 = 1.10$. The loan total alone does not show which years were raised.
>
> **(b)** If the revision raised every year evenly, actual DSCR is $1.30/1.10 =$ **1.18**. The lender is still paid, since this is above 1.00. But it is below 1.20, so **dividends are locked up in every loan year**.
>
> **(c)** The 1.30 is measured against the new forecast, which was used to choose the loan. It will return 1.30 by construction. Measured against the first forecast, the cash can fall short by only about 15% before payments are uncovered ($1 - 1/1.18$), compared with 23% on the 600 loan ($1 - 1/1.30$). Ask what evidence supports the higher cash.

### Retention Anchors

**Decision triggers**

- "Debt is X% of cost": ask what loan the **cash** supports, then take the smaller of that and the cap.
- "The loan got bigger": check which moved, the cash forecast, target DSCR, loan rate or tenor.
- "Every DSCR equals the target": expected in a sculpted base case, so **test a downside** with payments held fixed.

**Invariants** (true under this unit's simple setup)

- Allowed payment = CFADS ÷ target DSCR.
- Loan = value today of those payments at the loan rate.
- A correct schedule ends at zero.
- A target of 1.25 allows a 20% cash shortfall before that year's payment is uncovered, measured from the forecast used.

**Common traps**

- Treating the construction bill as the thing that sets the loan.
- Counting tail cash in the loan size.
- Re-sizing the loan inside a downside scenario.
- Reading two decimal places as proof of accuracy.
- Treating the largest possible loan as the best loan.
