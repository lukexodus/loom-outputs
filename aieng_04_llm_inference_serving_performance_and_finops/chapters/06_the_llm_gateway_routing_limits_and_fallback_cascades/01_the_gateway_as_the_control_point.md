## The Gateway as the Control Point

*Assumptions for this unit: the API is a streaming, text-only chat API, and all prices and timings are made-up teaching numbers.*

### Advance Organizer

You can already read latency phases from timestamps, budget KV-cache memory and design for prefix reuse. Those skills look at one model server.

A real company usually has several apps (support chat, a coding agent, a nightly summarizer) calling several places that run models. Then someone asks, "Which app spent the money, and why was chat slow on Tuesday?" Unless one component sees every request, you have to piece the answer together from logs that may not agree.

That component is the **LLM gateway**: a service that all model requests pass through. It checks who is calling, decides where the request goes, and records what happened.

| Word | Plain meaning |
| --- | --- |
| **Client** | The app sending the request |
| **Backend** | Whatever actually runs the model: your own GPU replicas, or a company's paid API (a **provider**) |
| **Proxy** | A program that receives requests and forwards them onward |
| **API key** | A secret string the caller sends to identify itself |
| **Authentication** | Checking that key to find out who is calling |

> [!question] Entry Prediction  
> A team runs a simple proxy in front of its models. Its log shows:
>
> 
>
```
09:14:02  POST /v1/chat  200  4.1s
09:14:05  POST /v1/chat  200  4.1s
```
>
> Finance asks which request cost more. The on-call engineer asks which user stared at a blank screen longer. Can this log answer either question? Were these two requests probably alike? Commit to an answer.

> [!check]- Answer & Why  
> It answers neither. Cost depends on token counts, and the blank-screen wait is TTFT (time to first token). The log has neither one, and it doesn't even say who called. Matching status and duration tell you very little about whether two LLM requests were alike, as the next section shows.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the same two requests, logged by a gateway

Each request is one line of JSON (wrapped here for reading).

```
{"request_id":"r-01","app":"support-chat","ttft_ms":3100,"e2e_ms":4100,
 "in_uncached":8000,"in_cache_read":0,"out":101,"status":200}

{"request_id":"r-02","app":"support-chat","ttft_ms":300,"e2e_ms":4100,
 "in_uncached":500,"in_cache_read":1500,"out":101,"status":200}
```

**Worked example 1: where did the time go?** Rearrange E2E = TTFT + (output tokens − 1) × TPOT to get TPOT (time per output token):

$$
\text{TPOT}=\frac{\text{E2E}-\text{TTFT}}{\text{out}-1}
$$

- r-01: $(4100-3100)/100 = 10$ ms per token.
- r-02: $(4100-300)/100 = 38$ ms per token.
- Tokens per second over the whole request, for **both**: $101/4.1 \approx 24.6$.

The average rate is identical, yet r-01's user waited about ten times longer to see anything. r-01's time went **before** the first token (queue wait, or prefilling 8,000 uncached tokens). r-02's time went mostly into **decode**.

**Worked example 2: what did each cost?** Use these prices per million tokens: uncached input $2.00, cache read $0.20, cache write $2.50, output $8.00. With $U$ = uncached input, $R$ = cache read, $W$ = cache write and $O$ = output:

$$
\text{cost}=\frac{2.00U+0.20R+2.50W+8.00O}{1{,}000{,}000}
$$

Neither request wrote to the cache, so $W=0$.

- r-01: $(16{,}000+0+808)/10^6$ = **$0.016808**
- r-02: $(1{,}000+300+808)/10^6$ = **$0.002108**

r-01 cost about 8 times as much, because all of its prompt was billed at the full input price.

#### Representational: the path of one request

