## Unaided: Repair a Broken Trace and Account for the Latency

### Advance Organizer

**Goal.** Given a slow request across three services and a trace with pieces missing, you will find the handoff that drops the trace context, fix it, and assign every millisecond of the response time to a named place.

**Prerequisite refresher (ch04.it07).** The caller *injects* the current trace context into outgoing headers, the callee *extracts* it before starting its span, and a propagation test proves that both spans share one trace.

**Builds on.** Trace 5 (ch01.it06) showed that a missing record does not mean the work never happened. Waterfall reading (ch04.it02) defined a *gap* as time inside a span that no child span covers.

**When this applies.** Use it when a trace ends at an outbound call, when one request shows up under several trace IDs, or when a long span has little or nothing beneath it.

**Two new skills.**

| Skill | Meaning | Output |
| --- | --- | --- |
| **Broken-link localization** | Find the first *hop* (one caller-to-callee handoff) where context is lost, and which side lost it | "Hop X, sender side" or "Hop X, receiver side" |
| **End-to-end latency accounting** | Split the total request time into non-overlapping pieces that add back to the total | A *ledger*: one row per piece, with its evidence |

**Code conventions.** Examples are TypeScript using the OpenTelemetry API. Assume tracing is already set up with the W3C `traceparent` format and tracking of the active span across `await`, and that no automatic instrumentation is creating spans for you. A *carrier* is the key-value map that holds the headers.

> [!question] Entry Prediction  
> A user waits 1,240 ms. The whole trace is below.
>
| Span | Parent | Service | Kind | Duration |
| --- | --- | --- | --- | --- |
| a1 | none | storefront | SERVER | 1,240 ms |
| a2 | a1 | storefront | CLIENT (calls `quote`) | 1,180 ms |
>
> Nothing appears under `a2`. A teammate says, "1,180 ms of network delay." What do you predict, and what would you check first?

> [!check]- Answer & Why  
> The claim is unproven. `a2` measures everything between sending the call and receiving the answer: travel, waiting, and all of the work done by `quote` and whatever `quote` calls. An empty space under `a2` means **no span in this trace describes that time**. It does not say what happened during it.
>
> Check first whether `quote` recorded spans for this same request under a different trace ID. The request ID is how you find them.

### Conceptual Why + Worked Example

#### Why localization works

A healthy hop satisfies two facts that you can test:

1. The callee's SERVER span has the **same trace ID** as the caller's CLIENT span.
2. The callee's **parent span ID equals the caller's CLIENT span ID**.

The `traceparent` header is the only thing carrying those two values across. So the header **as it arrived** splits the problem in half. If it is wrong or absent on arrival, look before the receiver. If it arrived correct and the trace still broke, look inside the receiver.

The request ID matters because it travels separately from the trace context. When the trace splits, the request ID still ties the pieces together.

```mermaid
flowchart TD
    A["Request with incomplete trace"] --> B["Gather all records by request ID"]
    B --> C["Test each hop in call order"]
    C -->|"all hops pass"| Z["Build latency ledger"]
    C -->|"a hop fails"| D{"Callee recorded any span?"}
    D -->|"no"| E["Check instrumentation, sampling, export"]
    D -->|"yes"| F{"traceparent as received?"}
    F -->|"absent"| G["Sender or something in between"]
    F -->|"correct IDs"| H["Receiver: extract or span start"]
    F -->|"wrong span ID"| I["Sender injected from wrong span"]
```

#### Why accounting works

A request's time is like a fixed total in a budget sheet: every millisecond goes in one row, and the rows must add up.

$$
T = \sum_i s_i
$$

Here $T$ is the root span's duration and each $s_i$ is one non-overlapping segment on the critical path. Two subtractions produce most rows:

- **Self time** = a span's duration minus the time covered by its children.
- **Outside the callee** = CLIENT duration minus the matching SERVER duration.

The second number includes network travel in both directions, waiting inside the caller before the request is sent, waiting at the callee before its handler starts, and converting data to and from bytes. It is therefore an **upper limit** on network time, not a measurement of it.

