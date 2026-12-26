## Automated Rollback Gates

### Advance Organizer

**Goal.** You will write the program that decides, at each stage of a canary deployment, whether the new version gets more traffic. You will also compute how many requests reach a bad version before it is removed.

**What you need from earlier units:**

- **Judging a canary against a live baseline:** compare the new version with the old one over the same time, using per-version metrics and a minimum amount of traffic.
- **Multiwindow, multi-burn-rate alerts:** a long window confirms that real error budget is being spent, and a short window confirms that it is still happening.

**When this applies.** A new version (**v2**, the canary) takes a share of live traffic while the old version (**v1**, the baseline) keeps serving the rest.

**Three words used throughout:**

- A **rollout** is the process of moving traffic from v1 to v2.
- The **router** is the component that splits incoming requests between the two.
- A **gate** is a function that reads telemetry and returns a verdict about the rollout.

> [!question] Entry Prediction  
> At 10:00, v2 of a checkout service receives 1% of traffic. Two things are wrong with it:
>
> - It fails 30% of its requests.
> - It labels its metrics `release="v2"`, but the gate searches for `version="v2"`.
>
> The gate runs every 5 minutes. Traffic steps are 1% → 5% → 25% → 50% → 100%.
>
> 
>
```python
errors = query("errors",   version="v2") or 0
total  = query("requests", version="v2") or 0
ratio  = errors / total if total else 0.0
verdict = "PROMOTE" if ratio < 0.01 else "ROLLBACK"
```
>
> What is the verdict at 10:05? What share does v2 have at 10:20?

> [!check]- Answer & Why  
> The verdict is **PROMOTE**, and v2 has **100%** of traffic at 10:20.
>
> Both queries match nothing, so the code turns "nothing" into 0 errors out of 0 requests, then into a ratio of 0.0. A broken measurement looks exactly like a perfect release. At 1,000 requests per second, this service now fails 300 requests every second.

### Conceptual Why + Worked Example

#### Why your existing alerts are not enough

Take a checkout service receiving 1,000 requests per second, with a 99.9% success target over 30 days. v1 fails 0.05% of requests, and v2 fails 5%, with v2 at a 1% share.

The error ratio for the whole service is:

$$
0.01 \times 5\% + 0.99 \times 0.05\% \approx 0.1\%
$$

That is a burn rate of about 1. A service-wide page at burn rate 14.4 stays silent, although v2 on its own is burning at 50. The healthy majority hides the failing subset. A gate must therefore judge **v2's own numbers**.

#### Idea 1: Promotion steps

**Promotion steps** are a fixed list of traffic shares that v2 must pass through in order. Each step has entry conditions for moving on.

| Step | v2 share | v2 requests/s | Minimum time | Time limit | Minimum v2 requests in the long window |
| --- | --- | --- | --- | --- | --- |
| 1 | 1% | 10 | 300 s | 900 s | 2,000 |
| 2 | 5% | 50 | 600 s | 1,800 s | 5,000 |
| 3 | 25% | 250 | 600 s | 1,800 s | 5,000 |
| 4 | 50% | 500 | 600 s | 1,800 s | 5,000 |
| Done | 100% | 1,000 |  |  |  |

Small early steps limit the damage from severe bugs. Larger later steps give more evidence, and they can reveal problems that appear only under load.

#### Idea 2: Burn-rate abort condition

A **burn-rate abort condition** is the rule that says v2 is bad enough to remove now. Recall that burn rate is the error ratio divided by the budget ratio, where the budget ratio is 1 − target (here 0.001).

This gate aborts when all of the following hold:

1. **v2 burns at 14.4 or more**, which is an error ratio of at least 1.44%. This number is borrowed from the fast page tier, where 14.4 means 2% of a 30-day budget spent in one hour. Using it for a gate is a design choice, not a standard. It asks, "Could we live with this version at full traffic?"
2. **v2 is at least twice as bad as v1.** If a shared dependency fails, both versions get worse, and removing v2 would fix nothing.
3. **Both windows agree.** Here the short window is the last 60 s of data, and the long window is the last 300 s. Neither reaches back before the current step began.
4. **Each window holds at least 500 requests per version**, to avoid verdicts from small-count noise.

#### Idea 3: Halt when telemetry is missing

**Halt when telemetry is missing** means that if the gate cannot see v2, it must not promote v2.

To know whether data is missing, you need to know how much to expect. Ask the **router** how many requests it sent to v2. That count does not depend on v2's own reporting. If v2 reports less than 90% of that number, the gate is **blind**.

