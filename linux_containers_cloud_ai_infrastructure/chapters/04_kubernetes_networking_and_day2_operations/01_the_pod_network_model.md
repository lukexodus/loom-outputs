## The Pod Network Model

### Advance Organizer

You have already built the parts. A **network namespace** gives a process its own interfaces, addresses, routes and ports. A **veth pair** is a virtual cable with two ends. A **bridge** is a virtual switch that joins several cables. **NAT** (network address translation) rewrites addresses on packets as they pass.

Two quick refreshers:

- **Pods:** a pod is one or more containers sharing a network and volumes, and a Deployment creates new pods to replace lost ones.
- **Published ports:** on a single Docker host, outsiders reach a container on the default bridge through destination NAT on a host port.

The new problem is that a **cluster** has many machines (**nodes**), and any pod may need to talk to any other. Publishing and tracking a host port for every pod would be painful. Kubernetes instead makes three arrangements, which are this unit's new ideas:

1. **One IP per pod.**
2. **Pod-to-pod routing without NAT.**
3. A **CNI plugin** does the wiring.

#### Words you need first

| Term | Plain meaning |
| --- | --- |
| Packet | A chunk of data labeled with a source IP and a destination IP |
| Route | A rule: "for this address range, send the packet this way" |
| Gateway | The next device you hand a packet to when the destination is not on your local link |
| MAC address | The address used for delivery across one local link, such as through a bridge |
| Pod range | A block of IP addresses (CIDR) set aside for pods |

> [!question] Entry Prediction  
> Pod A (`10.244.1.2`) runs on node1 (`192.168.50.11`). It sends an HTTP request to Pod C (`10.244.2.2`) on node2 (`192.168.50.12`).
>
> Which source address does Pod C's server see: **(a)** `192.168.50.11`, **(b)** `10.244.1.2`, or **(c)** `127.0.0.1`? Commit to one, with a reason.

> [!check]- Answer & Why  
> **(b) `10.244.1.2`**, Pod A's own address. Nodes *forward* the packet toward its destination without rewriting the addresses on it.
>
> If you chose (a), you applied the source NAT you saw with Docker's outbound traffic. That is reasonable, but Kubernetes requires that pod-to-pod traffic not be translated. (c) is impossible here: `127.0.0.1` never leaves its own network namespace.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (build two "nodes" by hand)

You can imitate a two-node cluster inside one lab VM. Each "node" and each "pod" below is just a network namespace. A veth pair plays the cable between the nodes.

Take a VM snapshot first. The lab assumes an Ubuntu-like system with `ip`, `ping`, `curl`, `python3` and `sysctl`. Save this as `pods.sh` and run `sudo bash pods.sh`.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 2 pretend nodes + 3 pretend pods
for ns in node1 node2 podA podB podC; do
  ip netns add "$ns"
  ip -n "$ns" link set lo up
done

# The network between the nodes: one virtual cable
ip link add eth0 netns node1 type veth peer name eth0 netns node2
for i in 1 2; do
  ip -n "node$i" addr add "192.168.50.1$i/24" dev eth0
  ip -n "node$i" link set eth0 up

  # A bridge per node; it is also the gateway for that node's pods
  ip -n "node$i" link add br0 type bridge
  ip -n "node$i" addr add "10.244.$i.1/24" dev br0
  ip -n "node$i" link set br0 up
  ip netns exec "node$i" sysctl -qw net.ipv4.ip_forward=1
done

# Wire one pod. Arguments: $1=pod $2=node $3=node-side name $4=IP $5=gateway
add_pod() {
  ip link add eth0 netns "$1" type veth peer name "$3" netns "$2"
  ip -n "$2" link set "$3" master br0      # plug cable into the bridge
  ip -n "$2" link set "$3" up
  ip -n "$1" addr add "$4/24" dev eth0     # the pod's one IP
  ip -n "$1" link set eth0 up
  ip -n "$1" route add default via "$5"
}
add_pod podA node1 vethA 10.244.1.2 10.244.1.1
add_pod podB node1 vethB 10.244.1.3 10.244.1.1
add_pod podC node2 vethC 10.244.2.2 10.244.2.1

