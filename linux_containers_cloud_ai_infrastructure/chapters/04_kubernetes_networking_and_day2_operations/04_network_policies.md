## Network Policies

### Advance Organizer

**Where you are:** Chapter 4, Kubernetes networking. You know that every pod gets its own IP and that pods reach each other without address translation.

**Refreshers:**

- A Service gives a group of pods one stable name and virtual IP, and cluster DNS turns that name into the IP.
- In YAML, indentation sets nesting, and each `-` starts a new list item.

**The problem:** on that open network, any pod can try to connect to your database pod. A **NetworkPolicy** is a Kubernetes object that says which connections selected pods may receive or start. It works like a firewall rule written against pod labels instead of IP addresses, because pod IPs change.

**Terms for this unit:**

| Term | Meaning |
| --- | --- |
| **Ingress** | Connections coming *into* a pod. This is not the Ingress object used for HTTP routing. |
| **Egress** | Connections a pod *starts*, going out. |
| **Kubernetes namespace** | A named group of objects in a cluster, such as `shop`. It is not a Linux kernel namespace. |
| **Selected** | A policy's label selector matches the pod. |
| **Isolated** | The pod is selected for a direction, so only listed traffic is allowed that way. |

> [!question] Entry Prediction  
> Namespace `shop` has three pods: `web`, `report`, and `api`. Both `web` and `report` can call `api`. You apply **one** policy: "for pods labelled `app=api`, allow incoming connections from pods labelled `app=web`." The word *deny* appears nowhere.
>
> 1. Can `report` still call `api`?
> 2. Can `api` still start its own connections?
> 3. What must be true about the cluster for the policy to do anything?

> [!check]- Answer & Why
>
> 1. **No.** Selecting `api` for ingress switches its inbound side from "allow everything" to "allow only what is listed". `report` is not listed.
> 2. **Yes.** The policy covers ingress only, so the outbound side of `api` is untouched.
> 3. **The network plugin must enforce NetworkPolicy.** Otherwise the object is stored and nothing changes.

---

### Concrete-to-Abstract Model

#### The concrete case: an open network

This lab uses **kind**, a tool that runs a disposable Kubernetes cluster inside containers. Use it on your lab VM, version 0.24.0 or newer. `kubectl run` creates one pod, and `kubectl exec` runs a command inside a running pod.

```bash
kind create cluster --name netpol
kubectl create namespace shop

# A tiny web server standing in for your API, listening on port 8080
kubectl run api -n shop --image=python:3.12-slim --labels=app=api \
  -- python -m http.server 8080

# Two client pods that just wait, so you can run curl inside them
kubectl run web -n shop --image=curlimages/curl:8.10.1 --labels=app=web \
  --command -- sleep 3600
kubectl run report -n shop --image=curlimages/curl:8.10.1 --labels=app=report \
  --command -- sleep 3600

# Service "api": port 80 on the Service leads to port 8080 on the pod
kubectl expose pod api -n shop --port=80 --target-port=8080
```

When `kubectl get pods -n shop` shows all three as `Running`, define a helper and test. `-m 3` tells curl to give up after 3 seconds.

```bash
check() { kubectl exec -n shop "$1" -- \
  curl -sS -m 3 -o /dev/null -w '%{http_code}\n' "$2"; }

check web http://api       # 200
check report http://api    # 200
```

Both succeed. By default, a pod is not isolated for ingress, so every inbound connection is allowed, and the same holds for egress. This is **default-allow**. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies)[docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/networkpolicies/)

#### The structure: two gates per connection

A connection from `web` to `api` passes two independent checks: the sender's egress and the receiver's ingress.

```mermaid
flowchart TD
  C["New connection: web to api, TCP 8080"] --> E{"Is web selected by any<br/>policy for Egress?"}
  E -- "no" --> I{"Is api selected by any<br/>policy for Ingress?"}
  E -- "yes" --> ER{"Does any of those egress rules<br/>allow api on 8080?"}
  ER -- "yes" --> I
  ER -- "no" --> D["Blocked"]
  I -- "no" --> OK["Allowed"]
  I -- "yes" --> IR{"Does any of those ingress rules<br/>allow web on 8080?"}
  IR -- "yes" --> OK
  IR -- "no" --> D
```

