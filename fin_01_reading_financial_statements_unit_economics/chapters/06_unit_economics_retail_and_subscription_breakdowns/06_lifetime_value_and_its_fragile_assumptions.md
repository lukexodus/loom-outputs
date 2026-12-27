## Lifetime Value and Its Fragile Assumptions

### Advance Organizer

**Goal.** Estimate what one subscriber is worth, compare that with the cost of winning them, and test how far the answer moves when an assumption changes.

**What you already have:**

- **Leaky bucket:** subscribers leave at a monthly **churn rate**, and average customer lifetime in months is $1 \div \text{churn}$.
- **Acquisition cost and payback:** **customer acquisition cost (CAC)** is what you spend to win one customer, and payback is CAC divided by monthly contribution per customer.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Undiscounted lifetime value (LTV)** | Total contribution expected from one customer over their whole stay. "Undiscounted" means a dollar arriving years from now counts the same as a dollar today. Adjusting for that waiting time is left to Fin 02. |
| **LTV-to-CAC ratio** | LTV ÷ CAC: dollars of lifetime contribution per dollar spent winning a customer. |
| **Assumption sensitivity** | How much an answer moves when you change one input and hold the others still. |

**When to use this:** a business with repeat payments, where monthly contribution and churn are reasonably steady.

> [!question] Entry Prediction  
> BrewPost, an invented coffee subscription, charges $50 a month. Its founder says: "We made a $10,000 net profit in November. Each subscriber is worth $1,250 and costs $200 to win, so our ratio is 6.25. We should buy more ads."
>
> Predict: (a) Did cash rise or fall in November? (b) What looks suspicious about $1,250?

> [!check]- Answer & Why  
> **(a)** Profit alone cannot tell you. Here cash **fell by $75,000**, because money went into coffee stock and equipment.
>
> **(b)** $1,250 equals $\$50 \div 0.04$. It uses **revenue**, as if coffee and delivery were free. It also assumes 4% churn, which you have not yet checked against the records.

### Conceptual Why + Worked Example

#### Why the formula works

Each month a subscriber stays, the business keeps the **contribution**: price minus the variable costs of serving that subscriber. A subscriber stays $1 \div \text{churn}$ months on average. Multiply the two:

$$
\text{LTV} = \text{monthly contribution} \times \frac{1}{\text{monthly churn}} = \frac{\text{monthly contribution}}{\text{monthly churn}}
$$

Use contribution, not revenue. Money paid out for beans and postage cannot repay advertising.

#### The evidence: November 2026

**Income statement** (no interest or tax this month)

| Line | Amount | Cost behavior |
| --- | --- | --- |
| Revenue (10,000 × $50) | $500,000 |  |
| Coffee, cost of goods sold ($18 each) | (180,000) | Variable |
| **Gross profit** | **320,000** |  |
| Packing and delivery ($9 each) | (90,000) | Variable |
| Payment fees and support ($3 each) | (30,000) | Variable |
| Advertising | (160,000) | Spent to acquire |
| Salaries, rent, software | (25,000) | Fixed |
| Depreciation | (5,000) | Fixed, non-cash |
| **Net profit** | **10,000** |  |

**Cash-flow statement**

| Line | Amount |
| --- | --- |
| Net profit | $10,000 |
| Add back depreciation | 5,000 |
| Inventory increased | (60,000) |
| Accounts payable increased | 10,000 |
| **Operating cash flow** | **(35,000)** |
| Equipment bought (investing) | (40,000) |
| Financing | 0 |
| **Change in cash** | **(75,000)** |

**Balance sheet**

| Item | Oct 31 | Nov 30 |
| --- | --- | --- |
| Cash | $300,000 | $225,000 |
| Inventory | 120,000 | 180,000 |
| Equipment, net | 200,000 | 235,000 |
| **Total assets** | **620,000** | **640,000** |
| Accounts payable | 100,000 | 110,000 |
| Equity | 520,000 | 530,000 |
| **Liabilities + equity** | **620,000** | **640,000** |

