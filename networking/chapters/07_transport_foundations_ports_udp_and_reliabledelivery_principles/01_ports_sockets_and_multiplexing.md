## Ports, sockets, and multiplexing

### Advance Organizer

**Where this fits.** Chapters 1 to 6 got a packet from one machine to another: a frame crosses a link, and IP routes it hop by hop until it reaches the destination host. This unit covers what happens at that last step, when the packet is already inside the right machine and must be handed to the right program.

**Quick refreshers (prerequisites):**

- **IPv4 header (ch05.it01):** The *protocol* field (6 = TCP, 17 = UDP) tells the receiving host which transport-layer handler gets the IP payload.
- **Processes and the kernel (ch00.it06):** A process lives in private memory and reaches kernel resources through *file descriptors*, which are small integer handles.
- **Identifiers (ch01.it05):** MAC addresses identify a NIC on a link, IP addresses identify a host on the internet, and *ports* identify a process. This unit zooms in on that last scope.

**The problem.** An IP address names a *host*, but a host runs many programs at once (a browser, an SSH server, a database). Something finer than an IP address must say which program a packet is for.

**Pre-trained terms:**

- **Socket:** an endpoint object held by the kernel, which your process reaches through a file descriptor. It is the "door" a conversation comes through.
- **Multiplexing:** many conversations share one network interface and one IP address by labeling each packet.
- **Demultiplexing:** the receiving kernel reads those labels and sorts packets back out to the right socket.

> [!question] Entry Prediction  
> A web server at `203.0.113.10` listens on port 443. At this moment three browser tabs, two from one laptop and one from a phone, are all talking to it. A packet arrives. The kernel must choose which socket (which file descriptor of the server process) receives its bytes. **Which fields in the packet could it use to decide? Predict before reading on.**

> [!check]- Answer & Why  
> It can use the IP *protocol* field (TCP or UDP), the *source IP*, the *source port*, the *destination IP*, and the *destination port*. The destination port alone is not enough, because all three tabs target port 443. The kernel needs the source address and source port as well to tell the conversations apart. The rest of the unit builds on that point.

### Intuition to Formalism (Concreteness Fading)

**Concrete: the apartment building.** The street address (the IP address) gets a letter to the building, and the apartment number (the port) gets it to the right door. Many residents share one street address.

The analogy breaks in one place. A real door is a physical object, but a port is only a *number written in the packet* that the kernel looks up in a table.

