---
deck: Learning::networking
tags: [weave, ch10]
status: draft
---

# [Unverified] This label covers the whole response. The cards draw on your anchors and my recalled protocol knowledge; I did not check them against RFCs or a live system.

# Your last DHCP error trap is cut off ("... brea"), so I did not complete it.


Q: [Ch10 / DHCP initial exchange] Why is a DHCPDISCOVER sent from `0.0.0.0`?
A: The client does not have an address yet.
Extra: It goes from UDP port 68 to `255.255.255.255:67` because the client is broadcasting to find a server.

---

Q: [Ch10 / DHCP lease] A client has received an OFFER but no ACK. Can it use the offered address yet?
A: No. It applies the address only after the ACK.
Extra: An OFFER is a proposal, while the ACK confirms the lease.

---

Q: [Ch10 / DHCP diagnosis] A laptop shows "Wi-Fi connected" but has address `169.254.7.20`. What should you suspect?
A: DHCP failed to give it a lease.
Extra: A working link does not show that configuration was delivered.

---

Q: [Ch10 / DHCP diagnosis] A client capture shows DISCOVERs leaving, but a server capture shows none arriving. Where is the fault?
A: In the path between them.
Extra: Check for a missing relay, the wrong VLAN, or a firewall blocking UDP 67/68.

---

Q: [Ch10 / DHCP relay] Why does a client need a relay to reach a DHCP server on another subnet?
A: Routers do not forward the client's broadcast.
Extra: The relay turns it into a unicast packet addressed to the server.

---

Q: [Ch10 / DHCP relay] What does a nonzero `giaddr` let the server determine about a relayed request?
A: Which subnet the client is on.
Extra: The server uses this to pick a suitable address pool and replies through the relay.

---

Q: [Ch10 / DHCP renewal] How does the REQUEST at $T_1$ differ in delivery from the REQUEST during initial acquisition?
A: At $T_1$ it is unicast from the leased address to the same server. Initially it is broadcast from `0.0.0.0`.
Extra: By $T_1$ the client has a usable address and knows its server.

---

Q: [Ch10 / DHCP renewal] Why does the client switch from unicast to broadcast at $T_2$?
A: The original server has not renewed the lease, so the client asks any available server.
Extra: $T_1$ targets one server, while $T_2$ widens the search before the lease expires.

---

Q: [Ch10 / DHCP options] A host reaches local peers, but off-subnet traffic fails with "Network is unreachable". Which delivered setting should you check first?
A: The default gateway.
Extra: Without a default route, the host has no next hop for off-subnet destinations.

---

Q: [Ch10 / DHCP diagnosis] A host has a plausible address but reaches nothing. What in a DHCP capture would point to a rogue server?
A: OFFERs from two different servers, one of them unexpected.
Extra: Multiple legitimate servers can exist, so two OFFERs alone do not prove one is rogue.

---

Q: [Ch10 / DNS roles] What separates a stub resolver's job from a recursive resolver's job?
A: The stub asks and waits for a final answer. The recursive resolver does the tree walk.
Extra: This lets many clients share the resolver's cache.

---

Q: [Ch10 / DNS hierarchy] Why does no single DNS server need to know every name?
A: The namespace is split into zones, and referrals point to the servers responsible for each part.
Extra: Each administrator maintains only their own piece of the tree.

---

Q: [Ch10 / DNS answers] How does a referral differ from an authoritative answer?
A: A referral says which servers to ask next. An authoritative answer comes from the zone that holds the data.
Extra: An authoritative answer can also say that a name or record type does not exist.

---

Q: [Ch10 / DNS caching] A resolver has the `.com` referral cached but nothing about `example.com`. Which server does it ask first for `www.example.com`?
A: A `.com` TLD server.
Extra: Resolution starts at the deepest point already known, so the root is skipped.

---

Q: [Ch10 / DNS TTL] An A record with TTL 3600 was changed 20 minutes ago. Why might a user still get the old address?
A: Their resolver may still hold an unexpired cached copy.
Extra: A copy cached just before the change can remain usable for nearly the full hour.

---

Q: [Ch10 / DNS name encoding] How does a parser find where one label ends without looking for dots?
A: Each label begins with its length.
Extra: Dots are how people write names, not bytes that separate labels on the wire.

---

Q: [Ch10 / DNS compression] While parsing a name, you read a byte whose top two bits are `11`. What should the parser do?
A: Read it with the next byte as a pointer, then continue the name at that offset.
Extra: A pointer can also follow ordinary labels, and the parser should limit jumps to stop loops.

---

Q: [Ch10 / DNS message] Why does a DNS header carry section counts?
A: They tell the parser how many entries to read in each section.
Extra: No end-of-section marker is needed.

---

Q: [Ch10 / DNS over UDP] Why does a DNS query need an ID?
A: To match an incoming response to the query that is waiting for it.
Extra: UDP does not provide this request-response tracking, so DNS does.

---

Q: [Ch10 / DNS truncation] A UDP response arrives with TC set. What should the resolver do?
A: Retry the query over TCP.
Extra: TCP is a byte stream, so each DNS message gets a 2-byte length prefix.

---

Q: [Ch10 / DNS response codes] How does NXDOMAIN differ from NOERROR with zero answers, when the latter is not a referral?
A: NXDOMAIN means the name does not exist. The other means the name exists but has no record of the requested type.
Extra: For example, a name can have an A record but no AAAA record.

---

Q: [Ch10 / CNAME] `http://www.example.com` resolves through a CNAME to `edge.example.net`. Which name goes in the HTTP `Host` header?
A: `www.example.com`.
Extra: Following a CNAME changes the lookup target, not the URL.

---

Q: [Ch10 / Diagnosis phases] A browser reports "could not resolve host". Why is restarting the web server a poor first step?
A: The failure is in name resolution, before any connection to that server.
Extra: Get an address for the name first, then test the server.

---

Q: [Ch10 / `dig` evidence] What does the `aa` flag tell you that a counting-down TTL does not?
A: The answer came from an authoritative server, not an ordinary cached copy.
Extra: A TTL that drops across repeated queries is evidence of caching.

---

Q: [Ch10 / DNS failures] How does a timeout differ from SERVFAIL as evidence?
A: A timeout means no reply arrived. SERVFAIL means a server replied that it could not complete the query.
Extra: A timeout points you to reachability or a silent server, while SERVFAIL points you to resolution failure behind the reply.

---

Q: [Ch10 / Resolution layers] `dig` returns the right address, but an application connects to an old one. Which OS-path check can expose a local override?
A: `getent hosts NAME` on systems that provide it.
Extra: `dig` skips the hosts file, and applications with their own cache may need a separate check.

---

Q: [Ch10 / Cache flushing] You flush the local DNS cache and still get the old answer. Why does this not rule out stale data?
A: An upstream resolver may still be caching it.
Extra: A local flush does not clear remote caches or edit the hosts file.

---

Q: [Ch10 / Comparing resolvers] A name works on mobile data but fails on office Wi-Fi. What DNS comparison should you make?
A: Ask each network's resolver the same name and record type.
Extra: Different results narrow the problem but can be deliberate, as with split-horizon DNS.

---

Q: [Ch10 / IP-literal test] A request to a server's IP address succeeds. What does this leave untested?
A: Resolution of the server's name.
Extra: It also says nothing about other addresses that the name might return.
