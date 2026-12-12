## Performance pitfalls: Nagle, delayed ACK, and head-of-line blocking

### Advance Organizer

So far in this chapter, TCP's machinery has been about *correctness* (sequence numbers and ACKs) and *fairness* (congestion control). This unit covers a different problem: three behaviors that are individually sensible but make a fast network feel slow.

Two refreshers:

- From the data-transfer unit: sequence numbers count bytes, and an ACK carries the *next byte the receiver expects*.
- From the congestion-control unit: slow start and AIMD limit how much unacknowledged data may be in flight.

Three new ideas:

1. **Small writes and header overhead:** tiny payloads waste most of each packet.
2. **Nagle's algorithm meeting delayed ACK:** a sender policy to fix the waste and a receiver policy to save ACKs can combine into a stall of tens of milliseconds, even when the round-trip time (RTT) is 1 ms.
3. **Head-of-line blocking:** one lost segment delays bytes that have already arrived.

> [!question] Entry Prediction  
> A client application hands TCP a 40-byte request header, then immediately a 60-byte body, then waits for a reply. The server replies the instant it has all 100 bytes. The network RTT is 1 ms. Roughly how long until the reply arrives: about 1 ms, about 2 ms, or about 40 ms or more? Commit to a guess and a reason before opening the answer.
>
> > [!check]- Answer & Why  
> > On many default configurations it is about 40 ms or more, not about 1 ms. The second small piece is held back by the sender until the first is acknowledged. The server, which has only a partial request and nothing to send back, delays its ACK. The exchange waits for a *timer*, not for the network. The rest of the unit builds this model step by step.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the one-letter packet

Imagine a remote terminal where each keystroke becomes its own TCP segment. Assume IPv4 and TCP headers with no options, which is 20 + 20 = 40 bytes of header. One typed character is 1 byte of payload, so the packet is 41 bytes and only about 2.4% of it is useful data. On a slow shared link, hundreds of such "tinygrams" per second can swamp the link with headers. John Nagle proposed a fix in 1984 (RFC 896): while a small segment is still unacknowledged, don't launch another small one; collect more bytes first.

#### Representational: what each header costs

| Payload bytes | Bytes at the IP level (payload + 40) | Useful fraction |
| --- | --- | --- |
| 1 | 41 | $1/41 \approx 2.4\%$ |
| 10 | 50 | $10/50 = 20\%$ |
| 100 | 140 | $100/140 \approx 71.4\%$ |
| 1460 (a full segment) | 1500 | $1460/1500 \approx 97.3\%$ |

Here 1460 is the usual maximum segment size (MSS) on a 1500-byte MTU path, and the table ignores the link-layer header and checksum added below IP. A common option, timestamps, adds 12 bytes of TCP header and makes small payloads slightly worse.

**Worked Example: 1000 one-byte writes.**

1. Sent as 1000 separate segments, each costs $1 + 40 = 41$ bytes, so the total is $1000 \times 41 = 41{,}000$ bytes to carry 1000 bytes of data.
2. Coalesced into one segment, the cost is $1000 + 40 = 1040$ bytes, which is $1000/1040 \approx 96.2\%$ useful.
3. The saving is possible because TCP is a byte stream with no message boundaries, so it is free to merge small hand-offs.

#### Abstract: the two rules

> **Nagle's rule (sender):** At most one *undersized* unacknowledged segment may be in flight. If unacknowledged data exists and the pending bytes are fewer than one MSS, hold them until the ACK arrives or a full MSS accumulates.
>
> **Delayed ACK (receiver):** The receiver may postpone an ACK, typically up to about 40 ms (common on Linux) or 200 ms (several other systems), hoping to piggyback it on data heading back. It should still ACK at once when two full-sized segments are waiting.

| When the application hands bytes to TCP | Nagle's action (subject to the window limits from earlier units) |
| --- | --- |
| Nothing unacknowledged is in flight | Send now, even if tiny |
| Data in flight, pending bytes ≥ 1 MSS | Send the full segment now |
| Data in flight, pending bytes < 1 MSS | Hold; release on ACK of the in-flight data |

### First-Principles Mechanism & Misconceptions

#### Why the two rules collide

Each rule is waiting for the other side. Nagle waits for an ACK before sending the second small piece. The receiver waits for more data (or a timer) before sending the ACK. Neither is a bug, but together the exchange waits out the *receiver's timer*, whatever the RTT.

```mermaid
sequenceDiagram
    participant C as Client TCP
    participant S as Server TCP
    Note over C: t=0 ms, hand-off 1 (40 B), nothing in flight
    C->>S: Segment A (40 B) sent immediately
    Note over C: t=0 ms, hand-off 2 (60 B) held by Nagle
    Note over S: t=0.5 ms, A arrives, request incomplete, ACK delayed (timer 40 ms)
    S-->>C: ACK 40 at t~40.5 ms
    Note over C: t~41 ms, nothing in flight, release B
    C->>S: Segment B (60 B)
    S->>C: Reply plus ACK at t~42 ms
```

