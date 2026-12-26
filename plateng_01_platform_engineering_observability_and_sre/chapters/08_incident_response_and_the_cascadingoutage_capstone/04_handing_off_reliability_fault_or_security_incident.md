## Handing Off: Reliability Fault or Security Incident

### Advance Organizer

In **ch08.it02** you searched from symptom to cause: start at the failing Service Level Objective (SLO), narrow by service, version and resource, then try to disprove each hypothesis. In **ch01.it01** one checkout request crossed several services, each a place to fail.

This unit adds a branch to that search. Some observations raise a question that reliability work cannot answer: **did something happen that was not permitted?** You need to know when to raise that question, what to keep intact, and where your job stops.

| Concept | Plain meaning |
| --- | --- |
| **Escalation signal** | An observation that gives a concrete reason to bring in security responders |
| **Evidence preservation** | Keeping information from being lost or altered, by time or by your own actions |
| **Handoff boundary** | The line between what you do and what security work does |

In this course sequence, **SecEng 04** covers hardening: identity and access management (IAM, the rules for who may do what), secrets, and breakout (code escaping the isolated space it was confined to). **SecEng 05** covers attacker timelines (what an intruder did, in what order, and how far they got).

> [!question] Entry Prediction  
> At 12:00, checkout traffic jumps from 400 to 2,000 requests per second. p99 latency rises from 300 ms to 4 s, and 9% of requests fail. A teammate writes: "We're under attack. Get security."
>
> Do you hand off now? What do you check first?

> [!check]- Answer & Why  
> **Not on this evidence.** A jump in traffic, latency and errors is also what a retry storm or a thundering herd produces.
>
> First protect the service (for example, shed load or limit admission), then ask what the extra requests *are*. Are they repeats of the same request ID? Which client version sends them? Did a cache expire or a dependency time out just before 12:00?
>
> A handoff needs a reason connected to what was done and whether it was permitted. Size alone does not give one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a green dashboard with a serious problem

The order service has a 99.9% success SLO and is currently at 99.97%. p99 latency is normal. Build `b812` was deployed at 09:05. At 09:24, while checking an unrelated customer report, you see these wide events:

```plaintext
time(UTC) route            caller  role      order_owner  status  instance  build  sample_rate
09:14:03  GET /orders/{id} a_907   customer  a_118        200     ord-2     b812   20
09:14:03  GET /orders/{id} a_907   customer  a_412        200     ord-1     b812   20
09:14:04  GET /orders/{id} a_907   customer  a_077        200     ord-2     b812   20
09:14:05  GET /orders/{id} a_311   customer  a_311        200     ord-3     b812   20
```

`sample_rate 20` means that 1 in every 20 successful events was kept.

#### Worked Example: from odd line to handoff

**Step 1. State the observation exactly.** Account `a_907` successfully received orders owned by other accounts.  
*Why:* "`a_907` got status 200 for another account's order" can be checked. "We've been hacked" cannot.

**Step 2. Test the ordinary, permitted explanations.** A support employee may read other people's orders, but `role` is `customer`. The system's rules allow a customer to read only their own orders.  
*Why:* this is a disconfirming observation for the harmless hypothesis.

**Step 3. Ask two separate questions.** Is the SLO being hurt? No. Was data accessed against the rules? Yes.  
*Why:* a successful unauthorised read counts as a *good event* in a success-ratio indicator. The SLO was never designed to detect it.

**Step 4. Notify security, then preserve.** Page them at 09:26. At 09:27, run the query over the window, export the matching raw events to restricted storage, and extend retention (how long data is kept before automatic deletion).  
*Why:* the export takes little time and protects the records from expiry and later changes.

**Step 5. Stop the ongoing harm with a reversible action.** At 09:29, after confirming that rollback is inside its safety window, return to build `b811`.  
*Why:* the deploy correlates with the reads, but correlation does not prove cause. Mitigation does not have to wait for proof. Re-run the query afterwards and log the result.

**Step 6. Report facts and limits.**

