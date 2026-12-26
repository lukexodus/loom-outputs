## Dependency Chains and Achievable Targets

### Advance Organizer

**Goal.** Before agreeing to a reliability target, work out by counting requests whether the system's structure can deliver it, and reject it if it cannot.

**Refreshers.**

- From *Setting a Target: What Each Extra Nine Costs*: a target's error budget is (1 − target) × total requests, and each extra nine cuts that budget to a tenth.
- From *One Checkout Request, Many Places to Fail*: one user request passes through several services, and any of them can spoil it.

**When to use this.** Use it when someone proposes a target, adds a service to a request path, adds a second copy "for reliability", or splits one call into many.

**Three terms.**

- A **serial dependency** is a call that the request needs in order to succeed, one link after another.
- **Redundancy** means having more than one copy that can do the same job.
- **Fan-out** means one request starts several calls, often in parallel.

**The procedure.**

1. Draw what every request needs.
2. Find each part's **own** success ratio, meaning the share of requests it receives that it does not itself spoil.
3. Push 1,000,000 requests through the drawing and count the failures.
4. Compare the failures with the error budget.
5. Accept the target, or reject it and name the part that blocks it.

> [!question] Entry Prediction  
> Service A calls service B. Each, on its own, succeeds on 90% of the requests it handles. You send 1,000 requests. How many succeed: 900, 810 or 800?

> [!check]- Answer & Why  
> **810**, if the two fail for unrelated reasons. A passes 900. B then spoils 10% of those 900, which is 90, leaving 810.
>
> You would get 900 only if B's failures landed entirely on requests A had already spoiled. You would get 800 if the two never spoiled the same request. "A chain is as reliable as its weakest link" picks 900, which is the luckiest case, not the normal one.

### Conceptual Why + Worked Example

#### Case 1: serial dependencies multiply

Four dashboards are green. Each service meets 99.9%. Checkout does not.

```mermaid
graph LR
  U["1,000,000 requests"] --> G["Gateway 99.9%"]
  G -->|"999,000 survive"| C["Checkout 99.9%"]
  C -->|"998,001 survive"| P["Price 99.9%"]
  P -->|"997,003 survive"| D["Database 99.9%"]
  D -->|"996,006 succeed"| OK["Success"]
```

| Link | Requests arriving | Spoiled here (0.1%) | Why this step |
| --- | --- | --- | --- |
| Gateway | 1,000,000 | 1,000 | Every request starts here |
| Checkout | 999,000 | 999 | It can only spoil requests still alive |
| Price | 998,001 | about 998 | Same rule |
| Database | 997,003 | about 997 | Same rule |

About 3,994 requests fail, so the chain succeeds on 99.60%. That is roughly four times the failures of any single link.

**Why multiply?** Each link keeps a fraction of what reaches it, so the fractions stack:

$$
A_{chain} = A_1 \times A_2 \times \dots \times A_n = 0.999^4 \approx 0.99601
$$

Here $A$ is a success ratio. When failure ratios are small, adding them is a good shortcut: 4 × 0.1% = 0.4% failures.

**Verdict on a 99.9% checkout target.** The budget is 1,000 failures and the structure produces about 3,994. **Reject it.** The burn rate would be about 4, so with steady traffic a 30-day budget would be gone in about 7.5 days. No alert setting fixes this. You must remove a link, improve the links, or lower the target.

#### Case 2: redundancy and shared failure causes

Start with a failure trace. The price service runs as two copies.

```
14:02:00  deploy   service=price build=481 target=price-a,price-b
14:31:07  price-a  event=oom_kill build=481
14:31:40  price-b  event=oom_kill build=481
14:31:41  checkout event=price_lookup outcome=error error=no_healthy_instance
```

The second copy died 33 seconds after the first. Both ran the same new build, so a memory leak in it is a likely hypothesis. The extra load moved onto `price-b` could also have hurried it. Either way, one cause reached both copies.

Now count. Each copy spoils 1% of price reads for its own unrelated reasons. A failed read is retried on the other copy, which is safe because reading a price changes nothing. Both copies read one database that fails 0.5% of requests.

```mermaid
graph LR
  R["Price read"] --> A["price-a: own failures 1%"]
  R --> B["price-b: own failures 1%"]
  A --> D["Shared database: failures 0.5%"]
  B --> D
```

