## Services and Cluster DNS

### Advance Organizer

**Where you are.** Chapter 4, Kubernetes Networking and Day-2 Operations (running a system after it is first deployed).

**What you already have.**

- *ch04.it01:* every pod gets its own IP address, and pods can reach each other's IPs without network address translation (NAT, rewriting a packet's addresses).
- *ch00.it08:* a client uses DNS to turn a name into an IP address, opens a TCP connection to that address and a port, then sends HTTP requests over it.

**The problem.** A pod's IP belongs to that particular pod. When a Deployment replaces the pod, the new one usually has a different IP. A caller that saved the old address is now calling nothing.

**What solves it.** A **Service** gives a changing group of pods one stable name and address. In this unit you will trace a request from that name to a chosen pod, and work out why a Service has no pods behind it.

> [!question] Entry Prediction  
> Three identical server pods sit behind one Service. A client opens **one** TCP connection to the Service and sends 30 HTTP requests over it, one after another. How many requests does each pod receive? Write down your numbers and your reason.

> [!check]- Answer & Why  
> One pod receives all 30, and the other two receive none. The pod is chosen when the **connection** is opened, not when each request is sent. The sections below show where that choice happens and why it sticks.

### Concrete-to-Abstract Model

#### A grounded case

A shop application runs a `web` pod that calls an `api` program. There are three `api` pods.

| Moment | `api` pod addresses | A caller that saved `10.244.1.7` |
| --- | --- | --- |
| Monday | `10.244.1.7`, `10.244.2.9`, `10.244.2.10` | works |
| A pod is replaced | `10.244.1.12`, `10.244.2.9`, `10.244.2.10` | fails |

The caller needs something that stays the same while the list behind it changes.

#### Four new pieces

**1. Virtual ClusterIP.** When you create a Service, Kubernetes reserves an IP address for it, called the **ClusterIP**. It stays the same for the life of the Service. It is *virtual*: in the usual Linux setup, no network interface has this address and no program listens on it. It comes from a separate address range from pod IPs.

**2. EndpointSlices from selectors.** A Service has a **selector**, a label query such as `app=api`. A controller (an observe, compare, act loop) finds the matching pods and records their IPs and ports in objects called **EndpointSlices**. An *endpoint* here means one IP address plus a port. When pods change, the controller updates the slices.

**3. kube-proxy connection balancing.** **kube-proxy** is a program on each node. It watches Services and EndpointSlices and writes packet rules into the node's Linux kernel. Those rules say: "a new connection to this ClusterIP gets its destination rewritten to one of these pods." This is destination NAT, the same technique that published a container port in ch01.it07.

**4. Cluster DNS names.** The cluster runs its own DNS server (commonly **CoreDNS**). It gives each Service a name that resolves to the ClusterIP.

The full name has this shape:

`<service>.<namespace>.svc.cluster.local`

A **Kubernetes Namespace** is a named group for API objects, similar to a folder. It is **not** a Linux namespace and does not by itself isolate any process. `cluster.local` is the usual default ending, and a cluster can be configured with a different one.

#### Structural diagram

```mermaid
flowchart TB
    subgraph SETUP["Setup path: keeps the rules up to date"]
        S["Service api<br/>selector app=api"] --> C["EndpointSlice controller"]
        P["Pods labelled app=api"] --> C
        C --> E["EndpointSlice<br/>pod IPs, port 8080"]
        E --> KP["kube-proxy on each node"]
        S --> KP
    end
    subgraph TRAFFIC["Traffic path: carries the packets"]
        CL["client pod"] -->|"1. look up the name"| D["cluster DNS"]
        D -->|"2. answer: ClusterIP"| CL
        CL -->|"3. connect to ClusterIP:80"| R["kernel rules on client's node"]
        R -->|"4. destination rewritten"| T["one api pod:8080"]
    end
    KP -.->|"writes"| R
```

**Invariant (what stays true):** the name and ClusterIP stay fixed, the EndpointSlices follow the pods, and each new TCP connection is assigned to one endpoint.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from name to pod

Run this in a disposable cluster on your lab VM. Save it as `api.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: shop
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api          # the Service looks for this pod label
    spec:
      containers:
      - name: server
        image: registry.k8s.io/e2e-test-images/agnhost:2.39
        args: ["netexec", "--http-port=8080"]
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: shop
spec:
  selector:
    app: api
  ports:
  - port: 80            # port on the ClusterIP
    targetPort: 8080    # port the program uses inside the pod
```

The image is a small test server. Its `/hostname` path replies with the name of the pod that answered.

`kubectl` is the command-line client for the API server. `-n shop` means "in the Kubernetes Namespace `shop`".

```bash
kubectl apply -f api.yaml
kubectl run client -n shop \
  --image=registry.k8s.io/e2e-test-images/agnhost:2.39 -- pause
kubectl get pods -n shop -o wide
kubectl get service api -n shop
kubectl get endpointslices -n shop -l kubernetes.io/service-name=api
```

