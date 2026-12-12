## What a router does to one packet

### Advance Organizer

**Goal.** Given one incoming Ethernet frame and a routing table, you will write the exact outgoing frame: its new link header, its new TTL, and its new header checksum. You will also say when the router drops the packet instead, whether it tells the sender, and how drops connect to a congested outgoing link.

**Prerequisites, one line each.**

- *TTL, header checksum, per-hop mutation (ch05.it02):* Every router subtracts 1 from the TTL, and because the IPv4 header checksum covers the TTL, the checksum must be recomputed at the same time.
- *Where does the host send it? (ch05.it04):* A table entry is a prefix, a next hop (or "on-link"), and an interface, and the entry with the longest matching prefix wins.
- *ARP (ch05.it05):* ARP turns a next hop's IPv4 address into its MAC address on the local link, and the answer is kept in a neighbor cache.

**Two terms used throughout.** *Ingress* is the interface a packet arrives on, and *egress* is the interface it leaves on. The *next hop* is the neighbor on the egress link that receives the frame next.

**Where this fits.** In the skeleton narrative of the whole journey (ch01.it06), a router was one box on the path. This unit opens that box. It also makes store-and-forward (ch01.it02) concrete: the router must hold the entire frame before it can check the frame check sequence (FCS), and the egress queue is where frames wait their turn to be sent.

> [!question] Entry Prediction  
> Host A (192.168.1.10) sends a packet to a server at 198.51.100.200 through router R. The packet leaves A inside an Ethernet frame addressed to R.
>
> 1. Which of these does R change before sending the packet onward? (a) source IP, (b) destination IP, (c) source MAC, (d) destination MAC, (e) TTL, (f) header checksum.
> 2. R's outgoing link can send only one frame at a time, and two packets arrive for it at the same instant. What happens to the second one?

> [!check]- Answer & Why
>
> 1. R changes (c), (d), (e), and (f). It leaves (a) and (b) alone. The IP addresses name the two ends of the whole journey, so they stay the same on every hop. The MAC addresses only mean something on one link, so R builds a new link header for the next link. The TTL drops by 1, and the checksum has to change because it covers the TTL.
> 2. The second packet normally waits in a queue and is sent right after the first. Only if the queue is already full is it dropped. The last section of this unit works through the numbers.

### Conceptual Why + Worked Example

#### Why the steps are what they are

Every router, whatever its size, does the same short routine for each packet. Each step exists because the layers below and above it demand it.

| Step | What the router does | Why it must |
| --- | --- | --- |
| 1. Validate | Check the frame (FCS, destination MAC is mine, EtherType is IPv4) and the IP header (version, length, checksum) | Forwarding damaged data wastes capacity downstream. A corrupt header also cannot be trusted, even for its source address. |
| 2. Look up | Find the longest-prefix match for the destination IP. Yields egress interface and next hop | The destination IP says *what* the target is. The table says *how* to get closer. |
| 3. Decrement TTL | Subtract 1, then recompute the checksum | TTL is the loop breaker. The checksum covers it, so it must be refreshed. |
| 4. Re-encapsulate | Wrap the same IP packet in a new link header addressed to the next hop's MAC, with a new FCS | MAC addresses have link scope, so the old link header is meaningless on the next link. |
| 5. Queue and transmit | Put the frame in the egress interface's queue and send when the link is free | A link sends one frame at a time. |

#### Data plane vs control plane

The five steps above are the **data plane**: the fast, repetitive, per-packet work. The data plane only *reads* the routing table and the neighbor cache. It never decides what they contain.

The **control plane** is the slower work that builds and changes those tables. ARP filling the neighbor cache is part of it. Later units cover how routes get into the table, so here the table is simply given.

This split explains many failures. If the table is wrong, the data plane forwards packets faithfully to the wrong place. If the data plane is overloaded, the table can be perfect and packets still vanish.

#### The setup

