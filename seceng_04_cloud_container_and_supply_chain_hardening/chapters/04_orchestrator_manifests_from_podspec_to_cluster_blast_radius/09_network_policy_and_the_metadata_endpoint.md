## Network Policy and the Metadata Endpoint

### Advance Organizer

So far in this chapter you have closed routes that run through a pod's own settings and its cluster identity. One route remains: **what the pod can connect to over the network**.

- **Identity and credentials (refresher):** a credential proves an identity, and permissions decide what that identity may do, so whoever holds a bearer credential gets those permissions.
- **PodSpec (refresher):** the `spec` section of a pod manifest declares the pod's containers, security settings, and host sharing.

**The problem:** a cluster node is usually a virtual machine rented from a cloud platform, and that machine has its own identity and permissions on the platform. A pod that can reach the right address may be able to collect the node's credential.

> [!question] Entry Prediction  
> A cluster has pods `web` and `api` in the cluster namespace `shop`, and a pod `debug` in the cluster namespace `tools`. There are **no** network policy objects and no other network controls. An attacker has a shell in `web`.
>
> Which can `web` connect to?
>
> 1. `api` on port 8080
> 2. `debug`, in the other cluster namespace
> 3. The address `169.254.169.254` on port 80
>
> Commit to an answer and a reason for each.

> [!check]- Answer & Why  
> **All three**, provided something is listening.
>
> 1 and 2: with no policy, pods accept and open connections freely. A cluster namespace organizes objects and scopes names and permissions. It does not wall off traffic.
>
> 3: that address is outside the pod, and nothing has told the network to stop the request. If the platform serves node credentials there with no further protection, the attacker can fetch them.

---

### Concrete-to-Abstract Model

#### A hardened pod that can still fetch the node's credential

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: shop
  labels:
    app: web
spec:
  automountServiceAccountToken: false
  containers:
    - name: web
      image: registry.example/web@sha256:<digest>
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
        seccompProfile:
          type: RuntimeDefault
```

`curl` is a command-line program that sends a request to an address and prints the response. `-m 3` means "give up after 3 seconds". The output below is illustrative, and the metadata path differs between platforms.

```console
web$ readlink /proc/self/ns/net
net:[4026532511]
node# readlink /proc/1/ns/net
net:[4026531840]

web$ curl -s -m 3 http://10.42.2.15:8080/health
{"status":"ok"}
web$ curl -s -m 3 http://169.254.169.254/v1/identity/token
{"access_token":"eyJ...","expires_in":3600}
```

The two namespace links differ, so `web` has its **own network namespace**. Its requests still leave that namespace and get routed onward. A separate view of network interfaces is not a block on destinations.

Sending a request also needs no root, no capability, and no unusual system call. The `securityContext` settings have nothing to refuse.

#### The instance metadata endpoint

The **instance metadata endpoint** is a special address where a cloud virtual machine asks the platform about itself. The answers can include a temporary credential for the machine's identity.

The usual address is `169.254.169.254`. It is *link-local*, meaning it belongs to a range used for nearby communication and never routed across the internet. You cannot reach it from your laptop, but code running on the node, or in an unrestricted pod on it, often can.

Platforms add different protections:

- Some require a special request header, or a session token fetched by a first request. An attacker with a shell can usually do either.
- Some limit how many network *hops* (forwarding steps) a response may travel. With a limit of 1, one major platform's guidance says requests from pods are rejected unless those pods use host networking. [aws.amazon.com](https://docs.aws.amazon.com/whitepapers/latest/security-practices-multi-tenant-saas-applications-eks/restrict-the-use-of-host-networking-and-block-access-to-instance-metadata-service.html)

The attack path, assuming no such protection:

| Precondition | Action | Gain |
| --- | --- | --- |
| Code execution in `web` | Request the metadata address | Node's bearer credential |
| Node's bearer credential | Present it to the cloud platform | Everything the node's identity is permitted to do |

#### Default-deny network policy

A **NetworkPolicy** is a manifest that states which connections selected pods may take part in. Two terms come first:

- A **label** is a key-value tag on a pod, such as `app: web`. A **selector** picks pods by their labels.
- **Ingress** means connections coming *into* a pod. **Egress** means connections a pod opens *outward*.

A **default-deny network policy** selects every pod and allows nothing:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: shop
spec:
  podSelector: {}        # empty selector: every pod in shop
  policyTypes:
    - Ingress
    - Egress             # both directions are now restricted
  # no ingress or egress rules: nothing is allowed
```

Once a policy selects a pod for a direction, that pod is **isolated** in that direction: only connections matched by an allow rule get through.

#### Explicit ingress and egress allows

