## Chapter 14 Synthesis: Capstone: Narrate and Diagnose End to End

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Dependency chain<br/>Needs, Sends, Gets"] --> B["Blank-page narrative<br/>MAC, DNS, TCP, TLS, HTTP"]
    B --> C["Addressing per step<br/>MAC = next hop, IP = destination"]
    B --> D["Latency ledger<br/>each wait counted once"]
    B --> E["Expected evidence<br/>per step and capture point"]
    D --> F["Round-trip bound or<br/>bandwidth bound?"]
    C --> G["Layered runbook<br/>symptom signature per layer"]
    E --> G
    D -->|"per-phase timing shows the outlier"| G
    F -->|"picks the fix that matters"| K
    G --> H["Two or more hypotheses<br/>across layers"]
    H --> I["One discriminating test<br/>cheapest first"]
    I -->|"result contradicts"| H
    I -->|"result supports"| K["Conclusion, fix,<br/>confirm the prediction"]
    B --> L["Teach-back audit<br/>match, wrong, missing, invisible"]
    L -->|"gaps to re-draft blind"| B
    K -->|"update symptom signatures"| G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **ARP for destination** vs **ARP for gateway** | Destination is on-link (same network after masking) | Destination is off-subnet | You expect an ARP for a remote server that never appears |
| **MAC address** vs **IP address** | Naming the next hop on this link; rewritten at every router | Naming the end host; unchanged except at NAT | The router's IP ends up as the packet's destination |
| **Round-trip bound** vs **bandwidth bound** | Object fits in a few window flights | Object is near or above the bandwidth-delay product | You buy a faster link and the small fetch barely changes |
| **Cold** vs **warm** connection | No DNS cache, connection, or TLS session exists | State can be reused | You charge handshakes that did not happen, or forget a collapsed window |
| **Resumed TLS 1.3** vs **0-RTT** | You need replay protection for the request; still 1 round trip | The request is safe to replay | A non-idempotent action may execute twice |
| **Layer in the error message** vs **layer of the fault** | Recording where the program gave up | Naming the cause, only after a test | You tune TLS when packets are being dropped by size |
| **Size probe** vs **repeated phase timing** | Small exchanges work and large ones hang | Slowness comes and goes | A single sample or a small ping reports "all fine" |
| **Missing (∅)** vs **invisible (?)** | A step was skipped or should have appeared and did not | This capture point could never show it | You invent a fault from evidence you could not have seen |
| **Discriminating test** vs **confirming test** | Hypotheses predict different results | You have a leading cause and apply its fix to check the prediction | You run a test that every hypothesis passes and call it proof |
| **TCP + TLS** vs **HTTP/3** | Capture shows a TCP handshake, then TLS | Capture shows QUIC over UDP | You report a "missing SYN" on a healthy fetch |

### Interleaved Practice Set

> [!question] 1. The 452 millisecond fetch  
> Your laptop is `192.168.1.20/24`. Its gateway and DNS resolver are both `192.168.1.1`. The server is `203.0.113.10`. All caches are cold.
>
> - DNS round trip: 20 ms
> - RTT to server: 80 ms
> - TLS version: 1.2
> - Server processing: 30 ms
> - Object: 40,000 bytes, MSS 1,460 bytes, initial window 10 segments
> - Last-flight transmission time: 2 ms on a 100 Mbit/s link
>
> (a) How many ARP exchanges are needed, and what destination MAC and IP does the TCP SYN carry?  
> (b) Compute the total fetch time.  
> (c) Rank these changes: a 1 Gbit/s link, TLS 1.3, a server with 20 ms RTT.

> [!check]- Answer & Why  
> **(a)** One ARP exchange, for `192.168.1.1`. The resolver is on-link, so you ARP for it directly. The server is off-subnet, so the SYN goes to the gateway, which is the same device and already cached. The SYN has the router's MAC as destination and `203.0.113.10` as destination IP.
>
> **(b)** The object needs $\lceil 40000 / 1460 \rceil = 28$ segments. From $10(2^r - 1) \ge 28$, $r = 2$. TCP (1) plus TLS 1.2 (2) gives $h = 3$.
>
> $$
> T = 20 + (3+1)(80) + 30 + (2-1)(80) + 2 = 452 \text{ ms}
> $$
>
> **(c)**
>
| Change | New total | Saved |
| --- | --- | --- |
| Server RTT 20 ms | 152 ms | 300 ms |
| TLS 1.3 | 372 ms | 80 ms |
| 1 Gbit/s link | about 450 ms | about 2 ms |
>
> The RTT change touches all five server round trips. TLS 1.3 removes one. The link speed touches only transmission time.

> [!question] 2. Five seconds, sometimes  
> Users report that a page is "randomly slow". You run `curl` repeatedly. Its timings are cumulative from the start, in seconds.
>
| Sample | `time_namelookup` | `time_connect` | `time_appconnect` | `time_starttransfer` |
| --- | --- | --- | --- | --- |
| Typical | 0.012 | 0.092 | 0.172 | 0.282 |
| Slow | 5.012 | 5.092 | 5.172 | 5.282 |
>
> Which phase carries the outlier? What can you say about RTT and server time? Write two hypotheses and one next test.

> [!check]- Answer & Why  
> **Phase:** name resolution. Subtract adjacent columns and every later phase is identical in both samples.
>
> **Healthy phases:** TCP connect takes 80 ms, so RTT is about 80 ms. TLS takes another 80 ms, consistent with a one round trip handshake (TLS 1.3). The request phase takes 110 ms, so server time is about $110 - 80 = 30$ ms.
>
> **Hypotheses:**
>
> - H1: the first configured resolver is down or unresponsive, and the client falls back after a timeout.
> - H2: individual DNS queries or replies are occasionally lost, and the client retries after a timeout.
>
> A delay of almost exactly 5 s matches the default resolver timeout on Linux, which points to waiting and not to slow processing.
>
> **Next test:** query each configured resolver directly and repeatedly with `dig @<resolver> <name>`. One resolver failing every time supports H1. Occasional failures on an otherwise working resolver support H2. A capture on port 53 then shows the unanswered query.
>
> **Common miss:** blaming the web server because the page is what feels slow.

