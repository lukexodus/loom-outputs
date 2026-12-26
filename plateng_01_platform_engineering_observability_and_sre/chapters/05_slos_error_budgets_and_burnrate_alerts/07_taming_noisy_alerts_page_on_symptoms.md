## Taming Noisy Alerts: Page on Symptoms

### Advance Organizer

You can now measure what users experience (an indicator), set a target (the objective), and alert when the error budget is being spent too fast. The map so far:

**indicator → objective → error budget → burn-rate alert → which alerts deserve to interrupt a person**

This unit covers that last step. Real services collect many older alerts, such as "CPU high" or "instance restarted". You will sort each one into **page, ticket, dashboard or delete**, and predict which incidents each choice catches or misses.

| Term | Plain meaning |
| --- | --- |
| **On-call** | The engineer responsible for responding right now |
| **Alert** | A condition the monitoring system checks, and the notice it sends when true |
| **Page** | A notice that interrupts the on-call immediately, even at 3 a.m. |
| **Ticket** | A task queued for working hours |
| **Dashboard** | Graphs a person looks at when they choose to |

Two refreshers:

- **Multiwindow burn-rate alerts:** they fire when budget is being spent fast enough, using a long window to confirm the spend is significant and a short window to confirm it is still happening.
- **CPU and tail latency:** CPU (the processor's busy share) can be low while p99 latency is high, because a request that is waiting uses almost no CPU.

> [!question] Entry Prediction  
> A checkout team responded late to an outage. Someone proposes keeping the burn-rate page and adding four more pages: CPU above 70%, memory above 75%, any instance restart, and queue depth above 100.
>
> What happens to real incidents?
>
> - **A.** Fewer are missed, because there are more tripwires.
> - **B.** About the same, with a bit more noise.
> - **C.** More could be missed.
>
> Commit to one and write one sentence explaining why.

> [!check]- Answer & Why  
> **C is the real risk.** The new pages can fire while users are completely fine. A responder who keeps finding nothing learns that pages rarely matter, and reacts more slowly to the one that does. A tripwire helps only if someone acts when it trips.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one week of pages

The checkout service has this target: 99.9% of requests succeed within 800 ms, over 30 days.

```text
Day  Time   Page                             What the on-call found
Mon  02:40  CPU > 80%, instance 1            nightly report job; users fine
Tue  03:05  instance 4 restarted             already back up; users fine
Tue  14:10  queue depth > 500                drained by itself
Wed  01:12  CPU > 80%, instance 3            report job again
Thu  11:20  checkout burn rate 16 (1h, 5m)   bad deploy; rolled back
...         31 more pages                    no action needed
Sat  23:50  CPU > 80%, instance 2            swiped away
Sat  23:51  checkout burn rate 20 (1h, 5m)   swiped away; opened 00:35
```

There were 38 pages, and only 2 needed action: $2/38 \approx 5\%$.

The last page was real. At burn rate 20, the 1-hour rule (threshold 14.4) takes about $14.4/20 \times 60 \approx 43$ minutes to fire. The page then sat unopened for 44 more minutes:

$$
\text{extra budget spent} = \frac{20 \times 44}{30 \times 24 \times 60} \approx 2\%
$$

That is about as much budget as was already gone when the page fired, so the delay **doubled the damage**.

This is **alert fatigue**: responders pay less attention because many past alerts needed nothing from them. They acknowledge without looking, delay, or mute. It is a predictable response to a signal that is usually wrong, so telling people to "be more careful" does not fix it.

#### Representational: many causes, few symptoms

- A **symptom alert** fires on harm that users experience, such as failed or slow requests.
- A **cause alert** fires on an internal condition that *might* lead to harm, such as high CPU, a restart or a deep queue.

```mermaid
flowchart LR
    A["Bad deploy"] --> S["SYMPTOM<br/>bad requests rise"]
    B["Slow dependency fills<br/>connection pool"] --> S
    C["Out-of-memory<br/>restart loop"] --> S
    D["Retry storm"] --> S
    E["A failure nobody<br/>thought of"] --> S
    S --> U["Users are hurt"]
    F["High CPU"] -. "sometimes" .-> S
    F -. "sometimes" .-> N["No user effect"]
```

The arrows converge. One alert at the meeting point covers every route into it. High CPU splits: seeing it does not tell you which branch you are on.

Comparing high CPU with real user harm gives four cases:

|  | Users hurt | Users fine |
| --- | --- | --- |
| **CPU high** | CPU page repeats what the symptom page says | CPU page is a false alarm |
| **CPU normal** | CPU page **misses it** | Both quiet |

#### Abstract: the sorting rule

**Actionability** means that an alert asks for something real from a person. All three must be true:

1. There is something a person can do.
2. The system will not do it by itself.
3. Doing it changes the outcome.

Then ask whether it can wait until working hours.

```mermaid
flowchart TD
    Q1{"Is a human action needed<br/>that changes the outcome?"}
    Q1 -->|"Yes"| Q2{"Can it safely wait<br/>for working hours?"}
    Q1 -->|"No"| Q3{"Does it help diagnose<br/>some other problem?"}
    Q2 -->|"No: budget burning fast,<br/>or hard limit hours away"| P["PAGE"]
    Q2 -->|"Yes"| T["TICKET"]
    Q3 -->|"Yes"| DB["DASHBOARD"]
    Q3 -->|"No"| X["DELETE"]
```

> **Invariant:** Interrupt a person only when waiting will cost users and the person can do something about it. By default, detect that cost at the symptom.

"Dashboard" and "delete" both remove the notification. Dashboard keeps the graph in view for diagnosis. Delete removes a rule that adds nothing, and the underlying data can still be recorded.

#### Worked example: sorting the checkout alerts

| Alert | Human action? | Can it wait? | Verdict |
| --- | --- | --- | --- |
| **A.** CPU > 80% on any instance | Not from this fact alone | n/a; helps diagnosis | **Dashboard** |
| **B.** Burn rate ≥ 14.4 (1h and 5m) | Yes: roll back or mitigate | No | **Page** |
| **C.** Burn rate ≥ 1 (3d and 6h) | Yes: find the slow leak | Yes | **Ticket** |
| **D.** Any instance restarted | No: it already restarted | n/a; helps diagnosis | **Dashboard** |
| **E.** Order database disk full within 4 hours | Yes: free or add space | No | **Page** |
| **F.** Mean latency > 300 ms | Nothing beyond what B and C ask | n/a; adds nothing | **Delete** |

The reasoning behind the less obvious rows:

- **A and D** describe the machinery. If users are hurt, B or C will detect it, and these graphs help explain why.
- **E** is a cause alert that still pages. Users are fine now, but all writes will fail at once when the disk fills. Waiting for the symptom leaves no time to act.
- **F** duplicates the indicator, which already counts slow requests. A mean can also hide a slow tail. Keep latency percentiles on the dashboard.

Now check what each rule would catch:

| Incident | A: CPU | F: mean latency | B: burn rate | E: disk |
| --- | --- | --- | --- | --- |
| Bad deploy fails 5% of checkouts | silent if CPU unchanged | silent if errors are fast | **fires in about 17 min** | silent |
| Payment provider slows, connection pool fills, CPU low | silent | fires | **fires within minutes** | silent |
| Report job pushes CPU to 95%, users fine | false alarm | silent | correctly silent | silent |
| Disk 3 hours from full, users fine so far | silent | silent | silent until too late | **fires in time** |

The 17 minutes comes from burn rate $5\%/0.1\% = 50$, so $14.4/50 \times 60 \approx 17$.

**The trade you are making:** in some real CPU overloads, A would fire before B. Moving A to a dashboard gives up that head start in exchange for pages the responder can trust.

#### Faded example: your turn

A photo service puts uploads in a queue, and workers make thumbnails (small preview images). The target is 99% of thumbnails ready within 5 minutes. The first two are done:

| Alert | Verdict and reason |
| --- | --- |
| Thumbnail burn rate ≥ 14.4 (1h and 5m) | **Page:** users are waiting now, and a person can intervene |
| Queue depth > 1,000 | **Dashboard:** depth alone does not say how long anyone waits |

> [!question] Sort the remaining four
>
> 1. A worker was killed for running out of memory, once, and restarted.
> 2. Workers have been killed that way 30 times today. Thumbnails are still on time.
> 3. Upload storage will be full in 12 days.
> 4. Upload storage will be full in 3 hours.
>
> For each, give a verdict and name what decides it.

> [!check]- Answer & Why
>
> 1. **Dashboard.** The restart already happened automatically, so there is nothing to do. It remains a useful clue.
> 2. **Ticket.** Repetition suggests a fault someone must fix, such as a memory limit set too low or memory that keeps growing. Users are unaffected, so it can wait for working hours.
> 3. **Ticket.** A person must act, and 12 days leaves room to do it in working hours.
> 4. **Page.** It is the same condition as item 3 with a different deadline. Uploads will fail when space runs out, and there is still time to prevent that.
>
> Items 1 and 2 differ in whether action is needed. Items 3 and 4 differ only in urgency.

### First-Principles Mechanism & Misconceptions

#### Why symptom alerts cover more

A list of cause alerts covers only the failures you predicted. A new failure that hurts users must still show up as bad requests, provided your indicator counts them. That is why a few symptom alerts can cover what dozens of cause alerts miss.

The price is timing. A symptom alert fires *after* some users have been affected. The error budget exists to absorb a limited amount of that harm.

#### Misconception 1: "Paging on high CPU catches problems before users notice"

> [!question] Predict  
> An instance receives 200 requests per second. Each takes 50 ms, mostly waiting on a dependency, and holds one of 20 connections while it waits. The dependency slows so that each request now takes 500 ms.
>
> What happens to latency and to CPU?

> [!check]- Answer & Why  
> **Refute:** latency climbs while CPU is likely to *fall*.
>
> By Little's law, keeping up used to need $200 \times 0.05 = 10$ requests in flight. It now needs $200 \times 0.5 = 100$, but there are only 20 connections. The instance can finish only $20/0.5 = 40$ requests per second, so about 160 more pile up every second (until they time out or are rejected). Fewer requests are doing CPU work, and waiting ones use almost none.
>
> **Repair:** CPU is a clue about one resource. It is not a measure of what users experience. Page on the latency and error indicator, then use saturation graphs (here, requests waiting for a connection) to find the cause.

#### Misconception 2: "More alerts mean fewer missed incidents"

**Predict:** you add alerts until every incident triggers at least one. Are more incidents handled in time?

**Refute:** an incident is caught only if an alert fires **and** a person acts on it in time. The numbers below are invented to show the mechanism:

| Alert set | Incidents that trigger a page | Triggered pages acted on promptly | Incidents caught in time |
| --- | --- | --- | --- |
| Few, trusted | 9 of 10 | 90% | about 8 of 10 |
| Many, noisy | 10 of 10 | 50% | 5 of 10 |

Coverage went up and results went down, because the added alerts also lowered the response to the existing ones.

**Repair:** treat responder attention as limited. Each new page has to pass the actionability test. Track the share of pages that needed action.

#### Where the rule has limits

- **"User" means whoever depends on you.** For a database team, symptoms are failed or slow queries seen by the services that call it.
- **Totals can hide a group.** If 0.5% of users fail every request under a 99.9% target, the overall burn rate is 5. The 14.4 page stays silent, as does a 6-hour page with threshold 6. Only the ticket fires. If that group matters enough to page for, it needs its own indicator.
- **Cause pages need a justification:** a hard limit is approaching, the symptom would arrive too late, and a person can still prevent it.
- **Security alerts are outside this sorting.** A suspicious access alert may matter with no slow or failed request at all. SecEng 04 and 05 cover that territory.

### Contrasting Cases

| Case | Type | Verdict | If you removed the notification, you would miss |
| --- | --- | --- | --- |
| Searches finishing under 500 ms drop, burn rate 20 | Symptom, urgent | **Page** | Fast, ongoing user harm |
| Report exports fail at burn rate 1.5 for 3 days | Symptom, not urgent | **Ticket** | A leak that empties a 30-day budget in 20 days |
| Database disk full in 3 hours | Cause, urgent | **Page** | The chance to prevent a write outage |
| **Non-example:** "CRITICAL: CPU 92%", latency and errors normal | Cause, no action | **Dashboard** | No user harm visible now |

Two contrasts matter here. A symptom does not automatically mean a page: the report exports can wait. The word "CRITICAL" in an alert's name does not make it urgent: the verdict depends on user harm, deadline and available action.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can one burn-rate page catch a failure that nobody anticipated? Name one thing it can fail to catch.

> [!check]- Answer & Why  
> It watches the outcome, so any cause that produces enough bad requests trips it, whether or not anyone listed that cause.
>
> It can miss harm the indicator does not count, harm to a small group diluted in the total, or a hard limit that has not yet hurt anyone. It can also be too slow when harm arrives all at once.

> [!question] 2. Discrimination  
> Sort each alert, and for the first two, name an incident your choice could miss or catch late.
>
> - **a.** Cache hit rate (share of lookups answered by the cache) below 80%
> - **b.** Login burn rate ≥ 6 (6h and 30m)
> - **c.** "A request returned an error"
> - **d.** Log storage full in 9 days

> [!check]- Answer & Why
>
> - **a. Dashboard.** A lower hit rate may or may not hurt users. Without its own page, a sudden cache stampede is detected only once it damages requests, by the symptom page. That is later than the cache alert would have fired.
> - **b. Page.** Budget is being spent fast enough to need action now. It can be slow or silent for problems affecting a tiny share of logins, which the ticket rule may pick up.
> - **c. Delete.** A single error asks nothing of anyone, and the indicator already counts it. Error graphs and logs remain.
> - **d. Ticket.** Action is required, and there is time to take it in working hours.

> [!question] 3. Novel transfer  
> A payments API runs on 6 instances. A few times a day, one runs out of memory and restarts with no visible user effect. A teammate says: "Page on every out-of-memory kill, so we catch restart loops early."
>
> Give your choice of alerts. Predict what happens in (i) a slow memory fault that causes occasional restarts, and (ii) a bad deploy that puts all 6 instances into a restart loop.

> [!check]- Answer & Why  
> **Choice:** put individual kills on a dashboard, ticket a repeating pattern, and page on the payment indicator's burn rate.
>
> - **(i)** The ticket catches it. A page for each kill would interrupt people several times a day with no urgent action.
> - **(ii)** Requests fail, so the burn-rate page fires. The dashboard's restart graph and deploy marker then point to the cause.
>
> **What you give up:** if a loop begins on one instance and grows, a per-kill page could notify you sooner. It would be buried among routine kill pages, so the early notice is worth little in practice.

> [!question] 4. Spiral link: CPU and tail latency  
> A latency burn-rate page fires. p99 has risen from 200 ms to 3 s, and CPU is 30%. A teammate says, "CPU is fine, so it's a false alarm." What is wrong, and where do you look next?

> [!check]- Answer & Why  
> The page measures what users experience, and low CPU does not contradict it. Requests can spend their time waiting for a connection, a lock or a dependency while the processor sits mostly idle.
>
> Look for saturation (work waiting for a resource), then follow slow traces along the critical path to find where the time goes.

### Retention Anchors

**Primitives**

- **Symptom alert:** fires on harm users experience. **Cause alert:** fires on what might lead to harm.
- **Actionability:** a person can do something, the system will not, and it changes the outcome.
- **Alert fatigue:** attention drops after many alerts that needed nothing.
- **Page** = act now. **Ticket** = act later. **Dashboard** = diagnostic clue. **Delete** = adds nothing.

**Causal edges**

- Many causes → user-visible symptom → a few alerts give broad coverage.
- Non-actionable pages → less trust → slower response → more harm from real incidents.
- Hard limit + late symptom + time to act → a cause page is justified.

**Refuted**

- ~~High-CPU pages catch problems before users notice.~~ They can fire when users are fine and stay silent when users are suffering.
- ~~More alerts mean fewer missed incidents.~~ Added noise can weaken the response to every alert.