An **allow rule** names permitted peers and ports. Standard NetworkPolicy has allow rules only. The permitted set is the union of everything the applicable policies allow, so the order of evaluation does not matter. Adding a policy can widen what an isolated pod may do, but it can never subtract another policy's allow. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/networkpolicies)

A pod-to-pod connection must pass **both ends**: the source's egress and the destination's ingress. Reply traffic on an allowed connection is allowed automatically. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies)

```mermaid
flowchart TD
    A["Pod opens a connection to destination and port"] --> B{"Is source isolated for egress?"}
    B -- No --> D{"Is destination a pod?"}
    B -- Yes --> C{"Does any egress rule match destination and port?"}
    C -- No --> X["Blocked"]
    C -- Yes --> D
    D -- "No, e.g. metadata endpoint" --> OK["Allowed"]
    D -- Yes --> E{"Is destination isolated for ingress?"}
    E -- No --> OK
    E -- Yes --> F{"Does any ingress rule match source and port?"}
    F -- Yes --> OK
    F -- No --> X
```

The diagram assumes the policies are enforced and neither pod shares the node's network.

**Key consequence:** the metadata endpoint is not a pod, so no ingress rule can protect it. **Only egress restrictions on the source pod** can block it at this layer.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: allow the application, not the node credential

**Step 1: list the required connections.** Do this first, because every allow needs a reason.

| Source | Destination | Port |
| --- | --- | --- |
| `edge-proxy` (the front-door relay pod, in namespace `edge`) | `web` | 8080 |
| `web` | `api` | 8080 |
| `api` | `db` | 5432 |
| `api` | Payment service `203.0.113.10` | 443 |
| All pods in `shop` | Cluster DNS | 53 |

**Step 2: apply `default-deny`** (shown above). Every later line is now a visible exception.

**Step 3: restore name lookup.** DNS translates names such as `db` into addresses, so blocking it breaks most applications. It uses both UDP and TCP, two ways of carrying data.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:     # one list item:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:           # AND (no second dash)
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

**Read the dashes carefully.** Here both selectors must match: DNS pods *in* `kube-system`. A dash before `podSelector` would create two alternatives: any pod in `kube-system`, **or** any `kube-dns`-labeled pod in `shop`. DNS labels vary between clusters, so check yours.

**Step 4: write each pod's allows.** `api` needs one ingress rule and two egress rules.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: db
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - ipBlock:
            cidr: 203.0.113.10/32
      ports:
        - protocol: TCP
          port: 443
```

An `ipBlock` allows a range of addresses written in *CIDR* form. The number after `/` says how many leading bits are fixed, so for this kind of address (IPv4) `/32` means exactly one.

The other two pods need the matching ends:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge
          podSelector:
            matchLabels:
              app: edge-proxy
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db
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

**Step 5: check the metadata address against every egress rule that applies to `api`.**

| Rule | Covers `169.254.169.254`? | Why |
| --- | --- | --- |
| `allow-dns` | No | Selects DNS pods only |
| `api`, first rule | No | Selects `db` pods only |
| `api`, second rule | No | Exactly one other address |

No rule matches, so the connection is blocked. Repeat the check for `web` and `db`.

**Step 6: test the invariant.** "No pod in `shop` can open a connection to the metadata endpoint." Try the request from a pod before and after applying the policies. It should succeed before and fail after.

```console
api$ curl -s -m 3 http://169.254.169.254/v1/identity/token; echo "exit=$?"
exit=28
```

Exit code 28 is a timeout. That alone is only a partial clue, which is why the earlier successful request matters.

#### Faded step: repair a teammate's draft

> [!question] Your turn  
> A new pod labeled `app: reports` in `shop` must read from `db` on 5432 and download from an archive at `198.51.100.7` on 443. The policies above are already applied, plus this draft:
>
> 
>
```yaml
spec:
  podSelector:
    matchLabels:
      app: reports
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: db
      ports:
        - protocol: TCP
          port: 5432
    - ports:
        - protocol: TCP
          port: 443
        - protocol: TCP
          port: 80
```
>
> 1. Can `reports` reach the metadata endpoint? Name the responsible lines.
> 2. Rewrite the faulty rule.
> 3. Will the database connection work? If not, what is missing?

> [!check]- Answer & Why
>
> 1. **Yes.** The second rule has `ports` but no `to`, so it allows **any destination** on 443 and 80. That includes the metadata address on port 80. `default-deny` does not help, because it contributes no allows and cannot cancel this one.
> 2. Name the destination and drop the unneeded port:
>
> 
>
```yaml
    - to:
        - ipBlock:
            cidr: 198.51.100.7/32
      ports:
        - protocol: TCP
          port: 443
