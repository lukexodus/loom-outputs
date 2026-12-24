## Alerting on Burn Rate

### Advance Organizer

**Where you are.** You can collect metrics from a running cluster and state a reliability promise. This unit turns that promise into an automatic decision about **when to interrupt a human**.

**Two refreshers:**

- **Observing a Cluster:** Prometheus regularly *scrapes* (pulls) numbers from your services and stores them as labelled time series.
- **SLIs, SLOs, and Error Budgets:** an SLI measures the fraction of good events, an SLO is the target for that fraction over a period, and the error budget is the amount of failure the target still allows.

**Spiral back to PromQL.** PromQL is Prometheus's query language. You will reuse `rate` (per-second increase of a counter) and `sum by (...)` (add series together, keeping the named labels).

**Words used here:**

| Word | Meaning |
| --- | --- |
| Alert | A machine-generated statement that "this condition is true now" |
| On-call | The person currently responsible for responding |
| Page | A notification that interrupts that person immediately, even at 3 a.m. |
| Ticket | A to-do item that can wait for working hours |

**The problem.** If you page too often, people start ignoring pages. If you page too rarely, users find the failure first.

> [!question] Entry Prediction  
> Your checkout service promises 99.9% successful requests over 30 days. For each case, choose **page**, **ticket**, or **neither**, and write down why.
>
> - **A.** One pod's CPU sits at 95% for 20 minutes. Errors and response times are normal.
> - **B.** For 1 minute, 50% of requests fail. Then everything recovers.
> - **C.** A steady 0.5% of requests fail, and this continues for days.

> [!check]- Answer & Why
>
> - **A: neither.** No user is being harmed, so no error budget is being spent.
> - **B: neither** (assuming no other errors and steady traffic). That minute used about 1.2% of the month's budget and it is already over.
> - **C: ticket.** It looks small, but it is five times the allowed rate. The month's budget would be gone in 6 days. That is urgent, but it can wait until morning.
>
> The deciding question is never "does this number look scary?" It is "how much of the budget is this using, and how fast?" The rest of the unit computes that.

### Concrete-to-Abstract Model

#### Step 1: count actual failures

Checkout receives a steady 100 requests per second. In 30 days that is 259,200,000 requests. The SLO allows 0.1% to fail, so the budget is **259,200 failed requests**.

| Fraction failing | Failures per second | Budget lasts | Times faster than allowed |
| --- | --- | --- | --- |
| 0.1% | 0.1 | 30 days | 1 |
| 0.5% | 0.5 | 6 days | 5 |
| 2% | 2 | 36 hours | 20 |
| 100% | 100 | 43.2 minutes | 1000 |

#### Step 2: name the last column

**Burn rate** is how many times faster than "exactly on budget" you are spending the error budget.

Let $e$ be the observed error ratio (failed ÷ total) and $S$ the SLO target as a fraction.

$$
B = \frac{e}{1 - S}
$$

For 2% errors against 99.9%: $B = 0.02 / 0.001 = 20$.

**Time to exhaustion** is how long until the budget reaches zero if nothing changes. With SLO period $P$ and fraction $r$ of the budget still unspent:

$$
T_{\text{exhaust}} = \frac{r \times P}{B}
$$

With a full budget, $30 \text{ days} / 20 = 1.5$ days. With only 40% left, it is $0.4 \times 30 / 20 = 0.6$ days.

**Invariant:** burn rate 1 spends exactly the whole budget in exactly the whole SLO period. This assumes traffic stays roughly steady.

#### Step 3: turn "real risk" into a threshold

Decide how much budget loss, over how long, deserves action. In a time span $t$, a burn rate $B$ consumes the fraction $B \times t / P$. Rearranged for a consumed fraction $f$:

$$
B_{\text{threshold}} = \frac{f \times P}{t}
$$

A 30-day period is 720 hours. These are the widely used starting values from Google's *Site Reliability Workbook*. They are sensible defaults that you can tune.

| Budget consumed | In how long | Burn threshold | Response |
| --- | --- | --- | --- |
| 2% | 1 hour | $0.02 \times 720 / 1 = 14.4$ | Page |
| 5% | 6 hours | $0.05 \times 720 / 6 = 6$ | Page |
| 10% | 3 days | $0.10 \times 720 / 72 = 1$ | Ticket |

