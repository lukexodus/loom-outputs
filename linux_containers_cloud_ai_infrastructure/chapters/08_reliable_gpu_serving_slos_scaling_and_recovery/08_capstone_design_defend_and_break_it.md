## Capstone: Design, Defend, and Break It

### Advance Organizer

**Goal.** Starting from a blank page, you will produce an architecture, a capacity estimate, infrastructure code, Kubernetes manifests, objectives, alerts and a recovery plan. Then you will break the system on purpose to find out whether they work.

**When to use this.** Use it before a service takes real users, and again after any major change to its model, traffic or infrastructure.

**Refreshers**

- **Node pools:** a node pool is a group of identically configured machines in a cluster, sized by code.
- **Incidents:** reduce user harm first, diagnose second, then write a blameless review.
- **Warm capacity:** a new GPU replica (one copy of the server) takes minutes to start, so spares must already be running.
- **Recovery:** health checks, draining (letting running requests finish), bounded retries and load shedding (refusing excess work) limit the damage of faults.
- **Model releases:** send a new versioned model a small share of traffic first, and keep a way back.

**Two new ideas**

- **Requirement-to-design traceability** links each requirement to what satisfies it and what proves it.
- A **fault-injection game day** is a planned session in which you cause failures under load and compare the results with your written predictions.

> [!question] Entry Prediction  
> Four model replicas are Running. Test requests return text and the dashboard is green. The liveness probe calls `/health` on each web server.
>
> In one replica, the part that generates tokens freezes, but its web server still answers `/health` with "200 OK". What will Kubernetes do, and what will users see?

> [!check]- Answer & Why  
> **Kubernetes does nothing.** It only knows what the probe asks, and the probe asks whether the web process answers. It does not ask whether the replica can produce tokens.
>
> The replica stays Ready and keeps receiving about a quarter of requests, which hang. Having three healthy neighbors does not help while traffic still goes to the broken one.
>
> This refutes the idea that **a design is complete once the happy path works**. The happy path is the case where nothing goes wrong, so it cannot show how the system behaves when something does.

---

### Conceptual Why + Worked Example

**The service:** an internal support assistant that runs an 8-billion-parameter model.

#### Step 1: Write requirements you can test

*Why first:* every later choice needs a reason, and "it should be reliable" cannot pass or fail.

| ID | Requirement |
| --- | --- |
| R1 | Serve a peak of 5 requests/s, each about 1,500 prompt tokens and 300 output tokens |
| R2 | 99% of requests complete successfully over 30 days |
| R3 | 95% of requests receive their first token within 2 s, over 30 days |
| R4 | 95th-percentile time per output token is at most 50 ms |
| R5 | Losing any **one GPU node** at peak leaves enough capacity for R1, R3 and R4 |
| R6 | A model release can be reversed within minutes without breaking R2 |
| R7 | The server process holds no Linux privileges it does not need |

**Not promised:** surviving the loss of a whole zone or region. Writing this down prevents a false assumption later.

#### Step 2: Estimate capacity

**Memory per GPU** (24 GB card, 1 GB = $10^9$ bytes):

- Weights: $8\times10^9$ parameters × 2 bytes = 16 GB.
- Runtime and temporary working space: reserve 3 GB (assumed).
- Left for the KV cache (stored attention data for each token): $24-16-3=5$ GB.
- This model needs about 131 KB of cache per token, so 5 GB holds about 38,000 tokens.
- A full request holds $1{,}500+300=1{,}800$ tokens, so **at most 21 run at once**.

**Speed per replica.** Memory tells you what *fits*, not what is *fast enough*. Assume a load test found that one replica meets R3 and R4 up to **2 requests/s**, with 0.8 s to first token and 30 ms per later token.

**Requests in flight.** Each request lasts about $W = 0.8 + 300\times0.03 = 9.8$ s. Little's law (in flight = arrival rate × time in system) gives:

$$
L=\lambda W = 5 \times 9.8 = 49
$$

**Replicas.** Peak needs $\lceil 5/2\rceil = 3$ (the brackets mean round up). Add one spare for R5, giving **4**. After one is lost, each survivor holds $49/3\approx16$ requests, below the limit of 21.

