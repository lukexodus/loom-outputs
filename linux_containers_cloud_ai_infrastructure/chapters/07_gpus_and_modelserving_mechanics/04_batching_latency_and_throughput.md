## Batching, Latency, and Throughput

### Advance Organizer

**Where you are:** Chapter 7, GPUs and Model-Serving Mechanics. You know how one request moves through a model. Now several requests share one GPU.

**Two refreshers:**

- **Inside an inference request:** the model first reads the whole prompt (**prefill**), then produces output one token at a time (**decode**).
- **Percentiles:** p95 is the value that 95% of observations are at or below, and Prometheus can estimate it from histogram buckets.

**The problem:** a GPU serving one user at a time wastes much of its ability to do arithmetic in parallel. Serving many together helps, but it changes how fast each user's answer arrives. You need to measure both effects.

**Words used in this unit:**

| Term | Plain meaning |
| --- | --- |
| **Prompt** | The input text sent to the model, counted in tokens |
| **Batch** | The requests the GPU works on together |
| **Step** | One round of GPU work on the batch |
| **Slot** | One place in the batch, holding one request |
| **Batch scheduler** | The loop in the serving program that picks who is in each step (not the Kubernetes scheduler, which places pods on nodes) |

> [!question] Entry Prediction  
> A GPU is producing tokens for requests A and B, one step every 30 ms. Request C arrives with a prompt and joins at the next step.
>
> 1. In the step where C's prompt is read, is the wait for A's next token shorter, the same, or longer?
> 2. Must C wait for A and B to finish before it starts?

> [!check]- Answer & Why
>
> 1. **Longer.** C's prompt reading is extra work inside the same step, and A's token is not ready until the whole step ends.
> 2. **Not necessarily.** If the scheduler can change the batch between steps and a slot is free, C waits only for the step already running.

---

### Concrete-to-Abstract Model

#### A grounded case

Suppose every request is already decoding. We use this **toy cost model**, with numbers invented to make the arithmetic easy:

$$
\text{step time} = 20\text{ ms} + 5\text{ ms} \times (\text{number of requests})
$$

Each request gets one token per step.

| Requests in batch | Step time | Tokens/s seen by each request | Tokens/s from the whole GPU |
| --- | --- | --- | --- |
| 1 | 25 ms | 40 | 40 |
| 2 | 30 ms | 33.3 | 66.7 |
| 4 | 40 ms | 25 | 100 |
| 8 | 60 ms | 16.7 | 133.3 |

Read the last two columns in opposite directions. As the batch grows, **each user gets slower** while **the GPU gets more done**.

**Why?** Decoding is usually bandwidth-bound: much of the time goes into reading the model's weights from GPU memory. One read of the weights can serve every request in the step, which is the shared 20 ms. Each request still needs its own arithmetic and its own KV cache access, which is the extra 5 ms.

#### The first new idea: continuous batching

**Continuous batching** means the batch can change **between any two steps**. Finished requests leave, and waiting requests can take free slots.

```mermaid
flowchart TD
    B["Step boundary"] --> F["Finished requests leave and free their slots"]
    F --> J["Waiting requests join free slots"]
    J --> R["GPU runs one step: joiners prefill, others decode"]
    R --> T["Each request in the step gets one token at the same moment"]
    T --> B
```

#### Three measurements

**Time to first token (TTFT)** is how long a request waits for its first output token, including any waiting before it joins the batch.

$$
\text{TTFT} = t_{\text{first token}} - t_{\text{arrival}}
$$

**Time per output token (TPOT)** is the average gap between one request's output tokens, after the first.

$$
\text{TPOT} = \frac{t_{\text{last token}} - t_{\text{first token}}}{N - 1}
$$

Here $N$ is the number of output tokens. We divide by $N-1$ because 5 tokens have only 4 gaps between them. The wait for token 1 already belongs to TTFT.

**Aggregate token throughput** is the output of all requests combined.

$$
\text{throughput} = \frac{\text{output tokens from all requests}}{\text{length of the time window}}
$$

The first two are **latencies** (time, felt by one request). The third is a **rate** (work per time, delivered by the system).

The three connect to a request's total time:

$$
\text{end-to-end latency} = \text{TTFT} + (N-1) \times \text{TPOT}
$$