**Links to check:** profit of $10,000 raises equity from $520,000 to $530,000. The cash-flow statement takes cash from $300,000 to $225,000. Both sides of the balance sheet agree.

**Unit metrics:** 10,000 subscribers billed at the start of November; 500 cancelled; 800 joined (500 through ads, 300 by word of mouth), with first bills in December.

#### Step 1: Find monthly contribution

$$
\$50 - \$18 - \$9 - \$3 = \$20
$$

*Why:* these three costs rise with each subscriber served. Fixed costs do not, and advertising belongs in CAC.

#### Step 2: Measure churn

$$
500 \div 10{,}000 = 5\% \text{ per month}
$$

*Why:* use what the records show, not the 4% on the founder's slide.

#### Step 3: Compute lifetime value

$$
\text{LTV} = \$20 \div 0.05 = \$400
$$

*Why:* the average stay is 20 months, at $20 a month.

Picture 100 subscribers leaking out at 5% a month:

| Month | Still paying (average) | Contribution that month |
| --- | --- | --- |
| 1 | 100 | $2,000 |
| 2 | 95 | $1,900 |
| 3 | 90.25 | $1,805 |
| Every month, continuing without end | Shrinks by 5% each time | **Total approaches $40,000** |

That is $400 per starting subscriber. It arrives slowly: repeating the 5\% shrinkage shows only about $184 of the $400 arrives in the first 12 months.

#### Step 4: Choose the acquisition cost that fits the decision

- **Blended CAC** (all new customers): $\$160{,}000 \div 800 = \$200$
- **Paid CAC** (ad-won customers only): $\$160{,}000 \div 500 = \$320$

*Why paid:* the decision is whether to buy **more ads**. Word-of-mouth customers make the average look cheap, but extra ad money does not necessarily bring more of them. We assume all advertising spend went to winning the 500.

#### Step 5: Form the ratio

$$
\frac{\text{LTV}}{\text{CAC}} = \frac{\$400}{\$320} = 1.25
$$

**Cross-check:** payback is $\$320 \div \$20 = 16$ months, and lifetime is 20 months. So $20 \div 16 = 1.25$.

Here is how the founder's 6.25 shrinks as each input is repaired:

| Version | Monthly amount | Churn | CAC | LTV | Ratio |
| --- | --- | --- | --- | --- | --- |
| Founder's slide | $50 revenue | 4\% | $200 | $1,250 | 6.25 |
| Use contribution | $20 | 4\% | $200 | $500 | 2.50 |
| Use measured churn | $20 | 5\% | $200 | $400 | 2.00 |
| Use paid CAC | $20 | 5\% | $320 | $400 | **1.25** |

```mermaid
flowchart LR
    P["Price $50"] --> M["Monthly contribution $20"]
    V["Variable costs $30"] --> M
    M --> L["Lifetime value $400"]
    C["Monthly churn 5%"] --> L
    L --> R["Ratio 1.25"]
    A["Paid CAC $320"] --> R
    X["Fixed costs, equipment, stock"] -. "left out of ratio" .-> R
    X --> K["Cash balance"]
```

#### Step 6: Shake the churn assumption

Hold contribution at $20 and paid CAC at $320.