#### The invariant

$$
\text{allowed} = \text{egress gate of sender passes} \;\land\; \text{ingress gate of receiver passes}
$$

The symbol $\land$ means "and". A gate passes if the pod is **not isolated** in that direction, **or** at least one rule matches.

Three consequences follow:

- **Rules only add permission.** Standard NetworkPolicy has no "deny" rule. When several policies select a pod, the allowed set is the combination of all of them, so order does not matter. [docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/networkpolicies/)
- **Denial comes from being selected.** A selected pod loses everything in that direction that no rule lists.
- **Replies are free.** Once a connection is allowed, its return traffic is allowed too. You write rules for who *starts* the conversation. [docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/networkpolicies/)

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: admit one client

**Goal:** only `web` may connect to `api`. Save this as `api-allow-web.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-web
  namespace: shop          # a policy selects pods only in its own namespace
spec:
  podSelector:             # Step 1: WHO is protected
    matchLabels:
      app: api
  policyTypes:             # Step 2: WHICH direction
    - Ingress
  ingress:
    - from:                # Step 3: who may connect
        - podSelector:
            matchLabels:
              app: web
      ports:               # Step 4: on which port of the protected pod
        - protocol: TCP
          port: 8080
```

| Step | Why |
| --- | --- |
| 1. Select `api` | The top `podSelector` names the pod being guarded, not the client. |
| 2. `Ingress` | You are controlling who comes in. What `api` may call is a separate decision. |
| 3. `from: app=web` | A `podSelector` on its own here means matching pods **in `shop`**. |
| 4. Port `8080` | By the time traffic reaches the pod, the Service's port 80 has become the pod's port 8080. Write the pod's port. |

Apply it with `kubectl apply -f api-allow-web.yaml`, which sends this desired state to the API server. Then test both what should work **and** what should fail:

```bash
check web http://api       # 200
check report http://api    # curl: (28) ... timed out
```

A blocked connection is usually dropped silently, so the client sees a **timeout** instead of an immediate "connection refused".

```mermaid
flowchart LR
  web["web<br/>app=web"] -- "TCP 8080: allowed" --> api["api<br/>app=api<br/>ingress isolated"]
  report["report<br/>app=report"] -. "blocked" .-> api
  api -- "egress: still open" --> other["other destinations"]
```

#### Predicting what else breaks

Use this method every time:

1. Which pods are selected?
2. In which directions?
3. List every connection those pods need in those directions.
4. Cross off the ones a rule matches. **Everything left will break.**

| Connection | Result | Reason |
| --- | --- | --- |
| `web` → `api:8080` | Works | A rule matches. |
| `report` → `api` | Blocked | No rule matches `report`. |
| A monitoring pod in another namespace → `api` | Blocked | No rule admits other namespaces. |
| `web` → some other port on `api` | Blocked | Only 8080 is listed. |
| `api` → anywhere | Unchanged | Its egress is not isolated. |
| DNS lookups by these pods | Unchanged | No pod's egress is isolated, and the DNS pods are not selected. |

#### Misconception 1: "One allow rule leaves the other traffic allowed"

You just disproved this: `report` was never mentioned, yet it lost access. The correct reading of a policy is not "also allow `web`". It is "`api` now accepts **only** what its policies list, and `web` is on the list".

#### Worked Example B: restrict egress, and watch DNS break

**Goal:** `web` may start connections only to `api`. Save and apply this as `web-egress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 8080
```

Test by name, then by the pod's IP:

```bash
check web http://api                 # fails, with an error about resolving the name
kubectl get pod api -n shop -o wide  # read the IP column
check web http://10.244.0.5:8080     # 200  (use your pod's IP)
```

