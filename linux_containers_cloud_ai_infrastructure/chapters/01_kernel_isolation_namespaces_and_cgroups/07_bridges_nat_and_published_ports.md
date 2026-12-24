## Bridges, NAT, and Published Ports

### Advance Organizer

**Where you are.** A network namespace gives a process its own interfaces, addresses, routes, and ports. A veth pair is a virtual cable that connects one namespace to another.

**Two refreshers.**

- *ch01.it06:* each end of a veth pair can sit in a different network namespace, and each namespace consults its own routing table.
- *ch00.it08:* a program usually asks DNS to turn a name into an IP address, then opens a TCP connection to that address and port.

**The problem.** One cable connects two places. Real servers run many isolated processes that must (1) talk to each other, (2) reach the internet, and (3) accept connections from outside. Each need has its own mechanism:

| Need | Mechanism | Plain meaning |
| --- | --- | --- |
| Talk to each other | **Linux bridge** | A network switch made of software, inside the kernel |
| Reach the internet | **IP forwarding + source NAT** | The host passes packets along and replaces the sender address |
| Be reached from outside | **Destination NAT** | The host replaces the destination address and port |

**NAT** means Network Address Translation: rewriting addresses in a packet while it passes through.

> [!question] Entry Prediction  
> Two namespaces, `web` (10.0.0.2/24) and `db` (10.0.0.3/24), are each cabled to a bridge called `br0`. Nothing else is configured.
>
> 1. Can `web` ping `db`?
> 2. Can `web` ping `1.1.1.1`, a server on the internet?
>
> Commit to both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Yes.** Both addresses are in the same subnet, and the bridge passes traffic between its attached cables.
> 2. **No.** `web` has no route to anything outside 10.0.0.0/24, so ping reports `Network is unreachable`. Even after adding a route, two more things are missing. A bridge is only a local switch.

### Concrete-to-Abstract Model

#### The grounded case

Think of a small office. Several computers plug into one switch and can talk to each other. To reach the internet they also need a router that passes their traffic outward. We will build both inside one Linux machine.

Three terms first:

- A **MAC address** is an ID on each network interface, used for delivery within one local network.
- A **frame** is the envelope around an IP packet. It carries a source and destination MAC address.
- A **default route** is the rule "for any destination I have no better route for, send it to this neighbor." That neighbor is the **gateway**.

A bridge reads MAC addresses. It learns which cable leads to which MAC and sends each frame there. It does not change IP addresses.

```mermaid
flowchart LR
    subgraph WEB["namespace web"]
        W["eth0 10.0.0.2<br/>app on port 8000"]
    end
    subgraph DB["namespace db"]
        D["eth0 10.0.0.3"]
    end
    subgraph HOST["host network namespace"]
        B["br0 bridge<br/>10.0.0.1"]
        S["host IP layer<br/>routing and NAT"]
        E["eth0 192.168.1.50"]
    end
    W <-->|veth pair| B
    D <-->|veth pair| B
    B <--> S
    S <--> E
    E <--> R["home router<br/>192.168.1.1"]
    R <--> I["internet"]
```

Giving `br0` the address 10.0.0.1 plugs the **host itself** into that switch. The namespaces can then use the host as their gateway.

#### The checkpoints where rewrites happen

The kernel lets rules act on packets at fixed checkpoints. The `iptables` command adds those rules.

```mermaid
flowchart LR
    IN["packet arrives"] --> PRE["PREROUTING<br/>change destination"]
    PRE --> RT{"routing:<br/>is it for this host?"}
    RT -->|yes| APP["local program"]
    RT -->|"no, and forwarding is on"| FWD["FORWARD<br/>allow or drop"]
    FWD --> POST["POSTROUTING<br/>change source"]
    APP2["local program sends"] --> OUT["OUTPUT<br/>change destination"]
    OUT --> POST
    POST --> EXIT["packet leaves"]
```

This picture is simplified, but the order matters. The destination is rewritten **before** routing, so routing sees the new destination. The source is rewritten **last**, on the way out.

**Forwarding** means accepting a packet addressed to someone else and passing it on. Linux does this only when the setting `net.ipv4.ip_forward` is 1.

#### The invariant

> The NAT rule is chosen on the **first packet** of a connection. The kernel records the choice in a table called **connection tracking** (`conntrack`). Later packets are rewritten from that record, and replies are rewritten **in reverse** automatically. Replies must therefore come back through the machine holding the record.

### Worked Example: Build It One Failure at a Time

Use your snapshot lab VM (Debian or Ubuntu, without Docker or Kubernetes installed). Take a snapshot, then become root with `sudo -i`.

```bash
apt install -y iptables tcpdump conntrack curl python3
ip route get 1.1.1.1     # shows "dev <interface> ... src <host address>"
```

