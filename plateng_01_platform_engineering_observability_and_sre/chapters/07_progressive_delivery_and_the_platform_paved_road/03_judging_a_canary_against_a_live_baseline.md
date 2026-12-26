## Judging a Canary Against a Live Baseline

### Advance Organizer

**Goal.** Write code that looks at a new version and an old version of a service and returns one of three verdicts: `pass`, `fail` or `not_enough_data`.

**Three words to know first:**

- **Canary:** the new version, receiving a small share of real traffic.
- **Baseline:** the old version, serving real traffic *during the same minutes*.
- **Window:** the stretch of time you count over, such as 14:00 to 14:10.

**Refreshers:**

- **Canary releases:** both versions run together, so you can watch the new one while most users stay on the old one.
- **RED:** for each service you track request **R**ate, **E**rrors and **D**uration.
- **Low-traffic traps:** a few events, or no data at all, can look like a result when they are not one.

**When this procedure applies.** Old and new versions are both serving comparable live requests, and you can count requests, errors and slow responses separately for each. This unit stops at the verdict. Connecting the verdict to an automated gate comes next.

> [!question] Entry Prediction  
> You deploy version `v42` to a canary. Over 10 minutes it fails **1.2%** of requests. Yesterday at the same hour, the service failed **0.2%**.
>
> Is `v42` broken? Decide before opening the answer, and name anything else you would want to see.

> [!check]- Answer & Why  
> **You cannot tell yet.** The gap between 1.2% and 0.2% could come from the new code, or from anything else that changed since yesterday: a slow dependency, a different mix of requests, a marketing campaign.
>
> You need the old version's numbers **for the same 10 minutes**. If `v41` is also failing about 1.2% right now, the new code is probably not the cause.

---

### Conceptual Why + Worked Example

#### Concept 1: Concurrent baseline comparison

A canary check asks one narrow question: **did the change make things worse?** To answer it, everything except the change should be as equal as you can make it.

Here is a concrete trace. A checkout service receives 200 requests per second. The canary gets 2% of them. Today the payment provider that both versions call is having a bad day.

| Measure (14:00–14:10) | Yesterday, `v41` | Today, `v41` baseline | Today, `v42` canary |
| --- | --- | --- | --- |
| Error ratio (failed ÷ all requests) | 0.2% | 1.1% | 1.2% |
| Slow share (successes taking over 300 ms) | 2.0% | 9.0% | 9.4% |

Against yesterday, `v42` looks terrible. Against `v41` today, it is nearly identical: 0.1 **percentage points** more errors (1.2% minus 1.1%) and 0.4 points more slow responses.

The provider's bad day hits both versions, so comparing them side by side largely cancels it out.

```mermaid
flowchart TD
    U["Live requests, same 10 minutes"] --> LB["Load balancer"]
    LB -->|"98 percent"| B["Baseline v41"]
    LB -->|"2 percent"| C["Canary v42"]
    B --> P["Payment provider, shared by both"]
    C --> P
    B --> MB["Counts labeled version v41"]
    C --> MC["Counts labeled version v42"]
    MB --> J{"Judge: is v42 worse than v41?"}
    MC --> J
    J --> R1["pass"]
    J --> R2["fail"]
    J --> R3["not enough data"]
```

The mistake also works in the other direction. If *yesterday* was the bad day, a broken build today can look no worse than yesterday and pass.

#### Concept 2: Per-version metrics

To compare versions, every count must say which version produced it. Add a metric **label** (a name attached to a count), such as `version="v42"`. Only a few versions are live at once, so this label creates few time series at any moment.

Without the label you only see the combined number, and the canary disappears inside it. This is the hiding problem behind the bad canary of Chapter 1's Trace 4.

Suppose `v42` fails 4% of its requests while `v41` fails 0.2%:

$$
0.98 \times 0.2\% + 0.02 \times 4\% = 0.276\%
$$

With a 99.5% success target, up to 0.5% errors is within target. The combined number looks healthy while canary users fail **20 times** as often as everyone else.

For each version, collect three counters:

