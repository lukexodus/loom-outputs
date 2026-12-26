---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Shared Prefixes] Why can a second request safely reuse the keys and values computed for an identical opening, even though its later tokens differ?
A: Attention looks only backward, so later tokens cannot affect the opening's keys and values.
Extra: This holds only for the same model and the same tokens from the first position.

---

Q: [Ch05 / Prefix vs Answer Caching] A user rewords a question that was answered a minute ago. Will prefix caching return the earlier answer?
A: No. It reuses prompt computation for matching opening tokens, and the answer is generated again.
Extra: Returning a saved answer to a similar question is a different mechanism that compares requests, not KV blocks.

---

Q: [Ch05 / Prefill Savings] 50 requests share a 2,048-token prefix and the cache starts empty. How many prefill tokens can reuse avoid?
A: $49 \times 2{,}048 = 100{,}352$ tokens.
Extra: The first request pays; this assumes the prefix is block-aligned, computed before the others match it, and never evicted.

---

Q: [Ch05 / Block Sharing] Ten concurrent requests share a 1,024-token prefix, with 16-token blocks. How many physical KV blocks hold that prefix when it is shared?
A: 64 blocks, not 640.
Extra: Each request has its own block table, but the tables point to the same physical blocks.

---

Q: [Ch05 / Caching Limits] A workload has a short shared prompt and very long answers. Why does prefix caching barely change total latency?
A: Decode dominates, and prefix caching removes none of it.
Extra: Each request also still prefills its own unshared tokens.

---

Q: [Ch05 / Block Fingerprints] Two requests have an identical third block of tokens but different first blocks. Why can't they share the third block?
A: A block's fingerprint includes its parent, so it identifies the whole history and not just its own tokens.
Extra: The third block's keys and values depend on the earlier tokens through attention.

---

Q: [Ch05 / Predicting Hits] A 1,200-token prompt first differs from a cached one after 1,000 matching tokens. With 16-token blocks, how many tokens hit?
A: 992.
Extra: $C = B \times \lfloor \min(L, P-1) / B \rfloor$, where $L$ is the matched length and $P$ the prompt length.

---

Q: [Ch05 / Exact Repeat] A 64-token prompt is sent again unchanged, with 16-token blocks and all blocks still cached. How many tokens hit?
A: 48.
Extra: At least one token must be recomputed, so the cap of 63 rounds down to a full-block boundary.

---

Q: [Ch05 / Diagnosing Misses] Two prompts appear to share a long opening, but `cached_tokens` is low. What should you locate first?
A: The first position where their token IDs differ.
Extra: Meaning and visual similarity are irrelevant; differences in formatting or order can change tokens.

---

Q: [Ch05 / Change Position] Why can an eight-token timestamp near the start of a long system prompt destroy most of the cache benefit?
A: A difference prevents reuse from its block onward, including all the identical text that follows.
Extra: The position of a change sets the loss far more than its size does.

---

Q: [Ch05 / Prompt Ordering] A prompt holds a user's question, company-wide instructions, and one team's policy document. What order maximizes reuse?
A: Company instructions, then team policy, then the user's question.
Extra: Order content from most widely shared to most request-specific.

---

Q: [Ch05 / Deterministic Serialization] Tool definitions are serialized with `sort_keys=True`, yet prefixes still differ because the tools arrive in varying order. Why?
A: `sort_keys` orders object keys, not list elements.
Extra: Give the tool list its own deterministic order before serializing.

---

Q: [Ch05 / Append vs Edit] A chat history grows every turn. Why can its earlier tokens still hit the cache?
A: New text is appended, so the earlier token sequence remains an unchanged prefix.
Extra: Rewriting, trimming, or re-rendering an earlier turn breaks the match from that point.

---

Q: [Ch05 / Shipping a Reorder] After moving dynamic fields to the end of a prompt, `cached_tokens` rises. What else must you verify before shipping?
A: That answer quality has not regressed.
Extra: Reordering changes what the model reads, so it is not automatically behavior-neutral.

---

Q: [Ch05 / Bimodal Hits] `cached_tokens` across similar requests clusters around two distinct values. What prompt-level cause should you suspect?
A: Two versions of the prefix are in circulation.
Extra: Confirm by comparing token IDs, since cold starts, eviction, or routing can also create a low cluster.

---

Q: [Ch05 / Request vs Token Hit Rate] Prompts are equally long, 90% of requests hit, and each hit covers 20% of its prompt. What is the token hit rate?
A: 18%.
Extra: A request hit rate says nothing about how much work each hit saves.

---

Q: [Ch05 / Aggregating Hit Rate] Request A has 80 of 100 tokens cached and request B has 0 of 10,000. Why is reporting a 40% token hit rate wrong?
A: Sum before dividing: $80 / 10{,}100 \approx 0.8\%$.
Extra: Averaging per-request ratios gives a tiny prompt the same weight as a huge one.

---

Q: [Ch05 / TTFT Savings] A request has 4,096 cached tokens and prefill runs at 8,192 tokens/s. How much TTFT is saved?
A: 0.5 s.
Extra: $C/R$ assumes queue wait and prefill speed stay unchanged.

---

Q: [Ch05 / Freed Capacity] Requests arrive at 5/s, average 2,000 cached tokens, and prefill runs at 10,000 tokens/s. How much prefill time is freed per second?
A: 1 second of prefill time per second of traffic.
Extra: Freed time is $\lambda \bar{C} / R$, so it depends on token totals and arrival rate, not request hit rate.

---

