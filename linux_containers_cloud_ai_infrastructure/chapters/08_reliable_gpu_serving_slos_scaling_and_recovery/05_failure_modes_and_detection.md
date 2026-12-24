## Failure Modes and Detection

### Advance Organizer

**Where you are.** You can package a model server and measure it. This unit is about what happens when it breaks.

- **Cold-start refresher (ch07.it07):** a model server must load its weights into GPU memory and initialize before it can answer, which can take minutes.
- **Telemetry refresher (ch08.it02):** the server and GPU publish metrics such as queue depth (requests waiting), tokens generated, and GPU memory in use.

**The problem.** A dashboard can show a pod as `Running` while every user request to it times out.

For each failure you will name three things:

| Term | Plain meaning |
| --- | --- |
| **Signal** | The evidence that tells you it happened |
| **Blast radius** | How much stops working: one request, one server copy (replica), one GPU, one node, or the whole service |
| **Automatic response** | What the system does with no human involved |

The four new ideas are **GPU out-of-memory**, **device and driver faults**, **hung vs crashed servers**, and **inference-level health checks**.

> [!question] Entry Prediction  
> A pod has `limits.memory: 32Gi` and one GPU with 24 GiB of its own memory. While serving, the server asks the GPU for more memory than is free. What happens?
>
> - **A.** The kernel OOM killer ends the container with exit code 137.
> - **B.** The request for memory fails inside the program, and the program's code decides what happens next.
> - **C.** Kubernetes notices the pod is over its limit and evicts it.
>
> Commit to one and give your reason.

> [!check]- Answer & Why  
> **B.** The `memory` limit counts host RAM, the computer's ordinary memory. GPU memory is a separate pool managed by the GPU driver (the software that controls the device). When it runs out, the driver returns an error to the program. No cgroup OOM kill happens.
>
> **A** describes running out of *host* memory. **C** assumes Kubernetes is counting GPU bytes against the pod's limit, which it is not.

### Concrete-to-Abstract Model

#### Case 1: a server that is alive but useless

Run this in your lab VM. No GPU is needed. `SIGSTOP` is a signal that freezes a process without ending it, and `SIGCONT` resumes it.

```bash
python3 -m http.server 8000 --bind 127.0.0.1 &
SERVER=$!
sleep 1
kill -STOP "$SERVER"                 # freeze the server

ps -o pid,stat,cmd -p "$SERVER"      # still exists; STAT shows T (stopped)
ss -ltn 'sport = :8000'              # port still in LISTEN
curl -v --max-time 3 http://127.0.0.1:8000/   # connects, then times out

kill -CONT "$SERVER"
kill "$SERVER"
```

The connection succeeds because the **kernel** completes the TCP handshake for a listening socket. The program does not need to run for that. It does need to run to send a reply.

This separates two failures:

- **Crashed:** the process has exited. The kernel records an exit status, and the kubelet sees it.
- **Hung:** the process still exists but makes no progress. Nothing has exited, so nothing reports an error.

#### Case 2: a hang that still answers `/health`

A model server has layers. One **thread** (an independent line of execution inside a process) can answer web requests while the **engine loop**, the part that repeatedly sends work to the GPU, is stuck.

This happens in real software. An issue filed against vLLM, a popular inference server, reports that after a GPU memory fault the process stayed alive and `/health` kept returning 200 while inference was impossible. NVIDIA's Dynamo project listed a similar known issue: with a blocked engine loop, `/health` still reported ready. Behavior differs between versions, so test the one you run. [github](https://github.com/vllm-project/vllm/issues/36960)[docs.nvidia.com](https://docs.nvidia.com/dynamo/v1.6.0/reference/releases/known-issues)

```mermaid
flowchart LR
    K["Health check"] --> S["Listening socket<br/>(kernel)"]
    S --> W["Web thread<br/>answers /health"]
    W --> E["Engine loop"]
    E --> D["Driver and CUDA"]
    D --> G["GPU and GPU memory"]
    T["TCP check proves up to here"] -.-> S
    H["Simple HTTP check proves up to here"] -.-> W
    I["Inference check proves up to here"] -.-> G
```

> **Invariant:** a health check proves only the layers its answer had to pass through.

An **inference-level health check** therefore requires real engine work: either recent progress on user requests, or a tiny test generation (for example, one token) finishing before a deadline.