> [!question] 3. The handshake that stops halfway  
> Over a new VPN, DNS resolves and TCP connects. `curl -v` shows the ClientHello sent, then nothing until it times out. A small ping to the server works. A teammate says, "It is a TLS configuration problem."
>
> Write one runbook row: symptom signature, two or more hypotheses, one next test. Then interpret this result: `ping -M do -s 1372 <server>` succeeds, and `-s 1373` gets no reply.

> [!check]- Answer & Why
>
| Field | Entry |
| --- | --- |
| Layer where it gave up | TLS |
| Symptom signature | Small packets pass, first large server flight never arrives |
| Hypotheses | Path MTU black hole in the tunnel; server TLS process stalled; a middlebox dropping this TLS connection |
| Next test | DF-bit size probe (read-only, cheap) |
| Result | 1372 passes, 1373 fails silently |
| Conclusion | Largest passing packet is $1372 + 8 + 20 = 1400$ bytes, not 1500 |
>
> The result supports the size-dependent loss hypothesis. It does not say **where** the drop happens, or in which direction, since the echo reply is as large as the request. Seeing no ICMP "fragmentation needed" message is not proof of a filter at any particular spot.
>
> **Confirm the prediction:** lower the tunnel MTU to 1400, or clamp TCP MSS to $1400 - 40 = 1360$. If TLS now completes, the evidence is much stronger than the story alone. The message named TLS, but the fault is in packet delivery below it.

> [!question] 4. Audit the narrative  
> A classmate drafted this from memory for a cold HTTPS fetch from a home laptop to a remote server. They captured only on the laptop. Mark each line ✓, ✗, ∅, or ?.
>
> 1. "The laptop ARPs for the gateway, then sends the DNS query to a public resolver."
> 2. "The TCP SYN's destination IP is the gateway's address."
> 3. "The home router decrements TTL, builds a new Ethernet header, and rewrites the source IP and port."
> 4. "After the TCP handshake, the laptop sends the HTTP GET."
> 5. "My capture proves the server saw source port 51000."

> [!check]- Answer & Why
>
| Line | Mark | Reason |
| --- | --- | --- |
| 1 | ✓ | A public resolver is off-subnet, so the frame goes to the gateway. |
| 2 | ✗ | Destination IP is the server. Only the destination MAC is the gateway's. |
| 3 | ✓ | Correct as a description of a NAT router. It also updates the IP and transport checksums. The rewrite itself cannot be observed from the laptop. |
| 4 | ∅ | The TLS handshake is missing between TCP and HTTP. |
| 5 | ? | NAT may change the source port. A laptop capture cannot show what arrives at the server. |
>
> Line 3 shows that "true from theory" and "verified by my capture" are separate claims. Redraft lines 2 and 4 from a blank page rather than rereading them.

### Novel Transfer Challenge

> [!question] The river sensor that stopped reporting  
> A solar-powered river-level sensor uploads 2 kB over a satellite link every 10 minutes. Each upload uses a fresh DNS lookup, TCP connection, and TLS 1.2 handshake, then one HTTP request. RTT is 600 ms to both the resolver and the server. Server processing is 100 ms. Transmission time is negligible. The radio stays on for at most 4 s per cycle.
>
> After a week of cloud drained the battery, every upload fails with "certificate is not yet valid". The same URL works from an engineer's office laptop.
>
> A technician adds a time sync on each wake: one DNS lookup for the time server, then one NTP exchange, each taking 600 ms. The certificate error disappears, but uploads now time out.
>
> (a) Explain the first failure and what the laptop test does and does not rule out.  
> (b) Explain the second failure with numbers.  
> (c) Choose a fix.

> [!check]- Answer & Why  
> **(a)** The drained battery most likely reset the sensor's clock to a date before the certificate's validity window. The connection itself is healthy, since the certificate could not have been rejected without arriving. The first test is to compare the sensor's clock with the certificate window, which is a read and changes nothing.
>
> The laptop result argues against a bad certificate on the server. It says nothing about the sensor's clock, trust store, or network path.
>
> **(b)** Before the outage, with $h = 3$ and $r = 1$:
>
> $$
> T = 600 + (3+1)(600) + 100 = 3100 \text{ ms}
> $$
>
> This fits within 4 s. The time sync adds $600 + 600 = 1200$ ms:
>
> $$
> T = 1200 + 3100 = 4300 \text{ ms}
> $$
>
> This exceeds the budget by 300 ms. The fix for the first fault created the second.
>
> **(c)**
>
| Option | Total | Note |
| --- | --- | --- |
| TLS 1.3, keep sync on every wake | 3700 ms | Fits, with only 300 ms of margin |
| Battery-backed clock, keep TLS 1.2 | 3100 ms | Removes both sync waits |
| Battery-backed clock and TLS 1.3 | 2500 ms | Most margin |
>
> Use a battery-backed clock with TLS 1.3, and sync time only when the clock is detectably invalid, allowing that cycle a longer radio window. Caching the DNS answer for its TTL can save another 600 ms on cycles where it is still valid.
>
> A faster satellite data rate would not help: 2 kB is round-trip bound. Disabling certificate validation would hide the symptom and remove the server authentication that TLS provides.
>
> **Units combined:** the dependency chain (certificate checking needs a correct clock), the latency ledger, differential diagnosis, and a runbook row whose new signature is "not yet valid after power loss".