**Why not add the spare only when needed?** Assume a new node takes 4 minutes, the image 2 and the weights 3. That is 9 minutes of too little capacity, so the spare must be warm.

**Cost.** At an assumed $1.20 per GPU-hour, four replicas cost $4\times1.20\times730=$ $3,504 per month. A quarter of that buys R5.

#### Step 3: Draw the architecture

```mermaid
flowchart LR
    U["Client"] -->|HTTPS| G["Gateway: TLS, admission limit, one retry"]
    subgraph ZA["Zone A"]
        P1["Replica 1 on GPU node"]
        P2["Replica 2 on GPU node"]
    end
    subgraph ZB["Zone B"]
        P3["Replica 3 on GPU node"]
        P4["Replica 4 on GPU node"]
    end
    G --> P1
    G --> P2
    G --> P3
    G --> P4
    G -.->|5 percent during a release| C["Canary replica on 5th node"]
    V[("Shared read-only model volume")] --> ZA
    V --> ZB
    M["Prometheus"] -.->|scrapes| G
    M -.->|scrapes| ZA
    M -.->|scrapes| ZB
```

The **gateway** is the single front door. Its policy is written here in words because the syntax differs between products:

- It balances **per request**, favoring less-loaded replicas.
- It admits at most 63 requests at once ($3\times21$, what survives one loss) and answers the rest with "429 Too Many Requests".
- It retries **once**, on another replica, only if no token arrives within 5 s. It never retries after output has started, because the user would see duplicated text. Retries are capped at 10% of traffic.
- It caps output at 600 tokens.

#### Step 4a: Infrastructure code (AWS example)

```hcl
# modules/gpu-pool/main.tf  (variable declarations omitted)
resource "aws_eks_node_group" "gpu" {
  cluster_name    = var.cluster_name
  node_group_name = "gpu-${var.env}"
  node_role_arn   = var.node_role_arn
  subnet_ids      = var.subnet_ids      # subnets in two zones
  instance_types  = [var.instance_type] # 1 GPU (24 GB), 32 GiB RAM
  ami_type        = "AL2023_x86_64_NVIDIA"
  labels          = { pool = "gpu" }

  scaling_config {
    min_size     = var.min_nodes
    desired_size = var.min_nodes
    max_size     = var.max_nodes
  }

  taint {
    key    = "nvidia.com/gpu"   # keeps non-GPU work off costly nodes
    value  = "present"
    effect = "NO_SCHEDULE"
  }

  lifecycle {
    ignore_changes = [scaling_config[0].desired_size] # autoscaler owns this
  }
}

# prod/main.tf  (prod and staging use separate remote state)
module "serving_pool" {
  source        = "../modules/gpu-pool"
  env           = "prod"
  cluster_name  = var.cluster_name
  node_role_arn = var.node_role_arn
  subnet_ids    = var.subnet_ids
  instance_type = "g5.2xlarge"
  min_nodes     = 4   # R1 + R5
  max_nodes     = 5   # R6: room for a canary or a rollout
}
```

The cluster also needs a node autoscaler (to add the fifth node) and the NVIDIA device plugin (to advertise GPUs to Kubernetes).

