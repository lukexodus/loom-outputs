---
deck: Learning::networking
tags: [weave, ch06]
status: draft
---

[Networking Ch6 / Control plane vs data plane]  
Q: Which part of a router builds the forwarding table, and which part uses it for each packet?
A: The control plane builds the table. The data plane only looks up each packet's destination in it.
Extra: Routing protocols run in the control plane, and per-packet forwarding never runs a protocol.

---

[Networking Ch6 / Static vs dynamic routes]  
Q: A link fails at 3 a.m. Why does a static route keep pointing at it while a dynamic route can recover?
A: A static route is typed by a human and never changes by itself. A dynamic route is relearned from routing protocol messages.
Extra: The tradeoff is that dynamic routing adds protocol complexity and transient instability, while static routing is simple but cannot adapt.

---

[Networking Ch6 / Why routers need messages]  
Q: Why must a router rely on routing messages instead of just looking around?
A: It sees only its own links, so everything beyond them must be learned from neighbors.
Extra: This is also why information can be stale: messages move one hop per exchange.

---

[Networking Ch6 / Distance-vector vs link-state]  
Q: Distance-vector and link-state both fill forwarding tables. What does each router *send*, and what does it *compute*?
A: Distance-vector sends its cost estimates to neighbors only and computes with the update rule. Link-state floods its link information to all routers, and each runs Dijkstra on the same map.
Extra: Distance-vector shares results (costs), while link-state shares raw facts (links) and lets each router derive the results.

---

[Networking Ch6 / Distance-vector update rule]  
Q: Router x has neighbors a and b with $c(x,a)=2$, $c(x,b)=4$, $D_a(y)=5$, and $D_b(y)=2$. What is $D_x(y)$ and which neighbor is the next hop?
A: $D_x(y)=\min(2+5,\ 4+2)=6$, via b.
Extra: The rule is $D_x(y)=\min_n\big(c(x,n)+D_n(y)\big)$, so a neighbor with a larger link cost can still win if its onward distance is much smaller.

---

[Networking Ch6 / Cost vs hop count]  
Q: Why can the fewest-links path be the wrong path to forward on?
A: Links differ in cost, so routers must add up costs along each path and choose the lowest total.
Extra: A two-link path over slow or expensive links can lose to a three-link path over fast ones.

---

[Networking Ch6 / Transient loops and blackholes]  
Q: Why can routers briefly create a forwarding loop or blackhole after a topology change?
A: Routers update at different times from stale information, and each decides independently, so their tables temporarily disagree.
Extra: Convergence means every table has stopped changing and agrees, and loops and blackholes can occur before that point.

---

[Networking Ch6 / Misconception: instant routing changes]  
Q: Why is "a routing change takes effect everywhere instantly" wrong?
A: The change spreads as a wave of messages, so routers nearer the change update before distant ones.
Extra: During the wave, tables disagree, which is when loops and blackholes can occur.

---

[Networking Ch6 / TTL and loops]  
Q: A packet is caught in a routing loop. What eventually stops it, and what does the sender usually see?
A: Each router decrements the TTL, and at zero the packet is discarded and an ICMP "time exceeded" message is returned.
Extra: Without this per-hop decrement, a loop would circulate packets indefinitely.

---

[Networking Ch6 / Misconception: routers know the Internet]  
Q: What does a router actually know about the Internet's topology, and how does link-state change that?
A: It knows the best next hop per prefix, not the whole Internet. Under link-state it also has its own operator's map.
Extra: The "whole map" is scoped to one operator's domain, never the global Internet.

---

[Networking Ch6 / BGP path selection]  
Q: Why do BGP paths often follow business relationships rather than geometry?
A: Money drives policy (customer > peer > provider), and policy decides route choice and export rules before path length is considered.
Extra: AS-path length is only a tie-breaker, so BGP does not choose by fewest hops or lowest latency.

---

[Networking Ch6 / BGP economics]  
Q: Why does an AS prefer a route learned from a customer over one learned from a provider?
A: A customer pays it, while a provider is paid by it.
Extra: The same logic shapes export rules, so an AS avoids carrying traffic between two providers for free.

---

[Networking Ch6 / BGP prefixes and hijacks]  
Q: Why can an AS announcing a more-specific prefix attract traffic away from the legitimate origin?
A: Longest-prefix match makes the more-specific route win wherever it spreads, even if the legitimate route is shorter or preferred.
Extra: This is why over-long prefixes are a hijack vector, and it is the case ROA max-length limits address.

---

[Networking Ch6 / RPKI limits]  
Q: RPKI with enforced ROV is deployed. Which BGP attack does it still *not* stop on its own?
A: Route leaks and forged-origin paths, because ROV checks only that the origin AS is authorized for the prefix.
Extra: Protection also depends on other networks enforcing ROV, and by default BGP does not verify ownership at all.

---

[Networking Ch6 / Traceroute and BGP]  
Q: From a traceroute alone, which BGP facts can you *not* determine?
A: ASNs, which announcement was selected, and the business relationships on the path.
Extra: It shows the data path as router addresses, so mapping addresses to ASNs needs outside data.

---

