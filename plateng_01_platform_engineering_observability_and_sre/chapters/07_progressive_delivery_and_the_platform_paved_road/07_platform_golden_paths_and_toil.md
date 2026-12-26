## Platform Golden Paths and Toil

### Advance Organizer

You can already write probe contracts, one canonical event per request, trace propagation, burn-rate alerts and rollout gates for **one** service. This unit asks what happens when there are thirty services, and each new one starts from an empty folder.

The answer has three parts:

- **Toil:** the repeated hand work of keeping services running.
- **Golden-path service template:** a ready-made starting point that already contains the reliability basics.
- **Safe defaults with escape hatches:** how that starting point stays safe without trapping teams whose needs differ.

A **platform** here means the shared tools and defaults that other engineering teams use to run their own services. This unit covers reliability defaults only. Permissions and container isolation belong to SecEng 04, and attacker timelines belong to SecEng 05.

> [!question] Entry Prediction  
> A platform team can add these to every new service. Which should be switched on **with no input from the service team**?
>
> 1. A liveness endpoint that checks only the process itself
> 2. One structured event per request
> 3. A 99.9% success target
> 4. Automatic retries on failed outbound calls
> 5. Canary gates that halt when telemetry is missing
>
> Write down your five yes/no answers before opening the box.

> [!check]- Answer & Why  
> **1, 2 and 5: yes.** The right answer is nearly the same for every service, and leaving them out causes harm that stays hidden until an outage.
>
> **3: only as a starting value.** A number can be pre-filled, but only the team knows what reliability its users can notice.
>
> **4: no.** Retrying is safe only if repeating the operation is harmless (**idempotency**). The template cannot know whether "charge this card" is safe to repeat, so retries stay off until the team declares it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a service built from an empty folder

The `quote` service returns price quotes. It runs 6 instances, receives 400 requests per second, and calls an `inventory` service. A capable team built it by hand.

```text
Day 3  14:02  v1.4 deployed to all 6 instances at once
       14:02  error ratio 0.1% -> 4%, unnoticed for 25 minutes

Day 9  11:10  inventory typical response time 80 ms -> 2.4 s
       11:10  quote: 1 s timeout per attempt, 3 attempts, no pause
       11:10  load on inventory 400/s -> 1,200/s
       11:11  quote instances killed for exceeding memory, restart, killed again
       11:12  on-call (person on duty) receives 14 instance-restart alerts
       11:12  "CPU above 80%" alert stays silent (CPU is about 30%)
       11:30  slow trace: one quote span of 3,000 ms with nothing inside it
```

Check the memory kill with Little's law (in-flight work = arrival rate × time in system). Each request now waits through three 1 s timeouts:

$$
400 \times 3 = 1200 \text{ requests in flight} = 200 \text{ per instance}
$$

An instance uses 250 MB at rest and about 1.5 MB per waiting request:

$$
250 + 200 \times 1.5 = 550 \text{ MB} > 512 \text{ MB limit}
$$

Each kill moves that load to the survivors, which is a shrinking-capacity spiral.

#### Representational: every failure is a missing default

| What the trace showed | What was missing | Could it have come ready-made? |
| --- | --- | --- |
| Bad version reached all instances | Canary with gates | Yes |
| Load on `inventory` tripled | Retry limit, retry budget, backoff with jitter | Yes |
| Memory kill loop | Limit on in-flight requests | Yes, with a number to confirm |
| 14 alerts, none about users | SLO burn-rate alert | Mostly |
| Empty 3,000 ms span | Client span and `traceparent` on outbound calls | Yes |

The team had not *decided* to retry without a budget or deploy without a canary in any careful sense. An empty folder has defaults too, and they are usually "none".

#### Abstract: three definitions

**Toil** is operational work that is mostly:

- **manual and repetitive:** a person does the same steps again;
- **automatable:** a program could do it, because it needs little judgment;
- **reactive:** it interrupts you, rather than being planned;
- **without lasting value:** the system is no better afterwards;
- **growing with scale:** twice the services means about twice the work.

This follows the description in Google's *Site Reliability Engineering* book. Unpleasant work is not automatically toil. Diagnosing a failure nobody has seen before is hard work that needs judgment.

A **golden-path service template** (also called a **paved road**) is a supported, versioned starting point. A team that follows it gets working probes, telemetry, an SLO, alerts and rollout gates with very little effort.

