## Chapter 4 Synthesis: Kubernetes Networking and Day-2 Operations

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph PATH["Request path"]
        OUT["Outside client"] --> LB["DNS, load balancer, node"]
        LB --> GW["Gateway proxy: TLS ends, HTTPRoute picks a Service"]
        IN["In-cluster client"] --> SVC["Cluster DNS, ClusterIP, kube-proxy rules"]
        GW --> NP{"NetworkPolicy allows it?"}
        SVC --> NP
        NP -->|"yes, over the pod network"| POD["Application pod with its own IP"]
    end

    EPS["EndpointSlice: which pods can take traffic"] --> GW
    EPS --> SVC

    subgraph HEALTH["Health"]
        START["Startup probe"] -->|"success enables"| READY["Readiness probe"]
        START -->|"success enables"| LIVE["Liveness probe"]
    end
    READY -->|"pass adds, fail removes"| EPS
    LIVE -->|"failure restarts container"| POD

    subgraph INPUTS["What a pod depends on"]
        CFG["ConfigMap and Secret"]
        RBAC["ServiceAccount and RBAC"]
        PVC["Claim and volume"]
        STS["StatefulSet identity"]
    end
    CFG -->|"env at start, or mounted files"| POD
    RBAC -->|"limits API access"| CFG
    PVC -->|"data outlives pod"| POD
    STS -->|"same name, same claim"| PVC

    subgraph CHANGE["Change and failure"]
        ROLL["Rollout or rollback"]
        DRAIN["Drain"] --> PDB{"Budget allows eviction?"}
        LOST["Node goes silent"]
        GONE["Pod removal"]
        STOP["preStop, SIGTERM, then SIGKILL at deadline"]
    end
    ROLL -->|"creates new pods"| POD
    READY -->|"new pod Ready lets rollout proceed"| ROLL
    ROLL -->|"removes old pods"| GONE
    PDB -->|"yes"| GONE
    LOST -->|"marked not ready"| EPS
    LOST -->|"toleration expires, then replacement"| POD
    GONE -->|"leaves traffic path"| EPS
    GONE -->|"at the same time"| STOP
```

When something breaks, walk this map and find the **first gate that failed**.

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when | Use B when | What goes wrong if mixed up |
| --- | --- | --- | --- |
| Readiness / liveness | The pod should temporarily get no new traffic | Only a restart can recover it | An overloaded pod gets restarted instead of drained |
| Startup / liveness | Boot is slow | The app has booted and may get stuck | A slow start becomes a restart loop |
| Service / Gateway + HTTPRoute | You need a stable target for a set of pods | You need outside HTTP routing by host or path | Expecting a Service to route by path |
| ClusterIP / headless | Callers want one stable address | Callers need individual pod addresses | Looking for kube-proxy rules for a headless Service |
| NetworkPolicy / RBAC | You're limiting pod traffic | You're limiting Kubernetes API actions | Thinking RBAC blocks a database connection |
| ConfigMap / Secret | Values are not sensitive | Values need tighter access | Treating base64 as encryption |
| Env var / mounted file | Restarting to pick up changes is fine | The app can re-read a changed file | Waiting for an env var to update itself |
| Deployment / StatefulSet | Replicas are interchangeable | Each replica needs its own name and claim | Assuming stable identity means replicated data |
| `Retain` / `Delete` | Storage must survive claim deletion | Storage is disposable | Losing data, or leaving unused volumes behind |
| Rollout `maxUnavailable` / PDB | You're pacing a Deployment update | You're limiting evictions, such as drains | Expecting a PDB to slow a rollout |
| Cordon / drain | You only want to stop new pods landing | You need the node's workloads moved off | Rebooting a cordoned node that still runs pods |
| `preStop` / grace period | Routing needs time before `SIGTERM` | You're setting the total shutdown limit | Forgetting that `preStop` time counts against the limit |

### Interleaved Practice Set

> [!question] Problem 1: The stuck release  
> Deployment `api` has 4 replicas, `maxSurge: 1` and `maxUnavailable: 0`. The new image listens on port **9090** instead of 8080. The readiness probe and the Service's `targetPort` still say 8080. The new pod shows `0/1 Running`.
>
> 1. What do users experience, and how many pods exist?
> 2. A teammate suggests deleting the readiness probe to "unstick" it. What happens?
> 3. What is the safest fix?

> [!check]- Answer & Why
>
> 1. Users should notice nothing. Five pods exist: 4 old Ready pods serving, and 1 new pod that never becomes Ready. No old pod can be removed without dropping below the floor of 4.
> 2. New pods would count as Ready as soon as their containers run. The rollout would replace every old pod, but the Service would still send to 8080, where nothing listens. The rollout "succeeds" and you have a full outage.
> 3. If the port change was accidental or unnecessary, keep the app on 8080. If it must move, old and new pods need to work side by side: give the container port a **name** (such as `http`), roll that out while still on 8080, point the Service's `targetPort` at the name, and only then ship the 9090 version. Update the readiness probe with it, and allow 9090 in any NetworkPolicy beforehand.

> [!question] Problem 2: The maintenance window  
> `web` has 3 healthy replicas and a PDB with `minAvailable: 3`. A node drain hangs. Separately, the app has a 10 s `preStop` sleep, its longest request takes 25 s, and the grace period is 30 s.
>
> 1. Why does the drain hang, and how would you unblock it without lowering availability?
> 2. Once it drains, why might some requests still be cut off?

> [!check]- Answer & Why
>
> 1. Allowed disruptions = 3 healthy − 3 required = **0**. Scale to 4 replicas. Once the fourth is Ready, allowed disruptions = 4 − 3 = **1**. You need room for that pod, and for each replacement, on a node that isn't being drained.
> 2. A request can still arrive during the `preStop` sleep while routing catches up. One arriving near the 10 s mark and running 25 s ends at about **35 s**, past the 30 s limit, so `SIGKILL` cuts it off. Raise the grace period with margin, for example to 45 s, and confirm the app receives `SIGTERM` and finishes in-flight work.

> [!question] Problem 3: Ready but unreachable  
> In namespace `shop`, someone applied default-deny for **ingress and egress**, then added two allowances: DNS egress for all pods, and ingress on `api` from `web` on port 8080. The gateway proxy runs in namespace `edge`. All pods show `1/1 Ready`. Outside requests fail, and `web` resolves `api` but its calls time out.
>
> Which rules are missing, and why do the pods still look healthy?

> [!check]- Answer & Why  
> Two rules are missing:
>
> - **Egress on `web`** to `app=api` on TCP 8080. The `api` ingress rule covers only the receiving end.
> - **Ingress on `web`** from the gateway proxy:
>
> 
>
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-from-gateway
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge
          podSelector:            # no dash: AND
            matchLabels:
              app: gateway-proxy  # use your proxy's real labels
      ports:
        - protocol: TCP
          port: 8080              # web's pod port, assumed here
```
>
> The pods look healthy because probes come from the pod's own node, which ingress isolation does not block. `Ready` says nothing about whether other pods can reach it.

