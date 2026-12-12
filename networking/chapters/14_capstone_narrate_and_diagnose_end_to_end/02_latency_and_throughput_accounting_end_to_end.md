## Latency and throughput accounting end to end

### Advance Organizer

**Goal:** Estimate by hand how long one HTTPS fetch takes, split into time to first byte (TTFB: the time from starting the fetch until the first byte of the response arrives) and total fetch time. Do this for a cold path (nothing cached or open) and a warm path (name cached, connection already open). Then say which change saves the most: a closer server, resumption, or HTTP/3.

**Refreshers from earlier units:**

- **Narrating the flow (ch14.it01):** A cold fetch is an ordered chain of resolving the name, opening TCP, securing with TLS, sending the HTTP request, and receiving the response.
- **Connection management (ch13.it06):** Reusing an open connection skips the opening phases, and HTTP/3 runs over QUIC, which merges transport setup and TLS 1.3 into one exchange.
- **Slow start (ch08.it07):** TCP begins with a small congestion window (*cwnd*, the amount of unacknowledged data the sender may have in flight) and roughly doubles it every round trip until loss or a limit stops it.

**When this applies:** You need an estimate *before* measuring, or you want to check whether a timing breakdown from a tool is plausible. It works best for transfers from a few kilobytes up to a few hundred kilobytes.

**Procedure (the "round-trip ledger"):**