> **Invariant:** everyone in a step shares that step's duration. Anything that makes the step longer delays the next token of every request in it.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: three overlapping requests

**Toy rules:**

1. A step takes **20 ms**, plus **5 ms for each decoding request**, plus **10 ms for each 100 prompt tokens** being prefilled.
2. A prefilling request gets its first output token when that step ends.
3. A new request joins only at a step boundary. There are 4 slots.

| Request | Arrives | Prompt tokens | Output tokens |
| --- | --- | --- | --- |
| A | 0 ms | 200 | 5 |
| B | 0 ms | 100 | 3 |
| C | 60 ms | 100 | 3 |

**Trace:**

| Step | Time (ms) | Work | Calculation | Tokens at end | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–50 | A, B prefill | 20 + 20 + 10 = 50 | A1, B1 | Both were waiting at time 0 |
| 2 | 50–80 | A, B decode | 20 + 5 + 5 = 30 | A2, B2 | C arrives at 60, mid-step, so it waits |
| 3 | 80–120 | A, B decode; C prefill | 20 + 5 + 5 + 10 = 40 | A3, B3, C1 | C takes a free slot at the boundary; B finishes |
| 4 | 120–150 | A, C decode | 20 + 5 + 5 = 30 | A4, C2 | B has left |
| 5 | 150–180 | A, C decode | 20 + 5 + 5 = 30 | A5, C3 | Both finish |

The same trace as a timeline. A token appears at the **right edge** of each colored block.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 200" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Continuous batching timeline for requests A, B and C</title>  
<g fill="currentColor">  
<text x="20" y="50">A</text>  
<text x="20" y="90">B</text>  
<text x="20" y="130">C</text>  
</g>  
<g stroke="#333" stroke-width="1">  
<rect x="60" y="30" width="150" height="30" fill="`#f4a261`" />  
<rect x="210" y="30" width="90" height="30" fill="`#8ecae6`" />  
<rect x="300" y="30" width="120" height="30" fill="`#8ecae6`" />  
<rect x="420" y="30" width="90" height="30" fill="`#8ecae6`" />  
<rect x="510" y="30" width="90" height="30" fill="`#8ecae6`" />  
<rect x="60" y="70" width="150" height="30" fill="`#f4a261`" />  
<rect x="210" y="70" width="90" height="30" fill="`#8ecae6`" />  
<rect x="300" y="70" width="120" height="30" fill="`#8ecae6`" />  
<rect x="300" y="110" width="120" height="30" fill="`#f4a261`" />  
<rect x="420" y="110" width="90" height="30" fill="`#8ecae6`" />  
<rect x="510" y="110" width="90" height="30" fill="`#8ecae6`" />  
</g>  
<rect x="240" y="110" width="60" height="30" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<g fill="#111" text-anchor="middle">  
<text x="135" y="49">prefill, t1</text>  
<text x="255" y="49">t2</text>  
<text x="360" y="49">t3</text>  
<text x="465" y="49">t4</text>  
<text x="555" y="49">t5</text>  
<text x="135" y="89">prefill, t1</text>  
<text x="255" y="89">t2</text>  
<text x="360" y="89">t3 (done)</text>  
<text x="360" y="129">prefill, t1</text>  
<text x="465" y="129">t2</text>  
<text x="555" y="129">t3 (done)</text>  
</g>  
<text x="270" y="129" fill="currentColor" text-anchor="middle">wait</text>  
<line x1="60" y1="155" x2="600" y2="155" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle" font-size="11">  
<text x="60" y="172">0</text>  
<text x="210" y="172">50</text>  
<text x="240" y="172">60</text>  
<text x="300" y="172">80</text>  
<text x="420" y="172">120</text>  
<text x="510" y="172">150</text>  
<text x="600" y="172">180</text>  
<text x="330" y="192">time (ms)</text>  
</g>  
</svg>

#### Compute the measurements

| Request | TTFT | TPOT | End-to-end |
| --- | --- | --- | --- |
| A | 50 − 0 = **50 ms** | (180 − 50) / 4 = **32.5 ms** | 180 ms |
| B | 50 − 0 = **50 ms** | (120 − 50) / 2 = **35 ms** | 120 ms |
| C | 120 − 60 = **60 ms** | (180 − 120) / 2 = **30 ms** | 180 − 60 = 120 ms |