> [!question] Problem 4: The half-broken rotation  
> `api` reads `DB_PASSWORD` from a Secret as an environment variable. At 14:00 an operator changes the database password and updates the Secret. By 14:20, three of four pods fail to open new database connections. The fourth, whose container restarted at 14:05, works. All show `1/1 Ready`.
>
> Explain the split. Would `kubectl rollout undo` help? What would you do now, and next time?

> [!check]- Answer & Why
>
> - **Split:** environment variables are copied at container start. Only the restarted container got the new password.
> - **Still Ready:** the readiness check evidently doesn't exercise the database login.
> - **Undo:** no. A rollback restores an old Pod template. It does not restore the database password or the Secret's contents.
> - **Now:** run `kubectl rollout restart deployment/api`, then verify from the client side.
> - **Next time:** overlap credentials. Create a second valid database login, update the Secret, restart, confirm, then revoke the old one. Be careful about adding a database check to readiness, because one database fault could remove every pod from the Service at once.

### Novel Transfer Challenge

> [!question] Design review: the model server  
> You're asked to approve this plan **before** it ships.
>
> - A Deployment with 2 replicas of an LLM server. Each pod needs one GPU, and the cluster has exactly **2 GPU nodes**, one GPU each.
> - Both pods mount the same `ReadWriteOnce` claim holding the model weights.
> - Loading the model takes about **4 minutes**.
> - There is no startup probe. Liveness runs a real text generation with `timeoutSeconds: 1`, `periodSeconds: 10` and `failureThreshold: 3`.
> - Rollout settings: `maxSurge: 1`, `maxUnavailable: 0`.
> - PDB: `minAvailable: 2`.
> - Grace period is 30 s, and streamed responses can last 90 s.
>
> Predict what fails on the **first deploy**, the **first upgrade**, the **first node drain** and under **load**. Then propose fixes and name the trade-off you cannot configure away.

> [!check]- Answer & Why  
> **First deploy**
>
> - Liveness fails three times within roughly the first half minute, long before the 4-minute load ends. The container restarts repeatedly. Add a startup probe with a generous budget, for example `periodSeconds: 10` × `failureThreshold: 36` = 360 s.
> - `ReadWriteOnce` limits the volume to one node, so the pod on the second node cannot start. Give each replica its own copy of the weights, or use storage that supports multi-node read access.
>
> **First upgrade**
>
> - The surge pod needs a third GPU, so it stays `Pending`. `maxUnavailable: 0` forbids removing an old pod first, and the rollout stalls.
> - Use `maxSurge: 0` and `maxUnavailable: 1`. You accept half capacity for at least one model load per replica.
>
> **First drain**
>
> - Allowed disruptions = 2 − 2 = 0, so the drain is blocked.
> - With `minAvailable: 1`, the drain proceeds, but the replacement has no free GPU. It stays `Pending` until a GPU node is available again, and you run on one replica.
>
> **Under load**
>
> - A real generation can easily exceed 1 s when busy. Liveness then restarts a slow but working server, costing 4 minutes of capacity and pushing load onto the other pod, which may fail the same way.
> - Make liveness a cheap "can the process still respond?" check. Let readiness handle temporary overload, knowing that if both pods become unready, no new requests are served.
>
> **Shutdown**
>
> - 90 s streams do not fit in 30 s. With, say, a 10 s `preStop` sleep, you need more than 100 s, so set about 120 s. The server must also handle `SIGTERM` by finishing active streams.
>
> **The trade-off:** YAML cannot create a spare GPU. To keep full capacity during upgrades and maintenance, you need a third GPU node. Otherwise you must plan for running at half capacity.