Each duration is measured by one machine's own clock, so subtracting durations is safe even when the two machines disagree about the time of day.

#### Worked example: `storefront` → `quote` → `rates`

**Step 1. Gather by request ID.** Searching for `req-81` returns a second trace. IDs are shortened for reading.

| Trace | Span | Parent | Service | Kind | Duration |
| --- | --- | --- | --- | --- | --- |
| `4bf9` | a1 | none | storefront | SERVER | 1,240 ms |
| `4bf9` | a2 | a1 | storefront | CLIENT | 1,180 ms |
| `9c2e` | b1 | **none** | quote | SERVER | 1,150 ms |
| `9c2e` | b2 | b1 | quote | CLIENT | 120 ms |
| `9c2e` | b3 | b2 | rates | SERVER | 100 ms |

*Why:* before explaining any time, find out whether the evidence is merely filed in two places.

**Step 2. Test each hop.** `storefront → quote` fails, because `b1` starts a new trace. `quote → rates` passes, because `b3` is in the same trace with parent `b2`.

**Step 3. Read the header as received.**

```text
quote request_id=req-81 msg="request received"       traceparent_in=00-4bf9…-a2…-01
quote request_id=req-81 msg="db connection acquired" wait_ms=940
```

The header arrived with the right trace ID and the right span ID. The sender is cleared, and the fault is on the **receiver** side.

**Step 4. Read and fix the receiver.** The broken handler starts its span without ever reading the headers:

```ts
app.get("/price", async (req, res) => {
  await tracer.startActiveSpan("GET /price", { kind: SpanKind.SERVER }, async (span) => {
    try { await price(req, res); } finally { span.end(); }
  });
});
```

The fix:

```ts
app.get("/price", async (req, res) => {
  // Read the caller's context from the headers that arrived.
  const parent = propagation.extract(context.active(), req.headers);

  await tracer.startActiveSpan(
    "GET /price",
    { kind: SpanKind.SERVER },
    parent,                       // without this argument, extract has no effect
    async (span) => {
      try {
        await price(req, res);
      } catch (err) {
        span.recordException(err as Error);
        span.setStatus({ code: SpanStatusCode.ERROR });
        res.status(500).end();
      } finally {
        span.end();               // an unended span is never exported
      }
    },
  );
});
```

**Step 5. Prove it.** Run the propagation test: `b1` must have `a2`'s trace ID, and its parent must be `a2`.

**Step 6. Build the ledger.** The repaired tree shows that `b1` has one child of 120 ms, leaving $1150 - 120 = 1030$ ms of self time. The log explains 940 ms of it. The service was waiting for its *connection pool*, a fixed set of open database connections that requests borrow and return. All of them were in use.

| Segment | Calculation | ms | Evidence |
| --- | --- | --- | --- |
| storefront self time | 1240 − 1180 | 60 | spans |
| outside `quote` handler | 1180 − 1150 | 30 | spans |
| quote: waiting for a connection | logged `wait_ms` | 940 | log |
| quote: other own work | 1030 − 940 | 90 | remainder, **unexplained** |
| outside `rates` handler | 120 − 100 | 20 | spans |
| rates self time | no children | 100 | span |
| **Total** |  | **1,240** | matches `a1` |

Network time on the two service hops is at most $30 + 20 = 50$ ms, about 4% of the request. The pool wait is about 76%.

**Step 7. Make the gap visible next time.**

```ts
const conn = await tracer.startActiveSpan("db.pool.acquire", async (span) => {
  try { return await pool.connect(); } finally { span.end(); }
});
```

Repairing propagation made the delay **findable**. It did not make the request faster. The latency work is the next task: why connections are held so long, or why there are too few.

### Faded Example

A new system: `api` → `orders` → `stock`. Steps 1 and 2 are done for you.

