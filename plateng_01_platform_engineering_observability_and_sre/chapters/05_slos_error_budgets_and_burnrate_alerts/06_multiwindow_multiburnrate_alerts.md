## Multiwindow, Multi-Burn-Rate Alerts

### Advance Organizer

**Goal.** Given an error spike or a slow leak, you will predict which alert rule fires, when it fires and when it clears.

**What you bring.**

- **Deriving Burn-Rate Alert Thresholds:** threshold = budget share × SLO window / alert window.
- **Error-Budget Policy:** the team agrees in advance what happens, and who acts, when budget is spent.

**When to use this.** You have a service level objective (SLO) and want to be told when its error budget is being spent fast enough to matter.

**Terms used here.**

- A **window** is the stretch of recent time a rule looks back over. "The 1-hour burn rate" means the burn rate calculated from the last 60 minutes.
- To **page** someone is to interrupt them now, even at night.
- A **ticket** is a queued work item, picked up in working hours.
- A rule **fires** when its condition becomes true and **clears** when it becomes false again.

**Fixed assumptions unless stated otherwise.** The SLO is 99.9% success over 30 days (720 hours, or 43,200 minutes), so the allowed error ratio is 0.001. Traffic is steady, and there were no errors before the incident began.

### Two Failures, One Naive Rule

**Trace A, a spike.** A popular cache entry expires, many requests hit the database at once, and 10% of requests fail for 2 minutes. The service then recovers by itself.

**Trace B, a slow leak.** One instance keeps exceeding its memory limit, gets killed and restarts. A steady 0.3% of requests fail, for a week.

> [!question] Entry Prediction  
> Your only rule is: page if the burn rate over the last **5 minutes** is above 14.4. What does it do for Trace A and for Trace B? How much of the 30-day budget does each failure spend?

> [!check]- Answer & Why  
> **Trace A pages.** The burn rate during the errors is 0.10 / 0.001 = 100. Averaged over 5 minutes with 2 bad minutes, it is 100 × 2/5 = 40, which is above 14.4. Yet it spent only 100 × 2 / 43,200 = **0.46%** of the budget, and it was over before anyone could act.
>
> **Trace B never pages.** Its burn rate is 0.003 / 0.001 = 3, always below 14.4. In one week (168 hours) it spends 3 × 168 / 720 = **70%** of the budget.
>
> **Why.** A short window reacts to how *intense* errors are right now. It keeps no memory of how much has been spent. So one short window is noisy on spikes and blind to leaks. Lowering the threshold to catch the leak would make it fire on even more brief blips.

### Conceptual Why: Two Questions per Rule

A page is worth sending when two things are both true.

1. **Has enough budget been spent to matter?** A **long window** answers this. A brief blip gets diluted by all the good minutes around it.
2. **Is it still happening?** A **short window** answers this. It empties soon after the errors stop.

So each rule requires **both** windows to exceed the **same** threshold:

$$
\text{fire} = (\text{burn}_{long} > T) \text{ AND } (\text{burn}_{short} > T)
$$

Without the short window, a fixed problem would keep paging while the bad minutes remained inside the long window.

The second idea is to run several such rules at different speeds, split into a **page tier** and a **ticket tier**. The values below are the starting point recommended in Google's *SRE Workbook* for a 30-day SLO. They are a convention you can tune. The short window is 1/12 of the long one.

| Rule | Tier | Long / short window | Threshold $T$ | Budget share behind $T$ | 30-day budget would last |
| --- | --- | --- | --- | --- | --- |
| Fast page | Page | 1 h / 5 min | 14.4 | 2% | 50 hours |
| Slow page | Page | 6 h / 30 min | 6 | 5% | 5 days |
| Ticket | Ticket | 3 days / 6 h | 1 | 10% | 30 days |

The tier follows the time you have left. A budget that would be gone in 50 hours cannot wait until next week. A budget burning at a rate near 1 can wait for working hours.

