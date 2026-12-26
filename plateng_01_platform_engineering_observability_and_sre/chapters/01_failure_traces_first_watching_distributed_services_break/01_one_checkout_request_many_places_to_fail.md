## One Checkout Request, Many Places to Fail

### Advance Organizer

In the worked cases on latency percentiles and the slow tail, you measured how long requests take and saw that the slowest ones hide behind a healthy-looking average. Here you open up **one** request and see where that time goes.

In a production system, pressing "Pay" usually sets off work in several programs, each asking another for an answer. An error on the screen may start in any of them. This unit gives you a way to predict **what the user sees** from **what each hop does**.

| Term | Plain meaning |
| --- | --- |
| **Client** | The program sending a request, such as a shopping app on a phone |
| **Service** | A running program that answers requests over a network |
| **Gateway** | The front-door service that receives outside requests and forwards them inward |
| **Database** | A program that stores records and answers questions about them |
| **Third-party API** | A service run by another company, with a defined set of requests it accepts, such as a payment processor |
| **Hop** | One step where a program sends a request to another and waits |
| **ms** | Millisecond, one thousandth of a second |
| **Status code** | A number in a web reply that summarizes the outcome, such as `200` for success |

> [!question] Entry Prediction  
> All services of an online shop report "healthy". The checkout service waits **at most 2,000 ms** for the payment API. On one request, the payment API takes **2,500 ms** and does charge the card. Everything else is fast: gateway 10 ms, checkout's own work 20 ms, database 30 ms.
>
> Commit to an answer: (a) What does the user see? (b) After how long? (c) Was the card charged?

> [!check]- Answer & Why  
> (a) An error. (b) After about 2,060 ms (10 + 20 + 30 + 2,000). (c) **Yes.**
>
> Checkout stopped waiting at its own limit and reported failure. Its decision to stop listening did not stop the payment API from working. The user sees an error for a payment that went through.

### Intuition to Formalism

#### Concrete: the shop's request path


```mermaid
flowchart LR
    U[User app] --> G[Gateway]
    G --> C[Checkout service]
    C -->|1. save order| D[(Database)]
    C -->|2. charge card| P[Payment API, another company]
```

This is a **service call chain**: each program calls the next and waits for its reply. The one asking is the **caller**, and the one answering is the **callee**.

A **dependency** is a callee whose answer the caller needs, or uses, to build its own answer. Here checkout depends on the database and the payment API. The gateway depends on checkout, so it also depends *indirectly* on everything checkout needs.

Each caller sets a **timeout**: the longest it will wait for a reply before giving up and treating the call as failed.

| Caller | Waits for | Timeout | Usual reply time |
| --- | --- | --- | --- |
| Gateway | Checkout | 3,000 ms | 450 ms |
| Checkout | Database | 1,000 ms | 30 ms |
| Checkout | Payment API | 2,000 ms | 400 ms |

The gateway spends 10 ms on its own work and checkout spends 20 ms. On a healthy request the user waits 10 + 20 + 30 + 400 = **460 ms**. Network travel is counted inside each reply time.

An **error response** is a reply that does arrive and says the call failed. In HTTP, the request-and-reply format of the web, codes from 500 to 599 report a failure on the server side. This shop's code follows these rules:

- If a needed call returns an error, checkout replies `500` ("I hit an error") and makes no further calls.
- If a needed call times out, checkout replies `504` ("I gave up waiting") and makes no further calls.
- The gateway passes checkout's reply to the user. If none arrives within 3,000 ms, it sends its own `504`.

These are this shop's choices. Other systems map failures to codes differently.

#### Worked Example: the slow payment, step by step