A blind gate returns **HALT**: freeze the share and notify the owner. If it is blind three evaluations in a row, it rolls back, because v1 is the version you can vouch for.

One asymmetry matters. **Partial data can convict v2, but it can never clear it.** Enough observed failures are evidence of harm even if some reports are lost. A lack of observed failures proves nothing when reports are missing.

#### The decision, as a picture

```mermaid
flowchart TD
    A["Evaluate every 60 s"] --> B{"Both windows meet the abort condition?"}
    B -- yes --> R["ROLLBACK: v2 share to 0, notify"]
    B -- no --> C{"Gate is blind?"}
    C -- yes --> D{"Third blind evaluation in a row?"}
    D -- yes --> R
    D -- no --> H["HALT: freeze share, notify"]
    C -- no --> E{"Enough time and data, and burn rate at most 1?"}
    E -- yes --> P["PROMOTE: next step"]
    E -- no --> F{"Step time limit reached?"}
    F -- yes --> R
    F -- no --> W["HOLD: wait for the next evaluation"]
```

Notice that there are **two lines**. Above burn rate 14.4, v2 can be aborted. At 1 or below, it can be promoted. In between, it has earned neither, so the gate holds until the step's time limit and then rolls back.

#### The gate as code

```python
BUDGET_RATIO = 0.001   # 1 - 0.999
ABORT_BURN   = 14.4    # abort line: 1.44% bad
PROMOTE_BURN = 1.0     # promote line: 0.10% bad
MIN_EVENTS   = 500     # fewer than this cannot convict
MIN_COVERAGE = 0.9     # v2 must report 90% of what it was sent
MAX_BLIND    = 3       # third blind evaluation in a row rolls back

def ratio(side):                  # side = {"bad": n, "total": n}
    return side["bad"] / side["total"]

def convicts(w):                  # w = {"routed": n, "canary": side, "base": side}
    c, b = w["canary"], w["base"]
    if c["total"] < MIN_EVENTS or b["total"] < MIN_EVENTS:
        return False
    return (ratio(c) >= ABORT_BURN * BUDGET_RATIO    # burning fast
            and ratio(c) >= 2 * ratio(b))            # and much worse than v1

def blind(w):
    sent = w["routed"]            # counted by the router, not by v2
    if not sent or w["base"]["total"] == 0:
        return True               # no expectation or no comparison
    return w["canary"]["total"] < MIN_COVERAGE * sent

def gate(step, short, long, age_s, blind_count):
    if convicts(short) and convicts(long):           # harm first
        return "ROLLBACK", 0
    if blind(short):                                 # then visibility
        blind_count += 1
        verdict = "ROLLBACK" if blind_count >= MAX_BLIND else "HALT"
        return verdict, blind_count
    ready = (age_s >= step["min_s"]                  # then proof of health
             and long["canary"]["total"] >= step["min_events"]
             and not blind(long))
    if ready and ratio(long["canary"]) <= PROMOTE_BURN * BUDGET_RATIO:
        return "PROMOTE", 0
    if age_s >= step["max_s"]:
        return "ROLLBACK", 0
    return "HOLD", 0
```

`age_s` is the number of seconds since the current step began. `PROMOTE` is the only verdict that increases v2's share. If the gate itself stops running, the rollout must stay where it is and never advance on a timer.

#### Trace: a bad canary at step 1

v2 fails 5% of requests from its first one. Telemetry arrives 30 s late, so each evaluation reads data ending 30 s earlier. The gate runs every 60 s.

| Time | Data available | What the gate sees | Verdict and reason |
| --- | --- | --- | --- |
| 60 s | 0–30 s | 300 v2 requests | **HOLD**: under 500, so it cannot convict yet |
| 120 s | 0–90 s | short: 600 requests, 30 bad; long: 900 requests, 45 bad | **ROLLBACK**: both windows are at 5%, above 1.44% and far above v1 |
| 130 s |  | Router finishes moving traffic | v2 receives nothing more |

#### Counting exposed requests

Exposure runs from the start of the failure until **traffic is actually removed**, not until the gate notices:

$$
N_{\text{exposed}} = R \times s \times (t_{\text{decide}} + t_{\text{switch}})
$$

Here $R$ is total requests per second, $s$ is v2's share, $t_{\text{decide}}$ is the time of the rollback verdict, and $t_{\text{switch}}$ is how long the router takes to act. The telemetry delay and the wait for 500 requests are already inside $t_{\text{decide}}$.

For the trace above:

