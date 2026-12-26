## Choosing Indicators from User Journeys

### Advance Organizer

You can already record what a service does, using request events, metrics and traces. You can also do error-budget arithmetic once someone gives you a success count and a total. This unit covers the step between them: **deciding what to count**.

| Stage | Question it answers | Status |
| --- | --- | --- |
| Telemetry | What happened? | Established |
| **Indicator** | **Of the things users tried to do, what share went well?** | **This unit** |
| Target | How high must that share be? | Next unit |
| Budget and burn rate | How fast are we using up the allowed failures? | Arithmetic established |

The starting point is a **user journey**: one thing a person is trying to get done, described in their words. "Place my order" is a journey. "The order service is running" is not.

Two refreshers:

- **Error budget arithmetic:** the budget is $(1-\text{target}) \times \text{total requests}$, and burn rate is the observed bad share divided by $(1-\text{target})$.
- **RED:** for each service you track request **R**ate, **E**rrors and **D**uration.

> [!question] Entry Prediction  
> A food-ordering service handles "Place order". During one hour, its health endpoint passed 720 of 720 probes and no instance restarted. The dashboard says **100% up**.
>
> What share of real people's order attempts worked? Commit to a number, or to "cannot tell", and name one thing you would need to know.

> [!check]- Answer & Why  
> **Cannot tell.** A probe asks an instance whether it can answer the probe. It does not place an order. You need the outcomes of the real order requests: which ones returned a usable order, and how long each took. The worked example below finds that, in this same hour, only about 95% of counted attempts were both successful and fast.

---

### Intuition to Formalism

#### Concrete: one hour of "Place order"

A customer taps **Place order**. The request passes through a **load balancer** (the front door that hands each request to one service instance), reaches the order service, and the order service calls the payment service.

```mermaid
flowchart LR
    U["Customer taps Place order"] --> LB["Load balancer"]
    LB --> O["Order service instance"]
    O --> P["Payment service"]
    H["Health probe every 5 s"] -. "asks only: can you answer?" .-> O
```

Each request leaves an event with a status code. An **HTTP status code** is the number a server returns to say how a request went. Codes starting with 2 mean success, 4 means the server is refusing the request as sent, and 5 means the server side failed.

Here is the hour's log for the order service:

| Group | Count | What happened |
| --- | --- | --- |
| Health probes | 720 | Status 200. Not a person. |
| The team's own load test | 280 | Status 201. Not a person. |
| Customer: order created within 1,000 ms | 8,460 | Status 201 ("created"), with an order ID |
| Customer: order created, but slower | 270 | Status 201, with an order ID |
| Customer: delivery address missing | 90 | Status 400 ("bad request") |
| Customer: server failed | 135 | Status 503 ("service unavailable") |
| Customer: "success" with no order | 45 | Status 200, order ID empty (a silent failure) |
| **All recorded** | **10,000** |  |

#### Worked example: from journey to ratio

**Step 1. State the journey as the customer would.** "When I tap Place order, I get a confirmed order without a long wait."  
*Why:* this sentence contains two separate demands, *confirmed* and *without a long wait*. Each one will need its own count.

**Step 2. Choose the event to count.** Here it is one `POST /orders` request (the request that asks the server to create an order).  
*Why:* you need something you can tally. A journey is a wish; a request is a record.

**Step 3. Decide which events are valid**, meaning they are a fair test of the service.

- Remove 1,000 probes and load-test requests. No customer was waiting for them.
- Remove 90 missing-address requests. The service was right to refuse them.

$$
\text{valid} = 10{,}000 - 1{,}000 - 90 = 8{,}910
$$

*Why:* leaving in 1,000 easy synthetic successes would water down real failures. Leaving in correct refusals would mix customer typing mistakes into a measure of the service.

**Step 4. Define "good" by what the customer needed:** status 201 **and** an order ID.

$$
\text{good} = 8{,}460 + 270 = 8{,}730
$$

*Why:* defining good positively means anything you did not foresee counts as bad. A rule such as "bad means status 500 or above" would have passed the 45 empty orders.

