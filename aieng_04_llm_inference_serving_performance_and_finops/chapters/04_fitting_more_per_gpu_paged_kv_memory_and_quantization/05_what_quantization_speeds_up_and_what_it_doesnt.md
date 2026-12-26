## What Quantization Speeds Up, and What It Doesn't

### Advance Organizer

The previous unit showed that quantization stores each weight in fewer bytes. This unit asks what that does to **speed** and to **KV-cache memory**. A capacity plan needs three separate answers:

| Question | Metric |
| --- | --- |
| Do output tokens arrive faster? | Time per output token (TPOT), set by **decode** |
| Does the first token arrive sooner? | Time to first token (TTFT), which includes queue wait and **prefill** |
| Does each request need less memory? | **KV-cache** footprint |

**Three refreshers:**

- **Decode** produces one token at a time and must read the model's weights for each step, so a single stream is usually limited by memory bandwidth.
- **KV footprint per token** is $2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per element}$.
- **Quantization** uses fewer bytes per number. FP16 (16-bit floating point) uses 2 bytes. INT4 (4-bit integer) nominally uses half a byte, plus some overhead.

**The setup used throughout.** The hardware and timings are illustrative, chosen for easy arithmetic. GB means $10^9$ bytes.

| Item | Value |
| --- | --- |
| Model | 8 billion weights, 32 layers, 8 KV heads, head dimension 128 |
| Weight size | FP16: 16 GB. INT4: 4.5 GB (4 GB nominal plus overhead) |
| GPU | 24 GB VRAM, 1,000 GB/s bandwidth |
| Effective compute rate | 200 TFLOP/s ($200 \times 10^{12}$ operations per second) |
| Runtime and activation overhead | 2 GB |

> [!question] Entry Prediction  
> A request has a 4,000-token prompt and 500 output tokens. On FP16 it shows prefill = 320 ms, TPOT = 16.5 ms, and a KV cache of 590 MB by the end.
>
> You change **only the weights** to INT4. For each of the three numbers, predict: divided by about 4, improved by less than that, or unchanged?

> [!check]- Answer & Why
>
> - **TPOT:** about 5.0 ms, which is 3.3 times faster. Decode time follows the bytes read, and the weights are most of those bytes, but not all.
> - **Prefill:** about 320 ms, unchanged. It is limited by arithmetic, and the amount of arithmetic did not change.
> - **KV cache:** 590 MB, unchanged. Its precision is a different setting.
>
> The rest of the unit derives each result.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the same request, traced twice

These two records are constructed from a simple lower-bound model, not measured. Real systems run somewhat slower than these values.

```json
{"req":"r-1041","weights":"fp16","kv":"fp16","prompt_tokens":4000,"output_tokens":500,"queue_ms":40,"prefill_ms":320,"ttft_ms":376.5,"tpot_ms":16.52,"e2e_ms":8622,"kv_mb_end":590}
{"req":"r-1041","weights":"int4","kv":"fp16","prompt_tokens":4000,"output_tokens":500,"queue_ms":40,"prefill_ms":320,"ttft_ms":365.0,"tpot_ms":5.02,"e2e_ms":2872,"kv_mb_end":590}
```

TPOT fell sharply, TTFT barely moved, and the KV cache did not move at all.

#### Worked example 1: decode

**Step 1. Find the KV bytes per token.** The KV cache is still FP16.

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes}
$$

**Step 2. Find the KV bytes read in one decode step.** Attention looks back over every token held, about 4,000 here. (The count grows to 4,500 during the answer; we hold it at 4,000 for simplicity.)

$$
4{,}000 \times 131{,}072 \approx 0.524 \text{ GB}
$$

**Step 3. Add all bytes moved, then divide by bandwidth.** Earlier you used weight bytes ÷ bandwidth as the per-token floor. Adding the KV read makes that floor more complete.

| Weights | Bytes per step | Time per step |
| --- | --- | --- |
| FP16 | 16 + 0.524 = 16.524 GB | 16.52 ms |
| INT4 | 4.5 + 0.524 = 5.024 GB | 5.02 ms |

The speedup is $16.524 / 5.024 = 3.3$. It is not 4, for two reasons: the INT4 file is 4.5 GB rather than 4 GB, and the KV read did not shrink.

#### Worked example 2: prefill

**Step 1. Count the arithmetic.** Each weight costs 2 operations per token.

$$
4{,}000 \times 2 \times 8 \times 10^9 = 64 \times 10^{12} \text{ operations}
$$

**Step 2. Find the compute time.**

$$
64 \times 10^{12} \div (200 \times 10^{12}) = 0.32 \text{ s}
$$

**Step 3. Find the weight-reading time.** The prompt tokens are processed in parallel, so they share one pass through the weights: 16 ms for FP16, 4.5 ms for INT4.

