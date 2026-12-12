## Chapter 9 Synthesis: The Host Stack: Following Bytes Through Memory

*This sheet uses only the six unit anchors above. The numbers in the practice problems are illustrative. Counter and tool names differ between operating systems, so check them on your own system before relying on them.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  subgraph APP["Unit 1: Sockets API contract"]
    A1["send / write: talks only to own kernel"]
    A2["recv / read: empty recv = peer finished"]
    A3["Errors: refused, timed out, reset"]
  end

  subgraph BUF["Unit 2: Socket buffers"]
    SB["Send buffer: unsent + sent-but-unacked"]
    RB["Receive buffer: arrived, not yet read"]
    WIN["Advertised window = free receive space"]
  end

  subgraph TX["Unit 3: Transmit path"]
    PB["Packet buffer: headroom + payload"]
    SEG["Segmentation: payload up to MSS"]
    QD["Queueing discipline: order and drop"]
    TXR["TX ring of descriptors"]
  end

  subgraph RX["Unit 4: Receive path"]
    RXR["RX ring: pre-posted buffers"]
    IRQ["Interrupt, then polling in batches"]
    BKL["Backlog"]
    DEM["Demux: MAC, EtherType, IP protocol, socket lookup"]
  end

  subgraph OFF["Unit 5: Offloads and captures"]
    TSO["TSO/GSO: big buffer split later"]
    GRO["GRO: frames merged into big buffer"]
    TAP["Capture tap: bytes at the tap, not on the wire"]
  end

  subgraph DIAG["Unit 6: Diagnosis"]
    CNT["Each stage has its own counter"]
  end

  A1 -->|"one copy across boundary"| SB
  SB --> PB
  PB --> SEG
  SEG --> QD
  QD --> TXR
  TXR -->|"NIC reads RAM by DMA"| WIRE(("Wire"))

  WIRE --> RXR
  RXR -->|"NIC writes RAM by DMA"| IRQ
  IRQ --> BKL
  BKL --> DEM
  DEM -->|"socket found"| RB
  RB -->|"copy to user memory"| A2

  A2 -->|"read frees space"| RB
  RB --> WIN
  WIN -.->|"window 0: sender stops"| SB
  SB -->|"full: block or EAGAIN"| A1
  WIRE -.->|"ACK frees send buffer"| SB

  SEG -.-> TSO
  TSO -.->|"partial checksum"| TAP
  RXR -.-> GRO
  GRO -.-> TAP

  RXR -->|"ring full: silent drop"| CNT
  BKL -->|"backlog full: drop"| CNT
  DEM -->|"no socket: drop, but reply sent"| CNT
  RB -->|"buffer full: TCP slows, UDP drops"| CNT
  CNT -->|"which counter moved"| A3