**Step 5. Divide.**

$$
\text{success indicator} = \frac{8{,}730}{8{,}910} \approx 97.98\%
$$

**Step 6. Count the waiting separately.** Choose a threshold where this journey starts to feel broken, here 1,000 ms. This is a product judgement that telemetry informs but cannot make for you. Then ask what share of the successful requests met it.

$$
\text{latency indicator} = \frac{8{,}460}{8{,}730} \approx 96.91\%
$$

*Why only successful requests:* a server that fails in 20 ms would otherwise look wonderfully fast. This is the same reason you split duration by success and failure.

#### Representational: the sorting funnel

```mermaid
flowchart TD
    R["All recorded requests: 10,000"] --> Q1{"A customer placing an order?"}
    Q1 -- "no: 1,000" --> X1["Not counted"]
    Q1 -- "yes: 9,000" --> Q2{"Correctly refused for bad input?"}
    Q2 -- "yes: 90" --> X2["Not counted"]
    Q2 -- "no" --> V["Valid: 8,910"]
    V --> Q3{"201 with an order ID?"}
    Q3 -- "no: 180" --> B["Bad"]
    Q3 -- "yes: 8,730" --> Q4{"1,000 ms or less?"}
    Q4 -- "no: 270" --> S["Successful but slow"]
    Q4 -- "yes: 8,460" --> F["Successful and fast"]
```

The same rules as a short program, where each event `e` is a key-value record:

```python
THRESHOLD_MS = 1000

def is_valid(e):
    return (e["route"] == "POST /orders"
            and e["source"] == "customer"
            and e["status"] != 400)

def is_successful(e):
    return e["status"] == 201 and e["order_id"] is not None

def indicators(events):
    valid = [e for e in events if is_valid(e)]
    good = [e for e in valid if is_successful(e)]
    fast = [e for e in good if e["duration_ms"] <= THRESHOLD_MS]
    return len(good) / len(valid), len(fast) / len(good)
```

#### Abstract: the invariant rule

A **service level indicator (SLI)** is a measurement of how well a service is doing what its users need. In this course we write it in one form, **good events over valid events**:

$$
\text{SLI} = \frac{\text{good events}}{\text{valid events}}, \qquad \text{good} \subseteq \text{valid} \subseteq \text{recorded}
$$

The symbol $\subseteq$ means "is contained in": every good event must also be a valid one. The result therefore always lies between 0% and 100%, and higher is always better.

A **latency-threshold indicator** is the same form applied to waiting: the share of events that finished within a stated time.

---

### First-Principles Mechanism & Misconceptions

#### Why a ratio of events

Users experience your service one attempt at a time. Counting attempts gives busy minutes more weight than quiet ones, in proportion to how many people were affected. Counts also **add**: you can sum good and valid across instances and then divide once. Percentiles from separate instances cannot be averaged into a correct overall percentile.

A latency threshold connects to percentiles directly. If at least 95% of requests finish within 1,000 ms, then p95 is at most 1,000 ms.

**Boundary condition:** if you count from histogram buckets, put a bucket edge exactly at your threshold. With edges at 1,000 and 2,500 ms, a 1,200 ms threshold can only be estimated.

#### Misconception: "server uptime measures user experience"

> [!question] Predict  
> These lines come from one instance while the payment service is struggling. What will an uptime figure based on `/healthz` report, and what did the customers get?
>
> 
>
```
12:04:07 probe    GET  /healthz 200    2ms
12:04:08 customer POST /orders  503 3002ms error="payment timeout"
12:04:09 customer POST /orders  503 3001ms error="payment timeout"
12:04:12 probe    GET  /healthz 200    2ms
12:04:13 customer POST /orders  200   41ms order_id=null
```

> [!check]- Answer & Why  
> Uptime reports **100%**, since both probes passed. All **three** order attempts failed: two timed out, and one claimed success without creating an order.

**Refute.** The health check is not necessarily broken. It answers a different question: "Should this process be restarted, or be sent traffic?" Making a liveness check fail whenever payment fails would restart healthy instances and fix nothing.

