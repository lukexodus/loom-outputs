---
deck: Learning::networking
tags: [weave, ch08]
status: draft
---

[Ch8 TCP / Service and Header]  
Q: Why does the TCP header carry a data offset field at all, instead of a fixed header size?
A: Options make the header variable-length, so the receiver needs to know where the payload starts.
Extra: Header bytes = 4 × offset, so offset runs 5 to 15, giving a 20 to 60 byte header with at most 40 option bytes.

---

[Ch8 TCP / Service and Header]  
Q: An IP packet has total length 1500, an IP header of 20 bytes, and a TCP data offset of 8. How many payload bytes does the segment carry, and why must it be computed this way?
A: 1500 − 20 − 32 = 1448 bytes.
Extra: TCP stores no payload length of its own, so it is derived from the IP total length minus both headers.

---

[Ch8 TCP / Service and Header]  
Q: An application calls `send()` twice, with 100 bytes then 200 bytes. Why can the receiver's single `recv()` return 300 bytes, or 50 then 250?
A: TCP is a byte stream with no message boundaries, and segment cut points are TCP's choice.
Extra: Applications must frame their own messages, for example with a length prefix or a delimiter.

---

[Ch8 TCP / Service and Header]  
Q: Contrast what TCP guarantees with what it does not: which of ordering, delivery time bounds, message boundaries, and confidentiality does it provide?
A: It provides ordered, reliable delivery with flow and congestion control. It gives no time bounds, no message boundaries, and no security.
Extra: Reliability works by retrying, so delivery has no deadline. Apps needing deadlines add their own timeouts.

---

[Ch8 TCP / Service and Header]  
Q: You decode a TCP header with offset 7 and find option bytes MSS (4) and window scale (3) and then a stop. What cross-check tells you the parse is right?
A: The option bytes, including padding and the end-of-list marker, must total exactly 4 × 7 − 20 = 8.
Extra: Here 4 + 3 + 1 pad (kind 1) = 8. Any mismatch means a misparse.

---

[Ch8 TCP / Service and Header]  
Q: Why must you test TCP flags with a separate mask per bit rather than comparing the flags byte to a single value?
A: Several flags can be set at once, as in SYN+ACK, so equality against one value misses combinations.
Extra: Use `flags & SYN` and `flags & ACK` independently.

---

[Ch8 TCP / Handshake]  
Q: Why does the handshake use exactly three segments, not two or four?
A: Each side's initial sequence number needs a confirmation, and the server's confirm and its own announce merge into one SYN+ACK.
Extra: Two segments would leave the server's ISN unconfirmed. Four would split the SYN+ACK needlessly.

---

[Ch8 TCP / Handshake]  
Q: A client sends SYN with ISN x = 5000. What are the SYN+ACK's ack field and the client's next data seq, and why?
A: The ack is 5001, and the client's first data byte uses seq 5001.
Extra: A SYN occupies one sequence number, so it is confirmed as ISN + 1.

---

[Ch8 TCP / Handshake]  
Q: What specific failure does the third handshake segment prevent?
A: A stale duplicate SYN cannot create a phantom connection, and the server's ISN y gets confirmed by the sender it was addressed to.
Extra: Without the third message the server would commit state on a SYN that may be long dead.

---

[Ch8 TCP / Handshake]  
Q: Why are ISNs chosen unpredictably (clock plus keyed hash) rather than starting at 0?
A: So off-path attackers cannot guess valid sequence numbers, and leftover segments from old connections are not mistaken for new ones.
Extra: ISNs wrap modulo 2^32, and starting at zero would make blind injection and ghost segments easy.

---

[Ch8 TCP / Handshake]  
Q: How do SYN cookies defend against a SYN flood without per-SYN memory?
A: The server encodes the needed state into its ISN y and keeps nothing until a valid ACK returns y + 1.
Extra: A flood fills the half-open queue because each SYN_RECEIVED entry costs memory, so removing the entry removes the attack surface.

