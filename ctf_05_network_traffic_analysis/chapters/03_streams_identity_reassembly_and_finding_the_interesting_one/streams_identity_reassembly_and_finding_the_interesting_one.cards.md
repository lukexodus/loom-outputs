---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / TCP stream identity] Why can a 4-tuple alone not safely identify "one TCP connection" across a whole capture?
A: Because the same 4-tuple can be reused by a later, different connection.
Extra: A new SYN with a different ISN on an old tuple marks a new connection, so the tuple names a slot in time, not a unique stream.

---

Q: [Ch03 / TCP stream identity] You need the stream number for a flow in a capture where ports may be reused. Do you match tuples by hand or read `tcp.stream` from the dissector, and why?
A: Read `tcp.stream` from the dissector.
Extra: It separates reused tuples by connection lifecycle, which hand matching cannot do reliably.

---

Q: [Ch03 / TCP sequence numbers] A segment carries 565 bytes of payload and the next relative `seq` is 566, starting from 1. What misconception does this refute?
A: That sequence numbers count packets.
Extra: They count bytes: 1 + 565 = 566, so one big segment advances the number by its length.

---

Q: [Ch03 / TCP sequence numbers] Why do SYN and FIN each advance the sequence space by one even though they carry no payload?
A: Each consumes one sequence number so it can be acknowledged like data.
Extra: This is why the ack after a bare SYN is ISN + 1, and why the first data byte sits at relative `seq` 1.

---

Q: [Ch03 / TCP sequence numbers] How is the `seq` of the next segment in one direction derived from the previous segment?
A: Previous `seq` + previous payload length, plus 1 if SYN or FIN was set.
Extra: This gives the byte-position chain that reassembly relies on to detect gaps and duplicates.

---

Q: [Ch03 / TCP sequence numbers] What does an `ack` value of N tell you about the sender of that ack?
A: It has received everything up to byte N-1 and wants byte N next.
Extra: An ack is the next byte wanted, not the last byte received.

---

Q: [Ch03 / Relative vs raw seq] Relative sequence numbers in the dissector are what operation on the raw values, and what breaks if you forget it when cross-checking raw bytes?
A: Raw minus the ISN of that direction.
Extra: Mixing raw and relative numbers makes offsets look wrong by the ISN, and each direction has its own ISN.

---

Q: [Ch03 / TCP lifecycle] A capture shows an old tuple with a fresh SYN and a different ISN. Is this a retransmission of the old connection or a new one?
A: A new connection.
Extra: A retransmitted SYN keeps the same ISN, and a different ISN means a new sequence space.

---

Q: [Ch03 / Reassembly] What does TCP reassembly reduce to, mechanically?
A: Sort segments by sequence number and drop duplicate bytes.
Extra: TCP numbers bytes, so the original order and content can be rebuilt even when arrival order is scrambled or retransmits occur.

---

Q: [Ch03 / Reassembly] A string you know is in the traffic gets zero hits from a per-packet `frame contains` filter. What should you try next, and why?
A: Follow the stream.
Extra: The string may span segments, and a miss means "not in one frame in that form", not "not in the capture".

---

Q: [Ch03 / Packet vs message] Why is a packet not the same as an application message?
A: A packet is a transport unit, and one message can span several packets or share packets with others.
Extra: Per-packet filters inspect transport units, so they can miss content that exists only at the application level.

---

Q: [Ch03 / Follow stream views] When do you use the `ascii` view of a followed stream versus `raw`?
A: `ascii` for reading, `raw` for evidence or binary content.
Extra: ASCII rendering is lossy for non-printable bytes, so never edit or save evidence from that view.

---

Q: [Ch03 / Debugging garbled output] A followed stream looks like garbage. In what order do you check causes?
A: Direction first, then encoding or encryption, then stop and re-triage.
Extra: A single direction or a wrong view is the cheapest explanation, and it is better to re-triage than sink time into an unproven cipher.

---

Q: [Ch03 / Stream index discipline] Why is it an error to trust a stream index remembered from earlier work or a write-up?
A: An index is only an address valid for one file in one tool run.
Extra: Re-derive it from the conversation table of the capture you actually have open.

