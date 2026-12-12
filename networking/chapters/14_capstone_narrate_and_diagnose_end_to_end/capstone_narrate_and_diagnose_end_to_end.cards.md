---
deck: Learning::networking
tags: [weave, ch14]
status: draft
---

[Ch14 / Narrating the full flow] A host wants to reach a destination IP. Which address does it ARP for if the destination is off-subnet, and why?  
A: The gateway's IP, because the Ethernet frame only needs the next hop's MAC.
Extra: The IP header still carries the final destination. Only the MAC is the router's, since a MAC is valid for one link only.

---

[Ch14 / Narrating the full flow] On-link vs off-subnet: what single operation decides whether to ARP for the destination or the gateway?  
A: AND both the source and destination IPs with the subnet mask and compare the network portions.
Extra: Same network portion means on-link (ARP for the destination). Different means off-subnet (ARP for the gateway).

---

[Ch14 / Narrating the full flow] At every router hop, which header fields change and which stay fixed (excluding NAT)?  
A: Changed: Ethernet header (new MACs), TTL (minus 1), IP checksum. Fixed: IP addresses and ports.
Extra: The TTL change forces the IP checksum to be recomputed, and the new Ethernet header is needed because a MAC only spans one link.

---

[Ch14 / Narrating the full flow] What does NAT rewrite beyond the source IP, and why must it keep a table?  
A: It also rewrites the source port and the transport checksum. The table maps the rewritten tuple back to the inside host so replies can be undone.
Extra: Without the table, a reply to the shared public address would have no way to find the right inside host.

---

[Ch14 / Narrating the full flow] Why is "one pass down the layers" a wrong model of fetching a web page?  
A: The fetch is a chain of dependent conversations (ARP, DNS, TCP, TLS, HTTP), each passing down the stack separately and interleaved.
Extra: Each packet goes down the stack once, but the fetch as a whole needs several different conversations before HTTP can start.

---

[Ch14 / Narrating the full flow] Why is "only the HTTP exchange matters for latency" a trap?  
A: The user's wait starts at Enter, so DNS, TCP, and TLS handshakes all come before the first HTTP byte.
Extra: Count each wait once, in order, and do not count teardown, since the page is already shown by then.

---

[Ch14 / Narrating the full flow] Applying the five narration questions (H, A, R, E, T), what does the "R" ask you to find at a router step?  
A: Rewrites: which fields the step changes (Ethernet header, TTL, checksum, or NAT fields).
Extra: The full set is Headers, Addresses, Rewrites, Evidence, Trips (what could go wrong at this step).

---

[Ch14 / Narrating the full flow] Why can a laptop capture not confirm a NAT rewrite or Wi-Fi retries?  
A: A capture shows only what its capture point sees, and these happen beyond or below it.
Extra: Mark such audit items "?" (invisible from this capture point), not ✗ (wrong) or ∅ (missing).

---

[Ch14 / Latency accounting] Write the cold-fetch latency ledger and say what each term covers.  
A: $T = T_{\text{DNS}} + (h+1)\,\text{RTT} + T_{\text{server}} + (r-1)\,\text{RTT} + t_{\text{last}}$: DNS, handshakes plus the request round trip, server time, extra slow-start flights, and last-byte transmission.
Extra: Here $h$ is the number of handshake round trips and $r$ the number of slow-start flights, so $(r-1)$ counts only the flights beyond the first.

---

[Ch14 / Latency accounting] When is slow start irrelevant to a fetch, and what dominates instead?  
A: When the object fits in the initial window (about 14,600 bytes), so $r = 1$. Then handshake round trips dominate.
Extra: With one flight, the $(r-1)\,\text{RTT}$ term is zero, so only fixed handshake costs remain.

---

[Ch14 / Latency accounting] Why did a 100 kB fetch average under 2% of a 100 Mbit/s link's capacity?  
A: Round trips and the congestion window set the pace, not the link bandwidth.
Extra: Rate is at most window / RTT, so a small window with a long RTT caps throughput well below the link rate.

---

[Ch14 / Latency accounting] Does the number of slow-start flights depend on RTT?  
A: No. It depends only on object size and initial window, via $w_0(2^r - 1) \ge N$.
Extra: RTT scales how long each flight takes, not how many flights are needed.

---

[Ch14 / Latency accounting] Why does shrinking a 300-byte request not speed up a small cold fetch, while removing a round trip does?  
A: The request fits in one packet either way (about 24 µs saved), whereas a round trip costs tens of milliseconds.
Extra: Optimize by counting how many round-trip terms a change touches, since the change touching the most saves the most.

---

[Ch14 / Latency accounting] A user upgrades their link and the 445 ms fetch barely improves. What explains it?  
A: The upgrade only shortened transmission time (about 4 ms of the total). Round trips and propagation dominate.
Extra: Propagation is bounded by distance / speed, so a closer server helps a small cold transfer more than a faster link.

---

