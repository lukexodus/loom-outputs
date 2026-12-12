## Diagnosing IPv4 forwarding failures

### Advance Organizer

**Goal.** A connection to some destination is failing. You will run six checks in a fixed order, read each tool's output, and say which explanations are still possible. A **hypothesis** is one such possible explanation.

**Forwarding** is the act of passing a packet one step closer to its destination. Your own computer (the **host**) does it once, and then each router does it again. The **default gateway** is the router your host hands packets to when the destination is not on its own local network.

**Quick refreshers**

- **MTU and path MTU discovery:** the MTU is the largest IP packet a link can carry, and a sender learns the smallest MTU along a path from "fragmentation needed" messages.
- **ARP:** a host broadcasts "who has this IP address?" to learn the MAC (link-level hardware) address of the next device.
- **ICMP:** this is the protocol that carries error reports and the echo messages used by `ping` and `traceroute`.
- **Layered diagnosis:** state a hypothesis, run a test whose result would differ if it were wrong, and count missing replies as evidence too.
- **Link-layer diagnosis:** interface state, switch MAC tables, and VLANs (separate local networks sharing the same switches) show whether frames can cross the local link.

**When to use this procedure.** Use it when you have the destination's IPv4 address and traffic to it fails or stalls. If you only have a name, first confirm that it turns into an address (the *resolve* phase). The commands shown are for Linux.

> [!question] Entry Prediction  
> Your laptop cannot load a page from a server in another city. `ping` to your default gateway succeeds. A colleague says, "Our network is fine, so the server must be down."
>
> Name at least two other explanations that are still possible.

> [!check]- Answer & Why  
> Any two of these:
>
> - A router beyond the gateway has no route to the server.
> - A firewall somewhere rejects or silently drops the traffic.
> - The request arrives, but the reply cannot get back.
> - Small packets get through, but large ones are lost.
>
> **Why:** a gateway reply tests only the first step of the journey, there and back. It says nothing about any link or router after the gateway. A reachable gateway does **not** prove the destination is reachable.

### Conceptual Why + Worked Example

#### The story of one packet

Your laptop wants to send a packet to `203.0.113.80`.

1. It checks its own address and mask to see whether the destination is local.
2. It is not local, so the laptop picks the gateway as the **next hop** (the next device to receive the packet).
3. It finds the gateway's MAC address in its **neighbor table** (the saved results of ARP), asking with ARP if necessary.
4. It puts the IP packet inside a frame addressed to that MAC.
5. Each router removes the frame, validates the packet, looks up the next hop, lowers the TTL by 1, and builds a new frame.
6. The destination receives it. Its reply is a **new packet**, forwarded by the same rules in the other direction.

Each check below tests one thing this story depends on. You work from near to far, so that when a far test fails, the near parts have already been cleared.

#### The six checks

```mermaid
flowchart TD
    S1{"1. Local config: link up, address, mask, gateway sensible?"}
    S1 -->|no| F1["Fix host settings or physical link"]
    S1 -->|yes| S2["2. Gateway: ping it, which also triggers ARP"]
    S2 --> S3{"3. ARP: is the gateway's MAC in the neighbor table?"}
    S3 -->|no| F3["Check link layer and gateway address"]
    S3 -->|yes| S4{"4. Route: is the chosen next hop the expected one?"}
    S4 -->|no| F4["Fix mask or route entry on the host"]
    S4 -->|yes| S5{"5. Path: does the destination answer small probes?"}
    S5 -->|no| F5["Note who reported an error and the last hop seen"]
    S5 -->|yes| S6{"6. MTU: do large unfragmentable probes pass?"}
    S6 -->|no| F6["Path MTU problem"]
    S6 -->|yes| UP["Move up: connect, TLS, HTTP"]
```

#### The host-side checks (steps 1 to 4)

The situation: fetching `http://203.0.113.80/` fails from your laptop.

**Step 1: local configuration.** Is the interface up, and do the address, mask, and gateway make sense together?

```text
$ ip -4 -br addr show dev eth0
eth0    UP    192.168.10.25/24
$ ip -4 route show default
default via 192.168.10.1 dev eth0
```

