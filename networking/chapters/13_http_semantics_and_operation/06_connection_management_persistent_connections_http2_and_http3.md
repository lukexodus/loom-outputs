## Connection management: persistent connections, HTTP/2, and HTTP/3

### Advance Organizer

**Where this fits.** So far in this chapter you have studied what an HTTP message *says*: methods, status codes, headers, caching. This unit covers the pipe those messages travel through: how many connections a client opens, how long they live, and how many requests share each one.

**The problem.** A secure connection costs several round trips before any useful byte moves. A connection that serves one request at a time also leaves most of its time idle, waiting.

**Quick refreshers (one sentence each):**

- *Caching (ch13.it05):* A cache hit or a `304` avoids re-sending a body, but whenever the network *is* needed, a connection must exist first.
- *Head-of-line blocking (ch08.it09):* TCP delivers bytes strictly in order, so one missing piece stalls everything queued behind it.
- *Versions, resumption, 0-RTT (ch12.it09):* TLS 1.3 adds one round trip after the TCP handshake, and resumption can trim that further at the cost of replay risk.

**Three new ideas:**

1. A **persistent connection** is one connection reused for many requests, so the setup cost is paid once.
2. **HTTP/2** adds **multiplexing**: many requests share one connection at the same time. It uses **binary framing**, and it still suffers **TCP-level head-of-line blocking**.
3. **HTTP/3** runs over **QUIC**, a transport built on UDP with its own streams, reliability, and TLS 1.3 inside.

> [!question] Entry Prediction  
> A browser must download 10 tiny files (a few hundred bytes each) over HTTPS from a server with a 50 ms round-trip time (RTT).  
> **Assumptions:** the name is already resolved. TLS 1.3 is used. A request plus its response takes exactly 1 RTT. Ignore transmission time and server processing time. Unless stated otherwise, each request starts only after the previous response finishes.
>
> Commit to numbers for: **(a)** every request opens a brand-new connection; **(b)** the first request opens a connection and the other nine reuse it; **(c)** all ten requests are sent together on that one connection and answered in the same round trip.
>
> > [!check]- Answer & Why  
> > **(a)** Each fresh connection costs 1 RTT (TCP handshake) + 1 RTT (TLS 1.3) + 1 RTT (request/response) = 3 RTT. Ten of them: 30 RTT = **1500 ms**.  
> > **(b)** Pay the 2 RTT of setup once, then 10 sequential request/response round trips: 12 RTT = **600 ms**.  
> > **(c)** 2 RTT of setup + 1 RTT for all ten together = 3 RTT = **150 ms**. This works only if the ten requests are independent and the connection can carry them at once.  
> > Going from (a) to (b) removes *repeated handshakes*. Going from (b) to (c) removes *waiting in line*. Those are the two halves of this unit.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one page, five habits

Here is the same ten-file page fetched five ways, at RTT = 50 ms.

| Habit | Round trips | Time |
| --- | --- | --- |
| New TCP+TLS connection per request, one at a time | 10 × 3 = 30 | 1500 ms |
| One persistent connection, one request at a time | 2 + 10 = 12 | 600 ms |
| One connection, all ten at once (HTTP/2) | 2 + 1 = 3 | 150 ms |
| New QUIC connection, all ten at once (HTTP/3) | 1 + 1 = 2 | 100 ms |
| Already-open connection, all ten at once | 0 + 1 = 1 | 50 ms |

> [!example] Worked Example 1: where each round trip comes from
>
> 1. **TCP handshake, 1 RTT.** The client sends SYN and the server answers SYN-ACK. Only when that arrives can the client start sending data, so one full round trip has passed.
> 2. **TLS 1.3 handshake, 1 RTT.** The client's hello carries its key share. The server's reply carries its key share, certificate, and Finished message. When the client has that, both sides hold keys, so another round trip has passed.
> 3. **Request and response, 1 RTT.** The request goes out, the server answers, and the first response bytes arrive one round trip later.
> 4. **Why reuse is cheap.** On a warm connection, steps 1 and 2 already happened. The request leaves immediately, so only step 3 remains.
> 5. **Why we can ignore the rest.** Each file is a few hundred bytes. Transmission time (size ÷ rate) is microseconds, while propagation delay does not shrink with better software. Round trips dominate here.

#### Representational: one formula

Let $H$ be the number of handshake round trips before the first request can be sent. Let $R$ be the number of request-response rounds the client must wait through *in sequence*.

$$
T \approx (H + R) \times \text{RTT}
$$

