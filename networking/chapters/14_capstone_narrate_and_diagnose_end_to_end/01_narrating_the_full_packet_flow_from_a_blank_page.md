## Narrating the full packet flow from a blank page

### Advance Organizer

**Goal.** Take one URL typed into a browser and narrate what happens until the page arrives. For each step, say what the laptop sends, to whom, with which headers and addresses, what each device on the way rewrites, which capture or counter would show it, and how many round trips you wait for. A *round trip* is the time from sending a message until its reply arrives back.

**Where this fits.** In chapter 1 you told the whole journey of a web fetch in a few sentences. That was the skeleton. Since then you have learned the bytes, addresses, and failure signatures of every layer. This unit puts the layers back together, so that each skeleton sentence gets real headers, addresses, and byte counts.

**What you can already do (one line per earlier diagnosis unit):**

| Layer | You can already... |
| --- | --- |
| Physical | read link state and interface counters |
| Link | read MAC tables, VLAN membership, and frame errors |
| IPv4 forwarding | check a host's address, mask, gateway, and route lookup |
| Routing and IPv6 | separate v4 from v6 reachability and read traceroute |
| Transport | recognize refused, timed-out, reset, and stalled connections |
| Host stack | find which stage inside the host dropped a packet |
| Name resolution | tell NXDOMAIN, SERVFAIL, timeout, and stale cache apart |
| Middleboxes | compare captures on both sides of a NAT or firewall |
| TLS | read certificate and negotiation failures |
| HTTP | read status codes, headers, and timing phases |

**Three new ideas this unit introduces:**

1. **Layer-by-layer timeline of one cold HTTPS fetch.** "Cold" means nothing is remembered: no cached name, no cached MAC address, no open connection.
2. **Nested encapsulation, in memory and on the wire.** The same bytes sit inside layer after layer of headers. You will follow one request from the browser's buffer to the cable.
3. **Round-trip accounting.** Each of DNS, TCP, TLS, and HTTP costs a counted number of round trips, and you add them up.

**Assumptions (defaults for every example).** IPv4 only. TLS 1.3. HTTP/1.1. No proxy. All caches empty. The router is the gateway, the DNS forwarder, and the NAT. For byte arithmetic we ignore TCP options and the 4-byte frame check sequence unless stated.

---

### Entry Prediction

> [!question] Entry Prediction  
> You type `https://example.org/index.html` on a laptop that has been on the network for an hour but has never visited this site. Nothing is cached. Before the **first byte of the HTTP request** leaves the laptop, how many separate *conversations* (exchanges of messages with a particular peer) take place, with whom, and in what order? Commit to a list before opening the answer.

> [!check]- Answer & Why  
> **Four conversations**, in this order:
>
> 1. **ARP** with the router, to learn the router's MAC address.
> 2. **DNS** with the resolver, to learn the server's IP address.
> 3. **TCP handshake** with the server, to get a reliable byte stream.
> 4. **TLS handshake** with the server, to get a secure channel.
>
> Only then does the HTTP request go out.
>
> The common wrong answer is "DNS, then HTTP". It forgets that each conversation needs something the previous one produces. It also pictures the layers as one top-to-bottom pass. In reality every packet makes its own pass through the stack, and the conversations are interleaved and depend on each other. ARP is even triggered *inside* the first DNS send. Section 2 shows why this order is forced.

---

### Conceptual Why + Worked Example

#### Why the order is forced: ask "what am I missing?"

Start from the goal and work backwards. Each time you cannot send the next thing, ask what identifier or property you lack.

| To send... | I am missing... | A conversation supplies it |
| --- | --- | --- |
| HTTP request bytes | a channel the server has authenticated and we have keyed | **TLS** handshake |
| TLS handshake bytes | a reliable byte stream to the server | **TCP** handshake |
| a TCP SYN | the server's IP address | **DNS** |
| a DNS query to the router | the router's MAC address | **ARP** |
| an ARP request | nothing (a broadcast needs no address) | (bottom of the chain) |