**Safe defaults with escape hatches:**

- A **default** is what you get if you do nothing.
- A **safe** default is chosen so that, when it is wrong for you, the harm is small and visible.
- An **escape hatch** is a supported, recorded way to change one default.

<!-- tapestry-visual:start id=ch07.it07.v1 -->
![A paved road with guard rails, a service station and a signposted exit crosses rough open ground; a vehicle on the road moves easily while one off it struggles.](Attachments/ch07_it07_v1.jpg)
*The paved road is the easy default. Rails catch some mistakes, and marked exits are supported ways to differ.*
<!-- tapestry-visual:end id=ch07.it07.v1 -->

**How the picture maps:** the road is the template, the rails are automated gates, the station is shared tooling, and the signposted exit is an override.

**Where it breaks:**

- A real road stays put. A template can change, and a bad change can affect every service that takes the new version.
- A guard rail stops any car. A gate stops only what it measures.
- A road exit takes you off the road entirely. An override changes one setting, and everything else stays paved.

#### Rule: sorting what goes into a template

For each decision a new service needs, ask in order:

1. **Can only the team know it** (who owns this, what users care about, whether an operation is safe to repeat)? Then **require it**, or keep the risky behaviour off until it is declared.
2. **Does the right value depend on the service** (memory limit, deadline, SLO target)? Then **ship a cautious starting value** that the team can override.
3. **Is the right answer nearly the same everywhere** (event shape, trace headers, halting on missing telemetry)? Then **switch it on**.

#### Worked example: writing the template

The settings below are in YAML (indented `name: value` text). The format is invented for teaching and is not any real tool's schema.

**Step 1: probes and shutdown.**

```yaml
template: http-service
version: 3

probes:
  liveness:           # failure means restart
    path: /live       # checks only this process
    period_s: 10
    timeout_s: 1
    failure_threshold: 3
  readiness:          # failure means stop sending traffic
    path: /ready      # startup complete and not draining
    period_s: 5
    timeout_s: 1
    failure_threshold: 2
shutdown:
  drain_s: 30         # fail readiness, then finish in-flight work
```

*Why:* neither probe calls a shared dependency. A slow database therefore cannot restart or eject every instance at once.

**Step 2: limits and outbound calls.**

```yaml
resources:
  memory_limit_mb: 512
  max_in_flight: 100        # per instance; reject above this
calls:
  deadline_ms: 1000         # whole request, passed downstream
  per_attempt_timeout_ms: 400
  attempts: 1               # no retry until declared idempotent
  backoff: exponential_with_jitter
  retry_budget_ratio: 0.10  # retries add at most about 10%
```

*Why:* the in-flight limit keeps memory near $250 + 100 \times 1.5 = 400$ MB. The 1.5 MB figure differs between services, so both numbers are starting values to confirm.

**Step 3: telemetry.**

```yaml
telemetry:
  request_event: [request_id, trace_id, route, version,
                  duration_ms, outcome, error_type]
  keep: {errors: 1.0, successes: 0.05}
  never_log: [authorization_header, card_number, request_body]
  metrics: [requests_total, errors_total, duration_histogram,
            in_flight, memory_used]
  metric_labels: [route, status_class, version]   # bounded only
  traces: {propagate: w3c_traceparent}
```

Settings alone do not move a trace header. The template also ships **middleware**, meaning code that runs around every request and outbound call:

```python
def handle(request):
    parent = extract(request.headers)        # read incoming traceparent
    with span("server", parent=parent):
        return app(request)

def call_out(url, headers):
    with span("client"):
        inject(headers)                      # write traceparent onward
        headers["deadline-ms"] = str(remaining_ms())
        return http_get(url, headers, timeout=attempt_timeout())
```

It also ships a **propagation test**: send in a known trace ID, record the headers that reach a fake dependency, and check that the trace ID matches and the parent span ID is new.

**Step 4: SLO, alerts and budget policy.**

```yaml
slo:
  indicator: good_events / valid_events
  target: 0.999                  # starting value; team confirms
  window_days: 30
  latency_threshold_ms: REQUIRED
alerts:
  page:   {budget_share: 0.02, long_h: 1,  short_h: 0.083, min_events: 100}
  ticket: {budget_share: 0.10, long_h: 72, short_h: 6}
budget_policy:
  slow_releases_below_remaining: 0.25
  pause_feature_releases_below_remaining: 0.0
  exception_approver: REQUIRED
```