| Starting situation | $H$ |
| --- | --- |
| TCP + TLS 1.2, cold | 3 |
| TCP + TLS 1.3, cold | 2 |
| QUIC, cold | 1 |
| QUIC resumed with 0-RTT (replay-safe requests only) | 0 |
| Already-open connection | 0 |

For $N$ independent requests, one at a time $R = N$. With multiplexing $R = 1$.

**Abstract invariant.** Reuse drives $H$ toward 0. Multiplexing drives $R$ toward 1. QUIC lowers $H$ on cold starts. None of them changes the RTT itself, which is set by distance ÷ signal speed.

> [!example] Worked Example 2: reading one HTTP/2 frame  
> HTTP/1.1 messages are text with CRLF delimiters. HTTP/2 uses **binary framing**: every message is cut into **frames**, each with a fixed 9-byte header followed by a variable-length payload. This is the "fixed header, then payload" pattern you already know. Take these 14 bytes:
>
> `00 00 05 00 01 00 00 00 03 68 65 6c 6c 6f`
>
| Offset | Width | Field | Value |
| --- | --- | --- | --- |
| 0–2 | 3 bytes | Payload length | `00 00 05` = 5 |
| 3 | 1 byte | Type | `00` = DATA |
| 4 | 1 byte | Flags | `01` = END_STREAM (last frame of this stream) |
| 5–8 | 4 bytes | 1 reserved bit + 31-bit **stream identifier** | `00 00 00 03` = stream 3 |
| 9–13 | 5 bytes | Payload | `68 65 6c 6c 6f` = ASCII "hello" |
>
> Multi-byte numbers are big-endian (network byte order). The **stream identifier** labels which request/response pair a frame belongs to, so frames from different streams can be interleaved on one connection, like this on the wire:
>
> 1. HEADERS on stream 1
> 2. HEADERS on stream 3
> 3. DATA on stream 3 (END_STREAM)
> 4. DATA on stream 1 (END_STREAM)
>
> Stream 3 finished before stream 1, which is impossible in HTTP/1.1, where responses on one connection must come back in request order. The default maximum payload is $2^{14} = 16{,}384$ bytes, so large bodies are split into many frames that interleave fairly.

> [!question] Faded Example 1: cold start with an older TLS  
> Same ten-file page, RTT = 80 ms, but the server uses **TLS 1.2** (a full handshake takes 2 RTT after TCP). Compute the time to receive all ten files with (a) a new connection per sequential request, (b) one HTTP/2 connection with all ten requests sent together, (c) the same HTTP/2 connection already open.
>
> > [!check]- Answer & Why  
> > TLS 1.2 gives $H = 1 + 2 = 3$.  
> > (a) Each request: $(3+1) = 4$ RTT, so $10 \times 4 \times 80 = 3200$ ms.  
> > (b) $(3 + 1) \times 80 = 320$ ms.  
> > (c) $H = 0$, so $1 \times 80 = 80$ ms.  
> > The formula is unchanged. Only $H$ moved, which is why TLS 1.3's saved round trip matters most on cold connections.

> [!question] Faded Example 2: decode a frame  
> Decode `00 00 02 00 00 00 00 00 05 4f 4b`. Give length, type, flags, stream, payload text, and whether the stream is finished.
>
> > [!check]- Answer & Why  
> > Header (9 bytes): length `00 00 02` = 2, type `00` = DATA, flags `00` = none, stream `00 00 00 05` = 5. Payload `4f 4b` = "OK" (2 bytes, matching the length). END_STREAM (`0x01`) is **not** set, so the sender will send more frames on stream 5. Checking the flags byte, not just the payload, is how a receiver knows the message boundary.

### First-Principles Mechanism & Misconceptions

#### Why persistence needs framing, and its limits

A connection can be reused only if the receiver can tell where one response ends and the next begins. If the server marked the end of a body by *closing the connection*, nothing could follow it. This is why `Content-Length` and chunked encoding matter. They are the length-prefix framing you learned earlier. HTTP/1.1 connections are persistent by default, and older HTTP/1.0 behavior was close-after-each-response.

Reuse has boundaries:

- **Idle timeouts.** A server holds memory and a socket for every open connection, so it closes idle ones after a timeout.
- **Closed-under-you races.** The client may send on a connection the server just closed and get a reset. If the request was `GET` (idempotent) it can safely retry on a new connection. If it was `POST`, the client cannot know whether the server acted, so it should not retry blindly.
- **Order.** On one HTTP/1.1 connection, responses return in request order. A slow first response blocks the rest, which is *HTTP-level* head-of-line blocking. Browsers worked around it by opening several parallel connections per server (commonly about six), which multiplies handshake cost.

