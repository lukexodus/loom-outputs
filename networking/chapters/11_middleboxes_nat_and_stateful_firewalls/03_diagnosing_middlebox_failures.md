## Diagnosing middlebox failures

### Advance Organizer

**Goal.** When a connection fails and a **middlebox** sits on the path, you will place packet captures on both sides of it. A middlebox is a device that does more than forward packets: here, a NAT gateway or a stateful firewall. By comparing the captures, you will decide whether it **dropped**, **rewrote**, **rejected**, or **timed out** the flow.

**Prerequisites, in one line each.**

- *Stateful firewalls (ch11.it02):* the device keeps a **state table** of flows and allows replies only to flows it has seen start, under a default-deny policy.
- *Transport diagnosis (ch08.it10):* "refused", "timed out", "reset", and "stalled" are different symptoms with different causes.
- *Host stack (ch09.it06):* where you capture decides what you can see, and packets can die at several stages inside a machine.

**Spiral links.** This applies the capture-point idea from ch01.it07 and the bottom-up method from ch01.it08. Rule out link, address, and route first, then suspect the middlebox.

**This unit adds three ideas:** a small set of **failure signatures**, **asymmetric routing** through stateful devices, and **comparing captures** on both sides of a middlebox.

**Use this procedure when** the failing flow crosses a NAT or firewall and you have, or can get, a capture point on both sides of it.

> [!question] Entry Prediction  
> A client at `192.168.1.20` runs `curl http://198.51.100.7:8080/` and hangs. A capture on the client shows the same SYN (the first packet of a TCP handshake) sent four times, at 0 s, 1 s, 3 s, and 7 s, with nothing ever coming back. The server's application log has no entry. Two colleagues say:
>
> - Ana: "The packet was dropped by the firewall, I can see it in the client capture."
> - Ben: "The server logged nothing, so the client never sent a request."
>
> Is either of them justified?

> [!check]- Answer & Why  
> Neither. The client capture proves the client *sent* the SYN four times and got nothing back. It cannot say where the packet died, because a drop at the firewall, a drop at the server's edge, a full server queue, or a lost reply all produce this identical picture. Ben's inference fails the other way. An application log records a request only after the handshake completes and the program reads data. A SYN that never finished a handshake leaves no log line even when the client sent it and the server received it. Absence in a log is weak evidence; a capture on the right side of the middlebox is strong evidence.

### Conceptual Why + Worked Example

#### Why two captures work

A middlebox is a checkpoint with exactly three things it can do to a packet: pass it (possibly rewritten), drop it, or answer it itself. If you capture just before it and just after it, every packet is accounted for:

> **Conservation rule.** Every packet seen on the near side must appear on the far side (rewritten if it is NAT), unless the middlebox consumed it. Every packet that appears on the far side without a counterpart was created by the middlebox.

Capturing on a single side cannot show this. Also, NAT rewrites addresses and ports, but not TCP **sequence numbers** (the byte counters in each segment). Sequence numbers are therefore your matching key. Use `tcpdump -nS`, where `-n` skips name lookups and `-S` prints absolute sequence numbers instead of relative ones.

```mermaid
flowchart LR
  C["Client 192.168.1.20"] --> A(["Capture A: gateway inside port"])
  A --> M["Gateway: NAT + firewall"]
  M --> B(["Capture B: gateway outside port"])
  B --> S["Server 198.51.100.7"]
```

#### Worked example: the hanging curl

We capture on the client, on the gateway's inside port (A), on its outside port (B), and on the server.

**Step 1: pick the matching key.** The client's SYN carries initial sequence number `2874510001`. We look for that number at every point, whatever addresses it carries.

**Step 2: fill in the evidence matrix.**

| Capture point | Outbound SYN seen? | Anything returned? |
| --- | --- | --- |
| Client | Yes, at 0, 1, 3, 7 s | No |
| Gateway inside (A) | Yes, same four, same `2874510001` | No |
| Gateway outside (B) | **None** | No |
| Server | None | n/a |

**Step 3: apply the conservation rule.** The SYN entered at A and never left at B, so the gateway consumed it. Nothing came back to the client: no RST (a reset, the "abort this connection" segment) and no ICMP error. The signature is therefore a **silent drop**, where the client just sees timeouts. A **reject** would have produced an answer at A.

