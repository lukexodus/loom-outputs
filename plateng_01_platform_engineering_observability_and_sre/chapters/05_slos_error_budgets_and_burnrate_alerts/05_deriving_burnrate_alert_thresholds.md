## Deriving Burn-Rate Alert Thresholds

### Advance Organizer

**Goal.** Start from a sentence such as "tell me when 2% of the monthly error budget disappears within one hour", turn it into a number a machine can check, and work out how long that check takes to notice a fault.

**Refreshers.**

- **ch00.it02:** the error budget is $(1-\text{target}) \times \text{total requests}$, and burn rate says how many times faster than "exactly on budget" you are spending it.
- **ch05.it02:** each extra nine in the target shrinks the budget tenfold and costs more to achieve.

**Three plain terms.**

- An **alert** is an automatic notification sent when a condition becomes true.
- The **alert window** is the recent stretch of time the condition measures, such as "the last 60 minutes". It slides forward as time passes.
- A **threshold** is the line the measured value must cross for the alert to fire.

**When this procedure applies.** You have a target over a fixed SLO window (here 30 days), you can count good and valid requests, and traffic is reasonably steady.

> [!question] Entry Prediction  
> A checkout service has a 99.9% success target over 30 days and receives a steady 100 requests per second. A teammate reasons: "We allow 0.1% errors, so alert when the error ratio over the last hour exceeds 0.1%."
>
> A network fault fails **every** request for 5 seconds, then everything recovers. Does the alert fire? How much of the month's budget is gone?

> [!check]- Answer & Why  
> **It fires, although only about 0.19% of the budget is gone.**
>
> - Failed requests: $5 \times 100 = 500$.
> - Requests in one hour: $100 \times 3600 = 360{,}000$, so the hourly error ratio is $500/360{,}000 \approx 0.139\%$. That is above 0.1%.
> - Requests in 30 days: $100 \times 2{,}592{,}000 = 259{,}200{,}000$. The budget is 0.1% of that, or 259,200 failures.
> - Budget spent: $500/259{,}200 \approx 0.19\%$.
>
> **Why the reasoning fails:** 0.1% is the ratio you may sustain for the **whole 30 days**. Exceeding it for one hour spends very little, because one hour is only 1/720 of the window.

### Conceptual Why + Worked Example

#### Start with the trace

The target and traffic are the same as above. A bad deploy makes 20% of checkout requests fail. Assume there were no failures before it.

```plaintext
time      event                             failed in last hour   hourly error ratio
14:00:00  deploy checkout v42                               0      0.000%
14:00:00  20 of every 100 requests return errors
14:01:00                                                1,200      0.333%
14:03:00                                                3,600      1.000%
14:04:19                                                5,184      1.440%
```

The hourly ratio does not jump to 20%. The window still holds mostly healthy traffic from before the deploy, so bad requests **accumulate** in it. The question is where to draw the line.

#### Why the line comes from budget share

Begin with what you care about: how much budget is gone. **Budget share spent within an alert window** is the fraction of the whole 30-day budget consumed during that window.

At burn rate 1 you spend the budget evenly over 720 hours, so one hour spends $1/720$ of it. At burn rate $B$, one hour spends $B/720$. To make that equal 2%:

$$
\frac{B}{720} = 0.02 \quad\Rightarrow\quad B = 14.4
$$

For any share and window, the **burn-rate threshold** is:

$$
B^{*} = \text{budget share} \times \frac{\text{SLO window}}{\text{alert window}}
$$

Both windows must use the same unit.

The 2% and the one hour are **choices**, not laws of nature. They are a widely used starting point, recommended in Google's *Site Reliability Workbook*. A smaller share makes the alert fire sooner and on smaller events. A larger share waits for more damage.

#### Convert it into something measurable

Telemetry gives you an error ratio. Since burn rate is the observed error ratio divided by the budget ratio $(1-\text{target})$, multiply back:

$$
\text{error-ratio threshold} = B^{*} \times (1-\text{target}) = 14.4 \times 0.001 = 0.0144 = 1.44\%
$$

```mermaid
flowchart LR
    S["Choose budget share: 2%"] --> B["Burn threshold: 0.02 × 720 / 1 = 14.4"]
    W["Choose alert window: 1 h"] --> B
    P["SLO window: 720 h"] --> B
    T["Target 99.9%, budget ratio 0.001"] --> R["Ratio threshold: 1.44%"]
    B --> R
    R --> C{"Last-hour error ratio above 1.44%?"}
    L["Live request counts"] --> C
    C -->|yes| F["Alert fires"]
    C -->|no| Q["Alert stays silent"]
```

**Check it with counts.** A 1.44% ratio over 360,000 requests is 5,184 failures. The monthly budget is 259,200 failures, and $5{,}184 / 259{,}200 = 2\%$. The derivation holds.

#### How long until it fires?

**Detection time** is the delay from the start of a fault until the alert condition becomes true.

