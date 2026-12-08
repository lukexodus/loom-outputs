---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / tshark pipeline] Why can a tshark extraction pipeline "succeed" while producing nothing?
A: The shell only sees the exit status, and a filter that matches zero packets is a valid result for tshark, so it exits 0.
Extra: This is why every pipeline needs a row-count data check on top of the exit code.

---

Q: [Ch07 / tshark pipeline] Why does a failing tshark upstream of `sort | awk` go unnoticed without `set -o pipefail`?
A: By default the pipeline's exit status is that of the last command only, so a later stage succeeding masks the earlier failure.
Extra: `pipefail` makes any stage's non-zero exit the pipeline's exit.

---

Q: [Ch07 / tshark pipeline] Why do `-n` and `LC_ALL=C` belong in a pipeline meant to give byte-identical output?
A: `-n` stops name resolution from varying with the environment, and `LC_ALL=C` fixes locale-dependent sorting and formatting in downstream tools.
Extra: Pinned tshark version and a hashed pcap complete the invariant. Drop any one and the output can differ between machines.

---

Q: [Ch07 / Tool choice] You know which field carries the data and need to extract it repeatably. tshark `-Y`/`-T fields -e` or Scapy?
A: tshark. The field is known and the extraction is a fixed filter-plus-column operation.
Extra: Reach for Scapy only when you need branching per packet, not when the shell line merely gets long.

---

Q: [Ch07 / Tool choice] You need different handling per packet. Why switch to Scapy instead of extending the shell pipeline?
A: Branching logic in a long pipeline becomes unreadable and hard to verify, while Scapy gives you code with guards and counters.
Extra: Boundary: if one field and one filter suffice, Scapy is unnecessary overhead.

---

Q: [Ch07 / Hash verification] Your script's output is textually identical to the tshark output but the hashes differ by one byte. What is the likeliest cause?
A: A trailing newline added by `print` or `awk END`.
Extra: Choose a newline convention deliberately and hash exactly the bytes you saved.

---

Q: [Ch07 / tshark pipeline] Why is copying an IP or frame number from a writeup an error trap?
A: The literal came from the writer's capture and may not match yours, so it encodes someone else's accident.
Extra: Count or derive it from your own pcap, or record it under `Assumes:`.

---

Q: [Ch07 / Scapy guards] Scapy raises `IndexError: Layer [X] not found`. What is the correct fix?
A: Add `if X not in pkt: continue` before the access.
Extra: Wrapping it in `try/except` hides the missing layer and masks real bugs.

---

Q: [Ch07 / Scapy guards] How do `UDP in pkt` and `pkt[UDP]` differ when the packet has no UDP layer?
A: `UDP in pkt` returns `False`; `pkt[UDP]` raises `IndexError`.
Extra: Use the membership test as the guard and the subscript only after it passes.

---

Q: [Ch07 / Scapy guards] After a successful `UDP in pkt` guard, why do you still need `DNS in pkt` before reading DNS fields?
A: UDP being present does not mean the payload was dissected as DNS, for example because of another service or a truncated packet.
Extra: Every deeper layer needs its own guard.

---

Q: [Ch07 / Scapy guards] Your layer guard skips far more packets than you expected. What is the first suspect, and how do you confirm it?
A: Truncated packets (captured length below original length). Compare your handled count with `tshark -Y ... | wc -l`.
Extra: Truncation removes the upper layers, so Scapy cannot dissect what the capture never kept.

---

Q: [Ch07 / Scapy guards] Why print both `total` and the handled count?
A: Two numbers expose a guard that silently skips everything, which otherwise looks the same as "no data."
Extra: Pair them with a second count from `tshark` so you are not trusting your own script alone.

---

Q: [Ch07 / Scapy guards] When do you use `PcapReader` instead of `rdpcap`?
A: Use `PcapReader` for captures of unknown size because it streams packets. Use `rdpcap` only for small files you need to index or loop over repeatedly.
Extra: `rdpcap` loads the whole file into memory.

---

Q: [Ch07 / Scapy guards] Why is `except Exception: pass` around parsing code especially harmful here?
A: It turns a typo or real bug into an apparent "no data" result.
Extra: A guard states the expected absence; a blanket except hides unexpected failures.

---

Q: [Ch07 / Stream reassembly] How do you compute a byte's stream offset from its raw TCP sequence number?
A: `offset = (seq − (ISN + 1)) mod 2^32`, so offset 0 corresponds to Wireshark's relative seq 1.
Extra: The SYN consumes one sequence number, so the first data byte is at ISN + 1.

---

Q: [Ch07 / Stream reassembly] Why must you keep one segment list per sender?
A: Each direction has its own independent sequence space, so mixing them interleaves unrelated byte streams.
Extra: Reassemble client-to-server and server-to-client separately.

