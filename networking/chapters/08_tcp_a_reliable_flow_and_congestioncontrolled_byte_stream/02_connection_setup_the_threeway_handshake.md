## Connection setup: the three-way handshake

### Advance Organizer

**Where this fits.** Every web fetch has ordered phases: resolve the name, **connect**, secure, request, respond, close. This unit zooms into the *connect* phase for TCP. In the previous unit you met TCP's service (a reliable stream between two ports) and its segment header, including the sequence number, acknowledgment number, and flag fields. This unit shows how two machines get from "nothing" to "a connection both sides agree exists." You will also use state machines (states, events, transitions) from earlier in the course.

**The problem it solves.** TCP promises ordered, reliable delivery, so both ends must keep *state* (remembered facts about the conversation). Before any data flows, both ends must agree on three things:

1. Both are willing to talk.
2. Both know the starting number for their own direction's numbering.
3. Each knows the other has received that starting number.

All of this must work over a network that can lose, delay, duplicate, and reorder packets.

**Terms used below.**

- A **flag** is a one-bit field in the TCP header. **SYN** ("synchronize") means "I am announcing my starting number." **ACK** ("acknowledgment") means "the acknowledgment-number field is meaningful in this segment."
- The **initial sequence number (ISN)** is the starting value each side picks for its own sequence numbers.
- A **segment** is a TCP header plus payload. A *four-tuple* is (source IP, source port, destination IP, destination port), which names one connection.

> [!question] Entry Prediction  
> A client wants to open a TCP connection to a server over a network that may drop any packet. Before reading on, commit to answers:
>
> 1. How many segments must cross the network before the client may send its first byte of application data?
> 2. What must the *client's very first* segment carry?
> 3. Roughly how much waiting does this add if the round-trip time is 40 ms?
>
> > [!check]- Answer & Why
> >
> > 1. **Three segments** (SYN, SYN-ACK, ACK) form the handshake. The client can put its first data in the third segment, so the client waits for two segments' worth of travel (one round trip) before sending data.
> > 2. A **SYN flag** and the client's **initial sequence number**, because the server must learn where the client's numbering starts.
> > 3. About **40 ms**: one full round trip passes before the client can send data. If you guessed "zero," note that TCP does not let data flow until the server has answered.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a phone call

Ana rings Ben.

1. **Ana:** "Hello? I'm Ana, my first page of notes is page 100."
2. **Ben:** "Got your page 100. I'm Ben, my first page is page 700."
3. **Ana:** "Got your page 700. Here is my first real sentence…"

Each person *says* their starting number and each *hears it repeated back or confirmed*. Ben's reply does two jobs at once, confirming Ana's number and announcing his own, which is why three messages are enough instead of four.

#### Representational: the same call as TCP segments

Let the client's ISN be $x$ and the server's be $y$.

| Step | Sender | Flags | Seq | Ack | Meaning |
| --- | --- | --- | --- | --- | --- |
| 1 | Client | SYN | $x$ | (unused) | "I want to connect; my numbering starts at $x$." |
| 2 | Server | SYN + ACK | $y$ | $x+1$ | "Heard $x$. My numbering starts at $y$." |
| 3 | Client | ACK | $x+1$ | $y+1$ | "Heard $y$. We're connected." |

Why $x+1$ rather than $x$? The SYN itself occupies one slot in the numbering. So "I received your SYN, number $x$" is written as $x+1$. How numbering advances for *data* is the next unit's subject; here, remember only "a SYN uses up one number, and the ack names the slot after it."

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over S: LISTEN
    Note over C: CLOSED, picks ISN x
    C->>S: SYN seq=x
    Note over C: SYN_SENT
    Note over S: SYN_RECEIVED, picks ISN y
    S->>C: SYN-ACK seq=y ack=x+1
    Note over C: ESTABLISHED
    C->>S: ACK ack=y+1, may carry first data at seq=x+1
    Note over S: ESTABLISHED
