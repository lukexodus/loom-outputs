## Trace 1: The Retry Storm

### Advance Organizer

In *One Checkout Request, Many Places to Fail* (ch01.it01), you saw that one checkout depends on a chain of service calls, and each call can be slow, time out or return an error. In *Message-Queue Buffering and Backpressure* (ch00.it03), you saw that a waiting line grows whenever work arrives faster than it is served.

This trace joins those two ideas. What the **caller** does after a timeout changes how fast work arrives at the service it calls.

| New idea | Plain meaning |
| --- | --- |
| **Client retry** | The caller sends the same call again after a timeout or error. |
| **Load amplification** | One piece of wanted work turns into several pieces of sent work. |
| **Self-feeding failure loop** | Failure creates extra work, and the extra work creates more failure. |

Here, **client** means whichever side sends the call. A service can be a client: checkout is a client of payment.

This is a **reliability fault**, not a security incident. The flood of traffic comes from our own service following its own rules.

### The Scenario

- Checkout calls payment. New checkouts arrive at **2 per second**.
- Payment normally finishes **3 calls per second**, one at a time, in arrival order.
- Checkout waits **1 second** for a reply (the timeout).
- After a timeout, checkout immediately tries again, up to **3 attempts in total** (1 original and 2 retries).
- A timeout does **not** remove the old call from payment's line. Payment does not know that checkout stopped listening.
- From 0.0 s to 4.0 s, payment slows to **1 call per second**. Then it returns to 3 per second.

> [!question] Entry Prediction  
> At second 10, payment has been back at full speed for 6 seconds. What do you expect?
>
> - **A.** The line has cleared and checkouts succeed.
> - **B.** The line is shrinking and a few checkouts still fail.
> - **C.** Checkouts are still failing and the line is longer than it was at second 4.
>
> Commit to one, and write down your reason.

> [!check]- Answer & Why  
> **C.** Payment can finish 3 calls per second, but during the storm checkout sends 6 per second. The slowdown started the problem. The retries keep it going after the slowdown has ended.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Read the raw log

A **request** is one checkout that wants to be paid for. An **attempt** is one send to payment on behalf of that request. Each request has a letter.

This is checkout's own log. The line marked `-----` is our note, not part of the log.

```text
time(s)  request  event
0.0      A        try 1 sent
0.5      B        try 1 sent
1.0      A        reply OK
1.0      C        try 1 sent
1.5      B        try 1 TIMEOUT
1.5      B        try 2 sent
1.5      D        try 1 sent
2.0      C        try 1 TIMEOUT
2.0      C        try 2 sent
2.0      E        try 1 sent
2.5      B        try 2 TIMEOUT
2.5      B        try 3 sent
2.5      D        try 1 TIMEOUT
2.5      D        try 2 sent
2.5      F        try 1 sent
3.0      C        try 2 TIMEOUT
3.0      C        try 3 sent
3.0      E        try 1 TIMEOUT
3.0      E        try 2 sent
3.0      G        try 1 sent
3.5      B        try 3 TIMEOUT, gave up
3.5      D        try 2 TIMEOUT
3.5      D        try 3 sent
3.5      F        try 1 TIMEOUT
3.5      F        try 2 sent
3.5      H        try 1 sent
----- payment back to full speed at 4.0 -----
4.0      C        try 3 TIMEOUT, gave up
4.0      E        try 2 TIMEOUT
4.0      E        try 3 sent
4.0      G        try 1 TIMEOUT
4.0      G        try 2 sent
4.0      I        try 1 sent
4.5      D        try 3 TIMEOUT, gave up
4.5      F        try 2 TIMEOUT
4.5      F        try 3 sent
4.5      H        try 1 TIMEOUT
4.5      H        try 2 sent
4.5      J        try 1 sent
```

#### Step 2: Worked example, counting line by line