#### Two layers of "in order"

HTTP/2 fixes the HTTP-level problem with streams and frames. But all frames still travel in **one TCP byte stream**, and TCP knows nothing about streams. If one segment is lost, TCP holds back every later byte, including bytes belonging to other streams that arrived intact, until the retransmission fills the gap.

```mermaid
flowchart LR
  subgraph H2["HTTP/2 stack"]
    A1["HTTP semantics: methods, status, headers"] --> A2["HTTP/2 frames + streams"]
    A2 --> A3["TLS records"]
    A3 --> A4["TCP: one ordered byte stream"]
    A4 --> A5["IP"]
  end
  subgraph H3["HTTP/3 stack"]
    B1["HTTP semantics: methods, status, headers"] --> B2["HTTP/3 frames"]
    B2 --> B3["QUIC: streams + reliability + congestion control + TLS 1.3"]
    B3 --> B4["UDP datagrams"]
    B4 --> B5["IP"]
  end
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 255" role="img" aria-labelledby="loss-title" font-family="sans-serif" font-size="13">  
<title id="loss-title">One lost packet: TCP holds everything behind it, QUIC holds only its own stream (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor">On the wire, arrival order (letters = streams A, B, C)</text>  
<rect x="20" y="26" width="60" height="32" fill="none" stroke="currentColor" /><text x="42" y="47" fill="currentColor">A1</text>  
<rect x="90" y="26" width="60" height="32" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 3" /><text x="110" y="47" fill="`#c0392b`">B1 lost</text>  
<rect x="160" y="26" width="60" height="32" fill="none" stroke="currentColor" /><text x="182" y="47" fill="currentColor">C1</text>  
<rect x="230" y="26" width="60" height="32" fill="none" stroke="currentColor" /><text x="252" y="47" fill="currentColor">A2</text>  
<rect x="300" y="26" width="60" height="32" fill="none" stroke="currentColor" /><text x="322" y="47" fill="currentColor">B2</text>  
<rect x="370" y="26" width="60" height="32" fill="none" stroke="currentColor" /><text x="392" y="47" fill="currentColor">C2</text>

<text x="20" y="98" fill="currentColor">TCP + HTTP/2: what the application can read</text>  
<rect x="20" y="106" width="60" height="32" fill="none" stroke="currentColor" /><text x="34" y="127" fill="currentColor">A1 ok</text>  
<rect x="90" y="106" width="60" height="32" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 3" /><text x="104" y="127" fill="`#c0392b`">gap</text>  
<rect x="160" y="106" width="60" height="32" fill="none" stroke="currentColor" stroke-dasharray="2 3" /><text x="170" y="127" fill="currentColor">C1 held</text>  
<rect x="230" y="106" width="60" height="32" fill="none" stroke="currentColor" stroke-dasharray="2 3" /><text x="240" y="127" fill="currentColor">A2 held</text>  
<rect x="300" y="106" width="60" height="32" fill="none" stroke="currentColor" stroke-dasharray="2 3" /><text x="310" y="127" fill="currentColor">B2 held</text>  
<rect x="370" y="106" width="60" height="32" fill="none" stroke="currentColor" stroke-dasharray="2 3" /><text x="380" y="127" fill="currentColor">C2 held</text>

<text x="20" y="178" fill="currentColor">QUIC + HTTP/3: what the application can read</text>  
<rect x="20" y="186" width="60" height="32" fill="none" stroke="currentColor" /><text x="34" y="207" fill="currentColor">A1 ok</text>  
<rect x="90" y="186" width="60" height="32" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 3" /><text x="104" y="207" fill="`#c0392b`">B waits</text>  
<rect x="160" y="186" width="60" height="32" fill="none" stroke="currentColor" /><text x="174" y="207" fill="currentColor">C1 ok</text>  
<rect x="230" y="186" width="60" height="32" fill="none" stroke="currentColor" /><text x="244" y="207" fill="currentColor">A2 ok</text>  
<rect x="300" y="186" width="60" height="32" fill="none" stroke="currentColor" stroke-dasharray="2 3" /><text x="310" y="207" fill="currentColor">B2 held</text>  
<rect x="370" y="186" width="60" height="32" fill="none" stroke="currentColor" /><text x="384" y="207" fill="currentColor">C2 ok</text>