**Aggregate throughput:** the window runs from 0 to 180 ms, or 0.18 s. It produced 5 + 3 + 3 = 11 output tokens.

$$
\frac{11}{0.18} \approx 61.1\text{ tokens/s}
$$

Input tokens are not counted here. Always state what you count and over which window.

#### Misconception 1: "Adding requests is free for those already running"

Look at A's individual gaps: **30, 40, 30, 30 ms**.

The 40 ms gap is step 3, where C's prompt was read. A did nothing differently, yet A paid 10 ms for C joining. C's later decode work also costs A 5 ms per shared step.

Batching makes the work **cheaper per token**, not free. In this toy, even an enormous batch could never exceed 200 tokens/s, because each request adds 5 ms of its own work.

#### Misconception 2: "A new request must wait for the whole batch to finish"

That describes a different method, often called **static batching**: the group is fixed until every member finishes. Here is the same workload under that rule:

| Measure | Static batching | Continuous batching |
| --- | --- | --- |
| C starts prefill | 160 ms | 80 ms |
| C's TTFT | 130 ms | 60 ms |
| A's TPOT | 27.5 ms | 32.5 ms |
| B's TPOT | 30 ms | 35 ms |
| All work finished | 240 ms | 180 ms |
| Aggregate throughput | 45.8 tokens/s | 61.1 tokens/s |

Continuous batching helps C and total throughput. It makes A's and B's token gaps longer, because they now share steps with C. It is a **trade**, and it does not improve every number.

The boundary: C still has to wait for the **current step**, and it needs a **free slot**. If all slots are occupied, it waits until one opens.

#### Faded example: your turn to finish

Use the same toy rules.

| Request | Arrives | Prompt tokens | Output tokens |
| --- | --- | --- | --- |
| D | 0 ms | 100 | 4 |
| E | 35 ms | 200 | 3 |

> [!question] Complete steps 3–5, then the measurements
>
| Step | Time (ms) | Work | Tokens at end |
| --- | --- | --- | --- |
| 1 | 0–30 | D prefill | D1 |
| 2 | 30–55 | D decode (E arrives at 35) | D2 |
| 3 | 55–___ | ___ | ___ |
| 4 | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ |
>
> Find TTFT and TPOT for D and E, D's largest token gap, and aggregate throughput.

> [!check]- Answer & Why
>
| Step | Time (ms) | Work | Tokens at end |
| --- | --- | --- | --- |
| 3 | 55–100 | D decode, E prefill: 20 + 5 + 20 = 45 | D3, E1 |
| 4 | 100–130 | D, E decode: 30 | D4, E2 |
| 5 | 130–155 | E decode: 25 | E3 |
>
> - **D:** TTFT = 30 ms. TPOT = (130 − 30) / 3 ≈ 33.3 ms.
> - **E:** TTFT = 100 − 35 = 65 ms (measured from arrival, not from 0). TPOT = (155 − 100) / 2 = 27.5 ms.
> - **D's largest gap:** 45 ms, caused by E's 200-token prompt sharing step 3.
> - **Throughput:** 7 tokens / 0.155 s ≈ 45.2 tokens/s.
>
> E's 65 ms has two parts: 20 ms waiting for step 2 to end, then 45 ms inside step 3.

#### Connecting to histograms

One request's TPOT is an average, so it can hide a stall. A's TPOT of 32.5 ms never shows the 40 ms gap.

Across many requests, you would record each TTFT as one histogram observation. To see stalls, record each individual token gap too. Some tools call that gap **inter-token latency**, and tools differ in how they name and calculate these values, so check the definition before comparing dashboards.

A PromQL query for p95 TTFT, using an illustrative metric name:

```promql
histogram_quantile(0.95, sum by (le) (rate(serving_ttft_seconds_bucket[5m])))
```

#### When the model applies, and when it breaks