```

#### Abstract: the invariant

> **Handshake rule.** A TCP connection exists, from one side's point of view, only after that side has (a) sent its own ISN and (b) seen that ISN acknowledged. Each direction therefore needs an announce and a confirm. The server's confirm of $x$ and announce of $y$ travel in one segment, giving three segments in total.

State view, using the state-machine tools you already have:

| State | Who | Event that moves it on | Next state |
| --- | --- | --- | --- |
| CLOSED | Client | application calls connect, send SYN | SYN_SENT |
| LISTEN | Server | SYN arrives, send SYN-ACK | SYN_RECEIVED |
| SYN_SENT | Client | SYN-ACK arrives, send ACK | ESTABLISHED |
| SYN_RECEIVED | Server | valid ACK arrives | ESTABLISHED |
| SYN_SENT / SYN_RECEIVED | either | timer expires | resend the SYN or SYN-ACK, eventually give up |

---

#### Worked Example (complete)

**Setup.** A laptop at `10.0.0.5` connects to `203.0.113.10` port 443. The kernel picks the ephemeral source port 50432. The client's ISN is $x = 4{,}000{,}000{,}000$ and the server's is $y = 123{,}456{,}789$. (ISNs are 32-bit, so they range from 0 to $2^{32}-1 = 4{,}294{,}967{,}295$.)

Capture it with absolute numbers (`-S`):

```
sudo tcpdump -n -S 'host 203.0.113.10 and tcp port 443'
```

Simplified output (real output adds window and option fields):

```
10.0.0.5.50432 > 203.0.113.10.443:  Flags [S],  seq 4000000000, length 0
203.0.113.10.443 > 10.0.0.5.50432:  Flags [S.], seq 123456789, ack 4000000001, length 0
10.0.0.5.50432 > 203.0.113.10.443:  Flags [.],  ack 123456790, length 0
```

`[S]` is SYN alone, `[S.]` is SYN plus ACK (the dot means ACK), and `[.]` is a bare ACK.

**Step-by-step causal rationale.**

1. **SYN, seq 4000000000.** The client's kernel picks $x$ and sends a segment with no payload. *Why length 0?* The client has nothing to say yet; the segment exists only to announce $x$. It also offers options such as the MSS here.
2. **SYN-ACK, seq 123456789, ack 4000000001.** The server was in LISTEN. It records the client's four-tuple and $x$, picks its own $y$, and acknowledges $x+1$. *Why does the ack say 4000000001?* It proves the server really saw $x$.
3. **ACK, ack 123456790.** The client sees ack $= x+1$, which matches what it sent, so the reply is for *its* SYN. It acknowledges $y+1$. *Why is this needed?* Without it, the server could never be sure $y$ arrived.
4. **Cost.** At step 3 the client is ESTABLISHED. The server becomes ESTABLISHED when step 3 arrives. Data can already ride on step 3.

**Spiral link: the four delays.** Suppose the path is 4,000 km and signals travel about 200,000 km/s in fiber. Propagation one way is $4000/200000 = 0.02\ \text{s} = 20$ ms, so RTT $\approx 40$ ms. A SYN is about 60 bytes, so at 100 Mbit/s its transmission delay is $480/10^8 = 4.8\ \mu\text{s}$, negligible. **The handshake's cost is dominated by propagation, not by size or bandwidth.** The client's first data reaches the server at about $40 + 20 = 60$ ms, versus about 20 ms if it could just fire a datagram.

#### Faded Example 1 (partially completed)

> [!question] Faded Step  
> Client ISN $x = 5000$, server ISN $y = 9000$. The first segment is given:  
> `Flags [S], seq 5000, length 0`  
> Fill in the second and third segments: flags, seq (where used), and ack.
>
> > [!check]- Answer & Why
> >
> > - Segment 2 (server to client): **Flags [S.], seq 9000, ack 5001**. The server announces $y$ and confirms the client's SYN as $x+1$.
> > - Segment 3 (client to server): **Flags [.], ack 9001**. It confirms the server's SYN as $y+1$. Its sequence value is 5001, which is where the client's numbering continues after its SYN.
> >
> > *Why:* each SYN consumes one number, so each confirmation names the number after it.

#### Faded Example 2 (mostly yours)

> [!question] Faded Step  
> Client ISN $x = 4{,}294{,}967{,}295$ (the largest 32-bit value). Server ISN $y = 7$. Write the ack value in the SYN-ACK and in the final ACK.
>
> > [!check]- Answer & Why
> >
> > - SYN-ACK ack $= (x+1) \bmod 2^{32} = 0$. The numbers wrap around, exactly like the modular arithmetic you know.
> > - Final ACK ack $= y+1 = 8$.
> >
> > *Why:* sequence numbers live in a 32-bit circle, so "one more than the maximum" is 0, not 4,294,967,296.

---

### First-Principles Mechanism & Misconceptions

#### Why two messages are not enough on an unreliable channel

Suppose we cut the handshake to two messages: client SYN, server "SYN-ACK = accepted." Two failures follow from the channel's failure model (loss, delay, duplication).

1. **Delayed duplicate SYN.** An old SYN from a dead connection wanders the network and arrives at the server minutes later. The server, seeing a plausible SYN, declares a connection open, allocates memory, and may send data to a client that never asked. With three messages, the server waits for a final ACK. The client, seeing an unfamiliar ack, will not confirm it, so the stale attempt dies.
2. **Unconfirmed server number.** If the SYN-ACK is *lost*, the server has no evidence the client ever learned $y$. It would believe the connection is open while the client believes it is not.

The general argument: each direction needs *announce plus confirm*. That is four events. Merging the server's confirm and announce into one segment leaves **three segments**. No fewer works, because $y$ would be unconfirmed.

> [!question] Predict  
> Suppose the final ACK of the handshake is lost on the network, but the client has already moved to ESTABLISHED. What state is the server in, and what will happen if the client then sends data?
>
> > [!check]- Answer & Why  
> > The server stays in **SYN_RECEIVED**. It has not seen proof that $y$ arrived. If the client's data segment arrives, it also carries ack $= y+1$, which serves as that proof, so the server moves to ESTABLISHED. If nothing arrives, the server's timer fires, it resends the SYN-ACK, and the client re-acknowledges. This shows why the handshake survives loss: every step can be repeated safely.

#### Misconception 1: "The handshake authenticates the peer"

> [!question] Predict  
> A server completes a handshake with a client whose source address is `198.51.100.7`. Has the server learned *who* the client is?
>
> > [!check]- Answer & Why  
> > **Refute:** No. The handshake only proves the party at that address *received* the SYN-ACK and could answer. That is a weak "can hear me at that address" test.  
> > **Repair:** The handshake establishes *agreement on numbers* and *reachability*, not identity. Anyone who can receive packets at an address can complete it. Identity checks happen later in the chain (the secure phase, TLS, which comes after connect). A spoofing attacker who cannot see the SYN-ACK cannot complete a handshake. That weak evidence is real but is not authentication.

#### Misconception 2: "Initial sequence numbers start at zero"

> [!question] Predict  
> Two successive connections between the same two ports both start at ISN 0. What could go wrong?
>
> > [!check]- Answer & Why  
> > **Refute:** ISNs are *chosen*, not fixed at zero.  
> > **Repair:** Two dangers follow from predictable or repeated ISNs. First, leftover segments from the *earlier* connection with the same four-tuple may still be in flight; if numbers overlap they can be mistaken for new data. Second, an attacker who can predict $y$ can spoof a trusted address and send the final ACK blind. This was used against address-trusting services such as `rsh` in the 1990s. Modern systems follow the RFC 6528 approach: ISN = a clock-driven counter plus a keyed hash of the four-tuple, so numbers advance over time yet look unpredictable from outside.

#### Listen queues, half-open connections, and SYN floods

When an application calls `listen()`, the kernel sets up two waiting areas:

```mermaid
flowchart LR
    A[SYN arrives] --> B[SYN queue: half-open entry]
    B -->|final ACK arrives| C[Accept queue: established, waiting]
    C -->|application calls accept| D[Application gets a file descriptor]
    B -.->|no ACK, entry expires| E[Entry discarded]