Read the table bottom to top and you have the time order. Before any of this, **DHCP** gave the laptop its own address, mask, gateway, and DNS server.

Because every row is a *different peer or purpose*, the "layers" are not one pass. Each packet passes down the stack once, but the fetch is a chain of five conversations.

#### The five-question card

For every conversation, answer the same five questions:

- **H**eaders present, outside to inside
- **A**ddresses used at each layer (MAC, IP, port)
- **R**ewrites: what each device changes
- **E**vidence: which capture or counter shows it
- **T**rips: how many round trips you wait

#### The scenario

| Item | Value |
| --- | --- |
| URL | `https://example.org/index.html` |
| Laptop | IP `192.168.1.23`, mask `/24`, MAC `L` = `02:00:00:00:00:23`, interface `wlan0` |
| Gateway (home router) | LAN side `192.168.1.1`, MAC `G` = `02:00:00:00:00:01`, public side `203.0.113.7` |
| DHCP delivered | gateway `192.168.1.1`, DNS server `192.168.1.1` |
| Server | `198.51.100.20`, port 443 |
| Round-trip times | laptop↔router 1 ms, name lookup 20 ms (the router must ask upstream itself), laptop↔server 80 ms |

#### Step 0 (earlier, at join time): DHCP

- **H:** Ethernet (dst `ff:ff:ff:ff:ff:ff`) / IP (`0.0.0.0` → `255.255.255.255`) / UDP 68→67 / DHCP. Broadcast is used because the laptop has no address yet.
- **R:** nothing. The broadcast stays inside its broadcast domain.
- **E:** `ip addr show` shows the lease. `tcpdump -ni wlan0 'port 67 or port 68'` shows the exchange.
- **T:** 2 round trips (Discover/Offer, Request/Ack), but they happened when the laptop joined, not during this fetch.

#### Step 1: inside the laptop, the URL becomes a lookup

- The browser splits the URL: scheme `https` means port 443, host `example.org`, path `/index.html`. It consults the hosts file and its name cache. Both miss.
- The resolver library builds the DNS question (29 bytes: 12-byte header, 13 bytes of length-prefixed labels, 2 bytes type, 2 bytes class) in user memory. `sendto()` crosses into the kernel, which copies the bytes into a **packet buffer with spare room in front**. The UDP, IP, and Ethernet headers are each written into that room, in place. This is the transmit path from earlier chapters.
- **E:** `strace -f -e trace=network` shows `socket` and `sendto`. **T:** none yet.

#### Step 2: ARP, triggered by the DNS send

- The destination is `192.168.1.1`. Check: `192.168.1.23 AND 255.255.255.0 = 192.168.1.0`, the same network as `192.168.1.1`. So the destination is on-link, and the Ethernet header needs its MAC. The neighbor cache is empty, so the kernel **parks the DNS packet** and sends an ARP request.
- **H (request):** Ethernet (dst `ff:ff:ff:ff:ff:ff`, src `L`, EtherType `0x0806`) / ARP "who has 192.168.1.1? tell 192.168.1.23". The reply is unicast, from `G` to `L`.
- **R:** none. The switch floods the broadcast and learns `L` from the source address.
- **E:** `tcpdump -ni wlan0 arp`. `ip neigh show` then lists `192.168.1.1` as `REACHABLE`.
- **T:** 1 round trip, LAN scale (about 1 ms).

#### Step 3: DNS

- **H:** Ethernet (`L`→`G`, `0x0800`) / IPv4 (`192.168.1.23`→`192.168.1.1`, protocol 17, TTL 64) / UDP (source port `53712`, an ephemeral port, to port 53) / DNS (question `example.org A`).
- **Answer:** `A 198.51.100.20`, TTL 300, response code `NOERROR`. The laptop now caches the name for 300 s.
- **R:** none on this hop. The router is the destination, so it reads the query itself. Behind it, the router has its own conversation with an upstream resolver. Your laptop-side capture never shows it, so the capture point decides what you can see.
- **E:** `dig example.org` prints `Query time` and `SERVER`. `tcpdump -ni wlan0 'udp port 53'` shows only laptop↔router.
- **T:** 1 round trip (20 ms here).

