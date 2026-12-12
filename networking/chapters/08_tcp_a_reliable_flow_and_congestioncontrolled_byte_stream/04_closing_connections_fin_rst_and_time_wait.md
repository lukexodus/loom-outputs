## Closing connections: FIN, RST, and TIME_WAIT

### Advance Organizer

In the ordered phases of a web fetch (resolve, connect, secure, request, respond, **close**), this unit covers the last one. Earlier in this chapter, the three-way handshake opened a connection (ch08.it02). Data transfer then used sequence numbers that count bytes, with each ACK naming the next byte expected (ch08.it03). Closing has to solve three problems:

1. **Agree that no more bytes are coming**, without cutting off bytes still in flight.
2. **Abort** a connection that is broken or unwanted, immediately.
3. **Clean up** without letting a leftover packet from the old connection corrupt a new one.

The three new ideas are:

- **Graceful close, half-close, and the FIN states.**
- **RST** as an abort, and what triggers it.
- **TIME_WAIT**, and why the closer waits $2 \times \text{MSL}$.

The state diagram below is a state machine in the sense of ch00.it08: states, events, and transitions.

> [!question] Entry Prediction  
> Opening took three messages (SYN, SYN-ACK, ACK). Closing a connection after all the data has been exchanged seems simpler. Predict:  
> (a) How many segments does an orderly close take, and why?  
> (b) When the exchange is finished, does either side keep any record of the connection? If so, which side, and why might it want to?

> [!check]- Answer & Why  
> (a) Usually **four** segments (FIN, ACK, FIN, ACK), or three when the second side's ACK and FIN are merged into one segment. Each *direction* of a TCP connection is closed separately, because each direction is its own byte stream. Each "I'm done sending" needs its own acknowledgment.  
> (b) Yes. The side that closed first keeps a record in a state called TIME_WAIT. Its last ACK can be lost, and old packets can still be wandering in the network. Both problems are explained below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two pen-pals

Ana and Ben exchange letters. Ana mails "That's all from me." Ben replies "Got it," but he still has three pages about the weather, so he keeps writing. Ana keeps reading and mailing receipts. Later Ben writes "That's all from me too," and Ana replies "Got it." Ana keeps a copy of her last receipt in a drawer for a while, in case Ben writes "I never received your receipt." Then she can send another.

- "That's all from me" is a **FIN**.
- "Got it" is an **ACK**.
- The drawer is **TIME_WAIT**.

#### Representational: the same story as packets

Assume both sides are ESTABLISHED, everything sent so far has been acknowledged, the client's next sequence number is 1001, and the server's is 8001.

```mermaid
sequenceDiagram
    participant C as Client (active closer)
    participant S as Server (passive closer)
    Note over C,S: both ESTABLISHED
    C->>S: FIN+ACK seq=1001 ack=8001
    Note over C: FIN_WAIT_1
    Note over S: CLOSE_WAIT
    S->>C: ACK seq=8001 ack=1002
    Note over C: FIN_WAIT_2
    S->>C: FIN+ACK seq=8001 ack=1002
    Note over S: LAST_ACK
    Note over C: TIME_WAIT
    C->>S: ACK seq=1002 ack=8002
    Note over S: CLOSED
    Note over C: CLOSED after 2xMSL
```

> **Worked example: step by step.** Each row shows the state of each side after the segment has been sent and received.

| # | Segment | Client | Server | Why this step |
| --- | --- | --- | --- | --- |
| 1 | Client → Server: `FIN+ACK seq=1001 ack=8001` | FIN_WAIT_1 | CLOSE_WAIT | The client's program is done sending. The FIN takes sequence number 1001, just as a SYN does, so the client's next number becomes 1002. The server's kernel learns the client sends no more. |
| 2 | Server → Client: `ACK seq=8001 ack=1002` | FIN_WAIT_2 | CLOSE_WAIT | `ack=1002` means "I got everything through 1001, including the FIN." The server has not yet decided to close its own direction. |
| 3 | Server → Client: `FIN+ACK seq=8001 ack=1002` | TIME_WAIT | LAST_ACK | The server's program closed. Its FIN uses 8001, and the ACK field repeats 1002 because nothing new arrived. |
| 4 | Client → Server: `ACK seq=1002 ack=8002` | TIME_WAIT | CLOSED | `ack=8002` acknowledges the server's FIN. The server can forget the connection. The client cannot yet. |

The terms are defined as follows:

- The **active closer** sends the first FIN (here the client). The **passive closer** receives it first.
- CLOSE_WAIT means the kernel is waiting for the local *program* to close.

### Abstract Invariants and Practice

Three rules summarize the mechanism:

- **FIN rule.** A FIN means "I will send no more bytes." It occupies one sequence number, so it is ordered after all earlier data, acknowledged by `FIN seq + 1`, and retransmitted by the usual timeout if lost.
- **Independence rule.** Each direction closes on its own. After one side's FIN, that side can still *receive*. This is a **half-close**, and it should not be confused with the *half-open* connections of the handshake and SYN-flood discussion.
- **Merge rule.** If the passive closer's program has already closed by the time the first FIN arrives, its ACK and FIN can travel in one segment, giving three segments instead of four.

> [!question] Faded Example 1: roles swapped  
> The server's next sequence number is 9001 and the client's is 2001. Nothing is in flight. This time the **server's** program closes first. Fill in each `____`.
>
> 1. S→C `FIN+ACK seq=9001 ack=2001`. Server: FIN_WAIT_1. Client: ____
> 2. C→S `ACK seq=2001 ack=____`. Server: ____. Client: ____
> 3. C→S `FIN+ACK seq=____ ack=____`. Client: ____
> 4. S→C `ACK seq=____ ack=____`. Server: ____. Client: ____
>
> Which side holds TIME_WAIT?

> [!check]- Answer & Why
>
> 1. Client: CLOSE_WAIT.
> 2. `ack=9002`. The server's FIN used 9001. Server: FIN_WAIT_2. Client: still CLOSE_WAIT, since its own program has not closed.
> 3. `seq=2001 ack=9002`. The earlier ACK carried no data, so 2001 is still unused. Client: LAST_ACK.
> 4. `seq=9002 ack=2002`. Server: TIME_WAIT. Client: CLOSED.
>
> The **server** holds TIME_WAIT because it was the active closer. The rule follows who closes *first*, not who is the "client".

> [!question] Faded Example 2: half-close  
> The client sends `FIN seq=1001`, and the server ACKs it with `ack=1002`. The server then sends 300 bytes of data starting at `seq=8001`, followed by its own FIN. Using only the rules above:  
> (a) What `ack` does the client put on the data? (b) What state is the client in while the data arrives? (c) What `seq` does the server's FIN carry? (d) What `ack` does the client's final ACK carry?

> [!check]- Answer & Why  
> (a) `8301`, the next byte expected after 8001 to 8300. (b) FIN_WAIT_2. The client's FIN closed only *its* sending direction, so it can still receive and ACK. (c) `8301`, the first number after the data. (d) `8302`, which covers the FIN's single sequence number.

### First-Principles Mechanism & Misconceptions

#### Why FIN travels in order with data

A TCP connection is two independent byte streams, one per direction. Ending a stream must not lose bytes still in flight, so the "end" marker is placed in the byte order. The FIN takes one sequence number *after* the last data byte, so the receiver can deliver all earlier data before reporting end-of-stream. If a FIN is lost, the sender retransmits it after a timeout, exactly like data.

#### RST: abort without ceremony

A **RST** (reset) segment says "this connection does not exist, or I am throwing it away." The receiver moves to CLOSED immediately and discards any received data the program has not yet picked up. A RST is **not acknowledged** and not retransmitted. If it is lost, the next stray segment simply provokes another RST. Common triggers:

- **No listener.** A SYN arrives at a port where no process is waiting.
- **Unknown connection.** A segment arrives for a connection the host has no record of, for example after a reboot.
- **Closing with unread data.** On common systems (Linux, BSD), a program that closes while received bytes are still unread causes a RST instead of a FIN.
- **Explicit abort.** The program requests an abortive close.
- **Middlebox injection.** A firewall or similar device forges a RST on an endpoint's behalf.

#### TIME_WAIT: why the active closer lingers

**MSL** (Maximum Segment Lifetime) is the longest time a segment is assumed to survive in the network. IP's TTL counts hops rather than seconds, so MSL is a conservative time bound standing in for it. The active closer holds the connection for $2 \times \text{MSL}$, for two reasons.

**Reason 1: the final ACK can be lost.** If the final ACK is lost, the server, still in LAST_ACK, times out and retransmits its FIN.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: TIME_WAIT
    Note over S: LAST_ACK
    C-xS: ACK seq=1002 ack=8002 (lost)
    Note over S: timeout, retransmit FIN
    S->>C: FIN+ACK seq=8001 ack=1002
    Note over C: still in TIME_WAIT, re-ACKs and restarts the wait
    C->>S: ACK seq=1002 ack=8002
    Note over S: CLOSED