Router R has two interfaces:

| Interface | IP / prefix | MAC |
| --- | --- | --- |
| eth0 | 192.168.1.1/24 | 02:00:00:00:01:01 |
| eth1 | 10.0.0.1/29 | 02:00:00:00:01:02 |

Routing table on R:

| Row | Prefix | Next hop | Egress |
| --- | --- | --- | --- |
| 1 | 192.168.1.0/24 | on-link | eth0 |
| 2 | 10.0.0.0/29 | on-link | eth1 |
| 3 | 198.51.100.0/24 | via 10.0.0.2 | eth1 |
| 4 | 198.51.100.128/25 | via 10.0.0.3 | eth1 |
| 5 | 0.0.0.0/0 | via 10.0.0.2 | eth1 |

Neighbor cache on R: 10.0.0.2 → 02:00:00:00:02:02, and 10.0.0.3 → 02:00:00:00:03:03. Both interfaces have a 1500-byte MTU.

The frame arrives on eth0 from host A (MAC 02:00:00:00:00:0a). Its IPv4 header is 20 bytes (IHL 5), shown here as ten 16-bit words:

`4500 03E8 1C46 4000 4006 2E1C C0A8 010A C633 64C8`

Reading those words:

- `4500` is version 4 and IHL 5.
- `03E8` is a total length of 1000 bytes.
- `1C46` is the identification.
- `4000` sets the DF bit.
- `4006` is TTL 0x40 = 64 and protocol 6 (TCP).
- `2E1C` is the checksum.
- `C0A8 010A` is the source, 192.168.1.10.
- `C633 64C8` is the destination, 198.51.100.200.

#### The routine as a decision diagram

```mermaid
flowchart TD
  A["Frame arrives on ingress interface"] --> B{"Validate: frame OK, MAC is mine, IPv4 header sane, checksum sums to 0xFFFF?"}
  B -- "no" --> D1["DROP silently"]
  B -- "yes" --> C{"Destination IP is one of the router's own addresses?"}
  C -- "yes" --> L["Hand up to router's own software, not forwarded"]
  C -- "no" --> E{"Longest-prefix match finds a route?"}
  E -- "no" --> D2["DROP + error to source"]
  E -- "yes" --> F{"TTL is at least 2?"}
  F -- "no" --> D3["DROP + error to source"]
  F -- "yes" --> G["TTL minus 1, recompute checksum"]
  G --> H{"Packet fits egress MTU?"}
  H -- "no, DF set" --> D4["DROP + 'fragmentation needed' error"]
  H -- "yes, or DF clear and router fragments" --> I["Look up next-hop MAC, build new link header + new FCS"]
  I --> J{"Egress queue has room?"}
  J -- "no" --> D5["DROP, usually no error"]
  J -- "yes" --> K["Queue, then transmit on egress link"]
```

Wherever the diagram says "error to source", the router creates a small new packet addressed to the original sender. It is carried by **ICMP** (Internet Control Message Protocol), the IP-level protocol for error reports. This unit needs only the fact that such a report may be sent. The next unit covers the messages themselves.

#### Walking one packet through R

**Step 1: Validate.**

- The NIC checked the FCS, and a mismatch would already have meant a silent discard.
- The destination MAC 02:00:00:00:01:01 is eth0's own, so the frame is for R. EtherType 0x0800 sends it to the IPv4 code.
- The version is 4 and IHL is 5, so the header is 20 bytes. The total length of 1000 fits inside the frame.
- Checksum test: the sum of the nine non-checksum words is 0xD1E3. Adding the stored checksum gives $0xD1E3 + 0x2E1C = 0xFFFF$. A valid header always sums to all ones, so it passes.
- *Why:* R cannot check the FCS until the whole frame is in memory. That is store-and-forward at work.

**Step 2: Look up.**

