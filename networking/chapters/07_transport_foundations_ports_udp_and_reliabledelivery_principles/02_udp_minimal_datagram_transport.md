## UDP: minimal datagram transport

### Advance Organizer

**Where this sits.** IP delivers a packet to the right *host*. The previous unit showed that a 16-bit **port** number then picks the right *process* on that host. UDP (User Datagram Protocol) is the thinnest transport layer that does this. It adds ports, a length, and a checksum, and nothing else.

**Two refreshers.**

- *Ports and sockets:* the operating system keeps a table of which process owns which port, and hands arriving data to that process's socket.
- *TTL and the IP header checksum:* every router lowers TTL by one and so must recompute the IP header checksum. That checksum covers the IP header only, never the payload or the ports.

**The problem UDP solves.** IP does not say which program should receive a packet, and nothing checks the payload end to end. Many programs just need to send one self-contained message and get one back, such as a name lookup or a game-state update. For them, setup cost and built-in repair rules are overhead, so UDP offers the smallest useful service. A **datagram** is one self-contained message that is sent and delivered as a single unit.

> [!question] Entry Prediction  
> A program calls `sendto` twice on a UDP socket: first 100 bytes, then 50 bytes, both to the same destination port. On the receiving host, a program calls `recvfrom` with a 4096-byte buffer.
>
> 1. Does the first `recvfrom` return 150 bytes, 100 bytes, or something else?
> 2. The UDP checksum covers the source and destination IP addresses, even though they are not in the UDP header. Predict why that is useful.

> [!check]- Answer & Why
>
> 1. It returns **100 bytes**, and the next call returns the other 50. UDP keeps message boundaries: one send becomes one datagram, and one receive returns one whole datagram. The 4096-byte buffer is only an upper limit and never merges datagrams.
> 2. The IP header checksum is recomputed at every hop, so nothing checks the addresses end to end. If a fault delivers a datagram to the wrong host, the receiver can still notice, because it mixes the addresses it actually saw into its checksum. The worked example below shows how.

### Concrete-to-Abstract Model

**Concrete case.** Host 10.0.0.1 sends the six ASCII bytes `Hello!` from port 49152 to port 9000 on host 10.0.0.2. UDP prepends an 8-byte header, and the result becomes the payload of an IP packet whose protocol field is 17. Here is the datagram as it appears in a hex dump:

```
C0 00 23 28 00 0E E4 B3  48 65 6C 6C 6F 21
└──── 8-byte header ───┘  └─── payload ────┘
```

**Structure.** The header is four fixed-width fields at fixed offsets, all in network byte order (big-endian):

| Bytes | Field | Width | Role |
| --- | --- | --- | --- |
| 0–1 | Source port | 16 bits | Which process sent it, so a reply knows where to go |
| 2–3 | Destination port | 16 bits | Which process should receive it |
| 4–5 | Length | 16 bits | Header plus payload, in bytes |
| 6–7 | Checksum | 16 bits | Detects damage |

