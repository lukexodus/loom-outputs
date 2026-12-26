## Running Out of Blocks: Preemption and Admission Limits

### Advance Organizer

**Where you are.** You can size a KV cache, and you have seen why handing it out in small blocks wastes less memory. This unit covers what happens when those blocks run out.

**Two refreshers:**

- **PagedAttention:** KV memory is cut into fixed-size blocks that are handed out on demand, and a block table records which blocks each request owns.
- **Gauges and counters:** a gauge shows the value at the moment you read it, while a counter only goes up, so events between reads still show in it.

**Four terms used below:**

| Term | Plain meaning |
| --- | --- |
| Block pool | All the KV blocks set aside on the GPU |
| Scheduler | The server code that picks which requests take part in each step |
| Admit | Move a request from the waiting line into the running batch |
| Preempt | Pause a running request and take its blocks back |

**The problem solved.** A server admits a request based on the memory it needs *now*, but every running request keeps growing as it generates. You need to predict what breaks, for whom, and which setting stops it.

> [!question] Entry Prediction  
> Four requests are running, admitted in the order A, B, C, D. The pool has **zero free blocks**, and request **C** needs one more block to write its next token.
>
> What happens? (1) The server crashes with out-of-memory. (2) C is paused. (3) Some other request is paused. (4) Every request slows down equally.
>
> Commit to one answer, and name the request you expect to be affected.

> [!check]- Answer & Why  
> **(3), under the common first-come, first-served rule: D is paused.** The last request admitted gives up its blocks so that earlier ones can finish. C needs the block, but C is not the one that loses.
>
> Nothing crashes, because the pool was reserved in advance. An empty pool is a bookkeeping event that the scheduler handles.

---

### Concrete-to-Abstract Model

#### The bytes first

The model has 32 layers, 8 key/value heads, head dimension 128, and 2-byte (FP16) cache values.

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 = 128 \text{ KiB}
$$

A block holds 16 tokens, so one block is $16 \times 128$ KiB $= 2$ MiB. After weights and overhead, assume 6 GiB of VRAM remains for the pool:

$$
\text{pool} = \frac{6 \times 1024 \text{ MiB}}{2 \text{ MiB}} = 3{,}072 \text{ blocks} = 49{,}152 \text{ tokens}
$$

#### The incident

At time 0, four long agent requests are running. Each request's current last block happens to be exactly full.

| Request (admission order) | Tokens held (prompt + output) | Blocks |
| --- | --- | --- |
| A | 12,800 | 800 |
| B | 11,200 | 700 |
| C | 14,400 | 900 |
| D (10,300 prompt + 100 output) | 10,400 | 650 |
| **Free** |  | **22** |

Each request gains one token per step, so each takes a new block every 16 steps. At steps 1, 17, 33, 49 and 65, the four take 4 blocks, leaving 18, 14, 10, 6 and then 2 free. At **step 81** four blocks are needed and only two exist. A and B get them. C asks next, so **D is preempted**.

With 25 ms per step, step 81 arrives about 2 seconds in. Here is the telemetry:

| Time | Running | Waiting | KV pool used | Preemption counter | What D's user sees |
| --- | --- | --- | --- | --- | --- |
| 0.0 s | 4 | 0 | 99% | 17 | Tokens streaming |
| 2.0 s | 3 | 1 | 79% | **18** | Stream goes silent |
| 9.9 s | 3 | 1 | 81% | 18 | Still silent |
| 10.0 s | 3 | 0 | 75% | 18 | A finished; D is re-admitted |
| 12.1 s | 3 | 0 | 75% | 18 | Tokens resume |

