## Subscriptions and the Leaky Bucket

### Advance Organizer

You have already chosen a **unit of analysis** (the thing you measure one of: an order, a store, a customer). Cash received before delivery is a liability called **deferred revenue**, and a **percentage** means nothing until you name its base.

This unit takes **one subscriber** as the unit and asks what happens to a whole crowd of them over time. A **subscription** is a charge that repeats until the customer cancels. That raises three questions a single income statement does not answer:

1. How many subscribers will this business have later?
2. How long does each one stay?
3. Is the large "annual" number in the company's announcement actually money?

> [!question] Entry Prediction  
> PitchPipe, a music-practice app, has 2,000 subscribers. Every month it gains 200 new ones and loses 5% of those it had at the start of the month. Neither figure ever changes.
>
> After several years, will the subscriber count (a) rise by about 100 every month indefinitely, (b) rise without limit but more slowly, or (c) stop near some level? If (c), what level?

> [!check]- Answer & Why  
> **(c), near 4,000.** Sign-ups stay at 200, but cancellations are a *share* of the crowd, so they rise as the crowd grows. At 4,000 subscribers, 5% is 200 leaving, exactly as many as arrive. Option (a) takes the first month's gain of 100 and wrongly holds it constant.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bucket with holes

Picture PitchPipe as a bucket. A tap pours in new sign-ups at a steady rate. Holes up the side let subscribers out, and a fuller bucket loses more.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Two buckets under identical taps. The half-filled bucket leaks less than the tap pours, so it rises. The fuller bucket leaks as much as the tap pours, so it holds steady.](Attachments/ch06_it04_v1.jpg)
*Same tap, fuller bucket, bigger leak: the level stops rising when outflow equals inflow.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

**What maps:** the tap is monthly sign-ups, the water is active subscribers, the leaks are cancellations, and the steady water line is the **ceiling**.

**Where the picture breaks:** real water pressure does not make leaks exactly proportional to the water level, while our model takes exactly the same share each month. People are also not identical drops, and some are likelier to leave than others.

#### Representational: run it month by month

The share of starting subscribers who cancel during a period is the **churn rate**:

$$
\text{monthly churn rate} = \frac{\text{cancellations during the month}}{\text{subscribers at the start of the month}}
$$

**Worked Example 1: PitchPipe** (churn 5%, sign-ups 200; table rounded to whole subscribers because these are model averages)

| Month | Opening | + Sign-ups | − Cancellations (5% of opening) | Closing | Net change |
| --- | --- | --- | --- | --- | --- |
| 1 | 2,000 | 200 | 100 | 2,100 | 100 |
| 2 | 2,100 | 200 | 105 | 2,195 | 95 |
| 3 | 2,195 | 200 | 110 | 2,285 | 90 |
| 4 | 2,285 | 200 | 114 | 2,371 | 86 |

Why each step works:

1. **Start with the opening count.** Only people already subscribed are counted as able to cancel this month.
2. **Take 5% of that count.** The leak depends on how full the bucket is.
3. **Roll forward:** opening + increases − decreases = closing. This is a running tally.
4. **Carry the closing count into the next month.** A bigger opening count means a bigger leak, so the net gain shrinks.

Run it for longer:

| After month | Subscribers | Growth over the previous 12 months |
| --- | --- | --- |
| 0 | 2,000 | (start) |
| 12 | 2,919 | 46% |
| 24 | 3,416 | 17% |
| 36 | 3,684 | 8% |
| 48 | 3,829 | 4% |

Sales effort never weakened, yet growth stalled. The **gap to 4,000** shrinks by 5% of itself each month, which halves it roughly every 14 months.

```mermaid
flowchart LR
    O["Opening subscribers"] --> N["Closing subscribers"]
    J["Sign-ups: fixed 200"] -->|add| N
    O -->|"5% of pool"| L["Cancellations: grow with pool"]
    L -->|subtract| N
    N -.->|"next month's opening"| O
```

#### Abstract: the invariant rules

Let $S$ be subscribers, $A$ monthly sign-ups and $c$ monthly churn written as a decimal.