Take a window of length $W$ that was healthy until a fault began failing a steady fraction $E$ of requests. After time $t$, only the fraction $t/W$ of the window is faulty, so the measured ratio is $E \times t/W$. Set it equal to the threshold $r^{*}$ and rearrange:

$$
t_{\text{detect}} = W \times \frac{r^{*}}{E} \qquad (\text{only when } E \ge r^{*})
$$

For the bad deploy:

| Step | Calculation | Result | Why |
| --- | --- | --- | --- |
| Detection time | $60 \text{ min} \times 1.44/20$ | 4.32 min (4 min 19 s) | The window must collect 5,184 failures |
| Cross-check | $5{,}184 / 20$ failures per second | 259.2 s | Same answer from raw counts |
| Actual burn rate | $0.20 / 0.001$ | 200 | Severity of this fault |
| Time to exhaustion | $720 \text{ h} / 200$ | 3.6 h | Counted from the fault start, with a full budget |

So the alert fires about 4 minutes into a fault that would empty the budget in 3 hours 36 minutes. Real systems add some delay for collecting data and evaluating the condition.

**Figure (svg_diagram): how three faults fill a 1-hour window.** A severe fault crosses the line quickly, a mild one slowly, and a 1% fault never does.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Measured hourly error ratio against minutes since the fault began. A 20 percent fault crosses the 1.44 percent threshold at 4.3 minutes, a 2 percent fault at 43.2 minutes, and a 1 percent fault never crosses.">  
 <title>Error ratio filling a 1-hour window (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M70 40 V300 H610" />  
 <path d="M70 196 h-5 M70 92 h-5 M205 300 v5 M340 300 v5 M475 300 v5 M610 300 v5" />  
 </g>  
 <path d="M70 150.2 H610" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="8 5" fill="none" />  
 <path d="M70 300 L137.5 40" stroke="`#c92a2a`" stroke-width="3" fill="none" />  
 <path d="M70 300 L610 92" stroke="`#1971c2`" stroke-width="3" fill="none" />  
 <path d="M70 300 L610 196" stroke="`#2f9e44`" stroke-width="3" fill="none" />  
 <circle cx="108.9" cy="150.2" r="5" fill="`#c92a2a`" />  
 <circle cx="458.8" cy="150.2" r="5" fill="`#1971c2`" />  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="58" y="304" text-anchor="end">0%</text>  
 <text x="58" y="200" text-anchor="end">1%</text>  
 <text x="58" y="96" text-anchor="end">2%</text>  
 <text x="70" y="320" text-anchor="middle">0</text>  
 <text x="205" y="320" text-anchor="middle">15</text>  
 <text x="340" y="320" text-anchor="middle">30</text>  
 <text x="475" y="320" text-anchor="middle">45</text>  
 <text x="610" y="320" text-anchor="middle">60</text>  
 <text x="340" y="345" text-anchor="middle">Minutes since the fault began</text>  
 <text x="70" y="25">Error ratio over the last hour</text>  
 <text x="300" y="141">Threshold 1.44%</text>  
 <text x="145" y="55">20% fault</text>  
 <text x="116" y="170">4.3 min</text>  
 <text x="466" y="170">43.2 min</text>  
 <text x="605" y="84" text-anchor="end">2% fault</text>  
 <text x="605" y="188" text-anchor="end">1% fault</text>  
 </g>  
</svg>

**An invariant worth noticing.** Under steady traffic with a healthy start, every fault this alert detects has spent the **same 2% of budget** when the alert fires. Severe faults spend it in seconds and mild ones in most of an hour.

### Faded Example

A search API has a **99.5%** success target over 30 days and a steady 50 requests per second. You want to know when **5%** of the budget is spent within **6 hours**. A memory leak then pushes instances into a crash-restart loop, and a steady **12%** of requests fail.

**Step 1 (done for you).** Budget ratio: $1 - 0.995 = 0.005$. The SLO window is 720 hours.

> [!question] Fill in Steps 2 to 5  
> 2. Burn-rate threshold = ______ × ______ / ______ = ______  
> 3. Error-ratio threshold = ______ × ______ = ______  
> 4. Detection time for the 12% fault = ______  
> 5. Budget spent at the moment of detection, and time to exhaustion from the fault start = ______

> [!check]- Answer & Why  
> 2. $0.05 \times 720 / 6 = 6$. Spending 5% of a budget in 6 of its 720 hours means going 6 times faster than even spending.  
> 3. $6 \times 0.005 = 0.03 = 3\%$. The burn rate has to be scaled by **this** service's budget ratio.  
> 4. $6 \text{ h} \times 3/12 = 1.5 \text{ h}$. The 6-hour window must become one quarter faulty.  
> 5. **5% spent**, by the invariant. The actual burn rate is $0.12/0.005 = 24$, so exhaustion takes $720/24 = 30$ hours.
>
> **Count check:** 6 failures per second for 5,400 seconds is 32,400. The monthly budget is 648,000 failures, and $32{,}400/648{,}000 = 5\%$.

### Boundary Conditions & Failure Modes

#### The threshold is not the SLO ratio

The burn threshold depends on share and windows. The target enters only when you convert to an error ratio. With 2% in 1 hour over 30 days:

| Target | Budget ratio | Error-ratio threshold | Detection time for a total outage |
| --- | --- | --- | --- |
| 99% | 1% | 14.4% | about 8.6 min |
| 99.9% | 0.1% | 1.44% | about 52 s |
| 99.99% | 0.01% | 0.144% | about 5 s, before pipeline delay |

At 99.99%, a total outage empties the whole month's budget in 4.32 minutes. A stricter target leaves far less time to respond, which is one reason it is not automatically better.

A choice such as 10% in 3 days gives $B^{*} = 1$, so the line does equal the SLO ratio. That happens because of that particular share and that long window, not because the SLO ratio is a sensible default.

#### Where the procedure breaks

- **Uneven traffic.** The "2%" assumes the hour carries 1/720 of the month's requests. In the checkout example, an hour at one fifth of average traffic crossing 1.44% has spent only 0.4% of budget. An hour at three times average has spent 6%. A retry storm also changes the request count, so decide whether each retry counts as a valid event.
- **Faults below the line.** A steady 1% error ratio on the 99.9% service is burn rate 10. It never reaches 1.44%, yet it empties the budget in 3 days. This single alert is blind to it.
- **Impossible thresholds.** An error ratio cannot exceed 100%. For a 90% target, $14.4 \times 10\% = 144\%$, so the alert can never fire.
- **Errors before the fault.** With a background error ratio $e_0$, the window starts partly filled and $t_{\text{detect}} = W (r^{*} - e_0)/(E - e_0)$. This applies when $e_0 < r^{*} < E$.
- **A different SLO window.** For 28 days (672 hours), 2% in 1 hour gives 13.44, not 14.4.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A payments API has a **99.95%** success target over 30 days and steady traffic. The alert should fire when **3%** of the budget is spent within **2 hours**.
>
> 1. Derive the burn-rate threshold and the error-ratio threshold.
> 2. A cache expiry causes a stampede, and 4.5% of requests fail steadily. Find the detection time and the time to exhaustion.
> 3. On another day, 0.4% of requests fail steadily. What happens?

> [!check]- Answer & Why
>
> 1. $B^{*} = 0.03 \times 720/2 = 10.8$. The ratio threshold is $10.8 \times 0.0005 = 0.54\%$.
> 2. Detection takes $120 \text{ min} \times 0.54/4.5 = 14.4$ min (14 min 24 s). The actual burn rate is $0.045/0.0005 = 90$, so exhaustion takes $720/90 = 8$ h.
> 3. **The alert never fires**, because 0.4% is below 0.54%. The burn rate is still 8, so the budget runs out in $720/8 = 90$ h. Silence means "not above this line", not "within budget".

> [!question] Transfer: a latency target  
> An image service's target is that **99%** of requests finish within 300 ms, over **28 days**. A queue backs up and 40% of requests exceed 300 ms, although none returns an error.
>
> 1. For 2% of budget in 1 hour, what fraction of slow requests should fire the alert, and how quickly does it fire here?
> 2. A colleague proposes reusing the same rule for a 90% latency target. What do you tell them?

> [!check]- Answer & Why
>
> 1. A "bad event" is now a slow request, and the arithmetic is unchanged. $B^{*} = 0.02 \times 672/1 = 13.44$. The bad-event threshold is $13.44 \times 1\% = 13.44\%$. Detection takes $60 \times 13.44/40 = 20.16$ min, about 20 min 10 s. Counting only errors would have shown nothing.
> 2. **It cannot fire.** The threshold would be $13.44 \times 10\% = 134.4\%$ of requests. The largest possible burn rate for a 90% target is $1/0.10 = 10$. They need a smaller budget share or a longer alert window, so that $B^{*}$ falls below 10.

### Retention Anchors

**Decision triggers**

- "Alert me when X% of budget goes in this much time" means: compute $B^{*}$, then the ratio, then the detection time.
- "Why didn't it fire?" means: compare the observed ratio with $r^{*}$, then check how much of the window the fault had filled.

**Invariants**

- $B^{*} = \text{share} \times \text{SLO window} / \text{alert window}$
- $r^{*} = B^{*} \times (1 - \text{target})$
- $t_{\text{detect}} = W \times r^{*}/E$, given a healthy start and steady traffic
- 2% in 1 hour over 30 days gives **14.4**

**Common traps**

- Using the SLO's allowed error ratio as the threshold without deriving it.
- Treating 14.4 as an error percentage. It is a multiplier.
- Carrying 14.4 over to a 28-day window.
- Assuming the alert fires as soon as the fault's error ratio passes $r^{*}$. The **windowed** ratio has to pass it.