*Reading:* the link is `UP`, the host has an address, and there is a gateway.  
*Why check the mask:* applying `/24` to both `192.168.10.25` and `192.168.10.1` gives `192.168.10.0`. The gateway is on the local network, as it must be.  
*If the link were down:* return to the physical-layer checks (cable, port, link light).

**Step 2: gateway.**

```text
$ ping -c 3 192.168.10.1
64 bytes from 192.168.10.1: icmp_seq=1 ttl=64 time=1.2 ms
...
3 packets transmitted, 3 received, 0% packet loss
```

*Reading:* packets cross the local network and come back. *Why ping first:* sending anything to the gateway forces the laptop to resolve its MAC, so step 3 has something to show.

**Step 3: ARP.**

```text
$ ip -4 neigh show dev eth0
192.168.10.1 lladdr 00:00:5e:00:53:01 REACHABLE
```

| Neighbor state | Meaning |
| --- | --- |
| `REACHABLE` | Recently confirmed |
| `STALE` | Known, not confirmed lately. This is normal |
| `INCOMPLETE` | Asked, still waiting |
| `FAILED` | Asked, nobody answered |

*Why this is separate from ping:* some devices ignore ping but must still answer ARP to receive IPv4 traffic on an Ethernet network. A learned MAC with a failed ping points to ping being ignored or filtered, so you continue.

**Step 4: route lookup.** Ask the host what it would do for this exact destination.

```text
$ ip route get 203.0.113.80
203.0.113.80 via 192.168.10.1 dev eth0 src 192.168.10.25
```

*Reading:* `via` names the next hop, `dev` the interface, and `src` the source address. All match expectations. This command sends nothing; it only reports the host's decision.

#### The path-side checks (steps 5 and 6)

**Step 5: path.**

```text
$ ping -c 3 203.0.113.80
From 198.51.100.1 icmp_seq=1 Destination Net Unreachable
...
3 packets transmitted, 0 received, +3 errors, 100% packet loss

$ traceroute -n 203.0.113.80
 1  192.168.10.1   1.1 ms     1.0 ms     1.2 ms
 2  198.51.100.1   8.4 ms !N  8.1 ms !N  8.6 ms !N
```

*Reading:* the error comes **from** `198.51.100.1`, the second router. `!N` is traceroute's mark for "network unreachable".  
*Why this is strong evidence:* a specific router is telling you it cannot forward toward that address.

**Step 6: MTU** is skipped here. Size matters only after small packets can get through.

**Conclusion**

- **Ruled out:** the local link, host settings, ARP for the gateway, and the host's route choice.
- **Surviving hypothesis:** router `198.51.100.1` has no usable route to `203.0.113.80`.
- **Next action:** send both outputs to whoever runs that router. Restarting your laptop or the web server would not address this.

#### The error-to-cause map

| What you see | Who is speaking | Likely cause | Next check |
| --- | --- | --- | --- |
| `Network is unreachable` with no `From` line | Your own host | No matching route, often no default gateway or no address | Step 1 |
| `Destination Net Unreachable` (ICMP type 3, code 0) | A router | It has no route to that network | Step 5: which router? |
| `Destination Host Unreachable` from **your own** address | Your own host | ARP got no answer for the next hop or local destination | Steps 3 and 4 |
| `Destination Host Unreachable` from a **router** (type 3, code 1) | A router | It could not deliver to that host, often because ARP failed there | Is the destination powered and connected? |
| `Time to live exceeded` (type 11, code 0) | A router | TTL ran out: a forwarding loop, or a TTL set too low | `traceroute`: do addresses repeat? |
| `Packet filtered` or `!X` (type 3, code 13) | A router or firewall | Administratively prohibited: a rule rejected it | Ask who owns the rule |
| `Frag needed and DF set` (type 3, code 4) | A router | Packet exceeds the next link's MTU and may not be split | Step 6 |
| Silence (timeout) | Nobody | Drop, filter, dead host, or broken return direction | Capture or test from the other end |