- 198.51.100.200 is not R's own address (192.168.1.1 or 10.0.0.1), so R forwards it.
- Rows 3, 4, and 5 match. Row 3 matches because the first 24 bits are 198.51.100. Row 4 matches because 200 = 11001000 in binary, and its first bit is 1, which puts it in the .128 to .255 half. Row 5 matches everything.
- The longest prefix wins: /25 beats /24 beats /0. R picks row 4, with next hop 10.0.0.3 out eth1.
- The route says "via", so the frame goes to 10.0.0.3's MAC, not the server's.

**Step 3: Decrement TTL.**

- The TTL is 64, which is at least 2, so the packet is allowed through. The new TTL is 63 = 0x3F.
- The word `4006` becomes `3F06`, which is 0x0100 smaller. The sum drops to 0xD0E3, and the checksum is its complement, 0x2F1C. This is the old checksum plus 0x0100. If that addition overflows past 0xFFFF, the carry wraps around and is added back in.
- A router may recompute the checksum from scratch or use this shortcut. Both give identical results.
- The checksum covers only the 20-byte header, so the 980 payload bytes are not re-summed.

**Step 4: Re-encapsulate.**

- The packet is 1000 bytes and eth1's MTU is 1500, so it fits. The DF bit does not matter here.
- The neighbor cache gives 10.0.0.3 → 02:00:00:00:03:03.
- R builds a new link header and computes a new FCS, because the bytes it covers have changed.

**Step 5: Queue and transmit.** The eth1 queue is empty, so the frame goes out immediately.