---

[Ch8 TCP / Handshake]  
Q: Does a completed three-way handshake authenticate the peer? State what it proves.
A: No. It proves only that the peer can receive at its claimed address.
Extra: Identity is established later in a secure layer, not in TCP.

---

[Ch8 TCP / Handshake]  
Q: A connect attempt yields an immediate `[R.]`, another yields repeating SYNs with no reply. What does each distinguish?
A: The immediate RST means refused: something answered and no one is listening. Silence with retries means a timeout, so nothing replied.
Extra: Refused and timed out are different mechanisms and point to different places to investigate.

---

[Ch8 TCP / Sequence and ACK Arithmetic]  
Q: A segment has seq 1000 and len 100, and the next segment in that direction follows immediately. What is its seq, and what ACK does the receiver send?
A: Next seq is 1100. The receiver ACKs 1100.
Extra: seq counts bytes, not segments. ACK 1100 means bytes up to 1099 arrived unbroken and 1100 is still needed.

---

[Ch8 TCP / Sequence and ACK Arithmetic]  
Q: Bytes 1–100 and 201–300 arrive, but 101–200 is lost. What ACK does the receiver send for the later segment, and why can't it advance?
A: ACK 101, a duplicate.
Extra: ACKs are cumulative, so they cannot advance past a gap. The immediate duplicate ACK is a deliberate signal.

---

[Ch8 TCP / Sequence and ACK Arithmetic]  
Q: Does a bare ACK advance the sender's sequence number, and does PSH mark a message boundary?
A: A bare ACK advances nothing, and PSH is only a hint to deliver promptly, not a boundary.
Extra: Sequence numbers advance only with data, SYN, or FIN.

---

[Ch8 TCP / Closing]  
Q: Why does FIN occupy a sequence number, and what does that prevent?
A: It is ordered after all data, ACKable, and retransmittable, so the stream cannot be silently truncated.
Extra: RST has no such ordering and is not acknowledged, which is why it is an abort and not a close.

---

[Ch8 TCP / Closing]  
Q: Why does TIME_WAIT last 2 × MSL and sit on the active closer?
A: The final ACK may be lost, so the peer's FIN may be retransmitted. Waiting 2 × MSL also lets old segments die before the same 4-tuple is reused.
Extra: The passive closer goes LAST_ACK then CLOSED with no wait, since it sent the last FIN and received the last ACK.

---

[Ch8 TCP / Closing]  
Q: A server restart fails with "address in use" even though the old process exited. What mechanism explains it, and is it a leak?
A: The old active closer's kernel is holding the 4-tuple in TIME_WAIT for 2 × MSL. It is normal, not a leak.
Extra: It becomes a problem only when many TIME_WAIT entries drain a small pool such as ephemeral ports.

---

[Ch8 TCP / Closing]  
Q: Contrast FIN close with RST on in-flight data.
A: FIN is graceful: data already sent is delivered and then the stream ends. RST aborts and discards in-flight data.
Extra: Because streams are independent, FIN gives half-close (four segments, or three when ACK and FIN merge).

---

[Ch8 TCP / Flow Control]  
Q: Where is the sender's right edge, and what does it do at that edge?
A: The edge is ACK + window, and the sender never sends at or past it.
Extra: The window is the receiver's free buffer space, carried in every segment.

---

[Ch8 TCP / Flow Control]  
Q: A slow application stops reading. Trace the chain from there to the sender stalling, and what restarts it.
A: The buffer fills, the advertised window shrinks to 0, and the sender stops new data. When the app reads, a window update (same ACK, larger window) restarts it.
Extra: If that update is lost, a deadlock results, so the sender sends zero-window probes.

---