#### Case 3: GPU out-of-memory

A model with 8 billion parameters at 2 bytes each needs about 15 GiB for weights. It runs on a 24 GiB GPU.

| GPU memory use | GiB | Present when? |
| --- | --- | --- |
| Weights | 15 | Always |
| Runtime overhead | 1.5 | Always |
| Reserved KV cache | 6 | Always (reserved at startup in this server) |
| **Subtotal at startup** | **22.5** | Fits in 24 |
| Temporary working memory, peak | 2 | Only during some large batches |
| **Total at peak** | **24.5** | **Does not fit** |

This server starts, passes a small test, and fails later under load.

- **GPU OOM at startup:** the permanent parts do not fit. The server never becomes ready.
- **GPU OOM while serving:** a temporary peak does not fit. One request may fail, the process may exit, or the engine may be left broken while the process lives. The server's error handling decides which.

A full KV cache is not automatically an OOM. Many servers make requests wait when their reserved cache is full.

#### Case 4: device and driver faults

Here the GPU, its driver, or the connection to it misbehaves. NVIDIA's driver writes a numbered **Xid** message to the kernel log:

```text
NVRM: Xid (PCI:0000:5a:00): 79, GPU has fallen off the bus.
```

`PCI:0000:5a:00` identifies the device, `79` is the error code, and "fallen off the bus" means the computer can no longer communicate with the GPU.

An Xid is a clue, not a verdict. It can point to hardware, NVIDIA software, or the user's application. Look up the code in NVIDIA's catalog, which lists recommended recovery actions. In Prometheus, the DCGM exporter's `DCGM_FI_DEV_XID_ERRORS` gives the most recent code, not a count of errors. [docs.nvidia.com](https://docs.nvidia.com/deploy/xid-errors/620/pdf/XID_Errors.pdf)[docs.nvidia.com](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html)

Kubernetes learns about device health through the device plugin. When a device is marked unhealthy, the kubelet lowers the node's allocatable count, while capacity stays the same. However, pods already assigned to that device stay assigned to it. [kubernetes](https://kubernetes.io/docs/concepts/cluster-administration/device-plugins/)[docs.kubernetes.io](https://v1-33.docs.kubernetes.io/docs/concepts/cluster-administration/device-plugins/)

#### The pattern

| Failure | Signal | Blast radius | Automatic response, if configured |
| --- | --- | --- | --- |
| Host RAM OOM | `OOMKilled`, exit 137 | That container | kubelet restarts it |
| GPU OOM at startup | "CUDA out of memory" in logs; never Ready | Each replica with that configuration | A rollout stalls; restarting alone repeats the error |
| GPU OOM while serving | Same message; failed requests | One request up to the whole replica | Fail that request; if the engine breaks, the inference check triggers restart |
| Device or driver fault | Xid; unhealthy device | Everything using that GPU, sometimes the node | No new pods on that device; inference check removes the pod from traffic |
| Crash | Exit status, restart count, previous logs | That replica's requests | kubelet restarts; endpoint removed until Ready |
| Hang | Work pending, no progress | That replica's current and newly routed requests | Readiness removes it; liveness restarts it |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one hung replica

**Situation.** Three replicas (A, B, C) share 6 requests per second evenly. Each can handle 3.5 per second within the SLO. Cold start takes 200 s. Users report timeouts.

**Step 1: has it crashed?** C is `Running`, with 0 restarts. No exit occurred, so this is not a crash.

**Step 2: is there a device fault?** No Xid appears and the GPU is still allocatable. No fault has been *reported*. This does not prove the device is fine.

**Step 3: is it making progress?** C's queue is rising and its generated-token counter is flat. Work exists and none is finishing: **C is hung**. `/health` still returns 200.

**Step 4: blast radius.** C receives 2 of the 6 requests each second, about one third of new traffic. If a human notices after 10 minutes, roughly $2 \times 600 = 1200$ requests have gone to it.

**Step 5: design the check.** `/deep-health` is an endpoint you would write yourself:

```python
def deep_health():
    if pending_requests() > 0:          # busy: judge by progress
        # counts from the last token, or from when work
        # arrived at an idle server, whichever is later
        return 200 if seconds_without_progress() < 30 else 503
    # idle: nothing to observe, so make some work
    return 200 if generate_one_token(timeout=5) else 503
```

