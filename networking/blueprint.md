# Course Blueprint: Networking

- **Expertise Level:** `novice`
- **Learning Goal:** Narrate the end-to-end packet flow from memory and diagnose failures at each layer, from physical framing to TLS and HTTP semantics.
- **Assumed Prerequisites:** Basic arithmetic with whole numbers, including small exponents, Can open a terminal, run a command, and read its text output, Can read short code snippets at an audit level
- **Detected Pre-Training Gaps:** Binary and hexadecimal notation, bits vs bytes, powers of two, Bitwise operations and masking (AND, OR, XOR, shifts), Multi-byte integers and byte order (endianness), Memory as addressed bytes: buffers, offsets, and fixed header layouts, Text as bytes, character encodings, and message framing, Processes, the kernel boundary, system calls, and file descriptors, Units and delay arithmetic: bit/s vs byte/s, size/rate, rearranging a single equation, State machines as a tool for describing protocol behavior, Abstraction: interfaces, contracts, and leaky abstractions, Modular arithmetic and one-way operations (needed later for cryptography)

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Networking | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Bits, bytes, and number bases"]
    ch00_it02["ch00.it02: Bitwise operations and masks"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Multi-byte integers and byte order"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Memory as addressed bytes: buffers, offsets, and header layouts"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Text as bytes and the framing problem"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Processes, the kernel boundary, and system calls"]
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Units, rates, and delay arithmetic"]
    ch00_it01 --> ch00_it07
    ch00_it08["ch00.it08: State machines: describing behavior over time"]
    ch00_it09["ch00.it09: Abstraction, interfaces, and contracts"]
    ch00_it06 --> ch00_it09
    ch00_it10["ch00.it10: Clock arithmetic and one-way operations"]
    ch00_it01 --> ch00_it10
    ch00_it02 --> ch00_it10
    ch01_it01["ch01.it01: Networks, nodes, links, and protocols"]
    ch00_it08 --> ch01_it01
    ch00_it09 --> ch01_it01
    ch01_it02["ch01.it02: Packets and store-and-forward switching"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Latency, bandwidth, and the four delays"]
    ch01_it02 --> ch01_it03
    ch00_it07 --> ch01_it03
    ch01_it04["ch01.it04: Layering and encapsulation"]
    ch01_it02 --> ch01_it04
    ch00_it09 --> ch01_it04
    ch01_it05["ch01.it05: Names, addresses, ports, and routes: what identifies what"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: The whole journey at low resolution (the skeleton narrative)"]
    ch01_it03 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch00_it06 --> ch01_it06
    ch01_it07["ch01.it07: Observing packets: capture points, filters, and reading hex"]
    ch01_it04 --> ch01_it07
    ch00_it04 --> ch01_it07
    ch01_it08["ch01.it08: A layered diagnosis method"]
    ch01_it06 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: From bits to signals"]
    ch00_it01 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: Channel limits and media"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Duplex, autonegotiation, and link state"]
    ch02_it02 --> ch02_it03
    ch00_it08 --> ch02_it03
    ch02_it04["ch02.it04: Diagnosing the physical layer"]
    ch02_it03 --> ch02_it04
    ch01_it07 --> ch02_it04
    ch01_it08 --> ch02_it04
    ch03_it01["ch03.it01: Framing: turning a bit stream into frames"]
    ch02_it01 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: Ethernet frame anatomy and MAC addresses"]
    ch03_it01 --> ch03_it02
    ch00_it03 --> ch03_it02
    ch00_it04 --> ch03_it02
    ch03_it03["ch03.it03: Detecting corrupted frames: parity, checksums, and CRC"]
    ch03_it02 --> ch03_it03
    ch00_it02 --> ch03_it03
    ch03_it04["ch03.it04: Collision and broadcast domains: from hubs to switches"]
    ch03_it01 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch03_it05["ch03.it05: How a switch learns and forwards"]
    ch03_it02 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: VLANs and trunks"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Loops, broadcast storms, and spanning tree"]
    ch03_it05 --> ch03_it07
    ch03_it08["ch03.it08: Wi-Fi as a shared, lossy link"]
    ch02_it02 --> ch03_it08
    ch03_it02 --> ch03_it08
    ch03_it04 --> ch03_it08
    ch03_it09["ch03.it09: Diagnosing the link layer"]
    ch03_it05 --> ch03_it09
    ch03_it06 --> ch03_it09
    ch03_it07 --> ch03_it09
    ch03_it08 --> ch03_it09
    ch01_it08 --> ch03_it09
    ch04_it01["ch04.it01: IPv4 addresses as 32-bit numbers"]
    ch00_it01 --> ch04_it01
    ch00_it03 --> ch04_it01
    ch01_it05 --> ch04_it01
    ch04_it02["ch04.it02: Prefixes, subnet masks, and CIDR"]
    ch04_it01 --> ch04_it02
    ch00_it02 --> ch04_it02
    ch04_it03["ch04.it03: Subnet arithmetic: same-subnet tests, sizing, and aggregation"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Special-purpose and private address space"]
    ch04_it02 --> ch04_it04
    ch05_it01["ch05.it01: IPv4 header anatomy"]
    ch04_it01 --> ch05_it01
    ch03_it02 --> ch05_it01
    ch00_it04 --> ch05_it01
    ch05_it02["ch05.it02: TTL, header checksum, and per-hop mutation"]
    ch05_it01 --> ch05_it02
    ch00_it02 --> ch05_it02
    ch05_it03["ch05.it03: MTU, fragmentation, and path MTU discovery"]
    ch05_it01 --> ch05_it03
    ch03_it01 --> ch05_it03
    ch05_it04["ch05.it04: Where does the host send it? On-link, gateway, and longest-prefix match"]
    ch04_it03 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: ARP: resolving the next hop's MAC address"]
    ch05_it04 --> ch05_it05
    ch03_it05 --> ch05_it05
    ch05_it06["ch05.it06: What a router does to one packet"]
    ch05_it02 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: ICMP: errors, echo, ping, and traceroute"]
    ch05_it06 --> ch05_it07
    ch05_it02 --> ch05_it07
    ch05_it03 --> ch05_it07
    ch05_it08["ch05.it08: Diagnosing IPv4 forwarding failures"]
    ch05_it03 --> ch05_it08
    ch05_it05 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch01_it08 --> ch05_it08
    ch03_it09 --> ch05_it08
    ch06_it01["ch06.it01: Routing: how forwarding tables get filled"]
    ch05_it06 --> ch06_it01
    ch04_it03 --> ch06_it01
    ch06_it02["ch06.it02: Between organizations: autonomous systems and BGP"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: IPv6 addresses and header"]
    ch05_it01 --> ch06_it03
    ch00_it01 --> ch06_it03
    ch06_it04["ch06.it04: IPv6 neighbor discovery, autoconfiguration, and dual stack"]
    ch06_it03 --> ch06_it04
    ch05_it05 --> ch06_it04
    ch06_it05["ch06.it05: Diagnosing routing and IPv6 failures"]
    ch06_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch05_it08 --> ch06_it05
    ch07_it01["ch07.it01: Ports, sockets, and multiplexing"]
    ch05_it01 --> ch07_it01
    ch00_it06 --> ch07_it01
    ch01_it05 --> ch07_it01
    ch07_it02["ch07.it02: UDP: minimal datagram transport"]
    ch07_it01 --> ch07_it02
    ch05_it02 --> ch07_it02
    ch07_it03["ch07.it03: Reliability from first principles: loss, duplicates, and timers"]
    ch07_it02 --> ch07_it03
    ch00_it08 --> ch07_it03
    ch03_it03 --> ch07_it03
    ch07_it04["ch07.it04: Pipelining: sliding windows, Go-Back-N, and selective repeat"]
    ch07_it03 --> ch07_it04
    ch01_it03 --> ch07_it04
    ch08_it01["ch08.it01: TCP's service and segment header"]
    ch07_it04 --> ch08_it01
    ch07_it02 --> ch08_it01
    ch00_it03 --> ch08_it01
    ch08_it02["ch08.it02: Connection setup: the three-way handshake"]
    ch08_it01 --> ch08_it02
    ch00_it08 --> ch08_it02
    ch08_it03["ch08.it03: Data transfer: sequence and acknowledgment arithmetic"]
    ch08_it02 --> ch08_it03
    ch00_it07 --> ch08_it03
    ch08_it04["ch08.it04: Closing connections: FIN, RST, and TIME_WAIT"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Flow control: the receive window"]
    ch08_it03 --> ch08_it05
    ch07_it04 --> ch08_it05
    ch08_it06["ch08.it06: Loss recovery: RTT estimation, RTO, fast retransmit, and SACK"]
    ch08_it03 --> ch08_it06
    ch07_it03 --> ch08_it06
    ch08_it07["ch08.it07: Congestion control: slow start and AIMD"]
    ch08_it06 --> ch08_it07
    ch05_it06 --> ch08_it07
    ch08_it08["ch08.it08: Modern congestion control, queues, and bufferbloat"]
    ch08_it07 --> ch08_it08
    ch08_it09["ch08.it09: Performance pitfalls: Nagle, delayed ACK, and head-of-line blocking"]
    ch08_it03 --> ch08_it09
    ch08_it07 --> ch08_it09
    ch08_it10["ch08.it10: Diagnosing the transport layer"]
    ch08_it04 --> ch08_it10
    ch08_it05 --> ch08_it10
    ch08_it06 --> ch08_it10
    ch08_it08 --> ch08_it10
    ch08_it09 --> ch08_it10
    ch05_it08 --> ch08_it10
    ch09_it01["ch09.it01: The sockets API as the application's contract"]
    ch08_it02 --> ch09_it01
    ch08_it04 --> ch09_it01
    ch00_it06 --> ch09_it01
    ch07_it02 --> ch09_it01
    ch09_it02["ch09.it02: Socket buffers: where data waits in memory"]
    ch09_it01 --> ch09_it02
    ch08_it05 --> ch09_it02
    ch09_it03["ch09.it03: Packet buffers and the transmit path"]
    ch09_it02 --> ch09_it03
    ch05_it04 --> ch09_it03
    ch05_it05 --> ch09_it03
    ch09_it04["ch09.it04: The receive path: DMA, interrupts, and demultiplexing"]
    ch09_it03 --> ch09_it04
    ch07_it01 --> ch09_it04
    ch09_it05["ch09.it05: Offloads and why captures can mislead"]
    ch09_it04 --> ch09_it05
    ch05_it02 --> ch09_it05
    ch05_it03 --> ch09_it05
    ch09_it06["ch09.it06: Diagnosing the host stack"]
    ch09_it05 --> ch09_it06
    ch08_it10 --> ch09_it06
    ch10_it01["ch10.it01: DHCP: how a host gets its configuration"]
    ch07_it02 --> ch10_it01
    ch05_it04 --> ch10_it01
    ch04_it04 --> ch10_it01
    ch10_it02["ch10.it02: The DNS hierarchy and recursive resolution"]
    ch10_it01 --> ch10_it02
    ch07_it02 --> ch10_it02
    ch01_it05 --> ch10_it02
    ch10_it03["ch10.it03: DNS records and messages on the wire"]
    ch10_it02 --> ch10_it03
    ch00_it05 --> ch10_it03
    ch00_it03 --> ch10_it03
    ch10_it04["ch10.it04: Diagnosing name resolution"]
    ch10_it03 --> ch10_it04
    ch09_it01 --> ch10_it04
    ch01_it08 --> ch10_it04
    ch11_it01["ch11.it01: NAT and port translation"]
    ch07_it01 --> ch11_it01
    ch04_it04 --> ch11_it01
    ch05_it06 --> ch11_it01
    ch11_it02["ch11.it02: Stateful firewalls and connection tracking"]
    ch11_it01 --> ch11_it02
    ch08_it04 --> ch11_it02
    ch11_it03["ch11.it03: Diagnosing middlebox failures"]
    ch11_it02 --> ch11_it03
    ch08_it10 --> ch11_it03
    ch09_it06 --> ch11_it03
    ch12_it01["ch12.it01: Threat model: confidentiality, integrity, authenticity"]
    ch01_it06 --> ch12_it01
    ch12_it02["ch12.it02: Symmetric encryption and authenticated encryption"]
    ch12_it01 --> ch12_it02
    ch00_it02 --> ch12_it02
    ch00_it10 --> ch12_it02
    ch12_it03["ch12.it03: Hashes, MACs, and key derivation"]
    ch12_it02 --> ch12_it03
    ch00_it10 --> ch12_it03
    ch12_it04["ch12.it04: Key exchange and forward secrecy"]
    ch12_it03 --> ch12_it04
    ch00_it10 --> ch12_it04
    ch12_it05["ch12.it05: Digital signatures and public-key identity"]
    ch12_it03 --> ch12_it05
    ch12_it04 --> ch12_it05
    ch12_it06["ch12.it06: Certificates, chains of trust, and revocation"]
    ch12_it05 --> ch12_it06
    ch10_it03 --> ch12_it06
    ch12_it07["ch12.it07: The TLS 1.3 handshake, step by step"]
    ch12_it04 --> ch12_it07
    ch12_it06 --> ch12_it07
    ch08_it02 --> ch12_it07
    ch12_it08["ch12.it08: The TLS record layer on the wire"]
    ch12_it07 --> ch12_it08
    ch08_it01 --> ch12_it08
    ch00_it05 --> ch12_it08
    ch12_it09["ch12.it09: Versions, resumption, and 0-RTT"]
    ch12_it07 --> ch12_it09
    ch12_it08 --> ch12_it09
    ch12_it10["ch12.it10: Diagnosing TLS failures"]
    ch12_it08 --> ch12_it10
    ch12_it09 --> ch12_it10
    ch10_it04 --> ch12_it10
    ch08_it10 --> ch12_it10
    ch13_it01["ch13.it01: HTTP messages: request/response anatomy and framing"]
    ch00_it05 --> ch13_it01
    ch09_it01 --> ch13_it01
    ch12_it08 --> ch13_it01
    ch13_it02["ch13.it02: Methods and semantics: safe, idempotent, cacheable"]
    ch13_it01 --> ch13_it02
    ch13_it03["ch13.it03: Status codes and what they promise"]
    ch13_it02 --> ch13_it03
    ch13_it04["ch13.it04: Context headers: Host, content negotiation, and cookies"]
    ch13_it03 --> ch13_it04
    ch10_it02 --> ch13_it04
    ch12_it07 --> ch13_it04
    ch13_it05["ch13.it05: Caching and conditional requests"]
    ch13_it04 --> ch13_it05
    ch13_it06["ch13.it06: Connection management: persistent connections, HTTP/2, and HTTP/3"]
    ch13_it05 --> ch13_it06
    ch08_it09 --> ch13_it06
    ch12_it09 --> ch13_it06
    ch13_it07["ch13.it07: Intermediaries: proxies, CDNs, and load balancers"]
    ch13_it06 --> ch13_it07
    ch11_it01 --> ch13_it07
    ch13_it08["ch13.it08: Diagnosing HTTP-level failures"]
    ch13_it03 --> ch13_it08
    ch13_it07 --> ch13_it08
    ch12_it10 --> ch13_it08
    ch14_it01["ch14.it01: Narrating the full packet flow from a blank page"]
    ch02_it04 --> ch14_it01
    ch03_it09 --> ch14_it01
    ch05_it08 --> ch14_it01
    ch06_it05 --> ch14_it01
    ch08_it10 --> ch14_it01
    ch09_it06 --> ch14_it01
    ch10_it04 --> ch14_it01
    ch11_it03 --> ch14_it01
    ch12_it10 --> ch14_it01
    ch13_it08 --> ch14_it01
    ch14_it02["ch14.it02: Latency and throughput accounting end to end"]
    ch14_it01 --> ch14_it02
    ch13_it06 --> ch14_it02
    ch08_it07 --> ch14_it02
    ch14_it03["ch14.it03: Differential diagnosis across layers"]
    ch14_it01 --> ch14_it03
    ch01_it08 --> ch14_it03
    ch14_it04["ch14.it04: Teach-back: the layered runbook"]
    ch14_it02 --> ch14_it04
    ch14_it03 --> ch14_it04
```

## Chapter 0: Foundations: Bytes, Memory, and the Machine Boundary *(Pre-Training)*

Build the representation, memory, and machine-boundary vocabulary that every later layer assumes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Bits, bytes, and number bases | `mixed` | Bit and byte (8 bits), Binary and hexadecimal place value, Powers of two (2^8, 2^16, 2^32) | Basic arithmetic with whole numbers, including small exponents | Hex is a different kind of data rather than another notation for the same bits; Bytes and bits are interchangeable when quoting link speeds |
| `ch00.it02` | Bitwise operations and masks | `procedural` | AND, OR, XOR, NOT on bit patterns, Shifts and masks to extract or set a bit field, XOR as reversible toggling (a XOR k XOR k = a) | ch00.it01, Can read short code snippets at an audit level | XOR behaves like OR (forgetting 1 XOR 1 = 0); A mask selects a numeric range rather than specific bit positions |
| `ch00.it03` | Multi-byte integers and byte order | `mixed` | Multi-byte integer layout in memory, Big-endian vs little-endian, Network byte order and host/network conversion | ch00.it01, ch00.it02 | Endianness reverses the bits inside each byte rather than the order of the bytes; Machines with different byte orders can exchange raw integers without agreeing on a wire order |
| `ch00.it04` | Memory as addressed bytes: buffers, offsets, and header layouts | `conceptual` | Address and offset into a byte buffer, Fixed header as named fields at fixed offsets and widths, Variable-length payload following a header | ch00.it03, Can read short code snippets at an audit level | A packet is a structured object on the wire rather than bytes interpreted under an agreed layout; Fields always fall on whole-byte boundaries |
| `ch00.it05` | Text as bytes and the framing problem | `mixed` | ASCII and UTF-8 as byte sequences, Framing by delimiter (LF vs CRLF), length prefix, or fixed size, Escaping when data can contain the delimiter | ch00.it04 | One send on the sender always arrives as one receive on the receiver; A string is characters rather than bytes under an agreed encoding |
| `ch00.it06` | Processes, the kernel boundary, and system calls | `conceptual` | Process address space (private memory), User mode vs kernel mode and the system-call boundary, File descriptors as integer handles to kernel resources | ch00.it04 | An application writes bytes straight to the network card; A file descriptor is the file itself rather than a small integer handle |
| `ch00.it07` | Units, rates, and delay arithmetic | `procedural` | bit/s vs byte/s and SI prefixes, Delay = size / rate and time = distance / speed (rearranging one equation), Percentages and ratios as rates (loss, utilization) | Basic arithmetic with whole numbers, including small exponents, ch00.it01 | Mbps and MB/s are the same unit; A faster link makes the signal itself travel faster instead of putting bits on the wire faster |
| `ch00.it08` | State machines: describing behavior over time | `conceptual` | States, events, and transitions, Transition tables and diagrams, Timeouts as events | Can read short code snippets at an audit level | Behavior is just a fixed sequence of messages rather than a response that depends on the current state; Only the expected events ever occur (ignoring loss, duplication, and timeouts) |
| `ch00.it09` | Abstraction, interfaces, and contracts | `conceptual` | Interface vs implementation, Contract: what is promised and what is not, Leaky abstractions | ch00.it06 | An abstraction guarantees everything its name suggests ('reliable' means instant and never failing); Hiding details means those details cannot affect behavior |
| `ch00.it10` | Clock arithmetic and one-way operations | `mixed` | Modular arithmetic (remainder and wraparound), Modular exponentiation: easy forward, infeasible to reverse at scale, Reversible mixing (XOR with a key) vs one-way functions | ch00.it01, ch00.it02, Basic arithmetic with whole numbers, including small exponents | Modular arithmetic is ordinary arithmetic with one extra step at the end rather than wrapping consistently at every step; One-way means the algorithm is secret rather than infeasible to invert even when it is public |

## Chapter 1: The Big Picture: Packets, Layers, and Diagnosis

Frame the Internet as independently forwarded packets in nested layers and set up the skeleton narrative and diagnosis method reused in every chapter.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Networks, nodes, links, and protocols | `conceptual` | Nodes, links, and paths, Protocol as agreed syntax, semantics, and timing, Client, server, and peer as roles | ch00.it08, ch00.it09 | The Internet is one big network rather than many independently run networks; 'Client' and 'server' are kinds of machine rather than roles in one conversation |
| `ch01.it02` | Packets and store-and-forward switching | `conceptual` | Packet = header + payload, Store-and-forward at each hop, Packet vs circuit switching (shared capacity) | ch01.it01, ch00.it05 | All packets of a message follow the same path and arrive in order; The network reserves capacity for each conversation |
| `ch01.it03` | Latency, bandwidth, and the four delays | `procedural` | Transmission, propagation, processing, and queuing delay, Bandwidth vs latency vs throughput, Bandwidth-delay product (bits in flight) | ch01.it02, ch00.it07 | More bandwidth always means lower latency; Router processing is usually the dominant delay |
| `ch01.it04` | Layering and encapsulation | `conceptual` | Layer service interface vs peer protocol, Encapsulation and decapsulation (header stacking), TCP/IP model vs the OSI reference model | ch01.it02, ch00.it09 | A layer talks directly to the same layer on the far machine rather than through the layers below it; OSI's seven layers are seven separate software modules in real stacks |
| `ch01.it05` | Names, addresses, ports, and routes: what identifies what | `conceptual` | Identifier scopes: MAC (link), IP (internet), port (process), hostname (human), Name vs address vs route (what, where, how), Who maps between identifiers (DNS, ARP, the OS) | ch01.it04 | An IP address permanently identifies a machine rather than an interface at a point in the topology; A MAC address is used end to end across the Internet |
| `ch01.it06` | The whole journey at low resolution (the skeleton narrative) | `mixed` | End-to-end vs hop-by-hop responsibilities, What changes per router hop (link header, TTL) vs what stays (IP addresses, ports), Ordered phases of a web fetch (resolve, connect, secure, request, respond, close) | ch01.it03, ch01.it04, ch01.it05, ch00.it06 | The client and server are joined by a single direct link; Routers rewrite source and destination IP addresses at every hop |
| `ch01.it07` | Observing packets: capture points, filters, and reading hex | `procedural` | Capture point determines what you can see, Capture filter vs display filter, Mapping decoded layers to byte ranges in a hex dump | ch01.it04, ch00.it04, Can open a terminal, run a command, and read its text output | A capture shows exactly what is on the wire regardless of where it was taken; Seeing a packet in a capture means the application received it |
| `ch01.it08` | A layered diagnosis method | `procedural` | Symptom signatures: nothing arrives, wrong thing arrives, right thing arrives late, Bottom-up, top-down, and divide-and-conquer isolation, Hypothesis, discriminating test, and negative evidence | ch01.it06, ch01.it07 | Always start at the physical layer (or always at the application) whatever the evidence says; One successful ping proves the network is fine |

## Chapter 2: Physical Layer: Bits on a Medium

Understand how bits become signals on a medium and what physically goes wrong.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | From bits to signals | `conceptual` | Signal as a physical quantity varying over time, Encoding bits as symbols and recovering them by sampling, Clock recovery and line coding | ch00.it01, ch00.it07 | The receiver just knows where each bit starts and ends; A higher voltage means a higher bit rate |
| `ch02.it02` | Channel limits and media | `mixed` | Attenuation, noise, and signal-to-noise ratio, Bandwidth in Hz vs bit rate and the capacity ceiling, Media trade-offs: twisted pair, fiber, radio | ch02.it01 | Bandwidth in Hz and bandwidth in bit/s are the same thing; Signals travel far faster in fiber than in copper (propagation speeds are similar; attenuation and achievable rate differ) |
| `ch02.it03` | Duplex, autonegotiation, and link state | `conceptual` | Half vs full duplex, Autonegotiation of speed and duplex, Link up, down, and flapping as states | ch02.it02, ch00.it08 | Full duplex means a single flow runs at twice the speed; A lit link light means the link is healthy |
| `ch02.it04` | Diagnosing the physical layer | `procedural` | Interface counters (errors, drops, CRC) and what they imply, Isolation by swapping cable, port, and transceiver, Loopback tests and link indicators | ch02.it03, ch01.it07, ch01.it08 | Dropped packets on an interface always mean congestion; Replacing several parts at once is the fastest way to find a fault |

## Chapter 3: Link Layer: Frames, MAC Addresses, and Switches

See how bits are grouped into frames, addressed by MAC, switched on a LAN, and what fails there.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Framing: turning a bit stream into frames | `conceptual` | Frame delimiting (preamble, start delimiter, inter-frame gap), Size limits: 64-byte minimum frame and 1500-byte MTU, Frame (one link) vs packet (network scope) | ch02.it01, ch00.it05 | A frame travels unchanged from source host to destination host; MTU is the maximum size of the whole frame rather than its payload |
| `ch03.it02` | Ethernet frame anatomy and MAC addresses | `mixed` | Header fields: destination MAC, source MAC, EtherType, MAC structure (48 bits, vendor prefix, unicast/multicast/broadcast bits), EtherType demultiplexing (IPv4, IPv6, ARP, VLAN tag) | ch03.it01, ch00.it03, ch00.it04 | MAC addresses are routable across the Internet; MAC addresses can never change or be spoofed |
| `ch03.it03` | Detecting corrupted frames: parity, checksums, and CRC | `procedural` | Error detection vs error correction, Frame check sequence and silent discard on mismatch, CRC as an XOR-based polynomial remainder | ch03.it02, ch00.it02 | A matching CRC proves the data was not altered by an attacker; Ethernet retransmits frames that fail the check |
| `ch03.it04` | Collision and broadcast domains: from hubs to switches | `conceptual` | CSMA/CD and collisions on shared media, Collision domain vs broadcast domain, Hub (repeater) vs switch (bridge) | ch03.it01, ch02.it03 | Modern switched Ethernet still has collisions on every link; A switch stops broadcasts |
| `ch03.it05` | How a switch learns and forwards | `procedural` | Source-address learning into a MAC table, Forward, filter, or flood decision, Entry aging and unknown-unicast flooding | ch03.it02, ch03.it04 | Switches forward by IP address; A switch knows the topology in advance rather than learning it from source addresses |
| `ch03.it06` | VLANs and trunks | `conceptual` | VLAN as a separate broadcast domain on shared hardware, 802.1Q tag (4 bytes) and its effect on frame size, Access vs trunk ports | ch03.it05 | VLANs encrypt or secure traffic by themselves; Hosts in different VLANs on one switch can talk without a layer-3 device |
| `ch03.it07` | Loops, broadcast storms, and spanning tree | `conceptual` | Why layer-2 loops multiply frames (no TTL in Ethernet), Broadcast storm and MAC-table flapping, Spanning tree: elect a root, block redundant ports | ch03.it05 | Extra switch-to-switch cables always add resilience and capacity automatically; Frames caught in a loop eventually expire like IP packets |
| `ch03.it08` | Wi-Fi as a shared, lossy link | `conceptual` | CSMA/CA with per-frame acknowledgments and retries, Association, SSIDs, and roaming (access point as bridge), Signal quality (RSSI, SNR) and rate adaptation | ch02.it02, ch03.it02, ch03.it04 | Full signal bars mean a fast, reliable connection; Wi-Fi behaves like a full-duplex switched Ethernet link |
| `ch03.it09` | Diagnosing the link layer | `procedural` | MAC-table and VLAN evidence from switch and host views, Loop and storm signatures, Capturing with link-layer headers to see who talked to whom | ch03.it05, ch03.it06, ch03.it07, ch03.it08, ch01.it08 | If the IP settings look right, the link layer must be fine; A slow LAN is always a bandwidth shortage |

## Chapter 4: IPv4 Addressing and Subnetting

Treat IPv4 addresses as 32-bit numbers split by prefixes, and compute subnets by hand.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | IPv4 addresses as 32-bit numbers | `conceptual` | 32-bit address written as four octets, Network part vs host part, Hierarchy lets routers store prefixes, not hosts | ch00.it01, ch00.it03, ch01.it05 | The four octets are unrelated numbers rather than one 32-bit integer; The network/host boundary always falls on an octet boundary |
| `ch04.it02` | Prefixes, subnet masks, and CIDR | `procedural` | Prefix length (/n) and subnet mask, Network address by AND with the mask, Broadcast address and usable host range | ch04.it01, ch00.it02 | The mask hides hosts rather than marking which bits are network bits; Every address in a subnet is a usable host |
| `ch04.it03` | Subnet arithmetic: same-subnet tests, sizing, and aggregation | `procedural` | Same-subnet test (AND both addresses with the mask), Sizing: hosts = 2^(32-n) - 2 and splitting a block, Route aggregation of adjacent prefixes | ch04.it02 | A larger prefix number means a larger network; Addresses sharing the first three octets are always in the same subnet |
| `ch04.it04` | Special-purpose and private address space | `factual` | Private ranges (RFC 1918) and shared carrier-grade NAT space, Loopback, link-local (169.254/16), and unspecified addresses, Multicast and what public/routable means | ch04.it02 | Private addresses cannot communicate even inside the same organization; A 169.254.x.x address means the cable is bad |

## Chapter 5: The IP Path: Header, MTU, Forwarding, ARP, and ICMP

Follow one IPv4 packet hop by hop: header fields, MTU, host and router decisions, ARP, and ICMP.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | IPv4 header anatomy | `mixed` | Core fields: version, IHL, total length, protocol, source, destination, Variable header length via IHL and options, Protocol field as demultiplexer (ICMP 1, TCP 6, UDP 17) | ch04.it01, ch03.it02, ch00.it04 | The IP header is always 20 bytes; Total length equals the Ethernet frame length |
| `ch05.it02` | TTL, header checksum, and per-hop mutation | `procedural` | TTL decrement as a loop breaker, Internet checksum (one's-complement sum of 16-bit words), Fields routers change per hop vs end-to-end invariants | ch05.it01, ch00.it02 | The header checksum protects the payload; TTL counts seconds |
| `ch05.it03` | MTU, fragmentation, and path MTU discovery | `mixed` | Fragmentation fields (identification, MF, offset), DF bit and path MTU discovery via ICMP 'fragmentation needed', PMTU black holes when ICMP is filtered | ch05.it01, ch03.it01 | Routers reassemble fragments along the path; Blocking all ICMP is harmless hardening |
| `ch05.it04` | Where does the host send it? On-link, gateway, and longest-prefix match | `procedural` | Routing table entry (prefix, next hop, interface), On-link vs via-gateway decision, Longest-prefix match and the default route | ch04.it03, ch05.it01 | For an off-link destination the host puts the destination's MAC in the frame; The first matching route wins rather than the most specific |
| `ch05.it05` | ARP: resolving the next hop's MAC address | `procedural` | ARP request (broadcast) and reply (unicast), Neighbor cache and timeouts, Gratuitous ARP and duplicate-address symptoms | ch05.it04, ch03.it05 | The host ARPs for the remote server's MAC address; ARP entries are permanent once learned |
| `ch05.it06` | What a router does to one packet | `procedural` | Per-packet steps (validate, look up, decrement TTL, re-encapsulate), Data plane vs control plane, Egress queues and drops | ch05.it02, ch05.it04, ch05.it05 | A router rewrites the source and destination IP addresses at every hop; A router that drops packets is broken |
| `ch05.it07` | ICMP: errors, echo, ping, and traceroute | `mixed` | ICMP types and codes (echo, unreachable, time exceeded, fragmentation needed), Ping mechanics and what a reply proves, Traceroute via increasing TTL | ch05.it06, ch05.it02, ch05.it03 | No ping reply proves the host is down; Traceroute shows the route of all later traffic in both directions |
| `ch05.it08` | Diagnosing IPv4 forwarding failures | `procedural` | Error-to-cause map (network unreachable, no route to host, TTL exceeded, admin prohibited), Host-side checks (address, mask, gateway, route lookup, neighbor table), Path-side checks (traceroute, MTU probing, asymmetry) | ch05.it03, ch05.it05, ch05.it07, ch01.it08, ch03.it09 | Connectivity failures are always symmetric; A reachable default gateway proves the destination is reachable |

## Chapter 6: Routing and IPv6

Learn how forwarding tables are built (routing protocols, BGP) and how IPv6 reshapes the network layer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Routing: how forwarding tables get filled | `conceptual` | Static vs dynamic routes and the control plane, Distance-vector (Bellman-Ford) vs link-state (Dijkstra) ideas, Convergence, transient loops, and TTL as a safety net | ch05.it06, ch04.it03 | Routers know the whole topology of the Internet; Routing changes take effect everywhere instantly |
| `ch06.it02` | Between organizations: autonomous systems and BGP | `conceptual` | Autonomous systems and prefix origination, BGP path-vector announcements and withdrawals, Policy (customer, provider, peer) over shortest path; hijacks, leaks, and RPKI | ch06.it01 | Internet paths are chosen by fewest hops or lowest latency; BGP verifies by default that the announcer owns the prefix |
| `ch06.it03` | IPv6 addresses and header | `mixed` | 128-bit addresses and zero-compression, Fixed 40-byte header, hop limit, no header checksum, No router fragmentation; source-only fragmentation | ch05.it01, ch00.it01 | IPv6 is just IPv4 with longer addresses; '::' may be used several times in one address |
| `ch06.it04` | IPv6 neighbor discovery, autoconfiguration, and dual stack | `conceptual` | Neighbor Discovery over ICMPv6 (replacing ARP), Router advertisements, SLAAC, and link-local addresses, Dual stack and fallback (Happy Eyeballs) | ch06.it03, ch05.it05 | Filtering all ICMPv6 is safe hardening; A host with a broken IPv6 path fails immediately and visibly |
| `ch06.it05` | Diagnosing routing and IPv6 failures | `procedural` | Asymmetric paths and reading traceroute/mtr output, Route-table inspection: which route would this destination use?, Separating IPv4 from IPv6 reachability on dual-stack hosts | ch06.it02, ch06.it04, ch05.it08 | Traceroute also shows the return path; If a route exists, forwarding must work |

## Chapter 7: Transport Foundations: Ports, UDP, and Reliable-Delivery Principles

Derive what a transport layer must add on top of best-effort packets, starting from ports and UDP.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Ports, sockets, and multiplexing | `conceptual` | 16-bit port numbers identify services and processes, Demultiplexing by protocol, destination port, and source address/port, Well-known vs ephemeral ports | ch05.it01, ch00.it06, ch01.it05 | A port is a physical thing on the machine; A server needs a separate local port for each connected client |
| `ch07.it02` | UDP: minimal datagram transport | `mixed` | 8-byte header: ports, length, checksum, Pseudo-header checksum covering IP addresses, Datagram service: boundaries kept; no handshake, retransmission, ordering, or congestion control | ch07.it01, ch05.it02 | UDP usually loses data in practice; UDP delivers a byte stream like TCP rather than discrete datagrams |
| `ch07.it03` | Reliability from first principles: loss, duplicates, and timers | `conceptual` | Failure model: loss, corruption, duplication, reordering, delay, Acknowledgments, timeouts, and retransmission (stop-and-wait), Sequence numbers to detect duplicates | ch07.it02, ch00.it08, ch03.it03 | An ACK means the application consumed the data; Retransmitting on timeout is always safe without sequence numbers |
| `ch07.it04` | Pipelining: sliding windows, Go-Back-N, and selective repeat | `procedural` | Window of unacknowledged data (pipelining), Cumulative acknowledgments and Go-Back-N, Selective repeat and receiver buffering | ch07.it03, ch01.it03 | A larger window is always faster regardless of path capacity; Go-Back-N resends only the lost packet |

## Chapter 8: TCP: A Reliable, Flow- and Congestion-Controlled Byte Stream

Study TCP's byte stream: handshake, sequence arithmetic, teardown, flow control, loss recovery, and congestion control.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | TCP's service and segment header | `mixed` | Byte-stream abstraction without message boundaries, Header fields: ports, sequence/ack numbers, offset, flags, window, checksum, Options (MSS, window scale, SACK, timestamps) | ch07.it04, ch07.it02, ch00.it03 | One send equals one receive; TCP guarantees delivery within a time bound |
| `ch08.it02` | Connection setup: the three-way handshake | `conceptual` | SYN, SYN-ACK, ACK and initial sequence numbers, Why two messages are not enough on an unreliable channel, Listen queues, half-open connections, and SYN floods | ch08.it01, ch00.it08 | The handshake authenticates the peer; Initial sequence numbers start at zero rather than being chosen unpredictably |
| `ch08.it03` | Data transfer: sequence and acknowledgment arithmetic | `procedural` | Sequence numbers count bytes; ACK = next byte expected, Cumulative and delayed ACKs, Segmentation by MSS and the PSH flag | ch08.it02, ch00.it07 | Sequence numbers count packets; The ACK number is the last byte received rather than the next byte expected |
| `ch08.it04` | Closing connections: FIN, RST, and TIME_WAIT | `conceptual` | Graceful close, half-close, and the FIN states, RST as abort and its triggers, TIME_WAIT and why the closer waits 2 x MSL | ch08.it03 | Closing a socket instantly frees the port on both sides; A RST means the peer handled an error gracefully |
| `ch08.it05` | Flow control: the receive window | `conceptual` | Advertised window tied to receiver buffer space, Zero window and window updates, Window scaling for large bandwidth-delay products | ch08.it03, ch07.it04 | The receive window measures network congestion; The 64 KB window limit cannot be exceeded |
| `ch08.it06` | Loss recovery: RTT estimation, RTO, fast retransmit, and SACK | `procedural` | RTT sampling and the retransmission timeout (smoothed RTT and variance), Fast retransmit on three duplicate ACKs, Selective acknowledgments and spurious retransmissions | ch08.it03, ch07.it03 | The retransmission timeout is a fixed constant; Every retransmission means the original packet was lost |
| `ch08.it07` | Congestion control: slow start and AIMD | `conceptual` | Congestion collapse and the sender-side congestion window, Slow start and ssthresh, Additive increase, multiplicative decrease | ch08.it06, ch05.it06 | Congestion control is the receiver's job; Loss always means corruption rather than a full queue |
| `ch08.it08` | Modern congestion control, queues, and bufferbloat | `conceptual` | Loss-based (CUBIC) vs model-based (BBR) control, ECN: marking instead of dropping, Bufferbloat: oversized queues turn into seconds of delay | ch08.it07 | More router buffering is always better because it reduces loss; TCP throughput depends only on link bandwidth |
| `ch08.it09` | Performance pitfalls: Nagle, delayed ACK, and head-of-line blocking | `conceptual` | Nagle's algorithm meeting delayed ACK (stalls), Small writes and header overhead, Head-of-line blocking from in-order delivery | ch08.it03, ch08.it07 | Disabling Nagle (TCP_NODELAY) makes TCP faster in every case; The receiver discards segments that arrive after a lost one |
| `ch08.it10` | Diagnosing the transport layer | `procedural` | Failure signatures: refused, timed out, reset, stalled, Socket-state and capture reading (ss, retransmissions, zero window, dup ACKs), Resource exhaustion: SYN backlog, ephemeral ports, TIME_WAIT | ch08.it04, ch08.it05, ch08.it06, ch08.it08, ch08.it09, ch05.it08 | 'Connection timed out' and 'connection refused' mean the same thing; Many TIME_WAIT sockets always indicate a bug |

## Chapter 9: The Host Stack: Following Bytes Through Memory

Trace bytes through process memory, kernel buffers, and NIC rings in both directions.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | The sockets API as the application's contract | `procedural` | Socket lifecycle calls (socket, bind, listen, accept, connect, close), send/recv semantics: partial I/O and blocking vs non-blocking, Return values and errno as the diagnostic interface | ch08.it02, ch08.it04, ch00.it06, ch07.it02 | send() returning means the peer received the data; recv() returns exactly one message as sent |
| `ch09.it02` | Socket buffers: where data waits in memory | `conceptual` | Send and receive buffers in kernel memory, Copy across the user/kernel boundary, Buffer fullness driving blocking, EAGAIN, and the advertised window | ch09.it01, ch08.it05 | Data written by the application goes straight to the wire; The send buffer empties as soon as bytes are transmitted rather than when they are acknowledged |
| `ch09.it03` | Packet buffers and the transmit path | `conceptual` | Packet buffer with headers prepended in place, Segmentation, IP header, route and neighbor lookup, queueing discipline, NIC transmit descriptor ring and DMA from memory | ch09.it02, ch05.it04, ch05.it05 | The CPU copies each byte onto the wire itself; Each layer copies the packet into a new buffer |
| `ch09.it04` | The receive path: DMA, interrupts, and demultiplexing | `conceptual` | NIC receive ring and DMA into pre-posted buffers, Interrupts and polling to batch work, Upward demultiplexing: EtherType, IP protocol, socket lookup | ch09.it03, ch07.it01 | The CPU is interrupted once per packet at any rate; A packet that reaches the NIC always reaches a socket |
| `ch09.it05` | Offloads and why captures can mislead | `conceptual` | Checksum offload (bad checksums in local captures), Segmentation and receive offload (TSO/GSO/GRO, frames larger than the MTU), Capture point inside the host vs on the wire | ch09.it04, ch05.it02, ch05.it03 | A host capture shows exactly the frames on the wire; A bad-checksum flag in a local capture proves corruption |
| `ch09.it06` | Diagnosing the host stack | `procedural` | Drop counters by stage (NIC ring, backlog, socket buffer, firewall hook), Host firewall hooks that drop before the socket, Tools at each stage: ss, ip -s, ethtool -S, nstat, tcpdump | ch09.it05, ch08.it10 | If tcpdump sees a packet, the application had the chance to read it; Packet loss always happens in the network rather than inside the host |

## Chapter 10: Names and Bootstrapping: DHCP and DNS

Learn how a host obtains configuration and turns names into addresses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch10.it01` | DHCP: how a host gets its configuration | `procedural` | DORA exchange using broadcast before an address exists, Lease and delivered parameters (address, mask, gateway, DNS), Relay agents and the no-server signature | ch07.it02, ch05.it04, ch04.it04 | The DHCP client already has an IP address when the conversation starts; DHCP hands out only an IP address |
| `ch10.it02` | The DNS hierarchy and recursive resolution | `conceptual` | Hierarchical namespace and zones (root, TLD, authoritative), Stub resolver, recursive resolver, iterative queries, Caching with TTLs at every level | ch10.it01, ch07.it02, ch01.it05 | Your computer asks the root servers directly for every lookup; DNS changes reach everyone instantly |
| `ch10.it03` | DNS records and messages on the wire | `mixed` | Record types (A, AAAA, CNAME, NS, MX, TXT) and CNAME semantics, Message layout: header flags, question, answer, length-prefixed labels, UDP 53 with TCP fallback; response codes (NOERROR, NXDOMAIN, SERVFAIL) | ch10.it02, ch00.it05, ch00.it03 | A CNAME is an HTTP redirect; NXDOMAIN and an empty NOERROR answer mean the same thing |
| `ch10.it04` | Diagnosing name resolution | `procedural` | Host resolution order (hosts file, stub cache, resolver, search domains), Failure signatures: NXDOMAIN, SERVFAIL, timeout, stale cache, split horizon, dig and nslookup: querying specific resolvers and tracing | ch10.it03, ch09.it01, ch01.it08 | If the browser cannot find the host, the server is down; Flushing the local cache always fixes stale answers |

## Chapter 11: Middleboxes: NAT and Stateful Firewalls

Understand how NAT and stateful firewalls rewrite or filter flows and how they fail.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch11.it01` | NAT and port translation | `mixed` | Source NAT/PAT: rewriting address and port with a translation table, Why unsolicited inbound traffic has no mapping (port forwarding), Costs: broken end-to-end addressing, embedded-address protocols, CGNAT | ch07.it01, ch04.it04, ch05.it06 | NAT by itself is a security feature that blocks attacks; NAT changes only the IP address, not the port |
| `ch11.it02` | Stateful firewalls and connection tracking | `conceptual` | Stateless filter vs stateful tracking, Tracking states and timeouts (new, established, related), Default-deny policy and rule order | ch11.it01, ch08.it04 | Return traffic needs its own explicit allow rule in a stateful firewall; A firewall DROP and REJECT look the same to the client |
| `ch11.it03` | Diagnosing middlebox failures | `procedural` | Signatures: SYN with no SYN-ACK, injected RST, silent drop, idle-timeout break, Asymmetric routing through stateful devices, Comparing captures on both sides of a middlebox | ch11.it02, ch08.it10, ch09.it06 | A client-side capture alone can locate where a packet was dropped; If the server logs no request, the client never sent one |

## Chapter 12: Security Foundations and TLS

Build cryptographic primitives from first principles and narrate the TLS 1.3 handshake and its failures.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch12.it01` | Threat model: confidentiality, integrity, authenticity | `conceptual` | Confidentiality, integrity, and authenticity, Passive eavesdropper vs active man-in-the-middle, Where a packet can be observed or altered along the path | ch01.it06 | Checksums and CRCs protect against an attacker; Encryption alone prevents tampering and impersonation |
| `ch12.it02` | Symmetric encryption and authenticated encryption | `conceptual` | Shared key and keystream/block cipher as a black-box contract, Nonce uniqueness and why reuse is catastrophic, AEAD: encrypt and authenticate, with associated data | ch12.it01, ch00.it02, ch00.it10 | Encrypting data also guarantees it was not modified; A nonce is a secret |
| `ch12.it03` | Hashes, MACs, and key derivation | `conceptual` | Hash as fixed-size fingerprint (collision and preimage resistance), MAC/HMAC: a keyed hash proves integrity and origin, Key derivation: one secret expanded into independent keys | ch12.it02, ch00.it10 | A bare hash proves who sent the data; Hashing is encryption you can reverse with the right key |
| `ch12.it04` | Key exchange and forward secrecy | `mixed` | Diffie-Hellman: agreeing on a secret over a public channel, Ephemeral keys and forward secrecy, Elliptic-curve version as the same idea in a different group | ch12.it03, ch00.it10 | Diffie-Hellman proves who the other party is; A shared secret must be sent to the peer before it can be used |
| `ch12.it05` | Digital signatures and public-key identity | `conceptual` | Key pair: private key signs, public key verifies, Signature binds a message hash to a key, Identity gap: a public key does not say whose it is | ch12.it03, ch12.it04 | A signature encrypts the message so it is secret; Holding someone's public key tells you who they are |
| `ch12.it06` | Certificates, chains of trust, and revocation | `mixed` | X.509 fields (subject alt names, issuer, validity, public key, key usage), Chain building: leaf, intermediate, root in a trust store, Expiry, revocation, and automated renewal (ACME) | ch12.it05, ch10.it03 | Browsers match the hostname against the Common Name rather than the subject alternative names; A certificate proves a site is trustworthy rather than that the key belongs to that name |
| `ch12.it07` | The TLS 1.3 handshake, step by step | `mixed` | ClientHello (SNI, key share, versions, ALPN) and ServerHello, Server authentication: Certificate, CertificateVerify, Finished, Key schedule: handshake and application keys; 1-RTT after TCP | ch12.it04, ch12.it06, ch08.it02 | TLS authenticates the client as well as the server by default; The server name is always hidden from on-path observers |
| `ch12.it08` | The TLS record layer on the wire | `conceptual` | Record header: type, version, length, then protected payload, Records over a TCP byte stream (framing again), Alerts and close_notify vs abrupt TCP close | ch12.it07, ch08.it01, ch00.it05 | Each TCP segment carries exactly one TLS record; A TCP FIN proves the whole response arrived intact |
| `ch12.it09` | Versions, resumption, and 0-RTT | `conceptual` | TLS 1.2 vs 1.3: round trips and negotiable weak options, Session resumption (tickets, PSK) saving a round trip, 0-RTT early data and replay risk | ch12.it07, ch12.it08 | Resuming a session skips authentication entirely; 0-RTT data is as safe from replay as normal data |
| `ch12.it10` | Diagnosing TLS failures | `procedural` | Certificate failures (expired, not yet valid from clock skew, name mismatch, unknown issuer, missing intermediate), Negotiation failures (version, cipher, ALPN mismatch; missing SNI giving the wrong certificate), Tools: openssl s_client, curl -v, capture of hellos and alerts | ch12.it08, ch12.it09, ch10.it04, ch08.it10 | A TLS error means the network is down; Turning off certificate verification only silences a warning rather than removing server authentication |

## Chapter 13: HTTP Semantics and Operation

Master HTTP message syntax, semantics, caching, connection management, and intermediaries.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch13.it01` | HTTP messages: request/response anatomy and framing | `mixed` | Request line or status line, headers, and body, Framing: CRLF delimiters, Content-Length, chunked encoding, Header syntax, case-insensitive names, and the Host header | ch00.it05, ch09.it01, ch12.it08 | A single recv() returns exactly one complete HTTP message; Header names are case-sensitive |
| `ch13.it02` | Methods and semantics: safe, idempotent, cacheable | `conceptual` | Resources, representations, and URL parts (scheme, authority, path, query), Method semantics (GET, HEAD, POST, PUT, PATCH, DELETE) and safe/idempotent, Why retries and prefetching depend on those properties | ch13.it01 | POST is inherently more secure than GET; Idempotent means every repetition returns the same response rather than the same server-side effect |
| `ch13.it03` | Status codes and what they promise | `mixed` | Status classes (1xx-5xx) and who is at fault, Redirect semantics (301, 302, 307, 308) and method preservation, Intermediary-generated (502, 503, 504) vs origin errors | ch13.it02 | A 200 status means the business action succeeded; 502 and 504 are always produced by the origin application |
| `ch13.it04` | Context headers: Host, content negotiation, and cookies | `mixed` | Host header and name-based virtual hosting, Content negotiation and representation metadata (Content-Type, Accept, Content-Encoding), Cookies: client-carried state in a stateless protocol | ch13.it03, ch10.it02, ch12.it07 | The server finds the site from the IP address alone; HTTP itself remembers the user between requests |
| `ch13.it05` | Caching and conditional requests | `procedural` | Freshness (Cache-Control, max-age) and shared vs private caches, Validation (ETag, If-None-Match, 304), Vary and cache keys | ch13.it04 | no-cache means do not store; A 304 response resends the body |
| `ch13.it06` | Connection management: persistent connections, HTTP/2, and HTTP/3 | `conceptual` | Persistent connections and the cost of new ones (TCP plus TLS round trips), HTTP/2 multiplexing, binary framing, and TCP-level head-of-line blocking, HTTP/3 over QUIC (UDP-based streams with built-in TLS 1.3) | ch13.it05, ch08.it09, ch12.it09 | HTTP/2 speeds up every request on a lossy link regardless of transport; HTTP/3 is HTTP/2 running over TCP |
| `ch13.it07` | Intermediaries: proxies, CDNs, and load balancers | `conceptual` | Forward vs reverse proxy and TLS termination, Layer-4 vs layer-7 load balancing and health checks, Preserving client identity (X-Forwarded-For, PROXY protocol); hop-by-hop vs end-to-end headers | ch13.it06, ch11.it01 | A request is one TCP connection from the browser to the origin; The origin sees the real client IP by default |
| `ch13.it08` | Diagnosing HTTP-level failures | `procedural` | Timing breakdown (DNS, connect, TLS, first byte, transfer) to localize a phase, Reading status and headers to separate client, intermediary, and origin faults, Redirect loops, wrong Host/SNI routing, caching surprises | ch13.it03, ch13.it07, ch12.it10 | A slow page means the network is slow; A 5xx always means the origin application crashed |

## Chapter 14: Capstone: Narrate and Diagnose End to End

Integrate every layer: narrate the full flow unaided, account for latency, and diagnose cross-layer faults.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch14.it01` | Narrating the full packet flow from a blank page | `procedural` | Layer-by-layer timeline of one cold HTTPS fetch, Nested encapsulation at each step (bytes in memory and on the wire), Round-trip accounting for DNS, TCP, TLS, and HTTP | ch02.it04, ch03.it09, ch05.it08, ch06.it05, ch08.it10, ch09.it06, ch10.it04, ch11.it03, ch12.it10, ch13.it08 | Packet flow is one linear pass through the layers rather than interleaved conversations (DNS, ARP, TCP, TLS); Only the final HTTP exchange affects user-visible latency |
| `ch14.it02` | Latency and throughput accounting end to end | `procedural` | Round-trip budget for cold vs warm paths, Slow start and window limits on short transfers, Which delay dominates (propagation, transmission, queuing, server time) | ch14.it01, ch13.it06, ch08.it07 | A short transfer runs at the link bandwidth; Shrinking the request is the best lever for a small cold transfer |
| `ch14.it03` | Differential diagnosis across layers | `procedural` | Cross-layer symptom signatures (Wi-Fi retries to TCP timeouts, clock skew to certificate errors, MTU black hole to stalled TLS hello), Discriminating tests and the evidence trail (claim, test, result, conclusion), Hypothesis revision when evidence conflicts or faults are intermittent | ch14.it01, ch01.it08 | A fault lives at the layer where the error message appears; The first plausible explanation is the answer |
| `ch14.it04` | Teach-back: the layered runbook | `mixed` | One-page packet-flow narrative produced from memory, Learner-authored symptom-to-test table per layer, Blind-recall audit to find gaps | ch14.it02, ch14.it03 | Rereading notes is equivalent to narrating from memory; A runbook should list every possible check rather than the most discriminating next test |
