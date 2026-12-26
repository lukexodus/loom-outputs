## Continuous Batching and Prefill–Decode Interference

### Advance Organizer

You already have the two phases of a request. **Prefill** processes all prompt tokens in parallel and is usually limited by compute. **Decode** produces one token at a time and is limited by how fast the model weights can be read from memory. From ch02.it05, **batched decode** lets one read of the weights produce a token for every request in the batch.

This unit asks what happens when both phases share one GPU at the same time.

| Term | Plain meaning |
| --- | --- |
| **Engine** | The serving software that runs the model on the GPU (vLLM is one) |
| **Step** | One forward pass over everything currently scheduled |
| **Batch** | The requests taking part in a step |
| **Scheduler** | The part of the engine that picks who is in the next step |
| **Stall** | An unusually long pause between two tokens in a stream |
| **Chunk** | One slice of a long prompt, processed in one step |

**The problem it solves:** your chat users see smooth streaming, then everyone freezes for a second. No errors appear and the queue is empty. You need to know why.

> [!question] Entry Prediction  
> One server is streaming replies to 20 users. Each receives a new token every 10 ms. A 21st user sends a 30,000-token document.
>
> 1. Must the newcomer wait until all 20 replies finish?
> 2. What happens to the 20 users' 10 ms token gap: no change, a rise to about 11 ms, or a pause of more than 1 second?

> [!check]- Answer & Why
>
> 1. **No.** With continuous batching, the newcomer can join at the next step boundary, provided the engine has room.
> 2. **A pause of more than 1 second** (on the example hardware below, with no chunking). Joining quickly is exactly what causes it. The newcomer's huge prompt goes into a step that the 20 users also depend on.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: who is on the bus?

The engine limit here is 3 requests at once. A needs 6 more tokens, B needs 2, C needs 4. D arrives after step 1 and needs 3. Prompts are short.

- **Static batching:** the batch is fixed until every member finishes.
- **Continuous batching** (also called per-step batching): membership is re-decided after *every* step.

| Step | Static batch | Continuous batch |
| --- | --- | --- |
| 1 | A B C | A B C |
| 2 | A B C | A B C (B finishes) |
| 3 | A · C | A **D** C |
| 4 | A · C | A D C (C finishes) |
| 5 | A · · | A D (D finishes) |
| 6 | A · · | A (A finishes) |
| 7–9 | **D** · · | done |

D finishes at step 5 instead of step 9. Empty seats (`·`) get refilled.

#### Representational: the scheduler loop

```mermaid
flowchart TD
    A["Step boundary"] --> B["Remove finished requests"]
    B --> C{"Room free and a request waiting?"}
    C -- yes --> D["Admit it and schedule its prompt work"]
    C -- no --> E["Run one step for the whole batch"]
    D --> E
    E --> F["Each decoding request gets 1 token"]
    F --> A
```

The key edge is the last one. No token leaves the step until the **whole step** is done.

#### Worked Example 1: the 30,000-token join

The figures below are round, illustrative numbers, not a specific product.

| Quantity | Value |
| --- | --- |
| Model | 8 billion weights × 2 bytes = 16 GB |
| Work per token | 2 FLOPs × 8 billion = 16 GFLOP |
| GPU achieved compute | 400 TFLOP/s = 400,000 GFLOP/s |
| GPU memory bandwidth | 1.6 TB/s = 1,600 GB/s |

**Step 1. Time an ordinary decode step with 20 users.** Both limits matter, so compute both.

$$
\text{compute} = \frac{20 \times 16}{400{,}000} = 0.8 \text{ ms} \qquad \text{weight read} = \frac{16}{1{,}600} = 10 \text{ ms}
$$

The slower limit wins: **10 ms**. This is the users' normal token gap.

**Step 2. Add the document to the next step.** Its 30,000 prompt tokens are all processed in that one step.

$$
\text{compute} = \frac{(30{,}000 + 20) \times 16}{400{,}000} \approx 1.201 \text{ s}
$$

The weight read is still 10 ms. Compute is now the slower limit, so the step takes **about 1.2 s**.

**Step 3. Ask who waits.** The 20 users' next tokens come out of that same step. Their gap goes from 10 ms to 1,201 ms, about 120 times longer.

Some engines run the prefill alone and pause decoding instead of mixing them. The running users still wait about 1.2 s.

This estimate counts only the basic weight arithmetic. Real long prompts carry extra work, so treat 1.2 s as optimistic.

#### The same event in server telemetry