| Step | Count per 1,000,000 | Why this step |
| --- | --- | --- |
| Database fails | 5,000 | No choice of copy can rescue these |
| Requests left | 995,000 | Only these depend on the copies |
| `price-a` fails | 9,950 | 1% of those left |
| `price-b` also fails | about 100 | Unrelated, so 1% of A's failures |
| **Total failed** | **about 5,100** | Success is about 99.49% |

"Unrelated" means B fails the same share of A's failures as of any other requests. Only then may you multiply the failure ratios: $1\% \times 1\% = 0.01\%$.

The naive answer for two copies is 99.99%, or 100 failures. The real structure gives 51 times more. A third copy would bring failures down only to about 5,001. **The shared part sets a floor that more copies cannot lower.** A 99.9% target (1,000 failures) is rejected.

"Two copies never fail at the same time" is false. Even unrelated copies overlap sometimes (the 100 above). Shared databases, builds, configuration pushes, cache expiry times and failover load make them overlap far more.

#### Case 3: fan-out tail amplification

This revisits the slow tail from *Worked Cases: Latency Percentiles and the Slow Tail*. A product page asks 20 price partitions (slices of the price data) in parallel and **waits for all of them**. Each call finishes within 100 ms 99% of the time, so its p99 is 100 ms.

```mermaid
graph LR
  P["Page request"] --> S1["Call 1"]
  P --> S2["Call 2"]
  P --> S3["Calls 3 to 19"]
  P --> S4["Call 20"]
  S1 --> J["Page waits for the slowest"]
  S2 --> J
  S3 --> J
  S4 --> J
```

The page is fast only if **every** call is fast. If slowness is unrelated between calls, count the pages still all-fast:

| Calls required | All-fast pages per 1,000,000 |
| --- | --- |
| 1 | 990,000 |
| 2 | 980,100 |
| 10 | about 904,000 |
| 20 | about 818,000 |

So $0.99^{20} \approx 81.8\%$. About 18% of pages take longer than 100 ms. Each call's p99 has become roughly the page's p82. A slow case that is rare per call is common per page.

**Working backwards.** To have 99% of pages within 100 ms, split the 1% slow allowance across 20 calls: 0.05% each. Every call must be within 100 ms **99.95%** of the time.

**Serial chains have a tail limit too.** Take four calls in sequence, each within 100 ms 99% of the time. At most 4% of requests can contain a slow call, so **at least** 96% finish within 400 ms (ignoring time spent between calls). These figures do not let you promise a p99 of 400 ms. You cannot simply add p99 values and call the sum a p99.

### Faded Example

A mobile "order history" screen has this path: Gateway (99.95%) → Orders service (99.9%) → Orders database (99.9%). The proposed target is 99.9%.

```mermaid
graph LR
  G["Gateway 99.95%"] --> O["Orders 99.9%"]
  O --> D["Orders database 99.9%"]
```

| Step | Work |
| --- | --- |
| 1. What every request needs | Gateway, Orders, database (given) |
| 2. Failures per 1,000,000 | Gateway 500, then Orders about 1,000, then database about ____ |
| 3. Budget and verdict | Budget ____ ; verdict ____ |
| 4. Add a second, unrelated Orders copy | Total failures now about ____ ; verdict ____ |
| 5. The screen also needs 10 parallel thumbnail calls, each within 50 ms 99% of the time | All-fast screens about ____% |
| 6. Goal: 95% of screens have all thumbnails within 50 ms | Each call must be within 50 ms at least ____% |

> [!question] Fill in steps 2 to 6  
> Write your numbers and a one-line reason for each before opening the answer.

> [!check]- Answer & Why  
> **Step 2:** about 998. The database sees about 998,500 requests and spoils 0.1% of them. Total failures are about 2,498.
>
> **Step 3:** the budget is 1,000. **Reject**, since the chain produces about 2.5 times the budget.
>
> **Step 4:** about 1,500. Both Orders copies fail together on only 0.1% × 0.1%, about 1 request. The gateway (500) and database (about 1,000) remain, so 99.9% is **still rejected**. Redundancy helps only the link you duplicate.
>
> **Step 5:** about 90.4%, from $0.99^{10}$. The screen needs all ten.
>
> **Step 6:** 99.5%. Split the 5% slow allowance over 10 calls, giving 0.5% each. This split is safe even if the slow calls never overlap.