The busy branch matters. A test request on a busy server waits in the queue, so a healthy server could look dead.

**Step 6: connect it to probes.**

```yaml
startupProbe:            # up to 30 x 10 s = 300 s to load
  httpGet: {path: /deep-health, port: 8000}
  periodSeconds: 10
  timeoutSeconds: 8
  failureThreshold: 30
readinessProbe:          # failure: stop routing to this pod
  httpGet: {path: /deep-health, port: 8000}
  periodSeconds: 10
  timeoutSeconds: 8
  failureThreshold: 2
livenessProbe:           # failure: restart the container
  httpGet: {path: /deep-health, port: 8000}
  periodSeconds: 15
  timeoutSeconds: 8
  failureThreshold: 4
  terminationGracePeriodSeconds: 10
```

`timeoutSeconds: 8` leaves room for the 5 s test; the default of 1 s would be too short. Readiness reacts first because removing traffic is cheap. Liveness waits longer because a restart costs a cold start.

**Step 7: trace the timing.** The hang begins at $t = 0$.

| Time (approximate) | Event | Why |
| --- | --- | --- |
| 30 s | Check starts returning 503 | Progress window expires |
| 40–50 s | C removed from routing | 2 failures, 10 s apart |
| 75–90 s | Restart decided | 4 failures, 15 s apart |
| By 85–100 s | Old process killed | Up to 10 s grace period |
| 285–300 s | C Ready again | 200 s cold start |

About $2 \times 40$ to $2 \times 50$, or **80–100 new requests**, reach C before removal, compared with 1200 before. A and B then carry 3 requests per second each, under their 3.5 limit.

