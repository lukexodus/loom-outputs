## Context Propagation: Carrying the Trace Across the Wire

### Advance Organizer

A checkout request is slow. Its trace shows the `checkout` service busy for 900 ms with nothing underneath. Elsewhere, a second trace starts at `payments` and lasts 850 ms, apparently caused by nobody.

Both records are real. What is missing is the **link** between them, and nothing raised an error when it was lost.

**Refresher (ch04.it01):** a span is a timed record of one operation, carrying its own span ID, a trace ID shared by the whole request, and its parent's span ID, and these links form the span tree.

This unit answers one question: how does `payments`, running on a different machine, learn which trace it belongs to and which span called it?

> [!question] Entry Prediction  
> `gateway` calls `checkout`, which calls `payments`. All three record spans. Because of a bug, `checkout` sends its call to `payments` **without any tracing information**. What will you most likely see?
>
> - (a) One trace. The tracing system places `payments` under `checkout` because the times line up.
> - (b) Two traces: `gateway → checkout`, and `payments` on its own.
> - (c) An error response from `payments`.

> [!check]- Answer & Why  
> **(b).** `payments` receives no trace ID, so it starts a new trace. It still does its work and responds normally, so (c) does not happen. (a) is tempting, but the tracing system joins spans using the IDs written in them, not their times.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a parcel and its couriers

Picture a parcel relayed between couriers. Each one copies the **same tracking number** onto a new slip and notes **who is handing it over**. If one courier invents a fresh number, the delivery history breaks in two.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Four couriers relay a parcel. The first slips share one tracking symbol with changing sender marks. The third courier starts a new symbol, and the delivery history below tears into two parts.](Attachments/ch04_it03_v1.jpg)
*The number stays the same across hops; the 'handed over by' note changes every time.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

The analogy maps onto tracing like this:

| Courier world | Tracing world |
| --- | --- |
| Parcel | The request |
| Courier | A service |
| Tracking number | Trace ID |
| "Handed over by" note | Parent span ID |
| Slip | A request header |

**Where the analogy breaks:**

- A parcel is in one place at a time, but a service can call several others at once.
- The slip names the calling **operation** (a span), not the service as a whole.
- The slip holds no history. It names only the trace and the immediate caller.
- A real break is silent. The request succeeds and no courier complains.

#### Representational: the header on the wire

