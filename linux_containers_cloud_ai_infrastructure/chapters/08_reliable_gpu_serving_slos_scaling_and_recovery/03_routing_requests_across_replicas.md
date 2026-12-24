## Routing Requests Across Replicas

### Advance Organizer

**Where you are.** You can run an inference server on a dedicated GPU node pool and read its telemetry. Now you run **several replicas** (identical copies of the server, each in its own Pod) and must decide which one gets each request.

**Prerequisite refreshers**

- **Gateways (ch04.it03):** a gateway is a **proxy** (a middleman that receives traffic and forwards it) that can end the TLS connection, read the HTTP request inside, and choose where to send it.
- **GPU serving telemetry (ch08.it02):** queue depth shows how many requests are waiting, and KV-cache occupancy shows how full the GPU memory set aside for request context is.

**Problem solved.** Two replicas can receive the same *number* of requests while one is swamped and the other sits mostly idle.

> [!question] Entry Prediction  
> Replicas A and B each handle one request at a time. A request arrives every 2 seconds, alternating **long (6 s of work)** and **short (1 s of work)**, starting with a long one. The router alternates A, B, A, B.
>
> Each replica gets half the requests. Will the two replicas have similar waiting times? Write your prediction and one reason before opening.

> [!check]- Answer & Why  
> No. A receives **every long request** and B receives every short one. A gets 6 s of work every 4 s, so its queue keeps growing. B gets 1 s of work every 4 s, so it is idle 75% of the time. Equal request counts are not equal work.

### Concrete-to-Abstract Model

#### Step 1: Trace the simple policy

**Round-robin** means handing requests to replicas in a fixed rotation. "One request at a time" is a teaching simplification: a real server with continuous batching runs many together, but it still has a limit.

Suppose each replica writes 100 output tokens per second. A long answer is 600 tokens (6 s), and a short answer is 100 tokens (1 s).

| Request | Arrives | Length | Replica | Starts | Ends | Wait |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | 0 s | long | A | 0 s | 6 s | 0 s |
| R2 | 2 s | short | B | 2 s | 3 s | 0 s |
| R3 | 4 s | long | A | 6 s | 12 s | **2 s** |
| R4 | 6 s | short | B | 6 s | 7 s | 0 s |
| R5 | 8 s | long | A | 12 s | 18 s | **4 s** |
| R6 | 10 s | short | B | 10 s | 11 s | 0 s |

Each new long request waits 2 s more than the one before. That wait is added to its time to first token.

#### Step 2: Check whether capacity was the problem

Use Little's law from ch07.it05: the average number of requests being served equals arrival rate times average service time.

$$
\text{Both replicas: } 0.5\ \text{requests/s} \times 3.5\ \text{s} = 1.75 \text{ busy slots needed, with 2 available}
$$

$$
\text{Replica A alone: } 0.25 \times 6 = 1.5 \text{ slots needed, with 1 available}
$$

The **group** has enough capacity. **Replica A** does not. The overload comes from where the work was sent.

#### Step 3: Route by load

**Load-aware routing** chooses a replica using its current load. One simple version is **least outstanding requests**: pick the replica with the fewest requests sent to it and not yet finished. On a tie, pick A. A request finishing at the same instant as an arrival counts as finished.

| Request | Outstanding on arrival (A, B) | Chosen | Runs | Wait |
| --- | --- | --- | --- | --- |
| R1 long | 0, 0 | A | 0–6 s | 0 s |
| R2 short | 1, 0 | B | 2–3 s | 0 s |
| R3 long | 1, 0 | B | 4–10 s | 0 s |
| R4 short | 0, 1 | A | 6–7 s | 0 s |
| R5 long | 0, 1 | A | 8–14 s | 0 s |
| R6 short | 1, 0 | B | 10–11 s | 0 s |

Total waiting falls from 6 s to 0 s on the same hardware. This trace is favorable; the practice below shows where counting requests falls short.

#### Step 4: Find where the choice is made

You met Services in ch04.it02. kube-proxy picks a Pod when a **TCP connection** is opened, not each time an HTTP request is sent. In its iptables mode, the default rules pick a backend Pod at random, so it is not round-robin either. [docs.kubernetes.io](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)

Clients often reuse one connection for many requests (**keep-alive**). HTTP/2 can also carry many requests on one connection at the same time (**multiplexing**). All of those requests reach the same Pod.