#### Step 4b: Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: support-llm}
spec:
  replicas: 4                          # R1, R5
  strategy:
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}  # never dip below 4
  selector: {matchLabels: {app: support-llm}}
  template:
    metadata: {labels: {app: support-llm}}
    spec:
      nodeSelector: {pool: gpu}
      tolerations:
        - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      affinity:
        podAntiAffinity:               # R5: never two replicas on one node
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector: {matchLabels: {app: support-llm}}
              topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:       # prefer an even split across zones
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: {matchLabels: {app: support-llm}}
      terminationGracePeriodSeconds: 120
      containers:
        - name: server
          image: vllm/vllm-openai@sha256:<digest-you-tested>
          args:
            - --model=/models/support-8b/v3   # versioned artifact (R6)
            - --served-model-name=support-8b
            - --max-num-seqs=21               # memory limit from Step 2
            - --max-model-len=4096
            - --gpu-memory-utilization=0.9
            - --shutdown-timeout=90           # added by game day test C
          ports: [{containerPort: 8000}]
          securityContext:                    # R7
            allowPrivilegeEscalation: false
            capabilities: {drop: ["ALL"]}
          resources:
            requests: {cpu: "4", memory: 24Gi, nvidia.com/gpu: 1}
            limits: {memory: 28Gi, nvidia.com/gpu: 1}
          volumeMounts: [{name: models, mountPath: /models, readOnly: true}]
          lifecycle:
            preStop: {exec: {command: ["sleep", "5"]}}  # let routing update
          startupProbe:                # allows 10 minutes to load
            httpGet: {path: /health, port: 8000}
            periodSeconds: 10
            failureThreshold: 60
          readinessProbe:
            httpGet: {path: /health, port: 8000}
            periodSeconds: 5
          livenessProbe:               # added by test B: must make a token
            exec:
              command:
                - python3
                - -c
                - |
                  import urllib.request as u
                  req = u.Request("http://127.0.0.1:8000/v1/completions",
                      data=b'{"model":"support-8b","prompt":"ok","max_tokens":1}',
                      headers={"Content-Type": "application/json"})
                  u.urlopen(req, timeout=25).read()
            periodSeconds: 10
            timeoutSeconds: 30
            failureThreshold: 3
            terminationGracePeriodSeconds: 15  # don't drain a hung server
      volumes:
        - name: models
          persistentVolumeClaim: {claimName: models-ro} # mountable in both zones
---
apiVersion: v1
kind: Service
metadata: {name: support-llm}
spec:
  selector: {app: support-llm}
  ports: [{port: 8000}]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: support-llm}
spec:
  minAvailable: 3          # limits planned drains, not crashes
  selector: {matchLabels: {app: support-llm}}
```

After startup, check the server log for how much KV cache it actually allocated, and compare that with your 38,000-token estimate.

#### Step 5: Objectives and alerts

R2 allows 1% bad requests. At an assumed average of 2 requests/s, 30 days brings 5,184,000 requests, so the **error budget** is about 51,800 failures.

Page on what users feel. Open a ticket for causes and for lost safety margin. The `gateway_*` names below stand for whatever your gateway exports. The `vllm:` names are the server's own, including running requests, KV cache usage as a fraction from 0 to 1, and time-to-first-token histograms. [docs.vllm.ai](https://docs.vllm.ai/en/latest/design/v1/metrics/)

```yaml
groups:
  - name: support-llm
    rules:
      - alert: SuccessFastBurn        # R2: 14.4x burn over 1h AND 5m
        expr: |
          sum(rate(gateway_requests_total{outcome!="ok"}[1h]))
            / sum(rate(gateway_requests_total[1h])) > 14.4 * 0.01
          and
          sum(rate(gateway_requests_total{outcome!="ok"}[5m]))
            / sum(rate(gateway_requests_total[5m])) > 14.4 * 0.01
        labels: {severity: page}
      - alert: FirstTokenBurn         # R3: 6x burn over 6h AND 30m
        expr: |
          1 - sum(rate(gateway_ttft_seconds_bucket{le=~"2|2.0"}[6h]))
            / sum(rate(gateway_ttft_seconds_count[6h])) > 6 * 0.05
          and
          1 - sum(rate(gateway_ttft_seconds_bucket{le=~"2|2.0"}[30m]))
            / sum(rate(gateway_ttft_seconds_count[30m])) > 6 * 0.05
        labels: {severity: page}
      - alert: SlowTokens             # R4
        expr: |
          histogram_quantile(0.95, sum by (le) (rate(
            vllm:request_time_per_output_token_seconds_bucket[5m]))) > 0.05
        for: 10m
        labels: {severity: ticket}
      - alert: SpareLost              # R5: users may not notice yet
        expr: kube_deployment_status_replicas_available{deployment="support-llm"} < 4
        for: 10m
        labels: {severity: ticket}
      - alert: GpuFault               # likely cause, from GPU device metrics
        expr: DCGM_FI_DEV_XID_ERRORS > 0
        labels: {severity: ticket}
