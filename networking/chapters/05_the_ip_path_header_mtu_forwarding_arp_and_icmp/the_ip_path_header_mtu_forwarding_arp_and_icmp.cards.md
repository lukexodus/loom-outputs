---
deck: Learning::networking
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / IPv4 header] Why must a receiver compute the payload start from IHL instead of assuming 20 bytes?
A: IHL × 4 gives the real header length, which can be up to 60 bytes when options are present.
Extra: Assuming 20 bytes would read option bytes as transport data.

---

Q: [Ch05 / IPv4 header] A frame has trailing padding after the IP payload. Which field tells IP where the packet ends?
A: Total length. The receiver truncates the packet to it and ignores the padding.
Extra: The link layer pads short frames to the minimum size, so frame length is not packet length.

---

Q: [Ch05 / IPv4 header] First byte of an IP header is `0x46`. What header length does that imply, and what does it say about the payload offset?
A: IHL = 6, so the header is 24 bytes (4 bytes of options) and the payload starts at offset 24.
Extra: High nibble `>> 4` is the version (4); low nibble `& 0x0F` is IHL; header bytes = IHL × 4.

---

Q: [Ch05 / IPv4 header] How is the protocol byte analogous to EtherType?
A: Both are demultiplexers one layer apart. EtherType hands the frame payload to IP, and protocol hands the IP payload to ICMP, TCP, or UDP.
Extra: Each layer carries a "who gets my payload" tag for the layer above it.

---

Q: [Ch05 / TTL & checksum] Why does every TTL decrement force a header checksum change?
A: The checksum covers the whole IP header, TTL included, so changing TTL invalidates the old value.
Extra: The router must refresh it, or the next hop's verification will fail.

---

Q: [Ch05 / TTL & checksum] How do you verify that a header dump is intact?
A: Add all 16-bit words including the checksum field, fold the carries, and expect `FFFF`.
Extra: The sender stores the ones' complement of the sum, so a correct header sums to all ones.

---

Q: [Ch05 / TTL & checksum] Why must the checksum field be zeroed when *computing* a new checksum, but not when *verifying* one?
A: When computing, the field is the output, so a stale value would pollute the sum. When verifying, the stored value is part of the sum and the expected total is `FFFF`.
Extra: Forgetting to zero it, or forgetting to fold, are the classic computation bugs.

---

Q: [Ch05 / TTL & checksum] A packet arrives with a valid IP header checksum but corrupted payload bytes. Does IP notice?
A: No. The IP checksum covers only the header. TCP/UDP checksums or the link FCS catch payload damage.
Extra: Believing the IP checksum protects data is a standard trap.

---

Q: [Ch05 / TTL & checksum] Why do captures taken on the sending host often show "bad checksum" on outgoing packets?
A: The capture sees the packet before the NIC fills in the checksum (offload), so the stored value is not final yet.
Extra: Judge checksums from a capture on the receiving side or on the wire.

---

Q: [Ch05 / TTL & checksum] Comparing captures on both sides of a plain router, which IP-layer fields differ?
A: Only TTL and the header checksum, plus the link-layer header below IP.
Extra: Addresses, protocol, total length, and payload are invariant across a plain router hop.

---

Q: [Ch05 / TTL & checksum] Why does IP carry a TTL, and is it a time measure?
A: It is a hop budget, decremented at each router, so looping packets die instead of circulating forever. It is not seconds.
Extra: Reaching 0 triggers a drop plus an ICMP time-exceeded message to the source.

---

Q: [Ch05 / Fragmentation] Why can only the destination reassemble fragments?
A: Fragments are independent packets that may take different paths and arrive out of order, so only the final host sees them all.
Extra: Reassembly keys on identification, fragment offset, and the MF flag.

---

Q: [Ch05 / Fragmentation] A datagram with a 3980-byte payload crosses a 1500-byte MTU link with a 20-byte header. What is the fragment offset field of the second fragment?
A: 185. The first fragment carries 1480 payload bytes, and 1480 ÷ 8 = 185.
Extra: Offsets count 8-byte units, so every non-last fragment's payload must be a multiple of 8.

---

Q: [Ch05 / Fragmentation] A router re-fragments a fragment that already had MF = 1. What is MF on the last piece it produces?
A: Still 1, because more data from the original datagram follows.
Extra: MF = 0 belongs only to the final piece of the whole datagram.

