## Cache Lifetime: Eviction, Expiry, and Memory Pressure

### Advance Organizer

You can now get a **prefix cache hit**: a new request reuses the stored key and value tensors (KV) for tokens that an earlier request already processed. This unit asks **how long that stored work survives**.

| You already know | This unit adds |
| --- | --- |
| How to *create* a reusable prefix | When that prefix *disappears* |
| Hit rate and TTFT saved | Why both can fall suddenly |
| The GPU memory budget | How spare memory buys survival time |

**Refreshers**

- *Preemption (ch04.it03):* when running requests need more blocks than are available, the server takes blocks from a running request and later swaps them back or recomputes them.
- *Exact matching (ch05.it02):* only full blocks are reusable, and each block's hash depends on every token before it.

The new ideas are **LRU eviction**, **time-to-live**, and **hit-rate collapse under memory pressure**.

> [!question] Entry Prediction  
> A 4K-token system prompt has been hitting all morning, with about 10 s of idle time between uses. A batch job starts. The KV usage gauge rises only to 50%, and preemptions stay at zero. Will the next chat request still hit? Commit to yes, no, or "need more information", and name the information.

> [!check]- Answer & Why  
> **Need more information.** You need to know how fast new blocks are being written and how many blocks running requests hold. Together with pool size, these set how long an idle prefix survives. A half-empty gauge and zero preemptions do not promise a hit.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Size the pool in bytes

Take an illustrative model with the shape of Llama 3.1 8B (check a real model's `config.json`): 32 layers, 8 KV heads, head dimension 128, and 2 bytes per element.

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes} = 128 \text{ KiB per token}
$$

On a 24 GiB GPU, suppose weights take about 15 GiB and overhead plus headroom take 1 GiB. That leaves **8 GiB for KV**.

| Quantity | Arithmetic | Result |
| --- | --- | --- |
| Capacity in tokens | 8 GiB ÷ 128 KiB | 65,536 = **64K tokens** |
| One 16-token block | 16 × 128 KiB | 2 MiB |
| Blocks in the pool | 8 GiB ÷ 2 MiB | 4,096 |
| A 4K-token prefix | 4,096 × 128 KiB | 512 MiB (256 blocks) |

Here K means 1,024 tokens. The block size of 16 is a chosen setting.

#### Step 2: Learn the rule on a tiny pool

**Eviction** means discarding stored content so its memory can hold something else. **Least-recently-used (LRU) eviction** discards the content that has sat unused longest.

One concrete design is vLLM's. The version of its design document read for this unit (v0.8.4) says that new blocks are taken from the head of a free queue, and if that head block holds cached content, the content is evicted. Newer versions and other engines may differ. [docs.vllm.ai](https://docs.vllm.ai/en/v0.8.4/_sources/design/v1/prefix_caching.md)

The rules for stepping through it:

1. **Hit:** matching blocks are pulled *out* of the queue. They are now **pinned** (in use, so they cannot be evicted).
2. **Write:** each new block is taken from the **head** (left). Whatever it held is lost.
3. **Finish:** blocks no longer used by anyone join the **tail** (right), in reverse order, so a request's last block is evicted first. [docs.vllm.ai](https://docs.vllm.ai/en/v0.8.4/_sources/design/v1/prefix_caching.md)

```mermaid
stateDiagram-v2
    direction LR
    Empty: Empty, in free queue
    Pinned: Pinned by a running request
    Idle: Idle but cached, in free queue
    [*] --> Empty
    Empty --> Pinned: allocated for new tokens
    Pinned --> Idle: last user finishes, join tail
    Idle --> Pinned: cache hit, leave queue
    Idle --> Pinned: reaches head and is overwritten
```

The two arrows from **Idle** to **Pinned** mean opposite things. A hit keeps the content. An overwrite destroys it.

#### Step 3: Worked example

The pool has 8 blocks. The system prompt is two blocks, `S1 S2`. `·` means empty. Requests run one at a time.

