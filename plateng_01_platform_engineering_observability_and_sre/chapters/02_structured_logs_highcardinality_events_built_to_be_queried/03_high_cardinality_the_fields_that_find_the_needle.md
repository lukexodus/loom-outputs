## High Cardinality: The Fields That Find the Needle

### Advance Organizer

In ch02.it01 you replaced printed sentences with **structured events**: key-value records with stable field names, which you can filter and group.

That gives you the *ability* to ask questions. This unit is about which **fields** an event needs so that the answer is in there.

| Step | What it gives you |
| --- | --- |
| Structured event (ch02.it01) | Records a program can filter |
| Request ID and request-scoped context | Records you can tie to one request |
| **This unit** | Records that can isolate *who* is failing and *on what code* |
| Next: Why Logging Everything Backfires | Limits on the "just record more" instinct |

One term to know first: a **build** is one packaged version of your program. Each build gets an identifier, such as `b-813`.

> [!question] Entry Prediction  
> A checkout service handled 20,000 requests in the last hour, and 99.7% succeeded. A new build is partway through being rolled out, so old and new code are both running. One customer says, "Checkout keeps failing for us."
>
> Each event currently records the event name, `region` and `instance_id` (which running copy of the service handled it).
>
> 1. Which fields would you add to find out whether the failure depends on **this customer**, **the new code**, or both?
> 2. Should those fields go on failed requests only, or on successful ones too?

> [!check]- Answer & Why
>
> 1. Add `customer_id` and `build_id`. The question names a customer and a version of the code, and a filter can only use what the record contains.
> 2. Put them on **both**. With the fields only on failures, you could count a customer's failures but not the share of that customer's requests that failed. You also could not check whether other customers succeed on the same build.

### Intuition to Formalism

#### Concrete: two ways to record the same failure

**Recording A** writes several thin events for each request. Each holds one new fact:

```json
{"event":"checkout_started","request_id":"r-90f2"}
{"event":"customer_loaded","request_id":"r-90f2","customer_id":"c-4411"}
{"event":"handler_selected","request_id":"r-90f2","build_id":"b-813"}
{"event":"checkout_failed","request_id":"r-90f2"}
```

Ask it, "Which customers do the failed checkouts belong to?" Grouping the `checkout_failed` events by `customer_id` returns nothing useful, because those events have no `customer_id`. The facts exist, but you must first collect the failed request IDs and then stitch each one to its other lines.

**Recording B** puts the facts on the same record:

```json
{"event":"checkout_failed","request_id":"r-90f2",
 "customer_id":"c-4411","user_id":"u-77120",
 "build_id":"b-813","instance_id":"checkout-7",
 "region":"ap-southeast","payment_method":"invoice"}
```

Successful checkouts carry the same fields, under the event name `checkout_succeeded`.

Recording B uses **wide events**. A wide event is one structured record carrying many fields together: what happened, plus the identifiers and surroundings of that piece of work.

In the picture below, the **thin slips** are Recording A and the **wide cards** are Recording B. Because each card shows **Customer** and **Build** together, the **one pulled card** can be picked out directly.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Left, a heap of thin paper slips with one mark each. Right, a few wide record cards with several fields, one lifted out with its customer and build fields highlighted.](Attachments/ch02_it03_v1.jpg)
*Fields that sit on the same record can be filtered together.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

The picture breaks down in one place. It shows few cards and many slips to make the shapes easy to see, but wide events need not be fewer in number. What matters is which facts share a record.

#### Worked example: isolate the failure

This hour has 20,000 wide checkout events, 60 of them `checkout_failed`. The success target is 99.9%.

**Step 1: Size the problem.** The error budget for these requests is $0.001 \times 20{,}000 = 20$ failures. You have 60, so the burn rate is 3. *Why:* this confirms the complaint matters even though 99.7% sounds high.

**Step 2: Group the failures by `customer_id`.** All 60 belong to `c-4411`. *Why:* this tests whether the failures concentrate on particular customers.

**Step 3: Check that customer's successes.** `c-4411` sent 400 requests and 340 succeeded. *Why:* "all failures are theirs" does not mean "all of theirs fail." Something else is involved.

**Step 4: Split by `build_id`, for this customer and for everyone else.** *Why:* the second row tests whether the build alone is enough to cause failure.

| Failed / total | Build `b-812` (old) | Build `b-813` (new) |
| --- | --- | --- |
| Customer `c-4411` | 0 / 340 | **60 / 60** |
| All other customers | 0 / 16,660 | 0 / 2,940 |