---

Q: [Ch05 / Fragmentation] Why does fragmentation make loss worse?
A: Losing any one fragment loses the whole datagram, and the receiver discards the partial set when its reassembly timer expires.
Extra: The sender must retransmit the entire datagram, not just the missing slice.

---

Q: [Ch05 / Fragmentation] Why can a port-based filter misjudge non-first fragments?
A: Only the offset-0 fragment contains the transport header, so later fragments carry no port numbers to match.
Extra: Stateless filters need reassembly or fragment-specific rules.

---

Q: [Ch05 / Path MTU discovery] How does DF = 1 lead the sender to the path MTU?
A: A router that can't fit the packet drops it and returns ICMP "fragmentation needed" with the MTU that would fit. The sender then shrinks its packets.
Extra: Path MTU is the minimum link MTU along the path.

---

Q: [Ch05 / Path MTU discovery] A firewall drops "fragmentation needed" messages. What symptom appears, and why?
A: Small packets work but large transfers hang, because the sender never learns to shrink and keeps resending the same oversized size.
Extra: This is a PMTU black hole. The handshake succeeds, then bulk data stalls.

---

Q: [Ch05 / Next-hop selection] Routes: `10.0.0.0/8 via A` and `10.1.0.0/16 via B`. Destination is `10.1.2.3`. Which wins?
A: B. The longest matching prefix wins regardless of table order.
Extra: The longer prefix is nested inside the shorter one, so it is the narrower and more specific route.

---

Q: [Ch05 / Next-hop selection] Why does the default route always match yet always lose to other matches?
A: It is the zero-length prefix: no bits are compared, so it matches everything, but length 0 is the least specific.
Extra: In C, `mask = ~0 << (32 - len)` is undefined at len 0, so special-case it.

---

Q: [Ch05 / Next-hop selection] The chosen route has no gateway. Who is the next hop?
A: The destination itself, which is on-link, so the host ARPs for the destination directly.
Extra: A route with a gateway makes the gateway the next hop instead.

---

Q: [Ch05 / Next-hop selection] For an off-subnet destination, which address is the IP destination and which is the frame's destination MAC?
A: The IP destination is the remote server. The destination MAC belongs to the gateway.
Extra: IP addresses are end-to-end, while MAC addresses are hop-by-hop.

---

Q: [Ch05 / Next-hop selection] Why must a gateway address lie inside a directly connected subnet?
A: The host must resolve the gateway's MAC on a local link to build the frame. An off-link gateway can't be reached that way.
Extra: This is why a mistyped gateway makes everything off-subnet fail while local traffic still works.

---

Q: [Ch05 / ARP] Why is an ARP request broadcast but the reply unicast?
A: The requester doesn't know the target's MAC, so it must broadcast. The request carries the requester's MAC, so the target can reply directly.
Extra: The request itself contains sender IP/MAC, which lets the target cache the requester too.

---

Q: [Ch05 / ARP] Why does ARP never cross a router?
A: ARP uses link-layer broadcast, which stays on one link, and it only resolves the next hop on that link.
Extra: Each hop does its own ARP for its own next hop.

---

Q: [Ch05 / ARP] A host sends repeated ARP requests for a *remote* server's IP and gets no replies. What misconfiguration is likely?
A: The netmask is too wide (or the gateway is missing), so the host believes the remote address is on-link and ARPs for it directly.
Extra: It should ARP for the gateway. The neighbor cache would show `INCOMPLETE` or `FAILED` for the server's IP.

---

Q: [Ch05 / ARP] A neighbor cache entry for one IP keeps flipping between two MACs. What should you suspect?
A: A duplicate IP address, with two machines answering ARP (often visible as gratuitous ARPs).
Extra: Whichever answer arrived last wins in the cache, so connectivity flaps.

---

Q: [Ch05 / ARP] What distinguishes a gratuitous ARP from an ordinary request/reply?
A: It is unsolicited, with sender IP equal to target IP, used to announce or update an IP→MAC mapping.
Extra: Common after failover or IP changes, and it is also what duplicate-IP conflicts look like.

---

Q: [Ch05 / ARP] Why doesn't a cache entry prove the neighbor is reachable right now?
A: It records a past answer. Learned entries expire, and the device may have changed or gone away.
Extra: Only static entries are permanent.

