## Traffic from Outside: Load Balancers, Gateways, and TLS

### Advance Organizer

**Where you are:** Chapter 4, Kubernetes networking. In the last unit, a **Service** gave a changing set of pods one stable virtual IP and DNS name *inside* the cluster.

**The problem now:** your customer is outside the cluster. Their laptop has no route to a pod IP or a ClusterIP, and their traffic crosses networks you don't control, so it must be encrypted.

**What you will be able to do:** follow one HTTPS request from a laptop to a pod, and say at each hop what that hop can **see** and what it uses to **choose** the next hop.

**Prerequisites you will reuse:** DNS → TCP → HTTP, destination and source NAT (rewriting a packet's destination or source address), EndpointSlices (the list of pod IPs behind a Service), and controllers (programs that observe, compare, and act).

---

> [!question] Entry Prediction  
> Your cluster understands the object types `Gateway` and `HTTPRoute`, but **no gateway controller is installed**. You write both objects correctly and run `kubectl apply`. What happens?
>
> - **A.** `apply` fails with an error.
> - **B.** `apply` succeeds and Kubernetes starts routing outside traffic.
> - **C.** `apply` succeeds and no traffic is routed.
>
> Pick one and write one sentence saying *why* before you open the answer.

> [!check]- Answer & Why  
> **C.** The API server checks that the objects are well formed and stores them in etcd. Storing a description does not create a program that accepts connections. Something must **watch** those objects and configure a **proxy** (a program that receives traffic and passes it on). Nothing is doing that here.

---

### Concrete-to-Abstract Model

#### The case

You run an online shop with two Deployments:

- `web` serves the pages.
- `api` serves data under `/api`.

Each has an ordinary Service on port 80, and each pod listens on 8080. Customers must reach both at `https://shop.example.com`.

#### Step 1: NodePort opens a door on every node

A **NodePort Service** is a normal Service plus one extra rule: the same port number on **every node's IP** leads to the Service's pods. The default range is 30000–32767.

```text
laptop  ->  10.0.0.11:31443  ->  (rewritten by kube-proxy rules)  ->  a pod
```

This works, but customers would need a node's IP and an odd port number, and that node might disappear. Note that `ss -ltn` on the node may show no process listening on 31443, because packet rewrite rules do the work.

#### Step 2: LoadBalancer puts one stable address in front

A **load balancer** is a device or service that receives connections at one address and spreads them across several machines. A **LoadBalancer Service** asks for one outside your nodes.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: gw-proxy
spec:
  type: LoadBalancer
  selector:
    app: gw-proxy
  ports:
    - port: 443          # the outside address listens here
      targetPort: 8443   # the pod listens here
      nodePort: 31443    # opened on nodes; picked for you if omitted
```

The layers stack: LoadBalancer builds on NodePort, which builds on ClusterIP.

Kubernetes does not build the load balancer by itself. A cloud provider's controller, or an add-on on your own hardware, must do it. In a bare lab cluster, the `EXTERNAL-IP` column typically stays `<pending>`.

#### Step 3: Why this is still not enough

Network people number the layers of a conversation. Two numbers matter here.

| Term | What it reads | It can choose by | It cannot choose by |
| --- | --- | --- | --- |
| **Layer 4 (L4)** | IP addresses, ports, TCP | address and port | URL path |
| **Layer 7 (L7)** | the application message, here HTTP | host name, path, method, headers | anything still encrypted |

Both `/` and `/api` arrive at the same IP and port 443. An L4 load balancer cannot tell them apart. You need an L7 proxy, and it must be able to **decrypt** the request.

#### Step 4: TLS certificates and termination

**TLS** is the encryption that turns HTTP into HTTPS. Four terms:

- **Private key:** a secret file that only the server side holds.
- **Certificate:** a public document saying "this key belongs to `shop.example.com`", with an expiry date.
- **Certificate authority (CA):** an organization your client already trusts, which signs certificates.
- **Termination:** the place where TLS is decrypted.

After the TCP connection opens, the **TLS handshake** runs:

1. The client says which name it wants. This field is **SNI** (Server Name Indication).
2. The server sends a certificate for that name and proves it holds the matching private key.
3. The client checks the name, the expiry date, and the CA signature.
4. Both sides derive a shared session key, and HTTP then travels encrypted.

Someone watching the wire can see IP addresses, ports, and normally the SNI name. They cannot see the path, headers, or body. (A newer extension, Encrypted Client Hello, can hide the name too.)

Try it on any Linux machine with internet access:

```bash
curl -v https://kubernetes.io -o /dev/null
```

Find the TLS handshake lines, then the certificate's names, issuer, and expiry date. All of this happens *before* the line beginning `> GET`.

#### Step 5: Gateway API describes the L7 rules

The **Gateway API** splits the description into three objects:

| Object | Plain meaning |
| --- | --- |
| `GatewayClass` | Which controller is responsible (usually installed along with it) |
| `Gateway` | The front door: port, protocol, host name, certificate |
| `HTTPRoute` | The signposts: which requests go to which Service |

The **gateway controller** reads these and configures an L7 proxy. The proxy, not the YAML, handles the bytes.

**Ingress** is the older, single-object way to say similar things. It also needs a controller. The Ingress API remains supported, but no new features are being developed for it. One warning for reading old tutorials: the popular `ingress-nginx` controller had its upkeep end after March 2026, so do not choose it for new work. [cncf +2](https://cncf.io/blog/2026/07/09/navigating-the-ingress-nginx-retirement)

#### The structure

Solid arrows carry customer traffic. Dotted arrows carry configuration.

```mermaid
flowchart LR
    C["Client laptop"] -->|"TLS"| LB["External load balancer<br/>L4"]
    LB -->|"TLS"| NP["Node port 31443<br/>kube-proxy rules, L4"]
    NP -->|"TLS"| G["Gateway proxy pod<br/>TLS ends here, L7"]
    G -->|"new TCP, plain HTTP, /api"| A["api pod"]
    G -->|"new TCP, plain HTTP, other paths"| W["web pod"]
    O["Gateway and HTTPRoute<br/>objects"] -.->|"watched by"| CT["Gateway controller"]
    CT -.->|"configures"| G
    CT -.->|"typically creates"| S["LoadBalancer Service"]
    S -.->|"acted on by provider controller"| LB
```

> **Invariant:** a layer can route only on what it can read. It can read HTTP only at or after the point where TLS ends. An object in the API moves no traffic until some running software acts on it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: `GET https://shop.example.com/api/orders`

The configuration you write:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shop-gw
spec:
  gatewayClassName: example-class     # which controller owns this
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: shop.example.com
      tls:
        mode: Terminate               # decrypt here
        certificateRefs:
          - name: shop-cert           # stored certificate and private key
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-routes
spec:
  parentRefs:
    - name: shop-gw                   # attach to that front door
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path: { type: PathPrefix, value: /api }
      backendRefs:
        - { name: api, port: 80 }
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - { name: web, port: 80 }
```

`shop-cert` must already exist in the cluster. How Kubernetes stores sensitive data comes in a later unit. `example-class` is a placeholder for the name your controller provides.

**The addresses in this example:**

| Thing | Address |
| --- | --- |
| Client laptop | 198.51.100.7 |
| Load balancer | 203.0.113.10 |
| Node 1 | 10.0.0.11 |
| Gateway proxy pod (on node 2) | 10.244.1.5 |
| `api` pods | 10.244.2.7, 10.244.3.4 |

**The trace.** This load balancer rewrites destination addresses and does not decrypt.

| Hop | What happens to addresses | Can read | Chooses using |
| --- | --- | --- | --- |
| 1. DNS | name → 203.0.113.10 | the name asked for | DNS record |
| 2. Load balancer | destination 203.0.113.10:443 → 10.0.0.11:31443 | IPs, ports | which node |
| 3. Node 1 rules | destination → 10.244.1.5:8443; source → node 1 | IPs, ports | which gateway pod |
| 4. Gateway pod | TLS ends; request is decrypted | host, path, headers, body | `HTTPRoute` rules |
| 5. Gateway → `api` | **new** connection, 10.244.1.5 → 10.244.2.7:8080 | the same HTTP, unencrypted | which `api` pod |
| 6. `api` pod | receives `GET /api/orders` | the whole request | its own route handlers |

**Why each step is like that:**

1. **DNS** only turns a name into an address. It never sees the request.
2. **The load balancer** has no private key, so it sees ciphertext. It can only pick a node.
3. **Node 1** forwards to a pod on another node. It also rewrites the source (source NAT) so the reply comes back through node 1, which can undo both rewrites. The cost is that the gateway no longer sees the laptop's address.
4. **The gateway** holds the private key, so the TLS handshake is between the laptop and this proxy, carried through hops 2 and 3. Now `/api` is readable. The longer prefix `/api` beats `/`.
5. **The second connection** is separate. The gateway usually adds headers such as `X-Forwarded-Proto: https` (the original scheme) and `X-Forwarded-For` (the source it saw, here node 1's address).
6. **The path is unchanged.** Your handler must serve `/api/orders`, not `/orders`, unless you configure a rewrite.

A detail for hop 5: `backendRefs` names a Service, but many gateway controllers read its EndpointSlices and connect **straight to a pod IP**. Others send to the ClusterIP and let kube-proxy rules choose.

#### Faded practice: you fill the gaps

> [!question] Trace `GET https://shop.example.com/apiary/bees`  
> Same setup. Fill in the blanks.
>
> 1. The load balancer picks a node using only ______. Can it see `/apiary/bees`? ______
> 2. After node 1, the destination is ______.
> 3. The gateway sends the request to Service ______ because ______.
> 4. The receiving pod sees the connection coming from IP ______.

> [!check]- Answer & Why
>
> 1. **IP addresses and ports.** **No**, the path is inside the encrypted stream.
> 2. **10.244.1.5:8443**, the gateway pod. The path has no influence yet.
> 3. **`web`**, because `PathPrefix` matches whole path segments. `/api` matches `/api` and `/api/orders`, but `/apiary` is a different segment. Only `/` matches.
> 4. **10.244.1.5**, the gateway pod, because the gateway opened a new connection. The laptop's address is not the connection's source.

#### Misconception repair 1: "I created the Gateway, so it routes"

With the types installed but no controller, you would see something like this (illustrative):

```text
$ kubectl apply -f shop.yaml
gateway.gateway.networking.k8s.io/shop-gw created
httproute.gateway.networking.k8s.io/shop-routes created

$ kubectl get gateway
NAME      CLASS           ADDRESS   PROGRAMMED   AGE
shop-gw   example-class                          5m
```

`created` means **stored**, not **working**. The blank address is your clue. Check three separate things:

| Piece | Role | If missing |
| --- | --- | --- |
| Object types | Let the API server accept `Gateway` | `apply` fails with "no matches for kind" |
| Controller | Turns objects into proxy configuration | `apply` succeeds, nothing happens |
| Proxy | Accepts and forwards connections | Nothing can answer the request |

Gateway API types are add-ons that are installed separately or bundled by a provider. The `Ingress` type is built in, so an Ingress with no controller is accepted and silently does nothing.

#### Misconception repair 2: "HTTPS means encrypted all the way to my pod"

In the trace, encryption **ends at hop 4**. Hop 5 is plain HTTP across the pod network. If your requirements demand encryption there too, you must configure a second TLS connection from the gateway to the backend. The padlock in the browser tells you nothing about that hop.

---

### Exit Check (Production & Transfer)

Answer both without scrolling up.

> [!question] 1. Explain the cause  
> A colleague says: "Our L4 load balancer handles HTTPS on port 443, so let's add a rule there to send `/api` elsewhere." Explain in two or three sentences why this cannot work, and name what would.

> [!check]- Answer & Why  
> The path is part of the HTTP message, which is **encrypted** as it passes an L4 load balancer that does not terminate TLS. That device reads addresses and ports, and both paths share them. You need an L7 component that **terminates TLS** and then matches the path, such as a gateway proxy with an `HTTPRoute`. A cloud L7 load balancer holding the certificate would also work.

> [!question] 2. Apply it to model serving  
> You expose a language-model server at `https://llm.example.com/v1/chat` through a load balancer and a gateway.
>
> a. Before DNS is set up, you run `curl https://203.0.113.10/v1/chat` and get a certificate error. Why, and how would you test properly?
>
> b. With the name fixed, the gateway returns `404`. Which layers are already proven to work, and where do you look?
>
> c. The server's logs show every request coming from `10.244.1.5`. Is this a fault?
>
> d. Your team wants to route by the `"model"` field in the JSON body. Can the load balancer do it? Can a basic `HTTPRoute`?

> [!check]- Answer & Why  
> **a.** The certificate names `llm.example.com`, not the IP address, so the client's name check fails. Keep the real name and override only the DNS step:
>
> 
>
```bash
curl --resolve llm.example.com:443:203.0.113.10 https://llm.example.com/v1/chat
```
>
> This keeps the correct SNI, certificate check, and `Host` header. Turning checks off with `-k` would hide real certificate problems.
>
> **b.** A `404` is an HTTP reply, so TCP and TLS succeeded, and the load balancer and node path delivered you to something that speaks HTTP. Either the gateway matched no route, or the model server itself has no such path. Check the `HTTPRoute` host name, path, and parent gateway, then the server's handlers. The status code alone does not say which one replied.
>
> **c.** No. That is the gateway pod's address, because the gateway opens its own connection. For the original client, look at `X-Forwarded-For`, but remember it holds only what the gateway saw. If source NAT happened earlier, that is a node address.
>
> **d.** The L4 load balancer cannot, since the body is encrypted when it passes. A basic `HTTPRoute` cannot either: it matches host, path, method, headers, and query parameters, not the body. Have clients put the model name in a header or path, or add an extension or application-level router that reads bodies.

**Exit gate:** draw the path from laptop to pod from memory, mark where TLS ends, and label each hop "sees / chooses by". If you cannot, redo the worked trace.

---

### Retention Anchors

**Core primitives**

- **NodePort:** one port on every node leads to a Service.
- **LoadBalancer:** one external address, built by a provider or add-on.
- **Gateway + HTTPRoute (or Ingress):** L7 rules that a controller turns into proxy behavior.
- **Certificate + private key:** prove the server's name and enable encryption.
- **Termination:** where decryption happens.

**Causal edges**

- DNS → load balancer address → node → proxy pod → **new connection** → application pod.
- Private key at the proxy → TLS ends there → path and headers become readable → L7 routing is possible.
- Object stored → controller notices → proxy configured → traffic flows.

**Boundary conditions: when this exact trace changes**

| Variation | What differs |
| --- | --- |
| Cloud load balancer terminates TLS itself | L7 decisions can happen at hop 2 |
| Load balancer is itself a TCP proxy | It opens its own connection to the node |
| Load balancer sends straight to pod IPs | The node port step is skipped |
| `externalTrafficPolicy: Local` on the Service | Nodes use only their own proxy pods and keep the source address; traffic may spread unevenly |
| TLS passthrough | The gateway does not decrypt, so it cannot route by path |
| Non-HTTP protocol | `HTTPRoute` does not apply |

**Next:** you now know how outside traffic gets in. The next unit, Network Policies, asks which traffic *should* be allowed to reach a pod.
