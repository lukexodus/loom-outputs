## Chapter 5 Synthesis: The IP Path: Header, MTU, Forwarding, ARP, and ICMP

This chapter follows one packet. The sender decides where to send it, finds the next hop's MAC address, checks the size, and hands it to a chain of routers. Each router rebuilds the link header and changes TTL and checksum. When something goes wrong, ICMP reports it. The map below shows how the units fit together.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Host has data for a destination IP<br/>IPv4 header: IHL, total length, protocol, src, dst"] --> B["Route lookup: AND with each mask<br/>longest prefix wins"]
    B -->|"route has no gateway: on-link"| C["Next hop = the destination itself"]
    B -->|"route has a gateway"| D["Next hop = the gateway"]
    B -->|"no route at all"| X1["Drop and report<br/>ICMP type 3 destination unreachable"]
    C --> E["ARP: who has the next-hop IP?<br/>broadcast request, unicast reply, one link only"]
    D --> E
    E --> F["Build frame: destination MAC = next-hop MAC<br/>destination IP stays unchanged"]
    F --> G{"Packet bigger than link MTU?"}
    G -->|"no"| H["Send frame on the link"]
    G -->|"yes, DF = 0"| I["Fragment: identification, offset in 8-byte units, MF<br/>only the destination reassembles"]
    G -->|"yes, DF = 1"| J["Drop and send ICMP type 3 code 4<br/>fragmentation needed, with the MTU that fits"]
    I --> H
    J --> K["Sender shrinks packets: path MTU found<br/>if the report is filtered: PMTU black hole"]
    H --> L["Router receives frame<br/>validate header and checksum"]
    L --> M{"TTL is 1 or less?"}
    M -->|"yes"| N["Drop and send ICMP type 11 time exceeded to the source"]
    M -->|"no"| O["Longest-prefix lookup again"]
    O --> P["TTL minus 1, header checksum refreshed<br/>link header rebuilt, FCS recomputed"]
    P --> Q["Queue on egress link"]
    Q -->|"queue full"| R["Tail drop, usually silent"]
    Q -->|"room in queue"| S["Next hop repeats ARP and MTU check<br/>then forwards again"]
    S --> T["Destination host: protocol byte picks the handler<br/>1 ICMP, 6 TCP, 17 UDP"]
    N --> U["Traceroute: probe with TTL n expires at router n<br/>that router's address fills row n"]
    T --> V["Echo reply or port unreachable ends the trace"]
    W["Diagnosis order: config, gateway, ARP, route, path, MTU"] -.-> B
    W -.-> E
    W -.-> G
    W -.-> U