The template stores the *inputs* and computes the thresholds. With a 720-hour window:

$$
\text{page} = \frac{0.02 \times 720}{1} = 14.4 \qquad \text{ticket} = \frac{0.10 \times 720}{72} = 1.0
$$

At a 0.999 target the bad-event allowance is 0.001. The page therefore fires when the bad-event ratio exceeds $14.4 \times 0.001 = 1.44\%$ in both the long and short windows. If a team changes the target, the thresholds update with it.

**Step 5: rollout gates.**

```yaml
rollout:
  canary_steps_percent: [5, 25, 100]
  min_requests_per_step: 1000
  compare_against: concurrent_baseline
  abort_when: canary_burn > page_burn and canary_bad_ratio > baseline_bad_ratio
  halt_when: telemetry_missing or baseline_burn > page_burn
```

*Why:* comparing with the old version running at the same moment avoids blaming the new one for a problem both share. A shared problem still halts promotion.

**Step 6: the team's file, which is all they write.**

```yaml
uses: http-service@3
service: quote
owner: team-pricing
slo: {latency_threshold_ms: 400}
budget_policy: {exception_approver: pricing-lead}
calls:
  inventory:
    idempotent: true    # read-only lookup
    attempts: 2
overrides:
  - field: probes.liveness.failure_threshold
    value: 6
    reason: "config reload pauses the process for about 40 s"
    owner: team-pricing
    expires: 2027-03-31
```

The default restarts after about $10 \times 3 = 30$ s of failed probes, so a 40 s pause would cause a restart. The override allows about 60 s. On expiry, the owner gets a review ticket. The value should not silently snap back, because that could itself cause an outage.

```mermaid
flowchart LR
    T["Template version 3<br/>owned by platform team"] --> R["Combine the two files"]
    S["Service file<br/>owned by service team"] --> R
    R -->|"required field missing"| X["Build stops"]
    R -->|"complete"| C["Full declared configuration"]
    C --> L["Reconciliation loop"]
    L --> P["Running service"]
```

**Step 7: replay Day 3 and Day 9.**

| Measure | Hand-built | Template (predicted) |
| --- | --- | --- |
| Failed requests from bad v1.4 | about 24,000 | about 40 before abort |
| Load on `inventory` | 1,200/s | at most about 440/s |
| In flight per instance | 200 | at most about 67 |
| Memory per instance | 550 MB, killed | about 350 MB |
| Alerts to on-call | 14 restarts | 1 page on budget burn |
| Slow trace | empty gap | client span names the slow call |

For Day 3: 25 minutes at 400/s is 600,000 requests, and 4% of those is 24,000. A 5% canary reaches 1,000 requests in 50 seconds, with about 40 failures. For Day 9: $400 \times 1\text{ s} \div 6 \approx 67$.

`quote` requests **still fail** while `inventory` is slow. The template contains the damage but does not repair the dependency. These figures are predictions from arithmetic, so a load test should confirm them.

#### Faded example: your turn

`receipt-mailer` takes messages from a queue and sends email receipts. It receives no web requests, so the HTTP template fits poorly.

> [!question] Complete steps 3 to 5
>
> 1. **Liveness (given):** the consumer loop has completed a pass recently, including an empty check of the queue. Requiring a *processed message* would restart an idle, healthy consumer.
> 2. **Indicator (given):** receipts sent within 10 minutes of being queued, divided by receipts accepted. The target is 0.99 over 30 days.
> 3. **Signals:** which two queue measurements must the template add, and where does trace context travel?
> 4. **Retries:** what must the team declare before a failed message is processed again?
> 5. **Alerts:** using the same page and ticket settings, what bad-event ratios trigger each?

> [!check]- Answer & Why  
> **3.** Add **queue depth** and **oldest-message age**. Trace context travels in **message metadata**, with span links if messages are batched. Request-header middleware alone would break the trace at the queue.
>
> **4.** The team must declare how sending is made **idempotent**, because redelivering a message is a retry. A receipt ID recorded as "sent" helps, but a crash between sending and recording can still duplicate the email. Closing that gap needs the mail provider to reject a repeated ID.
>
> **5.** The burn thresholds stay 14.4 and 1.0, and the allowance is now 0.01. Page at **14.4% bad**, ticket at **1% bad**.
>
> **One trap:** if the consumer stalls and you count only *sent* receipts, there are no events and no alert. Count overdue unsent receipts as bad, and watch oldest-message age.

