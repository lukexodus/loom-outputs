## Chapter 1 Synthesis: Failure Traces First: Watching Distributed Services Break

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Candidate trigger: slowdown, expiry, recovery, heavy work, deployment"]

    T --> W["Callers wait along the call chain"]
    W --> TO["Timeout: caller gives up"]
    TO --> U["Outcome unknown to caller"]
    TO --> R["Retries add attempts"]
    R --> Q["Longer line for the same capacity"]
    Q --> TO

    T --> M["Entry expires, or many clients return together"]
    M --> D["Duplicate work hits the backend"]
    D --> Q

    T --> I["Work arrives faster than it finishes"]
    I --> G["Held work grows, memory grows"]
    G --> K["OOM kill and restart"]
    K --> I

    T --> C["New version on a small share of traffic"]
    C --> H["Failing subset hidden in the overall rate"]

    Q --> S["Symptom: users get slow or failed requests"]
    K --> S
    H --> S
    U --> S

    S --> E["Evidence: logs and spans, including gaps and silences"]
    E --> TL["Merged, tagged timeline"]
    TL --> HY["Mechanism hypothesis plus disconfirming observation"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Timeout** vs **error response** | The caller stopped waiting | A reply arrived and reported failure | Assuming a timed-out action did not happen |
| **Request** vs **attempt** | Counting the work wanted | Counting each send | Reading retries as growth in user demand |
| **Retry storm** vs **stampede** | Failures or timeouts cause more sends | An expiry or recovery lines up many callers | Limiting retries while every miss still queries the database |
| **Trigger** vs **amplifier** | It started the harm | It makes the harm grow or continue | Removing the trigger and expecting recovery |
| **OOM loop** vs **memory leak** | Held work or traffic fills memory and may return after restart | Evidence shows memory is retained after its work is done | Hunting a leak when intake needs a cap |
| **Overall error rate** vs **per-version rate** | Judging total user impact | Judging whether the new version is worse | A small canary's failures disappear into the average |
| **Unaccounted gap** vs **silent failure** | Time has no detailed explanation | A job was not done properly and no error reported it | Treating "all spans ok" as proof of a correct result |
| **Readiness** vs **liveness** | Deciding whether an instance should receive traffic | Deciding whether an instance should be restarted | Restarting busy instances and losing capacity |
| **Reliability fault** vs **security incident** | Legitimate users are failed | Rules of access or use are violated | Assuming that securing a system makes it reliable |

One event can be both a reliability fault and a security incident.

### Interleaved Practice Set

> [!question] Problem 1: The error that may have charged a card  
> Each service stamps lines with its own clock.
>
> 
>
```plaintext
12:00:00.000 gateway  req=r7 sent checkout attempt=1 timeout=2000ms
12:00:00.010 checkout req=r7 start
12:00:00.130 checkout req=r7 sent payment timeout=3000ms
12:00:01.730 payment  req=r7 start
12:00:02.000 gateway  req=r7 timeout, returning error
12:00:02.030 payment  req=r7 charge ok duration=300ms
12:00:02.040 checkout req=r7 payment ok duration=1910ms
```
>
> 1. How much of checkout's payment call is outside payment's timer?
> 2. Why did the user get an error although the inner call met its limit?
> 3. Should the gateway retry?

> [!check]- Answer & Why
>
> 1. $1910 - 300 = 1610$ ms. It could include network travel, connection setup, or waiting before payment's timer started. The lines do not say which. The next step is to log arrival at payment before any wait.
> 2. The gateway's 2000 ms limit is shorter than the time the inner work took. Checkout's 3000 ms limit for payment allows work to continue after the gateway has given up.
> 3. Not blindly. The charge succeeded, but the gateway could not know that. A second attempt could charge twice unless payment can recognize it as the same request.
>
> The two durations are safer to compare than start times taken from two different clocks.

> [!question] Problem 2: The slowdown is over, the failures are not  
> Payment can finish 100 attempts per second. Users want 40 requests per second. Gateway and checkout each allow up to 3 total attempts. A slowdown ended at 12:05.
>
| One-second window | First attempts | All attempts reaching payment |
| --- | --- | --- |
| Before the slowdown | 40 | 42 |
| At 12:07 | 40 | 312 |
>
> 1. Compare amplification in the two windows.
> 2. What is the worst case per request, and why is payment still failing?
> 3. Is it enough to remove retries at one layer and keep 3 attempts at the other?

> [!check]- Answer & Why
>
> 1. Before: $42/40 = 1.05$. At 12:07: $312/40 = 7.8$.
> 2. Limits multiply: $3 \times 3 = 9$ attempts per request. The observed 312 per second is far above 100, so the line and timeouts keep producing retries. Abandoned work that is not cancelled also consumes capacity.
> 3. Not necessarily. The worst case becomes $40 \times 3 = 120$ per second, still above 100. A cap of 2 total attempts at one layer gives at most 80, leaving room for the line to shrink. Draining an existing line still takes time.

> [!question] Problem 3: One expiry, then restarts  
> A price entry is requested 200 times per second. Refilling it normally takes 0.5 s. Web instances hold each waiting request in memory.
>
> 
>
```plaintext
09:00:00 cache    key=prices expired
09:00:01 db       queries_waiting=180
09:00:03 web-2    held_requests=550 memory=92%
09:00:04 platform web-2 OOMKilled
```
>
> 1. Estimate the duplicate queries for a normal refill.
> 2. Name the candidate trigger, mechanism, symptom and amplifier.
> 3. Would a higher memory limit fix it?
> 4. What observation would count against your explanation?

> [!check]- Answer & Why
>
> 1. $R \times W = 200 \times 0.5 = 100$. If duplicate queries slow the refill, $W$ grows and so does the count.
> 2. The candidate trigger is the expiry. The mechanism is a stampede. The visible symptoms are waiting requests and a killed instance. The likely amplifiers are a slower refill and lost capacity after the kill, which pushes more traffic onto the other instances.
> 3. Probably not. It may delay the kill, but it leaves the duplicate queries in place. Share one refill and cap held requests.
> 4. Memory or database waiting that was already climbing before 09:00:00 would show that the expiry did not start it.
>
> An OOM kill here is not evidence of a leak.

> [!question] Problem 4: The quiet release  
> A canary receives 5% of traffic. The alert fires above a 2% overall error rate. Readiness only calls `/health`.
>
| Version, same 10 minutes | Requests | Errors |
| --- | --- | --- |
| Old | 9,500 | 47 |
| New | 500 | 100 |
>
> Some new-version replies also say `ok` but omit a coupon discount. The next release step deletes a database column the old version reads. Do you continue?

> [!check]- Answer & Why  
> No. Stop the rollout, roll back and do not run the delete.
>
> - The old version's error rate is $47/9500 \approx 0.49\%$. The new one is $100/500 = 20\%$.
> - The overall rate is $147/10000 = 1.47\%$, so the alert stays quiet.
> - Readiness does not exercise the coupon path.
> - Missing discounts are silent failures and may not be among the 100 errors. Check the results, not only the error count.
> - Deleting the column would break the old version and make rollback unsafe.

### Novel Transfer Challenge

> [!question] The parcel lockers that could not come back  
> Apartment parcel lockers save door events while offline. They upload them as a batch, retry after 10 seconds without an acknowledgment, and resend any unacknowledged batch. One server instance reads every incoming batch into memory with no cap. The platform restarts it when it is killed.
>
> 
>
```plaintext
02:10:00 network   locker link down
02:25:00 deploy    server log format changed
02:40:00 network   locker link restored
02:40:01 server    connected_lockers=2900
02:40:03 server    uploads_held=1200 memory=1.1GB limit=2GB
02:40:10 locker-17 upload batch=b17 attempt=1
02:40:20 locker-17 timeout; upload batch=b17 attempt=2
02:40:21 server    uploads_held=2500 memory=2.0GB
02:40:22 platform  server OOMKilled, restarting
02:40:40 server    ready
02:40:41 server    connected_lockers=2900
```
>
> From 02:40 to 02:45 there were 10,150 upload attempts for 2,900 distinct batches.
>
> 1. Explain the failure and mark what is shown and what is inferred.
> 2. Is the 02:25 deployment the cause?
> 3. Propose changes on the locker side and the server side.
> 4. A batch was saved just before a kill, but its acknowledgment was never sent. What happens?

> [!check]- Answer & Why  
> **1. Mechanism**
>
> - **Trigger (inferred):** the link returning lined up the lockers, which had 30 minutes of saved events.
> - **Mechanism:** intake outran completion, held uploads filled memory, and the server was killed. The growth and the kill are shown. That intake outran completion is inferred from the growth.
> - **Symptom:** uploads time out and the server becomes unavailable.
> - **Amplifiers:** retries and resends. Amplification is $10150/2900 = 3.5$ attempts per batch.
> - **Loop:** all 2,900 lockers reconnect after the restart (shown). That they refill memory and cause another kill is a prediction until more lines show it.
>
> **2. The deployment**
>
> It is a candidate because it came before the harm, but no line shown links it to memory growth. To test it, compare memory use per held upload before and after the change, or replay the same load on both server versions. It could also have changed what your log search matches.
>
> **3. Changes**
>
> - Lockers: spread reconnections over time, wait longer between retries and limit how fast retries are sent.
> - Server: cap the batches held in memory and tell the other lockers to try later. The backlog then stays in the lockers.
> - Restarting alone does not help, because the unacknowledged batches still exist.
> - Do not delete unsent events to reduce load. They are records of real door activity.
>
> **4. The saved batch**
>
> The locker does not know it was saved, so it sends it again. Unless the server recognizes the batch ID, events may be recorded twice.
>
> **Disconfirming observation:** if memory reaches the limit while few uploads are held, or climbs the same way with no locker traffic, the intake explanation is wrong or incomplete.

**Next Steps**

- For any trace from this chapter, write four lines: trigger, mechanism, symptom and amplifier. Mark unknowns as unknown.
- Before moving on, reword one log message in your matching script and see which count silently drops. The next unit starts from that weakness.