```

`SpareLost` matters because a system can meet every user-facing objective while being one failure away from an outage.

#### Step 6: Trace every requirement

Follow R5 alone first. "Survive one node loss" leads to *four replicas on separate nodes*, written as *`replicas: 4` plus anti-affinity*, watched by *`SpareLost`*, and proved by *stopping a node under load*.

```mermaid
flowchart LR
    R["Requirement"] --> D["Design decision"]
    D --> A["Code or manifest"]
    A --> S["Signal and alert"]
    S --> T["Test that proves it"]
    T -->|test fails| D
```

That chain, repeated for every requirement, is **requirement-to-design traceability**:

| Req | Decision | Artifact | Signal | Proof |
| --- | --- | --- | --- | --- |
| R1 | 3 replicas carry peak | `replicas`, `min_nodes` | Request rate, queue depth | Load test at 5/s |
| R2 | Health checks, retry, drain | Probes, gateway policy | `SuccessFastBurn` | Tests A, B, C |
| R3 | Admission limit | Gateway, `--max-num-seqs` | `FirstTokenBurn` | Load test, test A |
| R4 | Keep load below 2/s per replica | Replica count | `SlowTokens` | Load test on real GPU |
| R5 | One warm spare | Anti-affinity, `replicas: 4` | `SpareLost` | Test A |
| R6 | Canary, versioned path | `/v3`, gateway weight | Errors and TTFT by version | Release and rollback drill |
| R7 | Drop privileges | `securityContext` | Admission policy check | Inspect the running process |

Read it **both ways**. A blank cell is an unproven requirement. A component that serves no row is either waste or evidence of a requirement you forgot to write.

**Defending the design** means answering challenges by pointing at a row:

- "Why not three replicas?" R5: after one loss, two serve 4/s, below the 5/s peak.
- "Why not add a second region?" No requirement asks for it.
- "Does this survive a zone outage?" No. Two replicas remain, so the gateway sheds load, and Step 1 says so.

#### Step 7: Recovery plan

| Signal | Mitigate first | Then diagnose |
| --- | --- | --- |
| Errors rise after a release | Set the canary weight to 0, or undo the rollout | Compare versions |
| One replica hangs | Delete that pod | Previous logs, GPU metrics |
| Node or GPU fault | Cordon the node, delete its pod, confirm a replacement starts | Events, Xid code |
| Queue keeps growing | Confirm shedding works; lower the output cap | Traffic change or lost capacity |

**Release plan for R6:** run one canary replica of `/v4` on the fifth node at 5% of traffic for 30 minutes. Rollback means setting its weight to 0, because v3 is still running. To promote, remove the canary and then roll the main Deployment to v4, using the freed node.

#### Step 8: Run the game day

You can rehearse routing, probes and shutdown on a laptop with no GPU. This script is both a fake model server and a load generator.

```python
# rehearse.py
import json, os, random, signal, sys, threading, time, urllib.request
from concurrent.futures import ThreadPoolExecutor
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

slots = threading.BoundedSemaphore(21)   # extra requests wait in a queue
wedged = threading.Event()

def stall_if_wedged():
    while wedged.is_set():
        time.sleep(1)

class Server(BaseHTTPRequestHandler):
    def ok(self):
        self.send_response(200)
        self.end_headers()

    def do_GET(self):                    # shallow: "is the web server up?"
        self.ok()

    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        if self.path == "/wedge":        # the injected fault
            wedged.set()
            return self.ok()
        tokens = json.loads(body)["max_tokens"]
        with slots:
            stall_if_wedged()
            time.sleep(0.8)              # pretend prefill
            self.ok()
            for _ in range(tokens):      # pretend decode
                stall_if_wedged()
                self.wfile.write(b"tok\n")
                time.sleep(0.03)
            self.wfile.write(b"[DONE]\n")

def one_request(url):
    start, ttft = time.time(), None
    for attempt in range(2):             # first try plus ONE retry
        try:
            with urllib.request.urlopen(url, b'{"max_tokens": 300}', timeout=5) as r:
                for line in r:
                    if ttft is None:
                        ttft = time.time() - start
                    if line == b"[DONE]\n":
                        return True, ttft
        except OSError:
            pass
        if ttft is not None:             # output started: do not retry
            break
        time.sleep(random.random())      # jitter
    return False, ttft