> [!question] Complete steps 3 to 6
>
| Trace | Span | Parent | Service | Kind | Duration |
| --- | --- | --- | --- | --- | --- |
| `71aa` | c1 | none | api | SERVER | 900 ms |
| `71aa` | c2 | c1 | api | CLIENT | 860 ms |
| `71aa` | c3 | c2 | orders | SERVER | 840 ms |
| `71aa` | c4 | c3 | orders | CLIENT | 700 ms |
| `d05f` | d1 | none | stock | SERVER | 310 ms |
| `d05f` | d2 | d1 | stock | CLIENT (database) | 290 ms |
>
> 
>
```text
stock  request_id=req-207 msg="request received" traceparent_in=absent
orders request_id=req-207 msg="outbound connection obtained" wait_ms=370
```
>
> The second log line concerns the HTTP client's *connection limit*: it keeps only so many open connections to one destination, and extra calls wait inside the caller before being sent.
>
> Sending code in `orders`:
>
> 
>
```ts
await tracer.startActiveSpan("GET stock", { kind: SpanKind.CLIENT }, async (span) => {
  const headers: Record<string, string> = { "x-request-id": requestId };
  // ______ (missing line)
  try { return await fetch(stockUrl, { headers }); } finally { span.end(); }
});
```
>
> **(a)** Which hop is broken, and on which side? Cite the line that shows it.  
> **(b)** Write the missing line.  
> **(c)** Fill the blanks:
>
| Segment | ms |
| --- | --- |
| api self time | ___ |
| outside `orders` handler | ___ |
| orders self time | ___ |
| waiting for an outbound connection | ___ |
| remaining time outside `stock` handler | ___ |
| stock self time | ___ |
| stock database call | ___ |
| **Total** | ___ |
>
> **(d)** How much of this is demonstrably network delay?

> [!check]- Answer & Why  
> **(a)** `orders → stock`, **sender side**. `traceparent_in=absent` shows nothing usable arrived, and the sending code never injects. `api → orders` passes both tests.
>
> **(b)**
>
> 
>
```ts
propagation.inject(context.active(), headers);
```
>
> It belongs inside the callback, after the CLIENT span has become active and before `fetch`. Placed before `startActiveSpan`, it would send `c3`'s ID, making `d1` a child of the wrong span.
>
> **(c)**
>
| Segment | Calculation | ms |
| --- | --- | --- |
| api self time | 900 − 860 | 40 |
| outside `orders` handler | 860 − 840 | 20 |
| orders self time | 840 − 700 | 140 |
| waiting for an outbound connection | logged | 370 |
| remaining time outside `stock` handler | 700 − 310 − 370 | 20 |
| stock self time | 310 − 290 | 20 |
| stock database call | `d2` | 290 |
| **Total** |  | **900** |
>
> **(d)** None is isolated as pure network time. The two service hops allow **at most** 20 ms each. The 290 ms database call cannot be split, because there is no span from the database side. The 390 ms difference between `c4` and `d1` looked like network delay, but 370 ms of it was the call waiting in line inside `orders`.

### Boundary Conditions & Failure Modes

| What you see | Why the basic procedure misleads | What to do |
| --- | --- | --- |
| Callee has no span in any trace | Missing is not the same as disconnected | Check instrumentation and export. Check the sampled flag: services that follow the caller's choice record nothing when it says not sampled. Tail sampling may also have discarded the trace |
| A *proxy* (a forwarding program between services) is on the path | It may remove the header, or add its own span so the received parent ID is not the caller's | Removal is a fault. An extra span is healthy if it appears in the trace as a child of the caller |
| Batch consumer has its own trace ID | One batch has many producers, so it cannot have one true parent | Check for span links to each producer. Do not force a parent |
| Parallel child calls | Adding every child counts the same time twice | Ledger the critical path. Subtract the combined time the children cover from the parent |
| One CLIENT span around several retries | Timeouts and pauses look like one slow call | Create one CLIENT span per attempt |
| Callee span lasts longer than caller span | The caller stopped waiting while the callee kept working | Do not subtract. Record the caller's timeout instead |
| Timestamps compared across machines | Clocks differ (*clock skew*), so a child can appear to start before its parent | Subtract durations where possible. Where you must compare timestamps, state the uncertainty |

When logging incoming context, record `traceparent` only, never the whole header map, which can contain credentials. Hardening that data belongs to SecEng 04.

### Exit Check (Unassisted Problem & Transfer)

Solve both before opening either answer.

