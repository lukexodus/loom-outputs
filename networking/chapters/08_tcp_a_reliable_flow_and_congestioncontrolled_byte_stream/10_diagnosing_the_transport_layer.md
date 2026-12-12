## Diagnosing the transport layer

### Advance Organizer

**Goal.** When a TCP-based tool fails, read the error message, a `ss` listing, or a packet capture, name the one TCP mechanism responsible, and say what evidence would prove you wrong. Then retell the whole web-fetch journey with the transport layer filled in.

**Prerequisites, one line each:**

- **Closing (ch08.it04):** FIN is a polite goodbye, RST is an abort, and the side that closes first waits in TIME_WAIT for 2 × MSL.
- **Flow control (ch08.it05):** the receiver's advertised window says how much more data it can hold, and a window of 0 tells the sender to pause.
- **Loss recovery (ch08.it06):** the sender measures RTT, sets a retransmission timeout (RTO), and resends early after three duplicate ACKs, with SACK to avoid resending data that already arrived.
- **Congestion and queues (ch08.it08):** the sender's congestion window shrinks after loss, and oversized queues add seconds of delay.
- **Pitfalls (ch08.it09):** Nagle's algorithm combined with delayed ACKs can stall small writes for tens of milliseconds, and in-order delivery lets one lost segment hold up everything behind it.
- **IPv4 failures (ch05.it08):** a host-side check (address, mask, gateway, route lookup) and a path-side check separate "can't leave" from "can't arrive."

**When this applies.** Use it when something that runs over TCP (a browser, `curl`, a database client) fails or crawls, and you have at least one piece of evidence to read.

> [!question] Entry Prediction  
> You run `curl` against two servers. The first prints `Connection refused` after 3 ms. The second prints `Connection timed out` after 10 seconds. A teammate says, "Same problem, both just can't connect." Which of the two proves that a machine on the other end actually received your packet and answered? Predict before opening the answer.

> [!check]- Answer & Why  
> The **refused** one. A refusal is a reply: the SYN arrived, and something sent back an RST. That proves the path works in both directions and some machine is alive. A **timeout** is silence. The SYN, or the reply, vanished, and you cannot yet tell where. The two messages point to opposite parts of the journey, so treating them as "the same" sends you looking in the wrong place.

### Conceptual Why + Worked Example

#### Concept 1: failure signatures

A **failure signature** is the pattern of evidence, "what I see and how fast", that points to one family of mechanisms. An error message is a compressed signature, and the packets behind it are the full one. TCP failures fall into four signatures, one for each way the conversation can break:

| Signature | What the wire shows | Mechanism | What it tells you |
| --- | --- | --- | --- |
| **Refused** | SYN out, RST back within roughly one round trip | Reached a host (or a device speaking for it) with nothing accepting that port | Path works both ways. The problem is *who is at that port* |
| **Timed out** | SYN out, then the same SYN again at 1 s, 3 s, 7 s (the retransmission timer doubling), nothing back | The SYN or its reply was lost or discarded | Something is silent. Location unknown |
| **Reset** | Connection was established and carrying data, then an RST arrives | One side aborted | A peer, or a device holding state for the connection, gave up |
| **Stalled** | Connection stays up but bytes stop (or crawl) | Zero window, repeated retransmission with RTO backoff, or a small-write delay | The connection is alive and *waiting* for something |

Timeouts come in two kinds. The **tool's own timer** (`curl` gave up after 5 s) and the **operating system's give-up point** (a typical Linux default retries the SYN for about two minutes) are different clocks. Either one produces the words "timed out", and neither says why nothing came back.

Timed out and refused look alike only if you ignore speed and the wire. A refusal arrives in about one round trip. A timeout means you waited through retransmissions, so it takes seconds.

```mermaid
flowchart TD
  A["Failure: message + ss or capture"] --> B{"Did the SYN get any reply?"}
  B -->|"Nothing, SYN repeats at 1s, 3s, 7s"| C["TIMED OUT: lost or discarded somewhere"]
  B -->|"RST right away"| D["REFUSED: host answered, no taker at that port"]
  B -->|"SYN-ACK arrived"| E{"Did data flow, then stop?"}
  E -->|"RST arrives mid-stream"| F["RESET: a peer aborted"]
  E -->|"Connection up, no progress"| G{"What do the ACKs show?"}
  G -->|"win 0 from receiver"| H["Flow control: receiver not draining"]
  G -->|"Retransmits, dup ACKs, cwnd 1"| I["Loss recovery or congestion"]
  G -->|"Small writes, ~40 ms gaps"| J["Nagle meets delayed ACK"]
```

#### Worked example: "the checkout page hangs"

