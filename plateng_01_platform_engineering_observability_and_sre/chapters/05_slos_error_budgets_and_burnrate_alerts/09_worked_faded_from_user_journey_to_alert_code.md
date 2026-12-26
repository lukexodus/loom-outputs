## Worked → Faded: From User Journey to Alert Code

### Advance Organizer

**Goal.** You will turn a **user journey** (one thing a user is trying to do, such as "place an order") into a written target, a query that counts good and bad events, an alert program and a release policy. Then you will test the alerts against past data.

**Three refreshers from earlier units:**

- **Dependency chains:** services called one after another multiply their success ratios, so a journey cannot reliably beat what its chain delivers.
- **Symptom paging:** wake a person for harm users can see, not for an internal cause that may harm nobody.
- **Alert traps:** a few requests can swing a ratio wildly, and no requests at all can look like perfect health.

**When this procedure applies:** a service handles a journey that users care about, you can record each attempt as an event, and someone owns the response.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| **Written SLO specification** | A short document stating which events count, which are good, where they are measured, the target, the time window and the owner |
| **Alert rule as code** | The alert condition written as a program, stored in **version control** (a tool such as Git that keeps every change), then reviewed and tested like other code |
| **Replay against recorded history** | Running the rule over past data, minute by minute, to see when it *would have* fired |

```mermaid
flowchart LR
    S["Written SLO specification"] --> Q["Indicator query"]
    E["Request events"] --> Q
    Q --> C["Bad and total counts per minute"]
    C --> R["Burn-rate rule in code"]
    R --> A["Page or ticket"]
    C --> B["Budget spent"]
    B --> P["Release policy"]
    R --> RP["Replay"]
    C --> RP
    I["Labelled past incidents"] --> RP
    RP -->|"missed incident or false page"| F["Fix specification, query or rule"]
```

---

> [!question] Entry Prediction  
> A shop's checkout target is 99.9% success. A teammate writes this rule. It loads and runs with no errors.
>
> 
>
```python
error_ratio = bad / total          # computed over the last hour
if error_ratio > 14.4:             # 14.4 is the fast-burn threshold
    page_someone()
```
>
> A broken release then makes **every** checkout fail for an hour. What does the rule do?

> [!check]- Answer & Why  
> **It does nothing.** With every request failing, `error_ratio` is 1.0, and 1.0 is not greater than 14.4. No possible input can make this rule fire.
>
> The number 14.4 is a **burn rate** (how many times faster than allowed the budget is being spent), not an error ratio. The burn rate here is $1.0 / 0.001 = 1000$.
>
> The program is valid code with a wrong meaning. **Loading without errors proves only that the computer can read the rule. It does not prove the rule will fire when users are hurt.**

---

### Conceptual Why + Worked Example

**Journey:** a shopper places an order. We build it in five steps.

#### Step 1: Write the specification

| Field | Checkout | Why it must be written down |
| --- | --- | --- |
| Valid events | `POST /checkout` requests, excluding health probes | Probes are not shoppers. Counting them can hide real failures |
| Good events | Status below 500 | A declined card (status 402) is the shop answering correctly |
| Measured at | The **gateway**, the front program that receives each user request and passes it on | It can still record a failure when the service behind it has crashed |
| Target and window | 99.9% over a rolling 30 days (the last 30 days, counted from now) | This fixes the error budget |
| Owner | Checkout team lead | Someone must act and approve exceptions |

#### Step 2: Turn the specification into an indicator query

A **query** is a question asked of stored data. Here it asks: for each minute, how many valid events were there, and how many were bad?

Paste the Python blocks in this section, in order, into one file named `checkout_slo.py`.

```python
SPEC = {"journey": "A shopper places an order",
        "measured_at": "request events written by the gateway",
        "target": 0.999, "window_days": 30,
        "owner": "checkout team lead"}

def valid(e):
    return e["route"] == "POST /checkout" and e["client"] != "probe"

def good(e):
    return e["status"] < 500

def per_minute(events):
    counts = {}                      # minute -> (bad, total)
    for e in events:
        if valid(e):
            bad, total = counts.get(e["minute"], (0, 0))
            counts[e["minute"]] = (bad + (0 if good(e) else 1), total + 1)
    return counts

# A tiny test with an answer we can work out by hand
sample = [
  {"minute": 0, "route": "POST /checkout", "client": "web",   "status": 200},
  {"minute": 0, "route": "POST /checkout", "client": "app",   "status": 402},
  {"minute": 0, "route": "POST /checkout", "client": "web",   "status": 503},
  {"minute": 0, "route": "POST /checkout", "client": "probe", "status": 200},
  {"minute": 0, "route": "GET /cart",      "client": "web",   "status": 500},
]
assert per_minute(sample) == {0: (1, 3)}   # assert: stop with an error if false
```

