## Server and GPU Metrics: Gauges, Counters, and Blind Spots

### Advance Organizer

So far you have looked at **one request at a time**, using its timestamps. This unit looks at **the whole server at once**, using a handful of numbers that it publishes about itself.

- **From ch00.it05:** a GPU has separate limits for compute (FLOP/s), memory bandwidth (bytes/s) and VRAM capacity (bytes).
- **From ch01.it03:** your trace parser turns per-request timestamps into TTFT, TPOT and E2E.

| View | Question it answers | Source |
| --- | --- | --- |
| Request trace | "What did *this user* experience?" | One record per request |
| Server metrics | "What is *the server* doing?" | Running totals and current levels |
| GPU metrics | "What is *the chip* doing?" | Hardware monitoring tools |

A **metric** is a named number that a system reports about itself. A monitoring system reads these numbers every few seconds. Each reading is called a **scrape** or a **sample**.

> [!question] Entry Prediction
>
> 1. A server reports `generation_tokens_total = 1248000`. How many tokens per second is it producing right now?
> 2. A GPU runs memory-bound matrix–vector work back to back for a full second. What would you expect a "GPU utilization" reading to show, and how busy is its arithmetic hardware?

> [!check]- Answer & Why
>
> 1. **You cannot tell.** This is a total accumulated since some starting point. A rate needs two readings and the time between them.
> 2. The reading can show **100%** while the arithmetic hardware does only a small fraction of its peak. The work is waiting on memory bandwidth, and the utilization reading measures *time with work running*, not *amount of work done*.

### Chunked Structure & Dual Coding

#### Chunk 1: Two kinds of numbers

|  | **Gauge** | **Counter** |
| --- | --- | --- |
| What it holds | A level right now | A running total |
| Direction | Up and down | Only up (returns to 0 on restart) |
| Everyday twin | Car speedometer (current reading) | Car odometer (total distance) |
| How to use it | Read it directly | Subtract two samples, divide by elapsed time |

For a counter with value $C_1$ at time $t_1$ and $C_2$ at time $t_2$:

$$
\text{rate} = \frac{C_2 - C_1}{t_2 - t_1}
$$

#### Chunk 2: Where requests sit

**vLLM** is a widely used open-source LLM serving program. We call the part of such a program that does the model work the **engine**.