**Step 4: rule out lookalikes.** `tcpdump` printed "0 packets dropped by kernel" at B. Other traffic is visible at B, so it is the right interface. The SYN reached the gateway, so link, address, and route are fine up to that point.

**Step 5: run a discriminating test.** The same client tries `curl http://198.51.100.7:80/`, which works, and its SYN appears at B. So the gateway blocks something specific to port 8080. Its rule list under default-deny has no allow rule for outbound 8080, and that is where to look next.

**Step 6: revisit the two claims.** Ana was right by luck: the client capture alone could not support her claim, but B does. Ben was wrong. The client did send, and the server never saw it, which is exactly why its log is empty.

### The Signature Table

The same method yields four recurring signatures. Read each as "what appears at A, what appears at B".

| Signature | At A (client side) | At B (server side) | Extra clue |
| --- | --- | --- | --- |
| **SYN, no SYN-ACK** | SYN repeats at 1, 3, 7 s | SYN missing: dropped between A and B. SYN present, no reply: look beyond B | Absence at B decides it |
| **Silent drop** | Data or SYNs retransmit, no reply | Packet absent | No RST, no ICMP |
| **Injected RST** | RST arrives, often within milliseconds | **No such RST** | RST arrives much faster than the ping time to the server; its IP TTL differs from the server's other packets |
| **Idle-timeout break** | A long-quiet connection fails on the next send; new connections work | Nothing leaves, or replies find no mapping | The idle gap matches a round-number timer, such as 300 or 3600 s |

An **injected RST** is a reset created by the middlebox itself but made to look like it came from the server. The client then reports "Connection refused", exactly as if the server's port were closed. The conservation rule exposes it: a packet at A with no counterpart at B was created in between.

**Idle-timeout break.** The state table forgets idle flows after a timeout. After that, the device has no entry for the flow. Outgoing packets look like they belong to no known flow, and incoming ones are unsolicited. Both are typically dropped, though some devices answer with a RST.

**HTTP clue.** If `curl` prints an HTTP status such as 403, the packets got through, and the refusal happened at the application layer, not in a packet filter.

### Faded Example

Now the second half of the method: **asymmetric routing**, where the path a flow takes out differs from the path it takes back. A stateful device only learns about flows it sees *start*. If the reply returns through a different stateful device, that device has no entry for it.

```mermaid
flowchart LR
  C["Client 10.1.1.5"] -->|"SYN"| F1["Firewall F1"]
  F1 -->|"SYN"| S["Server 203.0.113.80"]
  S -->|"SYN-ACK"| F2["Firewall F2: never saw the SYN"]
  F2 -.->|"dropped"| C
```

Evidence (no NAT here; F1 and F2 are two separate stateful firewalls):

| Point | Observation |
| --- | --- |
| Client | SYN at 0, 1, 3 s; nothing back |
| F1 outside port | The SYN passes out; no SYN-ACK ever appears |
| Server | SYN arrives each time; a SYN-ACK is sent each time |
| F2 outside port | SYN-ACK arrives |
| F2 inside port | Nothing |

**Step 1 (done).** The matrix shows the SYN reached the server, so the forward path is healthy.

**Step 2 (done).** The SYN-ACK left the server, so the server and its listener are healthy. Its retransmitted SYN-ACKs show it never got the final ACK.

> [!question] Steps 3 to 5 (you complete)  
> 3. Where is the last point that saw the SYN-ACK, and where is the first point that should have but did not?  
> 4. Why would the device between those points discard it?  
> 5. Name one test that distinguishes "wrong return path" from "a rule that blocks this port", and one fix.

> [!check]- Answer & Why  
> 3. F2's outside port saw it last. F2's inside port, and everything beyond, should have seen it and did not. So F2 consumed it. F1 never saw it at all, which also shows the reply took a different route from the request.  
> 4. F2 never saw the SYN, so its state table has no entry. A SYN-ACK with no matching flow looks unsolicited, and under default-deny it is dropped silently.  
> 5. Test: check the route from the server toward the client (`traceroute` from the server, or its routing table). It shows F2 on the return path while F1 was on the forward path. Alternatively, inspect F2's connection table for the flow: it is absent. Fix: make the return route use F1, so both directions cross the same device, or let the two firewalls share their state (some do). Loosening F2's rules to accept unmatched replies "fixes" it by removing the protection, so it is a poor choice.