**Representational: one server, four arriving packets.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 320" width="100%" role="img" font-family="monospace">  
<title>(svg_diagram) Four arriving packets sorted by the kernel into sockets using protocol, source address and port, and destination address and port</title>  
<rect width="760" height="320" fill="`#ffffff`" />  
<text x="10" y="18" font-size="12" font-weight="bold" fill="`#111111`">Arriving packets (to host 203.0.113.10)</text>  
<text x="375" y="18" font-size="12" font-weight="bold" fill="`#111111`" text-anchor="middle">Kernel</text>  
<text x="520" y="18" font-size="12" font-weight="bold" fill="`#111111`">Sockets held by the server process</text>  
<rect x="10" y="30" width="250" height="50" rx="4" fill="`#e8f0fe`" stroke="`#4a6fa5`" />  
<text x="20" y="52" font-size="12" fill="`#111111`">TCP 198.51.100.7:50000</text>  
<text x="20" y="70" font-size="12" fill="`#111111`">→ 203.0.113.10:443</text>  
<rect x="10" y="100" width="250" height="50" rx="4" fill="`#e8f0fe`" stroke="`#4a6fa5`" />  
<text x="20" y="122" font-size="12" fill="`#111111`">TCP 198.51.100.7:50001</text>  
<text x="20" y="140" font-size="12" fill="`#111111`">→ 203.0.113.10:443</text>  
<rect x="10" y="170" width="250" height="50" rx="4" fill="`#e8f0fe`" stroke="`#4a6fa5`" />  
<text x="20" y="192" font-size="12" fill="`#111111`">TCP 192.0.2.44:50000</text>  
<text x="20" y="210" font-size="12" fill="`#111111`">→ 203.0.113.10:443</text>  
<rect x="10" y="240" width="250" height="50" rx="4" fill="`#e8f0fe`" stroke="`#4a6fa5`" />  
<text x="20" y="262" font-size="12" fill="`#111111`">TCP 198.51.100.7:50002</text>  
<text x="20" y="280" font-size="12" fill="`#111111`">→ 203.0.113.10:8443</text>  
<rect x="300" y="30" width="150" height="260" rx="4" fill="`#fff4d6`" stroke="`#b58900`" />  
<text x="375" y="95" font-size="12" font-weight="bold" fill="`#111111`" text-anchor="middle">Demultiplex</text>  
<text x="375" y="120" font-size="11" fill="`#111111`" text-anchor="middle">match the packet's</text>  
<text x="375" y="140" font-size="11" fill="`#111111`" text-anchor="middle">protocol</text>  
<text x="375" y="156" font-size="11" fill="`#111111`" text-anchor="middle">src IP, src port</text>  
<text x="375" y="172" font-size="11" fill="`#111111`" text-anchor="middle">dst IP, dst port</text>  
<text x="375" y="198" font-size="11" fill="`#111111`" text-anchor="middle">against each socket's</text>  
<text x="375" y="214" font-size="11" fill="`#111111`" text-anchor="middle">recorded addresses;</text>  
<text x="375" y="230" font-size="11" fill="`#111111`" text-anchor="middle">most specific wins</text>  
<line x1="260" y1="55" x2="298" y2="55" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="260" y1="125" x2="298" y2="125" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="260" y1="195" x2="298" y2="195" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="260" y1="265" x2="298" y2="265" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="450" y1="55" x2="518" y2="55" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="450" y1="125" x2="518" y2="125" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="450" y1="195" x2="518" y2="195" stroke="`#333333`" marker-end="url(#arr)" />  
<line x1="450" y1="265" x2="518" y2="265" stroke="`#c62828`" stroke-dasharray="4 3" marker-end="url(#arr)" />  
<rect x="520" y="30" width="230" height="50" rx="4" fill="`#e6f4ea`" stroke="`#2e7d32`" />  
<text x="530" y="52" font-size="11" fill="`#111111`">fd 4 (connected socket)</text>  
<text x="530" y="70" font-size="11" fill="`#111111`">remote 198.51.100.7:50000</text>  
<rect x="520" y="100" width="230" height="50" rx="4" fill="`#e6f4ea`" stroke="`#2e7d32`" />  
<text x="530" y="122" font-size="11" fill="`#111111`">fd 5 (connected socket)</text>  
<text x="530" y="140" font-size="11" fill="`#111111`">remote 198.51.100.7:50001</text>  
<rect x="520" y="170" width="230" height="50" rx="4" fill="`#e6f4ea`" stroke="`#2e7d32`" />  
<text x="530" y="192" font-size="11" fill="`#111111`">fd 6 (connected socket)</text>  
<text x="530" y="210" font-size="11" fill="`#111111`">remote 192.0.2.44:50000</text>  
<rect x="520" y="240" width="230" height="50" rx="4" fill="`#fdecea`" stroke="`#c62828`" stroke-dasharray="5 3" />  
<text x="530" y="262" font-size="11" fill="`#111111`">no socket matches</text>  
<text x="530" y="280" font-size="11" fill="`#111111`">local port 8443 is unused</text>  
</svg>

All three connected sockets have local port 443. They differ only in the *remote* address and port.

**Abstract: the invariant rule.**

> A packet is delivered to the socket whose recorded **(protocol, local IP, local port, remote IP, remote port)** matches the packet's **(protocol, destination IP, destination port, source IP, source port)** most specifically. A *listening* socket records only the local side and treats the remote side as "anything".

Note the perspective flip. A packet's *destination* port is the receiver's *local* port, and its *source* port is the receiver's *remote* port.

### First-Principles Mechanism & Misconceptions

**A port is a 16-bit unsigned number.** That gives $2^{16} = 65{,}536$ values, 0 to 65535. The two port fields sit at the very start of the transport header and are stored in network byte order (big-endian).

**Worked example: reading ports from a hex dump.** The first four bytes of a transport header are `c3 50 01 bb`.