$$
N_{\text{exposed}} = 1000 \times 0.01 \times (120 + 10) = 1{,}300
$$

At 5% bad, that is **65 failed requests**. The 30-day error budget is 2,592,000 failed requests, so this cost about 0.0025% of it.

#### Why not wait for a person to confirm?

Assume a person needs 8 minutes (480 s) to receive the notification, open the dashboards and approve the rollback. The second row below shows the same 5% bug appearing only when step 4 begins.

| Bug appears at | Automatic: exposed / failed | Waiting for approval: exposed / failed |
| --- | --- | --- |
| Step 1 (1% share) | 1,300 / 65 | 6,100 / 305 |
| Step 4 (50% share) | 35,000 / 1,750 | 275,000 / 13,750 |

At step 4 the gate has 500 requests at its first evaluation, so it decides at 60 s. Waiting for approval adds 240,000 exposed requests.

The person adds delay but no protection that the written condition lacks. Returning traffic to a known version is cheap to undo: a false rollback delays a release, while a slow one fails users. Notify people as the gate acts, and let them investigate with v2 out of the path.

### Faded Example

An image-resizing service receives 400 requests per second. Its target is 99.5%. v2 is at step 2, a 5% share. The step has `min_s = 600`, `max_s = 1800` and `min_events = 5000`. All other rules match the worked example.

> [!question] Fill the gaps  
> **1.** Budget ratio = ____. Abort line = ____ %. Promote line = ____ %.
>
> **2.** Give each verdict. Assume the short window shows the same proportions as the long one, and this is the first blind evaluation if the gate is blind.
>
| Case | `age_s` | Routed to v2 | v2 reported | v2 bad | v1 error ratio | Verdict and reason |
| --- | --- | --- | --- | --- | --- | --- |
| A | 360 | 6,000 | 5,970 | 12 | 0.2% | ____ |
| B | 660 | 6,000 | 5,980 | 550 | 0.2% | ____ |
| C | 420 | 6,000 | 310 | 0 | 0.2% | ____ |
| D | 720 | 6,000 | 5,960 | 555 | 9.1% | ____ |
| E | 1,860 | 6,000 | 5,970 | 90 | 0.2% | ____ |
>
> **3.** A new v2 shows case B's error ratio from its first request. Delay is 30 s, evaluations run every 60 s, and switching takes 10 s. When is the verdict, and how many requests are exposed and failed?

> [!check]- Answer & Why  
> **1.** The budget ratio is 0.005. The abort line is 14.4 × 0.005 = **7.2%**. The promote line is 1 × 0.005 = **0.5%**. A different target moves both lines, so the constants in the code must change.
>
> **2.**
>
> - **A: HOLD.** v2 is healthy (about 0.2%), but 360 s is less than the 600 s minimum.
> - **B: ROLLBACK.** 550 / 5,980 is about 9.2%, above 7.2% and far above twice v1.
> - **C: HALT.** v2 reported about 5% of what it was sent. Zero bad requests means nothing here.
> - **D: HOLD.** v2 is at 9.3% but v1 is at 9.1%, so v2 is not twice as bad. This points to a shared problem. v2 is also too unhealthy to promote.
> - **E: ROLLBACK.** 1.5% is below the abort line but above the promote line. The 1,800 s limit has passed, so v2 failed to earn promotion.
>
> **3.** v2 gets 20 requests per second. At 60 s the gate has 30 s of data, which is 600 requests, enough to convict. The verdict comes at **60 s**. Exposure is 20 × (60 + 10) = **1,400** requests, and about 9.2% of them, roughly **129**, fail.

### Boundary Conditions & Failure Modes

| Situation | How the gate breaks | What to change |
| --- | --- | --- |
| Very low traffic | At 0.05 v2 requests/s, collecting 500 requests takes almost 3 hours. Empty windows also read as blind. | Use a larger first share, longer windows and longer time limits. |
| `min_events` exceeds what a window can hold | The step can never be ready, so every v2 rolls back at the time limit. | Check that share × rate × window length exceeds the minimum. |
| Very strict target, such as 99.99% | The abort line is 0.144%, so **one** bad request in 600 convicts. | Require far more requests (about 3,500 for five bad ones). A stricter target has real costs and is not automatically better. |
| Slow failure, such as memory growth ending in an out-of-memory kill | Every short step passes before the failure appears. | Lengthen a late step, and keep service alerts running after 100%. |
| Counts taken from sampled events | Keeping every error but only some successes inflates the error ratio. | Count with unsampled metric counters. |
| Router and v2 counts use different windows or include different requests | Coverage is wrong, giving false halts or hiding gaps. | Use the same delayed window and exclude health checks from both. |
| Gating on CPU utilization | A v2 waiting on a slow dependency can have low CPU and a terrible p99 (99th-percentile latency). | Gate on request outcomes and durations. |
| v2 harms v1, for example by overloading a shared database with retries | Both look bad, so the baseline comparison blames neither. | The time limit eventually rolls back. Service-wide alerts are still needed. |
| Blue-green switch | There is one step with $s = 1$, so every request is exposed while the gate decides. | Include that exposure in your calculation. |