- **Connection-level balancing** chooses once per connection.
- **Request-level balancing** chooses once per HTTP request. It needs a proxy that understands HTTP, often called a **Layer 7** proxy.

```mermaid
flowchart TB
  subgraph CL["Connection-level: ClusterIP Service"]
    B1["Chat backend"] -->|"one reused connection"| A1["Pod A gets every request"]
    B2["Pod B gets nothing from this connection"]
  end
  subgraph RL["Request-level: Layer 7 proxy"]
    B3["Chat backend"] -->|"one reused connection"| P["Proxy chooses per request"]
    P -->|"request 1"| A3["Pod A"]
    P -->|"request 2"| B4["Pod B"]
    S["Load and cache signals"] -.-> P
  end
```

The proxy must choose among the **Pod addresses** (from EndpointSlices). If it forwards everything to the ClusterIP over reused connections, the pinning returns.

#### Step 5: Account for reused prompt beginnings

A **prefix** is the identical run of tokens at the *start* of prompts, such as a long set of instructions. Some inference servers keep the KV-cache entries for a prefix and reuse them. This **prefix cache** lets the replica skip prefill work it has already done.

**Prefix-cache affinity** means preferring the replica that already holds the request's prefix.

Take a 4,000-token instruction block plus a 200-token question, with prefill at 2,000 tokens per second:

- Not cached: $4200 / 2000 = 2.1$ s of prefill
- Cached: $200 / 2000 = 0.1$ s of prefill

Three limits apply:

- The cache is **local to one replica**.
- Entries can be removed to free memory.
- Only an identical beginning matches. A changing timestamp at the top of the prompt prevents reuse of what follows.

#### The invariant

> **Route each request to where it is likely to finish its waiting and prefill soonest. Balance expected work, not request counts.**

$$
\text{estimated time to first token} \approx \text{queue wait} + \text{uncached prefill time}
$$

This is an estimate for comparing replicas. It leaves out network delay and the effect of requests sharing a batch.

| Policy | What it gains | What you pay |
| --- | --- | --- |
| Round-robin | Very simple; reasonable when requests are similar | Ignores size and current load |
| Least outstanding requests | Reacts to unfinished requests with little information | A long and a short request both count as 1 |
| Queue depth and KV-cache occupancy | Reflects pressure inside the server | Signals must be collected and can be out of date |
| Prefix-cache affinity | Saves prefill work | Popular prefixes can overload one replica |
| Load and prefix combined | Trades cache reuse against waiting | More tuning and another component to operate |

A real example of the combined approach is an **Endpoint Picker**, a component that advises the gateway which Pod to use. In GKE's Inference Gateway, it weighs live signals such as queue length, KV-cache use and prefix cache state. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-gke-inference-gateway?authuser=4)

### Worked -> Faded Practice + Misconception Repair

#### Worked example: cached but busy

Use the 4,200-token request above. Replica A has the prefix cached. Replica B does not.

| Case | A: wait + prefill | B: wait + prefill | Choose | Why |
| --- | --- | --- | --- | --- |
| A is slightly busy | 0.5 + 0.1 = **0.6 s** | 0 + 2.1 = 2.1 s | A | Reuse saves more time than the queue costs |
| A is very busy | 3.0 + 0.1 = 3.1 s | 0 + 2.1 = **2.1 s** | B | The queue costs more than reuse saves |

Affinity should therefore be a **preference with an exit**, not a fixed assignment. After B processes the request, B may hold the prefix too.

#### Faded practice 1: cache decision

> [!question] Complete the decision  
> A prompt has a 6,000-token shared document and a 400-token question. Prefill runs at 2,000 tokens per second.
>
> - A has the document cached and a 2 s queue wait.
> - B does not have it cached and has a 0.5 s queue wait.
>
> Which replica do you choose? At what wait on A would the two tie?

> [!check]- Answer & Why
>
> - A: $2 + 400/2000 = 2.2$ s
> - B: $0.5 + 6400/2000 = 3.7$ s
>
> Choose **A**, although its queue is longer, because it avoids 3 s of prefill. They tie when A's wait plus 0.2 s equals 3.7 s, so at **3.5 s**.

#### Faded practice 2: when counting misleads

> [!question] Trace the fourth request  
> Use least outstanding requests, one slot per replica, ties go to A.
>
| Request | Arrives | Work |
| --- | --- | --- |
| R1 | 0 s | 1 s |
| R2 | 0.5 s | 6 s |
| R3 | 2 s | 6 s |
| R4 | 4 s | 1 s |
>
> Where does R4 go, how long does it wait, and was that the best choice?