```

A **half-open** connection (in this context) is one in SYN_RECEIVED: the server has sent a SYN-ACK and is waiting. Each costs memory and a timer. A **backlog** is the size limit of these queues.

A **SYN flood** sends a torrent of SYNs, often with *spoofed* (forged) source addresses. The SYN-ACKs go to innocent hosts that never reply, so half-open entries pile up until the queue is full. Legitimate SYNs are then dropped. A client sees pure silence, not a refusal.

**Defense: SYN cookies.** The server encodes the needed information into $y$ itself, using a keyed hash of the four-tuple plus a coarse time stamp. It keeps *no* memory per SYN. When the ACK arrives with ack $= y+1$, it recomputes the hash and verifies it. This reuses your earlier idea of a one-way function. Trade-off: some option details may be limited in this mode (implementation-dependent).

> [!question] Predict  
> A server's `ss -ltn` shows a listening socket whose queue is full, and `nstat -az TcpExtListenOverflows` counts keep rising. Clients report timeouts, not refusals. Why timeouts?
>
> > [!check]- Answer & Why  
> > When the queue is full the kernel typically *drops* the incoming SYN (or the final ACK) silently instead of replying. Silence looks like a lost packet, so clients retry and finally time out. Refusals require a reply segment. The host is up and listening; it just cannot take more work.

---

### Contrasting Cases

Four cases, one non-example. In each the client sends a SYN to port 443.

|  | A: Open port | B: Closed port | C: Firewall drops SYN | D (non-example): UDP datagram |
| --- | --- | --- | --- | --- |
| What the client sends | SYN | SYN | SYN | the data itself, no setup |
| What comes back | SYN-ACK | `[R.]` segment (RST+ACK), ack $= x+1$, seq 0 | nothing | nothing required |
| Server-side state | SYN_RECEIVED then ESTABLISHED | none created | none (never arrived or ignored) | none |
| Client sees | connect succeeds | "Connection refused", fast (about 1 RTT) | "Connection timed out" after retries | no connection concept |
| Time cost before data | 1 RTT | 1 RTT, then failure | seconds to minutes | 0 |
| Layer to inspect | n/a | transport/application: nothing listens on that port | network/path: filter, route, or full queue | n/a |

**RST** means "reset": the sender says this connection does not exist or is not wanted. Here it is simply the polite refusal for a closed port; other uses come later.

**Retries in case C.** The client re-sends the SYN when its timer expires. On Linux a typical schedule is 1, 2, 4, 8, 16, 32 seconds, giving up after about 127 s by default (`tcp_syn_retries = 6`; implementation-specific).

**Failure localization with the handshake as a probe.** Use `curl -v --connect-timeout 5 https://203.0.113.10/` or `nc -vz 203.0.113.10 443`:

| Observation in capture | Interpretation | Next test |
| --- | --- | --- |
| No SYN leaves the host | local problem: no route, ARP unanswered, local firewall | check route lookup, neighbor table |
| SYN leaves, nothing returns, retries | path drop, remote firewall, server down, or listen queue full | traceroute, ICMP errors, `ss -ltn` on server |
| SYN leaves, `[R.]` returns | host reachable; nothing listens on that port | check service and port |
| SYN, SYN-ACK, ACK all seen | transport is fine; look higher (TLS, HTTP) | next phase |

**The non-example matters.** UDP's "connection" is just a four-tuple used on each datagram with no agreement and no state. Handshake properties (ISNs, state, 1-RTT cost) belong to TCP's reliability promise, not to every protocol.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Client ISN $x = 1000$, server ISN $y = 2000$. Write all three handshake segments with flags, seq, and ack, and say what each side's state is afterward.
>
> > [!check]- Answer & Why
> >
> > 1. Client to server: **SYN, seq 1000**.
> > 2. Server to client: **SYN+ACK, seq 2000, ack 1001**.
> > 3. Client to server: **ACK, ack 2001** (seq 1001).
> >
> > After segment 2 the client is ESTABLISHED; the server is ESTABLISHED only after segment 3 arrives. *Why:* each side needs evidence its own ISN was received.