$$
S_{\text{closing}} = S_{\text{opening}} + A - c \times S_{\text{opening}}
$$

The crowd stops changing when arrivals equal departures, $A = c \times S$. Rearranged:

$$
\text{ceiling} = \frac{A}{c} = \frac{200}{0.05} = 4{,}000
$$

**Average customer lifetime** is the mean number of months a subscriber stays. To see why it is about $1/c$, think of a hotel: if 10 guests arrive daily and each stays 3 nights, 30 are in the building. Likewise, a settled subscriber crowd equals arrivals per month × months each stays:

$$
\frac{A}{c} = A \times \text{lifetime} \quad\Rightarrow\quad \text{lifetime} \approx \frac{1}{c} = \frac{1}{0.05} = 20 \text{ months}
$$

**Faded Example**

> [!question] Complete the run  
> A recipe app has 1,000 subscribers, 90 sign-ups per month and 3% monthly churn. Find the closing count for months 1 and 2, the ceiling, and the average lifetime.

> [!check]- Answer & Why
>
> - **Month 1:** 1,000 + 90 − 30 = **1,060**.
> - **Month 2:** 1,060 + 90 − 31.8 = 1,118.2, about **1,118**. The leak uses the *new* opening count.
> - **Ceiling:** 90 / 0.03 = **3,000**, where 90 leave and 90 arrive.
> - **Lifetime:** 1 / 0.03 ≈ **33 months**.

---

### First-Principles Mechanism & Misconceptions

#### Why the ceiling exists

Inflow is a **fixed number**. Outflow is a **fixed share** of a changing number. Below the ceiling, outflow is smaller than inflow and the crowd grows. Above it, outflow is larger and the crowd shrinks. In one line:

$$
\text{net change} = c \times (\text{ceiling} - S_{\text{opening}})
$$

**Boundary conditions:**

- The ceiling holds only while sign-ups and churn stay constant. Change either and the ceiling moves.
- With zero churn there is no ceiling.
- Lifetime is an average, not a promise. At 5% churn, half of a starting group has left by about month 14, although the average stay is 20 months.
- Annual-plan subscribers usually cannot leave until renewal, so their churn must be measured when they can actually decide.

#### Misconception 1: "5% monthly churn is negligible"

> [!question] Predict  
> You start with 1,000 subscribers and add none. At 5% monthly churn, roughly what percentage is gone after 12 months: 5%, 46% or 60%?

> [!check]- Answer & Why  
> **About 46%.** Each month keeps 95% of what remains: $0.95^{12} \approx 0.54$. Multiplying 5% by 12 gives 60%, which is wrong because the base gets smaller each month.

**Repair:** always translate monthly churn into a yearly loss, a lifetime and a ceiling.

| Monthly churn | Lost in 12 months | Average lifetime | Ceiling at 200 sign-ups |
| --- | --- | --- | --- |
| 1% | 11% | 100 months | 20,000 |
| 2% | 22% | 50 months | 10,000 |
| 5% | 46% | 20 months | 4,000 |
| 10% | 72% | 10 months | 2,000 |

#### What the subscribers are "worth": MRR and ARR

**Recurring revenue** is revenue expected to repeat because subscriptions continue.

- **MRR** (monthly recurring revenue) is the monthly-equivalent subscription price of everyone active **on one date**.
- **ARR** (annual recurring revenue) is $12 \times \text{MRR}$.

Both are **snapshots projected forward**. Neither is a line on the income statement, the balance sheet or the cash-flow statement.

**Worked Example 2: one quarter, three statements**

Cadenza starts on 1 October with no cash or other balances. That day it sells 1,000 annual plans at $240, paid up front. All quarter it also holds 500 monthly subscribers at $25. It pays $120,000 of costs in cash. Assume no taxes, equipment or dividends.

| Measure at 31 December | Calculation | Amount |
| --- | --- | --- |
| MRR | 1,000 × $20 + 500 × $25 | $32,500 |
| ARR | 12 × $32,500 | $390,000 |

| Income statement (quarter) | Amount |
| --- | --- |
| Revenue: annual plans, 3 of 12 months | $60,000 |
| Revenue: monthly plans, 500 × $25 × 3 | $37,500 |
| Costs | ($120,000) |
| **Net loss** | **($22,500)** |