The span $t$ becomes a **window**: the stretch of recent history over which you measure the error ratio.

#### Step 4: why one window is not enough

A 1-hour window remembers. After errors stop, they stay inside the window for up to an hour, so the alert keeps claiming there is a problem.

**Multi-window alerting** requires two windows to agree:

- The **long window** asks: has enough budget been spent to matter?
- The **short window** (here 1/12 as long) asks: is it still happening?

**Figure: two windows looking back from now (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 185" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Long and short windows looking back from now (svg_diagram)</title>  
<path d="M40 40 V28 H640 V40" fill="none" stroke="currentColor" />  
<text x="340" y="19" text-anchor="middle">1 h window: 2.5% errors, burn 25, above 14.4: YES</text>  
<rect x="290" y="70" width="150" height="40" fill="`#e5484d`" opacity="0.6" />  
<text x="365" y="62" text-anchor="middle">10% errors for 15 min</text>  
<line x1="40" y1="90" x2="640" y2="90" stroke="currentColor" stroke-width="2" />  
<text x="40" y="126" text-anchor="middle">-60 min</text>  
<text x="290" y="126" text-anchor="middle">-35</text>  
<text x="440" y="126" text-anchor="middle">-20</text>  
<text x="640" y="126" text-anchor="middle">now</text>  
<path d="M590 138 V150 H640 V138" fill="none" stroke="currentColor" />  
<text x="650" y="172" text-anchor="end">5 min window: 0% errors, burn 0: NO</text>  
</svg>

YES **and** NO gives NO, so nothing is firing now. The alert did fire while the errors were happening, and it cleared a few minutes after they stopped.

#### Step 5: trace it minute by minute

There are no errors at first. Then 2% of requests fail for 90 minutes, then none. The threshold ratio is $14.4 \times 0.001 = 1.44\%$.

| Minute | 5 min ratio | 1 h ratio | Both above 1.44%? |
| --- | --- | --- | --- |
| 2 | 0.8% | 0.07% | No |
| 4 | 1.6% | 0.13% | No: only the short one |
| 44 | 2.0% | 1.47% | **Yes: page** |
| 90 (errors stop) | 2.0% | 2.0% | Yes |
| 92 | 1.2% | 1.93% | **No: resolved** |

The long window sets how soon the page starts. The short window sets how soon it stops.

For errors that start suddenly after a clean period, with steady traffic, the long window crosses its threshold after about:

$$
t_{\text{detect}} \approx W_{\text{long}} \times \frac{B_{\text{threshold}}}{B}
$$

At burn 20 that is $60 \times 14.4/20 = 43$ minutes. In a total outage (burn 1000) it is under 1 minute. Worse failures page sooner.

#### Step 6: rules and routing

An **alert rule** is a PromQL expression that Prometheus runs repeatedly, plus information to attach when it matches.

| Field | Job |
| --- | --- |
| `alert` | The alert's name |
| `expr` | The condition. A comparison such as `> 0.0144` *discards* series that fail it. Any series left over makes an alert. |
| `for` | Optional. The condition must stay true this long before firing. Until then the alert is *pending*. |
| `labels` | Short tags used to decide where the alert goes, such as `severity` |
| `annotations` | Human-readable text |

Prometheus decides *whether* an alert is firing. A separate program, **Alertmanager**, decides *who hears about it*. This is **routing**: matching an alert's labels to a destination.

```mermaid
flowchart LR
    S["checkout pods<br/>expose counters"] -->|scraped by| P["Prometheus<br/>stores time series"]
    P -->|runs rule repeatedly| Q{"Does expr return<br/>a series?"}
    Q -->|no| I["inactive"]
    Q -->|"yes, 'for' not yet met"| W["pending"]
    Q -->|"yes, 'for' met or unset"| F["firing"]
    F -->|alert with labels| A["Alertmanager<br/>groups and routes"]
    A -->|"severity=page"| G["on-call pager"]
    A -->|otherwise| T["ticket queue"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from numbers to a rule

**Situation.** The SLO is 99.9% over 30 days with a full budget. The last hour shows 1.8% errors and the last 5 minutes show 2.1%.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Budget ratio | $1 - 0.999 = 0.001$ | This is the allowed failure fraction. |
| 2. Burn rates | Long: $18$. Short: $21$ | This puts errors on the scale of the promise. |
| 3. Exhaustion | $30 / 18 \approx 1.7$ days (40 h) | This says how urgent it is. |
| 4. Spent in last hour | $18 \times 1 / 720 = 2.5\%$ | This is more than the 2% we chose to page on. |
| 5. Decision | $18 > 14.4$ and $21 > 14.4$ | Enough was spent and it is still happening, so **page**. |

**Now write the rule from blank**, in this order:

1. Error ratio: failures divided by all requests. Sum each side first, then divide.
2. Threshold: burn rate × budget ratio.
3. Join the long and short windows with `and`.
4. Add the slower page pair with `or`, because either pair alone justifies a page.
5. Label it for routing.

This assumes a request counter named `http_requests_total` with a `code` label holding the HTTP status. `code=~"5.."` is a pattern match meaning "5 followed by any two characters", that is, server errors.

Save this as `slo-alerts.yml`:

```yaml
groups:
  - name: checkout-slo
    rules:
      - alert: CheckoutBudgetPage
        expr: |
          (
            sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[1h]))
              / sum by (job) (rate(http_requests_total{job="checkout"}[1h]))
              > 14.4 * 0.001
            and
            sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[5m]))
              / sum by (job) (rate(http_requests_total{job="checkout"}[5m]))
              > 14.4 * 0.001
          )
          or
          (
            sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[6h]))
              / sum by (job) (rate(http_requests_total{job="checkout"}[6h]))
              > 6 * 0.001
            and
            sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[30m]))
              / sum by (job) (rate(http_requests_total{job="checkout"}[30m]))
              > 6 * 0.001
          )
        labels:
          severity: page
        annotations:
          summary: "Checkout is spending its 30-day error budget fast"

      - alert: CheckoutBudgetTicket
        expr: |
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[3d]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[3d]))
            > 1 * 0.001
          and
          sum by (job) (rate(http_requests_total{job="checkout",code=~"5.."}[6h]))
            / sum by (job) (rate(http_requests_total{job="checkout"}[6h]))
            > 1 * 0.001
        labels:
          severity: ticket
        annotations:
          summary: "Checkout is on course to use up its error budget"