| Counter | Meaning | Used for |
| --- | --- | --- |
| `requests` | All finished requests | Error ratio |
| `errors` | Failed requests | Error ratio |
| `fast_ok` | Successful requests taking 300 ms or less (a histogram bucket) | Slow share |

Two choices here matter:

- **Latency uses successes only.** A request that fails in 5 ms would otherwise make a broken version look fast.
- **Slow share, not an average or a percentile.** If 300 ms is a bucket edge, the share is an exact count. It also adds correctly across instances: sum the counts first, then divide. Never average per-instance percentiles.

#### Concept 3: Minimum traffic before a verdict

Say a new bug makes `v42` fail 1 request in 200 (0.5%). The canary receives 4 requests per second, so in one minute it sees 240 requests, and you expect only $240 \times 0.005 = 1.2$ failures.

The chance of seeing **none** is $0.995^{240} \approx 0.30$, assuming requests fail independently (each passes with chance 0.995, 240 times in a row). So about 3 times in 10, this broken build has a spotless first minute.

**A clean stretch means little until enough requests have passed through it.** So set a floor. First choose the **margin**: how much worse the canary may be. Then require enough requests that a problem of exactly that size appears as several events, not one:

$$
N_{\min} = \frac{k}{\text{margin}}
$$

Here $k$ is how many extra bad requests a margin-sized problem should produce. We use $k = 10$. This is a rule of thumb, not a statistical guarantee.

| Check | Margin | Floor | Counted over |
| --- | --- | --- | --- |
| Errors | 0.005 (0.5 points) | $10 / 0.005 = 2000$ | All requests |
| Latency | 0.02 (2 points) | $10 / 0.02 = 500$ | Successful requests |

At 4 requests per second, the canary needs $2000 / 4 = 500$ seconds, a little over 8 minutes, to reach the error floor.

#### Complete worked example

```python
def version_counts(readings):
    """readings: one (start, end) pair of counter readings
    per instance, all from the SAME version and window."""
    total = {"requests": 0, "errors": 0, "fast_ok": 0}
    for start, end in readings:
        for name in total:
            # Counters only rise. A drop means the instance restarted,
            # so this window's count cannot be trusted.
            if end[name] < start[name]:
                return None
            total[name] += end[name] - start[name]   # subtract, then sum
    return total

def judge(baseline, canary,
          min_requests=2000, min_ok=500,
          error_margin=0.005, slow_margin=0.02):
    # A. Enough traffic on BOTH sides? Check this before dividing.
    #    No data is not the same as zero errors.
    for side in (baseline, canary):
        if side is None or side["requests"] < min_requests:
            return "not_enough_data"

    # B. Errors. Only "canary is worse" matters, so no abs().
    base_err = baseline["errors"] / baseline["requests"]
    can_err = canary["errors"] / canary["requests"]
    if can_err - base_err > error_margin:
        return "fail"

    # C. Latency, among successes only, with its own floor.
    base_ok = baseline["requests"] - baseline["errors"]
    can_ok = canary["requests"] - canary["errors"]
    if base_ok < min_ok or can_ok < min_ok:
        return "not_enough_data"
    base_slow = (base_ok - baseline["fast_ok"]) / base_ok
    can_slow = (can_ok - canary["fast_ok"]) / can_ok
    if can_slow - base_slow > slow_margin:
        return "fail"

    # D. Enough data, and neither check is worse than allowed.
    return "pass"

canary = version_counts([(
    {"requests": 300,  "errors": 2,  "fast_ok": 281},    # reading at 14:00
    {"requests": 2700, "errors": 31, "fast_ok": 2429},   # reading at 14:10
)])   # -> 2400 requests, 29 errors, 2148 fast successes

baseline  = {"requests": 117600, "errors": 1294, "fast_ok": 105838}
yesterday = {"requests": 117600, "errors": 235,  "fast_ok": 115018}

print(judge(baseline, canary))    # pass
print(judge(yesterday, canary))   # fail  <- wrong comparison, false alarm
```

The function is the same in both calls. Only the thing it compares against changed, and so did the answer.