**Worked Example: the stall, step by step (RTT 1 ms, so 0.5 ms each way; delayed-ACK timer 40 ms).**

1. $t=0$: the application hands over 40 bytes. Nothing is unacknowledged, so Nagle's rule lets it go immediately as segment A.
2. $t=0$: the application hands over 60 bytes. A is unacknowledged and 60 < 1460, so TCP holds these bytes.
3. $t=0.5$: A reaches the server. The server application is still waiting for the rest of the request, so there is no reply data to carry an ACK, and only 40 bytes are unacknowledged, not two full segments. The server starts its delayed-ACK timer.
4. $t=40.5$: the timer expires and the ACK (ack = 40) leaves.
5. $t \approx 41$: the ACK arrives and nothing is in flight, so the held 60 bytes go out as B.
6. $t \approx 41.5$: B arrives, and the server replies at once. The reply reaches the client at about 42 ms.

Without the hold, B would have left at $t=0$ and the reply would arrive at about 1 ms. The stall of about 40 ms comes from the timer and is independent of RTT.

**The trigger pattern ("write-write-read"):**

1. Two or more small hand-offs in a row.
2. The peer cannot respond until it has all of them.
3. No data is flowing back to carry a piggybacked ACK.

**Fixes, in order of preference:**

- Hand TCP the whole message in one piece so there is no second small segment to hold.
- If each hand-off is already a complete message that needs low latency, turn Nagle off with the TCP_NODELAY option.
- Some systems also offer receiver-side "quick ACK" settings, but these vary by operating system.

#### Misconception 1: "TCP_NODELAY makes TCP faster in every case"

**Predict.** A learner reasons: "Nagle only adds waiting, so disabling it can only help."

**Refute.** Take the 1000 one-byte writes above. With Nagle off, TCP sends 1000 tiny packets and 41,000 bytes cross the network for 1000 bytes of data. Each packet also costs processing at the sender, every router, and the receiver. Nagle exists to prevent exactly this. Disabling it removes the *hold*, not the *cost of tiny segments*. A full-size bulk transfer is unaffected either way, because full segments are never held.

**Repair.** TCP_NODELAY is a latency tool for traffic that is already batched into meaningful messages. Fix the pattern (batch the writes), then use TCP_NODELAY only where each hand-off must leave immediately.

#### Head-of-line blocking (HOL)

TCP promises the application an *in-order* byte stream with no gaps. Suppose five 1000-byte segments carry bytes 0–4999, and the second (bytes 1000–1999) is lost. Assume one-way delay 50 ms (RTT 100 ms) and all five sent back-to-back at $t \approx 0$.