A real browser often also sends an AAAA query side by side with the A query. Both share the same wait, so the count stays 1.

#### Step 4: route lookup and the TCP handshake

- `connect()` on a new socket makes the kernel pick an ephemeral source port, say `51514`. It looks up `198.51.100.20`. This address is not in `192.168.1.0/24`, so the **default route via 192.168.1.1** applies. The next-hop MAC is already in the neighbor cache from Step 2, so **no new ARP** happens.
- Name, address, route, and next-hop MAC are four different identifiers, resolved by four different mechanisms.
- **SYN:** Ethernet (`L`→`G`) / IPv4 (`192.168.1.23`→`198.51.100.20`, protocol 6, TTL 64) / TCP (`51514`→`443`, SYN, seq 1000, MSS 1460). Real initial sequence numbers are random 32-bit values. We use small ones for readability.
- **R (router):**
  1. It picks public port `40022` and records `192.168.1.23:51514 ↔ 203.0.113.7:40022` in its translation table.
  2. It rewrites the source IP and port.
  3. It sets TTL 64→63.
  4. It recomputes the IP and TCP checksums.
  5. It builds a **new Ethernet header** for the next hop.
- The server sees the SYN from `203.0.113.7:40022` and answers SYN-ACK (seq 5000, ack 1001). On the way back the router looks up the table, rewrites the destination to `192.168.1.23:51514`, decrements TTL, and sends it to `L`. The laptop sends ACK (seq 1001, ack 5001), and `connect()` returns.
- Every further router does the same minimal work: new Ethernet header, TTL−1, new IP checksum. Switches rewrite nothing.
- **E:** a laptop capture shows the private source. A capture on the router's public port, or at the server, shows `203.0.113.7:40022`. `ss -tn` shows `ESTAB`.
- **T:** 1 round trip to the server (80 ms). The laptop can send data right after the ACK.

#### Step 5: TLS 1.3 handshake

- **ClientHello** (assume a 517-byte record, seq 1001–1517): TLS record (type handshake) containing SNI `example.org`, an ephemeral key share, ALPN (`h2`, `http/1.1`), and supported versions. It travels in the same Ethernet/IP/TCP wrapping as Step 4, with the same post-NAT addresses.
- The server replies with **ServerHello** (cleartext) plus encrypted Certificate, CertificateVerify, and Finished. Assume 2,400 bytes total, which is two segments of 1460 + 940 bytes. The client's cumulative ACK is `5001 + 2400 = 7401`.
- The client verifies the chain (leaf → intermediate → trusted root), checks the name against the subject alternative names, checks that the current time is inside the validity window, and derives its keys. It then sends its **Finished**.
- **E:** `openssl s_client -connect example.org:443 -servername example.org` or `curl -v`. In a capture, filter on `tls.handshake`. The SNI is readable in the ClientHello, and everything after ServerHello appears as opaque records.
- **T:** 1 round trip (80 ms).

#### Step 6: the HTTP exchange, and the nested bytes

The client's Finished record (assume 58 bytes, seq 1518–1575) goes out, then the request. The request plaintext is 47 bytes:

```
GET /index.html HTTP/1.1\r\n      (26 bytes)
Host: example.org\r\n             (19 bytes)
\r\n                               (2 bytes)
```

**In memory**, the request passes through these stages:

1. The browser holds 47 bytes.
2. The TLS library appends 1 byte (inner content type) and encrypts, giving 48 bytes. It adds a 16-byte authentication tag and a 5-byte record header, giving a 69-byte record.
3. `send()` copies those 69 bytes into the kernel's socket send buffer. TCP numbers them 1576–1644, with the next byte at 1645.
4. The kernel copies them into a packet buffer and writes the TCP, IP, and Ethernet headers in front.
5. The NIC reads the finished frame by DMA from its transmit ring.