The payload length is therefore $\text{length} - 8$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-labelledby="udp-t" font-family="sans-serif" font-size="12">  
<title id="udp-t">UDP header layout and what the checksum covers (svg_diagram)</title>  
<text x="20" y="22" fill="currentColor">Pseudo-header (12 bytes): rebuilt from the IP header by each side, never transmitted</text>  
<rect x="20" y="32" width="150" height="40" fill="none" stroke="currentColor" stroke-dasharray="5 3" />  
<text x="95" y="56" text-anchor="middle" fill="currentColor">Source IP (4 B)</text>  
<rect x="170" y="32" width="150" height="40" fill="none" stroke="currentColor" stroke-dasharray="5 3" />  
<text x="245" y="56" text-anchor="middle" fill="currentColor">Destination IP (4 B)</text>  
<rect x="320" y="32" width="290" height="40" fill="none" stroke="currentColor" stroke-dasharray="5 3" />  
<text x="465" y="56" text-anchor="middle" fill="currentColor">zero byte · protocol 17 · UDP length (4 B)</text>  
<text x="20" y="106" fill="currentColor">UDP datagram (sent on the wire)</text>  
<rect x="20" y="116" width="100" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="70" y="142" text-anchor="middle" fill="currentColor">Source port</text>  
<rect x="120" y="116" width="100" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="170" y="142" text-anchor="middle" fill="currentColor">Dest port</text>  
<rect x="220" y="116" width="100" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="270" y="142" text-anchor="middle" fill="currentColor">Length</text>  
<rect x="320" y="116" width="100" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="370" y="142" text-anchor="middle" fill="currentColor">Checksum</text>  
<rect x="420" y="116" width="190" height="44" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="515" y="142" text-anchor="middle" fill="currentColor">Payload (length − 8 B)</text>  
<text x="20" y="178" fill="currentColor">byte 0</text>  
<text x="120" y="178" fill="currentColor">2</text>  
<text x="220" y="178" fill="currentColor">4</text>  
<text x="320" y="178" fill="currentColor">6</text>  
<text x="420" y="178" fill="currentColor">8</text>  
<path d="M20 200 H610 M20 194 V206 M610 194 V206" stroke="currentColor" fill="none" />  
<text x="315" y="224" text-anchor="middle" fill="currentColor">Checksum = one's-complement sum over: pseudo-header + header + payload</text>  
<text x="315" y="244" text-anchor="middle" fill="currentColor">(the checksum field itself counts as 0 while computing)</text>  
<path d="M95 72 V84 H20 V200" stroke="currentColor" fill="none" stroke-dasharray="2 3" />  
</svg>

**Invariant.** A UDP datagram is a *header plus payload* with exact boundaries. UDP gives it to the right process if one is waiting. It makes no promise that the datagram arrives, arrives once, or arrives in order.

### Worked -> Faded Practice + Misconception Repair

**Worked example A: parse the dump and verify the checksum.**

Take `C0 00 23 28 00 0E E4 B3 48 65 6C 6C 6F 21`.

1. *Split off the first 8 bytes.* The header size is fixed, so no delimiter is needed.
2. *Read ports as big-endian 16-bit values.* `C0 00` is 0xC000 = 49152, an ephemeral port. `23 28` is 0x2328 = 9000.
3. *Read the length.* `00 0E` is 14, so the payload is $14 - 8 = 6$ bytes. Six bytes really do follow, so the dump is consistent.
4. *Decode the payload.* `48 65 6C 6C 6F 21` is ASCII `Hello!`.
5. *Verify the checksum.* The receiver adds up 16-bit words, folding any carry back into the low end. It sums the pseudo-header, the whole datagram including `E4B3`, and the payload:

| Piece | 16-bit words | Running sum |
| --- | --- | --- |
| Pseudo-header | 0A00 0001 (10.0.0.1), 0A00 0002 (10.0.0.2), 0011 (protocol 17), 000E (length) | 1422 |
| Header | C000, 2328, 000E, E4B3 | 1422 + C000 + 2328 + 000E + E4B3 = 2_B6B7 → fold: B6B9 |
| Payload | 4865, 6C6C, 6F21 | B6B9 + 4865 + 6C6C + 6F21 = 2_3_FFFF → fold: FFFF |

An all-ones result (`FFFF`) means *no damage detected*. The sender produced `E4B3` by summing everything with the checksum field set to 0, getting `1B4C`, and then flipping every bit.

**Worked example B: why the addresses are in the sum.** Suppose a faulty router rewrites the destination to 10.0.0.3 after it has verified the IP header but before it recomputes the checksum. The packet then reaches host 10.0.0.3, and a process there happens to be bound to port 9000. The ports match, so port-based demultiplexing alone would accept it. Host 10.0.0.3 rebuilds the pseudo-header from the address it actually received on. That address ends in `0003` rather than `0002`, so the sum becomes `1B4D + E4B3`, which folds to `0001` instead of `FFFF`. The datagram is discarded.

**Why a pseudo-header and not a copy of the IP header?** The TTL changes at every hop, so it cannot be part of an end-to-end check. The addresses and protocol number never change in transit, so they can be. (If a device rewrites addresses on purpose, it must also patch the UDP checksum.)