One boundary: removing a pod from a Service affects where new connections go. A probe change does not block requests on existing connections, so a client or proxy that reuses connections needs its own handling. [docs.nvidia.com](https://docs.nvidia.com/dynamo/v1.7.1/reference/observability/health-checks)

#### Faded practice: you finish it

> [!question] Diagnose the device fault  
> A replica on a dedicated GPU starts failing. You see:
>
> - Kernel log: `Xid ... 79, GPU has fallen off the bus.`
> - Node: `nvidia.com/gpu` capacity 1, allocatable 0
> - Pod: still assigned to this node; its inference check fails
>
> **Given:** the signal is Xid 79 plus the lost allocatable GPU.
>
> Fill in:
>
> 1. Blast radius: ______
> 2. What happens automatically: ______
> 3. Will restarting the container repair it? ______ because ______
> 4. Next action: ______

> [!check]- Answer & Why
>
> 1. **Every process using that GPU.** Here that is one replica. With time-slicing it would be every pod sharing the device.
> 2. The node stops offering that GPU to new pods. Failed readiness removes this pod from traffic, and failed liveness restarts its container.
> 3. **Do not expect it to.** A container restart keeps the same pod on the same node with the same assigned device. The fault is below the container.
> 4. Cordon the node, delete the pod so its controller creates a replacement, then investigate and reset or reboot following NVIDIA's guidance. The replacement stays `Pending` if no healthy GPU is free.
>
> A process stuck inside a driver call may not exit even after `SIGKILL` until that call returns. If termination stalls, the problem has to be handled at node level.

The NVIDIA device plugin ignores a set of Xid codes by default when judging health. For other codes, the GPU is withdrawn, and restarting the plugin pod is what brings it back. A restart of the plugin does not repair hardware. Newer Kubernetes versions (beta, on by default since 1.36) can also show device health in each container's status as `allocatedResourcesStatus`, provided the plugin reports it. [46337617861403 How To Configure NVIDIA Device Plugin to Ignore Specific XID Errors +2](https://support.crusoecloud.com/hc/en-us/articles/46337617861403-How-To-Configure-NVIDIA-Device-Plugin-to-Ignore-Specific-XID-Errors)

#### Misconception repair

**"A live process with an open port is a healthy model server."**

Case 1 disproves it: a frozen process kept its port open. Case 2 goes further: even an HTTP 200 can come from a thread that never touches the engine. Health means **the server can still turn a request into tokens**.

**"A pod's memory limit also caps GPU memory."**

| Setting | What it controls | What it does not control |
| --- | --- | --- |
| `limits.memory: 32Gi` | Host RAM, through cgroup `memory.max` | GPU memory |
| `limits.nvidia.com/gpu: 1` | How many GPU devices (or advertised slices) the pod gets | How many bytes it may use |
| Server's memory settings | How much GPU memory the server plans to use | Other processes' usage |

Raising `limits.memory` will not fix "CUDA out of memory". For the case above, reduce the KV cache: $24 - 15 - 1.5 - 2 = 5.5$ GiB is the most that fits at peak, so 5 GiB leaves 0.5 GiB of headroom. The trade-off is less cache for concurrent requests.

Linux has a separate device-memory cgroup controller (`dmem`) for supporting drivers, but the pod's `memory` limit does not set it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "`/health` returns 200 and the port is open, so the timeouts must be a network problem." Explain what each observation proves, and name one measurement that would test for a hang.

> [!check]- Answer & Why  
> The open port shows that the kernel holds a listening socket. The 200 shows that whatever code serves `/health` can run. Neither has to pass through the engine loop or GPU, unless that endpoint was written to do so.
>
> Test for progress: compare pending requests with the increase in generated tokens (or engine steps) over a time window. Pending work with no progress indicates a hang. Progress with a growing queue points to overload instead. A network problem remains possible, but these two observations do not establish it.

> [!question] 2. A shared GPU  
> A chat pod steadily uses 17 GiB of a 24 GiB GPU. You add an embedding pod (a server that turns text into lists of numbers) on the same GPU using time-slicing. It usually uses 4 GiB and peaks at 9 GiB. The *chat* pod now logs occasional GPU OOM errors, although its own settings did not change.
>
> Give the cause, signal, blast radius, and a fix.

> [!check]- Answer & Why  
> **Cause:** time-slicing shares compute time but does not isolate memory. At the peak, $17 + 9 = 26$ GiB is wanted from a 24 GiB device. The pod that asks when too little is free gets the error, even if the other pod caused the shortage.
>
> **Signal:** "CUDA out of memory" in logs, together with near-full device memory. Short peaks can fall between metric scrapes.
>
> **Blast radius:** every pod sharing the GPU is exposed.
>
> **Fix:** give them separate GPUs, or reduce their memory needs until the combined peak fits with headroom. Partitioning can isolate them on supporting hardware, but it cannot make 26 GiB of demand fit in 24 GiB. Changing pod `memory` limits does not help.

> [!question] 3. Transfer: the restart storm  
> An image-generation service handles one image at a time. Each takes 60 s, built in many short steps. Its liveness probe requests a real test image with `timeoutSeconds: 70`, `periodSeconds: 30`, and `failureThreshold: 3`. During a traffic spike, replicas restart one after another.
>
> Explain the chain of events and redesign the check.

> [!check]- Answer & Why  
> **Chain:** the test image waits behind user jobs, so waiting plus generation exceeds 70 s although the server is healthy. After three failures, liveness restarts it. Current work is lost, capacity disappears for a cold start, and the other replicas receive more traffic. Their queues grow and they fail the same probe.
>
> **Redesign:** when busy, check that a generation step completed recently. Set the window longer than the slowest legitimate step, including any long pause at the start or end of an image. When idle, run a very small test generation.
>
> A longer timeout alone is weak because queue time has no fixed ceiling unless admission limits bound it. Overload calls for admission limits or more capacity, not a restart.

### Retention Anchors

**Core primitives**

- **Two memories:** host RAM is capped by the cgroup; GPU memory is managed by the driver.
- **Crashed** means exited. **Hung** means present without progress.
- **Xid** is a numbered driver message that needs interpretation.
- **Inference check** means observed progress when busy and a tiny generation when idle.

**Causal edges**

- GPU allocation fails → program receives an error → its handling sets the blast radius.
- Device marked unhealthy → allocatable falls → existing pod is *not* automatically moved.
- Readiness fails → traffic removed. Liveness fails → container restarted → cold start.
- Probe judges latency under load → healthy servers restarted → remaining load rises.

**Boundary conditions**

- A passing check covers only what it exercised, at that moment. A one-token test can pass while long prompts still run out of memory.
- A restart can clear broken process state. It cannot fix a configuration that does not fit or faulty hardware.
- A progress threshold must exceed the longest legitimate pause, or slow work looks like a hang.
- A health check should test its own replica. If all replicas' checks depend on one shared external service, its failure can mark all of them unready together.