> [!question] Discrimination  
> Capture A shows `Flags [S]` sent five times at 1, 2, 4, 8 s intervals with no reply. Capture B shows `Flags [S]` followed immediately by `Flags [R.], ack` (client's seq + 1). For each: is the *host* reachable, and which layer would you check first?
>
> > [!check]- Answer & Why  
> > **A:** reachability unknown; the silence means something dropped the SYN or the response (path filter, route, host down, full listen queue). Check the network/path first (traceroute, firewall, queue counters). **B:** the host is reachable and *replied*; nothing listens on that port. Check the service and port number. *Why:* only a reachable host can generate a reply segment.

> [!question] Novel transfer  
> An attacker floods a server with SYNs from forged addresses, and the server uses SYN cookies. (a) Why does the server need no per-SYN memory? (b) What does a legitimate client's final ACK let the server do? (c) Why does the attacker's forged traffic still fail to create connections?
>
> > [!check]- Answer & Why  
> > (a) The needed information is encoded in $y$ via a keyed hash of the four-tuple, so the server can *recompute* it later. (b) The ACK carries ack $= y+1$, so the server recomputes the hash, checks it, and creates the connection then. (c) The forged hosts never receive the SYN-ACK, so no valid ack $= y+1$ ever returns. The handshake's return-reachability test still works.

> [!question] Spiral link (latency, four delays)  
> A client on a satellite link has RTT = 600 ms. It performs a TCP handshake and then sends a one-segment HTTP request, which the server answers immediately with a one-segment reply. How long until the client receives the first response byte, ignoring transmission, processing, and queuing? How much of that is handshake overhead?
>
> > [!check]- Answer & Why  
> > Handshake: 600 ms (SYN out, SYN-ACK back). The client sends its request with the final ACK at $t = 600$ ms, and the reply returns one RTT later: **1200 ms** total. Handshake overhead = **600 ms**, half the total. *Why:* propagation delay dominates on long paths, so one RTT of setup is a fixed tax whatever the bandwidth. This is why later units (and later chapters) care about reusing connections.

---

### Retention Anchors

**Primitives**

- SYN announces an ISN; the ack confirms it as $\text{ISN}+1$ (the SYN occupies one number).
- Three segments: SYN ($x$), SYN+ACK ($y$, ack $x+1$), ACK (ack $y+1$).
- Handshake states: CLOSED, LISTEN, SYN_SENT, SYN_RECEIVED, ESTABLISHED.
- Cost before data: **one RTT**; the third segment may already carry data.

**Causal edges**

- Unreliable channel, so each ISN needs a confirm; the server's confirm and announce merge, giving three segments, not two or four.
- Third message, so stale duplicate SYNs cannot create phantom connections and the server's $y$ is confirmed.
- Unpredictable ISN (clock plus keyed hash), so off-path attackers cannot guess $y$ and old segments are not mistaken for new.
- Half-open entries cost memory, so SYN floods fill the queue; SYN cookies encode state in $y$ to avoid per-SYN memory.
- Outcomes: SYN-ACK means success; `[R.]` means refused (quick); silence means timeout (retries, then give up).

**Refuted misconceptions**

- *The handshake authenticates the peer.* It only shows the peer can receive at its address; identity comes later (secure phase).
- *ISNs start at zero.* They are chosen, clock-driven and hash-mixed, and wrap modulo $2^{32}$.

**Next:** ch08.it03 develops sequence and acknowledgment arithmetic for actual data transfer.
