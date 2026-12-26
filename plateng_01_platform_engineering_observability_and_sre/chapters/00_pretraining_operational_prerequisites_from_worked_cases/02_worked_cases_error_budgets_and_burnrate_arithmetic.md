## Worked Cases: Error Budgets and Burn-Rate Arithmetic

### Advance Organizer

**Goal.** Starting from raw counts of good and bad requests, you will work out how much failure a service is allowed, how fast it is using up that allowance, and when the allowance would run out.

**Refresher.** In ch00.it01, a percentile such as p99 was a position in a sorted list of latencies, which exposed the slow tail that a mean can hide. You also need to be able to rearrange a single equation.

**When this applies.** Use this procedure when you can label each request good or bad, and someone has set a required share of good ones.

Four plain terms come first:

| Term | Meaning here |
| --- | --- |
| **Service** | A running program that answers requests |
| **Good / bad request** | Whether one request met a stated rule, for example "correct answer within 500 ms" |
| **Target** | The share of requests that must be good, for example 99.9%. Engineers call this a *service level objective* (SLO) |
| **Window** | The stretch of time over which the target is judged, here 30 days |

> [!question] Entry Prediction  
> A ticket-booking service must keep 99.9% of requests good over 30 days. It handles about 10,000 requests per hour. After a faulty change, one hour has 144 bad requests.
>
> A teammate says: "That is only about 1.4%. It is small, and we get a fresh allowance tomorrow."
>
> If every hour looked like this one, roughly when would the 30 days' worth of allowed failures be used up: after 30 days, after 2 weeks, or after 2 days? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **After about 2 days (50 hours).** The target allows only 0.1% bad, and this hour has 1.44% bad, which is 14.4 times the allowed share. A 30-day allowance used 14.4 times too fast lasts $30/14.4 \approx 2.1$ days.
>
> The teammate judged 1.4% against 100%. The right comparison is against the 0.1% the target allows. The allowance also covers the whole window, so tomorrow does not bring a new one.

### Conceptual Why + Worked Example

#### The failure trace

Here are three hours of raw counts from the booking service. A faulty change goes live at 15:00.

| Hour | Good | Bad | Total |
| --- | --- | --- | --- |
| 13:00 | 9,996 | 4 | 10,000 |
| 14:00 | 9,991 | 9 | 10,000 |
| 15:00 | 9,856 | 144 | 10,000 |

The target is $T = 99.9\% = 0.999$. The expected traffic (number of requests) for the 30-day window is $10{,}000 \times 24 \times 30 = 7{,}200{,}000$.

#### Step 1: Success ratio against the target

$$
\text{success ratio} = \frac{\text{good}}{\text{good} + \text{bad}} = \frac{9{,}856}{10{,}000} = 98.56\%
$$

**Why this step.** Raw counts cannot be compared with a percentage target until they are a ratio. The 15:00 hour is below 99.9%. This does *not* yet mean the 30-day target is missed, because the target is judged over the whole window.

#### Step 2: Error budget

$$
\text{error budget} = (1 - T) \times \text{total requests in the window}
$$

$$
(1 - 0.999) \times 7{,}200{,}000 = 7{,}200 \text{ bad requests}
$$

**Why this step.** A target of 99.9% good is the same statement as "at most 0.1% bad". Multiplying by the total turns that share into a count you can spend. The budget is one pool for all 30 days.

#### Step 3: Burn rate

$$
\text{burn rate} = \frac{\text{observed bad ratio}}{1 - T}
$$

For 15:00: the observed bad ratio is $144 / 10{,}000 = 0.0144$, so the burn rate is $0.0144 / 0.001 = 14.4$.

**Why this step.** Burn rate says how many times faster than allowed you are spending. A burn rate of 1 uses exactly the whole budget in exactly one window. The 13:00 hour burned at 0.4 and the 14:00 hour at 0.9, so both were sustainable.

#### Step 4: Time to exhaustion

**Time to exhaustion** is how long the budget lasts if the current burn rate continues.

$$
\text{time to exhaustion} = \frac{\text{fraction of budget left} \times \text{window}}{\text{burn rate}}
$$

With a full budget: $1 \times 720 \text{ h} / 14.4 = 50 \text{ h}$.

**Why it works.** At burn rate 1 a full budget lasts 720 hours. Spending 14.4 times faster divides that time by 14.4.

**Check by direct counting.** The budget is 7,200 and each such hour spends 144, so $7{,}200 / 144 = 50$ hours. The two routes agree. That single hour used $144 / 7{,}200 = 2\%$ of the month's budget.

#### How the pieces connect