```mermaid
flowchart TD
  E["Request outcomes"] --> F["Fast page: 1h burn > 14.4 AND 5m burn > 14.4"]
  E --> S["Slow page: 6h burn > 6 AND 30m burn > 6"]
  E --> K["Ticket: 3d burn > 1 AND 6h burn > 1"]
  F --> O{"Either page rule true?"}
  S --> O
  O -->|yes| P["Page the on-call person now"]
  K -->|true| T["Open a ticket for working hours"]
```

### Worked Example 1: A Spike From a Bad Deploy

A deploy makes **5% of requests fail**. It is rolled back after **20 minutes**.

**Step 1: convert to a burn rate.** $B = 0.05 / 0.001 = 50$. Every rule is written in burn-rate units, so convert first.

**Step 2: average it over a window.** Good minutes count as zero:

$$
\text{window burn} = B \times \frac{\text{bad minutes inside the window}}{\text{window length}}
$$

**Step 3: watch the fast page rule over time.**

| Minute | 1 h burn | 5 min burn | State |
| --- | --- | --- | --- |
| 5 | 50 × 5/60 = 4.2 | 50 | Quiet: not enough spent |
| 10 | 8.3 | 50 | Quiet |
| 18 | 15.0 | 50 | **Firing** |
| 20 (rolled back) | 16.7 | 50 | Firing |
| 22 | 16.7 | 50 × 3/5 = 30 | Firing |
| 24 | 16.7 | 50 × 1/5 = 10 | **Cleared** |

At minute 24 the two windows disagree, which is the point of having both.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" style="max-width:100%;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Long and short windows looking back from minute 24</title>  
<text x="10" y="20" fill="currentColor" font-weight="bold">(svg_diagram) Looking back from minute 24</text>  
<rect x="380" y="135" width="160" height="35" fill="`#d9534f`" fill-opacity="0.35" stroke="`#d9534f`" />  
<text x="460" y="157" text-anchor="middle" fill="currentColor">5% errors, 20 min</text>  
<path d="M92 72 V62 H572 V72" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="92" y="52" fill="currentColor">Long: 60 min, holds all 20 bad minutes, burn 16.7 (above)</text>  
<path d="M532 118 V108 H572 V118" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="522" y="114" text-anchor="end" fill="currentColor">Short: 5 min, holds 1 bad minute, burn 10 (below)</text>  
<line x1="60" y1="170" x2="620" y2="170" stroke="currentColor" />  
<line x1="572" y1="62" x2="572" y2="176" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="92" y="188" text-anchor="middle" fill="currentColor">−36</text>  
<text x="380" y="188" text-anchor="middle" fill="currentColor">0</text>  
<text x="540" y="188" text-anchor="middle" fill="currentColor">20</text>  
<text x="572" y="188" text-anchor="middle" fill="currentColor">24</text>  
<text x="572" y="208" text-anchor="middle" fill="currentColor">now</text>  
</svg>

### Three Shortcuts, Then the Other Rules

You do not need a table every time. For errors at a constant burn rate $B$ lasting $D$ minutes, with long window $L$ and short window $S$:

| Question | Formula | Why it works |
| --- | --- | --- |
| Does it fire? | $B \times \min(D, L)/L > T$ | The long window is the harder one to fill |
| When? | $T \times L / B$ after the start | The moment the long window's average reaches $T$ |
| Clears when? | $S \times (1 - T/B)$ after errors stop | The short window drains until its average falls to $T$ |

**Fast page:** fires at 14.4 × 60 / 50 = **minute 17.3**. It clears 5 × (1 − 14.4/50) = 3.6 minutes after rollback, at **minute 23.6**.

**Slow page:** the 6 h burn peaks at 50 × 20/360 = 2.8, below 6. **Never fires**, even though its 30 min window is far above 6.

**Ticket:** the 3-day burn peaks at 50 × 20/4320 = 0.23. **Never fires.**