**Observation.** On one laptop: `curl: (28) Failed to connect to api.example.net port 443 after 5001 ms: Timeout was reached`.

**Step 1: classify by signature.** The message says "failed to connect", after a wait, with no refusal. That is the *timed out* signature. *Why:* a refusal would have come back in milliseconds, so someone discarded a packet rather than answering it.

**Step 2: read the socket state.** While `curl` waits, run `ss -tan`. Ignore the two numeric columns, which relate to host internals in the next chapter. Read only the state:

```
State      Recv-Q Send-Q  Local Address:Port    Peer Address:Port
SYN-SENT   0      1       10.0.0.5:51514        203.0.113.9:443
```

`SYN-SENT` means our SYN is out and no SYN-ACK has come back. *Why this matters:* it confirms the stall is in the handshake itself, not in TLS or HTTP above it. Nothing has been negotiated yet.

**Step 3: list suspects and their falsifiers.** Each suspect gets one fact that would kill it:

| Suspect | Would be falsified by |
| --- | --- |
| Host reached, port closed (refused) | No RST appears, as observed. Already dead |
| Routing failure with an ICMP reply | No ICMP "unreachable" or "prohibited" message in the capture |
| SYN lost on the way out | A capture at the server *does* show the SYN arriving |
| SYN arrives, SYN-ACK lost on the way back | A capture at the server shows no SYN-ACK leaving |
| Server's half-open queue full | A capture at the server shows SYN-ACKs sent for every SYN |

**Step 4: pick a discriminating test.** Run `curl` against the same host on port 8443, where nothing listens. It prints `Connection refused` in 4 ms. *Why this is decisive:* a SYN to this host got in and an RST got back, so the host and the path pass TCP in both directions. Only port 443 behaves differently, and that points to something selectively discarding SYNs for port 443 (a rule on or near the server), not a broken route.

**Step 5: state the conclusion with its limit.** "Something drops port-443 SYNs silently." The limit is that the capture on the laptop cannot say *where*. Capture at the server next: SYN visible means the drop is on the server side, and SYN absent means it is upstream. Splitting the path in half like this is the divide-and-conquer isolation from the troubleshooting chapter.

> [!question] Check your reading  
> Why does the successful `ping` to the same server not contradict the conclusion?

> [!check]- Answer & Why  
> Ping sends ICMP echo, a different protocol (number 1 in the IP header) from TCP (number 6). A filter can pass one and discard the other. A ping reply proves the host and the path carry ICMP, as in ch05.it07. It says nothing about whether SYNs to port 443 are accepted. A reply proves only the thing that was actually tested.

#### Re-narrating the skeleton with transport expanded

In the skeleton from ch01.it06 (resolve, connect, secure, request, respond, close), "connect" and "close" hid the TCP work. Opened up, the journey reads as follows. Each row gets a failure signature of its own:

| Phase | What happens, with transport expanded | Characteristic failure |
| --- | --- | --- |
| Resolve | Name lookup over UDP, then ARP or neighbor lookup for the next hop | Name fails, or frames never leave the link |
| Connect | SYN, SYN-ACK, ACK, with initial sequence numbers and options (MSS, window scale, SACK) | Timed out or refused |
| Secure | TLS handshake carried *inside* the byte stream | Connection up, but the handshake fails or stalls |
| Request | HTTP request bytes, segmented by MSS, acknowledged cumulatively | Stalled (zero window, retransmission backoff) |
| Respond | Window grows by slow start, then additive increase; loss triggers fast retransmit or RTO | Slow or stalling transfers |
| Close | FIN exchange, then TIME_WAIT on the closing side; RST on an abort | Reset, TIME_WAIT pile-up |

The useful consequence is that a failure *before* the SYN-ACK is a network or port problem, and a failure *after* it belongs to the layers above or to the mid-stream mechanisms. Only the first kind is a handshake problem.

### Concept 2: reading socket state and captures

Two instruments carry most of the evidence:

- **`ss`** shows the kernel's current view of each TCP connection. `ss -tan` lists connections (`-t` TCP, `-a` all states, `-n` numeric addresses). `ss -ti` adds the sender's internal numbers. An illustrative line:

```
ESTAB 0 0 10.0.0.5:51520 203.0.113.9:80
	 cubic wscale:7,7 rto:1632 rtt:48.2/9.1 cwnd:1 ssthresh:7 retrans:1/3
```

Read it as follows: `rto:1632` is a retransmission timer of 1,632 ms (far above the 48 ms smoothed RTT, so the timer has backed off). `cwnd:1` is a congestion window collapsed to one segment, which is what a timeout does. `retrans:1/3` says some data is currently being resent, with three resends so far. Together they describe a connection recovering from an *outage*, not a slow link.