D cannot return at 2.0 s. It needs 655 blocks and only 654 are free. This example assumes the scheduler re-admits a paused request only when all its blocks fit. Some servers instead refill it piece by piece, which risks pausing it again.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 170" role="img" aria-label="Block pool before and after request D is preempted">  
<title>Block pool before and after preemption (svg_diagram)</title>  
<rect x="0" y="0" width="620" height="170" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="10" y="20">Step 80: 2 blocks free (svg_diagram)</text>  
<rect x="10" y="28" width="157.2" height="36" fill="`#a9c8f0`" stroke="`#111111`" />  
<rect x="167.2" y="28" width="137.7" height="36" fill="`#b9e0b0`" stroke="`#111111`" />  
<rect x="304.9" y="28" width="176.8" height="36" fill="`#f6d58e`" stroke="`#111111`" />  
<rect x="481.7" y="28" width="127.9" height="36" fill="`#f2a9a0`" stroke="`#111111`" />  
<text x="60" y="51">A 805</text>  
<text x="208" y="51">B 705</text>  
<text x="365" y="51">C 905</text>  
<text x="520" y="51">D 655</text>  
<text x="10" y="100">Step 81: D preempted, its blocks return to the pool</text>  
<rect x="10" y="108" width="157.4" height="36" fill="`#a9c8f0`" stroke="`#111111`" />  
<rect x="167.4" y="108" width="137.9" height="36" fill="`#b9e0b0`" stroke="`#111111`" />  
<rect x="305.3" y="108" width="177" height="36" fill="`#f6d58e`" stroke="`#111111`" />  
<rect x="482.3" y="108" width="127.7" height="36" fill="`#ffffff`" stroke="`#111111`" stroke-dasharray="5 3" />  
<text x="60" y="131">A 806</text>  
<text x="208" y="131">B 706</text>  
<text x="365" y="131">C 906</text>  
<text x="512" y="131">free 654</text>  
</g>  
</svg>

The life of a request now has a backward arrow:

```mermaid
flowchart LR
    W["Waiting line"] -->|"under running limit and blocks free"| R["Running"]
    R -->|"finished: blocks returned"| F["Done"]
    R -->|"pool empty: latest admitted is paused"| P["Preempted: blocks released"]
    P -->|"rejoins at front of line"| W
```

#### The invariant

At every step:

$$
\sum_{\text{running requests}} \text{blocks held} \le \text{blocks in pool}
$$

When the next step would break this, the scheduler **removes a request** so the total still fits.

#### Two ways to pause: swap or recompute

- **Swap:** copy the paused request's KV blocks to ordinary CPU memory, then copy them back later.
- **Recompute:** throw the blocks away, then run prefill again over the prompt *plus the tokens already generated*.

Either way, text already streamed to the user is kept. For D, assume a prefill speed of 5,000 tokens/s (from traces) and a CPU–GPU link of 20 GB/s.

|  | Swap | Recompute |
| --- | --- | --- |
| Work to restore D | 655 blocks ≈ 1.37 GB, out and back | 10,480 tokens of prefill |
| Estimated time | ≈ 0.14 s | ≈ 2.1 s |
| Wait for free blocks | 8 s | 8 s |
| Silence seen by user | ≈ 8.1 s | ≈ 10.1 s |
| Extra cost | CPU memory and transfer handling | GPU time spent twice on the same tokens |

This is a simple transfer estimate, and real swap overhead depends on the implementation and block size. Notice that **the wait is the largest part in both columns**. Choosing how to pause does not fix having paused.

#### What real servers do (vLLM, checked December 2026)