Two limits on scope apply. This gate assumes v1 can still serve correctly after v2 has run; changes to stored data or messages can break that, and the next unit covers them. The gate also detects reliability faults only. It is not a security control (permissions and isolation breakout belong to SecEng 04).

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a slow search release  
> A search service receives 600 requests per second. A request is **good** if it succeeds within 300 ms, and the target is 99.9%. v2 takes a 10% share. From its first request, 4% of v2 requests are bad, mostly because they are slow. v1 is at 0.1% bad. Telemetry is 45 s late, evaluations run every 60 s, and switching takes 15 s.
>
> Without looking back:
>
> 1. Write the abort condition and the missing-telemetry rule, in code or plain sentences.
> 2. Give the time of the rollback verdict.
> 3. Compute exposed and bad requests.
> 4. Compute the same if a person takes 10 minutes to approve.
> 5. Would a service-wide page at burn rate 14.4 fire?

> [!check]- Answer & Why
>
> 1. **Abort** when both short and long windows have at least 500 requests per version, v2's bad ratio is at least 1.44%, and it is at least twice v1's. **Halt** when the router's count is missing or zero, v1 has no data, or v2 reports under 90% of what it was sent; roll back on the third such evaluation in a row. To count slow requests with a duration histogram, you need a bucket boundary at 300 ms.
> 2. **60 s.** The data covers 0–15 s, which is 900 v2 requests with 36 bad. That meets the minimum and both comparisons.
> 3. v2 gets 60 requests per second. Exposure is 60 × (60 + 15) = **4,500**, with **180** bad.
> 4. Exposure is 60 × (60 + 600 + 15) = **40,500**, with **1,620** bad, nine times as many.
> 5. **No.** The service ratio is 0.1 × 4% + 0.9 × 0.1% = 0.49%, a burn rate of 4.9. Only the per-version view exposes how bad v2 is.

> [!question] Transfer: a silent queue worker  
> Four workers consume email jobs from a queue. Jobs arrive at 100 per second, and each worker can finish 30 per second. One worker is replaced with v2.
>
> The queue can report what it hands to each worker. It gave v2 eight jobs at the start and nothing since. v2 reports no successes and no failures. The oldest-message age is climbing from its normal 2 s. The overall error ratio is zero.
>
> What plays the role of the router count? What does your gate return over three evaluations? What happens to the queue meanwhile?

> [!check]- Answer & Why  
> **The expected count** is the number of jobs the queue delivered to v2. It is measured outside v2, just like the router count.
>
> **Verdicts: HALT, HALT, ROLLBACK.** In the first window, v2 reports 0 of 8 delivered jobs, so coverage is below 90%. In later windows nothing is delivered, which also counts as blind. A zero error ratio gives no reason to promote.
>
> **The queue grows.** Three healthy workers finish at most 90 jobs per second while 100 arrive, so the backlog rises by about 10 per second. Three minutes adds about 1,800 jobs. A HALT freezes the share, but it does not freeze the harm.
>
> **A design improvement** is to abort sooner when the oldest-message age crosses a limit while v2 is completing nothing. Age describes the whole queue, so on its own it cannot blame v2; pairing it with v2's lack of completions can. Here the cost is measured mainly in **delayed** jobs, not failed requests.

### Retention Anchors

**Decision triggers**

- Both windows burn past the abort line and v2 is much worse than v1: **roll back**.
- v2 reports much less than it was sent: **halt**, then roll back if it persists.
- v2 is healthy with enough time and data: **promote**.
- Anything else: **hold**, up to a time limit.

**Invariants**

- Promotion requires positive evidence of health.
- Partial data can convict but never clear.
- Exposure = request rate × share × time until traffic is removed.

**Error traps**

- Turning a missing value into zero (`value or 0`, or a 0.0 ratio when there are no requests).
- Judging a small canary with service-wide numbers.
- Putting a human approval between the abort condition and the rollback.
- Changing the SLO target without recalculating the abort line and the minimum request count.
