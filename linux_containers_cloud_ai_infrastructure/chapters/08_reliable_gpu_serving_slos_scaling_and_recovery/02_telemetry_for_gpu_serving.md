## Telemetry for GPU Serving

### Advance Organizer

**Where you are:** Chapter 8, Reliable GPU Serving. You have defined what "good" means for a model server (completed responses, streaming latency, goodput). This unit is about finding out *why* it stopped being good.

**What you already have:**

- **Observing a Cluster:** Prometheus finds targets through service discovery and pulls numbers from exporters.
- **Queues, Concurrency, and Capacity:** when requests arrive faster than they finish, the queue grows, and Little's law ($L = \lambda W$) links requests in the system, arrival rate and time spent.
- **GPUs in Containers and Kubernetes:** the host driver, container toolkit and device plugin give a pod access to a GPU.

**The problem:** responses are slow. The GPU could be out of room, out of speed, held back by a setting, or waiting for work that never reaches it. Each calls for a different fix.

> [!question] Entry Prediction  
> A GPU has 100 identical processing blocks. A small program keeps **exactly one** of them busy, without pause, for a full minute. What will the panel labelled "GPU utilization" read: about 1%, about 50%, or 100%?
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **100%.** This reading asks, "During what share of the time was *at least one* GPU program running?" It does not ask how many blocks that program used. One busy block for the whole minute means something was running the whole minute.

---

### Concrete-to-Abstract Model

#### Terms first

| Term | Plain meaning |
| --- | --- |
| **GPU kernel** | A function launched to run on the GPU. It is unrelated to the Linux kernel. |
| **SM** (streaming multiprocessor) | One of the GPU's many processing blocks. |
| **Warp** | A group of 32 threads that an SM runs together. |
| **Tensor core** | A circuit inside an SM built for multiplying grids of numbers. |
| **Preemption** | The server throws out a running request's KV cache to free space, then redoes that work later. |

#### A grounded case: one kernel, one SM

Take the GPU from your prediction and read it two ways:

```text
Time  ─────────────────────────────►  (60 seconds)
SM 1   ██████████████████████████████   busy
SM 2   ..............................   idle
 ...
SM 100 ..............................   idle

"Was anything running?"            yes, all 60 s       → 100%
"What share of SMs were working?"  1 of 100, all 60 s  → 1%
```