The slip has a standard form, defined by the W3C (a web standards organisation). It is an HTTP request header called `traceparent`:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-2222222222222222-01
             │  │                                │                │
             │  │                                │                └ trace flags
             │  │                                └ parent ID (the caller's span ID)
             │  └ trace ID
             └ version
```

The values are written in **hexadecimal** ("hex"), which uses sixteen symbols: `0`–`9` and `a`–`f`.

| Field | Length (hex characters) | Changes at each hop? |
| --- | --- | --- |
| Version | 2 | No (`00` today) |
| Trace ID | 32 | **No** |
| Parent ID | 16 | **Yes** |
| Trace flags | 2 | Normally carried along unchanged |

The standard fixes the trace ID at 16 bytes and the parent ID at 8 bytes, and forbids all zeros in either (one byte is two hex characters). A receiver that finds an invalid ID, such as all zeros, must ignore the header. [w3](https://www.w3.org/TR/2022/WD-trace-context-2-20220929/)[w3](https://www.w3.org/TR/trace-context/)

#### The two actions at each service

- **Extract:** read `traceparent` from the **incoming** request and keep its values in request-scoped context (the storage that belongs to this one request).
- **Inject:** write `traceparent` onto each **outgoing** request, using that context, with the parent ID replaced by **this service's own span ID**.

Tracing libraries usually do both for you. Here you only need to predict what they do.

#### Worked Example: four hops

To keep the IDs readable, each span ID below is one repeated digit, and there is one span per service. `T` stands for `4bf92f3577b34da6a3ce929d0e0e4736`.

```mermaid
sequenceDiagram
    participant G as gateway (span G)
    participant C as checkout (span C)
    participant P as payments (span P)
    participant L as ledger (span L)
    Note over G: No incoming header, so start trace T
    G->>C: traceparent 00-T-G-01
    Note over C: Extract trace T, parent G
    C->>P: traceparent 00-T-C-01
    Note over P: Extract trace T, parent C
    P->>L: traceparent 00-T-P-01
    Note over L: Extract trace T, parent P
```

**Step 1: `gateway` receives a browser request with no `traceparent`.** It creates trace ID `T`. Its span has no parent, so it is the root.  
*Why:* someone has to name the trace, and only a service that received no valid name should do so.

**Step 2: `gateway` injects.** It sends `00-T-1111111111111111-01`.  
*Why:* `checkout` needs to know the trace (`T`) and its caller (span `1111…`).

**Step 3: `checkout` extracts, then injects.** It records `T` with parent `1111…`. It sends `00-T-2222222222222222-01`.  
*Why:* for `payments`, the caller is `checkout`, so the parent ID must be replaced.

**Step 4: `payments` repeats the pattern.** It sends `00-T-3333333333333333-01`, and `ledger` records parent `3333…`.

The tracing backend (the system that receives, stores and draws spans) now has these records:

| Service | Trace ID | Own span ID | Parent span ID |
| --- | --- | --- | --- |
| gateway | T | `1111…` | none (root) |
| checkout | T | `2222…` | `1111…` |
| payments | T | `3333…` | `2222…` |
| ledger | T | `4444…` | `3333…` |

#### Abstract: the invariant

For every service that receives a valid header:

$$
\text{my trace ID} = \text{incoming trace ID}
$$

$$
\text{my parent span ID} = \text{incoming parent ID}
$$

$$
\text{outgoing parent ID} = \text{my own span ID}
$$

With no valid incoming header, the service starts a new trace.

#### Faded Example

> [!question] Fill in the blanks  
> `search-api` receives:
>
> `traceparent: 00-0af7651916cd43dd8448eb211c80319c-aaaaaaaaaaaaaaaa-00`
>
> Its own span ID is `bbbbbbbbbbbbbbbb`, and it calls `index`.
>
> 1. What parent span ID does `search-api` record?
> 2. What header does it send to `index`?

> [!check]- Answer & Why
>
> 1. `aaaaaaaaaaaaaaaa`, because the incoming parent ID names the caller.
> 2. `00-0af7651916cd43dd8448eb211c80319c-bbbbbbbbbbbbbbbb-00`
>
> The trace ID stays, because it is the same request. The parent ID becomes `search-api`'s own span ID, because `search-api` is now the caller. The flags stay `00`, and the header is **still sent**. The next section explains why.

---

### First-Principles Mechanism & Misconceptions

#### Why a header is needed at all

Each service sees only its own requests and shares no memory with the others. The one thing that certainly travels from caller to receiver is the request itself. So the link has to ride **inside the request**.

#### The sampled flag

Keeping every trace costs money and storage, so systems often **sample**: they keep only a chosen portion. The **sampled flag** tells the next service what the caller chose.

The two flag characters represent eight on/off switches, called bits. The sampled flag is the last switch.

| Flags | Sampled switch | Message to the receiver |
| --- | --- | --- |
| `01` | On | "I may have recorded this; consider recording too." |
| `00` | Off | "I probably did not record this." |

Three boundaries matter:

- The flags are recommendations from the caller, not strict rules. `01` does not guarantee that every span gets stored. [w3](https://www.w3.org/TR/trace-context/)
- `00` does **not** mean "stop propagating." Downstream services still need the trace ID and the flag itself.
- A newer revision of the standard (Level 2) adds a "random trace ID" flag. A value of `03` therefore still has the sampled switch on, so software should test that switch rather than compare the whole field with `01`. [w3](https://www.w3.org/TR/2024/CRD-trace-context-2-20240328/)

#### Misconception 1: "The backend works out parentage from timestamps"

> [!question] Predict  
> Two customers check out at nearly the same moment. Which `checkout` span called this `payments` span?
>
| Span | Start (ms) | End (ms) |
| --- | --- | --- |
| checkout, request A | 100 | 400 |
| checkout, request B | 102 | 420 |
| payments, unknown | 110 | 390 |

> [!check]- Answer & Why  
> **You cannot tell.** Both `checkout` spans fully surround the `payments` span.
>
> **Refute:** overlapping times show only that two things happened during the same period, not that one caused the other. A busy service has many such overlaps. Parallel calls can also make one sibling's time surround another's. Machine clocks can disagree slightly, so a real child may even appear to start before its parent.
>
> **Repair:** parentage is **written down, not guessed**. The caller puts its span ID in the header, and the receiver copies it into its parent field. Times tell you how long and in what order (within the limits of the clocks); IDs tell you who called whom.

#### Misconception 2: "Every service should create its own trace ID"

> [!question] Predict  
> All four services in the worked example create a fresh trace ID for every request. How many traces does one checkout produce?

> [!check]- Answer & Why  
> **Four traces, each holding one span.**
>
> **Refute:** the trace ID is the only field saying "these spans belong to the same request." With four values, nothing groups them.
>
> **Repair:** every service creates its own **span** ID. Only a service that receives no valid header creates a **trace** ID.

---

### Contrasting Cases

In each case below, only `checkout` behaves differently. `T` is the original trace and `U` is a new one.

```text
A. Correct          B. No inject        C. No extract       D. Copies header
   (healthy)           (drops it)          (starts new)        unchanged

   Trace T             Trace T             Trace T             Trace T
   G                   G                   G                   G
   └─ C                └─ C                                    ├─ C
      └─ P                                 Trace U             └─ P
         └─ L          Trace U             C                      └─ L
                       P                   └─ P
                       └─ L                   └─ L
```

| Case | What `checkout` does | Where the damage appears |
| --- | --- | --- |
| A | Extracts, then injects its own span ID | Nowhere |
| B | Extracts, but sends no header | Split **below** `checkout` |
| C | Ignores the incoming header, then injects its new trace | Split **above** `checkout` |
| D (non-example) | Passes the incoming header straight through | No split, but the **tree is wrong** |

Case B produces the opening mystery. `checkout` has an unaccounted gap, and `payments` appears as a root elsewhere.

Case D is the subtle one. Copying a value unchanged is correct for a **request ID** (ch02.it02), so it feels right. But the parent ID still says `gateway`, so `payments` appears as `checkout`'s sibling when it is really its child.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A service receives `00-<T>-7777777777777777-01`. Its span ID is `8888888888888888`. State the trace ID and parent it records, and the header it sends next. Then name the two actions involved.

> [!check]- Answer & Why  
> It records trace `<T>` with parent `7777777777777777`, and sends `00-<T>-8888888888888888-01`.
>
> Reading the incoming header is **extract**; writing the outgoing one is **inject**. The trace ID is kept to group the request, and the parent ID is replaced so the next service names the correct caller.

> [!question] 2. Discrimination  
> `orders` calls `stock`, which calls `warehouse`.
>
> - Bug X: `stock` forwards its incoming header unchanged.
> - Bug Y: `stock` sends no header.
>
> Which bug creates two traces? What does the other create? Does either answer change if the incoming flags are `00`, assuming spans are still recorded here?

> [!check]- Answer & Why  
> **Bug Y** creates two traces, because `warehouse` has no trace ID to reuse and starts one.
>
> **Bug X** keeps one trace, but `warehouse` appears under `orders`, beside `stock`, because the parent ID was never replaced.
>
> The flags do not change either shape. They concern whether to record, while the trace ID and parent ID determine the links. In real operation, `00` may mean you see no stored trace at all.

> [!question] 3. Novel transfer  
> `photo-api` calls two services at once. It calls `resize` directly. It calls `moderation` through a new **proxy** (a go-between program that passes requests on). The proxy deletes every header not on its approved list, and `traceparent` is not listed. `moderation` then calls `classifier`. All services except the proxy record spans.
>
> Draw the resulting trace or traces. Will users see errors?

> [!check]- Answer & Why
>
> 
>
```text
Trace T                 Trace U
photo-api               moderation
└─ resize               └─ classifier
```
>
> `resize` gets the header directly, so it stays joined. The proxy removes it before `moderation`, which therefore starts trace `U` and correctly passes `U` on to `classifier`.
>
> Users see no error from this, since a missing `traceparent` does not stop the request. It is a silent failure of **visibility**. The repair is to let `traceparent` through the proxy. Changing `moderation` would not help, because it never received the header.

> [!question] 4. Spiral link: request ID and `traceparent`  
> Both ride in request headers. Which part of `traceparent` behaves like a request ID, which part does not, and what does the difference buy you?

> [!check]- Answer & Why  
> The **trace ID** behaves like a request ID: it is created once and carried unchanged, so records from one request can be grouped.
>
> The **parent ID** is rewritten at every hop. That turns a flat group into a **tree** showing who called whom, which grouping by a request ID alone cannot show.

---

### Retention Anchors

**Primitives**

- `traceparent` = version, trace ID, parent ID, flags.
- **Extract** reads the incoming header. **Inject** writes the outgoing one.
- **Sampled flag:** the caller's recording recommendation.

**Causal edges**

- Same trace ID → spans are grouped.
- Own span ID injected as parent ID → correct tree.
- No valid header extracted → new trace.
- No header injected → split below that service.
- Header copied unchanged → one trace, wrong parent.

**Refuted**

- ~~The backend infers parents from timestamps.~~ Parent IDs are written explicitly.
- ~~Each service creates its own trace ID.~~ Each creates its own **span** ID; the trace ID travels.