def load(url, rps=5, seconds=300):
    with ThreadPoolExecutor(200) as pool:
        jobs = []
        for _ in range(rps * seconds):
            jobs.append(pool.submit(one_request, url))
            time.sleep(1 / rps)
    results = [j.result() for j in jobs]
    good = sorted(t for ok, t in results if ok)
    print(f"sent={len(results)} failed={len(results) - len(good)}")
    print(f"p95 first token={good[int(0.95 * len(good))]:.2f}s")

if sys.argv[1] == "serve":
    drain = float(os.getenv("DRAIN", "0"))   # 0 = drop work on SIGTERM
    signal.signal(signal.SIGTERM,
                  lambda *_: threading.Timer(drain, os._exit, [0]).start())
    ThreadingHTTPServer(("0.0.0.0", 8000), Server).serve_forever()
else:
    load(sys.argv[2])
```

**Set up** using `kind`, a tool that runs a throwaway Kubernetes cluster with each "node" as a container.

```dockerfile
# Dockerfile  (pin the base by digest after your first pull)
FROM python:3.12-slim
COPY rehearse.py /app/rehearse.py
USER 10001
ENTRYPOINT ["python3", "/app/rehearse.py", "serve"]
```

```yaml
# kind.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - {role: control-plane}
  - {role: worker, labels: {pool: gpu, topology.kubernetes.io/zone: a}}
  - {role: worker, labels: {pool: gpu, topology.kubernetes.io/zone: a}}
  - {role: worker, labels: {pool: gpu, topology.kubernetes.io/zone: b}}
  - {role: worker, labels: {pool: gpu, topology.kubernetes.io/zone: b}}
  - {role: worker, labels: {pool: gpu, topology.kubernetes.io/zone: a}}
```

Copy the manifest to `rehearsal.yaml` and make these edits:

- Set the image to `rehearse:v1`.
- Remove `args`, `volumeMounts` and `volumes`.
- Replace `resources` with `requests: {cpu: 50m, memory: 64Mi}`.
- Add `env: [{name: DRAIN, value: "0"}]`.
- Replace the liveness probe with `httpGet: {path: /health, port: 8000}`. This recreates the **first draft** of the design.

```bash
docker build -t rehearse:v1 .
kind create cluster --config kind.yaml
kind load docker-image rehearse:v1
kubectl apply -f rehearsal.yaml
kubectl rollout status deployment/support-llm
# Run the load test (repeat for each experiment after deleting the old pod)
kubectl run load --image=rehearse:v1 --restart=Never --command -- \
  python3 /app/rehearse.py load http://support-llm:8000/v1/completions