```

If the client had gone straight to CLOSED, the retransmitted FIN would reach a host with no record of the connection and be answered with a RST. A clean close would turn into an error on the server.

**Reason 2: delayed duplicates.** A data segment from the old connection can sit in a queue for a long time (store-and-forward, queuing delay). A new connection between the same four values (client address, client port, server address, server port, the **4-tuple**) may start before that segment arrives. Sequence numbers are 32-bit and wrap around (modular arithmetic), so the stale segment's numbers can fall in a range the new connection would accept, and its bytes would be spliced into the new stream. Waiting $2 \times \text{MSL}$ is one MSL for the final ACK to die out plus one MSL for a retransmitted FIN to arrive. By then every stale segment has expired.

For example, with $\text{MSL} = 30\ \text{s}$, the wait is $2 \times 30\ \text{s} = 60\ \text{s}$. The specification's nominal MSL is 2 minutes, but many systems use less. Linux fixes TIME_WAIT at 60 seconds.

#### Misconception 1: "Closing a socket instantly frees the port on both sides"

> [!question] Predict  
> A client program closes its connection (it was the first to send FIN) and exits. A new program immediately tries to open a connection from the same local port to the same server address and port. Predict: what does the client's kernel still remember, who else holds state, and does the attempt succeed?

> [!check]- Answer & Why  
> **Refute.** The program's file descriptor, its private handle to the kernel resource, is released at once. The *kernel's* record of the conversation is a separate thing, and it outlives the process. The active closer's kernel keeps the 4-tuple in TIME_WAIT for $2 \times \text{MSL}$, so reusing that exact 4-tuple is blocked. The passive closer, by contrast, reached CLOSED as soon as the final ACK arrived. "Both sides" is therefore wrong, and the two sides are asymmetric.  
> **Repair.** What is blocked is that *exact* 4-tuple, not "the port". A connection from a different local port, or to a different remote endpoint, is unaffected. This is a leaky abstraction: the program sees "closed" while the kernel still holds state.

#### Misconception 2: "A RST means the peer handled an error gracefully"

> [!question] Predict  
> Your browser reports "connection reset" halfway through a download. Is that the server politely reporting a problem it handled?

> [!check]- Answer & Why  
> **Refute.** A RST is an abort, not a goodbye. It is not acknowledged, and it makes the receiver discard unread data, so the rest of the download is gone. A problem the server *handled* at the HTTP level, such as a 500 status, travels inside a healthy connection that ends with a normal FIN.  
> **Repair.** FIN means "I'm done, and everything I sent is yours." RST means "this connection is over right now, and nothing still in flight can be trusted."

### Contrasting Cases

| Case | Trigger | On the wire | Local outcome | What the program sees |
| --- | --- | --- | --- | --- |
| **A. Orderly close** | Client finishes | FIN, ACK, FIN, ACK | Closer: FIN_WAIT_1, FIN_WAIT_2, TIME_WAIT, CLOSED | Peer finished sending (end of stream), no error |
| **B. Half-close** | Client done sending, still wants the reply | FIN, ACK, then server data, then server FIN | Client stays in FIN_WAIT_2 while data arrives | Data keeps arriving after the client's FIN |
| **C. Refused** | SYN to a port with no listener | SYN → `RST+ACK` at once | Attempt dies in SYN_SENT | "Connection refused" within one round trip |
| **D. Reset mid-stream** | Peer rebooted, closed with unread data, or a firewall forged it | data → RST | CLOSED at once, unread data lost | "Connection reset by peer" on next use |
| **E. Timeout (non-example)** | SYN or data sent into silence | SYN repeated, **no reply** | Stays in SYN_SENT, retries, then gives up | "Connection timed out" after a long wait |

**Reading the table:**

- **C and D versus E.** In C and D, *someone spoke*: a RST proves a live host answered. In E nobody spoke, which means a dead host, a broken path, or a firewall that silently drops.
- **C versus D.** The difference is whether a connection already existed.
- **Where the RST came from.** Where you captured the packet decides what you can see. A firewall configured to reject can mimic "refused", so check the RST's source and the capture point.
- **E is not a close at all.** No FIN or RST ever appears.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> The server's next sequence number is 6001 and the client's is 300. The client closes first and nothing is in flight. Write the four segments (flags, `seq`, `ack`) and both sides' states after each. Which side waits $2 \times \text{MSL}$?

> [!check]- Answer & Why
>
> 1. C→S `FIN+ACK seq=300 ack=6001`. Client FIN_WAIT_1, server CLOSE_WAIT.
> 2. S→C `ACK seq=6001 ack=301`. Client FIN_WAIT_2.
> 3. S→C `FIN+ACK seq=6001 ack=301`. Server LAST_ACK, client TIME_WAIT.
> 4. C→S `ACK seq=301 ack=6002`. Server CLOSED.
>
> The client waits, because it is the active closer. The FIN uses one sequence number, which is why `ack` rises by one past the FIN.

> [!question] 2. Discrimination  
> Classify each log and say what it tells you about reachability and where to look next:  
> (a) A SYN is sent, and a `RST+ACK` returns 20 ms later.  
> (b) A SYN is sent several times, and no reply ever comes.  
> (c) A download is running normally, and a RST arrives from the server's address mid-stream.

> [!check]- Answer & Why  
> (a) **Refused.** The host and path work and something answered, but nothing is listening, or a rule rejects. Check that the service is running on that port.  
> (b) **Timeout.** Nothing came back, so the host is down, the path is broken, or a firewall drops silently. Isolate with ping and traceroute.  
> (c) **Reset by peer.** A connection existed and was aborted. Capture on both ends to see whether the server really sent it or a middlebox forged it.

> [!question] 3. Novel transfer: reboot  
> A server loses power and reboots while a client holds an idle connection. After the reboot, the client sends 100 bytes on the old connection. What happens, and why is it not a timeout?

> [!check]- Answer & Why  
> The rebooted server has no record of the connection, and no FIN was ever sent. It answers the stray segment with a RST. The client goes to CLOSED and the program sees "reset by peer". It is not a timeout because the host is alive and replies. Had the host stayed down, there would be silence and a timeout. An idle connection cannot detect the peer's disappearance until it sends something.

> [!question] 4. Novel transfer: shortening TIME_WAIT  
> An engineer sets TIME_WAIT to 2 seconds while the real MSL is 30 seconds. Name the two protections that degrade and the failure each allows.

> [!check]- Answer & Why  
> (1) **Delayed duplicates.** A stale segment can live up to 30 s, outlasting the 2 s wait, so it can corrupt a new connection that reuses the 4-tuple. (2) **Lost final ACK.** A retransmitted FIN may arrive after the closer has left, so it meets a RST and the passive side sees an error instead of a clean close. Both protections depend on the wait covering about $2 \times \text{MSL}$.

> [!question] 5. Spiral link  
> (a) In ch08.it02, a SYN consumed one sequence number. Which flag here does the same, and what ambiguity appears if it did not, given "ACK = next byte expected"? (b) In the state diagram, which transition fires on a timeout event rather than a packet arrival?

> [!check]- Answer & Why  
> (a) **FIN.** Without its own number, the ACK of the FIN would carry the same `ack` as the ACK of the last data byte, so the sender could not tell whether the FIN arrived. A FIN would also not be ordered after the data or retransmittable like data.  
> (b) **TIME_WAIT → CLOSED** on the $2 \times \text{MSL}$ timer. The server's LAST_ACK retransmission is also a timeout event, but it repeats the FIN without changing state.

### Retention Anchors

**Primitives**

- FIN = "no more bytes from me." It takes one sequence number.
- RST = abort. It is unacknowledged and wipes state immediately.
- TIME_WAIT lives on the active closer for $2 \times \text{MSL}$, keyed by the 4-tuple.
- Active closer = first FIN sender. Passive closer = CLOSE_WAIT, then LAST_ACK, then CLOSED.

**Causal edges**

- FIN occupies a sequence number, so it is ordered after data, ACKable, and retransmittable. That prevents truncation.
- Two independent byte streams give half-close and four segments, or three when ACK and FIN merge.
- The final ACK can be lost and the FIN retransmitted, so the closer must linger.
- Old segments can live up to MSL, so waiting $2 \times \text{MSL}$ keeps ghosts out of the next connection.
- Immediate RST in SYN_SENT means refused. RST on an established connection means reset by peer. No reply at all means timeout.

**Refuted misconceptions**

- ❌ "Closing frees the port on both sides." ✅ The process handle goes at once, but the active closer's kernel holds the 4-tuple for $2 \times \text{MSL}$, and the passive closer does not wait.
- ❌ "RST is a graceful error report." ✅ RST is an abort that discards in-flight data. Graceful means FIN.