1. Count the round trips spent before the request can leave.
2. Add one round trip for request and response, plus server time and DNS.
3. Count how many flights (windows' worth) of data the object needs under slow start.
4. Charge one round trip for every flight after the first.
5. Add the transmission time of the last flight, then rank the terms.

Spiral links: this reuses the four delays from ch01.it03 and the versions, resumption, and 0-RTT material from ch12.it09.

> [!question] Entry Prediction  
> A colleague estimates a first-ever visit to a server: "The file is about 100 kB and the link is 100 Mbit/s, so transmission is $100{,}000 \times 8 / 100{,}000{,}000 = 8$ ms. Add one round trip of 80 ms for the request. About 90 ms." Is the real cold time closer to 90 ms, 450 ms, or 2 seconds? Name two things the estimate left out.

> [!check]- Answer & Why  
> It is closer to **450 ms**. The estimate counted only one round trip and the raw transmission time. It left out:
>
> - **Two handshake round trips** before the request can leave: one for TCP, one for TLS 1.3. Each handshake message has to wait for the other side's reply.
> - **Slow start.** The sender cannot push 100 kB at link speed immediately. It starts with a small window and needs two more round trips to open it enough.
>
> A DNS lookup and server processing time are also missing. The naive estimate used 1 round trip where the real fetch uses 5. The rest of the unit shows why.

### Conceptual Why + Worked Example

**Why the ledger works.** Three ideas carry it.

1. **A round trip is the unit of waiting.** The next step of a handshake cannot begin until the other side's reply arrives. The reply cannot arrive faster than the signal travels there and back ($\text{time} = \text{distance} / \text{speed}$). Light in fiber covers roughly 200,000 km/s, so an 80 ms round trip means about 40 ms each way, or about 8,000 km of fiber. No bandwidth upgrade shortens that.
2. **A window caps the rate.** A sender with $W$ bytes of window can have at most $W$ bytes in flight, and the first acknowledgment of a flight returns one RTT after sending. So $\text{rate} \le W / \text{RTT}$. A 14,600-byte window over an 80 ms path gives at most $14{,}600 \times 8 / 0.080 \approx 1.5$ Mbit/s, even on a 100 Mbit/s link.
3. **The biggest term wins.** The four delays from ch01.it03 (propagation, transmission, queuing, processing) plus DNS and server time are added up, and the largest term is the one worth attacking.

The same ideas as one formula:

$$
T_{\text{total}} = T_{\text{DNS}} + (h+1)\,\text{RTT} + T_{\text{server}} + (r-1)\,\text{RTT} + t_{\text{last}}
$$

- $h$ is the number of handshake round trips before the request leaves.
- $r$ is the number of slow-start flights needed.
- $t_{\text{last}}$ is the transmission time of the final flight.

**Stated assumptions (defaults used throughout):**

- Initial window of 10 segments of 1,460 bytes.
- No loss and no queuing.
- Symmetric path.
- ACKs not delayed.
- Header overhead ignored.
- Server sends each flight back-to-back at link rate.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: DNS answer in hand after 20 ms
    C->>S: SYN
    S->>C: SYN-ACK
    Note over C,S: RTT 1 ends, TCP open
    C->>S: ACK and ClientHello
    S->>C: ServerHello through Finished
    Note over C,S: RTT 2 ends, TLS 1.3 keys ready
    C->>S: Finished and HTTP request
    Note over S: server time 20 ms
    S->>C: flight 1, 10 segments
    Note over C,S: RTT 3 ends at first byte
    C->>S: ACKs
    S->>C: flight 2, 20 segments
    Note over C,S: RTT 4 is a slow-start round
    C->>S: ACKs
    S->>C: flight 3, 40 segments
    Note over C,S: RTT 5 is a slow-start round
```

**Worked example (cold fetch).** The inputs are:

- RTT 80 ms.
- Link 100 Mbit/s.
- Object 102,200 bytes, which is 70 segments of 1,460 bytes (about 100 kB, rounded so the arithmetic is clean).
- DNS answer 20 ms (one round trip to a nearby resolver).
- Server time 20 ms.
- TCP + TLS 1.3 + HTTP.

| Step | Work | Rationale |
| --- | --- | --- |
| 1. Handshake round trips | TCP = 1, TLS 1.3 = 1, so $h = 2$ | The SYN needs a SYN-ACK. The ClientHello rides with the third TCP packet and needs the server's reply. The client's Finished can carry the HTTP request, so the request leaves at the end of round trip 2. |
| 2. Time to first byte | $20 + 3 \times 80 + 20 = 280$ ms | DNS, then 2 handshake round trips, then 1 round trip for request out and first bytes back, plus server time. |
| 3. Flights needed | $10(2^r - 1) \ge 70 \Rightarrow r = 3$ | Windows of 10, 20, 40 segments total 70. |
| 4. Extra flights | $(3-1) \times 80 = 160$ ms | Flight 2 cannot leave until flight 1's ACKs return. The same holds for flight 3. |
| 5. Last-flight transmission | $40 \times 1460 \times 8 / 10^8 \approx 4.7$ ms | Flight 3 is 58,400 bytes at 100 Mbit/s. |
| 6. Total | $280 + 160 + 4.7 \approx \mathbf{445}$ ms | Sum of the terms. |

**Step 7: rank and compare.** Five round trips cost $5 \times 80 = 400$ ms, about 90% of the total. The link-speed term is under 1.1% (4.7 ms of 445). Effective throughput for the whole fetch is $817{,}600 \text{ bits} / 0.445 \text{ s} \approx 1.8$ Mbit/s, under 2% of the 100 Mbit/s link. The bandwidth-delay product here is $10^8 \times 0.08 = 8$ Mbit = 1 MB. The object is a tenth of the pipe, and the window only reaches 58 kB by flight 3.

**Warm path.** The name is cached, the connection is open, and the window is still wide from recent use:

- $h = 0$.
- DNS is 0.
- TTFB is $80 + 20 = 100$ ms.
- All 70 segments leave in one flight, so the tail is $817{,}600 / 10^8 \approx 8.2$ ms.
- Total is about **108 ms**, versus 445 ms cold.

### Which lever saves the most?

Each row changes one input and reuses the formula. Baseline is 445 ms.

| Change | New $h$ / $r$ / other | Total | Saved |
| --- | --- | --- | --- |
| Server 4x closer (RTT 20 ms) | all 5 round-trip terms shrink | ≈ 145 ms | ≈ 300 ms |
| Reuse a warm connection (window open) | $h=0$, DNS cached | ≈ 108 ms | ≈ 337 ms |
| HTTP/3 (QUIC), first connection | $h=1$ | ≈ 365 ms | 80 ms |
| HTTP/3 + 0-RTT resumption | $h=0$ | ≈ 285 ms | 160 ms |
| TLS 1.3 + TCP + 0-RTT | $h=1$ | ≈ 365 ms | 80 ms |
| TLS 1.3 session resumption, no 0-RTT | $h=2$ (still) | ≈ 445 ms | ≈ 0 RTT |
| Compress response to 40 kB (28 segments) | $r = 2$ | ≈ 362 ms | ≈ 83 ms |
| Bandwidth 100 → 1000 Mbit/s | tail 0.47 ms | ≈ 440 ms | ≈ 4 ms |
| Shrink request 500 → 200 bytes | 300 bytes = 24 µs | ≈ 445 ms | ≈ 0.02 ms |

Notes on the table:

- **Resumption:** In TLS 1.3 a resumed handshake still takes one round trip. It saves certificate bytes and signature work, not a round trip. In TLS 1.2, resumption does save one. Using TLS 1.2 instead of 1.3 here would add 80 ms to the baseline.
- **0-RTT replay risk:** 0-RTT early data can be replayed by an attacker, so it is only appropriate for safe, idempotent requests such as GET.
- **HTTP/3 modeling choice:** The model holds the slow-start shape fixed for HTTP/3. QUIC's packets are slightly smaller, so exact counts shift a little. Browsers often learn that a server speaks HTTP/3 from an earlier response, so a true first-ever visit may still use TCP.

### Faded Example

Same 70-segment object and 100 Mbit/s link, but the server is nearer: RTT 40 ms, DNS 15 ms, server time 10 ms, TCP + TLS 1.3. Steps 1 and 2 are done for you.

1. Handshake round trips: $h = 2$ (as before).
2. TTFB $= 15 + (h+1) \times 40 + 10 = \_\_\_$ ms.
3. Does $r$ change when the RTT drops from 80 ms to 40 ms? What is $r$?
4. Extra-flight time $= (r - 1) \times \text{RTT} = \_\_\_$ ms.
5. Last-flight transmission $= \_\_\_$ ms.
6. Total, the share taken by round-trip multiples, and the total for HTTP/3 ($h=1$).

> [!question] Fill in steps 2–6, then check below.

> [!check]- Answer & Why
>
> - **Step 2:** $15 + 3 \times 40 + 10 = 145$ ms.
> - **Step 3:** $r$ stays **3**. The number of flights depends only on object size and initial window, not on RTT. RTT only sets how long each flight costs.
> - **Step 4:** $2 \times 40 = 80$ ms.
> - **Step 5:** The last flight is still 40 segments at 100 Mbit/s, so about **4.7 ms**.
> - **Step 6:** Total $= 145 + 80 + 4.7 \approx \mathbf{230}$ ms. Round-trip multiples are $5 \times 40 = 200$ ms, about 87%. With HTTP/3, $h = 1$ removes one round trip: $230 - 40 \approx \mathbf{190}$ ms.
>
> A closer server cut the total from 445 ms to 230 ms because every round-trip term shrank. Each handshake change only removes one round trip, which is worth less when the RTT is already small.

### Boundary Conditions & Failure Modes

The ledger gives a best-case estimate under clean conditions. It breaks, or needs adjusting, as follows.

| Condition | What breaks | Adjustment |
| --- | --- | --- |
| **Packet loss** | A lost segment costs at least a round trip to recover, and the window shrinks. | Treat the ledger as a lower bound. |
| **Idle connection** | After idle time, the sender may restart slow start. This is common on Linux by default. A "warm" connection can then have a small window again: $100 + 164.7 \approx 265$ ms instead of 108 ms. | Ask whether the window, not just the connection, is still open. |
| **Large objects** | Past roughly the bandwidth-delay product, transmission time dominates. Here a 100 MB object takes about 8 s to transmit versus about 0.45 s of overhead. Slow start needs about 7 doublings ($10 \times 2^7 \ge 685$ segments) to fill the 1 MB pipe. | Re-rank the terms: size / rate now leads. |
| **Queuing** | A standing queue adds delay to *every* round trip. 100 ms of extra queuing on a 5-RTT fetch adds about 500 ms. | Measure RTT under load, not idle. |
| **Many objects** | A page is a chain of fetches, and each dependent one waits for the previous. | Sum the ledger along the dependency chain, not across parallel fetches. |
| **Large TLS flight** | A very large certificate chain can exceed the server's initial window and add a round trip. | Check the handshake size against 14,600 bytes. |
| **Redirects to a new host** | Each new host repeats DNS and both handshakes. | Add a full cold ledger per host. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A cold fetch uses TCP + TLS 1.3. The inputs are RTT 100 ms, link 50 Mbit/s, object 43,800 bytes (30 segments of 1,460 bytes), DNS 30 ms, server time 30 ms, initial window 10 segments.  
> (a) Compute TTFB and total fetch time.  
> (b) Compute the effective throughput as a percentage of the link rate.  
> (c) Rank these four changes by time saved: halve the RTT, switch to HTTP/3, double the bandwidth, halve the request size.

> [!check]- Answer & Why  
> **(a)** $h = 2$, so TTFB $= 30 + 3 \times 100 + 30 = 360$ ms. For flights, $10(2^r - 1) \ge 30$ gives $r = 2$ (10 + 20 = 30). Extra flights cost $1 \times 100 = 100$ ms. The last flight is 20 segments = 233,600 bits, so $t_{\text{last}} \approx 4.7$ ms. Total $\approx 360 + 100 + 4.7 \approx \mathbf{465}$ ms.
>
> **(b)** $43{,}800 \times 8 = 350{,}400$ bits over 0.465 s is about 0.75 Mbit/s, about **1.5%** of 50 Mbit/s. The transfer is limited by round trips and window growth, not by link rate.
>
> **(c)** Ranked by time saved:
>
> 1. Halve the RTT to 50 ms: $30 + 150 + 30 + 50 + 4.7 \approx 265$ ms, saving **~200 ms**.
> 2. HTTP/3: $h = 1$, saves **100 ms**.
> 3. Double bandwidth: the tail drops from 4.7 to 2.3 ms, saving about **2 ms**.
> 4. Halve the request: saves microseconds, about **0 ms**.
>
> The ranking follows the number of round trips each change touches. Request size and link speed only touch tiny transmission terms.

> [!question] Transfer case  
> An API call returns a 1,200-byte JSON body from a server 200 ms away (RTT 200 ms). The link is 100 Mbit/s, DNS is 30 ms, server time is 10 ms, and the connection is TCP + TLS 1.3. A teammate proposes raising the TCP initial window from 10 to 30 segments to make it faster. (a) Compute the cold total and the warm total. (b) Evaluate the teammate's proposal. (c) Name the best lever.

> [!check]- Answer & Why  
> **(a)** The body fits in one segment, so $r = 1$ and the extra-flight term is 0. The tail is $1{,}200 \times 8 / 10^8 \approx 0.1$ ms. Cold total $\approx 30 + 3 \times 200 + 10 + 0.1 \approx \mathbf{640}$ ms. Warm total (open connection, cached DNS) $\approx 200 + 10 + 0.1 \approx \mathbf{210}$ ms.
>
> **(b)** The proposal saves **nothing**. Slow start only costs extra when an object needs more than one flight, and this one fits in the first. A bigger window cannot remove a round trip that was never spent.
>
> **(c)** The best lever is connection reuse. It removes both handshake round trips and the DNS lookup, saving about 430 ms. HTTP/3 or TCP + TLS 1.3 with 0-RTT would each save one round trip (200 ms) on a cold start, and a closer server would shrink every term.

### Retention Anchors

**Decision triggers**

- Start from the ledger: $T = T_{\text{DNS}} + (h+1)\,\text{RTT} + T_{\text{server}} + (r-1)\,\text{RTT} + t_{\text{last}}$.
- Object under about 14,600 bytes (the initial window) means $r = 1$, so slow start is irrelevant and handshakes dominate.
- Object near or above the bandwidth-delay product means transmission time becomes the leading term.
- Count how many round-trip terms a change touches. The change touching the most terms saves the most.

**Invariants**

- Slow-start flights follow $w_0(2^r - 1) \ge N$ segments.
- Rate is at most window / RTT.
- Flight count depends on size and window, never on RTT.
- A resumed TLS 1.3 handshake still takes a round trip. Only 0-RTT (replay risk) or HTTP/3 + 0-RTT removes it.
- Propagation is bounded by distance / speed, so closer servers beat faster links for small cold transfers.

**Common error traps**

- **"A short transfer runs at link bandwidth."** The 100 kB object averaged under 2% of a 100 Mbit/s link because round trips and the window set the pace.
- **"Shrink the request to speed up a small cold fetch."** A request fits in one packet either way, and 300 bytes of savings is about 24 µs. Round-trip count is the lever, not bytes.
- **Treating warm as always fast.** A warm connection with a collapsed window can still pay slow-start round trips.
- **Counting only bandwidth.** Upgrading the link changed 4 ms of a 445 ms fetch.
