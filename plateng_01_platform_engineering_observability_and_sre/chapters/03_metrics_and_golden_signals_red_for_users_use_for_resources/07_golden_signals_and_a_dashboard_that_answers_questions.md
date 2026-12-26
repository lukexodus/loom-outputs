## Golden Signals and a Dashboard That Answers Questions

### Advance Organizer

**Where you are.** You can compute RED (request Rate, Errors, Duration) for what users experience, and USE (Utilization, Saturation, Errors) for each resource. This unit arranges those numbers on one screen.

**Refresher.** CPU utilization does not predict tail latency, because a request can wait a long time for something else, such as a free database connection, while the CPU is mostly idle.

**Problem solved.** It is 3 a.m. and an alert wakes you. The service's dashboard (a screen of graphs) has 40 **panels** (one panel is one graph or number). Which do you read first, and what would each answer make you do?

**New terms**

- **Four golden signals:** latency (how long requests take), traffic (how much demand arrives), errors (how many requests fail), and saturation (how much work is waiting on a resource that is full or nearly full).
- **Overview-to-detail layout:** the top of the screen says *whether* users are hurt, and lower rows narrow down *where*.
- **Deploy marker:** a vertical line drawn on a graph at the moment new code or configuration was released.

Google's Site Reliability Engineering book recommends the four golden signals as the minimum to watch on a user-facing system. They combine ideas you already have:

| Golden signal | What you already know | Watch out for |
| --- | --- | --- |
| Latency | RED Duration | Split successes from failures |
| Traffic | RED Rate | Demand at *each* service, not only the first |
| Errors | RED Errors | A wrong result reported as success is not counted |
| Saturation | USE Saturation | Only covers resources you chose to measure |

> [!question] Entry Prediction  
> A team graphs four things for its checkout service, measured where user requests first arrive: p99 latency, traffic, error ratio, and CPU utilization as "saturation". Each graph has one line for the whole service, with one point every 5 minutes.
>
> Which of your five earlier failures will show clearly: retry storm, thundering herd, out-of-memory (OOM) loop, bad canary, unaccounted gap? Write down a yes, partly, or no for each, with a reason.

> [!check]- Answer & Why
>
> - **Retry storm: partly to clearly.** Errors and latency rise. The extra calls to a downstream service do not appear in front-door traffic.
> - **Thundering herd: partly, or not at all.** A spike lasting seconds gets averaged into a 5-minute point.
> - **OOM loop: partly, or not at all.** Brief errors may show, but memory is not graphed.
> - **Bad canary: faint.** The healthy majority dilutes it.
> - **Unaccounted gap: the delay shows, its location does not.** A silent failure does not show at all.
>
> CPU is also the wrong choice for saturation, since it measures how busy one resource is and says nothing about work waiting elsewhere.

### Concrete-to-Abstract Model

#### Concrete: one page, two dashboards

Checkout receives 200 requests per second. Its target is that 99.9% succeed. A new version is running on a **canary** (one instance given a small share of traffic first), which takes 5% of requests.

An alert fires. On a 40-panel dashboard, you scroll past CPU, disk, thread counts and network bytes, looking for "something odd". Several things look slightly odd.

On a question-driven dashboard, you read in order:

1. *Are users hurt?* The error ratio is 0.3%, against an allowed 0.1%.
2. *What changed?* A deploy marker sits just before the rise.
3. *Which part?* Split by version: old 0.11%, canary 4%.
4. *What do I do?* Send traffic back to the old version, then check that errors fall.

#### Representation: the path through the screen

```mermaid
flowchart TD
  A["Row 1: Are users hurt?<br/>latency, traffic, errors, saturation"]
  A -->|"yes"| B["Markers: what changed, and when?"]
  A -->|"no"| S["No harm that these signals can see"]
  B --> C["Row 2: Which part?<br/>by version, instance, dependency"]
  C --> D["Row 3: Which resource is full or failing?<br/>utilization, saturation, resource errors"]
  D --> E["Leave the dashboard:<br/>filter events to find which requests, and why"]
```

The last step uses the division of labour you learned. Metrics say *how much* and *since when*. Wide events (one detailed record per request) say *which requests* and what happened to them. A user ID does not belong on a panel, because as a metric label it would create one time series per user.

#### Abstract: the invariant

> **Every panel answers a named question, and each possible answer tells you where to look next or what to do.**

If you cannot write the question above a panel, it does not belong on this screen. It can live on a separate reference page.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: design checkout's dashboard

Checkout has several instances, calls a payment service, and reads inventory through a cache backed by a database.