[Ch8 TCP / Flow Control]  
Q: A link is 100 Mbps with an 80 ms RTT and no window scaling (65,535-byte window). What is the throughput ceiling, and what fixes it?
A: About 65,535 × 8 / 0.08 ≈ 6.5 Mbps. Window scaling fixes it.
Extra: The bandwidth-delay product here is 1 MB. Throughput ≤ W / RTT, so the window must be about the BDP. The scale option is negotiated only in the SYN exchange and allows up to about 1 GiB.

---

[Ch8 TCP / Flow Control]  
Q: Is the advertised window a congestion measure?
A: No. It reports only the receiver's free buffer, and it says nothing about the network path.
Extra: Congestion is limited by the sender's own cwnd, so in flight ≤ min(cwnd, rwnd).

---

[Ch8 TCP / Loss Recovery]  
Q: The first RTT sample is R = 100 ms. What are SRTT, RTTVAR, and RTO (before any minimum floor)?
A: SRTT = 100 ms, RTTVAR = 50 ms, RTO = 100 + 4 × 50 = 300 ms.
Extra: Later samples update RTTVAR using the old SRTT first, then SRTT, then RTO = SRTT + 4·RTTVAR.

---

[Ch8 TCP / Loss Recovery]  
Q: Why does Karn's rule forbid taking an RTT sample from an ACK of a retransmitted segment?
A: The ACK is ambiguous: it could be for the original or the retransmission, so the sample could be wrong by a full RTO.
Extra: Only never-retransmitted segments produce samples.

---

[Ch8 TCP / Loss Recovery]  
Q: Contrast the RTO timer expiring with a third duplicate ACK arriving. How does each change the RTO and the response?
A: A timeout resends and doubles the RTO (the waits follow RTO·2^k). A third duplicate ACK resends the missing bytes at once with no doubling.
Extra: Duplicate ACKs prove later data is still arriving, so the path is alive and backing off would be needlessly slow.

---

[Ch8 TCP / Loss Recovery]  
Q: What does SACK add that the cumulative ACK number cannot express?
A: It reports ranges of bytes received beyond the ACK point, so the sender resends only the actual holes.
Extra: Cumulative ACK says only "everything below N", leaving later successes invisible.

---

[Ch8 TCP / Congestion Control]  
Q: With ssthresh = 8 and cwnd starting at 1 (in segments), what is cwnd across the first six rounds with no loss?
A: 1, 2, 4, 8, 9, 10.
Extra: Double per round below ssthresh (slow start), then +1 per round (congestion avoidance).

---

[Ch8 TCP / Congestion Control]  
Q: Contrast how a sender reacts to three duplicate ACKs versus a timeout.
A: Three duplicate ACKs halve cwnd, since the path is still delivering. A timeout restarts cwnd at 1, since the pipe may be stalled.
Extra: The signal strength differs, so the reaction does too.

---

[Ch8 TCP / Congestion Control]  
Q: Why does AIMD (+1 per round, ÷2 on loss) push competing flows toward fair shares?
A: Additive increase keeps the gap between flows constant, while multiplicative decrease shrinks the gap each time.
Extra: Repeated cycles of both converge the flows toward equal rates.

---

[Ch8 TCP / Congestion Control]  
Q: Why is slow start the main cost for a short transfer?
A: A small transfer finishes while cwnd is still doubling, so it never reaches the link's full rate.
Extra: Its time is a few RTTs and not bandwidth-bound.

---

[Ch8 TCP / Congestion Control]  
Q: Why does a sender not treat every loss as corruption?
A: Loss is usually a full router queue, and the sender cannot tell the difference, so it must assume congestion.
Extra: Retransmitting without slowing would add load and risk congestion collapse.

---

[Ch8 TCP / Queues and Bufferbloat]  
Q: A 1 MB queue sits in front of a 10 Mbps link. How much delay does it add, and what is this called?
A: 1,000,000 × 8 / 10,000,000 = 0.8 s of added RTT, which is bufferbloat.
Extra: RTT = base RTT + queued bytes × 8 / R. It is diagnosed by the change in RTT between idle and loaded.

