---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / DNS Query Logs] A host connects to an external address, but the logged resolver has no matching query. Why can't you conclude that no name lookup happened?
A: The name may have been resolved through another path, answered from a local cache, or looked up before the period you searched.
Extra: A line exists only if the question reached the logged resolver and logging kept it. A saved or locally supplied address also needs no new query.

---

Q: [Ch3 / DNS Query Logs] A reply is `NOERROR` with zero answer records. How does this differ from `NXDOMAIN`?
A: `NOERROR` with no answers means the name exists but returned no record of the requested type. `NXDOMAIN` means the name does not exist.
Extra: Check the query type, since the same name may return records for another type.

---

Q: [Ch3 / DNS Query Logs] Why should `SERVFAIL` not be counted as evidence that a domain does not exist?
A: It reports that the resolver could not complete the answer, so the name's existence remains unsettled.
Extra: Upstream failures and DNSSEC validation failures can both produce it.

---

Q: [Ch3 / Flow Records] A server in your network shows very large egress to one external client. What should you establish before calling it an upload the server started?
A: Which side initiated the connection.
Extra: Replies to an inbound request leave the server too, so byte direction alone does not show who started the exchange.

---

Q: [Ch3 / Flow Records] A flow log shows 40 rows for one source and destination. Why is this not evidence of 40 attacker actions?
A: Rows are accounting slices: direction and reporting windows can split one connection into many rows.
Extra: Pair mirrored five-tuples that are close in time, and combine window slices, before counting connections.

---

Q: [Ch3 / Flow Records + Beaconing] A single long-lived connection is reported once a minute. What false result can you get by scoring the gaps between its flow rows?
A: A strong beacon-like rhythm that comes from the logger's reporting window.
Extra: Reconstruct connections first, then take gaps between connection start times.

---

Q: [Ch3 / Flow Records] You know which host opened a suspicious connection. What evidence do you need to name the program that sent it?
A: Host evidence that ties the connection to a process.
Extra: This flow row has no process ID, and powering the host off can destroy the live link.

---

Q: [Ch3 / TLS Visibility] A passive sensor sees full TLS 1.2 and TLS 1.3 handshakes. In which can it read the server certificate?
A: In the TLS 1.2 handshake only.
Extra: TLS 1.3 encrypts the certificate. A resumed TLS 1.2 session sends no certificate to read.

---

Q: [Ch3 / TLS Visibility] Why can TLS 1.3 hide the server certificate when TLS 1.2 does not?
A: The client's first message already carries key material, so encryption can begin before the server sends its certificate.
Extra: The ClientHello itself is still readable because no shared secret exists when it is sent.

---

Q: [Ch3 / TLS Visibility] A connection's SNI names a trusted provider. Why is that not proof of the destination?
A: SNI is a claim written by the client about the name it wants.
Extra: Test it against DNS answers, the destination address, and the certificate when visible.

---

Q: [Ch3 / TLS Visibility] A client uses ECH. What does a passive sensor's visible SNI identify?
A: The outer public name of the client-facing server, while the intended inner name stays encrypted.
Extra: Treating the outer name as the real service can group many destinations together.

---

Q: [Ch3 / Detection Logic] You add a second required condition to a rule. What happens to the set of events it can alert on?
A: It stays the same or gets smaller.
Extra: This usually aims to raise precision, but recall falls if real attacks fail the new condition, and precision is not guaranteed to improve.

---

Q: [Ch3 / Client Fingerprinting] A connection matches a fingerprint seen in malware. Why is this a lead rather than a family identification?
A: Legitimate and malicious programs with the same TLS library and settings can produce the same fingerprint.
Extra: When malicious use is rare, even a small share of benign collisions can dominate the alerts.

---

Q: [Ch3 / Client Fingerprinting] A client shuffles its TLS extension order on every connection. How do JA3 and JA4 respond to that change?
A: JA3 can change with each order; JA4 stays the same because it sorts extensions.
Extra: JA4 still changes when the offered set changes or signature algorithms are reordered.

---

Q: [Ch3 / Client Fingerprinting] Why is a client-fingerprint blocklist weak as durable detection?
A: The client controls its offer list and can change it.
Extra: Changing the library or settings can produce a new fingerprint without changing the malware's purpose.

