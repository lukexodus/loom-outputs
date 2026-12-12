## Teach-back: the layered runbook

### Advance Organizer

**Where you are.** This is the last unit (97 of 97). For 96 units you studied one layer at a time. Two recent units gave you the tools for this one. ch14.it02 taught you to add up the waiting time of each phase of a fetch. ch14.it03 taught you differential diagnosis: list the competing explanations, then run the test whose result separates them.

**The problem.** Reading about each layer is different from producing the whole picture under pressure. When a page fails to load, nobody hands you a chapter. You have a terminal and a symptom. This unit has you build three things:

- **A narrative.** A one-page story of what happens to the bytes during one fetch of an HTTPS page, from typing the address to the connection closing. You write it *from memory*, with no notes or course pages open.
- **A runbook.** A *runbook* is a short written procedure an operator follows when something breaks. Yours is a table: for each layer, the symptom you would see, the single next test, and what each result means.
- **A blind-recall audit.** You compare both documents against a real packet capture, mark every difference, and fix at least three.

**Defaults used here:** a Linux laptop on home Wi-Fi, TLS 1.3, nothing cached (a *cold* fetch), fetching `https://example.org/`. You need paper, a timer, and a terminal.

> [!question] Entry Prediction  
> Set a timer for 10 minutes and close every note. On a blank page, write 6 to 10 numbered lines telling the story of one cold HTTPS fetch. Each line should say who sends what to whom.
>
> Then predict before reading further. Which kind of line are you more likely to get wrong or leave out: a line *inside* one layer (for example "TCP sends a SYN"), or a *hand-off between* layers (for example "X must finish before Y can start")? Name the one hand-off you expect to forget.

> [!check]- Answer & Why  
> Hand-offs are the usual casualty. Each earlier unit practiced one layer at a time, so facts inside a layer have been retrieved repeatedly. A dependency between layers, such as "no DNS frame can be built until the gateway's MAC address is known", was usually stated once in passing.
>
> Rereading hides this. The text supplies each hand-off and it feels obvious. A blank page supplies nothing, so the seams show. Typical omissions are ARP before the first DNS packet, the TLS handshake before any HTTP bytes exist, and what the router rewrites. Your own draft is the real evidence, and the audit below will test your prediction against it.

### Concrete-to-Abstract Model

#### Concrete: one cold fetch, as the laptop's capture shows it

The capture below was taken on the laptop's Wi-Fi interface. The timings are invented but internally consistent, and the router also acts as the DNS forwarder, as many home routers do. The server address `203.0.113.10` is a documentation address.

| # | t (ms) | What the laptop sees | Layer doing the work |
| --- | --- | --- | --- |
| 1 | 0.0 | ARP broadcast: who has 192.168.1.1? | link and neighbor |
| 2 | 2.1 | ARP reply: 192.168.1.1 is at the router's MAC | link and neighbor |
| 3 | 2.2 | DNS query for `example.org` (UDP port 53) | name |
| 4 | 34.8 | DNS answer: `203.0.113.10` | name |
| 5 | 35.0 | TCP SYN to port 443 | transport |
| 6 | 77.1 | TCP SYN-ACK | transport |
| 7 | 77.2 | TCP ACK | transport |
| 8 | 77.5 | TLS ClientHello (SNI, key share, ALPN) | security |
| 9 | 120.3 | ServerHello, then encrypted server flight | security |
| 10 | 120.9 | Client Finished, then encrypted request | security, application |
| 11 | 165.0 | Encrypted response begins | application |
| 12 | 167.0 | close_notify, then FIN | security, transport |

**Reading the clock (ch14.it02).** There are four long waits:

- DNS: 32.6 ms
- TCP handshake: 42.1 ms
- TLS: 42.8 ms
- HTTP request and response: 44.1 ms

Together they total 161.6 ms of the 167 ms, about 97%. Transmission delay is tiny by comparison. A 1500-byte packet is 12,000 bits, and at 100 Mbit/s that takes $12{,}000 / 10^8 = 0.12$ ms. A cold fetch costs roughly the number of round trips times the RTT (round-trip time).

#### Representational: the hand-off chain

```mermaid
flowchart TD
    A["1 Application: curl parses URL, picks port 443"] --> B["2 Name: hosts file, stub cache, then resolver. Needs a UDP datagram to port 53"]
    B --> C["3 Link and IP: resolver is on-link, need its MAC, ARP if neighbor cache misses"]
    C --> D["4 DNS answer arrives: one address for the host (1 round trip)"]
    D --> E["5 TCP: SYN, SYN-ACK, ACK gives an open connection (1 round trip)"]
    E --> F["6 TLS 1.3: hellos, shared keys, server authenticated, Finished (1 round trip)"]
    F --> G["7 HTTP: encrypted request out, response back (1 round trip)"]
    G --> H["8 Close: close_notify, FIN, closer waits in TIME_WAIT"]
```

#### Abstract: the invariant