```plaintext
HANDOFF: possible unauthorised data access            Sent 09:31 UTC
Observed     Customer account a_907 got 200 on GET /orders/{id} for orders
             owned by other accounts. 214 kept events, 09:14:03 to 09:24:00.
Query        route="GET /orders/{id}" AND role="customer"
             AND caller != order_owner AND status=200
Sampling     Successes kept 1 in 20. 214 x 20 = about 4,280 reads (estimate).
Change       b812 deployed 09:05. Correlated; cause not shown.
Actions      09:27 events exported, retention extended. 09:29 rollback to b811.
Preserved    Restricted incident folder (export + query text + deploy record).
Not checked  Other routes, data before 09:00, what a_907 did elsewhere.
SLO impact   None.
Contact      On-call engineer; next update 10:00.
```

**Step 7. Stop investigating the actor.** Whether `a_907` is a criminal, a curious customer or a broken script is not yours to decide. Stay available to run telemetry queries that the responders ask for.

#### Representational: two independent questions

|  | **No sign of anything unpermitted** | **Escalation signal present** |
| --- | --- | --- |
| **Users not being hurt** | Normal operation | Hand off, even though no SLO alert fired |
| **Users being hurt** | Reliability incident: your normal response | Both: mitigate **and** hand off, coordinated by the incident commander |

(svg-free structural view of the same rule)

```mermaid
flowchart TD
    O["Observation: alert, user report or query result"] --> R{"Are users being hurt?"}
    O --> E{"Cited evidence of access, change, execution<br/>or data movement that is not permitted<br/>or not accounted for?"}
    R -->|yes| M["Reliability response: mitigate"]
    R -->|no| W["No reliability action needed"]
    E -->|no| N["Continue reliability work<br/>Ask again when new evidence arrives"]
    E -->|yes| H["Notify security responders"]
    H --> P["Preserve evidence"]
    P --> K["Send handoff packet"]
    K --> S4["Hardening: access, secrets, containment<br/>SecEng 04"]
    K --> S5["Attacker timeline<br/>SecEng 05"]
    M -. "before destroying anything, check for signals" .-> E
```

#### Abstract: the invariant

1. **Trigger on the kind of evidence, not the size of the damage.**
2. **Reliability impact and security concern are separate questions.** One event can be both.
3. **Preserve before you destroy**, unless waiting would let serious harm continue.
4. **Report observations, not stories.**
5. **Hand off the security question while keeping responsibility for the service.**

You do not need proof to raise a signal. You need a cited observation. You report the concern; security responders decide whether it is a security incident.

### First-Principles Mechanism & Misconceptions

#### Why volume cannot tell you the cause

Request rate, errors and latency measure **effects**. Retries, synchronised clients, a sale announcement, a batch job and a deliberate flood can all raise them. To separate these you need fields describing the requests themselves.

Suppose the 2,000 arrivals per second in the Entry Prediction contain only about 410 distinct request IDs, and your own client reuses the ID when it retries:

$$
\frac{2000}{410} \approx 4.9 \text{ arrivals per original request}
$$

That points to load amplification by your own client. The sustaining loop is failure → retry → more load → more failure, and the brake is a retry budget, backoff with jitter, or load shedding.

#### Why some signals are different

An escalation signal concerns **permission or accountability**:

| Signal kind | Example | Ordinary look-alike | Check that separates them |
| --- | --- | --- | --- |
| Access that should have been refused | Customer reads another customer's order | Support staff doing their job | Caller's role and the access rule |
| Change nobody can account for | A database is made publicly readable | Automated reconciliation or an emergency fix | Change history and the named owner |
| Identity used unexpectedly | A service account (an identity used by a program) calls from an unknown network | A newly moved job | Deploy and job records |
| Code that was not shipped | A process absent from the build's list of contents | A monitoring helper added by the platform | Platform configuration |
| Data sent somewhere unexpected | Large transfer to an address in no configuration | A new export or backup destination | Declared configuration and owner |
| Records deliberately switched off | Logging of administrator actions is disabled, with no change record | Collector backlog or lost trace context | Who changed what, and pipeline health |

A direct claim, such as an extortion message or an outside report of exposed data, also goes to security immediately.

#### Misconception 1: "Any sudden traffic spike is an attack"