- **Toy numbers:** real step time depends on the model, GPU, precision, prompt lengths and batch size. Measure it; do not reuse 20 and 5.
- **Little to share:** if requests rarely overlap, batching adds little throughput.
- **Memory:** every slot in use needs KV cache, so GPU memory restricts how large a batch can be.
- **Long prompts:** they can stall decoding requests much longer than this example shows. Serving programs may limit this by reading a long prompt across several steps.
- **One output token:** there are no later gaps, so TPOT is undefined.
- **Where you measure:** a client's TTFT also includes network time, so it can exceed the server's figure.

---

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain the cause  
> All requests are decoding under the rule 20 ms + 5 ms per request. A teammate raises the batch from 4 to 16 full slots and reports that the GPU got faster. Users say answers now arrive more slowly. Show how both can be true for 200-token answers.

> [!check]- Answer & Why
>
| Batch | Step time | Aggregate throughput | Decode time for one answer (199 gaps) |
| --- | --- | --- | --- |
| 4 | 40 ms | 100 tokens/s | 7.96 s |
| 16 | 100 ms | 160 tokens/s | 19.9 s |
>
> The shared 20 ms is divided among more requests, so the GPU produces more tokens per second. But each request gets only one token per step, and the step is now 2.5 times as long. "Faster" was about the system's rate; "slower" was about one request's latency.

> [!question] 2. Read a production log  
> A different server writes these timestamps, in ms. You do not know its cost rule.
>
| Request | Arrived | Output token times |
| --- | --- | --- |
| X | 1000 | 1080, 1120, 1160, 1260, 1300 |
| Y | 1150 | 1260, 1300, 1340 |
>
> Compute TTFT and TPOT for both, and aggregate throughput from 1000 to 1340. Then explain X's unusual gap and say how sure you are.

> [!check]- Answer & Why
>
> - **X:** TTFT = 80 ms. TPOT = (1300 − 1080) / 4 = 55 ms.
> - **Y:** TTFT = 1260 − 1150 = 110 ms. TPOT = (1340 − 1260) / 2 = 40 ms.
> - **Throughput:** 8 tokens / 0.34 s ≈ 23.5 tokens/s.
>
> X's gaps are 40, 40, **100**, 40 ms. Y arrived just before the long gap began, and Y's first token appeared when the gap ended. This fits Y's prefill sharing that step.
>
> `[Inference]` The timestamps alone do not prove it. To confirm, check the scheduler's step records to see whether Y was prefilled from 1160 to 1260. Note also that X's TPOT of 55 ms matches none of its actual gaps.

> [!question] 3. Choose a batch size  
> Under the 20 ms + 5 ms rule, you want TPOT of **at most 50 ms**.
>
> 1. What is the largest full decoding batch, and its throughput?
> 2. With that many slots, five requests are decoding and one new request joins with a 300-token prompt. How long is that step?
> 3. A 100-token answer experiences one such step and otherwise runs in a full batch. Does it still meet the target?

> [!check]- Answer & Why
>
> 1. Solve $20 + 5n \le 50$, so $n \le 6$. Throughput is 6 tokens / 0.05 s = **120 tokens/s**.
> 2. 20 + (5 × 5) + 30 = **75 ms**.
> 3. **No, narrowly.** It has 99 gaps: 98 of 50 ms and one of 75 ms. TPOT = (98 × 50 + 75) / 99 ≈ **50.25 ms**.
>
> A batch size calculated from decode steps alone leaves no headroom for prompt reading. If the target must hold, a batch of 5 gives 45 ms decode steps and room for occasional joins, at the cost of some throughput. You would still need to test it against the real mix of prompts.

---

### Retention Anchors

**Core primitives**

| Measure | Question it answers | Unit |
| --- | --- | --- |
| TTFT | How long until the answer starts? | time |
| TPOT | Once started, how long per token? | time per token |
| Aggregate throughput | How much is the whole system producing? | tokens per second |

**Causal edges**

- Bigger batch → shared cost is spread over more requests → more total throughput.
- Bigger batch → longer step → slower tokens for each request.
- New prompt joins → that step includes prefill → running requests see a longer gap.
- Batch can change between steps → a newcomer need not wait for the whole group → TTFT can fall.

**Boundary conditions**

- Joining needs a step boundary **and** a free slot.
- Averages hide individual stalls.
- $1000 / \text{TPOT in ms}$ is roughly **one request's** token rate, not the system's.
- A throughput figure needs a stated window and a stated token type (input, output, or both).
