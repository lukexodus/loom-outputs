## DHCP: how a host gets its configuration

### Advance Organizer

**Goal.** Narrate from memory the four messages a host exchanges to get its network settings, naming the MAC, IP, and UDP port values on each one. Predict what a host looks like when nobody answers. Link each delivered setting to the forwarding decision it enables.

**Prerequisites (one-line refreshers).**

- *UDP (ch07.it02):* a datagram service addressed by port, with no handshake and no retransmission, so any protocol on top must handle its own retries.
- *Where does the host send it? (ch05.it04):* the host ANDs the destination with its mask to check "same subnet?"; if not, it uses the default route toward a gateway chosen by longest-prefix match.
- *Special-purpose addresses (ch04.it04):* `0.0.0.0` means "this host, address not yet known", `255.255.255.255` means "everyone on this link", and `169.254.0.0/16` is the self-assigned link-local range.

**When this applies.** Whenever a host joins a network: boot, cable plugged in, Wi-Fi association, or a timer expiring. It is also your first suspect when a host shows "link up" but nothing works, especially with a `169.254.x.y` address.

**New terms, pre-trained.**

- **DHCP** (Dynamic Host Configuration Protocol) is how a host asks a server on its local network for the settings it needs.
- A **lease** is a time-limited loan of those settings.
- A **pool** is the range of addresses a server is allowed to hand out.
- An **option** is a labeled extra field inside a DHCP message, such as "gateway = ...".

