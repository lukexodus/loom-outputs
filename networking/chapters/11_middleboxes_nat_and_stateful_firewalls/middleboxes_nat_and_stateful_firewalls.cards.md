---
deck: Learning::networking
tags: [weave, ch11]
status: draft
---

Q: [Ch11 / NAT] Why must a NAT router rewrite the source *port*, and not just the source IP, when many inside hosts share one public address?
A: Every reply comes back addressed to the same public IP, so the public port is the only thing that tells the router which inside host a reply belongs to.
Extra: The table row remembers inside IP:port ↔ public port, so the inbound lookup can choose exactly one host.

---

Q: [Ch11 / NAT] Why does an outbound packet with a private source address need the edge router to substitute its public address?
A: A private address has no route back across the Internet, so the reply would never reach the sender.
Extra: Substituting a routable public address makes the reply come back to the router, which then undoes the rewrite.

---

Q: [Ch11 / NAT] What does a NAT router use as the key when an inbound packet arrives, and what does it then rewrite?
A: It looks up (protocol, public port) in the translation table and rewrites the destination to the stored inside IP:port.
Extra: The row also records the remote peer, which a stricter router can use to check that the sender matches.

---

Q: [Ch11 / NAT] A host on the Internet sends a packet to your NAT router's public IP on a port you never used. Why is it not delivered to any inside host?
A: No table row and no forward rule exist, so the router has no inside host to choose and does not deliver it inside.
Extra: This is a side effect of missing state, not a deliberate policy decision.

---

Q: [Ch11 / NAT] FTP's control connection works through NAT, but its data connection fails. What is the underlying cause?
A: NAT edits headers but not payload, so the inside host's private address and port, typed inside the FTP control data, reach the server unchanged.
Extra: The server then tries to connect to an address that is unreachable or wrong.

---

Q: [Ch11 / NAT] Why must the protocol be part of the NAT table key, not just the port number?
A: TCP and UDP have separate port spaces, so TCP 5000 and UDP 5000 are different flows that could belong to different hosts.
Extra: A key without the protocol could map a reply to the wrong inside host.

---

Q: [Ch11 / NAT] Ping has no ports. What does a NAT router use to tell apart ICMP echo replies for different inside hosts?
A: The ICMP echo identifier field takes the place of the port in the table row.
Extra: The router rewrites the identifier the way it rewrites a port for TCP or UDP.

---

Q: [Ch11 / NAT] Why must a NAT router recompute the TCP/UDP checksum after rewriting an address or port?
A: The TCP/UDP checksum covers the pseudo-header, which includes the IP addresses, as well as the ports, so any rewrite invalidates it.
Extra: The IP header checksum also changes, because the address changed and TTL was decremented.

---

Q: [Ch11 / NAT] Earlier we said addresses and ports "stay the same per hop." Why is a NAT router the intended exception to that rule?
A: Ordinary routers only forward, but a NAT router deliberately rewrites addresses and ports to multiplex many private hosts onto one public address.
Extra: This is why a capture on one side of a NAT never matches the other side by address alone.

---

Q: [Ch11 / NAT] You want to run a game server at home, but your ISP uses CGNAT. Why can't you fix it with a port-forward on your own router?
A: The carrier's NAT sits upstream and is not yours to configure, so inbound connections hit a carrier router with no mapping to your home.
Extra: A shared public address also means thousands of customers split a budget of about $2^{16}$ ports per protocol.

---

Q: [Ch11 / NAT vs security] A colleague says, "We're behind NAT, so we don't need a firewall." What is the flaw in this reasoning?
A: NAT's blocking is a side effect of having no row or rule to choose an inside host, not a policy. Port mappings, forwards, or loose sender matching can still let traffic in.
Extra: Deliberate allow-or-block rules belong in a stateful firewall.

---

Q: [Ch11 / NAT] Why is NAT normally unnecessary with IPv6?
A: IPv6 has enough addresses for every host to have its own globally routable address, so there is no shortage to multiplex around.
Extra: Filtering still matters, but it is a firewall job rather than an address-translation job.

---

Q: [Ch11 / Firewalls] What is the core difference between a stateless filter and a stateful tracker?
A: A stateless filter judges each packet alone from its header fields, while a stateful tracker also asks whether a remembered flow explains the packet.
Extra: The extra question is what lets one outbound ACCEPT cover the replies.

---

Q: [Ch11 / Firewalls] Why doesn't return traffic need its own allow rule in a stateful firewall?
A: The outbound NEW packet that was ACCEPTed created a connection-tracking entry, which makes the reply match in reverse as ESTABLISHED.
Extra: The state does the work that a separate inbound rule would otherwise do.

---