| Cash-flow statement, indirect method | Amount |
| --- | --- |
| Net loss | ($22,500) |
| Increase in deferred revenue (9 months still owed) | $180,000 |
| **Operating cash flow** | **$157,500** |

| Balance sheet, 31 December | Amount |
| --- | --- |
| Cash (asset) | $157,500 |
| Deferred revenue (liability) | $180,000 |
| Retained earnings (equity) | ($22,500) |

**Check:** assets $157,500 = liabilities $180,000 + equity ($22,500).

The links run like this: the net loss flows into retained earnings; the advance payments not yet earned sit in deferred revenue; and the change in deferred revenue reconciles the loss to the cash.

#### Misconception 2: "ARR is revenue or cash" and "profit is cash"

> [!question] Predict the next quarter  
> From January to March, Cadenza sells no new annual plans. The 500 monthly subscribers and $120,000 of costs are unchanged. What are ARR, net profit and operating cash flow?

> [!check]- Answer & Why
>
> - **ARR: still $390,000.** The same subscribers are active at the same prices.
> - **Net profit: still ($22,500).** Revenue is again $97,500 against $120,000 of costs.
> - **Operating cash flow: ($82,500).** Only the monthly plans pay, so $37,500 − $120,000. Equivalently, the loss of $22,500 plus a $60,000 *fall* in deferred revenue.
>
> **Refuted:** ARR and profit stayed the same while operating cash flow swung by $240,000. **Repair:** ARR is a run rate, revenue is what was delivered, and cash is what was collected.

#### Misconception 3: "Fast revenue growth proves the economics work"

Return to PitchPipe. Each subscriber pays $20 a month and causes $5 of variable cost (hosting, payment fees, support). **Contribution margin** is therefore $15. Fixed costs are $75,000 a month, taken here to include the spending that produces the 200 sign-ups.

> [!question] Predict  
> MRR starts at $40,000 and heads toward $80,000. Will PitchPipe ever make a monthly operating profit if nothing else changes?

> [!check]- Answer & Why  
> **No.** Break-even is $75,000 / $15 = **5,000 subscribers**, but the ceiling is **4,000**. Even at the ceiling it loses 4,000 × $15 − $75,000 = **$15,000 a month**.
>
> Revenue can nearly double, and operating leverage shrinks the loss as it does, but the crowd never gets large enough to cover fixed costs.

**Repair:** compare the **ceiling** with **break-even volume**. A ceiling below break-even means that time alone will not rescue the business.

#### Red flags, including in GAAP-compliant statements

**GAAP** and **IFRS** govern the financial statements. They do not define ARR or churn. Statements can follow the rules while a headline beside them still misleads.

Suppose a company starts a month with 8,000 annual subscribers, none due for renewal, and 2,000 monthly subscribers. During the month, 100 monthly subscribers cancel.

- Churn over everyone: 100 / 10,000 = **1%**
- Churn over those who could leave: 100 / 2,000 = **5%**

The first figure is correct arithmetic, but it does not tell you how subscribers behave when free to choose.

| What you see | Why it matters | What to check |
| --- | --- | --- |
| ARR far above recorded revenue | ARR is a projection from one date | Its definition; whether one-off fees are included |
| Profit is a loss but operating cash flow is positive | Advance payments may be funding operations | The change in deferred revenue; renewal dates |
| Deferred revenue falls while revenue holds | Old advance payments are being used up faster than new ones arrive | New annual sales and renewals |
| Very low churn with many annual plans | Most subscribers may have had no chance to leave | Churn among those due to decide |
| Churn divided by closing subscribers that include new sign-ups | A larger base can make churn look smaller | Recalculate on opening subscribers |

A red flag is a reason to investigate, not proof of wrongdoing. A December offer on annual plans can raise that quarter's operating cash flow quite legitimately, without raising that quarter's revenue by the same amount.

---

### Contrasting Cases