**Step 4. Take the slower limit.** It is 320 ms in both cases. INT4 shortened the part that was not holding anything up.

The operation count stays the same because storing a weight in 4 bits does not remove a multiplication. Weight-only INT4 kernels (the GPU routines doing the math) typically convert weights back to 16 bits just before multiplying. That unpacking can even make prefill slightly slower, so measure it.

#### Worked example 3: putting the request together

TTFT = queue wait + prefill + first token step, and E2E = TTFT + (output tokens − 1) × TPOT.

|  | FP16 weights | INT4 weights | Speedup |
| --- | --- | --- | --- |
| TTFT | 40 + 320 + 16.5 = **376.5 ms** | 40 + 320 + 5.0 = **365.0 ms** | 1.03× |
| TPOT | **16.52 ms** | **5.02 ms** | 3.3× |
| E2E, 500 output tokens | **8.62 s** | **2.87 s** | 3.0× |
| E2E, 20 output tokens | **0.69 s** | **0.46 s** | 1.5× |

The last two rows have the same model change and different benefits. The more of a request's time is spent in decode, the more INT4 helps.

#### Worked example 4: memory

**KV precision is its own setting.** Setting names differ between serving engines, but the idea looks like this:

```text
weight_precision:   int4   # changes weight bytes
kv_cache_precision: fp16   # separate choice; unchanged unless you change it
```

A full sequence here holds 4,500 tokens, so it needs $4{,}500 \times 131{,}072 \approx 0.590$ GB, whatever the weight precision.

What INT4 weights change is the **room left over**:

| Configuration | Room for KV (24 − weights − 2) | Per sequence | Sequences that fit |
| --- | --- | --- | --- |
| FP16 weights, FP16 KV | 6 GB | 0.590 GB | 10 |
| INT4 weights, FP16 KV | 17.5 GB | 0.590 GB | 29 |
| INT4 weights, INT8 KV | 17.5 GB | 0.295 GB | 59 |

INT8 is an 8-bit integer, or 1 byte. These counts are memory ceilings based on worst-case length, not promises that latency targets hold at that load.

The picture below shows the middle step: the weight block shrinks and more KV slots fit, but **each slot stays the same size**.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Two GPU memory containers. With INT4 weights the weight block is smaller and more KV slots fit, while each slot is the same size as with FP16 weights.](Attachments/ch04_it05_v1.jpg)
*Smaller weights leave more room. They do not shrink what each sequence needs.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

#### Representational: which setting reaches which result

#### Abstract: the invariant rule

For any phase, using the slower-limit model:

$$
\text{phase time} \approx \max\left(\frac{\text{operations}}{\text{compute rate}},\ \frac{\text{bytes moved}}{\text{bandwidth}}\right)
$$

**Quantization speeds a phase only if it changes the term that is currently larger.** Separately, KV footprint = tokens held × per-token bytes, using the **KV cache's** bytes per element.

#### Faded example: now with a batch

> [!question] Fill in the steps  
> Eight sequences decode together, each holding 4,000 tokens. KV stays FP16. The weights are read once per step and shared, but each sequence reads its own KV cache.
>
> 1. KV bytes read per step = 8 × ____ GB = ____ GB
> 2. FP16-weight step = (16 + ____) ÷ 1,000 GB/s = ____ ms
> 3. INT4-weight step = (4.5 + ____) ÷ 1,000 GB/s = ____ ms
> 4. Speedup = ____. Why is it different from the single-stream 3.3?

> [!check]- Answer & Why
>
> 1. 8 × 0.524 = **4.19 GB**
> 2. (16 + 4.19) ÷ 1,000 = **20.2 ms**
> 3. (4.5 + 4.19) ÷ 1,000 = **8.7 ms**
> 4. **2.3×**. Batching shares the weight read but not the KV reads. KV is now almost half of the INT4 step, and that half did not get smaller.
>
> Compute check: 8 × 16 billion operations ÷ 200 TFLOP/s = 0.64 ms, so bandwidth is still the slower limit.

---

### First-Principles Mechanism & Misconceptions

#### Why decode and prefill respond differently

**Arithmetic intensity** is operations per byte moved. Compare it with the GPU's **machine balance**, which here is computed from the effective rate: 200 TFLOP/s ÷ 1,000 GB/s = 200 operations per byte.

| Phase (weights only) | FP16 intensity | INT4 intensity | Limit |
| --- | --- | --- | --- |
| Single-stream decode | 1 | about 3.6 | Bandwidth: far below 200 |
| 4,000-token prefill | 4,000 | about 14,200 | Compute: far above 200 |

INT4 raises intensity in both rows. Decode remains far below the balance point, so its time still follows bytes. Prefill was already far above it, so reading fewer bytes buys nothing.

#### Misconception 1: "INT4 makes every phase four times faster"