> [!question] Unassisted problem: `portal` → `enrol` → `records`  
> Students report slow enrolment. Request `req-5530` took 1,500 ms.
>
| Trace | Span | Parent | Service | Kind | Starts after parent | Duration |
| --- | --- | --- | --- | --- | --- | --- |
| `e3a1` | e1 | none | portal | SERVER | n/a | 1,500 ms |
| `e3a1` | e2 | e1 | portal | CLIENT | 20 ms | 1,460 ms |
| `e3a1` | e3 | e2 | enrol | SERVER | n/a (other machine) | 1,440 ms |
| `e3a1` | e4 | e3 | enrol | CLIENT (records) | 100 ms | 1,100 ms |
| `e3a1` | e5 | e3 | enrol | CLIENT (course database) | 100 ms | 180 ms |
| `77bd` | f1 | none | records | SERVER | n/a | 250 ms |
| `77bd` | f2 | f1 | records | CLIENT (database) | 25 ms | 200 ms |
>
> All log lines for this request (`records` writes an arrival line for every request that reaches its handler):
>
> 
>
```text
enrol   msg="calling records" traceparent_out=00-e3a1…-e4…-01
enrol   msg="records attempt" attempt=1 result=timeout elapsed_ms=600
enrol   msg="retry pause"     pause_ms=200
records msg="request received" traceparent_in=absent
enrol   msg="records attempt" attempt=2 result=ok elapsed_ms=300
```
>
> Sender, in `enrol`. `fetchWithRetry` makes up to two attempts, each with a 600 ms timeout, with a 200 ms *backoff* (deliberate pause) between them.
>
> 
>
```ts
return tracer.startActiveSpan("GET records", { kind: SpanKind.CLIENT }, async (span) => {
  const headers: Record<string, string> = {};
  propagation.inject(context.active(), headers);
  log.info({ traceparent_out: headers.traceparent }, "calling records");
  try {
    return await fetchWithRetry(url, { headers: { "x-request-id": requestId } });
  } finally {
    span.end();
  }
});
```
>
> Receiver, in `records`:
>
> 
>
```ts
const parent = propagation.extract(context.active(), req.headers);
await tracer.startActiveSpan("GET /students/{id}", { kind: SpanKind.SERVER }, parent, handle);
```
>
> 1. Name the broken hop and side, with evidence.
> 2. Write the fix, including whatever is needed so the trace shows where the time went.
> 3. Produce a ledger that totals 1,500 ms.
> 4. A teammate says `e4` minus `f1` is 850 ms of network delay. Respond.

> [!check]- Answer & Why  
> **1. Broken hop: `enrol → records`, sender side.** `records` received no `traceparent`. The receiver code extracts and passes `parent`, so it is cleared. The sender injects into `headers`, then sends a **different** object containing only the request ID. The `traceparent_out` log is a trap: it shows what was put in the map, not what was sent.
>
> **2. Send the injected map, with one CLIENT span per attempt.**
>
> 
>
```ts
import { setTimeout as sleep } from "node:timers/promises";

async function callRecords(url: string, requestId: string) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await tracer.startActiveSpan(
        "GET records",
        { kind: SpanKind.CLIENT },
        async (span) => {
          if (attempt > 1) span.setAttribute("http.request.resend_count", attempt - 1);
          const headers: Record<string, string> = { "x-request-id": requestId };
          propagation.inject(context.active(), headers);   // this attempt's span ID
          try {
            return await fetch(url, { headers, signal: AbortSignal.timeout(600) });
          } catch (err) {
            span.recordException(err as Error);
            span.setStatus({ code: SpanStatusCode.ERROR });
            throw err;
          } finally {
            span.end();
          }
        },
      );
    } catch (err) {
      if (attempt === 2) throw err;
      await tracer.startActiveSpan("retry.backoff", async (span) => {
        try { await sleep(200); } finally { span.end(); }
      });
    }
  }
}
```
>
> Then run the propagation test: `f1` must be in trace `e3a1`, with the successful attempt's span as its parent.
>
> **3. Ledger.** `e4` and `e5` run in parallel. `e4` finishes last and is on the critical path, so `e5`'s 180 ms adds no time of its own. `enrol` self time is $1440 - 1100 = 340$ ms.
>
| Segment | Calculation | ms | Evidence |
| --- | --- | --- | --- |
| portal self time | 1500 − 1460 | 40 | spans |
| outside `enrol` handler | 1460 − 1440 | 20 | spans |
| enrol self time | 1440 − 1100 | 340 | spans, cause unexplained |
| records attempt 1, timed out | logged | 600 | log |
| retry pause | logged | 200 | log |
| attempt 2, outside `records` handler | 300 − 250 | 50 | log and span |
| records self time | 250 − 200 | 50 | spans |
| records database call | `f2` | 200 | span |
| **Total** |  | **1,500** | matches `e1` |
>
> **4. Response to the teammate.** The 850 ms is 600 ms of a timed-out attempt, 200 ms of deliberate pause, and 50 ms of attempt 2 spent outside the handler. The pause is certainly not network delay. The cause of the 600 ms timeout is **not established**: attempt 1 has no arrival line, so it never reached the handler, but a connection problem and waiting before the handler are both still possible. Caller-side connection timings and the `records` server's waiting-request count for that moment would separate them.