Q: [Ch11 / Firewalls] An admin adds a rule allowing inbound packets from source port 443 "for replies." Why is that a mistake with a stateful firewall in place?
A: It reopens the stateless hole, because any outside host can set its source port to 443 and have unsolicited packets accepted.
Extra: Matching on tracked state ties acceptance to a flow that began inside.

---

Q: [Ch11 / Firewalls] How does default deny cause a packet that starts from the outside to be dropped?
A: With no entry, the packet is labeled NEW. No allow rule matches an outside-originated NEW packet, so it falls through to default deny.
Extra: The label is decided by whether a remembered flow exists, not by the packet's contents.

---

Q: [Ch11 / Firewalls] Why does a connection-tracking entry need an expiry timer?
A: UDP never closes, and a TCP peer can vanish without sending a FIN or RST, so without a timer, dead entries would pile up forever.
Extra: Every packet in either direction resets it, so $t_{expire} = t_{last} + T$.

---

Q: [Ch11 / Firewalls] An SSH session sits idle past the firewall's timeout, and both endpoints still believe it is open. What happens when you type next?
A: The entry has expired, so the packets no longer match a flow and are treated as NEW and dropped. The connection stalls until something refreshes or recreates the state.
Extra: Keepalives shorter than the timeout prevent this.

---

Q: [Ch11 / Firewalls] A broad `ACCEPT` rule sits above a specific `DROP` rule, and the specific traffic still gets through. Why?
A: Rules are read top to bottom and the first match wins, so the broad rule shadows the specific one below it.
Extra: The fix is to put the specific rules above the broad ones.

---

Q: [Ch11 / Firewalls] A firewall DROPs a connection attempt, while another REJECTs it. How do they differ for the client?
A: DROP gives a slow timeout with no response. REJECT gives an immediate failure such as "Connection refused".
Extra: The timing is a diagnostic clue: an instant refusal may not come from the server at all.

---

Q: [Ch11 / Firewalls] Why can a stateful firewall let an ICMP error back in when a stateless filter would drop it?
A: The error is RELATED: it quotes a packet from a flow the tracker remembers, so the flow explains it.
Extra: A stateless filter sees only an unsolicited ICMP packet with no context.

---

Q: [Ch11 / Diagnosis] A flow fails across a middlebox. Why capture on both sides before drawing conclusions?
A: A single capture can't show whether a packet was dropped, rewritten, or created by the middlebox. Only comparing the two sides separates those cases.
Extra: A packet on only one side was either dropped or created in between.

---

Q: [Ch11 / Diagnosis] When comparing captures on both sides of a NAT, why match packets by sequence number (`tcpdump -nS`) and not by address?
A: NAT rewrites the addresses and ports, so they differ across the two sides, but TCP sequence numbers pass through unchanged.
Extra: The `-S` flag keeps absolute sequence numbers so they are comparable across captures.

---

Q: [Ch11 / Diagnosis] A client gets a RST faster than the ping time to the server. What should you suspect?
A: A closer device injected the RST, because the real server could not have answered that quickly.
Extra: Confirm with the far-side capture: if the server never saw the SYN, the middlebox produced the reset.

---

Q: [Ch11 / Diagnosis] A connection works for a while, then dies after being idle. What is the first thing to compare?
A: Compare the idle gap with the middlebox's timeout for that flow type.
Extra: If the gap exceeds the timeout, the entry expired and later packets stopped matching.

---

Q: [Ch11 / Diagnosis] A reply is visible at the far side of a middlebox but never reaches the near side. Which cause should you check for?
A: Asymmetric routing, where the reply takes a different path that bypasses the device that holds the flow's state.
Extra: A stateful device only trusts flows it saw begin, so a reply routed around it fails.

---

Q: [Ch11 / Diagnosis] The server's log is empty, so an engineer concludes the client never sent anything. Why is this an error trap?
A: A middlebox may have dropped, rejected, or answered the packets before they reached the server, so an empty log doesn't prove the client was silent.
Extra: Check the client-side and far-side captures to see where the packets stopped.

---

Q: [Ch11 / Diagnosis] A client reports "Connection refused." Why shouldn't you conclude the server rejected it?
A: A firewall or other device in the path can send REJECT or an injected RST, so the timing and the far-side capture are needed to attribute the refusal.
Extra: An instant refusal that never appears in the server-side capture points to the middlebox.

---

Q: [Ch11 / Diagnosis] A packet shows up in capture A but not in capture B. Before blaming the middlebox, what should you verify about the capture itself?
A: That capture B kept up, meaning no dropped packets at the capture host or interface.
Extra: A missing packet at B is only evidence of a middlebox drop if the capture was complete.