- **Predict:** A 5× spike appears. What caused it?
- **Refute:** You cannot tell. In **ch01.it03, Trace 2**, synchronised clients formed a thundering herd with no intruder. A small change in traffic can also hide a serious problem, as the green order-service dashboard did.
- **Repair:** Apply the brake that protects the service, then examine sources, identities, routes and timing. Hand off if the pattern includes something not permitted or not explained.

**Boundary:** a deliberate flood meant to make a service unavailable *is* a security matter, and it can resemble a herd. If your releases, clients, scheduled work and cache behaviour do not explain the traffic, involve security while you shed load. The handoff does not require you to prove intent.

#### Misconception 2: "An SRE should reconstruct the attacker's behaviour alone"

- **Predict:** You have the logs. Should you trace everything the account did before telling anyone?
- **Refute:** Doing so fails for three reasons. It delays people who can contain the harm. Your exploration (logging in, running commands, restarting things) can alter or destroy information. Your telemetry was built for reliability, so sampled or missing events can make activity look as if it never happened.
- **Repair:** Notify early, preserve, hand over what you observed, and answer follow-up queries.

#### Why your own mitigations can erase evidence

A Site Reliability Engineer (SRE) normally wants to replace a bad instance quickly. That removes information too. Collect or protect the shortest-lived information first; [RFC 3227](https://www.rfc-editor.org/rfc/rfc3227) calls this the **order of volatility**.

| Threat to evidence | What can be lost | Preservation move |
| --- | --- | --- |
| Restart or liveness kill | Process memory, running processes | Keep the instance if safe; let responders direct any memory capture |
| Rolling replacement or rollback | Files on the old instance | Keep one affected instance outside the rollout; copy its logs |
| Autoscaler or reconciliation loop | The whole suspect instance | Exclude it from automated replacement |
| Retention expiry | Older logs, traces and events | Export and extend retention |
| Sampling or pipeline backlog | Events never stored | Record the sampling rate and known gaps |

A **readiness** failure can stop incoming traffic without restarting an instance. It does **not** stop that instance from making outgoing connections. Network containment is a security action to coordinate urgently.

Keep preserved data restricted. Do not paste customer data or secrets into a chat channel, and do not edit the original records. Note who collected each item, when, and how. Preserving evidence does not mean starting to log everything.

#### Faded Example: an out-of-memory loop with something extra

At 16:40 a burn-rate page fires for checkout. All four pricing instances run build `b440`, deployed at 16:25, and have rising memory and repeated out-of-memory kills. Instance `pr-3` also has a process that is absent from the build's contents list, with an outgoing connection to an address in no configuration.

At peak, traffic is 600 requests per second. Each healthy instance can handle 250. Rolling back to `b439` is known to be safe.

> [!question] Faded step 1: classify  
> Which quadrant applies? Does the unfamiliar process explain the memory failures?

> [!check]- Answer & Why  
> **Users are hurt and there is an escalation signal**, so do both.
>
> The process does not explain the loop on this evidence: `pr-1`, `pr-2` and `pr-4` fail without it. The deploy is the better hypothesis for the memory problem. Treat the process as a separate question and do not merge the two into one story.

> [!question] Faded step 2: act  
> What do you do with `pr-3` and the other three instances? Check capacity.

> [!check]- Answer & Why  
> Notify security at once. Remove `pr-3` from incoming traffic and exclude it from restart and replacement automation. Roll back the other three.
>
> $$
> 3 \times 250 = 750 > 600
> $$
>
> Three healthy instances can carry the peak, although the margin is only 150 requests per second and losing another would leave 500. While instances are still crash-looping, admission control may be needed until the three are stable.
>
> The outgoing connection remains open after traffic removal, so ask security to decide on network isolation now.

> [!question] Faded step 3: write the "Observed" and "Not known" lines

> [!check]- Answer & Why  
> **Observed:** "At 16:40, `pr-3` had a process not listed in build `b440`, connected outward to an address absent from configuration." Attach the process name, address, instance ID and source of the reading.
>
> **Not known:** who started it, when it began, what it sent, and whether other instances were affected earlier.
>
> Writing "attacker stealing payment data" would claim an actor, a purpose and a data type that you have not observed.

### Contrasting Cases

| Case | What you see | Handoff? | Deciding feature |
| --- | --- | --- | --- |
| **Retry storm** | Traffic 5×; repeated request IDs after a dependency times out | No | Your clients and failure loop explain it |
| **Sign-in probing** | Traffic only 8% higher; a few sources try thousands of accounts, and some sign-ins succeed | Yes | Pattern suggests use of accounts by someone other than their owners |
| **Bad canary** | New version has 12× the error ratio of the concurrent baseline | No; abort and roll back | Fault follows a recorded change |
| **Unaccounted permission change** | SLO green; a data store becomes publicly readable with no change record | Yes | Access rule changed and nobody accounts for it |
| **Non-example: missing payment span** | Trace has a gap after a queue; context is not copied into message metadata | No | A verified instrumentation fault explains the gap |

The retry storm and sign-in probing show why size misleads. The missing span shows why "something is absent" is not enough. It would become a security concern if evidence showed that someone disabled required records without authorisation.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can an SLO alert miss a security incident? Which two questions should you ask separately?

> [!check]- Answer & Why  
> An SLO indicator counts only the behaviour it was written to measure. An unauthorised read that returns quickly and successfully is a good event.
>
> Ask: **are users being hurt?** and **is there cited evidence of something not permitted or not accounted for?** One answer does not determine the other.

> [!question] 2. Discrimination  
> Which of these warrant a handoff?  
> (a) A cache expires and database traffic jumps 10×.  
> (b) An administrator role is granted to a service account, and neither the owner nor the change history accounts for it.  
> (c) One service enters an out-of-memory loop just after a deploy.

> [!check]- Answer & Why  
> **(b)** warrants one on the facts given: permission changed without accountability, even if no SLO is failing.
>
> (a) fits a stampede and (c) fits a faulty deploy. Both need reliability work. Either would need a second look if new evidence showed unpermitted access or action.

> [!question] 3. Novel transfer  
> A records service is meeting its SLOs. Between 02:00 and 02:20, one service account downloaded 40 times its usual number of documents. Its logs expire after 24 hours, and it is now 09:00. What do you do, in order, and what could change your conclusion?

> [!check]- Answer & Why
>
> 1. Export the raw events and extend retention, since they expire within hours of now.
> 2. Check declared jobs, change history and the account's owner for an approved backup or migration, including its expected destination.
> 3. If nothing accounts for it, notify security with counts, times, account, query, sampling rate and gaps. If downloads are still continuing, notify them immediately and do not wait for the owner check.
>
> An approved job matching the account, time, volume **and destination** would explain the activity. A job that accounts for the volume but not the destination would not. The export comes first here because the check is cheap and the deadline is real.

> [!question] 4. Spiral link  
> A checkout request crosses the gateway, checkout, inventory and payment services. A burst shaped like the Trace 2 thundering herd arrives. What would turn it into a handoff, and what can traces contribute without overstating the case?

> [!check]- Answer & Why  
> The burst's shape would not. A cited observation would, such as successful calls under an identity that should lack access, an unaccounted change, or traffic your own clients and expiry behaviour cannot explain.
>
> Traces can show which instrumented services a sampled request reached, with timing and status. They cannot prove that unrecorded requests or actions did not occur. State the sampling rule and any missing spans.

### Retention Anchors

**Primitives**

- **Escalation signal:** cited evidence concerning permission or accountability.
- **Evidence preservation:** protect short-lived information, keep originals unchanged, restrict access, record collection.
- **Handoff boundary:** you restore service, preserve and report; security work covers hardening, containment decisions and attacker reconstruction.

**Causal edges**

- Many causes → the same traffic graph, so volume does not identify intent.
- Successful unauthorised action → good SLO event, so a green dashboard does not mean safe.
- Restart, replacement, expiry or sampling → missing information.
- Early handoff with facts and limits → responders can act without inheriting your guesses.

**Refuted misconceptions**

- A spike is not by itself an attack.
- An SRE does not have to solve the attacker story before asking for help.
- Handing off does not mean abandoning the service.
- No record found does not mean nothing happened.