The probe and the cart request are not valid events. That leaves three checkouts, one of them bad.

#### Step 3: Write the rule as code

Each threshold comes from the formula you derived earlier:

$$
\text{burn-rate threshold} = \text{budget share} \times \frac{\text{SLO window}}{\text{alert window}}
$$

The SLO window is 30 days, or 720 hours.

| Rule | Budget share in long window | Burn threshold | Error ratio at 99.9% | Short window |
| --- | --- | --- | --- | --- |
| Fast page | 2% in 1 hour | 14.4 | 1.44% | 5 minutes |
| Slow page | 5% in 6 hours | 6 | 0.6% | 30 minutes |
| Ticket | 10% in 3 days | 1 | 0.1% | 6 hours |

The **long window** confirms that real budget was spent. The **short window** confirms that it is still happening. Both must be over the threshold.

```python
SLO_MINUTES = 30 * 24 * 60
RULES = [
  {"name": "page-fast", "share": 0.02, "long": 60,   "short": 5,   "min_events": 100},
  {"name": "page-slow", "share": 0.05, "long": 360,  "short": 30,  "min_events": 100},
  {"name": "ticket",    "share": 0.10, "long": 4320, "short": 360, "min_events": 100},
]

def window(counts, now, minutes):    # add up the last `minutes` minutes
    bad = total = 0
    for m in range(now - minutes + 1, now + 1):
        b, t = counts.get(m, (0, 0))
        bad, total = bad + b, total + t
    return bad, total

def burn(bad, total, target):
    return (bad / total) / (1 - target)     # ratio divided by allowed ratio

def evaluate(counts, now, rule, target):
    long_bad, long_total = window(counts, now, rule["long"])
    short_bad, short_total = window(counts, now, rule["short"])
    if short_total == 0:
        return "NO_DATA"                    # silence is not health
    if long_total < rule["min_events"]:
        return "TOO_FEW"                    # too small to judge
    limit = rule["share"] * SLO_MINUTES / rule["long"]
    if (burn(long_bad, long_total, target) > limit
            and burn(short_bad, short_total, target) > limit):
        return "FIRING"
    return "OK"
```

The specification changes from journey to journey. This evaluator does not, so you can test it once and reuse it.

#### Step 4: Replay past data

Our recorded history is a constructed teaching example: 200 checkouts per minute for four days, usually with one failure every ten minutes. On day 4, three things happen:

| Time | Event | Bad per minute | Team's label |
| --- | --- | --- | --- |
| 02:00, one minute | Brief glitch | 40 | Not worth waking anyone |
| 09:00–09:30 | Bad deploy: the canary instance takes 5% of traffic and fails all of it | 10 | Should page |
| 14:00–18:00 | One instance is in an out-of-memory crash loop | 2 | Should page |

The labels matter. They state what the rule **should** do, written down before we look at what it does. Days 1–3 are **warm-up**: the longest window is three days, so that much earlier data must exist before we judge day 4.