# Cross-node routes: "that pod range is reached through that node"
ip -n node1 route add 10.244.2.0/24 via 192.168.50.12
ip -n node2 route add 10.244.1.0/24 via 192.168.50.11
```

#### Test it

A ping reply carries a **TTL**, a counter that drops by 1 each time a packet is routed. A bridge does not lower it.

```bash
sudo ip netns exec podA ping -c1 10.244.1.3   # same node:  expect ttl=64
sudo ip netns exec podA ping -c1 10.244.2.2   # other node: expect ttl=62
```

The value 64 means no routing happened. The value 62 means two routing steps happened, one in each node.

Now start a server in Pod C (terminal 1), then call it from Pod A (terminal 2):

```bash
# terminal 1
sudo ip netns exec podC python3 -m http.server 8080 --bind 0.0.0.0
# terminal 2
sudo ip netns exec podA curl -s http://10.244.2.2:8080/
```

Terminal 1 logs a line beginning `10.244.1.2`. The server saw Pod A's real address. Keep the lab running for the misconception tests below.

#### Step 2: Representational (the picture and the trace)

```mermaid
flowchart LR
  subgraph N1["node1 (192.168.50.11)"]
    A["podA eth0<br/>10.244.1.2"]
    B["podB eth0<br/>10.244.1.3"]
    BR1["br0<br/>10.244.1.1"]
    E1["node1 eth0"]
    A ---|veth pair| BR1
    B ---|veth pair| BR1
    BR1 ---|node1 routing| E1
  end
  subgraph N2["node2 (192.168.50.12)"]
    E2["node2 eth0"]
    BR2["br0<br/>10.244.2.1"]
    C["podC eth0<br/>10.244.2.2"]
    E2 ---|node2 routing| BR2
    BR2 ---|veth pair| C
  end
  E1 ---|network between nodes| E2