**Move 1: follow one request.** Find every line for B. It was sent at 0.5, 1.5 and 2.5, then abandoned at 3.5. One customer need produced **3 sends**.

*Why this matters:* customers did not become more numerous. Checkout multiplied the work.

```mermaid
sequenceDiagram
    participant C as Checkout
    participant P as Payment
    C->>P: B try 1 (0.5 s)
    Note over C: 1.5 s, timeout
    C->>P: B try 2 (1.5 s)
    P-->>C: try 1 done at 2.0 s, ignored
    Note over C: 2.5 s, timeout
    C->>P: B try 3 (2.5 s)
    Note over C: 3.5 s, gives up
    Note over P: Tries 2 and 3 are still in line
```

**Move 2: count only the `sent` lines in each one-second window.** A TIMEOUT line adds no work to payment. A `sent` line does.

**Move 3: compare the sends with what payment can finish.** The difference is added to the line.

| Window (s) | New | Try 2 | Try 3 | Total sends | Payment finishes | In line at end |
| --- | --- | --- | --- | --- | --- | --- |
| 0 to 1 | 2 | 0 | 0 | 2 | 1 | 1 |
| 1 to 2 | 2 | 1 | 0 | 3 | 1 | 3 |
| 2 to 3 | 2 | 2 | 1 | 5 | 1 | 7 |
| 3 to 4 | 2 | 2 | 2 | 6 | 1 | 12 |
| 4 to 5 | 2 | 2 | 2 | 6 | **3** | 15 |
| 5 to 6 | 2 | 2 | 2 | 6 | **3** | 18 |

"In line" includes the call that payment is working on. The last row continues the same pattern past the end of the log.

**Move 4: check whether a new call can succeed after the slowdown.** At 4.0 s, about 12 calls are ahead of a new one. At 3 per second, that is about 4 seconds of waiting. The timeout is 1 second, so it will fail.

**Move 5: state the prediction.** Sends stay at 6 per second and payment finishes 3 per second. The line grows by **3 every second**. Payment is busy the whole time, mostly on calls that nobody is waiting for.

The picture below shows the same structure as a ticket counter. Each customer who gets impatient takes a new ticket, but the old ticket stays in the pile. The clerk is payment, a ticket is an attempt, and the customer is checkout. The analogy breaks in one place: a human clerk would notice that nobody answers an old ticket and skip it quickly, while payment here does the full work for it.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A clerk processes a long row of tickets. Many are faded because nobody is waiting for them, and customers keep adding new tickets at the far end.](Attachments/ch01_it02_v1.jpg)
*Giving up on a ticket does not remove it from the line.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

#### Step 3: Faded example

Same rules (1 s timeout, 3 attempts, old calls stay in line), with new numbers:

- New requests: **4 per second**
- Payment at normal speed: **10 per second**
- A slowdown has just ended, leaving **30 calls** in line. All calls are timing out.

The first line is done for you: in the worst case, sends are $4 \times 3 = 12$ per second.

> [!question] Faded Step
>
> 1. How much does the line change each second?
> 2. How long will a new call wait right now?
> 3. Does the system heal on its own?
> 4. Repeat for a limit of **2 attempts**.

> [!check]- Answer & Why
>
> 1. $12 - 10 = +2$. The line grows by 2 every second.
> 2. $30 / 10 = 3$ seconds, which is longer than the 1 s timeout.
> 3. **No.** Waits only get longer, so calls keep timing out and sends stay at 12 per second.
> 4. Sends are $4 \times 2 = 8$ per second, so the line **shrinks** by 2 per second. After about 10 seconds it is near 10 calls, waits fall to about 1 s, and calls start succeeding. Retries then stop, sends drop to 4 per second, and the line drains faster.

#### Step 4: The abstract rule

Let:

- $\lambda$ = new requests per second (arrival rate of real work)
- $\mu$ = calls the service can finish per second (service rate)
- $N$ = maximum attempts per request, **including the first**
- $T$ = timeout
- $Q$ = calls in line