```mermaid
sequenceDiagram
    participant C as Client app
    participant G as Gateway
    participant B as Backend
    participant L as Usage log
    C->>G: API key, model alias, prompt
    Note over G: stamp t_received, assign request_id
    G->>G: Authenticate (key to tenant and app)
    alt key is not valid
        G-->>C: 401 unauthorized
        G->>L: one line, outcome = rejected
    else key is valid
        G->>G: Route (alias to backend, model, price)
        Note over G: stamp t_sent
        G->>B: forward with backend key and tenant cache salt
        B-->>G: first content token
        Note over G: stamp t_first
        G-->>C: relay first token
        B-->>G: remaining tokens and usage counts
        G-->>C: relay tokens
        Note over G: stamp t_end
        G->>L: one line (who, where, when, how much, outcome, cost)
    end
```

#### The routing table

In the diagram, "Route" is a dictionary lookup. The **routing table** maps the name a client asks for (an **alias**) to what actually serves it.

| Alias | Backend | Real model | Choosing a replica | Price row |
| --- | --- | --- | --- | --- |
| `chat-default` | own pool, 2 replicas | `open-8b` | prefix-hash affinity | internal rate A |
| `summarize` | own pool, 2 replicas | `open-8b` | prefix-hash affinity | internal rate A |
| `code-agent` | provider P | `vendor-large` | provider decides | P's list price |

Apps never name a server. To move `chat-default` elsewhere, you edit one row and redeploy no apps. For your own GPUs, the "price" is an internal rate you set from what the hardware costs you.

#### The unified usage log

A **unified usage log** has one line per request, with the same field names and meanings whichever backend served it. Group the fields by the question they answer:

| Question | Fields | Enables |
| --- | --- | --- |
| Who? | `request_id`, `tenant`, `app`, `workflow_id`, `workflow_class` | Cost per tenant and per workflow |
| Where? | `alias`, `backend`, `model`, `replica`, `prefix_hash` | Comparing backends and replicas, checking affinity |
| When? | `t_received`, `ms_to_dispatch`, `ttft_ms`, `e2e_ms` | Arrival rate, percentiles, gateway overhead |
| How much? | `in_uncached`, `in_cache_read`, `in_cache_write`, `out`, `max_tokens` | Cost, hit rate, length distributions |
| How did it end? | `status`, `outcome`, `usage_source` | Separating success, errors, cancellations and rejections |
| What did it cost? | `price_version`, `cost_usd` | Auditing a bill after prices change |

`workflow_id` ties together the many calls of one agent task. `usage_source` says whether the token counts were reported by the backend, estimated or missing. You can derive TPOT and total prompt tokens later, so you don't need to store them.

#### Abstract: the invariant

> **Every request that reaches the gateway produces exactly one log line, however it ends. Each field has one meaning across all backends, and every duration comes from the gateway's own clock.**

### First-Principles Mechanism & Misconceptions

#### Why the gateway is the right place

Identity, routing choice, timing and token usage meet in only one spot. The client doesn't know which replica served it. The backend sees the gateway's key, so it may not know which app or workflow called. A provider won't hand you its server logs. Requests rejected at the gateway never reach any backend at all.

#### Misconception: "A gateway is just a pass-through proxy"

> [!question] Predict  
> A proxy copies bytes in both directions without reading them. It timestamps the first byte coming back and calls that TTFT. It copies each backend's `input_tokens` or `prompt_tokens` number into a column named "prompt size." What goes wrong?

> [!check]- Answer & Why  
> **The timing is wrong.** A stream can open with headers or a setup message that contains no generated text. The first byte can therefore arrive before the first token, so the gateway must read the stream to find the first content token.
>
> **The token column is wrong too.** The two similar-looking fields don't mean the same thing, as shown below.