```

**How `and` works here.** It keeps a left-hand result only if the right-hand side has a result with the same labels. Both sides are summed `by (job)`, so they match.

**Why there is no `for`.** The windows already filter out blips. `for: 1h` would delay even a total outage by an hour, and one brief dip would restart the timer.

#### Send it to the right place

Add this to the Prometheus configuration so it loads the rules and knows where Alertmanager is:

```yaml
rule_files:
  - slo-alerts.yml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
```

This is Alertmanager's own configuration. The two web addresses are placeholders for your paging and ticket systems.

```yaml
route:
  receiver: ticket-queue          # default destination
  group_by: [alertname, job]      # bundle matching alerts into one message
  routes:
    - matchers: ['severity="page"']
      receiver: on-call-pager
receivers:
  - name: ticket-queue
    webhook_configs:
      - url: http://tickets.example.internal/alerts
  - name: on-call-pager
    webhook_configs:
      - url: http://pager.example.internal/alerts
```

#### Runnable experiment: test without breaking anything

`promtool`, which ships with Prometheus, can feed made-up data to your rules. In your lab VM, save this beside the rules file as `slo-alerts_test.yml`.

In `values`, `0+120x420` means "start at 0 and add 120, 420 times", one sample per minute.

```yaml
rule_files:
  - slo-alerts.yml