**On the wire:**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 230" width="100%" role="img" aria-labelledby="t1">  
<title id="t1">(svg_diagram) The 123-byte frame carrying the HTTP request, with each layer's span bracketed below</title>  
<g font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="349" y="14" fill="currentColor">TLS hdr</text>  
<rect x="10" y="20" width="84" height="50" fill="`#cfe3f5`" stroke="#555" />  
<text x="52" y="42" fill="#111">Ethernet</text><text x="52" y="58" fill="#111">14 B</text>  
<rect x="94" y="20" width="120" height="50" fill="`#d8efd0`" stroke="#555" />  
<text x="154" y="42" fill="#111">IPv4 header</text><text x="154" y="58" fill="#111">20 B</text>  
<rect x="214" y="20" width="120" height="50" fill="`#fbe3c4`" stroke="#555" />  
<text x="274" y="42" fill="#111">TCP header</text><text x="274" y="58" fill="#111">20 B</text>  
<rect x="334" y="20" width="30" height="50" fill="`#e4d4f2`" stroke="#555" />  
<text x="349" y="49" fill="#111">5 B</text>  
<rect x="364" y="20" width="288" height="50" fill="`#eeeeee`" stroke="#555" />  
<text x="508" y="42" fill="#111">Encrypted: request 47 B + type byte 1 B</text><text x="508" y="58" fill="#111">= 48 B</text>  
<rect x="652" y="20" width="96" height="50" fill="`#e4d4f2`" stroke="#555" />  
<text x="700" y="42" fill="#111">auth tag</text><text x="700" y="58" fill="#111">16 B</text>  
<path d="M334 86 V92 H748 V86" fill="none" stroke="currentColor" />  
<text x="541" y="110" fill="currentColor">TLS record = 5 + 48 + 16 = 69 B</text>  
<path d="M214 122 V128 H748 V122" fill="none" stroke="currentColor" />  
<text x="481" y="146" fill="currentColor">TCP segment = 20 + 69 = 89 B</text>  
<path d="M94 158 V164 H748 V158" fill="none" stroke="currentColor" />  
<text x="421" y="182" fill="currentColor">IP packet = 20 + 89 = 109 B</text>  
<path d="M10 194 V200 H748 V194" fill="none" stroke="currentColor" />  
<text x="379" y="218" fill="currentColor">Ethernet frame = 14 + 109 = 123 B (+4 B FCS on the wire)</text>  
</g>  
</svg>

- **R:** after the router, the same frame has a new source IP, a new source port, TTL 63, new checksums, and new Ethernet addresses. The TLS record is untouched, and no middle device can read it.
- The server ACKs 1645, then sends `HTTP/1.1 200 OK`, headers, and body as encrypted records in segments. The client ACKs cumulatively.
- **E:** `curl -v https://example.org/index.html` shows the decoded exchange. A wire capture shows only the byte ranges of Ethernet, IP, and TCP, then ciphertext.
- **T:** 1 round trip (80 ms).

#### Step 7: teardown

- The client sends a TLS `close_notify` alert (an encrypted record), then a TCP FIN. The server ACKs, sends its own `close_notify` and FIN, and the client ACKs. The closer sits in `TIME_WAIT` for 2 × MSL. The router's translation entry is removed or times out later.
- For completeness we close here. Real browsers usually keep the connection open for reuse.
- **E:** `ss -tan state time-wait`. FIN/ACK segments in a capture.
- **T:** none waited. The page is already usable.

#### The whole timeline in one picture

```mermaid
sequenceDiagram
    participant L as Laptop 192.168.1.23
    participant R as Router 192.168.1.1 gateway DNS forwarder NAT
    participant S as Server 198.51.100.20
    Note over L,R: Round trip 1 - ARP on the LAN
    L->>R: ARP request broadcast, who has 192.168.1.1
    R-->>L: ARP reply, 192.168.1.1 is at MAC G
    Note over L,R: Round trip 2 - DNS
    L->>R: UDP 53712 to 53, question example.org A
    R-->>L: A 198.51.100.20, router asked upstream itself
    Note over L,S: Round trip 3 - TCP, router rewrites source
    L->>S: SYN
    S-->>L: SYN-ACK
    L->>S: ACK
    Note over L,S: Round trip 4 - TLS 1.3
    L->>S: ClientHello with SNI, key share, ALPN
    S-->>L: ServerHello, Certificate, CertificateVerify, Finished
    L->>S: Finished
    Note over L,S: Round trip 5 - HTTP
    L->>S: GET /index.html encrypted
    S-->>L: 200 OK and body encrypted
    Note over L,S: Teardown - not waited on
    L->>S: close_notify and FIN
    S-->>L: close_notify and FIN-ACK
```