```python
def at(h, m=0):                      # a clock time on day 4, as a minute number
    return 3 * 1440 + h * 60 + m

def clock(x):
    return f"{(x % 1440) // 60:02d}:{x % 60:02d}"

def history(per_min, usual_bad, faults):
    counts = {}
    for m in range(4 * 1440):
        bad = usual_bad(m)
        for start, end, fault_bad in faults:
            if start <= m < end:
                bad = fault_bad
        counts[m] = (bad, per_min)
    return counts

def replay(counts, target, evaluator=evaluate):
    episodes = []                    # episode: one unbroken stretch of FIRING
    for rule in RULES:
        first = None
        for now in range(at(0), at(24)):
            firing = evaluator(counts, now, rule, target) == "FIRING"
            if firing and first is None:
                first = now
            if not firing and first is not None:
                episodes.append((rule["name"], first, now - 1))
                first = None
        if first is not None:
            episodes.append((rule["name"], first, at(24) - 1))
    return episodes

def report(episodes, incidents):
    for name, first, last in episodes:
        print(f"{name:9} {clock(first)}-{clock(last)}")
    pages = [e for e in episodes if e[0].startswith("page")]
    for label, start, end in incidents:
        hits = [first for _, first, last in pages
                if first < end + 5 and last >= start]   # +5: short window clearing
        if hits:
            print(f"{label}: paged after {min(hits) - start} min")
        else:
            print(f"{label}: MISSED")
    false = [p for p in pages
             if not any(p[1] < end + 5 and p[2] >= start
                        for _, start, end in incidents)]
    print("false pages:", len(false))

checkout = history(200, lambda m: 1 if m % 10 == 0 else 0, [  # lambda: one-line function
    (at(2),  at(2, 1),  40),
    (at(9),  at(9, 30), 10),
    (at(14), at(18),    2),
])
incidents = [("bad canary", at(9), at(9, 30)),
             ("memory crash loop", at(14), at(18))]
report(replay(checkout, SPEC["target"]), incidents)
```

The program prints:

```text
page-fast 09:16-09:32
page-slow 14:52-15:00
page-slow 17:28-18:11
ticket    14:51-23:40
bad canary: paged after 16 min
memory crash loop: paged after 52 min
false pages: 0
```

#### Reading the replay

- **02:00 stayed quiet.** The 5-minute burn reached 40, but the 1-hour burn was only 3.75. Requiring both windows filtered out the glitch.
- **The canary paged after 16 minutes.** Its burn was 50, and the 1-hour window needed time to fill with enough bad events to pass 14.4.
- **The crash loop paged twice.** At 14:52 the 6-hour window still held the canary's 300 errors, which pushed it over the threshold. Once those slid out at 15:00, the page cleared. It fired again at 17:28.
- **The 52-minute detection was partly luck.** Without the earlier canary errors, this leak alone would first page at 17:28, about three and a half hours in. The ticket fired much earlier than that.

You would be unlikely to see the double page just by reading the code. Replay shows how the rule behaves when incidents follow each other.

#### Now replay the broken rule

```python
def broken(counts, now, rule, target):
    long_bad, long_total = window(counts, now, rule["long"])
    short_bad, short_total = window(counts, now, rule["short"])
    limit = rule["share"] * SLO_MINUTES / rule["long"]
    if long_bad / long_total > limit and short_bad / short_total > limit:
        return "FIRING"
    return "OK"

report(replay(checkout, SPEC["target"], broken), incidents)
```

```text
bad canary: MISSED
memory crash loop: MISSED
false pages: 0
```

"False pages: 0" looks excellent on its own. A silent rule never raises a false page. **Always check missed incidents and false pages together.**

#### Step 5: Write the error-budget policy

An alert answers "is the budget draining fast *now*?" The policy answers "how much is gone, and what do we change?"

| Budget spent (rolling 30 days) | Feature releases | Who decides exceptions |
| --- | --- | --- |
| Below 50% | Ship normally | Not needed |
| 50% to below 100% | Canary first, with sign-off | Checkout team lead |
| 100% or more | Freeze. Reliability work takes priority | Checkout team lead, recorded in writing |

Reliability and security fixes may still ship during a freeze.

```python
def budget_spent(bad, total, target):
    return bad / ((1 - target) * total)

def release_decision(spent, change):
    if change in ("reliability fix", "security fix"):
        return "ship"
    if spent >= 1.0:
        return "freeze"
    if spent >= 0.5:
        return "canary + lead sign-off"
    return "ship"

s = budget_spent(5184, 8_640_000, SPEC["target"])   # 30 days of recorded counts
print(round(s, 2), release_decision(s, "feature"))  # 0.6 canary + lead sign-off
```

---

### Faded Example

**Second journey:** a shopper searches for products and sees results. Slow results count as failures, so this is a **latency-threshold indicator**.

**Specification:**

- Valid events are `GET /search` requests, excluding probes.
- A good event has status below 500 **and** takes 800 ms or less.
- The target is 99% over 30 days, measured at the gateway.
- The owner is the search team lead.

Fill blanks (1) to (5). Keep `window`, `burn`, `history`, `replay` and `RULES` from the worked file.