**Check the value of the short window.** A rule using only the 1 h window would clear 60 × (1 − 14.4/50) = **42.7 minutes** after the rollback, instead of 3.6.

### Worked Example 2: The Slow Leak

Trace B again: $B = 3$, continuing for days.

1. **Fast and slow page:** 3 is below both 14.4 and 6, so no window can ever average above them. **Neither pages.**
2. **Ticket, firing:** 1 × 4320 / 3 = 1440 minutes, so it fires after **24 hours**. The 6 h window also reads 3, which is above 1.
3. **Budget spent by then:** 3 × 24/720 = **10%**, the share this rule was built around.
4. **Clearing:** after the memory fault is fixed, 6 h × (1 − 1/3) = **4 hours**.

The leak would exhaust the budget in 720/3 = 240 hours (10 days). The ticket arrives on day 1, leaving about 9 days to act in working hours.

#### Simulate it yourself

This program checks the arithmetic minute by minute. Change `errs` to try your own incident.

```python
def burn(errs, t, window):
    # errs[i] is the error ratio during minute i; earlier minutes were clean
    return sum(errs[max(0, t - window):t]) / window / 0.001

rules = {"fast page": (60, 5, 14.4),
         "slow page": (360, 30, 6),
         "ticket": (4320, 360, 1)}
errs = [0.05] * 20 + [0.0] * 100

for name, (long, short, limit) in rules.items():
    on = [t for t in range(1, len(errs) + 1)
          if burn(errs, t, long) > limit and burn(errs, t, short) > limit]
    print(name, (on[0], on[-1] + 1) if on else "never")
```

It prints `(18, 24)` for the fast page (first minute on, first minute off) and `never` for the other two. These match 17.3 and 23.6, rounded up to whole minutes.

### Faded Example: A Retry Storm

Clients retry failing calls, the extra load causes more failures, and **2% of requests fail for 3 hours** until the loop is broken.

> [!question] Fill in the blanks  
> **Given:** $B = 0.02/0.001 = 20$ and $D = 180$ minutes.
>
> **Fast page (done for you):** the 1 h burn reaches 20, above 14.4. It fires at 14.4 × 60/20 = minute 43.2 and clears 5 × (1 − 14.4/20) = 1.4 minutes after the fix, at minute 181.4.
>
> **Slow page:** peak 6 h burn = ____ . Fires at minute ____ . Clears at minute ____ .
>
> **Ticket:** peak 3-day burn = ____ . Result: ____ .
>
> **Overall:** the on-call person is paged from minute ____ to minute ____ . Budget spent = ____ .

> [!check]- Answer & Why  
> **Slow page:** peak = 20 × 180/360 = **10**, above 6. It fires at 6 × 360/20 = **minute 108**. It clears 30 × (1 − 6/20) = 21 minutes after the fix, at **minute 201**.
>
> **Ticket:** peak = 20 × 180/4320 = **0.83**, below 1, so it **never fires**. The 3-day window dilutes a 3-hour event too much.
>
> **Overall:** paged from **minute 43.2 to minute 201**. The two page rules are joined with OR, so this is one ongoing page condition. Budget spent = 20 × 180/43,200 = **8.3%**.
>
> **Why the slow page outlasts the fast one:** its short window is 30 minutes, so it takes longer to drain. A page that is still on shortly after a fix does not by itself show that the fix failed. Check the current error ratio.

### Boundary Conditions and Failure Modes

**A leak just under burn 1.** At $B = 0.9$, no rule ever fires, yet 90% of the budget is gone after 30 days. Alerts do not replace reviewing budget consumption under your error-budget policy.

**A loose target can make a rule impossible.** The highest possible burn rate is 1 / (1 − target), reached when every request fails. For a 90% SLO that is 10, so a threshold of 14.4 can **never** be crossed. Recalculate the rules instead of copying them.

