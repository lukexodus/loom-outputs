## Postmortems That Change the System

### Advance Organizer

**Where you are.** In this chapter you have run an incident with a commander and a live log, narrowed a failure by service, version and resource, and tested suspicious changes. A change that happened just before a failure is a suspect until you can show how it caused the failure and have looked for evidence against it.

**The problem.** Restoring service ends today's incident but may leave the system just as fragile. A **postmortem** is the written review you produce afterwards. It is useful only if something in the system behaves differently once its work is done.

**What you reuse.** From *Rebuilding a Fault Timeline*, you have a merged timeline, cited log lines, and the labels *symptom*, *trigger* and *amplifier*. From *Platform Golden Paths and Toil*, you have a way to spread a fix to many services through a shared service template.

> [!question] Entry Prediction  
> `checkout` calls `payments` and makes up to 3 attempts, with no wait between them. Normally 200 checkouts arrive per second, and `payments` can handle 260 attempts per second. An engineer lowered the call's timeout from 1,000 ms to 200 ms, and checkout collapsed.
>
> The draft postmortem says: "Root cause: the engineer set the timeout too low. Actions: restore 1,000 ms; the engineer will take more care."
>
> Six weeks later, nobody has changed any settings, but a slow database makes many `payments` calls take longer than 1,000 ms. Can checkout collapse again? Commit to an answer and a reason.

> [!check]- Answer & Why  
> Yes. The timeout change only *started* the first outage. The machinery that enlarged it is still there.
>
> If a quarter of attempts time out, load is about $200 \times (1 + 0.25 + 0.25^2) = 262.5$ attempts per second, which is above the capacity of 260. Waiting work then builds up, more attempts time out, and load climbs toward $200 \times 3 = 600$.
>
> The draft removed one way of starting the loop and left the loop itself in place.

### Concrete-to-Abstract Model

#### The concrete case

The target is that 99.9% of checkouts succeed over 30 days. The **on-call** is the engineer whose turn it is to respond to problems. A **runbook** is the written instructions that engineer follows.

```text
L1  14:00  200 checkouts/s, 200 attempts/s, success 99.95%.
           payments p50 180 ms, p99 400 ms. Tested capacity 260/s.
L2  14:02  checkout config: payments timeout 1,000 -> 200 ms.
           Applied to all 10 checkout instances at once.
L3  14:03  Attempts 312/s. Checkouts still 200/s. Success 94%.
L4  14:05  payments CPU 48%. All database connections busy.
           Request queue growing; no limit on waiting time.
L5  14:06  Attempts 598/s. Success 1%.
L6  14:14  On-call paged by hand after customer complaints.
           Only alert configured: CPU > 80% (never fired).
L7  14:18  On-call restarts payments, per runbook
           "restart on high latency". No improvement.
L8  14:27  Timeout restored to 1,000 ms.
L9  14:31  Attempts 597/s. Success still 1%.
L10 14:33  Retries switched off; payments restarted to
           discard the stale queue.
L11 14:36  Attempts 200/s. Success 99.9%.
```

Look at L8 and L9. The trigger was removed, yet the failure continued. The queue was full of old work, new calls waited too long, and every timeout produced more attempts. This is a **stable bad state**: the loop keeps itself going.

#### The structure

The labels F1 to F6 mark conditions that started, enlarged or lengthened the outage.

```mermaid
flowchart TD
    F1["F1: 200 ms timeout, near the median"] -->|starts| TO["Attempts time out"]
    TO --> R["F2: up to 3 immediate attempts"]
    R --> L["Load exceeds capacity"]
    L --> Q["F3: old requests pile up in the queue"]
    Q -->|loop| TO
    TO --> S["Symptom: checkouts fail"]
    F4["F4: config reaches all instances at once"] -.->|enlarges| F1
    F5["F5: only a CPU alert"] -.->|delays response| S
    F6["F6: runbook says restart"] -.->|wastes response time| S
```

#### Three ideas, named

**Blameless narrative.** This is an account of what happened that records, for each decision, what the person could see, what they did, and why it made sense at the time. It keeps the actions in the record and asks what about the system made a harmful action look reasonable.

**Contributing factors.** These are the conditions that, had they been different, would have prevented the incident, made it smaller, or made it shorter. Your *trigger* and *amplifier* labels identify two kinds. Missing safeguards and slow detection count too. A symptom, such as "checkouts failed", is the effect being explained.