> [!question] Faded practice  
> A capture shows this UDP header followed by data: `9C 41 00 7B 00 0C 5A 3E 01 02 03 04`.  
> (a) What are the source and destination ports, and is each well-known or ephemeral? (b) How many payload bytes does the length field announce, and does the dump agree? (c) In Worked example A, `6F 21` becomes `6F 20` in transit and nothing else changes. What does the receiver's sum come to, and what does the application see?

> [!check]- Answer & Why  
> (a) `9C 41` = 0x9C41 = 40001 (ephemeral). `00 7B` = 123 (well-known, the port used for network time). Port 123 is the service, and 40001 is just the client's temporary choice.  
> (b) `00 0C` = 12, so $12 - 8 = 4$ payload bytes. `01 02 03 04` is 4 bytes, so they agree.  
> (c) The words sum to `FFFE`, not `FFFF`, because the payload word dropped by 1. The receiver silently discards the datagram. The application sees nothing, neither an error nor the damaged data. UDP detects damage but never repairs it or reports it.

> [!check]- Misconception repair: "UDP usually loses data in practice"  
> UDP adds no loss of its own. On a healthy path almost every datagram arrives. The correct claim is that UDP makes **no promise**, and nothing in it hides the problems below it. Datagrams can vanish in a router's egress queue, in a full receiver buffer, or at a failed checksum. Each of these discards is silent, and the sender's `sendto` still reports success, because success means *handed to the kernel*, not *delivered*.

**Where a datagram can vanish, and how to tell:**

```mermaid
flowchart TD
  A[IP packet arrives, protocol = 17] --> B{Length field fits the packet?}
  B -- no --> X1[Discard silently]
  B -- yes --> C{Checksum verifies?}
  C -- no --> X1
  C -- yes --> D{Socket bound to dest port?}
  D -- no --> X2[Reply ICMP port unreachable]
  D -- yes --> E{Socket buffer has room?}
  E -- no --> X3[Discard silently]
  E -- yes --> F[Queue whole datagram with source IP and port]
  F --> G[recvfrom returns exactly one datagram]
```

A capture on the receiver's interface separates the cases. If the datagram appears there but the app prints nothing, the cause is in the host: the port is unbound, the checksum failed, or the buffer is full. An ICMP port-unreachable in the capture points to an unbound port. If the datagram never appears, the cause is upstream, such as a router queue or a filter.

> [!check]- Misconception repair: "UDP delivers a stream of bytes like TCP"  
> Each `sendto` produces exactly one datagram, and each `recvfrom` returns exactly one. The experiment below makes this visible. (A later unit examines a transport that deliberately does not keep these boundaries. Here, boundaries are the whole point.) If the `recvfrom` buffer is smaller than the datagram, POSIX-style systems such as Linux and macOS return the part that fits and discard the rest. The leftover is never delivered as a second read.

**A minimal sender and receiver.** Run the receiver first, then the sender, in two terminals. This is the whole program: there is no `listen`, `accept`, or `connect`.

```python
# receiver.py
import socket
rx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)   # DGRAM = UDP
rx.bind(("127.0.0.1", 9000))                            # claim port 9000
while True:
    data, addr = rx.recvfrom(2048)                      # one call = one datagram
    print(len(data), addr, data)

# sender.py
import socket
tx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
tx.sendto(b"first",   ("127.0.0.1", 9000))              # OS picks an ephemeral source port
tx.sendto(b"second!", ("127.0.0.1", 9000))
```

Expected receiver output (the source port varies):

```
5 ('127.0.0.1', 51234) b'first'
7 ('127.0.0.1', 51234) b'second!'
```

**Oversized datagrams.** The 16-bit length field caps a datagram at 65,535 bytes, so the payload is at most 65,527. IPv4's 20-byte header cuts that to 65,507. Real paths have an MTU of 1500, though. Take a 4000-byte payload over IPv4:

- UDP datagram size: $8 + 4000 = 4008$ bytes.
- Each fragment carries at most $1500 - 20 = 1480$ bytes of that. 1480 is a multiple of 8, as fragment offsets require.
- The fragments carry 1480, 1480, and $4008 - 2960 = 1048$ bytes, so the datagram becomes 3 IP packets.
- Only the first fragment contains the UDP header, so only it shows the ports in a capture.
- The receiver reassembles all three or delivers nothing. If one fragment is lost, the whole datagram is lost.

To avoid fragmentation on Ethernet, keep each payload to $1500 - 20 - 8 = 1472$ bytes or less.

> [!question] Check your model  
> A sender calls `sendto` with a 3000-byte payload over IPv4 through a 1500-byte MTU link, and the receiver's `recvfrom` buffer is 2048 bytes. Predict the number of IP packets and what the application receives.

> [!check]- Answer & Why  
> The UDP datagram is $3000 + 8 = 3008$ bytes, so the fragments carry 1480 + 1480 + 48 bytes: **3 IP packets**. The kernel reassembles them into one 3000-byte datagram. Because the buffer holds only 2048 bytes, a POSIX-style `recvfrom` returns the first 2048 bytes and discards the remaining 952. The boundary is preserved, and so is the truncation.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Explain, in three or four sentences, why the UDP checksum includes the IP addresses even though the IP header already has a checksum. Then say what the receiving application sees when the check fails.

> [!check]- Answer & Why  
> The IP header checksum is recomputed at every hop, so it vouches only for the header as each hop last wrote it. It does not protect against a fault inside a router that corrupts or rewrites the header before the checksum is recomputed. The UDP checksum is an end-to-end check that both ends compute from addresses that never legitimately change in transit. If the receiver sees different addresses from the ones the sender summed, the totals disagree. The application sees nothing, because the datagram is discarded silently and no error is delivered.

> [!question] Novel application  
> A game server sends 3000-byte state updates over UDP across a path with a 1500-byte MTU. Each IP packet is independently lost with probability 2%.  
> (a) What fraction of updates fail to arrive? (b) What change to the sender would cut that figure, and what does the application now have to handle?

> [!check]- Answer & Why  
> (a) Each update needs all 3 fragments, so it survives with probability $0.98^3 \approx 0.941$, and about **5.9%** of updates fail. That is nearly three times the 2% a single-packet datagram would see.  
> (b) Send smaller datagrams, each with a payload of 1472 bytes or less (for example, split the update into three). A lost datagram then costs one piece rather than the whole update, and each piece fails only about 2% of the time. The application must now cope with missing, duplicated, or out-of-order pieces. UDP provides no field to detect any of these, so the app has to carry its own counter in the payload.

### Retention Anchors

**Core primitives**

- The UDP header is 8 bytes: source port, destination port, length, checksum, each 16 bits, in network byte order.
- Payload size is $\text{length} - 8$.
- The IP protocol field value 17 selects UDP.
- Delivery is by one datagram per `sendto` and one per `recvfrom`, with boundaries preserved.

**Causal edges**

- TTL changes per hop → the IP checksum cannot protect end to end → the UDP checksum folds in the unchanging addresses and protocol (the pseudo-header).
- No field says "arrived" or "order" → the app can see loss, duplicates, and reordering unfiltered, and must add its own handling if it cares.
- Payload larger than MTU − 28 → fragmentation → survival probability is the product over fragments.
- The checksum is the same one's-complement idea as in the earlier unit on detecting corrupted frames. A mismatch means silent discard, never repair.
- The datagram is already a complete message, so unlike delimiter-based text framing, the app needs no extra separator.

**Boundary conditions**

- In IPv4, a checksum field of 0 means the sender skipped it. In IPv6, the checksum is mandatory because the IPv6 header has no checksum of its own, and its pseudo-header uses 128-bit addresses.
- The checksum is weak: swapping two 16-bit words goes undetected. Applications that need stronger integrity must add their own.
- `sendto` returning means "handed to the kernel", not "delivered".
- UDP has no handshake, no retransmission, no ordering, and no congestion control. The next unit (ch07.it03) asks what it would take to build reliability from first principles.
