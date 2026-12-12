## MTU, fragmentation, and path MTU discovery

### Advance Organizer

**Where this sits.** Chapter 5 follows one packet along the IP path. Two earlier ideas matter here. From the IPv4 header unit: the header is a fixed block of named fields at fixed offsets, including a 16-bit *total length*. From the framing unit: every link wraps a packet in a frame with a bounded payload, and the **MTU** (maximum transmission unit) is the largest packet a link will carry, 1500 bytes on Ethernet. A whole IP packet before any cutting is called a **datagram**.

**The problem this unit solves.** A sender builds a datagram without seeing the links ahead. If some link has a smaller MTU than the sender's own, three questions follow:

1. What happens to a datagram that is too big for the next link?
2. Who puts the pieces back together?
3. How can a sender learn a size that fits the whole path?

You will meet three new ideas:

- The header fields that let a datagram be cut into pieces: identification, the MF flag, and the fragment offset.
- The DF flag and *path MTU discovery*, which asks the network for a "too big" report instead of cutting.
- The *PMTU black hole*, the failure when that report never arrives.

> [!question] Entry Prediction  
> A 4000-byte datagram must cross a link with MTU 1500, so it will travel as several smaller packets. The destination may receive them in any order and must rebuild the original. Using only the header fields you already know (version, IHL, total length, protocol, TTL, checksum, source, destination), what information is **missing** for the destination to (a) know which packets belong together, (b) put them in order, and (c) know when it has them all? Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> None of the known fields can do these jobs.
>
> - **Grouping (a).** Source, destination, and protocol are identical for every datagram between the same two hosts. Two datagrams in flight at once would look alike, so a new per-datagram label is needed.
> - **Ordering (b).** Total length describes how big *this* piece is, not where it belongs. A new position field is needed.
> - **Completeness (c).** The destination cannot know it has everything without a marker on the final piece, or equivalently a "more pieces follow" flag.
>
> IPv4 has exactly these three things (identification, fragment offset, and the MF flag) in header bytes 4–7, which earlier units skipped.

### Concrete-to-Abstract Model

#### Model 1: cutting a datagram into fragments

**Concrete.** Picture mailing a thick manuscript through a slot that accepts only so many pages per envelope. You split it into envelopes. Each envelope carries:

- the recipient's address (a copy of the IP header, with the same source and destination),
- a job label shared by every envelope (the identification),
- a note saying which page it starts at (the offset),
- a "more envelopes follow" mark on every envelope except the last (the MF flag).

The post office never glues the manuscript back together. Only the recipient does. IPv4 fragmentation works the same way.

**Grounded case.** The datagram has total length 4000 and a 20-byte header (IHL = 5). The link MTU is 1500.