```

Read the map from top to bottom. Every decision diamond has an error branch, and each error branch ends in an ICMP message, a silent drop, or a stall. That is why diagnosis works by walking the same path in order.

### Side-by-Side Discrimination Table

| Confusable pair | Use or read A when... | Use or read B when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Destination IP** vs **destination MAC** | **IP**: you want the final target. It stays the same at every hop. | **MAC**: you want the next hop on this link. It is rebuilt at every hop. | Expecting the server's MAC in a frame to a remote server, or expecting the IP destination to change at routers. |
| **On-link route** vs **gateway route** | **On-link** (no next hop): ARP for the destination itself. | **Gateway** (`via X`): ARP for X, even though the packet is for someone else. | ARPing for a remote server forever, or sending a local destination to the gateway. |
| **Longest prefix** vs **first match** vs **default route** | **Longest prefix**: the narrowest matching route wins, and table order is irrelevant. | **Default route** (`/0`): matches everything, so it is used only when nothing more specific matches. | Traffic follows a broad route and bypasses the specific one. |
| **ARP** vs **ICMP** | **ARP**: find the MAC of a next hop. It is not carried in IP and never leaves the link. | **ICMP**: report errors or test reachability. It rides inside IP (protocol 1) and can cross routers. | Looking for ARP packets across a router, or expecting ICMP to fix a missing MAC. |
| **IP header checksum** vs **frame FCS** | **Header checksum**: covers the IP header only and changes whenever TTL changes. | **FCS**: covers the whole frame and is recomputed on every link. | Believing the header checksum protects the payload, or trusting a "bad checksum" flag on a capture taken at the sender. |
| **TTL** vs **total length** | **TTL**: hops remaining, reduced by 1 per router, never seconds. | **Total length**: header plus payload size, unchanged by plain routers. | Reading TTL as time, or reading total length as frame length. The frame adds 14 header bytes, a 4-byte FCS, and possible padding. |
| **Fragmentation (DF = 0)** vs **PMTU discovery (DF = 1)** | **Fragmentation**: the router cuts the datagram and the destination reassembles. | **PMTUD**: the router drops the packet and reports the MTU, and the sender shrinks its packets. | If the report is filtered, the sender resends the same size and large packets hang while small ones work (black hole). |
| **ICMP type 11** vs **type 3** | **Type 11 (time exceeded)**: TTL ran out, which is how traceroute finds hops. | **Type 3 (unreachable)**: no route, host, port, or fit. Code 4 means fragmentation needed, and code 13 means filtered by policy. | Chasing a loop when the real problem is a missing route, or a filter when the real problem is MTU. |
| **Ping** vs **traceroute** | **Ping**: a yes-or-no test of layers 1 to 3 to the target. A reply proves reachability and nothing above it. | **Traceroute**: shows the forward path of its own probes at one moment. `* * *` means no message came back, not "dropped here". | Concluding "server down" from a silent ping, or "broken at hop 3" from stars. |
| **Error from your own address** vs **error from a router** | **Own address**: a local decision or a local link problem, such as a missing route or failed ARP. | **Router address**: the packet reached that router, so start investigating there. | Debugging the far end when the packet never left your host. |

### Interleaved Practice Set

> [!question] Problem 1: One router, one packet  
> A router receives a frame carrying an IPv4 packet with source `198.51.100.9`, destination `10.1.2.3`, and TTL 5. Its routing table is:
>
| Prefix | Next hop |
| --- | --- |
| `10.0.0.0/8` | via `192.0.2.1` |
| `10.1.0.0/16` | via `192.0.2.2` |
| `0.0.0.0/0` | via `192.0.2.254` |
>
> (a) Which route is chosen, and why? (b) What MAC address goes in the outgoing frame's destination field, and how does the router get it? (c) List what is different in the outgoing packet and frame compared with the incoming ones. (d) What changes if TTL arrives as 1?

> [!check]- Answer & Why
>
> **(a)** The `10.1.0.0/16` route. Both `/8` and `/16` match `10.1.2.3`, and the default route matches everything. The longest prefix wins because it is the narrowest, most specific match. Table order does not matter.
>
> **(b)** The MAC of the next hop `192.0.2.2`, not the MAC of `10.1.2.3`. The router uses its neighbor cache, or sends an ARP request for `192.0.2.2` if there is no entry. ARP resolves the next hop because the destination's MAC is not on this link.
>
> **(c)** The link header is rebuilt (new source and destination MAC) and the FCS is recomputed. TTL goes from 5 to 4, so the header checksum must change too. Source IP, destination IP (`10.1.2.3`), protocol, total length, and payload are all unchanged.
>
> **(d)** The router drops the packet instead of forwarding it. It sends an ICMP type 11 (time exceeded) message to `198.51.100.9`. TTL 1 would become 0, so the packet may not travel further.

> [!question] Problem 2: Reading a header dump  
> The first 24 bytes of a packet, in hex, are:
>
> `46 00 00 54 1C 46 40 00 01 01 xx xx C0 00 02 05 C6 33 64 07 01 01 01 00`
>
> (The two `xx` bytes are the checksum, which you don't need.) (a) What is the header length in bytes, and at what offset does the payload start? (b) How big is the payload? (c) Which protocol is inside? (d) What are the source and destination addresses? (e) This packet reaches a router. What happens, and what is sent back?

> [!check]- Answer & Why
>
> **(a)** Byte 0 is `0x46`. The high nibble is the version (4) and the low nibble is IHL = 6. Header length = 6 × 4 = **24 bytes**, so the payload starts at **offset 24**. The last 4 header bytes are options, and IHL is what stops them being misread as data.
>
> **(b)** Total length is `0x0054` = 84 bytes. Payload = 84 − 24 = **60 bytes**.
>
> **(c)** Offset 9 is `01`, which is **ICMP**.
>
> **(d)** Source (offsets 12–15) = `C0 00 02 05` = **192.0.2.5**. Destination (offsets 16–19) = `C6 33 64 07` = **198.51.100.7**.
>
> **(e)** TTL (offset 8) is `01`. The router would have to decrement it to 0, so it drops the packet and sends an **ICMP type 11, code 0** to `192.0.2.5`. That message carries the original IP header (all 24 bytes, options included) plus the first 8 bytes of the payload. This is the same mechanism traceroute uses to discover a hop.

> [!question] Problem 3: Too big for the link  
> A sender transmits a 1500-byte IPv4 packet (20-byte header, 1480 bytes of TCP payload) toward a server. Somewhere along the path is a link with MTU 1400.
>
> (a) If DF = 0, show the fragments: payload size, offset field, and MF for each. Which fragment carries the TCP header, and who reassembles? (b) If DF = 1, what happens instead? (c) The sender's admin sees that the TCP connection opens fine and tiny requests work, but large downloads stall. What is the likely cause, and what single fact would confirm it?

> [!check]- Answer & Why
>
> **(a)** The most payload a 1400-byte packet can carry is 1400 − 20 = 1380 bytes. A non-last fragment's payload must be a multiple of 8, so round down to **1376**.
>
> - Fragment 1: payload 1376 bytes, offset 0, MF = 1 (total length 1396).
> - Fragment 2: payload 1480 − 1376 = 104 bytes, offset 1376 ÷ 8 = **172**, MF = 0 (total length 124).
>
> Only the offset-0 fragment (fragment 1) holds the TCP header. **Only the destination** reassembles, using the shared identification, the offsets, and MF.
>
> **(b)** The router drops the packet and sends **ICMP type 3, code 4** (fragmentation needed) to the sender, including the MTU that would fit (1400). The sender then shrinks its packets, which is path MTU discovery.
>
> **(c)** A **PMTU black hole**: the "fragmentation needed" report is being filtered, so the sender keeps resending full-size packets that get dropped. The handshake and small requests fit under 1400, so they work. To confirm, ping with DF set at a small size (works) and a large size (silence). If the "too big" message never arrives, the filter is the cause.

> [!question] Problem 4: Nothing leaves the host  
> A host with address `10.0.0.5/24` and gateway `10.0.0.1` pings `198.51.100.7`. The ping fails with "Destination Host Unreachable". The host's neighbor cache shows `10.0.0.1 INCOMPLETE`, and a capture shows repeated ARP requests for `10.0.0.1` with no replies.
>
> (a) Why is the host ARPing for `10.0.0.1` rather than `198.51.100.7`? (b) Where does this fall in the sequence config → gateway → ARP → route → path → MTU? (c) Name three plausible causes. (d) Who sent the "unreachable" message, and why does that matter? (e) What would traceroute show?

> [!check]- Answer & Why
>
> **(a)** The destination is off-subnet, so the route has a gateway. The next hop is the gateway, and ARP resolves the next hop's MAC, never the remote server's.
>
> **(b)** At the **ARP** step. Configuration and the gateway choice look fine, since the host picked a sensible next hop. It just can't build the frame.
>
> **(c)** The gateway is powered off or absent, it is on a different VLAN or cable, or the mask or gateway address is wrong so the host is ARPing for the wrong machine. A duplicate IP is a less likely cause, because it would more often show a MAC flipping than no replies at all.
>
> **(d)** The message most likely came from the host's **own address**. That points to a local decision or local link problem, so no router was ever involved. An error from a router would mean the packet got that far.
>
> **(e)** Probably only stars, or a host-unreachable flag, on hop 1. No packet reached any router, so no router could send time exceeded. This also shows that `* * *` means "no message returned," not "dropped by that router."

### Novel Transfer Challenge

> [!question] The slow-loading site behind a new tunnel  
> A company connects two offices with a site-to-site tunnel. The tunnel wraps every packet in an extra outer header, adding **50 bytes** of overhead. Both offices use ordinary 1500-byte Ethernet links, and the tunnel gateways are routers that forward packets through the tunnel.
>
> After the tunnel goes live, staff in office A report: SSH sessions to office B work, `ping` works, but web pages from office B's server load a little and then hang. A security rule at office A's edge blocks all ICMP except echo request and echo reply.
>
> (1) Explain what is happening, using the terms path MTU, DF, and ICMP type/code. (2) Predict which `ping` sizes succeed if a host in office A runs a ping with DF set, and give the largest ICMP payload that should work. (3) Who would normally send the helpful error, and where does it go? (4) Name two fixes, one that restores the discovery signal and one that avoids needing it. (5) Why does a successful ping not prove the web server path is fine?

> [!check]- Answer & Why
>
> **(1)** The tunnel shrinks the usable size: the path MTU is now 1500 − 50 = **1450**. Web servers send full-size packets (up to 1500 bytes) with **DF = 1**, so the tunnel gateway must drop them and send **ICMP type 3, code 4** (fragmentation needed, carrying MTU 1450) back to the sender. The office A rule blocks that message, so the sender never shrinks its packets and keeps resending the same too-big size. This is a **PMTU black hole**. SSH and the TCP handshake use small packets that fit under 1450, which is why they work, while larger web responses stall.
>
> **(2)** With DF set, the packet is 20 (IP header) + 8 (ICMP header) + payload. For 1450 total, the largest payload is 1450 − 28 = **1422 bytes**. On Linux, `ping -M do -s 1422 <host>` should work and `-s 1423` should get no reply, because the "too big" report is filtered. Plain default pings are tiny, so they succeed.
>
> **(3)** The **tunnel gateway** (the router whose next link can't fit the packet) sends it. ICMP errors go to the **source of the offending packet**, so it is addressed to the host in office A that sent the big packet. It is blocked on the way by the edge rule.
>
> **(4)** *Restore the signal:* allow ICMP type 3 code 4 (and generally unreachable messages) through the edge filter. *Avoid needing it:* lower the MTU on the hosts or the interface to 1450 or less so packets always fit. Because discovered path MTU estimates can go stale if the path changes, the first fix is more robust.
>
> **(5)** Echo reply proves only that layers 1 to 3 work for small packets at that moment. It says nothing about larger packets, TCP, or the application. This is the "ping works, so the application path is fine" trap, and the sequence config → gateway → ARP → route → path → **MTU** ends at MTU for exactly this reason.
