---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Display filter grammar] (Why) Why does `!(http.host == "X")` alone also match DNS and ARP packets?
A: Those packets have no `http.host` field, so the comparison is false, and negating a false comparison gives true.
Extra: An absent field makes every comparison false, so any negated test matches all packets without the field. This is why you bound it with `http.request and`.

---

Q: [Ch02 / Display filter grammar] (Contrast) To exclude traffic involving host X, which is the safe form: `ip.addr != X` or `!(ip.addr == X)`?
A: `!(ip.addr == X)`.
Extra: `ip.addr` exists twice per packet (src and dst), so `!=` can pass on the *other* address and still let X's packets through. The negated `==` is a true exclusion.

---

Q: [Ch02 / Display filter grammar] (Transfer) The task says "find requests that carry a cookie". Write the filter.
A: `http.cookie` (a bare field name, or `http.request and http.cookie` to bound it to requests).
Extra: A bare field name is an existence test and needs no value. `http.cookie != ""` is the wrong habit.

---

Q: [Ch02 / Display filter grammar] (Contrast) How do you search for the word "admin" in a field regardless of case?
A: `matches "(?i)admin"`, because `contains` is case-sensitive.
Extra: Using `contains "admin"` silently misses "Admin" and "ADMIN", and the result is a believable zero.

---

Q: [Ch02 / Display filter grammar] (Boundary) Why is `frame contains "S"` a poor way to find *requests* containing S?
A: It matches any frame containing S, so responses, and non-HTTP packets too, are hits.
Extra: Restrict with `http.request and ...` or a request-specific field, and the filter then says what you mean.

---

Q: [Ch02 / Display filter grammar] (Causal) A filter and its negation, `F` and `!F`, are run on the same capture. Why must their hit counts sum to the total packet count?
A: Every packet either satisfies F or does not, so the two sets partition the capture exactly.
Extra: This is what makes `count(F) + count(!F) = count(all)` a free sanity check on your syntax.

---

Q: [Ch02 / Display filter grammar] (Causal) Why can `A and B` never return more packets than `A`?
A: `and` only narrows. Every packet that matches both also matches A.
Extra: If `A and B` returns more than `A`, suspect a typo, a missing parenthesis around an `or`, or a different file.

---

Q: [Ch02 / Display filter grammar] (Transfer) Predict, before running it, the count for "HTTP requests to any host other than X containing S". Let R = `http.request and frame contains "S"`. How?
A: `count(R) − count(R and http.host == "X")`.
Extra: Because a filter and its negation partition the set, the negated filter must equal the remainder. If the actual run disagrees with the prediction, your syntax or field is wrong.

---

Q: [Ch02 / Display filter grammar] (Decision) A filter returns 0 hits twice in a row and you did not predict that. What's your next move?
A: Stop editing and verify the field name: `tshark -G fields | awk -F'\t' '$3=="name"'`.
Extra: Repeated unpredicted zeros usually mean a misspelled or nonexistent field, not an empty capture. Check syntax and field name before concluding there was no traffic.

---

Q: [Ch02 / Display filter grammar] (Boundary) Why is "0 hits" not evidence of "no such traffic"?
A: A zero can come from bad syntax, a wrong field name, a case mismatch, or a wrong assumption about the protocol.
Extra: Only after the filter is shown to be valid (for example by a prediction that matched on a simpler variant) does a 0 carry information.

---

Q: [Ch02 / BPF capture filters] (Contrast) You type `ip.src == 1.2.3.4` into tcpdump and get a syntax error. Why?
A: That's display-filter syntax, and tcpdump takes BPF, a different language. The BPF equivalent is `host 1.2.3.4`.
Extra: A parse error means you're in the wrong language, not that your logic is wrong.

---

Q: [Ch02 / BPF capture filters] (Causal) Why can't BPF express `http.host == "example.com"`?
A: BPF compiles to byte-offset comparisons and has no notion of protocol meaning.
Extra: Anything application-level needs a dissector, so use a display filter.

---

Q: [Ch02 / BPF capture filters] (Causal) Why is a display filter slower than a BPF filter over a big file?
A: A display filter runs after dissection, so every packet must be fully parsed first. BPF discards by raw bytes before that cost.
Extra: The trade is speed for protocol awareness.

---

Q: [Ch02 / BPF capture filters] (Decision) You have a multi-GB pcap and only care about one host on one port. BPF or display filter first?
A: BPF, for example `host H and port P`, written to a smaller file.
Extra: Shrink by address or port with BPF, then use display filters on the small file for protocol-aware work.

---

Q: [Ch02 / BPF capture filters] (Boundary) After you filter a pcap into a new file, what happens to the original's hash?
A: It doesn't change, because filtering writes a subset to a new file and never edits the original.
Extra: This is why you hash first and treat the original as read-only evidence.