evaluation_interval: 1m
tests:
  # Case 1: steady 2% errors must page
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="checkout",code="200"}'
        values: '0+5880x420'
      - series: 'http_requests_total{job="checkout",code="500"}'
        values: '0+120x420'
    alert_rule_test:
      - alertname: CheckoutBudgetPage
        eval_time: 400m
        exp_alerts:
          - exp_labels:
              job: checkout
              severity: page
            exp_annotations:
              summary: "Checkout is spending its 30-day error budget fast"
  # Case 2: one minute at 50% errors must stay quiet
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="checkout",code="200"}'
        values: '0+6000x360 2163000 2169000+6000x5'
      - series: 'http_requests_total{job="checkout",code="500"}'
        values: '0+0x360 3000+0x6'
    alert_rule_test:
      - alertname: CheckoutBudgetPage
        eval_time: 362m
        exp_alerts: []
```

```bash
promtool check rules slo-alerts.yml      # is the file well formed?
promtool test rules slo-alerts_test.yml  # does it behave as intended?
```

Both should report success. Then change `14.4` to `5` in the rule and rerun. Case 2 should now fail, because the blip pages.

#### Faded practice

> [!question] Fill in the blanks  
> A reports service has an SLO of **99.5%** over 30 days and a full budget.
>
| Window | Observed errors | Burn rate |
| --- | --- | --- |
| 1 h | 4.0% | ___ |
| 5 min | 5.0% | ___ |
| 6 h | 3.5% | ___ |
| 30 min | 4.0% | ___ |
>
> 1. Budget ratio = ___
> 2. Error-ratio threshold for burn 14.4 = ___ and for burn 6 = ___
> 3. Does it page? Through which pair?
> 4. Using the 1 h burn rate, time to exhaustion = ___

> [!check]- Answer & Why
>
> 1. $1 - 0.995 = 0.005$.
> 2. $14.4 \times 0.005 = 7.2\%$ and $6 \times 0.005 = 3\%$. The burn thresholds stay the same, but the error ratios change with the SLO.
> 3. Burn rates are 8, 10, 7, and 8. The 1 h / 5 min pair is **not** met (8 is below 14.4). The 6 h / 30 min pair **is** met (7 and 8 are above 6). It **pages**, because the pairs are joined with `or`.
> 4. $30 / 8 = 3.75$ days.
>
> A single fast-burn rule would have missed this. It is too slow to trip 14.4, yet it used $7 \times 6/720 \approx 5.8\%$ of the month's budget in six hours.

#### Misconception repair

**Misconception 1: "High CPU (or any resource threshold) should page someone."**

A busy CPU may be doing exactly what you paid for. Page on **symptoms**, meaning what users experience: failures and slowness. Keep CPU, memory, and similar measurements for finding the **cause**.

If CPU really does hurt users, for example when a `cpu.max` limit throttles a service and responses slow down, a latency SLO will burn and alert you.

*Boundary:* some failures give advance warning before any user notices, such as a disk filling up or a TLS certificate nearing expiry. Alerting on those is reasonable when a person must act before a known deadline. Choose page or ticket by how much time remains.

**Misconception 2: "Any brief error spike deserves an immediate page."**

Compare two spikes against the 99.9% SLO, each in an otherwise error-free period with steady traffic:

| Spike | 1 h burn rate | Budget used | Page? |
| --- | --- | --- | --- |
| 50% errors for 1 min | 8.3 | 1.2% | No |
| 100% errors for 2 min | 33 | 4.6% | Yes, while the 5 min window still sees it |

Briefness is not the test. **Budget consumed** is. A short, severe spike can rightly page. That alert clears soon after recovery, but the person has already been interrupted. If that is more sensitive than you want, change the budget fraction you page on, deliberately.

#### Where this model breaks

| Condition | What goes wrong | What to do |
| --- | --- | --- |
| Very low traffic, such as 20 requests per hour | One failure is 5%, which is burn 50 against 99.9%, so it pages | Use longer windows, send artificial test requests, or revisit the SLO |
| Service cannot be scraped, or requests never reach it | No new data or no counted errors, so the ratio stays silent | Also alert on `up == 0` (Prometheus sets `up` to 0 when a scrape fails) and measure errors where requests enter |
| Target disappears from service discovery | There is no `up` series at all | Alert with `absent(up{job="checkout"})`, which returns a result when nothing matches |
| Traffic varies strongly | Time to exhaustion becomes only an estimate | Treat it as "at the current pace" |
| Less history than the window length | A "6 h" ratio really covers less time | Be cautious with new services |

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Explain the cause  
> A colleague wants to simplify the page rule to a single window. What goes wrong with only the 1 h window? With only the 5 min window?

> [!check]- Answer & Why  
> **Only 1 h:** the alert keeps firing after recovery, because old errors remain inside the window until enough time passes. The responder is told about a problem that has stopped.
>
> **Only 5 min:** short blips cross the threshold although they use very little budget. In a 1-minute spike at 50%, the 5-minute burn is 100 while the 1-hour burn is only 8.3.
>
> The long window supplies **significance** and the short window supplies **current relevance**. `and` demands both.

> [!question] 2. Write it from blank  
> A search service promises that **99% of requests finish within 0.5 s** over 30 days. It exposes a histogram named `http_request_duration_seconds` with a bucket boundary at 0.5, under `job="search"`.
>
> 1. Write the complete page rule.
> 2. If 30% of requests become slow, what is the burn rate, how long would a full budget last, and about when would the page fire after a clean period?

> [!check]- Answer & Why  
> A "bad event" is now a slow request. The bucket counts the requests at or under 0.5 s, so the bad ratio is 1 minus the good ratio. The budget ratio is 0.01.
>
> 
>
```yaml
groups:
  - name: search-slo
    rules:
      - alert: SearchLatencyBudgetPage
        expr: |
          (
            1 - sum by (job) (rate(http_request_duration_seconds_bucket{job="search",le="0.5"}[1h]))
              / sum by (job) (rate(http_request_duration_seconds_count{job="search"}[1h]))
              > 14.4 * 0.01
            and
            1 - sum by (job) (rate(http_request_duration_seconds_bucket{job="search",le="0.5"}[5m]))
              / sum by (job) (rate(http_request_duration_seconds_count{job="search"}[5m]))
              > 14.4 * 0.01
          )
          or
          (
            1 - sum by (job) (rate(http_request_duration_seconds_bucket{job="search",le="0.5"}[6h]))
              / sum by (job) (rate(http_request_duration_seconds_count{job="search"}[6h]))
              > 6 * 0.01
            and
            1 - sum by (job) (rate(http_request_duration_seconds_bucket{job="search",le="0.5"}[30m]))
              / sum by (job) (rate(http_request_duration_seconds_count{job="search"}[30m]))
              > 6 * 0.01
          )
        labels:
          severity: page
        annotations:
          summary: "Search is too slow, too often"