The failure needs both conditions. Each extra filter sharpens the group:

```mermaid
flowchart TD
    A["All checkouts<br/>60 failed of 20,000 = 0.3%"]
    A -->|"customer_id = c-4411"| B["60 failed of 400 = 15%"]
    A -->|"build_id = b-813"| C["60 failed of 3,000 = 2%"]
    B -->|"and build_id = b-813"| D["60 failed of 60 = 100%"]
    C -->|"and customer_id = c-4411"| D
```

#### Representational: how many different values?

The **cardinality** of a field is the number of distinct values it takes within a chosen set of events. For this hour:

| Field | Distinct values this hour | What each value names |
| --- | --- | --- |
| `event` | 2 | A kind of happening |
| `region` | 3 | A location |
| `build_id` | 2 | A version of the code |
| `instance_id` | 12 | A running copy |
| `customer_id` | 1,800 | A customer |
| `user_id` | 9,000 | A person's account |
| `request_id` | 20,000 | One request |

You can compute it with a map that remembers each value once:

```typescript
function cardinality(events, field) {
  const seen = {}
  for (const e of events) seen[e[field]] = true
  return Object.keys(seen).length
}
```

A **high-cardinality identifier** is a field that names individual things, so its distinct values are many and keep growing. Users, requests and builds are the standard examples. There is no fixed number where "high" begins.

`build_id` shows why the chosen set matters. It has only 2 values this hour, but it gains a new one with every release, so across a long history it has many.

#### Abstract: the isolation rule

$$
\text{failed share of a group} = \frac{\text{failed events in the group}}{\text{all events in the group}}
$$

> To isolate a failure that depends on conditions A and B, you must be able to select on A **and** B across **both failed and successful** events. The simplest way is to put them on the same wide event.

A practical prediction habit: each part of a complaint that narrows **who** or **what** ("this customer", "since the new version") needs a matching field.

#### Faded example: your turn on the last step

> [!question] Report exports are failing  
> There were 8,000 export events in an hour, and 40 failed.
>
| Filter | Failed / total |
| --- | --- |
| `export_format = pdf` | 40 / 1,000 |
| `build_id = b-902` | 40 / 2,000 |
| Both | 40 / 250 |
| Both, plus `customer_id = c-2088` | 40 / 40 |
| Both, all other customers | ? |
>
> Fill in the last row. State the failing condition, and say why you should not have stopped at two filters.

> [!check]- Answer & Why  
> The last row is **0 / 210**, since $40 - 40 = 0$ failures and $250 - 40 = 210$ events.
>
> The condition is PDF export **and** build `b-902` **and** customer `c-2088`. After two filters only $40 / 250 = 16\%$ failed, so most requests in that group were fine. That is a reason to look for a further condition. It is not proof that one exists, because some failures, such as occasional timeouts, hit only a fraction of matching requests.

### First-Principles Mechanism & Misconceptions

#### Why this works

Grouping by a field sorts events into piles, one pile per distinct value. A failure concentrated in one value shows up as one pile with an unusual failed share. If the field was never recorded, those piles cannot be formed. Unless the fact can be joined in from another record, you cannot recover it after the request is over.

Request-scoped context makes wide events cheap to write in code. Gather the facts once, then copy them onto the event:

```typescript
const context = {
  request_id: req.id,
  customer_id: req.customerId,
  build_id: BUILD_ID,
  instance_id: INSTANCE_ID,
}
log({ event: "checkout_failed", ...context })  // ...context copies every field in
```

#### Misconception: "Millions of distinct values are too costly to record anywhere"

> [!question] Predict  
> Two files each hold 1,000,000 events. Every event has one extra field, and in both files that field takes 28 bytes when written out, for example `"request_id":"r-0000000001",`.
>
> In file X the field has only 3 distinct values. In file Y it has 1,000,000. How much does the field add to each plain, uncompressed file?

> [!check]- Answer & Why  
> **Refute:** it adds the same amount to both: $28 \times 1{,}000{,}000 = 28{,}000{,}000$ bytes, about 28 MB. Writing a value into an event costs the bytes of that value. The writer does not pay extra because the value has never appeared before.
>
> **Repair:** distinct values can still cost more, depending on what the storage does with them:
>
> - **Compression** shrinks repeated text well, so unique IDs usually take more space after compression than repeated values.
> - Some tools build an **index** on chosen fields: a lookup list from each value to its matching records. With millions of distinct values that list itself can become large and expensive.
>
> So the useful question is not "May I record this?" but "Where do I record it, and how will this tool look it up?" Check your tool's documentation before asking it to index an identifier.