The margins are differences in percentage points rather than "twice as bad". A jump from 0.01% to 0.03% is three times worse but may not matter to anyone. The right margins are a policy choice for your service.

---

### Faded Example

A search service receives 500 requests per second, and the canary gets 1%. Policy: the same margins and floors as above. Window: 10 minutes.

| Version | `requests` | `errors` | `fast_ok` |
| --- | --- | --- | --- |
| Baseline, today | 297,000 | 594 | 287,514 |
| Canary, today | 3,000 | 9 | 2,752 |
| Baseline, yesterday | 297,000 | 594 | 269,730 |

> [!question] Fill the blanks
>
> 1. The canary reaches 2000 requests after ______ seconds.
> 2. Complete the code:
>
> 
>
```python
can_err = canary["errors"] / ______                      # blank A
can_ok = canary["requests"] - canary["errors"]
can_slow = (can_ok - canary["fast_ok"]) / ______         # blank B
if ______ > slow_margin:                                 # blank C
    return "fail"
```
>
> 3. The verdict against today's baseline is ______.
> 4. The verdict against yesterday would be ______.

> [!check]- Answer & Why
>
> 1. **400 seconds.** The canary gets $500 \times 0.01 = 5$ requests per second, and $2000 / 5 = 400$.
> 2. **A:** `canary["requests"]`, because errors are a share of all requests. **B:** `can_ok`, because latency is judged among successes. **C:** `can_slow - base_slow`, because the question is how much *worse* than baseline the canary is.
> 3. **`fail`.** Errors are 0.3% against 0.2%, only 0.1 points worse, which is allowed. The slow share is about 8.0% against 3.0%, about 5 points worse, which exceeds 2.
> 4. **`pass`, which is wrong.** Yesterday's slow share was about 9%, so the canary's 8% looks like an improvement. An old bad day hid a real regression.

---

### Boundary Conditions & Failure Modes

A `pass` means "no worse than the baseline on these measures, in this window". Each part of that sentence can break.

#### The comparison is not fair

| What happens | Why it misleads | What to do |
| --- | --- | --- |
| New canary starts with an empty cache | It looks slow even if the code is fine | Start a fresh old-version instance at the same time and use it as the baseline |
| Canary gets one region, one large customer or only staff | Its requests differ from the baseline's | Split comparable requests randomly |
| Canary's one machine is faulty | A bad host looks like bad code | Treat `fail` as evidence, then check the host |

#### Both sides are damaged

- **The canary harms something shared.** If `v42` retries aggressively and overloads the payment provider, `v41` gets worse too. The *difference* stays small and the judge can say `pass`. Look for both versions degrading when the canary starts (your deploy marker).
- **The baseline is already broken.** Matching a failing service is not success. Your service-level alerts still have to watch whether users are being served.

#### The evidence has holes

- **Rare request types.** If refunds are 1% of traffic, the canary's 2400 requests include about 24 refunds. Refunds could all fail while the canary's overall ratio rises by about 1 point. That is caught here, but a half-broken refund path (about 0.5 points) may not be. Check important routes separately, each with its own floor.
- **Slow-building faults.** A memory leak may end in an out-of-memory kill hours after a 10-minute window passes.
- **Crash loops.** A request that dies with its process may never be counted, and a counter reset can go unnoticed if the new count climbs past the old one. Count at the load balancer or caller where you can.
- **Silent failures.** A wrong total returned with a success status is invisible to these three counters.
- **A missing error series.** Some metric libraries create a labeled counter only on its first increment. Start `errors` at zero so that "no errors" and "no data" stay distinct.

#### The traffic is too small

A service with 1 request per second and a 2% canary gets 0.02 canary requests per second. Reaching 2000 takes about **28 hours**. Use a larger share or a longer window, or accept that this comparison cannot decide. Lowering the floor does not create evidence.

Also **fix the window before looking**. Running the judge every minute and stopping at the first `pass` brings back the "few clean minutes" mistake.