The first reading is **GPU utilization**. The second is **SM activity**, which NVIDIA defines as the fraction of time at least one warp was active on an SM, averaged over all SMs. [docs.nvidia.com](https://docs.nvidia.com/datacenter/dcgm/latest/learn/modules/profiling.html)

#### The first concept: GPU device metrics

**DCGM Exporter** is NVIDIA's program that publishes GPU readings in Prometheus format. These readings describe the *hardware*.

| Metric | Question it answers | What it cannot tell you |
| --- | --- | --- |
| `DCGM_FI_DEV_GPU_UTIL` (0–100) | Was any kernel running? | How much of the GPU was used |
| `DCGM_FI_PROF_SM_ACTIVE` (0–1) | How widely were the SMs in use? | Whether each was doing much |
| `DCGM_FI_PROF_SM_OCCUPANCY` (0–1) | How full of warps were the SMs? | Whether those warps were computing or waiting on memory |
| `DCGM_FI_PROF_PIPE_TENSOR_ACTIVE` (0–1) | How often were tensor cores working? | Whether memory speed was the limit |
| `DCGM_FI_PROF_DRAM_ACTIVE` (0–1) | How often was GPU memory being read or written? | How *full* memory is |
| `DCGM_FI_DEV_FB_USED` | How much GPU memory is allocated? | How much of it holds useful data |

The exporter publishes only the fields its configuration selects. In the shipped default list, the SM activity and SM occupancy rows are commented out, so you must enable them. The other four in this table are on by default, although the profiling (`PROF`) fields also need hardware support. [docs.nvidia.com](https://docs.nvidia.com/datacenter/dcgm/latest/reference/dcgm-exporter-metrics.html)

#### The second concept: queue depth and KV-cache occupancy

The **inference server** knows things the hardware cannot: which requests exist and what they are waiting for. This unit uses vLLM as the concrete server.

| Metric | Meaning |
| --- | --- |
| `vllm:num_requests_running` | Requests in the current working batch |
| `vllm:num_requests_waiting` | **Queue depth:** requests the engine holds but has not started, or has set aside |
| `vllm:kv_cache_usage_perc` (0–1) | **KV-cache occupancy:** share of the cache space in use |
| `vllm:num_preemptions_total` | Counter of preemptions |

Names change between versions. For example, `kv_cache_usage_perc` replaces the older `gpu_cache_usage_perc`. Check your server's `/metrics` page before writing queries. [docs.datadoghq.com](https://docs.datadoghq.com/fr/integrations/vllm/)

#### Structure: where each signal is measured

```mermaid
flowchart LR
    C["Clients"] --> G["Gateway<br/>arrival rate"]
    G --> P["Server CPU work<br/>text to tokens<br/>CPU throttling"]
    P --> Q["Engine waiting queue<br/>num_requests_waiting"]
    Q -->|"needs a free slot and KV space"| R["Running batch<br/>num_requests_running"]
    R --> K["KV cache in GPU memory<br/>kv_cache_usage_perc, preemptions"]
    R --> E["GPU execution<br/>tensor, DRAM, SM activity"]
    E --> O["Output<br/>tokens per second, TTFT, TPOT"]
```

TTFT is time to first token, and TPOT is time per output token.

#### The third concept: saturation diagnosis

A resource is **saturated** when work has to wait for it. So do not start by asking "which number is high?" Start by asking **"where is work waiting, and for what?"**

| Condition | Waiting queue | KV cache | Token throughput | Decisive clue |
| --- | --- | --- | --- | --- |
| **Memory pressure** (no room) | Growing | Near 1.0 | Often falls | Preemptions rising |
| **Compute saturation** (no speed) | Growing | Has room | Flat at the tested ceiling | More arrivals give no more output |
| **Limit-bound queue** (a setting) | Growing | Has room | Below the tested ceiling | Running is stuck at the configured maximum |
| **Starved upstream** (work not arriving) | Near 0 | Low | Low | Requests pile up *before* the engine |
| **Quiet** (no demand) | 0 | Low | Low | Gateway arrivals are also low |

A queue is a symptom shared by the first three rows. The other columns tell you which one you have.

"Compute saturation" here means the GPU cannot execute faster. The limit may be arithmetic (**compute-bound**) or memory speed (**bandwidth-bound**). Generating tokens one at a time (decode) is often bandwidth-bound, so modest tensor activity with busy DRAM can be normal.

```mermaid
flowchart TD
    A{"Latency above target<br/>or work piling up?"}
    A -->|No| Z["Not saturated"]
    A -->|Yes| B{"Engine queue persistently<br/>above zero?"}
    B -->|No| U{"Is work stuck<br/>before the engine?"}
    U -->|Yes| S["Starved upstream"]
    U -->|No| N["Look elsewhere:<br/>traces and logs"]
    B -->|Yes| M{"KV near full<br/>or preemptions rising?"}
    M -->|Yes| MP["Memory pressure"]
    M -->|No| T{"Throughput at<br/>load-test ceiling?"}
    T -->|Yes| CS["Compute saturation"]
    T -->|No| L["Check configured limits"]
```

**Invariant:** hardware readings tell you what the GPU is doing. Only the queue tells you whether anyone is waiting for it. You need both.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the long-document afternoon

**Symptom:** the 95th-percentile TTFT has risen from 0.6 s to 9 s on one server pod.

**Queries** (each is one dashboard panel):

```promql
sum by (pod) (vllm:num_requests_waiting)
sum by (pod) (vllm:num_requests_running)
max by (pod) (vllm:kv_cache_usage_perc)
sum by (pod) (rate(vllm:num_preemptions_total[5m]))
sum by (pod) (rate(vllm:request_success_total[5m]))
avg by (pod) (DCGM_FI_DEV_GPU_UTIL)
```

**Readings:**

| Panel | Normal | Now |
| --- | --- | --- |
| GPU utilization | 100 | 100 |
| Requests arriving per second | 4 | 4 |
| Requests completed per second | 4 | 1.75 |
| Running | 24 | 14 |
| Waiting | 0 | 20, then 155 one minute later |
| KV usage | 0.55 | 0.98 |
| Preemptions per second | 0 | 0.4 |
| Output tokens per second | 2,000 | 875 |

**Step 1. Is work waiting?** Yes. The queue rose by 135 in 60 s. That matches the rates: $(4 - 1.75) \times 60 = 135$. *Why start here:* it confirms the server is falling behind, and it cross-checks two independent panels.

**Step 2. Did demand grow?** No. Arrivals are still 4 per second. *Why:* if the request count is unchanged, check whether each request became heavier.

**Step 3. Is there room?** KV usage is 0.98 and preemptions have started. *Why this decides it:* the engine cannot admit more work without cache space, and it is now evicting work it had already begun.

**Step 4. Explain the change.** Suppose the cache holds 100,000 tokens.

- Before: $24 \times 2{,}300 = 55{,}200$ tokens, or about 55%.
- Now: $14 \times 7{,}000 = 98{,}000$ tokens, or 98%.

Each request holds about three times as much cache, so fewer fit. Confirm with average prompt length: the rate of `vllm:prompt_tokens_total` divided by the rate of completed requests.

**Step 5. Why did output fall?** The batch is smaller, and preempted requests repeat work that produces no new output for users.

**Diagnosis:** memory pressure, caused by longer prompts.

**Mitigate:** limit admission of very long prompts, or cap prompt length, while you investigate. Note that GPU utilization read 100 both before and during the incident, so it told you nothing.

#### Misconception repair 1: "100% GPU utilization means the GPU is doing all it can"

**False.** It means a kernel was running during essentially all of the sampling time. A GPU at 100 may have most of its SMs idle and plenty of spare throughput.

The reverse shortcut also fails: high SM activity does not prove the SMs are computing efficiently, because warps can be active while waiting on memory.

**What to trust for capacity:** run a load test, raising traffic until token throughput stops increasing. Record the throughput and profiling readings at that point. That is *your* ceiling for this model, GPU and request mix. There is no universal "saturated" value for these ratios.

#### Misconception repair 2: "GPU memory is 90% used, so we have memory pressure"

**False for servers such as vLLM.** At startup it reserves a configured share of GPU memory for the model weights and the KV cache pool. `DCGM_FI_DEV_FB_USED` can therefore look high and flat even with zero requests. Judge memory pressure by occupancy *inside* the pool, together with preemptions and the queue.

Also keep **capacity** (how full memory is) separate from **bandwidth** (`DRAM_ACTIVE`, how busy the path to it is).

#### Faded practice: the quiet GPU with slow replies

TTFT p95 is 4 s. The server container has a CPU limit.

| Panel | Reading |
| --- | --- |
| GPU utilization / tensor activity / DRAM activity | 35 / 0.08 / 0.15 |
| Running / waiting | 3 / 0 |
| KV usage | 0.06 |
| Gateway arrivals per second | 8 |
| Server completions per second | 2 |
| Unfinished requests at gateway | Climbing |
| Share of CPU periods throttled | 0.85 |

The last panel comes from the container metrics you met in cluster observation:

```promql
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{container="server"}[5m]))
/
sum by (pod) (rate(container_cpu_cfs_periods_total{container="server"}[5m]))
```

**Step 1 (done).** Work is piling up: 8 arrive and 2 finish each second.

**Step 2 (done).** The engine queue is 0 and KV usage is 0.06, so the GPU side is not turning work away.

> [!question] Faded step  
> **Step 3:** Where are the unfinished requests waiting, and what is delaying them?  
> **Step 4:** Name the diagnosis, one fix, and one piece of evidence that would confirm the location.

> [!check]- Answer & Why  
> **Step 3:** They are waiting *before* the engine, in the server's CPU work. Turning text into tokens runs on the CPU, and the container exhausts its `cpu.max` quota in 85% of periods. A request that has not reached the engine does not appear in `num_requests_waiting`.
>
> **Step 4:** The GPU is **starved upstream**. Raise or remove the CPU limit, and make sure the CPU request reflects what the server needs.
>
> **Confirm with:** a distributed trace showing a long gap between the gateway handing off the request and the engine starting its prefill (reading the prompt). After the fix, throttling and TTFT should fall while running requests and completions rise.
>
> **Why not buy more GPUs:** the current GPU is not receiving enough work. Another one would not speed up the throttled CPU step.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> A colleague says, "Utilization is pinned at 100%, so we need another GPU." Explain why that conclusion does not follow, and list the evidence you would collect.

> [!check]- Answer & Why  
> GPU utilization records only the share of time in which *some* kernel was running. One kernel on a small part of the GPU can produce 100.
>
> Collect:
>
> - **Waiting and running requests**, to see whether anyone is actually waiting.
> - **KV usage and preemptions**, to test for lack of room.
> - **Token throughput against the load-tested ceiling**, to test for lack of speed.
> - **SM, tensor and DRAM activity**, to see how the hardware is being used.
> - **TTFT and TPOT against their targets**, to see whether users are affected.
>
> Another GPU is justified when demand exceeds what a correctly configured server can deliver within its targets.

> [!question] 2. Transfer: two queues that look alike  
> Both servers allow at most 64 running requests. Each one's best load-tested throughput, measured with a higher limit where needed, was 2,400 output tokens per second.
>
| Panel | Server A | Server B |
| --- | --- | --- |
| GPU utilization | 100 | 100 |
| Running | 64 | 64 |
| Waiting | Growing | Growing |
| KV usage | 0.30 | 0.60 |
| Preemptions | 0 | 0 |
| Output tokens per second | 1,300 | 2,400, flat as arrivals rise |
| TPOT (target 50 ms) | 20 ms, steady | 48 ms, raised |
>
> Diagnose each. For which one would raising the limit of 64 help?

> [!check]- Answer & Why  
> **Server A is limit-bound.** It has cache room, its TPOT is well within target, and it produces far less than the tested ceiling. The queue exists because only 64 requests may run. Raise the limit in small steps and watch TPOT, KV usage and throughput. Expect TPOT to rise somewhat as the batch grows.
>
> **Server B is compute-saturated** (arithmetic or bandwidth; DRAM and tensor activity help tell which). It already delivers its ceiling, and more arrivals only lengthen the queue. Raising the limit would push TPOT past 50 ms without a meaningful gain. Reduce admitted load, make each token cheaper, or add serving capacity.
>
> **Why they look alike:** running, waiting and GPU utilization match. Throughput against a *measured* ceiling separates them.

---

### Retention Anchors

**Core primitives**

- **Device metrics** describe hardware activity and memory allocation.
- **Queue depth** shows whether work is waiting inside the engine.
- **KV-cache occupancy** shows how much room remains for request state.
- **Saturation diagnosis** asks where work waits and what it waits for.

**Causal edges**

- Longer requests → more KV per request → fewer fit → queue grows → TTFT rises.
- KV space runs short → preemption → repeated work → useful throughput can fall.
- Arrivals exceed completions → unfinished work accumulates somewhere. Find where.
- CPU throttled upstream → GPU receives too little work → low activity despite slow replies.

**Boundary conditions**

- An empty engine queue does not prove there is no queue. It may sit at the gateway or in CPU work.
- High KV usage with no waiting and no preemptions is a warning about headroom, not yet a failure.
- Causes can overlap. After fixing one, measure again.
- With a time-sliced GPU, device readings reflect the shared physical GPU, so do not credit them to one pod. Partitioned GPUs do not support every device metric.
- Prometheus gauges are samples, so a short queue spike between scrapes can be missed.
- Load-tested ceilings expire when the model, GPU, server settings or request lengths change.

**One sentence to keep:** "busy" is a hardware fact, "saturated" means work is waiting, and the fix depends on what it is waiting for.