#### Round-trip accounting

| Wait | Peer | Length | Trips |
| --- | --- | --- | --- |
| ARP | router | 1 ms | 1 |
| DNS | resolver (via router) | 20 ms | 1 |
| TCP handshake | server | 80 ms | 1 |
| TLS 1.3 handshake | server | 80 ms | 1 |
| HTTP request/response | server | 80 ms | 1 |

$$
T_{\text{first byte}} \approx R_{\text{LAN}} + R_{\text{DNS}} + 3R_{\text{server}} = 1 + 20 + 3(80) = 261\ \text{ms}
$$

This is plus the server's own processing time. Small messages have negligible transmission time, so it is omitted. That is **5 waits in total**: 1 on the LAN, 1 for the resolver, and 3 to the server. With TLS 1.2, the handshake takes 2 round trips instead of 1, making 6.

You can check this with timing output from `curl`. Its values are cumulative from the start:

```
curl -s -o /dev/null -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer}\n' https://example.org/index.html
```

Expect about `0.021 0.101 0.181 0.261` (plus server time in the last). Each reading steps up by one counted wait.

**Misconception check: "only the HTTP exchange affects user-visible latency."** The user's clock starts when they press Enter, not when the first HTTP byte is sent. The HTTP exchange is the **fifth** wait, and it cannot begin until the four before it finish. All five add to the 261 ms.

---

### Faded Example

> [!question] Faded Example A: a resolver that is *not* on the LAN  
> Laptop `172.16.8.40/24`, gateway `172.16.8.1` (MAC `G2`), DHCP-given DNS server `9.9.9.9` (a public resolver). The router's public IP is `198.51.100.9`. URL: `https://shop.example.net/cart`; server `192.0.2.80`. Round trips: laptop↔gateway 1 ms, laptop↔`9.9.9.9` 15 ms, laptop↔server 60 ms. TLS 1.3, all caches empty.
>
> Fill in the blanks:
>
> 1. The ARP request asks about which IP address? Why that one?
> 2. The DNS query's first frame: dst MAC = ___, dst IP = ___, dst port = ___.
> 3. What does the router change in that DNS query on its way out?
> 4. The first TCP SYN: dst MAC = ___, dst IP = ___, dst port = ___. Is a new ARP needed?
> 5. Total round trips, and the approximate `time_namelookup`, `time_connect`, `time_appconnect`, `time_starttransfer` (ignore server processing).

> [!check]- Answer & Why
>
> 1. **`172.16.8.1`, the gateway.** Check the same-subnet test: `172.16.8.40 AND 255.255.255.0 = 172.16.8.0`, but `9.9.9.9 AND 255.255.255.0 = 9.9.9.0`. They differ, so the resolver is off-subnet and the default route applies. ARP resolves the **next hop**, not the final destination.
> 2. dst MAC = **`G2`**, dst IP = **`9.9.9.9`**, dst port = **53** (UDP). The MAC names the next hop, while the IP names the real destination.
> 3. Source IP `172.16.8.40` → `198.51.100.9`, source port → a mapped public port (a new translation-table entry is created). TTL 64→63, IP and UDP checksums recomputed, new Ethernet header. The destination IP and port stay the same. The reply is translated back.
> 4. dst MAC = **`G2`** again, dst IP = **`192.0.2.80`**, dst port = **443**. **No new ARP.** The neighbor-cache entry for the gateway is still valid, and every off-subnet destination uses the same next-hop MAC.
> 5. Waits: ARP 1 + DNS 15 + TCP 60 + TLS 60 + HTTP 60 = **196 ms**, which is **5 round trips** (1 LAN, 1 resolver, 3 server). The `curl` readings are about `0.016` (1+15), `0.076` (+60), `0.136` (+60), and `0.196` (+60).

