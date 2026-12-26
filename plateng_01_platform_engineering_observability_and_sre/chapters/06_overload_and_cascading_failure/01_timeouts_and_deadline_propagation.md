## Timeouts and Deadline Propagation

### Advance Organizer

This unit opens the chapter on **overload and cascading failure**, where trouble in one service spreads to others. It starts with a simple question: **when a caller stops waiting, who else finds out?**

Two refreshers:

- **ch01.it01:** one checkout click travels through a chain of services, and any link in the chain can be slow or fail.
- **ch04.it02:** a trace waterfall draws each span (the timed record of one operation) as a bar, so you can see what set the total time.

Two words used throughout: **upstream** means toward the original caller, and **downstream** means toward the services being called.

By the end you should be able to set time limits along a call chain and predict which services keep working on a request that nobody is waiting for.

> [!question] Entry Prediction  
> Three timeouts were each set by a different team:
>
> - Web waits **2 s** for Checkout.
> - Checkout waits **5 s** for Inventory.
> - Inventory waits **10 s** for the database.
>
> Today one database query takes **8 s**. The user sees an error at 2 s. At the 4 s mark, which services are still working on this request? When does the last one stop?

> [!check]- Answer & Why  
> At 4 s, **Checkout, Inventory and the database are all still working**. The last one stops at about **8.2 s**, more than 6 s after the user got an error.
>
> Web's timeout is a private decision to stop waiting. In this setup, nothing tells the services below. If you answered "everything stops at 2 s", that is the assumption this unit replaces.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the failure trace

Assume network travel time is tiny enough to ignore. Checkout does 100 ms of its own work before calling Inventory. Inventory does 50 ms before querying and 50 ms after.

```text
trace 7f3a  (ms since Web sent the request)

span                          start    end    outcome
web: call checkout                0   2000    error: timeout
  checkout: handle                0   5100    error: inventory timeout
    checkout -> inventory       100   5100    error: timeout
      inventory: handle         100   8200    ok
        inventory -> database   150   8150    ok
```

Look at the last two rows. Inventory and the database report **ok**. Their own success ratios look healthy, yet the user never received anything. This is a silent failure.

#### Representational: the waterfall

```text
time (s)    0         2         4         6         8
|         |         |         |         |
web         ##########x
checkout    ##########...............x
inventory   ##########...............................
database     #########...............................
                      ^ Web gives up here

#  work whose result can still be used
.  work whose result nobody can use
x  this caller's timeout fires
```

| Service | Stops at | Time spent after Web gave up |
| --- | --- | --- |
| Checkout | 5,100 ms | 3,100 ms |
| Inventory | 8,200 ms | 6,200 ms |
| Database | 8,150 ms | 6,150 ms |

The dots are the first new idea: **wasted work after the caller gave up**. It is work a service does for a request once its result can no longer be used.

Waste is costly because it is not free waiting. Each service is holding a **worker slot** (one of a limited number of places for requests in progress), along with memory or a database connection. Requests that could still succeed need those same resources.

#### Abstract: the invariant

The second idea is the **timeout budget**: the total time the first caller is willing to wait. Every service below spends from that one amount. It does not get a fresh allowance.

The third idea is the **deadline passed downstream**: each caller tells the next service how much of the budget is left, so that service knows when its answer stops being useful.

The rule to hold on to:

> **No service should keep working for a request after its caller has stopped waiting.**

For each outgoing call:

$$
\text{limit} = \min(\text{cap},\ \text{deadline} - \text{now} - \text{reserve})
$$

| Term | Meaning |
| --- | --- |
| **cap** | The most this particular call should ever take, even with plenty of budget left |
| **deadline − now** | Budget remaining at this moment |
| **reserve** | Time you still need after the reply: your own finishing work plus travel back |

If the limit is zero, or too small for the call to have a realistic chance, **do not start the call**. Return an error now.

---

### First-Principles Mechanism & Misconceptions

#### Why a timeout does not travel by itself

A timeout is a timer inside the **caller**. When it fires, the caller's code stops waiting and handles an error. The callee is a separate program, often on a separate machine, running its own code.

