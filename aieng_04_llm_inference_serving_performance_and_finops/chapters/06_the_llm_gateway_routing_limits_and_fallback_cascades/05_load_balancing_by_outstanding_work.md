## Load Balancing by Outstanding Work

### Advance Organizer

**Goal.** Given several replicas (identical copies of the model server behind one address), pick the one that should receive the next request, and predict what that choice does to time to first token (TTFT).

**What you already have:**

- **Latency budgets (ch02.it08):** you can predict a request's TTFT before serving it from the work waiting ahead of it plus its own prefill time.
- **The gateway as control point (ch06.it01):** every request passes through the LLM gateway, so it can record what it sent to each replica and what has come back.

**When this procedure applies:** two or more replicas can serve the same request, and request sizes differ a lot, such as short chat turns mixed with very long documents.

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| Balancing policy | The rule that picks a replica |
| In flight (outstanding) | Sent to a replica and not yet finished |
| Pending prefill tokens | Prompt tokens sent to a replica whose first output token has not come back |
| Ledger | The gateway's running tally for each replica |

> [!question] Entry Prediction  
> There are two replicas, A and B. Each reads prompts (prefill) at 10,000 tokens/s and then writes one output token every 20 ms.
>
> A **60,000-token** prompt arrives at t = 0 and goes to A. Then a **1,000-token** prompt with 200 output tokens arrives every 0.5 s, five in total.
>
> 1. Under strict alternation (A, B, A, B, …), what is the TTFT of the request arriving at t = 1.0 s?
> 2. Does "send to the replica with the fewest unfinished requests" fix it? Ties go to A.

> [!check]- Answer & Why
>
> 1. **About 5.1 s.** The third request goes back to A. A is busy reading the giant prompt until t = 6.0 s, then needs 0.1 s for this one: 6.1 − 1.0 = 5.1 s. Its own work was only 0.1 s.
> 2. **No.** At t = 1.0 s, A holds 1 unfinished request and so does B, because B's short request is still writing output. The tie goes to A. Even if the tie went to B, the next arrival would see A = 1 and B = 2, pick A, and wait 4.6 s.
>
> The count says "one request each." The work behind those requests differs by a factor of 60 in prompt tokens.

### Conceptual Why + Worked Example

#### Why counting requests fails

**Round-robin** takes replicas in turn and looks at nothing else. **Least-outstanding-requests** picks the replica with the fewest requests in flight. It reacts to requests that finish early, but it still treats every request as one unit of load.

Picture two checkout lanes. Lane A has one shopper with one huge cart. Lane B has three shoppers with single items. A new shopper who counts heads joins Lane A and waits far longer.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![A new shopper chooses between a lane with one shopper and a huge cart and a lane with three shoppers holding one item each.](Attachments/ch06_it05_v1.png)
*Fewer customers does not mean less waiting work.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

In the mapping, lanes are replicas, carts are prompts and items are tokens. The analogy breaks in one important place: a cashier serves one shopper at a time, but a replica using continuous batching advances many requests together.

**Token-weighted outstanding work** gives each request a weight equal to the tokens it still needs processed. For prompt-reading work:

$$
\text{predicted TTFT} \approx \frac{\text{pending prefill tokens} + \text{new request's prompt tokens}}{\text{prefill rate}}
$$

This works because prefill time grows with the number of tokens to read. It is an estimate that ignores the first decode step and assumes prompts are read in arrival order.

#### Worked example: the setup

All numbers are assumed for illustration, not measured. The output lengths are 500 tokens for the giant and 200 for each short request.

#### Step 1: record what the gateway sees at each arrival

Each cell reads **(requests in flight, pending prefill tokens)**. The last two columns depend on earlier choices, so each policy builds its own history.

| Arrival t (s) | Least-requests sees A, B | Picks | Token-weighted sees A, B | Picks |
| --- | --- | --- | --- | --- |
| 0.0 (giant) | (0, 0), (0, 0) | A | (0, 0), (0, 0) | A |
| 0.5 | (1, 60k), (0, 0) | B | (1, 60k), (0, 0) | B |
| 1.0 | (1, 60k), (1, 0) | **A** (tie) | (1, 60k), (1, 0) | **B** |
| 1.5 | (2, 61k), (1, 0) | B | (1, 60k), (2, 0) | B |
| 2.0 | (2, 61k), (2, 0) | **A** (tie) | (1, 60k), (3, 0) | **B** |
| 2.5 | (3, 62k), (2, 0) | B | (1, 60k), (4, 0) | B |

Look at t = 2.0 s: both replicas hold **two requests**, yet A has 61,000 prompt tokens pending and B has none. This is the direct refutation of "equal request counts mean equal load."

In this trace, round-robin happens to make the same choices as least-requests.

#### Step 2: run the simulation

This script was run while writing the unit and reproduces the numbers below.

```python
RATE = 10_000   # prefill tokens per second, per replica
TPOT = 0.02     # seconds per output token after the first

# (arrival time s, prompt tokens, output tokens)
TRACE = [(0.0, 60_000, 500)] + [(t, 1_000, 200) for t in (0.5, 1.0, 1.5, 2.0, 2.5)]

def simulate(policy):
    free_at = {"A": 0.0, "B": 0.0}   # when each replica's prefill line is empty
    sent = []                        # (replica, prompt, first_token_at, done_at)
    ttfts = []
    for i, (now, prompt, output) in enumerate(TRACE):   # i counts arrivals
        requests = {"A": 0, "B": 0}
        tokens = {"A": 0, "B": 0}
        for rep, p, first, done in sent:
            if done > now:
                requests[rep] += 1   # still in flight
            if first > now:
                tokens[rep] += p     # prefill not finished
        if policy == "round_robin":
            rep = "AB"[i % 2]
        elif policy == "least_requests":
            rep = min(requests, key=requests.get)   # tie goes to A
        else:
            rep = min(tokens, key=tokens.get)       # tie goes to A
        first = max(now, free_at[rep]) + prompt / RATE
        free_at[rep] = first
        done = first + (output - 1) * TPOT
        sent.append((rep, prompt, first, done))
        ttfts.append((rep, round(first - now, 2)))
    return ttfts, round(max(s[3] for s in sent), 2)

for policy in ("round_robin", "least_requests", "least_tokens"):
    print(policy, *simulate(policy))
```

#### Step 3: read what users felt

TTFT histogram for the **five short requests**:

| TTFT bucket | Round-robin or least-requests | Token-weighted |
| --- | --- | --- |
| ≤ 0.25 s | 3 | 5 |
| 0.25 to 1 s | 0 | 0 |
| 1 to 5 s | 1 | 0 |
| 5 to 10 s | 1 | 0 |

The two humps in the middle column are two hidden populations: requests that avoided the giant and requests stuck behind it.

| Metric | Count-based | Token-weighted |
| --- | --- | --- |
| Short-request p50 TTFT (nearest rank) | 0.1 s | 0.1 s |
| Short-request p95 TTFT (nearest rank) | **5.1 s** | **0.1 s** |
| Short requests meeting TTFT ≤ 1 s | 3 of 5 (60%) | 5 of 5 (100%) |
| Output tokens/s over the whole run | 1,500 ÷ 15.98 ≈ 93.9 | ≈ 93.9 |

**Average tokens/s is identical** while p95 TTFT differs 51-fold. Throughput cannot tell you what a user waited for a first token.

**Unit economics:** the hardware spend for this window is the same under both policies. Counting only short requests, each SLO-meeting request costs 5 ÷ 3 ≈ 1.67 times as much under count-based routing.

#### Step 4: check KV memory too

Take a Llama-3.1-8B-shaped configuration: 32 layers, 8 key/value heads, head dimension 128, 2 bytes per element.

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes per token}
$$

| Request | Tokens held at full length | KV bytes |
| --- | --- | --- |
| Giant | 60,000 + 500 = 60,500 | 7.93 GB |
| Short | 1,000 + 200 = 1,200 | 0.157 GB |

One "request" can occupy about 50 times the cache of another. Token-weighted routing fixed TTFT here, but A still holds 7.93 GB against B's 0.79 GB (five shorts). A prefill ledger does not balance memory.

#### Step 5: keep the ledger correct

```mermaid
flowchart TD
    N["New request: count uncached prompt tokens"] --> P["Pick replica with smallest pending tokens plus new tokens"]
    P --> D["Dispatch: add tokens to ledger, add 1 to in-flight"]
    D --> F["First token returns: subtract its prefill tokens"]
    F --> E["Stream ends: subtract 1 from in-flight"]
    D -->|"error, timeout or cancel"| X["Release everything still charged"]
    F -->|"error, timeout or cancel"| X
```

Charging at dispatch matters because the very next arrival sees the new load immediately.

This ledger releases a prompt only at the first token, so it cannot see partial progress. At t = 1.0 s it says A has 60,000 tokens pending, although about 50,000 remain. That overestimates the wait, which is acceptable for ranking here but not exact.

**Link to continuous batching:** a long prefill can also stall decoding for other requests on the same replica. Keeping short requests away from it protects their TPOT as well. The script holds TPOT constant, so it does not show this effect.

### Faded Example

This adds **cache affinity**: cached prefix tokens skip prefill, so only **uncached** tokens count as new work.

The prefill rate is 10,000 tokens/s. A new 12,000-token prompt arrives. Replica A has 10,000 of those tokens cached in full blocks, and B has none.

| Replica | In flight | Pending uncached prefill tokens |
| --- | --- | --- |
| A | 5 | 9,000 |
| B | 2 | 3,000 |

> [!question] Fill the missing steps
>
> 1. New uncached tokens if sent to A: ____ ; if sent to B: ____
> 2. Total prefill tokens to get through: A = ____ ; B = ____
> 3. Predicted TTFT: A = ____ ; B = ____
> 4. Token-weighted picks ____ ; least-requests picks ____
> 5. How large must A's pending tokens grow before B is the better choice?

> [!check]- Answer & Why
>
> 1. A = 12,000 − 10,000 = **2,000**; B = **12,000**. Cached tokens create no prefill work.
> 2. A = 9,000 + 2,000 = **11,000**; B = 3,000 + 12,000 = **15,000**.
> 3. A = **1.1 s**; B = **1.5 s**.
> 4. Token-weighted picks **A**. Least-requests picks **B** (2 < 5), which adds 0.4 s of predicted TTFT.
> 5. Set the totals equal: pending + 2,000 = 15,000, so pending = **13,000**. Above that, B wins despite having no cache.
>
> A replica with more pending work can still be the faster choice. Compare the work **after adding this request**, not only the current backlog.

### Boundary Conditions & Failure Modes

#### Decode-heavy traffic

Pending prefill tokens drop to zero at the first token, even if thousands of output tokens remain. The llm-d project's [published configurations](https://llm-d.ai/blog/sticky-until-saturated-token-aware-routing) use token load (uncached prefill tokens in flight) for prefill-bound traffic and active request count for decode-bound traffic. Match the signal to the phase that is slow. [llm-d](https://llm-d.ai/blog/sticky-until-saturated-token-aware-routing)

#### Blended signals

A score can combine both. A [vLLM router pull request](https://github.com/vllm-project/router/pull/380) describes load as outstanding prefill tokens plus a fixed weight for each in-flight request. It also estimates prompt tokens as text bytes divided by 4 instead of tokenizing. I did not check whether it has been merged, so do not treat it as shipped behaviour. A byte-based estimate is also approximate. [github](https://github.com/vllm-project/router/pull/380)

#### Stale or partial information

- **Old metrics:** if routing relies on numbers collected periodically, many arrivals can all chase the replica that looked emptiest at the last reading. An [AIBrix pull request](https://github.com/vllm-project/aibrix/pull/2842) describes this behaviour with a stale free-KV-cache value. [github](https://github.com/vllm-project/aibrix/pull/2842)
- **Several gateway copies:** each one's private ledger misses what the others sent. **[Inference]** They need shared state or load reports from the replicas.
- **Leaked charges:** if a cancelled or timed-out request is never subtracted, its replica looks busy forever.

#### "Least request" may not check every replica

In Envoy, a widely used proxy, the least-request policy by default samples 2 random hosts and takes the one with fewer active requests. Its documentation notes that with only two hosts this default picks the busier one 25% of the time. Check the settings before assuming a full comparison. See the [Envoy reference](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/load_balancing_policies/least_request/v3/least_request.proto). [envoyproxy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/load_balancing_policies/least_request/v3/least_request.proto)

#### Other traps

- **The giant is not faster.** It still needs 6 s of prefill. Balancing only protects other requests from it.
- **Mixed percentiles can hide the gain.** Including the giant, p95 TTFT over all six requests is 6.0 s under every policy. Report workflow classes separately.
- **A full KV cache is invisible to a prefill ledger.** It can lead to preemption (swapping out or recomputing a request), which lengthens the tail.
- **Uniform requests gain little.** **[Inference]** When all requests are similar in size, counts are already a good stand-in for tokens.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Each replica prefills at 8,000 tokens/s. A new request has a 4,000-token prompt and 500 output tokens. Nothing is cached. The TTFT target for this request is 1.0 s. Round-robin's next turn is C.
>
| Replica | In flight | Pending prefill tokens |
| --- | --- | --- |
| A | 2 | 48,000 |
| B | 7 | 1,600 |
| C | 4 | 8,000 |
>
> 1. Which replica does each of the three policies pick, and what TTFT do you predict?
> 2. Now suppose 3,600 of the 4,000 tokens are cached on C only. Does the token-weighted choice change?
> 3. Ignore the cache again. B reports 0.4 GB of free KV cache and C reports 2 GB. Using 131,072 bytes per token, what do you do?

> [!check]- Answer & Why  
> **1.**
>
| Policy | Pick | Predicted TTFT |
| --- | --- | --- |
| Round-robin | C | (8,000 + 4,000) ÷ 8,000 = 1.5 s |
| Least-requests | A | (48,000 + 4,000) ÷ 8,000 = 6.5 s |
| Token-weighted | B | (1,600 + 4,000) ÷ 8,000 = 0.7 s |
>
> Only B meets 1.0 s. A has the fewest requests and the most work.
>
> **2.** C now totals 8,000 + 400 = 8,400, or 1.05 s. B remains better at 0.7 s. Affinity helps, but not enough to overcome C's backlog.
>
> **3.** Full length is 4,500 tokens × 131,072 bytes ≈ **0.59 GB**. That exceeds B's 0.4 GB, so B risks preemption as the request grows. It could escape if other requests finish first, but nothing shown guarantees that. The cautious choice is C, accepting a predicted 1.5 s and a missed target. The lowest prefill backlog does not prove the request fits.

> [!question] Transfer: diagnose from telemetry  
> A gateway routes on pending prefill tokens, with ties going to A. Prompts are about 200 tokens, outputs about 2,000, and replicas prefill at 10,000 tokens/s. The TPOT target is p95 ≤ 50 ms.
>
| Replica | Running | Waiting | Pending prefill tokens | p95 TPOT |
| --- | --- | --- | --- | --- |
| A | 60 | 0 | 0 | 90 ms |
| B | 6 | 0 | 400 | 25 ms |
>
> Where does the next request go? Why did this imbalance arise, and what would you change?

> [!check]- Answer & Why  
> **It goes to A**, because 0 is less than 400.
>
> **Why:** each prompt stays in the ledger for about 200 ÷ 10,000 = 0.02 s. Its decode lasts about 2,000 × 0.025 = 50 s even at B's faster rate. The signal is blind for nearly the whole request. Ledgers will often all read zero, and the tie rule then favours A.
>
> At full length, A's 60 requests would hold 60 × 2,200 × 131,072 bytes ≈ **17.3 GB** of KV cache.
>
> **Change:** route on requests in flight, or on estimated output tokens remaining. Counting requests sends the next one to B (6 < 60). Request counts work reasonably here because the sizes are similar and decode is the long phase. The estimate of remaining tokens is uncertain because output length is unknown in advance.
>
> **Verify:** compare per-replica running requests and p95 TPOT before and after. Existing streams on A do not move, so recovery comes only as they finish.

### Retention Anchors

**Decision triggers**

| What you observe | What to use or check |
| --- | --- |
| Similar-sized requests | A count-based policy is often enough |
| Long prompts, TTFT tail | Pending uncached prefill tokens |
| Long outputs, TPOT tail | Requests in flight or remaining output tokens |
| Prefix caching in use | Pending work plus **this request's uncached** tokens |
| Preemption count rising | KV bytes held per replica |

**Invariants**

- A request is not a fixed unit of work.
- Charge the ledger at dispatch, and release on every way a request can end.
- Predicted prefill wait = tokens to get through ÷ prefill rate.

**Common error traps**

- "Equal request counts mean equal load."
- "Average tokens/s is unchanged, so users saw no difference."
- "The token-weighted ledger also balances KV memory."
- "The replica holding the cached prefix is always the best choice."