```mermaid
flowchart TD
    C["Raw counts for one hour: good and bad"] --> R["Observed bad ratio = bad / total"]
    T["Target T"] --> A["Allowed bad ratio = 1 - T"]
    R --> B["Burn rate = observed / allowed"]
    A --> B
    A --> E["Error budget = allowed ratio x window total"]
    N["Total requests in 30 days"] --> E
    E --> L["Fraction left = 1 - bad so far / budget"]
    L --> X["Time to exhaustion = fraction left x window / burn rate"]
    B --> X
```

Burn rate is the steepness of the line as the budget drains:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="100%" role="img" aria-label="Budget left over 30 days at burn rates 1, 2 and 10. A full budget reaches zero on day 30, day 15 and day 3.">  
 <title>Budget depletion by burn rate (svg_diagram)</title>  
 <g stroke="currentColor" fill="none">  
 <path d="M60 30 V240 H610" stroke-width="1.5" />  
 <path d="M60 40 L600 240" stroke-width="2.5" />  
 <path d="M60 40 L330 240" stroke-width="2.5" stroke-dasharray="8 5" />  
 <path d="M60 40 L114 240" stroke-width="2.5" stroke-dasharray="2 4" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="60" y="18">Budget left (svg_diagram)</text>  
 <text x="18" y="44">100%</text>  
 <text x="32" y="244">0%</text>  
 <text x="114" y="258" text-anchor="middle">day 3</text>  
 <text x="330" y="258" text-anchor="middle">day 15</text>  
 <text x="600" y="258" text-anchor="middle">day 30</text>  
 <text x="115" y="220">burn 10</text>  
 <text x="205" y="138">burn 2</text>  
 <text x="342" y="138">burn 1</text>  
 <text x="335" y="280" text-anchor="middle">Time, assuming steady traffic and a full budget at day 0</text>  
 </g>  
</svg>

#### Misconception: "1% bad is small"

Hold the failure fixed at 1% bad and change only the target:

| Target | Allowed bad | Burn rate at 1% bad | Full budget lasts |
| --- | --- | --- | --- |
| 99% | 1% | 1 | 30 days |
| 99.5% | 0.5% | 2 | 15 days |
| 99.9% | 0.1% | 10 | 3 days |
| 99.99% | 0.01% | 100 | 7.2 hours |

The same 1% is exactly on budget for one service and an emergency for another. **A bad ratio has no size until you divide it by the allowed bad ratio.**

#### Misconception: "The budget resets every day"

Dividing 7,200 by 30 gives 240 per day. That is a useful pacing guide, but it is not a separate daily allowance. Follow the running total:

| Days | Bad requests in that period | Spent so far | Budget left |
| --- | --- | --- | --- |
| 1–9 | 150 each day | 1,350 | 5,850 |
| 10 | 3,600 | 4,950 | 2,250 |
| 11–17 | 150 each day | 6,000 | 1,200 |
| 18 | 1,500 | 7,500 | **−300 (overspent)** |

Days 11–17 were each under 240, yet none of them restored what day 10 spent. By day 18, only 1,200 remained, so a failure much smaller than day 10's overspent the budget.

#### Link to the slow tail

"Bad" can include "too slow". Suppose the rule is "answer within 500 ms" and one hour's p99 is 800 ms. Because p99 is a position in the sorted list, **more than** 1% of that hour's requests were slower than 500 ms. Against a 99.9% target, the burn rate is therefore above 10. The percentile shows how slow the tail is, and the budget shows how much that slowness costs.

### Faded Example

A food-ordering service has a 99.5% target over 30 days. It expects a steady 5,000 requests per hour. One hour shows 4,600 good and 400 bad. Earlier in the window, 4,500 bad requests had already occurred, not counting this hour.

> [!question] Fill in the missing steps
>
> 1. Total for the hour: $4{,}600 + 400 = 5{,}000$. *(done for you)*
> 2. Success ratio $= \_\_\_$
> 3. Window total $= 5{,}000 \times 720 = 3{,}600{,}000$. Error budget $= \_\_\_$
> 4. Burn rate $= \_\_\_ / \_\_\_ = \_\_\_$
> 5. Fraction of budget left at the start of this hour $= \_\_\_$
> 6. Time to exhaustion from the start of this hour $= \_\_\_$
> 7. Check step 6 by counting bad requests directly.

> [!check]- Answer & Why  
> 2. $4{,}600 / 5{,}000 = 92\%$. This converts counts into something comparable with 99.5%.  
> 3. $0.005 \times 3{,}600{,}000 = 18{,}000$. The allowed share is 0.5%, applied to the whole window.  
> 4. $0.08 / 0.005 = 16$. Divide by the *allowed bad* ratio, not by the target 0.995.  
> 5. $1 - 4{,}500/18{,}000 = 0.75$. Earlier bad requests stay spent.  
> 6. $0.75 \times 720 / 16 = 33.75$ hours.  
> 7. $(18{,}000 - 4{,}500) / 400 = 33.75$ hours. ✓
>
> If you got 45 hours, you assumed a full budget and skipped step 5.