### First-Principles Mechanism & Misconceptions

#### Why this works

A hand-built setup asks every team to make every decision again, often under deadline. A template makes a decision once and reuses it. It works when the reliable choice is also the **easiest** choice.

The saving can be checked. Suppose hand setup takes 12 hours per service and template setup takes 1 hour. Building the template costs 80 hours and a year of upkeep costs 24. It pays off in the first year when:

$$
n \times (12 - 1) \geq 80 + 24 \quad\Rightarrow\quad n \geq 9.45
$$

That means 10 new services. This counts setup time only, not avoided outages or repeated operational work.

#### Boundary conditions

- **A template spreads mistakes too.** It is a shared failure cause. Treat a new template version as a configuration change that is a deployment: try it on a few services first.
- **Copies do not receive fixes.** If teams copy the files once and edit freely, version 4's repair never reaches them. Referring to `http-service@3` keeps the upgrade path.
- **A template cannot choose what users care about.** A generated indicator that counts the wrong events produces tidy, useless alerts.
- **Few, similar services may not justify one.** A short shared example can be enough.

#### Misconception 1: "A platform is a mandatory tool list everyone uses unchanged"

**Predict:** forcing identical probe settings on 30 services makes all of them more reliable.

**Refute:** with a mandatory 30 s liveness limit, `quote` restarts during its 40 s reload. The rule creates the outage. Teams that cannot follow a rule also tend to work around it privately, where nobody can see.

**Repair:** make the path the easiest supported option, and make each difference visible, owned and revisited. A few protections may need review before anyone can remove them, such as `never_log`.

#### Misconception 2: "Platform engineering is operations under a new name"

**Predict:** a team that quickly handles every "please create our dashboard" ticket is doing platform engineering.

**Refute:** 30 services mean 30 rounds of that ticket. Fast hand work is still toil that grows with the number of services.

**Repair:** **platform engineering** builds a product that other developers use by themselves. Those developers are its users. The platform team still operates that product, but success means a new service needs few or no tickets.

#### Misconception 3: three tempting template defaults

| Predict | Refute | Repair |
| --- | --- | --- |
| "Default every service to 99.99%." | That allows 4.32 bad minutes per 30 days, instead of 43.2 at 99.9%. A human response can use more than that, and serial dependencies may make the target unreachable. | Start modestly and require a reason to tighten. |
| "A CPU alert catches slow requests." | On Day 9 requests waited 3 s while CPU sat near 30%. Waiting uses little CPU. | Alert on user-facing latency and errors. Use saturation measures to locate the problem. |
| "Log everything, so debugging is easy." | Retry storms multiply log volume, which can back up the log pipeline just when you need it. Bodies may hold sensitive data. | Use one canonical event, keep all errors and sample successes. |

### Contrasting Cases

|  | A: `quote` on the HTTP path | B: `receipt-mailer` on a queue path | Non-example: wiki checklist | Non-example: mandate |
| --- | --- | --- | --- | --- |
| What the team gets | Working config and code | Working config and code | 40 instructions | A required tool list |
| Effort to be reliable | Low | Low | Repeated by hand | Low only if you fit |
| Signals | Request rate, errors, duration, in flight | Queue depth, oldest age, processing outcome | Whatever was remembered | Same for all |
| Differing | Recorded override | Recorded override | Silent skipping | Forbidden or hidden |
| Golden path? | **Yes** | **Yes** | **No** | **No** |

A and B share the principle but not the settings. An organisation can offer more than one paved road.

The same care applies to the word toil:

| Task | Toil? | Reason |
| --- | --- | --- |
| Restarting a memory-killed instance by hand every night | Yes | Repeated, reactive and leaves no improvement |
| Copying the same alerts into each new service | Yes | Automatable and grows with service count |
| Diagnosing an unfamiliar cascade | No | Needs fresh judgment |
| Building the template | No | Leaves lasting value |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does the template store budget share and window lengths, and not a fixed error-ratio threshold? What page threshold does a team with a 0.995 target get?

> [!check]- Answer & Why  
> The threshold depends on the target. Storing the inputs lets it follow the target automatically. The burn threshold stays 14.4, and the page fires above $14.4 \times 0.005 = 7.2\%$ bad in both windows. A fixed 1.44% would page this team far too early.