- **Predict:** A 4× belief says TTFT should drop from 376.5 ms to about 94 ms.
- **Refute:** The trace shows 365.0 ms. Queue wait did not change directly, and prefill did not change.
- **Repair:** Estimate each phase separately. Decode gains depend on the ratio of **all bytes moved** before and after.

#### Misconception 2: "Quantizing the weights also shrinks the KV cache"

- **Predict:** Under this belief, 590 MB per sequence becomes about 148 MB.
- **Refute:** It stays at 590 MB. Weights are fixed numbers loaded with the model. KV entries are new numbers computed from each request, stored at their own precision.
- **Repair:** Ask two questions: "What precision are the weights?" and "What precision is the KV cache?" Weight-and-activation quantization does not answer the second one automatically, so check the configuration and the observed memory.

#### Misconception 3: "A GPU with more FLOPS will fix slow single-stream decode"

- **Predict:** Doubling compute to 400 TFLOP/s should halve TPOT.
- **Refute:** The FP16 decode step needs only 0.08 ms of arithmetic but 16.5 ms of data movement. Doubling compute leaves TPOT at about 16.5 ms. It halves long-prompt prefill instead.
- **Repair:** For bandwidth-bound decode, buy bandwidth or move fewer bytes.

#### Boundary conditions

**1. Large batches of short sequences can make decode compute-bound.** Take 192 sequences holding 200 tokens each. Arithmetic takes 15.4 ms. Data movement takes 21.0 ms with FP16 and 9.5 ms with INT4. INT4 removes the bandwidth limit, but the step can only fall to 15.4 ms: a **1.4×** gain.

**2. Weight-and-activation quantization can speed prefill,** if the hardware and kernels do the lower-precision arithmetic faster. If the effective compute rate rose 1.5× (an illustrative figure), prefill would fall from 320 ms to about 213 ms. The gain follows the compute rate, not the byte ratio.

**3. TTFT can improve through queue wait.** Suppose requests like r-1041 arrive at 0.8 per second. By Little's Law:

- **FP16:** each stays about 10.4 s (batched), so about 8.4 are in flight against 10 slots. Small bursts fill the slots.
- **INT4:** each stays about 3.4 s, so about 2.7 are in flight against 29 slots.

An illustrative queue-wait histogram for 100 requests might then look like this:

| Queue wait | FP16 count | INT4 count |
| --- | --- | --- |
| ≤ 50 ms | 70 | 96 |
| 50–250 ms | 10 | 3 |
| 250–1,000 ms | 5 | 1 |
| > 1,000 ms | 15 | 0 |

The nearest-rank p95 moves from above 1,000 ms to at most 50 ms. TTFT p95 can improve a lot while prefill stays the same. Phase-level attribution tells you which happened.

**4. None of this measures answer quality.** Whether the INT4 model is good enough for your work is the subject of the next unit.

---

### Contrasting Cases

All rows use the same model and GPU, with one request running and 40 ms of queue wait.

| Case | Change | TTFT | TPOT | E2E | KV per token |
| --- | --- | --- | --- | --- | --- |
| **A. Chat:** 500 in, 500 out | FP16 → INT4 weights | 96 → 85 ms | 16.1 → 4.6 ms | 8.13 → 2.38 s (**3.4×**) | Unchanged |
| **B. Document labeling:** 20,000 in, 6 out | FP16 → INT4 weights | 1,659 → 1,647 ms | 18.6 → 7.1 ms | 1.75 → 1.68 s (**1.04×**) | Unchanged |
| **Non-example:** 4,000 in, 500 out | FP16 → INT8 **KV only** | 376.5 → 376.3 ms | 16.5 → 16.3 ms | 8.62 → 8.49 s (**1.02×**) | **Halved** |

Case A holds an average of about 750 tokens during decode.

- **A versus B:** The same quantization gives very different results because the workloads spend their time in different phases.
- **The non-example:** This is not weight quantization. It mainly buys memory. Its speed effect grows with larger batches and longer contexts, where KV reads are a bigger share of the step. Conversion overhead can offset that gain.

---

### Exit Check (Unassisted Production)

Answer without looking back, and use no sizing calculator.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why weight-only INT4 speeds single-stream decode but not long-prompt prefill.

> [!check]- Answer & Why  
> Single-stream decode waits on data movement, and INT4 cuts the weight bytes that must be moved for every token. Long-prompt prefill waits on arithmetic, because many prompt tokens share one weight read. INT4 does not reduce the number of operations or, in weight-only kernels, raise the rate at which they run.

> [!question] 2. Discrimination  
> Start from FP16 everything, one request, 4,000 tokens held. For each separate change, say what happens to TPOT, prefill time, and KV footprint.
>
> - (a) Weights to INT4
> - (b) KV cache to INT8
> - (c) Twice the compute rate, same bandwidth
> - (d) Twice the bandwidth, same compute rate