|  | A: Practice app | B: Meal-kit box | C: Business software | Non-example: furniture shop |
| --- | --- | --- | --- | --- |
| Monthly sign-ups | 200 | 600 | 10 | 200 one-time buyers |
| Monthly churn | 5% | 12% | 1% | No subscription to cancel |
| Ceiling | 4,000 | 5,000 | 1,000 | No subscriber pool |
| Average lifetime | 20 months | about 8 months | 100 months | Not defined this way |
| Recurring revenue? | Yes | Yes, while boxes keep renewing | Yes | No: a busy month is not a commitment |

- **A vs. B:** B signs up three times as many people, but its ceiling is only 25% higher. A large tap can be largely offset by large leaks.
- **B vs. C:** C looks slow, yet each subscriber stays about 12 times as long.
- **Non-example:** multiplying the furniture shop's best month by 12 does not create ARR. Nobody has agreed to keep paying.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why constant sign-ups and constant churn produce a ceiling, and why average lifetime is about $1/c$.

> [!check]- Answer & Why  
> Cancellations are $c \times S$, so they grow with the crowd until they equal sign-ups $A$. That happens at $S = A/c$. A settled crowd also equals arrivals × average stay, so $A \times L = A/c$, which gives $L = 1/c$.

> [!question] 2. Discrimination  
> A gym has 400 members paying $50 a month and 100 members who each prepaid $480 for a year. This month it also collected $3,000 in one-time joining fees. Find MRR and ARR. Does ARR tell you this year's cash?

> [!check]- Answer & Why  
> **MRR** = 400 × $50 + 100 × ($480 / 12) = $20,000 + $4,000 = **$24,000**. **ARR = $288,000.** Joining fees are excluded because they do not repeat. ARR does not give the year's cash: members may cancel or join, and prepayments arrive in lumps.

> [!question] 3. Novel transfer  
> A company has 4,500 subscribers, 150 sign-ups a month and 4% monthly churn. The price is $30, variable cost $12 and monthly fixed cost $72,000. It is profitable today. Diagnose its future, and find the highest churn that would let the ceiling reach break-even.

> [!check]- Answer & Why
>
> - **Today:** 4,500 × $18 − $72,000 = **$9,000 profit**.
> - **Ceiling:** 150 / 0.04 = **3,750**. The company is above it, so it will shrink. Month 1 is 150 − 180 = **−30**.
> - **Break-even:** $72,000 / $18 = **4,000**.
> - **At the ceiling:** 3,750 × $18 − $72,000 = **−$4,500** a month.
> - **Required churn:** 150 / c = 4,000, so c = **3.75%**, approached gradually at exactly break-even.
>
> Current profit comes from a crowd larger than present sign-ups and churn can sustain.

> [!question] 4. Spiral link  
> On 1 March a customer prepays $360 for 12 months of service, and nothing has been delivered before then. At 30 June, what are revenue to date, deferred revenue, the MRR from this customer, and the running cash effect of the payment?

> [!check]- Answer & Why  
> Four months have been delivered. **Revenue = $120**, **deferred revenue = $240**, **MRR = $30**, and cash is **up $360**. Check: the $360 asset equals the $240 liability plus $120 added to equity, before costs.

---

### Retention Anchors

**Primitives**

- **Churn rate:** cancellations divided by opening subscribers, for a stated period.
- **Average lifetime:** about $1/c$ periods.
- **Ceiling:** sign-ups per period divided by churn per period.
- **MRR / ARR:** a snapshot run rate and that rate × 12.

**Causal edges**

- More subscribers → more cancellations → smaller net gain → stall at $A/c$.
- Lower churn → longer lifetime **and** higher ceiling.
- Annual prepayment → cash now, deferred revenue now, revenue over time.
- Ceiling below break-even → no profit unless sign-ups, churn or costs and prices change.

**Refuted**

- "5% a month is small." It removes about 46% in a year.
- "ARR is money earned or received." It is neither.
- "Profit equals cash." Deferred revenue can drive them apart.
- "Growth proves the model." Check ceiling against break-even.
- "Compliant statements settle it." Check how the headline metrics are defined.

**Next Steps:** ch06.it05 asks what it costs to keep the sign-up tap running and how long a new subscriber takes to repay that spending.