| Event | What happens, and why | Queue afterwards (head → tail) |
| --- | --- | --- |
| Start | Nothing stored | `· · · · · · · ·` |
| Chat A: `S1 S2 A` | Takes 3 empty blocks from the head, then frees them in reverse | `· · · · · A S2 S1` |
| Batch B: `B1 B2 B3` | Takes 3 empty blocks, then frees them | `· · A S2 S1 B3 B2 B1` |
| Chat C: `S1 S2 C` | **Hits** `S1 S2`, writes only `C`, then returns all three to the tail | `· A B3 B2 B1 C S2 S1` |
| Batch D: 3 new blocks | Overwrites `·`, `A`, `B3` | `B2 B1 C S2 S1 D3 D2 D1` |

Chat C's hit moved the prompt back to the tail, as far from eviction as possible. Six blocks now stand between `S2` and the head.

> [!question] Faded Step  
> Batch E (3 new blocks) runs, then batch F (3 new blocks). Write the queue after E. Then say what F destroys, and what the next chat request hits.

> [!check]- Answer & Why  
> After E: `S2 S1 D3 D2 D1 E3 E2 E1`. E overwrote `B2`, `B1`, `C`.
>
> F takes `S2`, `S1`, `D3`. The next chat request hits **nothing**. D and E used up exactly the six blocks ahead of the prompt, so the seventh new block landed on it.

> [!question] Faded Variation  
> Return to the queue right after E. Instead of F, a chat request (`S1 S2 G`) arrives first, and F runs after it. Does the prompt survive F?

> [!check]- Answer & Why  
> **Yes.** G hits `S1 S2`, overwrites `D3` with `G`, and returns the prompt to the tail: `D2 D1 E3 E2 E1 G S2 S1`. F then overwrites `D2`, `D1`, `E3`. The same total batch work did no harm because one reuse arrived *in time* and reset the prompt's position.

#### Step 4: Turn block counting into time

At full scale, count how many new tokens can be written before the queue reaches your prefix, then divide by the writing speed:

$$
T \approx \frac{C - H - S}{r}
$$

| Symbol | Meaning |
| --- | --- |
| $T$ | Survival time of an idle prefix before eviction starts |
| $C$ | Pool capacity in tokens |
| $H$ | Tokens held (pinned) by running requests |
| $S$ | Size of your prefix in tokens |
| $r$ | New tokens written per second: uncached prompt tokens plus output tokens |

**Invariant:** let $G$ be the idle gap, from the moment the last user of a prefix finishes until the next one arrives. The full prefix survives when $G < T$.

[Inference] This estimate follows from the queue rules above. It assumes roughly steady $H$ and $r$, and ignores block rounding. Treat it as optimistic: reuse of *other* cached blocks moves them behind yours, so yours reaches the head sooner.

|  | $C$ | $H$ | $S$ | $r$ | $T$ | With $G = 10$ s |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | 64K | 16K | 4K | 2K/s | 44 ÷ 2 = **22 s** | Hit |
| Batch burst | 64K | 32K | 4K | 14K/s | 28 ÷ 14 = **2 s** | Miss |

The burst squeezes from both sides. It **pins more blocks**, leaving a shorter queue, and it **writes faster**, consuming that queue sooner.

---

### First-Principles Mechanism & Misconceptions

#### Why a burst causes a collapse

**Memory pressure** means demand for new blocks is high compared with what the pool can spare. **Hit-rate collapse** is the sharp fall in hit rate when pressure pushes $T$ below the usual reuse gaps.

With one steady gap, the change is a cliff: at $T$ just above 10 s the prefix hits, and just below 10 s the end of it starts to be lost. With varied gaps, the share of reuses that keep the whole prefix is roughly the share of gaps shorter than $T$:

| Idle gap bucket | Share of reuses | Normal ($T = 22$ s) | Burst ($T = 2$ s) |
| --- | --- | --- | --- |
| under 2 s | 10% | hit | hit |
| 2 to 22 s | 80% | hit | miss |
| over 22 s | 10% | miss | miss |
| **Full-prefix hits** |  | **90%** | **10%** |

[Inference] A collapse can also feed itself. A miss writes the 4K prefix again, which raises $r$. The longer prefill can keep blocks pinned longer, which raises $H$. Both shorten $T$.

#### What it looks like in telemetry

This trace is illustrative. Chat prompts are 4.5K tokens, of which 4K is the system prompt.

| Time | Batch job | KV usage | Preemptions | Chat hit rate | Chat TTFT p95 | Output tokens/s |
| --- | --- | --- | --- | --- | --- | --- |
| 12:00 | off | 25% | 0 | 89% | 0.12 s | 400 |
| 12:05 | **on** | 50% | 0 | **0%** | **0.55 s** | 1,900 |
| 12:10 | off | 25% | 0 | 89% | 0.12 s | 400 |