The caller may close the connection, but the callee's work stops only if something on the callee's side **notices and acts**. Some frameworks do part of this for you. Do not assume yours does: test it.

So, to predict who keeps working:

1. Find **A**, the earliest moment any caller above a service gave up.
2. Find **S**, the moment that service actually stops. It stops when its work finishes, when its own outgoing limit fires (plus any finishing work), or when it enforces a deadline it was given.
3. Calculate the waste:

$$
\text{wasted time} = \max(0,\ S - A)
$$

#### Worked example: assigning limits to the checkout chain

Web will wait 2,000 ms. The other inputs:

- Checkout needs 100 ms before its call and 100 ms after.
- Inventory needs 50 ms before its query and 50 ms after.
- We reserve 50 ms per hop for travel back.
- A healthy query has a p99.9 of 300 ms (999 of 1,000 finish within that). The team caps it at 800 ms.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Set the budget | 2,000 ms | It comes from the first caller, because after that nobody is listening. |
| 2. Checkout → Inventory | 2000 − 100 − (100 + 50) = **1,750 ms** | Subtract time already spent, then protect time to finish and reply. |
| 3. Inventory → database | 1750 − 50 − (50 + 50) = 1,600 ms left; min(800, 1600) = **800 ms** | Having budget left is no reason to let one query use all of it. |
| 4. Check healthy traffic | 100 + 50 + 300 + 50 + 100 = 600 ms | A healthy slow request still fits comfortably, so the limits will not cut it off. |
| 5. Replay the 8 s query | Cancelled at 950; Checkout replies at 1,100 | Checked against the failure we actually saw. |

```mermaid
sequenceDiagram
    participant W as Web
    participant C as Checkout
    participant I as Inventory
    participant D as Database
    W->>C: t=0, 2000 ms remaining
    C->>I: t=100, 1750 ms remaining
    I->>D: t=150, query limit 800 ms
    Note over D: t=950, limit fires and query is cancelled
    D-->>I: cancelled
    I-->>C: t=1000, error
    C-->>W: t=1100, error
```

The request **still fails**, because time limits do not make a database faster. What changes is that the user hears sooner and nothing keeps running afterward.

#### Wiring it into code

A **timeout** is a duration ("wait 2 s"). A **deadline** is a point in time ("answer by 12:00:02"). Different machines' clocks disagree slightly, so services commonly send the **remaining duration**, and the receiver turns it into a deadline on its own clock. gRPC, a widely used framework for service-to-service calls, works this way.

It travels in a request header, just as a request ID does. The header name below is invented for this unit.

```python
CAP_MS = 800       # most this query ever deserves
RESERVE_MS = 100   # finishing work + travel back
FLOOR_MS = 20      # below this, don't bother starting

def handle(request):
    remaining = int(request.headers.get("x-timeout-remaining-ms", 1000))
    deadline = now_ms() + remaining          # this machine's clock

    do_own_work(request)

    limit = min(CAP_MS, deadline - now_ms() - RESERVE_MS)
    if limit < FLOOR_MS:
        return error("deadline exceeded before query")

    rows = db.query(STOCK_SQL, timeout_ms=limit)
    return respond(rows)
```

Three things must all be true:

1. **Receive** the remaining time, with a sensible default if it is missing.
2. **Enforce** it on every blocking call and between long steps of your own code.
3. **Forward** the reduced amount on calls to other services.

The W3C `traceparent` header does **not** do this job. It carries trace identity and a sampled flag, not time limits.

#### Faded example

> [!question] Complete the missing steps  
> A mobile app waits **3,000 ms** for Orders. Orders calls Shipping, and Shipping calls an outside carrier's service.
>
> - Orders: 200 ms before its call, 100 ms after.
> - Shipping: 100 ms before its call, 100 ms after.
> - Travel reserve: 50 ms per hop. Carrier cap: 1,500 ms.
>
> **Step 1 (done):** budget = 3,000 ms.  
> **Step 2 (done):** Orders → Shipping = 3000 − 200 − 100 − 50 = 2,650 ms.  
> **Step 3:** What limit does Shipping put on the carrier call?  
> **Step 4:** The carrier takes 10 s. When does Orders reply to the app? Ignore actual travel time.  
> **Step 5:** Has the carrier stopped working?