#### Boundary conditions

- **Isolation shows where, not why.** "`c-4411` on `b-813`" is a location for the fault. A mechanism hypothesis might be that the new build mishandles invoice payments. A disconfirming observation would be other invoice customers succeeding on `b-813`.
- **Field names must stay stable.** If one build writes `customer_id` and another writes `customerId`, your grouping splits or loses events.
- **Downstream services need a link.** Forward the request ID in headers, so their events can be tied to the event that knows the customer.
- **Check the count beside the share.** 1 failure out of 1 request is 100%, but it is thin evidence.

### Contrasting Cases

| Case | What is failing | Field that isolates it | Cardinality this hour | What to notice |
| --- | --- | --- | --- | --- |
| Customer on a build | `c-4411` on `b-813` | `customer_id` + `build_id` | 1,800 and 2 | You need the **combination** |
| One sick instance | All 60 failures are on `checkout-7` | `instance_id` | 12 | A low-cardinality field can be enough |
| One user's one bad request | A single reported attempt | `request_id` | 20,000 | Finds **one case**, not a group |
| **Non-example** | `"Checkout failed for Acme on the new version"` | None reliably | Not a field | The facts are buried in a sentence |

The third row matters. Grouping by `request_id` here gives 20,000 piles of one event each, which reveals no pattern. Higher cardinality is not automatically more useful for grouping. A request ID earns its place by taking you to the exact request and, through forwarding, to its records in other services.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why must successful events carry `customer_id` and `build_id`, and not only failed ones?

> [!check]- Answer & Why  
> A failed share needs a denominator: all events in the group, successful ones included. Successes also supply the disconfirming test. If other customers succeed on `b-813`, the build alone does not explain the failure.

> [!question] 2. Discrimination  
> A teammate says, "`request_id` has the highest cardinality, so it is the best field for finding which group is failing. We can drop `customer_id`." What is wrong?

> [!check]- Answer & Why  
> Every `request_id` is different, so it forms no shared groups. It identifies individual requests, while `customer_id` collects all requests from one customer. Dropping `customer_id` would remove the way to see that concentration, unless you joined it back from another record.

> [!question] 3. Novel transfer  
> A ride-booking service gets this report: "Some drivers in Cebu cannot accept rides since they updated the phone app." The server was also redeployed that day.
>
> List the fields each accept-ride event needs, and describe one check that could prove your first suspicion wrong.

> [!check]- Answer & Why  
> Fields: `driver_id`, `city`, `app_build_id` (the phone app's version), `server_build_id` (the server's version) and `request_id`, on both accepted and failed attempts.
>
> Two separate build fields are needed because two programs changed. A single `build_id` would blur which one is involved.
>
> A disconfirming check for "the new phone app breaks Cebu": look at drivers **outside Cebu on the same app build**. If they fail too, the city is not a necessary condition. Also look at Cebu drivers on the old app build. If they fail at a similar share, the app update is not the explanation.

> [!question] 4. Spiral link: ch01.it05, Trace 4: The Bad Canary  
> Suppose a canary on a new build serves 500 of 10,000 requests, and 100 of those 500 fail. No other requests fail. What does the total show, what does grouping by `build_id` show, and what is the field's cardinality?

> [!check]- Answer & Why  
> The total success ratio is $9{,}900 / 10{,}000 = 99\%$, which mixes two very different populations. Grouped by `build_id`, the new build fails $100 / 500 = 20\%$ and the old build fails $0 / 9{,}500 = 0\%$.
>
> The cardinality is only 2. The aggregate hid the failing subset, and a field that separates the subset exposes it. A useful isolating field does not have to be high-cardinality.

### Retention Anchors

**Primitives**

- **Cardinality:** the number of distinct values of a field within a chosen set of events.
- **High-cardinality identifier:** a field naming individual users, requests, builds and similar things.
- **Wide event:** one record carrying many related fields together.

**Causal edges**

- Field on the same event → conditions can be combined in one filter.
- Fields on successes as well as failures → failed shares can be compared.
- Field never recorded and not joinable → that group cannot be isolated.
- Unusual share in one group → a place to investigate, not yet a cause.

**Refuted misconceptions**

- "Millions of distinct values are too costly to record anywhere." A value in an event costs its bytes. Indexing and compression determine the extra cost.
- "Higher cardinality is always more useful." `request_id` finds one case but forms no groups by itself.