Q: [Ch05 / Measuring Prefill Speed] A 10,000-token prompt has 9,000 tokens cached and prefill takes 0.1 s. What is the prefill speed?
A: 10,000 tokens/s.
Extra: Only the 1,000 uncached tokens were computed; counting all 10,000 overstates speed tenfold.

---

Q: [Ch05 / Tail Latency] Why can the overall token hit rate be high while P95 TTFT barely improves?
A: The slowest requests may be mostly uncached.
Extra: Compute TTFT per request and take percentiles within each workflow class.

---

Q: [Ch05 / Eviction vs Expiry] A cache has plenty of free memory, yet a long-idle entry is gone. Is this more consistent with LRU eviction or TTL expiry?
A: TTL expiry.
Extra: LRU eviction is driven by space needed for new writes; TTL is driven by elapsed lifetime and its refresh rule.

---

Q: [Ch05 / Hit-Rate Collapse] Why can a traffic burst make prefix hits drop sharply?
A: Pinned blocks and faster writes shorten idle survival time $T$ until it falls below the reuse gap $G$.
Extra: A prefix starts losing blocks when $G > T$, which adds prefill and raises TTFT.

---

Q: [Ch05 / Adding KV Memory] A prefix is reused every 120 s. More KV memory raises its idle survival time from 30 s to 60 s. What happens to its hits?
A: Essentially no recovery, because 60 s is still shorter than the reuse gap.
Extra: Extra memory helps this prefix only once survival time clears the gap.

---

Q: [Ch05 / Preemption Signal] Why does a count of zero preemptions not show that the prefix cache is healthy?
A: Idle cached blocks can be evicted without preempting any running request.
Extra: Track cache hits directly; preemption signals pressure on active requests.

---

Q: [Ch05 / Throughput vs TTFT] Total tokens/s rises after a new workload arrives. Why can chat users still be worse off?
A: The new work can evict chat prefixes, increasing chat prefill and TTFT.
Extra: Aggregate throughput can hide a regression in one workflow class.

---

Q: [Ch05 / Cache Affinity] Why can round-robin routing lower hit rates when replicas each have their own cache?
A: It spreads copies of the same prefixes across replicas, using more memory and causing more eviction.
Extra: If all active prefixes fit everywhere and are reused often, round-robin loses little.

---

Q: [Ch05 / Choosing K] With `hash(first K tokens) % N` routing, how does a too-short $K$ fail differently from a too-long one?
A: Too short herds unrelated requests together; too long, into changing text, scatters related requests.
Extra: $K$ should cover the text that identifies the shared group and stop before request-specific text.

---

Q: [Ch05 / Affinity Break-even] Affinity saves 0.4 s of prefill, and a replica completes 10 requests/s. How many extra queued requests at home cancel the benefit?
A: About 4.
Extra: Break-even queue depth is prefill time saved × completion rate.

---

Q: [Ch05 / Spill-over Limit] Why can't spill-over to the next replica fix a fleet in which every replica is full?
A: It only redistributes load and adds no capacity.
Extra: A full fleet needs more capacity or less load.

---

Q: [Ch05 / Replica Scaling] Why can adding a replica under `% N` routing cause a burst of cold misses?
A: Changing $N$ moves most prefixes to new homes.
Extra: Consistent hashing moves far fewer prefixes when the replica set changes.

---

Q: [Ch05 / Break-even Reads] A cache write costs 2× normal input and a read costs 0.1×. How many reads of one write are needed to save money?
A: At least 2.
Extra: $N > (w-1)/(1-r) \approx 1.11$, counting only reads before expiry or eviction.

---

Q: [Ch05 / Break-even Hit Rate] Every miss writes to cache, writes cost 1.25×, and reads cost 0.1×. What token hit rate must be exceeded to save money?
A: About 21.7%.
Extra: Over the cacheable tokens, $h > (w-1)/(w-r)$.

---

Q: [Ch05 / Cache Lifetime Cost] Why can enabling provider prompt caching raise the bill for infrequent traffic?
A: Gaps longer than the cache lifetime cause repeated premium writes with too few discounted reads.
Extra: This requires a write price above the normal input price ($w > 1$).

---

Q: [Ch05 / Discount Scope] A bill is dominated by output tokens. Why will a large prefix-cache discount barely reduce it?
A: The discount applies to cached input, not to output.
Extra: Uncached input is not discounted either.

---

Q: [Ch05 / Cache Side Channel] How can sharing a prefix cache across users leak information?
A: A faster TTFT can reveal that someone already sent a matching prefix.
Extra: Sharing trades isolation for reuse.

---

Q: [Ch05 / Salt Cost] Why can assigning many separate cache salts lower the hit rate even for text that every tenant sends?
A: Each salt keeps its own copy, increasing memory pressure and eviction.
Extra: A salt defines who may reuse whose blocks, so isolation also removes some first-time reuse across groups.

---

Q: [Ch05 / Provider vs Application Isolation] Your provider isolates its customers' caches. Why might your own end users still share cached prefixes?
A: To the provider, they may all belong to one customer: you.
Extra: Isolation among your tenants depends on the controls your provider and application expose.

---

Q: [Ch05 / Salting vs Authorization] Cache salts are set per tenant. Why is an authorization check still required?
A: A salt limits KV reuse; it does not control who may access data.
Extra: Salting also does not replace separate server processes where stronger isolation is required.

---

Q: [Ch05 / Cache Misses and SLOs] A TTFT SLO applies at p95. If 8% of requests miss the cache and every miss exceeds the threshold, can the SLO pass?
A: No. At least 8% exceed the threshold, above the allowed 5%.
Extra: A favorable average or hit rate cannot rescue a percentile target.