Wait until all pods show `Running`. Your names and addresses will differ from these illustrative ones:

```text
NAME   TYPE        CLUSTER-IP    PORT(S)
api    ClusterIP   10.96.40.15   80/TCP

NAME        ADDRESSTYPE   PORTS   ENDPOINTS
api-x7k2p   IPv4          8080    10.244.1.7,10.244.2.9,10.244.2.10
```

#### Trace one request, step by step

**Step 1: see how the client completes short names.**

```bash
kubectl exec -n shop client -- cat /etc/resolv.conf
```

```text
search shop.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

`nameserver` is the address of cluster DNS. `search` lists endings the client tries adding to a short name. *Why this matters:* the first ending contains the client's own Namespace.

**Step 2: resolve the name.**

```bash
kubectl exec -n shop client -- getent hosts api
```

The result shows `10.96.40.15` for `api.shop.svc.cluster.local`. *Why:* DNS returns the Service's stable address, not a pod's address.

**Step 3: connect.**

```bash
kubectl exec -n shop client -- curl -s -w '\n' http://api/hostname
```

The client sends a TCP connection request to `10.96.40.15:80`.

**Step 4: the node's kernel rewrites the destination.** The rules pick one endpoint, say `10.244.2.9:8080`. In the default `iptables` mode the pick is random. *Why the port changes:* `port: 80` is what callers use, and `targetPort: 8080` is where the program listens.

**Step 5: the kernel remembers the pick.** It records the translation in its **connection tracking** table. Later packets on this connection follow the same entry, and replies are translated back so the client sees them coming from `10.96.40.15:80`. *Why:* a TCP connection is a conversation with one program, so its packets cannot be spread across different pods.

**Step 6: pod-to-pod routing delivers the packet** (ch04.it01), and the HTTP reply names the pod that answered.

#### Misconception 1: "A Service is a proxy process that all traffic passes through"

No Service process sits in the traffic path in this setup. Check on a node:

```bash
sudo ss -ltnp | grep 10.96.40.15          # prints nothing: no listener
sudo iptables-save -t nat | grep shop/api # prints kernel rules
```

If your cluster uses `nftables` mode, inspect with `sudo nft list ruleset` instead.

kube-proxy **writes the rules**, and the kernel **moves the packets**. If kube-proxy stopped, rules already in the kernel would keep working, but they would go stale as pods changed. The name "proxy" is what makes this confusing.

#### Misconception 2: "A Service rebalances each request"

Test it. First, three requests from **one** `curl` process, which reuses its connection:

```bash
kubectl exec -n shop client -- curl -s -w '\n' \
  http://api/hostname http://api/hostname http://api/hostname
```

You see the same pod name three times. Now six separate processes, so six new connections:

```bash
kubectl exec -n shop client -- sh -c \
  'for i in 1 2 3 4 5 6; do curl -s -w "\n" http://api/hostname; done'
```

Names can now vary. Random choice does not mean taking turns: a pod may appear twice in a row, or not at all in a small sample.

**Consequences for long-lived connections:**

- Adding pods does not move existing connections to them.
- If the chosen pod disappears, the connection does not move to another pod. The client must detect the failure with a timeout or error and reconnect, using backoff, and retry only requests that are safe to repeat.
- To spread load, clients need to open new connections, for example by limiting how long each one is reused.

#### Worked diagnosis: an empty endpoint list

Break the Service on purpose:

```bash
kubectl patch service api -n shop \
  -p '{"spec":{"selector":{"app":"api-v2"}}}'
```

| Step | Check | Result | What it tells you |
| --- | --- | --- | --- |
| 1 | `getent hosts api` from the client | ClusterIP returned | DNS and the Service object are fine |
| 2 | `curl --max-time 3 http://api/hostname` | connection fails | the fault is past DNS |
| 3 | get EndpointSlices | `ENDPOINTS <unset>` | there is nowhere to send the connection |
| 4 | `kubectl get service api -n shop -o wide` | selector `app=api-v2` | this is the query |
| 5 | `kubectl get pods -n shop --show-labels` | pods have `app=api` | the query matches no pod |

Fix it, then confirm that addresses return:

```bash
kubectl apply -f api.yaml
kubectl get endpointslices -n shop -l kubernetes.io/service-name=api
```

The selector matches **pod labels**. It does not match the Deployment's name.

#### A diagnostic map

```mermaid
flowchart TD
    A["Call to a Service fails"] --> B{"Does the name resolve?"}
    B -->|"no"| B1["Check spelling and Namespace"]
    B -->|"yes"| C{"Any addresses in EndpointSlices?"}
    C -->|"no"| D{"Do pods in the Service's Namespace match the selector?"}
    D -->|"no"| D1["Fix selector, pod labels, or Namespace"]
    D -->|"yes"| D2["Check whether pods are running and have IPs"]
    C -->|"yes"| E["Check targetPort and the program's bind address"]
```

