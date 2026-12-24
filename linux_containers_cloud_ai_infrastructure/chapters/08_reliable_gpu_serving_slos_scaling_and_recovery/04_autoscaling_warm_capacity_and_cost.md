## Autoscaling, Warm Capacity, and Cost

### Advance Organizer

**Where you are:** you can package a model server, run it on GPU nodes, state its objective and observe it. This unit answers the next question: **when traffic rises, how long until more capacity exists, and what do you pay to avoid waiting?**

Prerequisite refreshers:

- **Node pools (ch05.it07):** a node pool is a group of same-shaped machines that a node autoscaler can grow or shrink.
- **Cold start (ch07.it07):** a new model server must get its image and weights and load them before it can serve.
- **Serving SLOs (ch08.it01):** an objective states what share of requests must be good, such as "first token within 2 s".
- **GPU serving telemetry (ch08.it02):** the server reports how many requests are running and waiting, and how full its KV cache is.

Four new ideas:

| Term | Plain meaning |
| --- | --- |
| **Pod autoscaling on serving metrics** | Kubernetes changes the number of model-server pods based on what the server reports about its work |
| **Scale-up lead time** | The delay from "load rose" to "a new replica is serving" |
| **Warm spare capacity** | Replicas already loaded and ready, beyond what current load needs |
| **Cost per token** | Money spent on GPUs divided by tokens delivered |

> [!question] Entry Prediction  
> Three replicas each handle 4 requests per second while meeting the objective "first token within 2 s". Traffic jumps from 10 to 20 requests per second and stays there. The autoscaler is configured correctly, and a new replica on a new GPU node takes 7.5 minutes to become ready.
>
> Write down two guesses: (1) how soon after the jump does a request first miss the 2 s target, and (2) roughly how many requests are queued by the time help arrives?

> [!check]- Answer & Why  
> (1) About **3 seconds**. (2) About **3,600**, if nothing rejects them.
>
> **Why:** 3 replicas × 4 = 12 requests/s can be served, but 20 arrive, so the queue grows by 8 every second. A 2 s wait corresponds to 2 × 12 = 24 queued requests, reached after 3 s. Over 450 s the queue reaches 8 × 450 = 3,600. Autoscaling starts a repair; it does not make the repair instant.

---

### Concrete-to-Abstract Model

#### The object that changes the replica count

A **HorizontalPodAutoscaler (HPA)** is a Kubernetes controller that edits a Deployment's replica count. "Horizontal" means more pods, not bigger pods. It is the observe, compare, act loop you already know:

1. **Observe** a metric, by default every 15 s.
2. **Compare** it with your target.
3. **Act** by setting a new replica count.

$$
\text{desired} = \left\lceil \text{current replicas} \times \frac{\text{current average metric}}{\text{target}} \right\rceil
$$

The symbols $\lceil\ \rceil$ mean "round up". With 3 replicas, an average of 8 waiting requests each and a target of 4, the result is $\lceil 3 \times 8/4 \rceil = 6$.