---

Q: [Ch05 / Router forwarding] Why must a router rebuild the link header on every forward?
A: The old MACs belonged to the previous link. The new frame needs the egress interface's source MAC and the next hop's destination MAC, and the FCS must be recomputed.
Extra: The IP header is changed only in TTL and checksum.

---

Q: [Ch05 / Router forwarding] What is the split between data plane and control plane for the routing table?
A: The data plane only reads the table to forward packets. The control plane (routing protocols, configuration) writes it.
Extra: This separation lets per-packet forwarding run fast without table updates interfering.

---

Q: [Ch05 / Router forwarding] A router drops packets because its egress queue is full. Why might the source hear nothing?
A: Tail drop is usually silent, with no ICMP message sent.
Extra: Silence from a router is therefore not evidence that no drop occurred.

---

Q: [Ch05 / Router forwarding] You see both drops and late arrivals on a single egress path. What should you suspect first?
A: A congested queue on that egress, not a broken router.
Extra: Buffering causes delay, then overflow causes drops.

---

Q: [Ch05 / ICMP] Why do ICMP error messages include the original IP header plus the first 8 payload bytes?
A: It lets the source match the error to the right flow or socket, since the TCP/UDP port numbers fall within those 8 bytes.
Extra: Errors are sent to the source address of the offending packet.

---

Q: [Ch05 / ICMP] How does traceroute learn the address of router *n*?
A: It sends a probe with TTL = n. The probe expires at router n, which returns ICMP time exceeded from its own address.
Extra: The trace ends when the destination itself answers, with an echo reply or a port unreachable.

---

Q: [Ch05 / ICMP] A traceroute row shows `* * *`. Does that mean the packet was dropped at that hop?
A: No. It means no message came back, which can be rate limiting, filtering, or a broken return path.
Extra: If later hops answer, the probes clearly passed through the silent hop.

---

Q: [Ch05 / ICMP] Ping to a server gets no reply. What can you conclude?
A: Very little. ICMP may be filtered or rate-limited, or the return path may be broken. Confirm with a capture at the target or a different protocol.
Extra: No reply is negative evidence only, and it doesn't show the server is down.

---

Q: [Ch05 / ICMP] Ping succeeds but the application fails. Why isn't that a contradiction?
A: An echo reply proves only layers 1 to 3 at the target's IP layer. Ports, firewalls, the application, and large-packet MTU problems remain untested.
Extra: Small echo packets also don't exercise path MTU.

---

Q: [Ch05 / Diagnosis] Why diagnose in the order config → gateway → ARP → route → path → MTU?
A: It goes from the cheapest local checks outward, and an earlier failure masks later ones, so each step rules out a layer before the next.
Extra: Chasing MTU while the gateway's ARP entry is `FAILED` wastes effort.

---

Q: [Ch05 / Diagnosis] You get "destination unreachable" from your own address versus from a router. Where do you look in each case?
A: From your own address, look at the local decision (no route) or local link. From a router, start your investigation at that router.
Extra: The source address of the ICMP error tells you who made the decision.

---

Q: [Ch05 / Diagnosis] `ip route get X` shows no `via`. What does it tell you?
A: The host treats X as on-link and will ARP for X directly.
Extra: If X is actually remote, suspect a wrong mask or a missing gateway.

---

Q: [Ch05 / Diagnosis] Small requests work but large transfers stall. What is the leading hypothesis and a quick test?
A: An MTU / PMTUD black hole. Test with DF-set pings of increasing size to find where they stop working.
Extra: Filtered "fragmentation needed" messages are the usual cause.

---

Q: [Ch05 / Diagnosis] Why does silence on a ping not prove the forward path is broken?
A: Every reply is forwarded independently of its request, so the forward path can work while the return path fails.
Extra: Silence leaves several causes alive, including filtering and asymmetric routing.

---

Q: [Ch05 / End-to-end] Before the first TCP SYN to a remote server leaves a host, what do IP and ARP do?
A: IP picks the route and gateway, then looks up the gateway's MAC in the neighbor table, using ARP if it's missing. The frame carries the server's IP and the gateway's MAC.
Extra: Every later packet in the connection repeats the lookup, usually served from cache.