**Refute.** Usage reports differ between APIs. OpenAI-style responses use prompt_tokens and completion_tokens, with cached_tokens nested inside the prompt details. In Anthropic-style responses, input_tokens counts only what was neither read from nor written to the cache. So one request can be reported two ways: [docs.nvidia.com](https://docs.nvidia.com/aiperf/reference/vendor-usage-field-reference)[platform.minimax.io](https://platform.minimax.io/docs/api-reference/anthropic-api-compatible-cache.md)

|  | OpenAI-style | Anthropic-style |
| --- | --- | --- |
| Raw report | `prompt_tokens: 2000`, `cached_tokens: 1500` | `input_tokens: 500`, `cache_read_input_tokens: 1500`, `cache_creation_input_tokens: 0` |
| `in_uncached` | $2000-1500=500$ | $500$ |
| `in_cache_read` | $1500$ | $1500$ |
| True prompt size | $2000$ | $500+1500+0=2000$ |

Copying the headline field would record 2000 for one and 500 for the other. Field names and meanings can change, so check each provider's current documentation and test the translation.

**Repair.** A gateway reads and changes traffic. It:

- swaps the client's key for the backend's key, so apps never hold provider secrets;
- replaces the alias with the real model name;
- can cap `max_tokens` to protect the latency budget;
- attaches the tenant's cache salt on your own pool;
- asks for usage counts where needed. With OpenAI-style streaming, this is an `include_usage` option;
- translates each backend's report into your one set of fields.

#### Boundary conditions

**A cancelled request is not a free request.** If a stream is cut off, the final usage report may never arrive. Log `outcome: cancelled`, and mark the counts `estimated` or `missing`. Never write zero, because the backend may already have done the work. The HTTP status can still read 200, since it was sent when the stream began. That is why `outcome` is a separate field. [github](https://github.com/openai/openai-node/pull/1391/files)

**The gateway sees only the outside of the backend.** Its TTFT includes queue wait, prefill, the first token step and the network hop to the backend. It cannot split these apart by itself. For that you need backend metrics (running and waiting requests, queue time), matched by `request_id` or time window. Its TTFT also leaves out the network between gateway and user.

**The control point is also a risk.** Every request depends on it, so run several gateway replicas behind one address. Write log lines in the background so that logging doesn't hold up tokens, and track `ms_to_dispatch` to see the delay the gateway adds before forwarding.

#### Faded example: you finish the steps

> [!question] Normalize, time and price one line  
> An OpenAI-style backend reports `prompt_tokens: 12000`, `cached_tokens: 9000`, `completion_tokens: 401`. The gateway measured `ttft_ms: 900` and `e2e_ms: 8900`. Use the prices above.
>
> 1. `in_uncached` = ?
> 2. TPOT = (8900 − 900) / ? = ?
> 3. cost = ?
> 4. Token-weighted cache hit rate = ?

> [!check]- Answer & Why
>
> 1. $12000-9000=3000$. The OpenAI-style total already includes the cached tokens, so subtract them to avoid billing them twice.
> 2. $8000/400=20$ ms. There are 400 gaps between 401 tokens.
> 3. $(6000+1800+3208)/10^6$ = **$0.011008**. Each token class gets its own price.
> 4. $9000/12000=75\%$. The denominator is the whole prompt.

### Contrasting Cases

| Setup | Knows the caller? | Chooses the backend? | Records tokens and TTFT? | Gateway? |
| --- | --- | --- | --- | --- |
| One address spreading traffic over replicas, logging status codes | No | Picks a replica only | No | **No** (non-example: a load balancer) |
| Gateway in front of your own pool | Yes, from its key | Yes, from the table | Yes | Yes |
| Gateway in front of a provider | Yes, from its key | Yes, from the table | Yes, after translation | Yes |

The last two differ inside. On your own pool, the gateway can steer by prefix hash and you can collect replica metrics. With a provider, you mostly have what the response tells you plus your own timestamps.

> [!question] Discriminate  
> Five apps each include the same logging library. Each app calls the provider directly with its own provider key and writes its own usage lines in an agreed format. Is this a gateway?

> [!check]- Answer & Why  
> No. It can produce useful logs, but there is no single point that requests must pass through. Provider keys sit in five places. Changing a route means updating five apps, and one app on an old library version can silently log differently.

### Exit Check (Unassisted Production)

Close the material above and write your answers first.

> [!question] 1. Mechanism recall  
> Trace a request from arrival to log line. Then name at least one field for each of: who, where, when, how much, how it ended. Why must a rejected request still be logged?

> [!check]- Answer & Why  
> Arrive (stamp the time, assign an ID), authenticate, route, forward, relay while stamping the first and last tokens, then write one line.
>
> Examples: `tenant` or `app`, `backend` or `replica`, `ttft_ms` or `e2e_ms`, `in_uncached` or `out`, `outcome`.
>
> A rejected request never reaches a backend. If the gateway doesn't record it, a user's failure is invisible and your success percentage looks better than it was.

> [!question] 2. Novel transfer: cost of a workflow  
> One coding-agent task, `w-77`, made three calls. Use the prices above; there were no cache writes.
>
| Call | `in_uncached` | `in_cache_read` | `out` | `outcome` |
| --- | --- | --- | --- | --- |
| 1 | 6000 | 0 | 201 | completed |
| 2 | 1000 | 6000 | 301 | completed |
| 3 | missing | missing | missing | cancelled |
>
> What do you report as the cost of `w-77`?

> [!check]- Answer & Why
>
> - Call 1: $(12000+1608)/10^6$ = $0.013608
> - Call 2: $(2000+1200+2408)/10^6$ = $0.005608
>
> Report **at least $0.019216, with 1 call unaccounted for**. Treating call 3 as zero would present a lower bound as the full cost. You can group these calls only because they share a `workflow_id`.

> [!question] 3. Novel transfer: diagnose from the log  
> After a release, `support-chat` p95 TTFT rose from 400 ms to 2,600 ms. TPOT is unchanged.
>
> - Before: `in_uncached` ≈ 500, `in_cache_read` ≈ 1500, most lines share one `prefix_hash`.
> - After: `in_uncached` ≈ 2000, `in_cache_read` = 0, every line has a different `prefix_hash`.
>
> Here `prefix_hash` is computed from the first block of each prompt. What is the likely cause, and what would you check next?

> [!check]- Answer & Why  
> The likely cause is **cache-busting content near the start of the prompt**, such as a timestamp or request ID added in the release.
>
> Prompt length is still about 2,000 tokens, but none of it is reused. Block hashes are chained, so a change in the first block prevents reuse of every later block. Prefill work per request rises about four times. Affinity routing also stops sending related requests to the same replica. Unchanged TPOT points away from decode.
>
> Next, compare the opening text of two prompts from the new release, using a safe test request, since the usage log needn't store prompt text. Then move the changing content to the end. Backend waiting-request counts would show whether the extra prefill also caused queueing.

> [!question] 4. Spiral link: extend your trace parser  
> In the trace parser unit you computed latency metrics from records. Write a function that reads this log and returns `support-chat`'s nearest-rank p95 TTFT, plus the number of its requests that have no TTFT. A request with no first token stores `ttft_ms` as `null`.

> [!check]- Answer & Why
>
> 
>
```python
import json
from math import ceil

def chat_ttft_p95(path):
    values, no_ttft = [], 0
    for line in open(path):
        r = json.loads(line)
        if r["app"] != "support-chat":
            continue
        if r["ttft_ms"] is None:
            no_ttft += 1
        else:
            values.append(r["ttft_ms"])
    if not values:
        return None, no_ttft
    values.sort()
    rank = ceil(95 * len(values) / 100)
    return values[rank - 1], no_ttft
```
>
> Keep every request that has a TTFT, including ones cancelled later, because their wait really happened. Count the rest separately. Some may be users who gave up during a long wait, and silently dropping them would flatter the percentile.

### Retention Anchors

**Primitives**

- **LLM gateway:** the single path that authenticates, routes and records model requests.
- **Routing table:** alias → backend, real model, replica choice and price row.
- **Unified usage log:** one line per request, with one meaning per field across backends.

**Causal edges**

- Caller's key → tenant and app → cost can be attributed.
- Gateway reads the stream → first content token is stamped → TTFT and TPOT can be separated.
- Usage translated into one set of fields → costs and hit rates can be compared.
- Shared `workflow_id` → calls add up to a per-workflow cost.
- Missing usage → cost is a lower bound, not zero.

**Refuted**

- "A gateway is just a pass-through proxy." It must read, rewrite, time and translate traffic.
- "Equal tokens per second means equal experience." TTFT of 3,100 ms and 300 ms can share the same average rate.
- "Status 200 means the request completed." The `outcome` field answers that.

The next unit uses these identities and token counts to decide how much each tenant may send.
