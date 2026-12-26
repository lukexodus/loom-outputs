## Provider Prompt Caches, Pricing, and Tenant Isolation

### Advance Organizer

**Where this sits.** You know how prefix caching reuses KV blocks to skip prefill. This unit adds the two questions that decide whether to use it: **does it save money**, and **who else can tell that it happened**.

**Prerequisite refresher.** Cache entries disappear through least-recently-used eviction under memory pressure or through time-to-live (TTL) expiry, and the next matching request must then pay for prefill again.

**Problem solved.** You will work out how many reuses repay the extra fee for storing a prefix, and decide which requests may share cache entries across tenants. A **tenant** is one customer whose data must stay apart from other customers' data.

> [!question] Entry Prediction  
> Two jobs each have their own 6,000-token prompt prefix. A provider charges 25% extra to store a prefix and 90% less to reuse it, and keeps it for 5 minutes after its last use.
>
> 1. A chat job sends a request every 40 seconds. A report job sends one every 8 minutes. Does caching lower both bills?
> 2. A user sends a guessed prompt and gets an unusually fast first token. What might they have learned?

> [!check]- Answer & Why
>
> 1. **No.** The chat job reuses its entry. The report job's entry expires before the next request, so every request pays the storage fee and none gets the discount.
> 2. **Someone may have recently sent a prompt starting with those same tokens.** Skipped prefill shortens the wait, so the delay itself carries information.

### Concrete-to-Abstract Model

#### Case: six lines of telemetry

`uncached`, `write`, and `read` are input token counts billed at three different rates. Numbers are illustrative.

| time | tenant and job | uncached | write | read | output | TTFT |
| --- | --- | --- | --- | --- | --- | --- |
| 09:00:00 | T1 chat | 500 | 6,000 | 0 | 400 | 1,450 ms |
| 09:00:40 | T1 chat | 500 | 0 | 6,000 | 400 | 310 ms |
| 09:01:15 | T1 chat | 500 | 0 | 6,000 | 400 | 295 ms |
| 09:02:00 | T2 report | 500 | 6,000 | 0 | 400 | 1,480 ms |
| 09:10:00 | T2 report | 500 | 6,000 | 0 | 400 | 1,465 ms |
| 09:18:00 | T2 report | 500 | 6,000 | 0 | 400 | 1,490 ms |

#### Per-million-token pricing

Providers quote a price per **MTok** (one million tokens), usually with different prices for input and output:

$$
\text{cost} = \frac{\text{tokens} \times \text{price per MTok}}{1{,}000{,}000}
$$

Use an illustrative sheet: input $2.00, output $10.00 per MTok.

#### Write premium and read discount

A **cache write** stores a prefix and may cost more than ordinary input (the *premium*). A **cache read** reuses it and costs less (the *discount*). Express both as multipliers of the ordinary input price: $w$ for writes and $r$ for reads. Here $w = 1.25$ and $r = 0.1$, so for 6,000 tokens:

| How the prefix is billed | Calculation | Cost |
| --- | --- | --- |
| Ordinary input | $6000 \times 2.00 / 10^6$ | $0.0120 |
| Cache write | $1.25 \times 0.012$ | $0.0150 |
| Cache read | $0.1 \times 0.012$ | $0.0012 |

**[Verified, checked 26 December 2026]** Real multipliers differ by provider and model:

- Anthropic: writing costs more once, reading costs much less later, and the 5-minute option pays off after one read while the 1-hour option needs two. The write multipliers are 1.25 (5 minutes) and 2 (1 hour), reads range from 0.025 to 0.1 by model, and each read renews the lifetime for free. [platform.claude.com](https://platform.claude.com/docs/en/about-claude/pricing)[getmaxim](https://www.getmaxim.ai/articles/claude-api-pricing/)
- OpenAI: on GPT-5.6 and later models, a write with the default 30-minute lifetime costs 1.25 times ordinary input. [developers.openai.com](https://developers.openai.com/api/docs/guides/prompt-caching)

Always read the current price sheet for your exact model.

#### The invariant: break-even reuse

Write a prefix once, then read it $N$ times before it expires. In units of "one ordinary pass over the prefix," caching costs $w + rN$ and not caching costs $1 + N$. Caching wins when:

$$
w + rN < 1 + N \quad\Longrightarrow\quad N > \frac{w-1}{1-r}
$$

With $w = 1.25$: $N > 0.25/0.9 = 0.28$, so **one read** repays it. With $w = 2$: $N > 1/0.9 = 1.11$, so you need **two reads**.

Telemetry usually gives a **hit rate** $h$ (the token-weighted share of prefix tokens that were reads). If every miss writes a new entry, the average multiplier is $hr + (1-h)w$. Setting it below 1 gives:

$$
h > \frac{w-1}{w-r}
$$

For $w=1.25$, $h$ must exceed about **22%**. For $w=2$, about **53%**.

#### Who can notice a cache hit

A **timing side channel** is an accidental information leak through how long something takes. A cache hit skips prefill, so TTFT drops. A prober can submit a guessed prefix, time the response, and then extend a successful guess one block at a time.

**[Verified]** A 2025 Stanford audit found prompt caching at 8 of 17 API providers, with 7 sharing caches globally, meaning across unrelated customers. Those results describe the services at the time of the study. [arxiv](https://arxiv.org/pdf/2502.07776)

Major providers now document narrower boundaries. OpenAI says caches are not shared across organizations. Anthropic separates them by organization, and on some platforms (including its own API) also by workspace, a subdivision of an organization. [developers.openai.com](https://developers.openai.com/api/docs/guides/prompt-caching.md)[nhimg](https://nhimg.org/prompt-caching-security-guide)

**The catch [Inference]:** if your software serves 40 customers through one provider account and workspace, the provider sees *one* organization. Its boundary does not separate your customers from each other.

#### Tenant isolation with cache salts

On a server you run yourself, you can set the boundary. A **cache salt** is an extra secret value mixed into the block hash. In vLLM (a widely used open-source inference server), the salt enters the first block's hash, so only requests with the same salt can reuse each other's blocks. Because block hashes are chained, the difference carries through every later block. [docs.vllm.ai](https://docs.vllm.ai/en/v0.29.0/usage/security/)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 340" role="img" aria-label="Shared pool versus per-tenant salted cache chains (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Salt at the head of the hash chain (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="340" fill="`#ffffff`" />  
<text x="20" y="24" font-weight="bold" fill="#111">Shared pool, no salt (svg_diagram)</text>  
<text x="20" y="62" fill="#111">Firm 1 writes</text>  
<rect x="150" y="40" width="170" height="36" fill="`#dbeafe`" stroke="`#1d4ed8`" /><text x="235" y="63" text-anchor="middle" fill="#111">block 1: instructions</text>  
<rect x="350" y="40" width="170" height="36" fill="`#fee2e2`" stroke="`#b91c1c`" /><text x="435" y="63" text-anchor="middle" fill="#111">block 2: Firm 1 secret</text>  
<line x1="320" y1="58" x2="348" y2="58" stroke="#222" marker-end="url(#a)" />  
<text x="20" y="128" fill="#111">Firm 2 probes</text>  
<rect x="150" y="106" width="170" height="36" fill="`#ffffff`" stroke="#222" stroke-dasharray="5 3" /><text x="235" y="129" text-anchor="middle" fill="#111">same block 1</text>  
<rect x="350" y="106" width="170" height="36" fill="`#ffffff`" stroke="#222" stroke-dasharray="5 3" /><text x="435" y="129" text-anchor="middle" fill="#111">correct guess</text>  
<line x1="235" y1="106" x2="235" y2="78" stroke="#222" marker-end="url(#a)" />  
<line x1="435" y1="106" x2="435" y2="78" stroke="#222" marker-end="url(#a)" />  
<text x="540" y="129" font-weight="bold" fill="`#b91c1c`">HIT: fast, leaks</text>  
<line x1="20" y1="162" x2="700" y2="162" stroke="#999" />  
<text x="20" y="188" font-weight="bold" fill="#111">One salt per firm</text>  
<text x="20" y="223" fill="#111">Firm 1</text>  
<rect x="80" y="201" width="50" height="36" fill="`#fef3c7`" stroke="`#b45309`" /><text x="105" y="224" text-anchor="middle" fill="#111">salt 1</text>  
<rect x="150" y="201" width="170" height="36" fill="`#dbeafe`" stroke="`#1d4ed8`" /><text x="235" y="224" text-anchor="middle" fill="#111">block 1: instructions</text>  
<rect x="350" y="201" width="170" height="36" fill="`#fee2e2`" stroke="`#b91c1c`" /><text x="435" y="224" text-anchor="middle" fill="#111">block 2: Firm 1 secret</text>  
<line x1="130" y1="219" x2="148" y2="219" stroke="#222" marker-end="url(#a)" />  
<line x1="320" y1="219" x2="348" y2="219" stroke="#222" marker-end="url(#a)" />  
<text x="20" y="283" fill="#111">Firm 2</text>  
<rect x="80" y="261" width="50" height="36" fill="`#fef3c7`" stroke="`#b45309`" /><text x="105" y="284" text-anchor="middle" fill="#111">salt 2</text>  
<rect x="150" y="261" width="170" height="36" fill="`#ffffff`" stroke="#222" stroke-dasharray="5 3" /><text x="235" y="284" text-anchor="middle" fill="#111">same block 1</text>  
<rect x="350" y="261" width="170" height="36" fill="`#ffffff`" stroke="#222" stroke-dasharray="5 3" /><text x="435" y="284" text-anchor="middle" fill="#111">correct guess</text>  
<line x1="130" y1="279" x2="148" y2="279" stroke="#222" marker-end="url(#a)" />  
<line x1="320" y1="279" x2="348" y2="279" stroke="#222" marker-end="url(#a)" />  
<text x="540" y="284" font-weight="bold" fill="`#166534`">MISS: full prefill</text>  
<text x="20" y="325" fill="#111">A different salt changes block 1's hash, so every later hash differs too.</text>  
</svg>

**Invariant:** *reuse saves only when enough reads follow a write, and anything reusable by two parties can potentially be detected by either one.*

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: price the telemetry

**Step 1: price each job's prefix.** Separate the jobs first, because a combined total would hide a loser behind a winner.

| Job | With 5-minute caching | Without caching | Result |
| --- | --- | --- | --- |
| T1 chat | $0.015 + 2 \times 0.0012 =$ $0.0174 | $3 \times 0.012 =$ $0.036 | 52% cheaper |
| T2 report | $3 \times 0.015 =$ $0.045 | $0.036 | **25% dearer** |

**Step 2: find the cause.** T2's gaps are 8 minutes and its lifetime is 5, so its hit rate is 0%, below the 22% break-even.

**Step 3: test a longer lifetime.** A 1-hour write at $w=2$ costs $0.024. Two reads add $0.0024, for **$0.0264**. This beats $0.036 because the entry now outlives the gap.

**Step 4: price the whole request.** The discount applies only to the prefix. A chat hit still pays for 500 uncached and 400 output tokens:

- Hit: $0.0012 + 0.0010 + 0.0040 =$ $0.0062
- No caching: $0.0120 + 0.0010 + 0.0040 =$ $0.0170

The request is **64% cheaper**, not 90%.

#### Worked example B: what isolation costs in memory

Take a model with 32 layers, 8 KV heads, head dimension 128, and 2-byte KV values.

**Step 1: bytes per token.**

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes}
$$

**Step 2: one copy of a 6,000-token prefix.** $6000 \times 131{,}072 = 786{,}432{,}000$ bytes, about **0.79 GB**.

**Step 3: give 40 tenants their own salts.** The same text is now stored 40 times: **31.46 GB**. This happens because different salts make identical text hash differently. If your KV budget is 40 GB, only about 8.5 GB remains for everything else when all 40 copies are resident, so eviction becomes likely.

**Step 4: check the latency target.** Recall that an SLO names a percentile, a threshold, and a window. Suppose it is *p95 TTFT at most 800 ms over 28 days*, hits take 300 ms, and misses take 1,450 ms. If salting and eviction raise the share of requests that miss to 12%:

- Average TTFT $= 0.88 \times 300 + 0.12 \times 1450 = 438$ ms, which looks healthy.
- p95 TTFT $= 1450$ ms, because more than 5% of requests are slow. **The SLO fails.**

#### Deciding what may be shared

```mermaid
flowchart TD
    A["All tokens this request may cache"] --> B{"Could any block reveal something private?"}
    B -- "No" --> C["Common public salt"]
    B -- "Yes" --> D{"Who is allowed to learn it?"}
    D -- "Members of one tenant" --> E["Secret salt per tenant"]
    D -- "Only one user" --> F["Secret salt per user"]
    B -- "Policy requires hard separation" --> G["Dedicated server instance per tenant"]
```

Judge the **whole request**, not only its opening. A public system prompt may be followed by a private document or question, and those blocks are cached too. A vLLM salt covers the entire chain, so you cannot share the first part and isolate the rest with this setting alone.

The server should choose a long random salt from the **authenticated** tenant identity. Never accept it from the caller. Salting is not full isolation: vLLM does not isolate tenants that share one server process. [docs.vllm.ai](https://docs.vllm.ai/en/stable/usage/security/)

#### Faded practice

> [!question] Complete the decision  
> A prefix has 20,000 tokens. Ordinary input is $3.00 per MTok. Use $r=0.1$, $w=1.25$ for 5 minutes, and $w=2$ for 1 hour. Five requests arrive 12 minutes apart, and reads renew the lifetime.
>
> 1. One ordinary pass costs: ______
> 2. Total without caching: ______
> 3. Total with a 5-minute lifetime: ______
> 4. Total with a 1-hour lifetime: ______
> 5. Choice and reason: ______

> [!check]- Answer & Why
>
> 1. $20{,}000 \times 3 / 10^6 =$ **$0.06**.
> 2. $5 \times 0.06 =$ **$0.30**.
> 3. Every entry expires before the next request: $5 \times 1.25 \times 0.06 =$ **$0.375**.
> 4. One write and four reads: $(2 + 4 \times 0.1) \times 0.06 =$ **$0.144**.
> 5. **Use 1 hour.** Its higher write price is repaid because four reads exceed the two needed. The cheaper write is the worse choice when it never gets read.

#### Misconception repair

**"Provider prompt caching always lowers the bill."** It does not when $w>1$ and reads are too rare. T2 paid 25% more on its prefix. Other causes of repeated writes include changing content near the start of the prompt and entries removed early. Where writes carry no premium ($w=1$), a miss costs no extra, so check which rule applies to your model.

**"A shared prefix cache cannot reveal anything, because it never returns another user's text."** The text need not be returned. A faster first token can confirm a guess. A cached-token count shown to end users can reveal a hit even more directly, so do not pass it through **[Inference]**.

**Boundary condition.** An exploit needs the prober to reproduce the victim's earlier tokens in the same positions, while the entry is still cached. A fixed server-built template can make this much harder. Treat that as reduced risk, not proof of safety.

**On a hosted API [Inference]:** without a salt setting, a server-inserted random tenant string at the earliest cacheable position should separate tenants through exact-prefix matching. Anything serialized before it, such as shared tool definitions, can still be shared. Confirm the provider's ordering and isolation rules.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can a cache with a 90% read discount raise a bill? Why does separation between provider organizations not necessarily protect your customers from one another?

> [!check]- Answer & Why  
> The discount applies only to **reads**. If writes cost extra and few reads follow before expiry or eviction, the accumulated premiums exceed the savings.
>
> Provider isolation follows the provider's account structure. Customers who all call through your one account and workspace may share a cache, even though your application treats them as separate tenants.

> [!question] Apply it to a new service  
> You serve 25 law firms. Each prompt has 4,000 tokens of public instructions, then a confidential firm playbook, then a question. Staff can submit arbitrary prompt text.
>
> 1. A hosted plan offers a 12-hour entry with $w=2.5$ and $r=0.05$. How many reads repay one write? Compare Firm F (1 read) with Firm G (30 reads).
> 2. You move to vLLM using the model from worked example B. What salt policy do you choose, and how much KV memory do the copies of the public instructions use?
> 3. After the change, 8% of requests miss and take 1,600 ms. Does a p95 TTFT target of 900 ms pass?

> [!check]- Answer & Why
>
> 1. $N > (2.5-1)/(1-0.05) = 1.58$, so **2 reads**.
>    - Firm F: $2.5 + 0.05 = 2.55$ units against 2 uncached, so **27.5% dearer**.
>    - Firm G: $2.5 + 30 \times 0.05 = 4$ units against 31, so about **87% cheaper**.
> 2. **One secret salt per firm**, assigned by the server. Callers control text and the chain includes confidential content. One public copy is $4000 \times 131{,}072 = 524{,}288{,}000$ bytes, about 0.52 GB. Twenty-five copies use about **13.1 GB**, or 12.6 GB more than one shared copy. If individual staff may not learn each other's prompts, salt per user instead.
> 3. **No.** More than 5% of requests take 1,600 ms, so p95 is at least 1,600 ms. Keep the isolation and address capacity or misses. Removing the salt would trade a security requirement for latency.

### Retention Anchors

**Core primitives**

- Cost = tokens × price per MTok ÷ 1,000,000.
- $w$ is the write multiplier and $r$ is the read multiplier.
- Break-even reads: $N > (w-1)/(1-r)$.
- Break-even hit rate, when every miss writes: $h > (w-1)/(w-r)$.
- A cache salt defines who can reuse whose blocks.

**Causal edges**

- Gap longer than lifetime → repeated writes → possibly a higher bill.
- Shared reuse → shorter TTFT → possible information leak.
- More separate salts → duplicate KV blocks → more memory pressure → more misses.
- Misses above 5% that exceed the threshold → p95 SLO failure.

**Boundary conditions**

- Break-even counts only reads that occur before expiry or eviction.
- Prefix discounts do not reduce output or uncached input costs.
- Provider isolation separates the provider's customers, not necessarily yours.
- Salting limits cache reuse. It does not replace authorization or separate server processes.
