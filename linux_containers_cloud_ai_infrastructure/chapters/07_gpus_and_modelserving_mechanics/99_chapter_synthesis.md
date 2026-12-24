## Chapter 7 Synthesis: GPUs and Model-Serving Mechanics

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["GPU: parallel arithmetic, separate memory"] --> B["Inference request"]
    B --> C["Prefill: whole prompt, tends to be compute-bound"]
    B --> D["Decode: one token per pass, tends to be bandwidth-bound"]
    A --> E["GPU memory: weights + KV cache + headroom"]
    Q["Quantization"] -->|"shrinks weights"| E
    E -->|"limits request slots"| F["Batching"]
    C --> G["TTFT"]
    D --> H["TPOT"]
    F -->|"bigger batch, slower steps"| H
    F --> I["Aggregate throughput"]
    C -->|"joining prefill stalls running streams"| H
    F -->|"slots and service time"| J["Capacity = slots / service time"]
    K["Arrival rate"] --> L{"Near or above capacity?"}
    J --> L
    L -->|"queue wait"| G
    L -->|"above"| M["Backlog, timeouts, retries"]
    M -->|"retries add load"| K
    N["Admission limit"] -->|"bounds"| M
    L -->|"sustained"| O["Add replicas"]
    E -->|"must fit on each replica"| O
    O --> P["Kubernetes: driver, publication, scheduling, injection"]
    P --> R["Cold start: pull, fetch, load, warm up"]
    R -->|"delays new capacity"| J
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when | Think of the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Compute-bound vs bandwidth-bound** | Each byte is reused many times | Each byte gets few operations | You buy more arithmetic speed while cores wait for data |
| **Prefill vs decode** | The prompt is long and the answer tiny | The answer is long | You judge by token counts instead of estimated time |
| **Weights vs KV cache** | You need the fixed cost of loading | You need the cost that grows with tokens and requests | The model loads, then fails under traffic |
| **TTFT vs TPOT** | Users wait for the answer to *start* | The answer *streams* slowly or stutters | You tune the wrong phase |
| **TPOT vs aggregate throughput** | You care about one user's experience | You care about total system output | A bigger batch looks like a pure win while each user slows down |
| **Queue vs more replicas** | The overload is a short burst | The overload is sustained | The line only gets longer |
| **GPU memory failure vs cgroup OOM kill** | A GPU allocation fails | Host memory exceeds `memory.max` (exit 137, `OOMKilled`) | You raise the pod memory limit to fix a GPU shortage |
| **Device plugin vs DRA** | A count of devices is enough | Claims must set conditions on device properties | You expect a plain count to express requirements |
| **MIG vs time-slicing** | You need hardware-separated pieces | Taking turns on one shared GPU is acceptable | You treat a replica as reserved memory or compute |
| **Startup probe vs liveness probe** | The server is still booting | A started server has stopped working | Slow loading turns into a restart loop |

### Interleaved Practice Set

> [!question] Problem 1: The server that was fine yesterday  
> A model has 8 billion parameters at 2 bytes each. It runs on a 24 GB GPU with 2 GB of headroom. The KV cache uses 32 layers, 8 KV heads, head size 128, and 2 bytes per number. Each request may reach 4,000 tokens. Use 1 GB = 10⁹ bytes.
>
> 1. How many full-length requests fit at once?
> 2. Requests arrive at 2 per second and each takes 5 s once admitted. Is that enough slots?
> 3. Service time rises to 6 s with unchanged traffic. What happens?

> [!check]- Answer & Why  
> **1. Memory**
>
> - Weights: $8 \times 10^9 \times 2 = 16$ GB.
> - Cache per token per request: $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes.
> - Cache per full request: $131{,}072 \times 4{,}000 \approx 0.524$ GB.
> - Room for cache: $24 - 16 - 2 = 6$ GB.
> - $6 \div 0.524 = 11.4$, so **11 requests**. Round down.
>
> **2. Only barely.** $L = 2 \times 5 = 10$ requests in service on average, against 11 slots. Capacity is $11 \div 5 = 2.2$ requests per second, so the system runs at about 91% of capacity. Uneven arrivals will form lines that drain slowly.
>
> **3. Overload.** Capacity falls to $11 \div 6 \approx 1.83$ per second. The backlog grows by about 0.17 per second, or **10 requests per minute**. Traffic did not change, but capacity did.

> [!question] Problem 2: The mysterious stutter  
> A new feature sends 4,000-token prompts and gets 200-token answers. Prefill runs at 8,000 tokens per second and TPOT is 40 ms.
>
> 1. Which phase takes longer for one such request?
> 2. Other users now see occasional pauses in their streaming answers, yet average TPOT looks almost normal. Why?

> [!check]- Answer & Why  
> **1. Decode, by a wide margin.**
>
> - Prefill: $4{,}000 \div 8{,}000 = 0.5$ s, which also produces the first token.
> - Decode: $199 \times 40$ ms $\approx 8$ s.
>
> The prompt has 20 times more tokens than the answer, but it is processed in parallel. Decode goes one pass at a time.
>
> **2. The new prompt's prefill shares a step with running requests.** That step takes longer, so their next token arrives late. A few long gaps spread across many short ones barely move the average. Look at the gaps between individual tokens, especially the slowest ones.