An application may print only `No route to host` for several of these, including some firewall rejections. Use `ping` to see which ICMP message, and which sender, is behind it.

### Faded Example

A fetch from `https://files.example.com/` (address `203.0.113.80`) connects, then **hangs during the TLS setup** (the *secure* phase).

Steps 1 to 4 are clean: link up, sensible address and gateway, neighbor entry `REACHABLE`, route via the gateway.

Step 5 is also clean: an ordinary `ping` (56 data bytes) gets replies, and `traceroute` reaches the destination.

For step 6, `-M do` sets the DF ("don't fragment") flag, and `-s` sets the number of data bytes. `ping` adds an 8-byte ICMP header and a 20-byte IPv4 header (no options).

```text
$ ping -c 3 -M do -s 1472 203.0.113.80
3 packets transmitted, 0 received, 100% packet loss

$ ping -c 3 -M do -s 1372 203.0.113.80
3 packets transmitted, 3 received, 0% packet loss

$ ping -c 3 -M do -s 1373 203.0.113.80
3 packets transmitted, 0 received, 100% packet loss
```

> [!question] Fill the missing steps
>
> 1. Total IP packet size of the first probe: ______ bytes.
> 2. Largest packet size that made the round trip: ______ bytes.
> 3. A healthy path with a narrow link should have produced the message ______. Its absence suggests ______.
> 4. Why did TCP connect succeed while TLS hung?
> 5. Surviving hypothesis: ______.

> [!check]- Answer & Why
>
> 1. $1472 + 8 + 20 = 1500$ bytes.
> 2. $1372 + 8 + 20 = 1400$ bytes. The very next size failed, so the limit is sharp.
> 3. `Frag needed and DF set`. Its absence suggests the ICMP message is being filtered, or the large packet is being dropped without any report.
> 4. Connection setup uses small packets. TLS setup includes large ones, such as the server's certificate data, and those are lost.
> 5. The path between these hosts cannot carry packets over 1400 bytes, and the sender is not being told. This is a **PMTU black hole**.
>
> **Caution:** a ping is a round trip. These results do not show whether the narrow point is on the way out, on the way back, or both.
>
> **Fix:** allow ICMP type 3, code 4 through the filter. Lowering the MTU on an end host is a workaround.
>
> **If you had seen** `local error: message too long`, your own host refused to send, because of its interface MTU or a smaller path MTU it had already learned.

### Boundary Conditions & Failure Modes

#### Failures can be one-way

A common wrong belief is that if A cannot get an answer from B, the break affects both directions equally. Routers choose the next hop from the **destination address**. The request and the reply have different destinations, so they are looked up separately and may even cross different routers.

```mermaid
flowchart LR
    A["Host A"] -->|"request, destination B"| R1["Router 1"]
    R1 --> B["Host B"]
    B -->|"reply, destination A"| R2["Router 2"]
    R2 -. "dropped here" .-> A
```

From A, this looks exactly like a lost request. To tell the two apart, capture packets at B or test from B toward A. In this unit, that basic split is all you need: **did the request arrive, and did the reply return?**

#### Where the tools mislead

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Ping is filtered | Ping fails but the application works | Test with the real application |
| Ping succeeds | It proves only that echo messages of that size made the round trip | Still check size, connect, TLS, and HTTP |
| `* * *` in traceroute, later hops answer | That router did not answer you, but packets still passed it | Do not blame that hop |
| Traceroute and ping disagree | Linux traceroute sends UDP by default, which filters may treat differently | Try `traceroute -I` (ICMP probes) |
| Intermittent loss | A short test happens to pass | Send more probes and check interface counters |
| Destination is on your own subnet | No gateway or router path is involved | In steps 2 and 3, ping and ARP the destination itself |
| Two faults at once | Fixing one reveals another | Rerun from step 1 after every change |