| Step | Question | Panel | Why it is here |
| --- | --- | --- | --- |
| 1 | Are users failing? | Error ratio and burn rate, with the target line | Ties the graph to the error budget |
| 2 | Are users waiting? | p50 and p99, successes and failures separate | Fast failures can make combined latency look *better* |
| 3 | Has demand changed? | Requests per second at the front door | Separates "more users" from "same users, worse service" |
| 4 | Is work piling up? | Requests waiting for a database connection | A known scarce resource |
| 5 | Is it one version or instance? | Errors and p99 split by each | Exposes a failing subset |
| 6 | Is a dependency receiving extra calls? | Outgoing calls per second ÷ incoming requests per second | Reveals retry amplification |
| 7 | Is a resource filling or failing? | Memory against limit per instance, OOM kill count, cache hit ratio, database query rate | Reaches the OOM loop and the herd |

Rows 1–4 are the **overview**. Rows 5–7 are **detail**, read only after the overview shows harm. Draw deploy markers on *all* of them, so you can line up times by eye.

#### Worked Example B: why the split and the marker matter

Save this as `golden.py` and run `python3 golden.py`. The counts are illustrative figures for one minute.

```python
# (version, requests, errors) over 60 seconds
rows = [("v1", 11400, 12), ("v2-canary", 600, 24)]
allowed = 1 - 0.999

def show(name, requests, errors):
    ratio = errors / requests
    print(f"{name:10} traffic={requests/60:6.1f}/s "
          f"errors={ratio:.2%} burn={ratio/allowed:4.1f}")

total_requests = 0
total_errors = 0
for version, requests, errors in rows:
    total_requests += requests   # add counts first,
    total_errors += errors       # divide afterwards
show("all", total_requests, total_errors)

for version, requests, errors in rows:
    show(version, requests, errors)
```

Output:

```text
all        traffic= 200.0/s errors=0.30% burn= 3.0
v1         traffic= 190.0/s errors=0.11% burn= 1.1
v2-canary  traffic=  10.0/s errors=4.00% burn=40.0
```

The total says "burning budget three times too fast". The split says where: the canary burns it 40 times too fast. The script adds counts before dividing, because averaging the two percentages would give the tiny canary the same weight as the large old version.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="After a deploy marker the canary error ratio jumps to 4 percent while all traffic reaches 0.3 percent and the old version stays at 0.1 percent">  
 <title>Error ratio around a canary deploy (svg_diagram)</title>  
 <text x="50" y="20" font-size="13" fill="currentColor">Error ratio around a canary deploy (svg_diagram)</text>  
 <path d="M50 40 V220 H600" fill="none" stroke="currentColor" stroke-width="1" />  
 <text x="18" y="224" font-size="11" fill="currentColor">0%</text>  
 <text x="18" y="152" font-size="11" fill="currentColor">2%</text>  
 <text x="18" y="80" font-size="11" fill="currentColor">4%</text>  
 <line x1="260" y1="36" x2="260" y2="220" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <text x="266" y="48" font-size="12" fill="currentColor">deploy marker: v2 canary</text>  
 <path d="M262 216 L290 76 H470" fill="none" stroke="`#e8590c`" stroke-width="2.5" />  
 <path d="M50 216 H260 L290 209 H470" fill="none" stroke="`#1c7ed6`" stroke-width="2.5" />  
 <path d="M50 217 H470" fill="none" stroke="`#868e96`" stroke-width="1.5" stroke-dasharray="3 3" />  
 <text x="478" y="80" font-size="12" fill="currentColor">canary only: 4%</text>  
 <text x="478" y="206" font-size="12" fill="currentColor">all traffic: 0.3%</text>  
 <text x="478" y="222" font-size="12" fill="currentColor">v1 only: 0.1%</text>  
 <text x="270" y="244" font-size="11" fill="currentColor">time →</text>  
</svg>

A marker shows that two things happened close together. It does **not** show that one caused the other. Here the version split adds evidence, and rolling back tests it. If canary errors continued on the old code, your deploy hypothesis would be disconfirmed.

#### Which earlier failures does this dashboard see?

| Trace | What can show | What stays hidden or uncertain |
| --- | --- | --- |
| 1. Retry storm | Errors, latency, waiting work, call ratio above 1 | Which caller's retry rule started it |
| 2. Thundering herd | Cache hit ratio drops, database queries spike | Short spikes, if points are too coarse |
| 3. OOM loop | Per-instance memory sawtooth, OOM kill count | Why memory grows |
| 4. Bad canary | Version split after a deploy marker | Which code line, or which kind of request |
| 5. Unaccounted gap | High latency | Where the time went |
| 5. Silent failure | Nothing, if success is reported | The missing work itself |

Two of these depend on how you summarize:

- **Averaging over time.** Database queries run at 100/s, then 2,000/s for 10 seconds. A 5-minute point shows $(100 \times 290 + 2000 \times 10)/300 \approx 163$ per second. A 20-fold spike looks like a small bump.
- **Averaging over instances.** Four instances at 95%, 35%, 55% and 75% of their memory limits average 65%. As they take turns filling and restarting, the average can stay flat while each one keeps crashing.

#### Faded step: now you produce it