> [!question] Entry Prediction  
> A new laptop is plugged into a wall port. The link light is on, but the laptop has no IP address, no mask, and no gateway. A DHCP server on the same subnet is ready to give out `192.168.1.50`. Using only what you already know:
>
> 1. What source IP and destination IP can the laptop's very first packet carry?
> 2. What destination MAC address goes in the frame?
> 3. Which UDP ports are involved?
> 4. Why would the "obvious" plan (send a packet to the server's IP address) fail?

> [!check]- Answer & Why
>
> 1. **Source `0.0.0.0`, destination `255.255.255.255`.** The laptop owns no address yet, so the only honest source is "unspecified". It does not know the server's address, so it addresses everyone on the link.
> 2. **`ff:ff:ff:ff:ff:ff`** (link-layer broadcast). A switch floods this frame out every port in the broadcast domain, which is how the unknown server hears it.
> 3. **UDP source port 68 → destination port 67.** Port 67 is where DHCP servers listen, and port 68 is where clients listen for replies.
> 4. The plan needs two things the laptop lacks: the server's IP address, and an IP address of its own to put in the source field. The conversation must start from nothing, and broadcast is the only addressing that works with nothing.

### Conceptual Why + Worked Example

#### Concrete first: the lobby

Imagine arriving at a new office with empty hands. You stand in the lobby and call out, "I need a desk and a phone extension!" Anyone with the authority to answer may reply, "Desk 50 is free." You say, "Desk 50, please." The receptionist confirms and hands you a card showing your desk number, a floor plan, the door to the rest of the building, the directory number, and an expiry date.

| Lobby | DHCP |
| --- | --- |
| Shouting to the room | Broadcast |
| Desk number | IP address |
| Floor plan | Subnet mask |
| Door to the rest of the building | Default gateway |
| Directory | DNS server address |
| Expiry date on the card | Lease time |

The analogy leaks in one place: your shout reaches only the lobby, and DHCP broadcasts likewise reach only one broadcast domain.

> [!warning] Misconception check  
> **"The client already has an IP address when the conversation starts."** It does not. The first two client messages carry source `0.0.0.0`. DHCP exists because the host has nothing.
>
> **"DHCP just hands out an IP address."** The address is one item. The server delivers a bundle: address, mask, gateway, DNS server address, and lease time.

#### Representational: why four messages (DORA)

The four messages are **D**iscover, **O**ffer, **R**equest, **A**cknowledge.

- **Discover** is a broadcast: "Any DHCP server out there?"
- **Offer** is a server saying "I could give you this address and these settings." It is a tentative reservation, not a commitment.
- **Request** is another broadcast: "I accept the offer from server X." It is broadcast because more than one server may have answered. Every server hears which offer won, and the losers release their reserved address.
- **Acknowledge** (ACK) is the server committing the lease and delivering the final settings. If the server must refuse, it sends a **NAK** (negative acknowledgment) instead, and the client starts over.

A random 4-byte **transaction ID** (`xid`) chosen by the client ties the four messages together. Since the server cannot identify the client by IP address, the client's MAC is also written inside the DHCP payload. Only the fields we use are shown below.

| Field | Offset | Width (bytes) | Meaning |
| --- | --- | --- | --- |
| `xid` | 4 | 4 | Transaction ID, echoed in every reply |
| `ciaddr` | 12 | 4 | Client's current address (0 if none) |
| `yiaddr` | 16 | 4 | "Your" address: the one being offered |
| `giaddr` | 24 | 4 | Relay agent's address (0 if no relay) |
| `chaddr` | 28 | 16 | Client's hardware (MAC) address |

```mermaid
sequenceDiagram
    participant C as Client (no IP yet)
    participant S as DHCP server 192.168.1.1
    C->>S: 1 DISCOVER<br/>IP 0.0.0.0 to 255.255.255.255, UDP port 68 to 67<br/>frame to ff:ff:ff:ff:ff:ff
    S->>C: 2 OFFER<br/>IP 192.168.1.1 to 192.168.1.50, UDP port 67 to 68<br/>yiaddr 192.168.1.50 plus settings
    C->>S: 3 REQUEST<br/>IP 0.0.0.0 to 255.255.255.255, UDP port 68 to 67<br/>"I take 192.168.1.50 from server 192.168.1.1"
    S->>C: 4 ACK<br/>IP 192.168.1.1 to 192.168.1.50, UDP port 67 to 68<br/>final settings plus lease time
    Note over C: Only now does the client configure 192.168.1.50
```

#### Worked example: one laptop, one server

**Setup.** The laptop's MAC is `52:54:00:aa:00:01`. The server is a router at `192.168.1.1` with MAC `52:54:00:00:00:01`. The pool is `192.168.1.50–192.168.1.99`.

| # | Message | Ethernet src → dst | IP src → dst | UDP ports | Carries |
| --- | --- | --- | --- | --- | --- |
| 1 | DISCOVER | `52:54:00:aa:00:01` → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 | `xid`, `chaddr` = laptop MAC |
| 2 | OFFER | `52:54:00:00:00:01` → `52:54:00:aa:00:01` | `192.168.1.1` → `192.168.1.50` | 67 → 68 | `yiaddr` = `192.168.1.50`, mask, gateway, DNS, lease 86400 s |
| 3 | REQUEST | `52:54:00:aa:00:01` → `ff:ff:ff:ff:ff:ff` | `0.0.0.0` → `255.255.255.255` | 68 → 67 | same `xid`; "requested address `192.168.1.50`, server `192.168.1.1`" |
| 4 | ACK | `52:54:00:00:00:01` → `52:54:00:aa:00:01` | `192.168.1.1` → `192.168.1.50` | 67 → 68 | same settings, lease confirmed |

**Why each step looks the way it does.**

1. **DISCOVER.** The laptop has no address and does not know any server's address. Every field in the table follows from those two gaps.
2. **OFFER.** The server learned the laptop's MAC from the frame's source field (and from `chaddr`), so it can write that MAC as the destination. It does not need ARP, and ARPing for `192.168.1.50` would be pointless because the laptop does not own that address yet. Many servers instead broadcast the offer (`ff:ff:...` / `255.255.255.255`), which is also legal. Either way the laptop recognizes the reply by its `xid`.
   - *Spiral (ch03.it05):* the switch learned the laptop's port from the DISCOVER's source MAC, so a unicast OFFER goes out one port, not all of them.
3. **REQUEST.** The laptop still has no address, so it still uses `0.0.0.0`. The message is a broadcast so that any other server that also made an offer learns it lost.
4. **ACK.** The laptop now configures `192.168.1.50` on its interface. Before relying on it, many clients send an ARP probe (*spiral, ch05.it05*): "who has `192.168.1.50`?", with sender IP `0.0.0.0`. Silence means the address is free. A reply means a duplicate, and the client sends a DECLINE message and restarts.

**From settings to forwarding.** The settings in the ACK become the host's forwarding tables:

| Delivered parameter | Value | The forwarding decision it enables |
| --- | --- | --- |
| Address | `192.168.1.50` | Source IP of every packet; the address the host answers ARP for |
| Mask | `255.255.255.0` | Same-subnet test; creates the on-link route `192.168.1.0/24` |
| Gateway | `192.168.1.1` | Default route (`0.0.0.0/0`): next hop for every off-subnet destination |
| DNS server address | `192.168.1.1` | Stored for later: the machine that will translate hostnames to addresses (next unit) |
| Lease time | 86400 s | Timer: how long all of the above stay valid |

On Linux the result looks like this (`proto dhcp` appears with common network managers):

```
$ ip route
default via 192.168.1.1 dev eth0 proto dhcp src 192.168.1.50
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

The first packet to an outside destination, say `93.184.216.34`, fails the same-subnet test. Longest-prefix match picks the default route. The host ARPs for `192.168.1.1`'s MAC and sends the frame there.

#### Relay agents: when the server is on another subnet

A router does not forward broadcasts, so a DISCOVER stops at the edge of its broadcast domain. A company would not want one DHCP server per subnet. A **relay agent** (a router interface configured to forward DHCP) solves this. It hears the broadcast and sends a new unicast packet to the server, stamping its own interface address into `giaddr`.

```mermaid
flowchart LR
    C["Client on 192.168.1.0/24"] -->|"1 broadcast DISCOVER"| R["Router interface 192.168.1.254 (relay agent)"]
    R -->|"2 new unicast packet, giaddr = 192.168.1.254, UDP port 67 to 67"| S["DHCP server 10.0.0.5"]
    S -->|"3 OFFER sent to 192.168.1.254"| R
    R -->|"4 OFFER delivered on the client's link"| C
```

The server reads `giaddr`, sees `192.168.1.254` belongs to `192.168.1.0/24`, and picks an address and settings from that subnet's pool, with `192.168.1.254` as the gateway. That is how one server serves many subnets.

#### The lease as a state machine

The lease turns DHCP into a cycle. With lease length $L$, the standard default timers are:

$$
T_1 = 0.5 \times L, \qquad T_2 = 0.875 \times L
$$

For $L = 86400$ s, $T_1 = 43200$ s (12 h) and $T_2 = 75600$ s (21 h).

| State | Event | Action | Next state |
| --- | --- | --- | --- |
| INIT | Link comes up | Broadcast DISCOVER | SELECTING |
| SELECTING | OFFER arrives | Broadcast REQUEST | REQUESTING |
| REQUESTING | ACK arrives | Configure address, start timers | BOUND |
| REQUESTING | NAK arrives | Discard, start over | INIT |
| BOUND | $T_1$ expires | **Unicast** REQUEST to the same server | RENEWING |
| RENEWING | ACK arrives | Restart timers | BOUND |
| RENEWING | $T_2$ expires | **Broadcast** REQUEST to any server | REBINDING |
| REBINDING | ACK arrives | Restart timers | BOUND |
| REBINDING | Lease expires | Stop using the address | INIT |

### Faded Example

**Scenario.** Host B receives an ACK with address `192.168.1.60`, mask `255.255.255.0`, DNS `192.168.1.1`, and lease 3600 s. The server's configuration forgot to include a gateway.

1. *(Given)* The interface is configured with `192.168.1.60/24`.
2. The kernel creates the on-link route: `____`.
3. `ping 192.168.1.20`: `192.168.1.60` AND mask = `____`; `192.168.1.20` AND mask = `____`. These are (equal / different), so the host ARPs for `____` directly.
4. `ping 8.8.8.8`: `8.8.8.8` AND mask = `____`. Is there a matching route? `____`. The expected error is `____`.
5. $T_1 = $ `____` s and $T_2 = $ `____` s.

> [!question] Fill in the blanks  
> Work through steps 2–5 before opening the answer.

> [!check]- Answer & Why  
> 2. `192.168.1.0/24 dev eth0 scope link`. The address and mask alone define the subnet, so this route exists even without a gateway.  
> 3. Both AND to `192.168.1.0`, so they are **equal** and the destination is on-link. The host ARPs for `192.168.1.20` itself, because no router is needed. The ping succeeds.  
> 4. `8.8.8.8` AND `255.255.255.0` = `8.8.8.0`, which does not match `192.168.1.0/24`. No default route exists, because the gateway option was the only thing that would have created one. The lookup fails with **"Network is unreachable"** before any packet is sent.  
> 5. $T_1 = 0.5 \times 3600 = 1800$ s and $T_2 = 0.875 \times 3600 = 3150$ s.
>
> The lesson is that one missing option leaves the host half-working: local traffic is fine and everything off-subnet is dead. That pattern points at the delivered parameters, not at the cable or the server's reachability.

### Boundary Conditions & Failure Modes

#### No server answers

The client's DISCOVER gets no OFFER. Since UDP never retransmits for it, the DHCP client retries itself. A common pattern (the RFC 2131 suggestion, with jitter) is to wait about 4 s, then 8 s, then 16 s, then 32 s, doubling up to about 64 s. After enough failures, behavior varies by system:

- Many systems fall back to a self-assigned `169.254.x.y/16` link-local address (Windows calls this "autoconfiguration").
- Some Linux setups keep retrying and leave the interface with no address at all.

Either way the host has **no default route**, so nothing off-link works.

```
$ sudo tcpdump -n -e -v -i eth0 'udp port 67 or udp port 68'   (abridged)
12:00:00  52:54:00:aa:00:01 > ff:ff:ff:ff:ff:ff  0.0.0.0.68 > 255.255.255.255.67: DHCP Discover
12:00:04  52:54:00:aa:00:01 > ff:ff:ff:ff:ff:ff  0.0.0.0.68 > 255.255.255.255.67: DHCP Discover
12:00:12  ...  DHCP Discover
12:00:28  ...  DHCP Discover       (no Offer anywhere)

$ ip -4 addr show dev eth0
    inet 169.254.37.12/16 scope link
```

**The signature:** repeated DISCOVERs with growing gaps, no OFFERs, and a link-local address. This is "nothing arrives", so use divide-and-conquer with captures at both ends. The client-side capture shows DISCOVERs leaving, which proves the host and cable work.

| Server-side capture shows | Meaning | Next test |
| --- | --- | --- |
| DISCOVERs arrive, no OFFER leaves | Server ignores the client | Check the pool (exhausted?), server logs, and whether the server has a pool matching this subnet |
| OFFER leaves, client never sees it | Reply is lost on the way back | Check the return path (VLAN, filtering) |
| DISCOVERs never arrive | Broadcast is not reaching the server | Wrong VLAN or port, a firewall dropping UDP 67/68, or no relay agent (below) |

**The relay version.** If the server is on another subnet and the router has no relay configured, the broadcast dies at the router. The server never sees a DISCOVER. If the relay points to the wrong server address, the same symptom appears. If the server has no pool for the `giaddr` subnet, it receives the request but stays silent. Compare captures on both sides to tell these apart.

#### Other breakpoints

- **Wrong or partial parameters.** A missing gateway gives the half-working host above. A wrong mask makes the same-subnet test give wrong answers.
- **Two servers answer.** Because DISCOVER is a broadcast, every server on the link hears it, including a rogue one (such as a home router plugged into a wall port). Clients usually take the first OFFER, which can mean a wrong subnet or gateway with no error message. Two OFFERs in one capture is the tell.
- **Lease runs out mid-session.** If the server is unreachable at $T_1$ and $T_2$, the host must drop its address at expiry, and every open connection breaks at once.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A user reports, "The Wi-Fi shows connected, but nothing loads." On their machine, `ip -4 addr` shows `169.254.80.7/16`, and `ip route` shows only `169.254.0.0/16 dev wlan0`. You capture on the laptop for 30 seconds and see DISCOVERs at roughly 0, 4, 12, and 28 s, with no replies.
>
> 1. Narrate what the laptop is doing and what it has not yet received.
> 2. What does the capture prove, and what does it not prove?
> 3. Name two hypotheses and one discriminating test for each.

> [!check]- Answer & Why
>
> 1. The client is in INIT/SELECTING. It broadcasts DISCOVERs (source `0.0.0.0:68`, destination `255.255.255.255:67`, frame to `ff:ff:ff:ff:ff:ff`) and retries with doubling gaps. It never received an OFFER, so it never reached REQUESTING or BOUND. After repeated failures it self-assigned a link-local address, which gives it no gateway, hence no route off the local link. "Connected" only means the Wi-Fi association succeeded (layer 2), while DHCP is a separate step above it.
> 2. It proves the host's DHCP client works and is transmitting. It does **not** prove where the DISCOVER stopped, because a capture on the laptop cannot see beyond its own link. The failure could be at the access point, in the VLAN, at a relay, or at the server.
> 3. Two examples:
>    - *The Wi-Fi network's VLAN has no relay or DHCP server.* Test: capture on the server's side. If no DISCOVER ever arrives, the broadcast is not reaching it.
>    - *The server's pool is exhausted.* Test: if DISCOVERs do arrive, check the server logs and lease table for that subnet.
>
>    Either test is discriminating because the two hypotheses predict different server-side captures. Negative evidence (no DISCOVER at the server) rules out pool exhaustion.

> [!question] Transfer case  
> In a different office, a laptop's capture shows one DISCOVER followed by **two** OFFERs within a few milliseconds. One OFFER comes from `10.1.1.1` and offers `10.1.1.77` with gateway `10.1.1.1`. The other comes from `192.168.0.1` and offers `192.168.0.100`. The laptop takes `192.168.0.100`. The office subnet is `10.1.1.0/24`, and the laptop cannot reach anything.
>
> 1. Why did two servers answer one DISCOVER?
> 2. Why does the laptop's configuration look consistent yet not work?
> 3. How would you identify the offending server from the capture?

> [!check]- Answer & Why
>
> 1. DISCOVER is a broadcast addressed to nobody in particular, so every DHCP server on the link hears it and each may answer. The `192.168.0.1` device is most likely a rogue server, such as a home router plugged into a wall port.
> 2. The client accepted one complete, internally consistent bundle (`192.168.0.100/24` with gateway `192.168.0.1`), so its routing table looks fine to itself. But no gateway at `192.168.0.1` exists on the real `10.1.1.0/24` subnet, so its packets go to a device that cannot route them. This is the "wrong thing arrives" signature, and no error appears anywhere.
> 3. Read the source MAC and source IP of the unexpected OFFER (and the server identifier inside it). That MAC can then be looked up in the switch's MAC table (*spiral, ch03.it05*) to find the physical port the rogue device is on.

### Retention Anchors

**Decision triggers**

- Host has `169.254.x.y` or no address after link-up → suspect DHCP; capture and look for DISCOVER with no OFFER.
- Local subnet works but off-subnet fails with "Network is unreachable" → check whether a gateway (default route) was delivered.
- DISCOVERs leave the client but never reach the server → look for a missing relay, wrong VLAN, or a firewall on UDP 67/68.
- A host has a plausible address but cannot reach anything → look for two OFFERs (a rogue server).

**Invariants**

- **D**iscover and **R**equest are broadcast from `0.0.0.0:68` to `255.255.255.255:67`. **O**ffer and **A**ck come from the server's port 67 to the client's port 68.
- The address is only applied after the ACK. Until then the client has none.
- One lease delivers a bundle: address, mask, gateway, DNS server address, and lease time. Each one feeds a forwarding or lookup decision.
- Routers do not forward broadcasts, so a relay agent converts the broadcast into a unicast packet carrying `giaddr`.
- Renewal begins at $T_1$ (unicast to the same server) and falls back at $T_2$ (broadcast to any server).

**Error traps**

- Saying "the client asks for its IP address" without noting it has none: the source field is `0.0.0.0`.
- Treating "Wi-Fi connected" or "link up" as proof that DHCP worked.
- Concluding "the server is broken" from a client-side capture alone. Capture on both sides before deciding.
- Forgetting that a missing option (especially the gateway) breaks only part of the network and gives a confusing half-working host.