> [!check]- Answer & Why  
> R1 goes to A and ends at 1 s. R2 goes to B and runs from 0.5 to 6.5 s. R3 goes to the now-empty A and runs from 2 to 8 s.
>
> At 4 s each replica has one outstanding request, so R4 goes to **A** and waits **4 s**. B would have been free at 6.5 s, giving a wait of only 2.5 s. The counts tied, but the remaining work did not.
>
> A real router usually cannot know exactly how long an answer will be before the model finishes it, so its estimate of remaining work is rough.

#### Misconception repair

**"Round-robin spreads language-model load evenly."**

It spreads **arrivals** evenly. In the first trace, each replica got three requests, but A got 18 s of work and B got 3 s. Prompt length, answer length and cached prefixes all change what a request costs. Round-robin can work well when those costs are similar, but the rotation itself does not guarantee it.

**"A Kubernetes Service balances every request."**

It balances **connections**. A client that sends 1,000 requests over one connection sends all 1,000 to one Pod.

#### Boundary conditions

- **Routing cannot create capacity.** If the group receives more work than it can finish over time, queues grow under every policy. You need more capacity, less work, or an admission limit.
- **Old signals can cause herding.** If many requests arrive before the load numbers update, they may all go to the replica that *looked* emptiest.
- **Several proxy copies see partial information.** Each may count only the requests it sent itself.
- **One replica leaves no choice.** Routing policy matters only when there are at least two eligible replicas.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Without notes, explain how one replica can be overloaded when the group has enough total capacity and every replica received the same number of requests.

> [!check]- Answer & Why  
> Requests need different amounts of work. A count-based policy can repeatedly place the expensive ones on one replica. If work reaches that replica faster than it can finish, its queue grows even while another replica is idle. The group average hides this because spare time on one GPU does not help a request queued on another.

> [!question] Diagnose and design  
> Four replicas sit behind a ClusterIP Service. One backend sends all requests over a single long-lived HTTP/2 connection. Every prompt starts with the same 3,000-token instructions. One replica has a queue of 30, and the other three are idle.
>
> 1. What caused this?
> 2. What policy would you choose?
> 3. What is its trade-off?
> 4. Why is strict prefix affinity a poor choice here?

> [!check]- Answer & Why
>
> 1. **Connection-level balancing.** The Pod was chosen once, so every multiplexed request follows that connection.
> 2. Put a **Layer 7 proxy** in the path that chooses a Pod for every request, using load signals such as outstanding requests or queue depth. Add prefix affinity only as a preference that load can override.
> 3. You gain control over each request, but you add a component to the request path that must be configured, monitored and kept running. Its signals can also be out of date.
> 4. Every request has the same prefix, so strict affinity would send them all to one replica again. With a working prefix cache, each replica can store these instructions after processing them, then reuse them while the entry remains.

> [!question] Transfer: would a better router fix it?  
> Two replicas each run at most 2 requests at once. Requests arrive at 3 per second, and each needs 2 s of service. Assume these figures stay constant. Can a better routing policy stop the queues from growing?

> [!check]- Answer & Why  
> No. Demand is $3 \times 2 = 6$ busy slots, but only $2 \times 2 = 4$ exist. Even a perfectly even split leaves each replica needing 3 slots when it has 2. Routing can decide where the queue forms, but cannot remove the shortage.

### Retention Anchors

**Core primitives**

- **Load-aware routing:** choose using current pressure.
- **Prefix-cache affinity:** prefer the replica that can reuse prefill work.
- **Connection-level balancing:** one choice per connection.
- **Request-level balancing:** one choice per HTTP request.

**Causal edges**

- Uneven request cost + count-based rotation → possible uneven queues
- Reused connection + connection-level choice → requests stay on one Pod
- Prefix reuse → less prefill → potentially lower time to first token
- Strong affinity + popular prefix → hot spot

**Boundary conditions**

- Request counts only approximate work.
- Cache reuse helps prefill, not the generation of new output tokens.
- Routing redistributes work but does not add capacity.

**Related Topics**

- **Services and Cluster DNS (ch04.it02):** the stable name and virtual address, and where connection-level choice happens.
- **Queues, Concurrency, and Capacity (ch07.it05):** why a replica's queue grows when demand exceeds its service capacity.
- **Telemetry for GPU Serving (ch08.it02):** the signals used to check whether a routing policy is working.