[Networking Ch6 / IPv6 address compression]  
Q: Compress `2001:0db8:0000:0000:0000:ff00:0042:8329`.
A: `2001:db8::ff00:42:8329`
Extra: Drop leading zeros in each group and replace one run of all-zero groups with `::`.

---

[Networking Ch6 / `::` rule]  
Q: Why is `2001:db8::1::2` invalid?
A: `::` may appear only once, because with two of them the number of zero groups each stands for is ambiguous.
Extra: Trailing zeros inside a group also cannot be dropped, so `fe80:1000` is not `fe80:1`.

---

[Networking Ch6 / Fixed IPv6 header]  
Q: Why does a fixed 40-byte base header help routers?
A: Every field is at a known offset, so a router can read it without computing a variable header length.
Extra: Optional features moved to extension headers, keeping the base header simple for the common case.

---

[Networking Ch6 / Dropping the IPv6 checksum]  
Q: Why does removing the IPv6 header checksum save router work?
A: Hop Limit changes at every hop, which would force a checksum recomputation at each one.
Extra: Integrity is left to the link-layer CRC and to transport checksums.

---

[Networking Ch6 / Payload Length]  
Q: In IPv6, what does Payload Length include and exclude?
A: It excludes the 40-byte base header and includes any extension headers plus the upper-layer data.
Extra: A size calculation based on "total packet length" must add 40 bytes back.

---

[Networking Ch6 / Fragmentation and PMTUD]  
Q: Why must an IPv6 source obey ICMPv6 Packet Too Big messages?
A: Routers never fragment IPv6 packets, so the source learns of a too-small link only through that message and must shrink its packets.
Extra: The destination reassembles, and the minimum link MTU is 1280 bytes.

---

[Networking Ch6 / PMTU black hole]  
Q: Small IPv6 requests work but large downloads hang. Which filtering mistake do you suspect first?
A: Filtering of ICMPv6 Packet Too Big messages.
Extra: Large packets are dropped silently and the source never learns to shrink them, so size-probe with fragmentation forbidden to confirm.

---

[Networking Ch6 / No broadcast, NDP]  
Q: Why can IPv6 replace ARP with NS/NA messages sent to a small multicast group?
A: IPv6 has no broadcast, so Neighbor Solicitation goes to the target's solicited-node group (`ff02::1:ff` + the address's last 24 bits), which few hosts join.
Extra: This avoids interrupting every host on the link for each address query.

---

[Networking Ch6 / NDP hop limit 255]  
Q: Why do NDP messages carry a hop limit of 255, and what does receiving 255 prove?
A: Routers decrement the hop limit, so a packet arriving with 255 cannot have crossed a router and the sender is on-link.
Extra: A receiver discards NDP messages with any other value, which blocks off-link spoofing.

---

[Networking Ch6 / SLAAC]  
Q: Why does SLAAC need no address server?
A: The Router Advertisement supplies the prefix and gateway, and the host appends its own interface identifier, then runs DAD.
Extra: DAD (Duplicate Address Detection) checks that no one else already uses the address.

---

[Networking Ch6 / Link-local scope]  
Q: What is a link-local address (`fe80::` + 64-bit identifier) valid for, and what can't it do?
A: It is valid on one link only, so it cannot be routed beyond that link.
Extra: That is why NDP works with link-local addresses, since it never needs to cross a router.

---

[Networking Ch6 / Happy Eyeballs]  
Q: A dual-stack host has broken IPv6. Why do users usually see "slow" instead of "error"?
A: Happy Eyeballs staggers attempts (Resolution Delay 50 ms, Connection Attempt Delay 250 ms), so the IPv4 fallback succeeds after a delay.
Extra: Silent IPv6 loss plus a staggered timer means slow connects, not errors, which hides the break.

---

[Networking Ch6 / ICMPv6 filtering]  
Q: Why is "block all ICMPv6 for security" a mistake?
A: It breaks neighbor discovery, path MTU discovery, and fast failure signals.
Extra: In IPv4, blocking ICMP is often a nuisance, but in IPv6 core functions depend on it.

---

[Networking Ch6 / Diagnosis: start with the host]  
Q: Before blaming the network for a connectivity failure, which command do you run, and what do you read?
A: `ip route get <destination>`, reading `via`, `dev`, and `src`.
Extra: The route is only the plan, so a route existing does not mean traffic works, but a wrong `via`, `dev`, or `src` is a quick local explanation.

---

[Networking Ch6 / Return path]  
Q: The forward path looks fine but no replies arrive. Where do you look next?
A: The return route, inspected from the other end.
Extra: Traceroute shows the forward path only, and each reply is routed independently by the replying router.

---

[Networking Ch6 / Reading traceroute stars]  
Q: A traceroute shows stars at hop 5 but later hops respond. Is hop 5 the failure point?
A: No. Hop 5 is likely just not replying, since a single hop's loss is evidence only if it persists to the final hop.
Extra: If the trace ends in stars, look at the last responding hop and capture at the destination to confirm.

---

[Networking Ch6 / Separate IP families]  
Q: Why does "IPv4 works, so the network is fine" fail as a diagnosis?
A: IPv4 and IPv6 have separate routes, lookups, and filtering, and each uses longest-prefix match independently.
Extra: Fails-in-one-family is a decision trigger: pin each family and compare outputs side by side.
