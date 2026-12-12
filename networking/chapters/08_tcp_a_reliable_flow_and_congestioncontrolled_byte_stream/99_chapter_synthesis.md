## Chapter 8 Synthesis: TCP: A Reliable, Flow- and Congestion-Controlled Byte Stream

TCP builds one dependable service on top of unreliable IP. Every mechanism in this chapter exists because the layer below can lose, delay, reorder, or duplicate packets. Use the map to see how the pieces connect, the table to keep look-alike ideas apart, and the practice set to mix them, since real problems rarely arrive labeled by unit.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    IP["IP below: packets can be lost, delayed, reordered, duplicated"] --> SVC["TCP service: ordered reliable byte stream, no message boundaries"]
    SVC --> HDR["Header: ports, seq, ack, flags, window, options, data offset"]
    HDR --> HS["Handshake: SYN, SYN+ACK, ACK agree on ISNs, cost 1 RTT"]
    HS --> DATA["Data transfer: seq and ack count bytes, ACK N means bytes before N arrived"]
    DATA --> LOSS["Loss recovery: RTT samples, RTO with backoff, 3 dup ACKs, SACK"]
    DATA --> FLOW["Flow control: rwnd protects the receiver's buffer"]
    DATA --> CONG["Congestion control: cwnd protects the network, slow start then AIMD"]
    LOSS -->|"loss is the signal"| CONG
    FLOW --> LIM["Bytes in flight at most min of cwnd and rwnd"]
    CONG --> LIM
    CONG --> Q["Queues: big buffer plus loss-based sender gives bufferbloat"]
    Q -->|"AQM, ECN, BBR, fq_codel"| CONG
    DATA --> PERF["Pitfalls: Nagle, delayed ACK, head-of-line blocking"]
    LOSS -->|"hole holds back delivery"| PERF
    DATA --> CLOSE["Close: FIN is ordered and graceful, RST aborts, TIME_WAIT lingers"]
    LIM --> DIAG["Diagnosis: refused vs timeout, win 0, RST source, capture vantage point"]
    PERF --> DIAG
    CLOSE --> DIAG
    HS --> DIAG
