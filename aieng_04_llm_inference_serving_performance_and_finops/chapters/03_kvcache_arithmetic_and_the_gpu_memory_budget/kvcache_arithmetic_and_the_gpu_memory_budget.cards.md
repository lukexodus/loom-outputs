---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Attention] A chatbot forgets a detail after the application trims the early turns from the request. Why can't the model's weights supply it?

A: Weights are fixed during ordinary serving, and conversation details reach the model only through the request's tokens.

Extra: Attention can look back only at tokens that are visible to it, whether newly processed or cached.

---

Q: [Ch3 / Attention] How does attention differ from a dictionary lookup?

A: A lookup returns one matching entry. Attention blends the values of all visible tokens, weighted by their shares.

Extra: Query-key scores become shares, so one token can matter much more than another without being the only one used.

---

Q: [Ch3 / KV Cache] Why can the keys and values of earlier tokens be reused when a new token is generated?

A: Each token looks only backward, so a later token cannot change earlier keys or values.

Extra: Reuse assumes that the model and the preceding tokens are the same.

---

Q: [Ch3 / KV Cache] Recompute vs reuse: what goes through the model on each decode step?

A: Recompute runs the whole history again. Reuse runs only the newest token and reads the stored keys and values.

Extra: Reuse cuts computation by spending VRAM, and the decode step becomes limited by memory bandwidth.

---

Q: [Ch3 / KV Cache] With caching on, why does a longer history still add work to each decode step?

A: The new token must read more stored slices to attend over the history.

Extra: Caching avoids recomputing old tokens, but it does not avoid reading their keys and values.

---

Q: [Ch3 / KV Cache] A teammate budgets cache for the prompt only, because "output isn't input." What is wrong?

A: Generated tokens that are fed back into the model are cached too.

Extra: Size each sequence by prompt tokens plus output tokens.

---

Q: [Ch3 / Model Config] Why does KV-cache sizing use KV heads instead of query heads?

A: Only keys and values are stored, so only their head count takes cache space.

Extra: Later tokens never need earlier queries.

---

Q: [Ch3 / GQA] A model has 32 query heads and 8 KV heads. What relationship does grouped-query attention create?

A: Each group of 4 query heads shares one KV head.

Extra: Compared with 32 KV heads at the same head dimension, this cache is one quarter the size.

---

Q: [Ch3 / Model Config] A config says `hidden_size: 4096`, `num_attention_heads: 32` and `head_dim: 256`. Which head dimension do you use?

A: 256, the written `head_dim`.

Extra: Divide `hidden_size` by the number of query heads only when `head_dim` is absent.

---

Q: [Ch3 / Cache Format] A model's weights are quantized to 4 bits. Why can't you assume 4-bit KV entries?

A: Weight format and cache format are set separately.

Extra: Check the serving configuration for the cache data type before choosing bytes per element.

---

Q: [Ch3 / Per-Token Footprint] What expression gives the KV-cache bytes for one token?

A: 2 × layers × KV heads × head dimension × bytes per cache element.

Extra: The 2 counts one key and one value in each layer that stores them.

---

Q: [Ch3 / Per-Token Footprint] A model has 40 layers, 64 query heads, 16 KV heads, head dimension 64 and a 2-byte cache. What does one token cost?

A: 160 KiB (2 × 40 × 16 × 64 × 2 = 163,840 bytes).

Extra: The 64 query heads do not enter the product.

---

Q: [Ch3 / Per-Token Footprint] For Llama 3.1 8B with a 2-byte cache, why is "128 KiB per token is negligible" a mistake?

A: The cost multiplies across tokens: about 122,000 cached tokens take as much memory as the model's 16 GB of weights.

Extra: Those tokens can be spread across many concurrent requests.

---

Q: [Ch3 / kv_bytes] At 128 KiB per token, request A holds 8,192 total tokens and request B holds 4,096. How much cache do they need together?

A: 1.5 GiB (1 GiB + 0.5 GiB).