1. The payload is $P = 4000 - 20 = 3980$ bytes.
2. Each fragment gets its own 20-byte header, so there is room for $1500 - 20 = 1480$ payload bytes. The offset field counts in **8-byte units** (explained below), so every non-last fragment's payload must be a multiple of 8. That gives $D = 8\left\lfloor \frac{1480}{8} \right\rfloor = 1480$. Here $1480 = 8 \times 185$, so nothing is lost to rounding.
3. The number of fragments is $n = \lceil 3980 / 1480 \rceil = 3$.
4. Fragment $k$ (counting from 0) starts at byte $kD$ of the original payload, so its offset field is $kD/8$. All but the last have MF = 1. The last carries the remainder, $3980 - 2 \times 1480 = 1020$ bytes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" aria-labelledby="frag-title">  
 <title id="frag-title">(svg_diagram) A 3980-byte payload cut into three slices, with each fragment's offset field, MF flag, and total length</title>  
 <rect width="640" height="210" rx="8" fill="`#ffffff`" stroke="`#cbd5e1`" />  
 <text x="20" y="22" font-family="sans-serif" font-size="12" fill="`#334155`">Original payload: 3980 bytes (widths proportional to bytes)</text>  
 <rect x="20" y="32" width="223" height="36" fill="`#bfdbfe`" stroke="`#1e3a8a`" />  
 <rect x="243" y="32" width="223" height="36" fill="`#bbf7d0`" stroke="`#14532d`" />  
 <rect x="466" y="32" width="154" height="36" fill="`#fde68a`" stroke="`#78350f`" />  
 <text x="131.5" y="54" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#0f172a`">bytes 0–1479</text>  
 <text x="354.5" y="54" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#0f172a`">bytes 1480–2959</text>  
 <text x="543" y="54" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#0f172a`">bytes 2960–3979</text>  
 <line x1="131.5" y1="68" x2="131.5" y2="100" stroke="`#1e3a8a`" stroke-width="1.5" />  
 <line x1="354.5" y1="68" x2="354.5" y2="100" stroke="`#14532d`" stroke-width="1.5" />  
 <line x1="543" y1="68" x2="543" y2="100" stroke="`#78350f`" stroke-width="1.5" />  
 <rect x="20" y="100" width="223" height="92" fill="`#eff6ff`" stroke="`#1e3a8a`" />  
 <rect x="243" y="100" width="223" height="92" fill="`#f0fdf4`" stroke="`#14532d`" />  
 <rect x="466" y="100" width="154" height="92" fill="`#fffbeb`" stroke="`#78350f`" />  
 <g font-family="sans-serif" font-size="11.5" fill="`#0f172a`" text-anchor="middle">  
 <text x="131.5" y="120" font-weight="bold">Fragment 1</text>  
 <text x="131.5" y="141">offset = 0 (0 ÷ 8)</text>  
 <text x="131.5" y="160">MF = 1</text>  
 <text x="131.5" y="179">total length = 1500</text>  
 <text x="354.5" y="120" font-weight="bold">Fragment 2</text>  
 <text x="354.5" y="141">offset = 185 (1480 ÷ 8)</text>  
 <text x="354.5" y="160">MF = 1</text>  
 <text x="354.5" y="179">total length = 1500</text>  
 <text x="543" y="120" font-weight="bold">Fragment 3</text>  
 <text x="543" y="141">offset = 370 (2960 ÷ 8)</text>  
 <text x="543" y="160">MF = 0</text>  
 <text x="543" y="179">total length = 1040</text>  
 </g>  
</svg>

| Fragment | Payload | Original-payload bytes | Offset field | MF | Total length | Bytes 6–7 as hex |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1480 | 0–1479 | 0 | 1 | 1500 | `0x2000` |
| 2 | 1480 | 1480–2959 | 185 | 1 | 1500 | `0x20B9` |
| 3 | 1020 | 2960–3979 | 370 | 0 | 1040 | `0x0172` |

The three fragments total $1500 + 1500 + 1040 = 4040$ bytes on the wire, which is the original 4000 plus two extra 20-byte headers.

#### The abstract layout: header bytes 4–7

| Bytes | Bits | Field | Meaning |
| --- | --- | --- | --- |
| 4–5 | 16 | Identification | Same value in every fragment of one datagram, chosen by the sender |
| 6–7 | top 3 | Flags | bit 0 reserved (0), bit 1 **DF**, bit 2 **MF** |
| 6–7 | low 13 | Fragment offset | Where this payload starts in the original payload, in 8-byte units |

Read bytes 6–7 as one 16-bit word and apply masks:

- DF is `word AND 0x4000`.
- MF is `word AND 0x2000`.
- The offset is `word AND 0x1FFF`, and the byte position is offset × 8.

Check fragment 2's word `0x20B9`. The MF bit is set, and the offset is `0x00B9` = 185, so the start is $185 \times 8 = 1480$. Units of 8 exist because 13 bits give only $2^{13}$ values, and $2^{13} \times 8 = 2^{16}$ matches the 16-bit range of total length.

**Invariants of fragmentation:**

- Each fragment is a complete IP packet with its own header copy, so it can be forwarded alone. Total length, flags/offset, and the checksum differ. The checksum is recomputed because its inputs changed.
- The destination groups fragments by (source, destination, protocol, identification), places each by offset, and is done when it holds contiguous bytes through a fragment with MF = 0.
- It also runs a reassembly timer. If pieces are still missing at timeout, it discards everything it has.
- Only the offset-0 fragment contains the transport header (such as port numbers).

**Cost, linking back to the four delays.** Extra headers add transmission delay: 40 extra bytes is 320 bits, which is $320 / 10^{8} = 3.2\ \mu s$ at 100 Mbit/s per link crossed. That is negligible. The real cost is loss. If each fragment is lost independently with probability 1%, a 3-fragment datagram survives with probability $0.99^3 \approx 0.970$, so the effective loss rate roughly triples to about 3%.

#### Model 2: DF, the "too big" report, and path MTU