> [!check]- Answer & Why  
> **Step 3:** 2650 − 100 − (100 + 50) = 2,400 ms left, so the limit is min(1500, 2400) = **1,500 ms**. The cap is the tighter bound.
>
> **Step 4:** Shipping calls at 300 ms and gives up at 1,800 ms. It replies at 1,900 ms, and Orders replies at **2,000 ms**, well inside 3,000 ms.
>
> **Step 5:** **You cannot tell.** An outside service will not necessarily read your header or cancel its work. Your limit frees *your* slots. If the call changes something, such as booking a pickup, the outcome is **unknown**: it may still happen.

#### Boundary conditions

- **Writes:** Check the deadline *before* starting something like a card charge. A timeout after it starts means "I stopped waiting", not "it did not happen". Record it as unknown and verify.
- **Stopping is not undoing:** Cancelling a multi-step change partway can leave data half-updated unless the steps are protected together.
- **Client-side limits:** Some database clients stop waiting while the server keeps running the query. Confirm that the query itself is cancelled.

#### Misconception: "Longer timeouts make a system more resilient"

> [!question] Predict  
> Checkout has **200 worker slots**. Each second, 25 requests need Payment and 25 only show the cart (100 ms each). Payment stops answering. An engineer raises the Payment timeout from **2 s to 30 s** "so fewer requests fail". What happens to cart requests?

> [!check]- Answer & Why  
> **They get stuck too, although they never touch Payment.** Use Little's law (in-flight work = arrival rate × time in system):
>
| Timeout | Slots held by Payment requests | Result |
| --- | --- | --- |
| 2 s | 25 × 2 = 50 | About 53 in use including carts. Carts stay healthy. |
| 30 s | 25 × 30 = 750 needed | All 200 fill in about 8 s. Carts must wait for a slot. |
>
> **Refute:** waiting longer cannot rescue a request when no answer is coming. It only holds the slot longer.
>
> **Repair:** resilience here means **limiting how long a failure can occupy shared resources**. A user who gives up may also click again (a client retry) while the old work is still running, adding load.

Shorter is not automatically better. A timeout set at the healthy p95 cuts off about 5% of calls that would have succeeded. Choose a limit **above the healthy slow tail and inside the remaining budget**. If those two cannot both be met, the chain is too slow for the promise made to the user, and no timeout setting fixes that.

---

### Contrasting Cases

| Case | Situation | Correct treatment | What it teaches |
| --- | --- | --- | --- |
| **A. Sequential calls** | 1,000 ms available. Tax runs first and takes 600 ms, then Payment. | Payment gets at most 400 ms. | Calls in a row **share** the budget. |
| **B. Parallel calls** | 1,000 ms available. Tax and Stock start together. | Each may get up to 1,000 ms. | Calls side by side spend the **same** time, so do not add them. |
| **C. Non-example: queued receipt email** | Checkout puts "send receipt" on a queue and replies. The email goes out 4 s later. | Do **not** apply the web request's deadline. | Outliving the request is not waste if the result is still wanted. |

The same contrast helps when reading traces:

| What the trace shows | Likely reading |
| --- | --- |
| Child span ends long after its parent gave up | Wasted work: the deadline was not passed or not enforced |
| Child ends with a deadline error before the parent gives up | The limit is working, though the slowness still needs diagnosis |
| Queued consumer span ends after the request span | Often intended; check whether someone still needs the result |

Very small overhangs can come from clock differences between machines, so do not diagnose from a few milliseconds.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a caller's timeout does not necessarily stop the callee. Then name the three things a callee must do with a deadline.

> [!check]- Answer & Why  
> The timeout is a timer in the caller's own program. The callee runs separately and continues unless it notices that the caller has gone, or has its own limit and acts on it.
>
> It must **receive** the remaining time, **enforce** it on its work, and **forward** the reduced amount downstream. Forwarding alone only moves a number around.