```

**How to read the map:** the transmit side moves from top to bottom and the receive side from the wire back up to `read`. The dotted loop through the window is the feedback path that connects a slow `read` to a blocked `write`. Unit 6 works backward from a symptom at the application to the one stage whose counter moved.

### Side-by-Side Discrimination Table

| Confusable pair | Concept A | Concept B | Tell them apart / what goes wrong if you mix them up |
| --- | --- | --- | --- |
| What a successful call tells you | `send` returns: the kernel accepted the bytes | Peer received or read them | Only an application-level acknowledgment proves the peer has the data. Treating return as delivery produces silent data loss in your design. |
| Which buffer empties when | Send buffer: freed by **ACK** | Receive buffer: freed by **`read`** | Freed send space means the peer's kernel got the bytes. Freed receive space means your program consumed them. Free receive space is also the advertised window. |
| Message vs. stream | TCP preserves order and integrity | TCP preserves message boundaries (it does not) | One `recv` is not one message. You need framing and a leftover-bytes variable. |
| Empty `recv` vs. no data yet | Empty `recv`: the peer finished sending | Blocking or `EAGAIN`: nothing available *right now* | A clean close never loses earlier data. "Not ready, try again" on a non-blocking socket is not a failure. |
| In-place header vs. per-layer copy | Headroom plus a moved start marker: payload stays put | Copying the packet at each layer | The one real copy is at the user/kernel boundary at `send()`. |
| Who moves the bytes | CPU writes headers and descriptors | NIC moves bytes by DMA | The CPU does not copy each byte onto the wire. |
| Interrupts vs. polling | One interrupt per packet is fine at low rates | Batched polling is needed at high rates | Interrupt cost × packet rate eats the CPU. Polling trades latency for throughput. |
| The four vanishing points | Ring full, backlog full, socket buffer full | No socket | Only "no socket" sends something back, so a refused connection and a silent timeout point at different places. |
| Full buffer behavior | TCP: smaller window, the sender slows | UDP: datagrams dropped | The same slow reader looks like low throughput on TCP and like missing data on UDP. |
| Capture view vs. wire | Capture shows bytes at the tap | The wire carries what leaves the NIC | Transmit taps precede TSO and the checksum finish, and receive taps follow GRO. Oversized packets and "bad" checksums can be artifacts. |
| `tcpdump` saw it vs. app got it | The tap is a copy before stages 3–6 | The application can read the data | Seen by `tcpdump` clears only stages 1–2. Firewall discards, backlog, and socket-buffer drops can still follow. |
| Counter value vs. counter rate | A cumulative counter's value | The change between two samples | A big number may be old news. Only the counter that is *moving* matters. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The sleepy reader.** A server reads from a TCP connection with a loop that does `recv`, then a slow 50 ms database write. A client on a fast link calls `send` in a loop and eventually its calls start blocking. A capture on the server shows the advertised window shrinking to 0. (a) Write the causal chain from the server's `recv` loop to the client's blocked `send`. (b) Which counter would confirm the slow-reader diagnosis, and which would you expect to stay flat? (c) What would differ if this were UDP?

> [!check]- Answer & Why  
> **(a)** Slow `read` → receive buffer fills → advertised window (free receive space) reaches 0 → the sender stops transmitting → ACKs stop freeing the client's send buffer → the send buffer fills → `send` blocks (or returns `EAGAIN` if non-blocking). Nothing in this chain is a network fault. It is flow control working as designed.  
> **(b)** `Recv-Q` on the server socket should be large and staying large. Ring drops and retransmissions should stay flat, since the host is draining its ring fine and nothing is lost. Compare two samples of each counter rather than reading one value.  
> **(c)** UDP has no window to push back. Once the socket buffer is full, new datagrams are dropped at that stage instead of slowing the sender, and the sender's `send` keeps succeeding.

> [!question]  
> **Problem 2: "It was sent, so it arrived."** A client calls `send` three times with three small JSON messages. The server calls `recv(4096)` once and gets all of message 1 plus the first half of message 2. The client's code logs "delivered" after each `send` returned. (a) What two beliefs are wrong? (b) What would you add on each side? (c) Later the server's `recv` returns an empty result. What does that tell you?

> [!check]- Answer & Why  
> **(a)** First, a successful `send` only means the kernel accepted the bytes into the send buffer, not that the peer read them. Second, one `recv` does not equal one message. TCP promises order and integrity of the byte stream, never boundaries or timing.  
> **(b)** Server: add framing (for example a length prefix) and a leftover-bytes variable so a partial message 2 waits for the rest. Client: use `sendall` or loop on the returned count, and add an application-level acknowledgment if you need proof of receipt.  
> **(c)** The peer finished sending and no more data will arrive. Data before it is never lost on a clean close, so the server should first process any leftover bytes and then stop.

> [!question]  
> **Problem 3: The scary capture.** On a *sending* host, `tcpdump` shows a single outgoing TCP packet carrying about 64,000 bytes with a checksum flagged as incorrect. The remote side is acknowledging the data normally. A teammate says the NIC is corrupting packets. (a) Explain what you are probably seeing. (b) With a standard Ethernet MTU of 1500 and default 20-byte IP and TCP headers, what is the MSS, and roughly how many segments would that 64,000-byte buffer become? (c) How would you confirm your explanation?

> [!check]- Answer & Why  
> **(a)** The transmit tap sits *before* the NIC, so the host sees the big pre-segmentation buffer (TSO/GSO) with a partial checksum that the NIC will finish later. "Bad checksum" here describes the capture point, not corruption. The peer acknowledging the data supports this.  
> **(b)** MSS = 1500 − 20 − 20 = 1460 bytes. 64,000 ÷ 1460 ≈ 43.8, so about 44 segments. These numbers are illustrative, and real sizes depend on the actual MTU and any header options.  
> **(c)** Capture at a second point past the NIC, or run `ethtool -k` to check which offloads are on, then `ethtool -K` to turn them off and recapture. The oversized packets and the checksum flags should disappear.

> [!question]  
> **Problem 4: Refused or timed out?** Two clients try to connect to the same server. Client A gets "connection refused" immediately. Client B gets "timed out" after a long wait. The server's `tcpdump` shows client B's connection attempts arriving. A listener is running on the expected port. (a) Which receive-path stage explains client A's error, and why does the error come back at all? (b) Client B's attempts are seen by `tcpdump` but go unanswered. Which stages are cleared and which remain? (c) What do you check first, and why not the application?

> [!check]- Answer & Why  
> **(a)** Client A is probably hitting the "no socket" outcome of socket lookup (for example the wrong port). That is the only one of the four vanishing points that sends something back, which is why A gets a fast, explicit refusal.  
> **(b)** Being seen by `tcpdump` clears stages 1–2 (the wire and the NIC/ring). Stages 3–5 remain: backlog, the firewall hook, and socket lookup and delivery.  
> **(c)** Check firewall rule counters first. A "timed out" with a listener present suggests a silent discard, and firewall discards appear only in rule counters, not in the application's own view. Compare two samples to see whether the matching rule's count is moving. Also remember that `tcpdump` is a copy made before these later stages, so "seen" does not mean "readable by the application."

### Novel Transfer Challenge

> [!question]  
> **The vanishing sensor readings.** A small collector program listens on a UDP socket and receives readings from a few dozen sensors. Each reading carries a sequence number, and the operators notice gaps: numbers that were sent but never recorded. The collector does heavy processing after each `read`. `tcpdump` on the collector host shows *every* sequence number arriving. The sensors' `send` calls all return success, and no "port unreachable"-style replies appear anywhere. A colleague says "the network is dropping packets, since the sensors' sends all succeeded." (a) Is the colleague's diagnosis supported? (b) Where are the readings most likely vanishing, and why is it not any of the other three vanishing points? (c) How would you prove it, and what would you expect to see for a TCP version of the same program? (d) What is the design-level fix?

> [!check]- Answer & Why  
> **(a)** No. A successful `send` only means the sensor's own kernel accepted the data, and it says nothing about arrival. "Packet loss always happens in the network" is an error trap: the ring, the firewall hook, and the socket buffer can all drop packets *inside* the host.  
> **(b)** The most likely stage is the socket buffer. The collector reads slowly, so the receive buffer fills, and a full buffer drops UDP datagrams instead of slowing the sender. The other points fit less well. "No socket" would have sent something back, and the listener clearly exists. Ring-full and backlog-full drops would also be worth ruling out, but `tcpdump` seeing every packet clears only stages 1–2, and the tap is a copy made *before* the later stages, so it cannot show a drop at the socket buffer.  
> **(c)** Compare two samples of the relevant counters over time: the socket's queued-bytes value (`Recv-Q`-style) should be high, and the socket-buffer-full drop counter should be moving, *if that stage counts at all* (the exact counter name and tool vary by system, so verify on yours). Ring counters should be flat. Do not read `tcpdump`'s "dropped by kernel" line as application loss. For TCP, the same slow reader would produce window 0 and a slowed sender, so no data would go missing. You would see low throughput instead.  
> **(d)** Make the reader faster than the arrival rate, for example by separating the `read` loop from the heavy processing with an in-program queue. Then, if readings still matter individually, add application-level sequence checking and acknowledgment or retransmission. UDP gives no delivery or flow-control guarantees, so these have to live in the application.
