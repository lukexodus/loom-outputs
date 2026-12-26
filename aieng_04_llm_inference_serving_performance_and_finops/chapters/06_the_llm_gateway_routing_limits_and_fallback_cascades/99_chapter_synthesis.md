## Chapter 6 Synthesis: The LLM Gateway: Routing, Limits, and Fallback Cascades

### Cross-Unit Mental Model Map

Read this from top to bottom as the life of one request. The arrows that loop back show how one failure can change what happens to later requests.

```mermaid
flowchart TD
    A["Caller request"] --> B["Gateway identifies tenant and app"]
    B --> C{"Does every token bucket have enough?"}
    C -->|No| C1["Reject with retry-after, deduct nothing"]
    C -->|Yes| D["Routing rule picks a model tier"]
    D --> E{"Is the backend's circuit breaker open?"}
    E -->|Yes| F{"Eligible fallback link and time left?"}
    E -->|No, or half-open probe| G["Pick replica by outstanding work"]
    F -->|Yes| E
    F -->|No| Z["Valid saved reply, or honest failure"]
    G --> H["Phase timeouts watch the stream"]
    H -->|Error or timer fires| I["Cancel, release ledger, record health result"]
    I -->|Failure rate trips| E
    I -->|Retryable, nothing delivered, budget left| R["Retry with backoff and jitter"]
    R --> E
    I -->|Retries used up, nothing delivered| F
    I -->|Partial output already delivered| M["Mark incomplete or visibly restart"]
    H -->|Generation completes| J{"Automatic check passes?"}
    J -->|Yes, or no check needed| K["Return the answer"]
    J -->|No, first failure| L["Escalate once to a larger tier"]
    L --> E
    C1 --> N["Unified usage log: tenant, cost, TTFT, TPOT, outcome"]
    K --> N
    M --> N
    Z --> N
    N -.->|Measurements tune| C
    N -.->|Measurements tune| H
    N -.->|Measurements tune| D
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Request limit** vs **model-token limit** | You need to cap how often calls start | Request sizes vary widely | A few huge requests pass the request limit and consume the capacity |
| **Rate limit** vs **load balancing** | Deciding *whether* a tenant may send | Deciding *where* an admitted request runs | Traffic is within quota but piles up on one replica |
| **First-token timeout** vs **idle timeout** | Nothing has arrived yet | Output started and then stopped moving | A long prefill limit lets mid-stream stalls hang, or a short idle limit cancels healthy prefills |
| **Idle timeout** vs **overall deadline** | Detecting a stall | Capping total time, even if tokens keep arriving | A slow but steady stream never ends |
| **Retry** vs **circuit breaker** | A failure is brief and random | A backend keeps failing across many requests | Every new request pays for the same outage |
| **Retry** vs **fallback** | The same target may succeed soon | This target is unlikely to serve you in time | The deadline is spent on a backend that is down |
| **Escalation** vs **fallback** | An answer arrived but failed the quality check | The model is unavailable or too slow | Quality failures open breakers, or outages get sent to costly tiers for no reason |
| **Routing rule** vs **load-balancing policy** | Choosing the capability and price tier | Choosing a replica that serves that tier | A "cheaper model" rule is expected to fix a queueing problem |
| **Cancel sent** vs **work stopped** | You stopped waiting for the answer | Server telemetry confirms decode ended | Abandoned requests keep holding KV cache |

### Interleaved Practice Set

Try each problem before opening the answer.

> [!question] Problem 1: The cached replica  
> A request has an 8,000-token prompt. Replica A already caches 6,000 of those tokens but has 30,000 uncached tokens pending. Replica B has no cached prefix and 4,000 tokens pending. Each replica prefills 5,000 tokens/s. The first-token timeout is 5 s.
>
> Which replica should get the request? What could go wrong with the other choice?

> [!check]- Answer & Why
>
| Replica | Tokens to get through | Predicted prefill wait |
| --- | --- | --- |
| A | 30,000 + 2,000 = 32,000 | 6.4 s |
| B | 4,000 + 8,000 = 12,000 | 2.4 s |
>
> **Choose B.** A's cache saves 6,000 tokens of work, but its queue costs far more than that.
>
> Sending the request to A would probably trigger the 5 s first-token timeout, even though A may be healthy. That can cause a retry (more load) and a failure counted against A's breaker. A placement mistake can therefore look like a backend fault.
>
> Charge B's ledger at dispatch, and release the charge however the request ends. If preemptions are rising, also check KV bytes, because a pending-token count does not balance memory.

> [!question] Problem 2: The impatient client  
> A tenant has two buckets:
>
| Bucket | Current level | Refill rate | This request needs |
| --- | --- | --- | --- |
| Model tokens (capacity 20,000) | 3,000 | 500 tokens/s | 9,000 |
| Requests (capacity 10) | 0.4 | 1/s | 1 |
>
> The client library makes 3 immediate retries, and the application around it retries the whole call 2 times.
>
> 1. What retry-after should the gateway return?
> 2. How many attempts can one user action create?
> 3. Should these rejections open a circuit breaker or trigger fallback?

> [!check]- Answer & Why
>
> 1. The token wait is (9,000 − 3,000) / 500 = **12 s**. The request wait is (1 − 0.4) / 1 = 0.6 s. Return the longer one, **12 s**. Nothing is deducted from either bucket.
> 2. (3 + 1) × (2 + 1) = **12 attempts**. Immediate retries are all likely to be rejected.
> 3. **Neither.** The rejection says the tenant is over its limit, not that a backend is unhealthy. Falling back to get around it would defeat the limit.
>
> **Fix:** give retries one owner, wait at least 12 s plus jitter, and stop if nobody will still be waiting. Retry-after does not reserve a slot, so other traffic may use the refill first.

> [!question] Problem 3: The cheap cascade  
> A small-tier attempt costs $0.002, its check costs $0.0005, and a large-tier attempt costs $0.010. The escalation rate is 30%.
>
> A small attempt plus check takes 1.7 s. A large attempt takes 3.5 s. The SLO says 95% of requests must finish within 4 s.
>
> Is this cascade a good design? Some timed-out rows in the usage log have no usage data. What does that change?

> [!check]- Answer & Why  
> **Cost:** blended cost = 0.002 + 0.0005 + 0.30 × 0.010 = **$0.0055** per request, which is 45% below always using the large tier. The break-even escalation rate is 1 − 0.0025 / 0.010 = 75%.
>
> **Latency:** an escalated request takes 1.7 + 3.5 = **5.2 s**. With 30% escalating, at most 70% can finish within 4 s, so the cascade **fails the SLO**.
>
> **Missing usage:** the real spend can only be known to be at least what was recorded. Treat $0.0055, if it came from these logs, as a lower bound, and recheck the savings once usage is complete.
>
> **Next step:** look for a property known *before* generation that predicts failure, and route those requests straight to the large tier. Then measure quality, latency and escalation rate again.

> [!question] Problem 4: The frozen stream  
> A caller has received 40 tokens when the stream stops and the idle timeout fires. The response status was 200.
>
> The breaker needs at least 20 results and a 50% failure rate to open. Its window showed 12 failures out of 16, including this one. The next 4 results are 1 failure and 3 successes.
>
> What happens to this request, and what happens to the breaker?

> [!check]- Answer & Why  
> **This request:**
>
> - Cancel it, and use server telemetry to confirm that decoding stopped.
> - Do not silently splice in another model's stream. Mark the answer incomplete, or restart it visibly.
> - Log `outcome` as incomplete despite the 200. If usage is missing, its cost is a lower bound.
>
> **The breaker:**
>
> - At 12/16 the failure rate is 75%, but there are too few results, so it stays **closed**.
> - At 20 results it has 13 failures, or 65%. Both conditions are met, so it **opens**.
> - New requests then go to the fallback chain at once. After the cooldown, half-open probes test the backend.

### Novel Transfer Challenge

> [!question] Live translation at a conference  
> A service translates speakers sentence by sentence and reads each translation aloud into listeners' earpieces. A translation is useless if it has not **finished** within 6 s.
>
> - General talks send 50 sentences/s. Each normally completes in 1.5 s.
> - The application replays a failed sentence once. Its SDK retries twice. The gateway also retries twice.
> - The gateway's first-token timeout is 2 s.
> - A fallback model completes a sentence in 1.5 s. Its token bucket has capacity 12,000 and refills at 6,000 tokens/s. Each sentence costs 150 tokens.
> - A separate, small medical workshop uses the same primary. The fallback **fails** the quality gate for medical translation.
>
> The primary backend suddenly stops returning first tokens. Predict what breaks, then redesign the response.

> [!check]- Answer & Why  
> **What breaks**
>
> - One sentence can create up to 2 × 3 × 3 = **18 backend attempts**.
> - Three gateway attempts at 2 s each use the whole **6 s** before fallback is tried, even without backoff.
> - In-flight work grows. Normally $L = \lambda W = 50 × 1.5 = 75$. If each sentence stays 6 s, $L = 300$.
>
> **Redesign**
>
> - Let **one layer** (the gateway) own retries, under a small retry budget. Pass the 6 s deadline and cancellation down to the server.
> - Before the breaker opens, try the primary once (2 s), then the fallback (1.5 s). This takes about 3.5 s.
> - Once the breaker opens, go **straight to fallback**, which takes about 1.5 s. Half-open probes decide when the primary returns.
>
> **The hidden capacity problem**
>
> - The fallback receives 50 × 150 = 7,500 tokens/s but refills only 6,000 tokens/s.
> - A full bucket covers the 1,500 tokens/s gap for 12,000 / 1,500 = **8 s**.
> - After that, it can sustain 40 sentences/s, so about **20% are rejected**. Plan this in advance: decide which sessions get priority and tell the others translation is unavailable, or arrange more fallback capacity.
>
> **Medical workshop**
>
> - The fallback is not an eligible link. If no other link passes, announce an honest failure. A saved or generic sentence would be a false translation.
>
> **Partly spoken sentences**
>
> - Speech already played counts as **delivered**. Say that it was cut off, or audibly restart it. Do not switch models mid-sentence without telling the listener.
>
> **Log** which link served each sentence, why earlier links did not, and the outcome. Measure latency from the speaker's sentence arriving, including failed attempts.
