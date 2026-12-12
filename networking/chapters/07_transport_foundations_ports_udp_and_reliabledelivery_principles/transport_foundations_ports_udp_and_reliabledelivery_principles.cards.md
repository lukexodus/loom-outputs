---
deck: Learning::networking
tags: [weave, ch07]
status: draft
---

Q: [Ports / Port vs socket] A process holds a file descriptor for a conversation on local port 443. How does the thing behind the descriptor differ from the port?
A: The descriptor refers to a socket, a kernel-held endpoint with state. The port is only a 16-bit label that helps select a socket.
Extra: A port is neither hardware nor a kernel object you read from, and many sockets can share one local port.

---

Q: [Ports / Demultiplexing] Why can thousands of client conversations all use server port 443 without their data getting mixed?
A: Each conversation's socket is keyed on the remote IP and port as well as the protocol and local side.
Extra: The keys need only differ in one field, so two clients may use the same source port if their IPs differ.

---

Q: [Ports / Listening socket] A packet on port 443 matches both an established connection's socket and the listening socket. Which receives it, and why?
A: The established socket, because the most specific match wins.
Extra: The listener records only its local side, so it catches packets that no fuller key claims.

---

Q: [Ports / Well-known vs ephemeral] Why can a server's port be fixed while a client's source port is usually temporary and OS-chosen?
A: Clients must know the server's port in advance to reach it, but the server learns the client's port from the arriving packet.
Extra: The changing source port gives each client conversation a distinct key.

---

Q: [Ports / Ephemeral exhaustion] A proxy opens a huge number of concurrent connections to one backend IP and port, then new connects start failing although CPU and memory are fine. What is the likely limit?
A: It has run out of ephemeral source ports for that destination.
Extra: With protocol, both IPs and destination port fixed, only the source port varies; adding a source IP or backend endpoint creates more keys.

---

Q: [UDP / Payload length] A UDP header's length field says 520. How many bytes of application payload does the datagram carry?
A: 512 bytes.
Extra: The length field includes the 8-byte UDP header.

---

Q: [UDP / Datagram boundaries] A sender calls `sendto` twice with 100 bytes each. Why won't one `recvfrom` return all 200 bytes?
A: UDP preserves datagram boundaries, so each `recvfrom` returns at most one datagram.
Extra: A too-small receive buffer truncates the datagram, and the remainder is discarded rather than saved for the next call.

---

Q: [UDP / Framing contrast] Why does a UDP application need no delimiter to separate messages, unlike a text protocol on a byte stream?
A: Each datagram already marks where one message begins and ends.
Extra: This holds only while one application message maps to one datagram.

---

Q: [UDP / Send semantics] `sendto` returns successfully. What has the application actually learned?
A: Only that the datagram was handed to the local kernel.
Extra: Confirming delivery requires a reply or acknowledgement built into the application protocol.

---

Q: [UDP / Pseudo-header] Why does the UDP checksum include the IP addresses when IPv4 already has a header checksum?
A: The IPv4 checksum covers one header hop by hop, while the UDP checksum lets the endpoint detect a datagram whose addresses were damaged or misdelivered along the way.
Extra: Routers recompute the IPv4 checksum as TTL changes, and a NAT that rewrites addresses must also update the UDP checksum.

---

Q: [UDP / Checksum failure] A UDP datagram arrives with a checksum mismatch. What does the application observe?
A: Nothing for that datagram, because it is silently discarded.
Extra: A checksum detects damage but cannot repair it, so to the application corruption looks like loss.

---

Q: [UDP / IPv4 vs IPv6 checksum] Why is the UDP checksum optional in IPv4 but normally mandatory in IPv6?
A: IPv6 has no IP header checksum, so the UDP checksum must protect the addressing information.
Extra: In IPv4 a field of 0 means "not computed"; IPv6 permits zero only in narrow tunneling exceptions.

---

Q: [UDP / Checksum weakness] Two aligned 16-bit words in a payload get swapped in transit. Why does the UDP checksum still pass?
A: One's-complement addition is order-independent, so the sum is unchanged.
Extra: An application needing stronger integrity must add its own check.

---

Q: [UDP / Fragmentation] Why does a UDP datagram split into many IP fragments face a higher chance of being lost than one that fits the MTU?
A: Every fragment must arrive, so losing any one loses the whole datagram.
Extra: With independent fragment loss $p$, survival is $(1-p)^n$; for IPv4 without options, the unfragmented payload limit is MTU − 28.

---

