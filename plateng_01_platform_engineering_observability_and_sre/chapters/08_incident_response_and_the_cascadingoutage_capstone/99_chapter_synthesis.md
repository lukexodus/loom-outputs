## Chapter 8 Synthesis: Incident Response and the Cascading-Outage Capstone

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Symptom: a user-facing SLO is burning"] --> R["Run the incident: commander, operations, communications, live log"]
    R --> D["Search: symptom, service, version, resource, mechanism"]
    C["Change events: suspects to test"] --> D

    subgraph LOOP["Possible sustaining loop"]
        O["Overload"] --> TO["Timeouts or failed fills"]
        TO --> RT["Retries or repeated misses"]
        RT --> O
    end

    TR["Trigger"] --> O
    D -->|"tests for"| LOOP

    D --> Q{"Evidence about permission or accountability?"}
    Q -->|"yes"| X["Preserve evidence and hand off to security"]
    X -->|"keep restoring service, coordinated"| M
    Q -->|"no"| M["Safe mitigation, expected result written first"]

    M --> V{"Recovered at normal traffic with temporary protections removed?"}
    V -->|"no"| D
    V -->|"yes"| P["Blameless postmortem"]
    P --> F["Contributing factors, each cited"]
    F --> A["Verifiable action items"]
    A --> G["Golden-path template and existing services"]