<text x="20" y="243" fill="currentColor">Simplification: each packet carries data from one stream. B2 waits behind B1 because order holds within a stream.</text>  
</svg>

Under loss, HTTP/2 also puts all its traffic under **one** congestion window. When TCP reacts to the loss with multiplicative decrease (the AIMD rule from ch08.it07), the whole connection slows, not one-sixth of it.

#### QUIC: reliability and encryption move above UDP

Recall that UDP (ch07.it02) offers only ports, a length, and a checksum. **QUIC** is a transport protocol that runs *on top of* UDP and supplies the rest itself:

- **Streams.** Each stream has its own ordering, so a loss stalls only the streams whose data was in the lost packet.
- **Reliability.** QUIC has its own acknowledgments and retransmission.
- **Congestion control.** QUIC runs an AIMD-style sender (specified in a NewReno-like form; CUBIC and BBR are common), because UDP provides none.
- **TLS 1.3 built in.** The transport and security handshakes are merged into one, so a cold start is $H = 1$. Almost everything else in the packet is encrypted too.

**Why build on UDP?** Routers, NATs, and firewalls already pass TCP and UDP. A brand-new IP protocol number would be dropped widely. QUIC is also usually implemented as a library inside the application, not in the operating system, so it can be updated without waiting for kernel upgrades.

**HTTP/3** is HTTP's semantics mapped onto QUIC streams. A client usually learns that a server offers it from an `Alt-Svc` response header, then tries it on later connections. If UDP is blocked, the client falls back to TCP. TLS's ALPN field labels the choice: `h2` for HTTP/2 and `h3` for HTTP/3. Early data (0-RTT) carries the same replay risk as before, so it is reserved for safe requests like `GET`.

> [!question] Misconception 1: Predict → Refute → Repair  
> A site replaces six parallel HTTP/1.1 connections with one HTTP/2 connection. Users on a phone with about 2% packet loss. **Predict:** does every request get faster, because "HTTP/2 is faster"? Commit, then check.
>
> > [!check]- Answer & Why  
> > **Refute.** No, not necessarily. HTTP/2 removed *HTTP-level* waiting and repeated handshakes, but it still sits on one TCP byte stream. A loss stalls every stream behind the gap, and the congestion window shrinks for the entire connection. With six connections, a loss disturbed roughly one-sixth of the traffic. On lossy paths the HTTP/2 advantage can shrink or even reverse, depending on the loss pattern [Inference: the exact outcome varies by network].  
> > **Repair.** HTTP/2 helps when the bottleneck is waiting in line or repeated setup. It does not help when the bottleneck is an in-order transport recovering from loss. That gap is what motivated moving streams into the transport (QUIC).

> [!question] Misconception 2: Predict → Refute → Repair  
> A colleague says: "HTTP/3 is just HTTP/2 with the same frames, carried over TCP with some tweaks." A capture shows UDP datagrams to port 443 and no TCP SYN. **Predict:** what is wrong with the colleague's claim?
>
> > [!check]- Answer & Why  
> > **Refute.** HTTP/3 does not use TCP at all. QUIC provides the streams, so HTTP/3 does not run its own stream multiplexing the way HTTP/2 frames do. Its framing and header compression also differ from HTTP/2's.  
> > **Repair.** HTTP/2 and HTTP/3 share *semantics* (methods, status codes, headers, caching, `304` still means "not modified"). They do not share transport or frame format. Layering is the point: the same HTTP meaning rides different transport machinery.

### Contrasting Cases

|  | HTTP/1.1, six persistent connections | HTTP/2 over TCP + TLS | HTTP/3 over QUIC | **Non-example:** HTTP/1.1, one persistent connection, one request at a time |
| --- | --- | --- | --- | --- |
| Transport | 6 × TCP + TLS | 1 × TCP + TLS (`h2`) | 1 × QUIC over UDP (`h3`) | 1 × TCP + TLS |
| Cold-start $H$ (TLS 1.3) | 2 (six handshakes, in parallel) | 2 | 1 | 2 |
| Requests in flight per connection | 1 | many (streams) | many (streams) | 1 |
| Message format | text, CRLF | binary frames, stream IDs | binary frames on QUIC streams | text, CRLF |
| One lost packet | stalls that one connection | stalls **all** streams | stalls only affected streams | stalls the connection |
| Verdict | multiplexing by brute force, with 6× setup cost | removes HTTP-level blocking, keeps TCP-level | removes both, at the price of a UDP path | **Reuse without multiplexing:** pays setup once but still waits in line |