| Field | Arrived on eth0 | Leaves on eth1 | Changed? |
| --- | --- | --- | --- |
| Destination MAC | 02:00:00:00:01:01 (R) | 02:00:00:00:03:03 (next hop) | yes |
| Source MAC | 02:00:00:00:00:0a (A) | 02:00:00:00:01:02 (R's eth1) | yes |
| EtherType | 0x0800 | 0x0800 | no |
| Source IP | 192.168.1.10 | 192.168.1.10 | no |
| Destination IP | 198.51.100.200 | 198.51.100.200 | no |
| TTL | 64 | 63 | yes |
| Header checksum | 0x2E1C | 0x2F1C | yes |
| Protocol, length, ID, DF | 6, 1000, 0x1C46, set | same | no |
| Payload (980 bytes) | as sent | identical | no |
| FCS | for the old frame | recomputed | yes |

**Misconception check.** The table refutes "a router rewrites the source and destination IP addresses at every hop." Only the link header, TTL, and checksum change. A device that does rewrite IP addresses, such as a home gateway doing address translation, is performing an extra job on top of forwarding.

#### Egress queues: where drops come from

A **queue** is a first-in, first-out waiting line, and every egress interface has one. A link sends one frame at a time, and sending takes time:

$$
\text{transmission delay} = \frac{\text{size}}{\text{rate}} = \frac{8000\ \text{bits}}{100\times10^{6}\ \text{bit/s}} = 80\ \mu\text{s}
$$

If frames arrive for eth1 faster than one per 80 µs, the extras wait. The queue's memory is finite. When it is full, the newly arriving packet is discarded, which is called **tail drop**.

Suppose two ingress links each carry 100 Mbit/s of 1000-byte packets, all headed out a 100 Mbit/s eth1 whose queue holds 100 packets:

- Arrivals are 200 Mbit/s and the drain is 100 Mbit/s, so the queue grows at 100 Mbit/s.
- It holds $100 \times 8000 = 800{,}000$ bits. At that growth rate it fills in $800{,}000 / (100\times10^{6}) = 8\ \text{ms}$.
- After that, $(200-100)/200 = 50\%$ of arriving packets are dropped.
- Each packet that does get through waits behind a full queue, up to $100 \times 80\ \mu s = 8\ \text{ms}$.

So a congested egress queue shows two symptoms: first "right thing arrives late," then "nothing arrives." No bad packet and no broken router is involved, only more arrivals than the link can send. A bigger queue means fewer drops but a longer wait.

### Faded Example

Same router R, table, and neighbor cache. A new frame arrives on eth0: source MAC 02:00:00:00:00:0a, destination MAC 02:00:00:00:01:01, EtherType 0x0800. Its IP header has source 192.168.1.10, destination 198.51.100.40, TTL 3, protocol 17, total length 512, DF clear, and a valid checksum of 0xAD98.

| Step | Work | Result |
| --- | --- | --- |
| 1. Validate | FCS fine, MAC is R's, IPv4, checksum valid, not R's own address | passes (given) |
| 2. Look up | Which rows match 198.51.100.40? Hint: row 4 covers only .128 to .255 | rows ___ ; winner ___ ; next hop ___ ; egress ___ |
| 3. TTL | Is forwarding allowed? | new TTL ___ ; new checksum ___ |
| 4. Re-encapsulate | Use the neighbor cache | destination MAC ___ ; source MAC ___ ; EtherType ___ |

> [!question] Fill in every blank  
> Complete the table, then state which fields of the IP header are unchanged.

> [!check]- Answer & Why
>
> - **Step 2:** Rows 3 (/24) and 5 (/0) match. Row 4 does not: 40 = 00101000 in binary, its first bit is 0, and the /25 prefix requires that bit to be 1. The winner is **row 3**, next hop **10.0.0.2**, egress **eth1**. Choosing row 4 would send the frame to the wrong neighbor.
> - **Step 3:** The TTL is 3, so it is at least 2 and forwarding is allowed. The new TTL is **2**. The checksum is $0xAD98 + 0x0100 = \mathbf{0xAE98}$. Cross-check: the word `0311` becomes `0211`, so the sum falls from 0x5267 to 0x5167, and its complement is 0xAE98.
> - **Step 4:** Destination MAC **02:00:00:00:02:02**, the neighbor cache entry for 10.0.0.2 and not the server's MAC. Source MAC **02:00:00:00:01:02**, which is eth1's MAC. EtherType **0x0800**. A new FCS is computed.
> - **Unchanged:** source IP, destination IP, protocol, total length, ID, flags, and the payload.

### Boundary Conditions & Failure Modes

**When does the router drop, and does it tell anyone?**

| Situation | Outcome | Error to source? |
| --- | --- | --- |
| FCS mismatch | Dropped by the link layer | No |
| IP header malformed or checksum wrong | Dropped | No. The source field cannot be trusted. |
| No matching route | Dropped | Yes |
| TTL arrives as 1 (would become 0) | Dropped | Yes |
| Too big for egress MTU, DF set | Dropped | Yes ("fragmentation needed") |
| Next hop's MAC cannot be resolved | Dropped after ARP fails; behavior varies by device | Usually yes |
| Egress queue full | Tail drop | Usually no |

**Misconception check: "a router that drops packets is broken."** IP's contract is best-effort delivery. It promises to try, not to succeed. Drops are the router's normal way of handling impossible, expired, or excess traffic. A router with finite memory could not avoid dropping under overload. The sign of a *broken* router is drops that don't fit this table, such as packets lost while the queue is empty and the table is correct. Recovering lost data is the job of a higher layer, which is end-to-end responsibility (a later chapter).

**Where the procedure breaks.**

- **Wrong table, perfect data plane.** The router sends packets faithfully down a wrong route, which gives the "wrong thing arrives" signature.
- **Stale neighbor cache.** Frames go to a MAC that no longer owns the next-hop address, so nothing arrives.
- **Destination is the router itself.** Nothing is forwarded, and the packet is handed up to R's own software.
- **DF clear and packet too big.** The router splits the packet into fragments. Each fragment gets its own header with changed identification, MF, and offset fields, so "payload identical" does not hold.
- **Address translation.** A device that rewrites IP addresses is doing more than forwarding.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted problem  
> Using the same router R, table, and neighbor cache, a frame arrives on eth0. Its IP header has source 192.168.1.20, destination 203.0.113.9, TTL 20, DF set, and total length 1400. Its checksum is valid.
>
> 1. Which row is used, and what are the egress interface and next hop?
> 2. What are the destination MAC and source MAC of the outgoing frame?
> 3. What is the new TTL, and by how much does the checksum change?
> 4. Does it fit the egress MTU?
> 5. If the same packet had arrived with TTL 1, what would R do?

> [!check]- Answer & Why
>
> 1. 203.0.113.9 matches none of 192.168.1.0/24, 10.0.0.0/29, or the two 198.51.100.x prefixes, so only **row 5 (the default route)** matches. The next hop is **10.0.0.2** out **eth1**.
> 2. The destination MAC is **02:00:00:00:02:02** and the source MAC is **02:00:00:00:01:02**.
> 3. The new TTL is **19**. The checksum rises by **0x0100**, wrapping any carry around.
> 4. 1400 is at most 1500, so it fits and the DF bit never matters.
> 5. TTL 1 would reach 0 on decrement. R would **drop the packet and send an error to 192.168.1.20**. It would not forward it, whatever the table says.
>
> The source and destination IPs stay as they were in every case.

> [!question] Part B: Transfer  
> R's eth1 is a 100 Mbit/s link with a queue holding 100 packets of 1500 bytes. Over a long time, eth1 averages only 80 Mbit/s of load. Then two senders each burst at 1 Gbit/s for 1 ms toward eth1. Use $\text{delay} = \text{size}/\text{rate}$ and the idea of bits in flight.
>
> 1. About how many bits arrive during the burst, and how many can eth1 send in that 1 ms?
> 2. About how many packets are dropped?
> 3. Is R broken? Does either sender hear about the drops from R?

> [!check]- Answer & Why
>
> 1. Arrivals are $2 \times 10^{9}\ \text{bit/s} \times 1\ \text{ms} = 2{,}000{,}000$ bits. eth1 sends $100\times10^{6} \times 0.001 = 100{,}000$ bits in the same 1 ms.
> 2. About $1{,}900{,}000$ bits pile up, but the queue holds only $100 \times 12{,}000 = 1{,}200{,}000$ bits. The overflow is about $700{,}000$ bits, or roughly $700{,}000/12{,}000 \approx 58$ packets, dropped by tail drop.
> 3. R is not broken. Its average load of 80% is fine, but a short burst can exceed the queue's capacity. Queue-full drops usually produce no error message, so the senders hear nothing from R. A higher layer eventually notices missing data. Average utilization hides bursts, so a drop counter can climb on an apparently healthy link.

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| A frame arrives at a router | Validate, look up, decrement TTL and fix the checksum, re-encapsulate, queue |
| Several routes match | Pick the longest prefix |
| Route says "via X" | Destination MAC is X's MAC, not the final destination's |
| TTL arrives as 1 | Drop and report to the source |
| No route | Drop and report to the source |
| Too big with DF set | Drop and report ("fragmentation needed") |
| Egress queue full | Tail drop, usually silent |
| Drops plus late arrivals on one egress | Suspect a congested queue before suspecting the router |

**Invariants**

- Source IP, destination IP, protocol, and payload stay the same across a plain router hop.
- The link header is always rebuilt, and the FCS always recomputed.
- Every forwarded packet leaves with TTL minus 1 and a refreshed header checksum.
- The data plane only reads the table. The control plane writes it.

**Error traps**

- Believing a router rewrites IP addresses at each hop. It rewrites the link header, TTL, and checksum.
- Using the final destination's MAC when the route has a next hop.
- Picking the first matching row instead of the longest prefix.
- Treating every drop as a fault. A drop is often the normal, contracted outcome.
- Forgetting that a queue-full drop sends no error, so silence from a router does not mean no drop.