> [!question] Faded Example B: nested bytes  
> The HTTP request plaintext is **60 bytes**. Using the same TLS 1.3 record structure as in Step 6 (1 inner type byte, 16-byte tag, 5-byte record header; TCP 20, IP 20, Ethernet 14; no options, no FCS):
>
> 1. How big is the TLS record?
> 2. How big is the TCP segment, the IP packet, and the Ethernet frame?
> 3. If this request begins at TCP sequence number 3000, what ACK number will the server send?

> [!check]- Answer & Why
>
> 1. $60 + 1 + 16 + 5 = 82$ bytes. The encrypted part is 61 bytes (plaintext plus type byte), then the tag is added, then the header in front.
> 2. TCP segment: $20 + 82 = 102$ B. IP packet: $20 + 102 = 122$ B. Ethernet frame: $14 + 122 = 136$ B (140 B on the wire with the FCS). Each lower layer wraps everything above it, so each size is the layer's header plus the whole size above.
> 3. $3000 + 82 = 3082$. TCP numbers *bytes* of the stream, and an ACK carries the next byte expected. The TLS record is just 82 bytes of the stream to TCP.

---

### Boundary Conditions & Failure Modes

**When the narration changes shape.** The procedure (ask "what am I missing?", then fill the five-question card) still works. The *steps that appear* change.

| Situation | Effect on the narration |
| --- | --- |
| A step's result is already remembered (hosts file, DNS cache within its TTL, neighbor cache, an open connection) | That step does not appear on the wire. Name *which memory* answered. |
| IP literal in the URL | No DNS step. The "missing identifier" chain ends sooner. |
| Server on the same subnet | ARP asks for the **server's** MAC. There is no gateway, no NAT, and TTL is untouched. |
| Dual-stack host | Neighbor Discovery replaces ARP for IPv6. Both address families may be tried, with a fallback. |
| TLS 1.2 server | The handshake takes 2 round trips instead of 1. |
| QUIC (HTTP/3) | UDP carries the transport and TLS 1.3 together. There is no separate TCP handshake. |
| VPN or tunnel | An extra outer set of headers wraps the packet. Which capture point you use decides which layers you see. |
| Redirect to another host | The chain restarts from DNS for the new name. |

**When the narration is used as a map.** The first step with no evidence is where to start. Each step hands you to a habit you already have:

| First missing evidence | Start with the habit from |
| --- | --- |
| No lease or address | DHCP and link-layer checks |
| ARP never completes | link layer: MAC table, VLAN, frame counters |
| DNS gets no answer, or NXDOMAIN or SERVFAIL | name resolution |
| SYN with no SYN-ACK, or RST | transport and middlebox checks |
| ClientHello with an alert or no ServerHello | TLS negotiation and certificate checks |
| Connection fine, wrong status | HTTP status, headers, and Host |

**Narration traps.**