A listed address is not proof that the program answers. A wrong `targetPort`, or a program bound only to loopback (`127.0.0.1`), leaves the list filled while connections still fail.

#### Faded practice

> [!question] Finish the diagnosis  
> Service `pay` in Namespace `shop` has selector `app=pay`. Its EndpointSlice shows `ENDPOINTS <unset>`. The name resolves correctly. You run:
>
> 
>
```text
$ kubectl get pods -n shop -l app=pay -o wide
NAME        READY   STATUS    IP       NODE
pay-9f4d2   0/1     Pending   <none>   <none>
```
>
> Given so far: (1) DNS works. (2) The endpoint list is empty.  
> **You complete:** (3) Does the selector match? (4) Why is the list still empty? (5) What do you investigate next?

> [!check]- Answer & Why  
> **(3)** Yes. The pod appears when you filter by `app=pay`, so changing the selector or labels would not help.
>
> **(4)** The pod is `Pending` and has not been assigned to a node, so it has no pod IP. With no IP, there is no address to put in an EndpointSlice.
>
> **(5)** Find out why the scheduler has no feasible node. Compare the pod's resource requests, node selectors, affinity rules and tolerations with what the nodes offer (allocatable capacity, labels and taints). The Service is showing a symptom of a scheduling problem.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the causal chain  
> A client calls `http://api/hostname` in its own Namespace. All three `api` pods are then replaced, and the client makes a **new** connection. Explain why the same URL still works. Name what stayed the same, what changed, and which component did each update.

> [!check]- Answer & Why  
> **Stayed the same:** the Service name and its ClusterIP, so DNS gives the same answer.
>
> **Changed:** the pod IPs. The EndpointSlice controller saw the matching pods change and updated the slices. kube-proxy on each node saw the slices change and rewrote the kernel rules.
>
> **On the new connection:** the client resolves the name (or uses a cached answer, which is still correct), connects to the ClusterIP, and its node's kernel rewrites the destination to one of the new pods.
>
> The URL works because callers depend on the stable layer, while the automation keeps the changing layer current. An old connection to a deleted pod would not be carried over.

> [!question] 2. New situation: three faults in a row  
> A `report` pod in Namespace `analytics` calls `http://orders/summary`. The Service `orders` is in Namespace `shop`, with `port: 80` and `targetPort: 8080`.
>
> - **A.** At first the name does not resolve. Why, and what URL fixes it?
> - **B.** The name now resolves and the EndpointSlice lists four addresses on port 8080, but every connection is refused. The program's log says it is listening on `0.0.0.0:9000`. What is wrong?
> - **C.** After the fix, `report` keeps 2 long-lived connections open. At most how many of the four pods can receive its requests? Can it be fewer?

> [!check]- Answer & Why  
> **A.** The short name is completed with the caller's Namespace first, giving `orders.analytics.svc.cluster.local`, which does not exist. Use `http://orders.shop/summary`, or the full name `orders.shop.svc.cluster.local`. If another `orders` Service existed in `analytics`, the short name would silently reach that one instead.
>
> **B.** `targetPort` is 8080 but the program listens on 9000. Set `targetPort: 9000`, or make the program listen on 8080. The selector is fine, because addresses are listed. The bind address is also fine, because `0.0.0.0` means all of the pod's IPv4 interfaces.
>
> **C.** At most 2, because each connection is tied to one pod. It can be 1 if both connections were assigned to the same pod. With an equal random choice among four pods, that happens with probability $1/4$. The number of requests does not change this.

**Gate:** you pass when you can produce the name-to-pod trace and the empty-list diagnosis from memory. If either stalls, redo the worked example with the selector broken in a different way.

### Retention Anchors

**Core primitives**

| Primitive | One-line meaning |
| --- | --- |
| ClusterIP | stable virtual address of a Service |
| EndpointSlice | current list of pod addresses and ports behind it |
| kube-proxy | writes each node's forwarding rules |
| Cluster DNS name | `service.namespace.svc.cluster.local` resolves to the ClusterIP |

**Causal edges**

- Selector matches pod labels → controller fills EndpointSlices → kube-proxy updates kernel rules.
- Name → ClusterIP → one endpoint chosen per new connection → same pod for that connection.
- No matching pod with an IP → empty endpoint list → connections fail even though the name resolves.

**Boundary conditions**

- A short name works for a Service in the caller's own Namespace. Across Namespaces, include the Namespace.
- A Service without a selector gets no automatically generated EndpointSlices.
- A Service declared with `clusterIP: None` (called *headless*) has no virtual address. With a selector, DNS returns pod addresses directly, so the kernel-rewrite model here does not apply.
- Some cluster network setups replace kube-proxy or use a different mode. The Service behavior is similar, but the commands for inspecting rules differ.
