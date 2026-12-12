---
deck: Learning::networking
tags: [weave, ch01]
status: draft
---

Q: [Networking / Protocols] Why must a protocol pin down format, order, *and* timeouts rather than just message format?
A: Two machines share no private knowledge, so every assumption they rely on has to be written into the protocol.
Extra: Anything left unspecified (who speaks next, how long to wait) becomes a disagreement the machines cannot resolve.

---

Q: [Networking / Client vs server] Is "server" a kind of machine or a role?
A: A role within one conversation.
Extra: One machine can be a client in one conversation and a server in another at the same time.

---

Q: [Networking / Protocols] A cable is plugged in, the link is up, and bits flow, yet two programs still cannot cooperate. What is missing?
A: A shared protocol.
Extra: A link only moves bits, and the protocol turns those bits into a conversation.

---

Q: [Networking / Timeouts] Why is a timeout a decision under uncertainty rather than a fact about the network?
A: Silence could mean loss or just slowness, and the timeout declares one reading without being able to know.
Extra: So a reply that arrives *after* the timeout still needs a row in the protocol's state table.

---

Q: [Networking / Retries] You wrap a "charge the customer ₱500" request in an automatic retry after a timeout. What question decides whether this is safe?
A: Does repeating the request do no harm (is it idempotent)?
Extra: The timeout cannot tell "lost request" from "lost reply", so a non-idempotent retry may charge twice.

---

Q: [Networking / Network vs Internet] Why is "the Internet is one big network" a misconception?
A: It is many independently operated networks joined by shared protocols.
Extra: "Network" means nodes and links managed together by one operator, and the Internet has no single operator.

---

Q: [Networking / Packets] Which part of a packet does a router read to decide where to send it: header or payload?
A: The header.
Extra: The payload is opaque cargo to the router, which is what lets any kind of data share the same forwarding machinery.

---

Q: [Networking / Packet ordering] Why can packets of one message take different paths and arrive out of order?
A: Each packet is forwarded independently using only its own header.
Extra: The design does not promise a single path or in-order arrival, so anything needing order must restore it at the ends.

---

Q: [Networking / Packet vs circuit switching] What is the core difference between packet switching and circuit switching?
A: Packet switching shares link capacity on demand, while circuit switching reserves capacity for one conversation.
Extra: Sharing gives efficiency but allows queues, while reserving gives predictability but wastes idle capacity.

---

Q: [Networking / Queues] Packet switching reserves nothing. What chain of events turns that into a queue, and then into drops?
A: Bursts coincide, so arrivals exceed the outgoing link rate and a queue forms, and once the buffer fills, packets are dropped.
Extra: Queuing delay and loss are consequences of sharing, not signs that something is broken.

---

Q: [Networking / Store-and-forward] Why does splitting a message into packets finish sooner than store-and-forwarding it whole?
A: Different hops can transmit different packets at the same time, so transmission overlaps across hops.
Extra: With *n* links, *L* packets, and per-packet transmission time $T$, the total is $(n + L - 1)\,T$ rather than $n \times L \times T$.

---

Q: [Networking / Store-and-forward] 3 links, 4 equal packets, $T$ = 1 ms per packet per link. How long until the last packet arrives, and how long without splitting?
A: With packets, $(3 + 4 - 1) \times 1 = 6$ ms. Whole, $3 \times 4 = 12$ ms.
Extra: The whole message takes 4 ms per link, and each hop must receive all of it before forwarding.

---

Q: [Networking / Packet size] What is the trade-off in making packets smaller?
A: Transmission time per packet is shorter, but the header becomes a larger share of the bytes sent.
Extra: Smaller packets mean more overlap across hops but more overhead.

---

Q: [Networking / Delays] Contrast what transmission delay and propagation delay each depend on.
A: Transmission depends on size and rate, and propagation depends on distance and signal speed.
Extra: Transmission is time to push the bits onto the link, and propagation is time for them to travel along it.

---

Q: [Networking / Delays] Tiny request, server on another continent, every response feels slow. Which delay dominates and what helps?
A: Propagation. Move the ends closer or make fewer round trips.
Extra: A tiny message has almost no transmission time, so only distance and trip count matter.

---

Q: [Networking / Delays] Why will upgrading from 100 Mbit/s to 1 Gbit/s not fix a slow response for a tiny request over a long distance?
A: A faster link shrinks only transmission delay, and the delay here is propagation.
Extra: Diagnose which of the four delays dominates before choosing a remedy.

---

Q: [Networking / Delays] Response time varies with how busy the network is, while the path stays the same. Which delay component is the likely cause?
A: Queuing delay.
Extra: It is the only one of the four that depends on competing traffic at that moment.

---