Total output throughput looks *better* during the incident, while every chat user waits longer. At an illustrative 10K prefill tokens per second, a hit processes 0.5K tokens in about 0.05 s. A miss processes 4.5K tokens in about 0.45 s.

A TTFT histogram covering 12:00 to 12:10 would show **two humps**: hits near 0.1 s and misses near 0.5 s.

> [!question] Predict  
> "The system prompt was cached at 09:00 and is used all day, so it stays cached." Is this true? Name one event that would break it.

> [!check]- Answer & Why  
> **False.** Any stretch where the idle gap exceeds $T$ breaks it, such as the 12:05 batch burst.

**Refute.** Caching a block grants no permanent reservation. In this design an idle cached block is also a block available for reuse. LRU orders idle blocks by when they were released. It keeps no popularity score, so a prompt used 10,000 times gets no extra protection once it is idle.

**Repair.** Say instead: "The prompt stays cached **while it is in use, or while it is reused before eviction or expiry reaches it**."

**Boundary conditions**

- A prefix pinned by a running request cannot be evicted. If requests overlap continuously, $G = 0$ and a burst does not flush it.
- "Popular" protects only when the reuse gap is small compared with $T$. A 1 s gap survives the burst above, while a 10 s gap does not.
- A prefix can be lost partially. The end goes first, so the earlier blocks can still hit.

#### Eviction is not preemption

|  | Eviction of cached content | Preemption |
| --- | --- | --- |
| Taken from | An idle block | A running request |
| Visible as | Lower hit rate, higher TTFT | Preemption counter rising |
| Occurs when | A new write reaches that block in the queue | Running requests cannot get enough blocks |

[Inference] Because idle cached blocks sit in the free queue, a usage gauge such as `vllm:kv_cache_usage_perc` should count them as free. A 50% reading therefore does not tell you how much reusable content is stored or how fast it is turning over. Confirm this for your server version.

To measure lifetime directly, vLLM's current metrics documentation lists sampled histograms for how long a block sat idle before eviction (`vllm:kv_block_idle_before_evict_seconds`) and the time between consecutive accesses (`vllm:kv_block_reuse_gap_seconds`). Compare them as rough observed versions of $T$ and $G$. They mix all sampled blocks, so they do not isolate your prefix. [docs.vllm.ai](https://docs.vllm.ai/en/latest/usage/metrics.html)

#### Expiry: the clock-based rule

**Time-to-live (TTL)** is a fixed lifetime for a cache entry. Once it runs out, the entry can no longer be relied on, however much memory is free.

Anthropic's API is a documented example. The default lifetime is 5 minutes, and each use of the cached content refreshes it at no extra charge. A 1-hour option also exists. Response generation time counts against the lifetime: after a 4-minute streamed response, a follow-up reusing that prefix has only about 1 minute left to start. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-caching?curius=2015)[platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

This documents a lifetime, not the provider's internal memory management, so do not assume more than it states.

---

### Contrasting Cases

| Case | Memory pressure? | Time since last use | Outcome | Deciding rule |
| --- | --- | --- | --- | --- |
| LRU pool, batch burst, 10 s gap, $T = 2$ s | High | 10 s | **Miss** | New writes reached the prefix |
| LRU pool, no traffic overnight, no restart or reset | None | 10 hours | [Inference] **Hit** | Nothing has overwritten it |
| TTL cache, 5-minute lifetime | Irrelevant to the timer | 8 minutes | **Miss** | The clock ran out |
| TTL cache, short requests every 4 minutes | Irrelevant to the timer | 4 minutes | **Hit** expected | Each use refreshes the lifetime |
| *Non-example:* running request loses its blocks | High | Still running | Swap or recompute | This is preemption, not loss of an idle prefix |

The second and third rows are the key contrast. **Under pure LRU, time alone removes nothing. Under TTL, time alone is enough.** A real system could apply both rules, so check which ones yours uses.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state where new blocks come from, where released blocks go, what a hit does, and why the end of a prefix is evicted before its start.