This unit writes `eth0` and `192.168.1.50`. **Substitute your own two values.** If your real network already uses 10.0.0.x, use a different lab subnet such as 10.99.0.x everywhere.

#### Step A: the switch and two cables

```bash
ip netns add web
ip netns add db
ip link add br0 type bridge
ip link set br0 up

# cable for web
ip link add veth-web type veth peer name eth0 netns web
ip link set veth-web master br0      # plug host end into the switch
ip link set veth-web up
ip netns exec web ip link set lo up
ip netns exec web ip addr add 10.0.0.2/24 dev eth0
ip netns exec web ip link set eth0 up

# cable for db
ip link add veth-db type veth peer name eth0 netns db
ip link set veth-db master br0
ip link set veth-db up
ip netns exec db ip link set lo up
ip netns exec db ip addr add 10.0.0.3/24 dev eth0
ip netns exec db ip link set eth0 up
```

**Test:** `ip netns exec web ping -c 1 10.0.0.3` succeeds. `web` asks the local network who has 10.0.0.3, learns its MAC address, and the bridge delivers the frame.

#### Step B: a gateway

```bash
ip addr add 10.0.0.1/24 dev br0
ip netns exec web ip route add default via 10.0.0.1
```

**Why:** `web` now knows where to send non-local traffic. `ping 192.168.1.50` works, because that address belongs to the host and nothing needs forwarding. `ping 1.1.1.1` still fails.

#### Step C: forwarding

```bash
sysctl -w net.ipv4.ip_forward=1
```

**Why:** the host may now pass `web`'s packets out through `eth0`. The ping **still fails**. In a second root terminal, watch the real interface and ping again:

```bash
tcpdump -ni eth0 icmp
```

You will see packets leaving **from 10.0.0.2**. That address means something only behind your host. Your router has no route back to it, so no usable reply arrives.

#### Step D: source NAT

```bash
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 ! -o br0 -j MASQUERADE
```

Read it as: in the NAT table, for packets from the lab subnet that are leaving through anything **except** `br0`, replace the source with the outgoing interface's address. **MASQUERADE** is source NAT that looks up that address for you.

Run a new ping. It succeeds, and `tcpdump` now shows **192.168.1.50** as the sender.

#### The full outbound trace

Here `web` connects to `203.0.113.10:80`, an example address standing in for any web server. `198.51.100.7` stands for your router's public address.

| # | Where | Source → Destination | What changed |
| --- | --- | --- | --- |
| 1 | Leaves `web` | 10.0.0.2:40000 → 203.0.113.10:80 | Frame is addressed to `br0`'s MAC (the gateway) |
| 2 | Host routes it | same IP addresses | New MAC addresses for the next hop |
| 3 | Leaves host `eth0` | **192.168.1.50**:40000 → 203.0.113.10:80 | **Source NAT** by your host |
| 4 | Leaves router | **198.51.100.7**:40000 → 203.0.113.10:80 | **Source NAT** again, by the router |
| 5 | Reply reaches router | 203.0.113.10:80 → 198.51.100.7:40000 | Server answers what it saw |
| 6 | Reply reaches host | 203.0.113.10:80 → **192.168.1.50**:40000 | Router reverses its rewrite |
| 7 | Host sends to `br0` | 203.0.113.10:80 → **10.0.0.2**:40000 | Conntrack reverses the host's rewrite, then routing picks `br0` |

Port numbers usually stay the same through NAT. They are changed if two connections would otherwise collide.

#### Step E: publish a port

To **publish** a port is to make a namespace's service reachable through a port on the host.

```bash
mkdir -p /tmp/site && echo "hello from web" > /tmp/site/index.html
ip netns exec web python3 -m http.server 8000 --bind 0.0.0.0 --directory /tmp/site &

# connections arriving from other machines
iptables -t nat -A PREROUTING -d 192.168.1.50 -p tcp --dport 8080 \
  -j DNAT --to-destination 10.0.0.2:8000

# connections started on the host itself (they skip PREROUTING)
iptables -t nat -A OUTPUT -d 192.168.1.50 -p tcp --dport 8080 \
  -j DNAT --to-destination 10.0.0.2:8000
```

**DNAT** means destination NAT. Test with `curl http://192.168.1.50:8080`, from the VM or from another machine that can reach it.

#### The inbound trace

A client at 192.168.1.20 on your network makes the request.