---

Q: [Ch3 / Beaconing] Connection gaps are 58, 59, 60, 62 and 120 seconds. What is the MAD-to-median jitter ratio?
A: About 0.033 (MAD 2 s, median 60 s).
Extra: The one long gap, such as a missed check-in, barely affects this median-based score.

---

Q: [Ch3 / Beaconing] An implant varies its sleep evenly by 30% above and below a fixed interval. About what MAD-to-median ratio do you expect?
A: About 0.15.
Extra: The j/2 approximation assumes evenly spread, two-way jitter; one-sided jitter gives a different ratio.

---

Q: [Ch3 / Beaconing] A source and destination pair has only two connections. What should the beacon detector report?
A: "Not scored", because one gap cannot show how much the timing varies.
Extra: Missing evidence should not be reported as a low-risk result.

---

Q: [Ch3 / Beaconing] A source contacts a destination with very regular timing. What question separates a lead from a verdict?
A: Who scheduled this traffic, and is that expected?
Extra: Updaters, monitors and other legitimate software also run on timers.

---

Q: [Ch3 / DNS Tunneling] Why does sending new data through DNS names tend to defeat resolver caching?
A: Each new chunk creates a new name, so the resolver must forward it toward the parent domain's authoritative server.
Extra: That forwarding is how the data reaches the operator of the domain.

---

Q: [Ch3 / DNS Tunneling] A host cannot connect directly to the internet but can ask the internal resolver for external names. Why can it still send data out?
A: The resolver relays the query to the authoritative server on the host's behalf.
Extra: Blocking direct connections does not close a relayed path.

---

Q: [Ch3 / DNS Tunneling] An attacker shortens labels to avoid a length rule. What cost can another detector observe when the data amount stays the same?
A: More queries are needed, which can raise the count of unique subdomains.
Extra: Slow sending or several parent domains can still keep each counted window below its threshold.

---

Q: [Ch3 / DNS Tunneling] In 100,000 windows, 10 contain tunnels. A rule catches all 10 and falsely flags 0.1% of the rest. What is its approximate precision?
A: About 9% (10 true alerts and about 100 false alerts).
Extra: A low false positive rate can still give low precision when the base rate is tiny.

---

Q: [Ch3 / DNS Tunneling] A capacity estimate says a set of query names could carry 2 MB. Why can't the incident report say that 2 MB was stolen?
A: The estimate is what could fit, not what was actually sent.
Extra: Long unique names can also be legitimate; content or host evidence is needed to say what they carried.

---

Q: [Ch3 / Volume Detection] An uploader splits one large transfer into many small connections. What order of operations keeps a byte-threshold rule effective?
A: Sum bytes across the group and window first, then apply the threshold.
Extra: Spreading the transfer across windows or destinations can still evade the grouping.

---

Q: [Ch3 / Destination Rarity] Why can grouping by parent domain hide an attacker's new storage bucket?
A: The bucket inherits the popular provider's history and no longer looks rare.
Extra: Score the exact destination name when the bucket appears in the visible hostname.

---

Q: [Ch3 / Destination Rarity] All buckets at a provider share one visible server name. What baseline can still expose an unusual upload?
A: The sending host's own history of traffic to that service.
Extra: Rarity cannot distinguish recipients that the network evidence does not name.

---

Q: [Ch3 / Exfiltration] A host uploads far more than it downloads to a rare destination. Why is this still not proof of theft?
A: Flow records show data movement, not its content, authorization or responsible process.
Extra: A new backup service can look the same; confirm with host, identity and ownership evidence.

---

Q: [Ch3 / Evidence Quality] You can ingest a large new log source. What property decides whether it adds detection signal, beyond its volume?
A: It holds relevant fields that can be joined to other evidence or compared with a baseline.
Extra: Unjoined, irrelevant events add cost and noise without sharpening the question.

---

Q: [Ch3 / Containment] A live host appears to be sending stolen credentials out. Why isolate it instead of powering it off first?
A: Isolation can stop the traffic while preserving volatile evidence about the connection and process.
Extra: Isolation does not invalidate credentials already taken, so revoke those too.
