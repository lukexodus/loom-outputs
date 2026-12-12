## Table of Contents: Networking

### Foundations: Bytes, Memory, and the Machine Boundary

- Bits, bytes, and number bases
- Bitwise operations and masks
- Multi-byte integers and byte order
- Memory as addressed bytes: buffers, offsets, and header layouts
- Text as bytes and the framing problem
- Processes, the kernel boundary, and system calls
- Units, rates, and delay arithmetic
- State machines: describing behavior over time
- Abstraction, interfaces, and contracts
- Clock arithmetic and one-way operations

### The Big Picture: Packets, Layers, and Diagnosis

- Networks, nodes, links, and protocols
- Packets and store-and-forward switching
- Latency, bandwidth, and the four delays
- Layering and encapsulation
- Names, addresses, ports, and routes: what identifies what
- The whole journey at low resolution (the skeleton narrative)
- Observing packets: capture points, filters, and reading hex
- A layered diagnosis method

### Physical Layer: Bits on a Medium

- From bits to signals
- Channel limits and media
- Duplex, autonegotiation, and link state
- Diagnosing the physical layer

### Link Layer: Frames, MAC Addresses, and Switches

- Framing: turning a bit stream into frames
- Ethernet frame anatomy and MAC addresses
- Detecting corrupted frames: parity, checksums, and CRC
- Collision and broadcast domains: from hubs to switches
- How a switch learns and forwards
- VLANs and trunks
- Loops, broadcast storms, and spanning tree
- Wi-Fi as a shared, lossy link
- Diagnosing the link layer

### IPv4 Addressing and Subnetting

- IPv4 addresses as 32-bit numbers
- Prefixes, subnet masks, and CIDR
- Subnet arithmetic: same-subnet tests, sizing, and aggregation
- Special-purpose and private address space

### The IP Path: Header, MTU, Forwarding, ARP, and ICMP

- IPv4 header anatomy
- TTL, header checksum, and per-hop mutation
- MTU, fragmentation, and path MTU discovery
- Where does the host send it? On-link, gateway, and longest-prefix match
- ARP: resolving the next hop's MAC address
- What a router does to one packet
- ICMP: errors, echo, ping, and traceroute
- Diagnosing IPv4 forwarding failures

### Routing and IPv6

- Routing: how forwarding tables get filled
- Between organizations: autonomous systems and BGP
- IPv6 addresses and header
- IPv6 neighbor discovery, autoconfiguration, and dual stack
- Diagnosing routing and IPv6 failures

### Transport Foundations: Ports, UDP, and Reliable-Delivery Principles

- Ports, sockets, and multiplexing
- UDP: minimal datagram transport
- Reliability from first principles: loss, duplicates, and timers
- Pipelining: sliding windows, Go-Back-N, and selective repeat

### TCP: A Reliable, Flow- and Congestion-Controlled Byte Stream

- TCP's service and segment header
- Connection setup: the three-way handshake
- Data transfer: sequence and acknowledgment arithmetic
- Closing connections: FIN, RST, and TIME_WAIT
- Flow control: the receive window
- Loss recovery: RTT estimation, RTO, fast retransmit, and SACK
- Congestion control: slow start and AIMD
- Modern congestion control, queues, and bufferbloat
- Performance pitfalls: Nagle, delayed ACK, and head-of-line blocking
- Diagnosing the transport layer

### The Host Stack: Following Bytes Through Memory

- The sockets API as the application's contract
- Socket buffers: where data waits in memory
- Packet buffers and the transmit path
- The receive path: DMA, interrupts, and demultiplexing
- Offloads and why captures can mislead
- Diagnosing the host stack

### Names and Bootstrapping: DHCP and DNS

- DHCP: how a host gets its configuration
- The DNS hierarchy and recursive resolution
- DNS records and messages on the wire
- Diagnosing name resolution

### Middleboxes: NAT and Stateful Firewalls

- NAT and port translation
- Stateful firewalls and connection tracking
- Diagnosing middlebox failures

### Security Foundations and TLS

- Threat model: confidentiality, integrity, authenticity
- Symmetric encryption and authenticated encryption
- Hashes, MACs, and key derivation
- Key exchange and forward secrecy
- Digital signatures and public-key identity
- Certificates, chains of trust, and revocation
- The TLS 1.3 handshake, step by step
- The TLS record layer on the wire
- Versions, resumption, and 0-RTT
- Diagnosing TLS failures

### HTTP Semantics and Operation

- HTTP messages: request/response anatomy and framing
- Methods and semantics: safe, idempotent, cacheable
- Status codes and what they promise
- Context headers: Host, content negotiation, and cookies
- Caching and conditional requests
- Connection management: persistent connections, HTTP/2, and HTTP/3
- Intermediaries: proxies, CDNs, and load balancers
- Diagnosing HTTP-level failures

### Capstone: Narrate and Diagnose End to End

- Narrating the full packet flow from a blank page
- Latency and throughput accounting end to end
- Differential diagnosis across layers
- Teach-back: the layered runbook