| # | Where | Source → Destination | What changed |
| --- | --- | --- | --- |
| 1 | Arrives on host `eth0` | 192.168.1.20:52000 → 192.168.1.50:8080 | Nothing yet |
| 2 | PREROUTING | 192.168.1.20:52000 → **10.0.0.2:8000** | **Destination NAT** |
| 3 | Routed to `br0`, reaches `web` | same IP addresses | New MAC addresses; the app sees the client's real address |
| 4 | Reply leaves `web` | 10.0.0.2:8000 → 192.168.1.20:52000 | Sent to the gateway 10.0.0.1 |
| 5 | Leaves host `eth0` | **192.168.1.50:8080** → 192.168.1.20:52000 | Conntrack reverses the destination NAT |

Without step 5, the client would get an answer from an address it never contacted and would reject it.

You can see the record with `conntrack -L -p tcp`. A trimmed, illustrative entry:

```text
src=192.168.1.20 dst=192.168.1.50 sport=52000 dport=8080    <- original direction
src=10.0.0.2 dst=192.168.1.20 sport=8000 dport=52000        <- expected reply
```

### Faded Practice

> [!question] Publish the second service  
> Make a web server in `db`, listening on port **5000**, reachable at host port **8081**. Fill the blanks. One required line is **not shown**, so find it.
>
> 
>
```bash
ip netns exec db python3 -m http.server ____ --bind ______ --directory /tmp/site &
iptables -t nat -A __________ -d 192.168.1.50 -p tcp --dport ____ \
  -j DNAT --to-destination ______________
iptables -t nat -A OUTPUT -d 192.168.1.50 -p tcp --dport 8081 \
  -j DNAT --to-destination 10.0.0.3:5000
```
>
> Then state the source and destination of the reply (a) as it leaves `db` and (b) as it leaves host `eth0`, for client 192.168.1.20:53000.

> [!check]- Answer & Why  
> The missing line:
>
> 
>
```bash
ip netns exec db ip route add default via 10.0.0.1
```
>
> Only `web` received a default route in Step B. Without this line, the request from 192.168.1.20 reaches `db`, but `db` has no route for its reply.
>
> Blanks: `5000`, `0.0.0.0`, `PREROUTING`, `8081`, `10.0.0.3:5000`.
>
> - (a) 10.0.0.3:5000 → 192.168.1.20:53000
> - (b) **192.168.1.50:8081** → 192.168.1.20:53000
>
> No new MASQUERADE rule is needed. The existing one covers 10.0.0.0/24 for connections that `db` starts, and conntrack handles replies to incoming ones.

### Misconception Repair

#### "Plugging into a bridge gives internet access"

It gives access to the **other members of the bridge**. Your build showed that each further ability needed its own piece:

| Added | What started working | Symptom without it (for outside traffic) |
| --- | --- | --- |
| Bridge and veth pairs | `web` ↔ `db` | No local connectivity |
| Bridge address and default route | Reaching the host | `Network is unreachable` |
| `ip_forward=1` | Packets leave the host | Ping times out; nothing on `eth0` |
| MASQUERADE | Replies return | Ping times out; `eth0` shows source 10.0.0.2 |

A firewall can also drop forwarded packets at the FORWARD checkpoint, even when all four pieces are present.

#### "Publishing changes the port the app listens on"

Check both sides:

```bash
ip netns exec web ss -ltn    # shows 0.0.0.0:8000
ss -ltn                      # your rules create no socket on 8080
```

The application still listens on **8000** and knows nothing about 8080. Port 8080 exists as a match condition in a rewrite rule.

Tools such as Docker automate this pattern: `-p 8080:8000` means host port 8080, inside port 8000. By default Docker may also run a helper process that listens on the host port. The application's own port is still 8000.

### Exit Check (Production & Transfer)

Attempt each item before opening its answer.

> [!question] 1. Causal explanation  
> You delete only the MASQUERADE rule. For **new** connections, which of these still work, and why?
>
> - (a) `web` pings `db`
> - (b) Another machine on your network fetches `192.168.1.50:8080`
> - (c) `web` pings `1.1.1.1`

> [!check]- Answer & Why
>
> - (a) **Works.** The bridge delivers it directly. No NAT or forwarding decision at the IP layer is involved.
> - (b) **Works.** The request needs destination NAT, and conntrack reverses that on the reply. Source NAT plays no part.
> - (c) **Fails.** The packet leaves with source 10.0.0.2, which the outside network cannot reply to.
>
> Source NAT serves connections the namespace **starts**. Destination NAT serves connections it **receives**.

> [!question] 2. New situation  
> Inside `web`, `ping 1.1.1.1` works, but `curl http://example.com` says `Could not resolve host`. The same `curl` works on the host. The host's `/etc/resolv.conf`, which names the DNS server to ask, says `nameserver 127.0.0.53`. Explain and fix it.