- **Running** is a gauge: the number of requests in the engine's model execution batches. Read "batches" here as "the group currently being worked on." [docs.vllm.ai](https://docs.vllm.ai/usage/metrics.html)
- **Waiting** is a gauge: how many requests are waiting to be processed. This is your **queue depth**. [docs.vllm.ai](https://docs.vllm.ai/en/latest/usage/metrics/)
- **Generated tokens** is a counter of generation tokens processed. [docs.vllm.ai](https://docs.vllm.ai/en/latest/usage/metrics/)

```mermaid
flowchart LR
    A[Arriving requests] --> W["Waiting<br/>GAUGE<br/>num_requests_waiting"]
    W --> R["Running<br/>GAUGE<br/>num_requests_running"]
    R --> T["Tokens produced<br/>COUNTER<br/>generation_tokens_total"]
    R --> D["Requests finished<br/>COUNTER<br/>request_success_total"]
    R -. "launches GPU functions" .-> G["GPU<br/>GAUGE<br/>GPU utilization"]
```

A waiting request has not started, so its queue wait is adding to its TTFT. A running request has started, but it may not have shown its first token yet.

Metric names differ between engines and versions, so check the `/metrics` page of your own server. That page is the plain-text list of its current readings.

#### Worked Example: reading two scrapes

These are illustrative readings from one server, 15 seconds apart, with extra tags removed:

```text
# 14:00:00
vllm:num_requests_running      32
vllm:num_requests_waiting      4
vllm:generation_tokens_total   1200000

# 14:00:15
vllm:num_requests_running      32
vllm:num_requests_waiting      19
vllm:generation_tokens_total   1248000
```

**Step 1: Sort by type.** Running and waiting are gauges, so read them directly. The token total is a counter, so it must be subtracted.

**Step 2: Compute the rate.**

$$
\frac{1{,}248{,}000 - 1{,}200{,}000}{15\text{ s}} = \frac{48{,}000}{15} = 3{,}200 \text{ tokens/s}
$$

This is the **aggregate** rate, shared across all requests, averaged over those 15 seconds.

**Step 3: Read the queue.** Waiting was 4 and is now 19. More requests are backed up at the second instant than at the first.

**Step 4: Combine them.** `[Inference]` Running stayed at 32 while waiting grew. This pattern suggests that something is limiting how many requests the engine will take on. Two samples cannot say *what* that limit is.

> [!question] Faded Example  
> The next scrape, at 14:00:30, reads: running `32`, waiting `31`, `generation_tokens_total 1293000`.  
> What is the token rate for this interval, and what has happened to the server's situation?

> [!check]- Answer & Why  
> $(1{,}293{,}000 - 1{,}248{,}000) / 15 = 3{,}000$ tokens/s.
>
> Output is slightly lower (3,200 → 3,000) while the queue is longer (19 → 31). The server is producing tokens, but the backlog is still growing. New arrivals are likely to see a longer queue wait, and therefore a higher TTFT. The rate alone would not have shown you this.

#### Chunk 3: GPU utilization measures time

A **kernel** is a function that runs on the GPU. NVIDIA's `nvidia-smi` tool defines GPU utilization as the share of the sample period in which at least one kernel was executing. [developer.nvidia.com](https://forums.developer.nvidia.com/t/gpu-utilization/368787)

The key words are **at least one**. The reading does not ask how large the kernel is, how many parts of the chip it uses, or how much it gets done.

An NVIDIA GPU contains many compute blocks, called **streaming multiprocessors (SMs)**. In the picture below, both chips report 100%, although one has **All blocks busy** and the other has only **One block busy**.

<!-- tapestry-visual:start id=ch01.it07.v1 -->
![Two GPU chips both showing 100 percent utilization; the left has all compute blocks active, the right has one active and the rest idle.](Attachments/ch01_it07_v1.png)
*Same utilization reading, very different amounts of the chip in use.*
<!-- tapestry-visual:end id=ch01.it07.v1 -->

The picture shows only one way to waste a chip. A block can also count as busy while it sits waiting for data from memory.

#### Worked Example: three jobs, one reading

Take a simplified GPU with a peak of **100 TFLOP/s** (trillion operations per second) and **1 TB/s** of bandwidth. Its machine balance is 100 FLOPs per byte.

Each job below keeps a kernel running for the entire 1-second sample, so **each reads 100% utilization**.

| Job | Work done in 1 s | Data moved in 1 s | Compute used | Bandwidth used |
| --- | --- | --- | --- | --- |
| A: arithmetic-heavy | 90 TFLOP | 0.1 TB | **90%** | 10% |
| B: matrix–vector | 0.9 TFLOP | 0.9 TB | 0.9% | **90%** |
| C: tiny kernels, back to back | 0.05 TFLOP | 0.05 TB | 0.05% | 5% |

**Why job B looks like this**, using 2-byte (FP16) weights:

1. Arithmetic intensity is 2 FLOPs ÷ 2 bytes = 1 FLOP per byte.
2. At 0.9 TB/s, it can do 0.9 TB/s × 1 = 0.9 TFLOP/s.
3. Against the peak, that is 0.9 ÷ 100 = 0.9%.

Intensity (1) is far below machine balance (100), so bandwidth binds and most of the arithmetic hardware waits.

**Job C** is the striking one. Compute *and* bandwidth are both mostly idle, yet a kernel is always present. Something else, such as very little work per kernel, is holding it back.

#### Chunk 4: Closer hardware readings

NVIDIA's **DCGM** (Data Center GPU Manager) is a monitoring tool with more detailed readings:

- **SM activity** is the share of time an SM had at least one warp active, averaged across all SMs. A *warp* is a small group of GPU threads. A warp stalled on memory still counts as active. [docs.nvidia.com](https://docs.nvidia.com/datacenter/dcgm/latest/learn/modules/profiling.html)[mirantis](https://www.mirantis.com/measure-gpu-utilization/)
- **DRAM activity** is the share of cycles with traffic to or from device memory. DRAM here means the GPU's own memory, and a cycle is one tick of its clock. [docs.nvidia.com](https://docs.nvidia.com/datacenter/dcgm/latest/learn/modules/profiling.html)

These readings help you locate the limit, but they are still activity fractions. Neither one directly says "you achieved this percentage of peak FLOP/s."

#### Blind spots

A gauge sees only the instant it is sampled.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="A queue spike between two samples is missed">  
 <rect width="640" height="230" fill="`#ffffff`" />  
 <text x="60" y="20" font-size="14" fill="`#111111`">Waiting requests between two samples (svg_diagram)</text>  
 <line x1="60" y1="190" x2="600" y2="190" stroke="`#555555`" />  
 <line x1="60" y1="35" x2="60" y2="190" stroke="`#555555`" />  
 <path d="M60,174 L200,170 C250,165 270,45 310,45 C350,45 380,150 430,166 L600,170" fill="none" stroke="`#c0392b`" stroke-width="3" />  
 <line x1="60" y1="174" x2="600" y2="170" stroke="`#1f5fa8`" stroke-width="2" stroke-dasharray="7 5" />  
 <circle cx="60" cy="174" r="5" fill="`#1f5fa8`" />  
 <circle cx="600" cy="170" r="5" fill="`#1f5fa8`" />  
 <text x="68" y="158" font-size="12" fill="`#1f5fa8`">sample: 4</text>  
 <text x="535" y="158" font-size="12" fill="`#1f5fa8`">sample: 5</text>  
 <text x="328" y="50" font-size="12" fill="`#c0392b`">actual queue peaks near 36</text>  
 <text x="200" y="186" font-size="12" fill="`#1f5fa8`">dashed: what a chart of samples draws</text>  
 <text x="55" y="210" font-size="12" fill="`#111111`">0 s</text>  
 <text x="580" y="210" font-size="12" fill="`#111111`">15 s</text>  
</svg>

| Reading | What it cannot tell you |
| --- | --- |
| Gauge sample | What happened between samples |
| Counter rate | Whether work was steady or bursty inside the interval |
| Server-wide total | Which request, or which replica, is suffering |
| GPU utilization | How much of the chip did useful work |

The engine's waiting gauge also sees only requests that reached the engine. A request held or rejected earlier (for example with a 429 status) is not in that number.

### Discriminative Contrast

| Confusable pair | First | Second | Test to apply |
| --- | --- | --- | --- |
| Gauge / counter | Current level | Accumulated total | "Can it fall during normal operation?" If yes, gauge. |
| Running / waiting | Engine has started it | Engine has not started it | "Is its delay still queue wait?" If yes, waiting. |
| Utilization / achieved work | Share of *time* a kernel ran | FLOPs or bytes per second, compared with peak | "Does it count *how much* got done?" |
| Tokens/s / TTFT | Server's total output speed | One user's wait for the first token | "Whose clock is this?" |

The last pair matters in practice. Suppose two servers both produce 3,000 tokens/s. One has an empty queue, and the other has 200 requests waiting. Their token rates match, but new users on the second server are likely to wait much longer for a first token. **An average tokens/s figure does not tell you TTFT.**

GPU utilization is informative mainly in one direction. A reading of 20% tells you that no kernel was running for 80% of the sample. A reading of 100% only tells you there was no such gap.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Classify and repair  
> A dashboard plots the raw value of `prompt_tokens_total`. It climbs steadily, then drops to near zero at 15:10. A colleague says, "Traffic collapsed." What is your reading?

> [!check]- Answer & Why  
> It is a **counter**, so its raw height is not traffic. A drop to near zero most likely means the server process restarted and the total began again.
>
> Plot the rate instead, and do not treat $C_2 - C_1 < 0$ as negative traffic. Check for a restart. Monitoring functions such as Prometheus's `rate()` are built to adjust for counter resets (Prometheus is a common system for collecting metrics).

> [!question] 2. Estimate the queue wait  
> Over 60 seconds, the waiting gauge is sampled as 10, 14 and 12. The finished-request counter goes from 5,000 to 5,180. The server is steady, and nothing fails or is cancelled. Estimate the average queue wait.

> [!check]- Answer & Why  
> Average waiting: $L = (10 + 14 + 12)/3 = 12$ requests.
>
> Rate: $\lambda = 180/60 = 3$ requests/s.
>
> Little's Law applied to the queue alone: $W = L/\lambda = 12/3 = 4$ s.
>
> This works because, in a steady system, the rate of requests finishing matches the rate entering the queue. It is an **average** estimated from only three samples, not a tail percentile.

> [!question] 3. Is the GPU saturated?  
> A GPU with 200 TFLOP/s and 2 TB/s peaks reads 100% utilization. Its kernels do 1 FLOP per byte, and they move 0.6 TB each second. What fraction of each peak is used, and what can you conclude?

> [!check]- Answer & Why  
> Bandwidth: $0.6/2 = 30\%$. Compute: $0.6 \text{ TFLOP/s} / 200 = 0.3\%$.
>
> **It is not saturated** on either peak. Low intensity says bandwidth should be the limit, yet 70% of it is unused. So something beyond the two peak speeds is slowing the work, such as gaps inside kernels or very small pieces of work. The utilization reading cannot say which; you would need detailed profiling.

> [!question] 4. Find what the total hides  
> Two replicas sit behind one address. The dashboard shows total waiting = 20 and total token rate = 4,000 tokens/s. Users report that *some* requests are very slow to start. What do you check next?

> [!check]- Answer & Why  
> Break waiting down **per replica**. A total of 20 could be 10 + 10, or 20 + 0. In the second case, requests sent to one replica queue while the other has no queue, which points to uneven distribution of requests. Then check those requests' traces for queue wait and TTFT. The token total cannot show either problem.

### Retention Anchors

- **Gauge: read it. Counter: subtract, then divide by time.**
- A counter that falls usually means a **reset**, not negative work.
- **Waiting** = not started, and TTFT is ticking. **Running** = started, not necessarily streaming.
- **100% GPU utilization = "some kernel was always running."** It does not mean "the chip is full."
- **Server throughput is not user experience.** For TTFT, look at request timings.
- Samples and averages can hide spikes. Totals can hide one struggling replica.