> [!question] Problem 3: The restart loop  
> A new pod downloads 16 GB of weights over a 1 Gbit/s link into an `emptyDir`. Loading and warm-up then take 40 s. The image is already on the node. The startup probe has `periodSeconds: 10`, `failureThreshold: 15`, and no initial delay. The container keeps restarting.
>
> 1. Why?
> 2. What would you change first?
> 3. Which copy of the weights survives a container restart, a pod replacement, or a move to a new node?

> [!check]- Answer & Why  
> **1. The probe budget is too small.**
>
> - Download: $16 \times 8 = 128$ Gbit, so 128 s at 1 Gbit/s.
> - Total: $128 + 40 = 168$ s.
> - Probe budget: about $10 \times 15 = 150$ s.
>
> **2. Raise the startup budget** with margin for a slow case, for example `failureThreshold: 30` (about 300 s), then measure. Do not stretch the liveness probe to cover booting.
>
> **3. Match the storage to the event.**
>
> - `emptyDir` survives a **container restart**, but not a pod replacement. Whether a partial download resumes depends on the downloader.
> - A node-local persistent cache can survive **pod replacement** if the new pod lands on the same node.
> - A **new node** needs to fetch from somewhere: a shared volume, object storage, or an image that contains the weights. A baked image still has to be pulled unless it is already there.

> [!question] Problem 4: Four tickets, four layers  
> Where do you look first?
>
> - **A.** A pod is `Pending`, and the event says `Insufficient nvidia.com/gpu`.
> - **B.** A pod is `Running`, but the program finds no GPU.
> - **C.** The logs show a CUDA out-of-memory error, while pod host memory is well under its limit.
> - **D.** Two pods share a 24 GB GPU by time-slicing. One uses 18 GB, and the other fails when it tries to load 10 GB.

> [!check]- Answer & Why
>
> - **A: Scheduling and publication.** Check what each node advertises as allocatable and how much is already claimed. Then check the placement rules.
> - **B: The pod's GPU request**, then injection (toolkit, device files, libraries), then driver and CUDA compatibility. The scheduler cannot help further, because the pod is already placed.
> - **C: GPU memory.** Count weights, KV cache, headroom, and other users of that GPU. `memory.max` does not govern this memory.
> - **D: Shared memory.** $18 + 10 = 28$ GB exceeds 24 GB. Time-slicing shares turns and guarantees no memory share. Fit both within one budget, use separate GPUs, or use MIG where the hardware supports it and each piece is large enough.

### Novel Transfer Challenge

> [!question] The museum's holiday rush  
> A museum runs a question-answering guide on one 24 GB GPU. Weights take 14 GB, headroom is 2 GB, and each request needs up to 0.5 GB of cache. When busy, a request takes 8 s once admitted.
>
> On holidays, tour buses push traffic to 3 requests per second for 30 minutes. Visitors give up after waiting 20 s for a slot. A new replica on a second GPU takes 4 minutes to become ready.
>
> A colleague proposes: "Time-slice the GPU into 4 and run 4 server copies. That gives 4 times the capacity."
>
> 1. Evaluate the proposal.
> 2. What happens on one GPU with no changes to the server count?
> 3. Design a plan, including an admission limit.

> [!check]- Answer & Why  
> **1. It does not work.** Each copy loads its own weights: $4 \times 14 = 56$ GB on a 24 GB GPU. Even two copies need 28 GB. Time-slicing adds neither memory nor compute.
>
> **2. One GPU is overloaded.**
>
> - Slots: $(24 - 14 - 2) \div 0.5 = 16$.
> - Capacity: $16 \div 8 = 2$ requests per second.
> - Backlog growth: $3 - 2 = 1$ per second.
> - Over 30 minutes, that is up to **1,800 extra requests** if none leave or retry. Visitors would time out, and retries could make it worse.
>
> **3. A workable plan**
>
> - **Add a second GPU replica.** Combined capacity becomes 4 per second, so the rush uses about 75% of it. Average concurrency is $3 \times 8 = 24$, or 12 per replica, under the 16 slots.
> - **Start it early.** It needs at least 4 minutes, so scale up on the bus schedule with extra margin, not after the line forms.
> - **Check placement and startup.** The second pod needs a GPU request, a suitable node in the GPU pool, and a startup probe that covers its cold start. If the node itself must be created, measure that time too, because it may not be in the 4 minutes.
> - **Set an admission limit per replica.** Waiting places are $20 \text{ s} \times 2 = 40$, so admit at most $16 + 40 = 56$ requests. Reject the rest quickly and have clients back off before retrying.
>
> **What you still need to test:** the 8 s service time is an input, not a prediction. Little's law will not tell you how it changes with batch size. Load-test with realistic prompt and answer lengths, and watch TTFT and the slowest token gaps, not only throughput.