---

Q: [Ch02 / BPF capture filters] (Transfer) A BPF prefilter like `tcp and port 8080` returns an empty file. What do you re-triage?
A: The assumed port or transport. The service may be on another port or on UDP.
Extra: An empty prefilter means the assumption was wrong, not that the capture is empty. Widen first, for example to `host H`.

---

Q: [Ch02 / Stack-counting pipelines] (Decision) You face a lot of one protocol and no single stream stands out. What technique?
A: Stack-count a low-cardinality field: extract it with `-T fields -e`, then `sort | uniq -c | sort -n`.
Extra: The rare values at the end of the distribution are often the planted or anomalous ones.

---

Q: [Ch02 / Stack-counting pipelines] (Causal) Why must you `sort` before `uniq -c`?
A: `uniq` only collapses *adjacent* duplicates, so unsorted input gives fragmented, wrong counts.
Extra: The full pipeline is `tshark -n -r F -Y 'field' -T fields -e field | sort | uniq -c | sort -n | head`.

---

Q: [Ch02 / Stack-counting pipelines] (Contrast) In the output of `sort -n`, where do the rare values appear, and which command shows them?
A: At the top of the output, so use `head`, not `tail`.
Extra: "Tail of the distribution" is statistical language, not the `tail` command. Ascending numeric sort puts the smallest counts first.

---

Q: [Ch02 / Stack-counting pipelines] (Causal) Why do you decode a suspicious value from the unsorted copy, not from the counted output?
A: Counting and sorting destroy packet order, and order often matters for reassembling a payload.
Extra: Use the counts to find *which* value is odd, then go back to the original file in capture order.

---

Q: [Ch02 / Stack-counting pipelines] (Error trap) Your stack count has a large blank bucket at the top. What caused it and what's the fix?
A: You used `-e field` without a `-Y` existence test, so packets lacking the field emit empty lines. Add `-Y 'field'`.
Extra: Every packet is printed by default, and a missing field prints as blank.

---

Q: [Ch02 / Stack-counting pipelines] (Boundary) Why is "the most common value is the interesting one" a trap in stack counting?
A: Common values are usually normal baseline, and the anomaly is typically rare.
Extra: This is the frequency assumption. Look at the low end of the sorted counts as well as the top.

---

Q: [Ch02 / Stack-counting pipelines] (Decision) Stack counts come back flat after 20 minutes. What now?
A: Re-triage: pick a different field, protocol, or hypothesis rather than keep tuning this one.
Extra: Flat counts mean no field here separates signal from noise, so a timebox keeps you from sinking time.

---

Q: [Ch02 / Timed drill] (Decision) A small pcap has unknown content. What's your first filter and how do you widen it?
A: Count all packets first, then widen with `tcp.len > 0` to see only packets that carry payload.
Extra: This strips handshakes and ACKs, which are noise when you're hunting content.

---

Q: [Ch02 / Timed drill] (Error trap) An exact `contains "flag{..."` search returns 0 on a file you believe holds the flag. What do you suspect first?
A: Spacing or encoding in the payload, not an empty file.
Extra: Grepping for the flag prefix doesn't always work, because the data may be split with whitespace, encoded, or otherwise transformed.

---

Q: [Ch02 / Timed drill] (Error trap) Why is "my filter returned packets" not enough to trust the result?
A: Returning packets only shows it matched something, so compare the count against your prediction.
Extra: A filter can be valid and still select the wrong set. Only the matched prediction confirms intent.

---

Q: [Ch02 / Timed drill] (Contrast) For extracting payload bytes with tshark, why use `-e tcp.payload` rather than `-e data`?
A: `tcp.payload` is a real field name for the TCP payload, and `data` isn't a reliable stand-in.
Extra: When a field extraction comes back empty, check the name with `tshark -G fields`.

---

Q: [Ch02 / Timed drill] (Decision) You've been editing the same filter for over 5 minutes with no progress. What do you do?
A: Switch to stack-counting a low-cardinality field.
Extra: Tweaking is a sunk-cost loop, while counting gives new information about what's in the file.

---

Q: [Ch02 / Timed drill] (Decision) Before submitting a candidate string from a capture, what do you do?
A: Validate it against the known flag format.
Extra: A string that matches the format has passed a cheap, independent check, while one that doesn't is probably decoy or partial.

---

Q: [Ch02 / Timed drill] (Causal) Why can a display filter alone not recover a flag that's split across several packets?
A: A filter evaluates one packet at a time, so no filter can see content spread across packets.
Extra: The next chapter covers joining packets, for example by reassembling the stream.