A call waits roughly $Q/\mu$. So calls time out when:

$$
\frac{Q}{\mu} > T
$$

When every call times out, sends reach:

$$
\text{sends per second} = N \times \lambda
$$

The failure can **hold itself in place** when the line is already past the timeout point and:

$$
N \times \lambda \ge \mu
$$

If $N\lambda > \mu$, the line grows. If they are equal, it stays stuck at its current length. This rule assumes immediate retries, no limit on the line, and abandoned calls still being worked on.

### First-Principles Mechanism & Misconceptions

#### Why the loop outlives its cause

```mermaid
flowchart TD
    S["Brief slowdown"] --> Q["Line at payment grows"]
    Q --> W["Wait passes the timeout"]
    W --> R["Checkout sends another attempt"]
    W --> X["Old attempt stays in line"]
    R --> Q
    X --> D["Capacity spent on unwanted work"]
    D --> Q
```

The slowdown is needed only to push the line past the timeout point. After that, the arrows from `W` back to `Q` no longer pass through the slowdown. Removing the original cause therefore does not remove the failure.

#### Measuring the amplification

**Amplification factor** is attempts sent divided by requests wanted. For B it is $3/1 = 3$. In the 3 to 4 s window it is $6/2 = 3$. Over a time window, "all sends ÷ first tries" is a good estimate when traffic is steady.

The factor depends on how often attempts fail. Suppose each attempt fails with the same fraction $f$, independently of the others. With 3 attempts, the average number of sends per request is:

$$
1 + f + f^2
$$

| Fraction of attempts failing | Average sends per request |
| --- | --- |
| 1% | 1.0101 |
| 10% | 1.11 |
| 50% | 1.75 |
| 100% | 3 |

Retries are cheap when the service is healthy and expensive exactly when it is struggling. During a real overload, failures are not independent, so treat this formula as an estimate for ordinary conditions.

#### Misconception: "Retries can only help, because they hide temporary errors"

> [!question] Predict  
> Payment is in the storm above. A teammate suggests raising the limit from 3 attempts to 5 "so more checkouts get through". What happens to the line?

> [!check]- Answer & Why  
> **Refute:** sends rise from $3 \times 2 = 6$ to $5 \times 2 = 10$ per second. Payment still finishes 3, so the line grows by 7 per second instead of 3. More checkouts do not get through, because each new attempt joins the back of an even longer line.
>
> **Repair:** a retry is extra load that you hope will pay off. It helps when the failure is rare or random and the service has spare capacity. It harms when the failure is caused by too much work.

The "helps" half is real. If 1% of attempts fail at random, 3 attempts cut the request failure rate to $0.01^3 = 0.0001\%$, for only about 1% more load.

Hiding errors also has a cost. If success is measured per request, the dashboard can look healthy while sends quietly rise. Count attempts as well as requests.

#### Boundaries and ways out

- **Pausing before each retry** delays the sends. If every attempt still fails, the long-run total is still $N$ per request.
- **Fewer attempts** lowers $N\lambda$. In the main scenario, 2 attempts still send $4 > 3$, so only turning retries off ($2 < 3$) lets the line drain.
- **Clearing the line** removes the backlog, but the line can rebuild if callers are still retrying faster than payment can finish.
- **Cancelling abandoned calls** stops the wasted work, if the service is built to do that. Retries still add arrivals.

### Contrasting Cases

|  | Case 1: Retry storm | Case 2: Stuck with one retry | Case 3: Same storm, more headroom |
| --- | --- | --- | --- |
| $\lambda$ (new/s) | 2 | 50 | 2 |
| $N$ | 3 | 2 | 3 |
| $\mu$ normal | 3 | 80 | 7 |
| Worst-case sends/s | 6 | 100 | 6 |
| After the slowdown, line already past timeout | Grows | Grows | Shrinks |
| Self-sustaining? | **Yes** | **Yes** | **No**, it heals, though slowly |