```

The diagram reads as a sequence, but during an incident you may mitigate before the search is finished, provided the action is safe enough.

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | If you confuse them |
| --- | --- | --- |
| **Mitigation** vs **resolution** | Mitigation reduces harm now. Resolution needs verified recovery and temporary changes removed. | You close the incident while a temporary limit is still rejecting users. |
| **Trigger** vs **sustaining loop** | Remove the trigger, or wait for it to end. A loop keeps itself abnormal. | You roll back, see no recovery, and wrongly clear the change. |
| **Sustaining loop** vs **leftover damage** | A loop keeps generating new harm. Leftover damage, such as a backlog, can persist without any cycle feeding it. | You brake a loop that does not exist, or wait for one to drain by itself. |
| **Cause** vs **dead-end effect** | A cause has a path to the symptom. A dead-end effect only has a path from it. | You fix a side effect while users keep failing. |
| **Rollback** vs **braking the loop** | Roll back when it is safe and removes what drives the load. Brake (limit retries, shed load) when failure continues on its own. | Rollback breaks on new data, or leaves the loop running. |
| **Metrics** vs **traces** vs **events** | How much and how often; where the time goes; which requests and why. | You guess the location from a total, or the scale from one example. |
| **Reliability fault** vs **security escalation** | Escalate on cited evidence about permission or accountability, not on traffic volume. | You call every spike an attack, or miss successful unauthorised access on a green dashboard. |
| **Contributing factor** vs **action item** | A factor is a condition. An action item has a change, owner, due date, check and pass condition. | The postmortem describes the problem and changes nothing. |

### Interleaved Practice Set

> [!question] 1. Two versions, one bad number  
> Checkout's SLO is 99.5% good requests (successful and under 1 s). Before 13:52, the bad ratio was 0.2%.
>
> 
>
```plaintext
13:52  deploy v42 to 25% of instances (traffic is spread evenly)
13:58  bad ratio climbs
14:00  bad ratio: all 10%, v41 2%, v42 34%
14:00  trace, v42: checkout -> pricing x4, each times out at 300 ms
14:00  trace, v41: checkout -> pricing x1
```
>
> Release notes show no schema or message changes. v41 is still running.  
> (a) What is the overall burn rate? (b) What do you offer the commander, and what do you write before acting? (c) Why does v41's 2% matter?

> [!check]- Answer & Why  
> **(a)** 0.10 ÷ 0.005 = **20**.
>
> **(b)** Offer a rollback of v42 now. It fits the current evidence, it is reversible, and its effect is observable. Write the expected result first, for example: "v42 traffic returns to v41, pricing request rate drops to its pre-13:52 level, and bad ratio heads back to about 0.2%." Watch for at least the 6 minutes the failure took to appear.
>
> **(c)** v41 is ten times worse than its baseline, so the harm has spread beyond v42. One testable explanation is that v42's repeated calls overload the shared pricing service. If rollback removes v42 but pricing stays overloaded, look for a loop, such as retries elsewhere that now sustain it.
>
> **Still open:** why pricing is slow for v42 in the first place.

> [!question] 2. Fast responses, wrong reader  
> An export API's latency SLO is burning. One API key is sending 40 times its normal volume. The requests return `200` and read records belonging to tenants that this account has never been authorised to see. Detailed logs expire after 1 hour. A teammate says, "Restart the pods, that usually clears it."  
> What do you do, and what do you avoid claiming?

> [!check]- Answer & Why
>
> 1. **Preserve first, quickly.** Copy the relevant logs and traces before they expire, keep the originals unchanged, restrict access and record what you collected.
> 2. **Hand off now.** Report the key, time range, request volume, the cross-tenant reads, what you have not checked, and the 1-hour expiry.
> 3. **Hold the restart.** It can destroy short-lived information, and nothing shown so far says it would help.
> 4. **Coordinate the mitigation.** A per-client rate limit may protect latency. Tell security before applying it. Decisions such as revoking the key are containment and belong to them.
>
> **Do not claim** "we are under attack", "the key was stolen" or "only these records were read". The evidence shows unauthorised reads through this key. It does not show who used it or why. The successful responses may even count as **good** SLO events.

> [!question] 3. The banner did it?  
> Search latency jumps at 09:02.
>
> 
>
```plaintext
08:58  nightly report job starts (borrows from search's connection pool)
09:00  recommendation banner config changes
09:02  search p99: 200 ms -> 1.9 s; search CPU 25%
09:05  trace: search 1.8 s total; 1.7 s gap, then index query 80 ms
09:06  event: waited 1.7 s for connection; pool 20/20 in use
09:08  banner config rolled back
09:15  no change
```
>
> Which suspect do you test next, and what result would prove you wrong?

> [!check]- Answer & Why  
> **Test the report job.** It passes order (started before onset), exposure (uses the same pool) and path (holding connections makes searches wait). The trace gap and the pool event name what was being waited on. Low CPU rules out little beyond CPU exhaustion.
>
> If the job can be paused safely, predict: "Its connections are returned, pool wait falls, and p99 heads back toward 200 ms."
>
> **What would disprove it:** the job holds only one or two of the 20 connections, or its connections are returned and the pool stays full. Then find who else holds them.
>
> The banner is **weakened** because it has no shown path and rollback changed nothing. The rollback result alone would not clear it, since a trigger can start a loop that outlives it.

> [!question] 4. The cache that would not refill  
> A service takes 2,000 requests/s. Normally 95% are cache hits, and the database can handle 500 queries/s. A planned restart empties the cache. The restart finishes, but database timeouts continue and the hit ratio stays near 5%.  
> (a) Why does it not recover? (b) What is the brake? (c) Improve this action item: "Engineers should be more careful when restarting the cache."

> [!check]- Answer & Why  
> **(a)** Normal database load is 5% of 2,000, or 100 queries/s. With an empty cache it approaches 2,000, four times capacity. Queries time out, fills fail, the cache stays empty and the misses continue. The restart was the trigger; the failed fills sustain the outage.
>
> **(b)** Limit database queries to below capacity, for example 400/s, and reject or degrade the excess. Successful fills warm the cache. Raise the limit in steps, then confirm recovery at normal traffic with the limit no longer restricting anything.
>
> **(c)** One verifiable version:
>
> - **Change:** cap concurrent cache-miss queries and stop duplicate fills for the same key.
> - **Owner:** a named person on the service team.
> - **Due:** 2027-01-22.
> - **Check:** in a test environment at 2,000 requests/s, empty the cache.
> - **Pass:** database load stays at or below 500 queries/s and the service returns to its SLO within 10 minutes.
>
> Run the check **without** the fix first. If it already passes, it does not show that the fix works. If the safeguard goes into the golden-path template, check which existing services still need it added.

### Novel Transfer Challenge

> [!question] The thumbnails that never arrive  
> This is a queue, not a request-and-response service. **SLO:** 99% of uploads have thumbnails within 60 s.
>
> 20 workers each process one job at a time. If a worker does not acknowledge a job within **30 s**, the queue gives the job to another worker, and a late acknowledgement is rejected. The first worker is not stopped early.
>
> Uploads arrive at 4/s. 98% are normal and 2% are large.
>
| Job time | Before (v8) | After (v9 adds an XL thumbnail) |
| --- | --- | --- |
| Normal | 3 s | 4 s |
| Large | 12 s | 36 s |
>
> 
>
```plaintext
10:00  v9 workers and upload service deployed
10:10  worker dashboard: completed-job success 99.9%, median 4 s
10:10  user-side count: 600 of 2,400 judgeable uploads met 60 s
10:10  queue backlog: 3,000 jobs, growing
10:10  release note: v8 workers reject jobs that list an XL size
```
>
> A feature flag can turn off XL generation. Workers read it at the start of each job.
>
> 1. What is the burn rate, and why does the worker dashboard look healthy?
> 2. Explain the mechanism. Use worker counts.
> 3. Choose among rolling back to v8, raising the 30 s limit to 90 s, and turning off the XL flag.
> 4. When is the incident resolved?

> [!check]- Answer & Why  
> **1. Burn rate.** The bad ratio is 1,800 ÷ 2,400 = 75%, so burn is 0.75 ÷ 0.01 = **75**. The dashboard counts only **completed** jobs. Large v9 jobs never complete successfully, so they are missing from it.
>
> **2. Mechanism.** Normal load before v9 is (3.92 × 3) + (0.08 × 12) ≈ **12.7 busy workers**. Under v9, even without redelivery, it is (3.92 × 4) + (0.08 × 36) ≈ **18.6**. A large job now exceeds 30 s, so its acknowledgement is rejected and it comes back again and again. A new 36 s attempt every 30 s occupies about 1.2 workers per stuck job. With only 1.4 spare, very few stuck jobs exhaust the pool.
>
> - **Trigger:** the v9 deploy.
> - **Loop:** timeout, redelivery, less capacity, growing backlog. The redelivery alone keeps each large job cycling.
> - **Test:** delivery logs should show the same large job IDs repeating about every 30 s.
>
> **3. Turn off the XL flag.**
>
> - **Rollback is unsafe now.** The backlog can contain jobs listing XL, which v8 rejects.
> - **Raising the limit to 90 s** stops redelivery of 36 s jobs, but leaves about 18.6 workers busy. Capacity is about 4.3 jobs/s against 4 arriving, so the 3,000 backlog would take about **2.7 hours** to drain. This assumes the job mix stays the same.
> - **Flag off** restores the old job times, assuming XL is the only source of the extra time. Capacity is about 6.3 jobs/s, so the backlog drains in about **22 minutes**.
>
> Expected result to log: "Large jobs finish in about 12 s, repeat deliveries stop, and the backlog falls by about 2 jobs/s." Communications should say that XL thumbnails are temporarily unavailable.
>
> **4. Resolution.** Fewer errors or a shrinking queue is not enough. The flag is a temporary protection, so it stays in the log. Resolve after a fix lets XL run at normal traffic with the flag back on, with no repeated redelivery and the SLO met. An action item should recreate 2% large uploads with XL enabled, fail on current v9, and pass with the fix. Its SLI must count **every upload**, including unfinished ones.