```

**How to read it:** the top row is the contract (ordered bytes), the middle row is the machinery that keeps the contract, and the bottom row is what you see when something goes wrong. Loss recovery feeds congestion control because a lost segment is both a repair job and a signal.

### Side-by-Side Discrimination Table

| Confusable pair | Idea A | Idea B | How to tell them apart / failure when confused |
| --- | --- | --- | --- |
| **rwnd vs cwnd** | rwnd: the receiver's free buffer space, carried in every segment | cwnd: the sender's private estimate of what the network can carry | The sender obeys $\min(\text{cwnd},\text{rwnd})$. Blaming a slow transfer on "the window" without asking whose window leads to the wrong fix. |
| **FIN vs RST** | FIN: "no more bytes from me." It takes a sequence number, so it is ordered after data and retransmitted if lost. | RST: abort. It is unacknowledged and wipes state, discarding in-flight data. | FIN is the graceful path. Using RST (or reading it as a polite error) risks truncated data. |
| **Refused vs timed out** | Refused: an immediate RST in reply to a SYN. A reply came back, so the path works. | Timed out: silence plus repeating SYNs. Only silence is proven. | Milliseconds means a reply (RST or ICMP). A long wait means nothing answered. Treating them as synonyms sends you to the wrong layer. |
| **Timeout vs fast retransmit** | Timeout: the timer fires, so resend and double the RTO. cwnd restarts at 1. | Three duplicate ACKs: resend the missing bytes now, no doubling. cwnd is halved. | A timeout means ACKs stopped entirely, which is a worse sign. Duplicate ACKs mean later data is still getting through. |
| **Cumulative ACK vs SACK** | Cumulative ACK: "every byte before N has arrived." It cannot pass a gap. | SACK: extra ranges beyond the ACK point, so the sender learns which later bytes arrived. | Without SACK the sender sees only the first hole. With SACK it can resend just the missing pieces. |
| **Slow start vs congestion avoidance** | Slow start: cwnd doubles each round until ssthresh. | Congestion avoidance (AIMD): +1 segment per round, halve on loss. | Exponential growth is the ramp-up. Linear growth is the cautious probe. Short flows may finish before leaving slow start. |
| **Nagle vs delayed ACK** | Nagle (sender): hold an undersized segment while one is unacknowledged. | Delayed ACK (receiver): wait up to a timer to ACK unless two full segments are pending or data can carry the ACK. | Each is sensible alone. Together, with a peer that needs all the bytes, they stall for about one ACK timer, independent of RTT. |
| **Loss vs head-of-line delay** | Loss: a segment never arrives. | Head-of-line blocking: later bytes arrive but are held back until the hole is filled. | The receiver buffers and ACKs the later bytes but cannot deliver them. The application sees a pause of about 1 RTT (fast retransmit) or one RTO. |
| **Throughput limit by window vs by bandwidth** | Window-limited: $\text{rate} \le W/\text{RTT}$ | Bandwidth-limited: rate $\le$ link speed | If $W <$ the bandwidth-delay product, buying a faster link changes nothing. Window scaling (negotiated only in the SYN exchange) is the fix. |

### Interleaved Practice Set

> [!question] **Problem 1: A hole in the middle of a transfer**  
> A connection is established. The client's ISN was 2000 and the server advertised a window of at least 2,500 bytes. The client sends five data segments of 500 bytes each, starting at the first data byte. The second segment is lost; the other four arrive.
>
> a) What are the seq numbers of the five segments, and what ACK numbers does the server send, in order?  
> b) What does the sender do on the third duplicate ACK, and does the RTO double?  
> c) What can the receiving *application* read before and after the hole is filled?  
> d) If SACK were in use, what extra information would the duplicate ACKs carry?

> [!check]- Answer & Why  
> a) The SYN used up sequence number 2000, so the first data byte is 2001. The segments start at seq 2001, 2501, 3001, 3501, 4001. The server sends ACK **2501** after segment 1. Segments 3, 4, and 5 each arrive past a gap, so each triggers an immediate duplicate **ACK 2501**. That is three duplicates of the same number. ACK 2501 means "everything before 2501 arrived and I still need byte 2501." It cannot advance past the gap.
>
> b) On the third duplicate ACK the sender resends the missing bytes (seq 2501, 500 bytes) immediately, without waiting for the timer. The RTO does **not** double, because only a timeout doubles it. The ACK for the retransmitted segment gives no RTT sample (Karn's rule). cwnd is halved, not reset to 1.
>
> c) Before the hole is filled, the application can read only bytes 2001–2500. Bytes 3001–4500 sit in the receiver's buffer, acknowledged by the TCP layer's own accounting but not delivered. This is head-of-line blocking, a direct result of the ordered-stream contract. After the retransmission arrives, the server sends **ACK 4501** and the application can read all 2,000 bytes.
>
> d) The duplicates would add SACK ranges for bytes beyond the ACK point, growing as more segments arrive (3001–3500, then 3001–4000, then 3001–4500). The sender could then see that only 2501–3000 is missing. Plain ACKs show only the first hole.

> [!question] **Problem 2: Two failed connections, two captures**  
> A developer runs two connection attempts from one laptop. Capture A shows a SYN going out and a `[R.]` (RST+ACK) coming back 0.4 ms later. Capture B shows a SYN at t = 0 s, repeated at about t = 1 s and t = 3 s, with nothing ever coming back. A colleague says: "Ping to the host in B works, so TCP is fine and the app is broken."
>
> a) What does each capture tell you about the path and the far end?  
> b) Why do B's SYN gaps grow?  
> c) Is the colleague's argument valid?  
> d) Name one hypothesis for B and a specific observation that would disprove it.

> [!check]- Answer & Why  
> a) **A is "refused."** A reply came back, so the path works in both directions and the destination (or something answering for it) actively rejected the SYN, typically because nothing is listening on that port. To be sure the RST came from the real host, compare its source address and TTL. **B is a timeout.** Silence proves only silence: the SYN may have been dropped, the host may be down, or the SYN-ACK may have been lost on the way back.
>
> b) Each timeout doubles the wait before the next try (exponential backoff), so the gaps follow roughly 1 s, 2 s, 4 s. Retrying a dead path at a fixed fast rate would add load without helping.
>
> c) No. A ping uses ICMP, a different protocol. A firewall can pass ICMP and still drop TCP SYNs to one port. A successful ping is not proof that TCP works.
>
> d) Example hypothesis: "A firewall drops inbound SYNs to this port." A server-side capture is the discriminating test. If it shows the SYN arriving **and** a SYN-ACK leaving, the hypothesis is false and the loss is on the return path. If no SYN ever arrives at the server, the drop happens before it, which fits the hypothesis. Also remember that a capture only supports claims about what its own vantage point could see.

> [!question] **Problem 3: A fast link that feels slow, then feels laggy**  
> A 100 Mbit/s path has a base RTT of 80 ms. The receiver does not use window scaling, so its window is at most 65,535 bytes.
>
> a) What is the maximum throughput? What is the bandwidth-delay product (BDP)?  
> b) What fixes it, and when must it be arranged? What is the smallest shift $s$ that works?  
> c) After the fix, suppose the receiver advertises a very large window so that cwnd is the binding limit, and the bottleneck router has a 2 MB buffer. A loss-based sender (like CUBIC) runs a long upload. What happens to throughput and RTT?  
> d) Name two remedies for part (c) that do not involve giving up throughput.

> [!check]- Answer & Why  
> a) Throughput $\le W/\text{RTT} = (65{,}535 \times 8)/0.08 \approx 6.55$ Mbit/s, far below the link speed. The BDP is $100{,}000{,}000 \times 0.08 / 8 = 1{,}000{,}000$ bytes (1 MB). The sender needs about 1 MB in flight to keep the link busy, and the window allows 65 KB.
>
> b) **Window scaling**, negotiated only in the SYN exchange, so both ends must offer it at connection setup (it cannot be added later). The scaled window is the field value $\times 2^s$. $2^3$ gives 524,280 bytes (too small) and $2^4$ gives 1,048,560 bytes (enough), so $s = 4$.
>
> c) A loss-based sender grows cwnd until a drop, and a drop needs a full buffer. So a standing queue forms. Full queue delay is $2{,}000{,}000 \times 8 / 100{,}000{,}000 = 0.16$ s, so the loaded RTT is about $80 + 160 = 240$ ms. Throughput stays at about 100 Mbit/s, but delay triples. This is bufferbloat, diagnosed by the *change* in RTT between idle (80 ms) and loaded (about 240 ms).
>
> d) Any two of: AQM or ECN (early signals, so the queue stays short; ECN needs both ends and the router to cooperate), per-flow queues such as fq_codel (so a ping does not wait behind the upload), a model-based sender such as BBR (aims for in-flight data near the BDP), or a buffer sized near one BDP. More buffering is not a remedy: it hides loss and adds delay.

> [!question] **Problem 4: The mysterious 40 ms stall**  
> An application sends a request by calling `write()` twice: first a 4-byte length prefix, then a 200-byte body. RTT is 20 ms, yet every request takes about 40 ms longer than expected. The server replies only after it has the whole request. The client then calls `close()`.
>
> a) Explain the stall using two mechanisms.  
> b) Why is simply enabling TCP_NODELAY an incomplete fix? What is better?  
> c) What state does the client end up in after `close()`, and for how long?  
> d) How does the server know the request ended, given TCP has no message boundaries?

> [!check]- Answer & Why  
> a) The 4-byte write goes out at once (nothing unacknowledged yet). The 200-byte write is smaller than a full segment and there is unacknowledged data in flight, so **Nagle** holds it. The server has only the 4 bytes, needs more before replying, and has no data to piggyback an ACK on, so **delayed ACK** makes it wait up to its timer (about 40–200 ms). Each side waits for the other. The stall is about one ACK timer, independent of the 20 ms RTT.
>
> b) TCP_NODELAY removes the hold but not the cost of tiny segments. The 4-byte segment has a useful fraction of $4/(4+40) \approx 9\%$. A single combined write (or `writev`) sends 204 bytes in one segment with a useful fraction of $204/244 \approx 84\%$ and no stall. Batch first, and use NODELAY only if you still need it.
>
> c) The client sent the first FIN, so it is the **active closer** and enters TIME_WAIT for $2 \times \text{MSL}$, keyed by the 4-tuple. This lets a lost final ACK be re-sent and keeps old segments out of the next connection on that 4-tuple. TIME_WAIT is normal, and only harmful if it drains a small pool such as ephemeral ports.
>
> d) It does not know from TCP alone. The bytes are a stream, so the application must frame its own messages. Here the 4-byte length prefix tells the server how many bytes to expect. A FIN means "no more bytes from me," not "end of this message."

### Novel Transfer Challenge

> [!question] **A transfer over a long-delay satellite link**  
> A field office uploads a large file over a geostationary satellite link: 50 Mbit/s, base RTT 600 ms, and about 0.5% random packet loss from radio noise (not from full queues). The sender uses a standard loss-based TCP with an initial cwnd of 10 segments of 1,460 bytes, and a receiver with window scaling enabled. The developer reports: (1) the first data takes a long time to start, (2) the transfer takes seconds to ramp up, and (3) after ramp-up, throughput sits far below 50 Mbit/s.
>
> Using this chapter's ideas, explain each symptom with a mechanism and a number, say what the sender wrongly *assumes* about the loss, and propose two changes. Then state how you would check your explanation and what result would disprove it.

> [!check]- Answer & Why  
> **Symptom 1, slow start of the connection.** The handshake costs one RTT before data flows (the third segment may carry data), so about 0.6 s of waiting at minimum.
>
> **Symptom 2, slow ramp-up.** The BDP is $50{,}000{,}000 \times 0.6 / 8 = 3{,}750{,}000$ bytes. Starting from $10 \times 1{,}460 = 14{,}600$ bytes and doubling each round, reaching about 3.75 MB takes about 8 rounds ($14{,}600 \times 2^8 \approx 3.74$ MB), so roughly $8 \times 0.6 = 4.8$ s. The ramp-up is bounded by RTT, not by bandwidth, and a short transfer may finish before ever reaching full speed. Without window scaling the cap would be $65{,}535 \times 8 / 0.6 \approx 0.87$ Mbit/s, and a scale of $s = 6$ ($65{,}535 \times 64 \approx 4.19$ MB) is the smallest that covers the BDP. The scenario says scaling is on, so this is a check, not the cause.
>
> **Symptom 3, throughput far below the link.** The sender cannot tell *why* a segment was lost, and a loss-based sender treats a loss as congestion. Random radio loss therefore keeps triggering cwnd halving. After a halving from about 3.75 MB, cwnd is about 1.9 MB, roughly 1,285 segments. AIMD regrows by +1 segment per RTT, which takes on the order of 1,285 rounds at 0.6 s, so **about 13 minutes**. With losses arriving far more often than that, cwnd never recovers, so the pipe stays mostly empty. This is the "loss always means congestion" assumption failing in the opposite direction from the usual misconception. Each loss also holds back delivery of later bytes (head-of-line blocking) for about one RTT of 0.6 s, which makes the application feel jerky.
>
> **Two changes.** (1) Use SACK, so several losses in one window are repaired together instead of one per RTT. (2) Use a sender that does not equate every loss with congestion, such as BBR (which aims for in-flight data near the BDP), or run the transfer over several parallel connections so one halving costs less. Raising the initial cwnd also shortens the ramp-up. Which of these are available depends on your systems, and I have not checked what is currently deployed.
>
> **How to check, and what disproves it.** Capture at the sender and compare cwnd (from `ss -ti` or similar) against the retransmission pattern. The explanation predicts cwnd repeatedly collapsing right after each loss event, with `win` never near zero. If instead the capture shows the receiver advertising small or zero windows, the limit is flow control, not loss, and the explanation is wrong. If the throughput stays low with *no* retransmissions at all, loss is not the cause either. Remember that a sender-side capture can say what the sender saw but not why a packet was lost along the way.
