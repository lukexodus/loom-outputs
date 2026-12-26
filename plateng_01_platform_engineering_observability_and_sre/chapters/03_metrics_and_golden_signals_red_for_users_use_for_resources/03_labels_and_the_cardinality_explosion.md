## Labels and the Cardinality Explosion

### Advance Organizer

You can already count things with metrics. A **metric** is a named number that a running service keeps, and a **collector** reads it at regular intervals.

- **Counters and gauges:** a counter only goes up (and starts over on restart), a gauge goes up and down, and you get a rate from the difference between two counter readings.
- **High cardinality:** fields with many distinct values, such as user ID, let you find the one affected request among all your events.

A single total such as "900 errors" can't tell you *where* the errors are. To split it, you attach **labels**. This unit shows what each split costs, and which questions to send to metrics and which to events. You will need that before choosing what your service's main graphs measure.

> [!question] Entry Prediction  
> A checkout service counts requests. The counter is split by `route` (5 values) and `status` (`ok` or `error`), and it runs on 3 instances. A teammate proposes adding `user_id` (200,000 users) "so we can debug individual users."
>
> 1. How many separately stored counts could this create?
> 2. Will it help you explain one user's failed payment?
>
> Write both answers down before reading on.

> [!check]- Answer & Why
>
> 1. Up to $5 \times 2 \times 3 \times 200{,}000 = 6{,}000{,}000$. The values **multiply**, because every combination is counted separately.
> 2. Very little. It could say *that* a user had an error on a route, but not *what happened*: no error message, duration or request ID.
>
> If you added the numbers and got about 200,010, hold on to that guess. The next section shows why it is wrong.

### Intuition to Formalism

#### A label splits one count into many

A **label** is a `name="value"` pair attached to a metric. Some tools call it an *attribute*, *tag* or *dimension*. Here is what the collector might read:

```text
checkout_requests_total{route="/pay",  status="ok"}      9120
checkout_requests_total{route="/pay",  status="error"}     17
checkout_requests_total{route="/cart", status="ok"}     30441
```

Each line is a different count. The history of one line, a list of (time, value) pairs, is a **time series**. The rule to remember is that **each distinct combination of label values is its own time series.**

Picture a cabinet with one drawer per combination. With no labels there is one drawer. Adding `status` makes 2. Adding 5 routes makes 10. Adding user ID turns the cabinet into a warehouse.

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![A one-drawer cabinet, then a two-drawer cabinet, then a ten-drawer cabinet, then an endless warehouse of cabinets, showing how labels multiply the number of time series.](Attachments/ch03_it03_v1.jpg)
*Each new label multiplies the drawers. A user ID turns one cabinet into a warehouse.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

The picture has one limit: a real system creates a "drawer" only when that combination first occurs, and the cost is memory and storage rather than floor space.

#### The same idea as a program

A labelled counter behaves like a map whose key is the combination of label values:

```python
series = {}  # key: one combination of label values, value: its count

def count_request(route, status):
    key = (route, status)
    series[key] = series.get(key, 0) + 1

count_request("/pay", "ok")
count_request("/pay", "ok")
count_request("/pay", "error")
print(len(series))  # 2 series from 3 requests
```

Repeating a combination only raises a number. A **new** combination adds a map entry, which takes memory. Put `user_id` in the key and every new user creates new entries.

#### A failure timeline: the label that killed checkout

Assume, as a round illustrative figure, that each series takes 1 KiB (about a thousand bytes) of service memory. Real costs vary.

```text
L1  14:00  deploy      build 812 adds label user_id to checkout_requests_total
L2  14:00  checkout-1  series=0        memory=240 MiB  limit=512 MiB
L3  14:30  checkout-1  series=95,000   memory=333 MiB
L4  15:00  checkout-1  series=190,000  memory=426 MiB
L5  15:29  checkout-1  series=278,000  memory=511 MiB
L6  15:29  checkout-1  killed: out of memory
L7  15:30  checkout-1  restarted, series=0, memory=240 MiB
```

- **Trigger (L1):** the deployment added the label.
- **Amplifier (L3 to L5):** each newly seen user added entries that the process never released.
- **Symptom (L6):** an out-of-memory kill. After L7 the growth begins again, giving a slow crash-restart loop.

A ten-minute check of a canary instance could easily have passed, because the memory grows gradually. The **metrics store**, the database that receives series from all instances, is also under pressure. Restarting `checkout-1` empties the service's map, but the store still holds the series it has already received.

#### The multiplication, step by step