- **A capture** (Wireshark or `tcpdump`) shows packets. Display filters turn Wireshark's analysis into a search: `tcp.analysis.retransmission`, `tcp.analysis.duplicate_ack`, `tcp.analysis.zero_window`, `tcp.flags.reset == 1`. These flags are the tool's *inferences*, so confirm a surprising one against the raw sequence and ACK numbers.

**Capture point decides what you can claim.** A capture on the client sees what the client sent and received. It cannot tell whether a lost SYN died on the way out or its SYN-ACK died on the way back. Only a second capture at the server can split those cases.

### Concept 3: resource exhaustion

Sometimes nothing is broken. A finite pool runs out, and the symptom looks like a network fault.

**SYN backlog.** A server keeps a bounded list of half-open connections, the ones that received a SYN and sent a SYN-ACK but have not seen the final ACK. When the list is full, new SYNs are dropped. Clients experience *intermittent* timeouts, where some attempts connect and others hang, and `ss -tan state syn-recv` on the server shows a large count. A SYN flood fills this list on purpose, but an ordinary traffic spike can too.

**Ephemeral ports.** Every connection is identified by four values: source IP, source port, destination IP, destination port. Talking from one client IP to one server IP and port, only the source port can vary. A typical Linux client draws it from about 28,000 ephemeral ports (32768 to 60999, a default that can be changed).

**TIME_WAIT.** The side that closes first holds the connection record for a fixed 60 seconds on Linux, so late duplicate packets from the old connection cannot be mistaken for a new one. With a 60 s hold and about 28,000 ports, the ceiling for new connections per second to one destination is:

$$
\frac{28{,}232}{60\ \text{s}} \approx 470 \text{ connections/s}
$$

Past that rate, the client runs out of ports. New connection attempts fail *instantly* on the client with a message such as `Cannot assign requested address`, and no packet is ever sent.

**Many TIME_WAIT sockets are not automatically a bug.** They are the normal bill for closing connections correctly. A web server that closes many short connections will show thousands of them, costing little. TIME_WAIT becomes a problem only when it exhausts a *scarce* pool, which in practice means ephemeral ports on a client or proxy that opens connections rapidly to one destination.

### Faded Example

**Scenario.** A load-testing tool on one machine opens a new connection for every request to a single server (203.0.113.9:80) at 1,000 requests per second. After about a minute, many requests fail *immediately*, in under a millisecond, printing `Cannot assign requested address`. On the client, `ss -tan state time-wait | wc -l` prints roughly 28,200, nearly all pointing at 203.0.113.9:80. The server's own `ss` shows healthy traffic and no SYN-RECV buildup.

**Step 1 (done for you): signature.** The failure is instant and no SYN is sent. That is not *timed out* (which involves waiting for a reply) and not *refused* (which needs an RST from the far side). The cause is local to the client.

**Step 2:** Name the responsible mechanism.

**Step 3:** Compute the sustainable connection rate and compare it with the 1,000 per second demand.

**Step 4:** Name one observation that would falsify your explanation.

**Step 5:** Name two changes that remove the cause, not just the symptom.

> [!question] Fill in steps 2 to 5  
> Work them out on paper before opening the answer.

> [!check]- Answer & Why  
> **Step 2.** Ephemeral-port exhaustion caused by TIME_WAIT. Each finished connection holds its source port for 60 s, so with a single destination, ports run out. *Why it fits:* about 28,200 TIME_WAIT entries is essentially the whole port range, and the instant failure means the client refused to even start a connection.
>
> **Step 3.** $28{,}232 / 60 \approx 470$ connections per second is the ceiling, and 1,000 per second demands more than twice that, so failures begin roughly when the pool fills (a bit under a minute, since all 28,232 ports are consumed at about 530 per second beyond what is recycled).
>
> **Step 4.** Several observations would kill the explanation. If `ss` showed only a few hundred TIME_WAIT sockets, the pool would not be exhausted. If the failures were slow (a multi-second wait), it would be a timeout, not a local refusal. If failures also hit connections to a *different* server IP at the same moment, the pool would not be per-destination.
>
> **Step 5.** Reuse connections across requests (persistent connections) so far fewer are opened. Alternatively, spread the load across more destination addresses or ports, or add source addresses on the client. Widening the port range helps a little, but it can only reach about 64,000 ports, so it raises the ceiling by under 2.5 times and is a stopgap. Enabling reuse of TIME_WAIT entries for *outgoing* connections is a further mitigation on Linux, but it depends on TCP timestamps and is best treated as a supplement, not a first fix.

### Boundary Conditions & Failure Modes