Case 2 shows that a single retry can be enough. Case 3 shows that the same retry rule is harmless to recovery when spare capacity exceeds the amplified load.

**Non-examples:**

| Situation | Why it is not a self-feeding loop |
| --- | --- |
| 1% of attempts fail at random and the retry succeeds | There are retries, but the extra load causes almost no new failures. |
| Payment **stays** at 1 per second and nobody retries | The line grows because the cause is still present. Restore the speed and it drains. |

With no retries in the main scenario, about 4 calls are waiting at 4.0 s. The line shrinks by 1 per second, and requests succeed again from about 6.0 s.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Payment is back to full speed. Explain in your own words why checkouts keep failing.

> [!check]- Answer & Why  
> The line is already so long that every new call waits past the timeout. Each timeout creates another send, and the abandoned call still uses payment's capacity. Sends are at least as high as the service rate, so the line cannot shrink, and calls keep timing out.

> [!question] 2. Discrimination  
> Both services have a growing line.
>
> - **X:** New requests are 40/s. The service can finish 30/s, down from its usual 100/s. Sends are 40/s.
> - **Y:** New requests are 40/s. The service is finishing 100/s, its usual rate. Sends are 120/s.
>
> Which one is feeding itself?

> [!check]- Answer & Why  
> **Y.** It is at normal speed, yet sends are three times the number of new requests and exceed capacity. X has no retries: sends equal new requests, so its line grows only because the service is still slow.

> [!question] 3. Novel transfer  
> A phone app calls a gateway, the gateway calls checkout, and checkout calls payment. **Each** of the three callers makes up to 3 attempts. Payment stops answering. In the worst case, how many times is payment called for one tap in the app? What if 10 people tap each second?

> [!check]- Answer & Why  
> $3 \times 3 \times 3 = 27$ calls per tap, so $270$ per second for 10 taps per second. Every attempt at an upper layer starts a fresh set of attempts below it, so the limits **multiply** rather than add. This assumes every attempt at every layer fails.

> [!question] 4. Spiral link: bounded queue  
> In the main scenario, payment now holds at most **2** calls (including the one in progress) and rejects the rest at once. Assume a rejection costs payment almost nothing. After it returns to 3 per second, does the storm sustain itself?

> [!check]- Answer & Why  
> **No.** An accepted call waits at most $2/3$ of a second, inside the timeout, so payment's work is no longer wasted. It can complete up to 3 useful calls per second against 2 new requests. Rejected calls may still be retried, and a request can use up its attempts quickly and fail. The limit does not save every request, but it stops the line from growing past the timeout.

> [!question] 5. Spiral link: error budget  
> The target is 99.9% of requests succeeding over 30 days. During the storm, every request fails. What is the burn rate, and how long would a full budget last?

> [!check]- Answer & Why  
> Burn rate is $100\% / 0.1\% = 1000$. A 30-day window is $43{,}200$ minutes, so the budget lasts $43{,}200 / 1000 = 43.2$ minutes. Count failed **requests** here, because customers experience requests, not attempts.

### Retention Anchors

**Primitives**

- A **request** is the work wanted. An **attempt** is one send.
- **Amplification** = attempts sent ÷ requests wanted.
- To read a storm, count `sent` lines per time window and compare with what the service can finish.

**Causal edges**

- Slowdown → long line → timeouts → retries → longer line.
- Timeout without cancellation → abandoned work still consumes capacity.
- Line past the timeout point and $N\lambda \ge \mu$ → the failure can continue after its cause is gone.
- Retry limits at several layers → multiplication.

**Refuted**

- ~~"Retries can only help."~~ They help with rare, random failures when there is spare capacity. Under overload they add to the thing causing the failures.
- ~~"Fix the original slowdown and the system recovers."~~ Not if the retry load alone keeps it overloaded.