The error runs the other way too. One instance can be down while readiness checks steer all traffic to instances that serve it well. "Instance uptime" drops, yet customers may notice nothing.

**Repair.** Measure the outcome of the requests users actually send. Keep health checks for steering and restarting.

#### Where you count changes what you see

If the load balancer rejects a request because no instance is ready, the order service never logs it. Its own ratio can look fine while customers get errors. Count as close to the user as you can while still being able to judge the outcome. The load balancer sees refused requests but may not see an empty order ID, so you may need to have the service report it in a form the counting point can read.

#### Three boundary cases for "valid" and "good"

**Not every 4xx is the caller's fault.** Status 429 means "too many requests". If your service sends it to ordinary customers because it is overloaded, that is a bad event.

**An exclusion can hide a bad deploy.** Suppose a canary instance wrongly rejects correct addresses with status 400. The rule above throws those events away, so the indicator does not move. Exclude only refusals you can justify, give distinct reasons distinct field values, and watch the excluded count, split by build.

**Retries change what one event means.** One customer's attempt may look like this:

```
attempt=A7  503
attempt=A7  503   (app retried)
attempt=A7  201
```

| Unit counted | Result | What it tells you |
| --- | --- | --- |
| Each request | 1 good of 3 | What the service did, including the extra load |
| Each attempt ID | 1 good of 1 | What the customer eventually got |

Either can be right. Pick one, write it down, and keep the request rate visible so that retries do not go unnoticed. Counting by attempt requires the app to send the same ID on every retry.

---

### Contrasting Cases

#### Three journeys, one form

| Journey | Valid events | Good for success | Good for latency |
| --- | --- | --- | --- |
| Place an order | Customer order requests, minus justified refusals | 201 with an order ID | Successful within 1,000 ms |
| Search the menu | Customer searches | Results came from a completed search, **even if zero matched** | Successful within 400 ms |
| See my uploaded photo | Accepted uploads in a supported format | A usable thumbnail is produced | Thumbnail ready within 60 s of acceptance |

Compare the search row with a failure: the index does not answer, and the service returns an empty list with status 200. On screen it looks like "no matches". The event needs a field such as `search_completed=false`, or the failure will be counted as good.

#### Non-examples

| Proposed indicator | Why it does not do the job |
| --- | --- |
| CPU utilization below 80% | Describes a machine resource. Requests can wait on a full connection pool while CPU is idle. |
| Average latency below 300 ms | Not a share of events. A fast majority can hide a very slow tail. |
| Health probes passed ÷ probes sent | A ratio, but of the wrong events. No user sent them. |

CPU, pools and probes remain useful for finding **why** an indicator fell. They do not tell you **whether users were served**.

#### Faded example: "Log in"

> [!question] Complete the indicators  
> One hour of log-in requests, 5,000 in total:
>
| Group | Count |
| --- | --- |
| Team's scripted test log-ins | 200 |
| Customer: logged in within 500 ms | 4,512 |
| Customer: logged in, slower | 96 |
| Customer: wrong password, correctly refused (status 401) | 144 |
| Customer: status 500 | 48 |
>
> **Step 1 (done):** remove the 200 scripted requests, leaving 4,800.  
> **Step 2:** find the valid count. State your rule for the 401s.  
> **Step 3:** find the success indicator.  
> **Step 4:** find the latency indicator, with a 500 ms threshold.

> [!check]- Answer & Why  
> **Step 2:** $4{,}800 - 144 = 4{,}656$. A correct refusal of a wrong password is excluded, following the same rule as the missing address.
>
> **Step 3:** good $= 4{,}656 - 48 = 4{,}608$, so $4{,}608 / 4{,}656 \approx 98.97\%$.
>
> **Step 4:** $4{,}512 / 4{,}608 \approx 97.92\%$. The denominator is successful log-ins, so quick failures cannot flatter the figure.
>
> Counting correct 401s as valid and good is also a defensible policy (it gives 99.00%), because the service did its job. Its weakness is that an app version stuck resending a wrong saved password would push the figure up even if real log-ins were getting worse. Whichever you choose, write it down.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the indicator form. Why is the denominator "valid" events rather than all recorded events? Why must every good event also be valid?