> [!check]- Answer & Why  
> Routing and NAT are fine, since the ping works. The failure is DNS. 127.0.0.53 is a **loopback** address, and loopback belongs to each network namespace separately. The resolver listens on the host's loopback. Inside `web`, the same address leads to `web`'s own loopback, where nothing is listening.
>
> Give `web` a DNS server it can reach:
>
> 
>
```bash
mkdir -p /etc/netns/web
echo "nameserver 1.1.1.1" > /etc/netns/web/resolv.conf
```
>
> `ip netns exec` mounts this file over `/etc/resolv.conf` for the command it runs. If your network blocks public DNS, use your network's own DNS server address.

> [!question] 3. Diagnose  
> The `web` app is restarted with `--bind 127.0.0.1`. All NAT rules are unchanged. What does a remote client see at `192.168.1.50:8080`, how far does its packet get, and what do you fix?

> [!check]- Answer & Why  
> The client sees **connection refused**. The packet is rewritten to 10.0.0.2:8000, routed to `br0`, and reaches `web`. No socket accepts connections on 10.0.0.2:8000, because the app listens only on 127.0.0.1. `web` sends a refusal, and conntrack rewrites its source back to 192.168.1.50:8080.
>
> Fix the **application's binding** (`0.0.0.0` or `10.0.0.2`). The NAT rules are already correct.

> [!question] 4. Unassisted production  
> Restore your snapshot. Without looking back, build a namespace `api` on a bridge `br1` using 172.30.0.0/24. It must reach the internet by IP address, and its server on port **3000** must be published on host port **9090**.
>
> You pass when:
>
> - `ping 1.1.1.1` works from `api`.
> - `curl` to the host address on port 9090 works from the host.
> - You can name every rewrite in both directions.

> [!check]- Answer & Why  
> Reinstall the packages if your snapshot predates them, and substitute your host address.
>
> 
>
```bash
ip netns add api
ip link add br1 type bridge
ip addr add 172.30.0.1/24 dev br1       # host joins the switch as gateway
ip link set br1 up
ip link add veth-api type veth peer name eth0 netns api
ip link set veth-api master br1
ip link set veth-api up
ip netns exec api ip link set lo up
ip netns exec api ip addr add 172.30.0.2/24 dev eth0
ip netns exec api ip link set eth0 up
ip netns exec api ip route add default via 172.30.0.1
sysctl -w net.ipv4.ip_forward=1         # host may pass packets on
iptables -t nat -A POSTROUTING -s 172.30.0.0/24 ! -o br1 -j MASQUERADE
iptables -t nat -A PREROUTING -d 192.168.1.50 -p tcp --dport 9090 \
  -j DNAT --to-destination 172.30.0.2:3000
iptables -t nat -A OUTPUT -d 192.168.1.50 -p tcp --dport 9090 \
  -j DNAT --to-destination 172.30.0.2:3000
mkdir -p /tmp/site
ip netns exec api python3 -m http.server 3000 --bind 0.0.0.0 --directory /tmp/site &
```
>
> **Rewrites for outbound traffic:** the source changes from 172.30.0.2 to the host address, and the reply's destination changes back. Your router repeats this with its public address.
>
> **Rewrites for published traffic:** the destination changes from host:9090 to 172.30.0.2:3000, and the reply's source changes back.

### Retention Anchors

**Core primitives**

- **Bridge:** delivers frames by MAC address among attached interfaces.
- **IP forwarding:** lets the host pass on packets meant for other machines.
- **Source NAT / MASQUERADE:** rewrites who the packet is from, at POSTROUTING.
- **Destination NAT:** rewrites where the packet is going, at PREROUTING or OUTPUT.
- **Conntrack:** remembers each rewrite and reverses it for replies.

**Causal edges**

- No default route → the namespace cannot send outside its subnet.
- Forwarding off → the host does not pass the packet on.
- No source NAT (in this private-subnet setup) → replies cannot find their way back.
- Destination NAT → new address and port in the packet, with the app's listening socket unchanged.

**Where the model needs more care**

- If the FORWARD policy is `DROP` (common with Docker installed), you also need rules allowing traffic in and out of the bridge. Check with `iptables -L FORWARD -n`.
- The rules here do not publish on `127.0.0.1:8080`. Loopback needs extra handling.
- A namespace calling a published host address that leads back onto its own bridge can fail, because the reply may cross the bridge directly and skip the reverse rewrite.
- Rule changes may not affect connections that conntrack already tracks. Test with new ones.
- These `ip`, `sysctl`, and `iptables` changes do not survive a reboot unless you save them.
- Publishing adds no password or access check. Anyone who can reach the host port may reach the app, unless a firewall blocks them.
- This unit covers IPv4. IPv6 networks often route addresses directly, without NAT.

**Next:** ch01.it08, User Namespaces and UID Mapping.