Every arrow is a hand-off. Step $k$ cannot start until the layer below has delivered what step $k$ needs: an address, a MAC, an open connection, or shared keys. This is the ch01.it06 skeleton (resolve, connect, secure, request, respond, close) at full resolution. Each "sends" step is also the ch09.it03 transmit path: bytes are copied into a kernel buffer, headers are prepended in place, and the link header is added last.

Write each narrative line in this shape:

**Needs** (input from below) → **Sends** (bytes, and which headers) → **Gets** (result) → *enables* (the next step).

This gives a diagnostic rule. A failure at step $k$ looks like "steps $k+1$ onward never start". The runbook's job is to find the first step whose "gets" is missing.

### Worked → Faded Practice + Misconception Repair

#### Worked example: auditing someone else's blind draft

A learner wrote this with no notes:

1. curl looks up example.org with DNS.
2. It opens a TCP connection (SYN, SYN-ACK, ACK).
3. It sends GET /.
4. TLS encrypts it.
5. Server replies 200.
6. Connection closes.

The audit marks each line against the capture: ✓ matches, ✗ wrong, ∅ missing, ? cannot be seen from this capture point.

| Draft line | Mark | Evidence and cause | Fix |
| --- | --- | --- | --- |
| 1 DNS | ✓ and ∅ | Packets 3 and 4 match. Packets 1 and 2 (ARP) are absent from the draft. The DNS frame cannot be built without the next hop's MAC. | Add "Needs router MAC → ARP → Gets MAC → enables the DNS frame". |
| 2 TCP | ✓ and ∅ | Packets 5 to 7 match. The draft has no cost: this step waited 42.1 ms. | Add the round-trip count to every phase. |
| 3 and 4 | ✗ | TLS (8 to 10) comes before the request. "TLS encrypts it" skips key agreement and server authentication. | Reorder. TLS *enables* HTTP because the request bytes are protected inside records. |
| 5 "200" | ? | Packet 11 is encrypted. A status code is not visible here. | Mark as "invisible at this capture point". Use `curl -v` to see it. |
| 6 close | ✓ and ∅ | The draft omits close_notify before FIN. | Add the TLS alert, then the TCP close. |
| (none) | ? | The source address `192.168.1.23` is private. The router's rewrite (NAT) happens after this capture point. | Add "router rewrites source address and port", marked as invisible here. |

The audit found four real fixes: ARP, TLS order and purpose, round-trip accounting, and close_notify. The last row shows that a gap can be a limit of the capture point rather than an error.

**The fix step matters.** The learner does not copy the corrected line. They close the page and rewrite the line from memory. Copying is rereading, and only retrieval strengthens recall.

#### Worked example: one gap becomes one runbook row

The ARP gap becomes a row with five parts: layer, symptom signature, next test, and what each result means.

| Layer | Symptom signature | Hypotheses | Next test (one) | Result → conclusion |
| --- | --- | --- | --- | --- |
| Link and neighbor | Lookups time out. The capture shows repeated "who has 192.168.1.1?" and no reply. | Not associated or wrong VLAN; gateway down; cable fault | `ip neigh show 192.168.1.1` | `INCOMPLETE` or `FAILED` → nobody answers at the link layer, so work downward. `REACHABLE` or `STALE` with a MAC → the link works, so look upward. |

The test is read-only, and either result removes half the hypotheses. That is the quality to aim for in every row.

> [!question] Faded step: complete the TLS row  
> Symptom: TCP connects (SYN-ACK seen), then `curl -v` hangs at "Client hello". The capture shows the ClientHello sent again at about 1 s and 2 s, and no ServerHello.
>
> (a) Name three hypotheses. (b) State the single question to answer first. (c) Say what each answer implies.

> [!check]- Answer & Why  
> **(a)** Hypotheses:
>
> - A large packet is dropped on the path (an MTU black hole, where the ICMP "fragmentation needed" message never arrives).
> - A middlebox silently drops this traffic on policy.
> - The server's TCP stack accepted the data but the TLS application above it is stuck.
>
> **(b)** First question: *were the retransmitted ClientHello segments acknowledged at the TCP level?* The capture already contains the answer, so it costs nothing.
>
> **(c)**
>
> - **ACKed, but no ServerHello.** TCP delivered the bytes, so the fault is above TCP, in the server's TLS or application. The path is cleared.
> - **No ACK at all**, even though the SYN and SYN-ACK worked. Something drops data-carrying packets. Split next by size: `ping -M do -s 1472 203.0.113.10` sends a 1500-byte packet with the DF bit set. If that fails while smaller sizes pass, suspect MTU. If it passes, suspect a content or policy drop.
>
> This is the course's cross-layer signature "MTU black hole to stalled TLS hello". The handshake worked because SYNs are tiny. The first large packet is where the path fails.

#### Misconception repair

**"Rereading my notes is the same as narrating from memory."** The worked audit refutes this. Each of the four gaps would have felt familiar on rereading ("ARP, of course"). Recognition passes while recall fails. Fluency is a feeling, not evidence. If a gap disappears when you glance at the notes, it was a recall gap, and only retrieval closes it.