[Ch14 / Latency accounting] Does a resumed TLS 1.3 session remove the TLS round trip?  
A: No. It still takes one round trip. Only 0-RTT (with replay risk) or HTTP/3 + 0-RTT removes it.
Extra: Resumption saves the certificate exchange, not the handshake round trip.

---

[Ch14 / Latency accounting] A warm connection is idle, but its congestion window has collapsed. Is it "fast"?  
A: Not necessarily. It can still pay slow-start round trips to regrow the window.
Extra: "Warm" saves handshakes, but it does not guarantee a large window.

---

[Ch14 / Differential diagnosis] An error message says "connection timed out". Why is it wrong to assume the fault is at the transport layer?  
A: The message names where the program gave up, not where the fault lies. A DNS, routing, or filtering fault can produce the same message.
Extra: Write at least two candidate causes at different layers before running any test.

---

[Ch14 / Differential diagnosis] The TCP handshake completes but a large page then hangs, while small pages work. What is the leading hypothesis and the first test?  
A: Size-dependent loss (an MTU / path-MTU problem). Test with a DF-bit probe at increasing packet sizes.
Extra: Handshake packets are tiny, so they succeed even when full-size segments are dropped.

---

[Ch14 / Differential diagnosis] A browser shows a certificate error but the connection is healthy. What should you check first, and why?  
A: The host's clock against the certificate's validity window.
Extra: A wrong clock makes a valid certificate look expired or not yet valid, so the server may be fine.

---

[Ch14 / Differential diagnosis] A page is slow only intermittently. How do you localize the fault?  
A: Take repeated timing samples per phase (DNS, TCP, TLS, HTTP) and see which phase carries the outliers.
Extra: A single sample cannot separate a consistently slow phase from an occasionally slow one.

---

[Ch14 / Differential diagnosis] What makes a diagnostic test "good"?  
A: It gives different results under different hypotheses.
Extra: A test that every hypothesis predicts to pass or fail cannot move your ranking.

---

[Ch14 / Differential diagnosis] A result contradicts your leading hypothesis. What should you do?  
A: Strike it and re-rank the remaining hypotheses, without rescuing it with an extra assumption.
Extra: Adding assumptions to survive a contradiction makes the explanation unfalsifiable.

---

[Ch14 / Differential diagnosis] Why is a fix that works stronger evidence than a plausible story?  
A: A confirmed prediction can only occur if the hypothesis was right, whereas a story can fit many causes.
Extra: Treat the fix as a test whose result is "different under different hypotheses".

---

[Ch14 / Differential diagnosis] You see no ICMP errors in a capture. Why can't you conclude a filter sits at a specific hop?  
A: Filters may drop silently, ICMP may be rate-limited, or the message may never reach your capture point.
Extra: Absence of evidence is only informative if you can show the evidence would have appeared.

---

[Ch14 / Differential diagnosis] Why can't you trust a host-local capture that shows oversized frames or bad checksums?  
A: Offload features (segmentation, checksum) fill in those fields after the capture point, so the capture shows values never sent on the wire.
Extra: Capture on a different device, such as a mirror port, before drawing conclusions.

---

[Ch14 / Layered runbook] What are the four parts of a narrative line in the blank-page retelling?  
A: Needs → Sends → Gets → enables.
Extra: The "gets" of one step is what "enables" the next, which is what makes the chain checkable.

---

[Ch14 / Layered runbook] What columns should a runbook row contain, and why a single "next test"?  
A: Layer, symptom signature, hypotheses, one next test, result → conclusion. One test keeps each step falsifiable and cheap to evaluate.
Extra: Order equal-value tests by cost: read, then capture, then change.

---

[Ch14 / Layered runbook] Why does a halving test strategy beat a checklist for $n$ hypotheses?  
A: Halving needs about $\log_2 n$ tests, while a checklist can need up to about $n$.
Extra: This only works if each test splits the remaining hypotheses roughly in half.

---

[Ch14 / Layered runbook] Why do blind retrieval drafts expose gaps that rereading hides?  
A: Recognition on rereading fills in the seams automatically, while blank-page retrieval fails visibly at a missing link.
Extra: The working artifacts of the final unit are the blind-drafted narrative and runbook, re-tested from a blank page.

---

[Ch14 / Layered runbook] What do the audit marks ✓, ✗, ∅, and ? mean, and which is the trap?  
A: ✓ match, ✗ wrong, ∅ missing, ? invisible from this capture point. The trap is marking ? as ✗ or ∅.
Extra: Whether you can mark something ✓ or ✗ depends on where the capture was taken.

---

[Ch14 / Layered runbook] A cache hit appears for DNS in the capture. Is this an error in the narrative?  
A: No. A cache hit is evidence that the step was already satisfied, so the chain is shorter.
Extra: Cached DNS, cached ARP, and resumed TLS all shorten the chain without breaking it.

---

[Ch14 / Layered runbook] How does HTTP/3 change the runbook's rows?  
A: It replaces the TCP and TLS-over-TCP rows with QUIC, but the hand-off logic (each step's "gets" enables the next) stays.
Extra: The narrative form (Needs → Sends → Gets → enables) is protocol-independent.