Q: [Networking / Transmission delay] How long does a 1500-byte packet take to transmit onto a 10 Mbit/s link?
A: $1500 \times 8 = 12{,}000$ bits, and $12{,}000 / 10^7 = 1.2$ ms.
Extra: The classic slip is forgetting to multiply bytes by 8.

---

Q: [Networking / Queues] A router receives packets on a fast incoming link and sends them out a slow one. Which rate drains the queue?
A: The outgoing link's rate.
Extra: The queue forms in front of the outgoing link, so that link's rate sets how fast it empties.

---

Q: [Networking / BDP] What does the bandwidth-delay product measure, and in what unit?
A: The amount of data that can be in flight on a path, in bits (rate × delay).
Extra: Match the delay to the question: one-way delay for how much fits on the path, round-trip time for how much must be outstanding to keep it busy.

---

Q: [Networking / Layering] Contrast a layer's service interface with its peer protocol.
A: The service interface is what a layer promises to the layer above on the same machine, and the peer protocol is what the same layer on two machines agrees its header means.
Extra: One runs vertically inside a machine and the other runs horizontally between machines.

---

Q: [Networking / Layering] Why does separating jobs into layers make a system easier to evolve?
A: A layer can change its internals while its service interface to the layer above stays the same.
Extra: This lets, for example, Ethernet be replaced by Wi-Fi underneath without rewriting HTTP.

---

Q: [Networking / Encapsulation] How does data from layer N on host A actually reach layer N on host B?
A: It goes down through the lower layers on A, across the link, then up through the lower layers on B.
Extra: Peer layers only appear to talk directly, and each lower layer wraps the unit above as its payload.

---

Q: [Networking / Encapsulation] Why does each added wrapper hurt small messages more than large ones?
A: Each wrapper adds a fixed number of header bytes, and for a small payload that is a larger fraction of everything sent.
Extra: Overhead share = header bytes ÷ total bytes.

---

Q: [Networking / Encapsulation] A layer receives a payload it cannot interpret. What must the header carry for delivery upward to work?
A: A label saying which upper protocol or conversation the payload belongs to.
Extra: Without it, the receiver cannot choose which layer or process gets the payload.

---

Q: [Networking / Layering] In a secure web request, what does a router use to forward and what does a switch use?
A: A router forwards by the IP header and a switch forwards by the frame (MAC) header.
Extra: Neither needs to read the HTTP text, so adding application protocols requires no change to forwarding devices.

---

Q: [Networking / OSI] Are OSI's seven layers seven software modules?
A: No, they name kinds of work, and real code is divided differently.
Extra: Treat the layer model as a map for reasoning, not a description of how any given OS is built.

---

Q: [Networking / Identifiers] Contrast name, address, and route.
A: A name says *what*, an address says *where*, and a route says *how to get there from here*.
Extra: DNS maps name to address, and routing tables map address to next hop.

---

Q: [Networking / Identifiers] Why must DNS and ARP run before a header can be filled in?
A: Each header names its destination in its own scope's vocabulary (name, IP, MAC, port), so the right identifier must be obtained first.
Extra: DNS turns name into IP, ARP turns IP into MAC on the local link, and the OS turns port into a process.

---

Q: [Networking / MAC addresses] Why is a MAC address not used to deliver across the internet?
A: A MAC address has meaning only on one link and is rewritten at every hop.
Extra: Each router builds a new link header for the next link.

---

Q: [Networking / Routing] A host sends to a server on a different network. Whose MAC address is in the first frame's destination field?
A: The local router's (the next hop), not the server's.
Extra: ARP only resolves addresses on the local link, so the host ARPs for its gateway.

---

Q: [Networking / IP addresses] Does an IP address permanently identify a machine?
A: No, it names an interface at a place in the topology.
Extra: Move the machine to another network and it gets a different address.

---

Q: [Networking / Conversations] What four values identify one TCP conversation, and why do two browser tabs to the same server not collide?
A: Both IP addresses and both ports, and the tabs use different source ports.
Extra: The server's IP and port are the same for both, so the client's port is what tells the conversations apart.

---

Q: [Networking / Journey] Why do the phases run in the order Resolve → Connect → Secure → Request?
A: Without an IP address you cannot connect, without a connection you cannot exchange keys, and without keys you cannot send a protected request.
Extra: Each phase produces the input the next one needs.

---

Q: [Networking / Journey] Why does TTL count hops, and why is the first destination MAC the router's?
A: Every router decrements TTL and rebuilds the link header for the next link.
Extra: TTL and the link header are per-hop, while IP addresses, ports, TLS, and HTTP are end to end.

---

Q: [Networking / End-to-end] Why do reliability, secrecy, and meaning live at the endpoints rather than in the middle?
A: Only the ends can confirm that the data arrived correctly and securely and understand what it means.
Extra: A middle device can only vouch for its own hop.

---