Two damping rules matter. The HPA does nothing when the ratio is close to 1.0, within a tolerance of 0.1 by default. For removing pods, it uses the highest recommendation from a recent window, 5 minutes by default, so a brief dip does not throw away a replica that was slow to create. [docs.kubernetes.io](https://v1-33.docs.kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)[kubernetes](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/?utm_id=QiWorks.in)

#### Where the metric comes from

The HPA cannot read your model server directly. Prometheus scrapes the server, and a **metrics adapter** (a small service such as Prometheus Adapter or KEDA) hands the value to Kubernetes in a form the HPA understands.

In the vLLM inference server, `vllm:num_requests_waiting` is the number of requests waiting to be processed, and `vllm:num_requests_running` counts those currently being worked on. Google's guidance for its Kubernetes service is to use queue size for throughput and cost, and batch size (requests running) when latency targets are tighter. [Production Metrics¶ +2](https://docs.vllm.ai/en/v0.33.0/usage/metrics/)

#### The chain from spike to ready replica

```mermaid
flowchart TD
    A["t = 0 s: traffic jumps"] --> B["Waiting-requests gauge rises"]
    B --> C["Scrape, adapter, HPA loop: about 30 s"]
    C --> D["Deployment replicas raised; new pods Pending"]
    D --> E["Node autoscaler adds GPU node: about 180 s"]
    E --> F["Scheduler places pod; image pulled: about 90 s"]
    F --> G["Weights fetched 80 s, loaded 40 s"]
    G --> H["Warm-up, readiness passes: about 30 s"]
    H --> I["t = 450 s: new replica receives traffic"]
```

Every duration here is **illustrative**. Measure your own, because model size, cloud provider and caching change them greatly.

Note the link to scheduling (ch03.it06): the new pod is **Pending** because filtering finds no node with a free GPU. That Pending pod is what prompts the node autoscaler (ch05.it07) to add one.

#### The invariant

**Scale-up lead time** $L$ is the sum of the chain:

$$
L = t_{detect} + t_{node} + t_{image} + t_{weights} + t_{warmup} = 30+180+90+120+30 = 450\text{ s}
$$

> **Until $L$ has passed, your capacity is whatever was already ready when the load changed.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Demand steps up immediately, ready capacity steps up 450 seconds later">  
<title>Demand versus ready capacity during a spike (svg_diagram)</title>  
<text x="60" y="18" font-size="13" fill="`#808080`">Demand vs ready capacity, requests/s (svg_diagram)</text>  
<line x1="60" y1="250" x2="610" y2="250" stroke="`#808080`" />  
<line x1="60" y1="30" x2="60" y2="250" stroke="`#808080`" />  
<rect x="109" y="75" width="368" height="70" fill="`#d9534f`" fill-opacity="0.22" />  
<polyline points="60,162 109,162 109,75 600,75" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="60,145 477,145 477,40 600,40" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<text x="30" y="166" font-size="12" fill="`#808080`">10</text>  
<text x="30" y="148" font-size="12" fill="`#808080`">12</text>  
<text x="30" y="79" font-size="12" fill="`#808080`">20</text>  
<text x="30" y="44" font-size="12" fill="`#808080`">24</text>  
<text x="190" y="105" font-size="13" fill="`#808080`">shortfall: 8 req/s × 450 s = 3,600</text>  
<text x="240" y="66" font-size="12" fill="`#d9534f`">demand</text>  
<text x="240" y="164" font-size="12" fill="`#3b82c4`">ready capacity</text>  
<text x="100" y="268" font-size="12" fill="`#808080`">t = 0</text>  
<text x="450" y="268" font-size="12" fill="`#808080`">t = 450 s</text>  
<text x="300" y="290" font-size="12" fill="`#808080`">time</text>  
</svg>

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, part 1: trace the spike

**Setup:** 3 replicas, 1 GPU each, 4 requests/s each. Load jumps from 10 to 20 requests/s.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: llm-server
spec:
  scaleTargetRef:              # what gets resized
    apiVersion: apps/v1
    kind: Deployment
    name: llm-server
  minReplicas: 3               # floor: always kept
  maxReplicas: 6               # ceiling: caps spend
  metrics:
    - type: Pods               # one value per pod, then averaged
      pods:
        metric:
          name: inference_requests_waiting   # name your adapter exposes
        target:
          type: AverageValue
          averageValue: "4"    # aim for at most 4 waiting per pod
```

To keep the arithmetic simple, assume all waiting requests form one line that any ready replica can serve. Real servers also queue inside each replica, which changes recovery time.

| Time | What happens | Why |
| --- | --- | --- |
| 3 s | 24 queued; new arrivals miss 2 s | Queue ÷ capacity = 24 ÷ 12 |
| 30 s | HPA raises replicas to 6 | The formula asks for far more; `maxReplicas` stops it |
| 450 s | 3,600 queued; capacity becomes 24/s | All three new nodes were prepared in parallel |
| about 1,340 s | Wait is back under 2 s | Spare is only 24 − 20 = 4/s, so clearing the backlog takes about 890 s |

The damage lasts about **22 minutes**, three times the lead time.

Notice why `maxReplicas` mattered: a queue grows with *how long* you have been overloaded, not only with *how much* extra load exists. The formula can therefore ask for many more replicas than the 5 actually needed.

#### Worked example, part 2: add an admission limit

Now reject new requests once 24 are waiting.

- Admitted requests wait at most about 2 s.
- The excess 8/s is rejected for about 450 s, giving **about 3,600 bad requests**.
- With no backlog to clear, service recovers as soon as the replicas are ready.

Without the limit, roughly 20 × 1,335 ≈ **26,700** requests are late. The limit creates no capacity. It stops one shortage from poisoning later requests.

#### Worked example, part 3: warm spare capacity and its price

Setting `minReplicas: 5` keeps 20 requests/s of capacity ready, so this spike causes no shortfall. Two of those five are **warm spare** during normal traffic.

**Cost per token.** Assume a made-up price of $2 per GPU-hour, 500 output tokens per request, and count output tokens only.

$$
\text{cost per million tokens} = \frac{\text{GPUs} \times \text{price per hour}}{\text{tokens per hour} / 10^6}
$$

At 10 requests/s: $10 \times 500 \times 3600 = 18$ million tokens per hour.

| Ready replicas | Cost per hour | Cost per million tokens |
| --- | --- | --- |
| 3 | $6 | $0.33 |
| 5 | $10 | $0.56 |

Warm spare raises the normal-traffic cost per token by about 67%. If you count only tokens from requests that met the objective (**goodput**), a shortage also raises cost per *useful* token, because you pay for GPUs producing late answers.

#### Worked example, part 4: justify the choice

**Objective:** 99% of requests get a first token within 2 s, over 30 days. At an average of 10 requests/s that is about 25.9 million requests, so the **error budget** is about 259,200 bad requests. Assume the same spike happens once a day.

| Design | Bad requests per spike | Budget used in 30 days | Extra cost per month |
| --- | --- | --- | --- |
| Floor 3, unlimited queue | 26,700 | 309% | $0 |
| Floor 3 + admission limit | 3,600 | 42% | $0 |
| Floor 5 | about 0 | about 0% | $2,880 (2 GPUs × $2 × 720 h) |

**Reading it:** the first design breaks the objective. The second meets it, but spends 42% of the budget on a predictable cause and visibly rejects users. The third buys that back for $2,880. Choose the second if rejections are tolerable and other causes need little of the budget. Choose the third otherwise. If the spike happened only once a month, even the first design would use just 10%.

#### Misconception repair 1: "CPU utilization is a fine scaling signal"

Follow the same spike with an HPA targeting 70% CPU. These readings are illustrative:

| Time | Waiting requests | CPU utilization |
| --- | --- | --- |
| Before | 0 | 15% |
| 30 s | 240 | 22% |
| 300 s | 2,400 | 22% |

The HPA computes $\lceil 3 \times 22/70 \rceil = 1$. It wants to **remove** replicas during an overload, and only your replica floor would stop it from reaching 1.

**Why:** the CPU handles web requests and prepares text, while the GPU does the model arithmetic. Once the GPU is full, waiting requests sit in memory and use almost no CPU.

**GPU utilization is not a simple fix.** The common reading is the share of time the GPU is active, and it does not measure how much work is being done during that time. A GPU can read as very busy while its batch still has room. Scale on a signal tied to waiting or running requests. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling?authuser=0)

#### Misconception repair 2: "Autoscaling absorbs sudden spikes"

It cannot. In the trace, the HPA decided correctly at 30 s and capacity still arrived at 450 s. A faster metric improves only the 30 s part.

To shorten the rest, do work in advance:

| Prepared in advance | Lead time | GPU billed while waiting? |
| --- | --- | --- |
| Nothing | 450 s | No |
| Idle GPU node with image cached | 180 s | Yes |
| Idle GPU node with image and weights cached on disk | 100 s | Yes |
| Ready replica | 0 s | Yes |

If you already pay for an idle GPU, loading the model onto it usually adds no GPU cost. The exception is a GPU that does other useful work while it waits.

#### Faded practice

> [!question] Finish the analysis  
> **Given:** 4 replicas at 4 requests/s each. Load jumps from 16 to 28 requests/s. Three GPU nodes are already running and idle, with the image cached but not the weights. Price is $2 per GPU-hour, with no admission limit.
>
> **Step 1 (done):** required replicas $= \lceil 28/4 \rceil = 7$, so 3 more.  
> **Step 2 (done):** shortfall rate $= 28 - 16 = 12$ requests/s.  
> **Step 3 (yours):** what is the lead time?  
> **Step 4 (yours):** how many requests are queued when the new replicas become ready?  
> **Step 5 (yours):** how much does the GPU bill rise if you keep all 7 replicas loaded permanently?

> [!check]- Answer & Why  
> **Step 3:** $30 + 80 + 40 + 30 = 180$ s. Node creation and image pull are already done; detection, weight fetch, weight load and warm-up remain.
>
> **Step 4:** $12 \times 180 = 2{,}160$ requests. The queue grows at the shortfall rate for the whole lead time.
>
> **Step 5:** **$0 in GPU charges.** You already pay for all 7 GPUs ($14 per hour). Running replicas on the 3 idle ones removes the 180 s delay. At 16 requests/s the cost is $14 ÷ 28.8 million tokens ≈ $0.49 per million either way. Compared with *releasing* the idle nodes ($8 per hour, $0.28 per million), the spare does cost more.

---

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> A server rejects requests once 8 are waiting on a replica. Its HPA targets an average of 10 waiting requests per replica. There are 5 replicas, `minReplicas` is 2, and all of them are full during a long overload. What does the HPA do, and why?

> [!check]- Answer & Why  
> It **scales down**, at least to 4, once the scale-down window allows it.
>
> The admission limit caps the metric at 8, so the ratio can never exceed $8/10 = 0.8$. That is outside the 10% tolerance on the low side, giving $\lceil 5 \times 0.8 \rceil = 4$. With 4 replicas still full, it can shrink again.
>
> **Repair:** set the scaling target well below the admission limit, so the HPA acts before requests are rejected. A limit changes what a queue-based signal can ever report.

> [!question] 2. New situation: a steady ramp  
> Load climbs evenly from 8 requests/s at 08:00 to 40 at 09:00. Lead time is 8 minutes and each replica serves 5 requests/s within the objective. How far ahead of current load must ready capacity stay? Is a "waiting requests" signal enough?

> [!check]- Answer & Why  
> The ramp is $32/60 \approx 0.53$ requests/s per minute, so load grows about $0.53 \times 8 \approx 4.3$ requests/s during one lead time. Ready capacity must lead current load by that much, a little under **one replica**. At 08:00 you need $\lceil 12.3/5 \rceil = 3$ replicas rather than 2.
>
> A waiting-requests signal alone is **not enough**: the queue stays near zero until replicas are already full, so the request for more arrives 8 or more minutes too late. Use a signal that moves earlier, such as running requests per replica with a target below the maximum, or raise the replica floor on a schedule.
>
> This is where autoscaling works well: the change is gradual compared with the lead time.

> [!question] 3. New situation: a known event  
> A phone notification at 12:00 will raise load from 8 to 30 requests/s within seconds, for about 30 minutes. Lead time is 8 minutes, each replica serves 5 requests/s, and a GPU costs $2 per hour. Give a plan and its extra cost.

> [!check]- Answer & Why  
> You need $\lceil 30/5 \rceil = 6$ replicas, against 2 at normal load. Raise `minReplicas` to 6 at about **11:50**, which covers the 8 minutes with a small margin, and lower it after the event.
>
> Extra cost for 4 GPUs over about 40 minutes: $4 \times 2 \times 40/60 \approx$ **$5.33**.
>
> Check beforehand that `maxReplicas`, the GPU node pool maximum and your cloud GPU quota all allow 6. Otherwise pods stay Pending. A quota permits GPUs but may not guarantee the provider has them free, so confirm the replicas are Ready before 12:00.
>
> Reacting instead would fail: the step is far faster than the lead time.

---

### Retention Anchors

**Core primitives**

- **HPA:** desired = current × (metric ÷ target), rounded up, within a floor and a ceiling.
- **Lead time:** detect + node + image + weights + warm-up.
- **Warm spare:** ready capacity beyond present need.
- **Cost per million tokens:** hourly GPU spend ÷ millions of tokens per hour.

**Causal edges**

- Demand above ready capacity → queue grows at the difference → time to first token rises.
- Pending GPU pod → node autoscaler adds a node → cold start follows.
- Higher replica floor → less shortfall, higher cost per token at normal load.
- Admission limit → more rejections now, no lingering backlog, and a capped queue signal.

**Boundary conditions**

- Change **slow** compared with lead time: autoscaling can keep up.
- Change **fast** compared with lead time: only ready capacity helps; the rest queues or is rejected.
- **Known** event: raise the floor at least one lead time ahead.
- Capacity of "4 requests/s per replica" holds only for a similar mix of prompt and output lengths. Longer requests lower it, so measure again when traffic changes.
- The right floor depends on the objective, how often spikes happen, how large they are, and the price of GPUs. No single utilization target settles it.