---

Q: [Ch03 / UDP streams] How does `udp.stream` decide which datagrams belong together, and what does it ignore?
A: Datagrams sharing a 4-tuple, ignoring direction.
Extra: UDP has no handshake, so the index is purely a tuple grouping rather than a lifecycle.

---

Q: [Ch03 / UDP reassembly] Why can Follow UDP Stream give you only arrival order, and what must you say about your results?
A: UDP has no sequence numbers, so capture order is the only ordering available.
Extra: State this assumption in your notes, because reordering or loss in the original traffic is undetectable.

---

Q: [Ch03 / Ranking streams] In a typical request/reply protocol, what byte pattern is the baseline, and what makes a stream a candidate?
A: Small, balanced bytes in both directions are the baseline, and a strongly one-way stream deviates from it.
Extra: Deviation only flags a candidate, because legitimate services such as telemetry and streaming also produce one-way UDP.

---

Q: [Ch03 / Ranking streams] Why is "highest total bytes" better used to reject streams than to select them?
A: Bulk transfers dominate byte counts but are usually mundane.
Extra: Size is a rejection lens, and the interesting stream is often small or oddly shaped.

---

Q: [Ch03 / UDP length field] Given that `udp.length` is payload plus 8 bytes, what filter value finds datagrams carrying exactly one payload byte?
A: `udp.length == 9`
Extra: The header is 8 bytes, so one payload byte gives 9, which is a quick test for one-byte-per-packet covert channels.

---

Q: [Ch03 / First-bytes classes] Name the classes you sort a stream's first bytes into before choosing a decoder, and why this comes before decoding.
A: Printable ASCII, Base64 charset, hex-as-text, known magic bytes, or none of these.
Extra: Classifying first bytes picks the decoder cheaply and avoids trying every decoder blindly.

---

Q: [Ch03 / Triage drill] Contrast the cold-pcap opening order with jumping straight to Follow Stream. Why is the order hash, `capinfos`, `io,phs`, `conv` better?
A: It records evidence integrity and the capture's shape before you pick a stream.
Extra: Hashing first proves what file you analysed, and `io,phs` and `conv` reveal which protocols and flows exist so you aren't guessing.

---

Q: [Ch03 / Triage drill] Why is following stream 0 "as a sample" a trap?
A: Stream 0 is just the first connection seen and is not representative or ranked by interest.
Extra: Choose a stream by evidence from the conversation table and ranking lenses instead.

---

Q: [Ch03 / Triage drill] A payload reads as noise or markers. What do you check before concluding "nothing here"?
A: Header fields and neighboring streams.
Extra: The signal may live in protocol fields or be split across related flows rather than in the payload bytes.

---

Q: [Ch03 / Drill discipline] At minute 6 of a timed drill you have no candidate. What do you do?
A: Stop and re-triage.
Extra: A fixed cut-off prevents sunk-cost digging into a stream your lenses never supported.

---

Q: [Ch03 / Evidence discipline] What goes on the evidence card before you run any extraction?
A: Stream index, filter used, packet count, and first bytes.
Extra: This makes the extraction reproducible and lets you audit why you chose that stream.

---

Q: [Ch03 / Flag submission] Why is "the string matches `picoCTF{...}`" insufficient to submit a candidate flag?
A: Decoys can pass the format check.
Extra: Confirm the string through the full chain of evidence (right stream, right direction, correct decode) before submitting.

---

Q: [Ch03 / Note-taking] What rule governs what you paste into your notes after running a command?
A: Record only what your terminal actually printed.
Extra: Notes containing unobserved output cannot be verified later and can quietly mislead you.

---

Q: [Ch03 / Transfer] A capture contains a long TCP flow where the flag text is split across several small segments, plus many one-byte UDP datagrams to one port. How do you choose your reassembly method for each?
A: Follow the TCP stream, but for the UDP flow filter on `udp.length` and read the payloads in capture order.
Extra: TCP carries sequence numbers so reassembly is reliable, while UDP has none and arrival order is the best you get.