| Labels on the counter | Calculation | Possible series |
| --- | --- | --- |
| none | 1 | 1 |
| `status` | 2 | 2 |
| `status`, `route` | 2 × 5 | 10 |
| add `instance` | 10 × 3 | 30 |
| add `user_id` | 30 × 200,000 | 6,000,000 |

The `instance` label, which says which copy of the service produced the number, is often added by the collector. Count it even if you didn't write it.

#### The invariant rule

$$
S \le V_1 \times V_2 \times \dots \times V_k \times M
$$

- $S$ is the number of time series for one metric.
- $V_i$ is the number of distinct values of label $i$.
- $M$ is the number of series each combination needs: 1 for a counter or gauge. For a cumulative histogram with $B$ finite buckets it is usually $B + 3$ (the buckets, one catch-all bucket, a running sum and a total count). Some newer histogram formats pack these together.

#### Worked example: a duration histogram

**Task:** count the series for checkout duration with `route` (5), `status` (2), `instance` (3) and 10 finite buckets.

1. **Multiply the label values:** $5 \times 2 \times 3 = 30$. *Why:* each combination needs its own distribution of durations.
2. **Find $M$:** $10 + 3 = 13$. *Why:* a histogram is several counters, not one.
3. **Multiply:** $30 \times 13 = 390$ series. *Why:* every combination carries its own full set of 13.
4. **Test the proposal:** with `user_id`, the ceiling is $390 \times 200{,}000 = 78{,}000{,}000$. *Why:* the new label multiplies everything already there.
5. **Decide:** keep `user_id` off the metric and put it in the request event. *Why:* you need it to find particular requests, which events already do.

#### Faded example: your turn

A search service has a duration histogram with `endpoint` (4), `outcome` (3), `region` (2) and 8 finite buckets. Someone proposes adding `customer_id` (5,000 values).

**Step 1 (done for you):** label combinations are $4 \times 3 \times 2 = 24$.

> [!question] Faded Steps 2 to 4  
> 2. How many series exist now?  
> 3. What is the ceiling after adding `customer_id`?  
> 4. Where should `customer_id` go, and why?

> [!check]- Answer & Why  
> 2. $24 \times (8 + 3) = 264$. Each combination needs 11 series.  
> 3. $264 \times 5{,}000 = 1{,}320{,}000$. The new label multiplies the whole existing set.  
> 4. In the request event. You can filter and group events by `customer_id` when investigating, without creating a permanent series for every customer and bucket.

### First-Principles Mechanism & Misconceptions

#### Why metrics and events pay differently

A metric keeps a **running summary**. A million requests with the same label values raise the same numbers. But every series must be tracked, indexed and sampled, even when its value hasn't changed. At one reading every 15 seconds, 30 series produce 2 samples per second, while 6,000,000 produce 400,000.

An event keeps **one record per request**. A new user ID is just another value in a field.

|  | Metric | Request event |
| --- | --- | --- |
| Cost mainly grows with | distinct label combinations | records kept and their size |
| 10× more traffic, same users and routes | same series, larger numbers | 10× more records before sampling |
| Best question | How many? How bad? Since when? | Which ones? What happened? |
| Detail per request | none | error, duration, IDs, build |

This is the **division of labour between metrics and events**:

```mermaid
flowchart LR
    R["One request: payment fails on /pay"] --> C["Metric: add 1 to series route=/pay, status=error"]
    R --> E["Event: one record with route, status, user_id, request_id, build_id, duration_ms, error"]
    C --> Q1["How many are failing, and since when?"]
    E --> Q2["Which users and builds, and what happened?"]
    Q1 -->|"take the route and time window, then filter events"| Q2
```

Fields such as `route` and `status` belong in **both**. They are how you move from a graph to the matching events. Events also follow your earlier rules: keep every error, sample successes, and exclude sensitive values. Because successes are sampled, the counter is the simpler source for totals.

#### Misconception: "High cardinality helps debugging, so label by user ID"

> [!question] Predict  
> User `u-4417` had one failed payment. Your counter has a `user_id` label. What can you learn from it?

> [!check]- Answer & Why  
> At most, that a series for this user, route and `status="error"` holds the value 1. It doesn't say why, how long it took or which build served it. A graph of the rate may even show nothing: if the series first appears already at 1, there is no earlier reading of 0 to subtract from.

**Refute.** Compare the two records of the same failure:

```text
metric:  checkout_requests_total{user_id="u-4417", route="/pay", status="error"} 1

event:   user_id=u-4417 request_id=r-90c1 route=/pay status=error build_id=812
         duration_ms=3004 error="timeout calling payment provider"
```