> [!check]- Answer & Why  
> Good events ÷ valid events. Some recorded events are not a fair test of service to users, such as probes, load tests and correct refusals. They can dilute or distort the figure. Good must sit inside valid so that both counts describe the same population. Otherwise the ratio is not a share of anything and can even exceed 100%.

> [!question] 2. Discrimination  
> Which is a well-formed indicator for "Pay for my basket"? Say what is wrong with each of the others.
>
> - **A.** Share of minutes with CPU below 80%
> - **B.** Mean payment response time
> - **C.** Share of well-formed customer payment requests that returned a confirmed payment
> - **D.** Share of all customer payment requests answered within 800 ms, where a 503 returned in 20 ms counts as fast

> [!check]- Answer & Why  
> **C.** It states which events are valid and defines good by what the customer needed.  
> **A** counts a machine condition, not anything a user attempted.  
> **B** is an average, not good over valid, and it hides the tail.  
> **D** has the ratio shape, but it rewards failing quickly, so an outage could *raise* it.

> [!question] 3. Novel transfer  
> A customer requests a password-reset email and expects it within 2 minutes. The web service replies "accepted" and puts a job on a queue, and a worker sends the email. For one set of 2,000 accepted requests:
>
> - 1,600 were sent within 2 minutes
> - 16 were sent later than that
> - 384 are still queued, all for more than 2 minutes
>
> The dashboard reports "99.01% of sent emails went out within 2 minutes". Define a better latency-threshold indicator, compute it, and name one thing it still cannot see.

> [!check]- Answer & Why  
> **Valid:** accepted reset requests, counted when accepted. **Good:** handed off for sending within 2 minutes of acceptance.
>
> $$
> 1{,}600 / 2{,}000 = 80\%
> $$
>
> The dashboard computed $1{,}600 / 1{,}616$. It counted only finished jobs, so the 384 stuck customers vanished from the denominator. A queue that falls further behind can leave such a figure looking healthy. Jobs older than the threshold are already bad, whether or not they ever finish.
>
> **Still unseen:** handing an email to the sending provider does not prove it reached the inbox.

> [!question] 4. Spiral link: RED and error budgets  
> A RED dashboard shows 43,000 requests in an hour. Of these, 2,000 were health probes, 1,000 were justified 400 refusals and 300 were customer requests that failed with 5xx. There were no other failures. With a success target of 99.5%, find the indicator, the error budget for this traffic and the burn rate. Why not divide all error responses by all requests?

> [!check]- Answer & Why  
> Valid $= 43{,}000 - 2{,}000 - 1{,}000 = 40{,}000$. Good $= 39{,}700$, so the indicator is **99.25%**.
>
> Budget $= 0.005 \times 40{,}000 = 200$ bad requests.
>
> Burn rate $= (300 / 40{,}000) / 0.005 = 1.5$. Failures are using the budget 1.5 times as fast as the target allows.
>
> Dividing all errors by all requests gives $1{,}300 / 43{,}000 \approx 3.02\%$, which blames the service for correct refusals and includes probes in the total. RED supplies the raw counts; the indicator adds the judgement about which of them are valid and good.

---

### Retention Anchors

**Primitives**

- **User journey:** what a person is trying to get done.
- **SLI:** good events ÷ valid events.
- **Valid:** a fair test of service to a user.
- **Good:** the user got what they needed.
- **Latency-threshold indicator:** share of events finished within a stated time.

**Causal edges**

- Synthetic successes in the denominator → real failures diluted.
- Fast failures counted as fast → latency looks better during an outage.
- Counting only finished jobs → stuck work disappears.
- Excluding a whole status code → a bad deploy can hide inside the exclusion.
- Counting only inside the service → requests that never reach it go unseen.

**Refuted misconception**

- "The server was up, so users were fine." A probe can pass while every order fails, and one instance can be down while users are served normally.