The non-example matters because *reuse* and *multiplexing* are different ideas. Reuse changes $H$. Multiplexing changes $R$. The combinations "HTTP/3 over TCP" and "HTTP/2 over UDP" are not defined protocols.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why a persistent connection requires a way to find the end of each response, and name two ways HTTP provides it. Then explain what a client should do if it sends a `POST` on a reused connection and gets a reset before any response.
>
> > [!check]- Answer & Why  
> > If the end of a body were signaled by closing the connection, the connection could not carry another response. So the receiver needs explicit framing: a `Content-Length` (length prefix) or chunked encoding (each chunk length-prefixed, ending with a zero-length chunk). After a reset on a reused connection, the client cannot tell whether the server had processed the `POST`. A `POST` is not idempotent, so a blind retry might duplicate the action. The client should report the failure, or retry only if the application can tolerate duplicates. A `GET` could be retried safely.

> [!question] 2. Discrimination  
> Which protocol (HTTP/1.1, HTTP/2, or HTTP/3) is each observation consistent with, and what happens to *other* streams if one packet is lost?  
> (a) TCP + TLS, with ALPN `h2` in the ClientHello. (b) UDP to port 443, no TCP handshake. (c) Decrypted bytes begin `GET /a HTTP/1.1\r\n`.
>
> > [!check]- Answer & Why  
> > (a) HTTP/2: many streams share one TCP byte stream, so a lost segment stalls all of them. (b) HTTP/3 over QUIC: only streams with data in the lost packet wait. (c) HTTP/1.1: text request line, one response at a time per connection, so a loss stalls that connection only. The discriminators are the *transport* (TCP vs UDP), the ALPN token, and the *format* (binary frames vs text).

> [!question] 3. Novel transfer  
> RTT = 120 ms, TLS 1.3, four independent small `GET` requests. Compute the time for all four: (a) HTTP/2 on a cold connection; (b) HTTP/3 on a cold connection; (c) HTTP/3 with a resumed 0-RTT connection. Then, if one packet carrying one stream's data is lost and repair costs about 1 extra RTT, which streams are delayed in (a) and in (b)?
>
> > [!check]- Answer & Why  
> > (a) $H = 2$, $R = 1$: $3 \times 120 = 360$ ms. (b) $H = 1$, $R = 1$: $2 \times 120 = 240$ ms. (c) $H = 0$ because the requests ride in the first flight, $R = 1$: **120 ms**. This is acceptable only because they are `GET`s, which are safe to replay. With the loss, in (a) **all four** streams are delayed by about 120 ms, because TCP holds every later byte. In (b) only the stream whose data was in the lost packet is delayed, and the others complete on time.

> [!question] 4. Spiral link (UDP and congestion control)  
> UDP has no congestion control, yet QUIC senders do not blast data at full speed. Why not, and what does a QUIC sender do when it detects loss?
>
> > [!check]- Answer & Why  
> > UDP is a minimal datagram service (ports, length, checksum). It leaves ordering, retransmission, and congestion control to whoever builds on it. QUIC implements those itself, including an AIMD-style controller that grows its window gradually and cuts it multiplicatively on loss, as TCP does (ch08.it07). Without this, QUIC traffic could contribute to congestion collapse, so it must share the network fairly with TCP flows. One consequence: since HTTP/3 uses one QUIC connection, a loss still shrinks the window for all its streams. QUIC removes the *in-order stall*, not the congestion response.

### Retention Anchors

- **Primitives:** persistent connection; round trip as the unit of delay; $T \approx (H + R)\times\text{RTT}$; stream; binary frame (9-byte header: 3-byte length, 1-byte type, 1-byte flags, 4-byte stream ID); QUIC = streams + reliability + congestion control + TLS 1.3 over UDP.
- **Causal edges:** Reuse → $H$ falls toward 0. Multiplexing → $R$ falls to 1 for independent requests. Framing → a connection can carry many messages. One TCP byte stream → in-order delivery → one loss stalls all HTTP/2 streams. UDP's minimalism → QUIC must supply reliability and congestion control itself. Merged handshake → $H = 1$ cold, 0 with 0-RTT (safe requests only).
- **Refuted misconceptions:** "HTTP/2 speeds up every request on a lossy link": no, TCP-level blocking remains. "HTTP/3 is HTTP/2 over TCP": no, it is HTTP semantics over QUIC over UDP, with a different framing and stream layer.