**Causal trace:** to call `http://api`, `web` must first send a question to a DNS pod on port 53. That is an outbound connection too. `web` is now egress-isolated, and no rule lists DNS, so the question is dropped. The IP test works because it skips the lookup.

**Repair:** add a second item under `egress:`.

```yaml
    - to:
        - namespaceSelector:          # in the namespace kube-system ...
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:                # ... AND pods labelled as cluster DNS
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

`kube-system` is the namespace holding the cluster's own components, and `kubernetes.io/metadata.name` is a label every namespace carries automatically. DNS mostly uses UDP and can switch to TCP, so allow both. Apply the file again, and `check web http://api` returns `200`.

#### One dash changes the meaning

| What you write | Meaning |
| --- | --- |
| `- namespaceSelector: …`  `podSelector: …` (one dash) | Pods that match the label **AND** are in that namespace |
| `- namespaceSelector: …` `- podSelector: …` (two dashes) | **Any** pod in that namespace **OR** matching pods in the policy's own namespace |

The second form is much broader than the DNS rule intends, and Kubernetes accepts it without complaint.

#### Deny everything, then add back

An empty selector, `{}`, selects **every pod in the namespace**. With no rules listed, nothing is allowed:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Because policies only add, your two earlier policies still grant their paths alongside this one.

#### Misconception 2: "Any cluster enforces the policy I applied"

The API server only stores the object. Enforcement is done by the CNI plugin, the software that connects pods to the network, and without something that implements it, a NetworkPolicy has no effect. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/services-networking/networkpolicies/)

