## Chapter 5 Synthesis: Prefix Caching: Reusing Prompt Work Across Requests

One sentence holds the chapter together: **a request saves prefill work only if its opening tokens match, its blocks are still there, and it reaches the server that holds them.**

Symbols used below: `P` = prompt tokens, `C` = cached tokens, `B` = block size, `R` = prefill speed (uncached tokens per second), `λ` = requests per second.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    ATT["Backward-only attention:<br/>same model + same opening = same keys and values"] --> BLK["Reusable full blocks"]
    ORDER["Prompt order:<br/>everyone, then group, then request"] --> MATCH["Unbroken leading token match"]
    MATCH --> BLK
    SALT["Cache salt:<br/>who may share"] --> BLK
    BLK --> HIT["Cached tokens C"]
    ROUTE["Routing:<br/>which replica gets the request"] --> HIT
    MEM["KV memory and burst load"] --> LIFE["Retention time versus reuse gap"]
    LIFE --> HIT
    ROUTE -->|duplicate copies| MEM
    SALT -->|separate copies| MEM
    HIT --> PRE["Prefill only P minus C tokens"]
    PRE --> TTFT["Lower TTFT<br/>(check by workflow class)"]
    PRE --> CAP["Freed prefill capacity"]
    HIT --> BILL["Provider bill:<br/>read discount versus write premium"]