### Boundary Conditions & Failure Modes

The arithmetic is only as good as the drawing and the assumptions behind it.

| Assumption | How it breaks | What to do |
| --- | --- | --- |
| Failures are unrelated | A shared cause hits several parts | Draw the shared part explicitly |
| Every call is required | An optional call has a fallback, such as hiding recommendations | Leave it out, if your indicator counts the fallback response as good |
| Ratios are each part's own | A service's measured ratio already includes its database failures | Do not count the database twice |
| Failover is instant | Readiness probes need several failures before traffic stops | Count the requests sent to the bad copy meanwhile |
| The survivor has capacity | Two copies handle 100 requests/s each, load is 150, one dies | The queue grows, so redundancy gives no protection at this load |
| Retries are free | Retries amplify load while the cause persists | Count the extra arrivals before relying on retries |

**Unrelatedness cuts both ways.** For a chain, overlapping failures help: the real result lies between 1 minus the sum of failure ratios (no overlap) and the weakest link (total overlap). For redundant copies, overlap hurts, because it removes the rescue. Fan-out behaves like a chain: in the 20-call page, between 1% and 20% of pages could be slow, depending on how much the slow calls coincide.

**Higher is not automatically better.** A 99.99% target over the four-link chain is impossible as built (100 allowed failures against about 3,994). Even if a redesign could reach it, you would still have to show that users can notice the gain and that it is worth the cost.

This method covers accidental reliability faults. Deliberate attacks belong to the security courses.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: the food order  
> "Place order" needs all of these:
>
> - an app server (99.95% success)
> - a menu lookup served by two copies, each with 99% own success, failing for unrelated reasons, with a failed lookup retried on the other copy
> - a cache that both menu copies require, which fails 0.2% of requests
> - an order database (99.9%)
>
> The product manager asks for 99.9%. Can the design deliver it? Would a third menu copy change your answer? Propose a target from 99.0%, 99.5% and 99.9% that the design can meet, choosing the strictest.

> [!check]- Answer & Why  
> Failure counts per 1,000,000, using the addition shortcut:
>
| Part | Failures |
| --- | --- |
| App server | about 500 |
| Both menu copies | 1% × 1% = about 100 |
| Shared cache | about 2,000 |
| Order database | about 1,000 |
| **Total** | **about 3,600 (99.64%)** |
>
> **99.9% is rejected**, because it allows only 1,000. A third copy saves about 99 requests, since it improves only the 100. App server, cache and database alone already cause about 3,500.
>
> The strictest listed target that fits is **99.5%**, which allows 5,000. To do better, attack the cache dependency first: it is the largest share.

> [!question] Exit 2: the copies that agree too often  
> A test sends each of 1,000,000 price reads to **both** copies. `price-a` fails 10,000, `price-b` fails 10,000, and **both** fail on 8,000 of the same reads. A colleague says, "Two copies at 99% give us 99.99%." Respond with counts, then state a mechanism hypothesis and an observation that would disprove it.

> [!check]- Answer & Why  
> If the failures were unrelated, both would fail on 1% of 10,000, which is **100** reads. You observed **8,000**, 80 times more. The pair succeeds on 99.2%, not 99.99%. When A fails, B fails too 80% of the time.
>
> **Hypothesis (one of several):** both copies depend on one slow or failing database, so the same reads time out on both.
>
> **Disconfirming observation:** wide events (or traces) for those 8,000 reads show that the database calls succeeded quickly, or that no database call was made. You would then group the failures by other fields, such as build ID, product ID or configuration version, to find what the copies share.
>
> The overlap proves the failures are related. It does not by itself say what relates them.

### Retention Anchors

**Decision triggers**

- "Each service meets the target" → multiply along the path.
- "We added a second copy" → ask what both copies share.
- "Each call's p99 is fine" → count how many calls one request waits for.

**Invariants**

- Required links in series, failing independently: multiply success ratios.
- Independent redundant copies: multiply **failure** ratios, then apply whatever they share in series.
- Wait-for-all fan-out, independent calls: the all-fast share is the per-call fast share raised to the number of calls.

**Error traps**

- Treating the weakest link as the chain's result. It is only the ceiling.
- Treating two copies as unable to fail together.
- Reading one call's percentile as the whole page's percentile.
- Counting a dependency's failures twice.