- Flannel's main program does not enforce policies by itself. [github](https://github.com/flannel-io/flannel/wiki)
- Some distributions add an enforcer. K3s, for example, includes its own policy controller alongside Flannel. [kevsrobots](http://www.kevsrobots.com/learn/k3s/15_custom_cni.html)
- kind gained built-in enforcement in v0.24.0. [github](https://github.com/timebertt/kubernetes-controller-sharding/pull/319)

So never treat a successful `apply` or a listed policy as proof. **Proof is a connection that used to work and now fails**, alongside an allowed one that still works.

#### Link back: least privilege

With capabilities and seccomp, you limited what a process may ask the kernel to do. Seccomp can block the `connect` system call, but it cannot read the destination address that the call points to. NetworkPolicy fills that gap by judging the connection itself. The plugin enforces it outside the pod, so being root inside an ordinary container does not lift it.

#### Faded Example: protect the database

Add a stand-in database, then apply the `default-deny` policy above.

```bash
kubectl run db -n shop --image=python:3.12-slim --labels=app=db \
  -- python -m http.server 5432
kubectl expose pod db -n shop --port=5432
```

> [!question] Fill the gaps  
> `api` must reach `db` **by name** on TCP 5432. Fill blanks 1–3, write rule 4, and write the whole second policy (5).
>
> 
>
```yaml
# Policy for the sender
metadata:
  name: api-egress
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: ____          # 1
  policyTypes:
    - ____               # 2
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: db
      ports:
        - protocol: TCP
          port: ____     # 3
    # 4: the second rule
---
# 5: the policy for the receiver, named db-allow-api
```
>
> (Add the `apiVersion` and `kind` lines to each.)

> [!check]- Answer & Why  
> Blanks: **1** `api`, **2** `Egress`, **3** `5432`. Rule **4** is the DNS rule from Worked Example B, unchanged.
>
> **5:**
>
> 
>
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
```
>
> **Why both:** `default-deny` isolates `api` outbound and `db` inbound, so each gate needs permission. `db` needs no egress rule to answer, because replies are allowed.
>
> **Test:** `kubectl exec -n shop api -- python -c "import urllib.request; print(urllib.request.urlopen('http://db:5432', timeout=3).status)"` should print `200`.
>
> **What else is true now:** `web` → `api` still works, because both of its gates were opened earlier. `report` has lost DNS and all other new connections, in both directions.

---

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain the cause  
> A teammate says: "My policy only has an `allow` in it, so it cannot have caused the monitoring pod's timeouts." Explain why this is wrong.

> [!check]- Answer & Why  
> Selecting a pod for a direction isolates it in that direction. From then on, only connections listed by some policy selecting that pod get through. The denial comes from the **selection**, not from a deny rule. If the monitoring pod matches no rule, it is blocked. To fix it, add an allow rule for that pod and port.

> [!question] 2. Write from blank, then predict
>
> - In namespace `clinic`, pods labelled `app=records` listen on TCP 9000 behind a Service named `records` (port 9000). `clinic` has no policies.
> - In namespace `frontdesk`, pods are labelled `app=portal`. A deny-all **egress** policy already covers every pod there.
>
> Only `portal` may connect to `records`, and it must do so by name. Write the YAML. Then say what else breaks or stays broken, and what hostname `portal` should use.

> [!check]- Answer & Why
>
> 
>
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: records-allow-portal
  namespace: clinic
spec:
  podSelector:
    matchLabels:
      app: records
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontdesk
          podSelector:
            matchLabels:
              app: portal
      ports:
        - protocol: TCP
          port: 9000
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: portal-egress
  namespace: frontdesk
spec:
  podSelector:
    matchLabels:
      app: portal
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: clinic
          podSelector:
            matchLabels:
              app: records
      ports:
        - protocol: TCP
          port: 9000
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```
>
> **Hostname:** `records.clinic`. The short name `records` would be looked up in `frontdesk`.
>
> **Newly broken:** every other client of `records`, including other pods inside `clinic`.
>
> **Still broken:** other `frontdesk` pods have no DNS or other egress. `portal` can reach only `records` and DNS.
>
> **Unchanged:** the egress of `records`, and other pods in `clinic`.
>
> **Why:** each `to` or `from` entry uses one dash for namespace **and** pod. Two dashes would admit far more.

> [!question] 3. Transfer: the policy that does nothing  
> You apply `api-allow-web` on an unfamiliar cluster, and `report` can still call `api`. Give three different causes and a check for each.

> [!check]- Answer & Why
>
| Cause | Check |
| --- | --- |
| The plugin does not enforce policies. | In a test namespace, apply `default-deny`. If a new connection still succeeds, suspect enforcement. |
| The policy selects no `api` pod (wrong label or namespace). | Compare the selector with `kubectl get pods -n shop --show-labels`. |
| Another policy also allows `report`. | Run `kubectl get networkpolicy -n shop -o yaml` and read every policy selecting `api`. |
>
> **Why these differ:** the first means no rule is applied at all. The second leaves `api` un-isolated. The third isolates it but grants more than you expected, because permissions add together.

---

### Retention Anchors

**Core primitives**

- **Default-allow:** an unselected pod accepts and starts any connection.
- **Isolation:** being selected, per direction, limits that direction to what is listed.
- **Rules:** `ingress`/`from` and `egress`/`to`, plus ports. Permissions add together.

**Causal edges**

- Select for ingress → every unlisted client is blocked.
- Select for egress → DNS is blocked unless listed → calls by name fail.
- Isolation on both ends → both ends need a matching rule.
- One dash → AND. Two dashes → OR.
- No enforcing plugin → the policy is stored and does nothing.

**Boundary conditions: where this model stops**

- It controls addresses, ports, and protocols. It does not inspect HTTP paths, encrypt traffic, or prove who a client is.
- Labels act as the entry pass: anyone who can create a pod in `shop` labelled `app=web` gets `web`'s access.
- A pod's own node can still reach it despite ingress isolation.
- Do not test with `ping`: how policies treat it varies by plugin. Behaviour for pods sharing the node's network, and for connections already open when a policy arrives, can also vary.
- Some clusters run DNS with different labels or a per-node cache. Check the real DNS setup before copying the DNS rule.
- Some clusters add their own cluster-wide policy types that can override these rules. This unit covers only the standard `NetworkPolicy`.