> [!question] 2. Discrimination  
> Which of these is wasted work?  
> (a) A report request replies "accepted" at once, and a consumer builds the report for 40 s for the user to download later.  
> (b) A search query runs for 6 s although the page that asked for it showed an error at 1 s and discards any late reply.

> [!check]- Answer & Why  
> Only **(b)**. The test is not "did it run after the reply?" but "can anyone still use the result?" In (a) the user was promised the report. In (b) the result has nowhere to go.

> [!question] 3. Novel transfer  
> A search page waits **1,500 ms** for Search API. At 100 ms, Search API calls two services in parallel:
>
> - **Ads**, with a 300 ms timeout. Ads actually takes 900 ms.
> - **Ranking**, with a 4,000 ms timeout. Ranking works for 200 ms, then calls Feature Store with a 2,500 ms timeout. Feature Store takes 3,000 ms.
>
> No deadlines are passed. Ignore travel time and finishing work, and assume Search API replies once both calls have ended. For Search API, Ads, Ranking and Feature Store, how long does each spend on work nobody can use? Then propose one change in limits that keeps the page from being abandoned.

> [!check]- Answer & Why
>
| Service | Result stopped being usable (A) | Stops (S) | Wasted |
| --- | --- | --- | --- |
| Ads | 400 | 1,000 | **600 ms** |
| Search API | 1,500 | 2,800 | **1,300 ms** |
| Ranking | 1,500 | 2,800 | **1,300 ms** |
| Feature Store | 1,500 | 3,300 | **1,800 ms** |
>
> Ads is the subtle one: its waste begins while the user is **still waiting**, because its direct caller has already moved on.
>
> **One valid fix:** reserve 100 ms at Search API and give Ranking 1500 − 100 − 100 = **1,300 ms**. Ranking passes on 1300 − 200 − 50 = **1,050 ms** (50 ms reserve). Feature Store is cancelled at 1,350 ms and the reply arrives before 1,500 ms. Ads keeps its 300 ms limit and must receive and enforce it. Any answer is sound if each downstream limit fits inside its caller's and leaves a reserve.

> [!question] 4. Spiral link: percentiles and the slow tail  
> A healthy dependency has p50 = 80 ms, p99 = 400 ms and p99.9 = 900 ms. It gets 100 requests per second, and the caller has plenty of budget. Compare timeouts of **100 ms**, **1,200 ms** and **30 s**.

> [!check]- Answer & Why
>
> - **100 ms** is just above the median, so it cuts off a large share of healthy calls (somewhat under half).
> - **1,200 ms** is beyond p99.9, so it cuts off fewer than 0.1%. If the dependency hangs, about 100 × 1.2 = 120 calls are held.
> - **30 s** cuts off almost nothing healthy, but a hang would hold up to 3,000 calls.
>
> Of the three, **1,200 ms** is the sensible choice. The average would not have revealed this, because timeouts act on the slow tail.
>
> Link to ch01.it01: each "place to fail" on the checkout path is also a place that needs a limit on waiting.

---

### Retention Anchors

**Primitives**

- **Timeout budget:** one total wait, set by the first caller and spent by everyone below.
- **Deadline passed downstream:** tell the next service how much time is left.
- **Wasted work:** work whose result can no longer be used.

**Causal edges**

- Caller gives up → callee is not necessarily stopped → it keeps holding resources.
- Long timeout + hung dependency → more slots held → unrelated requests wait.
- Remaining time forwarded **and enforced** → downstream work ends within the budget.
- Child span outlasting its parent → check for a missing or ignored deadline.

**Refuted**

- ✗ "Longer timeouts make a system more resilient." They can let one slow dependency occupy everything.
- ✗ "When my caller times out, my work stops." Only if something makes it stop.
- ✗ "A timed-out write did not happen." Its outcome is unknown.

**Next:** ch06.it02 looks at what happens when callers at several layers try again after these failures.