> [!check]- Answer & Why
>
| Change | TPOT | Prefill | KV footprint | Why |
| --- | --- | --- | --- | --- |
| (a) | 16.5 → 5.0 ms | 320 ms | Same | Cuts most decode bytes |
| (b) | 16.5 → 16.3 ms | 320 ms | Halved | KV is a small share of this step |
| (c) | 16.5 ms | 160 ms | Same | Only the compute-bound phase gains |
| (d) | 16.5 → 8.3 ms | 320 ms | Same | Only the bandwidth-bound phase gains |

> [!question] 3. Novel transfer  
> **Model:** 30 billion weights, 48 layers, 8 KV heads, head dimension 128. Weights are 60 GB at FP16 and 17 GB at INT4. KV is FP16.
>
> **GPU:** 80 GB VRAM, 2,000 GB/s, 500 TFLOP/s effective, 4 GB overhead.
>
> **Request:** 10,000 prompt tokens, 300 output tokens, 100 ms queue wait. Treat 10,000 tokens as held for decode timing and 10,300 for memory planning.
>
> 1. Find TTFT, TPOT, and E2E for both weight precisions.
> 2. Find how many sequences fit in each case.
> 3. The target for this request is TTFT ≤ 1,000 ms. Does INT4 meet it? If not, what is the longest prompt that would, at the same queue wait?

> [!check]- Answer & Why  
> **KV per token:** 2 × 48 × 8 × 128 × 2 = 196,608 bytes. Reading 10,000 tokens moves 1.97 GB.
>
> **Prefill:** 10,000 × 2 × 30 billion ÷ 500 TFLOP/s = **1.2 s** for both.
>
|  | FP16 | INT4 |
| --- | --- | --- |
| TPOT | (60 + 1.97) ÷ 2,000 = 31.0 ms | (17 + 1.97) ÷ 2,000 = 9.5 ms |
| TTFT | 100 + 1,200 + 31.0 = 1,331 ms | 100 + 1,200 + 9.5 = 1,310 ms |
| E2E | 1,331 + 299 × 31.0 ≈ 10.6 s | 1,310 + 299 × 9.5 ≈ 4.15 s |
>
> **Memory:** each sequence needs 10,300 × 196,608 ≈ 2.03 GB.
>
> - FP16: (80 − 60 − 4) ÷ 2.03 → **7 sequences**
> - INT4: (80 − 17 − 4) ÷ 2.03 → **29 sequences**
>
> **Target:** INT4 misses it, because prefill alone exceeds 1,000 ms. Time available for prefill is 1,000 − 100 − 9.5 = 890.5 ms. The prefill speed is 500 TFLOP/s ÷ 60 GFLOP per token ≈ 8,333 tokens/s. The longest prompt is 0.8905 × 8,333 ≈ **7,400 tokens**.
>
> A prompt cap or a higher compute rate addresses this miss. Weight-only INT4 does not.

> [!question] 4. Spiral link: prefill  
> Prefill processes prompt tokens in parallel. On the original 8-billion-weight model and GPU, would INT4 weights speed up the prefill of a **40-token** prompt? Use both limits.

> [!check]- Answer & Why  
> Yes, in this model. Arithmetic takes 40 × 16 billion ÷ 200 TFLOP/s = **3.2 ms**. Reading the weights takes 16 ms at FP16 and 4.5 ms at INT4. Both reads are slower than the arithmetic, so prefill is bandwidth-bound and falls from 16 ms to 4.5 ms.
>
> Long-prompt prefill is compute-bound because many tokens share one weight read. With very few tokens to share it, the limit flips. The crossover is about 200 tokens at FP16. "Prefill is compute-bound" is a result to check, not a law. The saving here is only 11.5 ms.

---

### Retention Anchors

**Primitives**

- Decode step ≈ (weight bytes + KV bytes read) ÷ bandwidth, when bandwidth-bound.
- Long-prompt prefill ≈ operations ÷ compute rate.
- KV footprint = tokens held × per-token bytes at **KV** precision.

**Causal edges**

- Fewer weight bytes → faster bandwidth-bound decode.
- Fewer weight bytes → more VRAM for KV → more sequences fit → possibly shorter queue wait.
- Lower KV precision → smaller footprint per sequence and fewer KV bytes to read.
- Compute-bound phase → little or no gain from weight bytes alone.
- Larger share of time in decode → larger end-to-end benefit from INT4.

**Refuted misconceptions**

- ✗ "INT4 is 4× faster everywhere." ✓ Estimate each phase separately.
- ✗ "INT4 weights shrink the KV cache." ✓ KV precision is a separate setting.
- ✗ "More FLOPS means faster single-stream decode." ✓ Check which limit is slower.