A **search service** has six instances. It reads from a cache backed by a search index. Its row 1 already exists.

> [!question] Complete the detail rows
>
> 1. Write the **question** and **panel** for: (a) a failing subset of instances, (b) a stampede when cached results expire, (c) a memory-pressure loop.
> 2. For each, say what answer would make you act, and what you would look at next.
> 3. In `golden.py`, the rows become `(instance, requests, errors)`. Write a few lines that print **only** the instances whose burn rate exceeds 10.

> [!check]- Answer & Why
>
| Question | Panel | Act when, then look at |
| --- | --- | --- |
| Is one instance worse? | Error ratio and p99 per instance | One stands apart: check readiness, deploy marker, its events |
| Did many requests miss the cache together? | Cache hit ratio and index query rate, fine time resolution | Hits drop as queries jump: check expiry times |
| Is memory forcing restarts? | Memory against limit per instance, OOM kill count | Sawtooth plus kills: find what grows, using events |
>
> 
>
```python
for instance, requests, errors in rows:
    if requests > 0:
        burn = (errors / requests) / allowed
        if burn > 10:
            show(instance, requests, errors)
```
>
> **Why:** the test is applied to each instance's own ratio, so healthy instances cannot dilute a sick one. The `requests > 0` check prevents division by zero for an instance that received no traffic.

#### Misconception repair: "More panels give better visibility"

Suppose a dashboard has 60 panels, and at any glance each has a 5% chance of looking odd for harmless reasons (an illustrative figure). You should expect $60 \times 0.05 = 3$ odd-looking panels with nothing wrong. At 3 a.m., each one is a possible false trail.

More panels also cannot reveal what was never recorded. Forty extra CPU, disk and network graphs will not locate the unaccounted gap or notice the silent failure. Closing those needs **different evidence**: a record of the missing operation, or a count of the outcome that should have happened (orders accepted compared with confirmations sent).

**Test for any panel:** name its question, and name what you would do differently depending on the answer.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a split by version reveal a problem that the total hides? Why is a deploy marker alone not proof?

> [!check]- Answer & Why  
> The total divides all errors by all requests, so a small failing group is diluted by a large healthy one. The split gives each group its own denominator. A marker shows only timing. Demand, a dependency or a cache expiry could have changed at the same moment. You need a comparison between versions, or a rollback that makes the symptom stop.

> [!question] 2. Diagnose a new service  
> A ride-booking service has a 99.9% success target over 30 days. At 19:30:
>
> - Front-door traffic is flat at 300/s.
> - Error ratio has risen from 0.1% to 6%.
> - p99 latency is up.
> - Calls to the maps service rose from 300/s to 480/s.
> - CPU is 35%.
> - There is no deploy marker in the last 3 hours.
>
> A manager asks you to "add a panel for every metric we have".
>
> **Produce:** (a) burn rate and time to exhaustion, assuming a full budget and a steady rate, (b) the call ratio, (c) your reading order, (d) a hypothesis and one observation that would disconfirm it, (e) your reply to the manager.

> [!check]- Answer & Why  
> **(a)** Burn rate is $6 / 0.1 = 60$. A 30-day budget is 720 hours, so it lasts $720 / 60 = 12$ hours.
>
> **(b)** $480 / 300 = 1.6$ maps calls per incoming request, up from 1.0.
>
> **(c)** Confirm harm in row 1. Note there is no recorded deploy. Check the call ratio and maps latency and errors. Then check waiting work and resources in the ride service. Then filter events by request ID.
>
> **(d)** Hypothesis: maps slowed or began failing, and retries are amplifying load on it. Disconfirming observations include events showing the extra calls are all *first attempts* (for example, a configuration change that calls maps in a loop), or maps latency and errors staying normal until after the call ratio rose.
>
> **Why CPU does not clear the service:** requests can wait on maps or a connection while the CPU is idle. A missing marker also does not prove nothing changed, only that no change was recorded there.
>
> **(e)** Add a panel when it answers a question the current screen cannot, and changes an action. Here, attempt number or maps timeout count might pass that test. Every available metric would not.

### Retention Anchors

**Core primitives**

- Golden signals: latency, traffic, errors, saturation.
- Overview first (are users hurt?), then detail (which part, which resource?).
- Deploy markers answer "what changed, and when?"

**Causal edges**

- A small failing group plus a large healthy one gives a mild-looking total.
- A short spike plus a long averaging period gives a small bump.
- Retries give more downstream calls per incoming request.
- A change plus a matching symptom gives a hypothesis, which a comparison or rollback then tests.

**Boundary conditions**

- A flat overview means no harm *that these signals can see*. Silent failures pass through.
- Saturation covers only the resources you listed. A hidden bottleneck stays hidden.
- A dashboard narrows the search. It does not by itself explain the mechanism.
- This screen is for reliability faults. It is not designed to investigate security incidents.