This judge covers reliability only. Whether a build was tampered with or has too much access is a security question (SecEng 04), and it needs different evidence.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write the judge  
> Close the worked example. An image-thumbnail service gets 50 requests per second, and the canary receives 10%. "Slow" means a success taking over 500 ms.
>
> Policy: errors may be at most 1 point worse, slow share at most 5 points worse, and $k = 10$.
>
> Write code that returns `pass`, `fail` or `not_enough_data`, choose the floors, then give the verdict for each window.
>
| Window | Version | `requests` | `errors` | `fast_ok` |
| --- | --- | --- | --- | --- |
| A (3 min) | baseline | 8,100 | 81 | 7,700 |
| A (3 min) | canary | 900 | 0 | 880 |
| B (10 min) | baseline | 27,000 | 270 | 25,660 |
| B (10 min) | canary, **start** reading | 400 | 5 | 380 |
| B (10 min) | canary, **end** reading | 3,400 | 95 | 3,260 |
| C (10 min) | baseline | 27,000 | 135 | 25,790 |
| C (10 min) | canary | 3,000 | 18 | 2,624 |
| D (10 min) | baseline | 27,000 | 135 | 25,790 |
| D (10 min) | canary | 3,000 | 36 | 2,816 |

> [!check]- Answer & Why  
> **Floors:** `min_requests` $= 10 / 0.01 = 1000$ and `min_ok` $= 10 / 0.05 = 200$.
>
> **Your code should, in order:** reject missing or too-small data on either side, compare error ratios, apply the success floor, compare slow shares, then return `pass`. With the worked function:
>
> 
>
```python
judge(base, canary, min_requests=1000, min_ok=200,
      error_margin=0.01, slow_margin=0.05)
```
>
| Window | Verdict | Why |
| --- | --- | --- |
| A | `not_enough_data` | 900 is below 1000. Zero errors does not override the floor. |
| B | `fail` | Subtract first: 3000 requests, 90 errors, 2880 fast successes. Errors are 3% against 1%. The canary's successes are *faster*, but that cannot cancel failed requests. |
| C | `fail` | Errors are only 0.1 points worse, but the slow share is 12% against 4%. |
| D | `pass` | Errors are 1.2% against 0.5%, 0.7 points worse. Slow share is about 5% against 4%. Both are within margin. |
>
> D deserves a second look. Errors more than doubled, yet it passes because the policy allows 1 point. If that is unacceptable, tighten the margin, which also raises the traffic floor.

> [!question] Transfer: a feature flag instead of a new deployment  
> A new ranking method is switched on by a flag, for **paying customers only**. Requests with the flag on fail 0.9% of the time. Requests with the flag off, all from free users, fail 0.3%. Both were measured in the same window with plenty of traffic.
>
> Should the verdict be `fail`? What would you change?

> [!check]- Answer & Why  
> **These numbers cannot support a verdict.** The time matches, but the populations do not. Paying customers may use larger or more complex features that fail more often with either ranking method.
>
> **Change the split:** among paying customers only, randomly turn the flag on for some and leave it off for the rest. Label counts with the flag state (`on` or `off`), apply the same floors, and reuse the same function.
>
> Do not label metrics with user ID: that creates one series per user. Keep user IDs in your wide events for investigating individual failures.
>
> **The lesson:** "at the same time" is necessary but not sufficient. The baseline must also be doing comparable work.

---

### Retention Anchors

**Decision triggers**

| When you hear... | Ask... |
| --- | --- |
| "It's worse than yesterday" | What is the old version doing right now? |
| "The dashboard looks fine" | Is that the canary's number, or everything combined? |
| "No errors in five minutes" | Out of how many requests? |
| "It passed" | Is the baseline itself healthy? Did both sides degrade? |

**Invariants**

- Compare the same window and comparable requests.
- Keep counts separate by version. Sum across instances, then divide.
- No verdict below the floor, and missing data is never zero.
- Judge latency on successes, and errors on all requests.
- A failed check cannot be offset by a good one.

**Error traps**

- **"Yesterday is a fair baseline."** It mixes the effect of your change with everything else that changed.
- **"A few clean minutes prove it's safe."** They may only show that too few requests arrived, or that the fault has not had time to appear.
- **"`pass` means the release is good."** It means no measured regression beyond your margins.