**Repair.** High cardinality is valuable **in events**. A metric label buys the ability to split a total, at the price of a series for every value. Adding more labels to recover the missing detail only multiplies the series again.

**A working test.** Make a field a label when all three hold:

1. Its values form a short list that you know in advance.
2. You want a graph or alert split by it.
3. You accept the multiplied series count.

Otherwise, record it only in the event. There is no universal number for "short", so do the multiplication.

#### Boundary conditions

- **The product is a ceiling.** Only observed combinations exist. If each of the 200,000 users produced just 4 combinations, that would still be 800,000 series.
- **Linked labels don't always multiply.** If each instance runs exactly one build, adding `build_id` creates no extra live combinations.
- **Values accumulate over time.** Each deployment brings a new build ID, and the store keeps the old series for as long as it retains data.
- **Some libraries cap series.** The excess is folded into an "overflow" series. This protects memory, but the detail you expected disappears, sometimes without anyone noticing.

### Contrasting Cases

| Field | Label? | Deciding feature |
| --- | --- | --- |
| `status`: `ok`, `error` | Yes | Two known values; splits the success ratio |
| Route template `/orders/{order_id}` | Yes | One value per kind of operation |
| Raw path `/orders/91233` | No | Looks like a route, but creates one value per order |
| `build_id` during a canary | Often, with care | Stops the total from hiding a failing canary; values pile up across deployments |
| `request_id` | No | A new series for every request |
| Error message text | No | Free text can contain IDs and times. Label a short `error_kind` such as `timeout` or `declined`, and keep the text in the event |

**Non-example of a cardinality explosion:** a retry storm triples incoming requests. Counter values climb faster, but the series count stays the same if no new label values appear. That is a load problem, not a label problem.

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism  
> Why does adding a label with 50 values multiply the series count instead of adding 50?

> [!check]- Answer & Why  
> A series is identified by the **whole combination** of label values. Each existing combination can now split into as many as 50, one per new value. It is a ceiling because some combinations may never occur.

> [!question] 2. Discrimination  
> Place each field: `payment_method` (`card`, `wallet`, `bank`), `session_id`, `region` (3 values), full exception text.

> [!check]- Answer & Why
>
> - `payment_method` and `region` can be labels if you need graphs split by them. Record them in events too.
> - `session_id` goes only in events, because new values keep arriving without limit.
> - Exception text goes only in events. If you need a graph, derive a short fixed `error_kind` label.

> [!question] 3. Novel transfer  
> A video upload service shows this for one histogram with 7 finite buckets and labels `status` (2), `region` (3) and `instance` (4):
>
> 
>
```text
08:55  series=240
09:00  deploy build 57
09:30  series=96,000
10:00  series=192,000
```
>
> State a mechanism hypothesis, the minimum number of new values it implies at 09:30, and one observation that would disprove it.

> [!check]- Answer & Why  
> Before the deployment, $2 \times 3 \times 4 \times (7 + 3) = 240$, which matches exactly.
>
> **Hypothesis:** build 57 added a label holding an identifier, such as an upload or user ID. Since $96{,}000 / 240 = 400$, that label needs **at least** 400 distinct values by 09:30. Continued growth argues against a short fixed list.
>
> **Disproof:** the metric's label names and values are unchanged from 08:55. Then look for another source, such as a rapidly growing set of instance names.
>
> **Repair, if confirmed:** remove the label and record the field in the request event.

> [!question] 4. Spiral link  
> The success ratio for `/pay` falls below target. How do you use metrics and events together? And why doesn't "just record everything" work for either one?

> [!check]- Answer & Why  
> Use the metric to see how many requests fail, when it began and which labelled slice is affected. Then filter events by that route, time window and `status=error`, and group by `build_id`, `user_id` or `error`.
>
> Logging everything increases record volume, cost, noise and pipeline backlog. Labelling everything multiplies series and can exhaust memory. In both cases, choose fields from the questions you need to answer.

### Retention Anchors

**Primitives**

- **Label:** a `name="value"` pair that splits a metric.
- **Time series:** the history of one exact label combination.
- **Division of labour:** metrics count and alert; events identify and explain.

**Causal edges**

- New label → value counts multiply → more series → more memory and storage.
- Unlimited identifier as a label → steady series growth → possible out-of-memory kill or lost detail.
- Shared fields on metrics and events → a path from "how many" to "which ones".

**Refuted misconception**

- "A user ID label helps debugging." Keep the user ID in the event, where it can be searched without creating a series per user.