### Boundary Conditions & Failure Modes

The procedure breaks, or misleads, in these cases:

- **Packet-capture loss.** A missing packet at B may mean the capture missed it, not that the device dropped it. Check the "dropped by kernel" count, and confirm the capture sees other traffic.
- **Offloads on the middlebox.** Capturing on a Linux gateway can show frames larger than the MTU or bad checksums, because segmentation and checksum work is deferred to the NIC (ch09). These are artifacts, not faults.
- **Proxies and SYN-proxies.** Some devices end the client's connection themselves and open a new one to the server. Sequence numbers then differ across the device, so your matching key fails. Match by timing, sizes, and endpoints instead.
- **No capture on the middlebox.** On a managed appliance or cloud gateway you may only capture at the endpoints. You then learn "arrived or not" but not *which* device. Add `traceroute`, the device's drop counters, or its log.
- **Several paths.** With load balancing or multiple firewalls, a capture on one path may simply never carry the flow. Capture where the flow actually goes.
- **Clocks.** Timestamps from different machines disagree. Compare by sequence number and order, not by absolute time.
- **Too short a capture.** An idle-timeout failure needs a capture that spans the whole idle gap.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A client at `192.168.1.20` connects to `198.51.100.7:8080` and immediately gets "Connection refused". Evidence:
>
> - Client capture: one SYN at t=0, then a RST/ACK from `198.51.100.7` at t=0.002 s.
> - `ping 198.51.100.7` shows about 45 ms round-trip.
> - Gateway outside port (B): no SYN, no RST.
> - Server capture: no SYN. Server log: empty.
>
> Who produced the RST? Was the server's port closed? What does the empty log tell you? What do you check next?

> [!check]- Answer & Why  
> The gateway produced the RST. It arrived in 2 ms, while a reply from the real server needs at least about 45 ms. Also, the RST appears at A but not at B, so by the conservation rule it was created between them. The SYN never left, and the server never saw it, so the server's port state is unknown. "Refused" here is a firewall **reject**, not the server's answer. The empty log is expected and proves nothing about the client. Next, inspect the gateway's rule list and logs for a reject rule on port 8080, and compare with a port that works.

> [!question] Problem 2: Transfer  
> A voice call between `192.168.1.20:5004` and a server at `198.51.100.9:5004` (UDP) works. During a 90-second silence, no packets flow. When talking resumes, the client's packets still leave, but no audio comes back.
>
> - Inside capture: the client's source is `192.168.1.20:5004` before and after.
> - Outside capture before the silence: source `203.0.113.2:40001`. After: `203.0.113.2:40002`.
> - The server keeps sending audio to `203.0.113.2:40001`.
>
> What broke, and what are two fixes?

> [!check]- Answer & Why  
> It is an idle-timeout break on a NAT mapping. During the silence the gateway forgot the translation for port 40001. The client's next packet created a new mapping with a new outside port, 40002. The server still sends to 40001, which no longer maps to anyone, so those packets are unsolicited and dropped. Fix 1: send small keepalive packets more often than the gateway's UDP timeout, so the mapping never expires. Fix 2: have the server reply to the source address and port of the most recent packet it received, not to a remembered one.

### Retention Anchors

**Decision triggers**

- Failing flow crosses a middlebox? Capture on **both** sides before concluding anything.
- Match packets by sequence number (`tcpdump -nS`), never by address.
- Quick reply, faster than the ping time to the server? Suspect an injected RST from a closer device.
- Worked until idle, then died? Compare the idle gap with the device's timeout.
- Reply visible at the far side but not the near side? Check for asymmetric routing and per-device state.

**Invariants**

- Every near-side packet appears on the far side, rewritten if NAT, unless the middlebox consumed it.
- A packet that appears on only one side was either dropped or created in between.
- A stateful device only trusts flows it saw begin.

**Common error traps**

- Concluding a drop location from a single capture.
- Treating an empty server log as proof the client never sent.
- Reading "Connection refused" as the server's answer without checking timing and the far-side capture.
- Trusting a missing packet at B without checking that the capture itself kept up.