Extra: Add unequal lengths individually. Multiplying one length by the batch size works only when that length applies to every sequence.

---

Q: [Ch3 / kv_bytes] Product wants 20 simultaneous users to each use 131,072 tokens. At 128 KiB per token, how much cache is that?

A: 320 GiB (20 × 16 GiB).

Extra: A supported context length is a model limit, not free memory for every user.

---

Q: [Ch3 / Memory Budget] Why is total VRAM minus weights not the space available for KV cache?

A: Overhead and headroom must also come out: C = V − W − O − H.

Extra: Label O and H as assumptions unless you have measured them.

---

Q: [Ch3 / Memory Budget] A GPU has 24 GiB, with 15 GiB of weights and an assumed 1 GiB of overhead and 2 GiB of headroom. At 128 KiB per token, how many tokens fit?

A: 49,152 tokens (6 GiB × 8,192 tokens per GiB).

Extra: All sequences held at once share this capacity.

---

Q: [Ch3 / Memory Budget] Short requests succeed but long ones fail on a model that loaded normally. What should you compare first?

A: The total tokens the requests need to hold against the cache's token capacity.

Extra: A successful load shows that loading fit in memory, not that full-length requests will.

---

Q: [Ch3 / Concurrency] A GPU's cache holds 100,000 tokens and you plan for 3,000 total tokens per request. What is the memory-limited concurrency?

A: 33 requests: floor(100,000 ÷ 3,000).

Extra: In N = floor(C ÷ T) here, C is capacity in tokens and T is planned length per request, whereas the budget step uses C for cache bytes and T for token capacity.

---

Q: [Ch3 / Little's Law] Requests arrive at 5 per second, each spends 12 seconds in the system, and one replica holds 33. How many replicas does memory require for average demand?

A: 2 replicas: L = 5 × 12 = 60 in flight, and ceil(60 ÷ 33) = 2.

Extra: The arrival rate is not the concurrency, and average demand leaves out bursts.

---

Q: [Ch3 / Concurrency] Why round per-replica concurrency down but replica count up?

A: A fraction of a request slot cannot be used, and a fraction of a replica's demand still needs a whole replica.

Extra: Rounding the other way promises capacity that does not exist.

---

Q: [Ch3 / Concurrency] In production the cache is nearly full, waiting requests are rising and TTFT is high. What constraint should you check?

A: Memory-limited concurrency.

Extra: New requests wait for cache space before they can start, which delays their first token.

---

Q: [Ch3 / Length Distributions] Why can't a median of 2,000 tokens tell you whether long requests will exhaust the cache?

A: The median says nothing about how large the requests above it are.

Extra: Two workloads can share a median and have very different tails.

---

Q: [Ch3 / Length Distributions] Why can sizing by average request length understate the cache held at a given moment?

A: Long requests tend to stay in flight longer, so they are overrepresented among the requests currently held.

Extra: Planning at the average also leaves no margin for a run of long requests.

---

Q: [Ch3 / Length Policy] An interactive service has a long-tailed length distribution and an SLO. What planning length should you start with?

A: The p95 total length, followed by a stress test.

Extra: If every admitted request must be able to reach full length at once, plan at the maximum instead.

---

Q: [Ch3 / Length Policy] Why does planning at p95 length not mean there is a 95% chance that the whole cache fits?

A: p95 describes one request's length, while cache fit depends on the combined length of all requests held at once.

Extra: Stress-test the request mix to see how often the sum exceeds capacity.

---

Q: [Ch3 / Workload Classes] Short chats and long document jobs share a service, and their lengths differ sharply. How should you size it?

A: Size the two classes separately.

Extra: Also do this when the average exceeds p95, a sign that a small extreme tail is distorting a single planning number.

---

Q: [Ch3 / Claims] Why is "this model supports 50 concurrent users" incomplete?

A: Concurrency also depends on the GPU, its cache memory budget and the assumed request length.

Extra: The model sets bytes per token, but not how many tokens you have room for or how many each user holds.