**"A good runbook lists every possible check."** A checklist of 16 equally likely hypotheses can take up to about 16 tests. If each test cleanly halves the remaining hypotheses, you need about $\log_2 16 = 4$ tests. So each row should hold the *most discriminating next test*, not all tests. When two tests split equally, run the cheaper one first: reading a counter, then a capture, then changing something. A negative result counts as evidence too, because it removes a branch.

#### Your turn at full scale

1. **Blind draft.** Narrative and runbook, 20 minutes, no notes. Cover at least these layers: link and neighbor, IP and route, name, transport, TLS, HTTP.
2. **Capture.** Find your interface name with `ip link`, then run these in two terminals:

   

   ```
   sudo tcpdump -i wlan0 -w fetch.pcap

   resolvectl flush-caches
   sudo ip neigh flush all
   curl -v https://example.org/ -o /dev/null
   ```

   Stop tcpdump with Ctrl-C. The flush commands assume Linux with systemd-resolved. On other systems skip them. A cache hit is itself a finding.
3. **Read.** Run `tshark -r fetch.pcap -t r -Y 'arp || dns || tcp.port == 443'`. The `curl -v` output shows the decrypted headers that mark the "?" rows. Packet 9's certificate is encrypted in TLS 1.3, so use `openssl s_client -connect example.org:443 -servername example.org` to see it.
4. **Mark** each of your lines ✓, ✗, ∅, or ?.
5. **Fix** at least three gaps by rewriting from memory.
6. **Re-blind** one week later on a fresh page.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Your draft says "ARP happens after DNS." The capture shows ARP first. Explain causally why the first DNS packet cannot leave before ARP completes, using the transmit path from ch09.it03.

> [!check]- Answer & Why  
> The DNS request is a UDP datagram addressed to the resolver at `192.168.1.1`. The IP layer does a route lookup and finds the resolver on-link, so the next hop is the resolver itself. The link header needs the next hop's destination MAC address. The neighbor cache has no entry, so the packet is held while an ARP broadcast asks for the MAC.
>
> Headers are prepended in place, with the link header last, and it cannot be filled in without the MAC. This is the "needs → provides" edge: no MAC means no frame, so no DNS packet.

> [!question] Novel application  
> The site now offers HTTP/3, which runs over QUIC. QUIC uses UDP and includes TLS 1.3 in its handshake. Which lines of your narrative disappear or change? Which runbook rows change? What new failure signature appears? Estimate the cold-fetch saving using this unit's numbers.

> [!check]- Answer & Why  
> **Narrative.** The separate TCP handshake (packets 5 to 7) disappears for that connection. QUIC runs over UDP port 443, and its first round trip does both transport setup and the TLS 1.3 key exchange. The cold path is DNS, one handshake round trip, and one request round trip. That is three waits instead of four, so about 42 ms is saved in this example.
>
> **Runbook.** Replace the TCP rows with QUIC rows, and capture with `udp port 443`. Reliability and loss recovery now live inside QUIC, not in the kernel's TCP.
>
> **New signature.** A firewall or middlebox that blocks or quickly times out UDP 443 produces a pause followed by a fallback to HTTP/2 over TCP. The symptom is "first attempt slow, then fine". UDP mappings often age out sooner than TCP's.
>
> **Discovery.** Browsers typically learn that a site supports HTTP/3 from an `Alt-Svc` response header or a DNS HTTPS record, so a first-ever visit often still runs over TCP.
>
> The hand-off method is unchanged: find the step whose "gets" is missing.

### Retention Anchors

**Core primitives**

- Narrative line = **Needs → Sends → Gets → enables**.
- Runbook row = **layer, symptom signature, hypotheses, one next test, result → conclusion**.
- Audit marks: ✓ match, ✗ wrong, ∅ missing, ? invisible from this capture point.

**Causal edges**

- Step $k+1$ cannot start until step $k$ delivers its "gets": MAC → frame → DNS answer → address → TCP → keys → HTTP.
- Cold-fetch time is roughly the number of round trips times the RTT, because small packets have negligible transmission delay.
- Recognition on rereading hides seam gaps. Blind retrieval exposes them.
- A test that halves the hypotheses needs about $\log_2 n$ tests. A checklist can need about $n$.

**Boundary conditions**

- What you can mark ✓ or ✗ depends on the capture point. NAT, Wi-Fi retries, and TLS 1.3 certificates are invisible on a plain laptop capture.
- Cached steps (DNS, ARP) and resumed TLS shorten the chain. A cache hit is evidence, not an error.
- HTTP/3 replaces the TCP and TLS-over-TCP rows but keeps the hand-off logic.
- Equal-value tests are ordered by cost: read, then capture, then change.

This is the final unit. The curriculum ends here, and the working artifacts are your blind-drafted narrative and runbook, re-tested from a blank page.