```

**Worked Example 1: same node (Pod A → Pod B)**

| Step | What happens | Why |
| --- | --- | --- |
| 1 | Pod A sees that `10.244.1.3` is inside its own `10.244.1.0/24` | No gateway is needed for a local-link neighbor |
| 2 | Pod A asks the local link which MAC address holds `10.244.1.3` | A bridge delivers by MAC address |
| 3 | The frame (the packet in its local-link envelope) crosses Pod A's veth into `br0` | The veth is the only way out of the namespace |
| 4 | `br0` passes it down Pod B's veth | The bridge has learned which port leads to that MAC |
| 5 | Pod B receives: source `10.244.1.2`, destination `10.244.1.3` | Nothing rewrote the IP addresses |

**Worked Example 2: across nodes (Pod A → Pod C)**

| Step | Decision or action | Why | Source → destination IP |
| --- | --- | --- | --- |
| 1 | Pod A sends to gateway `10.244.1.1` | `10.244.2.2` is outside Pod A's range | `10.244.1.2 → 10.244.2.2` |
| 2 | Packet crosses the veth to node1's `br0` | The gateway address lives on the bridge | unchanged |
| 3 | node1 matches `10.244.2.0/24 via 192.168.50.12` | It knows which node holds that pod range | unchanged |
| 4 | Packet goes out node1's `eth0`, addressed at link level to node2's MAC | `via` picks the next receiver | unchanged |
| 5 | node2 matches `10.244.2.0/24` on `br0` | That range is directly attached here | unchanged |
| 6 | Bridge and veth deliver to Pod C | Same as the same-node case | unchanged |

The key point is in step 4: **`via` chooses who gets the packet next. It does not change the destination written on the packet.**

The reply makes the same journey in reverse, so node2 also needs a route back to `10.244.1.0/24`.

#### Step 3: Faded Example (you fill the gaps)

> [!question] Add a third node  
> node3 is `192.168.50.13`, on the same network as the others. Its pod range is `10.244.3.0/24`, its bridge is `10.244.3.1`, and it hosts Pod D (`10.244.3.2`).
>
> Fill in the missing routes:
>
> - node1: `10.244.3.0/24 via ____`
> - node2: `10.244.3.0/24 via ____`
> - node3: `10.244.1.0/24 via ____`
> - node3: `____ via 192.168.50.12`
>
> Then trace Pod D → Pod B (`10.244.1.3`):
>
> 1. Pod D hands the packet to gateway `____`.
> 2. node3 matches route `____`.
> 3. Between the nodes, the IP source is `____` and the destination is `____`.
> 4. node1 delivers through `____`, then `____`.

> [!check]- Answer & Why  
> Routes: node1 and node2 both use `via 192.168.50.13`. node3 uses `10.244.1.0/24 via 192.168.50.11` and `10.244.2.0/24 via 192.168.50.12`.
>
> Trace:
>
> 1. `10.244.3.1`, because the destination is outside Pod D's range.
> 2. `10.244.1.0/24 via 192.168.50.11`.
> 3. `10.244.3.2` → `10.244.1.3`, unchanged because forwarding is not NAT.
> 4. `br0`, then Pod B's veth.
>
> Notice that adding one node forced changes on *every* existing node. That is why real clusters automate these routes.

#### Step 4: Abstract (the invariant rules)

Now strip away the specific addresses. The Kubernetes network model requires:

1. **Each pod gets its own IP, unique in the cluster.** All containers in the pod share it, along with one set of ports.
2. **Any pod can reach any other pod at that IP without NAT**, on the same node or a different one.
3. **Node agents, such as the kubelet, can reach the pods on their own node.**

This unit assumes nothing has been configured to block traffic. These rules say *what must be true*. They do not say *how* to build it: bridges and `via` routes are one valid way.

---

### First-Principles Mechanism & Misconceptions

#### Why give every pod an IP?

Suppose pods shared their node's IP. Two web pods on one node could not both listen on port 8080. Someone would have to assign spare ports, record them and tell every caller.

With its own IP, each pod behaves like a small separate machine. Every copy of your app can use port 8080, and the address a pod has is the address its peers see.

#### Who does the wiring? The CNI plugin

**CNI** (Container Network Interface) is a standard for how a container runtime asks another program to set up networking. That program is the **CNI plugin**. Your `add_pod` function played its role.

The sequence when a pod lands on a node:

1. The **scheduler** picks the node.
2. That node's **kubelet** asks the **container runtime** to create the pod's **sandbox**: the shared network namespace, typically held open by a tiny placeholder "pause" container.
3. The runtime runs the CNI plugin with the command `ADD` and the location of the namespace.
4. The plugin creates the interface, gets a free address from an **IPAM** component (IP address management, the bookkeeper of used addresses), and sets routes.
5. The plugin returns the address, which is reported in the pod's status.
6. The app containers start inside that namespace.

When the sandbox is removed, the runtime calls `DEL` and the address is freed for reuse.

`ADD` wires up *one local pod*. Keeping routes to *other nodes* current is usually the job of an agent that the plugin's software runs on each node. Without a working network plugin, a node is reported as not ready.

#### Misconception 1: "Separate pods can reach each other through localhost"

**Predict.** The server is still running in Pod C. What do these two commands do?

```bash
sudo ip netns exec podC curl -sS http://127.0.0.1:8080/
sudo ip netns exec podA curl -sS http://127.0.0.1:8080/
```

> [!question] Which succeeds?  
> Decide for each command before running it.

> [!check]- Answer & Why  
> The first **succeeds**. The second fails with **connection refused**.
>
> **Refute:** `127.0.0.1` means "this network namespace", not "this cluster" or "this node". Pod A's loopback has no listener on 8080.
>
> **Repair:** containers in the **same pod** share a namespace, so `localhost` works between them. **Different pods**, even on the same node, must use a network address such as the pod IP.

#### Misconception 2: "A pod's IP survives the pod being replaced"

**Predict.** A Deployment runs one database pod, and your web app has that pod's IP typed into its settings. You delete the database pod. The Deployment restores the count to one.

> [!question] Does the web app reconnect?  
> Answer yes, no or "not guaranteed", and name the reason.

> [!check]- Answer & Why  
> **Do not count on it.** The replacement is a *new pod* with a new sandbox, so IPAM assigns an address afresh. It may even land on another node, with a different pod range.
>
> Illustrative output from `kubectl get pods -o wide` (kubectl is the command-line client for the API server):
>
> 
>
```text
before:  db-6f7b9-x2k4p   Running   10.244.1.3   node1
after:   db-6f7b9-q8m1z   Running   10.244.2.7   node2
```
>
> **Repair:** a pod IP belongs to one pod's sandbox, not to "the database". The Deployment preserves the *number* of pods, not their identity or address. An old address may later be handed to an unrelated pod.

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| A container crashes and restarts inside its pod | The sandbox survives, so the IP normally stays |
| The sandbox is recreated, for example after a node reboot | The IP can change, even for the same pod object |
| A pod sets `hostNetwork: true` | It uses the node's namespace and IP, so port clashes return |
| A pod calls something outside the cluster | The node usually applies source NAT; the no-NAT rule covers pod-to-pod traffic |
| A cluster runs both IPv4 and IPv6 (dual-stack) | A pod can have one address of each kind |
| The server listens only on `127.0.0.1` | The network path works, but other pods are refused |

---

### Contrasting Cases

Real plugins satisfy the same rules with different data paths.

| Case | Path between nodes | Pod source IP preserved? | Fits the pod model? |
| --- | --- | --- | --- |
| **Direct routes** (your lab; Flannel `host-gw` mode) | Node routes point to peer nodes; nodes must share a local link | Yes | Yes |
| **Encapsulation** (for example, VXLAN) | The pod packet is wrapped inside a node-to-node packet, then unwrapped | Yes | Yes |
| **Routes without a bridge** (Calico's common setup) | Each node has a route per local pod, straight to its veth | Yes | Yes |
| **Non-example: NAT to the node IP** | The source is rewritten from the pod IP to the node IP | **No** | **No** |

Wrapping and rewriting can look alike on the network between nodes, so compare them carefully:

```text
Direct:        [10.244.1.2 → 10.244.2.2 | data]
Encapsulated:  [192.168.50.11 → 192.168.50.12 | [10.244.1.2 → 10.244.2.2 | data]]
NAT:           [192.168.50.11 → 10.244.2.2 | data]      original source is gone
```

Encapsulation adds an outer envelope and leaves the inner letter intact. NAT changes what is written on the letter.

---

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening its key.

> [!question] 1. Mechanism recall  
> From memory, describe how a pod gets its address. Then trace a request from that pod to a pod on another node, using direct routes and a bridge. Name each decision point.

> [!check]- Answer & Why  
> **Setup:** kubelet → runtime creates the sandbox → runtime runs CNI `ADD` → the plugin creates a veth pair, gets an IP from IPAM, attaches the node end to the bridge and sets routes.
>
> **Path:** source pod routing table (destination is not local, so use the gateway) → veth → node bridge → source node routing table (that pod range is via the peer node) → node network → destination node routing table (range is on the local bridge) → bridge → veth → destination pod.
>
> Both pod IPs stay unchanged. If your trace rewrote one, you added NAT. If it had no route on the source node, the node would not know where the far pod range lives.

> [!question] 2. Discrimination  
> Which observations break the pod network model?
>
> A. Pod C logs `192.168.50.11` (node1's IP) for a request from Pod A.  
> B. A capture between nodes shows node IPs on the outside and pod IPs inside.  
> C. A public website logs a node-side address for a request from a pod.  
> D. Two pods on one node both listen on port 8080.

> [!check]- Answer & Why  
> **Only A.** The pod's source address was translated on pod-to-pod traffic.
>
> B is encapsulation: the original packet is intact inside. C is outbound traffic leaving the cluster, where NAT is normal. D is expected, since each pod has its own IP and port space.

> [!question] 3. Novel transfer  
> A cluster uses direct routes. You move half the nodes to another rack, behind a physical router that knows only node addresses. Each node sends traffic for far pod ranges to its rack's router. Pods on nearby nodes still talk, but cross-rack requests time out. Explain why and propose two fixes.

> [!check]- Answer & Why  
> The router receives a packet destined for a `10.244.x.x` address and has **no route for that pod range**, so it cannot deliver it correctly. A node can only choose its next receiver. Every router after it makes its own decision from the destination IP.
>
> **Fix 1:** teach the routers the pod ranges and which node holds each one. **Fix 2:** use encapsulation, so routers see only node IPs, which they already understand.
>
> Adding NAT would hide the pod addresses from the router, but it would break the no-NAT rule.

> [!question] 4. Spiral link (published ports and binding)  
> (a) Why can Pod A call Pod C on port 8080 without publishing a port, unlike an outside client reaching a container on Docker's default bridge?
>
> (b) Pod A can ping Pod C, but `curl` to Pod C's IP on 8080 is refused. Give a likely cause and a check.

> [!check]- Answer & Why  
> **(a)** Pod C's IP is itself routable from Pod A, so the packet can be addressed directly to the pod and its real port. Publishing uses destination NAT to turn a *host* address and port into a *container* address and port. That translation is unnecessary here.
>
> **(b)** Ping shows that the IP path works, not that a program accepts TCP connections. A likely cause is that the server is not listening on 8080, or is bound only to `127.0.0.1`. Inspect listening sockets *inside Pod C's namespace* (in the lab: `sudo ip netns exec podC ss -ltn`). The listener should be on `0.0.0.0:8080` or the pod IP.

> [!question] 5. Break and diagnose  
> In the lab, you are about to run the commands below. Predict the result and explain it.
>
> 
>
```bash
sudo ip -n node2 route del 10.244.1.0/24
sudo ip netns exec podA curl -sS --max-time 3 http://10.244.2.2:8080/
```

> [!check]- Answer & Why  
> `curl` **times out**. node1 still knows how to reach Pod C, but node2 has no route back to Pod A's range, so the connection can never complete. Depending on kernel settings, node2 may discard the incoming packet or the reply.
>
> A working route in one direction is not a working connection. Restore it with `sudo ip -n node2 route add 10.244.1.0/24 via 192.168.50.11`.

When finished, remove the lab. Stop the server with Ctrl+C, then run:

```bash
for ns in node1 node2 podA podB podC; do sudo ip netns del "$ns"; done
```

---

### Retention Anchors

**Primitives**

- **One IP per pod:** containers in a pod share it; different pods do not.
- **No NAT between pods:** the receiver sees the sender's pod IP.
- **CNI plugin:** the program that wires a pod's namespace when the runtime asks.

**Causal edges**

- New sandbox → CNI `ADD` → interface, IP and routes.
- Same node, bridge design → veth → bridge → veth.
- Different nodes → the pod range must be reachable by routes, or the packet must be encapsulated.
- Own IP per pod → the same port can be reused across pods.
- Missing return route → the connection times out.

**Refuted misconceptions**

- ~~`localhost` reaches another pod.~~ It reaches only the current network namespace.
- ~~A replacement pod keeps the old IP.~~ A pod IP is temporary, so do not build on it.

**Next:** since pod addresses come and go, the next unit addresses how callers find a changing set of pods reliably.