1. Bytes 0–1 hold the **source port**: `c3 50`. Big-endian means the first byte is the high byte, so the value is $0xC350 = 12 \cdot 4096 + 3 \cdot 256 + 5 \cdot 16 + 0 = 50000$.
2. Bytes 2–3 hold the **destination port**: `01 bb`, so $0x01BB = 1 \cdot 256 + 11 \cdot 16 + 11 = 443$.
3. Destination 443 means this packet is going *to* a web server. Source 50000 is the sender's side of the conversation.

**Well-known vs ephemeral ports**

| Range | Name | Typical use |
| --- | --- | --- |
| 0–1023 | **Well-known** | Services everyone must find without asking: 22 (SSH), 53 (DNS), 80 (HTTP), 443 (HTTPS). Traditionally only privileged processes may claim these. |
| 1024–49151 | Registered | Applications and databases (conventions, not laws). |
| 49152–65535 | Dynamic (IANA suggestion) | Short-lived client-side ports. |

An **ephemeral port** is a temporary source port that the client's operating system picks, not the application. Real systems use their own range (Linux commonly defaults to 32768–60999). Check yours with `cat /proc/sys/net/ipv4/ip_local_port_range`.

**Why clients need ephemeral ports.** For two tabs on one laptop talking to `203.0.113.10:443`, the protocol, both IP addresses, and the destination port are *identical*. The source port is the only free field, so the OS must give each conversation a different one (50000, 50001, ...). Replies then come back with that number as their *destination* port, and the client's kernel can sort them. Many operating systems pick these numbers unpredictably so outsiders cannot guess them easily. That detail varies by OS.

**See it yourself** (illustrative output; your columns may differ, and you can ignore the Q columns):

```
$ ss -tln
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port
LISTEN  0       4096           0.0.0.0:443         0.0.0.0:*

$ ss -tn
State  Recv-Q  Send-Q   Local Address:Port    Peer Address:Port
ESTAB  0       0        203.0.113.10:443      198.51.100.7:50000
ESTAB  0       0        203.0.113.10:443      198.51.100.7:50001
ESTAB  0       0        203.0.113.10:443        192.0.2.44:50000
```

`0.0.0.0` is the unspecified address, meaning "any local IP". A brand-new client first reaches the *listening* socket (`ss -tln`). The kernel then makes a **new socket for that conversation** and gives the process a new file descriptor (the `accept` system call is how the process collects it). How that conversation gets set up is a later unit.

**Refuting two misconceptions (Predict → Refute → Repair)**

> [!question] Misconception 1: "A port is a physical thing on the machine."  
> **Predict:** How many ports does a laptop have? Does a laptop with one Ethernet jack have 1 port or 65,536?

> [!check]- Answer & Why  
> **Refute:** The jack is a *physical interface* that the link layer uses. A transport port is just a 16-bit number inside a packet header. The two share a name by historical accident.  
> **Repair:** Every protocol on every host has the same 65,536 possible numbers, and none of them correspond to hardware. A number becomes "open" only when a process asks the kernel to create a socket for it. The kernel records that in a table.

> [!question] Misconception 2: "A server needs a separate local port for each connected client."  
> **Predict:** 1,000 clients are connected to one HTTPS server. How many *distinct local ports* does the server use for those connections?

> [!check]- Answer & Why  
> **Refute:** One, which is 443, as in the `ss -tn` output above. Every connected socket has local port 443.  
> **Repair:** The sockets are told apart by their *remote* address and port. The match key has five fields, so the server needs only one fixed port.  
> **Boundary condition:** Ports do run out, but on the *client* side. One client IP can open only as many conversations to a single `server:port` as it has ephemeral ports (about $60999 - 32768 + 1 = 28{,}232$ with the Linux default range above).

### Contrasting Cases