| Clock | Event | Why |
| --- | --- | --- |
| 0 ms | Request reaches the gateway | The user is now waiting |
| 10 ms | Gateway calls checkout | Its 3,000 ms timer starts |
| 30 ms | Checkout calls the database | Its own 20 ms of work is done |
| 60 ms | Database replies, checkout calls payment | Calls happen **one after another**, so times add |
| 2,060 ms | Checkout gives up and replies `504` | 2,000 ms have passed since the payment call began |
| 2,060 ms | Gateway passes `504` to the user | It waited only 2,050 ms, inside its 3,000 ms limit |
| 2,560 ms | Payment API finishes charging | It started at 60 ms and needed 2,500 ms. Nobody is listening |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" role="img" aria-label="Timeline showing checkout giving up at 2,060 milliseconds while the payment API keeps working until it charges the card at 2,560 milliseconds">  
<title>Slow payment timeline (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="16" y="20" font-size="14" font-weight="bold">The caller stops waiting; the callee keeps working (svg_diagram)</text>  
<text x="16" y="65">Gateway</text>  
<text x="16" y="101">Checkout</text>  
<text x="16" y="137">Database</text>  
<text x="16" y="173">Payment API</text>  
<rect x="152" y="50" width="410" height="22" fill="`#a9c3ec`" />  
<text x="357" y="65" text-anchor="middle">waits for checkout</text>  
<rect x="152" y="86" width="410" height="22" fill="`#bfdcae`" />  
<text x="357" y="101" text-anchor="middle">works, then waits</text>  
<rect x="156" y="122" width="6" height="22" fill="`#444444`" />  
<text x="170" y="137">30 ms</text>  
<rect x="162" y="158" width="400" height="22" fill="`#f4cd85`" />  
<text x="362" y="173" text-anchor="middle">caller is listening</text>  
<rect x="562" y="158" width="100" height="22" fill="`#eb9588`" />  
<text x="612" y="173" text-anchor="middle">nobody listening</text>  
<line x1="562" y1="40" x2="562" y2="230" stroke="`#111111`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="556" y="40" text-anchor="end">checkout gives up: 2,060 ms</text>  
<circle cx="662" cy="169" r="6" fill="`#a30000`" />  
<text x="668" y="204" text-anchor="end">card charged: 2,560 ms</text>  
<line x1="150" y1="248" x2="670" y2="248" stroke="`#111111`" />  
<path d="M150 244v8M250 244v8M350 244v8M450 244v8M550 244v8M650 244v8" stroke="`#111111`" />  
<g text-anchor="middle">  
<text x="150" y="266">0</text>  
<text x="250" y="266">500</text>  
<text x="350" y="266">1,000</text>  
<text x="450" y="266">1,500</text>  
<text x="550" y="266">2,000</text>  
<text x="650" y="266">2,500</text>  
<text x="410" y="284">milliseconds since the request arrived</text>  
</g>  
</g>  
</svg>

#### Representational: what one hop does, what the user gets

| Behavior of one hop | Reply to user | User waits | Card charged? |
| --- | --- | --- | --- |
| All normal | `200`, order confirmed | 460 ms | Yes |
| Database returns an error after 5 ms | `500`, error page | 35 ms | No, payment was never called |
| Payment slow: 1,500 ms | `200`, order confirmed | 1,560 ms | Yes |
| Payment returns an error after 100 ms | `500`, error page | 160 ms | Check what the provider's documentation promises |
| Payment slow: 2,500 ms | `504`, error page | 2,060 ms | Yes here, but checkout cannot know it |

Slow and failed are different things until a timeout is crossed. At 1,500 ms the user is merely annoyed. Past 2,000 ms, slowness **becomes** an error. Note also that an error can arrive much faster than a success.

#### Abstract: the invariant rule

For each call, let $t_i$ be the callee's reply time and $T_i$ the caller's timeout. If there is no reply at all, treat $t_i$ as endless. The caller waits:

$$
w_i = \min(t_i, T_i)
$$

With calls made one after another, checkout's total time $C$ is its own work $o$ plus every wait it actually performs:

$$
C = o + \sum_i w_i
$$

The outer caller applies the same rule to $C$. If $C$ is longer than the gateway's timeout, the gateway gives up first, whatever checkout does later.

So to predict an outcome, walk the chain in order and ask at each hop: **success, error, or no reply in time?** Then ask whether the caller above is still waiting.

> [!question] Faded Example 1: the database gives no reply  
> The database accepts the request but never answers. Step 1: the gateway calls checkout at 10 ms. Step 2: checkout calls the database at 30 ms.
>
> Finish it: when does checkout give up, what does the user see, is the card charged, and was the order saved?

> [!check]- Answer & Why  
> Checkout gives up at 30 + 1,000 = **1,030 ms** and replies `504`, which the gateway passes on. The card is **not charged**, because checkout stops before calling payment.
>
> Whether the order was saved is **unknown**. The database may have saved it and failed only to reply. No reply tells you nothing about how far the work got.

> [!question] Faded Example 2: every inner timeout is respected  
> Suppose the gateway timeout were **2,500 ms**. The database replies in 800 ms and the payment API in 1,900 ms. Checkout is not built to stop when its caller leaves. What happens?

> [!check]- Answer & Why  
> Neither inner timeout fires, since 800 < 1,000 and 1,900 < 2,000. But $C = 20 + 800 + 1{,}900 = 2{,}720$ ms, which is longer than 2,500.
>
> The user gets `504` from the gateway at **2,510 ms**. Checkout carries on, receives payment success at **2,730 ms**, and the card is charged. Each call looked acceptable on its own, but the sum did not fit inside the outer limit.

### First-Principles Mechanism & Misconceptions

#### Why a timeout cannot tell you what happened

A caller only knows what comes back to it. When nothing comes back, these situations look identical:

| What really happened | Was the work done? |
| --- | --- |
| The request never reached the callee | No |
| The callee is still working | Not yet, but it may be |
| The callee finished and the reply was lost or late | Yes |

A timeout is still necessary. Without one, a hop that never replies can leave its caller, and everyone above it, waiting indefinitely. A timeout turns "no answer" into a definite decision within a known time. It does **not** prove the work failed, and it does not by itself cancel the work.

#### Boundary conditions

- **Required versus optional dependency.** Checkout cannot finish without payment. It could be written to finish without a "you may also like" service. An optional callee's failure need not fail the request, but waiting for it still costs time.
- **Do the timeouts fit?** The shop's original settings allow 20 + 1,000 + 2,000 = **3,020 ms** inside a 3,000 ms gateway limit. A narrow window exists where the gateway gives up while checkout is still within its own limits.
- **Do not add percentiles.** You can add the times of one request's hops. Adding each hop's p99 does not give the chain's p99, because the slow cases need not fall on the same requests.

#### Misconception 1: "If every service is running, every request succeeds"

> [!question] Predict  
> Every instance passes its health endpoint. Checkout's health endpoint replies "OK" whenever checkout itself can answer. The payment API accepts requests but sends no reply. What fraction of checkouts that reach the payment step succeed?

> [!check]- Answer & Why  
> **None**, for as long as this lasts. Each one ends in `504` after the payment timeout.
>
> **Refute:** "Running" describes a process. "Succeeds" describes a complete trip through every required hop, within every time limit.
>
> **Repair:** Judge the service by the outcomes of real requests. Health endpoints answer narrower questions. A failed liveness check restarts checkout, which cannot make another company's API reply. A readiness check that tests a shared dependency could mark every checkout instance unready at once, so whether to include it is a design decision.

The repaired rule: **a request succeeds only if every required call succeeds in time.** So the chain's success ratio, measured over the same requests, cannot be higher than that of its weakest required dependency. If required hops fail independently (an assumption to check), their success ratios multiply: three hops at 99.9% each give $0.999^3 \approx 99.70\%$.

#### Misconception 2: "Hardening against attackers is the same job as keeping it reliable"

A **reliability fault** is the system failing to do its job: legitimate requests get wrong answers, errors, or answers too late. It needs no attacker. A **security incident** is someone accessing, changing or disrupting something in violation of the rules about who may do what.

> [!question] Predict  
> A team makes checkout very hard to break into. Separately, another service answers every request correctly in 50 ms, but lets any logged-in user read anyone's order history. Is the first one now reliable? Would the second one's success ratio and latency reveal its problem?

> [!check]- Answer & Why  
> **No, and no.**
>
> **Refute:** The hardened checkout still fails every purchase if its database stops replying. The leaking service can show perfect success ratio and latency while private data walks out.
>
> **Repair:** Ask two separate questions. Reliability: "Did legitimate users get correct answers in acceptable time?" Security: "Did anyone do something they were not allowed to do?" One event can be both, such as an attacker flooding the gateway until real checkouts fail.

This course handles the first question. Controlling who is allowed to do what, and breaking out of isolated environments, belong to SecEng 04. Reconstructing an attacker's sequence of actions belongs to SecEng 05.

### Contrasting Cases

All cases use the original 3,000 ms gateway timeout.

| Case | What a hop does | User sees | Classification |
| --- | --- | --- | --- |
| **A: fast error** | Payment returns an error in 100 ms | Error at 160 ms | Reliability fault |
| **B: no reply** | Payment never answers | Error at 2,060 ms, charge status unknown to the shop | Reliability fault |
| **C: optional hop fails** | A suggestions service, called after payment with a 300 ms timeout, never answers | Confirmation at 760 ms, without suggestions | A feature is degraded, but checkout succeeds |
| **Non-example** | Payment promptly answers "card declined" | "Card declined" | Neither: the system correctly did its job |

A and B both end in an error page, yet the user waits about 13 times longer in B, and the shop knows less afterward. C shows that a failure inside the chain need not reach the user as a failure. The non-example shows that an unwelcome answer is not automatically a broken system.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a caller that times out not conclude that the work was not done?

> [!check]- Answer & Why  
> It observes only the absence of a reply. That is consistent with a request that never arrived, one still being processed, and one completed whose reply was lost or late. Stopping the wait does not by itself stop or undo the callee's work.

> [!question] 2. Discrimination  
> Classify each as reliability fault, security incident, both, or neither:
>
> 1. A database starts taking 8 s to reply and checkouts fail.
> 2. Someone uses a stolen password to download all orders, and the service stays fast.
> 3. An attacker floods the gateway and real checkouts fail.
> 4. A customer's card is declined for lack of funds, and the app says so promptly.

> [!check]- Answer & Why
>
> 1. **Reliability fault.** Legitimate requests fail, and nothing indicates anyone broke a rule.
> 2. **Security incident.** A rule about access was violated, although speed and success look normal.
> 3. **Both.** Someone is acting against the rules, and legitimate users are not being served.
> 4. **Neither.** The system gave a correct and timely answer.

> [!question] 3. Novel transfer  
> A food delivery app has this chain. The gateway (own work 10 ms, timeout 4,000 ms) calls the order service (own work 50 ms). The order service then calls, in order:
>
> - its database: required, timeout 1,000 ms, replies in 200 ms
> - a third-party maps API: required, timeout 1,500 ms, gives no reply
> - a notification service: optional, timeout 500 ms, replies in 100 ms
>
> A failed required call stops the request with an error. What does the user see, and when? What changes if the maps API is made optional?

> [!check]- Answer & Why  
> **As given:** an error at 10 + 50 + 200 + 1,500 = **1,760 ms**. The maps call times out, so the notification service is never called. The gateway's 4,000 ms limit is not reached.
>
> **Maps optional:** the order service gives up on maps after 1,500 ms, continues, and calls notifications. The user gets success at 10 + 50 + 200 + 1,500 + 100 = **1,860 ms**, without whatever the map provided, such as an arrival estimate. Making it optional prevents the error but not the delay.

> [!question] 4. Spiral link: percentiles meet timeouts  
> In the last 1,000 payment calls, p95 reply time was 800 ms and p99 was 2,500 ms (position-in-sorted-list definition: positions 950 and 990). The timeout is 2,000 ms.
>
> What range of calls timed out? If the next 20,000 checkouts behave the same way, with a 99.5% success target, can these timeouts alone use up the error budget?

> [!check]- Answer & Why  
> Position 990 onward took at least 2,500 ms: that is 11 calls, so **at least 1.1%** timed out. Positions 1 to 950 took at most 800 ms, so no more than 50 calls, or **at most 5%**, timed out.
>
> The error budget is $(1 - 0.995) \times 20{,}000 = 100$ failed requests. Even the lower bound gives $0.011 \times 20{,}000 = 220$ failures, which is **2.2 times the budget**.
>
> A timeout converts the slow tail beyond it into failures. A tail you once read as "a few slow requests" now counts directly against the success target.

### Retention Anchors

**Primitives**

- **Call chain:** caller waits on callee, hop after hop.
- **Dependency:** a callee the caller needs or uses; it can be required or optional.
- **Timeout:** the longest a caller will wait.
- **Error response:** a reply that arrives and reports failure.
- **Reliability fault:** the system fails its legitimate users.
- **Security incident:** someone violates the rules of access or use.

**Causal edges**

- Sequential calls → waiting times add.
- Reply slower than the timeout → slowness becomes an error.
- Required call fails → the request fails.
- Caller gives up → the callee may still finish → outcome unknown to the caller.
- Outer timeout shorter than the inner work → the user gets an error even if every inner call is within its limit.

**Refuted**

- "Everything is running, so requests succeed." Running is not the same as replying correctly and in time.
- "Secure means reliable." They answer different questions, and either can fail alone.