---

[Ch8 TCP / Queues and Bufferbloat]  
Q: Why does a large buffer plus a loss-based sender (Reno or CUBIC) produce a standing queue?
A: Loss-based senders keep growing cwnd until a loss, and loss needs a full buffer, so a big buffer is kept full.
Extra: Throughput stays high but delay reaches seconds.

---

[Ch8 TCP / Queues and Bufferbloat]  
Q: Why is "more buffering reduces loss, so it's better" wrong?
A: It hides the loss signal and delays it, raising latency while adding no throughput once the link is full.
Extra: A BDP-sized buffer absorbs bursts. Much more mostly adds delay.

---

[Ch8 TCP / Queues and Bufferbloat]  
Q: Contrast how BBR, AQM/ECN, and per-flow queueing (fq_codel) each shorten delay.
A: BBR keeps in flight near the BDP with paced sending. AQM/ECN signals early so queues stay short. fq_codel isolates flows so a ping does not wait behind a bulk transfer.
Extra: ECN needs both ends and the router to cooperate, but marks without discarding data.

---

[Ch8 TCP / Performance Pitfalls]  
Q: What fraction of a 10-byte payload segment is useful, assuming 40 bytes of IP+TCP header, and what is the standard response?
A: 10 / 50 = 20%. Batch small writes, and Nagle holds undersized segments while one is unacknowledged.
Extra: Header cost is per segment, so tiny writes waste most of the bytes sent.

---

[Ch8 TCP / Performance Pitfalls]  
Q: Why do Nagle and delayed ACK together produce a stall of about one timer (40–200 ms) regardless of RTT?
A: Nagle holds the small segment until the earlier one is ACKed, while the receiver delays that ACK waiting for more data or the timer.
Extra: Setting TCP_NODELAY removes the hold but not the cost of tiny segments, so batch first.

---

[Ch8 TCP / Performance Pitfalls]  
Q: After a loss, why does the receiver hold later bytes instead of delivering them early?
A: The stream contract is in-order, so bytes after a hole are buffered and acknowledged, but delivery waits for the hole to fill.
Extra: This is head-of-line blocking, costing about 1 RTT (fast retransmit) or an RTO.

---

[Ch8 TCP / Diagnosis]  
Q: A connect fails in milliseconds in one case and after a long wait with repeating SYNs in another. What does each imply?
A: Milliseconds means a reply came back (RST or ICMP), so look at refusal or the reporting device. A long wait means nothing replied, so test an alternate port or take a second capture to locate where the packets vanish.
Extra: A reply proves a path in both directions. Silence proves only silence.

---

[Ch8 TCP / Diagnosis]  
Q: A connection is up but bytes have stopped. What three ACK-level observations separate the likely causes?
A: `win 0` means a stalled receiving application. Retransmissions with `cwnd:1` mean timeouts and loss. Gaps between tiny writes point to Nagle and delayed ACK.
Extra: Look at the ACK stream, not the data stream.

---

[Ch8 TCP / Diagnosis]  
Q: An RST arrives on an established connection. What must you establish before blaming the server?
A: Who sent it, by checking the source address and TTL.
Extra: A middlebox can forge an RST, so the capture supports claims only about what its vantage point could see.

---

[Ch8 TCP / Diagnosis]  
Q: Why is a successful ping not proof that TCP works?
A: ICMP can pass while the TCP port is filtered, refused, or saturated, so ping proves only reachability for ICMP.
Extra: Some attempts failing while others succeed suggests a saturating pool (SYN backlog, ephemeral ports), not a broken path.

---

[Ch8 TCP / Diagnosis]  
Q: What makes a diagnostic explanation worth stating, beyond "the connection failed"?
A: It names the mechanism and a falsifier: the specific observation that would disprove it.
Extra: A test that cannot embarrass your hypothesis does not discriminate between causes.