```python
def search_valid(e):
    return ______                                   # (1)

def search_good(e):
    return ______                                   # (2)

def per_minute_for(events, is_valid, is_good):
    counts = {}
    for e in events:
        if is_valid(e):
            bad, total = counts.get(e["minute"], (0, 0))
            counts[e["minute"]] = (bad + (0 if is_good(e) else 1), total + 1)
    return counts

def search_evaluate(counts, now, rule, target):
    long_bad, long_total = window(counts, now, rule["long"])
    short_bad, short_total = window(counts, now, rule["short"])
    if ______:                                      # (3) silence
        return "NO_DATA"
    if long_total < rule["min_events"]:
        return "TOO_FEW"
    limit = ______                                  # (4)
    if ______:                                      # (5)
        return "FIRING"
    return "OK"
```

Test your query on this sample. Each event has `minute` 0 and route `GET /search`.

| Client | Status | `duration_ms` |
| --- | --- | --- |
| web | 200 | 120 |
| web | 200 | 2400 |
| app | 503 | 30 |
| probe | 200 | 5 |
| web | 200 | 800 |

> [!question] Faded steps
>
> 1. Complete blanks (1) to (5).
> 2. What `(bad, total)` should the sample produce?
> 3. History has 500 searches per minute, usually 2 slow ones. A cache stampede on expiry makes 300 per minute too slow from 11:00 to 11:20. About when does `page-fast` first fire?
> 4. The stampede is the only unusual event. The 30-day total is 21,600,000 searches. What share of the budget did the stampede spend, and does that alone change the release policy?

> [!check]- Answer & Why  
> **1. The code**
>
> 
>
```python
def search_valid(e):
    return e["route"] == "GET /search" and e["client"] != "probe"

def search_good(e):
    return e["status"] < 500 and e["duration_ms"] <= 800

# inside search_evaluate:
#   (3)  short_total == 0
#   (4)  rule["share"] * SLO_MINUTES / rule["long"]
#   (5)  burn(long_bad, long_total, target) > limit and
#        burn(short_bad, short_total, target) > limit
```
>
> Good needs **both** conditions. A fast error page is still a failure, and a successful answer that arrives too late is one too. The burn thresholds (14.4, 6, 1) do not change with the target. The error ratio that reaches them does: fast page now needs more than 14.4% bad.
>
> **2.** `(2, 4)`. The probe is excluded. The 2400 ms request and the 503 are bad. Exactly 800 ms is good because the specification says "or less".
>
> **3.** At **11:14**, the 15th bad minute. The stampede is 60% bad, and the 1-hour ratio must pass 14.4%. That takes a little over 14 of the 60 minutes. Replaying `history(500, lambda m: 2, [(at(11), at(11, 20), 300)])` gives `page-fast 11:14-11:22`. It clears soon after recovery because of the short window, even though the 1-hour window is still high.
>
> **4.** The budget is $0.01 \times 21{,}600{,}000 = 216{,}000$ bad searches. The stampede spent $300 \times 20 = 6{,}000$, about **2.8%**. That alone does not move the policy past 50%. The page was still right: the budget was draining fast and someone could act. **Paging depends on the speed of spending; release policy depends on the total spent.**

---

### Boundary Conditions & Failure Modes

A correct evaluator can still give a wrong answer when its inputs or its test are weak.

| Where it breaks | What you see | Response |
| --- | --- | --- |
| **Events written by the failing service itself.** A process killed for using too much memory may record nothing for its unfinished requests | Failures vanish from both counts | Measure in front of it, for example at the gateway |
| **Total silence.** No events arrive | `NO_DATA`, and no page from these rules | Send `NO_DATA` to a named owner with its own alert |
| **Very low traffic** | `TOO_FEW` may hide a real outage | Choose the minimum count knowingly, and replay a quiet-hours failure |
| **Wrong meaning of "good."** Every search returns status 200 with an empty list | Perfect indicator, unhappy users | Fix the specification so it checks for a useful result |
| **History lacks the failure** | Replay passes, but proves nothing about that case | Add hand-built cases such as total failure, silence and low traffic |
| **Missing warm-up** | Long windows are really short ones, so results mislead | Load at least one longest window before the period you judge |
| **Tuning until history looks perfect** | The rule fits those incidents and fails on the next | Keep thresholds tied to budget shares, and check against data you did not tune on |