### Boundary Conditions & Failure Modes

#### Uneven traffic

The time formula assumes that the bad period has the same traffic as the window average. Burn rate is a ratio, so it ignores how many requests were involved.

| Hour (99.9% target, budget 7,200) | Bad / total | Burn rate | Formula says | Counting says |
| --- | --- | --- | --- | --- |
| Quiet night | 5 / 50 | 100 | 7.2 h | 1,440 h |
| Busy peak | 432 / 30,000 | 14.4 | 50 h | about 16.7 h |

"Counting says" means the budget divided by bad requests per hour, if that hour repeated. When traffic is far from average, count bad requests directly, and always report the counts beside the ratio.

#### Other places the arithmetic misleads

- **The window total is a forecast.** If traffic turns out to be half of what you expected, the budget is half too: 3,600 instead of 7,200. Recompute as real counts arrive.
- **Window type matters.** A *calendar* window starts afresh each month. A *rolling* window always covers the latest 30 days, so a bad request stops counting once it is 30 days old. Neither resets daily.
- **Missing requests look like no failures.** If a fault stops requests from reaching the counter, the bad count misses them. With zero recorded requests, the ratio is undefined, not 100% good.
- **A 100% target gives a zero budget.** Burn rate would require division by zero.
- **A tighter target is not automatically better.** Moving from 99.9% to 99.99% cuts the budget from 7,200 to 720, and the same failure now burns ten times faster. Choose a target from what users need and what the team can sustain.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A photo-sharing service has a 99.8% target over 30 days and expects a steady 20,000 requests per hour. One hour shows 19,520 good and 480 bad. Before this hour, 40% of the budget was already spent.
>
> Find the success ratio, the error budget, the burn rate, the share of the whole budget used by this hour, and the time to exhaustion from the start of this hour.

> [!check]- Answer & Why
>
> - **Success ratio:** $19{,}520 / 20{,}000 = 97.6\%$, so the bad ratio is 2.4%.
> - **Budget:** $0.002 \times (20{,}000 \times 720) = 28{,}800$ bad requests.
> - **Burn rate:** $0.024 / 0.002 = 12$.
> - **Used by this hour:** $480 / 28{,}800 \approx 1.67\%$.
> - **Time to exhaustion:** $0.60 \times 720 / 12 = 36$ hours.
>
> Cross-check: 60% of 28,800 is 17,280, and $17{,}280 / 480 = 36$. The formula is safe here because this hour's traffic matches the average.

> [!question] Transfer 1: only a percentile  
> A report service has a rule of "finished within 2 seconds", a 99% target and a **7-day** window. Traffic is a steady 6,000 requests per hour. A dashboard shows only that the last hour's p95 was 3.1 seconds.
>
> What can you conclude about the burn rate and about how long a full budget would last if this continued? What can you not conclude?

> [!check]- Answer & Why  
> A p95 of 3.1 s means **more than** 5% of requests took longer than 2 s. The allowed bad ratio is 1%, so the burn rate is **above 5**.
>
> The window is $7 \times 24 = 168$ hours, so a full budget would last **less than** $168 / 5 = 33.6$ hours.
>
> You cannot get the exact burn rate. The bad share could be 6% or 60%, and p95 alone does not say which. You need the good and bad counts. You also cannot say when the budget will actually run out without knowing how much is left.

> [!question] Transfer 2: which is burning faster?  
> Service A has a 99% target and is running at 4% bad. Service B has a 99.99% target and is running at 0.2% bad. Both use 30-day windows with steady traffic and full budgets. Which exhausts first?

> [!check]- Answer & Why  
> **Service B.** Its burn rate is $0.2 / 0.01 = 20$, so it lasts $720/20 = 36$ hours. Service A's burn rate is $4 / 1 = 4$, so it lasts 180 hours.
>
> A's bad percentage is 20 times larger, but B's allowance is 100 times smaller. This compares how fast each service uses *its own* budget. It does not say which one gave more users a bad experience, which depends on the request counts.

### Retention Anchors

**Decision triggers**

- You see a bad percentage: ask "against what target?", then divide by $1 - T$.
- You see a burn rate above 1: the budget will run out before a full window's worth of time *if that rate continues*. Then check how much is left.
- You see a high burn rate during unusual traffic: count the bad requests.

**Invariants**

$$
\text{budget} = (1-T) \times \text{window total} \qquad \text{burn rate} = \frac{\text{bad ratio}}{1-T}
$$

$$
\text{time left} = \frac{\text{fraction left} \times \text{window}}{\text{burn rate}} \quad \text{(steady traffic)}
$$

**Error traps**

- Judging a bad ratio against 100% instead of against the allowed bad ratio.
- Treating the budget as refilling each day.
- Dividing by $T$ instead of $1 - T$.
- Forgetting the budget already spent.
- Reading one bad hour as proof that the 30-day target has been missed.