> [!question] Transfer: is this trace broken?  
> `checkout` accepts an order, publishes a message to a queue, and replies to the user 80 ms after the request began. `mailer` takes messages in batches of three and sends confirmation emails.
>
> - The message was published 50 ms after the request began, at `12:00:00.050` by `checkout`'s clock.
> - The `mailer` batch span started at `12:00:04.050` by its own clock and lasted 600 ms. All three emails are confirmed when the batch finishes.
> - The batch span is in trace `aa90`. This order is in trace `5c11`. The batch span has three span links, one of which points to the producer span in `5c11`.
> - The two clocks agree to within 5 ms.
>
> A teammate wants to "repair propagation" by making the first message's context the parent of the batch span. Should you? Account for both the reply time and the time until the email is confirmed.

> [!check]- Answer & Why  
> **Do not change it.** The context was not dropped. It arrived in message metadata and is preserved as a span link. A batch serves three requests, so choosing the first as parent would file the whole batch under one order and hide its connection to the other two. The localization test changes for batches: look for **a link to each producer**, not a shared trace ID.
>
> There are two different totals.
>
> **Reply time:** 80 ms. The user's response does not wait for `mailer`.
>
> **Confirmation time:**
>
| Segment | ms | Evidence |
| --- | --- | --- |
| request start to publish | 50 | one clock |
| publish to batch start (queue wait) | 4,000 ± 5 | two clocks |
| batch processing | 600 | span |
| **Total** | **4,650 ± 5** |  |
>
> The full 600 ms counts for this order, because its confirmation waits for the batch to finish. About 86% of the confirmation time is queue waiting. Speeding up `checkout`'s reply would not noticeably shorten it. Look at arrival rate against service rate, queue depth and oldest-message age, and how long `mailer` waits to fill a batch.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Trace stops at a CLIENT span | Search by request ID for a second trace |
| Header absent on arrival | Inspect what was actually sent, then anything in between |
| Header correct on arrival, trace still split | Inspect extract **and** the span-start arguments |
| Same trace, wrong parent | Check which span was active at inject time |
| Large CLIENT minus SERVER difference | Look for caller waiting, retries, and callee waiting before blaming the network |

**Invariants**

- A healthy direct hop keeps the trace ID, and the callee's parent is the caller's outbound span.
- Ledger rows do not overlap and add up to the root duration.
- Every row states its evidence. A remainder is labelled unexplained, not given a guessed cause.

**Error traps**

- **"A gap means network delay."** A gap means time without a span. It can be a pool wait, a connection queue, a retry pause, your own code, or network travel. Only evidence tells them apart.
- **"We called `inject` or `extract`, so it works."** The injected map must be the one sent, and the extracted context must be the one used.
- **"Different trace ID means broken."** Batched work uses span links.
- **"The trace is whole, so the problem is fixed."** Propagation restores visibility. Latency needs its own fix.
