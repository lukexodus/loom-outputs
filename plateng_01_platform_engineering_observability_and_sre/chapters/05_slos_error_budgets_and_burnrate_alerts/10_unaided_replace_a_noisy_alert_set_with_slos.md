## Unaided: Replace a Noisy Alert Set with SLOs

### Advance Organizer

In ch05.it09 you turned one user journey into alert code. Here you do the whole job for a service that already has noisy alerts: choose the targets, defend them, decide what happens when the budget runs low, replace the alerts and test the new set against history.

Two ideas are new:

- **Target justification:** showing with evidence why this number fits this service.
- **Alert-set redesign:** deciding the fate of *every* existing rule, then testing the replacement set as a whole.

**The service.** A warehouse **label service** prints shipping labels at about 200 requests per minute. Packers wait for each label while the parcel moves along a conveyor. All numbers in this unit are illustrative.

Its old rules paged 81 times in 30 days, and only 3 of those pages matched harm to packers.

```text
Tue 02:14  PAGE  CPU > 80%              nightly report job, no packer affected
Tue 02:31  PAGE  ERROR log line         one badly typed address
Thu 14:00  deploy                       bad version, 8% of requests fail
Thu 14:01  PAGE  ERROR log line         same message as Tuesday, ignored
Sun 09:40  cache expires, stampede      slow labels, CPU stays at 35%
```

Sunday refutes a common belief. **CPU use does not predict tail latency** (how slow the slowest requests are). Requests waiting on a database use almost no CPU while packers wait.

> [!question] Entry Prediction  
> A colleague says: "The card-payments team runs a 99.99% availability target. Copy it and their burn rules, and our pages become meaningful." The label service normally fails 0.04% of requests. Predict what happens to pages, tickets and releases.

> [!check]- Answer & Why  
> The noise continues in a new form.
>
> - A 99.99% target allows 0.01% failures. Normal behaviour (0.04%) is therefore a burn rate of 4.
> - The ticket rule (burn above 1) stays on permanently. A 30-day budget is gone in 30 / 4 = 7.5 days.
> - The fast page threshold becomes 14.4 × 0.01% = 0.144% failures. A single bad minute during a restart now pages.
> - A release freeze tied to the budget would almost never lift.
>
> The burn-rate method is portable. The target is not, because it encodes one service's users, history and dependencies.

### Concrete-to-Abstract Model

#### Four pieces of evidence for a target

| Evidence | Question | Role |
| --- | --- | --- |
| User need | How much failure can users absorb before their work suffers? | **Floor**: do not go below |
| History | What has the service actually delivered? | Above this, you start out over budget |
| Dependencies | What can the serial chain deliver? | **Ceiling** |
| Cost | How much bad time is allowed, and who would notice an improvement? | Stops you adding nines for show |

As in ch05.it02, each extra nine cuts the allowed bad time by ten. Over 30 days, 99.9% allows 43.2 minutes of full outage and 99.99% allows 4.32. **99.99% is not automatically better.** It is worth its cost only if users benefit and the system can reach it.

#### The redesign loop

```mermaid
flowchart TD
    A[User journey] --> B[SLI: good events over valid events]
    B --> C[Justify target: floor, history, ceiling, cost]
    C --> D[Budget policy with owners]
    C --> E[Burn-rate pages and tickets]
    F[Every old rule] --> G[Replace, demote or delete, with a reason]
    G --> E
    E --> H{Replay history: real incidents page and nothing else does?}
    H -- No, rule is wrong --> E
    H -- No, target is wrong --> C
    H -- Yes --> I[Ship the new alert set]
```

**Invariant:** every page must trace back to a user-visible promise, and every promise must have something that pages when it is being broken fast.

### Worked -> Faded Practice + Misconception Repair

#### Worked step 1: define and justify availability

**SLI** (the measured good share): successful label requests divided by valid requests. A badly typed address is the caller's mistake, so it is not valid. *Why:* the team cannot fix it by running the service better.

**Evidence:**