```

Decode is outside this map because prefix caching leaves it unchanged.

### Side-by-Side Discrimination Table

| A vs B | Think A when | Think B when | Failure if confused |
| --- | --- | --- | --- |
| **Prefix cache** vs **saved-answer (semantic) cache** | You reuse prompt computation for identical opening tokens | You return an old response for a similar question | Expecting decode savings, or serving a wrong answer |
| **Reorder the prompt** vs **change routing** | Changing text sits before shared text | Tokens match, but requests scatter across replicas | Tuning the router when no tokens could ever match |
| **Change routing** vs **add KV memory** | The same prefix is duplicated or visits each replica too rarely | Requests reach the right replica, but blocks are gone before reuse | Paying for memory that only holds duplicates |
| **Request hit rate** vs **token hit rate** | Asking how many requests reused anything | Asking how much prompt work was avoided | "90% hit" read as "90% saved" |
| **Pooled percentiles** vs **per-class percentiles** | Summarizing the whole service | Finding which users wait | Uncached long requests hide inside a blended number |
| **LRU eviction** vs **TTL expiry** | Memory pressure overwrites idle blocks | An entry's lifetime lapses | Adding memory to fix a time limit |
| **Spill-over** vs **more capacity** | One home is hot and others have room | The whole fleet is full | Moving load between equally full replicas |
| **Cache salt** vs **authorization** | Limiting who can reuse whose blocks | Deciding who may access data | Treating salting as access control |
| **Self-hosted savings** vs **provider discount** | You gain GPU time and capacity | Your token bill changes with write and read prices | Assuming a high hit rate always lowers the bill |

**When `cached_tokens` is low, which cause is it?**

| What you see | Suspect | Check |
| --- | --- | --- |
| Near zero on almost every request | A changing token near the start, or a prefix shorter than one block | Compare token IDs |
| Two humps | Two prefix versions, or a mix of warm and cold requests | Group by template version and replica |
| Worse with round-robin across more replicas | Requests arriving at cold replicas | Reuse gap per replica |
| Worse in bursts or after quiet periods | Eviction or expiry | Retention time versus reuse gap |
| Sudden dip after changing replica count | `% N` moved prefixes to new homes | Whether hits recover as caches warm |

### Interleaved Practice Set

All numbers are illustrative. Try each one before opening the answer.

> [!question] Problem 1: The helpful timestamp  
> Each prompt is: timestamp (12 tokens), then system text (2,000 tokens), then user question (150 tokens). Timestamps first differ at their 9th token. `B = 16`, `R = 10,000` tokens/s, `λ = 20` requests/s.
>
> 1. What is `C` now?
> 2. You move the timestamp after the system text. What is `C` when the reusable blocks are warm?
> 3. Find the token hit rate, the TTFT saved per request, and the prefill time freed per second across the fleet.

> [!check]- Answer & Why
>
> 1. The match is 8 tokens, which is less than one block. **`C = 0`**.
> 2. The match is now 2,000 + 8 = 2,008 tokens. `C = 16 × ⌊2008/16⌋ = 2,000`.
> 3. `P = 2,162`.
>    - Token hit rate = 2,000 / 2,162 ≈ **92.5%**
>    - TTFT saved = 2,000 / 10,000 = **0.2 s**
>    - Prefill time freed = 20 × 2,000 / 10,000 = **4 seconds of prefill work every second**
>
> **Why:** a change costs everything after it. Moving 12 tokens recovered 2,000. The saving assumes queue wait and prefill speed stay the same, and you should still check answer quality after the reorder.

> [!question] Problem 2: The tenant that never hits  
> A tenant sends one request every 30 s, always opening with the same 4,000-token prefix. Three replicas take these requests in strict rotation. Under current load, each replica keeps an idle block for about 60 s. `B = 16`.
>
> 1. Why is `cached_tokens` zero?
> 2. What changes with prefix-hash affinity?
> 3. Would doubling retention to 120 s also work?
> 4. With affinity, the home replica has 7 more requests queued than another. Prefill is 8,000 tokens/s and a replica completes 8 requests/s. Stay or spill?

> [!check]- Answer & Why
>
> 1. Each replica sees the tenant every **90 s**, but keeps the blocks for 60 s. The gap exceeds retention.
> 2. One replica now sees it every **30 s**, so after the first request `C = 4,000`.
> 3. **Yes, for hits**, because 90 s < 120 s. But you would hold up to three copies of the same prefix.
> 4. Time saved = 4,000 / 8,000 = 0.5 s. Break-even = 0.5 × 8 = **4 requests**. The home is 7 behind, so **spill**, assuming the other replica is under its cap and has no copy.
>
> **Why:** routing changes the reuse gap, and memory changes retention. Either can bring the gap inside retention, at different costs.

> [!question] Problem 3: Two workflows, one discount  
> A provider charges USD 3 per MTok of input, with `w = 1.25` and `r = 0.1`. Entries last 5 minutes, and each read renews them. Workflows A and B each have their own 10,000-token prefix. A sends a request every 2 minutes, B every 20 minutes.
>
> For one hour starting cold, compare the **prefix cost** with and without caching. Which workflow should use it?

> [!check]- Answer & Why  
> One uncached prefix costs USD 0.030, a write USD 0.0375, and a read USD 0.003.
>
| Workflow | Requests | With caching | Without |
| --- | --- | --- | --- |
| A | 30 | 1 write + 29 reads = **USD 0.1245** | USD 0.90 |
| B | 3 | 3 writes = **USD 0.1125** | USD 0.09 |
>
> **Cache A, not B.** Break-even is `N > 0.25 / 0.9 ≈ 0.28`, so one read per write is enough. B gets none, because every gap exceeds the lifetime.
>
> **Why it matters:** the combined total (USD 0.237 vs 0.99) looks excellent while B is losing money. Check each workflow separately.

> [!question] Problem 4: "90% of requests hit"  
> In a batch of 1,000 requests:
>
| Class | Requests | Prompt tokens | Cached tokens |
| --- | --- | --- | --- |
| Chat | 900 | 1,000 | 800 |
| Document | 100 | 20,000 | 0 |
>
> `R = 10,000` tokens/s and queue wait is 0.05 s for everyone.
>
> 1. Find the request hit rate, the token hit rate, and the pooled P95 TTFT.
> 2. Document prompts are 16,800 unique tokens followed by 3,200 shared instruction tokens. What improves if you swap them, with `B = 16` and a warm cache?

> [!check]- Answer & Why
>
> 1. Request hit rate = **90%**. Token hit rate = 720,000 / 2,900,000 ≈ **24.8%**.
>    - Chat TTFT = 0.05 + 200/10,000 = 0.07 s
>    - Document TTFT = 0.05 + 20,000/10,000 = 2.05 s
>    - Documents are the slowest 10%, so **P95 = 2.05 s**.
> 2. Each document request now has `C = 3,200`. Document TTFT and pooled P95 fall to 0.05 + 1.68 = **1.73 s**. Token hit rate rises to 1,040,000 / 2,900,000 ≈ **35.9%**.
>
> **Why:** chat caching lowered chat TTFT but could not move a P95 set by document requests. The request hit rate stays at 90% if documents are still excluded from your count, but counting them now as hits makes it 100%. Neither figure tells you how much work was saved.

### Novel Transfer Challenge

> [!question] The game studio's talking villagers  
> You self-host dialogue for non-player characters across several game studios, on 4 replicas with round-robin routing. Each prompt is currently:
>
| Order now | Segment | Tokens | Shared by |
| --- | --- | --- | --- |
| 1 | In-game clock | 16 | Nobody (changes every request) |
| 2 | Engine rules (nothing private) | 1,600 | Every studio |
| 3 | Studio's world lore (private) | 2,400 | One studio |
| 4 | Character sheet | 800 | Players talking to that character |
| 5 | Player's save state | 500 | One player, until it changes |
| 6 | Player's line | 40 | Nobody |
>
> `B = 16`, `R = 12,000` tokens/s, and a replica completes 10 requests/s. Each changing segment differs from its first token.
>
> 1. Reorder the prompt and choose a salt policy.
> 2. Predict `C` for: the same player again with unchanged state; a different player with the same character; a different character in the same studio.
> 3. Choose `K`, the number of leading tokens to hash for routing.
> 4. On launch day, a famous character's home replica has 9 more requests queued than the next one, and quiet characters' TTFT climbs with no preemptions. Explain both and respond.

> [!check]- Answer & Why  
> **1. Order and salt**
>
> Use rules → lore → character → save state → clock → line. Salt by **studio**, because lore is private. In a design where the salt covers the whole block chain, such as vLLM's `cache_salt`, each studio also gets its own copy of the engine rules. That costs some memory in exchange for isolation. Salting still does not replace authorization.
>
> **2. Predicted `C`** (warm, same replica)
>
| Case | Matching tokens | `C` |
| --- | --- | --- |
| Same player, unchanged state | 5,300 | 16 × ⌊5300/16⌋ = **5,296** |
| Different player, same character | 4,800 | **4,800** |
| Different character, same studio | 4,000 | **4,000** |
>
> A studio's first request cannot use another studio's blocks, so it starts at 0.
>
> **3. Routing key:** `K = 4,800` (rules, lore, character), with spill-over.
>
> - `K = 1,600` sends every studio to one home if only tokens are hashed.
> - `K = 4,000` puts a whole studio on one home.
> - Reaching into the save state or clock scatters requests that should share.
>
> **4. Launch day**
>
> - **Hot character:** reusing 4,800 tokens saves 0.4 s, so break-even is 0.4 × 10 = 4 requests. Being 9 behind means **spill**. The next replica computes the prefix and then holds its own copy.
> - **Quiet characters:** the burst writes blocks faster and shortens retention. Their idle blocks are evicted before reuse. This can happen with zero preemptions.
> - **Response:** if other replicas have room, spill-over helps. If all are full, add capacity or reduce load. More KV memory helps quiet characters only if retention then exceeds their reuse gap.
>
> **Verify:** token hit rate, TTFT percentiles by studio and by busy versus quiet character, load and evictions per replica, and dialogue quality after the reorder.