Stored per-minute counts have one more limit. They have lost each request's duration. If the search limit changes from 800 ms to 500 ms, you must run the query again on the original events.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: order status page  
> Shoppers load `GET /orders/status`. A good load has status below 500 and takes 1000 ms or less. Probes do not count. The target is **99.5%** over 30 days. Traffic is 100 loads per minute. The release policy is the same as checkout's.
>
> Counts at 10:40:
>
| Window | Total | Bad |
| --- | --- | --- |
| 5 minutes | 500 | 5 |
| 30 minutes | 3,000 | 60 |
| 1 hour | 6,000 | 540 |
| 6 hours | 36,000 | 1,260 |
| 3 days | 432,000 | 2,592 |
| 30 days | 4,320,000 | 12,960 |
>
> 1. Write the `valid` and `good` functions.
> 2. State whether each of the three rules is firing.
> 3. Decide how a feature release may ship.
> 4. A teammate's version reports `page-fast` as FIRING at 10:40. It loaded without errors. What is the likely bug, and how would replay expose it?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
def valid(e):
    return e["route"] == "GET /orders/status" and e["client"] != "probe"

def good(e):
    return e["status"] < 500 and e["duration_ms"] <= 1000
```
>
> **2.** The allowed bad ratio is 0.5%, so the limits are 7.2%, 3% and 0.5%.
>
| Rule | Long | Short | Result |
| --- | --- | --- | --- |
| Fast page (above 7.2%) | 9% | 1% | OK: it has recovered |
| Slow page (above 3%) | 3.5% | 2% | OK: no longer draining fast enough |
| Ticket (above 0.5%) | 0.6% | 3.5% | **FIRING** |
>
> Nobody is woken, but the damage still gets followed up.
>
> **3.** Spent is $12{,}960 / (0.005 \times 4{,}320{,}000) = 12{,}960 / 21{,}600 = 60\%$. A feature release needs a canary and the team lead's sign-off.
>
> **4.** The rule probably joins the windows with `or`, or ignores the short window. The 1-hour ratio alone is over the limit. In replay you would see pages that keep firing after recovery, and pages for brief glitches that only the short window notices.

> [!question] Transfer: a journey with a queue  
> After an order, a producer puts a confirmation email job on a queue, and a consumer sends it. Good means "sent within 5 minutes of the order". The target is 99%.
>
> A teammate defines valid events as **"email sent" events**, and good as those sent within 5 minutes. The consumer stops completely at 13:00 for two hours.
>
> What does the fast-page rule report during the outage? Rewrite the valid and good definitions. Assuming no earlier failures, about when should it page?

> [!check]- Answer & Why  
> **What it reports:** nothing is sent, so there are no valid events. Once the 5-minute window is empty, the rule returns `NO_DATA` and does not page. When the consumer restarts, the late emails finally appear as bad, two hours after users were first harmed.
>
> **Fix:**
>
> - **Valid:** every order placed, recorded on the producer side. Judge each one when it is 5 minutes old.
> - **Good:** a "sent" event with the same order ID exists within those 5 minutes.
>
> Count each order in the minute it is judged. Failures now appear even though the consumer records nothing.
>
> **When it pages:** the 13:00 orders are judged bad at 13:05. Every order is bad from then on, and the 1-hour ratio must exceed $14.4 \times 1\% = 14.4\%$. Nine bad minutes out of 60 gives 15%, so it pages at about **13:13**.
>
> **The general idea:** count valid events where the user's *request* is made, not where the work *succeeds in finishing*. Otherwise the worst failures remove themselves from the measurement.

---

### Retention Anchors

**Order of work:** journey → specification → query → rule → replay → policy.

**Decision triggers**

- You are about to write a threshold: first write what counts as valid and good.
- A rule is new or changed: replay it before relying on it.
- You see "no false pages": ask how many incidents were missed.

**Invariants (always true)**

- Burn rate is the bad ratio divided by the allowed bad ratio.
- A page needs both the long and the short window over the threshold.
- Silence and too little data are separate states, not "OK".
- Alerts judge the speed of spending. Policy judges the total spent.

**Error traps**

- Comparing an error ratio with a burn-rate number.
- Treating "it loads" as "it works".
- Counting probes as users.
- Counting only work that completed.
- Replaying without warm-up data or without labels of what should page.