```
>
> 3. **No.** `db` is isolated for ingress and accepts only `api`. Add an ingress allow on `db` from `app: reports` on TCP 5432. Egress permission at the source does not grant entry at the destination.

#### Misconception repair

**"Pods are isolated from each other by default."**  
They are not. With no policies in a namespace, all traffic to and from its pods is allowed. The differing namespace links shown earlier prove that the views are separate, not that connections are refused. Isolation starts when a policy selects the pod, separately for each direction. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies)

**"I created a NetworkPolicy, so it is being enforced."**  
Enforcement is done by the **network plugin**, the software that connects pods to the network. If nothing in the cluster implements NetworkPolicy, creating the object has no effect. The API server can accept and store it anyway. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies)

`kubectl` is the cluster's command-line client, and `kubectl exec` runs a command inside a pod. On a cluster without enforcement you could see this:

```console
$ kubectl get networkpolicy -n shop
NAME           POD-SELECTOR   AGE
default-deny   <none>         2d

$ kubectl exec -n shop web -- curl -s -m 3 http://169.254.169.254/v1/identity/token
{"access_token":"eyJ...","expires_in":3600}
```

(`<none>` here reflects the empty selector, which selects every pod.)

A stored object shows **intent**. A test connection that fails when it should, and succeeds where allowed, gives evidence of **behavior**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Why does `drop: ["ALL"]` fail to protect the node credential, while an egress restriction can? Why would an ingress rule not help?

> [!check]- Answer & Why  
> Requesting the credential is an ordinary outbound connection. It performs no operation that requires a Linux capability, so dropping capabilities removes nothing the attacker needs.
>
> An egress restriction acts on the connection itself: the source pod is isolated and no rule matches the destination.
>
> Ingress rules protect selected **pods**. The metadata endpoint is not a pod, so there is no destination object for an ingress rule to select.

> [!question] 2. Transfer: an unfamiliar bundle  
> Namespace `ci` has a default-deny policy for both directions. The plugin enforces policy, and the platform has no hop limit or other metadata protection. Two more policies exist:
>
> 
>
```yaml
# Policy A
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0          # every IPv4 address
            except:
              - 169.254.169.254/32
---
# Policy B: "for the local build cache"
spec:
  podSelector:
    matchLabels:
      role: builder
  policyTypes: ["Egress"]
  egress:
    - to:
        - ipBlock:
            cidr: 169.254.0.0/16
      ports:
        - protocol: TCP
          port: 80
```
>
> Pods: `runner` (`role: builder`), `linter` (`role: lint`), and `agent` (`role: lint`, `hostNetwork: true`).
>
> Which can reach the metadata endpoint on port 80, and what would you change?

> [!check]- Answer & Why  
> **`runner`: yes.** Policy B's range contains the metadata address. The `except` in A only narrows A's own rule. It is not a deny that overrides B.
>
> **`linter`: no.** Only default-deny and A apply to it, and neither allows that address.
>
> **`agent`: assume yes.** It shares the node's network namespace. NetworkPolicy behavior for such pods is not reliably defined, and plugins commonly treat their traffic as the node's own.
>
> **Changes:**
>
> - Narrow B to the cache's actual address (`/32`) and port, or delete it if nothing needs it.
> - Remove `hostNetwork: true` from `agent` unless it is truly required. If it is, the control must sit on the node or platform.
> - Replace A's "everything except" rule with the specific destinations each pod needs. A still permits every other IPv4 address.
> - Add a platform-level metadata restriction as a second layer.

---

### Retention Anchors

**Core primitives**

- **Default-deny:** an empty pod selector, the chosen directions, and no allow rules.
- **Allow rule:** permitted peers and ports. Allows add together.
- **Instance metadata endpoint:** an address that can hand out the node's credential.

**Causal edges**

- No selecting policy → pod is open in that direction.
- Isolated source and no matching egress rule → connection blocked.
- Pod-to-pod success → source egress **and** destination ingress both permit it.
- Any one matching allow → that side passes, whatever other policies omit.
- Policy stored but not implemented → no change in traffic.

**Boundary conditions**

- Policies apply within their own cluster namespace's pods.
- A rule with `ports` and no `to` allows every destination on those ports.
- `hostNetwork: true` can put a pod outside policy control.
- A pod can always reach itself, and traffic from its own node is generally allowed in.
- Some platforms or DNS setups legitimately use link-local addresses. Allow the exact address and port required, then check what identity that service hands out.
- Standard NetworkPolicy filters addresses and ports, not domain names or request contents.
- If a platform also has an IPv6 metadata address, include it in your checks.