```text
step  start(s)  running  waiting  step contents                      duration
501   12.000    20       0        20 decode                          10 ms
502   12.010    20       0        20 decode                          10 ms
503   12.020    21       0        20 decode + 30,000 prompt tokens   1,201 ms
504   13.221    21       0        21 decode                          10 ms
```

Note the `waiting` gauge: it stays at **0**. Nothing queued, yet 20 users froze.

#### Splitting the prompt

**Chunked prefill** processes a long prompt as several slices over several steps. Each step carries one slice plus one token of work for every decoding request.

**Worked Example 2: 2,000-token chunks**

1. Step time: $(2{,}000 + 20) \times 16 / 400{,}000 = 80.8$ ms. This exceeds the 10 ms weight read.
2. Number of steps: $30{,}000 / 2{,}000 = 15$.
3. Document's prefill time: $15 \times 80.8 = 1{,}212$ ms.
4. Running users now see 15 gaps of about 81 ms instead of one gap of 1,201 ms.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 215" role="img" aria-label="Token arrival timeline for user A with and without chunked prefill (svg_diagram)">  
<title>User A token arrivals with and without chunking (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="215" fill="`#ffffff`" />  
<text x="10" y="18" font-family="sans-serif" font-size="13" font-weight="bold" fill="`#111111`">User A's token arrivals (svg_diagram)</text>  
<text x="10" y="66" font-family="sans-serif" font-size="12" fill="`#111111`">No chunking</text>  
<text x="10" y="136" font-family="sans-serif" font-size="12" fill="`#111111`">2,000 chunks</text>  
<path stroke="`#1f4e9c`" stroke-width="1.5" d="M130 50v24M133.7 50v24M137.5 50v24M141.2 50v24M144.9 50v24M148.7 50v24M152.4 50v24M156.1 50v24M159.9 50v24M163.6 50v24M167.3 50v24M615.7 50v24M619.4 50v24M623.2 50v24M626.9 50v24M630.6 50v24M634.4 50v24M638.1 50v24M641.8 50v24M645.6 50v24M649.3 50v24M653 50v24M656.8 50v24M660.5 50v24M664.2 50v24M668 50v24M671.7 50v24" />  
<path stroke="`#1f4e9c`" stroke-width="1.5" d="M130 120v24M133.7 120v24M137.5 120v24M141.2 120v24M144.9 120v24M148.7 120v24M152.4 120v24M156.1 120v24M159.9 120v24M163.6 120v24M167.3 120v24M197.5 120v24M227.7 120v24M257.8 120v24M288 120v24M318.2 120v24M348.3 120v24M378.5 120v24M408.7 120v24M438.8 120v24M469 120v24M499.2 120v24M529.3 120v24M559.5 120v24M589.7 120v24M619.9 120v24M623.6 120v24M627.4 120v24M631.1 120v24M634.8 120v24M638.6 120v24M642.3 120v24M646 120v24M649.8 120v24M653.5 120v24M657.2 120v24M661 120v24M664.7 120v24M668.4 120v24M672.1 120v24" />  
<line x1="167.3" y1="34" x2="167.3" y2="178" stroke="`#b00020`" stroke-width="1" stroke-dasharray="4 3" />  
<text x="172" y="40" font-family="sans-serif" font-size="11" fill="`#b00020`">document arrives</text>  
<line x1="174" y1="62" x2="609" y2="62" stroke="`#b00020`" stroke-width="2" />  
<text x="391" y="56" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#b00020`">one freeze of 1.2 s</text>  
<text x="391" y="162" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">15 pauses of 81 ms</text>  
<line x1="130" y1="178" x2="690" y2="178" stroke="`#111111`" stroke-width="1" />  
<path stroke="`#111111`" d="M130 178v5M316.7 178v5M503.3 178v5M690 178v5" />  
<g font-family="sans-serif" font-size="11" fill="`#111111`" text-anchor="middle"><text x="130" y="197">0 ms</text><text x="316.7" y="197">500</text><text x="503.3" y="197">1,000</text><text x="690" y="197">1,500</text></g>  
</svg>

The GPU work for the document did not disappear. It was spread out, so decode tokens could slip between the slices.

#### Abstract invariant

For one step:

$$
T_{\text{step}} = \max\left(\frac{(P + D) \times F}{C},\ \frac{W}{B}\right)
$$

- $P$: prompt tokens processed in this step
- $D$: number of decoding requests
- $F$: FLOPs per token
- $C$: achieved compute (FLOP/s)
- $W$: weight bytes
- $B$: memory bandwidth (bytes/s)

**Rule:** every request in a step waits $T_{\text{step}}$. Chunking works by capping $P$.

#### Faded Example

> [!question] Complete steps 2–4  
> Same model and GPU. **10** users are decoding. A **12,000**-token prompt arrives.
>
> 1. *(Given)* Compute time per token is $16/400{,}000$ s $= 0.04$ ms. The weight read is 10 ms.
> 2. With no chunking, how long is the joining step?
> 3. With 1,000-token chunks, how long is each step, and how long does the newcomer's prefill take?
> 4. How does the running users' worst gap change?

> [!check]- Answer & Why  
> 2. $(12{,}000 + 10) \times 0.04 = 480$ ms. It exceeds 10 ms, so compute sets the time.  
> 3. $(1{,}000 + 10) \times 0.04 = 40.4$ ms per step. There are 12 steps, so about 485 ms in total.  
> 4. It falls from about 480 ms to about 40 ms. The newcomer pays only about 5 ms extra in this simplified model.

### First-Principles Mechanism & Misconceptions

#### Why this happens

1. Each step runs the model once, so membership can change **between** steps. That makes continuous batching possible.
2. A step cannot hand out some requests' tokens early in this model. That ties everyone to the slowest total.
3. A decode request adds little compute (one token). A long prompt adds thousands of tokens of compute.
4. So one newcomer can flip the step from memory-limited (10 ms) to compute-limited (1.2 s).

**Boundary conditions**

- A newcomer joins only at a step boundary, and only if the engine has room. Otherwise it waits in the queue.
- A request's decode cannot start until its whole prompt is processed.
- Two long prompts arriving together must share the chunk allowance, so at least one gets its first token later.

#### Misconception 1: "New requests wait for the current batch to finish"

> [!question] Predict  
> A batch has three replies with hundreds of tokens left and one free seat. When can a new short request start?

> [!check]- Answer & Why  
> **Refute:** it starts at the next step boundary, about one step away, not after hundreds of steps. D did the same in the table once a seat opened.
>
> **Repair:** think "the batch is re-formed every step". Waiting comes from having no room, not from an unfinished batch.

#### Misconception 2: "A long prompt slows only its sender"

> [!question] Predict  
> In the telemetry above, which streams have a 1,201 ms gap at step 503?

> [!check]- Answer & Why  
> **Refute:** all 20 running streams. The newcomer also waits, but it had no stream yet to interrupt.
>
> **Repair:** a long prompt is a cost to **everyone sharing its steps on that replica**.

#### How small should chunks be?

| Prompt tokens per step | Step time | Steps | Document's prefill | Others' worst gap |
| --- | --- | --- | --- | --- |
| 30,000 (no chunking) | 1,201 ms | 1 | 1.20 s | 1,201 ms |
| 2,000 | 81 ms | 15 | 1.21 s | 81 ms |
| 500 | 21 ms | 60 | 1.25 s | 21 ms |
| 100 | 10 ms | 300 | **3.00 s** | 10 ms |

At 100 tokens, compute needs only 4.8 ms, but each step still spends 10 ms reading the weights. You pay for 300 reads and leave compute idle.

To hit a gap target, rearrange for $P$ (valid while compute is the slower limit):

$$
P = \frac{T_{\text{step}} \times C}{F} - D
$$

For a 50 ms target: $P = (0.05 \times 400{,}000)/16 - 20 = 1{,}230$ tokens.

**What chunking trades away:** the long request's first token arrives later, in exchange for shorter pauses for everyone else. In this table the penalty is small until chunks become tiny. Real engines add per-chunk overhead that this model leaves out, so measure on your own workload.

#### The setting in practice

In vLLM's current engine design (called V1), chunked prefill comes switched on. The knob you tune is `max_num_batched_tokens`, a per-step token allowance. The scheduler fills it with waiting decode work first, and prompt tokens get what is left. With 20 decoders, an allowance of 2,020 gives the 2,000-token chunk above. [docs.vllm.ai](https://docs.vllm.ai/en/v0.10.0/configuration/optimization.html)[docs.vllm.ai](https://docs.vllm.ai/en/v0.10.2/configuration/optimization.html)

The vLLM documentation describes the same trade: a lower allowance favors the gap between tokens, a higher one favors time to first token. Defaults have differed between versions, so check the version you run. [docs.vllm.ai](https://docs.vllm.ai/en/v0.10.0/configuration/optimization.html)

**Gateway lever:** you can also route very long prompts to a separate group of replicas, so they never share steps with chat users. The price is that each group needs its own spare capacity.

#### Where the stall hides in histograms

Take 20 users, each receiving 200 tokens (199 gaps), all running when the document arrives. That gives 3,980 gaps.

| Gap bucket | No chunking | 2,000-token chunks |
| --- | --- | --- |
| 0–10 ms | 3,960 | 3,680 |
| over 10 to 100 ms | 0 | 300 |
| over 100 to 1,000 ms | 0 | 0 |
| over 1,000 to 2,500 ms | 20 | 0 |
| **Nearest-rank p99** | **10 ms** | **81 ms** |
| **Longest gap** | **1,201 ms** | **81 ms** |

Every user froze, yet pooled p99 reads 10 ms, because the stalls are only 0.5% of gaps. After the fix, p99 looks **worse** although the freeze is gone. Watch a higher percentile or the longest gap per request, not p99 alone.

### Contrasting Cases

All cases use the same model and 20 running users, with no chunking.

| Case | Joining step | What running users see | Deciding reason |
| --- | --- | --- | --- |
| **A.** 30,000-token document | 1,201 ms | Freeze | Prompt compute far exceeds the 10 ms read |
| **B.** 200-token chat message | 10 ms (compute is 8.8 ms) | Nothing | Compute stays under the read time |
| **C.** Case A, GPU with twice the compute, same bandwidth | about 600 ms | Shorter freeze; normal gap **still 10 ms** | Compute governs the prefill, bandwidth governs the decode step |
| **Non-example:** 20 more decoding users join | 10 ms (compute is 1.6 ms) | Nothing | More decoders share the same weight read |

Case C refutes "more FLOPs makes token streaming faster". Extra compute shortens the stall but does nothing for the ordinary decode gap here.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> In two sentences, explain why one user's long prompt can delay another user's next token.

> [!check]- Answer & Why  
> Both take part in the same step (or the decode waits for the prefill step), and the next token is released only when that step ends. The long prompt adds enough compute to make the step far longer than an ordinary decode step.

> [!question] 2. Discrimination  
> Which trace shows prefill–decode interference?
>
> - **X:** every stream on one replica pauses for 0.9 s at the same moment, and `waiting` is 0.
> - **Y:** one stream pauses for 0.9 s while the others on that replica stay steady.
> - **Z:** `waiting` climbs and new requests start late, but running streams stay steady.

> [!check]- Answer & Why  
> **X.** A long step delays everyone in it at once. Y affects only one stream, so a long shared step cannot explain it; look at that user's connection or client. Z is queueing for room, with no stretched steps.

> [!question] 3. Novel transfer  
> A model has 14 GB of weights and needs 14 GFLOP per token. The GPU achieves 280 TFLOP/s and 1.4 TB/s. **8** users are decoding when a **10,000**-token prompt arrives.
>
> 1. What is the unchunked stall?
> 2. What is the largest chunk that keeps gaps at or below 30 ms?
> 3. Roughly how long is the newcomer's prefill at that chunk size?
> 4. What goes wrong with 100-token chunks?

> [!check]- Answer & Why  
> Compute time per token is $14/280{,}000$ s $= 0.05$ ms. The weight read is $14/1{,}400$ s $= 10$ ms.
>
> 1. $(10{,}000 + 8) \times 0.05 \approx 500$ ms.
> 2. $30 = 0.05 \times (P + 8)$, so $P = 592$ tokens.
> 3. It takes 17 steps: 16 full steps of 30 ms plus a last step of about 27 ms (528 prompt tokens), so about 507 ms.
> 4. Compute is $108 \times 0.05 = 5.4$ ms, so each step costs the 10 ms read. The 100 steps take 1 s, about double, while the gap improves only from 30 to 10 ms.

> [!question] 4. Spiral link (ch01.it01 and ch01.it06)  
> A 400-token reply has gaps of 10 ms, except for one gap of 1,200 ms. What is its TPOT, and why is that number misleading?

> [!check]- Answer & Why  
> There are 399 gaps. TPOT $= (398 \times 10 + 1{,}200)/399 \approx 13$ ms. It looks only slightly slow, but the user watched the text stop for over a second. An average spreads one large pause across hundreds of small gaps.

### Retention Anchors

**Primitives**

- **Continuous batching:** batch membership is re-decided every step.
- **Step:** everyone in it waits for all of it.
- **Chunked prefill:** caps the prompt tokens processed per step.

**Causal edges**

- Long prompt → more compute in one step → longer step → stall for all running streams.
- Smaller chunk → shorter gaps for others → later first token for the long request.
- Chunk too small → compute idles while weights are re-read → prefill stretches sharply.
- More compute → shorter prefill stall; the memory-limited decode gap stays the same.

**Refuted**

- ✗ "New requests wait for the whole batch to finish."
- ✗ "A long prompt slows only its sender."
- ✗ "A healthy p99 gap or empty queue means nobody stalled."