Q: [Networking / Journey] A browser reports "cannot resolve host". What does that tell you about later phases?
A: Phase 1 failed, and the later phases are untested, not healthy.
Extra: A failure message names the earliest broken promise, which is not necessarily the layer that caused it.

---

Q: [Networking / Journey] You get an HTTP 404. Which layers can you rule out as broken?
A: The network path, TCP, and TLS worked, and the application answered "no".
Extra: A 404 is a successful network exchange with a negative application answer.

---

Q: [Networking / Boundaries] Where does the rule "IP addresses stay unchanged end to end" break, and what skips Resolve or Connect and Secure?
A: A NAT gateway rewrites addresses at the network edge. A cached DNS answer skips Resolve, and a reused connection skips Connect and Secure.
Extra: Both are deliberate shortcuts, and the model's phases still describe what must be true when they are not skipped.

---

Q: [Networking / Capture] Before trusting a packet capture, what two things should you establish first?
A: The capture point, and what lies beyond it that the capture cannot show.
Extra: A capture shows what passed *that point*, not everything on the wire.

---

Q: [Networking / Capture] A capture on the sender shows an outgoing packet with a wrong checksum. Why might the packet still be fine on the wire?
A: The capture saw it before the network hardware finished filling in the checksum.
Extra: This is one reason a capture is not a perfect record of what was transmitted.

---

Q: [Networking / Capture] The capture shows a packet arriving at the interface. Does that prove the application received it?
A: No, the capture stops at the interface.
Extra: The packet may still be dropped by the firewall, the OS, or a closed port before the application sees it.

---

Q: [Networking / Filters] Contrast a capture filter with a display filter.
A: A capture filter permanently discards what it excludes, while a display filter only hides packets and can be changed.
Extra: The syntaxes differ too: `tcp port 80` for capture and `tcp.port == 80` for display.

---

Q: [Networking / Filters] You see no packets for a host in a capture. Before concluding "nothing was sent", what do you check?
A: Whether a capture filter excluded them.
Extra: A capture filter's effect is permanent, so an absence can be an artifact of how you captured.

---

Q: [Networking / Reading hex] The first IP byte is `0x45`. Where does the TCP header start?
A: At byte 20, because the low nibble is 5 and $5 \times 4 = 20$.
Extra: The nibble counts 32-bit words, so multiply by 4 to get bytes.

---

Q: [Networking / Reading hex] IP total length is 100, IP header is 20, and TCP byte 12 is `0x80`. How big is the TCP payload?
A: 48 bytes: the TCP header is $8 \times 4 = 32$, so $100 - 20 - 32 = 48$.
Extra: Payload = total length − IP header length − TCP header length.

---

Q: [Networking / Reading hex] The destination-port bytes read `01 BB`. What port is that, and why does the order matter?
A: Port 443, because fields are big-endian: $0\text{x}01\text{BB} = 443$.
Extra: Reading it little-endian would give 0xBB01 = 47873, which is wrong.

---

Q: [Networking / Reading hex] Across router hops, what changes in the IP header and what stays the same?
A: Only the TTL and the checksum that covers it change, while addresses, ports, and payload stay the same.
Extra: The exception is a device that deliberately rewrites them, such as NAT.

---

Q: [Networking / Diagnosis] What three categories do you sort a problem report into first?
A: Nothing arrives, the wrong thing arrives, or the right thing arrives late.
Extra: Each category points at different layers and tests, so classifying first prevents random poking.

---

Q: [Networking / Diagnosis] With several suspects, which test should you run first?
A: The cheapest test whose possible outcomes point to different suspects.
Extra: A test whose outcomes all point to the same suspect cannot narrow anything.

---

Q: [Networking / Diagnosis] "Ping works, so the network is fine." Why is that reasoning weak?
A: Ping exercises only basic reachability, and it does not test DNS, ports, TLS, or the application.
Extra: Ping succeeding rules out little. The phases it does not touch remain untested.

---

Q: [Networking / Diagnosis] Why must a diagnostic test follow the same path as the real failing action?
A: A test on a different path (for example ping to an IP versus a browser using a name) can succeed while the real action fails.
Extra: Otherwise its result tells you about a different path, so it does not clear or implicate the real one.

---

Q: [Networking / Diagnosis] What does each test result do to the diagnostic ledger, and how is the phase after a failure recorded?
A: It rules a suspect in, rules one out, or leaves it untested, and phases after the failure stay untested.
Extra: Recording "untested" separately prevents mistaking absence of evidence for health.

---

Q: [Networking / Diagnosis] "Works from here, not from there." What is the method?
A: List everything that differs (client settings, path, time) and test each difference.
Extra: The fault must live in one of the differences, so that list is the search space.

---

Q: [Networking / Diagnosis] When is a network fix actually done?
A: When the original failing action works again.
Extra: A passing side-test only shows that the test works, not that the user's problem is gone.