- **Floor, 99.8%.** The floor lead says packers click again after an isolated failure, but the line backs up if more than 1 in 500 fail over a shift.
- **History, 99.93%** over 4 weeks.
- **Ceiling, about 99.94%.** Every request needs the database (99.99% measured) and then an address checker (99.95%). Assuming independent failures, 0.9999 × 0.9995 ≈ 0.9994.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 670 140" width="100%" role="img" font-size="13" font-family="sans-serif">  
<title>Availability target band (svg_diagram)</title>  
<rect x="160" y="62" width="312" height="26" fill="currentColor" opacity="0.15" />  
<line x1="40" y1="75" x2="650" y2="75" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2">  
<line x1="160" y1="62" x2="160" y2="88" />  
<line x1="472" y1="62" x2="472" y2="88" />  
<line x1="496" y1="62" x2="496" y2="88" />  
<line x1="616" y1="66" x2="616" y2="84" stroke-dasharray="3 3" />  
</g>  
<circle cx="400" cy="75" r="7" fill="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="400" y="50">chosen 99.9</text>  
<text x="501" y="50">ceiling 99.94</text>  
<text x="160" y="108">floor 99.8</text>  
<text x="472" y="108">history 99.93</text>  
<text x="616" y="108">copied 99.99</text>  
<text x="300" y="132">shaded: defensible range</text>  
</g>  
</svg>

**Decision: 99.9%.** It is stricter than what packers need, the service already meets it, and it sits below the ceiling. 99.99% lies beyond the ceiling, so no amount of alerting would deliver it.

**The budget:** 200 × 1,440 × 30 = 8,640,000 requests, so 0.1% allows 8,640 failures per 30 days. History (0.07% failing) uses 70% of that, leaving 30% spare.

#### Worked step 2: give every old rule a fate

| Old page | Pages in 30 days | Fate | Why |
| --- | --- | --- | --- |
| CPU > 80% | 14 | Dashboard | A possible cause, with no proof of harm |
| Memory > 75% | 6 | Dashboard | A high level alone needs no action |
| Any ERROR log line | 31 | Replaced by availability burn | Counts single events, ignores the share failing |
| p99 > 500 ms for 1 min | 22 | Replaced by latency burn | Short spikes spend little budget |

Deleting a *page* does not delete the *data*. These readings still help you diagnose an incident after a symptom alert wakes you.

#### Faded step: finish latency and the last two rules

> [!question] Your turn  
> **Latency SLI:** share of valid requests answered in under 800 ms (fast failures are caught by availability). Past 800 ms the parcel misses the label applicator and loops around the belt.
>
> - The belt loop jams if more than 2 in 100 parcels loop.
> - History: 99.3% under 800 ms.
> - Dependencies answer in time for 99.5% of requests.
> - A colleague proposes another team's "99.9% under 300 ms".
>
> 1. Choose and justify a target.
> 2. Decide the fate of "any instance restarted" (5 pages) and "database connections > 70% of pool" (3 pages). The pool is the fixed set of reusable database connections.

> [!check]- Answer & Why
>
> 1. **99% under 800 ms.** The floor is 98%, history is 99.3% and the ceiling is 99.5%. The 800 ms comes from the conveyor. The copied target exceeds the ceiling, and its 300 ms limit matches nothing a packer experiences.
> 2. **Restart:** remove the page. One restart that recovers needs no human at night. Open a ticket for repeated restarts (for example, 3 in 30 minutes), since that suggests a crash loop.  
>    **Connection pool:** move to the dashboard, or ticket it if it stays full. If a full pool hurts requests, the latency or availability burn will page.
>
> The thresholds "3 in 30 minutes" and "stays full" are starting choices. Check them against history.

#### Worked step 3: write the budget policy

Apply this to each SLO over a rolling 30 days.

| Budget remaining | Action | Owner |
| --- | --- | --- |
| Above 25% | Normal releases | Developer releasing |
| Above 0% up to 25% | Canary first, with a longer watch; schedule reliability work | Team lead |
| 0% or less | Only reliability and security fixes ship | Team lead |
| Exception | Written reason and end date | Warehouse operations manager approves |

*Why 25%:* a typical month ends with about 30% left, so ordinary behaviour does not trigger restrictions.

Security fixes are exempt so that a reliability freeze never delays them. How to harden the service belongs to SecEng 04.

#### Worked step 4: code and replay

Burn rate is the bad share divided by the allowed bad share:

$$
\text{burn} = \frac{\text{bad} / \text{valid}}{1 - \text{target}}
$$

A rule fires only when both its long window (real spend) and its short window (still happening) exceed the limit. The limits 14.4, 6 and 1 assume a 30-day SLO window: they correspond to spending 2% of the budget in 1 hour, 5% in 6 hours and 10% in 3 days.

```python
from itertools import accumulate

SLOS = {"availability": 0.999, "latency": 0.99}
RULES = [  # name, burn limit, long window, short window (minutes)
    ("page-fast", 14.4, 60, 5),
    ("page-slow", 6.0, 360, 30),
    ("ticket", 1.0, 4320, 360),
]
MIN_EVENTS = 100

def burn(bad, total, now, window, target):
    start = max(0, now - window)
    events = total[now] - total[start]
    if events < MIN_EVENTS:
        return None
    return (bad[now] - bad[start]) / events / (1 - target)

def replay(total_per_min, bad_per_min, slos):
    total = [0, *accumulate(total_per_min)]
    episodes = []
    for slo, target in slos.items():
        bad = [0, *accumulate(bad_per_min[slo])]
        for name, limit, long_w, short_w in RULES:
            began = None
            for now in range(1, len(total)):
                long_burn = burn(bad, total, now, long_w, target)
                short_burn = burn(bad, total, now, short_w, target)
                firing = (long_burn is not None and short_burn is not None
                          and long_burn > limit and short_burn > limit)
                if firing and began is None:
                    began = now
                elif not firing and began is not None:
                    episodes.append((began, slo, name))
                    began = None
            if began is not None:
                episodes.append((began, slo, name))
    return sorted(episodes)

def missing_data(readings, now, quiet=10):
    """readings[i] is minute i's request count, or None if nothing arrived."""
    recent = readings[max(0, now - quiet):now]
    return len(recent) == quiet and not any(recent)

# Recorded history: 14 days at 200 requests per minute, with a quiet background.
DAY = 1440
total = [200] * (14 * DAY)
bad = {"availability": [0.08] * len(total), "latency": [1.4] * len(total)}
EVENTS = [  # label, slo, start minute, length, bad share, must page?
    ("blip", "availability", 1 * DAY + 200, 1, 0.50, False),
    ("A bad deploy", "availability", 3 * DAY + 600, 45, 0.08, True),
    ("B cache stampede", "latency", 5 * DAY + 840, 40, 0.30, True),
    ("C one format failing", "availability", 9 * DAY, 2 * DAY, 0.003, False),
]
for _, slo, start, length, share, _ in EVENTS:
    bad[slo][start:start + length] = [200 * share] * length

episodes = replay(total, bad, SLOS)
for began, slo, name in episodes:
    label, start = [(e[0], e[2]) for e in EVENTS if e[2] <= began][-1]
    print(f"{name:9} {slo:12} {label}, minute {began - start}")

pages = [began for began, _, name in episodes if name.startswith("page")]
real = [(start, start + length + 15) for _, _, start, length, _, p in EVENTS if p]
assert all(any(a <= t <= z for a, z in real) for t in pages), "false page"
assert all(any(a <= t <= z for t in pages) for a, z in real), "missed incident"
assert missing_data([200] * 5 + [None] * 10, 15), "silent on lost telemetry"
print("replay passed")
```

Output:

```text
page-fast availability A bad deploy, minute 11
page-slow availability A bad deploy, minute 26
ticket    availability A bad deploy, minute 27
page-fast latency      B cache stampede, minute 29
ticket    availability C one format failing, minute 997
replay passed
```

#### Reading the replay

- **A** burns at 80 and pages in 11 minutes.
- **B** burns at 30 and pages in 29 minutes, although CPU stayed low.
- **The blip** neither pages nor tickets.
- **C** burns at 3. It gets a ticket after about 17 hours, which suits a problem that would take 10 days to use a whole budget.

`missing_data` is needed because with no events, `burn` returns `None` and stays silent. Wire it to a page. A service with genuinely idle periods would need a different check.

In a live system, several rules firing for one incident should be grouped into one notification.

#### Misconception repair: "Copying another team's targets is a safe default"