**Verifiable action items.** Each one is a change with an owner, a due date, and a check that can pass or fail. The check is a **test** (run the system under chosen conditions), an **alert** (a rule that pages someone), or a **rollout gate** (a step that can block or reverse a change).

The invariant, meaning the rule that should hold for every finished postmortem:

> Each contributing factor has an action whose check fails without the fix and passes with it, or a named owner's written decision to accept the risk.

### Worked -> Faded Practice + Misconception Repair

#### Worked step 1: write the narrative

| Blaming sentence | Blameless rewrite |
| --- | --- |
| "An engineer recklessly set a 200 ms timeout." | "At 14:02 a checkout engineer lowered the timeout so failing calls would return sooner. The dashboard showed a 180 ms median and no p99, so 200 ms looked sufficient. Review approved it, and the pipeline applied it everywhere." |
| "The on-call made it worse by restarting." | "At 14:18 the on-call saw high `payments` latency and followed the runbook's restart step. No panel showed attempts per checkout, so the retry loop was hard to see. Retrying callers refilled the queue." |

**Why each part is there:**

- *What they saw* exposes missing information, here the p99 and the attempt count.
- *Why they acted* exposes bad guidance. You usually learn this by asking the person.
- *What the system allowed* exposes missing safeguards.

A quick check is to ask whether another competent engineer, with the same screens and instructions, could have done the same thing. If so, replacing the person fixes nothing. Words such as "recklessly", "failed to" and "should have" are signs that hindsight has slipped in.

#### Worked step 2: find the factors

For each candidate, ask the "what if this had been different?" question and cite the log.

| Factor | If it had been different | Lines |
| --- | --- | --- |
| F1: timeout near the median | This trigger would not have occurred | L1–L3 |
| F2: 3 immediate attempts, no retry budget | Load would have stayed within capacity | L3, L5, L9 |
| F3: no queue waiting limit | Old work would not have prolonged the loop | L4, L8–L10 |
| F4: no canary for config | Only a small share of traffic would have been exposed | L2 |
| F5: CPU-only alert | Response would have started sooner | L4, L6 |
| F6: restart advice | Response time would not have gone into a useless step | L7 |

One candidate is rejected: "`payments` ran out of CPU." L4 shows 48% CPU while every database connection was busy. The evidence points to a different limit, and CPU alone did not predict the slow responses.

These "what if" statements describe events that did not happen, so treat them as `[Inference]` until a test reproduces the conditions.

#### Worked step 3: make the actions verifiable

Start with F2. "Improve retry handling" cannot be marked true or false. Build it in four moves:

1. **Change:** limit retries to 10% of incoming requests (a retry budget), with exponential backoff and jitter. *Why:* the budget caps extra load; backoff and jitter spread it out.
2. **Condition that recreates the danger:** send 200 checkouts per second to a test copy where a **stub**, a fake `payments`, makes every call time out.
3. **Pass condition:** no more than $200 \times 1.1 = 220$ attempts per second. *Why:* 220 is below the capacity of 260.
4. **Confirm it can fail:** the current code sends about 600, so it fails. Then record the owner (checkout team) and the due date (15 January).

The same pattern applies to other factors:

| Factor | Change | Check and pass condition |
| --- | --- | --- |
| F1 | Config pipeline rejects a timeout below the called service's 7-day p99 | **Gate:** submit 200 ms against a 400 ms p99; it must be rejected |
| F4 | Config changes go to 1 of 10 instances first, compared with the other 9 | **Gate:** submit a wrong `payments` address in a test environment; rollout must stop at one instance and roll back |
| F6 | Runbook says to check attempts per checkout, and above 1.2 to switch retries off | **Drill (a test with a person):** an engineer who did not write it must switch retries off within 5 minutes of injected timeouts |

A real service may have a justified exception to the F1 rule, so allow a written, named override. Put the retry budget and its test into the golden-path template, so new services get both by default. Prefer automated checks to "someone reviews every change by hand", which adds toil.

> [!question] Faded Step: finish F3 and F5  
> **F3.** Callers wait 1,000 ms, and normal `payments` p99 is 400 ms. Choose a limit on queue waiting time, then write a load test with a pass condition.
>
> **F5.** Write a page alert that fires when 2% of the 30-day (720-hour) error budget would be spent in 1 hour, confirmed by a 5-minute window. Calculate the burn-rate threshold, then write a pass condition that uses the recorded log.