If **DF** (don't fragment) is 1, a router must not cut the datagram. If it is too big for the next link, the router drops it and sends the original sender a control message. Control messages travel in **ICMP**, IP's companion protocol, carried directly inside IP as protocol number 1. This unit needs exactly one of its messages, **fragmentation needed**. It reports the MTU that *would* have fit and includes the start of the dropped packet so the sender can tell which conversation it concerns. ICMP's full catalog comes in a later unit.

**Path MTU discovery (PMTUD)** uses this report as feedback:

1. The sender sets DF = 1 and starts by assuming the path MTU equals its own first link's MTU. Most operating systems do this for TCP traffic. On Linux, `ip link show` prints each interface's `mtu`, usually 1500.
2. A router whose next link is smaller drops the packet and reports the smaller MTU.
3. The sender lowers its stored estimate for that destination and resends smaller packets.
4. If a narrower link lies farther on, steps 2–3 repeat.

The result is the **path MTU**: the minimum MTU over all links on the path. This mirrors bandwidth, where the slowest link sets the throughput. Discovery costs about one extra round trip the first time.

```mermaid
sequenceDiagram
    participant S as Sender with MTU 1500
    participant R as Router with next link MTU 1400
    participant D as Destination
    S->>R: 1500-byte packet with DF=1
    Note over R: 1500 exceeds 1400 and DF=1, so it cannot forward or cut
    alt The report reaches the sender
        R-->>S: ICMP fragmentation needed, next-hop MTU 1400
        S->>R: 1400-byte packet with DF=1
        R->>D: forwarded unchanged
    else A device on the way back drops all ICMP
        Note over S: silence, no feedback arrives
        S->>R: after a timeout, resends the same 1500-byte packet
        Note over S,R: repeats indefinitely, a PMTU black hole
    end
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: connected, yet stuck

**Scenario.** A laptop fetches an HTTPS page. A tunnel link on the path has MTU 1400, and a firewall in front of the server drops all ICMP. The browser connects, then the page hangs. TCP is a reliable-stream protocol you will study in the transport chapters. For now you only need to know that it opens a connection with three tiny packets and then sends data in packets sized to fit its own link.

1. **Handshake packets are tiny.** They are about 60 bytes, far below 1400, so they cross every link. *Why it matters:* the connection looks healthy, which misleads people into blaming the application.
2. **Small requests work.** The laptop's request is a few hundred bytes and also fits.
3. **The server answers with full-size packets.** It sends 1500-byte packets with DF = 1, sized for its own link.
4. **The tunnel's router cannot forward.** 1500 exceeds 1400 and DF forbids cutting, so it drops the packet and emits *fragmentation needed (1400)*.
5. **The firewall kills the report.** The server never learns anything.
6. **The server times out and resends the same size.** Timeouts are events, and the handler is retransmission. Nothing changed, so the same drop repeats forever.

**Signature:** small responses work and large ones hang. This is the "right thing arrives, but not *this* thing" pattern. If the page uses HTTPS, the server's certificate flight is several kilobytes, so the *TLS* step stalls after the TCP connect succeeds.

**Discriminating test.** Capture at the server, which is the capture point that sees both outcomes. Expect the same 1500-byte packet repeated and **no** ICMP arriving. That absence is the negative evidence that separates this from an overloaded server or an application bug. A workaround is to make the endpoints agree on smaller packets. The proper fix is to let the *fragmentation needed* message through.

> [!question] Faded step 1: size the fragments  
> A datagram has total length 3000 and a 20-byte header, and the link MTU is 1000. Steps 1–2 are done for you: payload $P = 2980$, and room per fragment is $1000 - 20 = 980$. **Your turn:** find $D$, the number of fragments, each offset field, each MF, and the last fragment's total length.

> [!check]- Answer & Why  
> $980 / 8 = 122.5$, which is not a whole number of 8-byte units, so round **down**: $D = 8 \times 122 = 976$. Using 980 would make the next offset 122.5, which the field cannot hold.
>
> - Count: $\lceil 2980 / 976 \rceil = \lceil 3.05 \rceil = 4$.
> - Offsets: 0, 122, 244, 366. Each step adds $976/8 = 122$.
> - MF: 1, 1, 1, 0.
> - Last payload: $2980 - 3 \times 976 = 52$ bytes, so total length is $52 + 20 = 72$.
> - Totals check: $3 \times 996 + 72 = 3060 = 3000 + 3 \times 20$.

> [!question] Faded step 2: cut a fragment again  
> Fragment 2 from the 4000-byte example (payload 1480, offset 185, MF = 1) later reaches a link with MTU 1000, where DF = 0. Give the offset, MF, and total length of each new piece. Apply the sizing rule yourself.

> [!check]- Answer & Why  
> Room per piece: $D = 976$ as before. Fragment 2's payload splits into 976 and 504 bytes (since $1480 - 976 = 504$).
>
> - **Piece A:** offset 185, MF = 1, total length 996.
> - **Piece B:** offset $185 + 122 = 307$, MF = **1**, total length $504 + 20 = 524$.
>
> Offsets stay relative to the *original* datagram. Piece B keeps MF = 1 because it is not the end of the original datagram: fragment 3 still follows. This shows why routers can fragment but never need to reassemble. The destination just collects whatever pieces arrive.

#### Misconception repair

**"Routers reassemble fragments along the path."** This feels plausible because routers rebuild nothing else, yet reassembly would mean a router buffering pieces and waiting for the rest. But fragments are independent packets that may take different paths, so a given router may never see them all. Holding per-datagram state would also slow it down. **Corrected model:** routers may cut (when DF = 0) and never glue. Only the destination host reassembles.

**"Blocking all ICMP is harmless hardening."** It feels safe because some ICMP traffic can be abused for probing. But PMTUD depends on one ICMP message as the sender's *only* feedback. Drop it and DF = 1 packets vanish silently, producing the black hole above. **Corrected model:** filter ICMP by message kind, never wholesale, and keep *fragmentation needed* flowing.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> After a VPN is switched on, your browser connects to a site, but large images never finish loading and small pages are fine. Explain why the handshake succeeds but transfers hang, name the missing evidence you would look for in a capture, and state one change that repairs the cause.

> [!check]- Answer & Why  
> The VPN's tunnel link has a smaller MTU than the 1500-byte packets the server sends, because tunnel encapsulation adds header bytes. The handshake and small requests fit, so they succeed. Full-size data packets carry DF = 1, so the router drops them and sends *fragmentation needed* toward the server. If a firewall drops that ICMP, the server never shrinks its packets and keeps retransmitting the same size. In a capture at the server, look for repeated identical large packets and the absence of an ICMP message. The cause is repaired by allowing the *fragmentation needed* message through. A workaround is to have the endpoints use smaller packets.

> [!question] Novel application  
> An application sends a 2000-byte UDP payload over a 1500-byte link with DF = 0. A UDP header is 8 bytes and the IP header is 20 bytes. Give each fragment's payload size, offset field, MF, and total length, and say which fragment contains the UDP header.

> [!check]- Answer & Why  
> The IP payload is $2000 + 8 = 2008$ bytes, because the UDP header is part of the payload IP carries. Room per fragment is $1480$, which is a multiple of 8, so $D = 1480$.
>
> - **Fragment 1:** payload 1480, offset 0, MF = 1, total length 1500.
> - **Fragment 2:** payload $2008 - 1480 = 528$, offset 185, MF = 0, total length 548.
>
> Only fragment 1 holds the UDP header, since it is the only one starting at byte 0 of the IP payload. This is why filters that inspect port numbers cannot judge later fragments.

### Retention Anchors

**Core primitives**

- MTU, the largest packet one link carries.
- Fragment: a complete IP packet carrying a slice of a datagram's payload.
- Identification: the shared label for one datagram's fragments.
- MF: "more fragments follow". Fragment offset: payload position in 8-byte units.
- DF: "do not cut". *Fragmentation needed*: the router's report of the MTU that would have fit.
- Path MTU: the minimum MTU along the path.

**Causal edges**

- Link MTU below the datagram's size, with DF = 0 → the router cuts it into fragments.
- Fragments are independent packets → they may arrive out of order or by different paths → only the destination can reassemble, using identification, offset, and MF.
- DF = 1 and too big → drop and report → the sender shrinks its packets → path MTU found.
- Report filtered → the sender never shrinks → it resends the same size → small packets work, large ones hang (**PMTU black hole**).

**Boundary conditions**

- Non-last fragment payloads must be multiples of 8 bytes.
- Re-fragmenting keeps MF = 1 on the last piece of any non-last fragment.
- Losing one fragment loses the whole datagram, and a reassembly timer discards partial sets.
- Only the offset-0 fragment holds the transport header.
- Discovered path MTU estimates can go stale if the path changes.
- [Inference] In IPv6, routers never fragment, so senders must always discover path MTU and filtering the "too big" report hurts even more.
- Next unit: how a host decides where to send each packet in the first place.