kubectl logs -f load      # prints its summary after about 5 minutes
```

First run it with **no fault** to record the **steady state**, meaning normal behavior: expect no failures and a first token near 0.8 s.

**Game day rules:** write the prediction before injecting. Set an **abort condition**, the point at which you stop and restore. Here: more than 10% of requests failing for 2 minutes.

**Inject one fault per run**, about 60 s in:

| Test | Command | Prediction |
| --- | --- | --- |
| A: node loss | `docker stop <a node running one replica, not the load pod or DNS>` (find it with `kubectl get pods -A -o wide`) | Fewer than 40 failures; traffic avoids the node within 60 s |
| B: hung server | `kubectl exec <pod> -- python3 -c "import urllib.request as u; u.urlopen('http://127.0.0.1:8000/wedge', b'', 5)"` | Restarted within 2 minutes |
| C: rollout | `kubectl rollout restart deployment/support-llm` | Zero failures |

Restart the stopped node with `docker start` before the next test.

**Expected results.** These are estimates worked out from the mechanisms, not measurements. Your numbers will differ.

- **A passes.** Kubernetes needs about 50 s to mark a silent node unready. Retries rescue most requests. Roughly 25–30 fail: those already streaming from the dead replica, plus a few that hit it twice.
- **B fails.** The replica is *never* restarted. About 75 requests fail and about 300 are slow during the rest of the run.
- **C fails.** Roughly 20–25 streams are cut, because each old replica exits while still sending output.

**Fix and repeat.**

- For B, restore the token-making liveness probe. Restart should then occur after about 90–100 s, with about 30 retried requests still failing. The wedge clears on restart. Slow requests briefly push the 5-minute p95 above 2 s, but they use a tiny part of the 30-day budget.
- For C, set `DRAIN` to `20`, longer than a fake request. In the real server, the default on SIGTERM is to abort running requests immediately, while `--shutdown-timeout` keeps serving them for up to the set number of seconds. [llm-d](https://llm-d.ai/docs/1.0/operations/lifecycle/graceful-shutdown)

Finish with a blameless review: each failed prediction gets a fix, an owner and a re-test.

---

### Faded Example

A **code-completion service** has these facts:

- Model: 13 billion parameters at 8-bit precision (1 byte each).
- GPU: 24 GB, with 3 GB reserved for runtime.
- KV cache: 200 KB per token.
- Request: 2,000 prompt tokens and 100 output tokens.
- Load test: meets latency targets up to 4 requests/s per replica; 0.2 s to first token, then 18 ms per token.
- Peak: 12 requests/s. It must survive one node loss.
- Rollback must take under 5 minutes; a cold start takes 8.

> [!question] Fill the blanks
>
> 1. Weights = ____ GB, KV space = ____ GB, maximum concurrent requests = ____.
> 2. Time per request = ____ s, in flight per replica at 4/s = ____. Which limit binds first: memory or speed?
> 3. Replicas = ____.
> 4. Rollback decision, and why: ____.
> 5. Test A prediction: ____. Abort condition: ____.

> [!check]- Answer & Why
>
> 1. Weights are 13 GB and KV space is $24-13-3=8$ GB. That holds 40,000 tokens; at 2,100 per request, **19** fit. Round down, because a partial request cannot run.
> 2. $W = 0.2 + 100\times0.018 = 2.0$ s, so $4\times2=8$ are in flight. **Speed binds first**, since latency targets fail long before 19 requests are running. Set the admission limit from the load test, not from memory.
> 3. $\lceil12/4\rceil+1 = $ **4**. After a loss, three carry exactly 12/s with no burst margin. State that risk, or buy a fifth.
> 4. **Keep the old version running** during the release and shift traffic back by weight. Restarting old replicas would take at least 8 minutes, which misses the 5-minute requirement. This needs spare GPU capacity.
> 5. A sound prediction has numbers, for example: "Traffic avoids the node within 60 s; failures stay under 1% of the test; p95 first-token target still holds." A sound abort condition also has numbers and a duration, such as "over 10% failing for 2 minutes: restore the node." "It should recover" cannot be falsified.

---

### Boundary Conditions & Failure Modes

| Where the method breaks | What to do |
| --- | --- |
| Little's law uses steady-state averages; bursts and very long prompts exceed them | Load test with a realistic mix of lengths and arrival patterns |
| The laptop rehearsal says nothing about GPU memory, device faults, real speed or cold-start time | Repeat on real GPUs in staging |
| A spare covers independent failures, not a bad model, bad config or zone outage that hits many replicas | Use canaries and rollback; add zone capacity if required |
| A token-making liveness probe can time out on a busy but healthy server and cause a restart cascade | Keep admission limits, generous timeouts and test at saturation |
| Retries add load when the system is already full | Cap the retry share |
| Fluent but wrong answers count as "success" | Add quality checks to the canary |
| The matrix covers only requirements someone wrote | Have another person challenge the list |

**A second misconception: "We passed the game day, so that failure is handled."** A pass applies to the load, configuration and version you tested. Longer outputs can outlast a drain window, and a larger model can push startup past its probe limit. Re-run the tests after changes.

**Safety limit:** do not inject faults in production without an agreed scope, a way to undo the fault, someone watching and enough error budget left.

---

### Exit Check (Unassisted Problem & Transfer)

Work from a blank page before opening either key.

> [!question] Unassisted Problem  
> Design a **translation service**:
>
> - Model: 7 billion parameters, 16-bit (2 bytes).
> - GPU: 48 GB, with 4 GB reserved. KV cache: 100 KB per token.
> - Request: 1,000 prompt and 500 output tokens.
> - Load test: up to 1.5 requests/s per replica; 1 s to first token, then 40 ms per token.
> - Peak: 9 requests/s. Survive one node loss.
> - 99.5% success; p95 first token within 3 s.
>
> Produce: (a) the capacity estimate and replica count; (b) an architecture sketch, the key infrastructure and manifest settings, and an admission limit; (c) the success alert threshold at 14.4× burn; (d) a traceability row for node loss; (e) a game day test for rollouts.

> [!check]- Answer & Why  
> **(a)** Weights are 14 GB and KV space is $48-14-4=30$ GB, or 300,000 tokens. At 1,500 each, 200 requests fit. But $W=1+500\times0.04=21$ s, so at 1.5/s only about 32 are in flight. Speed binds. Replicas: $\lceil9/1.5\rceil+1=$ **7**.
>
> **(b)** Client → gateway → 7 replicas on separate GPU nodes spread across zones, with a shared versioned model volume and Prometheus scraping. Set node minimum 7 and maximum 8, `replicas: 7`, required anti-affinity, `maxUnavailable: 0`, and probes that include real token generation.
>
> Set the per-replica limit near **32**, *not 200*. The fleet-wide limit is about $6\times32=192$, matching what survives a loss. A limit based on memory would let queues grow until latency targets fail.
>
> Requests last 21 s, so the drain window must exceed that with margin. For example, use a 60 s shutdown timeout inside a 90 s grace period. A gateway first-token timeout of about 5 s allows one retry, though a retried request will miss the 3 s target.
>
> **(c)** $14.4\times0.5\%=$ **7.2%** failing, over both a long and a short window.
>
> **(d)** Survive one node loss → one warm spare → `replicas: 7` plus anti-affinity → alert when available replicas stay below 7 → stop one node during peak load.
>
> **(e)** Hypothesis: "A rollout at 9/s causes zero failed requests and keeps p95 first token within 3 s." Inject a rollout restart under load. Abort on a stated failure ratio and duration, then undo the rollout. Include the longest allowed outputs, because short ones can hide a drain fault.

> [!question] Transfer: no GPU, but data  
> An order service runs three API replicas in front of one managed database. The team's game day killed API pods and nodes, and every test passed. The requirements say "99.9% availability" and "no confirmed order is ever lost." They declare the design complete. Find the gap, then design one test with a hypothesis, injection and abort condition.

> [!check]- Answer & Why  
> **The gap:** "no confirmed order is lost" has no proof. Every test hit the stateless API, which holds no orders, so the database path is untested. A traceability matrix would show the empty proof cell. It would also prompt the questions of how the database is replicated and how it is restored.
>
> **One good test, in staging:** hypothesis: "If the database primary fails over under load, every order the client saw confirmed still exists afterward, retried orders appear once, and writes resume within a stated time." Record each confirmed order ID at the load generator, trigger a managed failover, then compare those IDs with the database. Abort and restore if writes stay unavailable past an agreed limit.
>
> "Appear once" requires **idempotency**: a retry carries the same order key, so it cannot create a second order. Also test a restore from backup, since replication copies an accidental deletion to every replica.

---

### Retention Anchors

**Decision triggers**

- When you write a requirement, immediately ask what signal shows it and what test could disprove it.
- When you add a component, name the requirement it serves.
- When you add a health check, ask what kind of failure would still pass it.
- When you change the model, output length or shutdown settings, re-run the game day.

**Invariants**

- Memory sets what can fit; load testing sets what is fast enough; use the stricter limit.
- Replicas = enough for peak, plus the failures you promised to survive.
- A game day test needs a steady state, a prediction with numbers, one fault and an abort condition.

**Common error traps**

- Treating Running pods or a green demo as proof of completion.
- Probing the web process when users need tokens.
- Assuming the server drains on SIGTERM.
- Counting a spare that could not start in time or has nowhere to run.
- Claiming protection against failures you never listed or tested.