| Monthly churn | Lifetime (months) | LTV | Ratio |
| --- | --- | --- | --- |
| 3% | 33.3 | $667 | 2.08 |
| 4% | 25.0 | $500 | 1.56 |
| **5%** | **20.0** | **$400** | **1.25** |
| 6% | 16.7 | $333 | 1.04 |
| 7% | 14.3 | $286 | 0.89 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Curve showing the ratio falling steeply, then more gently, as monthly churn rises from 2 to 10 percent">  
<title>BrewPost ratio against monthly churn (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="70" y="14">LTV ÷ paid CAC against monthly churn (svg_diagram)</text>  
<path d="M70 25 V300 H610" fill="none" stroke="currentColor" />  
<text x="58" y="304" text-anchor="end">0</text>  
<text x="58" y="224" text-anchor="end">1</text>  
<text x="58" y="144" text-anchor="end">2</text>  
<text x="58" y="64" text-anchor="end">3</text>  
<text x="70" y="319" text-anchor="middle">2%</text>  
<text x="205" y="319" text-anchor="middle">4%</text>  
<text x="340" y="319" text-anchor="middle">6%</text>  
<text x="475" y="319" text-anchor="middle">8%</text>  
<text x="610" y="319" text-anchor="middle">10%</text>  
<text x="340" y="345" text-anchor="middle">monthly churn</text>  
<line x1="70" y1="220" x2="610" y2="220" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="610" y="212" text-anchor="end">ratio = 1</text>  
<polyline points="70,50 103.75,100 137.5,133.3 171.25,157.1 205,175 272.5,200 340,216.7 407.5,228.6 475,237.5 542.5,244.4 610,250" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="70" cy="50" r="4" />  
<text x="80" y="50">2%: 3.13</text>  
<circle cx="205" cy="175" r="4" />  
<text x="212" y="167">4%: 1.56</text>  
<circle cx="272.5" cy="200" r="5" />  
<text x="280" y="191">today, 5%: 1.25</text>  
<circle cx="356.9" cy="220" r="4" />  
<line x1="356.9" y1="224" x2="356.9" y2="260" stroke="currentColor" />  
<text x="356.9" y="275" text-anchor="middle">6.25%: 1.00</text>  
</g>  
</svg>

*Why the curve bends:* churn is in the **denominator**. Doubling churn halves LTV. One percentage point matters most when churn is low: moving from 2% to 3% cuts LTV by a third, while moving from 9% to 10% cuts it by a tenth.

The ratio equals 1 when $\text{churn} = \$20 \div \$320 = 6.25\%$. Just 1.25 points above today's churn, lifetime contribution only repays the ads and leaves nothing for fixed costs.

#### Step 7: Return to the three statements

- **Profit is not cash.** A $10,000 profit came with a $75,000 fall in cash.
- **Time runs short.** If November repeated, $225,000 ÷ $75,000 gives **3 months of runway**, against a 16-month payback.
- **Growth does not rescue the case.** Subscribers rose 3%, to 10,300, but a larger count does not show that each ad-won customer earns enough.

**Diagnosis:** contribution is positive, but the margin over paid CAC is thin and cash is tight. "Buy more ads" is not supported.

LTV is also not a line on any of these statements. GAAP and IFRS set rules for financial statements, but they set no LTV formula. Statements can follow those rules while a founder's slide uses revenue, a hopeful churn figure, and the cheapest CAC.

### Faded Example

FitLoop, a fitness app, reports for one month:

| Item | Value |
| --- | --- |
| Subscribers billed at start | 4,000 |
| Cancellations | 240 |
| Revenue | $120,000 |
| Total variable costs | $48,000 |
| Advertising | $45,000 |
| New subscribers from ads | 250 |
| New subscribers from referrals | 50 |

> [!question] Complete steps 3 to 5
>
> 1. Contribution: $(\$120{,}000 - \$48{,}000) \div 4{,}000 = \$18$
> 2. Churn: $240 \div 4{,}000 = 6\%$
> 3. LTV = ______
> 4. Paid CAC = ______ and ratio = ______
> 5. Ratio at 4% churn = ______ and at 8% churn = ______

> [!check]- Answer & Why  
> 3. $\$18 \div 0.06 = \$300$. Contribution is collected over an average of about 16.7 months.  
> 4. $\$45{,}000 \div 250 = \$180$, so the ratio is $\$300 \div \$180 = 1.67$. Referrals are excluded because the question is what ad money buys. Including them would give CAC of $150 and a ratio of 2.00.  
> 5. At 4%: $\$450 \div \$180 = 2.50$. At 8%: $\$225 \div \$180 = 1.25$. The same business looks twice as good at one end of this range as at the other.

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to do |
| --- | --- | --- |
| Churn differs between early and later months of a subscription | One churn figure no longer describes the average stay | Do not trust a single $m \div c$ figure |
| Company has a short history | A long lifetime is a projection nobody has yet observed | Show the ratio at several churn rates |
| Churn is near zero | LTV becomes enormous; at 1% it assumes a 100-month average stay | Question the horizon |
| Contribution is zero or negative | More customers cannot repay CAC, and losses can grow with revenue | Fix price or variable cost first |
| Price or cost changes | BrewPost cutting price 10%, to $45, lowers contribution to $15 and LTV by **25%** (costs held fixed) | Test contribution as well as churn |
| Time units are mixed | Annual contribution divided by monthly churn inflates LTV twelvefold | Use monthly with monthly |
| Money arrives far in the future | Undiscounted LTV treats late dollars like today's | Read it as generous; see Fin 02 |

**A high ratio does not prove health.** It leaves out fixed costs, equipment, money tied up in inventory, debt payments, and how soon cash runs out. You may hear that 3 is a "good" ratio. Treat that as a rule of thumb, not a pass mark.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> LedgerLite sells bookkeeping software. In one month:
>
| Item | Value |
| --- | --- |
| Subscribers billed at start | 2,000 |
| Cancellations | 60 |
| New subscribers (90 of them from ads) | 150 |
| Revenue | $160,000 |
| Variable costs | (40,000) |
| Advertising | (72,000) |
| Fixed salaries and rent | (110,000) |
>
> Cash at month-end is $310,000, and cash fell by the same amount as this month's loss.
>
> Find LTV, paid CAC, the ratio, and the ratio at 5% churn. Should the company increase ad spending?

> [!check]- Answer & Why
>
> - Contribution: $(\$160{,}000 - \$40{,}000) \div 2{,}000 = \$60$
> - Churn: $60 \div 2{,}000 = 3\%$
> - LTV: $\$60 \div 0.03 = \$2{,}000$
> - Paid CAC: $\$72{,}000 \div 90 = \$800$
> - Ratio: $2.5$. At 5% churn, LTV is $1,200 and the ratio is $1.5$.
>
> **Judgment:** do not increase spending on this evidence. The loss is $\$160{,}000 - \$40{,}000 - \$72{,}000 - \$110{,}000 = -\$62{,}000$. Runway is $\$310{,}000 \div \$62{,}000 = 5$ months, while payback is $\$800 \div \$60 \approx 13.3$ months. Each customer may repay their CAC eventually, but the company may run out of cash first.

> [!question] Transfer: a new setting  
> HomeWatch is a 9-month-old home-camera service. Each new customer gets a free camera costing $60 and takes $100 of ads to win. Monthly contribution is $8 and monthly churn is 2%.
>
> Its slide says: "Annual contribution of $96 ÷ 2\% = $4,800. Divided by $100, our ratio is 48."
>
> Correct the ratio, test it at 4% churn, and name what remains uncertain.

> [!check]- Answer & Why
>
> - **Time units:** use monthly contribution with monthly churn: $\$8 \div 0.02 = \$400$.
> - **Full acquisition cost:** the camera is spent only to win the customer, so CAC is $\$100 + \$60 = \$160$.
> - **Ratio:** $\$400 \div \$160 = 2.5$. At 4% churn it is $\$200 \div \$160 = 1.25$.
> - **Uncertainty:** 2% churn implies a 50-month average stay from a company only 9 months old. Payback is $\$160 \div \$8 = 20$ months, also longer than the company has existed. The ratio is a projection, not a demonstrated result.

### Retention Anchors

**Decision triggers**

- "Each customer is worth..." → Ask: revenue or contribution?
- "Our churn is..." → Ask: measured over what period, and what if it is higher?
- "Our acquisition cost is..." → Ask: blended or paid, and what is missing from it?
- "The ratio is high, so spend more" → Check payback, runway, and all three statements.

**Invariants**

- $\text{LTV} = \text{monthly contribution} \div \text{monthly churn}$
- $\text{LTV} \div \text{CAC} = \text{average lifetime} \div \text{payback period}$, using the same contribution and CAC
- Doubling churn halves LTV.

**Error traps**

- Revenue in place of contribution
- A target churn in place of measured churn
- Blended CAC used to justify more ads
- A high ratio read as proof of cash or business health