> [!check]- Answer & Why  
> New blocks come from the **head** of the free queue, and released blocks join the **tail**. A hit removes the matching blocks from the queue and pins them, so they return to the tail later. Released blocks are appended in reverse, which puts the last block nearer the head. That is sensible because a later block depends on a longer exact prefix and is less likely to be reused, while an earlier block remains usable without it.

> [!question] 2. Discrimination  
> Diagnose each:  
> (a) The overall hit rate drops when batch traffic starts, but the chat-only hit rate and chat TTFT are unchanged.  
> (b) Chat hit rate falls to zero, KV usage is 50%, and preemptions are zero.  
> (c) Preemptions climb while KV usage sits near 100%.  
> (d) On a 5-minute TTL API, the first request after an 8-minute pause misses.

> [!check]- Answer & Why  
> (a) **Dilution, not a flush.** Uncached batch tokens enlarge the denominator of the token-weighted rate. Split hit rate by workflow class before acting.  
> (b) **LRU eviction** is the leading explanation, since new writes can flush idle content without any preemption. Also rule out a change that breaks exact matching, such as a new timestamp early in the prompt.  
> (c) **Preemption**: running requests are short of blocks. Cached idle content is probably being lost too.  
> (d) **TTL expiry.** Free memory would not have helped.

> [!question] 3. Novel transfer  
> A server holds 200K tokens of KV. A contract assistant has a 10K-token prefix and a 30 s idle gap. During month-end jobs, running requests hold 90K tokens and 10K new tokens are written per second.  
> (a) Does the prefix survive?  
> (b) What write rate would let it survive?  
> (c) At the original write rate, what capacity would be needed?

> [!check]- Answer & Why  
> (a) $T = (200 - 90 - 10) \div 10 = 10$ s. Since 30 s > 10 s, it is **flushed**.  
> (b) Set $T = 30$: $r = 100 \div 30 \approx 3.33$K tokens/s. The rate must be **below** that.  
> (c) $C = H + S + rG = 90 + 10 + 10 \times 30 = 400$K tokens. With the 128 KiB model above, that is **50 GiB of KV**, far beyond the 8 GiB budget. Limiting concurrent batch requests is the more realistic lever, because it can lower both $H$ and $r$.

> [!question] 4. Spiral link: the GPU memory budget  
> In the burst case ($C = 64$K, $H = 32$K, $S = 4$K, $r = 14$K/s, $G = 10$ s), you store KV in 8-bit instead of 16-bit and give the KV cache the same 8 GiB. Assume no extra overhead. Does this fix the flush?

> [!check]- Answer & Why  
> **No.** Bytes per token halve, so capacity doubles to 128K. Then $T = (128 - 32 - 4) \div 14 \approx 6.6$ s, which is still below 10 s. Survival improved more than threefold but did not cross the gap. You would also need your paired quality evaluation and rollback condition before changing precision. Always compare the new $T$ with $G$, not just the new capacity with the old.

> [!question] 5. Expiry transfer  
> On a 5-minute TTL API, a long agent step streams for 4 minutes. The next request reusing its prefix starts 2 minutes after the response completes, with no other use in between. Hit or miss?

> [!check]- Answer & Why  
> **Miss expected.** Generation time counts against the lifetime, so only about 1 minute remained when the response finished. Waiting 2 minutes exceeds it.

---

### Retention Anchors

**Primitives**

- **LRU eviction:** new writes overwrite the longest-idle content first.
- **TTL:** an entry lapses after its lifetime unless the system's refresh rule renews it.
- **Hit-rate collapse:** $T$ drops below the reuse gaps, and hits vanish sharply.

**Causal edges**

- Burst → more blocks pinned and faster writes → shorter $T$
- $G > T$ → prefix loses blocks → more prefill → higher TTFT
- More KV memory → longer $T$, which helps only if it clears $G$

**Refuted**

- "Once cached, stays cached." Reuse must beat eviction and expiry.
- "No preemptions means the cache is fine." Idle content can be flushed with zero preemptions.
- "Higher total tokens/s means users are doing better." Chat TTFT can worsen at the same time.

**Sources checked 2026-12-26:** [vLLM prefix caching design, v0.8.4](https://docs.vllm.ai/en/v0.8.4/_sources/design/v1/prefix_caching.md) · [vLLM production metrics](https://docs.vllm.ai/en/latest/usage/metrics.html) · [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching). All workload numbers and traces in this unit are illustrative, not measurements.