```
>
> Burn rate is $0.30 / 0.01 = 30$, so a full budget lasts $30/30 = 1$ day. The 1 h pair crosses after about $60 \times 14.4/30 \approx 29$ minutes. The 6 h pair would need 72 minutes, so the faster pair fires first.

> [!question] 3. Transfer to a new boundary  
> Someone copies the 14.4 rule onto a batch-upload service whose SLO is **90%**. During a total outage, will the 1 h / 5 min pair fire? Why?

> [!check]- Answer & Why  
> **No.** The largest possible error ratio is 100%, so the largest possible burn rate is $1 / (1 - 0.90) = 10$. The rule asks for an error ratio above $14.4 \times 0.10 = 144\%$, which cannot happen.
>
> The 6 h / 30 min pair (above 60% errors) could still fire, but much later. With loose SLOs, recompute thresholds from the budget fraction and time span you care about, and check that they are below $1/(1-S)$.

### Retention Anchors

**Core primitives**

- Burn rate: $B = e / (1 - S)$
- Time to exhaustion: remaining fraction × SLO period ÷ $B$
- Threshold: budget fraction × SLO period ÷ time span
- Error-ratio threshold in the rule: $B_{\text{threshold}} \times (1 - S)$
- Alert rule decides *whether*; Alertmanager routing decides *who*

**Causal edges**

- Higher burn rate → budget runs out sooner → more urgent response
- Long window above threshold → enough budget was spent to matter
- Short window above threshold → it is still happening
- Errors stop → short window drains first → alert clears

**Boundary conditions**

- Page on user-facing symptoms; use resource measurements to find causes.
- 14.4, 6, and 1 are defaults for a 30-day period, not laws.
- Low traffic makes ratios jumpy.
- Missing data does not mean healthy.
- A threshold at or above $1/(1-S)$ can never fire.