If the server sends back any HTTP response, even an error page, IP delivery worked in both directions for that exchange. Move your diagnosis up to the meaning of the request and response.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Internet sites load, but a file server at `192.168.20.40` is unreachable. The office plan says every floor is its own `/24` network.
>
> 
>
```text
$ ip -4 -br addr show dev eth0
eth0    UP    192.168.10.25/16
$ ip -4 route show default
default via 192.168.10.1 dev eth0
$ ip route get 192.168.20.40
192.168.20.40 dev eth0 src 192.168.10.25
$ ping -c 2 192.168.20.40
From 192.168.10.25 icmp_seq=1 Destination Host Unreachable
$ ip -4 neigh show dev eth0
192.168.10.1 lladdr 00:00:5e:00:53:01 REACHABLE
192.168.20.40 FAILED
```
>
> What is the fault? Which lines prove it? Why does internet access still work?

> [!check]- Answer & Why  
> **Fault:** the host's mask is `/16`, but it should be `/24`.
>
> **Evidence:**
>
> - `ip route get` shows **no `via`**, so the host believes the server is local.
> - The host therefore used ARP for `192.168.20.40` itself. That entry is `FAILED` because ARP broadcasts do not cross a router.
> - The error comes from the host's own address.
>
> **The arithmetic:** with `/16`, both `192.168.10.25` and `192.168.20.40` reduce to `192.168.0.0`, so they look like neighbors. With `/24`, they reduce to `192.168.10.0` and `192.168.20.0`, so the packet goes to the gateway.
>
> **Why the internet works:** those addresses fall outside `192.168.0.0/16`, so the host still sends them to the gateway.

> [!question] Transfer: a new case  
> Server A (`10.1.1.10`) pings server B (`10.2.2.20`) and times out. A capture on A shows requests leaving and no replies. A capture on B shows the requests arriving **and replies leaving**.
>
> A teammate says, "A cannot reach B." Correct the statement, give the surviving hypothesis, and list your next checks.

> [!check]- Answer & Why  
> **Correction:** A's packets do reach B. The round trip fails on the way back.
>
> **Surviving hypothesis:** the reply is lost after B's capture point. Possible places are B's own outbound filtering or next-hop delivery, a router on the way to A, or A's inbound handling after its capture point.
>
> **Next checks, starting on B:**
>
> 1. `ip route get 10.1.1.10`: is the next hop sensible?
> 2. `ip -4 neigh show`: is that next hop's MAC known?
> 3. `traceroute -n 10.1.1.10`: how far toward A do probes get, and who reports an error?
> 4. If needed, capture closer to A to find where replies disappear.
>
> **Why:** the evidence has already cleared the A-to-B direction. Repeating the same ping from A adds little.

### Retention Anchors

**The sequence:** config → gateway → ARP → route → path → MTU.

**Decision triggers**

| When you see | Think |
| --- | --- |
| Error from your own address | Local decision or local link |
| Error from a router | Start your investigation at that router |
| No `via` in `ip route get` | Host treats the destination as local |
| Small works, large stalls | MTU |
| Silence | Several causes survive, including a broken return |

**Invariants**

- Every reply is forwarded independently of its request.
- ARP finds the MAC of the **next hop**, which for a remote destination is the gateway.
- Across ordinary routers, the frame is rebuilt and the TTL drops at each hop, while the source and destination IP addresses stay the same.

**Error traps**

- "The gateway answers, so the server is reachable."
- "Ping fails, so the server is down."
- "Ping works, so the application path is fine."

> [!question] Recall from memory  
> Narrate a web fetch of a remote server: resolve, connect, secure, request, respond, close. Expand what IP and ARP do underneath.

> [!check]- Answer & Why
>
> 1. **Resolve:** turn the name into an IP address.
> 2. **Connect:** set up the TCP connection.
> 3. **Secure:** set up TLS.
> 4. **Request** and **respond:** exchange HTTP messages.
> 5. **Close:** end the connection.
>
> **Underneath every packet:** the host decides whether the destination is local, chooses the next hop, gets its MAC from the neighbor table or ARP, and sends a frame. Each router validates the packet, looks up the next hop, lowers the TTL, updates the header checksum, and builds a new frame. Packets coming back go through the same process in their own direction.
>
> **Why it matters:** the resolve step also sends packets, so a forwarding fault can stop the fetch before any connection begins.