- vLLM's V1 engine uses recompute rather than swap by default. [docs.vllm.ai](https://docs.vllm.ai/en/stable/configuration/optimization/)
- Under first-come, first-served, it evicts the most recently admitted request. With priority scheduling, the victim is chosen by priority, then arrival time. [github](https://github.com/vllm-project/vllm/issues/54644)[docs.vllm.ai](https://docs.vllm.ai/en/v0.14.0/api/vllm/v1/core/sched/scheduler/)
- The KV pool is reserved up front as a set share of GPU memory. [docs.vllm.ai](https://docs.vllm.ai/en/stable/configuration/optimization/)

Other servers may choose differently, so check your server's policy before predicting a victim.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: what did D feel, and what would have prevented it?

D's time to first token (TTFT) was 2.5 s, its time per output token (TPOT) is 25 ms, and it produces 400 tokens.

**Step 1: the normal end-to-end time.**

$$
\text{E2E} = 2.5 + 399 \times 0.025 \approx 12.5 \text{ s}
$$

*Why:* you need a baseline before you can size the damage.

**Step 2: the stall.**

$$
\text{gap} \approx \text{wait for blocks} + \frac{\text{tokens to recompute}}{\text{prefill speed}} = 8 + \frac{10{,}480}{5{,}000} \approx 10.1 \text{ s}
$$

*Why:* recompute covers 10,300 prompt tokens **and** 180 generated ones.

**Step 3: what the usual metrics report.** E2E becomes about 22.6 s.

$$
\text{TPOT} = \frac{22.6 - 2.5}{399} \approx 50 \text{ ms}
$$

*Why it matters:* D's TTFT looks fine and its TPOT "only" doubled. Neither number says the user stared at a frozen screen for 10 seconds. If the gateway gives up after 8 s of silence, it may also retry and add more load.

**Step 4: check the neighbours.** D's recompute is a long prefill that joins the running batch. It can slow B's and C's decode steps. Chunked prefill limits how much each step is delayed, but the work is still there.

**Step 5: find a limit that guarantees no preemption.** The **limit on running sequences** caps how many requests may run at once, whatever the pool looks like right now. Suppose prompts are capped at 14,000 tokens and `max_tokens` is 1,360. The longest request then holds 15,360 tokens, or 960 blocks.

$$
N_{\text{safe}} = \left\lfloor \frac{3{,}072}{960} \right\rfloor = 3
$$

The brackets mean "round down". *Why it works:* even if all three reach maximum length, they need only 2,880 blocks.

**Step 6: price the fix.** With limit 3, D waits in line until A finishes. D arrived 5 s before time 0, so it waits 15 s, then prefills for about 2.1 s.

| D's experience | Limit 4 (what happened) | Limit 3 |
| --- | --- | --- |
| TTFT | 2.5 s | ≈ 17 s |
| Longest silence mid-stream | 10.1 s | ≈ 0.025 s |
| E2E | 22.6 s | ≈ 27 s |

**A running limit moves the waiting to before the first token. It does not add capacity.** It is better if your SLO forbids mid-stream freezes, and it can break a tight TTFT SLO. Waiting before the first token does give the gateway a chance to send the request elsewhere or return a 429.

#### Why the counter is the tail-latency signal

Take 100 requests, 2 of them preempted, and record each one's longest silence between tokens:

| Longest gap | ≤ 0.1 s | 0.1–1 s | 1–5 s | 5–20 s |
| --- | --- | --- | --- | --- |
| Requests | 93 | 5 | 0 | **2** |

With nearest-rank percentiles, p50 is the 50th sorted value and p95 is the 95th, so both look healthy. **p99 is the 99th value, which is one of the stalled requests.** The two separate humps are two different populations. Average tokens/sec hides this, and it says nothing about how long any one user waited.

The pool-usage gauge can also miss it. A dashboard reading every 15 s could land before and after the full moment. The preemption counter cannot lose it. In vLLM, watch `vllm:num_preemptions_total` alongside the gauge `vllm:kv_cache_usage_perc`. A rising counter that lines up with a worse p99 is strong evidence, which you confirm in the slow requests' traces. [hivenet](https://www.hivenet.com/post/vllm-request-preemption-hivenet-router)[spheron](https://www.spheron.network/blog/vllm-gpu-memory-utilization-guide-fix-low-throughput-and-oom/)

#### Faded example: your turn

> [!question] Fill in the blanks  
> Same model (2 MiB blocks), with a **2,048-block** pool. Admission order is E, F, G, and each current block is exactly full.
>
| Request | Tokens held | Blocks |
| --- | --- | --- |
| E | 9,600 | 600 |
| F | 12,800 | 800 |
| G | 10,240 | 640 |
>
> TPOT is 20 ms, prefill speed is 6,000 tokens/s, the server recomputes, and the paused request waits 5 s for blocks. Prompts are capped at 12,000 tokens and `max_tokens` is 1,600.
>
> 1. Free blocks at the start: ____
> 2. The step at which someone is preempted, and who: ____
> 3. Tokens to recompute: ____
> 4. Length of the silence: ____
> 5. Running limit that guarantees no preemption: ____

> [!check]- Answer & Why
>
> 1. $2{,}048 - 2{,}040 = 8$ free blocks.
> 2. Step 1 leaves 5 and step 17 leaves 2. At **step 33**, E and F take the last two, and **G** is preempted. G is both the one asking and the latest admitted.
> 3. G gained 32 tokens in steps 1–32, so $10{,}240 + 32 = 10{,}272$.
> 4. $5 + 10{,}272 / 6{,}000 \approx 6.7$ s. The normal gap was 0.02 s.
> 5. The longest request holds 13,600 tokens, which is 850 blocks. $\lfloor 2{,}048 / 850 \rfloor = 2$.
>
> **Why the limit is 2 and not 3:** three requests may fit today, but the guarantee has to cover all of them growing to the cap.

#### Misconception repair

> [!question] "If we run out of KV blocks, the server crashes with out-of-memory." True?

> [!check]- Answer & Why  
> **No.** The pool is reserved before traffic arrives, and blocks are handed out *inside* that reservation. When it is empty, the scheduler preempts. It does not ask the GPU for more memory. The symptom is silent stalls and a rising counter, with no crash and possibly no errors at all.
>
> Out-of-memory can still happen for **other** reasons, for example if the pool's share is set so high that activations and runtime overhead no longer fit.
>
> "No OOM in the logs" therefore tells you nothing about whether users are being preempted.

---

### Exit Check (Production & Transfer)

> [!question] A new service  
> The model has **40 layers**, 8 key/value heads, head dimension 128, and FP16 cache. Blocks hold 16 tokens and the pool is 10 GiB. Prompts are capped at 6,000 tokens and `max_tokens` is 2,000. At the 95th percentile, a request holds 4,000 tokens. Someone raised the running limit to **32** "for throughput".
>
> Over 10 minutes there were 2,000 requests and 40 preemptions, each of a different request. p50 TPOT is flat, p99 longest-gap is 6 s, there are no OOM errors, and the pool gauge never read 100%.
>
> 1. A colleague says it cannot be memory. Explain causally why they are wrong, and why p50 did not move.
> 2. Twelve requests are running, R1 to R12 in admission order, and R3 needs a block from an empty pool. Who is paused (first-come, first-served)?
> 3. What limit guarantees no preemption? What limit does p95 planning suggest, and what risk does it keep?
> 4. The team insists on 16 running requests **and** zero preemption. What must change?

> [!check]- Answer & Why  
> **Block size:** $2 \times 40 \times 8 \times 128 \times 2 = 160$ KiB per token, so a block is 2.5 MiB. The pool is $10{,}240 / 2.5 = 4{,}096$ blocks.
>
> 1. The limit of 32 lets in more requests than can all grow to their needed length. When the pool empties, preemption avoids a crash. The gauge only samples moments, so it can miss full ones. Only $40 / 2{,}000 = 2\%$ of requests were paused, which is far from the middle of the distribution (p50) but inside the slowest 5% only partly, and large enough to set p99. p95 can therefore also look normal.
> 2. **R12**, the latest admitted, even though R3 is the one that needs the block.
> 3. The longest request holds 8,000 tokens, or 500 blocks, so the guaranteed limit is $\lfloor 4{,}096 / 500 \rfloor = 8$. The p95 length is 250 blocks, giving $\lfloor 4{,}096 / 250 \rfloor = 16$. A limit of 16 still allows preemption when several unusually long requests run together. A limit of 8 trades that risk for more queue wait and higher TTFT.
> 4. Solve for the length: $4{,}096 / 16 = 256$ blocks, or **4,096 tokens** of prompt plus output per request. Lower the prompt cap and `max_tokens` to fit, or enlarge the pool to $16 \times 500 = 8{,}000$ blocks (about 19.5 GiB), or spread the requests over more replicas. Raising the limit alone cannot do it.

---

### Retention Anchors

**Core primitives**

- **Preemption:** pausing a running request to reclaim its blocks, then restoring it by swap or recompute.
- **Running limit:** a cap on how many requests run at once (in vLLM, `max_num_seqs`). [github](https://github.com/vllm-project/vllm/blob/main/docs/configuration/optimization.md)
- **Preemption counter:** the running total of pauses, and a direct clue for tail stalls.

**Causal edges**

- Admission on current size → requests grow → pool empties → latest admitted is paused.
- Pause → wait for blocks + restore time → one long silent gap → p99 rises while p50 stays flat.
- Lower limit → less preemption → more queue wait → higher TTFT.

**Safe-limit rule**

$$
N_{\text{safe}} = \left\lfloor \frac{\text{pool blocks}}{\text{blocks for the longest allowed request}} \right\rfloor
$$

**Boundary conditions**

- The guarantee holds only if length caps are actually enforced.
- If one request alone cannot fit in the pool, pausing others cannot save it. It has to be rejected or shortened.
- Which request is paused, and how, depends on the server and its scheduling policy.
- An occasional preemption may be acceptable if your SLO still passes. Judge it by the percentile, threshold and window you committed to.