| Time (ms) | Receiver event | ACK sent (next byte expected) | What the application can read |
| --- | --- | --- | --- |
| 50 | S1 (0–999) arrives | 1000 | bytes 0–999 |
| 50 | S3 (2000–2999) arrives, hole at 1000 | 1000 (duplicate ACK #1) | still 0–999; S3 stored |
| 50 | S4 (3000–3999) arrives | 1000 (dup #2) | still 0–999; S4 stored |
| 50 | S5 (4000–4999) arrives | 1000 (dup #3) | still 0–999; S5 stored |
| ~100 | Sender gets 3 duplicate ACKs, fast-retransmits S2 | — | — |
| ~150 | Retransmitted S2 arrives | 5000 | bytes 1000–4999, all at once |

Bytes 2000–4999 arrived at $t = 50$ but were readable only at $t = 150$, a delay of 1 RTT. If too few duplicate ACKs are generated (for example, the *last* segment is the one lost), the sender must wait for the retransmission timeout (RTO), which is commonly at least 200 ms on Linux.

#### Misconception 2: "The receiver throws away segments that arrive after a loss"

**Predict.** A learner assumes S3–S5 are discarded, so the sender must resend them.

**Refute.** The table shows the receiver *keeping* S3–S5 while duplicate ACKs repeat "I still need byte 1000." With selective acknowledgments (SACK), the ACKs also say "I hold 2000–4999," so the sender retransmits only S2.

**Repair.** Holding the bytes is correct; *delivering* them early would not be. The application would see bytes 2000 onward with a gap before them and could not know it. SACK saves bandwidth, but the in-order contract still delays delivery.

### Contrasting Cases

**Stalls from Nagle plus delayed ACK**

| Case | Pattern | Stall? | Why |
| --- | --- | --- | --- |
| A | 40 B, 60 B, then wait for reply | **Yes**, about one delayed-ACK timer | Second small piece held; server delays ACK |
| B | Same 100 B in one hand-off | No | One segment, nothing to hold |
| C | 1 MB sent in large hand-offs | No | Full segments are never held |
| Non-example | 40 B, wait for reply, then 40 B, wait for reply | No | The reply carries the ACK; each send finds nothing in flight |

**Blocking from in-order delivery**

| Case | Pattern | Blocked? | Why |
| --- | --- | --- | --- |
| D | One connection, loss mid-stream | **Yes**, later bytes wait | Single ordered byte stream |
| E | Two connections, loss on one | Only the connection that lost data | Each connection orders its own bytes |
| Non-example | Reordering by a few packets, no loss | Brief wait | The hole fills on its own, with no retransmission |

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> State Nagle's rule and the delayed-ACK rule in one sentence each. Then explain how they combine to produce a stall that is independent of RTT.
>
> > [!check]- Answer & Why  
> > Nagle: while unacknowledged data is in flight, hold pending data smaller than one MSS until an ACK arrives. Delayed ACK: the receiver may wait up to a timer (about 40–200 ms) before acknowledging, unless it has data to piggyback or two full segments pending. The sender waits for the ACK, the receiver waits for more data or its timer, so the exchange ends only when the timer fires. The wait is the timer's length, not the RTT.

> [!question] Discrimination  
> Which of these stall? (a) The application hands over 3000 bytes in one hand-off. (b) It hands over 20 bytes, then 20 bytes, then waits for a reply that needs all 40. (c) It hands over 20 bytes, waits for a reply, hands over 20 more, and waits again.
>
> > [!check]- Answer & Why  
> > Only (b). In (a), full segments go out without being held. In (c), the reply carries the ACK, so the second hand-off finds nothing in flight. In (b), the second 20 bytes are held while the server, which cannot answer yet, delays its ACK.

> [!question] Faded example (finish the calculation)  
> RTT is 20 ms (10 ms each way) and the delayed-ACK timer is 40 ms. The client hands over 30 B, 30 B, and 30 B back-to-back, then waits for a reply that needs all 90 B. The server replies instantly. With Nagle on, when does the reply reach the client? With TCP_NODELAY, when?
>
> > [!check]- Answer & Why  
> > Nagle on: the first 30 B leaves at $t=0$. The other two are held and merge into one 60 B pending chunk. The server receives the first piece at $t=10$ and starts its timer, which fires at $t=50$. The ACK reaches the client at $t=60$, the client releases 60 B, which arrives at $t=70$, and the reply reaches the client at $t=80$. With TCP_NODELAY, all three pieces leave at $t=0$ and arrive at $t=10$, and the reply arrives at $t=20$. The stall adds 60 ms, which is one timer wait (40 ms) plus an extra RTT's worth of waiting on the ACK path.

> [!question] Novel transfer  
> (1) An application sends 50-byte messages. What fraction of each IP-level packet is payload? What if it batches ten messages into one 500-byte payload? (2) A browser fetches an image and a script over one TCP connection, with their bytes interleaved. A segment holding part of the image is lost, yet the script's bytes have all arrived. Why is the script delayed?
>
> > [!check]- Answer & Why  
> > (1) $50/90 \approx 55.6\%$, versus $500/540 \approx 92.6\%$ when batched. (2) The connection is one ordered byte stream. The receiver holds the later bytes but cannot deliver them past the hole, so the script waits for the retransmission, about 1 RTT with fast retransmit or an RTO if the loss is detected late. Sending the image and script on separate connections, or using a design that orders each conversation separately (as QUIC, a UDP-based transport, does), avoids this.

> [!question] Spiral link: loss recovery  
> From the loss-recovery unit: SACK tells the sender exactly which bytes the receiver holds. Does SACK remove head-of-line blocking? What happens if the lost segment is the last one sent?
>
> > [!check]- Answer & Why  
> > No. SACK stops the sender from resending bytes the receiver already has, which saves bandwidth, but the application still cannot read past the hole until it is filled. If the last segment is lost, no later segments generate duplicate ACKs, so the three-dup-ACK trigger never fires and the sender must wait for the RTO, a much longer stall.

### Retention Anchors

**Lean primitives**

- Header cost: 40 bytes of IP+TCP header per segment (no options), so useful fraction $= \text{payload}/(\text{payload}+40)$.
- Nagle: at most one undersized unacknowledged segment in flight.
- Delayed ACK: receiver waits up to a timer (about 40–200 ms) unless two full segments are pending or data can carry the ACK.
- Head-of-line blocking: received bytes after a hole are held, not delivered, until the hole is filled.

**Causal edges**

- Small writes → tiny packets → low useful fraction → Nagle's hold.
- Nagle's hold + receiver's delayed ACK + peer needing all the bytes → stall of about one timer, independent of RTT.
- In-order byte-stream contract → bytes after a loss cannot be delivered early → delay of about 1 RTT (fast retransmit) or an RTO.

**Refuted misconceptions**

- TCP_NODELAY is not faster in every case. It removes the hold but not the cost of tiny segments, so batch first.
- The receiver does not discard segments after a loss. It buffers them and acknowledges, and delivery waits for the hole.