> [!question] 2. Discrimination  
> A team wrote a script that restarts a leaking service when an engineer runs it, four times a week. Is running it toil? Is writing a fix for the leak toil?

> [!check]- Answer & Why  
> Running the script is **toil**: it is repeated, reactive, automatable and leaves the leak in place. The script shortened each occurrence but did not remove the work. Fixing the leak is **not toil**, because its value lasts.

> [!question] 3. Novel transfer: read the telemetry  
> `cart` uses the template. It receives 300 requests per second and calls `catalog`. You measure 1,140 attempts per second reaching `catalog`, whose typical response time is now 900 ms. The service file contains:
>
> 
>
```yaml
calls:
  deadline_ms: 2000
  retry_budget_ratio: null
  catalog: {idempotent: true, attempts: 4}
```
>
> What is the amplification, what caused it, and what do you change first?

> [!check]- Answer & Why  
> Amplification is $1140 / 300 = 3.8$. Attempts time out at 400 ms, the longer deadline leaves room for up to four, and no budget caps them.
>
> **First, restore the retry budget to 0.10.** That is the brake: load falls to at most about 330/s. Then return attempts and deadline to safer values.
>
> Requests will still time out while `catalog` needs 900 ms. Reducing load gives it room to recover but does not guarantee it. The configuration also shows overrides with no reason, owner or expiry, so the template should reject unrecorded changes.

> [!question] 4. Write the configuration  
> `search` handles 100 requests per second on 2 instances. Valid queries can take 2 s, so it needs a 3,000 ms deadline and a 2,500 ms attempt timeout. Write the overrides. What else must be rechecked?

> [!check]- Answer & Why
>
> 
>
```yaml
overrides:
  - field: calls.deadline_ms
    value: 3000
    reason: "valid queries take up to 2 s"
    owner: team-search
    expires: 2027-06-30
  - field: calls.per_attempt_timeout_ms
    value: 2500
    reason: "400 ms would cut off valid queries"
    owner: team-search
    expires: 2027-06-30
```
>
> Recheck **capacity**. If requests are held for 3 s, $100 \times 3 = 300$ are in flight, or 150 per instance. That exceeds the limit of 100, so requests would be rejected. Add instances, or raise the limit only after checking memory and load-testing. Also set the required latency threshold to what users expect, which is not automatically the deadline.

> [!question] 5. Spiral link: probes  
> A team overrides readiness so `/ready` queries the shared database. The database slows to 2 s. What happens with the template's probe timings?

> [!check]- Answer & Why  
> Each probe exceeds its 1 s timeout. After two failures, roughly 10 s, **every** instance is marked not ready and traffic has nowhere to go. A slowdown becomes a full outage, including for requests that never needed the database. The escape hatch records a choice but does not make it correct, so this override deserves review.

> [!question] 6. Spiral link: events and traces  
> A `quote` event shows `outcome: timeout`. Its trace has a 400 ms client span to `inventory` with no child. `inventory` logs the same request ID under a different trace ID. Where is the link broken, and which template piece should catch it?

> [!check]- Answer & Why  
> The request arrived, as the shared request ID shows, but its trace ID changed. Either `quote` sent no usable `traceparent`, or `inventory` did not extract it. Inspect the header `inventory` received to tell these apart. The **propagation test** should catch a fault in either side's middleware, provided each side is tested: outbound injection in `quote` and inbound extraction in `inventory`.

### Retention Anchors

**Primitives**

- **Toil:** repeated, automatable operational work that leaves nothing better and grows with scale.
- **Golden path:** the supported, versioned, easiest way to start a reliable service.
- **Safe default:** what you get by doing nothing, chosen to limit harm.
- **Escape hatch:** a change to one setting with a reason, owner and expiry.

**Causal edges**

- Empty folder → decisions remade or skipped → repeated failures and toil.
- Same answer everywhere → switch it on. Depends on the service → starting value. Only the team knows → require it.
- Stored target and alert policy → derived thresholds that stay consistent.
- Shared template → shared fixes **and** shared mistakes, so roll out its changes gradually.

**Refuted**

- A platform is **not** an unchangeable tool mandate.
- Platform engineering is **not** faster ticket handling.
- A higher SLO, a CPU alert or more logs is **not** automatically safer.