| Case | Packet(s) | What differs | Delivered to | Why |
| --- | --- | --- | --- | --- |
| **A. Same port, different clients** | `198.51.100.7:50000 → :443` vs `192.0.2.44:50000 → :443` | Source IP only (source ports are equal) | Two different sockets | Source address is part of the key |
| **B. Same host, different services** | `→ 203.0.113.10:22` vs `→ 203.0.113.10:443` | Destination port | SSH server vs web server | Destination port picks the listener |
| **C. Same number, different protocol** | TCP `→ :53` vs UDP `→ :53` | IP protocol field (6 vs 17) | Two unrelated sockets | Protocol is part of the key |
| **Non-example** | Two programs both try to listen on TCP `203.0.113.10:443` | Nothing differs | The second attempt **fails** ("Address already in use") | Two listeners with an identical key would make demultiplexing ambiguous |

Operating systems offer special options that deliberately relax the non-example's rule. Ignore them here.

**Diagnostic signature (symptom: "wrong thing arrives").** If the service you reach on port 443 is not the one you expected, ask which socket owns that key on the host. `ss -tlnp` shows the owning process. This is the *hypothesis → discriminating test* pattern from the earlier troubleshooting units.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> List the five fields the kernel uses to pick a socket. For each, say which header it comes from.

> [!check]- Answer & Why  
> Protocol (IP header's protocol field), source IP and destination IP (IP header), and source port and destination port (transport header). The kernel needs the IP header to know *which transport handler* gets the payload, and then the ports to know *which socket* of that handler.

> [!question] 2. Discrimination  
> A host has a listening socket on TCP `:443` and one connected socket with remote `192.0.2.44:50000`. Where does each packet go? (a) TCP `192.0.2.44:50000 → :443`. (b) TCP `192.0.2.44:50001 → :443`. (c) TCP `192.0.2.44:50000 → :444`.

> [!check]- Answer & Why  
> (a) The connected socket, which is the exact match on all five fields. (b) The listening socket, because no connected socket has remote port 50001, so it is a new conversation from the same client. (c) No socket, because nothing on this host owns local port 444.

> [!question] 3. Novel transfer  
> `curl https://203.0.113.10:8443` fails *instantly* with "Connection refused", while `:443` works. A different server shows "timed out" after 30 seconds. What does each symptom suggest about *how far the packets got*?

> [!check]- Answer & Why  
> An instant refusal means the packet reached the host and its kernel actively answered, because no socket matches port 8443. So the link, IP routing, and the host's network stack all worked, and the fault is at the port/service level (nothing listening there, or a different port is intended). A timeout is weaker evidence, since nothing came back. A router, firewall, or the host may have dropped the packet, or the replies were lost. You would need more tests, such as a capture or a traceroute, to say where. [Inference] Silent drops by a filter are a common cause.

> [!question] 4. Spiral link (ch03.it02)  
> An Ethernet frame carries a destination MAC and an EtherType. Which job in the frame is most similar to the job of the destination port? And as the packet crosses two routers, which of these labels change: MAC addresses, IP addresses, ports?

> [!check]- Answer & Why  
> The EtherType is the closest match. It is a label that tells the receiver which *handler* gets the next layer's contents, just as the port tells the kernel which socket gets the payload. Three nested demultiplexing steps happen in order: the EtherType picks IPv4 vs IPv6 vs ARP, the IP protocol field picks TCP vs UDP, and the port plus addresses pick the socket. Per hop, only the **MAC addresses** (rewritten by each router) change. IP addresses and ports stay the same end to end, so the server sees the client's original ephemeral port.

### Retention Anchors

- **Port** = a 16-bit number ($0$ to $65535$) in the transport header, not a physical thing. It labels a conversation endpoint *within* one host.
- **Socket** = a kernel-held endpoint reached through a file descriptor, recorded in a table with its addresses and ports.
- **Demultiplexing key** = (protocol, local IP, local port, remote IP, remote port) matched against the packet's (protocol, dst IP, dst port, src IP, src port). The most specific match wins, and a listening socket records only its local side.
- **One server port, many clients:** the listener stays on port 443, and each conversation gets its own socket that also has local port 443. The remote side makes the key unique.
- **Well-known ports** (0–1023) are fixed so clients can find services. **Ephemeral ports** are temporary source ports the client OS picks so each conversation has a unique key.
- **Refuted:** "a port is hardware" and "one local port per client".
- **Causal edge:** a fixed destination (IP + port) means the source port is the only free field, so clients need ephemeral ports and run out of them first.