Run `replay(total, bad, {"availability": 0.9999})` on the same history. The ticket turns on in the first minute of normal traffic. The harmless blip pages. The slow format failure C, previously a ticket, now pages too.

The code and the history are unchanged. Only the borrowed number differs. A copied target can also be too loose and miss real harm, as the exit check shows. Another team's target is at most a **candidate** to test against your own four pieces of evidence.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a copied target make a correctly written burn-rate rule page on harmless events?

> [!check]- Answer & Why  
> The target sets the denominator, 1 − target. A much stricter target shrinks the allowed bad share, so the same ordinary errors produce a much higher burn rate. The rule is computing correctly against a promise that does not fit the service.

> [!question] 2. Unaided redesign  
> A photo service accepts an upload and answers immediately. A queue then feeds workers that make previews. It handles about 100 uploads per minute.
>
> **Evidence**
>
> - Uploads: users tolerate up to 0.5% failures. History is 99.85% success. The dependency ceiling is 99.90%.
> - Previews: users expect one within 60 seconds, and complaints climb when more than 5 in 100 are late. History is 98.6% on time (1.4% late). The ceiling is 99.2%.
>
> **Old pages:** CPU > 80%; queue depth > 500; any worker restart.
>
> **Incident to catch:** workers hit their memory limit and crash-restart in a loop. For 2 hours, 40% of previews are late. Uploads still succeed.
>
> Produce the SLIs, justified targets, a budget policy, a fate for each old rule, and the change to the code. Then decide: does your preview target page on this incident? Compare 98% with 97%.

> [!check]- Answer & Why  
> **SLIs**
>
> - Upload: successful uploads divided by valid uploads.
> - Preview freshness: previews finished within 60 seconds divided by accepted uploads. Count a job as bad once it passes 60 seconds, **even if it never finishes**. Otherwise stalled workers disappear from the measurement.
>
> **Targets**
>
> - Upload **99.8%**: above the 99.5% floor, below history and ceiling.
> - Preview **98%**: above the 95% floor, below history (98.6%) and ceiling (99.2%).
> - Nearby values can be defended with the same evidence. Borrowing the label service's "800 ms" cannot.
>
> **Policy:** same structure as above, with named people for this service and a separate budget per SLO. Check the bands against history: uploads already use 75% of budget (0.15 of 0.2), previews 70% (1.4 of 2).
>
> **Old rules**
>
> - CPU: dashboard.
> - Queue depth: dashboard. Add a ticket on oldest-message age if it helps early diagnosis.
> - Worker restart: ticket repeated restarts.
> - Add a missing-data page.
>
> **Code:** set `SLOS = {"upload": 0.998, "fresh": 0.98}`, supply bad counts per minute for both, set traffic to 100, and replace the recorded events with this service's history.
>
> **Replay result** (incident after several quiet days)
>
| Preview target | Burn during incident | Outcome |
| --- | --- | --- |
| 98% | 40 / 2 = 20 | Fast page at minute 43, ticket at 68, slow page at 99 |
| 97% | 40 / 3 ≈ 13.3 | **No page and no ticket** |
>
> At 98% the incident uses 4,800 of 86,400 allowed late previews per 30 days, about 5.6%. At 97%, a two-hour harm to 40% of users is silent under these rules. Both targets are above the user floor, so the floor alone could not choose between them. **Replay exposed the difference.** If 43 minutes is too slow for users, revise the rules or target explicitly and replay again.

### Retention Anchors

**Core primitives**

- **Target justification:** user floor, measured history, dependency ceiling, cost.
- **Alert-set redesign:** a fate and a reason for every old rule, a policy with owners, and a replay.

**Causal edges**

- Stricter target → smaller budget → higher burn for the same errors → more alerts.
- Looser target → lower burn for the same errors → later alerts or none.
- Cause-based pages → pages without user harm → alert fatigue → real incidents ignored.

**Boundary conditions**

- A passing replay covers only the incidents in that history. Add each new incident to it.
- If the user floor is above the dependency ceiling, the design or the promise must change. Alerts cannot close that gap.
- If history is below the chosen target, plan reliability work or agree an interim target before enforcing a freeze.
- Low traffic and missing data need their own handling.