---

Q: [Ch07 / Stream reassembly] Why does concatenating payloads in capture order give wrong output?
A: Capture order reflects arrival, not stream position, so retransmissions duplicate bytes and reordering scrambles them.
Extra: Order by offset and skip only bytes already delivered.

---

Q: [Ch07 / Stream reassembly] Under what condition may a segment be skipped during reassembly?
A: Only if all of its bytes lie below next-expected.
Extra: A partially overlapping segment still carries new bytes beyond next-expected, so skipping it loses data.

---

Q: [Ch07 / Stream reassembly] Why is `tshark -e tcp.payload` a flawed oracle for checking reassembly?
A: It dumps per-segment payload, which still contains retransmitted bytes, so it is not the reassembled stream.
Extra: Run `| head` first to learn its raw layout before parsing it.

---

Q: [Ch07 / Stream reassembly] Why trim payload by `ip.len` instead of taking everything after the TCP header?
A: Short frames carry Ethernet padding after the IP datagram, and taking the rest of the frame lets that padding in as fake data.
Extra: Payload length is `ip.len` minus the IP and TCP header lengths.

---

Q: [Ch07 / Stream reassembly] Your reassembly hash mismatches the oracle. What do you check before editing code?
A: `tcp.analysis.flags` on that stream.
Extra: Retransmissions or out-of-order segments explain a mismatch more cheaply than a code bug does.

---

Q: [Ch07 / Stream reassembly] Why does a naive method matching on a clean stream not prove your reassembly works?
A: A clean stream has no retransmissions or reordering, so naive and correct methods agree trivially.
Extra: Test on a stream that tshark flags as having retransmissions.

---

Q: [Ch07 / Extractor structure] What is the difference in meaning between exit 2 and exit 3 in the extractor?
A: Exit 2 means the capture does not fit the assumptions and needs re-triage. Exit 3 means the extractor or the expected artifact kind needs fixing.
Extra: Exit 0 means the artifact passed its checks. Any non-zero exit leaves no output file.

---

Q: [Ch07 / Extractor structure] Why put the assertion before the write to disk rather than after?
A: So a failed check leaves no artifact behind, which keeps "exit 0" meaning "artifact verified."
Extra: A stale or bad file left on disk looks like success to the next step.

---

Q: [Ch07 / Extractor structure] Why test an extractor on one capture that should pass and one that should fail?
A: A script run on a single passing capture cannot show that its checks reject bad input or that nothing is hard-coded to that capture.
Extra: A second capture is what kills the "it printed the right thing once" belief.

---

Q: [Ch07 / Extractor structure] A number in your script came from looking at one capture. What are your two options?
A: Replace it with something derived from the data, or declare it in `Assumes:`.
Extra: Hard-coded stream numbers encode one capture's accident and break silently on the next.

---

Q: [Ch07 / Extractor structure] A printable-ratio check on the extracted bytes passes. Why is that not enough to call it the flag?
A: The ratio only checks shape; the flag format must be checked separately.
Extra: Text that looks right can still be the wrong artifact.

---

Q: [Ch07 / Blank-file drill] Every packet's payload is identical but one header value varies across packets. Where is the data likely hidden?
A: In the varying header field, so extract that field per packet instead of reassembling payload.
Extra: This is the header-field covert-channel family from ch06.it01.

---

Q: [Ch07 / Blank-file drill] Your output looks right but the hash mismatches. In what order do you suspect causes?
A: Markers, then newline, then order.
Extra: Markers and newline are the cheapest to check, and ordering takes the longest to debug.

---

Q: [Ch07 / Blank-file drill] Why is `% 1000` not a safe general decoding rule?
A: It fit one capture's encoding, and a general rule must come from the data instead of a remembered constant.
Extra: Treat any remembered decode constant as an assumption to verify per capture.

---

Q: [Ch07 / Blank-file drill] It is minute 10 of the drill and you have no output. What do you do?
A: Switch to the tshark fallback and write a one-line note of the blocked step.
Extra: The note makes the next re-run target the actual blocker rather than re-reading old scripts.

---

Q: [Ch07 / Blank-file drill] Why hash the bytes you saved rather than the string you printed?
A: The saved file may differ from the printed text in newline or encoding, and the hash must verify what is actually on disk.
Extra: Combined with reading endpoints from your own capture, this keeps the check tied to your artifact.

---

Q: [Ch07 / Blank-file drill] Why is "it printed a flag" not verification?
A: Printing shows only that some code path ran, while verification needs the hash match and the flag-format check against a second source.
Extra: A wrong ordering or a stray newline can still print flag-shaped text.