Q: [Reliability / Ambiguous silence] A sender's timer expires with no ACK. Why can't it conclude that the data was lost?
A: The ACK may have been lost, or the data or ACK may simply be delayed.
Extra: Resending covers the loss cases but can create duplicates, which the receiver must be able to recognize.

---

Q: [Reliability / Sequence numbers] A request says "add 10 to the balance". Its ACK is lost and the sender retransmits. What lets the receiver avoid adding twice?
A: A sequence number that identifies the retransmission as a request it has already accepted.
Extra: Timeouts and resends alone give repeated delivery, not safe single application.

---

Q: [Reliability / Duplicate handling] Why must a receiver ACK a duplicate again instead of just discarding it silently?
A: The repeat suggests the sender missed the earlier ACK and will keep resending until one arrives.
Extra: Discard the duplicate's data, but repeat its acknowledgement.

---

Q: [Reliability / One-bit sequence number] Why can a one-bit sequence number fail in stop-and-wait if the channel reorders packets?
A: A delayed old packet can arrive when its bit is expected again and be accepted as new.
Extra: Without reordering, stale copies cannot overtake newer packets, so alternating 0 and 1 is enough.

---

Q: [Reliability / Meaning of ACK] A sender receives a transport ACK for a payment instruction. Why is that not proof the payment was processed?
A: The ACK certifies only that the receiving transport got the data.
Extra: Proof of processing needs an application-level response.

---

Q: [Reliability / Stop-and-wait utilization] On a 100 Mbps link with 60 ms RTT, stop-and-wait sends 1500-byte packets. Roughly what is the utilization?
A: About 0.2%, from $0.12 / (60 + 0.12)$ with times in ms.
Extra: Convert bytes to bits first: $L/R = 12{,}000 / 10^8 = 0.12$ ms.

---

Q: [Reliability / Faster link] Why does a tenfold faster link barely improve stop-and-wait throughput when RTT dominates?
A: It shortens only the send time $L/R$, while the sender still waits a full RTT for each packet.
Extra: Sending more data per RTT is the effective lever.

---

Q: [Pipelining / Window sizing] With 1500-byte packets, a 100 Mbps link and 60 ms RTT, what window keeps the sender continuously busy?
A: About 501 packets.
Extra: $W = (\text{RTT} + L/R)/(L/R) = 60.12/0.12$, assuming no loss and no other bottleneck.

---

Q: [Pipelining / Past the BDP] Why does enlarging a window that already fills the path fail to raise throughput?
A: The link is already busy continuously, so throughput is capped by the bottleneck rate.
Extra: Extra in-flight data can only queue or be dropped.

---

Q: [Pipelining / GBN vs SR recovery] Packets 0–6 are sent and only packet 2 is lost. Which packets do Go-Back-N and selective repeat each resend?
A: GBN resends 2 through 6, while SR resends only 2.
Extra: SR assumes the other ACKs arrive; it saves bandwidth by having the receiver buffer out-of-order packets.

---

Q: [Pipelining / Receiver memory] Why does a selective repeat receiver need much more buffer space than a Go-Back-N receiver?
A: SR holds out-of-order packets until the gap fills, while GBN discards them.
Extra: Both deliver in order; SR may need $W$ receive slots, and both senders keep up to $W$ unacked copies.

---

Q: [Pipelining / Cumulative ACK] In Go-Back-N, the ACK for packet 3 is lost but the ACK for packet 4 arrives before the timeout. Why is no retransmission needed?
A: A cumulative ACK for 4 confirms every packet up to and including 4.
Extra: A later cumulative ACK can cover earlier ACK losses, but not an actual gap in received data.

---

Q: [Pipelining / SR window stall] With $W=4$ and base 5, packets 6, 7 and 8 are acked but 5 is not. Why can't the sender transmit packet 9?
A: The window stays at 5–8 until its oldest packet, 5, is acknowledged.
Extra: Later ACKs free no window space while a hole remains at the left edge.

---

Q: [Pipelining / SR sequence space] Why does selective repeat need a sequence-number space of at least $2W$?
A: The receiver's new window must not overlap old numbers the sender might still retransmit.
Extra: If all ACKs for a full window are lost, a smaller space lets old packets be accepted as new.

---

Q: [Pipelining / GBN sequence space] Go-Back-N uses sequence numbers 0–7. Why is a window of 8 unsafe?
A: If every ACK is lost, the retransmitted old packet 0 looks like the new packet 0 the receiver expects next.
Extra: GBN requires $W \le N - 1$ for $N$ sequence numbers, assuming no reordering.
