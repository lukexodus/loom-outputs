## Observing a Cluster

### Advance Organizer

**Where you are.** You can write PromQL (Prometheus's query language) over counters and gauges. This unit answers the earlier question of where the numbers come from.

**Three refreshers:**

- **Rates and aggregation:** `rate()` turns an ever-growing counter into a per-second speed, and `sum by (label)` adds series that share a label.
- **Requests and limits:** a request reserves room for scheduling, while a limit is a ceiling that the kernel enforces on the running container.
- **Services and cluster DNS:** a Service gives a changing set of pods one stable name and virtual IP, and each new connection goes to one of them.

**The problem.** A `checkout` service is sometimes slow and sometimes restarts. `kubectl` mostly shows you the present. You need history, and you need to know which program can report each fact.

**Assumed lab:** Linux nodes with cgroup v2, Prometheus running inside the cluster, a scrape every 15 seconds, and two helper programs (introduced below) installed in a `monitoring` namespace.

> [!question] Entry Prediction  
> You install a fresh Prometheus that is configured to scrape only itself. You then deploy `checkout` with a memory limit, and ten minutes later its container is OOM killed.
>
> 1. What can Prometheus tell you about `checkout`?
> 2. Suppose Prometheus had been scraping `checkout`'s own metrics page. Could `checkout` have reported its own OOM kill?

> [!check]- Answer & Why
>
> 1. **Nothing.** Prometheus collects only from addresses it has been told about or told how to find. Running in the same cluster is not enough.
> 2. **No.** An OOM kill delivers SIGKILL, which a process cannot catch. It gets no chance to update a counter or answer one last scrape. The evidence has to come from an observer **outside** the dead process.

### Concrete-to-Abstract Model

#### Start with a kernel file

`checkout` has a CPU limit of `500m` (half a core), so its cgroup has `cpu.max` set to `50000 100000`: 50 ms of CPU time in every 100 ms period. The kernel keeps score in `cpu.stat`:

```text
usage_usec      42000000
nr_periods      1200
nr_throttled    300
throttled_usec  14000000
```

In 300 of 1200 periods, the container used up its quota and was paused: $300/1200 = 25\%$.

Prometheus cannot read this file. It only fetches text pages over HTTP. Something must read the file and publish it as a page.

That something is an **exporter**: a program that reads state from somewhere and serves it as metrics. For containers, the exporter is **cAdvisor** ("Container Advisor"), which is built into the kubelet. The kubelet serves these container metrics at the path `/metrics/cadvisor`. [raw.githubusercontent.com](https://raw.githubusercontent.com/prometheus/prometheus/main/documentation/examples/prometheus-kubernetes.yml)

You can look at the raw page yourself, without Prometheus:

```bash
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/metrics/cadvisor" \
| grep '^container_cpu_cfs' | grep 'pod="checkout'
```

Trimmed output:

```text
container_cpu_cfs_periods_total{namespace="shop",pod="checkout-x1",container="app"} 1200
container_cpu_cfs_throttled_periods_total{namespace="shop",pod="checkout-x1",container="app"} 300
```

(`cfs` comes from the name of the kernel feature that enforces CPU quotas.)

| Kernel file and field | cAdvisor metric | Type |
| --- | --- | --- |
| `cpu.stat` `usage_usec` | `container_cpu_usage_seconds_total` | counter |
| `cpu.stat` `nr_periods` | `container_cpu_cfs_periods_total` | counter |
| `cpu.stat` `nr_throttled` | `container_cpu_cfs_throttled_periods_total` | counter |
| `memory.current`, minus easily reclaimed page cache | `container_memory_working_set_bytes` | gauge |

The **working set** is the memory the container cannot easily give back. It is the better number to compare with a limit.

#### Four questions, four sources

| Question | Source | Reads from | How many |
| --- | --- | --- | --- |
| What is my code doing? | The app's own `/metrics` page | Its own variables | One per app pod |
| What is each **container** consuming? | cAdvisor in the kubelet | cgroup files | One per node |
| How is the **machine** doing? | `node_exporter` | `/proc` and `/sys` | One per node |
| What does Kubernetes record about **objects**? | `kube-state-metrics` | API server | Usually one per cluster |

`node_exporter` normally runs as a **DaemonSet**, a controller that keeps one copy of a pod on every node.

The last row is different in kind. **Object-state metrics** describe Kubernetes records: restart counts, configured limits, the reason a container last stopped. They do not measure CPU or memory use.

```mermaid
flowchart LR
  CG["cgroup files"] --> CA["cAdvisor in kubelet"]
  PS["/proc and /sys"] --> NE["node_exporter"]
  API["API server objects"] --> KSM["kube-state-metrics"]
  CODE["application code"] --> APP["app /metrics page"]
  P["Prometheus"] -->|scrapes| CA
  P -->|scrapes| NE
  P -->|scrapes| KSM
  P -->|scrapes| APP
  P -.->|asks what exists now| API
```

#### Finding the pages: service discovery

A **target** is one address that Prometheus scrapes. You could type targets by hand, but pod IPs change whenever pods are replaced.

A Service name does not solve this for per-node exporters. Imagine three `node_exporter` pods behind one Service:

| Scrape | Connection lands on | What Prometheus records |
| --- | --- | --- |
| 1 | node A | A's numbers, under the Service's address |
| 2 | node C | C's numbers, **in the same series** |
| 3 | node C | B is still unseen |

Different machines get mixed into one series, so its rates are meaningless.

**Service discovery** fixes this. Prometheus asks the API server which nodes or pods exist, keeps watching for changes, and creates one target for each. **Relabeling** rules then decide which targets to keep and which labels to attach.

```yaml
scrape_configs:
  # Containers: one target per node
  - job_name: kubelet-cadvisor
    kubernetes_sd_configs: [{role: node}]
    scheme: https
    metrics_path: /metrics/cadvisor
    authorization:
      credentials_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt

  # Apps and node_exporter: every pod labelled scrape: "true"
  - job_name: labelled-pods
    kubernetes_sd_configs: [{role: pod}]
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_scrape]
        regex: "true"
        action: keep          # drop every pod that does not match
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod

  # Object state: one replica holds the whole view, so a DNS name works
  - job_name: kube-state-metrics
    static_configs:
      - targets: ["kube-state-metrics.monitoring.svc:8080"]
```

Labels starting with `__meta_` are temporary facts supplied by discovery. Each scraped pod should declare its metrics port in `containerPort`.

Prometheus's ServiceAccount needs RBAC permission to `get`, `list`, and `watch` nodes and pods, and to `get` `nodes/metrics`. If a lab kubelet uses a self-signed certificate, the TLS check above will fail until you trust the correct certificate authority.

**Invariant:** a metric answers only what its source can see, and it exists only if Prometheus has a target for that source.

### Worked → Faded Practice + Misconception Repair

#### Worked example: diagnose `checkout`

**Step 1: Are the sources being read?** Prometheus creates a metric called `up` for every target: `1` if the last scrape succeeded, `0` if it failed.

```promql
up
```

All expected targets show `1`. *Why first:* a missing source can make a broken system look quiet.

**Step 2: Is it throttled?** Divide throttled periods per second by all periods per second.

```promql
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_throttled_periods_total{namespace="shop", container!=""}[5m]))
/
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_periods_total{namespace="shop", container!=""}[5m]))
```

The result is `0.60`, so 60% of periods hit the quota. `container!=""` removes the pod-wide totals that cAdvisor also reports.

Yet average CPU use is only `0.3` cores, under the `0.5` limit. Both can be true. In one second there are ten periods:

$$
6 \text{ periods} \times 50\text{ ms} + 4 \text{ periods} \times 0\text{ ms} = 300\text{ ms} = 0.3 \text{ core-seconds}
$$

*Why this matters:* the limit applies to each 100 ms period, and an average hides bursts. Requests caught in a throttled period have to wait.

**Step 3: How close is memory to the limit?** Usage comes from cAdvisor and the limit comes from kube-state-metrics. In the query, `on (...)` means "pair up the series whose values for these labels match".

```promql
max by (namespace, pod, container) (
  container_memory_working_set_bytes{namespace="shop", container!=""})
/ on (namespace, pod, container)
kube_pod_container_resource_limits{namespace="shop", resource="memory"}
```

The graph around one restart shows this (limit 256 MiB):

| Time | Working set |
| --- | --- |
| 10:00:00 | 150 MiB |
| 10:00:15 | 158 MiB |
| 10:00:30 | 161 MiB |
| 10:00:45 | 40 MiB |

*Why this proves little:* the drop shows that something restarted. A burst between samples could have reached 256 MiB without ever appearing.

**Step 4: Why did it restart?** kube-state-metrics offers a restart counter and a gauge for the last termination reason. [github](https://github.com/kubernetes/kube-state-metrics/blob/fad76e457a5cc0da10a6defed00539d256435c20/docs/pod-metrics.md)

```promql
increase(kube_pod_container_status_restarts_total{namespace="shop"}[15m]) > 0
and on (namespace, pod, container)
kube_pod_container_status_last_terminated_reason{namespace="shop", reason="OOMKilled"} == 1
```

- `increase(...[15m])` is how much the counter grew in 15 minutes. It is an estimate, so it may show `1.02` for one restart.
- `and` keeps a left-hand result only if the right-hand side has a matching one.
- The reason alone can be days old. Pairing it with a recent restart makes it current.

`checkout` appears. It was OOM killed, and it is also heavily throttled. These are two separate problems with two separate limits.

**Why not count OOM kills directly?** cAdvisor has `container_oom_events_total`, but a killed container is replaced by a new one, and the counter has been reported to stay at zero for that reason. Do not rely on it alone. [github](https://github.com/google/cadvisor/commit/70b1b026a3704a1b165ae65e0452e73deca07bac)

#### Faded example: diagnose `report-worker`

> [!question] Complete the diagnosis  
> All targets are up. Over the last 5 minutes, `report-worker` had 3000 CPU periods, of which 90 were throttled. Its restart counter went from 4 to 6 in 15 minutes. Its memory graph never rose above 61% of the limit.
>
> 1. What is the throttle ratio?
> 2. Fill in the blanks:
>
> 
>
```promql
increase(________________[15m]) > 0
and on (namespace, pod, container)
kube_pod_container_status_last_terminated_reason{reason="________"} == 1
```
>
> 3. The query returns `report-worker`. Does the 61% graph contradict it?

> [!check]- Answer & Why
>
> 1. $90/3000 = 3\%$. Throttling is small and does not explain restarts. Exceeding a CPU limit pauses a container; it does not kill it.
> 2. `kube_pod_container_status_restarts_total` and `OOMKilled`. The counter shows that a restart was recent, and the reason says why the last one happened.
> 3. **No.** The graph holds one sample every 15 seconds. A fast allocation can hit the limit and be killed between two samples. Next, check the previous container's logs to see what it was processing.

#### Misconception 1: "Prometheus monitors every workload automatically"

It feels true because one cAdvisor job covers the CPU and memory of every container, including new ones.

It does **not** collect what your code knows, such as orders processed or errors returned. That requires the app to publish a metrics page **and** discovery rules that select it.

Deploy a pod without `scrape: "true"` under the configuration above:

| What you see | Meaning |
| --- | --- |
| `up` is `1` | Target found, metrics page answered |
| `up` is `0` | Target found, scrape failed |
| **No `up` series** | Never made a target |

The unlabelled pod falls in the third row. Looking only for `up == 0` will never find it.

#### Misconception 2: "The scrape succeeds, so users are being served"

Prometheus connects straight to the pod IP. Users arrive through the Service.

```mermaid
flowchart LR
  P["Prometheus"] -->|"GET /metrics on pod IP"| POD["checkout pod"]
  U["User"] --> S["Service"]
  S -.->|"selector matches no pod"| POD
```

With a mistyped Service selector, `up` stays `1` while every user request fails. The same happens if `/metrics` answers normally but `/pay` returns HTTP 500, or if the pod is failing its readiness probe.

`up == 1` means exactly this: **the metrics page answered Prometheus**. To learn about user requests, count them by status code in the app. Even then, the app counts only requests that reach it, so a request blocked before the pod leaves no trace there.

#### Where these methods break

- **No CPU limit:** there is no quota to exceed, so expect no throttling series. An empty result is different from a measured zero. The container can still be slow when it competes for CPU under `cpu.weight`.
- **Old evidence:** the termination reason describes only the latest stop, and deleting the pod can remove it. [oneuptime](https://oneuptime.com/blog/post/2026-11-20-cadvisor-oom-alerts-restarts-event-gaps/view)
- **Surviving main process:** if only a child process is OOM killed, the main process might keep running. Then there may be no restart or `OOMKilled` status to find. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/oom-events)
- **Node trouble:** an eviction for node memory pressure is not the same as a container hitting its own limit. Check node metrics and pod status.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> Why can kube-state-metrics report an OOM kill when the killed application cannot? Why is the memory graph not enough?

> [!check]- Answer & Why  
> The kernel kills the process with SIGKILL, so the process cannot report anything. The kubelet, which survives, records the termination in the pod's status through the API server. kube-state-metrics reads that record. The memory graph is made of periodic samples, so it can miss the peak that caused the kill.

> [!question] 2. Transfer to a new case  
> Users say `thumbnailer` in namespace `media` is slow. Its pods have CPU requests but no CPU limits. `up` is `1` everywhere, and the throttle query returns nothing. A teammate says, "No throttling and everything is up, so CPU and users are fine." What is wrong, and where do you look next?

> [!check]- Answer & Why
>
> - **Empty throttling data** follows from having no CPU limit. It does not rule out CPU shortage. Under contention, CPU is shared by weight, so compare container usage (cAdvisor) with requests (kube-state-metrics) and check how busy the node's CPUs are (`node_exporter`).
> - **`up == 1`** says only that metrics pages answered. It says nothing about speed for users. Look at the app's own request measurements, and check that the Service's EndpointSlices contain the expected ready pods.

> [!question] 3. Produce it yourself  
> Write (a) relabeling that keeps only pods labelled `metrics: "yes"`, and (b) a query returning containers in `media` that were throttled in more than 25% of periods over 10 minutes.

> [!check]- Answer & Why  
> (a)
>
> 
>
```yaml
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_label_metrics]
    regex: "yes"
    action: keep
```
>
> The quotes stop YAML tools from reading `yes` as a true/false value. This goes in a job that uses `role: pod`.
>
> (b)
>
> 
>
```promql
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_throttled_periods_total{namespace="media", container!=""}[10m]))
/
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_periods_total{namespace="media", container!=""}[10m]))
> 0.25
```
>
> Both sides are rates of counters grouped by the same labels, so the division compares each container with itself.

### Retention Anchors

**Core primitives**

- **Exporter:** turns some state into a metrics page.
- **Service discovery:** turns the cluster's current nodes and pods into targets.
- **Container metrics (cAdvisor):** what each cgroup consumes.
- **Object-state metrics (kube-state-metrics):** what Kubernetes records about objects.

**Causal edges**

- CPU quota used up → container paused → throttled-period counter rises.
- Memory limit hit and reclaim fails → SIGKILL → restart and `OOMKilled` status.
- No matching discovery rule → no target → no `up` series.

**Boundary conditions**

- `up == 1` proves only that a scrape worked.
- Sampled gauges can miss short spikes.
- An empty result is not a zero.
- Ask "who can see this fact?" before writing the query.