- **A refusal is not always the target.** A firewall or load balancer can send an RST on a host's behalf. An RST proves *someone* answered, not that the destination machine did. Check the RST's source address and TTL against known-good replies from the host.
- **Silent drop versus polite reject.** A device that *discards* produces a timeout, and one that *rejects* produces a refusal or an ICMP "administratively prohibited". The same rule, configured two ways, yields two different signatures.
- **One capture point.** If your capture is on one side only, "SYN lost outbound" and "SYN-ACK lost inbound" are indistinguishable. Do not claim a location the evidence cannot support.
- **Stalled is not slow.** Zero window, RTO backoff, and Nagle-versus-delayed-ACK all stop the flow, and their fingerprints differ (`win 0` in ACKs, `rto` climbing with `cwnd:1`, steady 40 ms gaps). Slow-but-steady throughput under queuing delay (bufferbloat) is a different case again, with high RTT and no loss.
- **Resets have many authors.** The peer's application, a middlebox that expired its record of an idle connection, or a rule that tears down unwanted traffic can each send one. The RST tells you the connection died. Which device sent it needs the source address, the TTL, and timing.
- **Handshake succeeded, request failed.** If `ss` shows `ESTAB` and bytes are acknowledged, TCP is working. A certificate error or an HTTP 503 belongs to TLS or HTTP, not the transport layer.
- **SYN cookies hide backlog pressure.** A server under a SYN flood may defend itself in ways that change what its `ss` shows. Treat the absence of SYN-RECV buildup as weaker evidence during an attack.
- **Counts are snapshots.** One `ss` run tells you the state *now*. Failures that come and go need repeated sampling or a capture over time.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem and transfer  
> **Part A.** A large file download runs at about 10 MB/s, then freezes at 38%. After 30 seconds the browser reports `Connection reset by peer`. A capture on the client shows the server's data segments stop. The client's ACKs advertise `win 0` for roughly 28 seconds, then an RST arrives from the server. Name the signature and the mechanism behind the freeze, say what the reset most plausibly means, and give one observation that would falsify your explanation.
>
> **Part B (novel).** A monitoring script checks a login server every second. During the busy hour about 1 attempt in 20 prints `Connection timed out`, and the rest succeed instantly. On the server, `ss -tan state syn-recv` shows a large and growing list. Name the signature and mechanism, say why the intermittency matters, and give one observation at the server that would falsify your explanation.

> [!check]- Answer & Why  
> **Part A.** The signature is *stalled*, ending in a *reset*. The mechanism is flow control: the client's advertised window dropped to 0, meaning its receiver was not consuming data, so the server had to stop sending. The later RST most plausibly means the server gave up on a connection that made no progress and aborted it. *Why:* zero-window advertisements are the receiver telling the sender "I'm full", and a sender does not retransmit into a closed window. A falsifier is a capture showing duplicate ACKs and retransmissions instead of `win 0`. That would point to loss recovery, and the window would be open the whole time.
>
> **Part B.** The signature is *timed out*, and the mechanism is SYN backlog exhaustion: the server's list of half-open connections is full, so some SYNs are discarded and the client's retransmissions hit the same full list. *Why the intermittency matters:* a broken route or a blanket filter would fail *every* attempt. A fraction succeeding means the path and port are fine and a limited resource is saturating, rising and falling with load. A falsifying observation is a server-side capture that shows a SYN-ACK leaving for *every* SYN, including the failing attempts. In that case the drop is elsewhere, perhaps on the return path.

### Retention Anchors

**Decision triggers**

- Error appears in milliseconds → a reply came back → look for RST (refused) or ICMP.
- Error appears after a wait, with repeating SYNs → nothing replied → where is a second capture or an alternate-port test?
- Connection up, bytes stop → check the ACKs: `win 0`, retransmission with `cwnd:1`, or tiny-write gaps.
- RST arrives on an established connection → find *who* sent it (source address, TTL) before blaming anyone.
- Some attempts fail, others work → suspect a saturating pool (SYN backlog, ephemeral ports), not a broken path.

**Invariants**

- A reply proves a path in both directions. Silence proves only silence.
- Every explanation needs a stated falsifier, and a test that cannot embarrass your hypothesis is not discriminating.
- A capture can only support claims about what *its* vantage point could see.
- TIME_WAIT is normal and only harmful when it drains a small pool.

**Common error traps**

- Reading "timed out" and "refused" as synonyms.
- Treating a successful ping as proof that TCP works.
- Calling a pile of TIME_WAIT sockets a leak without checking the pool it is draining.
- Blaming the network for a failure that never produced a packet (instant local errors).
- Stopping at "the connection failed" instead of naming the mechanism and the evidence that would disprove it.