- Putting the router's address in the destination *IP* field of the server-bound packet. The router's MAC goes in the Ethernet header, and the server's IP goes in the IP header.
- Counting teardown as a wait.
- Forgetting the hidden conversations behind a device (the router's own upstream DNS queries).
- Treating TLS or the response as one packet. Both are byte streams split into records and segments.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: unassisted  
> Laptop `10.0.5.20/24` (MAC `L`). Gateway `10.0.5.1` (MAC `G`) is also the DNS forwarder and the NAT, with public IP `198.51.100.9`. URL: `https://docs.example.com/guide`. Server: `192.0.2.44`, which supports **only TLS 1.2** (full handshake, no resumption). Round trips: laptop↔router 2 ms, name lookup 30 ms, laptop↔server 50 ms. All caches empty.
>
> (a) List the conversations in order. (b) Give the destination MAC, IP, and port of each conversation's first frame. (c) Say what the router changes in the SYN. (d) Give the number of round trips and the time to the first response byte, ignoring server processing. (e) Give the approximate `time_appconnect`.

> [!check]- Answer & Why  
> (a) ARP → DNS → TCP → TLS 1.2 → HTTP, then teardown (not waited on).
>
> (b) ARP: dst MAC `ff:ff:ff:ff:ff:ff`, asking about `10.0.5.1`. DNS: `G`, `10.0.5.1`, port 53. SYN: `G`, `192.0.2.44`, port 443. ClientHello and HTTP frames use the same `G`, `192.0.2.44`, 443. The MAC is always the next hop, and the IP and port are always the final destination.
>
> (c) Source IP `10.0.5.20` → `198.51.100.9`, source port → a mapped port (new table entry), TTL −1, IP and TCP checksums, and a new Ethernet header.
>
> (d) TLS 1.2 needs 2 round trips: ClientHello → server's hello and certificate messages; then client key exchange and Finished → server's Finished. Total round trips: $1 + 1 + 1 + 2 + 1 = 6$. Time: $2 + 30 + 50 + 2(50) + 50 = 232$ ms.
>
> (e) `time_appconnect` is the point where the handshake finishes, before HTTP: $2 + 30 + 50 + 100 = 182$ ms, about `0.182`.

> [!question] Problem B: novel case  
> From the same laptop you open `https://10.0.5.77/status`, a NAS on the same `/24` (TLS 1.3, caches empty, LAN round trip 2 ms).
>
> 1. Which conversations from Problem A disappear, and why?
> 2. What is the destination MAC of the SYN, and what does the router rewrite?
> 3. How many round trips, and how long to the first response byte?

> [!check]- Answer & Why
>
> 1. **DNS disappears.** The URL already holds an address, so the "what am I missing?" chain stops there. ARP, TCP, TLS, and HTTP remain.
> 2. `10.0.5.20 AND 255.255.255.0 = 10.0.5.0` equals `10.0.5.77 AND 255.255.255.0`, so the NAS is on-link. ARP asks for **the NAS's own MAC**, and the SYN's destination MAC is the NAS's MAC. The router is not involved: the switch forwards by its MAC table. So there is **no NAT, no TTL decrement, and no rewrite**. A capture at the NAS shows source `10.0.5.20` and TTL 64. (The ClientHello normally omits SNI for an IP literal, and the NAS's certificate must list that IP as a subject alternative name, or the browser reports a name mismatch.)
> 3. ARP + TCP + TLS 1.3 + HTTP = **4 round trips**, all LAN-scale: $4 \times 2 = 8$ ms plus the NAS's processing time.

---

### Retention Anchors

**Decision triggers**

- Missing a MAC → ARP. Missing an IP → DNS. Missing a byte stream → TCP. Missing a secure channel → TLS. Only then → HTTP.
- On-link or off-subnet? AND both addresses with the mask. On-link: ARP for the *destination*. Off-subnet: ARP for the *gateway*.
- Narrating a step: ask the five questions (**H**eaders, **A**ddresses, **R**ewrites, **E**vidence, **T**rips).
- Counting latency: count each wait once, in order. Don't count teardown. Remember each wait may have a different length because it goes to a different peer.

**Invariants**

- Each packet passes down the stack once, but the fetch is several interleaved conversations.
- Every router hop: new Ethernet header, TTL−1, new IP checksum. IP addresses and ports stay the same except at a NAT.
- NAT also rewrites the source IP, source port, and transport checksum, and keeps a table to undo it on replies.
- Each layer's size is its header plus everything above it.
- ACK = next byte expected. Sequence numbers count bytes.
- Defaults for the baseline: DNS 1 round trip, TCP 1, TLS 1.3 1, TLS 1.2 2, HTTP 1.

**Common error traps**

- "Only the HTTP exchange matters for latency" (the user's wait starts at Enter).
- "One pass down the layers" (it's a chain of dependent conversations).
- Putting the router's address where the final destination belongs (MAC = next hop, IP = destination).
- Forgetting that a capture shows only what its capture point sees.