**On-and-off errors.** Suppose 3% of requests fail ($B = 30$) for 10 minutes, then none for 10 minutes, repeating. The 1 h burn settles at 15, but the 5 min window empties in each quiet spell. The fast page therefore fires and clears repeatedly. After about 2.4 hours the slow page comes on and stays on, because its 30 min window never drops below 10.

**Uneven traffic.** A burn rate of 14.4 for one hour equals 2% of the budget only when traffic is steady. During a quiet night hour, the same ratio spends a smaller share of the month's allowed failed requests.

**Errors already present.** The shortcut formulas assume a clean history. Background errors are already inside the windows, so rules can fire sooner and clear later than predicted.

**An aggregate hiding a failing subset.** A rule over all traffic can stay quiet while one instance fails every request. The transfer problem below shows this.

### Exit Check (Unassisted Problem and Transfer)

> [!question] Unassisted problem  
> SLO: 99.9% over 30 days. A downstream dependency fails and **8% of requests fail for 90 minutes**, then stop.
>
> For all three rules, give whether each fires, when it fires and when it clears. Then state the budget spent.

> [!check]- Answer & Why  
> $B = 80$ and $D = 90$.
>
| Rule | Peak long-window burn | Fires at minute | Clears at minute |
| --- | --- | --- | --- |
| Fast page | 80 | 14.4 × 60/80 = **10.8** | 90 + 5 × (1 − 14.4/80) = **94.1** |
| Slow page | 80 × 90/360 = 20 | 6 × 360/80 = **27** | 90 + 30 × (1 − 6/80) = **117.75** |
| Ticket | 80 × 90/4320 = 1.67 | 1 × 4320/80 = **54** | 90 + 360 × (1 − 1/80) = **445.5** |
>
> Budget spent = 80 × 90/43,200 = **16.7%**.
>
> **Why:** this failure is intense *and* long enough to fill all three long windows. The ticket stays on for almost 6 hours after the errors stop because its short window is 6 hours. "Short" is relative to its own rule.

> [!question] Transfer: a canary under a looser SLO  
> A different service has a **99%** SLO over 30 days and uses the same three rules. A canary instance receives **5% of traffic** and fails **every** request.
>
> 1. Computed over all traffic, which rules fire, and when?
> 2. What changes if the rules are also computed over the canary's requests alone?

> [!check]- Answer & Why  
> **1. All traffic.** The error ratio is 5% and the allowed ratio is 1%, so $B = 5$. Both page thresholds (14.4 and 6) are above 5, so **nobody is paged**. The ticket fires at 4320/5 = 864 minutes, or **14.4 hours**. If the canary stays for 24 hours, it spends 5 × 24/720 = 16.7% of the budget.
>
> **2. Canary only.** The error ratio is 100%, so $B = 100$. The fast page fires at 14.4 × 60/100 = **8.6 minutes**. The slow page and ticket conditions follow at 21.6 and 43.2 minutes.
>
> **Why:** the aggregate mixes 95 good requests with every 5 bad ones. The canary view removes that dilution. Its burn rate describes the canary's own requests, so "14.4 for an hour" no longer means 2% of the **whole service's** budget. Use it to judge the deploy, and use the aggregate to track the budget.

### Retention Anchors

**Decision triggers**

- Budget spending fast and still spending: page.
- Spending slowly but steadily enough to matter: ticket.
- Predicting a rule: convert to $B$, check the long window, then find the clear time from the short window.

**Invariants**

- **Long window:** has real spend happened?
- **Short window:** is it still happening?
- Both must exceed the same threshold.
- For constant errors from a clean history, the rules fire when 2%, 5% and 10% of the budget have been spent.
- Fire time is $T \times L/B$. Clear time after errors stop is $S \times (1 - T/B)$.

**Error traps**

- "One short window catches everything." It pages on harmless blips and misses slow leaks.
- Comparing an error *percentage* with a burn-rate threshold. Divide by the allowed error ratio first.
- Reading a quiet pager as a healthy budget. A burn below 1, or a diluted subset, can stay silent.