> [!check]- Answer & Why  
> **F3.** One good choice is to discard requests that have waited more than 500 ms. That leaves 500 ms for work, above the 400 ms p99. A 1,000 ms limit would be too late, because work started then finishes after the caller has left.
>
> *Test:* send 520 requests per second (twice capacity) for 60 seconds. *Pass:* no request starts after waiting over 500 ms, and at least 230 answers per second arrive within the caller's timeout. The second condition matters because a service that rejects everything would satisfy the first.
>
> **F5.**
>
> $$
> \text{threshold} = 0.02 \times \frac{720}{1} = 14.4
> $$
>
> Page when the error ratio exceeds $14.4 \times 0.1\% = 1.44\%$ in **both** windows.
>
> *Alert check:* replay the rule against the recorded metrics. *Pass:* it pages by 14:07 and stays silent over the previous ordinary week. Today's CPU alert fails the first condition. The second guards against a rule that passes only because it pages constantly.

#### Misconception repair: "Find the one root cause and the person at fault"

Test the single-cause idea by fixing just one factor and asking what remains.

| Fix only | What remains `[Inference]` |
| --- | --- |
| F1, the timeout | A slow database can still start the retry loop |
| F2, the retries | The 200 ms timeout still fails roughly a third or more of checkouts |
| F4, the canary | A slowdown unrelated to any change can still start the loop |

No single row is "the" cause. The outage came from conditions acting together, so naming one hides the others.

Naming a culprit has a second cost. People who expect punishment have a reason to leave out details such as the restart at 14:18, and you need those details. Blameless does not mean ownerless: every action item still has someone responsible for finishing it.

### Exit Check (Production & Transfer)

> [!question] A different failure  
> A `reports` service runs 8 instances, each with a 512 MiB memory limit. A new version adds a cache with no size limit. Memory starts at 200 MiB and grows 16 MiB per minute under normal traffic. The canary was watched for 10 minutes, passed, and the version went everywhere. Instances then began being killed for running out of memory and restarting repeatedly. Nobody was alerted to the restarts.
>
> The draft says: "Root cause: a developer forgot a cache limit. Action: developers must remember limits."
>
> 1. Explain why this draft leaves the system exposed.
> 2. Write one blameless sentence about the promotion decision.
> 3. Give three contributing factors, each with an action and a check.

> [!check]- Answer & Why  
> **1.** The action changes no test, alert or gate, so the next memory leak can take the same path. It also depends on memory and attention, which the system cannot check.
>
> **2.** "The developer promoted the version after the 10-minute canary passed, as the release process required; memory was then about 360 MiB, still below the limit." Growth of $(512-200)/16 = 19.5$ minutes to the limit means the gate ended before the failure could appear.
>
> **3.**
>
| Factor | Action | Check and pass condition |
| --- | --- | --- |
| Cache has no size limit | Cap the cache | **Test:** 60 minutes of varied requests; memory stays below 400 MiB with no restarts |
| Canary window too short, with no memory rule | Watch for at least 30 minutes; abort on sustained memory growth | **Gate:** release a test version with a deliberate leak; it must stop and roll back at canary |
| Restarts were silent | Alert on repeated out-of-memory kills | **Alert:** replay the incident; it must page within 5 minutes of the third kill |
>
> **Why three:** the cap addresses this leak, the gate limits the spread of other slow leaks, and the alert shortens the outage if one gets through. Run each check against the old setup first to confirm that it fails.

### Retention Anchors

**Core primitives**

- **Blameless narrative:** what they saw, what they did, why it made sense.
- **Contributing factor:** a condition that affected whether the incident happened, how big it was, or how long it lasted.
- **Verifiable action item:** change, owner, due date, check, pass condition.

**Causal edges**

- Cited log lines → factors → actions → checks.
- Removing a trigger does not necessarily stop a sustaining loop.
- A safeguard in the golden-path template reaches the services that use it; existing services may need it added.

**Boundary conditions**

- A check that already passes without the fix does not show that the fix works.
- A passing check covers the conditions it recreates, not every possible failure.
- An accepted risk is written down with an owner and a reason.
- If evidence suggests unauthorized access or an attacker, preserve it and hand off: access hardening belongs to SecEng 04, and attacker timelines to SecEng 05.
